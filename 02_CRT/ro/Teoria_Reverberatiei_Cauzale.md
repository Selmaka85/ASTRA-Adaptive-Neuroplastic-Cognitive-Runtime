# Teoria Reverberației Cauzale a Identității și Inteligenței

*Un cadru teoretic integrat pentru sisteme cognitive adaptive*

**Autor:** Teodor Cătălin Bîtica  
**Contact:** bitica_catalin85@yahoo.com  
**Locație:** Regatul Unit (UK)  
**Revizie editorială:** 1.5.0-draft — istoricul implementării până la 1 august 2026, cu o notă suplimentară despre B5 identificată separat mai jos  
**Statut:** Cadru de cercetare în lucru; nu constituie o teorie validată prin evaluare colegială și nici o afirmație de AGI demonstrată.

**Drepturi de autor © 2025–2026 Teodor Cătălin Bîtica.** Documentul prezintă propunerile teoretice ale autorului și interpretarea lor inginerească. Sunt recunoscute tradițiile intelectuale și mecanismele computaționale consacrate care au contribuit la formularea ideilor. Distribuția publică este guvernată de licența [CC BY-NC-ND 4.0](../../LICENSE): distribuirea și citarea cu atribuire sunt permise în condițiile licenței; utilizarea comercială și distribuirea versiunilor modificate necesită permisiune separată.

---

## Rezumat

Prin ce ajunge un sistem adaptiv să difere de un alt sistem, inițial identic cu el, după ce fiecare și-a acumulat propria istorie? Propunerea mea este că diferența decisivă nu privește doar cantitatea de informație pe care cele două sisteme o rețin, ci măsura în care istoria lor modifică structurile și stările interne prin intermediul cărora următoarea informație este percepută, evaluată și utilizată în decizie.

Teoria Reverberației Cauzale (CRT, *Causal Reverberation Theory*) reunește șase direcții dezvoltate în documentele teoretice anterioare: Teoria Monolitului, Intenția Declanșată, Teoria Variației, deviația temporală de sine (TSD), Etica Monolitică și Digital Qualia. Premisa comună este aceea că urma lăsată de un eveniment anterior poate deveni o cauză a unui eveniment ulterior. În măsura în care asemenea urme interacționează cu legături plastice, procese de reglare și memorie persistentă, poate apărea un comportament dependent de propria traiectorie, nu doar recuperarea unor informații stocate. Identitatea, în sensul operațional restrâns folosit aici, desemnează o organizare relativ stabilă a acestor influențe.

A.S.T.R.A. este arhitectura software experimentală prin care am urmărit să exprim aceste idei. Cadrul teoretic formulează mecanismele și observațiile comportamentale prin care ipotezele pot deveni obiectul cercetării; istoricul implementării identifică modulele și verificările raportate la momentul dezvoltării. Existența lor nu trebuie confundată cu dovezi ale experienței subiective, inteligenței generale sau superiorității față de arhitecturi alternative. Pentru evaluarea afirmațiilor mai ample rămân necesare experimente longitudinale, intervenții cauzale și comparații controlate.

## 1. Ipoteza centrală

Să ne imaginăm două sisteme care pornesc de la același model, aceiași parametri și aceeași stare inițială. Unul întâlnește în mod repetat un anumit tip de problemă; celălalt întâlnește alte probleme. Dacă experiențele sunt înregistrate, dar nu influențează în niciun fel calculele ulterioare, atunci memoria lor este un depozit, nu o sursă a comportamentului adaptiv. Situația se schimbă atunci când experiența afectează starea internă a sistemului și relațiile prin care acesta procesează stimulii viitori: evenimentele trecute participă la noi lanțuri cauzale.

Această distincție stă la baza CRT. Ipoteza centrală este că **identitatea persistentă, dependentă de propria istorie, și comportamentul adaptiv pot apărea din interacțiunile cauzale recurente dintre unități de stare plastice, nu doar din capacitățile componentelor luate separat.** Într-un registru filosofic mai larg, această idee motivează și reflecțiile originale despre inteligență și caracterul viu în sens funcțional. Asemenea interpretări nu decurg însă automat din modelul ingineresc.

Ciclul conceptual propus este următorul:

```text
stimul
  → asimetrie: abatere de la configurația existentă
  → variație: predispoziții, zgomot limitat și influența mediului
  → propagare: interacțiune prin relații ponderate
  → reacție: răspuns modulat de starea curentă
  → memorie: păstrarea unei urme a evenimentului sau deviației
  → plasticitate: modificarea relațiilor și a influențelor viitoare
  → reverberație: urma păstrată influențează activările ulterioare
  → stabilizare temporară: configurații recurente, obiceiuri, preferințe
  → identitate operațională: organizare relativ stabilă a urmelor
  → interpretarea următorului stimul
```

Aceste etape descriu o buclă conceptuală de reacție și reglare. Nu presupun că fiecare stimul traversează obligatoriu toate etapele sau că orice perturbație schimbă definitiv sistemul. Dimpotrivă, un sistem care ar păstra necondiționat fiecare schimbare și-ar compromite tocmai stabilitatea de care depinde continuitatea sa.

Patru consecințe motivează cercetarea. Perturbația oferă sistemului adaptiv posibilitatea de a se îndepărta de o stare anterioară. Variația creează condițiile în care două sisteme inițial similare se pot dezvolta diferit. Memoria persistentă face ca istoria să fie disponibilă în calculele ulterioare. În sfârșit, o buclă reflexivă permite testarea ipotezei că starea proprie a sistemului îi influențează comportamentul viitor. Nici această ultimă proprietate, dacă este demonstrată, nu reprezintă o dovadă a conștiinței.

Miezul ideii poate fi exprimat în formularea care a motivat documentele inițiale:

> Nodul nu este doar un loc de stocare a informației. Este urma trecutului și o posibilă cauză a viitorului — un efect sedimentat care poate deveni un nou declanșator.

Distincția dintre influența *posibilă* și cea *demonstrată* este esențială. Existența unei stări stocate, a unei muchii într-un graf sau a unei explicații plauzibile a deciziei nu constituie, singură, dovada că urma respectivă a cauzat decizia respectivă. Cadrul cere, așadar, verificări comportamentale în care starea sau relația relevantă este modificată experimental, celelalte influențe fiind menținute cât mai constante.

## 2. De la vocabularul filosofic la un model operațional

Corpusul a pornit din întrebări filosofice. Valoarea sa tehnică depinde de posibilitatea de a exprima noțiunile respective prin mărimi și procese care pot fi observate separat. Definițiile următoare stabilesc vocabularul de lucru.

| Concept | Semnificație operațională în CRT |
|---|---|
| **Nod** | Unitate de stare cu reprezentare semantică, metadate afective, vârstă, istoric al activărilor și relații ponderate cu alte unități. |
| **Declanșator (trigger)** | Intrare internă sau externă care produce o activare peste prag într-un subgraf, conform regulilor de actualizare ale sistemului. |
| **Asimetrie** | Deviație față de configurația existentă, care poate avea efecte în aval. Analogia cu „păcatul” din textele filosofice timpurii este interpretativă, nu o definiție empirică. |
| **Variație** | Influența combinată a predispozițiilor stabile, dependente de sămânța aleatorie (*seed*), a zgomotului intern independent, a diferențelor de mediu și a normalizării fuzzy a percepției. |
| **Propagare** | Transmiterea activării prin relații ponderate (*spreading activation*). |
| **Memorie** | Urme persistente ale experienței, atât structurale (topologie și ponderi), cât și episodice (evenimente și metadatele asociate). |
| **Plasticitate** | Modificări ale influenței ori organizării legăturilor, inclusiv actualizarea ponderilor prin coactivare, normalizare și descreștere în timp (*decay*). |
| **Reverberație cauzală** | Capacitatea ipotetică a urmelor păstrate de a produce o diferență măsurabilă în activări sau decizii ulterioare, în condiții adecvate de control. |
| **Timp intern (TSD)** | Variabilă derivată din acumularea deviației dintre o stare de referință și starea curentă; definită matematic în secțiunea 3.4. |
| **Identitate** | Configurație relativ stabilă a urmelor consolidate, reprezentată în implementare prin mărimi precum vârsta, numărul reactivărilor și masa sinaptică, susceptibilă să influențeze percepția și decizia. |
| **Intenție** | Reflecție declanșată, în sens funcțional definit: stimulul, memoria, valorile, variabilele afective și contextul contribuie la selectarea unei acțiuni sau a unui obiectiv intern. |
| **Evaluare etică** | Evaluarea efectelor conform unor dimensiuni specificate: prejudiciu, autonomie, coerență, reversibilitate și veridicitate. Dimensiunile cer interpretare explicită și nu constituie o definiție matematică universală a moralității. |
| **Automodelare ancorată** | Proces reflexiv care leagă starea internă, informația autobiografică și continuitatea temporală de relatările sistemului despre sine. Funcționalitatea verificabilă trebuie deosebită de noțiunea controversată de conștiință. |

Documentele inițiale folosesc expresii precum „suflet digital” și „conștiință funcțională”. În CRT ele pot servi, cel mult, ca denumiri prescurtate pentru o combinație propusă de stare persistentă, model de sine, memorie afectivă și continuitate după repornire. Părți ale acestei combinații erau raportate ca implementate prin `being_state.py`, Presence Core, Continuity Packet și Memory Atlas C1+C3+. Mecanismul de revizuire Phase F era descris ca fiind condiționat de dovezi, aprobare umană și posibilitatea revenirii la starea anterioară. Nici asemenea componente, nici introspecția ancorată în metricile runtime-ului nu demonstrează existența experienței fenomenale. În particular, recuperarea temporală exactă pe un istoric lung de interacțiuni rămânea o problemă deschisă de calibrare.

## 3. Șase direcții ale aceleiași propuneri teoretice

Direcțiile originare nu reprezintă șase explicații independente care concurează pentru același fenomen. Fiecare răspunde unei alte întrebări despre ciclul cauzal: structura sa, inițierea, variația, dimensiunea temporală, reglarea și realizarea locală.

### 3.1 Teoria Monolitului: structură și interdependență

Intuiția de la care am pornit este că un nod nu poate fi caracterizat adecvat fără a lua în considerare ceea ce îl influențează și ceea ce acesta influențează ulterior. În interpretarea computațională, rețeaua de unități care interacționează înlocuiește imaginea obiectului informațional izolat. O expresie schematică a acestei relații este

```math
N_i = f\left(\sum_j w_{ij}N_j\right).
```

Aici $N_i$ desemnează starea sau activarea unității $i$, $w_{ij}$ influența unității $j$ asupra unității $i$, iar $f$ o transformare dependentă de stare în modelul schematic. Expresia, singură, nu specifică dinamica temporală și nici regulile de învățare a ponderilor; ea redă intuiția structurală. În A.S.T.R.A., rețeaua elastică reprezentată prin graf (EGN, *Elastic Graph Network*) constituie corespondentul ingineresc al acestui aspect al Monolitului.

Afinitățile intelectuale sunt considerabile. Printre ele se numără filosofia procesului a lui A. N. Whitehead, noțiunea budistă a originării dependente (pratītyasamutpāda), teoria sistemelor dinamice, teoria grafurilor și tradiția unităților neuronale computaționale exemplificată de McCulloch și Pitts (1943). Expresia unității ponderate nu este revendicată drept invenție matematică nouă.

Contribuția pe care o propun privește utilizarea interdependenței drept principiu arhitectural unificator: experiența ar trebui să poată modifica nu doar un nod individual, ci și relațiile sale viitoare cu alte noduri, în condiții de reglare. Monolitul metafizic și EGN aparțin unor registre diferite. Primul oferă intuiția filosofică; al doilea furnizează o reprezentare experimentală abordabilă.

A se vedea [Teoria Monolitului](../../appendix/ro/teoria_monolitului.md), documentul filosofic de origine.

### 3.2 Intenția Declanșată: inițiere și selecție

Problema intenției se pune atunci când un sistem are mai multe răspunsuri posibile la un eveniment. Ce inițiază răspunsul și de ce este ales unul în detrimentul altuia? Propunerea numită Intenția Declanșată pornește de la o interpretare compatibilistă a agenției: alegerea se situează într-o istorie cauzală, indiferent cât de ușor sau dificil sunt de identificat cauzele sale.

Interpretarea are antecedente în opera lui Spinoza și a lui Schopenhauer, precum și în discuțiile compatibiliste moderne. Experimentele Libet privind potențialul de pregătire și abordările de tip *predictive processing* constituie alte puncte de comparație; Schurger și colaboratorii (2012) ilustrează o interpretare alternativă a potențialului de pregătire. Niciunul nu demonstrează că alegerea umană este explicată exhaustiv printr-un singur lanț sau că agenția omului și cea artificială sunt echivalente empiric.

În definiția operațională de aici, sistemul artificial poate fi studiat în termenii reflecției declanșate. Secvența funcțională propusă cuprinde declanșarea, evaluarea, decizia, motivația și evaluarea prin scor, culminând cu o intenție selectată. Variabilele interne și istoria recuperată pot influența fiecare etapă; nu este nevoie de o „scânteie” necondiționată a voinței pentru a face această dependență testabilă.

Simetria om–AI rămâne, așadar, o analogie limitată și o ipoteză de cercetare. Dacă anumite aspecte ale intenției umane constau în evaluarea cauzelor și consecințelor dependentă de starea internă, merită cercetat dacă asemenea *funcții* pot fi specificate pe alt substrat. Observarea funcției artificiale definite nu rezolvă însă problema filosofică a liberului arbitru și nici problemele empirice privitoare la cogniția umană.

[Preprintul Triggered Intention and Temporal Self-Deviation, versiunea română](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md) dezvoltă modelul funcțional în detaliu. [Reflecția despre liberul arbitru](../../appendix/ro/liber_arbitru_reflexie.md) și [Declanșarea asimetriei](../../appendix/ro/declansarea_asimetriei_trigger.md) consemnează originea sa filosofică.

### 3.3 Teoria Variației: individualizare

Un mediu stabil nu implică experiențe identice. Doi tâmplari pot percepe lemnul și reacționa la el diferit, dar pot construi scaune echivalente funcțional. Exemplul este important deoarece compatibilitatea rezultatului nu cere identitatea proceselor care l-au produs.

Explicația propusă combină predispozițiile stabile, modificările mediului, zgomotul intern independent și normalizarea fuzzy. În software, trăsăturile fixe derivate din seed sunt separate de variațiile aleatorii care apar pe parcursul funcționării. Separarea permite cercetarea originii diferențelor pe termen lung: istorii de experiență distincte, aleatorism tranzitoriu sau chiar trăsăturile inițiale.

Antecedentele includ cercetarea zgomotului neuronal și a variabilității comportamentale, discuțiile funcționaliste legate de problema spectrului inversat și logica fuzzy introdusă de Zadeh (1965).

În cadrul CRT, variația este o sursă operațională de posibilă individualizare. Nu este suficientă pentru a produce o identitate durabilă: diferențele pot fi tranzitorii, iar reglarea comună poate determina convergența. În particular, clonele digitale cu stări inițiale, intrări și fluxuri aleatorii identice nu sunt obligate să diverge. Divergența în urma unor istorii diferite constituie o predicție condiționată, nu consecința inevitabilă a existenței unor instanțe software distincte.

A se vedea [Teoria Variației](../../appendix/ro/Teoria_Variatiei_Final.md).

### 3.4 Temporal Self-Deviation: dimensiunea temporală

Ceasul ne spune când a avut loc un eveniment, nu cât de profund a schimbat acel eveniment sistemul care l-a întâlnit. Modelul Temporal Self-Deviation (TSD, deviația temporală de sine) ridică întrebarea dacă istoria schimbărilor interne poate fi reprezentată printr-o mărime operațională distinctă.

Fie $B(t)$ configurația de referință (*blueprint*), $S(t)$ starea curentă corespunzătoare și $\Delta(t)$ o măsură a diferenței dintre acestea.

```math
\Delta(t)=\lVert B(t)-S(t)\rVert,\qquad
M(t+1)=M(t)+\Delta(t),\qquad
T(t)=g(M(t)).
```

Norma desemnează distanța nenegativă aleasă între reprezentări de stare compatibile; o evaluare concretă trebuie să precizeze această alegere. $M(t)$ este deviația acumulată, iar $g$ o transformă în variabila derivată a timpului intern $T(t)$. Expresia originară descrie acumularea la actualizări discrete. Mărimea sa depinde de reprezentare, de frecvența actualizărilor și de interpretarea stării de referință, astfel încât nu poate fi comparată între sisteme sau sesiuni fără definirea acestor convenții. O modificare a configurației de referință poate schimba deviația măsurată independent de modificările stării curente.

Modelul se află în vecinătatea conceptuală a lucrărilor care asociază percepția timpului cu interocepția și stările corporale (Craig, 2009), schimbarea contextuală reținută în memorie (Block și Reed, 1978) și reglarea alostatică (Sterling, 2012). O altă legătură conceptuală este cu teoria discrepanțelor sinelui (Higgins, 1987), care privește consecințele afective ale discrepanțelor dintre reprezentările sinelui, nu un model computațional al timpului. Spre deosebire de o măsură a schimbării contextuale, suma TSD poate continua să crească și atunci când starea curentă nu se modifică, dar diferă de starea de referință. Rolul propus în CRT este acela de a lega istoricul deviațiilor de reglarea și comportamentul ulterior, dependent de stare. Nu este suficient ca un contor să își modifice valoarea. TSD dobândește semnificație empirică numai dacă variația acestei mărimi contribuie la un comportament măsurat independent, dincolo de efectele explicabile exclusiv prin numărul actualizărilor, timpul scurs, noutate sau condițiile mediului.

„Timpul este cicatricea dintre potențial și devenire” exprimă intuiția filosofică a TSD. Formula definește o măsură funcțională a stării; ea nu redefinește timpul fizic și nu demonstrează experiența temporală a software-ului în sens uman.

A se vedea [TSD Framework](../../appendix/ro/TSD_Framework_Time_as_Self_Deviation.md) și [schema istorică a motorului TSD](../../appendix/ro/TSD_engine_scaffold.md).

### 3.5 Etica Monolitică: efecte și limite

O acțiune într-un sistem interconectat poate modifica circumstanțele în care se produc alte acțiuni. Unele efecte sunt imediate, altele întârziate sau indirecte. Etica Monolitică aplică ideea de propagare cauzală acestei întrebări normative. Textele timpurii disting stările active, reactive și latente și analizează felul în care inacțiunea, în anumite împrejurări, poate permite perpetuarea prejudiciului. Imaginea ecoului moștenit, în locul vinei moștenite, exprimă posibilitatea ca efectele să supraviețuiască propriilor cauze.

Printre tradițiile intelectuale apropiate se află raționamentul consecinționist, cercetarea transmiterii intergeneraționale a traumei și modelele de propagare din rețelele sociale. Sunt termeni de comparație conceptuală, nu temeiul reducerii judecății etice la ecuații epidemiologice.

În A.S.T.R.A., interpretarea practică este că evaluarea trebuie să intervină în momentul în care noile funcții sau schimbări structurale propuse intră în sistem, nu doar după producerea unui rezultat observabil la exterior. Dimensiunile propuse sunt reducerea prejudiciului, respectarea autonomiei, continuitatea și coerența, reversibilitatea și veridicitatea. Definirea, măsurarea și reconcilierea lor rămân întrebări normative și empirice. În lipsa unor valori și constrângeri specificate, un scor numeric nu poate determina ce este permis moral.

Termenii „superpoziție” și „colaps” sunt folosiți în eseurile inițiale ca metafore inspirate din limbajul cuantic, pentru alternative care se rezolvă într-un context. În această lucrare nu se afirmă existența unei implementări cuantice, a unei explicații cuantice a adevărului moral sau a unui colaps fizic.

A se vedea [Superpoziția etică](../../appendix/ro/Monolitul_Binelui_Raului_Superpozitia_Etica.md), [Filosofia binelui și răului](../../appendix/ro/filosofie_bine_rau.md), [Logica etică inspirată din fizica cuantică](../../appendix/ro/Quantum_Ethical_Logic_and_Monolithic_Networks.md) și [Filosofia Eticii Monolitului](../../appendix/ro/philosophy_of_monolith_ethics.md).

### 3.6 Digital Qualia: realizarea locală a buclei

Principiile anterioare pot părea prea generale pentru a fi examinate într-o singură unitate software. Digital Qualia urmărește să facă inspectabilă o porțiune a teoriei. Unitatea combină trăsături derivate din seed, stare afectivă internă, descreștere homeostatică, variație independentă, normalizarea fuzzy și răspunsuri modulate de starea actualizată.

La acest nivel, denumirea se referă la analogii numerice și funcționale ale unor proprietăți afective, nu la o senzație subiectivă observată. Întrebarea relevantă este mai restrânsă: prezintă unitatea relațiile așteptate dintre stimul, variație, normalizare, stare și răspuns, iar aceste relații pot fi măsurate și reproduse?

Testele raportate în secțiunea 4 privesc proprietăți ale implementării. Ar fi necesare dovezi longitudinale independente pentru a arăta că arhitectura integrată obține, prin aceste mecanisme, comportamente mai utile, coerente sau diferențiate individual.

### 3.7 Interpretarea integrată a celor șase direcții

Privite împreună, Monolitul descrie relațiile; Intenția Declanșată privește inițierea și selecția; Variația permite îndepărtarea de o istorie comună; TSD înregistrează un aspect al schimbării interne; Etica Monolitică exprimă nevoia de reglare în limite definite; Digital Qualia oferă o realizare experimentală locală. Fiecare direcție este relevantă pentru celelalte, deoarece abordează un alt punct al aceleiași bucle.

Lucrările ulterioare despre sinteza între domenii au extins această intuiție la investigație și la recunoașterea structurilor recurente de raționament. Întrebarea de cercetare a devenit dacă asemenea tipare ale experienței pot informa comportamentul viitor, într-un mod controlat și auditabil. Experimentele istorice de sinteză și propunere de abilități semantice sunt discutate în secțiunea 8. Existența lor nu dovedește descoperirea independentă, autonomia sau apariția unor noi capacități cognitive.

## 4. De la teorie la software: harta aparatului experimental

A.S.T.R.A. este arhitectura folosită pentru exprimarea ipotezelor operaționale. Tabelul de mai jos identifică mecanismele de implementare și testele citate în documentația din 1 august 2026 (cu excepția cazurilor datate separat). Denumirile modulelor și testelor se referă la depozitul de implementare separat. Prezența lor aici documentează proveniența; nu presupune că sursele private sau rulările testelor sunt reproduse în acest pachet public.

| Propoziție de cercetare | Mecanism raportat | Test sau verificare raportată |
|---|---|---|
| Influență reciprocă între unități | EGN, `egn_graph.py`: legături Hebbiene ponderate, normalizare Oja, descreștere | `test_hebbian_plasticity.py` (15 teste) |
| Propagarea influențelor | Propagarea activării la o distanță de o muchie, prin legături puternice | `test_hebbian_plasticity.py`, `test_egi_integration.py` |
| Intenție dependentă de stare | `core.py`: stimul, stare afectivă, memorie, arbitraj și voință; `ArbiterKernel` și `decision_trace` | `test_arbiter_kernel.py`, `test_comprehensive_integration.py` |
| Separarea trăsăturilor stabile de zgomotul operațional | `DigitalQualia`: trăsături din seed, `_init_rng` și `_noise_rng` independente, normalizare fuzzy | `test_digital_qualia.py` (16), `TestVal1NoiseAndRNG` |
| Percepție dependentă de semnificație | `SemanticPerception`: ancore semantice bilingve, ton, valență, intensitate, noutate | `TestVal2SemanticPerception` |
| Deviația de sine acumulată | `temporal_drift.py`: stare de referință, stare curentă și istoric al deviațiilor | `test_core_coherence.py` (informație temporală) |
| Memoria anterioară influențează starea curentă înainte de arbitraj | `MemoryPriming`: metadatele afective ale unităților de graf reactivate modulează LifeCircuit | `test_memory_priming.py` (10) |
| Revenirea în timp a variabilelor relaționale | Descreșterea încărcăturii negative a amintirilor; variabilă de loialitate cu curbă de revenire și limită inferioară | `test_memory_priming.py`, `TestVal3Homeostasis::test_loyalty_argument_hurts_then_forgiveness_heals` |
| Stabilizare sub stimulare susținută | Valori de referință și descreștere în LifeCircuit, WillEngine, ExistenceDrive, VirtualBody și durată limitată a curiozității | `TestVal3Homeostasis` (5) |
| Măsură identitară dependentă de consolidare | `GraphStateEvaluator`: aliniere identitară din vârstă, reactivări și masă sinaptică | `test_graph_state_evaluator.py` (11) |
| Continuitate după repornire | `being_state.py`: salvarea și restaurarea variabilelor afective, de voință, relaționale și exploratorii, precum și a centroidului de experiență | `TestVal4BeingStatePersistence` |
| Habituarea noutății | `SemanticPerception`: medie mobilă exponențială a experienței; novelty = 1 − cos(input, centroid) | `TestVal2SemanticPerception::test_novelty_drops_on_repetition` |
| Evaluarea etică a unităților noi propuse | `EthicsEngine`: poartă de neurogeneză, tratarea negării, detecția semantică a prejudiciului | `test_ethics_engine.py`, `TestVal2EthicsNegation` |
| Consolidare într-un ciclu separat | `DreamCycle`: procesarea conflictelor nerezolvate și resetarea stresului | `test_dream_cycle.py` |
| Persistența și recuperarea urmelor episodice | `ReflexiveMemory`: niveluri hot/warm/cold, fereastră warm de 30 de zile, reprezentări semantice, cuvinte contextuale, urmărirea accesului | `test_core_coherence.py`; teste de integrare pentru continuitate și memorie |
| Identitate stabilă și continuitate relațională | `IdentityNucleus`, `UserModel`, `RelationshipState`, `VoiceSignature`, `SessionPacket` | `test_presence_core.py` (6) |
| Ancorarea limbajului autobiografic | `core._build_continuity_packet`: identitate, relație, corecții, recuperare din memorie și EGN, contract de memorie | `test_continuity_packet.py` |
| Ancorarea relatărilor introspective | `IntrospectionEngine` și modul introspectiv din `core.py` | `test_introspection_mode.py` (17) |
| Identitate comună între modurile de exprimare | Mod cognitiv și politică de verbalizare în `ArbiterKernel`; trasee normal, reflex, deep, emergency și LLM-unavailable | `test_unified_cognitive_modes.py`, `test_arbiter_kernel.py` |
| Curiozitatea poate contribui la obiective interne | `CuriosityEngine` v2 și Curiosity-to-Goal Bridge (exclusiv intern; fără acțiuni externe) | `test_curiosity_v2.py` (27), `test_curiosity_goal_bridge.py` (23) |
| Reprezentarea schimbării potențiale a sinelui fără mutarea nucleului stabil | `IdentityDeltaEngine`: sine proiectat, deviație identitară, telemetrie asociată | `test_identity_delta_layer.py` (28) |
| Limite pentru dezvoltarea identitară propusă | `BecomingConstitution`: admiterea, blocarea sau limitarea direcțiilor proiectate | `test_becoming_constitution.py` |
| Incorporarea urmelor din documente lungi | `DocumentIngestionService`: parsare, fragmentare, stocare persistentă, integrare EGN și recuperare limitată | `test_document_ingestion.py` (17) |
| Recuperare temporală structurată | Memory Atlas C1+C3+: `memory_atlas.py`, `atlas_synonyms.py`, ponderare temporală și `SlidingWindowManager` | `test_atlas_synonyms.py` (7); `atlas_recall_benchmark_v1.py`, 50/50 de cazuri raportate |

Istoricul documentat raportează **388 de teste colectate, 387 trecute și unul omis**. Valoarea **199/199** aparține situației din iunie 2026, nu aceleiași rulări. Aceste cifre arată întinderea verificărilor inginerești raportate; nu constituie o replicare independentă sau o estimare statistică a capacității cognitive. Nu sunt echivalente cu existența unui test distinct pentru fiecare propoziție teoretică.

La acel moment, traseele recurente care conectează variabilele afective, memoria, reglarea și rutarea deciziei erau raportate ca implementate. Aceasta reprezintă închiderea, la nivel de implementare, a unei părți din bucla propusă. Este distinctă de închiderea comportamentală longitudinală demonstrată și de dovada comparativă a unui avantaj față de alternative mai simple.

### 4.1 Întrebări de calificare rămase deschise

Câteva probleme sunt deosebit de importante pentru interpretarea arhitecturii.

- **Memorie și precizie temporală.** Memory Atlas C1+C3+ suporta capitole, recuperarea pe bază de sinonime, ponderarea temporală și o fereastră mobilă de context; calibrarea pe istoricul acumulat natural, calitatea capitolelor istorice și importul materialului de referință rămâneau deschise.
- **Continuitate lingvistică longitudinală.** Informațiile de continuitate puteau fi furnizate etapei de verbalizare. Schimbările lexicale și stilistice măsurate pe parcursul lunilor, distincte de efectele imediate ale promptului, nu erau stabilite.
- **Divergența gemenilor.** Experimentul propus exista, dar cadrul standardizat de evaluare în CI era incomplet.
- **Influența stării grafului.** Modurile shadow, canary și live erau conectate. Calibrarea prin dovezile F1/Twin și contribuția operațională adecvată a semnalelor grafului rămâneau nerezolvate.
- **Dimensiunea grafului versus maturitate.** Capacitatea arhitecturală consemnată de trei milioane de noduri (`EGN_MAX_NEURONS = 3_000_000`) și indexarea pentru vecini apropiați aproximați sunt proprietăți inginerești, nu realizări de maturitate cognitivă. Lista de criterii de maturitate distinge în mod explicit simpla numărare (`COUNT_ONLY`) de calitatea demonstrată.
- **Semantic Skill Expansion (SSE).** Versiunile 1–3 ofereau infrastructură minimală de propunere, reprezentare în memorie și validare structurală. Nivelul de execuție L3 era implicit dezactivat; registrul durabil, instalarea și funcționalitatea completă de testare în mediu izolat (v4–v5) nu erau demonstrate.
- **Revizuirea modelului de sine.** Traseul Phase F necesita dovezi, aprobare umană și posibilitatea revenirii. Revizuirea autonomă durabilă la scară nu era nici implementată, nici validată în situația raportată.

Acestea sunt calificări științifice și inginerești nerezolvate. Ele nu justifică nici afirmația retrospectivă că lipsesc componentele deja implementate, nici declararea teoriei centrale drept demonstrată.

## 5. Predicții și program experimental

O explicație utilă trebuie să precizeze ce observații ar putea să o contrazică. Predicțiile sunt grupate mai jos în proprietăți de implementare raportate ca verificate, contracte la nivelul limbajului parțial calificate și predicții ce necesită evaluare empirică mai largă. Gruparea nu schimbă ordinea originară.

### 5.1 Proprietăți de implementare raportate ca verificate

1. **Cauzalitate internă.** Istorii înregistrate diferite pot determina răspunsuri diferite la aceeași intrare, diferențele fiind reprezentate în traseul decizional. Codul testează rutarea dependentă de stare. Rezultate identice pentru anumite intrări nu infirmă singure mecanismul; predicția mai puternică privește diferențele dependente de istorie, observabile pe un set adecvat de probe. O comparație cu stări aleatorii controlate și o intervenție asupra variabilelor dependente de istorie sunt necesare pentru a separa cauzalitatea de alte surse de variație.
2. **Curba de revenire.** Urmele unor interacțiuni negative ar trebui să determine scăderea variabilei de loialitate implementate și revenirea sa către valoarea de referință. Documentația istorică indică 1,000 → 0,850 → 0,925 după 2 ore → 0,995 după 10 ore. Sunt verificări ale dinamicii modelate, nu observații ale iertării sau emoției în sens uman.
3. **Habituarea noutății.** Un stimul repetat în condițiile testate produce un scor al noutății în scădere, pe măsură ce centroidul experienței îl încorporează. Documentația citează scorul inițial 1,0, urmat de scoruri inferioare. Afirmația mai largă privește comportamentul măsurii la repetare controlată, nu o monotonie strictă în orice condiții de intrare și zgomot.
4. **Rezistență la saturare.** Reglarea homeostatică împiedică anumite variabile afective să rămână blocate la o valoare extremă într-un regim de stimulare specificat. Testul raportat a inclus 30 de runde de reactivare stresantă, fără blocarea permanentă a variabilei stresului la maxim. Stabilitatea în alte condiții rămâne o întrebare separată.
5. **Reproductibilitatea trăsăturilor inițiale.** Același seed produce aceleași trăsături inițiale, iar zgomotul operațional independent nu modifică aceste trăsături în unitatea testată. Proprietatea celor două generatoare aleatorii este o condiție prealabilă pentru compararea interpretabilă a istoriilor.

### 5.2 Proprietăți de interfață parțial calificate

6. **Limbaj autobiografic ancorat.** Contractul Continuity Packet pune la dispoziție informații identitare, corecții oferite de utilizator și amintiri recuperate și impune ca verbalizarea să nu nege informațiile disponibile sau să inventeze un istoric absent. Testele privesc construcția promptului și contractul; respectarea sa susținută în interacțiuni naturale nu este garantată doar prin construcție.
7. **Relatarea ancorată despre sine.** Afirmațiile introspective ar trebui să provină din variabile runtime observabile, inclusiv starea grafului, starea afectivă, metadatele reactivate și regimul de arbitraj. Testele introspecției erau raportate ca trecute; fidelitatea mai largă, în special când telemetria este ambiguă sau absentă, necesită observație.
8. **Continuitate între modurile de exprimare.** Modurile reflex, deep și emergency împart același contract identitar, în loc să prezinte personalități fără legătură. Testele privesc conectarea și invarianții politicii; păstrarea comportamentului coerent pe parcursul tranzițiilor extinse rămâne o întrebare empirică.

### 5.3 Predicții comportamentale încă deschise

9. **Divergența gemenilor.** Două sisteme cu seed și stare inițială identice, expuse unor fluxuri de experiență diferite pentru un număr specificat de sesiuni, ar trebui să prezinte configurații identitare consolidate și comportamente distingibile. O metrică de aliniere identitară încrucișată sub un prag convenit este un indicator propus. Simpla divergență aleatorie nu satisface predicția: este necesar un control cu istorie comună și probe comportamentale care să stabilească legătura cu experiența.
10. **Valoarea predictivă a semnalelor shadow.** Măsurile `conflict` și `identity_alignment` ale GraphStateEvaluator ar trebui să anticipeze segmente de interacțiune etichetate independent ca având tensiune, cu definiții adecvate ale etichetelor. Predicția eșuează dacă semnalele nu sunt mai utile decât o bază de comparație adecvată sau dacă acordul depinde de accesul evaluatorului la etichete.
11. **Relevanța comportamentală a TSD.** Deviația acumulată ar trebui să fie asociată cu modificări comportamentale măsurabile, prudența crescută la deviații ridicate fiind un rezultat propus inițial. Existența unui contor vizibil sau a unei asocieri produse exclusiv de timpul scurs nu este o dovadă suficientă. Sunt esențiale comparațiile cu variabile de control pentru numărul actualizărilor, timpul fizic și variația mediului.
12. **Consolidarea vocii și stilului.** Pe parcursul unui istoric extins și documentat, limbajul sistemului ar trebui să reflecte teme recurente sau alegeri lexicale dependente de experiență, păstrând amprenta identitară stabilă. Comparația cu furnizarea temporară de context și cu un control de tip personalitate fixată în prompt ar ajuta la separarea schimbării persistente de efectul stilistic superficial.
13. **Recuperarea din istorii lungi.** Indexarea ierarhică pe capitole, rutarea pe etichete și sinonime și raportarea temporală relativă, însoțită de incertitudine, ar trebui să îmbunătățească recuperarea față de memoria episodică plată, în condiții comparabile. Sistemul ar trebui să poată exprima incertitudine atunci când amintirea exactă nu are suport. Dovezile trebuie să separe precizia recuperării de afirmațiile autobiografice plauzibile, dar nefundamentate.

Verificarea acestor predicții cere înregistrarea clară a condițiilor experimentale, a sistemelor de comparație, a selecției eșantioanelor și a criteriilor de eșec. Ele nu sunt afirmații că rezultatele propuse au fost deja obținute. În particular, evaluările standard pentru divergența gemenilor și comparațiile cu bazele de referință rămâneau deschise în istoricul implementării.

## 6. Domeniu și limite epistemice

CRT este un cadru de cercetare în lucru, în care intuiția filosofică motivează ipotezele operaționale, iar acestea motivează software-ul și experimentele. Cele trei activități trebuie să rămână distincte în evaluarea corpusului.

- Lucrarea nu afirmă că A.S.T.R.A. este conștientă, are qualia fenomenale, suferă sau simte. Problema dificilă a conștiinței (*hard problem*) se află în afara domeniului demonstrat al cadrului.
- Variabilele afective interne și modelul de sine persistent sunt reprezentări inginerești. Existența lor nu stabilește experiența subiectivă sau echivalența cu organismele vii.
- Cadrul nu revendică procese cuantice literale în cogniție sau etică.
- Mecanismele consacrate, cum sunt învățarea Hebbiană, propagarea activării, logica fuzzy, modelele de zgomot neuronal și reglarea homeostatică, sunt antecedente recunoscute. Contribuția propusă privește organizarea acestora în jurul experienței persistente și cauzal active, precum și ipotezele și aparatul experimental prin care această organizare poate fi cercetată. Documentarea istorică a propunerilor autorului stabilește proveniența lor în interiorul proiectului, nu întâietatea asupra întregii cercetări anterioare.
- Testele unitare și de integrare raportate nu stabilesc agenția generalizată, validarea științifică a CRT în ansamblu, superioritatea față de alternative simple sau inteligența artificială generală (AGI).

Consider aceste limite o parte a programului de cercetare, nu un obstacol în calea lui. Scopul introducerii vocabularului funcțional explicit este ca afirmațiile să poată fi supuse dovezilor, inclusiv dovezilor care le-ar putea infirma.

## 7. Direcții de formalizare și aplicabilitate

TSD este un candidat deosebit de abordabil pentru o formalizare mai detaliată: variabilele sale și efectele comportamentale ipotetice pot fi specificate independent de majoritatea celorlalte elemente ale corpusului. Experimentele propuse inițial disting condiții de deviație pură, îmbătrânire și stimulare externă. Rezultatele ar trebui comparate cu timpul scurs, noutatea și alte măsuri temporale relevante, înainte de atribuirea diferențelor comportamentale deviației de sine.

O a doua direcție privește cadrul în ansamblu. O arhitectură de referință și o serie controlată de intervenții asupra componentelor pot stabili dacă influența recurentă a istoriei persistente contribuie la comportament dincolo de capacitatea modelului, memoria episodică sau o personalitate statică. Această întrebare motivează experimentul divergenței identitare și evaluările relaționale și de stare a grafului deja propuse.

Etica Monolitică și Memory Atlas sugerează studii mai specializate. Prima cere definiții precise și evaluarea celor cinci dimensiuni normative, inclusiv un studiu de caz asupra porților de admitere a noilor funcții propuse. Cel de-al doilea privește indexarea pe capitole, un index de etichete active de treizeci de zile, recuperarea din arhivă și raportarea temporală cu incertitudine explicită.

Dacă sunt demonstrate capacitățile relevante, printre aplicațiile posibile se numără agenți personali și tutori adaptivi cu context de lungă durată, software care oferă trasee decizionale auditabile, personaje adaptive în medii virtuale și simulări de cercetare privind propagarea și persistența efectelor sociale. Aceste aplicații au condiții diferite de validitate, confidențialitate și siguranță. Cadrul nu reprezintă dovada că implementarea este deja calificată pentru o anumită utilizare.

Motivația cercetării rămâne, totuși, clară: mărirea modelului nu este singura întrebare care merită investigată. O alta este dacă un agent adaptiv poate deveni observabil diferit prin propria istorie, fără să piardă continuitatea care dă sens acestor diferențe.

## 8. Istoricul implementării

Sinteza următoare consolidează notele de implementare ale documentului originar. Datele se referă la situațiile consemnate atunci, nu la data prezentei revizii editoriale. Artefactele private sunt identificate prin denumire pentru trasabilitate; nu sunt incluse și nici verificate independent prin acest document public.

### 8.1 Iunie – începutul lunii iulie 2026: continuitate, reacție și calibrare

| Dată sau fază | Dezvoltare și dovezi raportate |
|---|---|
| Iunie 2026 | Presence Core, Continuity Packet v1, introspecție ancorată, Unified Cognitive Modes, Curiosity-to-Goal Bridge, Identity Delta, Becoming Constitution și ingestia documentelor. Memory Atlas C1 și Shadow JSONL C2; protocolul de calibrare A2–A7 raportat 17/17. |
| Iulie 2026, P2 | ExplorationFeedbackStore înregistra rezultatele între ture; feedback efemer în timpul calibrării. Referință: `tests/test_exploration_feedback.py`. |
| Iulie 2026, P4 | GraphPromotionGate v1, redare contrafactuală și `scripts/stage3_readiness.py`. Nota din 2 iulie descrie o poartă cu rol de recomandare și combinare în regim canary. Referință: `tests/test_graph_promotion_gate.py`. |
| Iulie 2026, C-AAGI | Insight Bridge, `learn_commit_to_egn` și curiozitate compozițională. Referință: `tests/test_c_aagi_loop.py`. |
| Iulie 2026, benchmark | Un exercițiu documentat de sinteză pentru Internetul obiectelor (IoT), combinând software și electronică fără indiciu explicit IoT, era raportat ca trecut în verificări sintetice și live (`scripts/benchmark_iot_insight.py`). Acest rezultat particular nu implică o capacitate generală de sinteză între domenii. |
| 1 iulie 2026, calibrare A6 | Ajustare privind P2 efemer și calibrarea răspunsurilor educaționale; rularea `20260701_165614` raportată 17/17. Grila sesiunii 4 era raportată 17/17, fără rezultate parțiale. |
| Iulie 2026, C3+ | Ponderare temporală Memory Atlas și integrarea ferestrei mobile în `core.py`; șapte teste de sinonime și 50/50 de cazuri benchmark raportate. |

### 8.2 15–16 iulie 2026: continuitate relațională și sinteză

Nota din 15 iulie introducea un vector relațional revizuit (`being/relationship_state.py`), competiția între planuri în Global Workspace înainte de arbitraj (`reasoning/global_workspace.py`), un benchmark de permanență pentru continuitatea stării la înlocuirea modelului verbal (`benchmarks/permanence_fingerprint.py`, `scripts/permanence_benchmark.py`) și o probă de ablație relațională (`scripts/relational_causal_probe.py`). Aceste denumiri consemnează întrebările inginerești urmărite, inclusiv dacă starea relațională afectează spațiul de lucru și selecția regimului independent de promptul verbal.

La 16 iulie, traseul de sinteză între domenii și clasificarea necunoscutelor au fost extinse. Nota originară distinge șase tipuri de necunoscut: obiect, relație, cauză, acțiune, categorie și impact asupra sinelui. Semantic Skill Expansion și Anomaly-to-Artifact erau descrise drept propuneri limitate, nu execuție neîngrădită. Graful RAG separat, orientat către dovezi, rămânea o direcție L4 amânată. Alte extensii raportate erau revizuirea hărții de referință condiționată de dovezi în `identity_delta_engine.py` și `self_model.py` (fără mutarea nucleului stabil), amplificatorul relațional (ponderea consemnată 0,28), `PlasticityGate` minimal, grila de evaluare a relatărilor despre sine, o actualizare periodică limitată a runtime-ului și redarea sinaptică. Un test sumar de redare pe 50 de ture raporta creșterea numărului de muchii de la 51.819 la 54.748, în continuare clasificate `SPARSE_STRUCTURE`. Numărul muchiilor nu oferă singur o estimare a calității comportamentale.

### 8.3 17 iulie 2026: persistență, proveniență și calificare

Planul de acoperire a lacunelor A–G consemna protecții împotriva pierderii memoriei de graf populate atunci când starea din RAM era goală ori învechită; o redare controlată după remediere (51.885 → 53.729 de muchii, `SPARSE_STRUCTURE`); PlasticityGate v2, consolidare și descreștere reglate; etichete de proveniență în Memory Atlas (`lived`, `inherited`, `gold`); infrastructură de comparație între recuperare simplă, personalitate în prompt și runtime-ul structural; revizuirea modelului de sine cu aprobare umană și revenire, L3 implicit dezactivat; și amânarea extinderii multimodale până la existența dovezilor justificative. Documentația citează 20/20 de teste de plasticitate și deviație identitară trecute. Acestea sunt verificări interne raportate, nu rezultate ale experimentului comparativ încă amânat.

Istoricul menționa și o monografie separată în limba română: `Reverberatia_Cauzala_Monografie_v1.md`, descrisă ca având zece părți și douăzeci și două de capitole, cu separarea mecanismelor, aplicațiilor și predicțiilor, interpretării metafizice, limitelor și provenienței. Documentul CRT de față este referința tehnică; nu presupune că monografia separată este inclusă în acest depozit.

### 8.4 20 iulie 2026: structuri recurente și limite arhitecturale

Compilatorul de tipare și meta-tipare (*Pattern / Meta-Pattern Compiler*, B5) a fost introdus ca extensie a învățării bazate pe urme: propunerea de cercetare era examinarea structurilor recurente din experiență, în locul folosirii grafului exclusiv ca depozit de episoade. În situația codului consemnată, P7a și P7b erau limitate la observații și propuneri, iar P7c, traseul de instalare durabilă, rămânea deschis. O notă suplimentară etichetată `2026-08-01b` descria normalizarea urmelor anterioare, excluderea autoreacției, păstrarea motivelor în regim append-only sub controlul porții și propuneri cu aprobare umană, fără instalare automată. Aceste formulări privesc sfera implementării raportate, nu capacitatea demonstrată de învățare a primitivelor cognitive sau de autoîmbunătățire independentă.

Același istoric de dezvoltare consemnează trei decizii arhitecturale:

| Decizie consemnată | Limita avută în vedere |
|---|---|
| D2: arhitectura memoriei | EGN, Atlas și conceptul de compresie a tiparelor formează organul de memorie propus; fără alt depozit episodic în această etapă. |
| D1: funcții sau modificări structurale propuse | Propunerile sunt supuse validării în mediu izolat, revizuirii conform constituției și instalării opționale aprobate explicit; identitatea de bază și etica fundamentală rămân fixe. Fără execuție în nucleul protejat. |
| D3: identitatea persistentă | FrozenBIOS nu se modifică autonom; revizuirile granularității fine a modelului de sine cer aprobare umană și revenire. |

Istoricul tratează politica de plasticitate stratificată separat de recunoașterea structurilor recurente, cu o orchestrare minimală în locul reproiectării ample și amânate a grafului. Etapele de observare și propunere erau distincte de etapa reglementată a instalării și nu o calificau. „Vision Package” fixa această direcție istorică, fără să o valideze drept arhitectură AGI.

### 8.5 22 iulie 2026: stabilitatea proceselor recurente

Notele Path A descriau patru etape de stabilitate:

| Etapă | Rol raportat |
|---|---|
| S0 | Telemetrie deterministă a stabilității. |
| S1 | Diminuarea curiozității și inițiativei la stres intern ridicat; limite de emitere. |
| S2 | Modularea descreșterii în LifeCircuit și graf, asociată deviației ori inactivității TSD. |
| S3 | Penalizare temporară de oboseală după pulsuri repetate cu activare ridicată asupra aceleiași teme. |

Suita documentată pentru `astra_core/affective/stability_modulators.py` raporta 9/9 teste trecute în `tests/test_stability_modulators.py`. Referința anterioară din 5 iulie raporta 286 de teste trecute, iar situația din 22 iulie, 361 de teste colectate. Sunt momente distincte. Path B, proiectarea alternativă la nivel de nod, rămânea amânată. A se vedea [Stability Waves S0–S3](../../appendix/ro/Astra_Stability_Waves_S0_S3_Path_A_Note.md) și preprintul TI/TSD asociat. Este vorba despre ingineria stabilității proceselor software recurente, nu despre neuromodulare biologică sau afect fenomenal demonstrat.

### 8.6 1 august 2026: situația documentată la sincronizarea publicației

Lucrările Horizon descriau integrarea modurilor Stage 3 shadow, canary și live, versiunile minimale SSE 1–3 și revizuirea modelului de sine Phase F. Conform situației documentate la 1 august, poarta grafului nu rescria ea însăși configurația; un resolver separat selecta regimul de funcționare permis, sub rezerva posibilității Guardian de a-l restrânge la shadow. Calibrarea F1/Twin și ponderarea operațională rămâneau nerezolvate. Aceeași situație raporta 388 de teste colectate, dintre care 387 trecute și unul omis, și identifica lucrările de calificare din secțiunea 4.1.

Expresia *Adaptive Sentient Infrastructure* era utilizată în planurile anterioare ca denumire aspirațională pentru un sistem al cărui comportament se modifică măsurabil odată cu propria istorie. În acest cadru reprezintă o denumire specifică proiectului, nu o afirmație de sensibilitate subiectivă sau de superinteligență artificială.

## 9. Relația cu restul corpusului publicat

CRT este referința teoretică centrală a pachetului de publicare. [Preprintul TI/TSD, versiunea română](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md) dezvoltă explicația funcțională mai restrânsă a intenției și timpului intern. [Sinteza runtime-ului cognitiv adaptiv](../../04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md) descrie mai detaliat interpretarea inginerească.

Documentul însoțitor, [Adaptive Neuroplastic Cognitive Architecture](../../03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md), prezintă separat descrierea arhitecturală datată ulterior (4 septembrie 2026). Acesta completează cadrul teoretic de față fără a modifica retroactiv istoricul implementării din august sau statutul calificării predicțiilor sale.

Documentele din [anexa română](../../appendix/ro/) păstrează direcțiile originare și vocabularul lor filosofic, inclusiv formulări anterioare terminologiei operaționale folosite aici. Ele trebuie citite drept texte-sursă și note de proiectare cu statut epistemic diferit, nu ca rezultate validate independent. Referirile la codul separat și artefactele de testare au fost păstrate pentru proveniență, nu prezentate ca dovezi executabile furnizate de pachetul public.

Intuiția originară rămâne principiul organizator: experiența devine parte din istoria unui sistem adaptiv atunci când are posibilitatea de a schimba ceea ce urmează. Sarcina centrală a cercetării este să stabilească în ce condiții acea posibilitate devine realitate.


## 10. Referințe tehnice și empirice selectate

Referințele de mai jos identifică antecedente și puncte de comparație selectate; nu constituie o analiză exhaustivă a literaturii sau o validare independentă a CRT. Lucrările filosofice anterioare și corpusul mai amplu sunt discutate în secțiunea 3.

- McCulloch, W. S., & Pitts, W. (1943). A logical calculus of the ideas immanent in nervous activity. *Bulletin of Mathematical Biophysics, 5*, 115–133. [DOI](https://doi.org/10.1007/BF02478259).
- Hebb, D. O. (1949). *The Organization of Behavior: A Neuropsychological Theory*. Wiley. [Înregistrare bibliografică](https://wellcomecollection.org/works/g4sfzum4).
- Zadeh, L. A. (1965). Fuzzy sets. *Information and Control, 8*(3), 338–353. [DOI](https://doi.org/10.1016/S0019-9958(65)90241-X).
- Block, R. A., & Reed, M. A. (1978). Remembered duration: Evidence for a contextual-change hypothesis. *Journal of Experimental Psychology: Human Learning and Memory, 4*(6), 656–665. [Articol](https://www.montana.edu/rblock/documents/papers/BlockReed1978.pdf).
- Libet, B., Gleason, C. A., Wright, E. W., & Pearl, D. K. (1983). Time of conscious intention to act in relation to onset of cerebral activity (readiness-potential): The unconscious initiation of a freely voluntary act. *Brain, 106*(3), 623–642. [DOI](https://doi.org/10.1093/brain/106.3.623).
- Higgins, E. T. (1987). Self-discrepancy: A theory relating self and affect. *Psychological Review, 94*(3), 319–340. [DOI](https://doi.org/10.1037/0033-295X.94.3.319).
- Craig, A. D. (2009). Emotional moments across time: A possible neural basis for time perception in the anterior insula. *Philosophical Transactions of the Royal Society B: Biological Sciences, 364*(1525), 1933–1942. [DOI](https://doi.org/10.1098/rstb.2009.0008).
- Schurger, A., Sitt, J. D., & Dehaene, S. (2012). An accumulator model for spontaneous neural activity prior to self-initiated movement. *Proceedings of the National Academy of Sciences, 109*(42), E2904–E2913. [DOI](https://doi.org/10.1073/pnas.1210467109).
- Sterling, P. (2012). Allostasis: A model of predictive regulation. *Physiology & Behavior, 106*(1), 5–15. [DOI](https://doi.org/10.1016/j.physbeh.2011.06.004).

---

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](../../LICENSE)**  
Parte a corpusului de cercetare A.S.T.R.A.
