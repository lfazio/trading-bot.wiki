# Operator Research Questions — Technical Note

**Version:** 1.0  
**Date:** 2026-05-13  
**Author:** Claude Code (claude.ai/code)  
**Status:** Draft for Operator Review  

---

## Purpose

This technical note catalogs realistic research questions an operator might pose to the trading system's meta-optimization loop (CR-002). Each question is:

- **Grounded** in trading-bot architecture (phases, regimes, constraints, tax model)
- **Scopeful** — scoped to a specific market regime, phase, risk metric, or strategic objective
- **Backtest-resolvable** — empirically testable via the deterministic backtest engine
- **Human-driven** — operator provides the research direction; Claude proposes hypotheses *within* that scope

The research question precedes hypothesis generation and sets the validator gate's parameters. A well-formed question prevents hallucination (e.g., "4,000% yield" hypotheses) and ensures backtest cycles are spent on strategically sound investigations.

---

## By Market Regime

### BULL Regime

- "Can we boost Phase 3 returns by increasing turbo exposure from 5% to 8% without exceeding drawdown limits?"
- "Would adding emerging-market dividend ETFs improve Sharpe beyond the 3-stock EU core?"
- "Should we rotate tactical from breakout to momentum in strong bull phases?"
- "Can we extend position holding time (lower turnover) when VIX < 15 to reduce tax drag?"

### BEAR Regime

- "Can we hedge a 20% portfolio drawdown using structured products (collars/puts) at < 2% cost?"
- "Which defensive dividend sectors (utilities, pharma, consumer staples) have the best tax-loss harvesting candidates?"
- "If we reduce turbo exposure to 0% and add 10% to cash/hedges, does that prevent Phase 5→4 downgrade?"
- "Should we shift TacticalStrategy from trend-following to mean-reversion during bear markets?"

### SIDEWAYS Regime

- "Can we improve returns by selling covered calls (structured products) on 30% of core positions?"
- "Would a sector rotation between finance, healthcare, and energy beat static equal-weight allocation?"
- "Does low momentum in sideways markets make TacticalStrategy net negative? Should we disable it?"

### HIGH_VOL Regime

- "Should we cut position sizes by 30% when realized vol exceeds 25% annualized?"
- "Can we add a volatility-regime gate: only trade turbos if 60-day realized vol < 20%?"

---

## By Phase Transition

### Phase 3 → Phase 4 (Capital Acceleration)

- "What's the minimum Sharpe improvement (vs. baseline CoreStrategy) required to justify adding TacticalStrategy at 25% allocation?"
- "Can we gate Phase 4 entry with a new regime-filter: only if VIX analog < 20 AND rolling 60-day Sharpe > 1.5?"
- "Should max position count jump from 12 to 20 only after 3 consecutive months of sub-15% drawdown?"

### Phase 4 → Phase 5 (Wealth Preservation)

- "Should we rotate 10% of dividend core into dividend aristocrats (lower vol, tax drag) as drawdown protection?"
- "Can we deploy 5% to structured income products (coupons 6–8%) with no knockout risk?"
- "Would factor rotation (value → quality) reduce drawdown in the next bear phase?"

### Phase 5 → Phase 6 (Scale / Institutional)

- "Should we add a third strategy (Mean Reversion) to the ensemble, or will correlation with Tactical kill the benefit?"
- "Can we cut max drawdown from 20% to 15% by adding a 10% hedge overlay (VIX calls / inverse ETF)?"
- "Is a 4-month walk-forward window sufficient to validate Phase 6 multi-strategy? Or do we need 6+ months for regime diversity?"

---

## Tax-Motivated Questions

- "Which positions generate > 5% unrealized loss and qualify for tax-loss harvesting without violating wash-sale rules?"
- "Should we harvest losses in Q4 and reinvest in similar (but non-identical) dividend stocks in Q1?"
- "Does a rotation from high-yield (8% gross, 5.6% net) to lower-yield aristocrats (4% gross, 2.8% net) + capital gains actually improve after-tax returns over 3 years?"
- "In a bear phase, should we prioritize realized-loss harvesting (tax deferral) over portfolio optimization (return)?"

---

## Risk & Volatility Questions

- "If we tighten stop-loss from 12% to 8% on turbos, does drawdown drop enough to justify lower avg trade size?"
- "Can a portfolio-vol cap (e.g., max 18% annualized) prevent Phase 5→4 downgrades during regime transitions?"
- "Should single-asset concentration cap tighten from 25% (Phase 3) to 20% (Phase 5) to reduce tail risk?"
- "Does adding a daily loss circuit-breaker (kill switch trips if -3% in one day) improve or degrade Phase 5 returns?"

---

## Turbo & Structured Products Questions

- "For the next EU earnings season, which turbos offer best risk/reward? (Knockout distance vs. move capture)"
- "Can we improve turbo selector scoring from `0.35·KO + 0.25·leverage + 0.20·cost + 0.20·move` by adding macro regime filter?"
- "Should structured products be capped at 5% (vs. 10%) during bear phases to reduce concentration risk?"
- "In sideways regimes, do structured products (income-focused) outperform turbos (momentum-focused)?"

---

## Seasonality & Macro Questions

- "Do EU dividend stocks outperform in ex-date clusters (June, September)? Should we load positions before those windows?"
- "Does the Fed rate-cut cycle (macro calendar) correlate with turbo knockout frequency? Should we reduce leverage on rate-hike days?"
- "Do earnings seasons (Q1, Q2, Q3, Q4) systematically increase volatility enough to shrink position sizes?"

---

## Ensemble & Strategy Mix Questions

- "What's the optimal mix of CoreStrategy (70% stable) vs. TacticalStrategy (30% dynamic) for Phase 5, given 15% max drawdown constraint?"
- "Should we add a mean-reversion filter to TacticalStrategy to avoid trend-whipsaws in sideways regimes?"
- "In high-vol regimes, should we disable TacticalStrategy entirely and run CoreStrategy + hedges only?"
- "Can we improve EnsembleStrategy from equal-risk-contribution (Phase 6) to regime-weighted allocation (bull=60% tactical, bear=20% tactical)?"

---

## Walk-Forward & Backtest Validation Questions

- "Does the 2020–2021 bull run advantage TacticalStrategy unfairly? (Does WF pass with 2008–2009 or 2015–2016 bear sequences?)"
- "If we extend walk-forward from 2y train / 0.5y test to 3y train / 1y test, does CoreStrategy still pass Phase 5 hurdle?"
- "Is a 4-month walk-forward validation window sufficient for Phase 5, or does regime diversity require 6+ months?"
- "Should we require Phase 6 candidates to pass walk-forward on both bull AND bear regimes (not just one)?"

---

## Phase-Specific Operational Questions

### Phase 3 (Systematic)

- "Should we enforce a minimum win rate (60%) on TacticalStrategy before enabling it?"
- "Can we increase trades/month from 20 to 25 if Sharpe > 1.8 and drawdown < 18%?"

### Phase 5 (Wealth Preservation)

- "Should we add a quarterly allocation rebalance to lock in gains and reset risk?"
- "Can we deploy capital more gradually (10% at entry, then 20% after 2 months of stable returns) instead of 30% upfront?"
- "Should we enable tax-loss harvesting only in Q4, or continuously throughout the year?"

### Phase 6 (Scale / Institutional)

- "Should we require risk parity (equal contribution to portfolio vol) across CoreStrategy, TacticalStrategy, and hedges?"
- "Can we add a currency hedge overlay (EUR/USD) if non-EUR exposure exceeds 20%?"

---

## Key Pattern: Well-Formed vs. Hallucination-Prone

### ✅ Well-Formed Questions (Backtest-Resolvable)

- "Does TacticalStrategy + turbo overlay beat CoreStrategy-only during 2008–2009 bear, measured by Calmar ratio?"
- "Can we reduce Phase 5 drawdown from 20% to 15% by adding 10% hedge, without sacrificing > 1% Sharpe?"
- "In sideways regimes (VIX < 15), does sector rotation every 60 days improve Sharpe vs. equal-weight hold?"

### ❌ Hallucination-Prone Questions (Validator Gates Will Reject)

- "Can we achieve 4,000% annual returns by stacking turbos?" → **Bounds check fails** (no historical regime supports this)
- "Maybe we should try something; I'm not sure what." → **Falsifiability check fails** (no testable hypothesis)
- "Does our strategy outperform?" → **Metric alignment fails** (which metric? Sharpe, Calmar, net_after_tax?)
- "Should we run backtest on 1-week data?" → **Dataset sanity fails** (10-year strategy on 1 week is meaningless)

---

## Implementation Context (CR-002)

The validator gate (new for Phase 6) will check operator research questions and resulting Claude hypotheses against:

1. **Structural validation** — all required fields (claim, falsification criterion, test metric, date range)
2. **Parameter bounds** — e.g., turbo exposure in [0%, 30%], dividend yield in [2%, 10%], Sharpe in [0, 3]
3. **Falsifiability** — criterion is testable; rejects vague claims ("maybe outperforms")
4. **Metric alignment** — claim matches test metric (e.g., "higher Sharpe" needs risk-adjusted return)
5. **Dataset sanity** — window not obviously wrong (e.g., reject 1-week training on 10-year strategy)

If a hypothesis fails any gate, the validator returns `Err(reason_for_refinement)` and the operator is asked to reframe the question before backtest cycles are spent.

---

## Next Steps

1. **Operator review** — Validate that these question categories match real-world trading scenarios
2. **Add domain expertise** — Operators may add sector-specific, broker-specific, or deployment-specific questions
3. **Validator gate configuration** — Link question categories to parameter bounds in `config/validator_gates.yaml` (CR-002 scope)
4. **Feedback loop** — After Phase 6 live runs, capture actual operator questions asked and categorize them here

---

## References

- [SRS](SRS) — Requirements REQ_F_META_* (meta-optimization)
- [SDS](SDS) — Design spec for CR-002 hypothesis validation
- [FEATURE_PROPOSAL.md](../FEATURE_PROPOSAL.md) — CR-002 design clarification (validator layer pre-backtest)
- [CLAUDE.md](../CLAUDE.md) — Bounded autonomy rule and research question / hypothesis / backtest flow
