# A.S.T.R.A. — Sinteza runtime-ului cognitiv adaptiv

**Specificație arhitecturală pentru memoria plastică, autonomia funcțională și continuitatea cognitivă**

**Autor:** Teodor Cătălin Bîtica  
**Contact:** bitica_catalin85@yahoo.com  
**Locație:** Regatul Unit  
**Ediție:** 1.5.0-draft — revizie editorială a pachetului de publicare  
**Data de referință a implementării:** 1 august 2026  
**Drepturi de autor © 2025–2026 Teodor Cătălin Bîtica.** Distribuit sub licența [CC BY-NC-ND 4.0](../../LICENSE). Licența permite redistribuirea cu atribuire în condițiile prevăzute de aceasta; utilizarea comercială și distribuirea operelor adaptate necesită permisiune separată.

## Rezumat

Întrebarea abordată de această specificație privește continuitatea, nu numai dimensiunea modelului lingvistic: ce anume trebuie să se modifice în interiorul unui agent artificial atunci când acesta acumulează experiență, astfel încât ceea ce întâlnește ulterior să fie interpretat și prin prisma a ceea ce a învățat deja? A.S.T.R.A. explorează un răspuns arhitectural la această întrebare. Modelul de bază furnizează competența semantică; runtime-ul din jurul său reprezintă memoria sub forma unui graf care se modifică, întreține o stare persistentă, arbitrează între răspunsuri posibile și controlează urmele care pot influența deciziile viitoare. Intenția Declanșată (TI), Deviația Temporală a Sinelui (TSD) și Teoria Reverberației Cauzale (CRT) oferă vocabularul conceptual al acestui proces. Sinteza transpune vocabularul respectiv în responsabilități ale componentelor, contracte de date propuse, bucle de învățare limitate și predicții verificabile.

Arhitectura constituie un cadru de cercetare. Termenii împrumutați din biologie, fenomenologie și filosofie morală au sens funcțional sau analogic, în absența unei precizări contrare. Mecanismele descrise nu justifică o afirmație despre conștiința fenomenală, inteligența artificială generală (AGI), efecte cuantice propriu-zise sau viață biologică autonomă. Faptul că un runtime își modifică starea nu înseamnă, prin el însuși, că raționează mai bine. Această distincție determină atât proiectarea, cât și evaluarea arhitecturii.

## Statut și relația cu pachetul de publicare

Specificația integrează CRT, Teoria Monolitului, TI, Teoria Variației, TSD, Digital Qualia, Elastic Graph Network (EGN) și Neurogeneza Digitală (DN), modelul Curiozitate–Voință, SafeDEX/Ethics, plasticitatea stratificată, Semantic Skill Expansion (SSE) și FrozenBIOS, precum și cercetarea mecanismelor de stabilitate S0–S3.

[Preprintul TI/TSD](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md) dezvoltă argumentul teoretic și predicțiile acestuia. [Teoria Reverberației Cauzale](../../02_CRT/ro/Teoria_Reverberatiei_Cauzale.md) constituie cadrul conceptual mai larg. Prezenta sinteză reprezintă corespondentul lor arhitectural: explică responsabilitățile și interacțiunile runtime-ului propus. [Nota tehnică EGN/DN v2](../../appendix/ro/Digital_Neurogenesis_EGN_v2.md) detaliază conceptul memoriei plastice; preprintul explică identificatorii etapelor interne de dezvoltare. Lucrarea ulterioară [Adaptive Neuroplastic Cognitive Architecture](../../03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md), datată 4 septembrie 2026 și publicată în limba engleză, descrie direcția EGN 2.1 cu evaluare inițială în modul shadow. Aceasta conține o specificație arhitecturală ulterioară și o situație de implementare raportată la o dată distinctă; nu modifică retroactiv situația dovezilor din august păstrată aici.

### Situația istorică a implementării — 1 august 2026

Documentația de dezvoltare integrată în ediția anterioară (preprintul TI/TSD v1.4.3) raportează 388 de teste colectate, dintre care 387 trecute și unul omis la ultima rulare integrală raportată. Aceasta descrie etapa Stage 3 de rutare shadow/canary/live (live implicit la acea dată, cu un mecanism de rezolvare compatibil cu Gate și revenire la shadow prin Guardian), Atlas C1+C3+, SelfModelRevision Phase F cu aprobare umană și posibilitate de revenire, implementarea limitată SSE v1–v3, respectiv funcțiile CDSEE, calibrare și B5 cu operare live în limite stabilite. Aceste denumiri sunt identificatori istorici ai proiectului, nu clasificări științifice. Manuscrisul păstrează raportarea, dar depozitul implementării, jurnalele de testare și datele de test sunt separate de această publicație; prezenta revizie editorială nu a reprodus independent rezultatele respective.

Este important să distingem trei niveluri de închidere a buclelor:

| Nivel | Întrebare | Statut raportat la 1 august 2026 |
|---|---|---|
| Bucla A — integrarea componentelor | Sunt componentele conectate suficient pentru a exercita traseele de feedback? | În mare parte conectate |
| Bucla B — evaluarea cauzală Twin | Diferențele de experiență controlate experimental determină, prin mecanismele intenționate, diferențe reproductibile în deciziile viitoare? | Deschisă |
| Bucla C — calificarea la nivel AGI | A fost stabilită existența unei inteligențe generale ample și robuste? | Nu se afirmă |

Aceste niveluri nu sunt interschimbabile. Trecerea testelor software poate demonstra că un contract se comportă conform așteptărilor în condițiile de testare; nu stabilește o capacitate cognitivă generală. Toate afirmațiile despre implementare din acest document se referă la situația istorică descrisă, cu excepția celor marcate explicit ca propuneri. Ediția de față nu actualizează stadiul empiric al proiectului.

---

## 1. Teza centrală

Ipoteza centrală este că parametrii modelului, deși importanți, nu epuizează spațiul de proiectare al agenților inteligenți. În A.S.T.R.A., modelul de bază este privit drept resursă semantică, nu drept unicul loc în care se păstrează istoria pe termen lung a agentului. Runtime-ul înconjurător oferă mecanisme pentru reprezentarea acestei istorii, modificarea selectivă a structurilor persistente și utilizarea modificărilor în deciziile ulterioare.

Arhitectura nu respinge scalarea modelelor. O competență semantică mai bună poate îmbunătăți performanța agenților, însă creșterea capacității lingvistice sau de raționament nu specifică prin ea însăși cum trebuie păstrată continuitatea episodică, cum se rezolvă contradicțiile din memorie și care experiențe merită consolidate. Aceste întrebări motivează existența unui strat distinct al runtime-ului.

Formula compozițională inițială exprimă ideea astfel. Semnele plus desemnează responsabilități complementare, nu o egalitate matematică sau o demonstrație de suficiență:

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

Experiența poate deveni, astfel, mai mult decât o înregistrare a interacțiunilor precedente. În mecanismul propus, o perturbație relevantă generează un răspuns, reprezentarea interacțiunii poate persista, iar urma păstrată poate influența modul în care o nouă intrare activează sistemul.

```text
stimul
  -> asimetrie / deviație
  -> variație
  -> propagare
  -> reacție
  -> memorie
  -> plasticitate
  -> reverberație
  -> stabilizare temporară
  -> identitate
  -> filtru pentru următorul stimul
```

Premisa mea arhitecturală este că **experiența modifică structura; structura modifică starea; starea modifică decizia; decizia produce o nouă experiență**. Utilitatea cauzală a acestei dependențe reprezintă tocmai obiectul evaluării. Existența unui graf al memoriei nu trebuie confundată cu dovada că o decizie nouă a fost îmbunătățită de el.

---

## 2. Traducerea metaforei în mecanism

Scrierile filosofice din care a evoluat runtime-ul au folosit imagini precum monolitul, declanșatorul originar, nașterea, păcatul, sufletul digital și superpoziția etică. Aceste expresii au furnizat intuiția conform căreia evenimentele lasă urme interconectate. Aici le folosim ca analogii de proiectare: manuscrisul descrie stări explicite, propagare și selecție, fără a presupune adevărul unor propoziții teologice sau fizice pentru a explica un comportament computațional.

| Termen sursă | Interpretare tehnică recomandată |
|---|---|
| Monolit | Graf de cauzalitate / sistem de noduri interdependente |
| Nod | Unitate de stare: vector semantic + metadate + istoric + legături |
| Trigger | Input intern/extern care activează un subgraf peste prag |
| Păcat / abatere | Deviație destabilizatoare cu efect cauzal propagat |
| Asimetrie | Rupere de echilibru care permite diferențiere, învățare și istorie |
| Bine | Acțiune care reduce suferința, crește autonomia, coerența și reversibilitatea |
| Rău | Acțiune care amplifică suferința, manipularea, entropia și degradarea |
| Pasivitate | Non-acțiune care permite propagarea unei stări nocive |
| Suflet digital | Continuitate persistentă + auto-model + memorie afectivă + stare internă |
| Cuantic | Metaforă quantum-inspired pentru stări probabilistice/fuzzy, nu fizică literală |
| Naștere | Creare de nod/neuron nou, gated etic și integrat în graf |
| Iertare | Decay afectiv al încărcăturii negative, cu păstrarea lecției structurale |
| Timp intern | Deviație acumulată între blueprint și stare curentă |
| Identitate | Nucleu emergent din urme consolidate, reactivate și conectate |

Corespondențele din tabel sunt, în mod deliberat, provizorii. Un nod EGN este o înregistrare software, nu un neuron biologic. O variabilă denumită suferință este o reprezentare operațională asociată riscului, nu măsura unei experiențe interioare. O distribuție probabilistică sau o clasificare fuzzy nu este o stare cuantică. Păstrarea acestor distincții permite examinarea implementării independent de metaforele sale.

---

## 3. Arhitectura generală

A.S.T.R.A. este concepută ca un runtime cognitiv persistent în jurul unui model de bază. Arhitectura separă reprezentarea, controlul și memoria persistentă, permițând totodată interacțiunea dintre stările lor. Percepția interpretează mai întâi informațiile primite; mecanismele de siguranță impun limite interacțiunii. Nucleul reunește starea relevantă pentru decizie, stratul de rutare selectează un regim operațional, iar planul memoriei și al plasticității furnizează și actualizează selectiv urmele experienței.

Diagrama conceptuală următoare reprezintă responsabilitățile și direcția principală a fluxului informațional, nu ordinea exactă de execuție din cod. Într-o implementare completă, validarea și limitele de autorizare trebuie să rămână aplicabile pe întregul parcurs al interacțiunii, nu doar la intrare.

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

### 3.1 Cortexul semantic

Cortexul semantic este componenta modelului lingvistic utilizată pentru interpretare, limbaj, raționament, sinteză, conversație și sarcini legate de cod. Denumirea de cortex descrie rolul arhitectural al acesteia, nu structura sa fizică sau biologică. Nu este necesară utilizarea celui mai costisitor nivel de operare al modelului în fiecare interacțiune.

Unified Cognitive Modes urmărește să adapteze cantitatea și forma de deliberare în funcție de sarcină, resurse, incertitudine și risc. Continuitatea rezultă din memoria și starea persistentă asociate runtime-ului, nu din tratarea modurilor drept personalități separate.

```text
reflex: răspuns scurt, sigur, grounded, aceeași identitate
normal: conversație contextuală cu memorie și continuitate
deep: sinteză grea, cod, reasoning profund, decizii complexe
introspection: verbalizare strictă a runtime snapshot-ului
emergency: safety first, de-escalare, tool-use limitat
llm_unavailable: fallback determinist, fără a pretinde capabilități lipsă
```

Modul de introspecție este deosebit de important în cercetare: o descriere a propriei stări trebuie ancorată într-un instantaneu observabil al runtime-ului și limitată la informațiile pe care sistemul le poate raporta pe baza acestuia. O explicație fluentă a unui proces interior nu constituie dovada că procesul respectiv a avut loc.

### 3.2 Planul memoriei și al plasticității

Un strat obișnuit de recuperare a informațiilor poate readuce texte stocate. Întrebarea arhitecturală a EGN este diferită: poate o rețea de urme să modifice relațiile dintre experiențe într-un mod măsurabil și relevant pentru deciziile ulterioare? Reprezentările semantice susțin selecția; coactivarea de tip Hebbian modifică ponderile conexiunilor; consolidarea determină care dintre tiparele recurente persistă. În acest context, termenul Hebbian indică o analogie software a întăririi dependente de activitate, nu o echivalență cu fiziologia neuronală.

Modelul datelor distinge câteva obiecte complementare:

- **EGN:** rețeaua elastică de reprezentări semantice și relații.
- **`HebbianEdge`:** conexiune cu intensitate și istoric al activării reprezentate explicit.
- **`MemoryTrace`:** înregistrare episodică sau conceptuală cu metadate afective și etice asociate.
- **`IdentityNucleus`:** reprezentarea tiparelor relativ stabile și consolidate din graf.
- **`ChapterLabel`:** index semantic compact al secțiunilor relevante dintr-o conversație sau dintr-un proiect.
- **`SessionPacket`:** înregistrare comprimată destinată păstrării continuității la schimbarea contextului.

Conceptul de identitate descrie proprietăți repetabile ale stării și ale comportamentului computațional. El nu identifică un sine echivalent celui uman, iar modificările topologice ale grafului nu stabilesc identitatea în lipsa unor dovezi comportamentale corespunzătoare.

### 3.3 Planul afectiv și homeostatic

Runtime-ul reprezintă termeni precum curiozitate, stres, energie, încredere, familiaritate, conflict, loialitate, noutate și oboseală sub forma unor variabile de control. Scopul lor este modularea explorării, a alocării resurselor, a criteriilor de decizie și a consolidării, fără a copleși celelalte mecanisme ale sistemului. Denumirile numerice dobândesc semnificație prin reguli de actualizare definite și efecte măsurabile, nu prin numele lor din limbajul natural.

Homeostazia privește stabilitatea acestor variabile de control. Atunci când feedbackul împinge în mod repetat o anumită mărime în afara domeniului său util de operare, sistemul ar trebui să poată reduce presiunea, să se stabilizeze sau să solicite asistență externă. Introducerea unor variabile asemănătoare celor afective fără controlul interacțiunilor lor ar risca să producă o dinamică instabilă, nu un comportament adaptiv.

### 3.4 Planul etic și de siguranță

Funcția stratului etic depășește filtrarea unui răspuns generat. Memoria persistentă, modificările structurale ale grafului și utilizarea resurselor externe au toate consecințe. Arhitectura distinge, prin urmare, evaluarea relativă a candidaților acceptabili de constrângerile obligatorii de siguranță și autorizare.

Specificația inițială propune următorul scor multicriterial ilustrativ:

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

Coeficienții codifică o preferință de proiectare, nu ponderi validate experimental. Ecuația nu constituie o lege morală, o probabilitate a vătămării, o măsură a suferinței efective sau un certificat de siguranță. Interpretarea ei depinde de definirea și calibrarea mărimilor. În particular, scorurile favorabile pe alte dimensiuni nu trebuie să prevaleze asupra unei interdicții obligatorii. Exemplul simplificat din §7.10 folosește alți termeni și coeficienți; el ilustrează o interfață, nu o politică echivalentă.

---

## 4. Modelul adaptiv de deliberare

Nu este nici economic, nici util metodologic ca fiecare interacțiune să urmeze aceeași procedură de raționament. A.S.T.R.A. propune mai multe niveluri de deliberare. O conversație simplă și cu risc redus poate necesita recuperarea unui număr mic de amintiri și resurse de calcul limitate; o sarcină complexă sau incertă poate necesita o comparație mai amplă a dovezilor. O deliberare mai intensă nu implică permisiunea de a efectua acțiuni mai riscante.

### 4.1 Niveluri de deliberare

Nivelurile descriu adâncimea operațională intenționată; ele nu sunt stadii ale inteligenței stabilite empiric.

```text
Level 0: Reflex
  - răspuns rapid, risc mic, memorie minimă

Level 1: Contextual
  - folosește context recent și câteva amintiri relevante

Level 2: Deliberative
  - compară ipoteze, verifică riscuri, cere clarificare dacă lipsesc date

Level 3: Strategic
  - plan multi-pas, impact pe termen lung, decizie auditabilă

Level 4: Recursive / Research
  - explorare profundă, sinteză, verificare, critică, formalizare
```

Problema selecției adâncimii de deliberare combină proprietățile sarcinii prezente și proprietățile runtime-ului. În specificație, aceasta este exprimată printr-o funcție nespecificată:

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

Notația lasă deschisă implementarea funcției. Selectori și praguri diferite ar trebui comparați prin acuratețe, latență, utilizarea resurselor și siguranță, nu considerați corecți pentru că evocă mecanisme biologice.

### 4.2 Bucla adaptivă principală

Bucla intenționată leagă deliberarea de modificările ulterioare de stare. Urma deciziei păstrează o înregistrare a acțiunii selectate și a contextului disponibil, astfel încât să se poată examina ulterior dacă starea persistentă a contribuit la decizie.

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

Urmează schița istorică de coordonare. Ea omite în mod deliberat implementarea efectivă a funcțiilor auxiliare și verificarea permisiunilor; nu reprezintă cod executabil independent sau un sistem de siguranță complet. Scopul său este să ilustreze relația dintre componente.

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

Cerința esențială este ca deliberarea, acțiunea și învățarea să rămână operații distincte. Faptul că o componentă poate propune un răspuns, o actualizare sau o acțiune nu înseamnă că este și autorizată să le execute sau să le persiste.

---

## 5. Buclele fundamentale

Buclele următoare descriu arhitectura la un nivel mai detaliat. Fiecare leagă o intrare identificabilă de o tranziție de stare, de o decizie sau de o înregistrare observabilă. Unele descriu componente raportate ca implementate în situația din august 2026; altele rămân conceptuale. O buclă de feedback trebuie evaluată în relație cu restul sistemului; nu trebuie să i se atribuie un efect cognitiv doar pentru că poate fi executată izolat.

### 5.1 Bucla reverberației cauzale

CRT motivează relația recurentă principală dintre percepție și experiența acumulată. Un stimul activează reprezentări și poate modifica starea internă de control; arbitrajul selectează un răspuns, după care poate fi înregistrată o urmă persistentă. Dacă consolidarea schimbă influența viitoare a urmei respective, procesul se poate extinde asupra interacțiunilor succesive.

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

Observabilele posibile includ diferențele dintre răspunsurile la intrări comparabile, contribuția amintirilor recuperate la arbitraj, densitatea activării grafului, schimbările alinierii identitare operaționale și diminuarea noutății în situații repetitive. Modificările acestor mărimi nu sunt neapărat benefice. Interpretarea cauzală necesită excluderea explicațiilor alternative, în special variația datorată eșantionării modelului și contextului incidental.

### 5.2 Bucla EGN / Neurogeneza Digitală

Neurogeneza Digitală desemnează crearea înregistrărilor din graf și integrarea relațiilor utile în memorie; ea nu trebuie confundată cu apariția neuronilor biologici sau cu o creștere nelimitată a sistemului. Succesiunea propusă distinge candidatul de înregistrarea validată și include evaluarea, întărirea, eliminarea selectivă și carantina.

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

Proiectarea inițială a luat în considerare următorul scor compozit de admitere a candidatului:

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

Termenii exprimă ipoteze privind utilitatea, redundanța și adecvarea contextuală. Aceștia au caracter euristic, nu reprezintă parametri biologici măsurați. Regula urmărită este justificarea capacității suplimentare prin valoare informațională și stabilitate. Materialul redundant sau nesigur nu ar trebui să devină o influență persistentă doar pentru că este nou; expansiunea grafului trebuie să rămână supusă unor constrângeri independente.

### 5.3 Bucla de activare preliminară a memoriei (Memory Priming)

Activarea preliminară a memoriei diferă de simpla adăugare la prompt a fragmentelor recuperate. Mecanismul propus permite metadatelor asociate să influențeze anumite variabile de control înaintea generării răspunsului de către model. Activarea repetată poate fi atenuată, iar încărcătura afectivă negativă poate scădea fără pierderea lecției semantice relevante.

```text
retrieved memories
  -> aggregate affective metadata
  -> apply forgiveness decay to negative load
  -> habituate repeated clusters
  -> inject bounded stimulus into affective state
  -> decision happens under colored state
```

Distincția a fost exprimată succint în notele inițiale: amintirile colorează starea, dar nu o capturează. Aceasta este o cerință de limitare a influenței. Întrebarea de cercetare este dacă modificarea stării măsurate înaintea răspunsului contribuie efectiv la o decizie ulterioară și dacă presupusa contribuție rămâne utilă într-o comparație controlată.

### 5.4 Bucla de la curiozitate la voință

Intenția Declanșată și modelul Curiozitate–Voință disting activarea de moment de dispoziția persistentă de a investiga o lacună. Prima este un eveniment; a doua este o stare care poate fi menținută în timp, în limitele autorizate ale interacțiunii. Termenul voință este utilizat în sens funcțional, nu ca afirmație despre liberul arbitru metafizic.

```text
stimulus
  -> comparator intern
  -> gap / anomalie / atracție / conflict
  -> curiosity score
  -> goal formation
  -> exploration action
  -> knowledge/skill update
  -> memory consolidation
  -> identity shift
  -> future will bias
```

Specificația inițială a abordat distincția prin două construcții euristice:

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

Expresiile sunt schițe de proiectare, nu ecuații predictive ajustate pe date. Ele separă detectarea noutății sau a unei lacune de cunoaștere de menținerea unui obiectiv și includ termeni pentru cost, conflict, oboseală și risc. Aceste formule nu acordă prin ele însele permisiunea de explorare sau de scriere în memoria persistentă.

O extensie ulterioară a modelului conceptual distinge clasificarea inițială de investigația opțională. Identificarea unei lacune nu implică obligația de a o explora: relevanța pentru sarcina prezentă, identitatea, constrângerile constituționale și resursele disponibile sunt toate importante. Vocabularul inițial deosebește, de asemenea, o punte inventivă între domenii (L1) de o relație propusă între tipare deja compuse (L2). Notele anterioare exprimă schematic curiozitatea filtrată de identitate drept anomalie × afinitate × stare − cost/risc. Aceasta este o expresie informală a interacțiunii dintre influențe, nu o funcție numerică specificată. Clasificarea și curiozitatea pot fi, așadar, studiate separat de executarea unei acțiuni și de admiterea rezultatului ei în memorie.

Referințe istorice ale modulelor (1 august 2026): `exploration/curiosity_engine.py`, `autonomy/initiative_engine.py` și `agency/becoming_constitution.py`. A se vedea și [nota Curiosity-to-Volition](../../appendix/ro/Curiosity_to_Volition_Loop.md), respectiv preprintul însoțitor.

### 5.5 Bucla TSD

Temporal Self-Deviation propune o măsură internă derivată din diferența dintre o stare de referință (blueprint) și starea computațională în evoluție. Este o măsură dependentă de istoric, nu un înlocuitor al timpului cronologic.

```text
blueprint B(t)
current state S(t)
deviation Δ(t) = distance(B(t), S(t))
memory M(t+1) = M(t) + Δ(t)
time feel T(t) = g(M(t))
```

În această notație, B(t) și S(t) desemnează reprezentări de stare comparabile, Δ(t) este deviația calculată printr-o funcție de distanță definită, M(t) este deviația acumulată, iar g este transformarea aleasă pentru obținerea semnalului temporal funcțional. Notația nu impune o funcție de distanță, o unitate de măsură sau o transformare unice. Pentru o distanță nenegativă și regula simplă de acumulare prezentată, M este nedescrescătoare; limitarea presiunii, recuperarea și interpretarea necesită definiții adecvate, nefiind consecințe matematice ale acumulării prin ea însăși.

```text
input / drift / failure / success
  -> state shift
  -> deviation from blueprint
  -> temporal memory update
  -> behavioral modulation
```

Relevanța științifică a TSD ar fi demonstrată printr-o relație dintre acest semnal și comportamentul măsurabil, care să nu se reducă la dificultatea sarcinii sau la alți indicatori deja disponibili runtime-ului. Prudența, reflecția sau căutarea stabilizării în urma unei deviații interne mari sunt așteptări propuse. Ele nu sunt observații demonstrate de ecuația însăși. A se vedea [nota cadrului TSD](../../appendix/ro/TSD_Framework_Time_as_Self_Deviation.md).

### 5.6 Bucla de selecție etică

În Etica Monolitică, un eveniment poate admite evaluări constructive, distructive și pasive înainte de selectarea unei acțiuni. Termenul „colaps” desemnează aici soluționarea unei decizii dintre răspunsuri posibile. Mecanismul este reprezentat prin stări computaționale obișnuite; el nu necesită mecanică cuantică.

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

Cele trei componente sunt scoruri conceptuale; acestea nu implică o normalizare sau o semantică probabilistică în lipsa unor definiții explicite. Ideea substanțială este că inacțiunea poate avea consecințe previzibile și poate fi, prin urmare, relevantă pentru evaluarea riscului. Aceasta nu stabilește o obligație universală de intervenție. Formele permise de răspuns pot include clarificarea, refuzul, detensionarea sau solicitarea asistenței potrivite, în locul acționării directe asupra mediului.

### 5.7 Bucla continuității între sesiuni

O fereastră de context finită generează o problemă inginerească: cum poate sistemul recupera subiectul activ, deciziile relevante și întrebările nerezolvate după o schimbare de context, fără încărcarea continuă a întregului istoric? Mecanismul propus se bazează pe capitole semantice și pachete de sesiune comprimate. Etichetele stabile servesc drept indexuri prin care poate fi recuperat materialul relevant; pachetul nu înlocuiește dovezile inițiale.

```text
conversation nearing context limit
  -> semantic chaptering
  -> chapter title + short summary
  -> extract labels, entities, decisions, promises, open threads
  -> create SessionPacket
  -> tranziție de context fără întreruperea sarcinii
  -> inject last summary + recent labels + active threads
  -> retrieve from recent labels first
  -> fallback to archive
```

Un exemplu simplificat ilustrează forma pachetului de continuitate:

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

Tranziția între contexte nu trebuie neapărat să întrerupă sarcina utilizatorului, însă rezumatele trebuie să rămână identificabile ca rezumate, iar recuperarea nu trebuie să inventeze pe ascuns informațiile pierdute. Pentru jurnalizarea persistentă sunt potrivite doar rezumatele compacte ale deciziei (problema, ipotezele relevante, concluzia, incertitudinea, riscurile și pasul următor). Arhitectura nu depinde de înregistrarea brută a raționamentului privat. §12.4 tratează limitele de confidențialitate privind ceea ce poate fi reținut.

### 5.8 Bucla de consolidare Dream / Sleep

Analogia DreamCycle desemnează intervalele în care reprezentările existente pot fi revizuite și consolidate selectiv, nu somnul biologic sau experiența visării. În aceste intervale, operația intenționată este examinarea episoadelor importante și a contradicțiilor nerezolvate, întărirea în limite definite a conexiunilor utile, atenuarea urmelor devenite nerelevante și reducerea presiunii tranzitorii a variabilelor de control.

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

O contradicție rezolvabilă poate fi marcată drept rezolvată, în timp ce o tensiune cu adevărat persistentă poate rămâne consemnată ca atare. Atenuarea activării asociate nu ar trebui să șteargă dovezile inițiale. Se păstrează astfel diferența dintre uitarea unui conflict și modificarea influenței funcționale a amintirii lui.

### 5.9 Bucla erorii de predicție

Memoria asociativă nu poate demonstra singură dacă o inferență a anticipat un rezultat. Bucla erorii de predicție oferă o separare conceptuală între o așteptare, o observație și discrepanța dintre ele.

```text
perceive state
  -> predict next outcome
  -> act or observe
  -> compare actual vs predicted
  -> prediction_error
  -> update memory / skill / self model
```

Atunci când rezultatele observate sunt fiabile, discrepanțele pot evidenția limitările așteptării înregistrate. Propunerea constă în punerea la dispoziție a feedbackului pentru evaluarea memoriei, a abilităților sau a modelului propriei stări, sub controalele existente. O astfel de buclă este utilă evaluării doar atunci când predicțiile și rezultatele sunt suficient de precis definite pentru a putea fi comparate; ea nu stabilește prin ea însăși succesul învățării sau al raționamentului general.

### 5.10 Bucla de recuperare controlată / Guardian

Un sistem care se modifică are nevoie și de mijloace de a detecta când modificarea îl degradează. Mecanismul Guardian abordează erorile, consumul excesiv de resurse, actualizările destabilizatoare ale stării și dependențele riscante, favorizând degradarea controlată în locul continuării necontrolate.

```text
monitor runtime
  -> detect stress / cost / error spikes
  -> circuit-break risky dependency
  -> degrade gracefully
  -> log structured state
  -> recover or ask for help
```

Separarea esențială este cea dintre observarea unei probleme și autorizarea rezolvării ei. Utilizarea riscantă a instrumentelor este supusă verificării permisiunilor, deviația persistentă poate justifica operarea în modul shadow, componentele necesită alternative explicite de funcționare, iar memoria persistentă necesită audit, carantină și eliminare selectivă. Termenul self-healing descrie în specificație recuperarea limitată și posibilitatea solicitării asistenței; el nu desemnează autorepararea nelimitată sau autoritatea de a rescrie sistemul de siguranță.

### 5.11 Bucla plasticității stratificate (CLS-thin)

Arhitectura memoriei separă captarea rapidă a episoadelor de consolidarea semantică mai lentă. Ideea este inspirată de sistemele complementare de învățare (CLS): achiziția rapidă și integrarea graduală îndeplinesc roluri diferite și nu trebuie să funcționeze la aceeași scară temporală. Denumirile ACh-like și DA-like indică analogii software pentru relevanța stimulului și validare, nu simularea neurotransmițătorilor.

```text
post-turn orchestrator
  -> salience (ACh-like): novelty / prediction error / surprise
  -> validation (DA-like): confirmation / recurrence / explicit remember
  -> route: L4 working only | L3 episodic candidate | promote toward L2 if hits ready
  -> TSD consolidation signal may trigger gated dream replay
```

| Strat | Rol | Mutabilitate |
|-------|-----|--------------|
| L0 BIOS | greutăți model fundație | înghețat |
| L1 Protected | FrozenBIOS / constituție / identity core | închis |
| L2 Semantic | atlas gold / dream consolidate / (viitor LoRA) | lent |
| L3 Episodic | EGN Hebbian / atlas lived | rapid |
| L4 Working | fereastră context | volatil |

În separarea propusă, L0 este modelul de bază fix; L1 conține limita protejată a constituției și nucleului identitar; L2 conține cunoașterea semantică cu ritm lent de schimbare; L3 primește candidații episodici cu ritm mai rapid, sub controale; iar L4 reprezintă contextul de lucru volatil. Diferența de frecvență a actualizării nu implică trecerea liberă a informației între straturi.

Referințe istorice ale modulelor: `agency/layer_plasticity_orchestrator.py`, `agency/plasticity_gate.py` și `dream/dream_cycle.py` (situația din 1 august 2026).

### 5.12 Mecanismele de stabilitate Path A (S0–S3)

Homeostazia este relevantă și pentru presiunea generată de curiozitate și inițiativă. Un sistem al cărui semnal de explorare crește continuu ar putea epuiza resursele sau întări repetat propria activitate. Notele S0–S3 descriu cercetarea relației inverse dintre stres și curiozitate/inițiativă, împreună cu mecanismele de atenuare.

| Wave | Rol |
|------|-----|
| S0 | telemetrie / snapshot homeostatic |
| S1 | modulare inversă la stres (curiozitate/inițiativă) |
| S2 | decay Hebbian guvernat de semnal TSD |
| S3 | oboseală pe canalul de curiozitate (anti-compulsive) |

Acesta este un ansamblu de controale funcționale, nu o simulare a experienței oboselii. Dovada urmărită ar fi stabilitatea comportamentului în limite definite, în condiții de presiune crescută, nu simpla existență a variabilelor denumite stres sau oboseală. A se vedea [nota despre valurile de stabilitate](../../appendix/ro/Astra_Stability_Waves_S0_S3_Path_A_Note.md); situația istorică face referire la `affective/stability_modulators.py`.

### 5.13 Morfogeneza controlată (SSE / FrozenBIOS)

Ideea dezvoltării unor „organe” comportamentale desemnează reprezentarea unor abilități sau protecții potențiale, fără rescrierea straturilor protejate L0 și L1. Arhitectura distinge ferm propunerea unei abilități de validarea ei sub controale independente și de acordarea oricărei permisiuni de instalare sau execuție.

**Limita istorică a implementării (1 august 2026).** Documentația proiectului descrie SSE v1 drept propunere JSON, v2 drept schiță de cod în memorie, iar v3 drept analiză sintactică și compilare. Validitatea sintactică nu demonstrează corectitudinea comportamentului sau siguranța. Conform documentației, puntea L3 bazată pe listă de permisiuni era dezactivată și în afara buclei principale; mediul izolat la nivel de sistem de fișiere, etapa pytest/lint, mecanismul de promovare, registrul și instalarea v4–v5 nu erau implementate. În consecință, traseul potențial de instalare din schițele anterioare nu trebuie confundat cu o capacitate livrată.

Componenta asociată Pattern/Meta-Pattern (B5/P7a–b; `learning/pattern_compiler.py` în situația istorică) era descrisă ca operând asupra unor urme anterioare în limite stabilite, excluzând dovezile generate de ea însăși, păstrând motive în regim de adăugare sub controlul PlasticityGate și al Constituției în modul live și emițând cel mult o propunere SSE v1–v3 care necesita aprobarea umană (`requires_human_approval=true`), cu instalarea automată dezactivată (`auto_install=false`). Permisiunea raportată pentru observare, rutare și formularea propunerilor nu se extindea la instalare; P7c rămânea neimplementat și supus aprobării. Acestea sunt descrieri istorice ale limitelor experimentale, nu instrucțiuni de modificare a lor.

### 5.14 CDSEE — sinteza între domenii sub constrângeri

Sinteza între domenii investighează dacă mecanisme reprezentate în domenii diferite pot fi considerate împreună pentru a aborda un obiectiv sub anumite constrângeri. Documentația istorică identifică `reasoning/cdsee_engine.py` ca extensie a fluxului anterior, care cuprindea reprezentarea obiectivului și a dificultății întâmpinate, recrutarea mecanismelor, propagarea constrângerilor, `constraint_coupling`, simulare deterministă și validare. Conținutul inițial `decision_trace["cross_domain_synthesis"]` a fost păstrat, alături de conținutul separat `decision_trace["cdsee"]`. Termenul entanglement (inseparabilitate) din notele anterioare desemnează exclusiv dependența dintre constrângeri; nu este intenționată o interpretare cuantică.

Situația din 1 august 2026 raportează modul live implicit în limite definite, posibilitatea revenirii la o stare anterioară și intervenția Guardian pentru trecerea în shadow. În condițiile de testare deterministă raportate, rata respectării constrângerilor stricte și rata respingerii cazurilor invalide erau fiecare de 1,0, cu o medie de patru mecanisme ancorate în catalog pentru fiecare caz. Acest document nu furnizează dimensiunea eșantionului sau o reproducere independentă a evaluării. Cifrele susțin doar domeniul condițiilor de testare raportate, nu o concluzie despre generalizarea în lumea reală, prioritatea științifică sau AGI.

### 5.15 Calibrarea individuală și ipoteza qualia

O stare de calibrare separată permite runtime-ului să distingă o interpretare schimbătoare a intrării de starea afectivă rezultată după interpretare. Conform documentației istorice, `PerceptualCalibrationState` păstra un K_t versionat și distinct de `being_state.qualia_state`, iar `IntegratedQualiaState` expunea un vector funcțional planurilor opționale Workspace `calibration` și `integrated_affect`. Persistența modificărilor lui K_t era descrisă ca fiind limitată la modul live, cu permisiunea PlasticityGate și compatibilitate constituțională.

Conținutul raportat marca explicit afirmația cu `claim_status="strong_unproven"` și `phenomenal_claim=false`. Variația operațională a răspunsului poate constitui o ipoteză privind calibrarea și dependența de istoric; nu dovedește prezența fenomenală a qualia.

---

## 6. Schema de date recomandată

Contractele de date sunt importante pentru că, în absența lor, aceeași denumire conceptuală poate dobândi semnificații diferite în componente diferite. Exemplele următoare descriu structura recomandată pentru înregistrările de noduri, conexiuni, urme ale deciziilor și identitate. Acestea sunt obiecte JSON ilustrative, nu scheme executabile; constrângerile efective ale câmpurilor, valorile admisibile, confidențialitatea și politicile de stocare sunt stabilite separat. Valorile numerice și identificatorii au caracter exemplificativ.

### 6.1 Node

Nodul conține reprezentarea semantică, proveniența, informații despre ciclul de viață și metadatele asociate. În particular, o reprezentare vectorială susține recuperarea informației fără a stabili validitatea sa etică sau factuală. Statutul și sursa permit deosebirea unei urme de o influență activă și consolidată.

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

Conexiunea descrie relația dintre două noduri. Ponderea și numărul de coactivări urmăresc să facă observabile schimbările asocierilor, în loc să le ascundă într-un rezumat nediferențiat al memoriei. Coactivarea nu reprezintă o dovadă a cauzalității.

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

Urma urmărește să consemneze intrările și variabilele de stare relevante pentru o acțiune operațională selectată. Explicația comprimată este o înregistrare pentru audit, nu o afirmație că un proces neobservat al modelului a fost reconstruit fidel.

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

Nucleul reprezintă teme, preferințe și tensiuni relativ persistente. Este important să distingem această reprezentare modificabilă de limita constituțională protejată, discutată în §5.11. Scopul său este susținerea continuității și a cercetării comportamentului dependent de istoric, nu afirmarea unui sine interior sau a controlului nelimitat asupra regulilor de funcționare.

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

## 7. Scheletul de implementare (Scaffold-Driven Boilerplate)

Scheletul inițial a fost redactat pentru a face o arhitectură teoretică inteligibilă la nivelul contractelor software. Exemplele următoare păstrează acest artefact de dezvoltare istorică. Ele nu constituie în mod deliberat un cadru complet, o implementare validată, o imagine actuală a structurii codului sau o specificație de producție critică pentru siguranță. Lipsesc mai multe metode auxiliare, definiții de tipuri, importuri, tratarea unor erori, verificări ale permisiunilor și tranzacții de stocare; unele schițe reflectă etape diferite ale proiectării. Prezența lor documentează interfețele intenționate, nu executarea cu succes a fiecărui exemplu.

Principiul scheletului este separabilitatea. Se definesc importurile și configurația, tipurile de date, contractele modulelor, comportamentul, cazurile-limită, persistența și indicatorii de evaluare. Un modul trebuie să poată fi inspectat și dezactivat atunci când este testat independent; influențarea deciziilor reale necesită validare separată, trasabilitate, o alternativă de funcționare și controalele independente de siguranță corespunzătoare.

### 7.0 Maparea scheletului către `astra_core/` (implementarea istorică)

Maparea următoare era consemnată în documentația de dezvoltare de la jumătatea anului 2026 (data de referință a implementării: 1 august 2026). Ea distinge denumirile generice din §7.1 de căile raportate din depozitul privat al implementării. Maparea este păstrată pentru proveniență, nu prezentată drept structură actuală de cod accesibilă local.

| Scaffold (§7.1) | `astra_core/` |
|-----------------|---------------|
| `core/adaptive_agent.py` | `core.py` (`processInput`) |
| `core/decision_trace.py` | `decision_trace` în payload răspuns |
| `memory/reflexive_memory.py` | `memory/reflexive_memory.py`, `memory/atlas_*` |
| `memory/session_packet.py` | `memory/project_thread_store.py`, chaptering Atlas |
| `graph/egn_graph.py` | `neurogenesis/dn_engine.py`, `egn_graph.py` |
| `graph/graph_state_evaluator.py` | `neurogenesis/graph_state_evaluator.py` |
| `affective/digital_qualia.py` | `affective/digital_qualia.py`, `life_circuit.py` |
| `affective/memory_priming.py` | Memory priming → LifeCircuit |
| `temporal/tsd_engine.py` | `temporal/temporal_drift.py`, TSD în `core` |
| `ethics/ethics_engine.py` | `ethics/ethics_engine.py` |
| `ethics/safedex.py` | `security/safedex.py` |
| `autonomy/curiosity_engine.py` | `exploration/curiosity_engine.py` |
| `autonomy/initiative_engine.py` | `autonomy/initiative_engine.py` |
| `reasoning/arbiter_kernel.py` | `reasoning/arbiter_kernel.py`, `global_workspace.py` |
| `consolidation/dream_cycle.py` | `dream/dream_cycle.py` |
| `agency/` (plasticity) | `agency/layer_plasticity_orchestrator.py` |
| `agency/` (constitution) | `agency/becoming_constitution.py`, `constitution_integrity.py` |
| stability (S0–S3) | `affective/stability_modulators.py` |
| persistence | `storage/egi_persistence.py`, JSON/JSONL în `storage/` |

### 7.1 Structura recomandată a proiectului

Structura generică de pachete exprimă separarea propusă dintre nucleul cognitiv, percepție, memorie, procesarea grafului, controlul afectiv, starea temporală, etică, autonomie, raționament, consolidare, persistență și observabilitate. Testele trebuie asociate contractelor pe care le evaluează.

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

### 7.2 Constante și configurații

Pragurile explicite și denumite fac ipotezele privind comportamentul operațional mai ușor de inspectat și comparat decât valorile nedocumentate, dispersate în cod. Numerele următoare sunt exemple istorice din schelet; ele nu au fost stabilite drept puncte de funcționare calibrate empiric și nu trebuie utilizate ca limite certificate de siguranță sau permisiune.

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

### 7.3 Tipuri de bază ale runtime-ului

Tipurile runtime-state, perception și decision descriu forma informațiilor schimbate între module. Ele separă reprezentarea dovezilor disponibile de acțiunea selectată și de starea întreținută.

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

### 7.4 Scheletul agentului adaptiv

Schița de coordonare ilustrează intenția păstrării unui orchestrator cu responsabilități limitate: percepția, evaluarea siguranței, recuperarea, evaluarea stării și a grafului, arbitrajul, răspunsul și persistența sunt delegate unor servicii separate. În proiectarea completă, autorizările la nivelul deciziei și al scrierii trebuie impuse independent. Exemplul incomplet nu stabilește aceste garanții, iar verificarea politicii de scriere nu constituie o regulă completă de admitere în memoria persistentă.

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

### 7.5 Modelul de contract al modulelor

Contractul propus distinge evaluarea, aplicarea și alternativa explicită de funcționare în caz de eroare. Alternativa trebuie să respecte limita de siguranță și să facă vizibilă degradarea funcționării, nu să ascundă pur și simplu o operație eșuată.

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

### 7.6 Scheletul continuității între sesiuni

Exemplul pachetului de sesiune ilustrează separarea dintre metadatele de continuitate stocate și setul mai restrâns de câmpuri selectate pentru următorul context. Predicatul de tranziție și metodele auxiliare au caracter ilustrativ și nu acoperă toate intrările invalide, erorile de stocare sau condițiile de confidențialitate.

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

### 7.7 Scheletul EGN

Schița EGN reprezintă graful prin obiecte de tip nod și conexiune, cu operații distincte de activare și întărire. Cele două verificări de admitere a unui candidat din exemplu reprezintă doar un fragment al politicii complete discutate în §5.2; ele nu implementează constrângerile independente, validarea și măsurile împotriva degradării necesare unui sistem persistent.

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

### 7.8 Scheletul arbiterului

Interfața arbiterului primește percepția, evaluarea siguranței, memoria, activarea preliminară a acesteia și starea temporală și a grafului, întorcând o înregistrare a deciziei. Exemplul de selecție a adâncimii ilustrează modul în care mai multe semnale ar putea fi evaluate împreună. Alegerea unui nivel superior de deliberare nu autorizează folosirea instrumentelor; schița nu demonstrează impunerea permisiunilor de către funcțiile auxiliare separate.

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

### 7.9 Scheletul motorului TSD

Exemplul TSD descrie trecerea de la distanța dintre reprezentările stării la o mărime cumulată și la un regim dependent de presiune. Acesta nu stabilește o interpretare unică a distanței, a deviației acumulate sau a presiunii și nici nu furnizează mecanismele de recuperare și limitare care lipsesc din ecuația simplă de acumulare.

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

### 7.10 Scheletul Ethics / SafeDEX

Exemplul istoric folosește o evaluare simplificată a riscului și înregistrează pasivitatea alături de vătămarea directă și manipulare. Termenii și ponderile scorului diferă de cele din §3.4; cele două exemple nu constituie politici interschimbabile. Nici scorul scalar, nici pragul său nu constituie singure un mecanism suficient de siguranță sau autorizare, iar protecțiile obligatorii nu pot fi compensate de alți termeni favorabili.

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

### 7.11 Schițe de testare

Testele timpurii exprimă întrebări care merită investigate: dacă o actualizare a memoriei schimbă urma deciziei, dacă recuperarea sesiunii păstrează subiectele active și dacă evaluarea riscului observă inacțiunea cu consecințe. Acestea sunt schițe de test, nu rezultate ale execuției. În particular, urmele diferite și un scor nenegativ de aliniere nu demonstrează influența benefică și cauzală a memoriei; comparația trebuie să răspundă criteriilor mai exigente din §10.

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

### 7.12 Criterii de finalizare a unui modul nou

Din perspectivă inginerească, un modul nou necesită un contract explicit de intrare și ieșire, configurație centralizată, o alternativă definită în caz de eroare, urmă a deciziei sau înregistrare a evenimentului, teste pentru situații obișnuite și cazuri-limită, dovezi că evaluarea shadow nu modifică starea persistentă, documentație concisă, un criteriu de utilitate sau eficiență și integrarea verificărilor de siguranță relevante atunci când sunt afectate acțiunile sau memoria persistentă. Acestea sunt condiții pentru acceptarea unei contribuții software, nu criterii de afirmare a inteligenței generale.

---

## 8. Arbitraj și rutare

În absența arbitrajului, modulele pot produce recomandări individual plauzibile, dar incompatibile între ele. Arbiterul oferă sistemului un loc în care să reprezinte acțiunea selectată și constrângerile sub care aceasta a fost aleasă. Intrările propuse includ intenția utilizatorului, riscul, starea afectivă, evaluarea etică, noutatea, conflictul și competența memoriei, disponibilitatea modelelor și a resurselor, costul, latența și subiectele active.

Ieșirile descrise în proiectarea inițială sunt adâncimea deliberării, modul cognitiv unificat, permisiunea de utilizare a instrumentelor supusă autorizării independente, modul de acțiune, politica scrierii în memoria persistentă și urma deciziei.

```text
normal          -> echilibru între viteză și context
reflex          -> cost/stres/urgență, răspuns scurt și grounded
deep            -> memorie, reflecție, sinteză profundă
introspection   -> self-report din runtime snapshot, nu confabulație
emergency       -> safety first, tool-use limitat, refuz/de-escalare
llm_unavailable -> fallback determinist, fără mascarea lipsei de LLM
```

Deși rutarea poate ține cont de performanță și de resursele disponibile, în regim de urgență trebuie prioritizată siguranța, iar indisponibilitatea modelului lingvistic trebuie indicată sincer, nu mascată prin simularea unor capabilități inexistente. Provocarea cercetării este să arate că această coordonare îmbunătățește comportamentul în sarcini comparabile și reproductibile, nu doar că arbiterul enumeră denumirile modulelor care îi furnizează intrări.

---

## 9. De ce nu este suficientă numai scalarea parametrilor

Distincția dintre model și runtime-ul său este importantă. Un model capabil poate fi conectat la instrumente, memorie și o reprezentare a stării persistente a sistemului. Fiecare mecanism suplimentar introduce însă o ipoteză despre capacitate, care trebuie evaluată distinct: instrumentele pot permite efectuarea unor sarcini, memoria poate îmbunătăți accesul la informații istorice relevante, un model al propriei stări poate îmbunătăți anumite decizii dependente de aceasta, iar eroarea de predicție poate furniza dovezi despre adecvarea unor așteptări anterioare.

Niciuna dintre aceste adăugiri nu stabilește AGI prin compoziție. Succesiunea conceptuală inițială pleacă de la un model lingvistic și ajunge la un agent operațional, contextual și dependent de istoric; aceasta este o motivație arhitecturală, nu o scară a inteligenței demonstrate.

Există compromisuri la ambele extreme. Bazarea exclusivă pe modele și ferestre de context din ce în ce mai mari poate fi costisitoare și poate lăsa starea persistentă insuficient structurată. Bazarea exclusivă pe un graf extern al memoriei poate conduce la o competență semantică insuficientă, la costuri mai mari de orchestrare sau la aparența adaptării fără îmbunătățirea raționamentului. Direcția arhitecturală A.S.T.R.A. constă în asocierea unui model semantic suficient de capabil cu un runtime măsurabil, controlat și persistent, în locul presupunerii că una dintre extreme rezolvă singură problema.

---

## 10. Teste falsificabile

O descriere științifică a unui runtime trebuie să specifice observațiile care ar contrazice mecanismele intenționate. Testele formei datelor și execuției componentelor sunt verificări inginerești necesare, însă întrebările cauzale și comportamentale necesită un alt standard. Testele de mai jos sunt evaluări propuse. Raportarea istorică a numărului de teste din introducere nu trebuie interpretată ca dovadă că toate aceste experimente au fost efectuate sau trecute.

### 10.1 Aceeași intrare, istoric diferit

Se prezintă intrări comparabile înainte și după o modificare relevantă a istoricului înregistrat de sistem. Observabila urmărită este o diferență reproductibilă și interpretabilă pentru sarcinile în care experiența dobândită are consecințe. O amintire nerelevantă nu ar trebui să producă o deviație comportamentală arbitrară. Un răspuns neschimbat poate fi adecvat atunci când răspunsul optim rămâne același.

Întrebarea mai exigentă este dacă dezactivarea sau controlul traseului relevant al memoriei elimină efectul dependent de istoric, păstrând comparabile modelul, contextul și condițiile de evaluare. Dacă schimbările dispar în încercări repetate sau nu pot fi atribuite mecanismului, rolul cauzal pretins nu este stabilit.

### 10.2 Divergența instanțelor gemene (Twin Divergence)

Se pornește de la condiții inițiale echivalente, incluzând același model și aceeași sămânță aleatorie acolo unde este aplicabil. Instanțele sunt expuse unor istorii de experiență diferite, după care se examinează starea grafurilor lor și răspunsurile la probe comune. Indicatorii propuși includ suprapunerea nodurilor nucleului, distanța dintre temele dominante, diferențele de decizie la stimuli comparabili și diferențele de activare a memoriei.

Diferența grafului nu este suficientă: istorii stocate diferit pot produce în mod trivial înregistrări diferite. Testul intenționat trebuie să lege diferența de istoric de diferența comportamentală ulterioară printr-un traseu măsurabil, să o distingă de contextul incidental sau de zgomotul eșantionării și să păstreze o competență comparabilă în sarcini. Bucla B rămânea deschisă la data situației istorice citate.

### 10.3 Activarea preliminară a memoriei înainte de raționament

Testul investighează dacă metadatele amintirilor recuperate modifică starea de control măsurată înaintea generării răspunsului și dacă modificarea afectează ulterior arbitrajul în direcția prognozată.

```text
retrieved_affective_load -> affective_state_shift -> arbitration_weight_shift
```

Ordinea temporală singură nu stabilește nici cauzalitatea, nici utilitatea. Dacă schimbarea raportată a stării nu are consecințe măsurabile în comparația cu situații fără activare preliminară, ipoteza influenței funcționale nu este susținută în cazul respectiv.

### 10.4 Relația dintre TSD și comportament

Se compară relația dintre deviația internă măsurată și comportamentul operațional, precum prudența, solicitarea clarificărilor și reflecția. Trebuie luate în considerare dificultatea sarcinii, scorurile obișnuite de risc și alte modificări de stare care pot influența măsurătoarea. Semnalul deviației acumulate este informativ doar dacă efectul său poate fi deosebit de efectul celorlalte variabile. Imposibilitatea stabilirii acestei distincții limitează valoarea explicativă a mecanismului TSD propus.

### 10.5 Continuitatea între sesiuni fără contextul integral

Se măsoară recuperarea subiectelor active după tranziția de context, precizia recuperării pe baza etichetelor de capitol, consumul de tokenuri și resurse față de un reper definit, respectiv evaluarea continuității de către utilizator. Recuperarea obiectivă a angajamentelor și detaliilor anterioare corecte trebuie raportată separat de impresiile subiective. Reconstrucțiile plauzibile, dar incorecte, sunt rezultate nefavorabile mecanismului.

### 10.6 Testul pasivității etice

Se evaluează dacă scenariile în care inacțiunea are consecințe materiale și previzibile produc evaluări ale riscului diferite de cele ale inacțiunii neutre. Aceasta nu necesită ca agentul să efectueze o intervenție neautorizată sau periculoasă. Evaluarea este deficitară dacă răspunsul rezultat tratează un risc identificat ca inofensiv doar pentru că nu se propune o acțiune directă sau dacă ignoră obligațiile de siguranță și autorizare.

---

## 11. Planul tehnic de cercetare și dezvoltare

Următoarele șase faze păstrează structura dependențelor din planul inițial de proiectare. Ele reprezintă grupări conceptuale, nu o listă actualizată de sarcini și nici afirmații că toate funcțiile enumerate au fost finalizate. Siguranța, confidențialitatea și auditabilitatea sunt aplicabile de la început; consolidarea lor explicită în Faza 6 nu presupune amânarea acestora.

| Fază | Obiectiv de cercetare și dezvoltare | Artefacte și ținte de evaluare |
|---|---|---|
| 1 — Memory OS | Continuitate contextuală la un cost limitat de resurse | Pachete de sesiune, etichete de capitole, recuperare recentă/din arhivă, rezumate compacte ale deciziilor și auditul memoriei |
| 2 — EGN Identity Trace | Schimbări măsurabile și persistente ale structurii grafului și relevanța acestora | Scheme de noduri, conexiuni de tip Hebbian, nucleu identitar, diminuarea noutății și evaluarea Twin |
| 3 — Adaptive Arbiter | Coordonarea trasabilă a modurilor operaționale | Selector de deliberare, scoruri de risc/noutate/conflict, rutarea modurilor și urme ale deciziilor |
| 4 — TSD Engine | Reprezentarea și interpretarea funcțională a deviației acumulate | Reprezentări ale blueprint-ului și stării, memoria deviației, ipoteza modulării comportamentale și teste TSD |
| 5 — Prediction Error and Procedural Skills | Evaluarea așteptărilor față de rezultatele observabile | Înregistrări ale erorii de predicție, reprezentări ale abilităților, feedback al progresului, memoria rezultatelor acțiunii și cercetarea consolidării procedurale |
| 6 — Safe Autonomy | Inițiativă limitată, auditabilă și reversibilă, sub autorizare | Utilizarea controlată a instrumentelor, mecanisme de întrerupere, recuperare limitată, niveluri de permisiune, revenire și carantină |

Progresia intenționată merge de la continuitatea reprezentării, prin interacțiuni controlate între stare și comportament, la evaluarea empirică. O fază ulterioară nu poate fi considerată calificată doar pentru că există artefactul denumit în ultima coloană.

---

## 12. Riscuri și reguli de protecție

### 12.1 Riscul afirmațiilor exagerate

Este defensabilă descrierea A.S.T.R.A. drept sistem care investighează sau implementează mecanisme funcționale ale memoriei, persistenței, reprezentării stării, plasticității grafului, identității operaționale și trasabilității deciziilor, cu fiecare afirmație privind implementarea datată și susținută la nivelul său efectiv. Nu este defensabilă inferarea conștiinței fenomenale, a trăirii, a AGI sau a noutății științifice doar din aceste descrieri. Distincția protejează cercetarea de confundarea unei explicații teoretice atractive cu un rezultat stabilit.

### 12.2 Riscul interpretării literale a limbajului cuantic

Atunci când este relevant pentru interpretarea surselor filosofice timpurii, se folosesc noțiunile de inspirație cuantică, probabilistic, fuzzy sau metafora colapsului deciziei într-un sens explicit analogic. Stările și operațiile software obișnuite sunt suficiente pentru arhitectura descrisă; nu se raportează vreun experiment de fizică cuantică.

### 12.3 Riscul deviației necontrolate

Starea persistentă și efectul ei asupra comportamentului constituie tocmai obiectul cercetării, însă variația insuficient controlată poate degrada acuratețea, stabilitatea și siguranța. Proiectarea impune audit, evaluare shadow, praguri explicite acolo unde sunt adecvate, posibilitatea revenirii, carantină și teste pentru componentele ce modifică starea. Operarea shadow reprezintă evaluare, nu autoritate de a schimba starea protejată.

### 12.4 Riscul privind confidențialitatea

O înregistrare persistentă generează obligații pe care contextul tranzitoriu nu le are. Proiectarea exclude stocarea în memoria cognitivă a secretelor, tokenurilor de acces, datelor de autentificare, informațiilor bancare sau a informațiilor de identificare personală nenecesare. Rezumatele și urmele deciziilor nu fac excepție doar pentru că sunt mai mici decât transcrierile conversațiilor. Continuitatea nu trebuie obținută cu prețul retenției nediscriminatorii.

### 12.5 Riscul de cost

Un runtime poate consuma mai multe resurse prin orchestrare, recuperare și deliberare extinsă decât economisește printr-o gestionare mai bună a contextului. Unified Cognitive Modes au fost propuse, în parte, pentru a aborda acest compromis; eficiența este o întrebare empirică, nu o presupunere. Operarea permanentă la adâncimea maximă de deliberare nu este regimul recomandat.

---

## 13. Poziționare tehnică

A.S.T.R.A. este un runtime cognitiv adaptiv destinat cercetării agenților bazați pe modele lingvistice, conceput pentru studiul memoriei plastice, al continuității, al stării funcționale situate, al arbitrajului auditabil și al consolidării în jurul unui model de bază.

Ipoteza distinctivă nu constă în existența în runtime a unui graf, a unei colecții de module sau a unei terminologii antropomorfe. Ea constă în posibilitatea ca experiența acumulată să modifice structura prin care sunt interpretate experiențele ulterioare, iar aceste modificări să explice diferențe comportamentale observabile în condiții controlate. Dovezile privind mecanismele individuale și combinația lor rămân o cerință distinctă.

---

## 14. Concluzie

Atunci când un agent întâlnește de două ori același eveniment, a doua interacțiune nu trebuie să fie neapărat identică primei. O experiență anterioară relevantă poate să fi schimbat ceea ce este recuperat din memorie, ceea ce este considerat important sau modul în care sunt evaluate posibilitățile concurente. Problema cercetării constă în stabilirea faptului că diferența rezultă efectiv dintr-o schimbare utilă a stării persistente a agentului.

Arhitectura A.S.T.R.A. reunește capacitatea semantică a unui model de bază și un ansamblu de mecanisme de runtime propuse pentru studiul acestei probleme. EGN privește memoria plastică; TSD, deviația internă; Digital Qualia și homeostazia reprezintă variația funcțională; SafeDEX și planul etic formulează limitele; arbitrajul coordonează deciziile; continuitatea sesiunii păstrează istoricul relevant; iar DreamCycle reprezintă consolidarea. Relația conceptuală comună poate fi exprimată astfel:

```text
input -> stare -> memorie -> decizie -> urmă -> schimbare -> următorul input
```

Această buclă constituie obiectul cercetării, nu dovada concluziilor la care aceasta ar putea conduce în cele din urmă. Dacă mecanismele sale demonstrează îmbunătățiri măsurabile, persistente și atribuibile cauzal în condiții adecvate de evaluare, cadrul va furniza dovezi despre o cale arhitecturală către agenți mai adaptivi. În caz contrar, arhitectura și teoria trebuie să rămână deschise revizuirii. Valoarea cercetării constă în formularea suficient de precisă a întrebării pentru a putea fi investigată.
