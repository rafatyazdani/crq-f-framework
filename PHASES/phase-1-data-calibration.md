# Phase 1 — Data Calibration

> **Closes Gap G1 — Fabricated inputs.** Replace assumption-sourced model inputs with org-specific, telemetry-derived calibration data.

[← Back to framework](../README.md) · Next: [Phase 2 — Control ROI →](phase-2-control-roi.md)

---

## Objective

Most organizations plug industry averages into FAIR because they have no process for translating their own security telemetry into financial model inputs. Phase 1 builds that process — producing org-specific calibration data for threat event frequency, vulnerability exposure, and loss magnitude.

```
  Internal telemetry                 Calibration logic              FAIR input
  ──────────────────                 ─────────────────              ──────────
  SIEM / EDR alerts        ───►   frequency by category     ───►   TEF
  Pentest findings         ───►   exposure per asset class  ───►   Vulnerability Probability
  Patch SLA compliance     ───►   days-exposed window       ───►   Contact-frequency modifier
  Access-review exceptions ───►   privilege-abuse rate      ───►   Threat Capability
  Insurance loss runs      ───►   historical loss size      ───►   Primary Loss Magnitude
  Business impact analysis ───►   revenue-at-risk           ───►   Secondary Loss Magnitude
```

## Input sources → financial model inputs

| Data source | What it informs | FAIR model input |
|---|---|---|
| SIEM / EDR alert volume (90-day) | Threat event frequency by category | TEF (Threat Event Frequency) |
| Pentest findings (last 2 cycles) | Vulnerability exposure per asset class | Vulnerability Probability |
| Patch SLA compliance rate | Days-exposed window per critical CVE | Contact-frequency modifier |
| Access-review exception log | Insider / privilege-abuse rate | Threat Capability estimate |
| Cyber insurance loss runs (if available) | Actual historical loss magnitude | Primary Loss Magnitude |
| Business impact analysis (BIA) | Revenue-at-risk per system/process | Secondary Loss Magnitude |
| Third-party breach data (RiskRecon/FICO) | Vendor-driven loss frequency | TEF for supply-chain scenarios |

## Deliverable: Input Calibration Template

For each risk scenario, capture a five-part calibration record:

1. **Source telemetry data point** — the specific internal signal
2. **Calibration logic** — how that signal maps to a model input
3. **Derived FAIR input** — the resulting value
4. **Confidence level** — Low / Medium / High
5. **Refresh trigger** — the event that invalidates this value (see [Phase 3](phase-3-dynamic-risk-register.md))

This replaces *"industry benchmark assumed"* with *"derived from [specific internal source], last updated [date], refresh trigger: [event]."*

## Why this is the foundation

Every later phase depends on Phase 1. Control ROI (Phase 2) measures movement in these calibrated inputs; the dynamic register (Phase 3) refreshes them on trigger; the board P&L (Phase 5) reports the loss figures they produce. Skip calibration and the entire model inherits the false precision it was meant to eliminate.

---

> Part of the **CRQ-F Framework** · [gap-to-phase map](../gap-to-phase-map.md) · Built by Rafat Yazdani — CPA · CISSP · CISA · CCSK · AWS Certified
