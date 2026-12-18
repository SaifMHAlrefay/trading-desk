# Trading Desk

**Evidence-based trading education: strategy families with evidence for and against, risk and position sizing, honest backtesting, trading-bot engineering, psychology, and UAE rules and scams.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Trading). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

**Not financial advice.** Educational material; it never recommends specific trades or promises returns. Most retail traders lose money — the skill says so and explains why.

## What's inside

```
trading-desk/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/backtesting.md` | Backtesting done properly |
| `references/bot-engineering.md` | Building and operating trading bots |
| `references/evidence-retail.md` | What the evidence says about retail trading outcomes |
| `references/market-structure.md` | Market structure and mechanics |
| `references/psychology.md` | Trading psychology and behaviour |
| `references/risk-sizing.md` | Risk, sizing and performance maths |
| `references/sources.md` | Sources |
| `references/strategies.md` | Strategy families — evidence for and against |
| `references/uae-regulation-tax.md` | UAE: regulators, US-stock access, tax, scams, Islamic-finance positions |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/trading-desk ~/.claude/skills/trading-desk
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/trading-desk .claude/skills/trading-desk
```

**Claude.ai / Claude desktop app**: download [`dist/trading-desk.skill`](dist/trading-desk.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Is trend following or mean reversion better for crypto? Show the evidence.

> Review my backtest — is a Sharpe of 3.1 believable?

> How big should my position be if I risk 1% with a 2-ATR stop?

> Review my Alpaca trading bot for engineering mistakes.

> Which crypto exchanges are licensed in Dubai?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
