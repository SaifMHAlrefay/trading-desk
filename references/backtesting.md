# Backtesting done properly

A backtest is a hypothesis test that is very easy to fool. The goal is to find out how the
strategy could be wrong, not to make the equity curve look good.

## The biases

| Bias | What happens | Fix |
|---|---|---|
| **Look-ahead** | Signal uses data not available at decision time (same-bar close used to enter at that close; restated fundamentals; future index membership) | Lag signals one bar; enter on next bar's open; use point-in-time data |
| **Survivorship** | Universe contains only assets that still exist; delisted losers vanish | Survivorship-free datasets incl. delisted stocks; for crypto include dead coins |
| **Data snooping / multiple testing** | Trying many variants and keeping the best guarantees a lucky winner | Count every variant tried; use deflated Sharpe / PBO; hold out data |
| **Overfitting** | Too many parameters for the amount of data | Few parameters; test the parameter neighbourhood; simpler rules |
| **Unrealistic costs** | Zero or flat costs; fills at the close or mid | Fee + half-spread + slippage per side; stress at 2× costs |
| **Unrealistic fills** | Limit orders assumed filled when price merely touched; no partial fills | Require trade-through for limit fills; volume caps (e.g. ≤1% of bar volume) |
| **Regime bias** | Tested only in one market regime (e.g. 2020–21 bull) | Include bear markets, crashes, ranges; test on related markets |
| **Corporate actions / bad data** | Splits, dividends, bad ticks create fake signals | Adjusted data; outlier checks; inspect largest winners manually |
| **Timezone / bar alignment** | Daily crypto bars closing at different UTC times; DST shifts | Fix one timezone (UTC); document bar definitions |

## Multiple testing and the deflated Sharpe ratio

If you test N independent variants with zero true edge, the best backtest Sharpe grows with N.
Bailey & López de Prado ("The Deflated Sharpe Ratio", J. Portfolio Management 2014) give a
correction that accounts for the number of trials, the skewness and kurtosis of returns, and
sample length. Bailey, Borwein, López de Prado & Zhu ("The Probability of Backtest
Overfitting", J. Computational Finance 2017) define PBO via combinatorially symmetric
cross-validation. Practical rules:

- Record **every** variant tried (a simple CSV log of parameters and results).
- Expect the live Sharpe of the best of 100 variants to be far below its backtest.
- Harvey, Liu & Zhu suggest a t-statistic hurdle around 3.0 (not 2.0) for new factors.
- `t ≈ Sharpe_annual × √years` — a Sharpe of 0.5 needs ~36 years of data to reach t = 3. Short
  backtests can't prove modest edges; they can only reject bad ones.

## Validation designs

- **Hold-out**: design on, say, 2010–2019; look at 2020–2026 **once** at the end. If you look and
  then change the strategy, the hold-out is no longer out of sample.
- **Walk-forward**: optimise on a rolling window, trade the next period, roll forward; report
  only the stitched out-of-sample segments.
- **Purged and embargoed k-fold** (López de Prado): when labels span time (e.g. 10-day returns),
  remove training samples that overlap the test fold and add an embargo gap after it.
- **Cross-market test**: a trend rule that works on S&P futures should also roughly work on
  other indices; if it only works on one ticker, suspect overfitting.
- **Monte Carlo**: resample trades or returns to estimate drawdown distributions; perturb
  parameters ±10–20% to check stability.
- **Paper trading** (weeks to months) then **small live** — compares the backtest's assumed fills
  to reality. Track implementation shortfall: (live fill − signal price).

## How many trades are enough?

No magic number, but: fewer than ~30 trades cannot distinguish skill from luck; aim for 100+
independent trades for a swing strategy and many hundreds for intraday. Overlapping holding
periods are not independent.

## Python tooling (2026 — check current maintenance status)

| Tool | Good for | Watch out for |
|---|---|---|
| pandas/NumPy hand-rolled | Full control, learning | Easy to introduce look-ahead; write tests |
| vectorbt (open-source) / vectorbt PRO (paid) | Fast vectorised parameter sweeps | Sweeps make overfitting effortless — log trials |
| backtesting.py | Simple single-asset strategies, nice plots | Limited portfolio/multi-asset support |
| backtrader | Event-driven, broker simulation | Largely unmaintained for years |
| Zipline-reloaded | Daily equity research with point-in-time pipeline | Setup and data bundles take work |
| QuantConnect LEAN | Multi-asset, realistic engine, cloud data, live trading links | Learning curve; data licensing |
| NautilusTrader | High-performance event-driven, same code live and backtest | Advanced; Rust/Python |
| freqtrade | Crypto bots with backtest, hyperopt, dry-run | Hyperopt encourages overfitting; read its docs' warnings |

## Full believability checklist

1. Data source named; survivorship-free; adjusted for corporate actions; timezone fixed.
2. Signals computed only from information available before the order; next-bar execution.
3. Costs: fees + half-spread + slippage per side, plus funding/borrow; result still positive at 2× costs.
4. Fills: limit orders need trade-through; size ≤ a small share of volume.
5. Out-of-sample period untouched during design; walk-forward results shown.
6. Number of variants tried reported; deflated Sharpe or PBO considered.
7. ≥100 independent trades (more for intraday); results not dependent on the top 5 trades
   (remove them and re-check).
8. Works on related markets and in different regimes (bull, bear, sideways, crash).
9. Parameter neighbourhood smooth; no knife-edge optimum.
10. Max drawdown, time under water, worst month and losing streak stated and survivable.
11. Benchmarked against buy-and-hold of the same asset and a broad index, risk-adjusted.
12. Paper/live results compared with backtest; implementation shortfall measured.
