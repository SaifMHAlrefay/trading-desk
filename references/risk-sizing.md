# Risk, sizing and performance maths

Always show results in money as well as percent ("risking 1% = AED 200 on this AED 20,000
account").

## Expectancy

```
expectancy per trade = (win rate × average win) − (loss rate × average loss)
R-multiple = trade P&L ÷ initial risk (entry − stop) × size
```
A 35% win rate with average win 3R and loss 1R: 0.35×3 − 0.65×1 = +0.40R per trade.
A 90% win rate with average win 0.1R and loss 1.5R: 0.09 − 0.15 = −0.06R. Win rate alone means nothing.

## Position sizing

**Fixed-fractional (risk per trade)**
```
position size (units) = (account equity × risk fraction) ÷ (entry price − stop price)
```
Typical risk fraction 0.25%–1% per trade for systematic strategies; never more than 2%.

**Volatility targeting**
```
position weight = target volatility ÷ asset's forecast volatility
```
e.g. target 10% annual vol, asset vol 50% (crypto) → 20% weight; asset vol 15% (equity index) →
~67%. Forecast volatility with an EWMA of daily returns (e.g. 20–60 day span), annualised by
× √252 (stocks) or × √365 (crypto, 24/7).

**ATR-based stops and sizing**: ATR(14) measures average daily range. Stop at k × ATR (k ≈ 2–3);
size so that k × ATR × units = risk budget.

**Kelly criterion**
```
binary bet:  f* = p − q / b      (p = win prob, q = 1 − p, b = win/loss payoff ratio)
continuous:  f* ≈ μ / σ²          (μ = expected excess return, σ² = variance)
```
Kelly maximises long-run growth **only if the inputs are exact**. Estimated edges are noisy and
usually overstated, and full Kelly produces brutal drawdowns (a 50% drawdown is likely over time).
Use **quarter to half Kelly at most**, and treat Kelly as a ceiling, not a target. If f* is
negative or tiny, there is no edge to size.

## Drawdown maths

Loss needed to recover: `gain required = 1 / (1 − loss) − 1`

| Loss | Gain to recover |
|---|---|
| 10% | 11.1% |
| 25% | 33.3% |
| 50% | 100% |
| 75% | 300% |
| 90% | 900% |

**Losing streaks are normal.** Probability of at least one run of n losses in N trades grows fast:
with a 40% win rate, a run of 8+ consecutive losses somewhere in 500 trades is more likely than
not. Size so the expected worst streak is survivable emotionally and financially.

**Risk of ruin** rises sharply with risk per trade; simulate it (Monte Carlo over the backtest's
trade distribution, resampled with replacement, 10,000 paths) rather than trusting a formula.
Report the 5th-percentile path's max drawdown, not just the average.

## Performance metrics

```
Sharpe  = (mean return − risk-free) / standard deviation        (annualise: × √periods per year)
Sortino = (mean return − target) / downside deviation
Calmar  = annualised return / max drawdown
Max drawdown = largest peak-to-trough fall in equity
Time under water = longest time below a previous peak
Profit factor = gross profit / gross loss
```
Sanity ranges: a backtested Sharpe above ~2 on daily data for a simple retail strategy is more
often a bug or overfit than an edge. Live Sharpe is typically well below backtest Sharpe — plan
on half.

## Leverage and liquidation

- Leverage multiplies volatility and drawdowns; it does not improve the Sharpe ratio, and it
  adds liquidation, funding/borrow cost and path-dependence (volatility drag ≈ σ²/2 per year
  on compounded returns).
- Liquidation distance (isolated margin) ≈ 1/L − maintenance margin. At 20× a ~4.5% move can
  liquidate; normal BTC daily moves exceed that several times a year.
- Rule: if a position's liquidation price is inside the asset's normal 1-month range, the
  leverage is too high.

## Correlation and portfolio risk

Ten positions in correlated assets (e.g. ten AI stocks, or BTC + ETH + SOL) are close to one
position. Use a correlation matrix of daily returns; cap exposure per cluster; in crises,
correlations rise toward 1.

## Risk-rule template (fill in for the user's account)

```
Account capital at risk (max ever lost to this strategy): ________ (e.g. 10% of savings)
Risk per trade:            ____% of strategy equity (≤ 1%)
Max open risk (sum):       ____% (e.g. 5%)
Max per-asset exposure:    ____% of equity
Max leverage:              ____× (default 1×; never use leverage before 6 months of live results)
Daily loss limit:          ____% → stop trading for the day
Weekly / monthly limit:    ____% → stop and review
Max drawdown kill switch:  ____% from peak → halt the bot, flatten, full review
Strategy retirement rule:  live results worse than the backtest's 5th-percentile path for N months
Review cadence:            weekly journal review, monthly metrics vs backtest
```
