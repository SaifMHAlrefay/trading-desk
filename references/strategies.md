# Strategy families — evidence for and against

Every card follows: idea · rules · evidence for · evidence against · fails when · costs ·
retail verdict. "Decay" = the effect weakened after publication or as markets got more
efficient. McLean & Pontiff (J. Finance 2016) found published anomaly returns are on average
~26% lower out of sample and ~58% lower after publication — assume any famous edge is smaller
today than in the paper.

---

## 1. Trend following / time-series momentum

- **Idea**: assets that have risen over the past months tend to keep rising (and fallers keep
  falling) because of slow information diffusion, herding and hedging flows. Go long assets with
  positive trailing return, short (or flat) those with negative.
- **Rules**: signal = sign of the past 1–12-month return, or price vs a moving average (e.g.
  50/200-day crossover, Donchian channel breakout as in the Turtle rules). Size each position by
  inverse volatility so every market risks the same. Rebalance weekly to monthly. Diversify
  across many markets (equity indices, bonds, currencies, commodities, crypto).
- **Evidence for**: Moskowitz, Ooi & Pedersen, "Time Series Momentum" (JFE 2012) — significant in
  58 futures and forwards; Hurst, Ooi & Pedersen, "A Century of Evidence on Trend-Following
  Investing" (AQR, 2017) — positive in every decade since 1880 in back-tested data; performed well
  in many crises (2008). Crypto: Liu & Tsyvinski (RFS 2021) found time-series momentum in
  Bitcoin. Managed-futures (CTA) funds run this at scale.
- **Evidence against**: long flat periods (e.g. 2011–2019 was weak for many CTAs); sharp
  reversals cause whipsaw losses; single-market trend rules are highly path-dependent and the
  diversification is where most of the edge comes from.
- **Fails when**: choppy, range-bound or V-shaped markets; sudden reversals.
- **Costs**: low turnover — robust to costs. Needs many markets to diversify, which needs capital
  or futures/ETFs.
- **Retail verdict**: one of the more credible systematic approaches, but expect years of
  underperformance and drawdowns of 20%+. A single-asset MA crossover on BTC is a weak version.

## 2. Cross-sectional momentum (relative strength)

- **Idea**: within a universe, recent winners outperform recent losers over the next 3–12 months.
- **Rules**: rank stocks by 12-month return skipping the most recent month ("12-1"); long the top
  decile/quintile, short the bottom (or long-only top); rebalance monthly.
- **Evidence for**: Jegadeesh & Titman (J. Finance 1993) ~1% a month winners-minus-losers;
  replicated across countries and asset classes (Asness, Moskowitz & Pedersen, "Value and
  Momentum Everywhere", J. Finance 2013).
- **Evidence against**: **momentum crashes** — Daniel & Moskowitz (JFE 2016) show sudden, severe
  losses after market rebounds (e.g. 2009, the losers' leg rallies violently). Short leg is
  costly and often hard to borrow. Weaker in recent US large caps.
- **Fails when**: sharp market rebounds after crashes; factor crowding.
- **Retail verdict**: long-only momentum tilt via ETFs is accessible; a DIY long-short is
  expensive and crash-prone.

## 3. Mean reversion (short-term reversal)

- **Idea**: short-term overreactions and liquidity demand push prices too far; they snap back.
- **Rules**: buy after a sharp short-term drop (e.g. RSI(2) < 10, close below the lower Bollinger
  band, 1-week loser) and exit on a bounce or after N days; often only in an uptrend filter
  (price above 200-day MA).
- **Evidence for**: short-term (1-week/1-month) reversal documented by Jegadeesh (1990) and
  Lehmann (1990); liquidity-provision interpretation (Nagel, RFS 2012) — reversal returns are
  higher when volatility (VIX) is high.
- **Evidence against**: very sensitive to costs because turnover is high; much of the academic
  reversal profit disappears after realistic transaction costs in large caps; "catching falling
  knives" in genuine regime changes produces large losses; many popular RSI rules are data-mined.
- **Fails when**: trending crashes (2008, March 2020, crypto bear markets); single-stock news.
- **Costs**: high — model spread and slippage carefully; often needs limit orders.
- **Retail verdict**: plausible on liquid index ETFs with strict risk limits; test with
  conservative costs and many years. Never average down without a maximum.

## 4. Breakout and volatility expansion

- **Idea**: price leaving a range or a volatility contraction signals the start of a trend.
- **Rules**: buy above N-day high (Donchian), opening-range breakout (first 5–30 minutes' high),
  Bollinger squeeze breakouts; stop below the range; trail the stop.
- **Evidence**: breakouts are a form of trend following (card 1) and share its evidence at longer
  horizons. Intraday opening-range breakout results are mixed and mostly practitioner-reported;
  Zarattini, Barbon & Aziz (2023–24, SSRN) report positive results on QQQ/stocks with "stocks
  in play" filters — working papers, treat as unconfirmed and cost-sensitive.
- **Evidence against**: most breakouts fail; low win rate (often 30–40%) means long losing streaks;
  false breakouts in ranging markets.
- **Retail verdict**: acceptable as part of a diversified trend approach; intraday versions are
  cost- and execution-sensitive.

## 5. Swing and position trading

- **Idea**: hold for days to weeks (swing) or weeks to months (position), using any combination
  of the above signals.
- **Evidence**: not a separate anomaly — its validity depends on the underlying signal.
  Lower turnover than day trading, so costs matter less.
- **Retail verdict**: the most realistic horizon for a part-time trader; still needs a tested
  signal and a stated edge.

## 6. Day trading and scalping

- **Idea**: exploit intraday moves; flat by the close.
- **Evidence against (strong)**: see `evidence-retail.md` — 97% of persistent Brazilian day
  traders lost money; <1% of Taiwanese day traders were predictably profitable. Scalping
  competes directly with professional market makers and HFT on speed and cost.
- **Why costs dominate**: a strategy trading 10 round trips a day paying 0.05% per round trip
  pays ~0.5% a day — over 100% a year before any edge.
- **Retail verdict**: do not recommend as a living. If the user insists: paper trade for months,
  then tiny size, with a hard daily loss limit.

## 7. Pairs trading and statistical arbitrage

- **Idea**: two related assets (same industry, ETF vs holdings, BTC vs ETH) move together; when
  their spread diverges, bet on convergence.
- **Rules**: select pairs by minimum distance of normalised prices or by cointegration
  (Engle–Granger / Johansen test) in a formation period; trade when spread z-score > 2, exit at
  0, stop at 3–4 or after a time limit.
- **Evidence for**: Gatev, Goetzmann & Rouwenhorst (RFS 2006) ~11% annualised excess returns
  for top pairs, 1962–2002.
- **Evidence against**: profitability declined markedly after the 1990s (Do & Faff, FAJ 2010);
  relationships break permanently (mergers, regime change); crowded deleveraging events
  (August 2007 "quant quake").
- **Retail verdict**: good learning project; real edge is thin and needs low costs and shorting.

## 8. Carry

- **Idea**: get paid for holding an asset — interest differential (FX carry), roll yield
  (futures), funding/basis (crypto).
- **Evidence for**: Koijen, Moskowitz, Pedersen & Vrugt, "Carry" (JFE 2018) — carry predicts
  returns across asset classes.
- **Evidence against**: **crash risk** — Brunnermeier, Nagel & Pedersen (2008) show FX carry
  "goes up the stairs and down the elevator"; large losses in risk-off events (2008).
- **Crypto cash-and-carry / funding arbitrage**: buy spot, short the perp (or dated future) of the
  same size; collect positive funding/basis while market-neutral. Risks: funding turns negative,
  exchange failure (both legs on one venue), liquidation of the short leg on a spike if
  under-margined, withdrawal freezes, stablecoin risk, and fees eating thin yields.
- **Retail verdict**: understand that the return is payment for tail risk. Size for the crash,
  not the average.

## 9. Factor investing

- **Idea**: systematic premia — value, size, momentum, quality/profitability, low volatility,
  investment (Fama & French 1993, 2015 five-factor model; Carhart 1997 momentum).
- **Evidence for**: long histories across countries; low-cost factor ETFs exist.
- **Evidence against**: **replication crisis** — Hou, Xue & Zhang ("Replicating Anomalies", RFS
  2020) found most of 452 published anomalies (about two-thirds) are insignificant once microcaps
  are handled properly; Harvey, Liu & Zhu (RFS 2016) argue new factors need a t-statistic above
  ~3.0 because hundreds have been tested. Value had a decade-long drawdown (2010–2020).
- **Retail verdict**: as a long-term tilt via cheap ETFs, reasonable; as a trading signal, weak.

## 10. Options basics and premium selling

- **Mechanics**: call = right to buy at strike; put = right to sell. Price = intrinsic + time
  value. Greeks: **delta** (price sensitivity, ~probability ITM proxy), **gamma** (delta's
  change), **theta** (time decay, negative for buyers), **vega** (sensitivity to implied
  volatility). Implied volatility (IV) is the market's priced volatility.
- **Common structures**: covered call (own stock, sell call — caps upside), cash-secured put
  (sell put with cash to buy — equivalent risk to covered call), vertical spreads (defined
  risk), iron condors (short volatility, defined risk).
- **Evidence**: the **variance risk premium** — implied volatility has on average exceeded
  realised volatility (Carr & Wu, RFS 2009), so option sellers earn a premium **as payment for
  crash risk**. Short-volatility products blew up in February 2018 ("Volmageddon", XIV).
- **Retail verdict**: buying short-dated out-of-the-money options is a low-probability bet that
  loses to theta on average. Selling options produces steady small gains and rare large losses;
  only with defined risk and sizing for the worst day. Assignment and early-exercise rules must
  be understood first.

## 11. Crypto-specific

- **DCA (dollar-cost averaging)**: buy fixed amounts on a schedule. Reduces timing regret; does
  not improve expected return vs lump sum (see `evidence-retail.md`).
- **Grid bots**: ladder of buy orders below price and sell orders above. Profit in sideways
  markets; in a trend down the bot accumulates a falling asset (unrealised loss), in a trend up
  it sells out early. It is a short-volatility strategy in disguise.
- **Funding/basis arbitrage**: see card 8.
- **Momentum/trend**: Liu, Tsyvinski & Wu, "Common Risk Factors in Cryptocurrency" (J. Finance
  2022) — market, size and momentum factors explain cross-sectional crypto returns. High
  volatility (BTC often 40–80% annualised) demands small position sizes.
- **On-chain signals** (exchange flows, MVRV, active addresses): popular, weakly validated
  out of sample; treat as hypotheses.
- **Primary risk**: venue and custody failure, not the strategy (see `market-structure.md`).

## 12. Market making and high-frequency trading

- Earn the spread by quoting both sides; requires co-location, fee rebates, inventory risk models
  and microsecond latency. Retail participants are the counterparty, not the competitor. Not
  accessible from a home PC; crypto "market-making bots" for retail mainly earn small spreads
  and carry inventory risk in trends.

## 13. Events and seasonality

- **Post-earnings announcement drift (PEAD)** (Ball & Brown 1968; Bernard & Thomas 1989):
  prices keep drifting in the direction of an earnings surprise. Has weakened substantially in
  large, liquid stocks in recent decades.
- **Turn-of-the-month, January effect, "sell in May", day-of-week**: many weakened or vanished
  after publication; calendar effects are prime data-snooping candidates (Sullivan, Timmermann
  & White 2001 on calendar effects).
- **Retail verdict**: interesting to test; never trade a calendar effect without an
  out-of-sample check and a multiple-testing correction.

## 14. Machine learning

- ML can find weak signals in large cross-sections, but financial data is short, noisy and
  non-stationary, so ML overfits easily. López de Prado ("Advances in Financial Machine
  Learning", 2018) recommends purged/embargoed cross-validation, meta-labelling, and reporting
  the number of trials. Gu, Kelly & Xiu (RFS 2020) found ML improves cross-sectional return
  prediction in large US panels — with huge datasets and institutional-grade costs.
- **Retail verdict**: price-only deep learning on one asset (LSTM on BTC candles) is the classic
  overfitting trap. Start with simple, explainable models and honest validation.
  LLM "AI trading" products marketed with return claims are red flags.

## 15. Technical analysis and chart patterns

- **Evidence for (limited)**: Brock, Lakonishok & LeBaron (J. Finance 1992) found MA and
  trading-range rules had predictive power on the Dow 1897–1986; Lo, Mamaysky & Wang (J. Finance
  2000) found some chart patterns carry incremental information; Park & Irwin's survey (J.
  Economic Surveys 2007) found most studies positive **but** many with data-snooping, cost and
  risk-adjustment problems.
- **Evidence against**: Sullivan, Timmermann & White (J. Finance 1999) — after correcting for data
  snooping over ~8,000 rules, the best rule's apparent edge did not hold up after 1986;
  results weaken in more recent, more efficient markets.
- **Popular retail systems** (Smart Money Concepts, ICT "order blocks"/"liquidity grabs", Elliott
  Wave, harmonic patterns, Fibonacci levels): no rigorous, published out-of-sample evidence found
  for them as of 2026. Treat as unvalidated; if the user wants to use them, convert the rules
  into objective, codeable definitions and test them like any other hypothesis.
- **Verdict**: technical indicators are tools for defining rules (trend, volatility, stops), not
  evidence of an edge by themselves.

## 16. Fundamental analysis and passive investing

- **Fundamentals**: valuation (P/E, EV/EBIT, free-cash-flow yield), quality (ROIC, margins,
  leverage), growth. Professional stock pickers mostly underperform their index after fees
  (SPIVA). For individuals, fundamentals are most useful for avoiding obvious traps and
  understanding what they own.
- **Passive index investing** is the baseline (`evidence-retail.md`).

---

## Claims commonly made in retail trading education that the evidence does not support

- "Day trading can replace your salary for most people who learn it."
- "High win rate means a good strategy." (Win rate without payoff ratio is meaningless.)
- "Stop-losses always protect you." (Kaminski & Lo 2014: stops help when returns trend; in
  random-walk markets they reduce expected return, and gaps skip stops.)
- "Indicator X predicts the market" without an out-of-sample test.
- "Smart money / institutions leave footprints that retail can read on candlestick charts."
- "Compounding 1% a day" or any fixed daily/monthly return target.
- "Backtest shows 300% a year" — almost always overfitting, look-ahead or missing costs.
- "AI bot guarantees profits" — guarantees are a hallmark of fraud.
