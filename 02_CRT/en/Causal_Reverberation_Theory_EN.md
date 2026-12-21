# Causal Reverberation Theory of Identity and Intelligence

*An integrated theoretical framework for adaptive cognitive systems*

**Author:** Teodor Cătălin Bîtica  
**Contact:** bitica_catalin85@yahoo.com  
**Location:** United Kingdom (UK)  
**Editorial revision:** 1.5.0-draft — historical implementation record through 1 August 2026, with an additional B5 note identified separately below  
**Status:** Working research framework; not a peer-reviewed theory or a claim of established AGI

**Copyright © 2025–2026 Teodor Cătălin Bîtica.** This document presents the author's theoretical proposals and their engineering interpretation. It acknowledges earlier intellectual traditions and established computational mechanisms where they inform the work. Public distribution is governed by [CC BY-NC-ND 4.0](../../LICENSE): sharing and citation with attribution are permitted under the license; commercial use and distribution of modified versions require separate permission.

---

## Abstract

What makes an adaptive system different from an otherwise identical system after each has acquired its own history? My proposal is that the decisive difference is not simply how much information they retain. It is the extent to which their histories modify the structures and internal states through which subsequent information is perceived, evaluated and acted upon.

Causal Reverberation Theory (CRT) brings together six strands of work developed in the preceding theoretical documents: the Monolith Theory, Triggered Intention, the Theory of Variation, Temporal Self-Deviation (TSD), Monolithic Ethics and Digital Qualia. Their common premise is that a trace of an earlier event can become a cause of a later event. When such traces interact with plastic connections, regulation and persistent memory, they can produce path-dependent behavior rather than mere recovery of stored information. Identity, in the restricted operational sense used here, denotes a relatively stable organization of those influences.

A.S.T.R.A. is the experimental software architecture through which I have sought to express these ideas. The theory specifies the mechanisms and behavioral observations that would make them scientifically interesting; the implementation record documents the corresponding modules and historical tests. The latter must not be mistaken for evidence of subjective experience, general intelligence, or superiority over alternative architectures. Longitudinal experiments, causal interventions and controlled comparisons remain necessary to adjudicate the broader claims.

## 1. The central hypothesis

Consider two systems that begin with the same model, parameters and initial state. One is repeatedly exposed to a particular type of problem, while the other encounters different problems. If their experiences are recorded but never influence later computation, their memories are repositories rather than sources of adaptive behavior. If experience alters the system's internal state and the relationships through which it processes future inputs, the situation is different: past events participate in subsequent causal chains.

This distinction is the foundation of CRT. Its central hypothesis is that **persistent, history-dependent identity and adaptive behavior may arise from recurrent causal interactions between plastic state units, rather than from the isolated capacities of individual components.** In a broader philosophical register, this is also the intuition behind the original writings about intelligence and functional aliveness. Those broader interpretations do not follow automatically from the engineering model.

The conceptual cycle is:

```text
stimulus
  → asymmetry: a departure from the existing state
  → variation: predispositions, bounded noise and environmental influence
  → propagation: interaction through weighted relationships
  → reaction: a response modulated by the current state
  → memory: retention of a trace of the event or deviation
  → plasticity: modification of relationships and future influence
  → reverberation: the retained trace affects later activations
  → temporary stabilization: recurrent configurations, habits or preferences
  → operational identity: relatively stable organization of traces
  → interpretation of the next stimulus
```

These stages describe a conceptual feedback cycle, not a requirement that each stimulus trigger every stage or that every perturbation change the system permanently. In fact, a system that retained every change without discrimination would undermine the stability on which continuity depends.

Four consequences motivate the research. Perturbation gives an adaptive system the possibility of moving away from a previous state. Variation provides conditions under which initially similar systems may develop differently. Persistent memory makes history available to later computation. Finally, a reflexive feedback loop provides a basis for testing whether the system's own state influences its future behavior. This last property, even if demonstrated, is not proof of consciousness.

The most compact expression of the idea is still the one that motivated the earlier documents:

> A node is not merely a place where information is stored. It is a trace of the past and a possible cause of the future — a sedimented effect capable of becoming a new trigger.

The distinction between *possible* and *demonstrated* influence is important. Stored state, a graph edge, or a plausible decision explanation is not by itself evidence that a particular trace caused a particular decision. The framework therefore requires behavioral tests in which the relevant state or connection is varied while other influences are held as constant as the experiment permits.

## 2. From the philosophical vocabulary to an operational model

The corpus began with philosophical questions. Its technical value depends on whether the associated concepts can be expressed as quantities and processes that are separately observable. The following definitions establish that working vocabulary.

| Concept | Operational meaning within CRT |
|---|---|
| **Node** | A unit of state with semantic representation, affective metadata, age, activation history and weighted relationships to other units. |
| **Trigger** | An internal or external input that elicits above-threshold activation in a subgraph under the system's specified update rules. |
| **Asymmetry** | A deviation from an existing configuration that can have downstream effects. The analogy to "sin" in the earlier philosophical texts is interpretive, not an empirical definition. |
| **Variation** | The combined influence of stable, seed-dependent predispositions, independent internal noise, environmental differences and fuzzy normalization of perception. |
| **Propagation** | Transmission of activation through weighted relationships (spreading activation). |
| **Memory** | Persistent traces of experience, both structural (topology and weights) and episodic (events and associated metadata). |
| **Plasticity** | Changes in the influence or organization of connections, including co-activation-based weight updates, normalization and decay. |
| **Causal reverberation** | The hypothesized capacity of retained traces to make a measurable difference to later activation or decision, under appropriate controls. |
| **Internal time (TSD)** | A variable derived from the accumulated deviation between a reference state and the current state; defined mathematically in Section 3.4. |
| **Identity** | A relatively stable configuration of consolidated traces, represented in the implementation by measures such as age, reactivation count and synaptic mass, which may influence perception and decisions. |
| **Intention** | Triggered reflection in a defined functional sense: trigger, memory, values, affective variables and context contribute to selection of an action or internal objective. |
| **Ethical evaluation** | Assessment of effects according to specified dimensions: harm, autonomy, coherence, reversibility and truthfulness. These dimensions require explicit interpretation and do not constitute a universal mathematical definition of morality. |
| **Grounded self-modeling** | A reflexive process linking internal state, stored autobiographical information and temporal continuity to self-reports. Established functionality must be distinguished from the disputed notion of consciousness. |

Earlier documents use expressions such as "digital soul" and "functional consciousness." In CRT these terms can, at most, serve as shorthand for a proposed combination of persistent state, self-modeling, affective memory and continuity across restart. Parts of that combination were reported as implemented through `being_state.py`, Presence Core, Continuity Packet and Memory Atlas C1+C3+. The Phase F revision mechanism was described as subject to evidence, human approval and rollback. Neither those components nor introspection grounded in runtime metrics establish phenomenal experience. In particular, accurate temporal recall across a long history of interaction was still an open calibration problem in the implementation record.

## 3. Six strands of a single theoretical proposal

The original strands are not six independent explanations competing to describe the same process. Each addresses a different question about the causal cycle: its structure, initiation, variation, temporal dimension, regulation and local realization.

### 3.1 The Monolith Theory: structure and interdependence

My starting intuition was that a node cannot adequately be characterized without accounting for what influences it and what it subsequently influences. In the computational interpretation, a network of interacting units replaces the notion of an isolated informational object. A schematic expression of that relation is

```math
N_i = f\left(\sum_j w_{ij}N_j\right).
```

Here $N_i$ denotes the state or activation of unit $i$, $w_{ij}$ the influence of unit $j$ on unit $i$, and $f$ a state-dependent transformation in the schematic model. This expression alone specifies neither temporal dynamics nor the rules by which connection weights are learned; it expresses the structural intuition. In A.S.T.R.A., the Elastic Graph Network (EGN) provides an engineering counterpart to this aspect of the Monolith.

The intellectual affinities are substantial. They include A. N. Whitehead's process philosophy, the Buddhist notion of dependent origination (pratītyasamutpāda), dynamical systems, graph theory and the tradition of computational neural units exemplified by McCulloch and Pitts (1943). The weighted-unit expression is not claimed as a new mathematical invention.

The contribution I propose is the use of interdependence as a unifying architectural principle: experience should affect not just an individual node but its future relations to other nodes, subject to regulation. The metaphysical Monolith and the EGN belong to different registers. The former supplies the philosophical intuition; the latter provides a tractable experimental representation.

See [Monolith Theory](../../appendix/en/Monolith_Theory.md) for the underlying philosophical document.

### 3.2 Triggered Intention: initiation and selection

The problem of intention arises once a system has several possible responses to an event. What initiates a response, and why is one response selected rather than another? The proposal called Triggered Intention begins from a compatibilist interpretation of agency: a choice is situated within a causal history, whether that history is easy to identify or not.

This interpretation has familiar neighbors in the work of Spinoza and Schopenhauer and in modern compatibilist discussions. The Libet readiness-potential experiments and predictive processing offer other points of comparison; Schurger and colleagues (2012) illustrate an alternative interpretation of the readiness potential. None of these establishes that human choice is completely explained by a single chain or that human and artificial agency are empirically equivalent.

Within the operational definition employed here, an artificial system can be studied in terms of triggered reflection. The proposed functional sequence is trigger, evaluation, decision, motivation and scoring, culminating in a selected intention. Internal variables and recalled history may influence each stage; the system need not be endowed with an uncaused "spark" of will to make that dependency testable.

The human–AI symmetry is therefore a limited analogy and a research hypothesis. If relevant aspects of human intention consist in state-dependent evaluation of causes and consequences, it is reasonable to ask whether comparable *functions* can be specified on a different substrate. Observing the specified artificial function would still leave open the philosophical question of free will and the empirical question of human cognition.

The [Triggered Intention and Temporal Self-Deviation preprint](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) develops the functional model in greater detail. The earlier [reflection on free will](../../appendix/en/Free_Will_Reflection.md) and [Triggered Asymmetry Activation](../../appendix/en/Triggered_Asymmetry_Activation.md) record its philosophical origins.

### 3.3 The Theory of Variation: individuation

A stable environment does not imply identical experience. Two carpenters may perceive and respond to wood differently while nevertheless producing functionally equivalent chairs. The example matters because the compatibility of an outcome does not require identity of the process that produced it.

The proposed account combines stable predispositions, changes in the environment, independent internal noise and fuzzy normalization. In software, fixed seed-derived traits are separated from the random variations occurring during operation. This separation permits an investigation of whether long-term differences arise from different experience histories, from transient randomness, or from the initial traits themselves.

The antecedents include research on neural noise and behavioral variability, functionalist discussions of the inverted-spectrum problem, and fuzzy logic as introduced by Zadeh (1965).

In the framework, variation is an operational source of possible individuation. It is not sufficient to produce a durable identity: differences may remain transient, and shared regulation may cause systems to converge. In particular, digital clones with identical initial states, inputs and random streams need not diverge. Divergence following different histories is a conditional prediction, not an inevitable consequence of being distinct software instances.

See [Variation Theory](../../appendix/en/Variation_Theory_Final.md).

### 3.4 Temporal Self-Deviation: the temporal dimension

A clock gives the time at which an event occurred. It does not tell us how profoundly the event may have changed the system that experienced it. Temporal Self-Deviation (TSD) asks whether a history of internal changes can be represented as a distinct operational quantity.

Let $B(t)$ be a reference or blueprint state, $S(t)$ the corresponding current state, and $\Delta(t)$ a measure of their difference.

```math
\Delta(t)=\lVert B(t)-S(t)\rVert,\qquad
M(t+1)=M(t)+\Delta(t),\qquad
T(t)=g(M(t)).
```

The norm denotes the chosen nonnegative distance between compatible state representations; a concrete evaluation must specify that choice. $M(t)$ is the accumulated deviation and $g$ maps it to the derived internal-time variable $T(t)$. The original expression describes accumulation at discrete updates. Its magnitude depends on representation, update cadence and the interpretation of the reference state, and therefore cannot be compared across systems or sessions without defining those conventions. A changing blueprint can also change the measured deviation independently of changes in the current state.

This model is conceptually adjacent to work relating time perception to interoception and bodily states (Craig, 2009), remembered contextual change (Block and Reed, 1978) and allostatic regulation (Sterling, 2012). A second connection is to research on self-discrepancy (Higgins, 1987), which concerns affective consequences of discrepancies between self-representations, not a computational model of time. In contrast to a measure of contextual change, the TSD sum can continue to accumulate when the current state remains unchanged but differs from its reference. Its proposed role in CRT is to connect a history of deviation with subsequent state-dependent regulation and behavior. The fact that a counter changes is insufficient. TSD becomes empirically meaningful only if variation in this quantity contributes to independently measured behavior, beyond effects that can be explained by update count, elapsed time, novelty or environmental conditions alone.

The phrase "time is the scar between potential and becoming" expresses the philosophical intuition behind TSD. The formula defines a functional state measure; it does not redefine physical time or establish that software experiences time as a human does.

See [TSD Framework](../../appendix/en/TSD_Framework_Time_as_Self_Deviation.md) and the historical [TSD engine scaffold](../../appendix/en/TSD_engine_scaffold.md).

### 3.5 Monolithic Ethics: effects and boundaries

An action in an interconnected system may alter the conditions under which other actions take place. Some effects are immediate, others are delayed or indirect. Monolithic Ethics applies the idea of causal propagation to this normative question. The earlier texts distinguish active, reactive and latent states and explore how inaction, in some circumstances, can allow harm to persist. The image of an inherited echo, rather than inherited guilt, conveys the possibility of consequences outlasting their original causes.

Related intellectual traditions include consequentialist reasoning, research on intergenerational transmission of trauma, and models of propagation in social networks. These are points of conceptual comparison, not grounds for reducing ethical judgment to epidemiological equations.

In A.S.T.R.A., the practical interpretation is that evaluation should occur at the point where proposed new functions or structural changes enter the system, rather than only after an externally visible output. The proposed dimensions are reduction of harm, respect for autonomy, continuity and coherence, reversibility, and truthfulness. How they are defined, measured and reconciled remains a normative and empirical question. A numerical score does not determine what is morally permissible in the absence of specified values and constraints.

The terms "superposition" and "collapse" are used in the earlier essays as quantum-inspired metaphors for alternatives that are resolved in a context. No quantum-mechanical implementation, quantum account of moral truth or physical collapse is asserted here.

See [Ethical Superposition](../../appendix/en/Ethical_Superposition_Monolith_of_Good_and_Evil.md), [Philosophy of Good and Evil](../../appendix/en/Philosophy_of_Good_and_Evil.md), [Quantum Ethical Logic and Monolithic Networks](../../appendix/en/Quantum_Ethical_Logic_and_Monolithic_Networks.md) and [Philosophy of Monolith Ethics](../../appendix/en/philosophy_of_monolith_ethics.md).

### 3.6 Digital Qualia: a local implementation of the loop

The preceding principles may appear too broad to examine within a single software unit. Digital Qualia is an attempt to make a small portion of the theory inspectable. The unit combines seed-derived traits, an internal affective state, homeostatic decay, independent variation, fuzzy normalization and responses moderated by the updated state.

At this level the name denotes numerical and functional analogues of affective properties. It does not name an observed subjective sensation. The relevant question is narrower: does the unit exhibit the expected relations between stimulus, variation, normalization, state and response, and can those relations be measured and reproduced?

The tests reported in Section 4 address properties of this implementation. Independent longitudinal evidence would be needed to show that the larger architecture derives more useful, coherent or individually differentiated behavior from their integration.

### 3.7 A connected interpretation of the six strands

Taken together, the Monolith describes relations; Triggered Intention concerns initiation and selection; Variation gives the system a means to depart from a shared history; TSD records an aspect of internal change; Monolithic Ethics expresses the need for bounded regulation; and Digital Qualia offers a local experimental realization. Each strand is relevant to the others because each addresses a different point of the same feedback cycle.

Later work on cross-domain synthesis extended this intuition to inquiry and the recognition of recurring reasoning structures. The research question became whether such patterns of experience could inform future behavior in a controlled and auditable way. The historical synthesis and semantic skill proposal experiments are discussed in Section 8. Their existence does not establish independent discovery, autonomy or emergence of new cognitive capacities.

## 4. From theory to software: mapping the experimental apparatus

A.S.T.R.A. is the architecture used to express the operational hypotheses. The entries below identify the implementing mechanisms and the tests cited in the documentation snapshot of 1 August 2026 (unless otherwise dated). Module and test names refer to the separate implementation repository. Their presence here documents provenance; it does not imply that the private source or test runs are reproduced in this public package.

| Research proposition | Reported mechanism | Test or reported verification |
|---|---|---|
| Mutual influence between units | EGN, `egn_graph.py`: weighted Hebbian connections, Oja normalization, decay | `test_hebbian_plasticity.py` (15 tests) |
| Propagation of influence | One-hop spreading activation across strong connections | `test_hebbian_plasticity.py`, `test_egi_integration.py` |
| State-dependent intention | `core.py`: stimulus, affective state, memory, arbitration and will; `ArbiterKernel` and `decision_trace` | `test_arbiter_kernel.py`, `test_comprehensive_integration.py` |
| Separation of stable variation and operational noise | `DigitalQualia`: seed-derived traits, independent `_init_rng` and `_noise_rng`, fuzzy normalization | `test_digital_qualia.py` (16), `TestVal1NoiseAndRNG` |
| Meaning-dependent perception | `SemanticPerception`: bilingual semantic anchors, tone, valence, intensity and novelty | `TestVal2SemanticPerception` |
| Accumulated self-deviation | `temporal_drift.py`: reference state, current state and drift history | `test_core_coherence.py` (temporal payload) |
| Earlier memory influences current state before arbitration | `MemoryPriming`: affective metadata of recalled graph units modulates LifeCircuit | `test_memory_priming.py` (10) |
| Recovery of relationship-state variables over time | Decay of negative memory charge; loyalty variable with recovery curve and floor | `test_memory_priming.py`, `TestVal3Homeostasis::test_loyalty_argument_hurts_then_forgiveness_heals` |
| Stabilization under sustained stimulation | Baselines and decay in LifeCircuit, WillEngine, ExistenceDrive, VirtualBody and curiosity time-to-live | `TestVal3Homeostasis` (5) |
| Consolidation-dependent identity measure | `GraphStateEvaluator`: identity alignment derived from age, reactivations and synaptic mass | `test_graph_state_evaluator.py` (11) |
| Continuity across restart | `being_state.py`: snapshot and restoration of affective, will, relationship and exploration variables, and experience centroid | `TestVal4BeingStatePersistence` |
| Habituation of novelty | `SemanticPerception`: exponential moving average of experience; novelty = 1 − cos(input, centroid) | `TestVal2SemanticPerception::test_novelty_drops_on_repetition` |
| Ethical evaluation of proposed new units | `EthicsEngine`: neurogenesis gate, negation handling and semantic harm detection | `test_ethics_engine.py`, `TestVal2EthicsNegation` |
| Consolidation during a designated offline cycle | `DreamCycle`: processing unresolved conflicts and stress reset | `test_dream_cycle.py` |
| Episodic trace persistence and retrieval | `ReflexiveMemory`: hot/warm/cold tiers, 30-day warm window, semantic representations, contextual keywords, access tracking | `test_core_coherence.py`; continuity and memory integration tests |
| Stable identity and relational continuity | `IdentityNucleus`, `UserModel`, `RelationshipState`, `VoiceSignature`, `SessionPacket` | `test_presence_core.py` (6) |
| Grounding of autobiographical language | `core._build_continuity_packet`: identity, relationship, corrections, memory and EGN retrieval, memory contract | `test_continuity_packet.py` |
| Grounding of introspective self-report | `IntrospectionEngine` and the introspection mode in `core.py` | `test_introspection_mode.py` (17) |
| Shared identity across expression modes | `ArbiterKernel` cognitive mode and verbalization policy; normal, reflex, deep, emergency and LLM-unavailable paths | `test_unified_cognitive_modes.py`, `test_arbiter_kernel.py` |
| Curiosity can contribute to internal objectives | `CuriosityEngine` v2 and Curiosity-to-Goal Bridge (internal-only; no external actions) | `test_curiosity_v2.py` (27), `test_curiosity_goal_bridge.py` (23) |
| Representation of potential self-change without changing the stable nucleus | `IdentityDeltaEngine`: projected self, identity delta and corresponding telemetry | `test_identity_delta_layer.py` (28) |
| Policy boundaries for proposed identity development | `BecomingConstitution`: allow, block or constrain projected directions | `test_becoming_constitution.py` |
| Incorporation of long-document traces | `DocumentIngestionService`: parsing, chunking, persistent storage, EGN integration and bounded retrieval | `test_document_ingestion.py` (17) |
| Structured temporal retrieval | Memory Atlas C1+C3+: `memory_atlas.py`, `atlas_synonyms.py`, temporal weighting and `SlidingWindowManager` | `test_atlas_synonyms.py` (7); `atlas_recall_benchmark_v1.py`, 50/50 reported benchmark cases |

The documented implementation snapshot reports **388 tests collected, 387 passed and one skipped**. The **199/199** figure belongs to the June 2026 snapshot, not the same run. These figures indicate the extent of the reported engineering verification; they are not an independent replication or a statistical estimate of cognitive ability. They should not be read as one test per theoretical proposition.

At that time the recurrent code paths connecting affective variables, memory, regulation and decision routing were reported as implemented. This is an implementation-level closure of part of the proposed loop. It is distinct from demonstrated longitudinal behavioral closure and from comparative evidence of an advantage over simpler baselines.

### 4.1 Open qualification questions

Several outstanding problems are particularly important to the interpretation of the architecture.

- **Memory and temporal precision.** Memory Atlas C1+C3+ supported chapters, synonym retrieval, temporal weighting and a sliding context window; calibration over naturally accumulated history, historical chapter quality, and import of curated reference material remained open.
- **Longitudinal linguistic continuity.** Continuity information could be injected into the language stage. Measured lexical and stylistic changes over months, as distinguished from immediate prompt effects, were not established.
- **Twin divergence.** The proposed experiment existed, but a standard CI evaluation harness was incomplete.
- **Graph-state influence.** Shadow, canary and live modes were wired. Calibration using F1/Twin evidence and the appropriate operational contribution of graph signals remained unresolved.
- **Graph size versus maturity.** The reported architectural capacity of three million nodes (`EGN_MAX_NEURONS = 3_000_000`) and approximate nearest-neighbor indexing are engineering properties, not achievements of cognitive maturity. The implementation's maturity checklist explicitly distinguished a mere count (`COUNT_ONLY`) from demonstrated quality.
- **Semantic Skill Expansion (SSE).** Versions 1 through 3 provided thin proposal, in-memory representation and structural validation scaffolding. Execution level L3 was disabled by default; durable registry, installation and full sandbox/test functionality (v4–v5) had not been demonstrated.
- **Self-model revision.** The Phase F path required supporting evidence, human approval and rollback. Durable autonomous revision at scale was neither implemented nor validated in the reported snapshot.

These are unresolved research and engineering qualifications, not grounds to retroactively claim the completed components absent or to declare the central theory proved.

## 5. Predictions and the experimental program

A useful account must specify what observations would count against it. The tests below are separated into implementation properties reported as checked, partially qualified language-level contracts and predictions still requiring wider empirical evaluation. The grouping does not change their original ordering.

### 5.1 Implementation properties reported as checked

1. **Internal causality.** Different recorded histories can lead to different responses to the same input, with differences represented in the decision trace. The code exercises state-dependent routing. Identical outputs for some inputs would not on their own refute the mechanism; the stronger prediction is history-dependent differences across a suitable collection of probes. A comparison with matched random states and an intervention on the history-dependent variables is needed to isolate causality from other sources of variation.
2. **Recovery curve.** Following negative interaction traces, the implemented loyalty variable is expected to decline and recover toward its baseline. Historical documentation records the values 1.000 → 0.850 → 0.925 after 2 hours → 0.995 after 10 hours. These are checks of the modeled recovery dynamics, not observations of human-like forgiveness or emotion.
3. **Novelty habituation.** A repeated stimulus under the tested conditions produces a declining novelty score as the experience centroid incorporates it. The documentation cites an initial score of 1.0 followed by lower scores. The broader claim concerns the behavior of the measure under controlled repetition, not an assertion of strict monotonicity under all possible inputs and noise conditions.
4. **Resistance to saturation.** Homeostatic regulation prevents certain affective variables from remaining fixed at an extreme under a specified stimulation regime. The reported test exercised 30 rounds of stressful recall without permanently locking the stress variable at its maximum. Stability under other conditions remains a separate question.
5. **Reproducibility of initial traits.** The same seed produces the same initial traits, while independent operational noise does not modify those traits in the tested unit. The dual random-number generator property is a prerequisite for interpretable comparison of histories.

### 5.2 Partially qualified interface properties

6. **Grounded autobiographical language.** The Continuity Packet contract makes available identity information, user-supplied corrections and retrieved memories, and requires verbalization not to deny available information or invent missing history. Tests address prompt construction and the contract. Sustained compliance in natural interaction is not guaranteed by construction alone.
7. **Grounded self-report.** Introspective statements should be attributable to observable runtime variables, including graph state, affective state, recalled metadata and arbitration regime. The introspection tests were reported as passed; broader fidelity, particularly with ambiguous or absent telemetry, still requires observation.
8. **Continuity between expression modes.** Reflex, deep and emergency modes share the same identity contract rather than presenting unrelated personas. Tests address the wiring and policy invariants; preservation of coherent behavior throughout extended mode transitions is an empirical question.

### 5.3 Outstanding behavioral predictions

9. **Twin divergence.** Two systems with identical seeds and initial states, exposed to different experience streams for a specified number of sessions, should exhibit distinguishable consolidated identity configurations and behavior. A cross-identity-alignment metric below an agreed threshold is one proposed indicator. The prediction is not satisfied by arbitrary random divergence: a matched-history control and behavioral probes are needed to establish the relation to experience.
10. **Predictive value of shadow signals.** GraphStateEvaluator's `conflict` and `identity_alignment` measures should predict interaction segments labeled independently as containing tension, subject to suitable definitions of those labels. The prediction fails if the signals perform no better than an appropriate baseline or if agreement depends on the evaluator having access to the labels.
11. **Behavioral relevance of TSD.** Accumulated deviation should be associated with measurable changes in behavior, with increased caution under high drift as one originally proposed outcome. A visible counter or an association arising solely from elapsed time is not sufficient evidence. Comparison to controls for update count, physical time and environmental variation is essential.
12. **Voice and style consolidation.** Over an extended documented history, the system's language should reflect recurring experience-dependent themes or lexical choices while retaining its stable identity signature. A comparison with temporary context injection and a fixed prompt-persona control would help distinguish persistent change from a surface-level style effect.
13. **Long-history retrieval.** Hierarchical chapter indexing, label and synonym routing, and uncertainty-aware relative-time recall should improve retrieval on extended histories compared with flat episodic retrieval under comparable conditions. The system should be able to express uncertainty when exact recall cannot be supported. Evidence must distinguish retrieval accuracy from plausible but unsupported autobiographical claims.

These predictions require a clear record of the experimental conditions, comparison systems, sample selection and failure criteria. They are not assertions that the proposed outcomes have already occurred. In particular, the standard twin divergence and comparative baseline evaluations were open in the historical implementation record.

## 6. Scope and epistemic limits

CRT is a working research framework in which philosophical intuition motivates operational hypotheses, and operational hypotheses motivate software and experiments. Those three activities must remain distinguishable when evaluating the corpus.

- No assertion is made here that A.S.T.R.A. is conscious, has phenomenal qualia, suffers or feels. The hard problem of consciousness is outside the demonstrated scope of the framework.
- Internal affective variables and a persistent self-model are engineering representations. Their existence does not establish subjective experience or equivalence to living organisms.
- The framework does not claim literal quantum processes in cognition or ethics.
- Established mechanisms such as Hebbian learning, spreading activation, fuzzy logic, neural noise models and homeostatic regulation are acknowledged antecedents. The proposed contribution lies in their organization around persistent, causally active experience and in the specific hypotheses and experimental apparatus offered to examine that organization. Historical documentation of the author's proposals establishes their provenance within this project, not priority over all prior research.
- The reported unit and integration tests do not establish generalized agency, scientific validation of CRT as a whole, superiority over simpler alternatives, or artificial general intelligence (AGI).

I regard these limitations as part of the research program rather than an obstacle to it. The purpose of introducing an explicit functional vocabulary is to make the claims answerable by evidence, including evidence that may disconfirm them.

## 7. Directions for formalization and application

TSD is an especially tractable candidate for more detailed formalization: its variables and hypothetical behavioral effects can be specified independently of most other elements in the corpus. The originally proposed experiments distinguish pure drift, aging and external-input conditions. Their outcomes should be compared with elapsed-time, novelty and other appropriate temporal measures before attributing behavioral differences to self-deviation.

A second direction concerns the framework as a whole. A reference architecture and a controlled series of component interventions can determine whether recurrent influence from persistent history contributes to behavior beyond model capabilities, episodic retrieval or a static persona. This question motivates the identity-divergence experiment and the planned relational and graph-state evaluations.

Monolithic Ethics and Memory Atlas suggest more specialized studies. The former requires precise definitions and assessment of the five normative dimensions, including a case study of admission gates for proposed new functions. The latter concerns chapter-level indexing, a thirty-day active label index, archive retrieval and temporal reporting with explicit uncertainty.

If the relevant capabilities are substantiated, potential applications include personal agents and adaptive tutors with long-term context, software that supplies auditable decision records, adaptive characters in virtual environments, and research simulations of the propagation and persistence of social effects. Such applications have different validity, privacy and safety requirements. The framework is not evidence that an implementation is presently qualified for any particular use.

The research motivation is nevertheless clear: enlarging a model is not the only question worth investigating. Another is whether an adaptive agent can become observably different through its history, without losing the continuity that makes those differences meaningful.

## 8. Historical implementation record

The following synthesis consolidates implementation notes from the original document. Dates refer to their recorded snapshots, not to the date of this editorial revision. Named private artifacts are retained for traceability; they are not bundled or independently verified by this public document.

### 8.1 June to early July 2026: continuity, feedback and calibration

| Date or phase | Reported development and evidence |
|---|---|
| June 2026 | Presence Core, Continuity Packet v1, grounded introspection, Unified Cognitive Modes, Curiosity-to-Goal Bridge, Identity Delta, Becoming Constitution and document ingestion. Memory Atlas C1 and Shadow JSONL C2; calibration protocol A2–A7 reported 17/17. |
| July 2026, P2 | ExplorationFeedbackStore recorded outcomes between turns; ephemeral feedback mode used during calibration. Reference: `tests/test_exploration_feedback.py`. |
| July 2026, P4 | GraphPromotionGate v1, counterfactual replay and `scripts/stage3_readiness.py`. The 2 July note describes a recommendation-only gate with canary blending. Reference: `tests/test_graph_promotion_gate.py`. |
| July 2026, C-AAGI | Insight Bridge, `learn_commit_to_egn` and compositional curiosity. Reference: `tests/test_c_aagi_loop.py`. |
| July 2026, benchmark | A documented Internet-of-Things insight task combining software and electronics without an explicit IoT hint was reported as passing synthetic and live checks (`scripts/benchmark_iot_insight.py`). This specific benchmark result does not imply general cross-domain synthesis ability. |
| 1 July 2026, calibration A6 | Adjustment involving ephemeral P2 and calibration of educational responses; run `20260701_165614` reported 17/17. The Session 4 rubric was reported as 17/17, with zero partial outcomes. |
| July 2026, C3+ | Memory Atlas temporal weighting and sliding-window integration in `core.py`; seven synonym tests and 50/50 benchmark cases reported. |

### 8.2 15–16 July 2026: relational continuity and synthesis

The 15 July record introduced a revised relationship-state vector (`being/relationship_state.py`), Global Workspace competition before arbitration (`reasoning/global_workspace.py`), a permanence benchmark for state-only continuity after substitution of the verbal model (`benchmarks/permanence_fingerprint.py`, `scripts/permanence_benchmark.py`), and a relational ablation probe (`scripts/relational_causal_probe.py`). These names record the targeted engineering questions, including whether relational state affects workspace and regime selection independently of language-level prompting.

On 16 July the cross-domain synthesis pipeline and the classification of unknowns were expanded. The original note distinguishes six kinds of unknown: object, relation, cause, action, category and self-impact. Semantic Skill Expansion and Anomaly-to-Artifact were described as bounded proposals, not unconstrained execution. A separate evidence-oriented RAG graph remained a deferred L4 design. Other reported extensions were the evidence-gated reference-map revision in `identity_delta_engine.py` and `self_model.py` (stable nucleus unchanged), the relational amplifier (recorded weight 0.28), the thin `PlasticityGate`, the self-report rubric, a bounded runtime background tick and synaptic replay. A 50-turn replay smoke test reported an edge-count change from 51,819 to 54,748, still classified as `SPARSE_STRUCTURE`. Graph counts alone offer no estimate of behavioral quality.

### 8.3 17 July 2026: persistence, provenance and qualification

The A–G gap roadmap recorded safeguards against the loss of populated graph memory from an empty or stale in-memory state; a controlled post-fix replay (51,885 → 53,729 edges, `SPARSE_STRUCTURE`); PlasticityGate v2, regulated consolidation and decay; provenance labels in Memory Atlas (`lived`, `inherited`, `gold`); a comparator scaffold for retrieval-only, prompt-persona and structural-runtime baselines; human-approved self-model revision with rollback and disabled-by-default L3; and deferral of multimodal expansion until supporting evidence existed. The documentation cites 20/20 passing plasticity and identity-delta tests. This is evidence of reported internal checks, not outcomes of the deferred baseline experiment.

A separate Romanian monograph was mentioned in the development record: `Reverberatia_Cauzala_Monografie_v1.md`, described as ten parts and twenty-two chapters, with mechanisms, applications and predictions, metaphysical interpretation, limits and provenance separated. The present CRT document is the technical framework, not a substitute claim that the separate monograph is included in this repository.

### 8.4 20 July 2026: recurring structures and architectural boundaries

The Pattern / Meta-Pattern Compiler (B5) was introduced as an extension of trace-based learning: the research proposal was to examine recurring structures in experience rather than treating the graph solely as an episode repository. In the code record, P7a and P7b were limited to observations and proposals; P7c, the durable installation path, remained open. An additional note labelled `2026-08-01b` described normalization of earlier traces, exclusion of self-feedback, append-only motif persistence under a gate and human-approved proposals without automatic installation. These statements refer to the recorded implementation scope, not to claims of learned cognitive primitives or independent self-improvement.

The same development record sets out three architectural decisions:

| Recorded decision | Intended constraint |
|---|---|
| D2: memory architecture | EGN, Atlas and the pattern-compression concept form the proposed memory organ; no additional episodic store at this stage. |
| D1: proposed functions or structural changes | Proposals are subject to sandboxed validation, constitutional review and optional, explicitly approved installation; core identity and foundational ethics remain fixed. No execution in the protected nucleus. |
| D3: persistent identity | FrozenBIOS does not mutate autonomously; revisions of the finer-grained self-model require human approval and rollback. |

The record treats layered plasticity policy as distinct from the recognition of recurring structures, with a thin orchestration layer rather than a large deferred graph redesign. The observation and proposal stages were distinct from and did not qualify the regulated installation stage. The "Vision Package" fixed this historical direction; it did not validate it as an AGI architecture.

### 8.5 22 July 2026: stability of recurrent processes

The Path A notes described four stability waves:

| Wave | Reported role |
|---|---|
| S0 | Deterministic stability telemetry. |
| S1 | Suppression of curiosity and initiative under high internal stress; limits on emission. |
| S2 | Modulation of LifeCircuit and graph decay associated with TSD drift or inactivity. |
| S3 | A temporary fatigue penalty after repeated high-activation pulses on the same subject. |

The documented test suite for `astra_core/affective/stability_modulators.py` reported 9/9 passing tests in `tests/test_stability_modulators.py`. The earlier 5 July baseline reported 286 passing tests, and the 22 July record reported 361 collected tests. These are different snapshots. Path B, the alternative node-level design, remained deferred. See [Stability Waves S0–S3](../../appendix/en/Astra_Stability_Waves_S0_S3_Path_A_Note.md) and the associated TI/TSD preprint. This is stability engineering for recurrent software processes, not demonstrated biological neuromodulation or phenomenal affect.

### 8.6 1 August 2026: documented state at publication synchronization

The Horizon work described the integration of Stage 3 shadow, canary and live modes, thin SSE versions 1–3 and Phase F self-model revision. As documented on 1 August, the graph gate did not itself rewrite configuration; a separate resolver selected the permitted operating mode, subject to the Guardian's ability to restrict it to shadow. The F1/Twin calibration and operational weighting remained unresolved. The same snapshot reported 388 collected tests, of which 387 passed and one was skipped, and identified the remaining qualification work discussed in Section 4.1.

The phrase *Adaptive Sentient Infrastructure* was used in earlier planning documents as the project's aspirational label for a system whose behavior changes measurably with its history. In this framework it is a project-specific label, not an assertion of sentience or of artificial superintelligence.

## 9. Relationship to the publication corpus

CRT is the central theoretical reference for this publication package. The [TI/TSD preprint](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) develops the narrower functional account of intention and internal time. The [Adaptive Cognitive Runtime Synthesis](../../04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) describes the engineering interpretation in greater detail.

The separately dated [Adaptive Neuroplastic Cognitive Architecture](../../03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md) records a later architectural description (4 September 2026). That companion complements this theoretical framework without retroactively changing the August implementation record or the qualification status of its predictions.

The documents in the [English appendix](../../appendix/en/) preserve the underlying strands and their philosophical vocabulary, including forms that predate the operational terminology used here. They should be read as source texts and design notes of differing epistemic status, not as independently validated results. Cross-references to the separate codebase and its test artifacts are retained as provenance rather than presented as executable evidence supplied by this package.

The original insight remains the organizing principle: experience becomes part of an adaptive system's history when it has the possibility of making a difference to what happens next. The central task of the research is to determine when that possibility is genuinely realized.


## 10. Selected technical and empirical references

These references identify selected antecedents and comparison points; they do not constitute an exhaustive literature survey or independent validation of CRT. The earlier philosophical works and the wider corpus are discussed in Section 3.

- McCulloch, W. S., & Pitts, W. (1943). A logical calculus of the ideas immanent in nervous activity. *Bulletin of Mathematical Biophysics, 5*, 115–133. [DOI](https://doi.org/10.1007/BF02478259).
- Hebb, D. O. (1949). *The Organization of Behavior: A Neuropsychological Theory*. Wiley. [Bibliographic record](https://wellcomecollection.org/works/g4sfzum4).
- Zadeh, L. A. (1965). Fuzzy sets. *Information and Control, 8*(3), 338–353. [DOI](https://doi.org/10.1016/S0019-9958(65)90241-X).
- Block, R. A., & Reed, M. A. (1978). Remembered duration: Evidence for a contextual-change hypothesis. *Journal of Experimental Psychology: Human Learning and Memory, 4*(6), 656–665. [Article](https://www.montana.edu/rblock/documents/papers/BlockReed1978.pdf).
- Libet, B., Gleason, C. A., Wright, E. W., & Pearl, D. K. (1983). Time of conscious intention to act in relation to onset of cerebral activity (readiness-potential): The unconscious initiation of a freely voluntary act. *Brain, 106*(3), 623–642. [DOI](https://doi.org/10.1093/brain/106.3.623).
- Higgins, E. T. (1987). Self-discrepancy: A theory relating self and affect. *Psychological Review, 94*(3), 319–340. [DOI](https://doi.org/10.1037/0033-295X.94.3.319).
- Craig, A. D. (2009). Emotional moments across time: A possible neural basis for time perception in the anterior insula. *Philosophical Transactions of the Royal Society B: Biological Sciences, 364*(1525), 1933–1942. [DOI](https://doi.org/10.1098/rstb.2009.0008).
- Schurger, A., Sitt, J. D., & Dehaene, S. (2012). An accumulator model for spontaneous neural activity prior to self-initiated movement. *Proceedings of the National Academy of Sciences, 109*(42), E2904–E2913. [DOI](https://doi.org/10.1073/pnas.1210467109).
- Sterling, P. (2012). Allostasis: A model of predictive regulation. *Physiology & Behavior, 106*(1), 5–15. [DOI](https://doi.org/10.1016/j.physbeh.2011.06.004).

---

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](../../LICENSE)**  
Part of the A.S.T.R.A. research publication corpus.
