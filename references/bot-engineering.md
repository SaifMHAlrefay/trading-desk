# Building and operating trading bots

Most retail bots lose money through **engineering faults** before strategy ever matters:
duplicate orders, missed fills, stale data, crashes mid-position, wrong position size from a
units bug, or a leaked API key. Review these first.

## Architecture

```
data feed ──► signal engine ──► risk manager ──► execution ──► broker/exchange
     ▲                               │                │
     └──────── state store (positions, orders, P&L) ◄─┘
                         │
                 monitoring & alerts (heartbeat, errors, P&L, kill switch)
```

- **Data**: one source of truth per instrument; check timestamps and staleness (refuse to trade
  on data older than N seconds/bars); handle gaps and exchange maintenance.
- **Signal**: pure function of data → target position. No side effects. Unit-tested against
  fixtures, including the backtest's exact signals (same code path backtest and live).
- **Risk manager**: converts target to an order only if it passes every limit — max position,
  max order size, max daily loss, max leverage, allowed instruments, trading hours, kill switch.
  Risk checks must be independent of the signal code.
- **Execution**: idempotent order placement, reconciliation, retries with backoff.
- **State**: persist intended and actual positions (SQLite is fine); on restart, **reconcile with
  the broker** before doing anything — the broker is the source of truth.
- **Monitoring**: heartbeat ping (e.g. every minute to a health-check service); alert on errors,
  rejected orders, position mismatch, daily loss limit, no fills for unusually long, and on the
  bot stopping. Telegram/Discord/email alerts are common for individuals.

## Order handling rules

1. **Client order IDs**: generate a unique, deterministic `client_order_id` for each intended
   order and send it; if a request times out, query by that ID before retrying — never blindly
   resend (the classic duplicate-order bug).
2. **Order states**: new → partially filled → filled / cancelled / rejected / expired. Handle
   partial fills explicitly; size subsequent orders from **actual filled quantity**.
3. **Reconcile** positions and open orders against the broker on start-up and on a timer.
4. **Rate limits**: respect documented limits; use exponential backoff with jitter on 429/5xx.
5. **Precision**: round quantity and price to the instrument's lot size and tick size (exchange
   "filters"); use `Decimal`, not float, for money and quantities.
6. **Time**: use UTC everywhere; keep the system clock synced (NTP) — signed crypto API requests
   are rejected if the timestamp drifts.
7. **Protective orders live at the broker**: place stops/brackets on the broker side so positions
   stay protected if the bot or PC dies.
8. **Market hours and halts**: check the market calendar/clock endpoint before trading; handle
   trading halts and auction periods.

## Common retail APIs (verify availability for your country)

- **Alpaca** (US stocks, ETFs, options, crypto): REST + WebSocket, free paper-trading environment
  with separate keys and base URL; official Python SDK `alpaca-py`. Offers accounts to many
  non-US residents — check current eligibility and the account type for the user's country.
- **Interactive Brokers**: broad global access; TWS API / IB Gateway (needs the gateway running)
  or Web API; robust but complex.
- **ccxt** (Python/JS library): unified interface to 100+ crypto exchanges; still read each
  exchange's own rules, fees and limits; many exchanges offer testnets.
- Exchange-native SDKs (Binance, OKX, Bybit, Coinbase, Kraken…) — **only use venues licensed for
  the user's jurisdiction** (see `uae-regulation-tax.md`).

## Where to run it

| Option | Pros | Cons |
|---|---|---|
| Home Windows PC | Free, easy to debug | Sleep, Windows Update restarts, power/internet cuts, home IP changes (breaks IP allowlists) |
| VPS / cloud VM (Linux) | 24/7, static IP, near exchange servers | Small monthly cost; must secure SSH, updates |
| Managed platform (QuantConnect live) | Infrastructure handled | Platform limits and fees |

If running on Windows: disable sleep for the bot user, set active hours so Windows Update
doesn't reboot during trading, run the bot as a service or Task Scheduler task with automatic
restart, keep logs on disk, and make sure a crash leaves broker-side stops in place.

## API key security

- Create keys with **trading permission only — never withdrawal** permission.
- Enable **IP allowlisting** to the bot's static IP where the venue supports it.
- Separate keys per bot and per environment (paper vs live); use a sub-account with only the
  capital the bot may lose.
- Store secrets in environment variables or an OS secret store (Windows Credential Manager,
  `keyring` library) — never in code, notebooks, screenshots, chat messages or git.
- Add `.env` to `.gitignore` before the first commit; enable GitHub secret scanning and push
  protection; if a key is ever committed, **revoke it immediately** (deleting the commit is not
  enough).
- Rotate keys periodically and after any suspected exposure; enable 2FA (preferably a passkey or
  hardware key) on the broker account itself.

## Minimal safe skeleton (Python, Alpaca paper by default)

```python
import os, time, uuid, logging
from decimal import Decimal
from alpaca.trading.client import TradingClient
from alpaca.trading.requests import MarketOrderRequest
from alpaca.trading.enums import OrderSide, TimeInForce

LIVE = os.getenv("BOT_LIVE") == "YES_I_ACCEPT_REAL_MONEY_RISK"   # explicit opt-in
client = TradingClient(os.environ["APCA_KEY"], os.environ["APCA_SECRET"], paper=not LIVE)

MAX_POSITION_USD = Decimal(os.getenv("MAX_POSITION_USD", "1000"))
DAILY_LOSS_LIMIT = Decimal(os.getenv("DAILY_LOSS_LIMIT", "50"))
log = logging.getLogger("bot")

def kill_switch_tripped() -> bool:
    acct = client.get_account()
    day_pnl = Decimal(acct.equity) - Decimal(acct.last_equity)
    return day_pnl <= -DAILY_LOSS_LIMIT or os.path.exists("KILL")

def place(symbol: str, side: OrderSide, notional: Decimal) -> None:
    if kill_switch_tripped():
        log.warning("kill switch tripped — no new orders"); return
    if notional > MAX_POSITION_USD:
        raise ValueError("order exceeds max position")
    coid = f"{symbol}-{side.value}-{uuid.uuid4().hex[:12]}"
    try:
        client.submit_order(MarketOrderRequest(symbol=symbol, notional=float(notional),
                            side=side, time_in_force=TimeInForce.DAY, client_order_id=coid))
    except Exception:
        time.sleep(2)
        try:
            client.get_order_by_client_id(coid)     # did it actually go through?
            log.info("order %s exists after error; not resending", coid)
        except Exception:
            log.exception("order %s not found; NOT retrying automatically", coid)
```
Check method names against the current `alpaca-py` documentation before use; the point of the
skeleton is the pattern (explicit live flag, limits, kill switch, idempotent client IDs, no blind
retries).

## Pre-live checklist

1. Same signal code in backtest, paper and live; unit tests pass.
2. Paper run for ≥4–8 weeks (or ≥50 trades) with results inside the backtest's expected range.
3. Kill switch tested (file flag, daily loss limit, max drawdown) — actually trigger it once.
4. Restart test: kill the process mid-position; on restart it reconciles and does not duplicate.
5. Disconnect test: pull the network; protective orders remain at the broker.
6. Alerts arrive on the phone for errors, fills, and the bot stopping.
7. Keys: trade-only, IP-allowlisted where possible, stored outside the code.
8. Go live at the smallest size the venue allows; scale only after live matches paper.
