# Model Variants — One Methodology, Three Fidelity Tiers

A reviewer comparing the quantification tools in this portfolio will notice their ALE equations are not identical. **This is deliberate.** CRQ-F defines one canonical loss relationship; each tool implements it at the fidelity appropriate to its audience and purpose — teaching, operational triage, or production Monte Carlo. This page states the canonical equation and shows how each variant derives from it.

## The canonical equation

From [Phase 2](PHASES/phase-2-control-roi.md), the CRQ-F anchor is a three-factor Open-FAIR loss relationship:

```
ALE = Threat Event Frequency (TEF) × Vulnerability Probability × Loss Magnitude

ROSI = (Pre-Control ALE − Post-Control ALE) ÷ Annual Control Cost
```

Every variant below is this equation — simplified, extended, or re-expressed — never a different model.

## The variants

| Tier | Where | Equation | Relationship to canonical |
|---|---|---|---|
| **Teaching (2-factor)** | [`cyber-risk-quantification`](https://github.com/rafatyazdani/cyber-risk-quantification) notebooks + Streamlit | `ALE = TEF × Loss Magnitude`, controls applied by scaling TEF | Vulnerability Probability is folded into TEF to keep the explainer to two moving parts. Deliberately simplified for transparency; the trade-off is noted in-repo. |
| **Canonical (3-factor)** | [`excel-cyber-risk-models`](https://github.com/rafatyazdani/excel-cyber-risk-models) | `ALE = TEF × Vulnerability Probability × Loss Magnitude`, with Triangular / Beta / Lognormal distributions | The reference implementation — matches the anchor equation exactly. |
| **Operational (3-factor + explicit control term)** | [`security-issues-prioritization`](https://github.com/rafatyazdani/security-issues-prioritization) | `ALE = asset_value × threat_frequency × vulnerability_probability × (1 − control_effectiveness)` | The canonical 3 factors (asset_value = Loss Magnitude) with control effectiveness pulled out as an explicit multiplier for per-finding triage. |
| **Production (PERT Monte Carlo)** | [`CRQ-Dashboard`](https://github.com/rafatyazdani/CRQ-Dashboard) | `ALE = TEF × [VULN × (1 − DIFF)] × Loss Magnitude`, modified-PERT sampled | The fullest form: Vulnerability Probability is decomposed into susceptibility (VULN) × (1 − control difficulty/DIFF), the Open FAIR LEF decomposition, run as a Monte Carlo simulation rather than a point estimate. |

## How to read the differences

- **Factor count.** The 2-factor teaching model and the 3-factor canonical model differ only in whether Vulnerability Probability is shown explicitly or absorbed into TEF. Mathematically the teaching model is the canonical model with Vulnerability Probability held at 1.0 and compensated in the frequency term.
- **Control term.** The operational and production tiers surface control effectiveness as its own factor — `(1 − control_effectiveness)` or `(1 − DIFF)` — because their job is to compare *with-control vs. without-control* states (ROSI, triage). The teaching and canonical tiers apply controls inside the input values instead.
- **Point estimate vs. distribution.** The production tier replaces single values with sampled distributions (modified PERT), producing a loss-exceedance curve instead of one number. Same equation, evaluated thousands of times.

## Why tiering is the right design

A board explainer, a Monday-morning triage queue, and a consultant-operated client platform have different fidelity needs. Forcing all three to the same equation would either over-complicate the explainer or under-power the production tool. Anchoring them to one canonical relationship — and documenting the derivations here — gives the portfolio a single methodology with purpose-built implementations, which is exactly what CRQ-F's five-phase structure is meant to produce.

---

> Part of the **CRQ-F Framework** · see [README.md](README.md) and [Phase 2](PHASES/phase-2-control-roi.md).
> Built by Rafat Yazdani — CPA · CISSP · CISA · CCSK · AWS Certified.
