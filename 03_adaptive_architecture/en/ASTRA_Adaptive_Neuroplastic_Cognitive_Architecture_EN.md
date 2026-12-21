# A.S.T.R.A. Adaptive Neuroplastic Cognitive Architecture

## Governed Selective Plasticity, Sectorized Memory, and History-Dependent Cognition

**Author:** Teodor Cătălin Bîtica  
**Publication status:** Editorial candidate v1.5.0-draft  
**Original architecture manuscript:** 4 September 2026  
**License:** [CC BY-NC-ND 4.0](../../LICENSE)

This manuscript develops the architecture companion to [Causal Reverberation Theory (CRT)](../../02_CRT/en/Causal_Reverberation_Theory_EN.md), [Triggered Intention and Temporal Self-Deviation (TI/TSD)](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md), and the [A.S.T.R.A. Runtime Synthesis](../../04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md). Its source is the historical publication branch `publication/reorg-adaptive-architecture-2026-09-04`. The 1 August and 4 September 2026 records cited below describe the author's reported software status at those dates; their tests and implementation were not independently reproduced for this edition.

## 0. Scope and epistemic boundary

Persistent memory is not, by itself, a theory of adaptive cognition. A system can retain every previous interaction and still have no principled way to change what it knows, what it expects, or the decisions it makes. Conversely, a system able to change indiscriminately may lose precisely the knowledge and constraints that permitted it to function. The architectural question is how to reconcile accumulated experience with stability.

A.S.T.R.A. investigates this question in an LLM-based cognitive runtime through a combination of stratified plasticity, the Elastic Graph Network (EGN), controlled consolidation, homeostasis and metaplasticity. The September companion extends the original design to sectorized cognitive and sensory processing (ASTRA-EGN 2.1), cross-domain synthesis (CDSEE), and individually calibrated perception.

The engineering objective is useful adaptation with minimal destructive drift. The architecture describes the governance of persistent change, not proof of consciousness, human brain equivalence, or artificial general intelligence (AGI). Biological and quantum-inspired vocabulary denotes analogies or specific software constructs, not claims about the substrate of the implementation. Some mechanisms are reported as tested, others remain partial, and several are future design hypotheses.

## 1. Why this architecture layer is needed

My earlier EGN work began with the observation that experience should have consequences beyond the current context window. A memory graph supplies a relational substrate through which stored experience can influence future activation. Yet the graph cannot, simply by virtue of its structure, determine which relationships are reliable, which are worth preserving, or which should be permitted to change.

The original conceptual progression was from interpretation to graph update, propagation and response. A governed architecture introduces decisions before and after durable change:

```text
Input or environment
    → perception and assessment of salience, novelty, conflict and risk
    → activation routing and plasticity policy
    → sector-local processing
    → controlled memory and graph updates
    → workspace coordination and arbitration
    → response or bounded action
    → observation of outcomes and prediction error
    → consolidation and homeostatic correction
    → persistent state available to future interactions
```

The distinction matters: a subsystem may read a memory or participate in reasoning without having permission to modify it. Likewise, immediate processing and delayed consolidation are different operations. The graph preserves relationships; the surrounding policy determines which changes, if any, deserve persistence. Contradictions, uncertainty, privacy, provenance, poisoning risk and cumulative update load may all limit the eligibility of a memory for consolidation. Learning rules themselves must also be subject to boundaries.

## 2. Non-negotiable separations

These distinctions are part of the architecture contract, rather than matters of vocabulary.

| Distinction | Consequence |
|---|---|
| Activation is not plasticity; reading is not writing. | A relevant subsystem may read and reason without changing persistent state. |
| Memory is not identity; a temporary trace is not consolidated knowledge. | An event can be remembered without becoming a durable belief or an identity anchor. |
| Graph propagation is not mutation authority. | The spread of activation does not authorize a structural graph change. |
| Learning is not metaplasticity. | Updating stored content differs from changing the rules governing future updates. |
| Functional affect and a functional qualia proxy are not demonstrated feeling or phenomenal qualia. | Telemetry and behaviour cannot alone establish subjective experience. |
| Internal cognition is not external action authority. | An internally formed proposal conveys no independent permission to affect the external world. |

These separations protect continuity, auditability and the ability to recover from mistaken adaptation.

## 3. High-level architecture

```text
User / environment / authorized tools / sensors
                     ↓
             Perception and intake
                     ↓
         Salience, novelty, conflict, risk
                     ↓
              Activation router
                     ↓
        Plasticity router and orchestrator
                     ↓
        Cognitive and sensory sectors
         ├─ working state and temporary traces
         ├─ stable memory and local EGN
         ├─ optional local learner and adapter
         └─ local plasticity policy
                     ↓
            EGN and global workspace
                     ↓
           Arbiter and action planner
                     ↓
          Response or bounded action
                     ↓
           Outcome and prediction error
                     ↓
            Consolidation and replay
                     ↓
             Homeostatic controller
                     ↓
             Updated persistent state
```

The foundation model supplies language and semantic processing capabilities. The runtime supplies the state, routing and selective adaptation mechanisms that outlive a particular inference. The diagram is a specification of functional relationships; it is not a representation of a validated anatomical equivalent, nor a claim that every layer operates in the present software.

## 4. Canonical global plasticity layers

Earlier working documents used inconsistent layer labels. This companion follows the Runtime Synthesis convention, distinguishing the foundation model from protected runtime invariants, consolidated knowledge, adaptive traces and transient state.

| Layer | Function | Characteristic rate of change | Default policy |
|---|---|---|---|
| L0 — Foundation / BIOS | Foundation-model weights and underlying model geometry | External model release | Frozen in the runtime |
| L1 — Protected | Constitution, FrozenBIOS constraints, truth contract, protected identity anchors and integrity invariants | Exceptional | Closed to ordinary cognition |
| L2 — Semantic / consolidated | Validated abstractions, long-lived patterns, consolidated Atlas knowledge | Slow | Strongly gated |
| L3 — Episodic / adaptive | Episodes, EGN traces, candidate patterns and recent associations | Fast | Gated, plastic |
| L4 — Working | Current context, task state, provisional hypotheses and attention buffer | Immediate | Volatile |

A working-state observation may become an episodic candidate after salience assessment; selected episodic candidates may become consolidated knowledge after validation and replay. This is not an uninterrupted writable path to L1 or L0. Protected structures require exceptional external review; ordinary cognition cannot modify the foundation model.

### 4.1 Parametric Adapter Plane

Some historical designs called LoRA adapters L1. Because that label now refers to protected invariants, the optional Parametric Adapter Plane (PAP) is kept separate from L0–L4. It denotes offline, versioned, reversible adaptation considered only on the basis of appropriately consolidated evidence.

Normal conversations do not train adapters directly. An adapter change belongs to an offline review process, subject to validation, rollback and stability checks. The foundation model remains frozen during runtime operation; a foundation-model fine-tune is a new model release, not an ordinary persistent-state update. The PAP is a design direction and not evidence of an implemented continual-learning subsystem.

## 5. Biological inspiration without literal mapping

The complementary learning systems (CLS) literature offers a useful distinction between rapid episodic learning and the slower integration of statistical structure across experiences [1–3]. Reinstatement and consolidation are relevant to this distinction. The three-factor learning and neuromodulation literature provides another analogy: local co-activity alone need not determine a lasting change; additional signals and their temporal relationships matter [4–5]. Research on critical periods and regional specialization suggests that plasticity may be regulated differently across structures and developmental conditions [6–7].

A.S.T.R.A. translates these ideas into engineering constraints. Salience may identify a candidate for episodic memory, corroboration and outcomes may support validation, replay may provide evidence for consolidation, and instability or poisoning risk may justify deferral. These are choices in a software design. A graph edge is not a biological synapse, a vector store is not a hippocampus, a scalar variable is not dopamine, and an adapter is not neocortex. The biological literature motivates questions about the architecture; it does not validate its implementation.

## 6. Activation Router

The Activation Router estimates which sectors are relevant to the present context, the degree of their activation, and their eligibility to read or propose a write. It can also leave a sector inactive when its participation is not useful.

The following two records, taken from the conceptual design, illustrate the distinction between activation and write eligibility:

```json
{"sector": "relational_memory", "activation": 0.91, "read": true, "write_candidate": true}
```

```json
{"sector": "identity_core", "activation": 0.72, "read": true, "write_candidate": false}
```

The numbers are illustrative values, not measurements, default thresholds or calibrated probabilities. The first record does not establish that a write will succeed. The second demonstrates that a protected subsystem can be relevant without becoming writable.

## 7. Plasticity Router and Orchestrator

The orchestrator evaluates a separate question: whether a proposed change is permitted, where it may occur, which fields are eligible, whether it must be temporary, what update magnitude is permitted, and whether additional consolidation or human review is required. It may also quarantine or defer a candidate.

The original specification expresses the competing influences as a heuristic:

```text
effective_plasticity =
    base_plasticity × relevance × salience × novelty × confidence
    × state_permissiveness × corroboration × outcome_support
    − instability_risk − contradiction_penalty
    − recent_update_load − poisoning_risk
```

This symbolic expression identifies considerations rather than a validated equation. Their scales, calibration, dependence and aggregation need empirical justification; none of the terms overrides a hard permission or policy boundary. The distinction between proposing a change and authorizing durable persistence is central to the architecture.

## 8. Plasticity budgets

A mutable subsystem needs a finite capacity for updating. Experience may be abundant while the ability to reconcile it with prior evidence is limited. The September proposal describes this as a plasticity budget:

```text
plasticity_budget =
    base_capacity × available_resource × relevance × confidence
    − recent_update_load − instability_risk − conflict_pressure
```

Again, this is a conceptual bookkeeping relation, not a calibrated result. When the permitted budget is exhausted, the proposal is to defer unresolved eligible evidence to review rather than authorize additional stable writes. The purpose is to control overfitting to isolated interactions, memory poisoning, contradiction cascades, unchecked graph growth, excessive affective or relational adaptation, and repeated revisions of the self-model. Whether finite budgets actually improve these outcomes must be established experimentally.

## 9. Cognitive and sensory sectors

### 9.1 Core cognitive sectors

Sectorization is motivated by differences in what should learn, and at what rate. Historical candidate sectors include identity, self-model, episodic memory, semantic memory, relational memory, technical reasoning, strategic reasoning, goals, values, affective state, response style, tool use, safety and metacognition.

In the design, a sector may contain working state, temporary traces, stable memories, protected anchors, a local graph, confidence, a plasticity class and budget, decay and consolidation rules, update history, and optional local learners or adapters. Human-readable snapshots serve as views of this state. A sector name does not establish that a corresponding specialization is implemented, and sector-local processing does not remove global safety or integrity constraints.

### 9.2 ASTRA-EGN 2.1 implementation boundary

The 4 September source manuscript identifies a private implementation branch, `astra-v2-egn21`, as containing `EGN21SectorRuntime`, sector-local activation, Meta-EGN coalition formation, an optional capability registry, a multimodal gate and dedicated regression tests. The reported four-sector orchestration and coalition mechanics were shadow-first: the existing global EGN and answer path remained authoritative, and the experimental runtime had not been promoted to production routing.

| Mechanism | Historical status reported in the September manuscript |
|---|---|
| EGN 2.1 sector orchestration | Implemented / internally tested, shadow-first |
| Meta-EGN coalition and update mechanics | Implemented / internally tested, shadow-first |
| Optional multimodal capability plumbing | Partial implementation |
| Complete live physical vision, hearing, touch and smell product stack | Blueprint; not verified live |
| EGN 2.1 authoritative routing | Not promoted |

These are claims in the historical manuscript, not an independent inspection of the branch or tests. The wider sensory extension, encompassing vision, hearing, touch, proprioception, chemical sensing and internal sensor channels, remains a design where separate hardware and runtime evidence is absent. The architectural principle is to use representations appropriate to each signal: image encoders or scene models for vision, speech and event models for audio, temporal state estimation for touch, time-series or anomaly models for internal state, semantic representations for language, and event logs and relational indexes for memories. Merely adding a channel does not demonstrate integrated multimodal cognition.

## 10. Local EGN and Meta-EGN

### 10.1 Local EGN

A local Elastic Graph Network represents the relations among concepts, events, memories, patterns, rules and confidence within a sector. Its intended purpose is to make a sector's history available to its later reasoning without giving every activation the right to update the graph.

### 10.2 Meta-EGN

The proposed Meta-EGN coordinates across sectors, shared memories, goals and system state. For example, the relation between vision and language, between an object model and touch, or between internal state and decision is different from an association between two concepts in a single domain.

The distinction is between adaptation within a sector and coordination across sectors. As noted in Section 9.2, the source reports limited coalition formation and update mechanics in shadow mode. It does not demonstrate the complete future sector-graph decomposition or its contribution to production decisions.

## 11. Memory promotion and consolidation

### 11.1 Online mode

The immediate path addresses the current event, updates temporary working state and captures eligible episodic observations or candidate patterns. It is intended to remain relatively fast, local, selective and reversible, without authorizing major changes to protected identity or stable semantic knowledge.

### 11.2 Consolidation mode

The slower path compares temporary traces with existing memory, identifies contradictions, assesses provenance and instability risk, considers recurrent or outcome-supported evidence, and reviews whether a pattern deserves promotion. Decay, merging, graph reweighting and a generated snapshot belong to this broader design.

```text
Raw event → temporary trace → candidate pattern
    → corroboration and outcome evidence
    → provenance, contradiction and poisoning review
    → authorized consolidation → stable semantic memory
```

No particular recurrence count is presented as a universal threshold. The design principle is that promotion should require appropriate evidence, remain auditable and be reversible where appropriate. A useful observation can remain temporary; an unresolved contradiction can remain unresolved.

## 12. Conflict Resolver

Adaptive memory must permit competing hypotheses instead of enforcing premature agreement. Consider two tentative interpretations of a communication preference: that a user dislikes affectionate language, or that the user instead dislikes excessive certainty when such language is used. One isolated exchange cannot establish which interpretation is correct.

A resolver should preserve uncertainty where the available evidence cannot distinguish these alternatives, consider provenance and recency, reduce confidence under contradiction, delay consolidation when warranted and request clarification only when necessary. Treating conflict solely as a trigger to overwrite an earlier memory would discard potentially useful information. The architecture proposes explicit handling of disagreement rather than pretending that consolidation resolves every ambiguity.

## 13. Homeostatic Controller

A stable plastic system needs feedback about the consequences of adaptation. The design therefore monitors update frequency, graph growth and decay, contradiction density, identity drift, affective volatility, memory growth, error rate, unresolved conflicts, self-report corrections, tool failures and model or sector drift.

The original proposal lists a range of possible stabilizing responses: temporarily freezing writes, reducing the learning rate, scheduling consolidation, rolling back changes, requiring stronger evidence, quarantining a candidate, retiring an unstable learner or referring a decision to human review. These are bounded recovery or braking measures, not autonomous authority to change protected policy. Their usefulness depends on measuring the actual trade-off between adaptation and stability.

## 14. Metaplasticity

A conventional memory update changes what is stored. Metaplasticity refers to a change in the policy governing how subsequent eligible learning is evaluated. The term is used here at a functional software level; no biological mechanism is implied.

The historical example concerns repeated corrections to overly confident emotional self-reports. An immediate adjustment might alter expression style. A separate proposal about the future learning policy might call for stronger evidence before self-state assertions, slower eligible relational updates, or longer preservation of competing interpretations. The second proposal is categorically different from the first: a change to the policy is itself subject to governance and review. Its potential effect on later adaptation would need to be measured independently of ordinary memory updates.

## 15. TSD as a system-level consolidation signal

Temporal Self-Deviation (TSD) measures accumulated discrepancy from a reference state:

```text
Δ(t) = distance(B(t), S(t))
M(t+1) = M(t) + Δ(t)
T(t) = g(M(t))
```

Here B is the reference blueprint, S is the observed state, M is the discrepancy accumulator and g is a defined transformation. A constant nonzero discrepancy contributes repeatedly; the value therefore measures neither the magnitude of state change alone nor external elapsed time. Measurements depend on when observations are made and on how the reference and distance are specified. This limitation and the proposed evaluation criteria are discussed in the [TI/TSD preprint](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md).

The architectural use of TSD differs from event-level gating. Salience and corroboration concern the eligibility of particular observations; a system-level TSD signal may indicate that broader drift warrants consolidation, stabilization or review. Such a signal cannot directly authorize persistent writes, especially to protected identity. The behavioural usefulness of the accumulator remains an experimental question.

## 16. CDSEE — goal-driven cross-domain synthesis

Retrieving similar documents is often useful, but similarity is not the same as suitability for a particular constrained objective. The Cross-Domain Synthesis & Entanglement Engine (CDSEE) explores this difference. Given an objective, it asks whether mechanisms from distinct domains can form a compatible explanation or candidate solution.

The author’s conceptual progression is from trigger and internal state to goal recognition, friction or distance from the goal, constraint extraction, bridge discovery, domain recruitment, composition, analysis of constraint coupling, bounded validation, rejection of invalid candidates and optional trace update. This framing complements retrieval rather than replacing it.

```text
Reasoning = f(T, S, G, F, C, B, R, Sx, E, V)
```

T denotes a trigger; S, internal state; G, goal; F, friction; C, constraints; B, bridging relationships; R, recruited domains or mechanisms; Sx, composition; E, constraint coupling; V, validation. The expression is a conceptual dependency map, not a numerical function established by experiment. “Entanglement” means only a relationship in which one candidate mechanism's constraints affect another; it carries no quantum-mechanical meaning.

### Historical implementation boundary

The 1 August source describes a bounded CDSEE implementation extending the established Cross-Domain Synthesis Pipeline, with typed mechanisms, deterministic checks, hard-constraint rejection, an additive `decision_trace["cdsee"]` payload, the existing answer path preserved, and a Guardian downgrade from live influence to shadow mode. A reported deterministic fixture benchmark attained full hard-constraint pass and invalid-candidate rejection on its supplied cases. This is author-reported evidence about specific fixtures, not general superiority over retrieval, other frameworks or foundation models. See the [CDSEE focused note](../../appendix/en/CDSEE_Cross_Domain_Synthesis_Entanglement_Engine.md) for context and limitations.

## 17. Individually calibrated perception and a functional qualia proxy

The calibration hypothesis begins with the distinction between a stimulus and the internal representation generated in response to it. Memory, attention, system state and history may affect the latter. The speculative philosophical extension concerns phenomenal experience; the software hypothesis concerns measurable changes in integrated state.

```text
Q_t = f(E_t, K_t, I_t, M_t, A_t, G_t, ID_t)
K_(t+1) = K_t + ΔK_t
```

The historical Q notation expresses the broader hypothesis. E denotes stimulus; K, calibration; I, current internal state; M, memory; A, attention; G, goals or needs; ID, persistent identity structure. In software, Q must be read narrowly as a functional integrated-state proxy, not an independently observed phenomenal quantity. The dynamic calibration expression indicates that a versioned calibration state can change; it does not define or establish a particular learning law.

### 17.1 Weak claim

Persistent state, memory and calibration may cause otherwise similar systems with different histories to generate different internal representations or behavioural responses to the same stimulus. Such differences are architecturally testable, provided the experiments attribute their cause to the relevant state rather than sampling or model variation.

### 17.2 Strong claim

The further proposition that phenomenal qualia emerge from such integration is a philosophical hypothesis. Architectural similarity to a perception process or evidence of history-dependent calibration does not establish it.

### 17.3 Historical software boundary

The 1 August report describes `PerceptualCalibrationState` as maintaining a separate versioned calibration state, and `IntegratedQualiaState` as combining calibration, salience, associative memory activation, LifeCircuit state, system pressure, goals and identity alignment. Optional workspace planes expose `calibration` and `integrated_affect`. The reported persistence contract requires effective live mode, PlasticityGate and Constitution compatibility. Payloads explicitly preserve `claim_status="strong_unproven"` and `phenomenal_claim=false`.

The reported mechanism operationalizes a functional proxy for integrated and potentially history-dependent state. Its causal contribution, generalization and stability require further evidence. It does not measure subjective experience. The [focused calibration essay](../../appendix/en/Qualia_as_Individually_Calibrated_Perception.md) separates these levels of claim.

## 18. Sector-local mini-ML and continual adaptation

A single foundation model need not perform every adaptive computation. The historical EGN 2.1 design considers specialist learners for such tasks as salience estimates, candidate-memory classification, contradiction or anomaly detection, poisoning-risk assessment, drift estimation, action ranking and sector selection.

Candidate families noted in the original include online logistic regression, Hoeffding trees, adaptive random forests, online gradient methods, Bayesian updating, incremental clustering, small neural models with replay, River-compatible models and periodically retrained XGBoost. The list is an inventory of proposed alternatives, not a prescription to create a model for every sector or a report of their effectiveness.

### 18.1 Important boundary

Periodic batch retraining is conceptually different from incremental online learning; XGBoost is not in itself a continuously adapting synaptic model. The source describes an optional hybrid of a faster local learner, retained validated outcomes and periodically evaluated challenger models. The potential trade-off is between responsiveness and interference with prior knowledge. Literature on orthogonal adapter subspaces and gated consolidation provides relevant comparisons [8–10], but no experimental superiority of ASTRA's sector-local learning has been established.

This remains an implementation strategy rather than a mandatory or verified component of every existing sector. Any model release remains subject to the separate validation and governance boundaries described above.

## 19. Dynamic sub-sector creation — future morphogenesis

A future structural hypothesis is that recurrent unresolved patterns, inadequate explanation by existing sectors, persistent prediction error and stable evidence across time might motivate a proposal for a distinct specialization. The original document illustrates a lifecycle from candidate observation through review and possible limited promotion or retirement.

This would constitute functional structural morphogenesis by analogy, not biological neurogenesis. The proposed lifecycle is not evidence that the present runtime creates or installs new sectors. No candidate may grant itself a persistent write to protected state, alter its own permissions, or authorize external actions; the possibility of new specialization does not relax the existing review and containment boundaries.

## 20. Cognitive autonomy and external authority

An internal intention and an external authorization occupy different levels. A system can generate a proposal without having the right to execute it. External effects remain subject to authorized capability scope, policy and risk review, regardless of the coherence of the internal decision.

The source describes a governance chain from internal cognition to proposal, policy and risk assessment, scoped capability, authorized action, outcome and appropriate audit trace. Operational authority must reflect the user’s authorization, the expected consequences and their reversibility, containment, observability, provenance, confidence and risk. Increasing a subsystem's permitted internal plasticity does not imply increasing its external authority.

## 21. Observability and provenance

When a component can change persistent state, the design requires a record of the provenance, old state, proposed change, reason, confidence, contradiction and instability assessments, policy decision, persistence mode and rollback reference. This is particularly important when a later decision is attributed to accumulated history.

Relevant measurements identified in the original document include:

- sector activation and write frequency, budget usage and memory-promotion rates;
- graph growth and decay, contradiction and false-memory rates, rollbacks and identity drift;
- cross-sector transfer, calibration drift and prediction-error trends.

Generated notes, including `.ai_ram.md`-style human-readable views, may help explain structured state. They should not acquire the authority of the state itself simply because a language model edited the representation. A proposed change must travel through the validated persistence contract, rather than allowing the generated view to become a second, uncontrolled source of truth.

## 22. Falsifiable evaluation

A useful architecture needs more than a plausible description. The experiments below were proposed in the September manuscript; they are research questions, not results. Appropriate comparable baselines, fixed model/configuration, repeatable inputs and an explicit outcome definition are necessary to distinguish changes in state from changes in behaviour and to attribute any observed difference.

| Experiment | Question and proposed observations |
|---|---|
| Direct-write versus gated-write | At comparable resources, does controlled promotion reduce false memories, contradictions, interference, poisoning, drift and forgetting without sacrificing legitimate adaptation or response consistency? |
| Twin-history divergence | After controlled divergent histories, do persistent state, retrieval and behaviour differ in attributable ways while protected invariants remain stable? |
| Sector isolation | Does local improvement degrade performance in unrelated sectors? |
| Cross-sector transfer | Can validated information in one sector support another without uncontrolled propagation? |
| Concept-drift response | Can local responsiveness coexist with longer-term stability? |
| Catastrophic forgetting | Does gated promotion and consolidation preserve previously demonstrated abilities better than direct continual updates? |
| Calibration-history | Does a matched stimulus elicit an attributable difference in functional calibration and downstream decisions after different histories? |
| CDSEE | Do proposed compositions satisfy constraints, reject invalid candidates, retain provenance, exhibit useful novelty and remain stable across repeated deterministic trials where applicable? |

Twin divergence alone does not establish an advantage. Differences may come from sampling noise, changed inputs or unrelated state; conversely, identical responses to a probe do not rule out all persistent causal effects. A useful comparison must establish that relevant histories caused the predicted state or behavioural change. The calibration experiment concerns the weak, functional claim only, not phenomenal experience.

## 23. Claim-status matrix

The labels below apply to the historical software records, not to the truth of the corresponding theoretical propositions.

| Status | Meaning |
|---|---|
| Implemented / internally tested | Code and direct test or runtime evidence were reported in the historical source. The present editorial revision did not reproduce them. |
| Thin / partial | A bounded implementation was reported, not the full design. |
| Blueprint | A proposed architecture without reported live verification. |
| Hypothesis | A theoretical or empirical proposition requiring evidence. |
| Strong unproven | A phenomenal or consciousness-related proposition for which no adequate demonstration is supplied. |

### Source-corpus status

| Mechanism | Historical reported status |
|---|---|
| CDSEE bounded mechanism | Implemented / internally tested, 1 August 2026 |
| PerceptualCalibrationState and IntegratedQualiaState proxy | Implemented / internally tested, 1 August 2026 |
| L0–L4 policy, PlasticityGate and LayerPlasticityOrchestrator | Thin / partial |
| EGN 2.1 four-sector orchestration on the private `astra-v2-egn21` branch | Implemented / internally tested, shadow-first, reported 4 September 2026 |
| Meta-EGN coalition formation and outcome-driven edge updates | Implemented / internally tested, shadow-first, reported 4 September 2026 |
| Optional multimodal registry and gate | Thin / partial; text-only default and optional fail-soft I/O reported |
| Authoritative EGN 2.1 routing | Not promoted in the September source; existing global EGN remained the control |
| Per-sector human-readable state views | Blueprint / partial design |
| A local specialist learner for each complete sensory or cognitive sector | Blueprint / partial design |
| Complete physical sensory suite | Blueprint; not verified live |
| Dynamic creation of sub-sectors | Blueprint |
| Artificial phenomenal qualia | Strong unproven |
| Demonstrated AGI | Not claimed |

## 24. Relationship to the publication package

The [CRT](../../02_CRT/en/Causal_Reverberation_Theory_EN.md) sets out the theoretical significance of experience acquiring persistent causal influence. The [TI/TSD preprint](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) formalizes functional intention and accumulated self-deviation and asks how the claims could be studied. This architecture companion considers how change can be governed, which compartments may adapt, what must remain stable and how consolidation relates to future decisions. The [Runtime Synthesis](../../04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) connects those ideas to the reported implementation and proposed module coordination. The [document map](../../00_DOCUMENT_MAP.md) identifies the supporting notes and historical specifications.

The purpose of this division is intellectual clarity: an architecture policy can be stated explicitly without presenting every theoretical hypothesis as an existing runtime feature.

## 25. Research positioning

A.S.T.R.A. is a research architecture for governed, experience-dependent adaptation around a foundation model. It combines persistent memory, selective plasticity, history-dependent calibration, self-model continuity, auditable arbitration and bounded adaptation. Its testable proposition is that a runtime may become functionally different through accumulated experience without letting every new interaction rewrite the system indiscriminately.

Neither the integration of these mechanisms nor the existence of the reported software tests establishes consciousness, AGI, literal reproduction of the human brain, or phenomenal qualia. The value of the architecture depends on controlled comparisons demonstrating the contribution of the individual mechanisms and their coordination.

## 26. Reference anchors

References 1–7 supply biological and computational context for plasticity and learning. References 8–10 supply related computational work on parametric adaptation, of which the latter two are preprints. They do not independently establish the effectiveness of ASTRA.

1. McClelland, J. L., McNaughton, B. L., & O'Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex: Insights from the successes and failures of connectionist models of learning and memory. *Psychological Review, 102*(3), 419–457. [DOI](https://doi.org/10.1037/0033-295X.102.3.419).
2. O'Reilly, R. C., Bhattacharyya, R., Howard, M. D., & Ketz, N. (2014). Complementary learning systems. *Cognitive Science, 38*(6), 1229–1248. [DOI](https://doi.org/10.1111/j.1551-6709.2011.01214.x).
3. Kumaran, D., Hassabis, D., & McClelland, J. L. (2016). What learning systems do intelligent agents need? Complementary learning systems theory updated. *Trends in Cognitive Sciences, 20*(7), 512–534. [DOI](https://doi.org/10.1016/j.tics.2016.05.004).
4. Frémaux, N., & Gerstner, W. (2016). Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules. *Frontiers in Neural Circuits, 9*, 85 (2015 volume; published 19 January 2016). [DOI](https://doi.org/10.3389/fncir.2015.00085).
5. Brzosko, Z., Zannone, S., Schultz, W., Clopath, C., & Paulsen, O. (2017). Sequential neuromodulation of Hebbian plasticity offers mechanism for effective reward-based navigation. *eLife, 6*, e27756. [DOI](https://doi.org/10.7554/eLife.27756).
6. Bernard, C., & Prochiantz, A. (2016). Otx2-PNN interaction to regulate cortical plasticity. *Neural Plasticity, 2016*, 7931693. [DOI](https://doi.org/10.1155/2016/7931693).
7. Larsen, B., Sydnor, V. J., Keller, A. S., Yeo, B. T. T., & Satterthwaite, T. D. (2023). A critical period plasticity framework for the sensorimotor-association axis of cortical neurodevelopment. *Trends in Neurosciences, 46*(10), 847–862. [DOI](https://doi.org/10.1016/j.tins.2023.07.007).
8. Wang, X., Chen, T., Ge, Q., Xia, H., Bao, R., Zheng, R., Zhang, Q., Gui, T., & Huang, X. (2023). Orthogonal subspace learning for language model continual learning. *Findings of the Association for Computational Linguistics: EMNLP 2023*, 10658–10671. [DOI](https://doi.org/10.18653/v1/2023.findings-emnlp.715).
9. Hoy, W., & Celik, N. (2025). STABLE: Gated continual learning for large language models. arXiv:2510.16089. [Preprint](https://arxiv.org/abs/2510.16089).
10. Han, H. (2026). EVAF: A test-retest protocol for selective parametric consolidation. arXiv:2606.29916. [Preprint](https://arxiv.org/abs/2606.29916).

Research on adult human hippocampal neurogenesis does not need to be resolved for the proposed software architecture to be investigated. The term functional neurogenesis, where used in this package, denotes a hypothesized or reported software process of structural change, not a conclusion about the biology of adult humans.

## 27. Final synthesis

The central architectural issue is not how much history a system can store, but whether appropriately validated experience changes what the system does later. Persistence alone is insufficient; a useful cognitive architecture must establish a causal relationship between learning, internal regulation and subsequent behaviour. At the same time, adaptation must not dissolve the protected structure that provides continuity and makes the system governable.

The proposed combination of a foundation model, structured memory, internal state, activation and plasticity routing, local and global coordination, consolidation, homeostasis, a protected self-model, goal-directed synthesis and auditable bounded action represents one possible research architecture for investigating this balance. The ultimate tests concern whether these mechanisms add measurable value, remain stable under prolonged use, and support validated experience-dependent change without compromising the underlying constraints.
