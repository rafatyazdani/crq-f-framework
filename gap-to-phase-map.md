# Gap-to-Phase Mapping

Two documents in this repository number gaps differently, on purpose. This page reconciles them so a gap number is never ambiguous.

- **[README.md](README.md)** defines the **five core framework gaps (G1–G5)**, numbered **1:1 with the five phases**. This is the canonical methodology view.
- **[GAPS.md](GAPS.md)** is a broader **12-gap market analysis** that reprioritizes gaps by commercial opportunity into Tiers 1–3. Its G-numbers are ordered by addressable opportunity, **not** by phase sequence — so its G1 is not the framework's G1.

If you only need the methodology, use the framework numbering (G1–G5 = Phase 1–5). The table below is for anyone cross-referencing the two documents or a repo footer.

## Canonical mapping

| CRQ-F Phase | Framework gap (README) | Gaps Master gap(s) (GAPS.md) | Theme |
|---|---|---|---|
| **Phase 1 — Data Calibration** | G1 — Fabricated inputs | **G2** — Input data: benchmarks → org telemetry | Measured inputs |
| **Phase 2 — Control ROI Measurement** | G2 — Asserted ROI | **G1** + **G9** — Control ROI (+ control decay over time) | Measured ROI |
| **Phase 3 — Dynamic Risk Register** | G3 — Static models | **G5** — Static vs. dynamic (living instrument) | Living model |
| **Phase 4 — Framework Translation** | G4 — Translation gap | **G4** — GRC-to-quant bridge | Technical↔financial |
| **Phase 5 — Board Risk P&L** | G5 — Board output | **G3** — Board output → risk P&L | Decision-ready output |

### Why G1 and G2 appear swapped between the documents

In the **framework**, the logical sequence starts with inputs (you must calibrate before you can measure ROI), so **G1 = inputs, G2 = ROI**. In the **Gaps Master**, gaps are ordered by near-term commercial leverage, where control-ROI work is the highest-value opener, so **G1 = ROI, G2 = inputs**. Same two gaps, reversed ranking. The themes are identical; only the ordinal differs.

## Repo footer references

Some portfolio repos cite a gap number in their footer. Those citations use the **Gaps Master (GAPS.md) numbering**:

- `security-issues-prioritization` and `compliance-copilot` cite **G4 — GRC-to-Quant Bridge** → Phase 4 (Framework Translation).
- `cyber-roi-calculator` cites control-decay work → **G9** → Phase 2 (Control ROI Measurement).

## Tier 2 / Tier 3 gaps (no dedicated phase)

Gaps **G6–G12** in GAPS.md are *adjacent advantage* and *frontier* opportunities that extend the five-phase core rather than sitting inside it (e.g., cloud-native CRQ, identity risk quantification, AI-augmented modeling, systems/cascading risk). They are documented in [GAPS.md](GAPS.md) and surface in the portfolio as specialized tools rather than core phases.
