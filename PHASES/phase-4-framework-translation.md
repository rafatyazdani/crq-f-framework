# Phase 4 — Framework Translation

> **Closes Gap G4 — The translation gap.** Build the bridge between technical control frameworks and a financial output that no single tool provides.

[← Phase 3](phase-3-dynamic-risk-register.md) · Back to [framework](../README.md) · Next: [Phase 5 →](phase-5-board-risk-pnl.md)

---

## Objective

The market has NIST CSF, MITRE ATT&CK, FAIR, and ISO 27005 all operating as parallel vocabularies with no authoritative bridge between them. This is the most intellectually complex gap — and the most defensible, because the mapping requires sector and business-context judgment at every layer. Phase 4 builds a unified translation layer connecting technique coverage all the way through to a financial risk-reduction estimate.

## The translation architecture

```
  Layer 1          Layer 2          Layer 3          Layer 4          Layer 5
  THREAT      →    CONTROL     →    MATURITY    →    RISK        →    FINANCIAL
  MITRE            CIS              NIST CSF         FAIR             ALE / VaR
  ATT&CK           Controls v8      2.0
  ──────           ──────           ──────           ──────           ──────
  Which            Which controls   Function-level   How gaps         Expected
  attacks are      address which    maturity by      translate to     loss range
  plausible vs.    techniques       I/P/D/R/R        loss-event        ($) the CFO
  blocked                           domains          frequency         can act on
```

| Layer | Framework | Output | Connects to |
|---|---|---|---|
| 1 — Threat | MITRE ATT&CK | Technique coverage heatmap | Which attacks are plausible vs. blocked |
| 2 — Control | CIS Controls v8 | Implementation Group status | Which controls address which techniques |
| 3 — Maturity | NIST CSF 2.0 | Function-level maturity score | Which domains are Identify/Protect/Detect/Respond/Recover |
| 4 — Risk | FAIR | TEF + Vulnerability Probability inputs | How control gaps translate to loss-event frequency |
| 5 — Financial | ALE / VaR | Expected loss range ($) | What the CFO and board need to act |

## The GRC-to-quant bridge

A practical corollary of Phase 4: GRC evidence that already exists — control-testing results, audit findings, exception logs, policy-violation rates — should feed the financial model but almost never does. The translation rules:

- control-testing **failure rate** → vulnerability probability
- audit-finding **severity** → TEF modifier
- policy-**exception** log → privilege-abuse frequency estimate

This bridge is implemented in the operations layer: [`security-issues-prioritization`](https://github.com/rafatyazdani/security-issues-prioritization) (findings → dollar-ranked backlog) and [`compliance-copilot`](https://github.com/rafatyazdani/compliance-copilot) (regulatory findings → structured remediation inputs).

## Why tools can't automate this

The mapping requires judgment at each layer — threat relevance to your sector, control implementation depth vs. paper compliance, asset-criticality weighting, and business context for loss magnitude. This is precisely where a practitioner with security depth **and** financial fluency is irreplaceable.

---

> Part of the **CRQ-F Framework** · [gap-to-phase map](../gap-to-phase-map.md) · Built by Rafat Yazdani — CPA · CISSP · CISA · CCSK · AWS Certified
