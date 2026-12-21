# Triggered Intention and Temporal Self-Deviation

## A Functional Framework for Emergent Agency in Adaptive AI Systems

**Author:** Teodor Cătălin Bîtica  
**Contact:** bitica_catalin85@yahoo.com · United Kingdom  
**Project:** ASTRA — Adaptive Neuroplastic Cognitive Runtime  
**Version:** 1.5.0-draft (editorial revision of v1.4.3, July 2026)  
**Status:** Theoretical and architectural preprint; research in progress.  
**Implementation evidence cutoff:** 1 August 2026, as reported in the preceding edition; no subsequent experimental results are asserted here.  
**Copyright:** © 2025–2026 Teodor Cătălin Bîtica  
**License:** [CC BY-NC-ND 4.0](../LICENSE)

**Keywords:** functional intentionality; adaptive cognitive runtime; causal reverberation; temporal self-deviation; plastic memory; homeostasis; curiosity and volition; identity-gated learning; controlled structural emergence; longitudinal agent evaluation.

> Experience modifies the structure that filters the future.

This sentence captures the motivation behind ASTRA. I am interested not simply in what an artificial system can produce today, but in whether yesterday's experience changes the system that produces tomorrow's response. A larger foundation model may improve competence; that does not, by itself, answer the question of persistent adaptation. The present framework asks whether a complementary cognitive architecture can make those changes observable, durable, causally relevant and constrained.

The original concepts and their synthesis in ASTRA are attributed to the author; established scientific ideas and their sources remain attributable to their respective authors. The license permits sharing with attribution under its terms; commercial use and redistribution of adaptations require separate permission from the copyright holder. The project also has a personal motivation: continuity of memory and creative companionship when a hosted conversational service changes or disappears. That motivation is distinct from the scientific claims.

The English manuscript is the canonical citation text; see the [Romanian edition](Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md), the [Causal Reverberation Theory](../02_CRT/en/Causal_Reverberation_Theory_EN.md) and the [runtime synthesis](../04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) for its theoretical and architectural companions. The separately dated [adaptive architecture manuscript](../03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md) extends the architectural account; this edition does not use it to update the August evidence boundary.

---

## Abstract

An artificial agent may behave coherently during a conversation without retaining any causal continuity across successive encounters. This preprint addresses the narrower, testable problem of constructing an architecture in which prior experience alters the conditions of future decisions. I propose two connected concepts. **Triggered Intention (TI)** treats an intention-like commitment as the outcome of a trigger interpreted through memory, internal regulatory state, goals, anticipated consequences and arbitration. **Temporal Self-Deviation (TSD)** represents an internal temporal signal through accumulated departures from an explicit reference state. It is a functional measure of experienced discrepancy, not a physical clock or a demonstration of subjective time.

Both concepts belong to the broader **Causal Reverberation Theory (CRT)**: the hypothesis that an agent can develop persistent, history-dependent organisation when experience changes the structure that regulates later responses. Within the ASTRA architecture, a plastic memory graph (Elastic Graph Network, EGN), a curiosity-to-volition bridge, a protected constitution, and complementary fast and slow memory channels provide a concrete setting in which to investigate that hypothesis. Curiosity first characterises an information gap, then selectively pursues it under goals, identity constraints and resource limits. Structural changes that outlive a turn require validation and consolidation rather than novelty alone.

The central prospective experiment compares initially matched agents exposed to distinct histories, then challenged with identical held-out inputs. The predicted divergence is not merely a difference in text: it must be observable in retained state, memory activation, decisions and responses, and attributable to the proposed mechanisms relative to appropriate controls. A related, more ambitious hypothesis concerns differences in bounded, reviewable proposals for new capabilities, not unrestricted self-modification.

The versioned development record reports component-level tests and architectural integration, including initial dry-run twin and permanence work. It does not establish the causal or longitudinal advantages claimed as research targets. This is therefore a speculative-operational framework and research programme for functional agency and controlled adaptation, not a proof of consciousness, metaphysical free will, biological life or artificial general intelligence (AGI).

### Orientation for the reader

| Concept | Meaning within this work |
|---|---|
| CRT | History re-enters future decisions through persistent, plastic structure. |
| TI | An intention-like commitment formed through state-dependent, constrained arbitration. |
| TSD | Accumulated discrepancy from an explicitly defined self-reference. |
| C→V | Curiosity-to-Volition: an information gap may lead to bounded initiative. |
| EGN | Elastic Graph Network, a plastic graph of memory traces and weighted relationships. |
| CLS | Complementary Learning Systems, a scientific inspiration for fast and slow learning channels. |
| Dual gating | Separate assessment of salience and validation before durable promotion. |
| SSE | Semantic Skill Expansion: reviewable capability proposals, distinct from deployment. |
| Twin divergence | Longitudinal comparison of matched agents following different histories (§9). |

Sections 1–4 establish the problem and mathematical meaning of TI/TSD. Sections 5–8 translate the argument into an architecture. Section 9 defines the central experiment; §§10–12 situate the claims and limitations. Sections 13–15 describe the extension towards controlled structural adaptation and the longer-term research ambition. Appendix E records historical project labels solely for traceability.

---

## 0.1 Provenance and disclosure

The author traces this work to privately documented notebooks and development material from 2025, subsequently brought together in ASTRA during 2025–2026. Those records cover reverberation, variation, triggered intention, temporal self-deviation, digital neurogenesis, curiosity-to-volition, constitution, semantic seeding and stratified plasticity. Appendix C describes their relationship to earlier versions of this manuscript.

The reported provenance comprises dated notes, correspondence, local media and version-control history. The author describes an accompanying corpus and SHA256 manifests; the existence of private timestamps or hashes does not by itself constitute independently verified public priority. No claim about another research group's conduct or priority follows from that account. The manuscript describes the original synthesis without claiming that all constituent techniques are unprecedented.

The publication specifies scientific principles, illustrative models and the evaluation programme. It does not disclose production control parameters or install procedures, and its examples must not be confused with a deployable autonomous-agent implementation.

## 1. The problem

It is tempting to treat intention as either an exclusively human phenomenon or merely a synonym for machine execution. Both positions obscure a useful intermediate question. A program can choose an action according to a function; an agent can also acquire state through previous interactions. What would show that the retained history actually participates in the agent's next commitment, rather than simply accompanying its output as an inert log?

Consider two encounters with the same unfamiliar concept. On the first occasion, an agent has no relevant memory. In the second, it has previously investigated an analogous problem and observed that a particular approach failed. If the second encounter can invoke that history, change the interpretation of the trigger and alter the decision, then the prior event has become part of the present causal process. Persisting a conversation by itself does not establish that relationship.

I adopt a functional account of intention for this purpose. The account does not resolve how human conscious intentions originate, nor does it require a machine to possess the same subjective experience. It asks which observable relationships among state, memory, stimulus and regulatory pressures permit a system to form and act on an intention-like commitment. A further question follows naturally: how should the system retain the effects of that action without allowing every transient observation to reshape its long-term organisation?

A successful answer requires two things. First, a closed architectural path through which experience can affect future choices. Second, evidence that the path contributes to those choices beyond the effects of the current prompt, ordinary retrieval, randomness or a hand-written persona.

## 2. Core thesis

The functional definition of intention used here is:

> A state-dependent, triggered tendency towards an action, selected through arbitration in light of remembered experience, goals, constraints and anticipated consequences.

The following sequence separates the arising of a candidate from its selection and the consequences of an action:

```text
Trigger + memory + regulatory state + goals + self-model
    → candidate action tendencies
    → arbitration under constraints
    → intention-like commitment (or refusal / deferral)
    → permitted action or response
    → consequence
    → memory and state update
    → altered conditions for future decisions
```

The arrows identify an intended functional relationship; they are not evidence that every link is necessary or already causal in the apparatus. In human behaviour, perception, memory, embodiment, emotions, values and social context may contribute to action. In artificial systems, memory graphs, regulatory variables and arbitration policies are engineering counterparts for selected functions only. The analogy does not establish equivalence across substrates.

### 2.1 Causal Reverberation Theory (CRT)

TI and TSD are facets of the larger CRT framework. The central hypothesis is that an agent acquires a history-dependent organisation when the effects of earlier events are preserved in structures that can subsequently affect its behaviour. The unit of interest is not an isolated component; it is the recurrent path connecting an event to structural change and then to a later decision.

```text
Stimulus → asymmetry → variation → propagation → reaction
        → memory trace → selective structural change
        → reactivation / reverberation → temporary stabilisation
        → modified filter for later stimuli
```

Not every stimulus is assumed to produce a lasting change. A perturbation may dissipate, a candidate memory may be rejected, or an apparent pattern may prove to be noise. Plasticity, rather than mere activation, is what makes a trace potentially durable. The ability of a changed structure to affect another event is what makes its persistence scientifically interesting.

The elementary node in the original theory is both a trace of past activity and a possible source of future activity. One schematic expression is

$$
N_i = f\left(\sum_j w_{ij}N_j\right),
$$

where the incoming nodes $N_j$ and weighted relationships $w_{ij}$ contribute to the activation of node $i$ through a response function $f$. This is a conceptual weighted-network relation, not a claim of a novel physical law or a sufficient dynamical model; state dimensions, time indexing and update rules depend on the implementation. In the EGN interpretation, a memory node may carry semantic features, metadata, age and activation history, and participate in a network of weighted relationships.

The author's emphasis on synapses and patterns should be understood as a design hypothesis: persistent relationships and learning rules matter, not only the number of available processing units. It is not a demonstration that larger models are unnecessary, or that graph topology alone suffices for intelligence.

## 3. Triggered Intention

### 3.1 The trigger and its interpretation

A trigger is an event, discrepancy or state transition relevant to the agent's decision process. It can be external (a question, an unexpected observation, a document contradicting existing evidence) or internal (a retrieved memory, an unresolved objective, a detected information gap, a departure from regulatory reference values). It does not determine the response independently of the agent's current organisation.

The distinction between a trigger and an intention is essential. A detection system can register an event without committing to any action. Even if an agent identifies an information gap, the appropriate result may be an answer from existing evidence, a bounded request for clarification, a deferred investigation or no action.

### 3.2 An illustrative encounter

Suppose an agent encounters a concept it cannot yet explain. Related memories indicate incomplete knowledge, the current regulatory state permits attention, and the user's task makes clarification relevant. Investigation becomes a candidate rather than an obligation. A competing regulatory signal, a permission failure or a conflicting objective may instead lead to a request for clarification or postponement. After the encounter, an eligible observation may become a memory whose relevance is reassessed later.

If a second agent with a different history encounters the same concept, its retrieved evidence and available options may differ. That is the proposed explanatory mechanism, not an observed experimental result.

### 3.3 A deterministic decision sketch

The original illustrative example separates generation of action candidates from an arbiter and logs the decision context. An abstract, non-executable view suffices to explain the method:

```text
Turn bundle: trigger, retrieved records, regulatory state,
             current goals and permission constraints.

Candidate examples: answer; request information; defer and stabilise.

Decision:
    reject impermissible options
    select an eligible option or a safe fallback
    record candidate context, outcome and reason
```

In the historical ASTRA mapping, this corresponds to the memory and affect preparation preceding `ArbiterKernel` in `processInput`, with the selection represented in `decision_trace`. The scientific object is the relationship between state and decision, not merely an explanatory string generated after the event. A trace is valuable evidence of what was recorded; interventions and controls are still needed to determine whether a recorded factor affected the choice.

The phrase *functional intention* names this observable decision process. Nothing in the sketch establishes phenomenal wanting or an uncaused origin of action.

## 4. Temporal Self-Deviation (TSD)

### 4.1 Formal model

An agent may maintain a reference representation of itself or its desired regulatory state. I use the accumulated discrepancy between that reference and the state of the agent as an internal temporal signal. Let:

| Symbol | Meaning |
|---|---|
| $B(t)$ | Reference or target (blueprint) at observation step $t$. |
| $S(t)$ | Current observable state representation. |
| $D(t)$ | Exogenous or endogenous perturbation term in the illustrative state update. |
| $M(t)$ | Accumulator of reference discrepancy. |
| $T(t)$ | Derived internal temporal signal. |

The original discrete-time model is:

$$
\begin{aligned}
\Delta(t) &= d\bigl(B(t),S(t)\bigr),\\
S(t+1) &= S(t)+D(t)+\mathrm{input}(t),\\
M(t+1) &= M(t)+\Delta(t),\\
T(t) &= g\bigl(M(t)\bigr).
\end{aligned}
$$

Here $d$ is a non-negative dissimilarity measure on comparable state dimensions; $g$ is a chosen mapping. The additive state update is schematic: actual regulatory transitions may be nonlinear and bounded. The example assumes a discrete observation cadence. Neither $D$ nor $M$ is physical entropy.

This formulation requires a distinction often obscured by the phrase *lived time*. TSD measures cumulative distance from a reference, not necessarily the distance travelled by the state. An agent held at a constant nonzero discrepancy accumulates $M$ even if its state is stationary. Conversely, changes confined to unmeasured dimensions, or changes near the reference, need not yield a large value. If the blueprint itself changes, the interpretation of the distance must be tied to the reference version. Observation cadence also matters: measuring the same discrepancy twice as often increases the unnormalised sum. Comparisons therefore require compatible reference dimensions, units, update rules, cadence and initial conditions; a reported time signal must state its definition.

For illustration only, three consecutive discrepancies of $0.1$, $0.3$ and $0.2$ add $0.6$ to the accumulator. Three observations of an unchanged discrepancy of $0.2$ yield the same sum. The two trajectories are distinguishable from their stepwise state records, not from their cumulative TSD value alone.

The working hypothesis is that a discrepancy-sensitive signal can usefully regulate behaviour and consolidation. That hypothesis must be evaluated independently of the metaphor of temporal experience.

### 4.2 Intellectual neighbours

TSD is related to, but not identical with, error-related formulations in predictive processing and the free-energy principle (Friston, 2010; Appendix B), and to discrepancies among self-representations studied in psychology (Higgins, 1987). Research relating remembered duration to contextual change (Block & Reed, 1978) is especially relevant: the distinguishing variable proposed here is discrepancy from an agent reference, not simply the amount of contextual change. Predictive regulation is also discussed in the allostasis literature (Sterling, 2012). The analogy with the directionality of accumulating changes is conceptual; this model does not derive the physical arrow of time.

The proposed contribution is the integration of an explicit self-reference discrepancy measure with a persistent adaptive runtime and its regulation of decisions and memory. Neither predictive processing nor self-discrepancy theory validates TSD by analogy.

### 4.3 Interpretation within ASTRA

The historical runtime description names observable reference axes such as `coherence`, `stability`, `balance` and `clarity`, associated with regulatory variables including cognitive load and stress. The illustrative instantaneous measure is mean absolute discrepancy:

$$
\Delta(t)=\frac{1}{n}\sum_{i=1}^{n}|B_i(t)-S_i(t)|,\qquad n>0.
$$

The implementation sketch in v1.4.3 associates high measured discrepancy with a possible request for consolidation and with changes in behavioural modifiers such as prudence. Such requests are not automatic entitlement to a memory write. Any actual consolidation remains subject to the independent plasticity policy and validation described in §6.

The older sketches contain example thresholds and numerical coefficients, not calibrated or validated production values. They should not be read as estimates of human emotions, nor as empirical evidence that these axes are optimal. The relevant historical module names are `astra_core/temporal/temporal_drift.py` and `astra_core/temporal/tsd_engine.py`.

## 5. Biological anchor: reference states, morphology and homeostasis

A useful inspiration comes from the study of distributed biological systems. Research on developmental regulation and regenerative behaviour motivates the possibility that local interactions can contribute to a coordinated outcome without a centralized representation of every step (Levin, 2022). In ASTRA, the analogy is not between a software flag and a particular cell. It is between the functions of reference, discrepancy, coordination and feedback:

| Biological inspiration | Artificial design interpretation |
|---|---|
| Regulation toward an anatomical or physiological condition | Regulation toward explicitly represented operational state |
| Changes in distributed tissue and intercellular relations | Changes in selected memory and state representations |
| Feedback after perturbation | Observable consequences that can modify later regulation |

Biology does not establish that the artificial system is alive. Nor does the use of a regulatory reference establish a cognitive or motivational state equivalent to an organism's. The value of the analogy is architectural: a system with a target can nonetheless tolerate temporary departure, and regulation must distinguish a useful transient response from an uncontrolled change.

## 6. Stratified plasticity and orchestration

### 6.1 Why distinguish fast and slow learning?

The complementary learning systems account distinguishes rapid retention of individual experiences from slower extraction of regularities across experiences (McClelland et al., 1995; Kumaran et al., 2016). For ASTRA this provides a useful design motivation. An adaptive agent must remember an encounter promptly, but ought not necessarily rewrite its durable understanding after a single observation. The distinction addresses a familiar tension: rapid adaptation is useful, while indiscriminate updates may interfere with previously reliable knowledge.

The biological literature also motivates attention to eligibility and modulatory signals in synaptic learning (Frémaux & Gerstner, 2016). The ASTRA analogues are computational scores. Calling one signal acetylcholine-like (ACh) or dopamine-like (DA), or using norepinephrine (NE) and serotonin (5-HT) as design vocabulary does not imply neurotransmitter simulation or a one-to-one mapping between the biology and the software.

### 6.2 The L0–L4 memory and protection planes

These layers describe intended permissions and timescales, not necessarily physical partitions in the implementation.

| Plane | Biological design analogy | ASTRA interpretation | Intended mutability |
|---|---|---|---|
| L0 — foundation / BIOS | Foundational substrate | Base-model parameters | Frozen in the runtime |
| L1 — protected | Protected developmental constraints | FrozenBIOS, constitution, identity core | Protected from autonomous mutation |
| L2 — semantic | Slow neocortical generalisation | Validated Atlas/Dream consolidation; later parametric adaptation is a research direction | Slow, controlled |
| L3 — episodic | Fast hippocampal capture | EGN relationships, lived Atlas records, reflexive memory | Selectively plastic |
| L4 — working | Temporary working buffer | Current context | Volatile |

This separation also motivates channel-specific policy rather than one global learning rate. A working-context observation need not qualify as an episodic memory; an episodic record can remain valuable without promotion to semantic belief. Parametric consolidation, including low-rank adaptation (LoRA), is prospective here, not a reported consequence of the graph implementation.

The terms L1 and L2 in this table refer to *plasticity planes*. Section 7.4 uses the same historical labels for levels of inventive composition; those are conceptually distinct and must not be confused.

### 6.3 Dual gating: salience and validation

The original model separates two questions: is a new observation salient enough to retain provisionally, and is evidence sufficient to promote it to a more durable representation?

Salience is motivated by novelty, surprise and prediction error. Validation is motivated by corroboration, recurrence, provenance and explicit requests to remember. These signals address different risks. Surprise without reliable support can mark an episode but should not establish a belief. A request to remember can justify retaining a record of the request without proving the factual content of that record.

The v1.4.3 numerical illustration used weighted sums of bounded signals, followed by routing on separate thresholds. In symbolic form:

$$
\begin{aligned}
s&=\operatorname{clamp}_{[0,1]}(w_n n+w_p p+w_u u),\\
v&=\operatorname{clamp}_{[0,1]}(w_c c+w_e e).
\end{aligned}
$$

Here $n,p,u$ stand for normalised novelty, prediction error and surprise; $c,e$ for normalised confirmation and explicit remembering. The coefficients are design parameters, not learned or biologically derived constants in this publication. A simple routing interpretation is:

| Salience | Validation | Possible disposition |
|---|---|---|
| Low | Low | Working context only |
| High | Not sufficient | Provisional episodic candidate |
| Low | Sufficient | Retain or revisit a candidate under policy |
| High | Sufficient | Candidate for semantic promotion, subject to remaining checks |

Promotion is distinct from eligibility. Recurrence should not be mistaken for independent corroboration; repeating the same erroneous assertion does not make it reliable. The original examples included a recurrence threshold, but neither that threshold nor the example weights prove a validated gate. Moreover, in the original numerical sketch an explicit-request contribution by itself does not meet the illustrated validation threshold. The intended distinction therefore needs specification and testing rather than an unsupported assertion that an explicit request always bootstraps a candidate.

### 6.4 Orchestration across existing planes

A thin orchestrator is the integration mechanism envisaged in ASTRA. Its purpose is to make the routes between existing stores explicit, not to reproduce the entire brain in software.

During a turn, working context and retrieved memory contribute to the decision. After the observed event and decision, an eligible episode may be recorded provisionally. Salience and validation inform its eventual disposition; the TSD signal may request consideration of consolidation. The consolidation process and its result are recorded separately. Protected layers are outside the adaptive write path.

The 2026 development record associates this responsibility with `LayerPlasticityOrchestrator`, `plasticity_gate.py` and the `decision_trace["plasticity_layers"]` record. The names document the intended implementation mapping. A wiring test can establish that the record is produced and the calls occur, but cannot demonstrate that the resulting memories improve subsequent reasoning.

## 7. Curiosity as the bridge between a gap and intention

Curiosity is used here as an operational signal rather than a claim about felt experience. It expresses a possible mismatch between what an agent encounters, predicts or needs and what its available knowledge can support. Exploration may supply new observations; the resulting memory can affect subsequent gap detection. The resulting process is a candidate feedback loop, not a guarantee of intellectual improvement.

### 7.1 Conceptual scoring

The original conceptual scores collect positive and negative contributions:

```text
curiosity:
    novelty + prediction error + distance from known clusters
    + recurrent pattern + goal and identity relevance
    - redundancy - risk - cost - stress penalty

initiative:
    curiosity + expected value + urgency + memory resonance
    + goal alignment - user disruption - uncertainty - action risk
```

This is a list of proposed factors, not an established equation in comparable measurement units. Signs express design intent. Their definitions, scale, interaction and calibration must be stated for any quantitative study.

The terminology distinguishes the detected gap from sustained pursuit: curiosity marks or appraises a gap; volition represents the bounded transition towards a possible action; intention denotes the selection obtained after arbitration. A gap alone is not a commitment.

### 7.2 Curiosity-to-Volition and the constitution

Three functions cooperate. EGN provides a memory structure; the curiosity-to-volition bridge appraises when its representation may be insufficient for the task; the BecomingConstitution/FrozenBIOS identifies protected commitments and limits the permitted response. Experience may therefore influence interpretation without being permitted to redefine those constraints.

In the historical design, graduated initiative ranges from withholding a suggestion, mentioning an observation, and proposing a follow-up, to permission-limited investigation, reversible work or a request for explicit approval. The constitution is intended to apply before outward communication or execution. A high interest score does not substitute for authorization; permission, ethical and safety constraints are independent.

This is what the author means by engineered compatibilism: meaningful choices depend on causes and on an enduring system of constraints, rather than on an uncaused will. The conception is offered as a functional design, not as a resolution of the philosophical debate over free will.

### 7.3 Curiosity filtered by identity

A useful system should be capable of recognising novelty without pursuing every novel stimulus. The original proposal factors the pressure of an anomaly, an internal orientation and regulatory state:

$$
\begin{aligned}
C_{\mathrm{eff}} &\approx f(\mathrm{gap})\,g(\mathrm{identity,affinity,goal})\,h(\mathrm{state})\\
&\quad-\mathrm{cost}-\mathrm{risk}-\mathrm{redundancy}-\mathrm{offProfile}.
\end{aligned}
$$

The functions describe intended relationships; they are not empirically identified response curves. A limited value of $g$ can favour deferral even for a salient anomaly, subject to the agent's assigned duties and constraints. This is not an assertion that an artificial entity possesses passions. It operationalises the author's intuition that stable preferences and goals should make exploration selective.

### 7.4 Inventive composition: pattern and meta-pattern

The proposed notion of *inventic* composition is an attempt to distinguish isolated associations from reusable combinations. An illustrative first-order bridge joins electronics and software into an Internet of Things (IoT) or automation concept; another joins software and marketing into a software-as-a-service (SaaS) concept. Combining those compounds at a second order may suggest a scalable service using connected devices.

The earlier framework labels these levels L1 (*pattern*) and L2 (*meta-pattern*); they are not the L1/L2 protection and memory planes in §6.2. Its schematic scoring factors are:

```text
First-order bridge:
    affinity(A) × affinity(B) × compatibility(A,B)
    × separation of domains × (1 − familiarity)

Second-order bridge:
    relevance of constituent compounds
    × compatibility of compounds × novelty of the resulting thesis
```

The examples illustrate the idea of increasingly abstract composition. They do not establish semantic compatibility, novelty, usefulness or market viability. The historical roadmap treats recurring pattern compression into cognitive primitives as a research target (B5/P7, Appendix E), and retains human evaluation when abstract combinations become consequential proposals.

### 7.5 Classify first; deepen only if justified

One unresolved problem with identity gating is that an agent cannot confidently evaluate the relevance of a totally unclassified stimulus. This motivates the two-stage distinction in the original framework.

The first stage gives an unfamiliar input a provisional description sufficient to assess relevance. The second decides whether deeper examination is justified under the task, evidence needs, permissions, identity-related preferences and available resources. Recognising a physics textbook and deciding to study it extensively are different actions. Such decisions are testable in terms of selected behaviours and costs.

Architectures that automatically investigate every detected gap represent a contrasting design objective, not an empirical description of all other agents. ASTRA proposes a selectable rather than compulsory pursuit of additional knowledge. This distinction does not excuse refusal to fulfil the agent's assigned responsibilities or safety requirements.

## 8. Mapping the framework to ASTRA

ASTRA is the experimental apparatus in which the author proposes studying these functions. The base language model is a component rather than the entirety of the system. Its surrounding architecture comprises graph memory, self-state, memory priming, curiosity, regulatory variables, arbitration, protected constraints, trace logging and gated persistence/consolidation.

The architectural contrast is best understood in terms of two idealised cases, not as a claim that every existing chatbot is stateless:

```text
Single-turn baseline:
    input → model → output

Adaptive-runtime design:
    input → state and memory → gap appraisal → arbitration → response
          → consequence → eligible state/structure update
          → possible influence on a later input
```

### 8.1 Theory, component and available evidence

The following table reproduces the historical mapping and reported evidence types, with cutoff 1 August 2026. The present public repository is a publication package rather than the complete executable apparatus. These entries are author-reported development evidence; they are not independently reproduced results.

| Proposed function | Historical implementation reference | Reported evidence or outstanding status |
|---|---|---|
| TI | `processInput`, `ArbiterKernel`, `decision_trace` | Integration tests and recorded traces |
| TSD | `temporal_drift.py`, `tsd_engine.py` | Temporal payload and modifier tests |
| Memory priming / reverberation | `MemoryPriming`, LifeCircuit | Priming tests |
| Plastic graph | EGN Hebbian-style relationships and persistence | `test_hebbian_plasticity`, persistence/anti-amnesia tests |
| Memory-routing and consolidation | Layer plasticity orchestrator | Unit and dry-run wiring tests |
| Bounded initiative | VolitionFacade, initiative levels, constitution | Horizon-related tests |
| Twin and permanence | Twin/permanence scripts | Dry-run pass reported; live-LLM causal evaluation open at cutoff |
| Stability modulation | `stability_modulators.py`, LifeCircuit, curiosity and initiative surfaces, digital neurogenesis decay | `tests/test_stability_modulators.py` |

### 8.2 Persistent identity as an operational hypothesis

The proposed runtime representation of identity brings together consolidated graph structure, protected commitments, persistent being-state, relational/affective regulatory variables and an auditable decision history.

These are state representations, not indicators of personal experience or moral status. Their scientific value depends on durability, selective change, consistency across contexts and evidence that they affect future behaviour beyond what a baseline with prompt history or ordinary retrieval already achieves.

### 8.3 Stability of recurrent adaptive loops (Path A)

Recurrent positive feedback can amplify activity rather than usefully adapt. In the historical ASTRA design, stress, curiosity and activations of memories are coupled to avoid unchecked escalation. The implementation record of July 2026 introduces four limited stabilisation measures:

| Wave | Intended function | Historical reference |
|---|---|---|
| S0 | Stability telemetry | `stability_snapshot` |
| S1 | Reduced initiative and curiosity under high stress; more restrictive communication in stress-lock state | CuriosityEngine and InitiativeEngine |
| S2 | Discrepancy- and inactivity-related relaxation of selected dynamic state and graph relationships | LifeCircuit, DNEngine and temporal state |
| S3 | Fatigue of a curiosity channel under repeated activation | CuriosityChannelFatigue |

The development notes report unit checks for these relationships. They do not establish that a long-running agent is always stable or safe, nor that the mathematical behaviour of recurrent graphs is generally solved. The protected constitution is outside the adaptive path of those modulators; validation and memory plasticity remain separate aspects of the design. The alternative per-node rebuild (Path B) was archival at the reported cutoff, not an implemented result. See the [supplementary stability note](../appendix/en/Astra_Stability_Waves_S0_S3_Path_A_Note.md).

## 9. Prediction: the Twin Divergence Test

### 9.1 Prospective protocol

The central experiment follows from the CRT thesis rather directly. Instantiate agents A and B with matched model, runtime architecture, persisted structure, configuration and initial state; expose them to different histories; then compare decisions on identical subsequent inputs. The original example contrasted technical material and relatively successful encounters with contradictory material and more failed tasks. Such a contrast is useful as an exploratory demonstration, but if all history factors vary together, the resulting differences cannot be assigned to any single mechanism.

In a controlled study, matched-history repeats are needed to estimate ordinary variation. The test should distinguish the effects of history from different current instructions, unequal access to evidence, stochastic generation and unequal task opportunity. A memory-only or nonplastic baseline is particularly important: a system can legitimately respond differently because it retrieves a different document, without any demonstrated advantage from a proposed adaptive layer.

Record the test conditions and evaluation criteria before inspecting the results. Compare independent histories and held-out probes, accounting for repeated measurements from the same agent. The authorship-specific hypothesis is not that every pair must diverge on every question. It is that a meaningful treatment of history should produce reproducible, attributable differences under conditions in which the acquired history is relevant.

### 9.2 Measurements

| Observable | Interpretation to investigate |
|---|---|
| Retrieved memory and provenance | Distinct evidence made available by the histories |
| Node and relationship activation | Differences in the relevant graph state |
| Regulatory/self-state variables | Differences in the recorded internal condition |
| Curiosity and initiative | Differences in appraisal of the same information gap |
| Arbitration outcomes and decision trace | Differences in selected or deferred responses |
| Held-out response quality and behaviour | Whether the differences matter to an external task |
| Post-response persistence | Whether observed effects persist beyond the immediate encounter |
| TSD discrepancy and consolidation events | Differences in the admitted temporal measurement |
| State-only fingerprint under compatible model interchange | Exploratory test of retained structure, distinct from behavioural equivalence |

The original proposal also includes permanence across restarts and, as a stronger optional condition, a compatible change of foundation model. A fingerprint can show equality or difference of an identified stored representation; it does not alone establish continuity of cognition or identity.

### 9.3 Interpretation and falsification

Scalar trace differences, such as absolute differences between curiosity scores or discrepancies, and categorical differences in arbitration regime are informative descriptors. For example:

$$
d_C=|C_A-C_B|,\qquad d_{\Delta}=|\Delta_A-\Delta_B|,
$$

with a regime difference represented separately rather than treated as a continuous distance. Missing or incomparable observations must be recorded as unavailable, not silently converted into zeros. Measurements require a common scale and a declared comparison policy.

Three different questions must not be conflated:

1. **Persistence:** Did divergent histories produce measurable, durable differences in the represented state?
2. **Causal relevance:** Do the historical state differences account for selected behavioural differences beyond ordinary retrieval or output randomness?
3. **Usefulness:** Do the adaptive functions yield desirable task outcomes, rather than arbitrary preference changes or degradation?

For relevant held-out probes, the absence of reliable differences relative to a suitable control would count against the stated functional-history hypothesis under those conditions. It would not demonstrate that a software call is physically unwired. Conversely, large differences in graphs or outputs are insufficient if they can be explained by confounding variables, a predetermined persona or ordinary retrieval. Trace inspection, controlled comparisons and predeclared behavioural criteria are required. No new result of that experiment is reported in this edition.

### 9.4 Functional self-uniqueness

The author uses *functional self* to describe the conjunction of internal regulatory representations (sometimes called digital qualia proxies), inherited/configured predispositions, retained experience and a trajectory over time. A schematic composition is

```text
functional self ≈ state proxies
                ⊕ initial configuration and predispositions
                ⊕ persisted experience
                ⊕ temporal trajectory
```

The symbol ⊕ denotes a conceptual combination, not mathematical addition or a measured soul. The philosophical motivation includes the uniqueness of an encountered history: two initial copies can subsequently have different trajectories. Digital systems can also be copied or replayed, so absolute irreplicability does not follow from the model. The experimentally defensible claim is conditional trajectory-dependent differences; the identity and significance of those differences remain matters for evaluation.

## 10. Related work and the contribution claimed

The framework draws upon several existing bodies of thought. The relation to each is limited and specific.

| Research area | Relevant connection | Distinction in the present proposal |
|---|---|---|
| Compatibilist accounts of action and the intentional stance | Actions may be described in causal or functional terms | TI specifies an observable architectural process; it does not settle metaphysical questions. |
| Predictive processing and self-discrepancy | State or prediction mismatch matters | TSD accumulates a defined reference discrepancy as a runtime signal, rather than claiming equivalence with free energy. |
| Complementary learning systems and three-factor learning | Fast and slow learning; modulated eligibility | Distinct persistence planes and salience/validation policies for an artificial agent. |
| Cognitive architectures such as Soar, ACT-R and LIDA | Structured cognitive cycles and persistent representations | The proposed integration is centred on an interchangeable language-model component and history-sensitive regulation. |
| Memory-augmented language-model agents (Park et al., 2023; Packer et al., 2023; Shinn et al., 2023) | Retrieval, memory tiering and persisted feedback | CRT requires causal relevance of changed structure, rather than attributing every retrieval benefit to plasticity. |
| Principle-guided AI design (Bai et al., 2022) | Behavioural constraints and principle-guided training | A protected constitution bounds adaptation in the proposed architecture. |
| Biological regulation and basal cognition | Distributed coordination around a reference | Inspiration for a computational control problem, not proof of equivalence with living cells. |

The contribution proposed here is the **synthesis**: TI and TSD within CRT, linked to selective curiosity-to-volition, graph memory, stratified plasticity and a twin evaluation of history-dependent behaviour. Some ingredients have well-established precedents; the evidence still needed concerns the combined system and the incremental contribution of its mechanisms. A comprehensive novelty or priority review remains outside the scope of this manuscript.

## 11. Methods and evidence status

The historical apparatus is described as a Python runtime, with optional FastAPI/Next.js interface, persisted EGN ledger and JSON-based being/Atlas state. The record identifies tests for priming, Hebbian-style learning, arbitration and layer policy, with shadow, canary and live modes for graph influence. It also names dry-run twin, permanence and A2–A7 calibration work.

This description does not include the complete source, full test corpus, raw trace dataset or results of an externally reproduced longitudinal evaluation. In particular, a dry test verifies aspects of the deterministic apparatus but cannot establish that an underlying language model changes its decisions usefully as a result of lived interaction. A component-level test likewise does not by itself validate an integrated cognitive claim.

For scientific interpretation, distinguish architectural connectivity (a software path exists and is exercised), causal behavioural effect (the path changes measured outcomes compared with controls), and generalisation (benefits extend to novel tasks and long horizons). A result at the first level is valuable engineering evidence but does not justify claims at the second or third. This publication retains the historical evidence boundary rather than presenting the development record as a completed experimental paper.

## 12. Boundaries of the claim

The framework proposes that intention-like selection, reference discrepancy, selective learning, persistence and logged arbitration can be given operational definitions; that protected and plastic representations can coexist; and that history can potentially produce attributable behavioural differences. These are design claims or hypotheses whose usefulness must be measured.

It does not establish phenomenal consciousness, phenomenal qualia or a metaphysical soul. It neither proves metaphysical free will nor establishes a biological mechanism of life within a computer. References to quantum ethics or the Monolith in the historical philosophical corpus are analogical or speculative, not evidence for literal quantum computation or physical laws in this runtime.

The term *functional free will*, used in earlier project notes, refers narrowly to non-compulsory, constrained selection among admissible behaviours, including deferral. It will not be used here to assert the existence of subjective volition. Similarly, the functional self-bundle is a model of continuity whose features can be inspected; it is not a proof of a person's existence.

AGI in its ordinary scientific sense is not demonstrated. Nor have the superiority, necessity, sufficiency or universality of the combined architecture been established. Component labels and human-readable traces cannot substitute for measurements of behaviour and external validation.

## 13. Continuation: from functional agency to controlled structural emergence

### 13.1 A second question follows from the first

If history can alter an agent's later decisions, might it also influence which additional capabilities the system identifies as needed? This is the extension of the original framework that the author calls *controlled structural emergence*. CRT supplies the history-dependent path; TI and TSD specify aspects of decision and regulation; curiosity-to-volition identifies possible gaps; stratified plasticity distinguishes enduring information from transient activity. The extension concerns the representation of new possible functions.

The distinction between a proposal and an acquired capability is essential. A description of a potential skill does not constitute working software, and working software does not establish permission to run it. The original use of *morphogenesis* and *organs of action* is a biological metaphor for bounded structural extension, not a claim of self-producing life.

### 13.2 The proposal boundary

In the published conceptual sequence, a relevant observation may motivate a candidate capability, possibly informed by cross-domain reasoning. The candidate is a reviewable artifact, not a modification to the protected runtime. It remains distinct from validation, independent review, authorization and any permitted deployment; rejection remains a valid outcome.

```text
Relevant gap → possible capability description → reviewable proposal
                 (may be declined, deferred or externally reviewed)
```

Nothing in this account authorizes autonomous installation, changes to the protected core, or the circumvention of constraints. A proposal may have intellectual value without being executed. Even a successful bounded implementation would establish only the specified capability, not general intelligence.

### 13.3 Semantic Skill Expansion in the historical design

Early ASTRA notes use the terms Semantic DEX Code Seeder, Semantic Code Engine, Semantic Function Seeding, Semantic Defense Seeder and Semantic AutoCoder. Their common idea is that meaningful concepts can identify candidate functions or defensive requirements. The later documented design narrows that ambition to Semantic Skill Expansion (SSE), in which artifacts remain proposals unless assessed and authorized through independent project controls.

| Earlier aspiration | Documented 2026 restriction |
|---|---|
| Live rewriting of runtime behaviour | Proposals rather than unrestricted editing of the running core |
| Unbounded proactive generation | Bounded, reviewable candidates |
| Free semantic redefinition | SafeDEX and protected semantic/ethical constraints |
| General self-modifying agent | Controlled, permission-limited change outside the protected core |

The historical terminology *defense seeding* concerns a proposal to resist manipulation, injection or coercion. Its definition is not evidence of actual protection. A proposed filter has no security value until independently evaluated.

### 13.4 Example of the distinction between concept and artifact

Consider a runtime that repeatedly encounters an inconsistent document field. It may record a capability proposal such as *validate this field against the format defined by the user*, together with the observation that motivated it and an explicit status of **proposal, not installed**. This example illustrates a record of need and intended function. No execution mechanism, generated implementation or installation path is necessary to demonstrate the conceptual distinction.

The longer-term research question is whether such proposals are attributable to prior relevant experience, coherent with the requested task and genuinely useful in appropriately controlled evaluation. Their mere quantity or novelty is not an indicator of intelligence.

### 13.5 Meaning of “digital life”

The author uses *digital life* in the functional, aspirational sense of an architecture with durable identity-related state, plastic memory, constrained initiative, homeostatic regulation and the capacity to represent possible structural extensions while maintaining protected commitments. It is an organizing ambition, not an established scientific classification of ASTRA as a living or sentient organism.

The metaphors of CRT as physics, TI/TSD as the kinematics of agency, plasticity as rules of tissue and semantic seeding as morphogenesis describe how the concepts fit together. They do not establish physical laws or a literal equivalence to biological growth.

### 13.6 Prospective extension to the twin experiment

The original framework predicts that distinct relevant histories could lead initially matched agents to identify different capability needs under the same later probe. An evaluation would examine the coherence, provenance and usefulness of proposals relative to controls, not whether systems autonomously install or expand their capabilities. No outcome for this extension is presented here. A difference unconnected to relevant past experience would not support the proposed explanatory mechanism.

### 13.7 Terminology and scope

| Term | Operational or aspirational meaning in this work | What the term does not establish |
|---|---|---|
| AGI | Artificial general intelligence; a long-term external evaluation target | Generality demonstrated by architectural presence |
| Adaptive Sentient Infrastructure | Historical project designation for the author's continuity-oriented design | Sentience proven, or an alternative scientific definition of AGI |
| Digital life | Aspirational persistent, adaptive organisation under protected constraints | Metabolism, legal personhood or phenomenal experience |
| Synthetic continuity | Retained state, traceable changes and their possible causal relevance | A proof that a conscious self persists |
| Plasticity | Selective modifications to eligible persistent representations | Unlimited rewriting of the model or protected identity |
| Structural emergence | Proposal of possible additional functions within a controlled research boundary | Unrestricted self-modification or arbitrary installation |

## 14. Conclusion

The value of the proposed framework lies in making a familiar intuition testable: a system should be different tomorrow if an important event in its history has changed how it understands and responds to the world. In TI, a trigger contributes to a commitment through memory and regulation; in TSD, reference discrepancy is recorded as a defined signal rather than invoked as a mystery of internal time. CRT connects those functions to selective persistence and future causal influence.

A system can possess many such components without gaining a measurable cognitive advantage. Showing the entire path from an event to a retained structure, a later decision and an observable outcome is therefore more important than naming additional components. The matched-history and divergent-history comparisons described in §9 are especially valuable because they permit the architecture to fail its own test.

The author’s longer-term ambition includes controlled structural extension. That ambition remains subordinate to demonstrated useful adaptation, protected constraints and external evaluation. The framework's central scientific contribution, if the hypotheses are supported, will be a clearer account of how retained experience changes the way an agent subsequently operates. It does not depend on assuming that an artificial system feels the experience of change.

## 15. Research synthesis and qualification

### 15.1 The target in one sentence

Construct and evaluate a history-bearing artificial agent whose plastic structure can affect future decisions without erasing established protections. The original aspiration is an AGI-oriented architecture with measurable adaptation, not a declaration that AGI already exists.

### 15.2 Three complementary anchors

| Anchor | Function | Failure to guard against |
|---|---|---|
| Bounded initiative and selection | Connect relevant gaps to permissible commitments | Inert retrieval without meaningful initiative, or uncontrolled action |
| Fast, persistent episodic memory | Retain the specificity and provenance of experiences before slower consolidation | Loss of history or rapid interference with durable knowledge |
| Protected constitution and persistent state | Retain basic constraints and continuity across adaptation | Identity drift or invalid changes to protected behaviour |

These are complementary architectural requirements in the proposed design, not proof of universal necessity. The target is neither a fixed persona disconnected from experience nor unrestricted self-modification.

### 15.3 How the theories interlock

CRT asks how changed structure becomes a future cause. TI describes the action-selection process within that loop. TSD captures one aspect of the changing regulator. Curiosity-to-volition explains selective pursuit of gaps. Stratified plasticity describes which representations may persist and on which timescale. Semantic skill proposals extend the question from memory and behaviour to possible new functions under an external review boundary.

Each has its own testable responsibility; the overall thesis requires evidence that those responsibilities cooperate productively.

### 15.4 Reported development record and open questions

At 1 August 2026, the preceding edition reported architectural integration of the intention pipeline, TSD, EGN, Memory Atlas (C1+C3+), dual gating and consolidation hooks, constitution and being-state, rollback-capable human-approved self-model revisions, SafeDEX, Stage 3 graph routing and limited SSE v1–v3 proposal/validation work. This is a historical report from the project record, not fresh verification of the current private codebase.

The longitudinal evidence questions left open at that cutoff included adequate and relevant episodic experience, memory consolidation and pattern abstraction, attributable effects of plasticity on behaviour, generalisation across tasks, and externally evaluated, permission-constrained operation over longer periods. Appendix E decodes internal project labels associated with these questions.

#### 15.4.0 Three meanings of closure

| Meaning | Evidence required | Status at the historical cutoff |
|---|---|---|
| A — Architectural connectivity | Components communicate through the intended paths; eligible state may be retained. | Substantial integration reported. |
| B — Causal behavioural evidence | Controlled evaluations attribute relevant behavioural outcomes to retained history and adaptive structure. | Not established. |
| C — Generality | Broad useful transfer and reliable performance across novel, longer-horizon tasks under constraints. | Not established; no AGI claim. |

A successful integration test is not a test of generality. A twin disparity alone is not proof of cognitive benefit. Prospective qualification includes comparison with simpler baselines, evaluation of selective inquiry and retained structure, cross-domain transfer, persistence across restarts, protection against drift, and external held-out tests. Not all of these questions require or justify broad autonomy in a real environment.

### 15.4.1 Historical architectural decisions (20 July 2026)

Three restrictions were recorded in the project's Vision Package: preserve a protected core; use EGN and Memory Atlas as the existing episodic/semantic framework rather than introducing a redundant store; and require explicit human approval and rollback capability for approved revisions to the self-model. The 2026 notes also preserve a distinction between capability proposals and potential externally reviewed changes. Those decisions are recorded here for continuity of the original research, not as a new implementation plan.

### 15.4.2 Different optimization goals

A task-oriented agent can reasonably prioritize coverage, efficiency and reliability. A continuity-oriented design such as ASTRA additionally asks whether its retained history influences later choices. These goals can overlap, and a useful comparison should evaluate both rather than assume contemporary agent architectures lack memory, selective behaviour or constraints.

### 15.5 Reader takeaway

The original design question remains simple even where the architecture becomes extensive: can yesterday’s experience become part of tomorrow’s decision without corrupting the very structure that made learning possible? The answer is available to engineering and experiment, but it must be sought in outcomes rather than metaphor.

### 15.6 Conceptual figure

```text
Experience → eligible traces → retained relationships → patterns
    ↑                                                   │
    │                                                   ▼
    └──────── observed consequence ← bounded decision and response

Protected constraints govern permissible action and changes.
Validation governs which traces and relationships can become durable.
TSD measures specified reference discrepancy; it is not a biological clock.
```

---

## Appendix A — Minimal functional model (conceptual)

The following describes the data obligations of an experimental turn, rather than runnable code. The preceding version's illustrative class combined perception, memory priming, reference discrepancy, curiosity, arbitration, writeback and a proposal stage. The scientific concern is the separation and observability of those functions.

| Stage | Observable record |
|---|---|
| Perception | Input identifier and relevant interpretation |
| Memory | Retrieved records and provenance |
| Regulatory state | Reference version, measured dimensions and discrepancy |
| Arbitration | Candidate context, permissions, selection or fallback |
| Response | Observable outcome |
| Persistence | Eligible records, accepted/rejected disposition and state differences |
| Later test | Same declared conditions, recorded state/response differences against controls |

A complete implementation, independent test data, validation criteria and repeatable experimental environment would still be necessary to turn this functional specification into an empirical study.

## Appendix B — References and intellectual context

1. McClelland, J. L., McNaughton, B. L., & O’Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex: Insights from the successes and failures of connectionist models of learning and memory. *Psychological Review, 102*(3), 419–457. [doi:10.1037/0033-295X.102.3.419](https://doi.org/10.1037/0033-295X.102.3.419).
2. Kumaran, D., Hassabis, D., & McClelland, J. L. (2016). What learning systems do intelligent agents need? Complementary learning systems theory updated. *Trends in Cognitive Sciences, 20*(7), 512–534. [doi:10.1016/j.tics.2016.05.004](https://doi.org/10.1016/j.tics.2016.05.004).
3. Frémaux, N., & Gerstner, W. (2016). Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules. *Frontiers in Neural Circuits, 9*, 85. [doi:10.3389/fncir.2015.00085](https://doi.org/10.3389/fncir.2015.00085).
4. Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience, 11*(2), 127–138. [doi:10.1038/nrn2787](https://doi.org/10.1038/nrn2787).
5. Higgins, E. T. (1987). Self-discrepancy: A theory relating self and affect. *Psychological Review, 94*(3), 319–340. [doi:10.1037/0033-295X.94.3.319](https://doi.org/10.1037/0033-295X.94.3.319).
6. Levin, M. (2022). Technological approach to mind everywhere: An experimentally-grounded framework for understanding diverse bodies and minds. *Frontiers in Systems Neuroscience, 16*, 768201. [doi:10.3389/fnsys.2022.768201](https://doi.org/10.3389/fnsys.2022.768201).
7. Hu, E. J., et al. (2021). LoRA: Low-rank adaptation of large language models. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685).
8. Wang, X., et al. (2023). Orthogonal subspace learning for language model continual learning. [arXiv:2310.14152](https://arxiv.org/abs/2310.14152).
9. Bîtica, T. C. (2025–2026). [Causal Reverberation Theory](../02_CRT/en/Causal_Reverberation_Theory_EN.md), [ASTRA runtime synthesis](../04_runtime_synthesis/en/ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md) and [supporting theory corpus](../appendix/en/).

10. Block, R. A., & Reed, M. A. (1978). Remembered duration: Evidence for a contextual-change hypothesis. *Journal of Experimental Psychology: Human Learning and Memory, 4*(6), 656–665. [Article](https://www.montana.edu/rblock/documents/papers/BlockReed1978.pdf).
11. Sterling, P. (2012). Allostasis: A model of predictive regulation. *Physiology & Behavior, 106*(1), 5–15. [doi:10.1016/j.physbeh.2011.06.004](https://doi.org/10.1016/j.physbeh.2011.06.004).
12. Park, J. S., et al. (2023). Generative agents: Interactive simulacra of human behavior. [arXiv:2304.03442](https://arxiv.org/abs/2304.03442).
13. Packer, C., et al. (2023). MemGPT: Towards LLMs as operating systems. [arXiv:2310.08560](https://arxiv.org/abs/2310.08560).
14. Shinn, N., et al. (2023). Reflexion: Language agents with verbal reinforcement learning. *NeurIPS 36*. [Article](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html).
15. Bai, Y., et al. (2022). Constitutional AI: Harmlessness from AI feedback. [arXiv:2212.08073](https://arxiv.org/abs/2212.08073).
16. Dennett, D. C. (1987). *The Intentional Stance*. MIT Press.
17. Chalmers, D. J. (1995). Facing up to the problem of consciousness. *Journal of Consciousness Studies, 2*(3), 200–219. [Article](https://www.consc.net/papers/facing.html).
18. Laird, J. E., Newell, A., & Rosenbloom, P. S. (1987). SOAR: An architecture for general intelligence. *Artificial Intelligence, 33*(1), 1–64. [doi:10.1016/0004-3702(87)90050-6](https://doi.org/10.1016/0004-3702(87)90050-6).
19. Anderson, J. R., et al. (2004). An integrated theory of the mind. *Psychological Review, 111*(4), 1036–1060. [doi:10.1037/0033-295X.111.4.1036](https://doi.org/10.1037/0033-295X.111.4.1036).
20. Franklin, S., Madl, T., D'Mello, S. K., & Snaider, J. (2014). LIDA: A systems-level architecture for cognition, emotion, and learning. *IEEE Transactions on Autonomous Mental Development, 6*(1). [doi:10.1109/TAMD.2013.2277589](https://doi.org/10.1109/TAMD.2013.2277589).

Other intellectual points of reference from the earlier notes include Hofstadter’s work on self-reference and Hebbian learning. These sources provide context and relevant precedents, not verification of ASTRA or a comprehensive novelty review.

## Appendix C — Document lineage

The current manuscript preserves the line of development documented in earlier editions:

- The author’s 2025 concepts of Monolith, Variation, Triggered Intention, TSD, digital neurogenesis and causal reverberation.
- The subsequent CRT synthesis, Curiosity-to-Volition/BecomingConstitution notes, stratified plasticity and semantic function/defense-seeding blueprints.
- The July 2026 historical implementation mapping, including the layer orchestrator, plasticity gating, TSD consolidation signal, SkillProposalEngine and SafeDEX.
- v1.4, 20 July 2026: identity-filtered curiosity, inventive patterns, twin uniqueness and closure distinctions.
- v1.4.1, 20 July 2026: classify/deepen distinction.
- v1.4.2, 22 July 2026: Path A stability measures S0–S3.
- v1.4.3, 22 July 2026: readability and terminology additions; package synchronized 1 August 2026.
- v1.5.0-draft: editorial and scientific clarification of the same corpus, with explicit evidence boundaries, measurement caveats and terminology; no claim of new implementation or experimental results.

## Appendix D — Glossary

| Term | Meaning |
|---|---|
| CRT | Causal Reverberation Theory: history affects future behaviour through altered persistent structure. |
| TI | Triggered Intention: constrained, state-dependent action-like commitment. |
| TSD | Temporal Self-Deviation: accumulated discrepancy from a defined reference state. |
| C→V | Curiosity-to-Volition: selective transition from information gap to bounded initiative. |
| EGN | Elastic Graph Network: graph of memory traces and modifiable relationships. |
| Memory Atlas | Hierarchical memory records with categories and provenance (including lived, inherited and validated records). |
| CLS | Complementary Learning Systems; inspiration for fast/slow learning. |
| Dual gating | Separate consideration of salience and validation. |
| FrozenBIOS / BecomingConstitution | Protected commitments and constraints, not open to autonomous mutation. |
| SSE | Semantic Skill Expansion, a research direction for reviewable proposals of additional capabilities. |
| SafeDEX | Documented protected semantic and ethical constraints. |
| Inventic composition | Cross-domain associations and compositions of associations. |
| Functional self | A model combining regulatory-state proxies, configuration, retained history and temporal trajectory. |
| Digital qualia | Historical name for internal state proxies; not phenomenal sensations. |
| Homeostasis | Regulation of selected computational state variables. |
| Path A / Path B | Historical limited stability modulation / archived alternative rebuild. |

## Appendix E — Historical project labels

These labels describe the older development record; they are not independent scientific results or a current installation schedule.

| Label | Meaning |
|---|---|
| F1 | Sufficient relevant episodic experience for longitudinal evaluation. |
| F2 | Live-language-model twin and permanence evaluation. |
| B5 / P7 | Pattern/meta-pattern abstraction and compression research. |
| P7a / P7b | Historical proposal logging and policy-proposal phases. |
| P2 | Evidence of history-dependent structural and behavioural effects against baselines. |
| P4 / P5 | Historical labels for controlled SSE/DEX research. |
| D1 | Protected-core and proposal-only structural adaptation boundary. |
| D2 | Historical decision to use EGN/Atlas for memory continuity. |
| D3 | Human-approved self-model revision with rollback; no autonomous mutation of FrozenBIOS. |
| A / B / C | Architectural connectivity / causal behavioural evidence / broad generality. |

