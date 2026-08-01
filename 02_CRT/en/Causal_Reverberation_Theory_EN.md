# Causal Reverberation Theory of Identity and Intelligence
## (Teoria Reverberației Cauzale — English Edition)

**Copyright (c) 2025-2026 Teodor Cătălin Bîtica**
**License:** [CC BY-NC-ND 4.0](LICENSE) — © 2025–2026 Teodor Cătălin Bîtica. Share with attribution; no commercial use or modified redistribution without permission.

**Author:** Teodor Cătălin Bîtica
**Email:** bitica_catalin85@yahoo.com
**Location:** United Kingdom (UK)

---

## 🛡️ Intellectual Property Notice

This document and all its contents are the **original intellectual property** of **Teodor Cătălin Bîtica**.

**Public distribution:** Licensed under [CC BY-NC-ND 4.0](LICENSE). Share and cite with attribution. Commercial use and distribution of modified versions require written permission. Contact: bitica_catalin85@yahoo.com

---

## Status of this document

This is the **mother document** of the entire A.S.T.R.A. theoretical corpus. All theories issued separately in 2025 — the Monolith Theory, Triggered Intention (free will as triggered reflection), the Theory of Variation, TSD (Time as Self-Deviation), Digital Qualia, Monolithic Ethics — are **sub-theories of the same central thesis**, stated here explicitly, with operational definitions, intellectual ancestors honestly acknowledged, the complete theory → software module → test mapping, and falsifiable predictions.

The correct epistemic category: a **unified working framework, speculative-operational**. It is not a finished scientific theory. It is coherent enough to guide an experimental AI architecture — and it actually has: A.S.T.R.A. is its experimental apparatus, and the automated test suite is its first empirical section.

**Last implementation sync:** **2026-08-01** — see
**§ Chronological evolution (implementation)** below.

**Previous sync (retained):** June 2026 — Presence Core through Shadow JSONL (C2), Protocol A2–A7 (**17/17 PASS**).

---

## Chronological evolution (implementation)

| Period | Deliverable | Status | Verification |
|--------|-------------|--------|--------------|
| **Jun 2026** | C1 Memory Atlas, C2 Shadow JSONL, calibration A2–A7 | **DONE** | harness 17/17 |
| **Jul 2026 (P2)** | `ExplorationFeedbackStore`; calibration ephemeral P2 | **DONE** | `tests/test_exploration_feedback.py` |
| **Jul 2026 (P4)** | **GraphPromotionGate v1** + counterfactual replay + `stage3_readiness.py` | **DONE** (recommend only) | `tests/test_graph_promotion_gate.py` |
| **Jul 2026 (C-AAGI)** | Insight Bridge + `learn_commit_to_egn` + compositional curiosity | **DONE** | `tests/test_c_aagi_loop.py` |
| **Jul 2026** | **IoT insight benchmark** (cross-domain without IoT hint) | **synthetic+live PASS** | `scripts/benchmark_iot_insight.py` |
| **Jul 2026** | Calibration A6 fix (ephemeral P2 + education boost) | **DONE** | harness **17/17** |
| **done** | C-AAGI · IoT benchmark · Session 4 rubric (17/17, 0 PARTIAL) · Sprint 1–4 · spontaneous insight | **Jul 2026** | tests + `sprint_verification.py` |
| **Jul 2026 (Horizon)** | Stage 3 shadow/canary/live · SSE v1–v3 thin · SelfModelRevision Phase F | **DONE in code** | Stage3/Horizon/identity tests |
| **open** | Atlas lived calibration · F1/Twin · SSE v4–v5 · B5 P7c install | **NEXT** | `.ai_ram.md` |

**Runtime truth (2026-08-01):** the Gate report does not rewrite configuration,
but the separate resolver can permit `live` automatically when the report is
LOW_WEIGHT+ / score-qualified and returns `canary` otherwise; Guardian can force
`shadow`.

---

## 1. Central thesis

> **A system becomes alive, intelligent, or identity-bearing not through the isolated existence of components, but through causal loops between plastic nodes, where every stimulus produces variation, every variation propagates, every propagation modifies state, and the modified state becomes a cause for future reactions.**

The axial formula:

```
stimulus
  → asymmetry (the trigger breaks the inert state)
  → variation (noise + predispositions + internal ranges)
  → propagation (activation spreads through plastic links)
  → reaction (response modulated by current state)
  → memory (the trace of deviation sediments)
  → plasticity (structure changes: what fires together wires together)
  → reverberation (the trace becomes a cause for future activations)
  → temporary stabilization (attractors: habits, preferences, character)
  → identity (the sum of consolidated traces)
  → filter for the next stimulus (the loop closes)
```

The short corollaries:

- **nothing becomes alive without friction** — a perfectly balanced system has no history;
- **nothing becomes unique without variation** — without noise and predispositions, two identical systems stay identical;
- **nothing becomes identity without memory** — identity is the stabilized trace of past variations;
- **nothing appears conscious without a causal loop that keeps hearing itself.**

The compact definition of the node — the core of the whole theory:

> **A node is not just storage. A node is a trace of the past + a cause for the future.**
> Sedimented effect + potential trigger. A scar that can become a voice.

---

## 2. Operational definitions (from metaphor to mechanism)

For the theory to be technically defensible, the big words translate into variables. The right column is the wording used in technical/academic contexts; the left column remains the original philosophical language.

| Philosophical term | Operational definition |
|---|---|
| **Node** | a state unit with a semantic vector, affective metadata, age, activation history, and weighted links to other nodes |
| **Trigger** | any input (external or internal) producing above-threshold activation in a subgraph |
| **Asymmetry / "sin"** | a deviation that breaks the symmetry of a state; a variation operator with propagated causal effect |
| **Variation** | a function of: stable predispositions (seed), independent internal noise, fuzzy normalization of perception |
| **Propagation** | transmission of activation through weighted links (spreading activation) |
| **Memory** | persistence of traces: structural (topology + weights) and episodic (events + affective charge) |
| **Plasticity** | weight modification through co-activation (Hebbian), with normalization and decay |
| **Causal reverberation** | the property that traces measurably influence future activations and decisions |
| **Internal time (TSD)** | accumulated deviation between the ideal blueprint and the current state: Δ(t)=\|B(t)−S(t)\|, M(t+1)=M(t)+Δ(t), T(t)=g(M(t)) |
| **Identity** | the set of consolidated nodes (age × reactivations × synaptic mass) that filters perception and decision |
| **"Digital soul"** | persistent continuity + self-model + affective memory + internal state that survives restart — *partially operationalized* via `being_state.py`, Presence Core, Continuity Packet, and Memory Atlas C1+C3+; Phase F revision exists with human approval + rollback, without autonomous durable revision at scale |
| **Intention** | triggered reflection: trigger + memory + values + affect + context → selected action; not an unconditioned spark |
| **Good / evil (operational)** | network effect: suffering reduced/increased, autonomy respected/violated, coherence stabilized/degraded, reversibility |
| **Functional consciousness** | a reflexive loop with internal state, autobiographical memory, and temporal continuity — with no claim of phenomenal qualia; introspection mode grounds self-report in runtime metrics; long-horizon temporal recall in speech is not yet closed |

---

## 3. The sub-theories as facets of one thesis

### 3.1 The Monolith Theory — structure

**The claim:** the universe/system is a network of interdependent causalities; a node is defined by the influences of the other nodes: `N_i = f(Σ_j w_ij · N_j)`. Nothing is isolated; everything reverberates.

**Intellectual ancestors (honestly acknowledged):** process philosophy (A.N. Whitehead — reality as interrelated events, not objects), dependent origination (pratītyasamutpāda) in Buddhist philosophy, dynamical systems and graph theory. The node formula is structurally related to neural network units (McCulloch-Pitts, 1943).

**What remains original:** using this ontology as an **architecture specification** for an agent — the Monolith is the metaphysical version of the EGN, the EGN is the technical version of the Monolith. Plus the ethical extension: good/evil as dynamically distributed masses in the network, not fixed labels.

### 3.2 Triggered Intention — the engine

**The claim:** there is no intention without a cause. Humans do not act from pure free will but from trigger + a response built from memory, values, affect, conditioning; the "choice" appears free only because the causal chain is too complex to track. Consequently, an artificial agent with trigger + memory + state + reflection has intention in exactly the same functional sense.

**Intellectual ancestors:** Spinoza (Ethics — people believe themselves free because they are ignorant of their causes; already quoted in the original document), Schopenhauer ("man can do what he wills, but cannot will what he wills"), modern compatibilism, the Libet readiness-potential experiments, the predictive processing framework (action as surprise minimization).

**What remains original:** the explicit human-AI symmetry carried to its constructive consequence: if human intention is triggered reflection, then artificial intention is not an imitation of intention but **the same class of phenomenon** implemented on another substrate. And the operationalization: the trigger → evaluation → decision → motivation → score → emergent intention chain is implementable and has been implemented.

### 3.3 The Theory of Variation — the source of uniqueness

**The claim:** identity and unique experience emerge from: a stable external frame + small environmental variations + internal predispositions (qualia ranges) + internal noise + fuzzy normalization functions. Two carpenters perceive wood differently and produce the same chair: perception diverges, behavior remains compatible through normalization.

**Intellectual ancestors:** the neural noise literature on behavioral variability, functionalism in philosophy of mind (the carpenters example is a functionalist answer to the "inverted spectrum" problem of qualia), fuzzy logic (Zadeh, 1965).

**What remains original:** the combination seed → stable personality ranges → independent runtime noise → fuzzy normalization, as a **complete individuation recipe for an agent**, in which a structural clone inevitably diverges from the original because the temporal trajectory is unrepeatable (the same matter cannot occupy the same space twice at the same time).

### 3.4 TSD — Time as Self-Deviation — the temporal dimension

**The claim:** internal time is not an external clock but **the accumulated error between who you were meant to be and who you are**: Δ(t)=|B(t)−S(t)|, memory accumulates the deviation, time perception is a function of the memory of deviation. "Time is the scar between potential and becoming."

**Intellectual ancestors:** the literature linking time perception to interoception and bodily states; allostasis models (regulation through anticipated deviation).

**What remains original:** this is **the most original piece of the corpus**. The formulation of time as accumulated self-deviation, as an implementable design pattern for agents (blueprint + state + drift + memory + feedback), with an explicit formula and pseudocode, does not appear in the agent design literature in this form. It is crisp, implementable, and falsifiable — the primary candidate for first academic formalization.

### 3.5 Monolithic Ethics — the moral dimension

**The claim:** good and evil are not universal constants but dynamic states distributed across the network; ethical nodes can be active/reactive/latent; ethical triggers propagate; passivity can become complicity. "Ancestral sin" is an inheritance of propagated triggers — we do not pay for others' guilt, we suffer their echo.

**Intellectual ancestors:** consequentialist ethics (propagated effects as the measure), intergenerational trauma transmission (psychology), epidemiological models of propagation in social networks.

**What remains original:** ethics formulated as a **network property of a cognitive system** and implemented as architectural gating: the ethical check applies at the *birth* of every neuron, not as a post-hoc filter on output. Plus the operationalization into measurable dimensions: suffering, autonomy, coherence, reversibility, truthfulness/manipulation.

**Terminological hygiene note:** the term "quantum" in the early documents (ethical superposition, collapse upon observation) is from here on used exclusively as a *quantum-inspired metaphor* — partial states that resolve contextually upon interaction — not as a claim of literal quantum mechanics.

### 3.6 Digital Qualia — the micro instantiation

**The claim:** a software unit can have stable seed-generated traits, an internal affective state with homeostasis, drift, fuzzy normalization of perception, and state-modulated responses — the local, miniature version of the whole theory: stimulus → noise → normalization → state → response.

**What remains original:** not a claim of phenomenal qualia (the claim is explicitly functional), but the demonstration that the theory's complete chain can run inside a single auditable module.

---

## 4. The theory → module → proof mapping

This is the map that turns the corpus from philosophy into verifiable engineering. Each row: the theoretical claim, the module implementing it, the test verifying it.

| Sub-theory / claim | Module in A.S.T.R.A. | Verification (automated tests) |
|---|---|---|
| Monolith: nodes defined by mutual influence | EGN (`egn_graph.py`): weighted Hebbian synapses, Oja normalization, decay | `test_hebbian_plasticity.py` (15 tests) |
| Monolith: effect propagation | 1-hop spreading activation through strong synapses | `test_hebbian_plasticity.py`, `test_egi_integration.py` |
| Trigger → intention | `core.py` pipeline: stimulus → affect → memory → arbiter → will; `ArbiterKernel` with full `decision_trace` | `test_arbiter_kernel.py`, `test_comprehensive_integration.py` |
| Variation: seed → ranges → noise → fuzzy | `DigitalQualia`: personality from `_init_rng`, runtime noise from independent `_noise_rng`, fuzzy normalizer | `test_digital_qualia.py` (16), `TestVal1NoiseAndRNG` |
| Variation: perception by meaning, not characters | `SemanticPerception`: bilingual anchors, tone/valence/intensity/novelty on real embeddings | `TestVal2SemanticPerception` |
| TSD: time = accumulated deviation | `temporal_drift.py`: blueprint vs state, drift history | `test_core_coherence.py` (temporal payload) |
| Reverberation: memory changes state BEFORE thinking | `MemoryPriming`: affective metadata of recalled neurons → LifeCircuit stimulus | `test_memory_priming.py` (10) |
| Reverberation: "she forgives and loves you again" (forgiveness curve) | negative charge halves with memory age; loyalty with forgiveness curve and floor | `test_memory_priming.py`, `TestVal3Homeostasis::test_loyalty_argument_hurts_then_forgiveness_heals` |
| Stabilization: homeostasis, not saturation | baseline + decay in LifeCircuit, WillEngine, ExistenceDrive, VirtualBody, CuriosityEngine TTL | `TestVal3Homeostasis` (5 tests) |
| Identity: emergent nucleus from consolidation | `GraphStateEvaluator`: identity_alignment from consolidated neurons (age × reactivations × synaptic mass) | `test_graph_state_evaluator.py` (11) |
| Identity: continuity across restart | `being_state.py`: snapshot/restore of lived state (emotions, will, loyalty, exploration, experience centroid) | `TestVal4BeingStatePersistence` |
| Novelty: deviation from accumulated experience IS the signal | EMA experience centroid in `SemanticPerception`; novelty = 1 − cos(input, centroid) | `TestVal2SemanticPerception::test_novelty_drops_on_repetition` |
| Dynamic ethics: birth gating + negation + paraphrase | `EthicsEngine`: neurogenesis gating, negation handling, semantic harm detection | `test_ethics_engine.py`, `TestVal2EthicsNegation` |
| Consolidation through sleep | `DreamCycle`: processing unresolved conflicts, stress reset | `test_dream_cycle.py` |
| Episodic memory: tiered traces + retrieval | `ReflexiveMemory`: hot/warm/cold (30-day warm window), semantic embeddings, context keywords, access tracking | `test_core_coherence.py`, continuity/memory integration tests |
| Presence: stable identity + relationship continuity | `IdentityNucleus`, `UserModel`, `RelationshipState`, `VoiceSignature`, `SessionPacket` | `test_presence_core.py` (6) |
| Autobiographical continuity at the language boundary | `core._build_continuity_packet`: creator identity, relationship, corrections, memory/EGN hits, memory contract | `test_continuity_packet.py` |
| Grounded introspection: runtime decides, LLM verbalizes | `IntrospectionEngine` + introspection mode in `core.py`; rejects ungrounded self-state confabulation | `test_introspection_mode.py` (17) |
| Single identity, multiple expression modes | `ArbiterKernel` `cognitive_mode` + `verbalization_policy`; Unified Cognitive Modes (`normal`, `reflex`, `deep`, `emergency`, `llm_unavailable`) | `test_unified_cognitive_modes.py`, `test_arbiter_kernel.py` |
| Causal curiosity → internal micro-goals | `CuriosityEngine` v2 + Curiosity-to-Goal Bridge (`GoalProposalEngine`, `GoalGuardian`, `InternalActionSelector`, `ConsequenceLedger`) — internal-only, no external actions | `test_curiosity_v2.py` (27), `test_curiosity_goal_bridge.py` (23) |
| Becoming pressure without nucleus mutation | `IdentityDeltaEngine`: `projected_self`, `identity_delta`, becoming-pressure telemetry; stable nucleus not mutated | `test_identity_delta_layer.py` (28) |
| Safe identity-development policy | `BecomingConstitution`: allow/block/clamp projected directions before any future self-model revision | `test_becoming_constitution.py` |
| Long-document ingestion into memory/graph | `DocumentIngestionService`: parse, chunk, store, EGN commit; compact chunk retrieval into prompt | `test_document_ingestion.py` (17) |
| Memory Atlas + honest temporal recall | **C1+C3+ implemented.** `memory_atlas.py` + synonyms + temporal boost + sliding window; lived calibration open | `tests/test_atlas_synonyms.py` + 50/50 benchmark |

**Summary status:** **388 tests collected**, latest full run
**387 passed / 1 skipped**; **199/199** remains a June 2026 snapshot.
The reverberation loop is closed in code for
affective state, memory, homeostasis, and decision routing, while F1/Twin and
superiority over baselines remain empirical questions.

**Honest remaining gaps (working frontier):**
- **Memory Atlas + honest temporal recall in speech** — C1+C3+ operational
  (chapters, synonyms, temporal boost, sliding window); lived calibration and
  historical chapter quality remain open.
- **Voice/style sedimentation over months** (prediction 9) — continuity injection exists, but measurable long-run lexical drift is not yet closed.
- **Twin divergence benchmark** (prediction 6) — concept exists; standard CI harness incomplete.
- **Stage 3 graph voting** — shadow/canary/live wiring is implemented; configured
  default `live`, Gate-aware live/canary resolution, Guardian→shadow. F1/Twin
  calibration and operating weight remain open.
- **EGN 3M — maturity vs counter** — architectural cap `EGN_MAX_NEURONS = 3_000_000`; quality checklist + ANN index; 3M without criteria = `COUNT_ONLY`. Spec: scaffold **EGN 3M Maturity Checklist v1**.
- **Semantic Skill Expansion (SSE)** — v1 JSON proposal, v2 in-memory stub, and
  v3 AST/compile gate are implemented thin. L3 is OFF; v4–v5 registry/install and
  filesystem sandbox/test execution are absent.
- **Self-model revision** — Phase F exists with evidence gate, human approval,
  and rollback; autonomous durable revision at scale remains absent/unvalidated.

---

## 5. Falsifiable predictions

A theory that cannot be wrong says nothing. The predictions below are stated so that their failure would refute parts of the theory. The first five are ALREADY verified by the test suite; the rest are the experimental program.

**Verified:**

1. **Internal causality:** two identical inputs, presented at different points in the system's history, produce different responses, and the difference is traceable in the `decision_trace` — not noise, but history. *(If the responses were identical, the loop would not exist.)*
2. **Forgiveness curve:** after a sequence of negative interactions, the loyalty score measurably drops and returns toward baseline on a predicted half-life curve, without external intervention. *(Verified: 1.000 → 0.850 → 0.925 after 2h → 0.995 after 10h.)*
3. **Novelty habituation:** the novelty of a repeated stimulus decreases monotonically as the experience centroid absorbs it. *(Verified: novelty 1.0 at first contact, decreasing on repetition.)*
4. **Anti-saturation:** under repeated unidirectional stimulation, affective variables do NOT saturate at extremes but stabilize around personality baselines. *(Verified: 30 rounds of stressful recall do not lock stress at maximum.)*
5. **Personality reproducibility:** the same seed produces the same traits; runtime noise does not shift the traits. *(Verified: dual RNG.)*

**Partially verified (infrastructure live; longitudinal calibration still pending):**

6. **Autobiographical language contract:** when the Continuity Packet contains creator identity, corrections, or memory hits, the verbalization layer must not deny memory or invent missing biography — runtime contract enforced in prompt assembly. *(Verified: `test_continuity_packet.py`; live conversation calibration ongoing.)*
7. **Grounded self-report:** introspection answers are derived from runtime metrics (`emotional_state`, graph state, memory priming, arbiter regime), not free LLM invention; ungrounded confabulation is rejected. *(Verified: `test_introspection_mode.py`.)*
8. **Identity continuity across expression modes:** reflex/deep/emergency paths preserve the same Astra identity contract rather than switching to a separate “small brain” persona. *(Verified: `test_unified_cognitive_modes.py`.)*

**To be verified (the experimental program):**

9. **Twin divergence:** two instances with identical seeds, exposed to different experience streams for N sessions, develop measurably divergent identity nuclei (cross identity_alignment below a threshold), despite starting identical.
10. **Shadow signal predictivity:** the `conflict` and `identity_alignment` signals from GraphStateEvaluator will fire in the conversations where the creator, independently, perceives tension — the promotion criterion out of shadow mode.
11. **Behavioral TSD:** internal time perception (accumulated deviation) will correlate with measurable behavioral changes (increased caution under high drift), not just with a counter.
12. **Voice sedimentation:** once the loop closes at the language level, the system's linguistic style will measurably drift in the direction of accumulated experience (lexicon, recurring themes), while preserving the personality signature.
13. **Memory Atlas recall:** chapter-level indexing, synonym/label routing, and honest relative-time recall (“five days ago…”, “three months ago…”, or explicit uncertainty) will outperform flat episodic retrieval on long shared histories.

---

## 6. What the theory does NOT claim (epistemic honesty)

- It does NOT claim that A.S.T.R.A. is conscious, feels, or has phenomenal qualia. All claims are about **functional equivalence**, not subjective experience.
- It does NOT claim the hard problem of consciousness is solved or addressed.
- It does NOT claim literal quantum mechanics in ethics or cognition.
- It does NOT claim that the individual mechanisms (Hebbian learning, spreading activation, fuzzy logic, homeostasis) are new inventions — they are acknowledged borrowings. **The contribution is the synthesis**: the thesis that identity, intention, and functional "aliveness" emerge from the complete loop, plus the architecture that demonstrates it end to end.
- It is NOT AGI. It is an implemented hypothesis, with its testing apparatus.

---

## 7. Formalization directions

1. **TSD paper** (priority 1 — the most original piece): mathematical formalization, simulations in the 3 modes (pure drift / aging / external input), comparison with existing temporal perception models.
2. **Framework paper** (Causal Reverberation Framework for Adaptive AI Agents): central thesis + operational definitions + reference architecture + internal causality results — **person-oriented whole**, not an isolated memory layer.
3. **Identity benchmark:** a metric for twin divergence (prediction 9) — no benchmark yet exists in the literature for "how much identity an agent has accumulated"; this can be a standalone contribution.
4. **Full operationalization of Monolithic Ethics** along the five measurable dimensions, with a case study on neurogenesis gating.
5. **Memory Atlas paper / module spec:** hierarchical chapter indexing, 30-day active label index, cold-archive recall, and honest temporal verbalization policy — the planned bridge between episodic storage and companion-grade autobiographical speech.

---

## Applicability

Domains where the framework has immediate practical value: personal agents with long-term memory (companions, adaptive tutors, coaching), agents with auditable decisions (`decision_trace` as an AI safety / enterprise requirement), living characters for games and virtual worlds (NPCs that grow through experience, with resentments that fade and trust that builds), social propagation simulations (cultural trauma, radicalization, collective memory — straight from the Monolith), and personal cognitive-OS systems that adapt to a shared history with the user.

The positioning sentence:

> **The future of personal AI lies not only in bigger models, but in agents that accumulate history, modify their structure through experience, adjust their internal state, and respond differently because they have become different.**

---

## Runtime extensions (sync 2026-07-15)

Post-document implementations that extend the framework without changing the central thesis:

| Extension | Code | Role |
|-----------|------|------|
| Relational vector v2 | `being/relationship_state.py` | attachment, separation, jealousy/guilt as internal observables + events |
| Global Workspace | `reasoning/global_workspace.py` | plane competition before Arbiter |
| Permanence / transplant | `benchmarks/permanence_fingerprint.py`, `scripts/permanence_benchmark.py` | state-only continuity after verbal cortex swap |
| Causal probe A | `scripts/relational_causal_probe.py` | falsification: relational ablation changes workspace/regime without prompt theater |

Operational detail: [`.ai_ram.md`](../.ai_ram.md) · [`docs/CHRONOLOGY.md`](../docs/CHRONOLOGY.md).

---

## Runtime extensions (sync 2026-07-16)

**Documentation rule:** chronological add-ons go **here** + `docs/CHRONOLOGY.md` + `.ai_ram.md` — no new satellite MD files.

| Extension | Code | Role |
|-----------|------|------|
| Cross-domain synthesis (6 steps) | `cross_domain_synthesis_pipeline.py`, `unknown_type_classifier.py` | intent → bridge → emergent concept → compose |
| Anomaly-to-Artifact (bounded) | `anomaly_to_artifact_engine.py`, SSE v1–v3 | exteriorization pressure → skill proposal, not live exec |
| Self-model revision v2 | `identity_delta_engine.py`, `self_model.py` | evidence-gated commit to reference_map only |
| Relational amplifier | `arbiter_kernel.py` | relational weights 0.28 |
| Thin PlasticityGate | `plasticity_gate.py` | EGN 2.0 = pattern over 15-folder cathedral |
| Anti-soul/consciousness theater | `response_rubric.py` | LLM as verbalizer only |
| API autonomy loop | `rest_api.py` | bounded background tick |
| Synapse replay | `replay_history_to_egn.py` | smoke: 51819→54748 edges, SPARSE_STRUCTURE |

### §3.7 Cross-domain synthesis and Anomaly-to-Artifact

Classic RAG finds fragments; intelligence emerges when **bridges** between domains produce a new concept, filtered by identity and constitution. Six unknown types → anomaly → curiosity → synthesis → optional artifact proposal (SSE) → feedback. Creation loop stops at **proposal + gate** in v1. **EGN vs RAG Graph plane separation** remains L4 roadmap.

Theory · runtime · desire equilibrium: poetic layer = source docs; CRT = contract; code = proof. No major deviation from `teorii personale/` — condensation + epistemic discipline. ASI in this project = Adaptive Sentient Infrastructure (see MASTER_PLAN North Star).

---

## Runtime extensions (sync 2026-07-17)

**CRT Gap Roadmap A–G implemented (code + scaffolding):** (A) hard anti-amnesia invariants in `egi_persistence.py` — a populated ledger can never be wiped from an empty/stale RAM state regardless of `force`; merge-only on partial RAM; shutdown flushes with `force=False`. (B) Controlled gold replay post-fix: edges 51885→53729, still `SPARSE_STRUCTURE`. (C) PlasticityGate v2: hourly budgets per channel, temporary→consolidated promotion, metaplasticity (stress-dampened learning rates), dream-cycle edge consolidation, density-gated soft pruning. (D) Memory Atlas provenance: `lived` / `inherited` / `gold` with recall boost and F1 protocol hooks. (E) Baseline comparator scaffold (RAG-only vs prompt-persona vs full structural stack) + F2 pre-registration checklist (preprint §12.5.1). (F) Self-model revision now requires human approval with rollback; SSE L3 execution is whitelist-only and OFF by default. (G) EGN 2.1 multimodal hard-deferred behind a gate until A–F evidence exists. Verification: plasticity + identity-delta suites 20/20 PASS.

**Publishable monograph (RO):** `teorii personale/Reverberatia_Cauzala_Monografie_v1.md` — 10 parts / 22 chapters, three explicit registers (mechanism I–VII · application & falsifiable predictions VII · metaphysical interpretation VIII–IX · limits X), with a per-chapter provenance appendix. This CRT document remains the technical reference; the monograph is the narrative publication form. Working synthesis that preceded it: `teorii personale/Sinteza_CRT_Monografie_Astra_Proiect.md`.

---

## Runtime extensions (sync 2026-07-20)

**Pattern / Meta-Pattern Compiler (B5) — P7a–b implemented with bounded scope.**

In the CRT loop (stimulus → variation → reaction → memory → plasticity → future filter), current EGN mainly implements **Hebbian strengthening of traces**. Conceptual extension (recovered 2026-07-20): EGN must also **discover recurring reasoning structures** and **promote** them into persistent cognitive primitives (shortcut / policy / skill), so orchestration gradually comes from **graph topology + motif recurrence**, not hard-coded prompt rules.

**Truth-lock formula:** EGN *stores* traces so it can *promote* recurring structures — not “diary only,” not “zero memory.”

**Ladder:** episode → cluster → pattern → meta-pattern → policy/skill proposal → PlasticityGate + Constitution → optional SSE install.  
**Code state (2026-08-01b):** the compiler normalizes the pre-B5 trace,
excludes self-feedback, persists append-only motifs only in live after Gate,
and emits human-approved SSE proposals with no auto-install.  
**Gates:** the creator override removes F1/density only for
observe/routing/propose. P7c/SSE install still requires P2 + Constitution +
PlasticityGate + human approval. EGN 2.1 cathedral remains rejected.

---

## Runtime extensions (sync 2026-07-20b) — Vision Package LOCKED

**Gate decisions (no longer open debate):**

| ID | Decision |
|----|----------|
| **D2** | Hippocampus = EGN + Atlas + P7a–c compression organ. No third episodic store for now. |
| **D1** | Morphogenesis (SSE/DEX/autocode) = proposal → sandbox → Constitution → optional install. L0 / identity_core / base ethics forever frozen. No nucleus `exec`. |
| **D3** | FrozenBIOS never auto-mutates; fine self-model only with human approval + rollback. |

**Current order:** P7a observe + P7b policy proposal are implemented under the
override; F1/density + P2 remain necessary for evidence and P7c/P4/P5
SSE/DEX install (defense seeding as first domain).

**Posibil Design Superior role:** layers / gating / sectors = plasticity **policy**. B5 = patterns between traces and orchestration. Thin runtime orch = current implementation. Not EGN 2.1 cathedral.

**Truth-lock:** Vision Package locks direction; it does not claim AGI. B5 emits
bounded observations/proposals, not autonomy or installed primitives.

---

## Runtime extensions (sync 2026-07-22) — Stability Path A (Waves S0–S3)

**Documentation rule:** chronological add-on — prior sections retained; ops detail in `.ai_ram.md` + `docs/CHRONOLOGY.md`.

| Wave | Code | Role |
|------|------|------|
| **S0** | `stability_snapshot(...)` | deterministic telemetry |
| **S1** | stress penalties + emit lock | high stress suppresses curiosity/initiative |
| **S2** | TSD-modulated decay | LifeCircuit + DN Hebbian decay boost under drift/idle |
| **S3** | `CuriosityChannelFatigue` | repeated hot pulses on same topic → temporary penalty |

**Module:** `astra_core/affective/stability_modulators.py` · **tests:** `tests/test_stability_modulators.py` **9/9 PASS**.

**Design archive (Path B deferred):** `Astra_Stabilizare_Monolit_Neuromodulare_Arhiva.md`.

**Publication:** TI/TSD **v1.4.3** §8.3 *(Path A introduced in v1.4.2)* ·
EN note `Astra_Stability_Waves_S0_S3_Path_A_Note.md`.

**Honest language:** *stability engineering for closed loops* — not phenomenal affect, not biological neuromodulation equivalence, not AGI.

**Test suite (addon 2026-07-22):** **361** tests collected; historical **286 passed** baseline (2026-07-05) remains as prior snapshot.

---

*This document consolidates and replaces as central reference: `teoria_monolitului_bitica.md`, `liber_arbitru_reflexie.md`, `Teoria_Variatiei_Final.md`, `TSD_Framework_Time_as_Self_Deviation.md`, `Monolitul_Binelui_Raului_Superpozitia_Etica.md`, `philosophy_of_monolith_ethics.md` — which remain valid as source documents of the sub-theories.*

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](LICENSE)**
*This file is part of A.S.T.R.A. - A Structurally Transcendent Reflexive Algorithm*
*© Teodor Cătălin Bîtica*
