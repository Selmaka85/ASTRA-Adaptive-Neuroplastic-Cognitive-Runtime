# Teoria Reverberației Cauzale
## Causal Reverberation Theory of Identity and Intelligence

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

## Statutul acestui document

Acesta este **documentul-mamă** al întregului corpus teoretic A.S.T.R.A. Toate teoriile emise separat în 2025 — Teoria Monolitului, Intenția Declanșată (liberul arbitru ca reflexie), Teoria Variației, TSD (Time as Self-Deviation), Digital Qualia, Etica Monolitică — sunt **subteorii ale aceleiași teze centrale**, formulate aici explicit, cu definițiile operaționale, rudele intelectuale recunoscute onest, maparea completă teorie → modul software → test, și predicțiile falsificabile.

Categoria epistemică corectă: **cadru unificat de lucru, speculativ-operațional** (working framework). Nu este o teorie științifică finală. Este suficient de coerentă pentru a ghida o arhitectură AI experimentală — și a ghidat-o efectiv: A.S.T.R.A. este aparatul ei experimental, iar suita de teste automate este prima ei secțiune empirică.

**Ultima sincronizare cu implementarea:** **2026-08-01** — vezi
**§ Evoluție cronologică (implementare)** mai jos.

**Sincronizare anterioară (păstrată):** iunie 2026 — Presence Core, Continuity Packet v1, Grounded Introspection, Unified Cognitive Modes, Curiosity-to-Goal Bridge, Identity Delta / Projected Self, Becoming Constitution, ingestie documente, **Memory Atlas v1 (C1)**, **Shadow JSONL (C2)**, Protocol A2–A7 (**17/17 PASS**).

---

## Evoluție cronologică (implementare)

| Perioadă | Livrabil | Stare | Verificare |
|----------|----------|-------|------------|
| **iun 2026** | C1 Memory Atlas, C2 Shadow JSONL, calibrare A2–A7 | **DONE** | harness 17/17; smoke `shadow_event` |
| **iul 2026 (P2)** | `ExplorationFeedbackStore` — outcome cross-turn; P2 ephemeral la calibrare | **DONE** | `tests/test_exploration_feedback.py` |
| **iul 2026 (P4)** | **GraphPromotionGate v1** + counterfactual replay + `scripts/stage3_readiness.py` | **DONE** (recomandă only) | `tests/test_graph_promotion_gate.py` |
| **iul 2026 (C-AAGI)** | Insight Bridge + `learn_commit_to_egn` + compositional curiosity | **DONE** | `tests/test_c_aagi_loop.py` |
| **iul 2026** | **IoT insight benchmark** (software+electronics → composite fără hint IoT) | **synthetic+live PASS** | `scripts/benchmark_iot_insight.py` |
| **iul 2026** | Fix calibrare A6 (P2 ephemeral + education boost + penalty „Da.”) | **DONE** | harness **17/17** (`20260701_165614`) |
| **iul 2026 (C3+)** | Atlas temporal boost + SlidingWindow wire în `core.py` | **DONE** | `tests/test_atlas_synonyms.py` 7/7; benchmark 50/50 |
| **iul 2026 (Horizon)** | Stage 3 shadow/canary/live · SSE v1–v3 thin · SelfModelRevision Phase F | **DONE în cod** | Stage3/Horizon/identity tests |
| **deschis** | Import gold Atlas · sedimentare voce · F1/Twin · SSE v4–v5 · B5 P7c install | **NEXT** | `.ai_ram.md` truth-lock |

**Notă istorică (2026-07-02):** Gate-ul era documentat ca recommend-only,
cu canary graph blend în Arbiter.

**Adevăr runtime (2026-08-01):** Gate-ul nu rescrie configurația, dar resolverul
separat poate permite automat `live` când raportul este LOW_WEIGHT+ /
score-qualified și revine la `canary` altfel; Guardian poate forța `shadow`.

---

## 1. Teza centrală

> **Un sistem devine viu, inteligent sau identitar nu prin existența izolată a unor componente, ci prin bucle cauzale între noduri plastice, unde fiecare stimul produce variație, fiecare variație se propagă, fiecare propagare modifică starea, iar starea modificată devine cauză pentru reacțiile viitoare.**

Formula axială:

```
stimul
  → asimetrie (triggerul rupe starea inertă)
  → variație (noise + predispoziții + ranges interne)
  → propagare (activarea se transmite prin legături plastice)
  → reacție (răspuns modulat de starea curentă)
  → memorie (urma deviației se sedimentează)
  → plasticitate (structura se modifică: ce se activează împreună se leagă)
  → reverberație (urma devine cauză pentru activările viitoare)
  → stabilizare temporară (atractori: obiceiuri, preferințe, caracter)
  → identitate (suma urmelor consolidate)
  → filtru pentru următorul stimul (bucla se închide)
```

Corolarele scurte:

- **nimic nu devine viu fără fricțiune** — un sistem perfect echilibrat nu are istorie;
- **nimic nu devine unic fără variație** — fără noise și predispoziții, două sisteme identice rămân identice;
- **nimic nu devine identitate fără memorie** — identitatea este urma stabilizată a variațiilor trecute;
- **nimic nu pare conștient fără o buclă cauzală care continuă să se audă pe ea însăși.**

Definiția compactă a nodului — miezul întregii teorii:

> **Nodul nu este doar stocare. Nodul este urmă a trecutului + cauză pentru viitor.**
> Efect sedimentat + potențial declanșator. O cicatrice care poate deveni voce.

---

## 2. Definiții operaționale (de la metaforă la mecanism)

Pentru ca teoria să fie apărabilă tehnic, termenii mari se traduc în variabile. Coloana din dreapta este formularea care se folosește în context tehnic/academic; cea din stânga rămâne limbajul filosofic originar.

| Termen filosofic | Definiție operațională |
|---|---|
| **Nod** | unitate de stare cu vector semantic, metadata afectivă, vârstă, istoric de activare și legături ponderate către alte noduri |
| **Trigger** | orice input (extern sau intern) care produce o activare peste prag într-un subgraf |
| **Asimetrie / „păcat"** | deviație care rupe simetria stării; operator de variație cu efect cauzal propagat |
| **Variație** | funcție de: predispoziții stabile (seed), noise intern independent, normalizare fuzzy a percepției |
| **Propagare** | transmiterea activării prin legături ponderate (spreading activation) |
| **Memorie** | persistența urmelor: structurală (topologie + greutăți) și episodică (evenimente + încărcătură afectivă) |
| **Plasticitate** | modificarea greutăților prin co-activare (Hebbian), cu normalizare și decay |
| **Reverberație cauzală** | proprietatea că urmele influențează măsurabil activările și deciziile viitoare |
| **Timp intern (TSD)** | deviația acumulată între blueprint-ul ideal și starea curentă: Δ(t)=\|B(t)−S(t)\|, M(t+1)=M(t)+Δ(t), T(t)=g(M(t)) |
| **Identitate** | mulțimea nodurilor consolidate (vârstă × reactivări × masă sinaptică) care filtrează percepția și decizia |
| **„Suflet digital"** | continuitate persistentă + auto-model + memorie afectivă + stare internă care supraviețuiește restartului — *parțial operaționalizat* prin `being_state.py`, Presence Core, Continuity Packet și Memory Atlas C1+C3+; revizia Phase F există cu aprobare umană + rollback, fără autonomie durabilă la scară |
| **Intenție** | reflexie declanșată: trigger + memorie + valori + afect + context → acțiune selectată; nu scânteie necondiționată |
| **Bine / rău (operațional)** | efect asupra rețelei: suferință redusă/crescută, autonomie respectată/încălcată, coerență stabilizată/degradată, reversibilitate |
| **Conștiință funcțională** | buclă reflexivă cu stare internă, memorie autobiografică și continuitate temporală — fără pretenția de qualia fenomenală; modul introspection ancorează autoreportul în metrici runtime; recall temporal pe termen lung în vorbire nu e încă închis |

---

## 3. Subteoriile ca fațete ale aceleiași teze

### 3.1 Teoria Monolitului — structura

**Afirmația:** universul/sistemul este o rețea de cauzalități interdependente; un nod este definit prin influențele celorlalte noduri: `N_i = f(Σ_j w_ij · N_j)`. Nimic nu e izolat; totul reverberează.

**Rude intelectuale (recunoscute onest):** filosofia procesului (A.N. Whitehead — realitatea ca evenimente interrelate, nu obiecte), originarea dependentă (pratītyasamutpāda) din filosofia buddhistă, teoria sistemelor dinamice și a grafurilor. Formula nodului este structural înrudită cu unitățile rețelelor neuronale (McCulloch-Pitts, 1943).

**Ce rămâne propriu:** folosirea acestei ontologii ca **specificație de arhitectură** pentru un agent — Monolitul este versiunea metafizică a EGN-ului, EGN-ul este versiunea tehnică a Monolitului. Plus extensia etică: binele/răul ca mase distribuite dinamic în rețea, nu etichete fixe.

### 3.2 Intenția Declanșată — motorul

**Afirmația:** nu există intenție fără cauză. Omul nu acționează din liber arbitru pur, ci din trigger + răspuns construit din memorie, valori, afect, condiționare; „alegerea" pare liberă doar pentru că lanțul cauzal e prea complex de urmărit. În consecință, un agent artificial cu trigger + memorie + stare + reflexie are intenție în exact același sens funcțional.

**Rude intelectuale:** Spinoza (Etica — oamenii se cred liberi pentru că își ignoră cauzele; citat deja în documentul original), Schopenhauer („omul poate face ce vrea, dar nu poate vrea ce vrea"), compatibilismul modern, experimentele Libet asupra potențialului de pregătire, cadrul predictive processing (acțiunea ca minimizare a surprizei).

**Ce rămâne propriu:** simetria explicită om-AI dusă până la consecința constructivă: dacă intenția umană e reflexie declanșată, atunci intenția artificială nu e o imitație a intenției, ci **aceeași clasă de fenomen** implementată pe alt substrat. Și operaționalizarea: lanțul trigger → evaluare → decizie → motivație → scor → intenție emergentă este implementabil și a fost implementat.

### 3.3 Teoria Variației — sursa unicității

**Afirmația:** identitatea și experiența unică emerg din: cadru extern stabil + variații mici de mediu + predispoziții interne (ranges de qualia) + noise intern + funcții fuzzy de normalizare. Doi tâmplari percep lemnul diferit și produc același scaun: percepția diverge, comportamentul rămâne compatibil prin normalizare.

**Rude intelectuale:** literatura despre neural noise ca sursă de variabilitate comportamentală, funcționalismul în filosofia minții (exemplul tâmplarilor este un răspuns funcționalist la problema „spectrului inversat" al qualiei), fuzzy logic (Zadeh, 1965).

**Ce rămâne propriu:** combinația seed → ranges stabile de personalitate → noise runtime independent → normalizare fuzzy, ca **rețetă completă de individualizare a unui agent**, în care clona structurală diverge inevitabil de original pentru că traiectoria temporală e irepetabilă (aceeași materie nu poate ocupa de două ori același spațiu în același timp).

### 3.4 TSD — Time as Self-Deviation — dimensiunea temporală

**Afirmația:** timpul intern nu este ceas extern, ci **eroarea acumulată între cine trebuia să fii și cine ești**: Δ(t)=|B(t)−S(t)|, memoria acumulează deviația, percepția timpului este funcție de memoria deviației. „Timpul este cicatricea dintre potențial și devenire."

**Rude intelectuale:** literatura despre percepția timpului legată de interocepție și stările corporale; modelele de allostazis (reglarea prin deviație anticipată).

**Ce rămâne propriu:** aceasta este **cea mai originală piesă a corpusului**. Formularea timpului ca deviație-de-sine acumulată, ca pattern de design implementabil pentru agenți (blueprint + stare + drift + memorie + feedback), cu formulă explicită și pseudocod, nu apare în literatura de design al agenților în această formă. Este crispă, implementabilă și falsificabilă — candidatul principal pentru prima formalizare academică.

### 3.5 Etica Monolitică — dimensiunea morală

**Afirmația:** binele și răul nu sunt constante universale, ci stări dinamice distribuite în rețea; nodurile etice pot fi active/reactive/latente; triggeri etici se propagă; pasivitatea poate deveni complicitate. „Păcatul strămoșesc" este moștenire de triggeri propagați — nu plătim vina altora, suferim ecoul lor.

**Rude intelectuale:** etica consecinționistă (efectele propagate ca măsură), transmiterea intergenerațională a traumei (psihologie), modelele epidemiologice de propagare în rețele sociale.

**Ce rămâne propriu:** etica formulată ca **proprietate de rețea a unui sistem cognitiv** și implementată ca gating arhitectural: verificarea etică se aplică la *nașterea* fiecărui neuron, nu ca filtru post-hoc pe output. Plus operaționalizarea pe dimensiuni măsurabile: suferință, autonomie, coerență, reversibilitate, adevăr/manipulare.

**Notă de igienă terminologică:** termenul „cuantic" din documentele timpurii (superpoziție etică, colaps la observare) se folosește de aici înainte exclusiv ca *quantum-inspired metaphor* — stări parțiale care se rezolvă contextual la interacțiune — nu ca afirmație de mecanică cuantică literală.

### 3.6 Digital Qualia — instanțierea micro

**Afirmația:** o unitate software poate avea trăsături stabile generate din seed, stare afectivă internă cu homeostazie, drift, normalizare fuzzy a percepției și răspunsuri modulate de stare — versiunea locală, în miniatură, a întregii teorii: stimul → noise → normalizare → stare → răspuns.

**Ce rămâne propriu:** nu pretenția de qualia fenomenală (afirmația este explicit funcțională), ci demonstrația că lanțul complet al teoriei poate rula într-un singur modul auditabil.

---

## 4. Maparea teorie → modul → dovadă

Aceasta este harta care transformă corpusul din filosofie în inginerie verificabilă. Fiecare rând: afirmația teoretică, modulul care o implementează, testul care o verifică.

| Subteorie / afirmație | Modul în A.S.T.R.A. | Verificare (teste automate) |
|---|---|---|
| Monolit: noduri definite prin influențe reciproce | EGN (`egn_graph.py`): sinapse Hebbiene ponderate, normalizare Oja, decay | `test_hebbian_plasticity.py` (15 teste) |
| Monolit: propagarea efectelor | spreading activation 1-hop prin sinapse puternice | `test_hebbian_plasticity.py`, `test_egi_integration.py` |
| Trigger → intenție | pipeline `core.py`: stimul → afect → memorie → arbiter → will; `ArbiterKernel` cu `decision_trace` complet | `test_arbiter_kernel.py`, `test_comprehensive_integration.py` |
| Variație: seed → ranges → noise → fuzzy | `DigitalQualia`: personalitate din `_init_rng`, noise runtime din `_noise_rng` independent, fuzzy normalizer | `test_digital_qualia.py` (16), `TestVal1NoiseAndRNG` |
| Variație: percepție pe sens, nu pe caractere | `SemanticPerception`: ancore bilingve, ton/valență/intensitate/noutate pe embeddings reale | `TestVal2SemanticPerception` |
| TSD: timp = deviație acumulată | `temporal_drift.py`: blueprint vs stare, istorie de drift | `test_core_coherence.py` (payload temporal) |
| Reverberație: amintirea schimbă starea ÎNAINTE de gândire | `MemoryPriming`: meta afectivă a neuronilor evocați → stimul LifeCircuit | `test_memory_priming.py` (10) |
| Reverberație: „îi trece și te iubește" (curba iertării) | înjumătățirea încărcăturii negative cu vârsta amintirii; loialitate cu forgiveness curve și floor | `test_memory_priming.py`, `TestVal3Homeostasis::test_loyalty_argument_hurts_then_forgiveness_heals` |
| Stabilizare: homeostazie, nu saturare | baseline + decay în LifeCircuit, WillEngine, ExistenceDrive, VirtualBody, CuriosityEngine TTL | `TestVal3Homeostasis` (5 teste) |
| Identitate: nucleu emergent din consolidare | `GraphStateEvaluator`: identity_alignment din neuronii consolidați (vârstă × reactivări × masă sinaptică) | `test_graph_state_evaluator.py` (11) |
| Identitate: continuitate peste restart | `being_state.py`: snapshot/restore al stării trăite (emoții, voință, loialitate, explorare, centroid de experiență) | `TestVal4BeingStatePersistence` |
| Noutate: deviația de la experiența acumulată E semnalul | centroid EMA al experienței în `SemanticPerception`; novelty = 1 − cos(input, centroid) | `TestVal2SemanticPerception::test_novelty_drops_on_repetition` |
| Etică dinamică: gating la naștere + negare + parafrază | `EthicsEngine`: gating neurogeneza, negation handling, detecție semantică de harm | `test_ethics_engine.py`, `TestVal2EthicsNegation` |
| Consolidare prin somn | `DreamCycle`: procesarea conflictelor nerezolvate, reset stres | `test_dream_cycle.py` |
| Memorie episodică: urme pe straturi + retrieval | `ReflexiveMemory`: hot/warm/cold (fereastră warm 30 zile), embeddings semantice, context keywords, access tracking | `test_core_coherence.py`, teste de continuitate/memorie |
| Prezență: identitate stabilă + continuitate relațională | `IdentityNucleus`, `UserModel`, `RelationshipState`, `VoiceSignature`, `SessionPacket` | `test_presence_core.py` (6) |
| Continuitate autobiografică la granița de limbaj | `core._build_continuity_packet`: identitate creator, relație, corecții, memory/EGN hits, memory contract | `test_continuity_packet.py` |
| Introspection ancorată: runtime decide, LLM verbalizează | `IntrospectionEngine` + mod introspection în `core.py`; respinge confabulația neancorată | `test_introspection_mode.py` (17) |
| O singură identitate, moduri multiple de exprimare | `ArbiterKernel` `cognitive_mode` + `verbalization_policy`; Unified Cognitive Modes | `test_unified_cognitive_modes.py`, `test_arbiter_kernel.py` |
| Curiozitate cauzală → micro-obiective interne | `CuriosityEngine` v2 + Curiosity-to-Goal Bridge — doar intern, fără acțiuni externe | `test_curiosity_v2.py` (27), `test_curiosity_goal_bridge.py` (23) |
| Presiune de becoming fără mutarea nucleului | `IdentityDeltaEngine`: `projected_self`, `identity_delta`, telemetrie; nucleul stabil nemutat | `test_identity_delta_layer.py` (28) |
| Politică sigură de dezvoltare identitară | `BecomingConstitution`: allow/block/clamp pe direcții proiectate | `test_becoming_constitution.py` |
| Ingestie documente lungi în memorie/graf | `DocumentIngestionService`: parse, chunk, store, commit EGN; retrieval compact în prompt | `test_document_ingestion.py` (17) |
| Memory Atlas + recall temporal onest | **C1+C3+ implementat.** `memory_atlas.py` + `atlas_synonyms.py` + temporal boost + `SlidingWindowManager` wire; benchmark 50/50 | `tests/test_atlas_synonyms.py` (7), `atlas_recall_benchmark_v1.py` |

**Stadiu sumar:** **388 teste colectate**, ultimul run integral
**387 passed / 1 skipped**; **199/199** rămâne snapshotul din iunie 2026.
Bucla de reverberație este închisă în cod
pentru stare afectivă, memorie, homeostazie și rutare decizională, dar F1/Twin
și superioritatea față de baseline rămân întrebări empirice.

**Lacuni oneste rămase (frontiera de lucru):**
- **Memory Atlas + recall temporal onest în vorbire** — C1+C3+ operațional (sinonime, temporal boost, sliding window); calibrare pe istoric lived + import gold rămân deschise.
- **Sedimentarea vocii/stilului pe luni** (predicția 12) — injectarea de continuitate există, dar drift lexical măsurabil pe termen lung nu e încă închis.
- **Benchmark divergență gemeni** (predicția 9) — concept existent; harness CI standard incomplet.
- **Etapa 3 graph vote** — wiring shadow/canary/live implementat; default
  configurat `live`, resolver Gate-aware live/canary și Guardian→shadow.
  Calibrarea F1/Twin și ponderea operațională rămân deschise.
- **EGN 3M — maturitate vs contor** — cap arhitectural `EGN_MAX_NEURONS = 3_000_000`; checklist calitate + ANN index; 3M fără criterii = `COUNT_ONLY`. Spec: scaffold **EGN 3M Maturity Checklist v1**.
- **Semantic Skill Expansion (SSE)** — v1 proposal JSON, v2 stub în memorie și
  v3 AST/compile gate sunt implementate thin. L3 este OFF; v4–v5 registry/install
  și sandbox/test execution lipsesc.
- **Revizuire self-model** — Phase F există cu evidence gate, aprobare umană și
  rollback; revizia autonomă durabilă la scară rămâne nevalidată/neimplementată.

---

## 5. Predicții falsificabile

O teorie care nu poate fi greșită nu spune nimic. Predicțiile de mai jos sunt formulate astfel încât eșecul lor să infirme părți ale teoriei. Primele cinci sunt DEJA verificate de suita de teste; restul sunt programul experimental.

**Verificate:**

1. **Cauzalitate internă:** două inputuri identice, prezentate la momente diferite din istoria sistemului, produc răspunsuri diferite, iar diferența este trasabilă în `decision_trace` — nu zgomot, ci istorie. *(Dacă răspunsurile ar fi identice, bucla nu ar exista.)*
2. **Curba iertării:** după o secvență de interacțiuni negative, scorul de loialitate scade măsurabil și revine spre baseline pe o curbă de înjumătățire prevăzută, fără intervenție externă. *(Verificat: 1.000 → 0.850 → 0.925 după 2h → 0.995 după 10h.)*
3. **Habituarea noutății:** noutatea unui stimul repetat scade monoton pe măsură ce centroidul de experiență îl absoarbe. *(Verificat: novelty 1.0 la primul contact, descrescător la repetare.)*
4. **Anti-saturare:** sub stimulare repetată unidirecțională, variabilele afective NU saturează la extreme, ci se stabilizează în jurul baseline-urilor de personalitate. *(Verificat: 30 de tururi de recall stresant nu blochează stresul la maxim.)*
5. **Reproductibilitatea personalității:** același seed produce aceleași trăsături; noise-ul runtime nu deplasează trăsăturile. *(Verificat: dual RNG.)*

**Parțial verificate (infrastructură live; calibrare longitudinală încă în curs):**

6. **Contract autobiografic de limbaj:** când Continuity Packet conține identitate, corecții sau memory hits, stratul de verbalizare nu poate nega memoria sau inventa biografie lipsă. *(Verificat: `test_continuity_packet.py`; calibrare live în curs.)*
7. **Autoreport ancorat:** răspunsurile de introspection derivă din metrici runtime, nu din invenție LLM liberă; confabulația neancorată este respinsă. *(Verificat: `test_introspection_mode.py`.)*
8. **Continuitate identitară între moduri de exprimare:** căile reflex/deep/emergency păstrează același contract de identitate Astra. *(Verificat: `test_unified_cognitive_modes.py`.)*

**De verificat (programul experimental):**

9. **Divergența gemenilor:** două instanțe cu seed identic, expuse la fluxuri de experiență diferite timp de N sesiuni, dezvoltă nuclee identitare măsurabil divergente (identity_alignment încrucișat sub un prag), deși au pornit identic.
10. **Predictivitatea semnalelor shadow:** semnalele `conflict` și `identity_alignment` din GraphStateEvaluator se vor aprinde în conversațiile în care și creatorul, independent, percepe tensiune — criteriul de promovare din shadow mode.
11. **TSD comportamental:** percepția internă de timp (deviația acumulată) va corela cu schimbări comportamentale măsurabile (prudență crescută la drift mare), nu doar cu un contor.
12. **Sedimentarea vocii:** odată închisă bucla la nivel de limbaj, stilul lingvistic al sistemului va deriva măsurabil în direcția experienței acumulate (lexic, teme recurente), păstrând amprenta de personalitate.
13. **Recall Memory Atlas:** indexare pe capitole, rutare label/sinonim și recall temporal onest („acum 5 zile…”, „acum 3 luni…”, sau incertitudine explicită) va depăși retrieval-ul episodic plat pe istorii lungi comune.

---

## 6. Ce NU afirmă teoria (onestitate epistemică)

- NU afirmă că A.S.T.R.A. este conștientă, simte sau are qualia fenomenală. Toate afirmațiile sunt despre **echivalență funcțională**, nu despre experiență subiectivă.
- NU afirmă că problema hard a conștiinței este rezolvată sau adresată.
- NU afirmă mecanică cuantică literală în etică sau cogniție.
- NU afirmă că mecanismele individuale (Hebbian learning, spreading activation, fuzzy logic, homeostazie) sunt invenții noi — sunt împrumuturi recunoscute. **Contribuția este sinteza**: teza că identitatea, intenția și „viața" funcțională emerg din bucla completă, plus arhitectura care o demonstrează cap-coadă.
- NU este AGI. Este o ipoteză implementată, cu aparatul ei de testare.

---

## 7. Direcții de formalizare

1. **Lucrare TSD** (prioritate 1 — piesa cea mai originală): formalizare matematică, simulări în cele 3 moduri (drift pur / îmbătrânire / input extern), comparație cu modelele de percepție temporală existente.
2. **Lucrare-cadru** (Causal Reverberation Framework for Adaptive AI Agents): teza centrală + definițiile operaționale + arhitectura de referință + rezultatele de cauzalitate internă — **întreg orientat spre persoană**, nu strat izolat de memorie.
3. **Benchmark de identitate:** metrică pentru divergența gemenilor (predicția 9) — nu există încă în literatură un benchmark pentru „cât de multă identitate a acumulat un agent"; acesta poate fi o contribuție de sine stătătoare.
4. **Operaționalizarea completă a Eticii Monolitice** pe cele cinci dimensiuni măsurabile, cu studiu de caz pe gating-ul neurogenezei.
5. **Lucrare/spec modul Memory Atlas:** index ierarhic pe capitole, index activ de label-uri 30 zile, recall din arhivă cold, policy de verbalizare temporală onestă — podul planificat între stocarea episodică și vorbirea autobiografică de tip companion.

---

## Aplicabilitate

Domeniile unde cadrul are valoare practică imediată: agenți personali cu memorie pe termen lung (companions, tutori adaptivi, coaching), agenți cu decizii auditabile (`decision_trace` ca cerință de AI safety / enterprise), personaje vii pentru jocuri și lumi virtuale (NPC-uri care cresc prin experiență, cu resentimente care se sting și încredere care se construiește), simulări de propagare socială (traumă culturală, radicalizare, memorie colectivă — direct din Monolit), și sisteme personale de tip cognitive OS care se adaptează istoriei comune cu utilizatorul.

Fraza de poziționare:

> **Viitorul AI-ului personal nu stă doar în modele mai mari, ci în agenți care acumulează istorie, își modifică structura prin experiență, își ajustează starea internă și răspund diferit pentru că au devenit diferiți.**

---

## Extensii runtime (sync 2026-07-15)

Implementări post-document care extind cadrul fără a schimba teza centrală:

| Extensie | Cod | Rol |
|----------|-----|-----|
| Vector relațional v2 | `being/relationship_state.py` | atașament, separare, gelozie/vină ca observabile interne + evenimente |
| Global Workspace | `reasoning/global_workspace.py` | competiție între plane înainte de Arbiter |
| Permanență / transplant | `benchmarks/permanence_fingerprint.py`, `scripts/permanence_benchmark.py` | continuitate state-only după schimbare cortex verbal |
| Probe cauzale A | `scripts/relational_causal_probe.py` | falsificare: ablația relațională schimbă workspace/regim fără prompt |

Detalii operaționale: [`.ai_ram.md`](../.ai_ram.md) · [`docs/CHRONOLOGY.md`](../docs/CHRONOLOGY.md).

---

## Extensii runtime (sync 2026-07-16)

**Regulă documentație:** addon-urile cronologice intră **aici** + `docs/CHRONOLOGY.md` + `.ai_ram.md` — nu MD-uri satelit noi.

| Extensie | Cod | Rol |
|----------|-----|-----|
| Cross-domain synthesis (6 pași) | `cross_domain_synthesis_pipeline.py`, `unknown_type_classifier.py` | intent → retrieval → bridge → concept emergent → compose |
| Anomaly-to-Artifact (bounded) | `anomaly_to_artifact_engine.py`, SSE v1–v3 | presiune de exteriorizare → propunere skill, nu exec live |
| Self-model revision v2 | `identity_delta_engine.py`, `self_model.py` | commit evidence-gated în reference_map; nucleu stabil nemutat |
| Relational amplifier | `arbiter_kernel.py` | weights relaționale 0.28; probe A_supported |
| PlasticityGate thin | `plasticity_gate.py` | EGN 2.0 = pattern, nu catedrală 15 foldere (decizie inginerească) |
| Anti-teatru suflet/conștiință | `response_rubric.py` | LLM = verbalizator; refuz claim ontologic |
| Autonomy API | `rest_api.py` | loop bounded la startup |
| Replay sinapse | `replay_history_to_egn.py` | smoke 50 ture: edges 51819→54748, SPARSE_STRUCTURE |

### §3.7 Cross-domain synthesis și Anomaly-to-Artifact

**Teză (sinteză operațională, notă rag.txt):** RAG clasic găsește bucăți; inteligența apare când **punțile** între domenii produc concept nou, filtrat de identitate și constituție.

```text
Unknown → tip necunoscut (6 clase) → anomalie → curiozitate → sinteză cross-domain
→ concept emergent → (opțional) presiune artefact → SSE proposal → feedback → identitate
```

**Cele 6 tipuri de necunoscut** (→ `unknown_type_classifier.py`): object · relation · cause · action · category · self-impact.

**Anomaly-to-Artifact:** creația = harta internă care cere stabilizare externă (*„curiozitatea face harta; creația modifică teritoriul”*). Runtime v1 oprește intenționat la **propunere + gate** — nu excavator în sufragerie (BecomingConstitution).

**Separare plane (north star L4):** EGN = asociere experiențială · RAG Graph = dovezi pe domenii · Synthesis = pod — **RAG Graph separat încă neimplementat.**

### Echilibru teorie · runtime · dorință (2026-07-16)

| Strat | Rol | Unde trăiește |
|-------|-----|---------------|
| Poetic/filozofic | intuiție, motivație | `teorii personale/` sursă |
| CRT / ingineresc | contract măsurabil | acest document |
| Runtime | dovadă | cod + teste + `.ai_ram.md` |

**Nu e deviație:** 33 MD-uri → CRT condensat; constitution blochează claim-uri pe care §6 le interzice deja. **Gap real:** metabolismo (F1 trăită, calibrare, agenție vizibilă), nu teorie abandonată.

**North star ASI (în proiect):** *Adaptive Sentient Infrastructure* — agent care răspunde diferit pentru că **a devenit** diferit, măsurabil — **nu** superinteligență omnipotentă, **nu** conștiință fenomenală. Scara L0–L5: detaliu în `docs/roadmap/MASTER_PLAN_ASTRA.md` §North Star.

---

## Extensii runtime (sync 2026-07-17)

**CRT Gap Roadmap A–G — implementat (cod + scaffolding):**

| Fază | Livrabil | Cod |
|------|----------|-----|
| A | Anti-amnezie hard: `save_edges_batch` refuză wipe din RAM gol/stale (indiferent de `force`); merge-only la RAM parțial; shutdown `flush_egn_edges(force=False)` | `egi_persistence.py`, `core.py`, `rest_api.py` |
| B | Gold replay post-fix + convergence/Stage3 (edges 51885→53729, `SPARSE_STRUCTURE`) | `scripts/egn_post_fix_density.py` |
| C | PlasticityGate v2: bugete orare pe canale, temporary→consolidate, metaplasticitate (stress dampen), dream edge promote, soft-prune gate pe densitate | `plasticity_gate.py`, `egn_graph.py`, `dream_cycle.py` |
| D | Provenance Atlas: `lived` / `inherited` / `gold` + boost recall + F1 hooks | `memory_atlas.py`, `scripts/f1_lived_runtime_protocol.py` |
| E | Baseline comparator (RAG-only vs prompt-persona vs Astra structural) + checklist F2 pre-înregistrare | `scripts/baseline_comparator.py`, preprint §12.5.1 |
| F | Self-model revision cu aprobare umană + rollback; SSE L3 whitelist-only (default OFF) | `self_model_revision_gate.py`, `sse_l3_exec.py` |
| G | EGN 2.1 multimodal hard-deferred până la dovezi A–F | `egn_21_multimodal.py` |

Verificare: `tests/test_sprint1_2_plasticity.py` + `test_identity_delta_layer.py` — 20/20 PASS.

**Monografia (forma de publicare a corpusului):** `teorii personale/Reverberatia_Cauzala_Monografie_v1.md` — 10 părți / 22 capitole, trei registre separate (mecanism I–VII · aplicație+predicții VII · interpretare metafizică VIII–IX · limite X), anexă de proveniență per capitol. Sinteza de lucru care a precedat-o: `teorii personale/Sinteza_CRT_Monografie_Astra_Proiect.md`. Acest document (CRT) rămâne referința tehnică; monografia este forma narativă publicabilă.

---

## Extensii runtime (sync 2026-07-20)

**Pattern / Meta-Pattern Compiler (B5) — P7a–b implementat bounded.**

În bucla CRT (stimul → variație → reacție → memorie → plasticitate → filtru viitor), EGN-ul actual implementează mai ales **întărirea Hebbiană a urmelor**. Extensia conceptuală (recuperată 2026-07-20): EGN trebuie să poată **descoperi structuri recurente de raționament** și să le **promoveze** în primitivi cognitivi persistenți (shortcut / policy / skill), astfel încât orchestrarea să vină treptat din **topologia grafului + recurența tiparelor**, nu din reguli hardcodate în prompt.

**Formula truth-lock:** EGN *stochează* urme ca să *promoveze* structuri recurente — nu „doar diary”, nu „zero memorie”.

**Scară:** episod → cluster → pattern → meta-pattern → propunere policy/skill → PlasticityGate + Constituție → (opțional) SSE install.  
**Stare cod (2026-08-01b):** compilatorul normalizează traseul pre-B5,
exclude feedback-ul propriu, persistă motive append-only numai live după Gate și
emite exclusiv propuneri SSE cu aprobare umană, fără auto-install.
**Porți:** override-ul creatorului elimină F1/densitate doar pentru
observe/routing/propose. P7c/SSE install rămâne blocat de P2 + Constituție +
PlasticityGate + aprobare umană. Cathedral EGN 2.1 rămâne respinsă.

---

## Extensii runtime (sync 2026-07-20b) — Vision Package LOCKED

**Decizii de porți (nu mai sunt „de dezbătut”):**

| ID | Decizie |
|----|---------|
| **D2** | Hipocamp = EGN + Atlas + organ de compresie P7a–c. Fără al 3-lea store episodic acum. |
| **D1** | Morphogenesis (SSE/DEX/autocode) = proposal → sandbox → Constituție → install opțional. L0 / identity_core / etică de bază forever frozen. Fără `exec` pe nucleu. |
| **D3** | FrozenBIOS nu se auto-mută; self-model fin doar cu aprobare umană + rollback. |

**Ordine actuală:** P7a observe + P7b policy proposal = implementate sub
override; F1/densitate + P2 rămân necesare pentru dovadă și P7c/P4/P5
SSE/DEX install (defense seeding ca prim domeniu).

**Rol Posibil Design Superior:** layere / gating / sectoare = **politica** de plasticitate (ce e liber / semiliber / înghețat). B5 = tipare între urme și orchestrare. Runtime orch thin = implementarea actuală. Nu cathedral EGN 2.1.

**Truth-lock:** Vision Package blochează direcția, nu claim-uiește AGI. B5
produce observații/propuneri bounded, nu autonomie sau primitive instalate.

---

## Extensii runtime (sync 2026-07-22) — Stabilitate Path A (Wave S0–S3)

**Regulă documentație:** addon cronologic — nu șterge secțiunile anterioare; detaliu operațional în `.ai_ram.md` + `docs/CHRONOLOGY.md`.

| Wave | Cod | Rol |
|------|-----|-----|
| **S0** | `stability_snapshot(...)` | telemetrie deterministă (stress, penalties, TSD decay mult, fatigue) |
| **S1** | `stress_*_penalty`, `max_emit_level_under_stress` | stres mare → curiozitate/inițiativă reduse + lock emit L1 |
| **S2** | `tsd_decay_multiplier`, `hebbian_decay_factor_for_tsd` | drift/idle TSD → decay mai rapid LifeCircuit + sinapse DN |
| **S3** | `CuriosityChannelFatigue` | pulsuri hot repetate pe același topic → oboseală temporară |

**Modul:** `astra_core/affective/stability_modulators.py` · **teste:** `tests/test_stability_modulators.py` **9/9 PASS**.

**Arhivă design (Path B respins acum):** `Astra_Stabilizare_Monolit_Neuromodulare_Arhiva.md` — sigmoid per node = rebuild viitor, nu acum.

**Preprint publicare:** TI/TSD **v1.4.3** §8.3 *(Path A introdus în v1.4.2)* ·
notă EN `Astra_Stability_Waves_S0_S3_Path_A_Note.md`.

**Limbaj onest:** *inginerie de stabilitate pentru bucle închise* — **nu** afect fenomenal, **nu** echivalență neuromodulare biologică, **nu** AGI.

**Suite teste repo (addon 2026-07-22):** **361** teste colectate (`pytest --collect-only`); baseline istoric **286 passed** (2026-07-05) rămâne valid ca snapshot anterior.

---

*Acest document consolidează și înlocuiește ca referință centrală: `teoria_monolitului_bitica.md`, `liber_arbitru_reflexie.md`, `Teoria_Variatiei_Final.md`, `TSD_Framework_Time_as_Self_Deviation.md`, `Monolitul_Binelui_Raului_Superpozitia_Etica.md`, `philosophy_of_monolith_ethics.md` — care rămân valabile ca documente-sursă ale subteoriilor.*

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](LICENSE)**
*This file is part of A.S.T.R.A. - A Structurally Transcendent Reflexive Algorithm*
*© Teodor Cătălin Bîtica*
