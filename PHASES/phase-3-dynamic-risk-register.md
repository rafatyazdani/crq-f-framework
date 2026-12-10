# Phase 3 — Dynamic Risk Register

> **Closes Gap G3 — Static models.** Convert the model from a point-in-time report into a living financial instrument.

[← Phase 2](phase-2-control-roi.md) · Back to [framework](../README.md) · Next: [Phase 4 →](phase-4-framework-translation.md)

---

## Objective

A point-in-time CRQ engagement produces a deliverable that is accurate on the day it is presented and increasingly fictional thereafter. Phase 3 establishes a structured refresh cadence with defined triggers that update financial risk inputs when material changes occur — converting CRQ from a report into an ongoing risk-management system.

> *You wouldn't update your financial model annually and present it quarterly as if nothing changed. Your risk model should operate the same way.*

## Refresh trigger architecture

| Trigger category | Specific trigger | Model input affected | Response |
|---|---|---|---|
| Threat landscape | New ransomware group targeting sector | TEF — increase frequency | Refresh within 5 business days |
| Control change | Security tool deployed / removed | Vulnerability probability, TEF modifier | Refresh within 2 weeks of go-live |
| Asset change | New SaaS app, cloud workload, M&A | Asset inventory, BIA, loss magnitude | Refresh within 30 days |
| Incident | Security incident (internal or peer) | TEF calibration, loss magnitude | Immediate refresh post-incident |
| Insurance renewal | Cyber policy renewal cycle | All inputs — underwriter-quality review | Refresh 60 days before renewal |
| Regulatory change | New disclosure rule, sector mandate | Secondary loss magnitude (fines) | Refresh within 30 days of effective date |
| Board / audit cycle | Quarterly board risk report due | Full model review + narrative update | Standing refresh — 2 weeks prior |

## From project to living instrument

```
   STATIC (today)                      DYNAMIC (CRQ-F Phase 3)
   ─────────────                       ───────────────────────
   Annual/quarterly report       →     Continuously maintained model
   Accurate on delivery day      →     Accurate on decision day
   Updated on a calendar         →     Updated on triggers
   Project engagement            →     Retained advisory relationship
```

The refresh-trigger framework is what makes the model trustworthy at the moment a decision is actually made — not just on the day it was delivered. It is implemented operationally in the [`security-risk-register`](https://github.com/rafatyazdani/security-risk-register) workflow, where findings and their financial scoring are maintained on a monthly board cadence.

---

> Part of the **CRQ-F Framework** · [gap-to-phase map](../gap-to-phase-map.md) · Built by Rafat Yazdani — CPA · CISSP · CISA · CCSK · AWS Certified
