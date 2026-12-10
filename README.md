# CRQ-F Framework — Cyber Risk Quantification (Financial)

> A five-phase methodology for turning cyber risk into board-ready financial decisions. Built for security leaders who need to translate technical risk into the language CFOs, audit committees, and boards already speak — expected loss, ROI, and residual risk appetite.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Methodology](https://img.shields.io/badge/Methodology-FAIR%20%7C%20Open%20FAIR-green)]()
[![Layer](https://img.shields.io/badge/Portfolio-Methodology%20backbone-8A2BE2)]()

**This repository is the methodology backbone of a larger portfolio.** Every tool in that portfolio — the quantification engines, the maturity scorers, the operations pipelines, the board dashboards — implements one or more phases of the framework defined here. If a repo's footer says *"Methodology backbone: CRQ-F Framework,"* this is the document it points to.

---

## The core problem

Most cyber risk quantification (CRQ) programs fail not because the math is wrong, but because **the inputs are invented, the outputs aren't connected to business decisions, and the tools were built for compliance teams rather than financial stakeholders.**

A Monte Carlo simulation run on assumed inputs doesn't quantify *your* risk. It quantifies what would happen if your environment looked like an industry average — which it doesn't. CRQ-F exists to close the distance between a mathematically rigorous model and a decision a board can actually make.

---

## The five structural gaps

CRQ-F is built to exploit five structural gaps in current CRQ practice. Each phase of the framework addresses one gap directly.

| Gap | The problem | Phase that addresses it |
|---|---|---|
| **G1 — Fabricated inputs** | Threat frequency, loss magnitude, and control effectiveness are pulled from industry benchmarks and vendor claims, not measured from your environment. Precise outputs from imprecise inputs is the definition of false confidence. | Phase 1 — Data Calibration |
| **G2 — Asserted control ROI** | ROSI uses vendor-claimed effectiveness percentages, not measured before/after risk movement. Almost no one can show what risk reduction a security budget actually purchased. | Phase 2 — Control ROI Measurement |
| **G3 — Static models, dynamic decisions** | A point-in-time report built on Q1 assumptions is used to make Q3 budget decisions. Accurate on delivery day, increasingly fictional thereafter. | Phase 3 — Dynamic Risk Register |
| **G4 — Manual technical↔financial translation** | MITRE ATT&CK, CIS Controls, NIST CSF, and FAIR operate as parallel vocabularies with no authoritative bridge to a financial output. The connection is human judgment, not software. | Phase 4 — Framework Translation |
| **G5 — Board output isn't decision-ready** | Heat maps and dense FAIR printouts can't answer *"should we raise the insurance limit by $10M?"* The missing format is a risk P&L. | Phase 5 — Board Risk P&L |

> **Note on gap numbering.** This framework numbers its five core gaps **G1–G5, aligned 1:1 with the five phases**. The companion [`GAPS.md`](GAPS.md) analysis expands the market view to **12 gaps reprioritized by commercial opportunity**, so its G-numbers differ. [`gap-to-phase-map.md`](gap-to-phase-map.md) reconciles the two numbering schemes explicitly — read it before cross-referencing gap numbers between documents.

---

## The five phases

```
  Phase 1          Phase 2           Phase 3            Phase 4             Phase 5
  CALIBRATE   →    MEASURE      →    SUSTAIN       →    TRANSLATE      →    REPORT
  Data             Control ROI       Dynamic Risk       Framework           Board
  Calibration      Measurement       Register           Translation         Risk P&L
  ───────────      ───────────       ───────────        ───────────         ───────────
  Org-specific     $ risk reduced    Living model       MITRE→CIS→NIST      One-page
  FAIR inputs      per $ invested    w/ refresh         →FAIR→ALE chain     risk P&L
  (closes G1)      (closes G2)       triggers (G3)      (closes G4)         (closes G5)
```

| Phase | Name | Core output | Gap addressed | Detail |
|---|---|---|---|---|
| **1** | Data Calibration | Org-specific input model | G1 — Fabricated inputs | [PHASES/phase-1-data-calibration.md](PHASES/phase-1-data-calibration.md) |
| **2** | Control ROI Measurement | Control effectiveness scorecard | G2 — Asserted ROI | [PHASES/phase-2-control-roi.md](PHASES/phase-2-control-roi.md) |
| **3** | Dynamic Risk Register | Living financial risk model | G3 — Static models | [PHASES/phase-3-dynamic-risk-register.md](PHASES/phase-3-dynamic-risk-register.md) |
| **4** | Framework Translation | Unified risk-to-finance map | G4 — Translation gap | [PHASES/phase-4-framework-translation.md](PHASES/phase-4-framework-translation.md) |
| **5** | Board Risk P&L | Executive risk dashboard | G5 — Board output | [PHASES/phase-5-board-risk-pnl.md](PHASES/phase-5-board-risk-pnl.md) |

### The anchor equation

Every quantification in CRQ-F reduces to one annualized loss expectancy (ALE) relationship, measured — not assumed — from org-specific data:

```
ALE = Threat Event Frequency (TEF) × Vulnerability Probability × Loss Magnitude

ROSI = (Pre-Control ALE − Post-Control ALE) ÷ Annual Control Cost
```

Different tools in the portfolio implement this at different fidelity — a 2-factor teaching version, the full 3-factor version above, and a PERT/Monte Carlo production version. That is deliberate tiering, not inconsistency; [`MODEL-VARIANTS.md`](MODEL-VARIANTS.md) reconciles all of them against this anchor.

---

## Phase summaries

### Phase 1 — Data Calibration *(closes G1)*
Replace assumption-sourced inputs with org-specific, telemetry-derived calibration data. SIEM/EDR alert volume → TEF; pentest findings → vulnerability probability; BIA and insurance loss runs → loss magnitude. Each input carries a confidence level and a refresh trigger, replacing *"industry benchmark assumed"* with *"derived from [specific internal source], last updated [date]."* → [full detail](PHASES/phase-1-data-calibration.md)

### Phase 2 — Control ROI Measurement *(closes G2)*
Build a pre/post control-effectiveness model that ties specific control implementations to measured changes in risk inputs, expressed as dollars of risk reduced per dollar invested. Replaces the standard (wrong) ROSI formula — which multiplies ALE by a vendor-claimed effectiveness percentage — with measured Pre-ALE minus Post-ALE. → [full detail](PHASES/phase-2-control-roi.md)

### Phase 3 — Dynamic Risk Register *(closes G3)*
Convert the model from a point-in-time report into a living financial instrument with a defined refresh cadence and explicit triggers (new threat group, control deployment, M&A, insurance renewal, incident, regulatory change). *You wouldn't update your financial model annually and present it quarterly as if nothing changed — your risk model shouldn't either.* → [full detail](PHASES/phase-3-dynamic-risk-register.md)

### Phase 4 — Framework Translation *(closes G4)*
Build the bridge no single tool provides: MITRE ATT&CK technique coverage → CIS Control status → NIST CSF function maturity → FAIR loss-event-frequency impact → financial risk estimate. The most intellectually complex phase, and the most defensible — because the mapping requires sector and business-context judgment at every layer. → [full detail](PHASES/phase-4-framework-translation.md)

### Phase 5 — Board Risk P&L *(closes G5)*
Design a one-page report a board can act on without a security background: expected annual loss (base/worst/best), top-3 risk drivers, control ROI summary, residual risk position, quarter-over-quarter trend, and open risk decisions requiring board input. A financial instrument, not a security dashboard. → [full detail](PHASES/phase-5-board-risk-pnl.md)

---

## How this framework is applied in the portfolio

CRQ-F is not just a document — it is implemented across a working portfolio of tools. Each maps to the phase(s) it operationalizes:

| CRQ-F Phase | Implemented by |
|---|---|
| Phase 1 — Data Calibration | [`cyber-risk-quantification`](https://github.com/rafatyazdani/cyber-risk-quantification) · [`maturity-scoring-engine`](https://github.com/rafatyazdani/maturity-scoring-engine) · [`orion-evidence-engine`](https://github.com/rafatyazdani/orion-evidence-engine) |
| Phase 2 — Control ROI | [`cyber-roi-calculator`](https://github.com/rafatyazdani/cyber-roi-calculator) · [`excel-cyber-risk-models`](https://github.com/rafatyazdani/excel-cyber-risk-models) |
| Phase 3 — Dynamic Risk Register | [`security-risk-register`](https://github.com/rafatyazdani/security-risk-register) |
| Phase 4 — Framework Translation (gap G4: GRC→Quant) | [`security-issues-prioritization`](https://github.com/rafatyazdani/security-issues-prioritization) · [`compliance-copilot`](https://github.com/rafatyazdani/compliance-copilot) |
| Phase 5 — Board Risk P&L | [`cyber-risk-dashboard`](https://github.com/rafatyazdani/cyber-risk-dashboard) · [`fintech-security-dashboard`](https://github.com/rafatyazdani/fintech-security-dashboard) · [`CRQ-Dashboard`](https://github.com/rafatyazdani/CRQ-Dashboard) |

The production consulting platform that runs the full framework end-to-end is [`CRQ-Dashboard`](https://github.com/rafatyazdani/CRQ-Dashboard).

---

## Thought-leadership series

Each phase maps to one flagship article challenging a widely held assumption in CRQ practice. These are the public narrations of the methodology:

| Phase | Article angle |
|---|---|
| 1 | *"Your FAIR model is lying to you — here's what the inputs should actually look like."* |
| 2 | *"ROSI is the most abused metric in security. Here's how to calculate it without lying."* |
| 3 | *"Why your CISO's risk report is already outdated before it reaches the board."* |
| 4 | *"Why NIST CSF scores don't predict financial loss — and what to use instead."* |
| 5 | *"The one-page board risk report format that actually drives decisions."* |

---

## A final note: methodology vs. tooling

The five gaps here will not be closed by the next generation of GRC tools. They are **judgment gaps** — knowing which inputs to trust, how to frame residual risk for a specific board, when to recommend risk transfer vs. mitigation, and how to tell a coherent financial story from a messy threat landscape. Tools will keep improving at the compliance layer: dashboards, evidence collection, control mapping. But translating a specific organization's specific threat exposure into a specific financial decision is advisory work — and it is undersupplied.

---

## License

Apache 2.0 — free to use, adapt, and deploy in commercial contexts with attribution.

---

**Built by Rafat Yazdani** — CPA · CISSP · CISA · CCSK · AWS Certified
Security Strategy & Cyber Risk Quantification — Accenture Security

> This repository **is** the CRQ-F methodology backbone referenced by every other repo in the portfolio.
> Portfolio overview: [github.com/rafatyazdani](https://github.com/rafatyazdani) — Methodology · Quantification math · Consulting products · Governance & maturity · Operations · Board output.
