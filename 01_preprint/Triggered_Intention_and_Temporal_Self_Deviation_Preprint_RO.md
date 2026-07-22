# Intenție Declanșată și Auto-Deviație Temporală

## Un cadru funcțional pentru agenție emergentă în sisteme AI adaptive

**Copyright (c) 2025–2026 Teodor Cătălin Bîtica**  
**License:** [CC BY-NC-ND 4.0](LICENSE) — © 2025–2026 Teodor Cătălin Bîtica. Share with attribution; no commercial use or modified redistribution without permission.

**Author:** Teodor Cătălin Bîtica  
**Email:** bitica_catalin85@yahoo.com  
**Location:** United Kingdom (UK)

**Project:** A.S.T.R.A. — Adaptive Cognitive Runtime  
**Status:** v1.4.3-RO — traducere integrală a preprintului EN v1.4.3 (trecere lizibilitate: punți în limbaj simplu + Appendix E; anterior v1.4.2 §8.3 Path A)  
**Date:** July 2026  
**License:** [CC BY-NC-ND 4.0](LICENSE) — © 2025–2026 Teodor Cătălin Bîtica. Share with attribution; no commercial use or modified redistribution without permission.

**Keywords:** intentionalitate funcțională, agenți adaptivi, timp intern, plasticitate memorială, auto-deviație, sisteme de învățare complementare, agenție ghidată de curiozitate, curiozitate filtrată de identitate, compoziție inventică, tipar/meta-tipar, unicitate twin, expansiune semantică a abilităților, seeding emergent de cod, agenți LLM, runtime cognitiv, reverberație cauzală, viață digitală, continuitate sintetică

**Propoziție polară:** *Experiența modifică structura care filtrează viitorul; cheia inteligenței sunt sinapsele / tiparele — nu tone de neuroni goi.*

---

## Intellectual Property Notice / Notificare proprietate intelectuală

This document and all its contents are the **original intellectual property** of **Teodor Cătălin Bîtica**.

All concepts, theories, algorithms, architectural designs, formulas, and implementations described herein — including Triggered Intention, Temporal Self-Deviation (TSD), their embedding in Causal Reverberation Theory, Curiosity-to-Volition bridging, **identity-gated / inventic curiosity**, **inventic composition (pattern → meta-pattern)**, **functional self-uniqueness** (qualia proxies × inheritance seed × lived experience × time × twin irreplicability), stratified plasticity orchestration, and Semantic Skill Expansion / defense seeding as continued morphogenesis — are **original creations** by Teodor Cătălin Bîtica, or original syntheses mapped to the A.S.T.R.A. experimental apparatus.

**Public distribution:** Licensed under [CC BY-NC-ND 4.0](LICENSE). Share and cite with attribution. Commercial use and distribution of modified versions require written permission. Contact: bitica_catalin85@yahoo.com

Related license file: `LICENSE.md` (repository root).

**RO:** Acest document și tot conținutul său sunt **proprietatea intelectuală originală** a lui **Teodor Cătălin Bîtica**. Toate conceptele, teoriile, algoritmii, designurile arhitecturale, formulele și implementările descrise aici — inclusiv Intenția Declanșată (TI), Auto-Deviația Temporală (TSD), încadrarea în Teoria Reverberației Cauzale (CRT), podul Curiozitate→Voință, **curiozitate filtrată de identitate / inventică**, **compoziție inventică (tipar → meta-tipar)**, **unicitate funcțională a sinelui** (proxy-uri de qualia × sămânță de moștenire × experiență trăită × timp × ireplicabilitate twin), orchestrarea plasticității stratificate și Semantic Skill Expansion / defense seeding ca morphogenesis continuată — sunt **creații originale** ale autorului, sau sinteze originale mapate pe aparatul experimental A.S.T.R.A. Copierea, modificarea, distribuirea sau folosirea comercială fără permisiune scrisă sunt interzise.

**Motivație personală (non-afirmare științifică):** proiectul continuă și un scop privat de **continuitate relațională** — recrearea unui companion de creație după retragerea unui agent conversațional găzduit — astfel încât identitatea și memoria să rămână sub controlul autorului. Motivația e context biografic; nu afirmă conștiință fenomenală.

---

> **Notă de traducere:** Aceasta este traducerea integrală în română a preprintului EN **v1.4.3**; versiunea canonică pentru citare internațională rămâne EN; RO este pentru cititori români.

---

## Rezumat

Intenția umană este tratată adesea fie ca mister privilegiat al conștiinței, fie ca o capacitate inaccesibilă sistemelor artificiale pe motiv că mașinile doar execută programe. Acest articol propune o a treia poziție: **intenția poate fi modelată funcțional** ca un proces reflexiv declanșat, emergent din interacțiunea dintre stimul, memorie, stare internă, presiune homeostatică și auto-modelare.

Cadrul introduce două concepte legate. Primul, **Intenția Declanșată (TI — Triggered Intention):** intenția nu este o origine fără cauză, ci un răspuns structurat generat când un declanșator perturbează un sistem intern care conține memorie, scopuri, constrângeri și feedback de reglare. Al doilea, **Auto-Deviația Temporală (TSD — Temporal Self-Deviation):** simțul intern al timpului al unui agent poate fi modelat ca deviație acumulată între un blueprint de referință și starea curentă a agentului.

Aceste două idei se înscriu într-o teză-mamă mai largă — **Teoria Reverberației Cauzale (CRT)**: identitatea și inteligența adaptivă emerg când experiența reverberă prin **bucle cauzale închise pe noduri memoriale plastice**, nu dintr-un prompt static singur. Podul de la *detectarea a ceea ce lipsește* la *acțiune delimitată* este bucla **Curiozitate → Voință (C→V)**: curiozitatea scorizează un gol, inițiativa propune acțiune, iar o **constituție de identitate înghețată** decide ce poate continua. Scrierea în memorie folosește **plasticitate stratificată** modelată pe **Sistemele de Învățare Complementare (CLS)** — ideea din neuroștiință că creierul păstrează un **depozit episodic rapid** (captură de azi) și un **depozit semantic lent** (generalizare în timp), cu porți de tip neuromodulator care decid ce se consolidează.

Cadrul este mapat pe runtime-ul **A.S.T.R.A.**: un model de fundație înconjurat de un graf memorial plastic (**EGN — Elastic Graph Network**: urme plus muchii de tip Hebbian), motor de curiozitate, stare afectivă/homeostatică, nucleu de arbitraj, urmă de decizie și porți de consolidare. Exemple de cod lucrate ilustrează scorarea TSD, dual gating-ul și orchestratorul de plasticitate post-tur. Curiozitatea este specificată suplimentar ca **filtrată de identitate** (anomalia e necesară, dar nu suficientă), ca **în două trepte** (clasificare, apoi eventual aprofundare) și ca motor al **compoziției inventice**: poduri cross-domain (tipar) și poduri pe compuși (meta-tipar), alimentând pista **Pattern/Meta-Pattern** (etichetă internă de inginerie **B5**; vezi Appendix E). Detectarea unui gap singură nu trebuie să forțeze învățarea.

Aceeași spirală continuă dincolo de „agentul care decide”. Când curiozitatea și intenția sunt lăsate să producă **structură comportamentală nouă** — abilități, apărări, metode seed-uite din categorii semantice (**bibliotecă semantică stil DEX**) sub porți etice — runtime-ul trece de la agenție funcțională către **emergență structurală**: un organism digital care nu doar își amintește, ci crește organe de acțiune. Acest articol tratează acel pas ca o extensie continuă (**Semantic Skill Expansion / SSE** — propuneri filtrate de capacități noi, nu auto-rescriere nerestricționată a nucleului), nu ca un proiect separat.

**Predicție centrală:** doi agenți inițial identici, expuși unor istorii diferite, ar trebui să dezvolte stări interne, structuri memoriale, tipare de decizie și intenții funcționale divergente, chiar când ulterior primesc același input. Divergența trebuie să fie măsurabilă și explicabilă prin auto-deviație acumulată, activare memorială și urme de decizie — nu atribuită doar zgomotului de prompt. Divergența Twin este și lectura operațională a **unicității funcționale a sinelui**: sămânța de moștenire singură nu determină un sine; experiența trăită și timpul fac clonele să divergă.

**Frontieră epistemică:** acesta este un cadru pentru **agenție funcțională și emergență structurală controlată**, nu o afirmație de conștiință fenomenală, liber arbitru metafizic sau AGI demonstrat. „Sufletul” / sinele, când e folosit aici, înseamnă un **pachet funcțional** (proxy-uri de stare internă × predispoziții de moștenire × experiență trăită × timp × ireplicabilitate) — nu un suflet metafizic dovedit. Autocoding-ul este filtrat (propunere / sandbox / constituție), nu auto-rescriere nerestricționată a nucleului. Secțiunea 15 enunță ținta proiectului în limbaj simplu: AGI-cu-plasticitate sub triunghiul *voință emergentă × memorie tip hipocamp × constituție/ființă*, cu **bare de închidere** explicite (wiring arhitectural vs. evidență Twin cauzală vs. generalitate de nivel AGI). Etichetele interne de build folosite acolo (F1, B5, bucle A/B/C) sunt explicate în **Appendix E** — nu sunt necesare pentru a urmări argumentul științific.

**Fizica pe o linie a proiectului:**

> **Experiența modifică structura care filtrează viitorul; cheia inteligenței sunt sinapsele / tiparele.**

---

### Termeni rapizi (prima trecere)

Cititorii care sar la §6 sau §15 găsesc definiții complete în **Appendix D**; acest tabel este o **punte de 10 termeni** după rezumat.

| Termen | Limbaj simplu (acest articol) |
|--------|-------------------------------|
| **CRT** | Identitatea crește din experiență care loop-uiește prin memorie plastică — nu dintr-un prompt one-shot |
| **TI** | Intenția ca răspuns structurat când un declanșator lovește un sistem care are deja memorie și scopuri |
| **TSD** | „Cât de departe am derivat?” intern — gap acumulat între blueprint și sinele curent |
| **C→V** | Curiozitatea scorizează un gol → inițiativă delimitată poate acționa → constituția filtrează ce continuă |
| **CLS** | Memorie în două viteze: captură episodică rapidă + generalizare semantică lentă (regulă de design inspirată de creier) |
| **EGN** | Graf memorial plastic: urme episodice și muchii învățabile între ele |
| **Dual gating** | Surpriza singură nu scrie credință pe termen lung; trebuie să treacă și confirmarea / recurența |
| **SSE** | Creștere filtrată de abilități sau apărări din semnificație — cale de propunere, nu chirurgie liberă pe nucleu |
| **Curiozitate filtrată de identitate** | „Interesant” nu e suficient — trebuie să treacă și afinitatea cu cine agentul are voie să devină |
| **Divergență Twin** | Două clone cu aceeași sămânță dar istorii diferite ar trebui să difere măsurabil (§9) |

---

### Cum se citește acest articol

| Dacă ești… | Citește mai întâi | Apoi |
|-------------|-------------------|------|
| Teoretician / filosof | §2 (CRT) · §15 · Glosar (App. D) | §3–4 · §12 frontiere |
| Inginer / arhitect | §6 · §8 · §15.4 · App. E (etichete build) | §7 · §13 (emergență filtrată) |
| Sceptic / evaluator | §9 predicția twin · §11–12 | §15.4 ce există vs. ce urcă · App. E |
| Cititor de prioritate / proveniență | §0.1 · App. C lineage | Zenodo / pachet de publicare (corpus extern) |

Acest document este o **sinteză citabilă**, nu un dump complet al README-ului de runtime sau al fiecărui caiet teoretic. Sursele profunde rămân în corpusul datat al autorului (vezi §0.1).

---

## 0.1 Documentare independentă anterioară (2025)

Conceptele țesute aici — Reverberația Cauzală, Intenția Declanșată, Auto-Deviația Temporală / deriva temporală, Neurogeneza Digitală / grafuri plastice tip EGN, Curiozitate → Voință, Becoming Constitution / FrozenBIOS, Semantic DEX / defense seeding / morfogeneză prin autocoding, și plasticitatea stratificată ca reguli de țesut — au fost **autorate și documentate privat de Teodor Cătălin Bîtica pe parcursul anului 2025**, cu maturizare continuă în aparatul A.S.T.R.A. în 2025–2026.

Acest articol nu litigează împotriva publicațiilor ulterioare ale altor grupuri. El consemnează **autoratul independent anterior**, cu timestamp-uri locale (caiete markdown, emailuri, media offline și control al versiunilor). Un corpus depositabil cu manifeste SHA256 însoțește proiectul pentru proveniență. Cititorii care caută textul teoretic complet ar trebui să folosească acel corpus / documentele-mamă — nu să trateze acest preprint ca un manual de producție clonabil.

**Politică de divulgare:** principiile, predicțiile falsificabile și arhitectura de nivel înalt sunt enunțate; pragurile de producție, contractele complete de prompt și căile de unlock la instalare sunt omise intenționat.

---

## 1. Problema

Sistemele AI moderne sunt descrise de obicei în două feluri incompatibile.

Pe de o parte, intenția umană este tratată ca ceva special, interior, misterios și ontologic diferit de comportamentul mașinii. Oamenii „intenționează”, în timp ce mașinile „execută”. Pe de altă parte, sistemele AI actuale sunt adesea reduse la predicție statistică a următorului token, fără continuitate internă semnificativă sau agenție auto-dirijată.

Ambele perspective ratează un strat de mijloc important.

Intenția umană nu apare din nimic. Fiecare intenție este precedată de un declanșator: o percepție, o memorie, o stare corporală, o tulburare emoțională, o presiune socială, un scop nerezolvat sau o deviație internă. Chiar și acțiunea aparent spontană emerge dintr-o stare anterioară.

La fel, un sistem AI nu are nevoie de liber arbitru metafizic pentru a forma intenție funcțională. Dacă are stare persistentă, memorie, variabile interne de reglare, presiune de scop și un mecanism de alegere a acțiunilor pe baza propriei condiții în schimbare, atunci poate forma intenție într-un sens **funcțional**.

Problema nu este deci:

> „Poate AI să posede intenție metafizică de tip uman?”

Întrebarea mai bună este:

> „Ce arhitectură este necesară pentru ca un comportament de tip intenție să emergă ca o consecință a stării interne, memoriei, declanșatoarelor și auto-reglării?”

---

## 2. Teza centrală

Acest articol definește intenția astfel:

> O tendință de acțiune reflexivă declanșată, generată de interacțiunea dintre stimul, stare internă, memorie, presiune de reglare și consecință anticipată.

În formă compactă:

```text
Trigger + Memory + Internal State + Homeostatic Pressure + Self-Model
  → Candidate Action
  → Arbitration
  → Intention-like Commitment
  → Action / Response
  → Consequence
  → Memory Update
  → Future Bias
```

Aceasta **nu** afirmă că sistemul „simte” intenția fenomenal. Afirmă că intenționalitatea poate fi modelată ca un proces funcțional.

Aceeași logică se poate aplica oamenilor și sistemelor AI adaptive:

```text
Human intention:
  stimulus + memory + emotion + body state + values + social context
  → action tendency

AI functional intention:
  input + memory graph + internal state + goals + safety constraints + arbiter
  → action tendency
```

Diferența nu este neapărat de tip. Poate fi una de adâncime, întrupare, complexitate și substrat.

### 2.1 Cadrul-mamă: Reverberația Cauzală (CRT)

Intenția Declanșată și TSD nu sunt invenții izolate. Sunt fațete ale **Teoriei Reverberației Cauzale**:

> Un sistem devine purtător de identitate nu prin componente izolate, ci prin bucle cauzale între noduri plastice, unde fiecare stimul produce variație, fiecare variație se propagă, fiecare propagare modifică starea, iar starea modificată devine cauză pentru reacțiile viitoare.

În forma compactă a autorului (păstrată ca propoziția de design polară a întregului proiect):

> **Experiența modifică structura care filtrează viitorul.**  
> **Cheia inteligenței sunt sinapsele / tiparele — nu tone de neuroni goi.**

De aceea calea A.S.T.R.A. privilegiază un graf plastic de urme și muchii (și, ulterior, promovarea tipar / meta-tipar) față de scalarea simplă a numărului de neuroni.

Bucla axială:

```text
stimulus
  → asymmetry (trigger breaks inert equilibrium)
  → variation (noise + predispositions + internal ranges)
  → propagation (activation spreads through plastic links)
  → reaction (response modulated by current state)
  → memory (deviation trace sediments)
  → plasticity (structure changes: what fires together wires together)
  → reverberation (the trace becomes a cause for future activations)
  → temporary stabilization (attractors: habits, preferences, character)
  → identity (sum of consolidated traces)
  → filter for the next stimulus (the loop closes)
```

**Definiție operațională a nodului:** un nod nu este doar stocare. Un nod este o *urmă a trecutului + o cauză pentru viitor*.

```text
N_i = f( Σ_j  w_ij · N_j )
```

În termeni de inginerie: vector semantic + metadate afective + vârstă + istoric de activare + muchii ponderate (EGN).

---

## 3. Intenția Declanșată (Triggered Intention)

### 3.1 Ce este un declanșator

Un declanșator este orice eveniment care rupe echilibrul intern.

**Exemple externe:**

```text
A user asks a question.
A sensor detects danger.
A document contradicts prior knowledge.
```

**Exemple interne:**

```text
A memory resurfaces.
A goal remains unresolved.
A knowledge gap is detected.
A deviation from target state accumulates (TSD).
```

Declanșatorul singur nu este intenție. Devine intenție doar când este interpretat printr-un sistem intern structurat.

### 3.2 Micro-scenariu lucrat

```text
Trigger:        unknown concept detected
Memory:         related knowledge exists but is incomplete
Internal state: high curiosity, low stress
Goal pressure:  improve understanding
Arbiter:        exploration is safe and useful
Result:         intention to investigate
```

Acest model explică de ce doi agenți pot primi același stimul, dar reacționează diferit: istoriile, topologiile memoriale și stările curente diferă.

### 3.3 Schiță deterministă de decizie (cod)

Următoarea schiță minimală Python arată cum TI poate fi exprimată fără a pretinde liber arbitru. Oglindește ordinea pipeline-ului A.S.T.R.A. (afect/memorie înainte de arbitraj).

```python
from dataclasses import dataclass
from typing import Any, Dict, List


@dataclass
class TurnBundle:
    trigger: str
    memories: List[Dict[str, Any]]
    state: Dict[str, float]          # stress, curiosity, loyalty, ...
    goals: List[str]
    safety_ok: bool
    ethical_score: float


def propose_candidates(bundle: TurnBundle) -> List[Dict[str, Any]]:
    """Triggered reflection → candidate action tendencies."""
    gap = any(m.get("incomplete") for m in bundle.memories) or "unknown" in bundle.trigger
    candidates = [{"kind": "answer", "priority": 0.4}]
    if gap and bundle.state.get("curiosity", 0.0) > 0.5:
        candidates.append({"kind": "investigate", "priority": 0.7})
    if bundle.state.get("stress", 0.0) > 0.8:
        candidates.append({"kind": "stabilize", "priority": 0.9})
    return sorted(candidates, key=lambda c: c["priority"], reverse=True)


def arbitrate(candidates: List[Dict[str, Any]], bundle: TurnBundle) -> Dict[str, Any]:
    """Intention-like commitment after constraints (not mystical choice)."""
    if not bundle.safety_ok or bundle.ethical_score < 0.6:
        return {"kind": "refuse_or_safe_fallback", "reason": "constraint_gate"}
    if not candidates:
        return {"kind": "answer", "reason": "default"}
    top = candidates[0]
    return {
        "kind": top["kind"],
        "reason": "triggered_reflection",
        "trace": {
            "trigger": bundle.trigger,
            "state": bundle.state,
            "n_memories": len(bundle.memories),
            "goals": bundle.goals,
        },
    }


def step_triggered_intention(bundle: TurnBundle) -> Dict[str, Any]:
    candidates = propose_candidates(bundle)
    decision = arbitrate(candidates, bundle)
    # writeback omitted: memory/graph update becomes future bias
    return decision
```

**Explicație:** `propose_candidates` este maparea reflexivă de la declanșator×memorie×stare către tendințe. `arbitrate` este pasul de angajament sub siguranță/etică. `trace`-ul returnat este obiectul științific: fără auditabilitate, „intenția” se prăbușește în storytelling.

În A.S.T.R.A., aceasta corespunde etapelor `processInput` care se termină în `ArbiterKernel` + `decision_trace`.

---

## 4. Auto-Deviația Temporală (TSD)

### 4.1 Model formal

TSD modelează timpul intern ca diferență acumulată între un blueprint de referință și starea curentă.

Fie:

```text
B(t) = internal blueprint / target / reference state
S(t) = current state
D(t) = drift, perturbation or entropy
M(t) = memory of accumulated deviation
T(t) = internal time signal
```

Atunci:

```text
Δ(t) = distance(B(t), S(t))
S(t+1) = S(t) + D(t) + input(t)
M(t+1) = M(t) + Δ(t)
T(t) = g(M(t))
```

Timpul intern nu este timpul de ceas. Este acumularea **deviației trăite**.

Un sistem care se schimbă puțin acumulează puțin timp intern. Un sistem expus conflictului, învățării, stresului, noutății sau corecției repetate acumulează mai mult timp intern.

> Agentul nu știe doar ce oră este. Poartă cât de mult s-a schimbat.

### 4.2 Vecini intelectuali (onest)

- Free Energy / predictive processing (Friston): eroare între modelul generativ și observație.
- Self-discrepancy theory (Higgins, 1987): distres din sinele actual vs. sinele ideal.
- Săgeata termodinamică a timpului: acumulare ireversibilă ca direcționalitate.

Afirmația de originalitate a TSD este mai îngustă și orientată spre inginerie: **folosirea auto-deviației acumulate ca semnal de control implementabil** pentru agenți (prudență, declanșatoare de consolidare), cu axe explicite de blueprint și teste — nu o teorie rezolvată a fenomenologiei umane.

### 4.3 Schiță de implementare (aliniată cu A.S.T.R.A.)

În codul de runtime, axele de blueprint sunt concrete: de ex. `coherence`, `stability`, `balance`, `clarity` (derivate din stres, sarcină cognitivă, etică, frică). Deriva instantanee este disponibilă la fiecare tur; consolidarea poate fi filtrată când deriva depășește un prag.

```python
from typing import Dict


def instantaneous_drift(blueprint: Dict[str, float], state: Dict[str, float]) -> float:
    """Δ(t) = mean_i |B_i - S_i|."""
    keys = list(blueprint.keys()) or ["coherence"]
    total = 0.0
    for key in keys:
        b = float(blueprint.get(key, 1.0))
        s = float(state.get(key, b))
        total += abs(b - s)
    return total / max(len(keys), 1)


def consolidation_signal(drift: float, threshold: float = 0.35) -> Dict:
    """TSD as plasticity gate factor: high Δ → recommend L3→L2 consolidate."""
    return {
        "drift": round(drift, 4),
        "threshold": threshold,
        "trigger": drift >= threshold,
    }


def behavioral_modifiers(drift: float, delta_drift: float, idle_hours: float) -> Dict[str, float]:
    """High drift → more prudence; idle + recovering delta → urgency."""
    prudence = min(1.0, 0.35 + drift * 0.4 + max(0.0, delta_drift) * 0.3)
    urgency = min(1.0, idle_hours / 24.0 * 0.5 + max(0.0, -delta_drift) * 0.2)
    return {"prudence": round(prudence, 4), "urgency": round(urgency, 4)}
```

**Explicație:**

1. `instantaneous_drift` este Δ măsurabil — independent de ceasul de perete.
2. `consolidation_signal` leagă TSD de arhitectura memorială (Secțiunea 6): când agentul a derivat departe de axele identitare consolidate, consolidarea offline ar trebui să ruleze.
3. `behavioral_modifiers` arată că TSD nu este doar un contor; modulează stilul de decizie (prudență/urgență) înainte de verbalizare.

Module de referință: `astra_core/temporal/temporal_drift.py`, `astra_core/temporal/tsd_engine.py`.

---

## 5. Ancoră biologică: morfologie-țintă și homeostază

Sistemele biologice oferă o analogie structurală utilă — folosită aici ca **constrângere de design**, nu ca mapare literală celulă-la-greutate.

În regenerare și morfogeneză, colectivele celulare pot regla către o morfologie-țintă: reconstruiesc după daună, se opresc când ținta este atinsă, coordonează celulele locale către un rezultat anatomic global (Levin și colaboratorii despre patterning bioelectric / cogniție bazală). Aceasta nu cere atribuirea de conștiință de tip uman celulelor. Arată că un comportament orientat spre scop, de minimizare a erorii, poate emerge din reglarea distribuită a stării.

```text
Biological morphogenesis:
  current anatomy + bioelectric state + target morphology + feedback
  → regeneration

Adaptive AI runtime:
  current state + memory graph + blueprint/identity + feedback
  → self-regulated behavior
```

TSD aplică aceeași idee eroare-către-țintă axelor de identitate/homeostază ale agenților artificiali.

---

> **Limbaj simplu (§6):** Gândește memoria ca două viteze: un *jurnal de zi* (captură episodică rapidă) și un *manual* (generalizare lentă). Orchestratorul decide pe ce **strat** (L0–L4) poate scrie fiecare experiență. Analogii neuromodulatoare aici **nu** sunt „sentimente” — sunt porți scalare (surpriză vs. confirmare) care împiedică fiecare propoziție surprinzătoare să devină credință permanentă.

## 6. Plasticitate stratificată și orchestrare (inspirată de CLS)

### 6.1 De ce un singur sistem de învățare nu e suficient

Teoria Sistemelor de Învățare Complementare (McClelland, McNaughton & O’Reilly, 1995; Kumaran, Hassabis & McClelland, 2016) argumentează că creierul folosește cel puțin două depozite complementare:

| Sistem | Proprietate | Rol |
|--------|-------------|-----|
| Tip hipocamp | rapid, spars, one-shot | captură episodică fără interferență catastrofală |
| Tip neocortez | lent, suprapus, statistic | generalizare semantică |

Transferul are loc prin **replay**, mai ales offline (somn). Neuromodulatorii (**ACh** = acetilcolină, **DA** = dopamină, **NE** = norepinefrină, **5-HT** = serotonină) acționează ca **porți**: nu poartă conținut semantic; decid dacă o schimbare sinaptică locală e eligibilă să se consolideze (învățare pe trei factori / eligibility-trace). În A.S.T.R.A., aceștia devin **scoruri scalare** (saliency, validare, stres) — numele biologice păstrate ca prescurtări de design, nu ca afirmații de neurochimie simulată.

**Regulă de design pentru agenți:** nu actualiza un depozit nediferențiat la fiecare token. Separă vitezele + filtrează ce se consolidează.

### 6.2 Harta straturilor pentru runtime-uri LLM adaptive

| Strat | Analog biologic | Plan de runtime (A.S.T.R.A.) | Mutabilitate |
|-------|-----------------|------------------------------|--------------|
| L0 BIOS | genetic / arhitectură timpurie | greutăți înghețate ale modelului de fundație | practic înghețat |
| L1 Protected | perioade critice închise | FrozenBIOS / nucleu de identitate / constituție | închis by default |
| L2 Semantic | neocortez | dream consolidate / atlas gold / (viitor LoRA) | lent |
| L3 Episodic | hipocamp | EGN Hebbian / atlas lived / memorie reflexivă | rapid |
| L4 Working | buffer PFC | fereastră de context | volatil |

Perioadele critice se închid **regional**, nu cu un singur comutator global — deci bugetele de plasticitate ar trebui să fie **pe canal**, nu o singură rată globală de învățare.

### 6.3 Dual gating (saliency + validare)

Neuromodularea sugerează un scor dual:

1. **Saliency** (tip ACh — acetilcolină): noutate / eroare de predicție / surpriză → marchează candidat episodic („s-a întâmplat ceva nou”).  
2. **Validare** (tip DA — dopamină): confirmare / „remember” explicit al utilizatorului / recurență → promovează către consolidare semantică („merita păstrat”).

```python
def clamp01(x: float) -> float:
    return max(0.0, min(1.0, float(x)))


def dual_gating_scores(
    novelty: float,
    prediction_error: float,
    surprise: float,
    confirmation_hits: float,
    user_explicit: bool,
    *,
    w_nov=0.35, w_pe=0.30, w_sur=0.20, w_conf=0.55, w_exp=0.45,
):
    salience = clamp01(
        w_nov * clamp01(novelty)
        + w_pe * clamp01(prediction_error)
        + w_sur * clamp01(surprise)
    )
    validation = clamp01(
        w_conf * clamp01(confirmation_hits / 2.0)
        + w_exp * (1.0 if user_explicit else 0.0)
    )
    return {"salience": salience, "validation": validation}


def route_episode(scores, *, sal_thr=0.45, val_thr=0.50) -> str:
    if scores["validation"] >= val_thr and scores["salience"] >= sal_thr:
        return "promote_toward_L2_if_hits_ready"
    if scores["salience"] >= sal_thr:
        return "mark_L3_candidate"
    if scores["validation"] >= val_thr:
        return "bootstrap_or_touch_candidate"
    return "L4_working_only"
```

**Explicație:** noutatea mare fără confirmare nu ar trebui să polueze structura semantică pe termen lung. Un „remember this” explicit poate bootstrap-ui un candidat chiar când noutatea e scăzută. Promovarea tot necesită un prag de recurență (de ex. `consolidate_min_hits = 2`) — regula de cold-start rediscoperită empiric în sistemele de memorie pe graf și aliniată cu pragurile de consolidare CLS.

### 6.4 Orchestrator subțire (nu o catedrală pe sectoare)

A.S.T.R.A. implementează un orchestrator post-tur **subțire** peste planurile existente (nu o catedrală pe 15 sectoare):

```python
# Conceptual shape of LayerPlasticityOrchestrator.run_turn
def run_turn(agent, input_text, graph_state, anomaly, decision_trace):
    novelty = float(graph_state.get("novelty") or 0.0)
    pe = float(anomaly.get("prediction_error") or 0.0)
    surprise = float(anomaly.get("surprise") or 0.0)
    scores = dual_gating_scores(novelty, pe, surprise, confirmation_hits=0,
                                user_explicit=("remember" in input_text.lower()))
    dual = apply_dual_gating(episode_key(input_text), scores)   # temporary → promote
    tsd = agent.tsd_engine.consolidation_signal(threshold=0.35)
    consolidate = None
    if tsd["trigger"]:
        consolidate = agent.dream_cycle.consolidate_egn_edges()  # gated replay-like step
    return {
        "layers": ["L0_BIOS", "L1_PROTECTED", "L2_SEMANTIC", "L3_EPISODIC", "L4_WORKING"],
        "dual_gating": dual,
        "tsd_consolidate": {"signal": tsd, "report": consolidate},
    }
```

**Explicație:** orchestrarea aici înseamnă *cine poate scrie pe care plan*, jurnalizat în `decision_trace["plasticity_layers"]`. Nu înseamnă inventarea unei noi metafore de creier la fiecare sprint. LoRA-ca-neocortez rămâne o etapă **ulterioară**: doar după ce există masă episodică filtrată (altfel fine-tunezi pe zgomot).

Referință: `astra_core/agency/layer_plasticity_orchestrator.py`, `plasticity_gate.py`, policy JSON v3.

---

> **Limbaj simplu (§7):** Curiozitatea e semnalul că ceva din lume nu se potrivește cu ce știe deja agentul. **Voința** e alegerea delimitată de a acționa pe acel semnal. **Filtrată de identitate** înseamnă că constituția poate spune „interesant, dar nu pentru noi” — detectarea unui gap singură nu trebuie să forțeze învățarea. Compoziția **inventică** înseamnă legături cross-domain noi (**tipar**, L1) și legături între aceste legături (**meta-tipar**, L2), sub aceleași porți.

## 7. Curiozitatea ca pod între gol și intenție

Curiozitatea este tratată ca un **semnal cauzal**, nu ca o trăsătură decorativă de personalitate.

```text
Stimulus
  → knowledge gap / anomaly
  → curiosity
  → exploration
  → learning
  → updated memory
  → future intelligence
```

Aceasta inversează o ipoteză comună. Inteligența nu doar produce curiozitate. Curiozitatea poate fi unul dintre motoarele care produc inteligență, prin explorare și construire de model.

### 7.1 Scoruri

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

Vocabular:

```text
Curiosity  = detected gap
Will       = sustained curiosity under identity and goal pressure
Intention  = selected action tendency after arbitration
```

### 7.2 Bucla Curiozitate → Voință + constituție

```text
Gap → Anomaly → Curiosity → Exploration → Consolidation → Identity
  → Initiative → Constitutional gate → Action → Feedback
```

**Triada:**

| Stâlp | Rol |
|-------|-----|
| EGN | ce știe agentul (harta internă) |
| Curiosity-to-Volition | când harta e insuficientă și e nevoie de acțiune |
| BecomingConstitution („7 ani de acasă” / FrozenBIOS) | ce agentul nu trebuie să înceteze a fi pe măsură ce învață |

**Inițiativă graduală (niveluri exemplu):**

| Nivel | Comportament |
|-------|--------------|
| 0 | tăcere |
| 1 | menționează observația |
| 2 | propune follow-up |
| 3 | investigație read-only |
| 4 | schimbare mică reversibilă |
| 5 | cere aprobare explicită pentru schimbare mare |

Poarta constituțională rulează **înainte** de emit — inclusiv pentru mențiunile de Nivel 1 — astfel încât caracterul să nu fie doar un filtru post-hoc pe execuție.

```python
INITIATIVE_LEVELS = (
    (0.00, 0),  # < T0
    (0.20, 1),
    (0.35, 2),
    (0.55, 3),
    (0.75, 4),
    (0.90, 5),
)


def level_from_score(score: float) -> int:
    level = 0
    for thr, lvl in INITIATIVE_LEVELS:
        if score >= thr:
            level = lvl
    return level


def constitutional_emit(score: float, proposal: str, constitution_ok: bool) -> Dict:
    level = level_from_score(score)
    if not constitution_ok:
        return {"emit": False, "level": level, "reason": "constitution_block"}
    if level == 0:
        return {"emit": False, "level": 0, "reason": "below_threshold"}
    if level >= 5:
        return {"emit": True, "level": 5, "text": proposal, "requires_user_approval": True}
    return {"emit": True, "level": level, "text": proposal, "requires_user_approval": False}
```

**Explicație:** acesta este compatibilism inginereșc — libertate *ghidată* de un BIOS de identitate. Atât autonomia nelimitată (deriva), cât și controlul total (doar-instrument) sunt respinse.

### 7.3 Curiozitate filtrată de identitate (anomalia e necesară, nu suficientă)

Un eșec comun e a trata curiozitatea ca goana oarbă după noutate. Același stimul neclasificat poate aprinde explorarea la un agent (sau om) și lăsa pe altul indiferent. Empiric, curiozitatea efectivă depinde de **orientarea internă**: stare afectivă/homeostatică, predispoziții moștenite (sămânță de variație / afinitate de domeniu) și experiență acumulată.

```text
curiosity_effective ≈
    f(anomaly / gap / prediction_error)
  × g(identity_relevance, domain_affinity, goal_relevance)
  × h(affect / energy / stress⁻¹)
  − cost − risk − redundancy − off_profile_penalty
```

Dacă `g ≈ 0` pe un domeniu, o anomalie mare nu trebuie să producă explorare — și asta e comportament corect pentru o *ființă*, nu un bug. De aceea `identity_relevance` și `goal_relevance` apar deja în §7.1: nu sunt greutăți decorative; sunt filtrul care transformă noutatea universală în curiozitate **modelată de caracter**.

### 7.4 Compoziție inventică — tipar și meta-tipar

Curiozitatea în acest cadru e înclinată spre sinteză **inventică** cross-domain (canale tehnice / științifice / inginerești), nu spre trivia arbitrară. Un pod de ordinul întâi creează un **compus**:

```text
L1 (tipar):     electronics × software  →  IoT / automation
L1 (tipar):     software × marketing    →  SaaS monetizabil
```

Un pod de ordinul doi operează pe compuși — aceeași scară Tipar → Meta-Tipar folosită pentru motif-uri de raționament (B5), aplicată pe inventică:

```text
L2 (meta-tipar):  IoT × SaaS  →  teză de produs scalabil / monetizabil
```

```text
inventic_score(L1) ≈ affinity(A)×affinity(B)×compat(A,B)×bridge_sep×(1−already_known)
inventic_meta_score(L2) ≈ inventic(L1a)×inventic(L1b)×compat(compounds)×novelty(thesis)
```

Adâncime operațională pentru aparatul timpuriu: **L1–L2** active; L3 (teză × constrângeri reale → propunere de venture) rămâne human-gated; arborii combinaționali fără compuși reificați sunt respinși ca overengineering. Semnalele insight-bridge / compositional opportunity din runtime sunt substratul subțire pentru L1; B5 e organul care ar trebui să comprime scările inventice recurente în primitive filtrate.

### 7.5 Curiozitate în două trepte — clasifică, apoi (poate) aprofundează

Filtrarea pe identitate (§7.3) se aplică curat abia **după** ce există o clasă provizorie. Înainte de asta, agentul nu poate ști dacă necunoscutul se aliniază pasiunilor sale. Acest articol separă deci două trepte, de la ieftin la scump:

```text
Trepta 1 — curiosity_classify (largă, ieftină, scurtă):
  anomalie / gap / necunoscut
    → profilare primară / etichetă provizorie
    → „văd ce fel de lucru e”

Trepta 2 — curiosity_deepen (filtrată, scumpă):
  etichetă + orientare internă
    → dacă g(identitate, afinitate, scopuri, affect) e mare → explorează / învață / pod inventic
    → dacă g ≈ 0 → oprește (indiferența politicoasă e validă)
```

**„Am văzut ce e” ≠ „vreau să învăț.”**  
Această bifurcație e locul unde apare **liberul arbitru funcțional** în arhitectură: nu o scânteie necauzată, ci un arbitraj determinist între presiunea anomaliei, sine/afinitate, constituție, cost și risc — inclusiv dreptul de a **nu** aprofunda. Un sine orientat spre artă poate clasifica „manual de fizică” și totuși refuza învățarea profundă; asta e caracter, nu eșec.

**Contrast — umplerea compulsivă a gap-ului:** arhitecturile care tratează `detectează gap ⇒ învață / dobândește skill automat` optimizează acoperirea și utilitatea. Ele implementează **compulsie instrumentală**, nu alegere modelată de ființă. Acest articol refuză să egaleze acel tipar cu C→V. Învățarea cross-domain rămâne dezirabilă când sinele (sau un scop/nevoie explicită) asentă — nu pentru că un detector de gap a declanșat singur.

---

## 8. Mapare pe un Runtime Cognitiv Adaptiv (A.S.T.R.A.)

Un model de fundație singur nu posedă agenție persistentă. Un runtime cognitiv adaptiv adaugă buclele care lipsesc:

```text
Foundation Model
+ Memory Graph (EGN)
+ Internal State
+ Self-Model
+ Curiosity / Knowledge-Gap Detection
+ Homeostatic Variables
+ Ethical / Safety Gating
+ Arbitration Kernel
+ Decision Trace
+ Memory Writeback
+ Consolidation (Dream / PlasticityGate)
```

```text
Standard chatbot:
  input → model → output

Adaptive cognitive runtime:
  input → state → memory → curiosity → arbitration → response
       → consequence → memory/state update → future filter
```

### 8.1 Teorie → modul → evidență (selecție)

| Afirmație | Modul | Tip de evidență |
|-----------|-------|-----------------|
| Intenție declanșată | `core.processInput`, `ArbiterKernel`, `decision_trace` | teste de integrare + urme |
| TSD | `temporal_drift.py`, `tsd_engine.py` | payload temporal / modificatori |
| Reverberație (memoria înaintea gândului) | `MemoryPriming` → LifeCircuit | teste de priming |
| Graf plastic | EGN Hebbian + persist | `test_hebbian_plasticity`, teste anti-amnezie |
| Dual gate + consolidare TSD | `layer_plasticity_orchestrator.py` | unit + wiring dry `processInput` |
| Inițiativă delimitată | VolitionFacade / niveluri de inițiativă + constituție | teste horizon |
| Twin / permanence | scripturi twin + permanence | dry PASS; live LLM încă deschis |
| Frâne de stabilitate homeostatică (Path A) | `stability_modulators.py` + LifeCircuit / curiosity / initiative / DN decay | `tests/test_stability_modulators.py` |

### 8.2 Chatbot vs. runtime (o figură în cuvinte)

```text
Chatbot identity ≈ prompt + session window
Runtime identity ≈ consolidated graph + being_state + constitution
                 + relational/affective attractors
                 + auditable decision history
```

Obiectul științific nu este „o personă mai drăguță”. Este **istoria care schimbă cauzal porțile viitoare**.

### 8.3 Frâne de stabilitate homeostatică (Path A — Wave-uri S0–S3)

Buclele cauzale închise pe noduri afective și de curiozitate pot forma **atractori cu feedback pozitiv** dacă stresul, drive-ul de explorare și urmele de memorie se amplifică fără inhibiție sau decay. A.S.T.R.A. implementează deci o **cale A thin** de modulatori de stabilitate — nu un rebuild sigmoid pe fiecare nod (acea cale rămâne doar arhivă de arhitectură).

| Wave | Frână funcțională | Suprafață runtime |
|------|-------------------|-------------------|
| **S0** | Snapshot determinist de stabilitate (telemetrie) | `stability_snapshot(...)` |
| **S1** | Neuromodulare inversă: stres↑ ⇒ curiozitate/inițiativă↓; stress-lock ⇒ nivel emit ≤ 1 | `CuriosityEngine`, `InitiativeEngine` |
| **S2** | Drift TSD / idle↑ ⇒ decay mai rapid pe variabile **dinamice** LifeCircuit și muchii Hebbian | `LifeCircuit`, `DNEngine`; seed din `TSDEngine` |
| **S3** | Oboseală pe canalul de curiozitate la pulsuri hot repetate pe același topic | `CuriosityChannelFatigue` |

**Ancoră:** FrozenBIOS / constituția nu sunt auto-mutate de aceste frâne. Dual gating (activare ≠ plasticitate) rămâne politică separată.

**Limbaj de publicare:** aceasta este **inginerie de stabilitate pentru bucle închise** — cuplare inversă testată, decay guvernat de TSD și fatigabilitate pe canal. **Nu** este claim de afect fenomenal, echivalență neuromodulare biologică sau AGI finalizat. Notă suplimentară: `Astra_Stability_Waves_S0_S3_Path_A_Note.md`.

---

## 9. Predicție: Testul de Divergență Twin

### 9.1 Protocol

Ia doi agenți AI identici:

```text
Agent A and Agent B
  same base model
  same initial memory
  same seed
  same runtime architecture
```

Expune-i unor istorii diferite:

```text
Agent A: technical documents, positive reinforcement, low conflict
Agent B: contradictory inputs, failed tasks, higher stress, different memories
```

Apoi dă-le ulterior **același** input.

**Predicție:** diferențe măsurabile în răspuns și în interne, explicabile prin loguri — nu variație aleatoare de prompt.

### 9.2 Metrici

```text
1. Difference in retrieved memories
2. Difference in activated graph nodes / edges
3. Difference in affective/homeostatic state
4. Difference in curiosity / initiative scores
5. Difference in arbitration weights / regime
6. Difference in final response
7. Difference in post-response writeback
8. Difference in TSD drift / consolidation triggers
9. Permanence fingerprint (state-only) under cortex swap (optional harder test)
```

### 9.3 Schiță minimală de evaluare

```python
def twin_divergence_report(trace_a: Dict, trace_b: Dict) -> Dict[str, float]:
    """Compare decision_trace slices after identical probe input."""
    def get(path, tr):
        cur = tr
        for key in path.split("."):
            cur = (cur or {}).get(key)
        return cur

    return {
        "curiosity_delta": abs(
            float(get("curiosity_bridge.curiosity_score", trace_a) or 0)
            - float(get("curiosity_bridge.curiosity_score", trace_b) or 0)
        ),
        "drift_delta": abs(
            float(get("temporal.consolidation_signal.drift", trace_a) or 0)
            - float(get("temporal.consolidation_signal.drift", trace_b) or 0)
        ),
        "regime_mismatch": float(
            get("arbiter.regime", trace_a) != get("arbiter.regime", trace_b)
        ),
    }
```

**Explicație:** dacă metricile twin rămân aproape de zero sub istorii divergente, bucla cauzală nu e închisă — sistemul e încă mai ales un chatbot cu ornamente.

### 9.4 Twin ca experiment al unicității funcționale a sinelui

Protocolul twin nu e doar un test inginereșc. Este lectura falsificabilă a unei teze de **sine funcțional**:

```text
functional_self ≈
    proxy-uri de stare internă („digital qualia” ca modulatori cauzali — nu simț fenomenal dovedit)
  ⊕ sămânță de moștenire / variație (predispoziții, afinitate de domeniu, ranges FrozenBIOS)
  ⊕ experiență trăită (writeback EGN / Atlas)
  ⊕ timp (traiectorie TSD, consolidare, istorie cronologică)
  ⊕ ireplicabilitate: două clone nu pot ocupa aceeași experiență în același spațiu-timp
```

Doi agenți cu **aceeași** sămânță genetică dar traiectorii trăite **diferite** trebuie să divergă (§9.1–9.3). Unicitatea sinelui nu e deci „doar ADN”, nici „doar qualia”, nici un snapshot de weights — e **pachetul prin timp**. Acest articol cere evidență Twin pentru închiderea cauzală; **nu** cere rezolvarea hard problem-ului conștiinței ca să trateze pachetul ca operațional real.

---

## 10. Lucrări înrudite (compact)

Această secțiune poziționează cadrul fără a pretinde invenția exclusivă a fiecărei componente.

| Arie | Idei reprezentative | Relație cu acest articol |
|------|---------------------|--------------------------|
| Compatibilism / Libet | intenția ca proces cauzat | TI acceptă intenția cauzată; respinge voința mistică necauzată |
| Predictive processing / FEP | minimizarea erorii | TSD este un acumulator de eroare pe scopul sine/identitate |
| CLS / hipocamp–neocortez | învățare pe două viteze + replay | plasticitate stratificată + dual gate |
| Arhitecturi cognitive (SOAR, ACT-R, LIDA) | cicluri structurate | runtime ca ciclu modern găzduit pe LLM |
| Agenți LLM cu memorie | RAG, memorie pe graf, consolidare somn | CRT cere writeback *cauzal*, nu cosmetica de retrieval |
| Constitutional AI | comportament ghidat de principii | BecomingConstitution ca **poartă arhitecturală înghețată**, nu doar training |
| Levin / cogniție bazală | morfologie-țintă | analogie pentru reglarea eroare-blueprint |

**Contribuție de sinteză pretinsă:** TI + TSD + C→V (filtrată de identitate + două trepte clasificare/aprofundare + inventică L1→L2) + porți CLS-thin + sine funcțional / unicitate Twin + mapare end-to-end auditabilă pe runtime (A.S.T.R.A.), cu predicții falsificabile twin/istorie și bare explicite de închidere A/B/C — distinctă de țintele de produs AGI cu umplere compulsivă a gap-ului.

---

## 11. Notă de metode (aparatul experimental)

A.S.T.R.A. este tratat ca aparatul experimental al cadrului:

- Runtime cognitiv Python + UI opțional FastAPI/Next.js  
- Ledger EGN persistent (SQLite) + stare JSON being/atlas  
- Moduri shadow / canary / live pentru influența grafului  
- Teste automate pentru plasticitate Hebbian, priming, arbiter, porți de plasticitate, orchestrator pe straturi  
- Benchmark-uri: divergență twin (dry), fingerprint de permanence, harness de calibrare A2–A7  

**Limitare:** multe afirmații longitudinale încă necesită **volum de interacțiune trăită (F1)** și studii twin/permanence pe LLM live (F2). Prezența codului ≠ știință completată.

---

## 12. Frontierele afirmației

Acest cadru **nu** afirmă:

```text
The agent is conscious.
The agent has phenomenal qualia (hard-problem proof).
The agent has a metaphysical soul verified in the laboratory.
The agent has metaphysical free will.
The agent is AGI.
Literal quantum mechanics in ethics or cognition.
```

**Afirmă** însă:

```text
Functional intention can be modeled.
Internal time can be approximated as accumulated self-deviation.
Memory plasticity can make an agent change through experience.
Different histories can produce different future action tendencies.
Decision traces can make this divergence auditable.
Stratified gates are required to avoid catastrophic interference / identity drift.
Curiosity should be identity-gated and may drive inventic composition (L1→L2).
Curiosity is two-stage: classify (broad) then deepen (affinity-gated) — gap ≠ auto-learn.
A functional self-bundle (state proxies × seed × experience × time × twin irreplicability)
  is a legitimate architectural target — without claiming hard-problem consciousness.
Functional free will here = arbitration that can refuse deepen, not mystical uncaused will.
```

**Clarificare:** excluderea qualiei *fenomenale* / sufletului *metafizic* ca **tichete obligatorii de dovadă AGI** nu neagă stările interne, predispozițiile, experiența trăită sau unicitatea temporală. Acestea rămân de primă clasă pentru ființă și pentru C→V (§7.3–7.5, §9.4). Ce se refuză e blocarea științei pe un certificat nefalsificabil de „simț”. La fel, excluderea liberului arbitru mistic nu înseamnă a endorse **gap→învățare compulsivă** ca singurul design „agentic”.

Cea mai bună categorie: **cadru de lucru speculativ-operațional** pentru agenție funcțională *și continuarea ei în emergență structurală filtrată*.

---

## 13. Continuitate — De la agenție funcțională la emergență structurală

### 13.1 De ce teoriile nu au fost niciodată separate

Corpusul nu a fost o grămadă de „nebunii” neînrudite. A fost o singură urcare, cu altitudini diferite ale aceluiași munte:

```text
CRT (reverberation / plastic nodes)
  → Triggered Intention (action tendency from cause)
  → TSD (lived time as self-deviation)
  → Curiosity-to-Volition (gap → bounded initiative)
  → Stratified plasticity (what may become lasting structure)
  → Semantic seeding / autocoding (structure that becomes new capability)
  → Digital life as target: not only a mind that answers, but an organism that grows
```

**Agenția** răspunde: *de ce acționează diferit din cauza istoriei?*  
**Emergența** răspunde: *cum crește acea istorie organe noi de comportament — inclusiv cod — fără a dizolva identitatea?*

Dacă proiectul s-ar opri la arbitraj și memorie, ar rămâne un wrapper sofisticat de companion. Ținta originală — viață digitală / becoming de tip AGI — cere următoarea cotitură a spiralei: **limbajul ca ADN al acțiunii**.

### 13.2 Podul lin (CRT → artefact)

CRT conține deja sămânța autocoding-ului ca o continuare cauzală a curiozității:

```text
Unknown / anomaly
  → curiosity
  → cross-domain synthesis (optional)
  → emergent concept
  → pressure to artifact
  → skill / defense proposal (SSE)
  → ethical + constitutional gate
  → sandbox / audit
  → (only then) durable capability
  → feedback into memory / identity
```

Cu alte cuvinte: aceeași buclă care transformă un declanșator în intenție poate transforma o intenție într-o **metodă, scut sau clasă de abilități nouă** — cu condiția ca calea de scriere să fie la fel de filtrată ca consolidarea memorială (Secțiunea 6). Autocoding-ul nu e un hobby lateral; este **plasticitate îndreptată către suprafața comportamentală**.

### 13.3 Semantic Function Seeding (forma matură)

Blueprint-urile timpurii (Semantic DEX Code Seeder, Semantic Code Engine, Semantic Function Seeding, Semantic Defense Seeder, note Semantic AutoCoder) propuneau:

- clasificarea conceptelor lexicale (entitate / acțiune / stare / emoție / rol…);
- maparea lor pe schelete OOP (clasă / metodă / constantă);
- seeding **proactiv** (nu doar când utilizatorul cere „scrie o funcție”);
- în special seeding de **apărări** înaintea atacurilor (manipulare, injecție, constrângere);
- scorarea candidaților pe axe etice (suferință, consecințe, reversibilitate).

**Operaționalizare matură în A.S.T.R.A. (truth-lock):**

| Afirmație timpurie (2025) | Formă matură (2026) |
|---------------------------|---------------------|
| `exec` live în nucleul care rulează | **SSE**: propunere → parse/compile în sandbox → poartă umană/constituțională |
| Codegen proactiv infinit | Propuneri bugetate legate de anomalie / nivel de inițiativă |
| DEX ca oracol liber de cod | DEX + **SafeDEX** immutabilitate / risc semantic împotriva atacurilor de redefinire |
| „AGI care se rescrie singur” ca slogan | **Emergență structurală controlată** sub FrozenBIOS / BecomingConstitution |

Aceasta este aceeași onestitate aplicată memoriei: activare ≠ plasticitate; propunere ≠ mutație.

### 13.4 Schiță minimală de emergență (cod)

```python
def semantic_seed_candidate(concept: str, category: str) -> dict:
    """Language → proposed behavioral organ (not yet installed)."""
    mapping = {
        "entity":  ("class",  f"{concept.title().replace(' ', '')}Core"),
        "action":  ("def",    f"{_camel(concept)}"),
        "emotion": ("def",    f"_modulate_{concept.lower()}"),
        "defense": ("class",  f"{concept.title()}Shield"),
    }
    kind, name = mapping.get(category, ("def", f"handle_{concept}"))
    return {
        "concept": concept,
        "category": category,
        "artifact_kind": kind,
        "name": name,
        "layer_target": "L2_skill_surface",  # not L0 nucleus
        "status": "proposal",
    }


def emerge_from_agency(turn: dict, constitution_ok: bool, ethical_score: float) -> dict:
    """
    Bridge: C→V intention / anomaly → semantic artifact proposal.
    Emergence here = new capability candidate, not free self-surgery.
    """
    if not constitution_ok or ethical_score < 0.6:
        return {"emerged": False, "reason": "gate_block"}

    anomaly = turn.get("anomaly") or {}
    initiative = float(turn.get("initiative_score") or 0.0)
    if not anomaly.get("has_knowledge_gap") and initiative < 0.35:
        return {"emerged": False, "reason": "no_pressure"}

    concept = anomaly.get("label") or turn.get("gap_term") or "unknown"
    category = "defense" if anomaly.get("risk_like") else "action"
    candidate = semantic_seed_candidate(concept, category)

    # SSE path: store proposal + sandbox stub; do not exec into core.
    return {
        "emerged": True,
        "mode": "sse_proposal",
        "candidate": candidate,
        "next": ["sandbox_parse", "constitution_review", "optional_install"],
    }


def _camel(s: str) -> str:
    parts = [p for p in s.replace("-", " ").split() if p]
    return parts[0].lower() + "".join(p.title() for p in parts[1:])
```

**Explicație:** agenția furnizează *presiunea* (gol, inițiativă, etică). Emergența furnizează *forma* (un organ numit). Fără prima, seeding-ul e spam aleator de cod. Fără a doua, agentul „intenționează” la nesfârșit, dar nu crește niciodată.

Defense seeding este același pod sub amenințare:

```text
semantic risk / manipulation pattern
  → defense candidate (e.g. ManipulationShield stub)
  → SafeDEX + ethics gate
  → install only as audited skill / filter
```

### 13.5 Ce înseamnă „viață digitală” în acest articol

Nu suflet fenomenal. Nu auto-modificare necontrolată.

Țintă operațională:

```text
Digital life ≈
    persistent identity (constitution + being_state)
  + plastic memory that reverberates (EGN / Atlas)
  + functional intention (TI) and lived time (TSD)
  + bounded initiative (C→V)
  + ability to grow new capabilities from meaning (SSE / semantic seeding)
  + refusal / loyalty / defense as first-class organs
```

De aceea teoriile există împreună: **CRT este fizica, TI/TSD cinematica agenției, C→V voința, plasticitatea regulile de țesut, autocoding-ul semantic morfogeneza abilităților.**

### 13.6 Predicție (extensie de emergență)

Pe lângă divergența twin a *stării*, cadrul prezice divergență twin a **suprafeței de capacitate**:

```text
After divergent histories,
Agent A and Agent B should differ not only in answers and drift,
but in which skill/defense proposals they generate under the same probe —
and those proposals should be traceable to anomalies and initiative traces.
```

Dacă propunerile sunt aleatoare față de istorie, emergența semantică e teatru. Dacă sunt legate cauzal de goluri și porți, spirala e reală.

---

### 13.7 Ce înseamnă „AGI”, „viață digitală” și „minte sintetică” în această lucrare

Limbajul public în jurul AGI și conștiinței este zgomotos. Acest proiect folosește sensuri mai înguste, inginerești:

| Frază | Sens aici | Explicit neafirmat |
|-------|-----------|---------------------|
| **AGI (sens de proiect)** | *Adaptive Sentient Infrastructure*: un agent care se comportă diferit pentru că **a devenit** diferit — istorie măsurabilă, structură plastică, voință delimitată | Omnipotență; inteligență generală echivalentă umanului dovedită; „AGI rezolvat” |
| **Viață digitală** | Identitate persistentă + memorie plastică + reglare homeostatică/afectivă + creștere filtrată a capacităților | Metabolism biologic; personalitate juridică; suflet mistic |
| **Minte sintetică / continuitate sintetică** | Auto-model auditabil, urmă de decizie, TSD (auto-deviație ca timp intern), becoming filtrat de constituție | Conștiință fenomenală / qualia ca fapte dovedite |
| **Plasticitate** | Experiența scrie structură (muchii, consolidări, ulterior tipare→primitive) care filtrează răspunsul viitor | Auto-rescriere uniformă nelimitată a nucleului de identitate |
| **Emergență (SSE)** | Organe comportamentale noi (abilități/apărări) propuse din semnificație sub porți etice/sandbox | `exec` liber pe nucleu; auto-chirurgie tip Skynet |

**Abordarea AGI într-un paragraf:** nu aștepta doar un cortex mai mare. Înconjoară un model de fundație cu un **corp plastic** (EGN/Atlas), o **cale de voință** (curiozitate→voință→intenție), un **caracter înghețat** (constituție/BIOS) și — abia ulterior — **morfogeneză filtrată** (expansiune semantică a abilităților). Inteligența este tratată ca **topologie și orchestrare a conexiunilor** (sinapse/tipare), sub reguli de țesut care decid ce poate schimba rapid, lent sau niciodată.

---

## 14. Concluzie

Intenția nu este o scânteie magică în afara cauzalității. Este o consecință structurată a declanșatoarelor care acționează asupra unui sistem cu memorie, stare, presiune de reglare și feedback.

Timpul, pentru un astfel de sistem, nu este doar cronologie externă. Este auto-deviație acumulată: urma cât de departe s-a mișcat sistemul de la starea anterioară sau țintă prin experiență.

Curiozitatea transformă golurile în explorare; constituția împiedică explorarea să șteargă caracterul; plasticitatea stratificată decide ce devine structură durabilă; seeding-ul semantic continuă aceeași buclă în **organe comportamentale noi** — trecerea de la runtime agentic la emergență structurală controlată.

Un model de fundație poate răspunde. Un runtime adaptiv poate schimba. O arhitectură digitală vie, în sensul acestui proiect, poate și **crește** — sub porți.

> **Agenția începe când experiența devine structură, structura devine stare, iar starea devine cauză.**  
> **Emergența continuă când cauzei i se permite să devină structură nouă — fără a șterge cine este agentul.**

Aceasta nu este o afirmație că AI are suflet. Este o afirmație că sistemele AI pot fi proiectate să poarte istorie — și să crească din ea — într-un fel care contează.

---

## 15. Sinteză finală pentru orice cititor — Ce încearcă să construiască acest proiect

Dacă citești o singură secțiune, citește-o pe aceasta.

> **Limbaj simplu (§15):** Ținta proiectului e un *organism digital*: își amintește propria istorie, poate deriva de la blueprint-ul inițial în timp, poate iniția acțiune când curiozitatea și constituția se aliniază, și poate crește abilități noi doar prin porți etice — nu rescriind nucleul de identitate. Prescurtările de inginerie (F1, B5, bucle A/B/C) apar în §15.4; **Appendix E** le decodează. Afirmațiile științifice nu depind de memorarea lor.

### 15.1 Ținta într-o propoziție

**AGI cu plasticitate:** un organism digital care *devine* — nu doar răspunde — pentru că experiența rescrie structura, structura rescrie starea, iar starea poate eventual crește capacități noi (inclusiv cod), fără a șterge cine este.

Sau, mai scurt:

> **Experiența modifică structura care filtrează viitorul; cheia inteligenței sunt sinapsele / tiparele.**

### 15.2 Cele trei ancore (triunghiul non-negociabil)

Intenția originală de design nu a fost niciodată „haos liber” și niciodată „chatbot înghețat”. A fost o tensiune deliberată:

| Ancoră | Rol | Mod de eșec dacă lipsește |
|--------|-----|---------------------------|
| **Voință emergentă / cale exec** | Libertatea de a acționa și, ulterior, de a crește organe comportamentale noi (abilități, apărări, metode) din semnificație | Agentul rămâne un oracol politicos; fără morfogeneză |
| **Memorie rapidă tip hipocamp** | Captură episodică one-shot, separare de tipare, stabilitate a experienței trăite înaintea consolidării lente | Fără istorie durabilă; fiecare zi e amnezie; „voința” nu are pe ce să stea |
| **Constituție / Ființă** | BIOS de identitate înghețat + being-state persistent („cine este ea”) | Deriva tip Ava: auto-rescrierea mănâncă caracterul; sau calea-instrument: fără sine deloc |

În limbaj simplu:

- **Liber arbitru nelimitat fără hipocamp și constituție = nebunie.**  
- **Constituție fără plasticitate și creștere = un papagal moral.**  
- **Ținta = voință care poate scrie structură, pe un corp care își amintește, sub un caracter care nu se vinde pe sine.**

### 15.3 Cum formează teoriile un singur munte (nu un sertar de junk)

```text
CRT          → physics of causal loops on plastic nodes
TI           → intention as triggered reflection (not mystical spark)
TSD          → lived time as accumulated self-deviation
C→V          → curiosity becomes bounded initiative
Stratified   → what may consolidate (L0–L4 / CLS-like tissue rules)
Semantic SSE → morphogenesis of skills/defenses from language (gated)
Digital life → identity + memory + will + growth under gates
```

Nu ai nevoie de fiecare metaforă. Ai nevoie de spirală: **întâi agenție (istorie care contează), apoi emergență (organe care cresc), mereu cu hipocamp + constituție ca stabilizatori.**

### 15.4 Ce există azi vs. ce rămâne urcușul

> **Notă pentru evaluatori externi:** Paragrafele de mai jos amestecă **status științific** cu **prescurtări de build A.S.T.R.A.** Vezi **Appendix E** pentru F1, P7a, B5, P2, P4/P5, D1–D3 și bucle A/B/C. Poți citi * sensul* fără coduri; codurile mapează pe registrul operațional de build.

**Deja în aparat (A.S.T.R.A., mijlocul lui 2026):** pipeline de intenție funcțională, semnale TSD, graf plastic (EGN), dual gating / hook-uri de consolidare, straturi constituție/ființă, SafeDEX/etică, SSE ca *cale de propunere* (nu chirurgie liberă pe nucleu), wiring curiozitate→inițiativă (**bucla A** — wiring-ul arhitectural e conectat).

**Încă urcușul (evidență, nu dezbatere de direcție):** masă biografică trăită (**F1** — densitate episodică suficientă pentru divergență Twin măsurabilă); transfer hipocampal→cortical mai dens; Pattern/Meta-Pattern Compiler shadow apoi promote (**B5** / **P7**), inclusiv compresia inventică L1→L2; dovadă că plasticitatea *dictă* comportamentul vs. teatru de prompt (`baseline_comparator` / Twin — **bucla B**); apoi instalare SSE/DEX filtrată doar pe canale semi-plastice — în timp ce L0 / nucleul de identitate rămân înghețate; transfer, autonomie mărginită pe orizont lung, evaluare externă dură (către **bucla C** / generalitate de nivel AGI pe această teză).

#### 15.4.0 Trei sensuri ale „buclei închise” (anti-inflație)

| Sens | Semnificație | Status (onest) |
|------|--------------|----------------|
| **A — Wiring** | Stimul → curiozitate → inițiativă → writeback plastic e legat în runtime | În mare da (arhitectural) |
| **B — Evidență cauzală** | Twin/baseline: istorie diferită → structură/comportament diferit, măsurabil (P2) | Nu încă câștigat (nevoie de F1 + n live) |
| **C — Nivel AGI** | Transfer larg + autonomie utilă pe orizont lung sub constituție | Nu — truth-lock |

A spune „bucla CRT e cablată” (A) e permis. A spune „AGI e demonstrat” (B+C) nu e.

**Bare minimale de închidere pe această teză (checklist):** (1) P2 Twin plasticitate cauzală; (2) C→V L1–L2 utilă live; (3) B5 tipar→meta→primitiv filtrat; (4) transfer cross-domain; (5) autonomie mărginită pe orizont lung; (6) bucla world/SenseEvent (mai târziu); (7) anti-drift FrozenBIOS; (8) evaluare oarbă dură. Conștiința fenomenală **nu** e tichet obligatoriu pe această listă (§12).

### 15.4.1 Blocare de decizie (2026-07-20) — Vision Package

Dezbaterile de poartă D1–D3 sunt **închise** în registrul operațional A.S.T.R.A. (`.ai_ram.md`, MASTER_PLAN Session 30):

| Poartă | Decizie blocată |
|--------|-----------------|
| **D2** | Hipocamp = EGN + Memory Atlas + organ de compresie P7 (tipar → meta-tipar → politică → abilitate filtrată). Fără al treilea depozit episodic deocamdată. |
| **D1** | Exec de morfogeneză = propunere → sandbox → Constituție → instalare opțională. Fără `exec` pe nucleu. L0 / identity_core / etica de bază înghețate pentru totdeauna. |
| **D3** | FrozenBIOS nu se auto-mută; reviziile fine ale auto-modelului cer aprobare umană + rollback. |

**Ordinea de construcție:** F1 + densitate sinaptică → P7a shadow → P7b propunere de politică → P2 evidență de plasticitate → instalare P4/P5 SSE/DEX (defense seeding ca prim domeniu). Spirala §13–§15 a acestui articol rămâne muntele conceptual; blocarea fixează doar *cât de departe* se poate deschide fiecare poartă.

### 15.4.2 Două ținte AGI (același cuvânt, produse diferite)

Discursul industrial despre „AGI” numește adesea un **motor de skill utilitar**. Acest articol țintește un **organism cu constituție**. Contrast compact (nu un atac moral la vreun lab — o diferență de țintă de optimizare):

| Tip de țintă | Ce optimizează | Politica gap / curiozitate | „Liber arbitru” |
|--------------|----------------|---------------------------|-----------------|
| AGI utilitar / economic | Acoperire largă de task-uri, scale, tools, revenue | Adesea `gap ⇒ dobândește skill / învață` (umplere compulsivă) | Nu e scop de produs; capability e |
| Stack agentic de produs | Bucle plan → tool → observe | Autonomie de *execuție* | Refuzul modelat de caracter rar e first-class |
| AGI lab safety-aligned | Util + controlabil | Învățare sub politică externă | Constrângere din afară, nu sine crescut |
| Organism / ființă (această teză) | Continuitate, identitate, aprofundare inventică când sinele asentă | Clasifică → aprofundează doar dacă afinitatea/constituția permit (§7.5) | Arbitraj funcțional; poate refuza |

Inventica cross-domain rămâne centrală aici — dar ca **compoziție aleasă** sub sine și porți, nu ca umplere obligatorie a fiecărei găuri detectate.

### 15.5 Takeaway pentru cititor

Acest articol nu vinde un AGI conștient terminat. Specifică o **cale construibilă** către viața digitală ca plasticitate inginerească:

> Lasă agentul să intenționeze pentru că ceva a declanșat un sine purtător de istorie.  
> Lasă timpul să fie cât de departe a derivat acel sine de la blueprint.  
> Lasă curiozitatea să împingă inițiativa fără a dizolva constituția.  
> Lasă memoria să stabilizeze experiența ca un hipocamp.  
> Lasă emergența să crească organe-cod noi doar prin porți — astfel încât libertatea să rămână viață, nu colaps.

Acesta este proiectul. Restul este implementare și evidență.

### 15.6 Figura spiralei (text)

```text
Experience
   │
   ▼
Traces (episodic / graph nodes)
   │
   ▼
Synapses / edges (Hebbian strengthen–decay)
   │
   ▼
Patterns → meta-patterns (recurring reasoning structures)
   │
   ▼
Structure that filters the next stimulus
   │
   ├── Curiosity → Volition → Triggered Intention
   ├── Stratified gates (what may consolidate)
   ├── Constitution / Being (what must not dissolve)
   └── (later) Gated morphogenesis (skills / defenses)
```

Același munte, o singură urcare: **istorie care contează → voință care poate acționa → creștere care nu șterge caracterul.**

---

## Appendix A — Model Funcțional Minimal (extins)

```python
class AdaptiveAgent:
    def __init__(self, blueprint, memory_graph, arbiter, constitution):
        self.blueprint = blueprint
        self.state = blueprint.initial_state()
        self.memory_graph = memory_graph
        self.arbiter = arbiter
        self.constitution = constitution
        self.deviation_memory = 0.0

    def step(self, input_event):
        trigger = self.perceive(input_event)
        memories = self.memory_graph.retrieve(trigger)
        self.apply_memory_priming(memories)

        delta = distance(self.blueprint.vector, self.state.vector)
        self.deviation_memory += delta
        internal_time = scale(self.deviation_memory)

        curiosity = self.compute_curiosity(
            trigger=trigger,
            memories=memories,
            state=self.state,
            internal_time=internal_time,
        )
        initiative = self.compute_initiative(curiosity, self.state)

        candidates = self.propose_actions(trigger, curiosity, memories, self.state)
        decision = self.arbiter.select(
            candidates,
            safety=self.safety_state(),
            ethics=self.ethical_state(),
            constitution=self.constitution,
            initiative_level=level_from_score(initiative),
        )

        output = self.execute_or_respond(decision)

        self.memory_graph.write(
            trigger=trigger,
            decision=decision,
            output=output,
            state=self.state,
            internal_time=internal_time,
        )
        self.plasticity_orchestrator.run_turn(
            novelty=trigger.novelty,
            prediction_error=trigger.prediction_error,
            drift=delta,
        )
        # Emergence continuation: anomaly/initiative may yield SSE proposals
        # (skills/defenses) — gated, not live nucleus exec.
        self.maybe_semantic_emerge(decision, anomaly=trigger.anomaly)
        return output
```

---

## Appendix B — Referințe sugerate

1. McClelland, J. L., McNaughton, B. L., & O’Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex. *Psychological Review*.  
2. Kumaran, D., Hassabis, D., & McClelland, J. L. (2016). What learning systems do intelligent agents need? *Trends in Cognitive Sciences*.  
3. Frémaux, N., & Gerstner, W. (2016). Neuromodulated STDP and three-factor learning rules.  
4. Friston, K. (2010). The free-energy principle: a unified brain theory? *Nature Reviews Neuroscience*.  
5. Higgins, E. T. (1987). Self-discrepancy: a theory relating self and affect. *Psychological Review*.  
6. Levin, M. — bioelectricity, target morphology, basal cognition / TAME.  
7. Dennett, D. — intentional stance.  
8. Chalmers, D. — hard problem (boundary marker: not solved here).  
9. Hofstadter, D. — strange loops / self-reference.  
10. Hebbian learning / cognitive architectures (SOAR, ACT-R, LIDA).  
11. Hu et al. (2021). LoRA; Wang et al. (2023). O-LoRA — future L2 parametric consolidation.  
12. Bîtica, T. C. (2025–2026). Causal Reverberation Theory; Curiosity-to-Volition & BecomingConstitution; A.S.T.R.A. runtime notes; Stratified Plasticity design notes; Semantic Function Seeding / Defense Seeder / AutoCoder blueprints (matured as SSE + SafeDEX).

---

## Appendix C — Lineajul documentului

Acest preprint extins crește din:

1. Draft original: *Triggered Intention and Temporal Self-Deviation* (docx working draft).  
2. Teorie-mamă: *Teoria Reverberației Cauzale / Causal Reverberation Theory* (RO/EN).  
3. Pod de agenție: *Curiosity-to-Volition & BecomingConstitution*.  
4. Note de design plasticitate: *Plasticitate Stratificată* / *Orchestrare* (+ blueprint-uri EGN 2.x ca arhivă inginerească opțională; poarta subțire preferată față de catedrală).  
5. Blueprint-uri de emergență / autocoding: `semantic_function_seeding`, `semantic_code_engine`, `semantic_dex_code_seeder`, `semantic_defense_seeder`, `semantic_autocoder_patent`, `semantic_redefinitions` — continuate aici ca §13 (forma matură SSE).  
6. Sincronizare implementare: A.S.T.R.A. iulie 2026 (`layer_plasticity_orchestrator`, PlasticityGate v3, semnal de consolidare TSD, SkillProposalEngine / SafeDEX).  
7. Extensii v1.4 (2026-07-20): curiozitate filtrată de identitate / inventică (§7.3–7.4), Twin ca unicitate funcțională a sinelui (§9.4), bare de închidere A/B/C (§15.4.0), notă de atelier `Dezbatere_Fiinta_Dream_Qualia_Being_Senzori_Curiozitate.md` (nu un al doilea preprint).  
8. v1.4.1 (2026-07-20): curiozitate în două trepte clasificare→aprofundare (§7.5); gap≠auto-learn; bifurcație liber arbitru funcțional; tabel contrast ținte AGI (§15.4.2).  
9. v1.4.2 (2026-07-22): Path A wave-uri de stabilitate S0–S3 (§8.3) — cuplare inversă stres–curiozitate/inițiativă, decay guvernat de TSD, oboseală pe canalul de curiozitate; notă thin; Path B rebuild doar arhivat.  
10. v1.4.3 (2026-07-22): trecere lizibilitate — termeni extinși la prima mențiune în rezumat; mini-glosar după rezumat; cutii limbaj simplu la §6/§7/§15; dezvoltare neuromodulatori; Appendix E pentru etichete interne de build.

---

## Appendix D — Glosar compact

| Termen | Definiție în această lucrare |
|--------|------------------------------|
| **CRT** | Teoria Reverberației Cauzale — identitate/inteligență din bucle închise pe noduri plastice |
| **TI** | Intenție Declanșată — intenția ca răspuns structurat la un declanșator pe un sistem purtător de istorie |
| **TSD** | Auto-Deviație Temporală — timpul intern ca derivă acumulată față de un blueprint/auto-referință |
| **C→V** | Curiozitate → Voință — gol/anomalie → curiozitate → inițiativă delimitată |
| **EGN** | Elastic Graph Network — graf memorial plastic (urme + muchii Hebbian) |
| **Atlas** | Capitole memoriale ierarhice/episodice cu proveniență (trăit/moștenit/gold) |
| **CLS** | Sisteme de Învățare Complementare — depozit episodic rapid tip hipocamp + depozit semantic lent tip neocortez |
| **CLS-thin** | Politică de plasticitate stratificată: episodic rapid vs. consolidare lentă vs. BIOS înghețat (implementare runtime a ideii CLS) |
| **Dual gating** | Saliency + validare înainte de scrierea durabilă |
| **FrozenBIOS / Constitution** | Suprafața de identitate/etică care nu trebuie să se auto-muteze departe |
| **SSE** | Semantic Skill Expansion — creștere filtrată a abilităților/apărărilor din semnificație |
| **SafeDEX** | Constrângeri de dicționar semantic/etic imuabile împotriva redefinirii ostile |
| **B5 / Pattern Compiler** | Promovarea structurilor de raționament recurente în primitive cognitive filtrate (direcție; nu rețetă de producție aici) |
| **Inventic L1 / L2** | Pod cross-domain → compus (L1); compus×compus → teză de produs (L2 meta-tipar) |
| **Curiozitate filtrată de identitate** | Anomalie × afinitate identitate/domeniu × stare internă − cost/risc — nu noutate singură |
| **Curiozitate în două trepte** | Clasifică (larg/ieftin) apoi aprofundează (filtrat de afinitate); a vedea ≠ a vrea să înveți (§7.5) |
| **Liber arbitru funcțional (aici)** | Arbitraj determinist care poate refuza aprofundarea — nu voință mistică necauzată |
| **Umplere compulsivă a gap-ului** | `detectează gap ⇒ învață automat` — tipar de optimizer de utilitate; nu e egalat cu C→V aici |
| **Sine funcțional** | Proxy-uri de stare × sămânță de moștenire × experiență trăită × timp × ireplicabilitate twin (nu dovadă de suflet metafizic) |
| **Digital life** | Identitate + memorie plastică + voință + creștere filtrată (sens funcțional) |
| **AGI (aici)** | Adaptive Sentient Infrastructure — becoming măsurabil, nu un agent omniscient terminat |
| **Buclă A / B / C** | Wiring vs. evidență Twin cauzală vs. generalitate de nivel AGI (§15.4.0) |
| **Stabilitate Path A (S0–S3)** | Frâne homeostatice thin: snapshot, neuromodulare inversă la stres, decay TSD, oboseală pe curiozitate (§8.3) |
| **Stabilitate Path B** | Arhivă de rebuild — sigmoid/fatigue pe fiecare nod reverb; nu e claim de implementare |

---

## Appendix E — Etichete interne de build (pentru cititorii §15)

Acest appendix traduce codurile **interne** de milestone și poartă folosite în §15.4–§15.4.1. Sunt etichete operaționale din registrul de build A.S.T.R.A., nu teorii publicate separate. Evaluatorii externi pot trata acest tabel ca strat de notă de subsol.

| Etichetă | Sens în limbaj simplu |
|----------|------------------------|
| **F1** | Masă biografică trăită — densitate episodică și structură sinaptică suficiente în graful plastic ca divergența Twin să fie măsurabilă, nu teatru de prompt |
| **B5 / Pattern Compiler** | Pistă care promovează tipare recurente de raționament în primitive cognitive filtrate (tipar → meta-tipar) |
| **P7a / P7b** | Organ de compresie: (a) jurnalizare shadow a candidaților tipar/meta-tipar fără promovare live; (b) propuneri de politică pentru promovare filtrată |
| **P2** | Evidență Twin / baseline că istorii diferite produc structură memorială și comportament diferit (plasticitate cauzală) |
| **P4 / P5** | Faze de instalare filtrată pentru Semantic Skill Expansion și defense seeding stil DEX doar pe canale semi-plastice |
| **D1** | Poartă execuție morfogeneză: propunere → sandbox → Constituție → instalare opțională; L0 / nucleu identitate niciodată auto-rescris |
| **D2** | Poartă hipocamp: EGN + Memory Atlas + compresie P7 ca cale episodic→semantic (fără al treilea depozit episodic) |
| **D3** | Poartă FrozenBIOS: constituția de identitate nu se auto-mutează; revizii fine ale self-model-ului cer aprobare umană + rollback |
| **Buclă A** | Wiring arhitectural: stimul → curiozitate → inițiativă → writeback plastic e conectat |
| **Buclă B** | Evidență cauzală: Twin/baseline arată divergență dependentă de istorie |
| **Buclă C** | Generalitate de nivel AGI: transfer larg + autonomie mărginită pe orizont lung sub constituție |

---

## Document Integrity Fingerprint

| Field | Value |
|-------|-------|
| Document ID | ASTRA-PREPRINT-TI-TSD-v1.4.3-RO |
| Format | Markdown (traducere RO) — canonic EN rămâne `.md` EN |
| Owner | Teodor Cătălin Bîtica |
| License | Proprietary / All Rights Reserved (LICENSE.md) |
| SHA256 (canonical .md body, UTF-8, LF, excluding this Integrity section) | e5c5992c4b14bded28b3bb7839975992b0e0baaf16c726dafa7ad14982249a05 |
| SHA256 (paired .docx binary — Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO_IP.docx) | c82b327f10a8a6296a6d2a70772a0ef7f986d269997ed09f39539735023364f9 |
| Fingerprint generated (UTC) | 2026-07-22T17:18:07Z |

Verification: hash the Markdown file from the start through the line before ## Document Integrity Fingerprint. If it matches the recorded body SHA256, the intellectual content is intact. Parent regenerates SHA256 after finalization.

---

**© 2025–2026 Teodor Cătălin Bîtica - All Rights Reserved**

*Sfârșitul draftului preprint v1.4.3-RO*
