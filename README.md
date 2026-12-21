# ASTRA — Adaptive Neuroplastic Cognitive Runtime

### A research framework for experience-dependent artificial agency

**Author:** Teodor Cătălin Bîtica  
**Publication status:** Editorial candidate v1.5.0-draft; not peer-reviewed  
**Implementation evidence snapshots:** 1 August 2026 (original corpus); 4 September 2026 (architecture companion)  
**License:** [CC BY-NC-ND 4.0](LICENSE)

## The research question

What would it take for an artificial agent's previous experience to become a cause of its future decisions, rather than simply another piece of text available to its language model?

ASTRA investigates that question through a model-independent cognitive runtime: a foundation model embedded in a system with persistent memory, internal regulatory state, a reference self-model, and mechanisms for evaluating and selectively consolidating experience. The motivating proposition is that **experience modifies the structure that filters the future**. If a change survives the immediate interaction and demonstrably changes later behaviour, it can become part of an agent's functional history.

This collection develops four complementary accounts of that proposition. Causal Reverberation Theory describes the underlying relationship between experience, plasticity and continuity. Triggered Intention and Temporal Self-Deviation propose functional mechanisms for action selection and an internal measure of accumulated discrepancy. The Adaptive Neuroplastic Cognitive Architecture describes the governance of persistent change: plasticity, sectors, routing and consolidation. The runtime synthesis then connects the theory and architecture to the reported implementation and its experimental boundaries.

## The manuscripts

| Work | Contribution | English | Romanian |
|---|---|---|---|
| **Causal Reverberation Theory (CRT)** | The theoretical foundation: how antecedent experience may acquire lasting causal influence through a plastic system. | [Read](02_CRT/en/Causal_Reverberation_Theory_EN.md) | [Citește](02_CRT/ro/Teoria_Reverberatiei_Cauzale.md) |
| **Triggered Intention and Temporal Self-Deviation (TI/TSD)** | The primary preprint: a functional account of intention, an internal discrepancy accumulator, and the testable prediction of history-dependent divergence. | [Read](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) | [Citește](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md) |
| **Adaptive Neuroplastic Cognitive Architecture** | The policy and architecture of selective plasticity, sectorized memory, consolidation and stability. | [Read](03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md) | English edition only |
| **Adaptive Cognitive Runtime Synthesis** | The architectural companion: memory, plasticity, regulatory feedback, continuity, evaluation, and the boundaries of the proposed runtime. | [Read](04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) | [Citește](04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md) |

For a first reading, begin with the preprint. For the development of the theoretical argument, begin with CRT and then read the preprint. The architecture companion is the bridge from theory to policy; the runtime synthesis is intended for readers who want to understand how those mechanisms relate to the reported software implementation.

The preprint is also available as a Word document in [English](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.docx) and [Romanian](01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.docx). The [document map](00_DOCUMENT_MAP.md) identifies the supporting essays, conceptual models and historical specifications.

## What is established, and what is not

The project is an experimental research programme, not a declaration that artificial general intelligence or artificial consciousness has been achieved. The publication distinguishes three progressively stronger questions:

1. **Architectural integration:** are the specified components connected and do they behave according to their contracts?
2. **Causal contribution:** does a controlled change to experience or memory produce a measurable and attributable change in subsequent behaviour?
3. **Generality:** does the architecture improve performance across unfamiliar tasks and over long horizons, beyond appropriate baselines at comparable resources?

The previously reported implementation snapshot records internal software tests and partial integration. Those records are not independently reproduced here; passing a unit or integration test does not by itself answer the second or third question. The proposed twin-divergence study is meant to test history dependence, not to certify consciousness or general intelligence.

Terms such as *digital qualia*, *self*, and *volition* are used in operationally defined senses when discussing the runtime. Earlier philosophical essays also use metaphysical and quantum-inspired imagery; those passages preserve the conceptual origins of the research and should not be read as experimental conclusions about physics, consciousness or moral universals.

## Scope and reproducibility

This repository contains the public research manuscripts and supporting notes. It does not contain the full private implementation, its datasets, or its executable validation suite. The technical and mathematical examples are explanatory illustrations or historical specifications, not an independently reproducible implementation. The underlying evidence dates remain unchanged: the original collection reflects the 1 August 2026 implementation snapshot; the architecture companion and two focused essays incorporate the separately documented 4 September 2026 publication branch. Neither is a new verification of the current runtime.

See the [revision notes](REVISION_NOTES.md) for changes to this candidate and the remaining publication checks.

## Citation

The prior publication snapshot identifies the English preprint as version 1.4.3 (2026). Until the candidate is approved and released, cite the version actually consulted; do not cite the draft as a completed or peer-reviewed publication.

> Bîtica, T. C. (2026). *Triggered Intention and Temporal Self-Deviation: A Functional Framework for Emergent Agency in Adaptive AI Systems*. Version 1.5.0-draft (editorial candidate).

Machine-readable metadata: [CITATION.cff](CITATION.cff).

## Rights and contact

Copyright © 2025–2026 Teodor Cătălin Bîtica. The publication is distributed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/). Commercial use and redistribution of adaptations require separate permission from the copyright holder. The licence and ownership notices remain unchanged.

Correspondence and licensing: [bitica_catalin85@yahoo.com](mailto:bitica_catalin85@yahoo.com).
