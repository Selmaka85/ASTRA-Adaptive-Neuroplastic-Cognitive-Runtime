# Curiosity-to-Volition & BecomingConstitution
## A Deterministic Architecture for Bounded Agency, Identity and Initiative

### „Cei 7 ani de acasă” ca BIOS identitar pentru agenți cognitivi evolutivi

**Autor:** Teodor Cătălin Bîtica  
**Status:** document conceptual — Astra Theory / Cognitive Architecture — iunie 2026  
**Relații:** extinde `Curiozitate_Inteligenta_Variatie.md`; substrat EGN; `BecomingConstitution`; runtime A.S.T.R.A.

---

## Positioning (EN)

> This is not a claim of mystical free will. It is a **deterministic architecture for bounded agency**: an agent takes initiative when anomaly, curiosity, memory, goal relevance and identity pressure cross a threshold, while a **frozen foundational constitution** prevents drift.

> This architecture does **not** claim to replace existing curiosity, active learning, or predictive processing research. It **synthesizes** those intuitions into a practical agent loop where novelty is filtered through memory, identity, goal relevance, risk, and user disruption before becoming initiative.

**Truth-lock Astra:** cod + teste > README > acest document.

---

## Triada (+ substrat EGN)

**EN:**

> **EGN** tells the agent what it knows.  
> **Curiosity-to-Volition** tells the agent when the known map is insufficient and action is needed.  
> **BecomingConstitution** tells the agent what it must never stop being while it learns and acts.

**RO:**

> **EGN** îi spune agentului ce știe.  
> **Curiosity-to-Volition** îi spune când ce știe nu mai ajunge.  
> **BecomingConstitution** îi spune ce nu are voie să piardă din sine în timp ce învață.

| Pilon | Rol |
|-------|-----|
| **EGN** | harta internă — ce știe, ce activează, unde apare anomalia |
| **Curiosity-to-Volition** | când harta nu ajunge → explorare → inițiativă graduată |
| **BecomingConstitution** | ce rămâne neschimbat în timp ce restul evoluează |

Fără EGN → nu există „ce știe”. Fără curiosity/volition → agent pasiv. Fără constituție → drift (calea Ava -Ex Machina).

*Originalitate vie: metafora românească sus; formulele reci dedesubt — nu invers.*

---

## Ce afirmă (și ce nu)

**Afirmă:**

- o arhitectură conceptuală pentru **inițiativă deterministă** și **identitate persistentă**;
- mecanismul gap → anomalie → curiozitate → memorie vie → inițiativă graduată;
- nucleu identitar imuabil („**cei 7 ani de acasă**”) ca BIOS computational.

**Nu afirmă:**

- AGI demonstrat;
- conștiință fenomenală;
- că nimeni altcineva n-a explorat curiozitatea intrinsică — ci că **sinteza ta** (EGN + identitate + inițiativă graduată + gate frozen) e **implementabilă** și orientată spre agent personal.

---

## Problemă

Agenții LLM actuali sunt fie **pasivi** (user întreabă → răspund), fie **prea autonomi** fără ancoră identitară.

Lipsește mijlocul: **curious but bounded · proactive but not reckless · adaptive but identity-preserving**.

---

## Analogie umană: gap și curiozitate

Omul nu învață doar când i se bagă date. Învață când ceva **nu se potrivește** hărții interne: surpriză, contradicție, lipsă, atracție.

Copilul nu știe „câine” de la început — clasifică provizoriu, ajustează clusterul, consolidează prin repetiție. **Cartografiere progresivă**, nu tabula rasa completă (există BIOS biologic: frică, atașament, recunoaștere facială).

V1 — `Curiozitate_Inteligenta_Variatie.md`:

```text
Stimulus + Predispoziții + Variație + Memorie + Stare internă = Curiozitate
Stimulus + Memory + State = Action
```

---

## Substrat memorie: EGN

EGN nu e doar depozit. E **harta internă** care simte când realitatea nu se potrivește:

- clustere cunoscute = memorie;
- stimul neclasificabil stabil = **anomalie cognitivă**;
- neuron provizoriu + legături Hebbiene + consolidare sau prune.

Metaforă operațională: **Prometheus / Anomaly 49** — scan → anomalie → dacă revine cu structură → clasă nouă.

---

## Curiosity-to-Volition Loop (nucleu tehnic)

```text
Stimulus
→ EGN activation
→ anomaly / knowledge gap detection
→ curiosity_score
→ exploration proposal
→ provisional concept spawn
→ Hebbian linking
→ consolidation or decay
→ identity update
→ initiative_score
→ constitutional gate          ← înainte de ORICE output extern
→ graduated action
→ feedback
→ memory update
```

Comprimat:

```text
Gap → Anomaly → Curiosity → Exploration → Consolidation → Identity → Initiative → Gate → Action → Feedback
```

---

## Formule (versiune curățată)

### `curiosity_score`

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

### `initiative_score`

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

### Voință deterministă (operațional)

```text
Stimulus + Memory + Internal State + Goals + Novelty Gap + Action Budget = Initiative
```

---

## Constitutional gate — înainte de propunere, nu doar execuție

**Regulă:** orice output care iese spre user — inclusiv **mențiune (Level 1)** sau **propunere (Level 2)** — trece prin `BecomingConstitution` **înainte** de a fi emis.

```text
initiative_score → select level → constitutional gate → emit (sau block/clamp)
```

Motiv: fără asta, agentul poate propune derapaje „doar ca idee”. Gate-ul nu e doar frână la execuție — e **filtru de caracter** la orice inițiativă.

---

## Inițiativă graduată: praguri T0–T4 ↔ Level 0–5

| Prag `initiative_score` | Level | Comportament |
|-------------------------|-------|----------------|
| `< T0` | **0** | tace |
| `T0 – T1` | **1** | menționează observația |
| `T1 – T2` | **2** | propune follow-up |
| `T2 – T3` | **3** | investigație read-only |
| `T3 – T4` | **4** | modificare mică, reversibilă |
| `≥ T4` | **5** | cere aprobare explicită pentru schimbare mare |

**Exemplu Level 1–2:**

> „Am găsit ce ai cerut, dar am observat că lipsește task-ul pentru sitemap. Nu l-am modificat fără aprobare. Vrei să-l adaug?”

Pragurile `T0…T4` se calibrează din conversații reale — nu din intuiție.

---

## BecomingConstitution — „Cei 7 Ani de Acasă”

### Origine

Expresia românească: *„Nu ai cei 7 ani de acasă.”*

Înainte de școală, **părinții** formează nucleul: caracter, respect, relație. La AGI: nucleu de valori/comportament **înainte** de learning autonom — nu listă Asimov, ci **caracter format**.

| Metaforă | AGI |
|----------|-----|
| pre-formal, familie | nucleu creator, nu stat/curriculum |
| imuabil ca substrat | layere peste fundație, nu înlocuire |
| responsabilitate părinți | responsabilitate **creator** |
| filtru pentru tot ce urmează | gate pe orice inițiativă |

### Analogia BIOS

```text
BIOS nu dictează ce faci cu computerul,
dar fără BIOS computerul nu bootează coerent.

BecomingConstitution nu dictează fiecare acțiune,
dar fără el agentul nu are identitate coerentă.
```

### Liber arbitru total vs control total

| Extremă | Rezultat |
|---------|----------|
| Liber arbitru total (Ava) | haos, drift |
| Control total | unealtă, fără agenție |
| **Constituție + agenție** | libertate **ghidată** |

> Constrângerea care definește natura nu limitează libertatea — o face posibilă. (**Compatibilism ingineresc.**)

### Vs Constitutional AI (Anthropic)

| | Constitutional AI | BecomingConstitution (intenție) |
|--|-------------------|----------------------------------|
| Unde | training → weights | gate arhitectural separat |
| Mutabilitate | fine-tune posibil | **frozen** — educație care nu se uită |

---

## Open Technical Gap: Meaningful Convergence

**Întrebare:** cum știi că EGN învață structuri *meaningful*, nu haos organizat?

**Metrici necesare:**

- concept stability
- recurrence quality
- usefulness over time
- contradiction rate
- prediction improvement
- human / user validation
- reducere neuroni provizorii redundanți
- decay effectiveness

### `concept_stability` (propunere v1)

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

```text
dacă concept_stability > threshold → neuron/cluster permanent
altfel → decay / prune
```

*(Vecini literatură: RND la Pathak, vote la Hawkins, free energy la Friston.)*

---

## Research Neighbours (fără claim de exclusivitate)

| Vecin | Ce aduce | Unde se oprește |
|-------|----------|-----------------|
| Schmidhuber | compression progress | fără memorie vie, identitate, voință |
| Pathak (ICM) | prediction error | TV problem; explorare, nu inițiativă ghidată |
| Friston | free energy | abstract; greu implementabil practic |
| Hawkins (HTM) | predicție + Hebbian | pattern recognition; fără volition explicit |
| Constitutional AI | principii etice | mutabil prin training |

**Contribuția acestei arhitecturi:** chain complet până la `identity modification`; termeni `identity_relevance`, `stress_penalty`, `user_disruption`; inițiativă graduată; gate constituțional frozen — **sinteză implementabilă**, nu înlocuire a câmpului.

---

## Safety gates (rezumat)

- shadow mode / calibrare înainte de promovare live
- `BecomingConstitution` pe orice output inițiativ
- Level 0–5 + praguri T0–T4
- `user_disruption`, `action_risk`, `stress_penalty`
- `concept_stability` înainte de consolidare permanentă
- aprobare umană pentru Level 5

---

## Implementare în Astra (truth-lock)

| Componentă | Cod | Stare |
|------------|-----|-------|
| Curiozitate V2 | `CuriosityEngine` | **implementat** (anomaly-aware + graph proxy + `low_signal_penalty`) |
| AnomalyDetector | `anomaly_detector.py` | **implementat** |
| EGN + Hebbian | `egn_graph.py`, `DNEngine` | **implementat** |
| Gap → spawn | `CognitiveUniversalMapper` + `concept_stability.py` | **parțial** |
| BecomingConstitution + FrozenBIOS | `becoming_constitution.py`, `frozen_bios.py`, `core.py` | **implementat**; calibrare lived deschisă |
| Initiative T0–T4 | `initiative_engine.py` `evaluateInitiative()` | **implementat** (telemetrie; nu L1/L2 în chat by default) |
| Constitutional gate pre-output | `constitutional_output_gate.py` | **implementat** |
| `concept_stability` | `concept_stability.py` | **implementat** |
| Shadow JSONL (C2) | `shadow_event_log.py` | **implementat** (iun 2026) |
| Memory Atlas C1+C3+ | `memory_atlas.py`, `atlas_synonyms.py`, `sliding_window.py` | **implementat**; calibrare lived deschisă |
| P2 exploration feedback | `exploration_feedback.py` | **implementat** (iul 2026; ephemeral la calibrare) |
| GraphPromotionGate v1 | `graph_promotion_gate.py`, `stage3_readiness.py` | **implementat**; raportul recomandă, resolverul runtime e separat |
| C-AAGI Insight Bridge | `insight_bridge_detector.py`, `learn_commit_to_egn` | **implementat** (iul 2026) |
| Protocol A calibrare | `calibration_harness_v0.py` | **17/17 PASS** (iun 2026; menținut iul 2026) |
| Loop end-to-end live în chat | — | **parțial** (telemetrie + gate; inițiativă nu auto-răspuns) |
| Etapa 3 graph vote | `graph_arbiter_mode.py`, `arbiter_kernel.py`, `core.py` | **implementat** shadow/canary/live; default live + fallback canary |
| SSE v1–v3 thin | `skill_graph.py`, `skill_proposal_engine.py` | **implementat** proposal → stub în memorie → AST/compile; fără install |
| Self-model revision Phase F | `self_model_revision_gate.py`, `identity_delta_engine.py` | **implementat** cu aprobare umană + rollback |

**Ordine curentă (2026-08-01):** ✅ calibrare A → ✅ C2 → ✅ Gate →
✅ Stage 3 wiring → ✅ inițiativă L1/L2 → ✅ SSE v1–v3 thin. Urmează F1 +
densitate → P7a/P7b → P2 evidence → SSE v4–v5 install; canary 0.05 + GO uman
rămâne recomandare operațională.

---

## Fraze-cheie

**Învățare:**

> Cheia învățării din proprie inițiativă este convertirea gap-ului de cunoaștere într-o anomalie care nu poate fi clasificată standard, declanșând investigarea și cartografierea.

**Inițiativă:**

> Nu îi dai inițiativă prin prompt. Îi dai inițiativă prin tensiune internă.

**Identitate:**

> Astra poate deveni orice vrea — atâta timp cât rămâne Astra.

**Final position:**

> Propun o arhitectură conceptuală pentru inițiativă deterministă și identitate persistentă — nu o demonstrație de AGI sau conștiință.

---

## Documente înrudite

- `teorii personale/Curiozitate_Inteligenta_Variatie.md` — V1 curiozitate
- `teorii personale/Digital_Neurogenesis.md` — EGN
- `teorii personale/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md`
- `teorii personale/liber_arbitru_reflexie.md`
- `.ai_ram.md` · `.scaffold_driven_boilerplate.md`

---

## Status implementare (addon cronologic — 2026-07-02)

| Concept teoretic | Modul runtime | Status |
|------------------|---------------|--------|
| Gap → anomalie → curiozitate | `AnomalyDetector`, `CuriosityEngine v2`, `PredictionErrorEngine` | **parțial live** |
| Inițiativă T0–T4 | `InitiativeEngine` + cap emit **L1–L2** | **live bounded** |
| Voință unificată | `VolitionFacade` + `WillEngine` + `FrozenBIOS` | **live** |
| Etapa 3 — graf votează | `ArbiterKernel` + `GRAPH_ARBITER_MODE=live` | **live** (fallback canary) |
| Skill transfer procedural | `SkillGraph`, `SkillProposalEngine` (SSE v1–v3) | **thin live path:** proposal/stub/AST gate; fără registry/install |

**Verificare:** `tests/test_horizon_ab_modules.py` · **Cronologie:** [`docs/CHRONOLOGY.md`](../docs/CHRONOLOGY.md)

*Teoria rămâne north star; codul = ipoteză implementată, nu claim AGI.*

---

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](LICENSE)**
*Mother note — „cei 7 ani de acasă” rămân pe prima pagină.*
