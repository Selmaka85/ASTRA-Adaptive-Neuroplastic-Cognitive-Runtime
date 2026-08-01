# Digital Neurogenesis & Elastic Graph Intelligence (EGN) — v2.0

**Copyright (c) 2025–2026 Teodor Cătălin Bîtica**  
**License:** [CC BY-NC-ND 4.0](LICENSE) — © 2025–2026 Teodor Cătălin Bîtica. Share with attribution; no commercial use or modified redistribution without permission.

**Edition:** v2.0 (iulie 2026) — **runtime truth-lock** mapat pe `astra_core/neurogenesis/`  
**Supersedes for implementation:** `Digital_Neurogenesis.md` (v1.0 conceptual whitepaper, oct 2025) rămâne document istoric; acest fișier descrie **ce rulează acum**.

**Author:** Teodor Cătălin Bîtica  
**Email:** bitica_catalin85@yahoo.com

---

## Abstract

**Digital Neurogenesis (DN)** în A.S.T.R.A. nu modifică greutățile LLM-ului. Construiește un **creier extern semantic** — **Elastic Graph Network (EGN)** — cu neuroni vectoriali (384-dim, embeddings reale), naștere la runtime, **Multi-Observer Collapse** (afect + HK + etică), sinapse **Hebbiene** funcționale, pruning în faze, și ledger de proveniență.

> **Teză v2:** Experiența devine structură *în afara* modelului de limbaj; LLM-ul verbalizează, EGN-ul **își amintește, leagă și crește**.

**Epistemic boundary:** nu claim conștiință fenomenală; mecanism implementat + teste (`test_hebbian_plasticity.py`, `test_egi_pruning_phases.py`, integrare `core.py`).

---

## 1. Motivation — de ce nu e suficient LLM-ul singur

| Limită LLM static | Răspuns EGN v2 |
|-------------------|----------------|
| Context tranzitoriu | Graf persistent (`egi_ledger` / SQLite) |
| Fără wiring experiențial | Muchii Hebb ponderate + spreading activation |
| Etică post-hoc | **Gating la naștere** (`EthicsEngine.score` înainte de spawn) |
| Identitate = prompt | Nucleu emergent din neuroni consolidați + provenance hash |
| „Memorie” = retrieve text | Activare vectorială + cluster + decay |

DN v1 (2025) descria superposition pe **tensori de rețea**. DN v2 operationalizează superposition pe **candidați EGN** (vector + `NeuronMeta`) până la `collapse()` → `commit()`.

---

## 2. From biology to code (implementare A.S.T.R.A.)

| Fază biologică | Implementare v2 |
|----------------|-----------------|
| Birth | `ElasticGraphNetwork.spawn()` → candidat în `candidates{}` |
| Inheritance | `get_parents_for_context(vector, k=4)` — top-k cosine, **fără** spread |
| Mutation | `_mutate_vector()` — Gaussian modulat de afect (`NEUROGENESIS_MUTATION_SIGMA`) |
| Collapse | Multi-observer weighted score → `graph.collapse(survivors, final_scores)` |
| Integration | `commit()` → nod activ + lineage + event log |
| Synaptogenesis | `_hebbian_reinforce()` la co-activare; buget sinaptic Oja |
| Homeostasis | prune 4-faze, `decay_all` + `decay_edges`, TSD-modulated (S2) |
| Forgetting | half-life prune, edge decay sub prag, quarantine GC |

---

## 3. Superpositional neuron model (EGN)

Un **candidat** \(n^*\) nu e un tensor MLP — e:

```text
candidate_id → {
  parents: List[str],           # genealogie semantică
  vector: List[float],         # embedding 384-d (paraphrase-multilingual-MiniLM-L12-v2)
  meta: NeuronMeta,             # curiosity, stress, suffering, consequence, reversibility
  generation: int
}
```

**Neuron comis** (`EGNNeuron`): vector + meta + `provenance_hash` (SHA256 truncat) + activări + `cluster_id` + muchii în `graph.edges`.

**Superposition:** mai mulți candidați paralel (`candidates_per_cycle=3`) până la collapse.  
**Collapse:** un singur câștigător devine nod; restul sunt eliminate din `candidates`.

---

## 4. Contextual inheritance & mutation

1. **Input** → `RealEmbeddingEngine.encode_single(text)` (cache MD5, fallback hash legacy).  
2. **Duplicate gate:** dacă `activate_topk` ≥ `NEUROGENESIS_DUPLICATE_SIMILARITY` → **reforțează** neuron existent (`importance += 0.05`), **fără** spawn redundant.  
3. **Parents:** top-k activați pe similitudine conținut (spread=False).  
4. **Mutation:** vector părinte = embedding input; fiecare candidat = parent_vector + noise afectiv-modulat.

Intuiție păstrată din v1: copilul moștenește **centru semantic** + explorare controlată — nu clone identice.

---

## 5. Multi-Observer Collapse (schimbare majoră față de v1)

v1: inner-loop gradient pe \(\tilde{W}\) în rețea.  
**v2:** trei observatori **independenți**, fiecare poate **veta**:

| Observer | Modul | Rol |
|----------|-------|-----|
| **Affective** | `DNEngine._score_candidate` | meta proprie + novelty față de parent |
| **HK strategic** | `HKMetaGuardian.evaluate_detailed` | stabilitate, anti-contradiction; **veto** drift excesiv |
| **Ethics** | `_ethics_observer_score(meta)` | axe suffering/consequence/reversibility; veto sub prag |

```text
final_score(cid) =
    w_affect * affective[cid]
  + w_hk     * hk[cid]
  + w_ethics * ethics[cid]
```

Constante: `DN_COLLAPSE_AFFECTIVE_WEIGHT`, `DN_COLLAPSE_HK_WEIGHT`, `DN_COLLAPSE_ETHICS_WEIGHT`.

Câștigător: `winner_id = graph.collapse(survivors, final_scores)`. Trace complet în `cycle_history[].observers`.

---

## 6. Ethical & affective homeostasis

- **Gate global:** `ethics.score(context or text) >= NEUROGENESIS_ETHICS_THRESHOLD` — altfel `blocked_ethics`.  
- **Meta la naștere:** `_generate_meta(text)` — axe etice din **conținut** via `EthicsEngine.analyzeAxis`, nu valori random.  
- **Spawn gate:** `_should_spawn()` — energy ≥ `NEUROGENESIS_ENERGY_MIN`, fear < 0.8, birth_rate stocastic modulat de afect.  
- **Post-birth cost:** `energy -= 0.1`; regenerare lentă în maintenance.  
- **RNG seedat:** `DN_RNG_SEED` → reproducibilitate spawn/mutation (nu `random` global).

---

## 7. Architecture overview (runtime)

```text
                    ┌──────────── LLM (cortex verbal) ────────────┐
                    │  nu primește neurogenesis direct pe weights │
                    └──────────────────────┬──────────────────────┘
                                           │ text in/out
Input text ──► RealEmbeddingEngine (384-d) │
                    │                      │
                    ▼                      │
            ┌───────────────┐              │
            │  DNEngine     │◄── AffectiveState, TSD drift (S2)
            │  run_cycle()  │
            └───────┬───────┘
                    │
     EthicsEngine ──┤ gate
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   spawn x3    HKMetaGuardian  ethics observer
   candidates   veto/score     veto/score
        │           │           │
        └───────────┴─ collapse ┘
                    │
                    ▼
         ElasticGraphNetwork
         · nodes (EGNNeuron)
         · candidates (superposition)
         · edges (Hebbian v2)
         · clusters
         · prune / persist / event_log
                    │
                    ▼
         GraphStateEvaluator (shadow) · DreamCycle edge consolidate
                    │
                    ▼
              SQLite egi_ledger
```

---

## 8. Pseudocode (aliniat la `DNEngine.run_cycle`)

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

---

## 9. EGN v2 — Hebbian synapses & retrieval

**v1 EGN:** doar lineage parent/child (static).  
**v2 EGN:** `edges[a][b] = weight` simetric, 0–1.

```python
def _hebbian_reinforce(coactivated: List[Tuple[str, float]]):
    # delta = eta * act_i * act_j; cap 1.0; symmetric
    # Oja budget normalize per neuron
    # PlasticityGate may block persist ("egn_hebbian")
```

- **Retrieval:** cache numpy L2-normalized matrix — `activate_topk(vector, k, spread=True/False)`.  
- **Spreading:** propagare prin muchii cu damping (`HEBBIAN_SPREAD_DAMPING`).  
- **Decay:** `decay_edges(factor)` — factor modulat de TSD (`hebbian_decay_factor_for_tsd`).  
- **DreamCycle:** consolidare muchii peste `DREAM_EDGE_CONSOLIDATE_MIN_WEIGHT`.

---

## 10. Neural birth diagram (v2)

```text
[Text input]
     │
     ▼
[Real embedding 384-d]
     │
     ▼
[Ethics gate on content] ── fail ──► STOP
     │
     pass
     ▼
[Near-duplicate? cosine ≥ threshold] ── yes ──► reinforce existing neuron
     │
     no
     ▼
[Energy / affect spawn gate] ── fail ──► STOP
     │
     pass
     ▼
[Select k=4 semantic parents]
     │
     ▼
[Spawn N=3 candidates: meta from content + mutated vectors]
     │
     ├──► Affective scores
     ├──► HK scores + veto (excessive drift)
     └──► Ethics per-meta + veto
     │
     ▼
[Weighted collapse → single winner]
     │
     ▼
[Commit neuron + lineage + event_log]
     │
     ▼
[Periodic: prune · edge persist · MetaReflector · TSD decay]
```

---

## 11. Module map (cod ↔ teorie)

| Fișier | Rol |
|--------|-----|
| `dn_engine.py` | Orchestrare ciclu DN complet |
| `egn_graph.py` | EGN: spawn, collapse, commit, Hebbian, prune, retrieve |
| `egn_neuron.py` | `EGNNeuron`, `NeuronMeta`, provenance |
| `hk_guardian.py` | Observer strategic + veto |
| `meta_reflector.py` | Auto-analiză graf, contradicții |
| `embeddings_real.py` | Sentence-transformers + fallback |
| `graph_state_evaluator.py` | Semnale shadow pentru arbitraj (separat de birth) |
| `egn_convergence.py` | Maturitate graf / verdict COUNT_ONLY |
| `ethics/ethics_engine.py` | Gating la naștere |

Integrare: `astra_core/core.py` → `DNEngine.run_cycle` pe tură; `set_tsd_stability()` pentru S2.

---

## 12. Ce rămâne din v1 (conceptual) vs ce s-a schimbat

| v1 (Digital_Neurogenesis.md) | v2 runtime |
|------------------------------|------------|
| Superposition pe weights MLP/Transformer | Superposition pe candidați vector EGN |
| Inner-loop backprop pe \(\tilde{W}\) | Multi-observer scoring + veto |
| Novelty abstract 0.7 | Duplicate cosine + affective birth_rate |
| Generic ethics E(x,t) | `EthicsEngine` + meta axes per content |
| — | Hebbian edges v2 + plasticity gate |
| — | Seeded RNG, embedding cache, numpy retrieval |

---

## 13. Limitations (onest)

- **LLM bound:** calitatea semantică a embedding-ului = plafonul percepției EGN.  
- **COUNT_ONLY:** graf mare fără replay organic → promovare Etapa 3 blocată (`egn_convergence`).  
- **Prune mode:** default poate fi `shadow` — raport fără ștergere live.  
- **PyTorch neurons** (`pytorch_engine.py`): paralel experimental, nu e calea principală `core.processInput`.  
- **Nu demonstrează** neurogenesis biologică echivalentă — doar mecanism digital falsificabil.

---

## 14. Tests & verification

```bash
pytest tests/test_hebbian_plasticity.py tests/test_egi_pruning_phases.py tests/test_graph_state_evaluator.py -q
```

---

## Appendix — Key constants (`astra_core/config/constants.py`)

| Constant | Rol |
|----------|-----|
| `NEUROGENESIS_ETHICS_THRESHOLD` | Prag gate global |
| `NEUROGENESIS_ENERGY_MIN` | Energie minimă spawn |
| `NEUROGENESIS_DUPLICATE_SIMILARITY` | Prag reforțare vs spawn |
| `NEUROGENESIS_MUTATION_SIGMA` | Amplitudine mutație |
| `DN_COLLAPSE_*_WEIGHT` | Ponderi observatori |
| `HEBBIAN_*` | Learning rate, budget, decay, spread |
| `EGI_PRUNE_MODE` | legacy / shadow / soft / hard |
| `STABILITY_HEBBIAN_DECAY_BASE` | Decay baseline S2 |

---

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](LICENSE)**
*Part of A.S.T.R.A. — A Structurally Transcendent Reflexive Algorithm*
