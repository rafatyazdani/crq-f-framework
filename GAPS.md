# The 12 Gaps in Cyber Risk Quantification

A market analysis of where cyber risk quantification practice structurally fails — and the methodology to close each gap. This is the "why the market needs this" companion to the [CRQ-F Framework](README.md).

The five-phase framework addresses the **core** of this list. This document widens the lens to **12 gaps across three tiers**, ordered by addressable opportunity rather than by phase sequence. See [gap-to-phase-map.md](gap-to-phase-map.md) for how these numbers relate to the framework's Phase 1–5 numbering (they intentionally differ).

| Tier | Gaps | Horizon | Character |
|---|---|---|---|
| **Tier 1 — Core methodology** | G1–G4 | Now | The dependency chain: calibrate → measure ROI → board it → bridge GRC to quant. |
| **Tier 2 — Adjacent advantage** | G5–G9 | 6–12 months | Standalone niches: dynamic models, cyber finance, cloud, identity, control decay. |
| **Tier 3 — Frontier / long game** | G10–G12 | 12–24 months | Highest intellectual moat: AI-augmented modeling, systems risk, practical velocity. |

---

## Tier 1 — Core methodology gaps

### G1 — Control ROI: from assertion to measurement
**Problem.** ROSI calculations use vendor-claimed effectiveness percentages, not org-specific pre/post telemetry. The math is rigorous; the inputs are marketing copy. No client can tell you what risk they actually purchased with their security budget.
**Solution.** Pre/Post ALE measurement — `(Pre-Control ALE − Post-Control ALE) ÷ Annual Control Cost` — using Phase 1 telemetry calibration as input. Produces a Control ROI Scorecard tied to org-specific data, not assumed effectiveness.
**Maps to:** CRQ-F Phase 2. *The highest-value, least-addressed gap in the market.*

### G2 — Input data: from industry benchmarks to org-specific telemetry
**Problem.** FAIR, ALE, and Monte Carlo are rigorous wrappers around assumed threat frequency, assumed vulnerability probability, and assumed loss magnitude. This produces false precision a CFO or auditor will see through immediately.
**Solution.** A telemetry-to-FAIR mapping layer: SIEM alert volume → TEF, pentest findings → vulnerability probability, BIA → loss magnitude, insurance loss runs → primary loss magnitude — with confidence scoring and refresh triggers per input.
**Maps to:** CRQ-F Phase 1. *The most defensible long-term moat.*

### G3 — Board output: from heat maps to a decision-ready risk P&L
**Problem.** Board risk reports are either too technical (control dashboards) or too abstract (RAG heat maps). Neither lets an audit committee answer *"Should we raise our insurance limit by $10M?"* or *"Is this $2M control investment better than accepting residual risk?"*
**Solution.** A one-page Board Risk P&L: expected annual loss (base/worst/best), top-3 risk drivers, control ROI summary, residual risk position, QoQ trend, and open risk decisions — structured as a CFO-readable financial instrument.
**Maps to:** CRQ-F Phase 5.

### G4 — GRC-to-quant bridge: compliance data as financial model input
**Problem.** GRC evidence — control-testing results, audit findings, exception logs, policy-violation rates — sits unused in Vanta, Hyperproof, and AuditBoard. It should be feeding financial risk models. It doesn't.
**Solution.** A GRC-to-quant translation methodology: control-testing failure rate → vulnerability probability; audit-finding severity → TEF modifier; policy-exception log → privilege-abuse frequency estimate. Requires a practitioner credible in both GRC and quantitative finance — a rare combination.
**Maps to:** CRQ-F Phase 4. *Defines CISO-level thinking vs. GRC-manager thinking.*

---

## Tier 2 — Adjacent advantage gaps

### G5 — Static vs. dynamic models: building a living risk instrument
**Problem.** Point-in-time CRQ reports are accurate on delivery day and increasingly fictional thereafter. A January model used for October budget decisions is historical fiction with charts.
**Solution.** A refresh-trigger architecture: defined triggers (new threat group, control deployment, M&A, insurance renewal, incident, regulatory change) mapped to specific model-update scope and timeline.
**Maps to:** CRQ-F Phase 3.

### G6 — Financial modeling for cyber: NPV, IRR, capital-allocation logic
**Problem.** Security investment decisions use payback period at best. No security team models IRR on a 3-year control investment, or uses NPV to compare accepting risk vs. purchasing additional insurance.
**Solution.** A cyber investment framework: NPV of control deployment, IRR comparison across initiatives, EBITDA sensitivity to a major incident, and valuation-impact modeling for PE/VC portfolio companies.
**Maps to:** extends Phase 2. *Directly leverages a CPA + security combination.*

### G7 — Cloud-native risk quantification: FAIR wasn't built for cloud
**Problem.** FAIR was designed for on-premises environments. Cloud introduces ephemeral infrastructure, identity-as-perimeter, and misconfiguration as the primary loss driver — none of which FAIR models cleanly.
**Solution.** A cloud-native CRQ model: misconfiguration probability by service type (S3, IAM, Lambda), identity-as-perimeter attack-surface quantification, API attack-frequency modeling, and a cloud-specific loss-magnitude taxonomy (data-egress cost, CSP SLA penalties, multi-tenant blast radius).
**Maps to:** extends Phase 1 + Phase 4.

### G8 — Identity risk quantification: the #1 attack vector with no financial model
**Problem.** Identity is the dominant attack surface, but current models treat it as a yes/no control category (MFA = yes/no) rather than a financial exposure. Privilege-escalation probability × lateral-movement depth × blast radius per compromised account is calculated nowhere.
**Solution.** An identity financial-risk model: credential-compromise frequency by role tier (standard/privileged/admin/service), lateral-movement probability given initial compromise, blast radius per tier in dollars, and SaaS identity-sprawl exposure tied to off-boarding lag.
**Maps to:** extends Phase 1 + Phase 4.

### G9 — Control decay: effectiveness as a time-decaying function
**Problem.** CRQ models assume controls are static. They degrade — IAM roles accumulate exceptions, patch cadence slips, config drift increases. Without a decay model, ROSI overstates residual risk reduction within 12–18 months.
**Solution.** Control decay curves: effectiveness as a function of time, operational maturity, staff turnover, and technology-change rate, with half-life estimates by control category and refresh triggers that recalculate ROSI when decay thresholds are crossed.
**Maps to:** CRQ-F Phase 2 (decay curves). *Implemented in [`cyber-roi-calculator`](https://github.com/rafatyazdani/cyber-roi-calculator).*

---

## Tier 3 — Frontier gaps

### G10 — AI-augmented risk modeling: AI as quantification engine, not chatbot
**Problem.** The manual effort in CRQ — translating qualitative inputs to quantitative estimates, generating FAIR distributions, building board narratives — is exactly what LLMs can automate. Most practitioners use AI for writing, not for modeling.
**Solution.** An AI-assisted CRQ workflow: LLM-generated FAIR distribution estimates from qualitative threat descriptions, automated narrative generation from model outputs, scenario simulation at scale, and anomaly detection in input drift — with human judgment retained at the critical translation layers.
**Maps to:** extends all phases. *Demonstrated in [`orion-evidence-engine`](https://github.com/rafatyazdani/orion-evidence-engine) and [`security-issues-prioritization`](https://github.com/rafatyazdani/security-issues-prioritization).*

### G11 — Cyber risk as a system: nonlinear, cascading, emergent exposures
**Problem.** Most CRQ is linear — one risk, one model, one output. Real cyber risk is interdependent. A ransomware attack on an OT system cascades to production, supply chain, regulatory reporting, insurance, and stock price; linear FAIR captures one node and misses the network effects.
**Solution.** A systems-based risk architecture: dependency mapping between scenarios, cascading-failure probability modeling, correlation between risk events (replacing the independence assumption), and Monte Carlo with scenario interdependencies as conditional probabilities.
**Maps to:** extends Phase 3 + Phase 4.

### G12 — Practical velocity: decision-ready models in under 90 minutes
**Problem.** Most CRQ content is academic. The gap between understanding FAIR conceptually and building a model a CFO will trust in 90 minutes is enormous and almost entirely unaddressed.
**Solution.** A rapid-quantification playbook: scenario-specific templates (ransomware, data breach, business email compromise, third-party failure) populated in 45–90 minutes from org-specific inputs, each with a worked example, key assumptions, and a CFO-ready output format.
**Maps to:** operationalizes all phases.

---

## The durable reason tools won't close these gaps

The tooling will improve — it always does. But the gaps that persist longest are **judgment gaps**: knowing which inputs to trust, how to frame residual risk for a specific board, when to recommend risk transfer vs. mitigation, and how to tell a coherent financial story from a messy threat landscape. GRC platforms optimize their reporting UX for compliance evidence, not executive decisions. Translating a specific organization's exposure into a specific financial decision is advisory work — and it is where a practitioner with security depth *and* financial fluency is irreplaceable.

---

**Built by Rafat Yazdani** — CPA · CISSP · CISA · CCSK · AWS Certified
Security Strategy & Cyber Risk Quantification — Accenture Security

> Methodology backbone: **CRQ-F Framework** — see [README.md](README.md).
> Portfolio overview: [github.com/rafatyazdani](https://github.com/rafatyazdani).
