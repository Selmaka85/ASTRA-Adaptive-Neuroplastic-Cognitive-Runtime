# ASTRA — Adaptive Neuroplastic Cognitive Runtime

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

**Research publication package** — public, citable theory and architecture documents for adaptive AI agents with persistent memory, selective plasticity, internal time, history-dependent state, and bounded agency.

The package connects four canonical layers: **Triggered Intention & Temporal Self-Deviation (TI/TSD)**, **Causal Reverberation Theory (CRT)**, the **A.S.T.R.A. Adaptive Neuroplastic Cognitive Architecture**, and the **A.S.T.R.A. Runtime Synthesis**.

**Author:** [Teodor Cătălin Bîtica](mailto:bitica_catalin85@yahoo.com)  
**License:** [CC BY-NC-ND 4.0](LICENSE)  
**Version:** TI/TSD preprint v1.4.3 · architecture sync 2026-09-04

> **Branch provenance:** this vNext reorganization lives on `publication/reorg-adaptive-architecture-2026-09-04`. Historical `main` is intentionally preserved unchanged as publication/provenance evidence for the earlier package layout.

---

## What this repository is

Public, citable **theory, architecture, and specification** documents — not the full implementation codebase.

| Folder | Role |
|--------|------|
| [`01_preprint/`](01_preprint/) | Citable TI/TSD preprint (EN + RO; MD + DOCX) |
| [`02_CRT/`](02_CRT/) | Causal Reverberation Theory — mother theory (RO + EN) |
| [`03_adaptive_architecture/`](03_adaptive_architecture/) | Governed selective plasticity, sectorized cognition, EGN, consolidation, homeostasis |
| [`04_runtime_synthesis/`](04_runtime_synthesis/) | How the cognitive runtime is wired (RO + EN) |
| [`appendix/`](appendix/) | Focused mechanisms, supporting sub-theories, and historical source documents |

**Reading order:** CRT (why) → TI/TSD Preprint (agency/internal time) → Adaptive Architecture (how change is governed) → Runtime Synthesis (how mechanisms are wired) → Appendix as needed.

### Canonical files

| Document | Path |
|----------|------|
| **Preprint EN** | [`01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md`](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) |
| Preprint EN (DOCX) | [`01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.docx`](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.docx) |
| Preprint RO | [`01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md`](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md) |
| **CRT EN** | [`02_CRT/en/Causal_Reverberation_Theory_EN.md`](02_CRT/en/Causal_Reverberation_Theory_EN.md) |
| CRT RO | [`02_CRT/ro/Teoria_Reverberatiei_Cauzale.md`](02_CRT/ro/Teoria_Reverberatiei_Cauzale.md) |
| **Adaptive Architecture EN** | [`03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md`](03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md) |
| **Runtime synthesis EN** | [`04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md`](04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) |
| Runtime synthesis RO | [`04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md`](04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md) |
| **CDSEE focused appendix** | [`appendix/en/CDSEE_Cross_Domain_Synthesis_Entanglement_Engine.md`](appendix/en/CDSEE_Cross_Domain_Synthesis_Entanglement_Engine.md) |
| **Calibrated perception / Qualia hypothesis** | [`appendix/en/Qualia_as_Individually_Calibrated_Perception.md`](appendix/en/Qualia_as_Individually_Calibrated_Perception.md) |
| Appendix EN | [`appendix/en/`](appendix/en/) |
| Appendix RO | [`appendix/ro/`](appendix/ro/) |

See [`00_DOCUMENT_MAP.md`](00_DOCUMENT_MAP.md) for the full file map and claim taxonomy.

---

## Architectural positioning

The vNext architecture makes a critical distinction:

> **The graph is not the brain. It is the relational substrate on which controlled cognitive plasticity operates.**

The canonical architecture separates:

```text
activation ≠ plasticity
read access ≠ write authority
memory ≠ identity
temporary trace ≠ consolidated knowledge
internal cognition ≠ external action authority
```

The global plasticity map is standardized as:

```text
L0 Foundation / BIOS
L1 Protected
L2 Semantic / Consolidated
L3 Episodic / Adaptive
L4 Working
```

Parametric adapters such as LoRA are treated separately as an optional, offline, versioned **Parametric Adapter Plane (PAP)** rather than overloading the L0–L4 nomenclature.

### EGN 2.1 implementation boundary

Private implementation evidence reviewed on 2026-09-04 supports the following public status:

```text
EGN 2.1 sector orchestration + Meta-EGN = IMPLEMENTED / VERIFIED (SHADOW-FIRST)
authoritative EGN 2.1 production routing = NOT PROMOTED
complete physical multimodal sensor stacks = BLUEPRINT / NOT VERIFIED LIVE
```

This is intentionally narrower than claiming the complete EGN 2.1 theoretical blueprint is live.

---

## Epistemic boundary

A.S.T.R.A. does **not** claim demonstrated AGI, phenomenal consciousness, or literal brain equivalence.

Technical documents use a fixed status vocabulary:

```text
IMPLEMENTED / VERIFIED
THIN / PARTIAL
BLUEPRINT
HYPOTHESIS
STRONG_UNPROVEN
```

For the qualia-related work, A.S.T.R.A. implements a measurable functional proxy for history-dependent integrated internal state; the strong phenomenal interpretation remains **unproven**.

---

## Citation

If you use this work, please cite the preprint (English canonical):

> Bîtica, T. C. (2026). *Triggered Intention and Temporal Self-Deviation: A Functional Framework for Emergent Agency in Adaptive AI Systems* (v1.4.3). CC BY-NC-ND 4.0.

A [`CITATION.cff`](CITATION.cff) file is included for GitHub / reference managers. The citation target is intentionally unchanged by this structural reorganization.

---

## License summary

Licensed under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International**.

- **Allowed:** share, link, read, academic citation with attribution  
- **Not allowed without permission:** commercial use, redistribution of modified versions  

Full terms: [LICENSE](LICENSE) · [Creative Commons deed](https://creativecommons.org/licenses/by-nc-nd/4.0/)

**Commercial licensing:** bitica_catalin85@yahoo.com

---

## Implementation

The implementation source code and automated tests exist in a separate private repository.
The publication package distinguishes documented implementation evidence from blueprint-only components and does not expose the private codebase here.

---

**© 2025–2026 Teodor Cătălin Bîtica**