# Phase 2 — Control ROI Measurement

> **Closes Gap G2 — Asserted ROI.** Prove security spend works by tying specific controls to *measured* changes in risk, in dollars.

[← Phase 1](phase-1-data-calibration.md) · Back to [framework](../README.md) · Next: [Phase 3 →](phase-3-dynamic-risk-register.md)

---

## Objective

This is the highest-value, least-addressed gap in the market. Every CISO defends budget using *projected* risk reduction. Almost none can show *measured* risk reduction after deployment. Phase 2 builds a pre/post control-effectiveness model that ties control implementations to measured changes in the Phase 1 calibrated inputs, expressed as dollars of risk reduced per dollar invested.

## The ROSI calculation — done correctly

```
✗  STANDARD (WRONG) FORMULA
   ROSI = (ALE × Vendor-Claimed Effectiveness %) ÷ Control Cost
   Problem: effectiveness % is assumed from vendor whitepapers or NIST
   control mappings — never measured in your environment.

✓  CORRECTED FORMULA
   ROSI = (Pre-Control ALE − Post-Control ALE) ÷ Annual Control Cost
   where ALE = Observed TEF × Vulnerability Probability × Loss Magnitude
   using org-specific Phase 1 data, measured before AND after deployment.
```

The difference is epistemic: the wrong formula multiplies a real number by a marketing number; the corrected formula subtracts two measured states.

## Control ROI Scorecard (illustrative structure)

The figures below are illustrative only — the methodology for deriving Pre/Post ALE comes from the [Phase 1](phase-1-data-calibration.md) calibration output.

| Control | Annual cost | Pre-ALE | Post-ALE | Risk reduction | ROSI | Payback |
|---|---|---|---|---|---|---|
| MFA (all users) | $48K | $1.2M | $720K | $480K | 10.0x | 5.2 wks |
| EDR platform | $180K | $2.8M | $1.4M | $1.4M | 7.8x | 6.7 wks |
| Vuln mgmt (continuous) | $96K | $3.1M | $2.0M | $1.1M | 11.5x | 4.5 wks |
| Email security (advanced) | $60K | $900K | $540K | $360K | 6.0x | 8.7 wks |
| PAM solution | $120K | $2.2M | $1.1M | $1.1M | 9.2x | 5.6 wks |

## Control decay (Gap G9)

Controls do not hold their deployment-day effectiveness. IAM roles accumulate exceptions, patch cadence slips, config drift increases. Without a decay model, ROSI overstates residual risk reduction within 12–18 months. Phase 2 therefore models effectiveness as a **time-decaying function** with half-life estimates by control category (technical controls decay slower than process controls), and recalculates ROSI when decay thresholds are crossed.

> This decay model is implemented in [`cyber-roi-calculator`](https://github.com/rafatyazdani/cyber-roi-calculator), which ranks controls by ROSI with per-control exponential decay curves.

---

> Part of the **CRQ-F Framework** · [gap-to-phase map](../gap-to-phase-map.md) · Built by Rafat Yazdani — CPA · CISSP · CISA · CCSK · AWS Certified
