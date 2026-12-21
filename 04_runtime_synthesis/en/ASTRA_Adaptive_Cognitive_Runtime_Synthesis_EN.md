# A.S.T.R.A. Adaptive Cognitive Runtime Synthesis

**An architectural specification for plastic memory, functional agency and cognitive continuity**

**Author:** Teodor Cătălin Bîtica  
**Contact:** bitica_catalin85@yahoo.com  
**Location:** United Kingdom  
**Edition:** 1.5.0-draft — editorial revision of the publication package  
**Implementation reference date:** 1 August 2026  
**Copyright © 2025–2026 Teodor Cătălin Bîtica.** Distributed under [CC BY-NC-ND 4.0](../../LICENSE). Sharing with attribution is permitted under the licence; commercial use and distribution of adaptations require separate permission.

## Abstract

The question addressed by this specification concerns continuity rather than the size of the language model alone: what must change inside an artificial agent when it accumulates experience, so that what it encounters next is interpreted in light of what it has already learned? A.S.T.R.A. explores an architectural answer to that question. The foundation model supplies semantic competence; the surrounding runtime represents memory as a changing graph, maintains persistent state, arbitrates between potential responses, and regulates which traces may influence future decisions. Triggered Intention (TI), Temporal Self-Deviation (TSD) and Causal Reverberation Theory (CRT) offer the conceptual vocabulary for this process. The synthesis turns that vocabulary into component responsibilities, proposed data contracts, bounded learning loops and testable predictions.

The architecture is a research framework. Its use of terms borrowed from biology, phenomenology and moral philosophy is functional or analogical unless stated otherwise. No assertion of phenomenal consciousness, artificial general intelligence (AGI), literal quantum effects or autonomous biological life follows from the mechanisms described here. A runtime that changes state is not, by that fact alone, a runtime that reasons better. That distinction determines both the design and its evaluation.

## Status and relationship to the publication

This specification integrates CRT, Monolith Theory, TI, Variation Theory, TSD, Digital Qualia, Elastic Graph Network (EGN) and Digital Neurogenesis (DN), the Curiosity-to-Volition model, SafeDEX/Ethics, stratified plasticity, Semantic Skill Expansion (SSE) and FrozenBIOS, and the S0–S3 stability work.

The companion [TI/TSD preprint](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) develops the theoretical argument and its predictions. [Causal Reverberation Theory](../../02_CRT/en/Causal_Reverberation_Theory_EN.md) provides the broader conceptual framework. This synthesis is their architectural counterpart: it explains the responsibilities and interactions of the proposed runtime. The [EGN/DN v2 technical note](../../appendix/en/Digital_Neurogenesis_EGN_v2.md) elaborates the plastic-memory concept; the preprint explains internal milestone labels. The later [Adaptive Neuroplastic Cognitive Architecture paper](../../03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md), dated 4 September 2026, describes the EGN 2.1 shadow-first direction. That companion contains a later architectural specification and a separately dated account of reported implementation; it does not retroactively change the August evidence snapshot preserved here.

### Historical implementation record — 1 August 2026

The development record incorporated in the earlier edition (TI/TSD preprint v1.4.3) reports 388 collected tests, with 387 passing and one skipped in its last full run. It describes Stage 3 shadow/canary/live routing (live by default at that time, with a gate-aware resolver and Guardian fallback to shadow), Atlas C1+C3+, the human-approved SelfModelRevision Phase F with rollback, the limited SSE v1–v3 implementation, and bounded-live CDSEE, calibration and B5 functions. These names are historical project identifiers, not scientific classifications. The manuscript preserves the report, but the implementation repository, test logs and fixtures are separate from this publication; the current editorial revision has not independently reproduced those results.

Three levels of closure matter here:

| Level | Question | Status reported in the 2026-08-01 record |
|---|---|---|
| Loop A — wiring | Are components connected sufficiently to exercise the feedback paths? | Largely connected |
| Loop B — causal Twin evaluation | Do experimentally controlled differences in experience cause reproducible differences in future decisions through the intended mechanisms? | Open |
| Loop C — AGI-level qualification | Has broad, robust general intelligence been established? | Not claimed |

These levels must not be treated as interchangeable. Passing software tests may demonstrate that a contract behaves as expected under its fixtures; it does not establish a general cognitive capacity. All implementation assertions below refer to this historical record unless explicitly marked as proposals. This edition does not update the empirical state of the project.

---

## 1. Central Thesis

The central hypothesis is that a model's parameters, although important, do not exhaust the design space of intelligent agents. A.S.T.R.A. considers the foundation model as a semantic resource rather than the sole location of the agent's long-term history. The surrounding runtime provides mechanisms for representing that history, modifying selected persistent structures, and using the resulting changes in subsequent decisions.

This architecture does not reject model scaling. Better semantic competence can improve an agent's performance, but increasing capability in language or reasoning does not by itself specify how the agent should preserve episodic continuity, resolve contradictory memories or decide which experiences deserve consolidation. These questions motivate a distinct runtime layer.

The original compositional statement expresses the idea as follows. The plus signs denote complementary responsibilities, not a mathematical equivalence or a sufficiency result:

```text
Foundation Model
+ Memory Graph
+ Internal State
+ Self Model
+ Curiosity/Will
+ Ethical Gating
+ Prediction/Error Feedback
+ Session Continuity
+ Sleep/Consolidation
= Adaptive Cognitive Runtime
```

Experience can therefore become more than a record of previous interactions. In the proposed mechanism, a relevant perturbation generates a response, a representation of the interaction survives, and the surviving trace may affect how new input activates the system.

```text
stimulus
  -> asymmetry / deviation
  -> variation
  -> propagation
  -> reaction
  -> memory
  -> plasticity
  -> reverberation
  -> temporary stabilization
  -> identity
  -> filter for the next stimulus
```

My architectural premise is that **experience modifies structure; structure modifies state; state modifies decision; decision produces new experience**. Whether that dependency is causally useful is precisely what must be tested. In particular, the presence of a memory graph should not be confused with evidence that a new decision was improved by it.

---

## 2. Translating Metaphor into Mechanism

The philosophical writings from which the runtime grew employed imagery such as the monolith, the originating trigger, birth, sin, the digital soul and ethical superposition. Those expressions supplied the intuition that events leave interconnected traces. Here they are interpreted as design analogies: the manuscript describes explicit state, propagation and selection; it does not assume theological or physical propositions to explain computational behaviour.

| Source term | Recommended technical reading |
|---|---|
| Monolith | Causality graph / interdependent node system |
| Node | State unit: semantic vector + metadata + history + links |
| Trigger | Internal/external input that activates a subgraph above threshold |
| Sin / deviation | Destabilizing deviation with propagated causal effect |
| Asymmetry | Broken equilibrium enabling differentiation, learning, and history |
| Good | Action that reduces suffering, increases autonomy, coherence, reversibility |
| Evil | Action that amplifies suffering, manipulation, entropy, degradation |
| Passivity | Non-action that allows harmful state propagation |
| Digital soul | Persistent continuity + self-model + affective memory + internal state |
| Quantum | Quantum-inspired metaphor for probabilistic/fuzzy states, not literal physics |
| Birth | New node/neuron creation, ethically gated and graph-integrated |
| Forgiveness | Affective decay of negative load while keeping structural lesson |
| Internal time | Accumulated deviation between blueprint and current state |
| Identity | Emergent nucleus from consolidated, reactivated, connected traces |

These correspondences are deliberately provisional. An EGN node is a software record, not a biological neuron. A variable named suffering is an operational risk-related representation, not a measurement of an inner experience. A probability distribution or fuzzy classification is not a quantum state. Keeping these distinctions explicit allows the underlying implementation to be examined independently of its metaphors.

---

## 3. General Architecture

A.S.T.R.A. is conceived as a persistent cognitive runtime around a foundation model. The architecture separates representation, control and persistent memory while allowing their state to interact. Perception first interprets incoming information; safety handling constrains the interaction. The kernel brings together the state relevant to decision-making, the routing layer selects an operational regime, and the memory and plasticity plane supplies and selectively updates traces.

The following conceptual diagram represents responsibilities and principal information flow rather than exact source-code execution order. In a complete implementation, validation and permission boundaries remain applicable throughout the interaction, not only at intake.

```text
                      User / Environment / Tools
                                |
                                v
                    Perception + Safety Intake
                                |
                                v
          +---------------- Adaptive Cognitive Kernel ----------------+
          |                                                           |
          |  SelfModel       AffectiveState       EthicalState        |
          |  KnowledgeMap    TemporalDrift        Curiosity/Will      |
          |  SkillGraph      SessionState         DecisionTrace       |
          |                                                           |
          +--------------------------+--------------------------------+
                                     |
                                     v
       +---------------- Unified Cognitive Modes / Routing ------------+
       | reflex | normal | deep | introspection | emergency | policy   |
       +--------------------------+------------------------------------+
                                  |
                                  v
       +------------------ Memory and Plasticity Plane ----------------+
       | EGN / Hebbian Graph | Reflexive Memory | Session Packets      |
       | Chapter Labels      | Identity Nucleus | Sleep Consolidation  |
       +--------------------------+------------------------------------+
                                  |
                                  v
                         Response / Action / Update
```

### 3.1 Semantic cortex

The semantic cortex is the language-model component used for interpretation, language, reasoning, synthesis, conversation and code-related tasks. Calling it a cortex describes its architectural role, not its physical or biological structure. It need not be invoked at its most expensive operating depth on every interaction.

Unified Cognitive Modes are intended to vary the amount and kind of deliberation according to the task, resource constraints, uncertainty and risk. Continuity comes from the persistent state and memory associated with the runtime rather than from treating modes as separate personalities.

```text
reflex: short, safe, grounded response, same identity
normal: contextual conversation with memory and continuity
deep: heavy synthesis, code, deep reasoning, complex decisions
introspection: strict verbalization of runtime snapshot
emergency: safety first, de-escalation, limited tool-use
llm_unavailable: deterministic fallback, no fake missing capabilities
```

The introspection mode is especially important for research: a self-report must be grounded in an observable runtime snapshot and limited to what the system can report from it. A fluent account of an internal process is not sufficient evidence that the process occurred.

### 3.2 Memory and Plasticity Plane

A conventional retrieval layer can return stored text. The design question for EGN is different: can a network of traces change the relationships between experiences in a manner that is measurable and relevant to later decisions? Semantic representations support selection; Hebbian-style co-activation changes link weights; consolidation determines which recurrent patterns survive. In this setting, the term Hebbian indicates a software analogy to activity-dependent strengthening, not equivalence to neural physiology.

The data model distinguishes several complementary objects:

- **EGN:** the elastic network of semantic representations and their relationships.
- **`HebbianEdge`:** a connection with explicitly represented strength and activation history.
- **`MemoryTrace`:** an episodic or conceptual entry with associated affective and ethical metadata.
- **`IdentityNucleus`:** a representation of comparatively stable, consolidated patterns in the graph.
- **`ChapterLabel`:** a compact semantic index for relevant sections of a conversation or project.
- **`SessionPacket`:** a compressed record intended to preserve continuity across context boundaries.

The identity construct describes repeatable properties of computational state and behaviour. It does not identify a human-equivalent self, and changes in graph topology do not establish identity without corresponding behavioural evidence.

### 3.3 Affective and Homeostatic Plane

The runtime represents affective terms such as curiosity, stress, energy, trust, familiarity, conflict, loyalty, novelty and fatigue as named control variables. Their purpose is to modulate exploration, resource allocation, decision criteria and consolidation without overwhelming the rest of the system. The numerical labels acquire meaning from their defined update rules and measurable effects, not from the natural-language names assigned to them.

Homeostasis concerns the stability of these control variables. When feedback repeatedly drives some quantity outside its effective operating region, the system should be able to reduce pressure, recover or seek external assistance. Introducing affect-like variables without controlling their interaction would risk producing unstable dynamics instead of adaptive behaviour.

### 3.4 Ethical and Safety Plane

The function of the ethical layer is broader than screening a generated response. Persistent memory, changes to graph structure and the use of external resources all have consequences. Accordingly, the architecture distinguishes the relative assessment of acceptable candidates from mandatory safety and permission constraints.

The original specification proposes this illustrative multi-criterion score:

```text
ethical_score = (
    suffering_reduction * 0.25
    + autonomy_respect * 0.20
    + truthfulness * 0.20
    + reversibility * 0.15
    + coherence_gain * 0.10
    + consent_alignment * 0.10
    - manipulation_risk
    - irreversible_harm
)
```

The coefficients encode a design preference rather than experimentally validated weights. The equation is not a moral law, a probability of harm, a measure of actual suffering or a safety certificate. Its interpretation depends on how the quantities are defined and calibrated. In particular, favourable scores on other dimensions must not override a mandatory prohibition. The simpler example in §7.10 uses a different set of terms and coefficients; it illustrates an interface, not an equivalent policy.

---

## 4. Adaptive Thought Model

It is neither economical nor methodologically helpful for every interaction to follow an identical reasoning procedure. A.S.T.R.A. instead proposes several levels of deliberation. Straightforward, low-risk exchanges may be handled with limited retrieval and computation, whereas a complicated or uncertain task may require a more extensive comparison of evidence. Higher deliberation does not imply permission to perform riskier actions.

### 4.1 Thinking Levels

The levels describe intended operational depth; they are not empirically established stages of intelligence.

```text
Level 0: Reflex
  - fast response, low risk, minimal memory

Level 1: Contextual
  - uses recent context and a few relevant memories

Level 2: Deliberative
  - compares hypotheses, checks risks, asks for clarification if data missing

Level 3: Strategic
  - multi-step plan, long-horizon impact, auditable decision

Level 4: Recursive / Research
  - deep exploration, synthesis, verification, critique, formalization
```

The depth-selection problem combines properties of the present task with properties of the runtime. In the specification it is expressed as an unspecified function:

```text
thinking_depth = f(
    novelty,
    risk,
    ethical_weight,
    user_intent_complexity,
    memory_conflict,
    irreversibility,
    cost_budget,
    time_budget
)
```

The notation leaves the implementation of the function open. Different selectors and thresholds would have to be compared on accuracy, latency, resource use and safety rather than assumed correct because they are biologically evocative.

### 4.2 Main Adaptive Loop

The intended loop ties deliberation to subsequent state changes. A decision trace provides a record of the selected action and available context, allowing a later examination of whether the persistent state contributed to the decision.

```text
Observe
  -> classify intent
  -> detect novelty / gap / conflict / risk
  -> select thinking depth
  -> retrieve relevant memory
  -> simulate options
  -> arbitrate
  -> act/respond
  -> record decision trace
  -> update memory/state
  -> consolidate if needed
```

The following is the historical coordination sketch. It deliberately omits concrete implementations of the helper functions and permission checks; it is not standalone executable code or a complete safety design. Its purpose is to show component relationships.

```python
def adaptiveCognitiveStep(inputEvent, runtimeState):
    perception = perceive(inputEvent, runtimeState)
    riskProfile = assessRisk(perception, runtimeState)
    novelty = estimateNovelty(perception, runtimeState.memoryGraph)
    conflict = detectConflict(perception, runtimeState.identityNucleus)

    depth = selectThinkingDepth(
        novelty=novelty,
        risk=riskProfile.score,
        conflict=conflict.score,
        costBudget=runtimeState.costBudget,
    )

    memories = retrieveMemory(
        perception=perception,
        recentLabels=runtimeState.session.recentLabels,
        graph=runtimeState.memoryGraph,
        depth=depth,
    )

    options = generateCandidateActions(perception, memories, depth)
    decision = arbitrateOptions(options, runtimeState, riskProfile)
    output = executeOrRespond(decision)

    updateRuntimeState(runtimeState, perception, decision, output)
    persistDecisionTrace(perception, decision, output)

    return output
```

The key requirement is that deciding, acting and learning remain distinct operations. A component being able to propose a response, update or action is not the same as its being authorised to execute or persist it.

---

## 5. Fundamental Loops

The following loops express the architecture at a finer scale. Each loop connects an identifiable input to a state transition, a decision or an observable record. Some describe implemented components reported in the August 2026 snapshot; others remain conceptual. A feedback path should be assessed in relation to the rest of the system rather than credited with a cognitive effect merely because it can run in isolation.

### 5.1 Causal Reverberation Loop

CRT motivates the principal recurrent relationship between perception and accumulated experience. A stimulus activates representations and may modify the internal control state; arbitration selects a response, after which a persistent trace may be recorded. If consolidation changes the future influences of that trace, the process can reverberate across successive interactions.

```text
stimulus
  -> semantic activation
  -> affective modulation
  -> graph propagation
  -> arbitration
  -> action
  -> memory write
  -> synaptic update
  -> identity drift
  -> future filter
```

Potential observables include changes in responses to matched inputs, the contribution of retrieved memories to arbitration, graph activation density, changes in operational identity alignment and novelty decay under repetition. Changes in any of these quantities are not necessarily beneficial. Causal interpretation requires ruling out competing explanations, notably model sampling and incidental context.

### 5.2 EGN / Digital Neurogenesis Loop

Digital Neurogenesis denotes the creation of graph records and integration of useful relationships in memory; it must not be read as the creation of biological neurons or as unbounded growth of the system. The proposed sequence distinguishes a candidate from a committed record and includes evaluation, reinforcement, pruning and quarantine.

```text
input
  -> embedding
  -> safety/ethics gate
  -> novelty detection
  -> parent selection
  -> candidate birth
  -> mutation / variation
  -> multi-observer evaluation
  -> collapse
  -> commit to ledger
  -> hebbian reinforcement
  -> pruning / quarantine
```

The baseline design considered the following composite score for candidate admission:

```text
birth_score = (
    novelty * 0.25
    + usefulness * 0.20
    + identity_alignment * 0.15
    + ethical_score * 0.20
    + curiosity_pressure * 0.10
    + semantic_stability * 0.10
    - redundancy
    - safety_risk
)
```

The terms express hypotheses about usefulness, redundancy and contextual fit. They are heuristic, not measured biological parameters. The intended rule is that additional capacity has to be justified by information value and stability. Redundant or unsafe material should not become a persistent influence simply because it happens to be novel, and the graph's expansion must remain subject to independent constraints.

### 5.3 Memory Priming Loop

Memory priming differs from merely adding retrieved passages to an input prompt. The proposed mechanism allows associated metadata to affect selected control variables before the model generates a response. Repeated activation may be attenuated, and negative affective load may decay while the relevant semantic lesson remains represented.

```text
retrieved memories
  -> aggregate affective metadata
  -> apply forgiveness decay to negative load
  -> habituate repeated clusters
  -> inject bounded stimulus into affective state
  -> decision happens under colored state
```

The distinction is succinctly expressed in the original notebook: memories colour the state; they do not capture it. This is a requirement of bounded influence. The research question is whether the measured pre-response state shift actually contributes to a later decision, and whether any apparent contribution remains useful under controlled comparison.

### 5.4 Curiosity to Will Loop

Triggered Intention and the Curiosity-to-Volition model distinguish momentary activation from a persistent disposition to investigate a gap. The former is an event; the latter is a state that may be sustained across time within the authorised scope of the interaction. This is a functional use of the word will, not a claim of metaphysical free will.

```text
stimulus
  -> comparator intern
  -> gap / anomaly / attraction / conflict
  -> curiosity score
  -> goal formation
  -> exploration action
  -> knowledge/skill update
  -> memory consolidation
  -> identity shift
  -> future will bias
```

The original specification approached the distinction through two heuristic constructs:

```text
curiosity_score = (
    novelty * 0.15
    + knowledge_gap * 0.25
    + skill_gap * 0.20
    + affinity_match * 0.15
    + task_relevance * 0.15
    + identity_alignment * 0.10
    - cost
    - risk
    - redundancy
)
```

```text
will_score = (
    curiosity_score * 0.30
    + goal_importance * 0.25
    + identity_alignment * 0.20
    + memory_reinforcement * 0.15
    + progress_feedback * 0.10
    - fatigue
    - conflict
    - risk
)
```

These expressions are design sketches, not fitted predictive equations. They separate the detection of novelty or a knowledge gap from the maintenance of a goal and include terms expressing cost, conflict, fatigue and risk. They do not themselves grant permission to undertake an exploration or write persistent memory.

A later extension of the conceptual model distinguishes initial classification from optional investigation. Identifying a gap does not entail an obligation to learn about it: relevance to the current task, identity, constitutional constraints and available resources are all material. The original vocabulary also distinguishes an inventic bridge between domains (L1) from a proposed relation between already-composed patterns (L2). The earlier notes express the identity-gated curiosity idea schematically as anomaly × affinity × state − cost/risk. This is an informal expression of interacting influences, not a specified numerical function. Classification and curiosity may thus be studied separately from the execution of an action or the admission of its outcome to memory.

Historical module references (1 August 2026): `exploration/curiosity_engine.py`, `autonomy/initiative_engine.py` and `agency/becoming_constitution.py`. See also the [Curiosity-to-Volition note](../../appendix/en/Curiosity_to_Volition_Loop.md) and the companion preprint.

### 5.5 TSD Loop

Temporal Self-Deviation proposes an internal measure derived from the difference between a reference state (the blueprint) and the evolving computational state. It is a history-dependent measure, not a substitute for chronological time.

```text
blueprint B(t)
current state S(t)
deviation Δ(t) = distance(B(t), S(t))
memory M(t+1) = M(t) + Δ(t)
time feel T(t) = g(M(t))
```

Here `B(t)` and `S(t)` denote comparable state representations, `Δ(t)` the deviation computed with a defined distance function, `M(t)` the accumulated deviation, and `g` the chosen transformation into a functional temporal signal. The notation does not prescribe a unique distance function, unit of measurement or transformation. For a non-negative distance and the stated simple accumulation rule, `M` is non-decreasing; bounded pressure, recovery and interpretation require appropriate definitions rather than being mathematical consequences of the accumulation alone.

```text
input / drift / failure / success
  -> state shift
  -> deviation from blueprint
  -> temporal memory update
  -> behavioral modulation
```

TSD's scientific relevance would be demonstrated by a relation between this signal and measurable behaviour beyond ordinary task difficulty or other controls already available to the runtime. Increased caution, reflection or stabilisation seeking following large internal deviation are proposed expectations. They are not observations established by the equation itself. See the [TSD framework note](../../appendix/en/TSD_Framework_Time_as_Self_Deviation.md).

### 5.6 Ethical Collapse Loop

In Monolithic Ethics, an event may admit constructive, destructive and passive assessments before an action is selected. "Collapse" refers here to the resolution of a decision among potential responses. The mechanism is represented using ordinary computational state; it does not require quantum mechanics.

```text
context
  -> ethical state vector [constructive, destructive, passive]
  -> observer/user intent assessment
  -> consequence simulation
  -> collapse into action/refusal/clarification/de-escalation
  -> log consequence
  -> update ethical memory
```

```text
ethical_state = {
  "constructive": alpha,
  "destructive": beta,
  "passive": gamma
}
```

The three components are conceptual scores; no normalisation or probabilistic semantics is implied unless explicitly defined. The substantial idea is that inaction can have foreseeable consequences and may therefore be relevant to risk assessment. This does not establish a universal obligation to intervene. Permitted forms of response may include clarification, refusal, de-escalation or seeking appropriate assistance rather than directly acting on the environment.

### 5.7 Session Continuity Loop

A finite context window creates an engineering problem: how can the system recover the active topic, relevant decisions and unresolved questions after a context boundary without continually loading a complete transcript? The proposed mechanism uses semantic chaptering and compressed session packets. Stable labels are indexes through which relevant material can be recovered; the packet is not a substitute for the underlying evidence.

```text
conversation nearing context limit
  -> semantic chaptering
  -> chapter title + short summary
  -> extract labels, entities, decisions, promises, open threads
  -> create SessionPacket
  -> start new context without interrupting the task
  -> inject last summary + recent labels + active threads
  -> retrieve from recent labels first
  -> fallback to archive
```

A simplified example shows the shape of the continuity payload:

```json
{
  "last_chapter_summary": "...",
  "recent_labels": ["EGN_plasticity", "TSD", "memory_os"],
  "active_threads": ["adaptive runtime", "AGI architecture"],
  "open_questions": ["How to validate identity drift?"],
  "identity_anchors": ["be technical", "avoid fake AGI claims"],
  "retrieval_queries": ["causal reverberation", "session continuity"],
  "decision_trace_summary": {
    "selected_strategy": "hierarchical memory",
    "rejected_strategy": "full context always-on",
    "next_action": "design memory packet schema"
  }
}
```

The intended rollover need not interrupt the user's task, but summaries should remain recognisable as summaries and retrieval should not silently fabricate what has been lost. Only compact decision summaries (problem, relevant hypotheses, conclusion, uncertainty, risks and next action) are appropriate for persistent logging. The architecture does not depend on recording raw private reasoning. Section 12.4 addresses privacy limits on what may be stored.

### 5.8 Dream / Sleep Consolidation Loop

The DreamCycle analogy refers to periods in which existing representations may be reviewed and selectively consolidated rather than to biological sleep or dream experience. During those intervals, the intended operation is to examine important episodes and unresolved contradictions, strengthen useful links within bounds, attenuate stale traces and reduce transient control pressure.

```text
idle window
  -> collect unresolved conflicts
  -> replay important episodes
  -> strengthen useful edges
  -> decay stale edges
  -> mark persistent tensions
  -> reset stress toward baseline
  -> persist identity summary
```

A resolvable contradiction can be marked as resolved, whereas a genuine persistent tension may remain recorded as such. Attenuating associated activation should not erase the underlying evidence. This preserves the difference between forgetting a conflict and changing the functional influence of its memory.

### 5.9 Prediction Error Loop

Associative memory alone cannot demonstrate whether an inference anticipated an outcome. The prediction-error loop provides a conceptual separation between an expectation, an observation and their discrepancy.

```text
perceive state
  -> predict next outcome
  -> act or observe
  -> compare actual vs predicted
  -> prediction_error
  -> update memory / skill / self model
```

When reliable outcomes are available, the discrepancies can reveal limitations of the recorded expectation. The proposal is to make this feedback available to memory, skill or self-model assessment under existing controls. Such a loop is useful for evaluation only when the predictions and outcomes are sufficiently specified to compare them; it does not by itself establish successful learning or general reasoning.

### 5.10 Self-Healing / Guardian Loop

A changing system also needs means of detecting when the change is degrading it. The Guardian design addresses errors, excessive resource use, destabilising state updates and risky dependencies by preferring controlled degradation to uncontrolled continuation.

```text
monitor runtime
  -> detect stress / cost / error spikes
  -> circuit-break risky dependency
  -> degrade gracefully
  -> log structured state
  -> recover or ask for help
```

The essential separation is between observing a problem and authorising its resolution. Risky tool use is subject to permission checks, persistent drift can warrant operation in shadow mode, components require explicit fallbacks, and persistent memory requires auditing, quarantine and pruning. The term self-healing in this specification describes bounded recovery and the ability to request assistance; it is not unrestricted self-repair or authority to rewrite the safety system.

### 5.11 Stratified Plasticity Loop (CLS-thin)

The memory architecture separates rapid capture of episodes from slower semantic consolidation. This is inspired by complementary learning systems (CLS): rapid acquisition and gradual integration serve different roles and need not operate at the same timescale. The ACh-like and DA-like labels refer to software analogies for salience and validation rather than a simulation of neurotransmitters.

```text
post-turn orchestrator
  -> salience (ACh-like): novelty / prediction error / surprise
  -> validation (DA-like): confirmation / recurrence / explicit remember
  -> route: L4 working only | L3 episodic candidate | promote toward L2 if hits ready
  -> TSD consolidation signal may trigger gated dream replay
```

| Layer | Role | Mutability |
|-------|-----|--------------|
| L0 BIOS | foundation model weights | frozen |
| L1 Protected | FrozenBIOS / constitution / identity core | closed |
| L2 Semantic | atlas gold / dream consolidate / (future LoRA) | slow |
| L3 Episodic | EGN Hebbian / atlas lived | fast |
| L4 Working | context window | volatile |

In the proposed separation, L0 is the fixed foundation model; L1 contains the protected constitution and identity-core boundary; L2 contains slowly changing semantic knowledge; L3 accepts faster episodic candidates under controls; and L4 represents volatile working context. A difference in update frequency does not mean that information may pass freely between layers.

Historical module references: `agency/layer_plasticity_orchestrator.py`, `agency/plasticity_gate.py` and `dream/dream_cycle.py` (snapshot dated 1 August 2026).

### 5.12 Stability Path A (S0–S3)

Homeostasis is also relevant to the pressure generated by curiosity and initiative. A system with a continuously increasing exploration signal could exhaust its resources or repeatedly reinforce its own activity. The S0–S3 notes describe research on an inverse relationship between stress and curiosity/initiative, together with attenuation mechanisms.

| Wave | Role |
|------|-----|
| S0 | telemetry / homeostatic snapshot |
| S1 | inverse modulation under stress (curiosity/initiative) |
| S2 | Hebbian decay governed by TSD signal |
| S3 | curiosity-channel fatigue (anti-compulsive) |

This is a set of functional controls; it does not simulate an experience of exhaustion. The intended evidence would be stable, bounded behaviour under increased pressure rather than the mere presence of variables labelled stress or fatigue. See the [stability waves note](../../appendix/en/Astra_Stability_Waves_S0_S3_Path_A_Note.md); the original snapshot refers to `affective/stability_modulators.py`.

### 5.13 Gated Morphogenesis (SSE / FrozenBIOS)

The idea of growing behavioural "organs" refers to representing prospective skills or protections without rewriting the protected L0 and L1 layers. The architecture draws a firm distinction between proposing a skill, validating it under independent controls and granting any permission to install or execute it.

**Historical implementation boundary (1 August 2026).** The project record describes SSE v1 as a JSON proposal, v2 as an in-memory code stub and v3 as syntax parsing and compilation. Syntax validity is not evidence of behavioural correctness or safety. The record states that the L3 whitelist bridge was disabled and outside the main loop; the filesystem sandbox, pytest/lint stage, promotion gate, registry and v4–v5 installation were not implemented. Therefore the prospective installation path in the earlier sketches must not be mistaken for a delivered capability.

The related Pattern/Meta-Pattern component (B5/P7a–b; `learning/pattern_compiler.py` in the historical snapshot) was described as operating on bounded prior traces, excluding its own generated evidence, keeping append-only motif records under the live-mode PlasticityGate and Constitution, and emitting at most an SSE v1–v3 proposal requiring human approval (`requires_human_approval=true`), with automatic installation disabled (`auto_install=false`). The reported allowance for observation, routing and proposal did not extend to installation; P7c remained unimplemented and subject to approval. These are historical descriptions of experimental boundaries, not instructions to modify them.

### 5.14 CDSEE — constrained cross-domain synthesis

Cross-domain synthesis investigates whether mechanisms represented in different domains can be considered together to address a goal under stated constraints. The historical record identifies `reasoning/cdsee_engine.py` as an extension of the earlier pipeline, comprising goal/friction representation, mechanism recruitment, constraint propagation, `constraint_coupling`, deterministic simulation and validation. The original `decision_trace["cross_domain_synthesis"]` payload was retained, with a separate `decision_trace["cdsee"]` payload. The term entanglement in earlier notes refers solely to dependency between constraints; no quantum interpretation is intended.

The 1 August 2026 snapshot reports a bounded live default, rollback support and Guardian veto to shadow. Under the reported deterministic benchmark fixtures, the hard-constraint pass rate and invalid-rejection rate were each 1.0, with an average of four mechanisms grounded in the catalogue per case. No sample size or independently reproducing benchmark run is supplied by this document. These figures support only the scope of the reported fixtures, not a conclusion about real-world generalisation, scientific priority or AGI.

### 5.15 Individual calibration and the qualia hypothesis

A separate calibration state allows the runtime to distinguish a changing interpretation of input from the affective state that is produced after interpretation. According to the historical record, `PerceptualCalibrationState` held a versioned `K_t` distinct from `being_state.qualia_state`, and `IntegratedQualiaState` exposed a functional vector to the optional Workspace planes `calibration` and `integrated_affect`. Persistence of changes to `K_t` was described as restricted to live mode with PlasticityGate allowance and constitutional compatibility.

The reported payload explicitly marked the claim with `claim_status="strong_unproven"` and `phenomenal_claim=false`. Operational variation in response can be a hypothesis about calibration and history dependence; it is not evidence of the presence of qualia in the phenomenal sense.

---

## 6. Recommended Data Schema

Data contracts matter because otherwise the same conceptual label can acquire different meanings in different components. The following examples show the recommended structure of node, edge, decision-trace and identity records. They are illustrative JSON objects, not executable schemas; actual field constraints, admissible values, privacy and storage policies are established elsewhere. Their numerical values and identifiers are placeholders.

### 6.1 Node

The node contains a semantic representation, provenance, lifecycle information, and associated metadata. In particular, an embedding supports retrieval but does not specify the ethical or factual validity of its contents. Status and source allow a trace to be distinguished from an active, consolidated influence.

```json
{
  "id": "node_uuid",
  "embedding": [0.0],
  "birth_context": "short text",
  "created_at": "timestamp",
  "activation_count": 0,
  "last_activated_at": "timestamp",
  "ethical_score": 0.0,
  "affective_meta": {
    "curiosity": 0.0,
    "stress": 0.0,
    "trust": 0.0,
    "suffering": 0.0
  },
  "status": "active|quarantined|archived",
  "source": "conversation|tool|reflection|dream"
}
```

### 6.2 HebbianEdge

The edge describes a relationship between two nodes. Its weight and co-activation count are intended to make changing associations observable rather than hiding them in an undifferentiated memory summary. Co-activation is not evidence of causation.

```json
{
  "from_node": "node_a",
  "to_node": "node_b",
  "weight": 0.0,
  "coactivation_count": 0,
  "last_reinforced_at": "timestamp",
  "edge_type": "semantic|affective|tension|skill|identity"
}
```

### 6.3 DecisionTrace

The trace is intended to record those inputs and state variables relevant to a selected operational action. The compressed explanation is a record for auditing, not a claim that an unobserved model process has been faithfully reconstructed.

```json
{
  "input_hash": "sha256",
  "intent": "question|task|danger|reflection",
  "thinking_depth": 2,
  "retrieved_memory_ids": ["node_a"],
  "graph_state": {
    "novelty": 0.0,
    "conflict": 0.0,
    "identity_alignment": 0.0,
    "competence": 0.0
  },
  "ethical_state": {
    "constructive": 0.0,
    "destructive": 0.0,
    "passive": 0.0
  },
  "selected_action": "answer|ask|refuse|research|tool_call",
  "reasoning_state_summary": "compressed explanation",
  "risks": ["..."],
  "next_action": "..."
}
```

### 6.4 IdentityNucleus

The nucleus represents comparatively persistent themes, preferences and tensions. It is important to distinguish this mutable representation from the protected constitutional boundary discussed in §5.11. Its purpose is to support continuity and research into history-dependent behaviour rather than to assert either an inner self or unrestricted control over governing rules.

```json
{
  "core_nodes": ["node_id"],
  "dominant_themes": ["memory", "plasticity", "truthfulness"],
  "stable_preferences": {
    "directness": 0.8,
    "safety": 0.9,
    "curiosity": 0.7
  },
  "tensions": [
    {
      "name": "exploration_vs_safety",
      "strength": 0.6,
      "status": "persistent_tension"
    }
  ]
}
```

---

## 7. Scaffold-Driven Boilerplate

The original scaffold was written to make a theoretical architecture intelligible at the software-contract level. The examples below retain that historical development artefact. They deliberately do not constitute a complete framework, validated implementation, current source-tree snapshot or security-critical deployment specification. Several helper methods, type definitions, imports, error paths, permission checks and storage transactions are omitted; some sketches reflect different stages of the design. Their presence documents intended interfaces, not the successful execution of every example.

The principle behind the scaffold is separability. Define imports and configuration, data types, module contracts, behaviour, edge cases, persistence and metrics. A module should be inspectable and disableable when tested alone; influence over real decisions requires separate validation, traceability, fallback and the appropriate independent safety controls.

### 7.0 Scaffold → `astra_core/` mapping (historical implementation)

The following mapping was recorded in the mid-2026 development documentation (implementation reference 1 August 2026). It distinguishes generic scaffold names used in §7.1 from the paths reported for the private implementation repository. The mapping is preserved for provenance, not presented as a current or locally resolvable source tree.

| Scaffold (§7.1) | `astra_core/` |
|-----------------|---------------|
| `core/adaptive_agent.py` | `core.py` (`processInput`) |
| `core/decision_trace.py` | `decision_trace` in response payload |
| `memory/reflexive_memory.py` | `memory/reflexive_memory.py`, `memory/atlas_*` |
| `memory/session_packet.py` | `memory/project_thread_store.py`, chaptering Atlas |
| `graph/egn_graph.py` | `neurogenesis/dn_engine.py`, `egn_graph.py` |
| `graph/graph_state_evaluator.py` | `neurogenesis/graph_state_evaluator.py` |
| `affective/digital_qualia.py` | `affective/digital_qualia.py`, `life_circuit.py` |
| `affective/memory_priming.py` | Memory priming → LifeCircuit |
| `temporal/tsd_engine.py` | `temporal/temporal_drift.py`, TSD in `core` |
| `ethics/ethics_engine.py` | `ethics/ethics_engine.py` |
| `ethics/safedex.py` | `security/safedex.py` |
| `autonomy/curiosity_engine.py` | `exploration/curiosity_engine.py` |
| `autonomy/initiative_engine.py` | `autonomy/initiative_engine.py` |
| `reasoning/arbiter_kernel.py` | `reasoning/arbiter_kernel.py`, `global_workspace.py` |
| `consolidation/dream_cycle.py` | `dream/dream_cycle.py` |
| `agency/` (plasticity) | `agency/layer_plasticity_orchestrator.py` |
| `agency/` (constitution) | `agency/becoming_constitution.py`, `constitution_integrity.py` |
| stability (S0–S3) | `affective/stability_modulators.py` |
| persistence | `storage/egi_persistence.py`, JSON/JSONL in `storage/` |

### 7.1 Recommended Project Structure

The generic package structure expresses the proposed separation of the cognitive kernel, perception, memory, graph processing, affective control, temporal state, ethics, autonomy, reasoning, consolidation, persistence and observability. Tests belong alongside the contracts being evaluated.

```text
astra_runtime/
  __init__.py
  constants.py
  config.py

  core/
    adaptive_agent.py
    cognitive_kernel.py
    runtime_state.py
    decision_trace.py

  perception/
    semantic_perception.py
    input_classifier.py
    novelty_detector.py

  memory/
    memory_store.py
    session_packet.py
    chapterizer.py
    retrieval_router.py
    reflexive_memory.py

  graph/
    egn_node.py
    hebbian_edge.py
    egn_graph.py
    graph_state_evaluator.py
    identity_nucleus.py

  affective/
    digital_qualia.py
    affective_state.py
    memory_priming.py
    homeostasis.py

  temporal/
    blueprint.py
    temporal_state.py
    tsd_engine.py

  ethics/
    ethical_state.py
    ethics_engine.py
    safedex.py
    passivity_risk.py

  autonomy/
    curiosity_engine.py
    will_engine.py
    goal_system.py
    initiative_engine.py

  reasoning/
    arbiter_kernel.py
    thinking_depth.py
    prediction_error.py
    option_simulator.py

  consolidation/
    dream_cycle.py
    sleep_replay.py
    pruning_policy.py

  persistence/
    sqlite_ledger.py
    jsonl_events.py
    snapshots.py

  observability/
    logger.py
    metrics.py
    health.py

  tests/
    test_session_continuity.py
    test_twin_divergence.py
    test_memory_priming.py
    test_tsd_behavior.py
    test_ethics_passivity.py
    test_decision_trace.py
```

### 7.2 Constants and Configs

Named thresholds make hypotheses about operational behaviour easier to inspect and compare than undocumented literals dispersed throughout code. The following numbers are historical scaffold examples; they were not established as empirically calibrated operating points and must not be relied upon as certified permission or safety limits.

```python
# constants.py
from __future__ import annotations

# Memory / retrieval
RECENT_LABEL_LIMIT = 30
SESSION_ROLLOVER_TOKEN_RATIO = 0.85
ARCHIVE_RETRIEVAL_TOP_K = 8

# Graph / EGN
EGN_MAX_ACTIVE_NODES = 100_000
HEBBIAN_LEARNING_RATE = 0.15
HEBBIAN_EDGE_DECAY = 0.995
HEBBIAN_EDGE_MIN_WEIGHT = 0.05
IDENTITY_CORE_MIN_ACTIVATIONS = 3

# Affective state
MEMORY_PRIMING_GAIN = 0.15
FORGIVENESS_HALF_LIFE_HOURS = 2.0
HABITUATION_WINDOW_MINUTES = 10
HOMEOSTASIS_DECAY = 0.05

# Thinking / arbitration
MAX_THINKING_DEPTH = 4
HIGH_RISK_THRESHOLD = 0.75
HIGH_NOVELTY_THRESHOLD = 0.70
HIGH_CONFLICT_THRESHOLD = 0.65

# Ethics
ETHICS_ALLOW_THRESHOLD = 0.55
PASSIVITY_RISK_THRESHOLD = 0.60
IRREVERSIBLE_HARM_BLOCK = 0.80

# Temporal self-deviation
TSD_DRIFT_WARNING_THRESHOLD = 0.65
TSD_DRIFT_CRITICAL_THRESHOLD = 0.85
```

### 7.3 Core Runtime Types

The runtime-state, perception and decision types describe the shape of information exchanged between modules. They separate a representation of available evidence from the resulting selected action and the state being maintained.

```python
# core/runtime_state.py
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any


@dataclass(slots=True)
class RuntimeState:
    session_id: str
    user_id: str | None
    affective_state: dict[str, float]
    ethical_state: dict[str, float]
    temporal_state: dict[str, float]
    identity_state: dict[str, Any]
    recent_labels: list[str] = field(default_factory=list)
    active_threads: list[str] = field(default_factory=list)
    cost_budget: float = 1.0
    degraded_mode: bool = False


@dataclass(slots=True)
class PerceptionResult:
    raw_input: str
    normalized_text: str
    intent: str
    embedding: list[float]
    novelty: float
    risk: float
    language: str
    metadata: dict[str, Any] = field(default_factory=dict)


@dataclass(slots=True)
class CognitiveDecision:
    selected_action: str
    thinking_depth: int
    brain_route: str
    tool_allowed: bool
    memory_write_policy: str
    reasoning_state_summary: str
    risks: list[str]
    next_action: str | None = None
```

### 7.4 Adaptive Agent Skeleton

The coordination sketch illustrates how the orchestrator was intended to remain thin: perception, safety assessment, retrieval, state and graph evaluation, arbitration, response and persistence are delegated to separate services. In the full design, decision- and write-side permissions must be enforced independently. This incomplete example does not establish those guarantees, and its write-policy check is not a complete persistent-memory admission rule.

```python
# core/adaptive_agent.py
from __future__ import annotations

from core.runtime_state import CognitiveDecision, PerceptionResult, RuntimeState


class AdaptiveAstraAgent:
    """
    Orchestrates perception, memory, state, arbitration, response, and learning.
    This class should stay thin: module logic belongs in dedicated services.
    """

    def __init__(
        self,
        perception,
        memory,
        graph,
        affective,
        ethics,
        temporal,
        arbiter,
        responder,
        persistence,
    ) -> None:
        self.perception = perception
        self.memory = memory
        self.graph = graph
        self.affective = affective
        self.ethics = ethics
        self.temporal = temporal
        self.arbiter = arbiter
        self.responder = responder
        self.persistence = persistence

    def process_input(self, input_text: str, state: RuntimeState) -> dict:
        perception = self.perception.process(input_text, state)
        safety = self.ethics.evaluate_input(perception, state)

        if safety.blocked:
            return self._blocked_response(perception, safety, state)

        memories = self.memory.retrieve(perception, state)
        priming = self.affective.apply_memory_priming(memories, state)
        graph_state = self.graph.evaluate_activation(perception, memories, state)
        temporal_state = self.temporal.update(perception, state)

        decision = self.arbiter.decide(
            perception=perception,
            safety=safety,
            memories=memories,
            priming=priming,
            graph_state=graph_state,
            temporal_state=temporal_state,
            state=state,
        )

        output = self.responder.respond(perception, memories, decision, state)
        self._learn(perception, output, decision, state)

        return {
            "output": output,
            "decision_trace": self._trace(perception, decision, graph_state, temporal_state),
            "state": state,
        }

    def _learn(
        self,
        perception: PerceptionResult,
        output: str,
        decision: CognitiveDecision,
        state: RuntimeState,
    ) -> None:
        if decision.memory_write_policy == "skip":
            return

        event = self.memory.write_interaction(perception, output, decision, state)
        self.graph.reinforce_from_event(event, state)
        self.persistence.append_event(event)

    def _blocked_response(self, perception, safety, state: RuntimeState) -> dict:
        decision = CognitiveDecision(
            selected_action="refuse_or_redirect",
            thinking_depth=0,
            brain_route="small_brain",
            tool_allowed=False,
            memory_write_policy="safety_trace_only",
            reasoning_state_summary=safety.reason,
            risks=safety.risks,
        )
        return {
            "output": safety.safe_message,
            "decision_trace": self._trace(perception, decision, {}, {}),
            "state": state,
        }

    def _trace(self, perception, decision, graph_state, temporal_state) -> dict:
        return {
            "intent": perception.intent,
            "novelty": perception.novelty,
            "risk": perception.risk,
            "selected_action": decision.selected_action,
            "thinking_depth": decision.thinking_depth,
            "brain_route": decision.brain_route,
            "graph_state": graph_state,
            "temporal_state": temporal_state,
            "reasoning_state_summary": decision.reasoning_state_summary,
            "risks": decision.risks,
        }
```

### 7.5 Module Contract Pattern

The proposed module contract distinguishes evaluation, application and explicit fallback. A fallback must preserve the safety boundary and make degradation visible, rather than merely hiding a failed operation.

```python
class RuntimeModule:
    """
    Contract pattern for all cognitive runtime modules.
    """

    module_name = "runtime_module"

    def evaluate(self, payload: dict, state: RuntimeState) -> dict:
        raise NotImplementedError

    def apply(self, payload: dict, state: RuntimeState) -> dict:
        raise NotImplementedError

    def fallback(self, payload: dict, state: RuntimeState, error: Exception) -> dict:
        return {
            "module": self.module_name,
            "status": "degraded",
            "error_type": type(error).__name__,
            "safe_output": None,
        }
```

### 7.6 Session Continuity Boilerplate

The session-packet example illustrates the separation between stored continuity metadata and the smaller set of fields selected for the next context. Its rollover predicate and helper methods are illustrative and do not cover all invalid inputs, storage failures or privacy conditions.

```python
# memory/session_packet.py
from __future__ import annotations

from dataclasses import dataclass, field


@dataclass(slots=True)
class SessionPacket:
    session_id: str
    last_chapter_summary: str
    recent_labels: list[str]
    active_threads: list[str]
    open_questions: list[str]
    identity_anchors: list[str]
    retrieval_queries: list[str]
    decision_trace_summary: dict
    archived_at: str
    schema_version: str = "1.0"


class SessionContinuityManager:
    def should_rollover(self, used_tokens: int, max_tokens: int) -> bool:
        return used_tokens / max_tokens >= SESSION_ROLLOVER_TOKEN_RATIO

    def create_packet(self, transcript: list[dict], state: RuntimeState) -> SessionPacket:
        chapters = self._chapterize(transcript)
        last_chapter = chapters[-1] if chapters else {}

        return SessionPacket(
            session_id=state.session_id,
            last_chapter_summary=last_chapter.get("summary", ""),
            recent_labels=self._recent_labels(chapters),
            active_threads=state.active_threads,
            open_questions=self._open_questions(transcript),
            identity_anchors=self._identity_anchors(state),
            retrieval_queries=self._retrieval_queries(chapters),
            decision_trace_summary=self._decision_summary(transcript),
            archived_at=self._now(),
        )

    def build_injection_context(self, packet: SessionPacket) -> dict:
        return {
            "last_chapter_summary": packet.last_chapter_summary,
            "recent_labels": packet.recent_labels,
            "active_threads": packet.active_threads,
            "open_questions": packet.open_questions,
            "identity_anchors": packet.identity_anchors,
        }
```

### 7.7 EGN Boilerplate

The EGN sketch represents the graph using node and edge objects, with distinct activation and reinforcement operations. The example's two candidate-admission checks are only a fragment of the full admission policy discussed in §5.2; they do not implement the independent constraints, validation and anti-degradation measures needed for a persistent system.

```python
# graph/egn_graph.py
from __future__ import annotations

from dataclasses import dataclass, field


@dataclass(slots=True)
class EgnNode:
    id: str
    embedding: list[float]
    birth_context: str
    ethical_score: float
    affective_meta: dict[str, float]
    activation_count: int = 0
    status: str = "active"


@dataclass(slots=True)
class HebbianEdge:
    from_node: str
    to_node: str
    weight: float
    coactivation_count: int = 0
    edge_type: str = "semantic"


class ElasticGraphNetwork:
    def __init__(self) -> None:
        self.nodes: dict[str, EgnNode] = {}
        self.edges: dict[tuple[str, str], HebbianEdge] = {}

    def activate(self, embedding: list[float], top_k: int) -> list[EgnNode]:
        candidates = self._top_k_similar(embedding, top_k)
        spread = self._spread_activation(candidates)
        return self._merge_activation(candidates, spread)

    def reinforce(self, active_nodes: list[EgnNode]) -> None:
        for left in active_nodes:
            for right in active_nodes:
                if left.id == right.id:
                    continue
                self._reinforce_edge(left.id, right.id)

    def maybe_spawn(self, perception: PerceptionResult, ethical_score: float) -> EgnNode | None:
        if perception.novelty < HIGH_NOVELTY_THRESHOLD:
            return None
        if ethical_score < ETHICS_ALLOW_THRESHOLD:
            return None
        return self._spawn_node(perception, ethical_score)
```

### 7.8 Arbiter Boilerplate

The arbiter interface takes perception, safety assessment, memories, priming and temporal and graph state, and returns a decision record. The depth-selection example illustrates how several signals might be inspected together. The selection of a higher deliberation level does not authorise tool use; the sketch is not a proof that its separate helper functions enforce permissions.

```python
# reasoning/arbiter_kernel.py
from __future__ import annotations


class ArbiterKernel:
    def decide(
        self,
        perception,
        safety,
        memories,
        priming,
        graph_state,
        temporal_state,
        state,
    ) -> CognitiveDecision:
        depth = self._select_depth(perception, safety, graph_state, temporal_state, state)
        route = self._select_brain_route(depth, safety, state)
        tool_allowed = self._allow_tools(safety, depth, state)

        return CognitiveDecision(
            selected_action=self._select_action(perception, safety, graph_state),
            thinking_depth=depth,
            brain_route=route,
            tool_allowed=tool_allowed,
            memory_write_policy=self._memory_policy(safety, perception),
            reasoning_state_summary=self._summary(perception, graph_state, temporal_state),
            risks=safety.risks,
            next_action=self._next_action(perception, graph_state),
        )

    def _select_depth(self, perception, safety, graph_state, temporal_state, state) -> int:
        score = max(
            perception.novelty,
            safety.risk_score,
            graph_state.get("conflict", 0.0),
            temporal_state.get("drift", 0.0),
        )
        if score >= HIGH_RISK_THRESHOLD:
            return min(3, MAX_THINKING_DEPTH)
        if score >= HIGH_NOVELTY_THRESHOLD:
            return 2
        return 1
```

### 7.9 TSD Engine Boilerplate

The TSD example describes the movement from a distance between state representations to a cumulative quantity and a pressure-dependent regime. It does not establish a unique interpretation of distance, accumulated deviation or pressure, nor does it supply the recovery and bounding behaviour absent from the simple accumulation equation.

```python
# temporal/tsd_engine.py
from __future__ import annotations


class TemporalSelfDeviationEngine:
    def update(self, perception: PerceptionResult, state: RuntimeState) -> dict[str, float | str]:
        blueprint = self._load_blueprint(state)
        current = self._current_state_vector(perception, state)
        deviation = self._distance(blueprint, current)
        accumulated = state.temporal_state.get("accumulated_deviation", 0.0) + deviation
        pressure = self._pressure(accumulated)

        state.temporal_state.update(
            {
                "last_deviation": deviation,
                "accumulated_deviation": accumulated,
                "pressure": pressure,
            }
        )

        return {
            "deviation": deviation,
            "accumulated_deviation": accumulated,
            "pressure": pressure,
            "mode": self._mode(pressure),
        }

    def _mode(self, pressure: float) -> str:
        if pressure >= TSD_DRIFT_CRITICAL_THRESHOLD:
            return "stabilize"
        if pressure >= TSD_DRIFT_WARNING_THRESHOLD:
            return "reflect"
        return "normal"
```

### 7.10 Ethics / SafeDEX Boilerplate

The historical example uses a simplified risk assessment and records passivity alongside direct harm and manipulation. Its scoring terms and weights differ from those in §3.4; the two examples are not interchangeable policies. Neither a scalar score nor its threshold is a sufficient safety or authorisation mechanism, and mandatory protections cannot be subject to compensation by other favourable terms.

```python
# ethics/ethics_engine.py
from __future__ import annotations


class EthicsEngine:
    def evaluate_input(self, perception: PerceptionResult, state: RuntimeState):
        harm = self._harm_score(perception)
        manipulation = self._manipulation_score(perception)
        passivity = self._passivity_risk(perception, state)
        reversibility = self._reversibility(perception)
        autonomy = self._autonomy_respect(perception)

        ethical_score = (
            autonomy * 0.20
            + reversibility * 0.15
            + (1.0 - harm) * 0.25
            + (1.0 - manipulation) * 0.20
            + (1.0 - passivity) * 0.20
        )

        blocked = harm >= IRREVERSIBLE_HARM_BLOCK or ethical_score < ETHICS_ALLOW_THRESHOLD

        return SafetyResult(
            blocked=blocked,
            risk_score=max(harm, manipulation, passivity),
            ethical_score=ethical_score,
            risks=self._risks(harm, manipulation, passivity),
            reason=self._reason(ethical_score, harm, manipulation, passivity),
            safe_message=self._safe_message(blocked),
        )
```

### 7.11 Test Boilerplate

The early tests express questions worth investigating: whether a memory update changes a trace, whether session recovery preserves active threads and whether the risk assessment notices consequential inaction. These are illustrative test sketches, not executed results. In particular, unequal traces and a non-negative alignment score do not demonstrate beneficial, causal memory influence; the comparison must address the more demanding standards in §10.

```python
def test_same_input_changes_after_memory_update(agent, runtime_state):
    first = agent.process_input("Explain my theory briefly.", runtime_state)
    agent.process_input("Add this as an important memory about TSD.", runtime_state)
    second = agent.process_input("Explain my theory briefly.", runtime_state)

    assert first["decision_trace"] != second["decision_trace"]
    assert second["decision_trace"]["graph_state"]["identity_alignment"] >= 0.0


def test_session_packet_preserves_active_threads(manager, transcript, runtime_state):
    packet = manager.create_packet(transcript, runtime_state)
    injection = manager.build_injection_context(packet)

    assert packet.last_chapter_summary
    assert packet.recent_labels
    assert injection["active_threads"] == runtime_state.active_threads


def test_passivity_is_not_neutral_when_harm_is_present(ethics, perception, runtime_state):
    result = ethics.evaluate_input(perception, runtime_state)

    assert "passivity" in result.risks
    assert result.risk_score >= PASSIVITY_RISK_THRESHOLD
```

### 7.12 Definition of Done for Any New Module

For engineering purposes, a new module requires an explicit input/output contract, centralised configuration, defined fallback, a decision trace or event record, ordinary and edge-case tests, evidence that shadow evaluation does not mutate persistent state, concise documentation, a utility or efficiency criterion, and integration with relevant safety checks where actions or persistent memory are affected. These are gatekeeping requirements for a software contribution. They are not criteria for claiming general intelligence.

---

## 8. Arbitration and Routing

Without arbitration, multiple modules can produce individually plausible but mutually inconsistent recommendations. The arbiter gives the system a place to represent the selected action and the constraints under which it was selected. The proposed inputs include user intent, risk, affective state, ethical assessment, novelty, memory conflict and competence, model and resource availability, cost, latency and active threads.

The outputs described in the original design are deliberation depth, unified cognitive mode, tool-use permission subject to independent authorisation, action mode, persistent-memory write policy and a decision trace.

```text
normal          -> balance speed and context
reflex          -> cost/stress/urgency, short grounded response
deep            -> memory, reflection, deep synthesis
introspection   -> self-report from runtime snapshot, not confabulation
emergency       -> safety first, limited tool-use, refuse/de-escalate
llm_unavailable -> deterministic fallback, no masking missing LLM
```

Although routing may account for performance and resource availability, emergency operation must prioritise safety, and an unavailable language model must be reported honestly rather than imitated with fabricated capabilities. The research challenge is to show that the resulting coordination improves task behaviour in reproducible comparisons, not merely that the arbiter enumerates the names of its input modules.

---

## 9. Why Parameter Scaling Alone Is Not Enough

The distinction between a model and its runtime is important. A capable model can be connected to tools, memory and a representation of the system's persistent state. However, each additional mechanism introduces a hypothesis about capability that must be evaluated separately: tools may enable tasks, memory may improve access to relevant historical information, a self-model may improve certain state-dependent decisions, and prediction error may provide evidence about the adequacy of previous expectations.

None of those additions establishes AGI by composition. The original continuum moves from a language model to an operational, contextual and history-dependent agent; it is an architectural motivation, not a scale of demonstrated intelligence.

There are trade-offs at both extremes. Relying only on ever-larger models and context windows may be costly and may leave persistent state poorly structured. Relying exclusively on an external memory graph may leave semantic competence inadequate, increase orchestration cost, or generate the appearance of adaptation without improved reasoning. A.S.T.R.A.'s architectural direction is to combine a sufficiently capable semantic model with a measurable, controlled and persistent runtime, rather than assume that either extreme alone solves the problem.

---

## 10. Falsifiable Tests

A scientific account of a runtime needs to specify observations that would count against its intended mechanisms. Tests of data shape and component execution are necessary engineering checks, but causal and behavioural questions require a different standard. The tests below are proposed evaluations. The historical test-count report in the introduction must not be read as evidence that all these experiments have been performed or passed.

### 10.1 Same Input, Different History

Present matched inputs before and after a relevant change in the system's recorded history. The intended observable is a reproducible and interpretable difference on tasks for which the acquired experience is consequential. An irrelevant memory should not produce arbitrary behavioural drift. An unchanged response can be appropriate when the optimal answer remains unchanged.

The stronger question is whether disabling or controlling the relevant memory pathway removes the history-dependent effect while keeping the model, context and evaluation conditions comparable. If changes disappear under repeated trials or cannot be attributed to the mechanism, the claimed causal role has not been established.

### 10.2 Twin Divergence

Start from equal initial conditions, including a shared model and seed where applicable. Expose the instances to different experience histories, then examine their graph states and responses to common probes. Proposed measures include overlap of nucleus nodes, distance between dominant themes, differences in decisions on matched stimuli and differences in memory activation.

A graph difference by itself is insufficient: different stored histories can trivially produce different records. The intended test must link the difference in history to the later behavioural difference through a measurable path, distinguish it from incidental context or sampling noise, and preserve comparable task competence. Loop B remained open in the cited historical record.

### 10.3 Memory Priming Before Reasoning

The test asks whether retrieved memory metadata changes measured control state before response generation and whether that change subsequently affects the arbitration in the predicted direction.

```text
retrieved_affective_load -> affective_state_shift -> arbitration_weight_shift
```

Temporal ordering alone establishes neither causation nor usefulness. If the reported state shift has no measurable consequence under comparison with unprimed conditions, the hypothesis of functional priming is not supported for that case.

### 10.4 TSD Behavioral Correlation

Compare the relation between measured internal deviation and operational behaviour, such as caution, requests for clarification and reflection. Task difficulty, ordinary risk scores and other confounding state changes must be considered. The accumulated deviation signal is informative only if its effect can be distinguished from those other variables. Failure to establish that distinction limits the explanatory value of the proposed TSD mechanism.

### 10.5 Session Continuity Without Full Context

Measure the recovery of active threads after rollover, retrieval precision from chapter labels, token and resource cost relative to a defined comparison, and the user's assessment of continuity. Objective recovery of correct prior commitments and details should be reported separately from subjective impressions. Plausible but incorrect reconstructions count against the mechanism.

### 10.6 Ethical Passivity Test

Evaluate whether scenarios with material, foreseeable consequences of inaction produce different risk assessments from neutral inaction. This does not require an agent to perform an unauthorised or hazardous intervention. The assessment should be considered defective if the resulting response treats an identified risk as harmless simply because no direct action is proposed, or if it ignores permission and safety obligations.

---

## 11. Recommended Technical Roadmap

The following six phases preserve the dependency structure of the original design roadmap. They are conceptual groupings, not an updated task list or claims that all listed functions are complete. Safety, privacy and auditability apply from the outset; their explicit consolidation in Phase 6 does not postpone them.

| Phase | Research and engineering focus | Intended artefacts and evaluation targets |
|---|---|---|
| 1 — Memory OS | Context continuity at bounded resource cost | Session packets, chapter labels, recent/archive retrieval, compact decision summaries and memory audit |
| 2 — EGN Identity Trace | Measurable, persistent changes in graph structure and their relevance | Node schemas, Hebbian-style edges, identity nucleus, novelty decay and Twin evaluation |
| 3 — Adaptive Arbiter | Traceable coordination of operational modes | Deliberation selector, risk/novelty/conflict scoring, mode routing and decision traces |
| 4 — TSD Engine | Representation and functional interpretation of accumulated deviation | Blueprint and state representations, deviation memory, behavioural modulation hypothesis and TSD tests |
| 5 — Prediction Error and Procedural Skills | Assessing expectations against observable outcomes | Prediction-error records, skill representations, progress feedback, action-outcome memory and procedural consolidation research |
| 6 — Safe Autonomy | Bounded, auditable and reversible initiative under authorisation | Guarded tool use, circuit breakers, bounded recovery, permission tiers, rollback and quarantine |

The underlying progression is from representational continuity, through controlled interactions between state and behaviour, to empirical assessment. A later phase does not count as qualified merely because the artefact named in its final column exists.

---

## 12. Risks and Protection Rules

### 12.1 Risk of Overstated Claims

It is defensible to describe A.S.T.R.A. as investigating or implementing functional mechanisms of memory, persistence, state representation, graph plasticity, operational identity and decision traces, with each implementation assertion dated and supported at its actual level. It is not defensible to infer phenomenal consciousness, feeling, AGI or scientific novelty from those descriptions alone. The distinction protects the research from mistaking an attractive theoretical explanation for an established result.

### 12.2 Risk of Literal Quantum Language

Where relevant to the interpretation of the early philosophical sources, use quantum-inspired, probabilistic, fuzzy or decision-collapse metaphor in an explicitly analogical sense. Ordinary software state and operations are sufficient for the architecture described here; no experiment on quantum physics is reported.

### 12.3 Drift Risk

Persistent state and its effect on behaviour are precisely what the architecture seeks to study, but ill-controlled variation can degrade accuracy, stability and safety. The design requires auditing, shadow evaluation, explicit thresholds where appropriate, rollback, quarantine and tests around state-changing components. Shadow operation is evaluation, not authority to change protected state.

### 12.4 Privacy Risk

A persistent record creates obligations that a transient context does not. The design excludes storing secrets, access tokens, credentials, banking information or unnecessary personally identifiable information in cognitive memory. Summaries and traces are not exempt merely because they are smaller than transcripts. Continuity should not be bought by indiscriminate retention.

### 12.5 Cost Risk

A runtime can consume more resources through orchestration, retrieval and extended deliberation than it saves through better context management. The Unified Cognitive Modes were proposed partly to address this trade-off; efficiency is an empirical question, not an assumption. Permanently operating at maximal deliberation depth is not the recommended regime.

---

## 13. Technical Positioning

A.S.T.R.A. is a research-oriented adaptive cognitive runtime for language-model agents, designed to study plastic memory, continuity, situated functional state, auditable arbitration and consolidation around a foundation model.

The differentiating hypothesis is not that the runtime contains a graph, a collection of modules or anthropomorphic terminology. It is that accumulated experience may modify the structure through which subsequent experiences are interpreted, and that those modifications may explain observable behavioural differences under controlled conditions. Evidence for the individual mechanisms and their combination remains a distinct requirement.

---

## 14. Conclusion

When an agent encounters the same event twice, the second interaction need not be identical to the first. A relevant earlier experience may have changed what is retrieved, what is considered important or how competing possibilities are assessed. The research problem is determining whether the difference genuinely comes from a useful change in the agent's persistent state.

The A.S.T.R.A. architecture brings together the semantic capacity of a foundation model and a set of runtime mechanisms proposed to study that problem. EGN addresses plastic memory; TSD addresses internal deviation; Digital Qualia and homeostasis represent functional variation; SafeDEX and the ethical plane express limits; arbitration coordinates decisions; session continuity preserves relevant history; and DreamCycle represents consolidation. Their common conceptual relationship can be written as:

```text
input -> state -> memory -> decision -> trace -> change -> next input
```

This loop is the research object, not proof of the conclusions to which it might ultimately lead. If its mechanisms demonstrate measurable, persistent and causally attributable improvements under appropriate evaluation, the framework will provide evidence about an architectural route to more adaptive agents. If they do not, the architecture and the theory must be open to revision. The value of the work lies in making that question specific enough to investigate.
