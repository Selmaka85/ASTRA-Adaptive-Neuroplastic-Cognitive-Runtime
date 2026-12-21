# Curiosity-to-Volition and BecomingConstitution: Bounded Initiative and Identity

**Author:** Teodor Cătălin Bîtica  
**Original period:** 2026-06 – 2026-08-01  
**Document status:** Architecture proposal (June 2026), with dated implementation record through 2026-08-01  
**Editorial edition:** 1.5.0-draft  
**License:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. Motivation

The problem I wanted to address was not how to add a simulated personality to an agent, nor how to make it act without constraints. It was how to explain why a system might initiate an investigation without being instructed to do so at that moment, while remaining accountable to a stable set of governing conditions.

In an adaptive agent, an inconsistency between the current situation and an internal representation can act as a knowledge gap. If the discrepancy is relevant, persistent and unresolved, the system may have reason to investigate. Information obtained from the investigation can in turn change the representations on which subsequent decisions depend. The proposed Curiosity-to-Volition architecture joins that process to a separate, foundational constitution.

I refer to this combination as bounded agency. The intended outcome is neither metaphysical free will nor demonstrated consciousness. It is a functional process whose dependence on state, memory, relevance and governance can be investigated. Curiosity, active learning, prediction error and ethical governance all have substantial research traditions; this note describes the particular synthesis proposed for A.S.T.R.A., not a claim to have invented the underlying fields.

## 2. Three complementary roles

| Component | Question |
|---|---|
| Elastic Graph Network (EGN) | What does the agent represent internally, and where is representation insufficient? |
| Curiosity-to-Volition | When does a discrepancy justify further investigation or a limited initiative? |
| BecomingConstitution | What must remain invariant while the adaptive representations change? |

These roles address different parts of the same process. An internal representation without an investigative mechanism may remain passive. Initiative without an evidential representation has little basis for judgment. Plasticity without constraints may undermine the system's stable behavioral commitments.

## 3. From a knowledge gap to initiative

The human starting analogy was the child who encounters an unfamiliar animal and gradually distinguishes recurring characteristics from irrelevant details. A provisional interpretation is revised as further observations become available. The analogy does not imply that the artificial graph learns in the same way as a biological brain.

The earlier curiosity note described stimulus, predisposition, variation, memory and internal state as contributors to curiosity. In the EGN proposal the graph serves as an internal semantic representation in which unfamiliar or inconsistent input can be identified as an anomaly. A provisional representation can remain transient, receive reinforcement when justified, or decay if evidence does not sustain it.

The historical conceptual sequence is:

```text
Stimulus → graph activation → knowledge gap / anomaly
→ curiosity → exploration proposal
→ provisional representation → consolidation or decay
→ adaptive identity evidence → initiative evaluation
→ constitutional gate → authorized response → feedback
```

This is a functional map, not a guarantee that every anomaly merits action. Nor does an update to adaptive identity evidence entail modification of the foundational constitution.

## 4. Heuristic scores

The 2026 conceptual model proposed two additive scores. The named quantities are intended as evaluated features; the formula itself does not supply their units, normalization, weights or calibration.

```text
curiosity_score =
  novelty
+ prediction_error
+ distance_from_known_clusters
+ pattern_recurrence
+ goal_relevance
+ identity_relevance
- redundancy
- risk
- cost
- stress_penalty
```

```text
initiative_score =
  curiosity_score
+ expected_value
+ urgency
+ memory_resonance
+ goal_alignment
- user_disruption
- uncertainty_penalty
- action_risk
```

The purpose of the separate scores is to distinguish the evaluation of a discrepancy from the evaluation of whether a response is justified. A novelty signal alone is insufficient. The conceptual use of the word *deterministic* concerns the evaluated decision rule under specified inputs, state and configuration. It does not imply that an entire LLM-based runtime is deterministic.

## 5. Constitutional evaluation and levels

The historical design places constitutional evaluation before an initiative is emitted, including observations and proposals, not merely before execution. The initiative level is therefore not permission in itself.

| Score range (conceptual thresholds) | Level | Intended response class |
|---|---:|---|
| Below T0 | 0 | No initiative emitted |
| T0–T1 | 1 | Mention an observation |
| T1–T2 | 2 | Propose a follow-up |
| T2–T3 | 3 | Authorized read-only investigation |
| T3–T4 | 4 | Authorized, limited and reversible change |
| T4 or above | 5 | Seek explicit approval for a substantial change |

A score must not authorize an activity that would otherwise exceed the agent's permission. The gate may block or cap output. Threshold selection was intended to be calibrated rather than inferred from this illustrative table. A typical low-level proposal might identify a missing website task and ask whether the user wants it addressed; it would not itself perform an unapproved change.

## 6. BecomingConstitution: the formative nucleus

The Romanian metaphor that motivated the constitution is *cei șapte ani de acasă*, literally “the seven years at home,” an expression for the formative education a child receives before entering a wider social world. The analogy suggests that an adaptive system can acquire new skills and representations without having its foundational behavioral commitments subject to the same plasticity.

I also compared this nucleus to a computer's BIOS. The analogy is limited: a BIOS does not contain a moral character, but illustrates an underlying set of conditions that remains distinct from ordinary application-level changes. In the proposed runtime, BecomingConstitution and FrozenBIOS delineate that stable layer from adaptable state.

This is an engineering expression of a compatibilist intuition: the existence of constraints does not preclude a meaningful range of choices inside those constraints. It does not resolve the philosophical issue of freedom. Constitutional AI is a relevant comparison because both approaches concern principles that influence model behavior. The distinction proposed here is an explicit, runtime-level gate separate from the adaptive knowledge substrate. That distinction is architectural, not a comparative performance claim.

## 7. Meaningful convergence

A graph can grow without becoming more useful. A recurring internal structure may record a genuine relationship, a redundant association or a persistent error. I therefore proposed that consolidation be evaluated in relation to recurrence, prediction, contradiction, useful reuse, feedback and decay.

The initial concept-stability heuristic was:

```text
concept_stability =
  recurrence_count
+ successful_predictions
+ useful_actions
+ cross_context_reuse
+ user_validation
- contradiction_count
- correction_count
- decay_pressure
```

The underlying question is whether accumulated structures have a demonstrable contribution to the system's task performance and consistency. A score exceeding a proposed threshold is not, by itself, proof that the structure is valid. The design distinguished provisional concepts from retained concepts and envisaged decay or pruning for those that failed its consolidation criteria.

Relevant neighboring directions in the original document were Schmidhuber's compression-progress ideas, Pathak and colleagues' prediction-error-based intrinsic motivation (ICM), predictive processing/free-energy approaches associated with Friston, Hawkins's hierarchical temporal memory and Constitutional AI. The present architecture is a combination of ideas motivated by those areas and by the existing A.S.T.R.A. framework; no comparative experiments with these approaches are reported here.

## 8. Historical implementation record and qualification

The following entries transcribe the substance of the original June–August 2026 status tables. They are claims about that implementation snapshot, not a current inspection of the private runtime.

| Surface | Reported module / evidence | Qualified historical status |
|---|---|---|
| Curiosity and anomaly detection | `CuriosityEngine`, `anomaly_detector.py`, `PredictionErrorEngine` | Implemented components; end-to-end path only partial |
| Semantic graph and Hebbian links | `egn_graph.py`, `DNEngine` | Implemented components |
| Gap to provisional representation | `CognitiveUniversalMapper`, `concept_stability.py` | Partial; concept-stability component reported implemented |
| Foundation | `becoming_constitution.py`, `frozen_bios.py` | Implemented according to record; lived calibration open |
| Initiative levels and constitutional output | `initiative_engine.py`, `constitutional_output_gate.py` | Runtime gate and telemetry reported; scope/default of chat emission varies across dated entries |
| Unified volition | `VolitionFacade`, `WillEngine`, FrozenBIOS | Reported bounded live path in 2026-07-02 note |
| Shadow events and memory atlas | `shadow_event_log.py`, `memory_atlas.py`, `atlas_synonyms.py`, `sliding_window.py` | Reported components; lived calibration open |
| Exploration feedback and graph promotion | `exploration_feedback.py`, `graph_promotion_gate.py`, `stage3_readiness.py` | Reported July implementation; feedback ephemeral in calibration; report is not the runtime resolver |
| Graph arbitration | `graph_arbiter_mode.py`, `arbiter_kernel.py` | Shadow/canary/live wiring reported; fallback retained |
| Insight bridge | `insight_bridge_detector.py`, `learn_commit_to_egn` | Reported July implementation |
| Semantic function seeding | `skill_graph.py`, `skill_proposal_engine.py` | Thin v1–v3 path: proposal, in-memory stub, AST/compile evaluation; no install |
| Self-model revision | `self_model_revision_gate.py`, `identity_delta_engine.py` | Reported with explicit human approval and rollback |
| Protocol A calibration | `calibration_harness_v0.py` | 17/17 PASS reported in June and maintained in July |

The source note references `tests/test_horizon_ab_modules.py` and the implementation chronology as supporting material. These artifacts are not included in this public repository. The coexistence of “live bounded” and “partial” descriptions in the source reflects different implementation surfaces and snapshots; it should not be turned into an assertion that continuous unsupervised initiative or architectural self-extension was validated. Shadow observation, calibrated limits, risk and cost assessment, controlled consolidation and human approval for significant changes remain essential in the described design.

## 9. Research conclusion

The proposed contribution is the organization of a knowledge-gap process, adaptive internal representation, bounded initiative and a foundational constitution into one functional relationship. The relevant research question is whether that relationship changes measurable behavior while preserving the intended constraints. A complete architecture diagram or a passing component test is insufficient evidence of this effect.

The [digital neurogenesis and EGN v2 note](Digital_Neurogenesis_EGN_v2.md), [stability note](Astra_Stability_Waves_S0_S3_Path_A_Note.md) and [runtime synthesis](../../04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) develop the related mechanisms.
