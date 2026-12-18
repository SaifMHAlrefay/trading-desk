# Market structure and mechanics

## Orders and execution

| Order | What it does | Use / danger |
|---|---|---|
| Market | Fills now at the best available prices | Certain fill, uncertain price. In thin books or fast moves it "walks the book" |
| Limit | Fills only at your price or better | Certain price, uncertain fill. Resting limits earn maker fees/rebates on many venues |
| Stop (stop-market) | Becomes a market order when the stop price trades | Gaps and fast markets fill far past the stop. Not a guaranteed exit |
| Stop-limit | Becomes a limit order at the stop | May never fill in a gap — the position stays open |
| Post-only | Limit that cancels if it would take liquidity | Guarantees maker fee; may not fill |
| IOC / FOK | Fill immediately (partly / fully) or cancel | Useful for bots to avoid stale resting orders |
| Bracket / OCO | Entry with linked take-profit and stop | Broker-side protection that survives your bot crashing — prefer it |
| Trailing stop | Stop that follows price by a distance | Same gap risk as stops |

**Spread** = ask − bid. A round trip costs at least one spread plus fees. **Slippage** =
difference between the price you expected (signal price) and the average fill. **Market impact**
grows with order size relative to volume; for small retail size the spread and fees dominate.

**Maker/taker**: takers remove liquidity and pay more; makers add it. Crypto spot taker fees are
commonly ~0.05–0.10% per side at entry tiers; US stock commissions are often zero but you still
pay the spread (and, for some brokers, worse prices from payment for order flow).

Rule of thumb for a cost model: `cost per side = fee + half-spread + slippage estimate`, then
double for a round trip. For intraday strategies, measure slippage from your own paper or small
live fills — backtests almost always understate it.

## US equities (as of December 2026 — verify current rules with the broker)

- Regular session 09:30–16:00 New York time; pre/post-market sessions have wider spreads and
  thinner books. Dubai (UTC+4) is 9 hours ahead of New York in US winter (EST, UTC−5) and
  8 hours in US summer (EDT, UTC−4), so the open is 18:30 Gulf time in winter and 17:30 in summer.
- **Settlement is T+1** (since 28 May 2024). In a cash account you must not sell a security
  bought with unsettled funds before paying for it ("good-faith" / free-riding violations).
- **Pattern-day-trader rule removed.** The SEC approved FINRA's amendments to Rule 4210 on
  14 April 2026: the "pattern day trader" designation, the day-trade count and the US$25,000
  minimum equity requirement are replaced by intraday margin standards. Brokers implement on
  their own dates (e.g. Schwab from 8 June 2026); normal margin minimums (~US$2,000) and each
  broker's own risk controls still apply. Removing the rule does not make day trading more
  profitable — see `evidence-retail.md`.
- Short selling needs a margin account and a locate/borrow; hard-to-borrow fees can be large;
  losses on a short are theoretically unlimited.
- Corporate actions (splits, dividends, mergers, delistings) must be adjusted for in data; this
  is a classic backtest bug.

## Crypto

- **Spot**: you own the coin (on the exchange's books unless you withdraw). 24/7, no closing
  auction, weekend gaps don't exist but weekend liquidity is thinner.
- **Perpetual futures ("perps")**: no expiry; price tied to spot by a **funding rate** paid
  between longs and shorts, usually every 8 hours on major venues (some use 1–4 h). Positive
  funding = longs pay shorts. Annualised funding ≈ rate per period × periods per year
  (e.g. 0.01% per 8 h ≈ 11% per year).
- **Basis** = futures price − spot price. Dated futures converge to spot at expiry.
- **Leverage and liquidation**: with isolated margin at leverage L, a move of roughly
  `1/L − maintenance margin rate` against you liquidates the position (10× ≈ a ~9–9.5% move).
  Liquidations cascade in fast markets; liquidation fees take part of the remaining margin.
- **Counterparty risk is the biggest risk most crypto traders ignore**: exchange insolvency or
  fraud (Mt. Gox 2014, FTX 2022), hacks, frozen withdrawals, stablecoin de-pegs (TerraUSD 2022,
  USDC's brief de-peg in March 2023). Only use regulated venues, keep only trading capital on an
  exchange, and treat any exchange balance as an unsecured loan to that company.
- Decentralised venues add smart-contract risk, MEV/front-running and irreversible user error.

## Instruments the user may meet

- **ETFs**: cheapest diversified exposure; check expense ratio, tracking, domicile (tax).
- **CFDs and spread bets**: leveraged contracts with a broker as counterparty. The EU regulator
  ESMA found 74–89% of retail CFD accounts lose money (2018 product intervention); EU/UK brokers
  must print their own loss percentage. Treat as gambling-grade risk.
- **Options**: see `strategies.md` → options. Long options lose to time decay; short options earn
  a premium for carrying tail risk.
- **Leveraged/inverse ETFs**: reset daily; over multi-day periods they drift from the stated
  multiple (volatility decay). Not buy-and-hold products.
