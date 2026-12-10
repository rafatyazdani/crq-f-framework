# Phase 5 — Board Risk P&L

> **Closes Gap G5 — Board output isn't decision-ready.** Convert all prior analysis into a one-page format a board can act on without a security background.

[← Phase 4](phase-4-framework-translation.md) · Back to [framework](../README.md)

---

## Objective

A board-ready risk report today is typically a heat map (useless for capital allocation) or a dense FAIR printout (uninterpretable by a non-technical board member). Neither answers *"should we increase our cyber insurance limit by $10M?"* or *"is this $2M control investment justified vs. accepting the residual risk?"* Phase 5 designs the missing format: a one-page risk **P&L** — concise, financially framed, action-oriented.

## Board Risk P&L — format specification

| Section | Content | Format | Decision it enables |
|---|---|---|---|
| Risk exposure summary | Total expected annual loss (base / worst / best) | 3 numbers + trend arrow | Is our cyber risk within appetite? |
| Top risk drivers | 3 scenarios driving >70% of expected loss | Scenario + $ exposure + status | Where to focus mitigation |
| Control ROI summary | Security spend vs. risk reduction generated | $ invested → $ reduced → ROSI | Is the budget well-allocated? |
| Residual risk position | Risk remaining after all controls | $ residual + % of gross exposure | Should we transfer more to insurance? |
| Quarter-over-quarter trend | Change in expected loss vs. prior quarter | $ delta + primary driver | Is our risk improving or deteriorating? |
| Open risk decisions | Accept / transfer / mitigate items needing board input | Item + $ exposure + recommended action | Which risks need board approval? |

## The five numbers every CISO should know cold

When walking into any board or audit-committee meeting:

1. **Aggregate ALE** — total annualized expected loss across all material risks
2. **Top risk ALE** — the single largest risk by expected financial impact
3. **Security budget as % of IT spend** — benchmark: 8–15% for most sectors
4. **ROSI on proposed investments** — the financial justification for the ask
5. **MTTR** — mean time to remediate critical vulnerabilities (operational health)

## Worked example — ROSI framing a board understands

| Input | Value |
|---|---|
| ALE before control | $2,400,000 |
| Control effectiveness (measured risk reduction) | 65% |
| ALE after control | $840,000 |
| Risk reduction value | $1,560,000 |
| Control annualized cost | $180,000 |
| **ROSI** | **767%** |
| **Net value** | **$1,380,000** |

> This phase is realized in the board-output layer: [`cyber-risk-dashboard`](https://github.com/rafatyazdani/cyber-risk-dashboard) (industry-agnostic board view), [`fintech-security-dashboard`](https://github.com/rafatyazdani/fintech-security-dashboard) (segment-specialized, DORA-aware), and the production [`CRQ-Dashboard`](https://github.com/rafatyazdani/CRQ-Dashboard).

---

> Part of the **CRQ-F Framework** · [gap-to-phase map](../gap-to-phase-map.md) · Built by Rafat Yazdani — CPA · CISSP · CISA · CCSK · AWS Certified
