# Digital Neurogenesis and Elastic Graph Network (EGN): v2.0

**Author:** Teodor Cătălin Bîtica  
**Original period:** 2026-07  
**Document status:** Historical runtime design and reported July 2026 implementation snapshot  
**Editorial edition:** 1.5.0-draft  
**License:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## Abstract

The second edition of Digital Neurogenesis (DN) changes the central implementation object: instead of growing tensors within the language model, it builds a persistent semantic graph external to the model. The graph contains vector representations, candidate and committed nodes, contextual lineage, adaptive edges, and a record of transitions. According to the July 2026 implementation note, candidates are evaluated by affective, strategic and ethical observers, and are subject to maintenance and gating. This edition describes that historical design and reported snapshot; it makes no claim about the latest private runtime or the presence of phenomenal consciousness.

## 1. Why an external graph?

Earlier work contemplated changing a neural network itself. The revised design separates the verbal model, which produces and interprets language, from a persistent adaptive representation. Contextual representations can be stored and associated without changing the weights of the base LLM. The distinction motivates the use of a graph with mutable links alongside persistence, retrieval, maintenance and explicit gating.

This may help address differences between transient inference context and persistent experience. It does not establish superiority over existing memory architectures, retrieval-augmented generation or continual-learning methods.

## 2. Operational meaning of neurogenesis

The reported implementation used the following mapping, where every term denotes an ordinary computation rather than a biological process.

| Concept | Reported July 2026 surface |
|---|---|
| Birth | `ElasticGraphNetwork.spawn()`, provisional candidate representation |
| Inheritance | `get_parents_for_context`, semantic ancestry based on similarity |
| Mutation | `_mutate_vector()`, vector perturbation regulated by affective state |
| Collapse | Candidate selection via observer evaluations and veto |
| Integration | `commit()`, graph node, lineage and event record |
| Synaptic adaptation | Reinforcement of co-activated edges; bounded normalization |
| Homeostasis | Population pruning, node and edge decay; TSD modulation |
| Forgetting | Removal of unusable traces and maintenance of quarantine |

“Superposition” denotes multiple uncommitted candidates. “Collapse” denotes selection and commitment of one of those candidates. Neither describes a quantum process.

## 3. Candidate representation and ancestry

The snapshot describes a candidate record containing a parent list, a vector, a `NeuronMeta` record and a generation field. It reports 384-dimensional embeddings using `paraphrase-multilingual-MiniLM-L12-v2`, and a committed `EGNNeuron` with additional provenance, activation and cluster information. A truncated SHA-256 provenance identifier and graph edges were reported as bookkeeping features, not as proof of meaningful identity.

The input is represented through an embedding engine; the design distinguishes reinforcement of a near-duplicate existing representation from consideration of a novel candidate. Semantic ancestors are selected by similarity, and candidate representations are perturbed around the input representation. The original note identifies cache behavior, a legacy hash fallback and seeded random generation as implementation details. These are reported properties of a past revision, not dependencies verified here.

## 4. Multi-observer evaluation

The v2 snapshot replaces the v1 inner-gradient adaptation with candidate evaluation by three observers. The affective observer estimates properties of the candidate, the HK strategic guardian considers consistency and drift, and an ethical observer evaluates metadata related to modeled consequences, suffering and reversibility. The design gives vetoes precedence over ranking. Among surviving candidates, the historical aggregation was

$$
score(c)=w_{aff}A(c)+w_{HK}H(c)+w_{eth}E(c).
$$

The observer names and scores are implementation abstractions. This expression does not demonstrate independent, calibrated or morally correct evaluation. In particular, a ranking does not override a veto, and observer scores must not be interpreted as moral judgments of people.

## 5. Stability and maintenance

The design record describes a global ethical content gate, candidate-specific metadata, affective and resource constraints on spawning, a reported energy cost for birth and regeneration during maintenance. It also reports bounded adaptive edges and TSD-regulated decay. These are intended to reduce redundant or unstable growth; they do not constitute proof of long-horizon stability or ethical adequacy.

The foundational layers remain distinct from these adaptive graph surfaces. In the reported design, graph growth is not a procedure for changing the LLM's weights or rewriting the agent's governing constitution.

## 6. Architecture of the historical snapshot

The original design joins a verbal model to external semantic representations, with the following conceptual components:

```text
Input → embedding → DN engine ← affective state and TSD
                          │
                     content gate
                          │
                          ▼
               provisional candidates
                          │
                affective / HK / ethical
                 evaluation and veto
                          │
                          ▼
               Elastic Graph Network
             nodes, lineage, edges, clusters
                          │
               evaluation and maintenance
                          │
                  persistent ledger
```

The implementation note reported a separate graph-state evaluator and a DreamCycle edge-consolidation path. The originally named persistence surface was the `egi_ledger` in SQLite. These names describe the snapshot, not independently available modules in this publication.

## 7. Historical implementation sketch

The original pseudocode below is retained as historical explanatory material; names and constants refer to the cited private implementation. It is incomplete and unverified as a standalone program. This edition does not add or modify its algorithm.

```python
def run_cycle(self, text: str, context: str = "") -> Optional[str]:
    parent_vector = self._text_to_vector(text)

    if self.ethics.score(context or text) < NEUROGENESIS_ETHICS_THRESHOLD:
        return None  # blocked_ethics

    top = self.graph.activate_topk(parent_vector, 1)
    if top and top[0][1] >= NEUROGENESIS_DUPLICATE_SIMILARITY:
        self.graph.get_neuron(top[0][0]).importance += 0.05
        return top[0][0]  # reinforced_existing

    if not self._should_spawn():
        return None  # blocked_energy

    parents = self.graph.get_parents_for_context(parent_vector, k=4)
    candidates, metas, affective_scores = [], {}, {}

    for _ in range(self.candidates_per_cycle):
        meta = self._generate_meta(text)
        vec = self._mutate_vector(parent_vector)
        cid = self.graph.spawn(parents, vec, meta)
        candidates.append(cid)
        metas[cid] = meta
        affective_scores[cid] = self._score_candidate(meta, vec, parent_vector)

    hk = self.hk.evaluate_detailed(self.graph, {...})
    ethics_scores, vetoed = {}, hk["vetoed"]

    for cid in candidates:
        if cid in vetoed:
            continue
        e = self._ethics_observer_score(metas[cid])
        if e < NEUROGENESIS_ETHICS_THRESHOLD:
            vetoed[cid] = "ethics_observer_veto"
            continue
        ethics_scores[cid] = e

    survivors = [c for c in candidates if c not in vetoed]
    if not survivors:
        return None

    final = {
        cid: (
            affective_scores[cid] * DN_COLLAPSE_AFFECTIVE_WEIGHT
            + hk["scores"].get(cid, 0) * DN_COLLAPSE_HK_WEIGHT
            + ethics_scores[cid] * DN_COLLAPSE_ETHICS_WEIGHT
        )
        for cid in survivors
    }
    winner_id = self.graph.collapse(survivors, final)
    neuron = self.graph.commit(winner_id)
    self._periodic_maintenance()  # prune, hebbian persist, TSD decay
    return neuron.id if neuron else None
```

## 8. Plastic edges and retrieval

The v1 graph was described as containing static lineage. The v2 design adds symmetric, bounded edges whose weights may be reinforced with co-activation. The source note describes a product of activations scaled by a learning factor, a cap and a per-node Oja-inspired budget. The plasticity gate may block persistence. Retrieval involves normalized vectors, with an optional damped spreading step over graph edges. Maintenance includes edge decay and possible consolidation in DreamCycle. These features preserve a distinction between transient activation and an authorized persistent update.

## 9. Reported implementation map

| Module | Reported responsibility |
|---|---|
| `dn_engine.py` | Coordination of the DN cycle |
| `egn_graph.py` | Candidate and graph lifecycle, edge adaptation, maintenance and retrieval |
| `egn_neuron.py` | Node metadata and provenance |
| `hk_guardian.py` | Strategic evaluation and veto |
| `meta_reflector.py` | Graph analysis and contradiction signals |
| `embeddings_real.py` | Embeddings and fallback |
| `graph_state_evaluator.py` | Shadow arbitration signals, distinct from node birth |
| `egn_convergence.py` | Graph maturity and COUNT_ONLY qualification |
| `ethics/ethics_engine.py` | Candidate creation policy |
| `astra_core/core.py` | Reported turn integration and TSD stability input |

The snapshot identified the following configuration families: ethical and minimum-energy thresholds, duplicate similarity, mutation width, observer weights, Hebbian learning/budget/decay/spread, prune mode and the stability decay baseline. Their intended roles are documented in the historical source; none is asserted optimal. Experimental PyTorch-neuron work was noted as a separate path, not the primary reported runtime path.

## 10. Differences from v1 and qualification

| 2025 hypothesis (v1) | July 2026 description (v2) |
|---|---|
| Candidate tensors in a neural model | Candidate semantic graph vectors |
| Inner-loop gradient adaptation | Observer evaluation and veto |
| Abstract novelty criterion | Similarity and affect-linked candidate consideration |
| Generic ethical field | Explicit content gate and per-candidate evaluation |
| Proposed graph integration | Adaptive graph edges, lineage, persistence and maintenance |

A large graph need not have useful structure. The note specifically reports a COUNT_ONLY condition for insufficient organic replay, a shadow pruning mode that may only report removals, and dependence on embedding quality. Full plasticity, comparative performance and phenomenal experience do not follow from these characteristics.

The reported component test references are retained:

```bash
pytest tests/test_hebbian_plasticity.py tests/test_egi_pruning_phases.py tests/test_graph_state_evaluator.py -q
```

The implementation repository and its test outputs are not included in this publication; the tests have not been independently rerun for this editorial edition. Their scope would not by itself establish improved overall cognition. The functional claim remains a hypothesis to be evaluated alongside matched baselines and longer-term retention and stability evidence.
