---
title: "Capital Guard"
date: 2026-12-08
enableToc: true
openToc: true
tags: ["project", "fintech", "risk-management", "python", "trading", "personal-finance"]
type: basic-note
agent-created: true
summary: "Product spec: personal capital-protection system — cash-flow diagnostic, risk-rule framework, and a Python bot that audits trades and flags error patterns"
---
# Capital Guard — Trading Audit & Capital Protection System

## 🚀 Main message
Most traders don't lose money because of bad ideas. They lose it through **repeated behavioral errors** and **no hard limits**: oversized positions, revenge trades, moving stops, trading money they need for living costs. Capital Guard is a system that makes those errors **visible, measurable and blocked by rules**. It has three layers: a financial baseline, a risk-rule framework, and an automated audit bot.

> Reformulated from an earlier concept that mixed astrology and military metaphors. Everything esoteric is removed; the defensive idea ("protect the rear guard of your capital") stays as concrete, testable risk rules.

## 🗒️ Description

### Problem
- Income, living costs and trading capital share one pool, so a losing streak hits rent money.
- Error patterns repeat because nobody measures them. The trade journal is missing, manual, or ignored.
- Risk rules exist in the trader's head, not in a system that checks them.

### Target user
- A retail trader or active investor (crypto, FX, stocks) with irregular income who wants discipline, not signals.
- Later: small prop-style teams and financial coaches who audit their clients' accounts.

### Value proposition
**"Know exactly how much you can risk, see every rule you broke, and stop repeating the same costly mistakes."**

## 🧩 Product components

### 1. Financial baseline (monthly cash-flow diagnostic)
A structured monthly questionnaire that replaces guesswork with numbers:
- **Income**: fixed, variable, irregular (average of the last 3–6 months)
- **Expenses**: fixed essentials, variable, debt service
- **Outputs**: net monthly surplus, savings rate, emergency-fund coverage (months), **risk capital ceiling** = money that can be lost without affecting living costs

Rule: trading capital comes **only** from the surplus, after the emergency fund (3–6 months of essentials) is complete.

### 2. Capital protection framework (risk rules)
Defense-first rules, each one machine-checkable:
- **Capital segregation**: operating account ≠ reserve ≠ risk capital
- **Risk per trade**: ≤ 1% of risk capital (configurable 0.5–2%)
- **Daily loss limit**: e.g. −3% → stop trading for the day
- **Weekly loss limit**: e.g. −6% → mandatory review before trading again
- **Max drawdown circuit breaker**: e.g. −15% from peak → pause, then restart with reduced size
- **Position sizing** derived from stop distance, never from conviction
- **Mandatory stop-loss**, with no widening after entry
- **Withdrawal rule**: a share of profits is moved to reserve each month

### 3. Trade audit bot (Python)
An automated auditor that runs on a schedule and reports:
- **Ingestion**: trade history from CSV exports or exchange APIs with **read-only** keys
- **Performance metrics**: win rate, average R-multiple, expectancy, profit factor, max drawdown, equity curve
- **Rule-breach detection**: each trade checked against the framework above
- **Error-pattern detection**:
  - Revenge trading (a new trade within N minutes after a loss, with larger size)
  - Overtrading (trade count above baseline)
  - Size creep after winning or losing streaks
  - Held losers vs. cut winners (asymmetric holding times)
  - Performance by time of day, weekday and instrument, to find the slots that lose money
- **Outputs**: weekly report, real-time alert (Telegram or email) on a limit breach, monthly scorecard
- **Engineering**: GitHub repo, unit tests for every rule, CI, config in YAML, secrets in env vars, no order-execution permissions

## ☘️ KPIs
- Rule-breach rate per month (target: trending to 0)
- Cost of errors: P&L from breached trades vs. clean trades
- Max drawdown vs. limit
- Expectancy per trade (R)
- Savings rate and emergency-fund coverage

## 📒 Roadmap
1. **MVP**: CSV import, metrics, rule checks, weekly Markdown/PDF report
2. **v1**: exchange API connectors (read-only), alerts, cash-flow questionnaire as a form
3. **v2**: dashboard, multi-account, coach/client mode
4. **v3**: pre-trade checklist that blocks the trade at the tool level when a limit is hit

## ✍️ Positioning and compliance
- Not investment advice, and it generates no buy/sell signals. It is a **discipline and audit tool**.
- Read-only API access only. The bot never places orders.
- Data stays local or in the user's own private repo.

## 🔗 Related
- [[My Investment Strategy]]
- [[Investing Psychology]]
- [[Cognitive Biases in Investing]]
- [[The Psychology of Money]]
- [[Asset Allocation and Diversification]]

## 📖 Status
- 2026-12-08 — first implementation lives in a private Python repo (paper-trading crypto bot + this audit layer):
  - Trade auditor: metrics, rule breaches (size, stop, daily loss, trading past the daily limit), error patterns (revenge, overtrading, size creep after losses, holding losers)
  - Calibrator: derives the risk-rule values from own trades or a copy-trading leader's history and fills only empty config fields
  - Risk gate: no buy without loaded limits, stop and target
  - Macro context: correlation, lead/lag and divergence vs. other markets, reaction to economic events, historical analogs — explains, never votes
  - Read-only exchange connector (ccxt), pytest suite and CI
- House rule kept: the bot never invents a number; every threshold is a user-owned config value
- #todo/complete Load the risk limits from a copy-trading history and run 2–3 months of paper validation
- #todo/complete Fill in the first monthly cash-flow questionnaire to calibrate the risk-capital ceiling
