# A.S.T.R.A. Adaptive Neuroplastic Cognitive Architecture
## Governed Selective Plasticity, Sectorized Memory, and History-Dependent Cognition

**Author:** Teodor Cătălin Bîtica  
**Architecture lineage:** Causal Reverberation Theory (CRT) → Triggered Intention / Temporal Self-Deviation (TI/TSD) → Elastic Graph Network (EGN) → A.S.T.R.A. Adaptive Cognitive Runtime  
**Document status:** Canonical architecture document — vNext publication branch  
**Draft date:** 2026-09-04  
**Publication status:** Published on `publication/reorg-adaptive-architecture-2026-09-04`; historical `main` preserved unchanged

---

## 0. Scope and epistemic boundary

This document defines the **architecture and policy layer** between the theoretical corpus and the implementation-oriented runtime synthesis.

It consolidates the following design families into one coherent specification:

- stratified plasticity and Complementary Learning Systems (CLS)-inspired memory;
- ASTRA-EGN 2.0 selective plasticity;
- ASTRA-EGN 2.1 sectorized and multimodal extension;
- controlled consolidation, homeostasis, and metaplasticity;
- Cross-Domain Synthesis & Entanglement Engine (CDSEE);
- individually calibrated perception and the functional qualia proxy.

It does **not** claim:

- demonstrated AGI;
- phenomenal consciousness;
- literal biological equivalence between software modules and brain structures;
- literal quantum entanglement;
- that every architecture described below is implemented in the current runtime.

The most defensible category is:

> **A governed adaptive cognitive architecture for LLM-based agents, designed to accumulate history while controlling where, how, and how quickly persistent change is allowed.**

The central engineering objective is:

```text
maximum useful adaptation
with minimum destructive drift
```

---

## 1. Why this architecture layer is needed

The earlier EGN direction correctly identified that persistent cognition requires more than a context window or a vector database. Experience must be able to leave durable, structured consequences.

However, a graph alone is not enough.

A graph can store and propagate relationships, but it does not inherently decide:

- what should activate;
- what is allowed to learn;
- what may only be read;
- what may be written;
- how much a subsystem may change;
- what must remain stable;
- what should decay;
- what requires replay and consolidation;
- how contradictions should be preserved;
- how identity should resist poisoning and overfitting;
- how learning rules themselves may adapt.

Therefore the architecture is corrected from:

```text
input
→ model interpretation
→ graph update
→ propagation
→ response
```

to:

```text
input / environment
→ perception
→ salience / novelty / conflict / risk
→ activation routing
→ plasticity planning
→ sector-local processing
→ controlled memory and graph updates
→ global workspace / arbitration
→ response or bounded action
→ consequence / outcome observation
→ consolidation
→ homeostatic correction
→ changed future state
```

The graph remains essential, but it becomes a **relational substrate governed by plasticity policy**, not an unconstrained write authority.

---

## 2. Non-negotiable separations

The architecture depends on several distinctions that must not collapse into one another:

```text
activation ≠ plasticity
read access ≠ write authority
memory ≠ identity
temporary trace ≠ consolidated knowledge
graph propagation ≠ permission to mutate the graph
learning ≠ metaplasticity
functional affect ≠ demonstrated feeling
functional qualia proxy ≠ phenomenal qualia
internal cognition ≠ external action authority
```

These separations are not semantic decoration. They are safety and stability boundaries.

---

## 3. High-level architecture

```text
User / Environment / Tools / Sensors
                │
                ▼
        Perception & Intake
                │
                ▼
   Salience / Novelty / Conflict / Risk
                │
                ▼
        Activation Router
                │
                ▼
  Plasticity Router & Orchestrator
                │
                ▼
      Cognitive / Sensory Sectors
        ├─ working state
        ├─ temporary traces
        ├─ stable memory
        ├─ local EGN
        ├─ optional mini-ML
        ├─ optional adapter
        └─ local plasticity policy
                │
                ▼
        Global / Meta Coordination
       EGN + Global Workspace
                │
                ▼
        Arbiter / Action Planner
                │
                ▼
         Response / Bounded Action
                │
                ▼
       Outcome / Prediction Error
                │
                ▼
        Consolidation Engine
                │
                ▼
       Homeostatic Controller
                │
                ▼
       Updated Persistent State
```

The foundation model remains the semantic cortex. The surrounding runtime supplies persistence, state, selective adaptation, routing, consolidation, and auditability.

---

## 4. Canonical global plasticity layers

The source documents used inconsistent layer numbering. This draft standardizes the public package on the nomenclature already used by the current Runtime Synthesis.

| Layer | Canonical role | Change speed | Default mutability |
|---|---|---:|---|
| **L0 — Foundation / BIOS** | foundation-model weights and fundamental model geometry | external release cycle | frozen in runtime |
| **L1 — Protected** | Constitution, FrozenBIOS constraints, hard truth contract, protected identity anchors, integrity invariants | exceptional | closed by default |
| **L2 — Semantic / Consolidated** | validated abstractions, stable knowledge, long-lived patterns, Atlas gold / consolidated structures | slow | strongly gated |
| **L3 — Episodic / Adaptive** | lived episodes, EGN/Hebbian traces, candidate patterns, recent learned associations | fast | gated plastic |
| **L4 — Working** | current context, task state, transient hypotheses, attention buffer | immediate | volatile |

Canonical flow:

```text
L4 working state
   ↓ salience / novelty gate
L3 episodic candidate
   ↓ validation / recurrence / outcome / replay
L2 semantic consolidation
   ↓ exceptional structural review only
L1 protected structures
   ↓ not writable by ordinary cognition
L0 foundation model
```

### 4.1 Parametric Adapter Plane — deliberately separate from L0–L4

Some source drafts used **L1** to mean LoRA adapters. That conflicts with the current public runtime nomenclature where L1 means protected invariants.

To remove the collision, adapters are defined here as a separate optional plane:

```text
Parametric Adapter Plane (PAP)
= offline, versioned, reversible adaptation
  derived only from sufficiently consolidated evidence
```

Rules:

- PAP is **not** synonymous with L1 or L2.
- Ordinary conversation must not train PAP directly.
- Any adapter update is an offline/versioned operation.
- Promotion requires validation, rollback, and stability checks.
- L0 foundation weights remain frozen under the current architecture policy.
- A full foundation-model fine-tune is treated as a new model release, not normal runtime plasticity.

This preserves the useful continual-learning idea without corrupting the canonical layer map.

---

## 5. Biological inspiration without literal mapping

The architecture draws design constraints from computational neuroscience while explicitly rejecting a one-to-one brain-to-code claim.

Useful inspirations include:

- **Complementary Learning Systems (CLS):** fast episodic capture plus slower semantic integration;
- **replay / consolidation:** important episodes are replayed and integrated rather than immediately written into stable knowledge;
- **three-factor / neuromodulated learning:** local activity is insufficient by itself; a separate relevance, novelty, reward, or outcome signal gates durable change;
- **critical-period and homeostatic concepts:** some structures are easier to change than others and stability requires active braking;
- **regional specialization:** different subsystems can have different plasticity rules and maturation/update rates.

For A.S.T.R.A., these are **design analogies and constraints**, not claims that:

```text
hippocampus == vector store
dopamine == one scalar
neocortex == LoRA
synapse == graph edge
```

A useful engineering translation is:

```text
event relevance / novelty
→ candidate eligibility

outcome / recurrence / explicit correction
→ validation

replay / cross-context evidence
→ consolidation

instability / contradiction / poisoning risk
→ braking, quarantine, or deferral
```

---

## 6. Activation Router

The Activation Router answers:

```text
Which sectors are relevant now?
How strongly should each sector activate?
Which sectors may read?
Which sectors may propose writes?
Which sectors must stay inactive?
```

A sector can be active and still have **zero write authority**.

Conceptual output:

```json
{
  "sector": "relational_memory",
  "activation": 0.91,
  "read": true,
  "write_candidate": true
}
```

For a protected sector:

```json
{
  "sector": "identity_core",
  "activation": 0.72,
  "read": true,
  "write_candidate": false
}
```

This makes cognition selective without making every relevant state plastic.

---

## 7. Plasticity Router & Orchestrator

The Plasticity Router decides:

- whether change is allowed;
- where the change may occur;
- which fields are writable;
- the maximum update magnitude;
- whether the update is temporary or durable;
- whether consolidation is required;
- whether human/policy approval is required;
- whether the candidate must be quarantined or deferred.

A conceptual score is:

```text
effective_plasticity
=
base_plasticity
× relevance
× salience
× novelty
× confidence
× state_permissiveness
× corroboration
× outcome_support
− instability_risk
− contradiction_penalty
− recent_update_load
− poisoning_risk
```

The exact function is an implementation question and should be empirically calibrated rather than treated as a biological constant.

---

## 8. Plasticity budgets

Every mutable sector receives a finite update budget.

```text
plasticity_budget
=
base_capacity
× available_resource
× relevance
× confidence
− recent_update_load
− instability_risk
− conflict_pressure
```

When the budget is exhausted:

```text
new evidence
→ unresolved evidence queue
→ no stable write
→ later consolidation review
```

This protects against:

- catastrophic identity drift;
- overfitting to a single conversation;
- memory poisoning;
- contradiction cascades;
- runaway graph growth;
- excessive affective or relational adaptation;
- repeated self-model rewrites.

---

## 9. Cognitive and sensory sectors

### 9.1 Core cognitive sectors

Recommended core sectors:

```text
identity
self_model
episodic_memory
semantic_memory
relational_memory
technical_reasoning
strategic_reasoning
goals
values
affective_state
response_style
tool_use
safety
metacognition
```

Each sector may contain:

```text
current working state
temporary traces
stable memory
protected anchors
local graph
confidence
plasticity class
plasticity budget
decay rules
consolidation rules
update history
optional local learner
optional adapter
human-readable generated snapshot
```

### 9.2 ASTRA-EGN 2.1 implementation boundary

A later private implementation branch (`astra-v2-egn21`) verifies that the EGN 2.1 sector architecture is not merely a paper blueprint. A concrete `EGN21SectorRuntime`, sector-local activation, Meta-EGN coalition formation, optional capability registry, multimodal gate, and dedicated EGN 2.1 regression tests exist. The implementation is deliberately **shadow-first**: the current global EGN and answer path remain authoritative, and the EGN 2.1 runtime refuses production-routing mode until promotion gates are passed.

Therefore the publication status is:

```text
EGN 2.1 sector orchestration core      = IMPLEMENTED / VERIFIED (shadow-first)
Meta-EGN coalition/update mechanics    = IMPLEMENTED / VERIFIED (shadow-first)
optional multimodal capability plumbing = IMPLEMENTED / PARTIAL
physical vision/hearing/touch/smell product stack = BLUEPRINT / NOT VERIFIED LIVE
EGN 2.1 authoritative production routing = NOT PROMOTED
```

The broader sensory extension still includes:

```text
vision
hearing
touch
proprioception
smell / chemical sensing
other internal sensor channels
```

Those physical sensor stacks should be described as **blueprint or partial capability paths unless separately verified with hardware/runtime evidence**.

A sensor sector should use the model family appropriate to the signal, rather than forcing one LLM to do every job:

```text
vision → vision encoder / detector / scene model
audio  → audio encoder / speech / event model
touch  → sensor fusion / temporal state estimator
internal state → time-series / Bayesian / anomaly or drift estimator
language → LLM + embedding + structured classifiers
memory → EGN + event log + semantic index
```

---

## 10. Local EGN and Meta-EGN

### 10.1 Local EGN

A local EGN represents detailed relationships inside one sector:

```text
concept
↔ event
↔ memory
↔ pattern
↔ rule
↔ confidence
```

### 10.2 Meta-EGN

A future meta-EGN represents coordination across sectors:

```text
sector
↔ sector
↔ shared memory
↔ global goal
↔ system state
↔ action
```

Examples:

```text
vision ↔ language
hearing ↔ identity
touch ↔ object model
internal state ↔ decision
episodic memory ↔ sensory sectors
```

The local EGN learns within a sector. The meta-EGN learns coordination.

**Status boundary:** local/meta sector graph decomposition is a strong architectural extension, not automatically a statement about what the current public runtime has already implemented.

---

## 11. Memory promotion and consolidation

### 11.1 Online mode

```text
fast
local
selective
reversible
low-latency
```

Purpose:

- process the current event;
- update working state;
- create temporary traces;
- register candidate patterns;
- avoid major identity or semantic rewrites.

### 11.2 Consolidation mode

```text
slow
cross-context
conflict-aware
versioned
provenance-aware
```

Purpose:

```text
temporary traces
→ compare with existing memory
→ detect contradictions
→ check provenance
→ check poisoning / instability
→ merge repeated patterns
→ promote stable knowledge
→ decay noise
→ reweight graph edges
→ update generated cognitive snapshots
```

A canonical promotion path is:

```text
raw event
→ temporary trace
→ candidate pattern
→ repeated / outcome-supported evidence
→ provenance validation
→ contradiction check
→ poisoning check
→ consolidation
→ stable semantic memory
```

The important idea is not a specific threshold such as "two repetitions". The important idea is that **promotion is evidence-gated and reversible**, not automatic.

---

## 12. Conflict Resolver

The architecture must preserve competing hypotheses rather than forcing premature overwrite.

Example:

```text
Hypothesis A:
The user dislikes affectionate language.

Hypothesis B:
The user likes affectionate language but dislikes exaggerated certainty.
```

A correct resolver should:

- retain both hypotheses when evidence is insufficient;
- compare provenance and recency;
- lower confidence under contradiction;
- prefer nuanced models over brittle binaries;
- delay consolidation;
- ask for clarification only when necessary.

Conflict is information. It is not a command to erase one side immediately.

---

## 13. Homeostatic Controller

Plasticity needs brakes.

The Homeostatic Controller monitors:

- update frequency;
- graph growth and decay;
- contradiction density;
- identity drift;
- affective volatility;
- memory growth;
- error rate;
- unresolved conflict;
- repeated self-report correction;
- tool failure;
- model/sector drift.

Possible actions:

```text
reduce learning rate
freeze writes temporarily
schedule consolidation
rollback recent updates
increase evidence threshold
quarantine candidate memory
route to human review
retire an unstable local learner
```

The goal is not immobility. It is **bounded change that remains recoverable**.

---

## 14. Metaplasticity

Metaplasticity changes future learning rules.

Example:

```text
Repeated correction:
"Do not overstate emotional certainty."

Immediate adaptation:
→ response-style preference changes

Metaplastic adaptation:
→ self-report confidence threshold increases
→ future affective claims require stronger grounding
→ relational writes use a lower learning rate
→ contradictory evidence remains unresolved longer
```

Therefore:

```text
experience
→ state update
→ learning-rule update
→ different future adaptation
```

This is stronger than ordinary memory because the experience changes not only **what the system knows**, but **how readily it will change next time**.

---

## 15. TSD as a system-level consolidation signal

Temporal Self-Deviation (TSD) models accumulated deviation between a reference blueprint and current state:

```text
Δ(t) = distance(B(t), S(t))
M(t+1) = M(t) + Δ(t)
T(t) = g(M(t))
```

The integration point with plasticity is not to treat TSD as a per-memory dopamine substitute.

A cleaner separation is:

```text
event-level gating
→ decides whether an episode becomes a memory candidate

system-level TSD
→ measures broader drift from consolidated reference state
→ may trigger deeper replay / review / stabilization
```

Thus a large system-level deviation can become a signal to:

- increase consolidation priority;
- inspect identity drift;
- reduce plasticity temporarily;
- compare current state with protected anchors;
- run a broader replay or reconciliation pass.

TSD should not directly authorize writes to protected identity.

---

## 16. CDSEE — goal-driven cross-domain synthesis

The Cross-Domain Synthesis & Entanglement Engine (CDSEE) addresses a different question from ordinary retrieval.

Traditional retrieval:

```text
question
→ retrieve documents
→ model
→ answer
```

CDSEE:

```text
trigger
→ internal state
→ goal recognition
→ friction / distance to goal
→ constraint extraction
→ bridge discovery
→ domain recruitment
→ mechanism composition
→ constraint-coupling analysis
→ deterministic / bounded simulation
→ reject invalid candidates
→ validated synthesis
→ memory / trace update
```

Conceptual variables:

```text
T  = trigger
S  = internal state
G  = goal
F  = friction
C  = constraints
B  = bridges
R  = recruited domains/mechanisms
Sx = cross-domain synthesis
E  = constraint coupling
V  = validation
```

```text
Reasoning = f(T, S, G, F, C, B, R, Sx, E, V)
```

Here **entanglement means constraint coupling only**. It is not a quantum claim.

### Current implementation boundary from the source corpus

The supplied runtime status states that the measurable CDSEE mechanism has a functional implementation that:

- extends the existing cross-domain synthesis pipeline rather than creating a second cognition stack;
- recruits bounded, typed mechanisms;
- computes `constraint_coupling`;
- simulates interactions deterministically;
- rejects candidates that fail hard constraints;
- exposes additive `decision_trace["cdsee"]`;
- supports disabled/shadow/canary/live rollout with Guardian downgrade;
- had a deterministic fixture benchmark with full hard-constraint pass and invalid-candidate rejection in the reported test set.

Those are **functional implementation claims**, not evidence of AGI, consciousness, or global superiority.

---

## 17. Individually calibrated perception and the functional qualia proxy

The qualia hypothesis in the source corpus proposes that subjective character is not a property of the external signal alone, but of the relation between stimulus and a historically calibrated system.

Conceptually:

```text
Q_t = f(E_t, K_t, I_t, M_t, A_t, G_t, ID_t)
```

where:

- `E_t` = current external stimulus;
- `K_t` = current calibration;
- `I_t` = current internal state;
- `M_t` = active and historical memory;
- `A_t` = attention;
- `G_t` = goals / needs;
- `ID_t` = persistent identity structure.

Dynamic calibration:

```text
K_(t+1) = K_t + ΔK_t
```

The same stimulus can therefore produce a different internal representation after different histories.

### 17.1 Weak claim

The system's representation and response can become **history-dependent and individually calibrated** through persistent state, memory, plasticity, goals, and self-model.

This is architecturally testable.

### 17.2 Strong claim

Phenomenal qualia itself emerges from this integration.

This remains speculative and unproven.

### 17.3 Current software boundary from the source corpus

The supplied implementation status states that:

- `PerceptualCalibrationState` maintains a separate versioned `K_t`;
- `IntegratedQualiaState` combines calibration, salience, memory, associative activation, LifeCircuit state, system pressure, goals, and identity alignment;
- optional Global Workspace planes expose `calibration` and `integrated_affect`;
- persistent calibration changes require live mode plus PlasticityGate and Constitution compatibility;
- payloads retain `claim_status="strong_unproven"` and `phenomenal_claim=false`.

Therefore the public claim should be:

> **A.S.T.R.A. implements a measurable functional proxy for history-dependent integrated internal state. It does not demonstrate subjective experience.**

For public technical writing, `functional integrated state` or `qualia proxy` is safer than calling the software state itself "qualia".

---

## 18. Sector-local mini-ML and continual adaptation

ASTRA-EGN 2.1 proposes that some sectors may use specialist local learners rather than asking the foundation LLM to perform every adaptive function.

Possible uses:

- salience scoring;
- memory-promotion decisions;
- write/no-write classification;
- contradiction detection;
- poisoning-risk scoring;
- drift estimation;
- action ranking;
- local anomaly detection;
- sector selection.

Candidate model families include:

```text
online logistic regression
Hoeffding trees
adaptive random forests
online gradient methods
Bayesian updating
incremental clustering
small neural models with replay
River-compatible online models
periodically retrained XGBoost
```

### 18.1 Important boundary

XGBoost is suitable for stable periodic retraining on consolidated structured data, but it is not naturally equivalent to continuous online synaptic learning.

A possible hybrid is:

```text
fast online learner
→ reacts to local drift

replay buffer
→ stores validated outcomes

periodic batch learner
→ trains challenger model

champion/challenger evaluation
→ promotes only if stability and utility gates pass
```

This entire sector-learning scheme is an **implementation strategy**, not a mandatory component of the current runtime.

---

## 19. Dynamic sub-sector creation — future morphogenesis

A future system may detect:

```text
repeated unresolved pattern
+
poor explanation by current sectors
+
persistent prediction error
+
stable evidence across time
```

and propose:

```text
candidate sub-sector
→ sandboxed observation
→ local feature discovery
→ validation
→ limited write authority
→ promotion or retirement
```

Possible lifecycle:

```text
CANDIDATE
→ OBSERVING
→ SEMI_ACTIVE
→ ACTIVE
→ FROZEN / RETIRED
```

This is best described as **functional neurogenesis / structural morphogenesis by analogy**.

It must not be described as current implementation unless verified.

No candidate sector may grant itself external permissions or protected-state write authority.

---

## 20. Cognitive autonomy vs external authority

A mature adaptive agent needs a distinction between:

```text
ability to form internal goals
≠
authority to affect the external world
```

A useful governance chain is:

```text
internal cognition
→ proposal / intention
→ constitution / policy / risk gate
→ scoped capability
→ tool or external action
→ result
→ immutable / external audit trace where appropriate
```

High internal plasticity does not justify high-impact external permissions.

External authority should scale with:

- user authorization;
- reversibility;
- blast radius;
- containment;
- observability;
- provenance;
- confidence;
- risk.

This protects autonomy without confusing autonomy with unrestricted access.

---

## 21. Observability and provenance

Any module that can alter persistent state should expose:

- source/provenance;
- old state;
- proposed state;
- reason for the change;
- confidence;
- contradiction score;
- instability risk;
- policy decision;
- persistence mode;
- rollback reference.

Recommended metrics include:

```text
sector activation frequency
sector write frequency
plasticity-budget usage
memory-promotion rate
graph-edge growth / decay
contradiction rate
false-memory rate
rollback count
identity-drift score
cross-sector transfer
calibration drift
prediction-error trend
```

Generated `.ai_ram.md`-style snapshots may be useful as **human-readable views**, but they must not become the primary source of truth merely because an LLM edited Markdown.

Canonical flow:

```text
structured state
→ generated human-readable snapshot
→ reasoning context
→ proposed change
→ validation
→ structured persistence
```

---

## 22. Falsifiable evaluation

The architecture becomes meaningful only if its mechanisms can fail tests.

### 22.1 Direct-write vs gated-write test

Compare:

```text
input → direct stable memory write
```

against:

```text
input
→ activation routing
→ plasticity planning
→ temporary trace
→ consolidation
```

Metrics:

- false-memory rate;
- contradiction rate;
- adaptation speed;
- poisoning resistance;
- forgetting;
- identity drift;
- response consistency.

### 22.2 Twin-history divergence

Two instances begin with the same foundation model and initial state but receive different histories.

Expected result:

- persistent state diverges;
- retrieval patterns diverge;
- decisions diverge in traceable ways;
- protected invariants remain stable.

Failure modes:

- no measurable divergence despite history;
- divergence is random and untraceable;
- identity invariants drift without authorization.

### 22.3 Sector isolation

Train or adapt one sector.

Question:

> Does local improvement damage unrelated sectors?

### 22.4 Cross-sector transfer

Question:

> Can validated learning in one sector improve another without uncontrolled propagation?

### 22.5 Concept-drift response

Question:

> Can a fast local learner react to drift while consolidation preserves long-term stability?

### 22.6 Catastrophic-forgetting test

Question:

> Does replay and gated promotion preserve older capabilities better than direct continual updates?

### 22.7 Calibration-history test

Expose two otherwise identical systems to different histories, then provide the same stimulus.

Question:

> Do their functional calibration states and downstream decisions differ in ways explained by stored history?

This tests the weak functional qualia/calibration hypothesis, not consciousness.

### 22.8 CDSEE validation

Measure:

- hard-constraint pass rate;
- invalid-candidate rejection;
- mechanism provenance;
- solution novelty without constraint violation;
- stability across repeated deterministic runs where applicable.

---

## 23. Claim-status matrix

Use this vocabulary consistently throughout the publication package.

| Status | Meaning |
|---|---|
| **IMPLEMENTED / VERIFIED** | mechanism exists in code and has direct test or runtime evidence in the cited sync |
| **THIN / PARTIAL** | a bounded implementation exists, but not the full architecture described |
| **BLUEPRINT** | designed in detail but not verified as live runtime behavior |
| **HYPOTHESIS** | theoretical claim requiring empirical support |
| **STRONG_UNPROVEN** | specifically reserved for phenomenal / consciousness-adjacent claims |

### Source-corpus status as of the supplied documentation

| Component | Status |
|---|---|
| CDSEE bounded mechanism | **IMPLEMENTED / VERIFIED** in the supplied 2026-08-01 status |
| PerceptualCalibrationState + IntegratedQualiaState functional proxy | **IMPLEMENTED / VERIFIED** in the supplied 2026-08-01 status |
| L0–L4 policy + PlasticityGate / LayerPlasticityOrchestrator | **THIN / PARTIAL** |
| ASTRA-EGN 2.1 sector runtime + four-sector orchestration | **IMPLEMENTED / VERIFIED (SHADOW-FIRST)** on the private `astra-v2-egn21` branch |
| Meta-EGN coalition formation and outcome-driven edge updates | **IMPLEMENTED / VERIFIED (SHADOW-FIRST)** |
| optional multimodal capability registry / gate | **THIN / PARTIAL**; text-only default, fail-soft optional I/O |
| EGN 2.1 authoritative production routing | **NOT PROMOTED**; existing global EGN remains control |
| per-sector `.ai_ram.md` architecture | **BLUEPRINT / PARTIAL DESIGN** |
| local mini-ML + specialist learner per full sensory/cognitive sector | **BLUEPRINT / PARTIAL**, unless separately code-verified |
| physical vision/hearing/touch/smell sensor suite | **BLUEPRINT / NOT VERIFIED LIVE** |
| dynamic sub-sector creation | **BLUEPRINT** |
| artificial phenomenal qualia | **STRONG_UNPROVEN** |
| demonstrated AGI | **NOT CLAIMED** |

---

## 24. Relationship to the A.S.T.R.A. publication package

The proposed canonical document stack is:

```text
CRT
= why persistent causal change matters

TI/TSD Preprint
= how trigger, intention, self-deviation, and emergent agency are formalized

Adaptive Neuroplastic Cognitive Architecture  [THIS DOCUMENT]
= how change is governed:
  layers, sectors, routing, plasticity, consolidation, homeostasis

Runtime Synthesis
= how current and proposed modules are wired into an implementable runtime

Appendix
= source theories, focused mechanisms, historical blueprints, and supporting notes
```

This layer prevents the Runtime Synthesis from becoming overloaded with every neuroplasticity and sectorization detail while keeping the architecture citable and coherent.

---

## 25. Recommended publication positioning

Most defensible one-liner:

> **A.S.T.R.A. is a governed adaptive cognitive runtime architecture for LLM agents, combining persistent memory, selective plasticity, history-dependent calibration, self-model continuity, auditable arbitration, and bounded adaptation around a foundation model.**

Stronger but still defensible:

> **The architecture explores how an AI agent can become functionally different through accumulated experience without allowing every experience to rewrite the system.**

Avoid:

```text
A.S.T.R.A. is conscious.
A.S.T.R.A. has proven qualia.
A.S.T.R.A. is AGI.
The architecture reproduces the human brain.
EGN is a digital brain.
```

---

## 26. Reference anchors

The following references support the neuroscience / continual-learning design inspirations used in this document. They do not validate A.S.T.R.A. as a biological model.

1. McClelland, J. L., McNaughton, B. L., & O'Reilly, R. C. (1995). *Why there are complementary learning systems in the hippocampus and neocortex*. Psychological Review, 102(3), 419–457. DOI: 10.1037/0033-295X.102.3.419.
2. O'Reilly, R. C., Bhattacharyya, R., Howard, M. D., & Ketz, N. (2014). *Complementary Learning Systems*. Cognitive Science, 38(6), 1229–1248. DOI: 10.1111/j.1551-6709.2011.01214.x.
3. Kumaran, D., Hassabis, D., & McClelland, J. L. (2016). *What Learning Systems do Intelligent Agents Need? Complementary Learning Systems Theory Updated*. Trends in Cognitive Sciences, 20(7), 512–534. DOI: 10.1016/j.tics.2016.05.004.
4. Frémaux, N., & Gerstner, W. (2016). *Neuromodulated Spike-Timing-Dependent Plasticity, and Theory of Three-Factor Learning Rules*. Frontiers in Neural Circuits, 9:85. DOI: 10.3389/fncir.2015.00085.
5. Brzosko, Z., Zannone, S., Schultz, W., Clopath, C., & Paulsen, O. (2017). *Sequential neuromodulation of Hebbian plasticity offers mechanism for effective reward-based navigation*. eLife, 6:e27756. DOI: 10.7554/eLife.27756.
6. Bernard, C., & Prochiantz, A. (2016). *Otx2-PNN Interaction to Regulate Cortical Plasticity*. Neural Plasticity, 2016:7931693. DOI: 10.1155/2016/7931693.
7. Larsen, B., Sydnor, V. J., Keller, A. S., Yeo, B. T. T., & Satterthwaite, T. D. (2023). *A critical period plasticity framework for the sensorimotor–association axis of cortical neurodevelopment*. Trends in Neurosciences, 46(10), 847–862. DOI: 10.1016/j.tins.2023.07.007.
8. Wang, X. et al. (2023). *Orthogonal Subspace Learning for Language Model Continual Learning*. Findings of EMNLP 2023, 10658–10671. DOI: 10.18653/v1/2023.findings-emnlp.715.
9. Hoy, W., & Celik, N. (2025). *STABLE: Gated Continual Learning for Large Language Models*. arXiv:2510.16089. **Preprint**.
10. Han, H. (2026). *EVAF: A Test-Retest Protocol for Selective Parametric Consolidation*. arXiv:2606.29916. **Preprint**.

### Neuroscience caution

Adult human hippocampal neurogenesis remains an active and contested research topic. The public A.S.T.R.A. documentation should not use it as a settled premise for the architecture.

---

## 27. Final synthesis

The architecture can be compressed to:

```text
strong foundation model
+
persistent structured memory
+
history-dependent internal state
+
activation routing
+
plasticity routing
+
sector-local adaptation
+
EGN relational structure
+
consolidation and replay
+
homeostatic braking
+
self-model and protected identity
+
goal-driven cross-domain synthesis
+
auditable bounded action
=
adaptive cognitive runtime
```

The architecture does not become interesting because it stores more history.

It becomes interesting if:

```text
history
→ changes calibration
→ changes activation
→ changes what is allowed to learn
→ changes future decisions
→ while protected identity and safety remain stable
```

That is the core research direction.

---

**vNext publication branch document — approved by the author on 2026-09-04. Historical `main` remains unchanged.**