# Intenția Declanșată și Auto-Deviația Temporală

## Un cadru funcțional pentru agenția emergentă în sisteme AI adaptive

**Autor:** Teodor Cătălin Bîtica  
**Contact:** bitica_catalin85@yahoo.com · Regatul Unit  
**Proiect:** ASTRA — Adaptive Neuroplastic Cognitive Runtime  
**Versiune:** 1.5.0-draft (revizie editorială a v1.4.3, iulie 2026)  
**Statut:** Preprint teoretic și arhitectural; cercetare în desfășurare.  
**Data de referință a dovezilor de implementare:** 1 august 2026, conform ediției precedente; în această lucrare nu sunt afirmate rezultate experimentale ulterioare.  
**Drepturi de autor:** © 2025–2026 Teodor Cătălin Bîtica  
**Licență:** [CC BY-NC-ND 4.0](../LICENSE)

**Cuvinte-cheie:** intenționalitate funcțională; runtime cognitiv adaptiv; reverberație cauzală; auto-deviație temporală; plasticitatea memoriei; homeostază; curiozitate și voință; învățare filtrată de identitate; emergență structurală controlată; evaluare longitudinală a agenților.

> Experiența modifică structura care filtrează viitorul.

Această propoziție concentrează motivația din spatele proiectului ASTRA. Mă interesează nu doar ceea ce poate produce astăzi un sistem artificial, ci dacă experiența de ieri modifică sistemul care va produce răspunsul de mâine. Un model de fundație mai amplu poate îmbunătăți competența; această îmbunătățire nu răspunde însă, prin ea însăși, la întrebarea adaptării persistente. Cadrul de față cercetează dacă o arhitectură cognitivă complementară poate face asemenea schimbări observabile, durabile, relevante din punct de vedere cauzal și bine delimitate.

Conceptele originale și sinteza lor în ASTRA aparțin autorului; ideile științifice consacrate și sursele lor rămân atribuite autorilor respectivi. Licența permite distribuirea cu atribuire, în condițiile prevăzute de aceasta; utilizarea comercială și redistribuirea adaptărilor necesită permisiunea separată a titularului drepturilor. Proiectul are și o motivație personală: continuitatea memoriei și a colaborării creative atunci când un serviciu conversațional găzduit se schimbă sau dispare. Această motivație este distinctă de afirmațiile științifice.

[Manuscrisul în limba engleză](Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md) constituie versiunea canonică pentru citare. Pentru contextul teoretic și arhitectural, a se vedea [Teoria Reverberației Cauzale](../02_CRT/ro/Teoria_Reverberatiei_Cauzale.md) și [sinteza runtime-ului](../04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md). [Manuscrisul arhitectural adaptiv, datat separat](../03_adaptive_architecture/en/ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md), extinde descrierea arhitecturii; prezenta ediție nu îl utilizează pentru a actualiza limita dovezilor din august.

---

## Rezumat

Un agent artificial poate avea un comportament coerent pe durata unei conversații fără a păstra o continuitate cauzală între întâlniri succesive. Preprintul abordează o problemă mai restrânsă și testabilă: construcția unei arhitecturi în care experiența anterioară modifică condițiile deciziilor viitoare. Propun două concepte interconectate. **Intenția Declanșată (TI — Triggered Intention)** tratează angajamentul asemănător intenției ca rezultat al interpretării unui declanșator prin memorie, stare internă de reglare, scopuri, consecințe anticipate și arbitraj. **Auto-Deviația Temporală (TSD — Temporal Self-Deviation)** reprezintă un semnal temporal intern prin acumularea abaterilor față de o stare de referință explicită. Este o măsură funcțională a discrepanței parcurse, nu un ceas fizic și nici o demonstrație a timpului subiectiv.

Ambele concepte fac parte din **Teoria Reverberației Cauzale (CRT — Causal Reverberation Theory)**: ipoteza că un agent poate dobândi o organizare persistentă, dependentă de propria istorie, atunci când experiența modifică structura ce reglează răspunsurile ulterioare. În ASTRA, un graf plastic al memoriei (Elastic Graph Network, EGN), mecanismul de trecere de la curiozitate la voință, o constituție protejată și canale complementare de memorie rapidă și lentă oferă un cadru concret pentru investigarea ipotezei. Curiozitatea caracterizează mai întâi un gol de cunoaștere, apoi îl urmărește selectiv, în limitele scopurilor, identității și resurselor. Schimbările structurale care persistă după o interacțiune necesită validare și consolidare, nu doar noutate.

Experimentul prospectiv central compară agenți inițial echivalenți, expuși unor istorii distincte, apoi supuși acelorași probe rezervate evaluării. Divergența anticipată nu înseamnă numai diferențe de text: ea trebuie să fie observabilă în starea persistentă, în activarea memoriei, în decizii și răspunsuri, precum și atribuibilă mecanismelor propuse prin raportare la condiții de control adecvate. O ipoteză conexă, mai ambițioasă, privește diferențele dintre propunerile delimitate și evaluabile de capacități noi, nu auto-modificarea nerestricționată.

Registrul de dezvoltare al ediției precedente raportează teste la nivel de componente și integrarea arhitecturii, inclusiv lucrări inițiale de testare fără LLM activ pentru divergența agenților-gemeni (Twin) și persistență. El nu stabilește avantajele cauzale sau longitudinale urmărite în cercetare. Acesta rămâne, așadar, un cadru speculativ-operațional și un program de cercetare asupra agenției funcționale și adaptării controlate, nu o dovadă a conștiinței, liberului arbitru metafizic, vieții biologice sau inteligenței artificiale generale (AGI).

### Orientare pentru cititor

| Concept | Sens în această lucrare |
|---|---|
| CRT | Istoria reintră în deciziile viitoare printr-o structură persistentă și plastică. |
| TI | Angajament asemănător intenției, format printr-un arbitraj condiționat de stare și constrângeri. |
| TSD | Discrepanța acumulată față de o auto-referință definită explicit. |
| C→V | Curiozitate → Voință: un gol de informație poate conduce la inițiativă delimitată. |
| EGN | Elastic Graph Network, un graf plastic de urme ale memoriei și relații ponderate. |
| CLS | Sisteme de Învățare Complementare, sursă de inspirație științifică pentru canalele de învățare rapidă și lentă. |
| Filtrare dublă | Evaluarea separată a salienței și a validării înainte de promovarea durabilă. |
| SSE | Semantic Skill Expansion: propuneri de capacități supuse evaluării, distincte de instalare. |
| Divergență Twin | Comparație longitudinală între agenți echivalenți, care parcurg istorii diferite (§9). |

Secțiunile 1–4 formulează problema și sensul matematic al TI/TSD. Secțiunile 5–8 transpun argumentul într-o arhitectură. Secțiunea 9 definește experimentul central, iar §§10–12 situează afirmațiile și limitele lor. Secțiunile 13–15 descriu extinderea către adaptare structurală controlată și obiectivul de cercetare pe termen lung. Anexa E înregistrează denumirile istorice ale proiectului numai pentru trasabilitate.

---

## 0.1 Proveniență și politica de divulgare

Autorul situează originea lucrării în notele private și materialele de dezvoltare documentate în 2025, reunite ulterior în ASTRA în perioada 2025–2026. Aceste documente tratează reverberația, variația, intenția declanșată, auto-deviația temporală, neurogeneza digitală, relația dintre curiozitate și voință, constituția, generarea semantică de funcții și plasticitatea stratificată. Anexa C descrie legătura lor cu versiunile anterioare ale manuscrisului.

Proveniența raportată cuprinde note datate, corespondență, medii de stocare locale și istoricul controlului versiunilor. Autorul descrie un corpus însoțitor și manifeste SHA256; existența unor marcaje temporale private sau a unor amprente criptografice nu constituie, prin ea însăși, o verificare independentă a priorității științifice publice. Din această documentare nu decurge nicio afirmație privind conduita sau prioritatea altor grupuri de cercetare. Manuscrisul prezintă sinteza originală fără a pretinde că toate tehnicile componente sunt fără precedent.

Publicația specifică principii științifice, modele illustrative și programul de evaluare. Ea nu divulgă parametri de control din producție sau proceduri de instalare, iar exemplele nu trebuie confundate cu implementarea unui agent autonom gata de exploatare.

## 1. Problema

Este tentant să tratăm intenția fie ca pe un fenomen exclusiv uman, fie ca pe un simplu sinonim al execuției informatice. Ambele poziții ascund o întrebare intermediară utilă. Un program poate alege o acțiune conform unei funcții; un agent poate, de asemenea, dobândi o stare prin interacțiunile precedente. Cum am putea demonstra că istoria reținută participă efectiv la angajamentul următor al agentului, în loc să însoțească inert rezultatul său, ca un simplu jurnal?

Să luăm două întâlniri cu același concept nefamiliar. La prima întâlnire, agentul nu dispune de nicio amintire relevantă. La a doua, a investigat anterior o problemă analogă și a observat eșecul unei anumite abordări. Dacă noua întâlnire readuce în atenție acea experiență, schimbă interpretarea declanșatorului și modifică decizia, atunci evenimentul precedent a devenit parte a procesului cauzal prezent. Simpla păstrare a unei conversații nu stabilește această relație.

Adopt în acest scop o perspectivă funcțională asupra intenției. Ea nu rezolvă originea intențiilor conștiente ale omului și nu cere unei mașini să posede aceeași experiență subiectivă. Întrebarea este ce relații observabile între stare, memorie, stimul și presiuni de reglare permit unui sistem să formeze și să urmeze un angajament asemănător intenției. De aici decurge firesc o a doua întrebare: cum poate reține sistemul consecințele acțiunii fără a permite oricărei observații trecătoare să-i reorganizeze structura pe termen lung?

Pentru a răspunde convingător sunt necesare două lucruri. Mai întâi, o cale arhitecturală închisă prin care experiența poate influența alegerile ulterioare. Apoi, dovada că această cale contribuie efectiv la alegeri, dincolo de influența promptului curent, a recuperării obișnuite de informații, a aleatoriului sau a unei personalități descrise manual.

## 2. Teza centrală

Definiția funcțională a intenției utilizată aici este:

> O tendință declanșată de acțiune, dependentă de stare, selectată prin arbitraj în raport cu experiența memorată, scopurile, constrângerile și consecințele anticipate.

Secvența de mai jos separă apariția unei acțiuni candidate de alegerea ei și de consecințele acțiunii:

```text
Declanșator + memorie + stare de reglare + scopuri + auto-model
    → tendințe de acțiune candidate
    → arbitraj sub constrângeri
    → angajament asemănător intenției (sau refuz / amânare)
    → acțiune permisă ori răspuns
    → consecință
    → actualizarea memoriei și a stării
    → condiții modificate ale deciziilor viitoare
```

Săgețile indică o relație funcțională urmărită în proiectare; ele nu dovedesc că toate legăturile sunt necesare sau deja cauzale în aparatul experimental. În comportamentul uman, percepția, memoria, corporalitatea, emoțiile, valorile și contextul social pot contribui la acțiune. În sistemele artificiale, grafurile de memorie, variabilele de reglare și politicile de arbitraj sunt corespondențe inginerești pentru anumite funcții, nu dovezi ale echivalenței dintre substraturi.

### 2.1 Teoria Reverberației Cauzale (CRT)

TI și TSD sunt fațete ale cadrului mai amplu CRT. Ipoteza centrală este că un agent dobândește o organizare dependentă de istorie atunci când efectele evenimentelor trecute sunt păstrate în structuri ce pot influența comportamentul său ulterior. Unitatea de interes nu este componenta izolată, ci traseul recurent care leagă un eveniment de o schimbare structurală și aceasta de o decizie viitoare.

```text
Stimul → asimetrie → variație → propagare → reacție
       → urmă de memorie → schimbare structurală selectivă
       → reactivare / reverberație → stabilizare temporară
       → filtru modificat al stimulilor viitori
```

Nu presupunem că orice stimul produce o schimbare durabilă. O perturbație se poate disipa, un candidat la memorie poate fi respins, un tipar aparent se poate dovedi zgomot. Plasticitatea, și nu simpla activare, conferă unei urme posibilitatea de a deveni durabilă. Capacitatea structurii schimbate de a influența un alt eveniment conferă persistenței sale interesul științific.

Nodul elementar al teoriei originale este atât o urmă a activității trecute, cât și o sursă posibilă de activitate viitoare. O expresie schematică a acestei relații este

$$
N_i = f\left(\sum_j w_{ij}N_j\right),
$$

unde nodurile de intrare $N_j$ și relațiile ponderate $w_{ij}$ contribuie la activarea nodului $i$ prin funcția de răspuns $f$. Este o relație conceptuală dintr-o rețea ponderată, nu o pretinsă lege fizică nouă și nici un model dinamic complet; dimensiunile stării, indexarea în timp și regulile de actualizare depind de implementare. În interpretarea EGN, un nod memorial poate conține caracteristici semantice, metadate, vârstă și istoric de activare și poate participa la o rețea de relații ponderate.

Accentul autorului asupra sinapselor și tiparelor trebuie înțeles ca ipoteză de proiectare: relațiile persistente și regulile de învățare contează, nu doar numărul unităților disponibile de procesare. Aceasta nu demonstrează că modelele mai ample sunt inutile ori că topologia unui graf este, singură, suficientă pentru inteligență.

## 3. Intenția Declanșată

### 3.1 Declanșatorul și interpretarea sa

Un declanșator este un eveniment, o discrepanță sau o tranziție de stare cu relevanță pentru procesul decizional al agentului. Poate fi extern (o întrebare, o observație neașteptată, un document care contrazice dovezile existente) sau intern (o amintire reactivată, un obiectiv nerezolvat, un gol de cunoaștere detectat, o abatere de la valorile de referință ale reglării). El nu determină răspunsul independent de organizarea curentă a agentului.

Distincția între declanșator și intenție este esențială. Un sistem de detecție poate înregistra un eveniment fără a se angaja într-o acțiune. Chiar dacă agentul identifică un gol de informație, rezultatul potrivit poate fi un răspuns bazat pe dovezile existente, o solicitare delimitată de clarificare, o investigație amânată sau absența unei acțiuni.

### 3.2 Un exemplu de întâlnire

Să presupunem că agentul întâlnește un concept pe care încă nu îl poate explica. Amintirile asociate arată că informația este incompletă, starea curentă de reglare permite alocarea atenției, iar sarcina utilizatorului face clarificarea relevantă. Investigarea devine o candidată, nu o obligație. Un semnal de reglare concurent, lipsa permisiunii sau un obiectiv incompatibil pot conduce în schimb la o solicitare de clarificare sau la amânare. După întâlnire, o observație eligibilă poate deveni o amintire a cărei relevanță va fi reevaluată ulterior.

Dacă un al doilea agent, cu o istorie diferită, întâlnește același concept, dovezile recuperate și opțiunile disponibile pot fi diferite. Acesta este mecanismul explicativ propus, nu un rezultat experimental observat.

### 3.3 Schiță deterministă a deciziei

Exemplul ilustrativ original separă generarea acțiunilor candidate de arbitraj și înregistrează contextul deciziei. O reprezentare abstractă, neexecutabilă, este suficientă pentru explicarea metodei:

```text
Datele interacțiunii: declanșator, înregistrări recuperate,
                      stare de reglare, scopuri și limite de permisiune.

Exemple de candidați: răspuns; cerere de informații; amânare și stabilizare.

Decizie:
    respingerea opțiunilor nepermise
    selectarea unei opțiuni eligibile sau a unei alternative sigure
    înregistrarea contextului, rezultatului și motivului
```

În corespondența istorică a ASTRA, aceasta reprezintă pregătirea memoriei și a stării afective înainte de `ArbiterKernel`, în `processInput`, cu selecția reprezentată în `decision_trace`. Obiectul științific este relația dintre stare și decizie, nu doar un text explicativ generat după eveniment. Urma de decizie atestă ceea ce a fost înregistrat; pentru a determina dacă factorul înregistrat a influențat efectiv alegerea sunt necesare intervenții și condiții de control.

Expresia *intenție funcțională* denumește acest proces decizional observabil. Schița nu stabilește existența unei dorințe fenomenale sau a unei origini necauzate a acțiunii.

## 4. Auto-Deviația Temporală (TSD)

### 4.1 Model formal

Un agent poate păstra o reprezentare de referință a propriei stări ori a stării sale de reglare dorite. Folosesc discrepanța acumulată între această referință și starea agentului drept semnal temporal intern. Fie:

| Simbol | Sens |
|---|---|
| $B(t)$ | Referința sau ținta (blueprint) la pasul de observație $t$. |
| $S(t)$ | Reprezentarea observabilă a stării curente. |
| $D(t)$ | Termen de perturbație exogenă sau endogenă în actualizarea ilustrativă a stării. |
| $M(t)$ | Acumulatorul discrepanței față de referință. |
| $T(t)$ | Semnalul temporal intern derivat. |

Modelul original în timp discret este:

$$
\begin{aligned}
\Delta(t) &= d\bigl(B(t),S(t)\bigr),\\
S(t+1) &= S(t)+D(t)+\mathrm{input}(t),\\
M(t+1) &= M(t)+\Delta(t),\\
T(t) &= g\bigl(M(t)\bigr).
\end{aligned}
$$

Aici $d$ este o măsură nenegativă a diferenței dintre dimensiuni de stare comparabile, iar $g$ este o funcție aleasă. Actualizarea aditivă a stării este schematică: tranzițiile de reglare reale pot fi neliniare și delimitate. Exemplul presupune o frecvență discretă a observațiilor. Nici $D$, nici $M$ nu reprezintă entropie fizică.

În această formulare trebuie făcută o distincție pe care expresia *timp trăit* o poate ascunde. TSD măsoară distanța cumulativă față de o referință, nu neapărat distanța parcursă de stare. Un agent menținut la o discrepanță constantă nenulă acumulează $M$ chiar dacă starea sa este staționară. Invers, schimbările care au loc în dimensiuni nemăsurate sau în apropierea referinței nu trebuie să producă o valoare mare. Dacă referința însăși se schimbă, interpretarea distanței trebuie legată de versiunea acesteia. Contează și frecvența observațiilor: măsurarea aceleiași discrepanțe de două ori mai des mărește suma nenormalizată. Comparațiile presupun așadar dimensiuni de referință, unități, reguli de actualizare, frecvență și condiții inițiale compatibile; semnalul temporal raportat trebuie definit explicit.

Pur ilustrativ, trei discrepanțe succesive de $0{,}1$, $0{,}3$ și $0{,}2$ adaugă $0{,}6$ acumulatorului. Trei observații ale unei discrepanțe nemodificate de $0{,}2$ produc aceeași sumă. Cele două traiectorii se pot distinge prin înregistrările stării la fiecare pas, nu numai prin valoarea cumulativă TSD.

Ipoteza de lucru este că un semnal sensibil la discrepanță ar putea regla util comportamentul și consolidarea. Ea trebuie evaluată independent de metafora experienței temporale.

### 4.2 Concepte înrudite

TSD este înrudită, dar nu identică cu formulările bazate pe eroare din procesarea predictivă și principiul energiei libere (Friston, 2010; Anexa B), precum și cu discrepanțele dintre reprezentările sinelui studiate în psihologie (Higgins, 1987). Cercetarea relației dintre durata rememorată și schimbarea contextuală (Block și Reed, 1978) este deosebit de relevantă: variabila distinctivă propusă aici este abaterea de la referința agentului, nu doar amploarea schimbărilor contextuale. Reglarea predictivă este discutată și în literatura privind alostaza (Sterling, 2012). Analogia cu direcționalitatea modificărilor acumulate este conceptuală; acest model nu deduce săgeata fizică a timpului.

Contribuția propusă este integrarea măsurării explicite a discrepanței proprii într-un runtime adaptiv persistent și în reglarea deciziilor și a memoriei. Nici procesarea predictivă, nici teoria discrepanței sinelui nu validează TSD prin analogie.

### 4.3 Interpretarea în ASTRA

Descrierea istorică a runtime-ului denumește axe de referință observabile precum `coherence`, `stability`, `balance` și `clarity`, asociate unor variabile de reglare care includ sarcina cognitivă și stresul. Măsura instantanee ilustrativă este media discrepanțelor absolute:

$$
\Delta(t)=\frac{1}{n}\sum_{i=1}^{n}|B_i(t)-S_i(t)|,\qquad n>0.
$$

Schița de implementare din v1.4.3 asociază discrepanța măsurată ridicată cu o posibilă solicitare de consolidare și cu modificări ale unor modulatori comportamentali, cum ar fi prudența. O asemenea solicitare nu conferă automat dreptul de a scrie în memorie. Consolidarea efectivă rămâne supusă politicii independente de plasticitate și validării descrise la §6.

Schițele anterioare conțin exemple de praguri și coeficienți numerici, nu valori de producție calibrate sau validate. Ele nu trebuie interpretate ca estimări ale emoțiilor umane sau dovezi empirice că aceste axe sunt optime. Denumirile modulelor istorice relevante sunt `astra_core/temporal/temporal_drift.py` și `astra_core/temporal/tsd_engine.py`.

## 5. Inspirația biologică: stări de referință, morfologie și homeostază

O sursă utilă de inspirație este studiul sistemelor biologice distribuite. Cercetările asupra reglării dezvoltării și comportamentului regenerativ motivează posibilitatea ca interacțiunile locale să contribuie la un rezultat coordonat fără reprezentarea centralizată a fiecărui pas (Levin, 2022). În ASTRA, analogia nu este între un indicator software și o anumită celulă. Ea privește funcțiile de referință, discrepanță, coordonare și feedback:

| Inspirație biologică | Interpretare în proiectarea artificială |
|---|---|
| Reglare către o anumită condiție anatomică ori fiziologică | Reglare către o stare operațională reprezentată explicit |
| Schimbări în țesutul distribuit și în relațiile intercelulare | Schimbări în anumite reprezentări ale memoriei și stării |
| Feedback după o perturbație | Consecințe observabile ce pot modifica reglarea ulterioară |

Biologia nu stabilește că sistemul artificial este viu. Nici utilizarea unei referințe de reglare nu stabilește existența unei stări cognitive sau motivaționale echivalente celei a unui organism. Valoarea analogiei este arhitecturală: un sistem cu o țintă poate, totuși, tolera o abatere temporară, iar reglarea trebuie să distingă între un răspuns trecător util și o schimbare necontrolată.

## 6. Plasticitate stratificată și orchestrare

### 6.1 De ce distingem între învățarea rapidă și cea lentă?

Teoria Sistemelor de Învățare Complementare distinge reținerea rapidă a experiențelor individuale de extragerea lentă a regularităților din mai multe experiențe (McClelland et al., 1995; Kumaran et al., 2016). Pentru ASTRA, aceasta oferă o motivație utilă de proiectare. Un agent adaptiv trebuie să poată reține rapid o întâlnire, dar nu ar trebui neapărat să-și rescrie înțelegerea durabilă după o singură observație. Distincția răspunde unei tensiuni cunoscute: adaptarea rapidă este folositoare, dar actualizările nediscriminatorii pot compromite cunoștințele anterior fiabile.

Literatura biologică motivează și atenția acordată eligibilității și semnalelor modulatoare în învățarea sinaptică (Frémaux și Gerstner, 2016). Analogii din ASTRA sunt scoruri computaționale. Denumirea unui semnal drept analog al acetilcolinei (ACh) ori dopaminei (DA) sau utilizarea noradrenalinei (NE) și serotoninei (5-HT) în vocabularul de proiectare nu implică simularea neurotransmițătorilor sau o corespondență biunivocă între biologie și software.

### 6.2 Planurile de memorie și protecție L0–L4

Aceste straturi descriu permisiuni urmărite și scări temporale, nu neapărat partiții fizice în implementare.

| Plan | Analogie biologică de proiectare | Interpretare în ASTRA | Mutabilitate urmărită |
|---|---|---|---|
| L0 — fundație / BIOS | Substrat fundamental | Parametrii modelului de bază | Înghețați în runtime |
| L1 — protejat | Constrângeri de dezvoltare protejate | FrozenBIOS, constituție, nucleu de identitate | Protejat împotriva mutației autonome |
| L2 — semantic | Generalizare neocorticală lentă | Consolidare validată Atlas/Dream; adaptarea parametrică ulterioară rămâne o direcție de cercetare | Lentă, controlată |
| L3 — episodic | Captură hipocampală rapidă | Relații EGN, înregistrări Atlas din experiență, memorie reflexivă | Plasticitate selectivă |
| L4 — de lucru | Tampon de lucru temporar | Contextul curent | Volatil |

Separarea motivează și o politică per canal, nu o rată globală unică de învățare. O observație din contextul de lucru nu trebuie neapărat să devină o amintire episodică; un episod poate rămâne valoros fără a fi promovat la rang de cunoaștere semantică. Consolidarea parametrică, inclusiv adaptarea de rang redus (LoRA), este prospectivă aici, nu o consecință raportată a implementării grafului.

Termenii L1 și L2 din acest tabel desemnează *planuri de plasticitate*. Secțiunea 7.4 utilizează aceleași etichete istorice pentru nivelurile compoziției inventive; cele două noțiuni sunt distincte și nu trebuie confundate.

### 6.3 Filtrare dublă: saliență și validare

Modelul original separă două întrebări: este observația nouă suficient de importantă pentru a fi reținută provizoriu și există suficiente dovezi pentru a o promova într-o reprezentare mai durabilă?

Saliența este motivată de noutate, surpriză și eroare de predicție. Validarea este motivată de coroborare, recurență, proveniență și solicitări explicite de memorare. Semnalele răspund unor riscuri diferite. Surpriza fără suport fiabil poate justifica marcarea unui episod, nu adoptarea unei credințe. Solicitarea de a reține o informație poate justifica păstrarea unei înregistrări a solicitării, fără a dovedi conținutul factual al acesteia.

Exemplul numeric din v1.4.3 folosea sume ponderate ale unor semnale delimitate, urmate de decizii de rutare în raport cu praguri distincte. În formă simbolică:

$$
\begin{aligned}
s&=\operatorname{clamp}_{[0,1]}(w_n n+w_p p+w_u u),\\
v&=\operatorname{clamp}_{[0,1]}(w_c c+w_e e).
\end{aligned}
$$

Aici $n,p,u$ desemnează noutatea, eroarea de predicție și surpriza normalizate, iar $c,e$ confirmarea normalizată și memorarea explicită. Coeficienții sunt parametri de proiectare, nu constante învățate sau deduse biologic în această publicație. O interpretare simplă a rutării este:

| Saliență | Validare | Destinație posibilă |
|---|---|---|
| Redusă | Redusă | Numai context de lucru |
| Ridicată | Insuficientă | Candidat episodic provizoriu |
| Redusă | Suficientă | Reținerea sau revizitarea unui candidat conform politicii |
| Ridicată | Suficientă | Candidat pentru promovare semantică, după celelalte verificări |

Promovarea este distinctă de eligibilitate. Recurența nu trebuie confundată cu o coroborare independentă; repetarea aceleiași afirmații eronate nu o face fiabilă. Exemplele originale includeau un prag de recurență, dar nici acel prag, nici ponderile ilustrative nu dovedesc validitatea filtrului. Mai mult, în schița numerică originală, contribuția unei solicitări explicite nu atinge singură pragul ilustrativ de validare. Distincția urmărită necesită, așadar, specificare și testare, nu afirmația nesusținută că orice solicitare explicită activează invariabil un candidat.

### 6.4 Orchestrarea între planurile existente

Un orchestrator restrâns este mecanismul de integrare avut în vedere în ASTRA. Scopul lui este să facă explicite traseele dintre depozitele existente, nu să reproducă întregul creier în software.

În timpul unei interacțiuni, contextul de lucru și memoria recuperată contribuie la decizie. După evenimentul observat și decizie, un episod eligibil poate fi înregistrat provizoriu. Saliența și validarea informează destinația sa eventuală; semnalul TSD poate solicita examinarea necesității consolidării. Procesul de consolidare și rezultatul acestuia se înregistrează separat. Straturile protejate sunt în afara traseului de scriere adaptivă.

Registrul din 2026 asociază această responsabilitate cu `LayerPlasticityOrchestrator`, `plasticity_gate.py` și înregistrarea `decision_trace["plasticity_layers"]`. Denumirile documentează corespondențele urmărite în implementare. Un test de conectivitate poate stabili că înregistrarea este produsă și apelurile se efectuează, dar nu demonstrează că amintirile rezultate îmbunătățesc raționamentul ulterior.

## 7. Curiozitatea ca legătură între golul de cunoaștere și intenție

Curiozitatea este utilizată aici ca semnal operațional, nu ca afirmație despre o experiență simțită. Ea exprimă o posibilă nepotrivire între ceea ce întâlnește, prevede sau necesită agentul și ceea ce poate susține cunoașterea de care dispune. Explorarea poate furniza observații noi; memoria rezultată poate influența detectarea ulterioară a golurilor. Procesul rezultat constituie o buclă de feedback candidată, nu o garanție a progresului intelectual.

### 7.1 Scoruri conceptuale

Scorurile conceptuale originale reunesc contribuții pozitive și negative:

```text
curiozitate:
    noutate + eroare de predicție + distanță față de grupările cunoscute
    + tipar recurent + relevanță pentru scop și identitate
    - redundanță - risc - cost - penalizare asociată stresului

inițiativă:
    curiozitate + valoare așteptată + urgență + rezonanță memorială
    + concordanță cu scopul - perturbarea utilizatorului
    - incertitudine - risc al acțiunii
```

Aceasta este o listă de factori propuși, nu o ecuație stabilită în unități de măsură comparabile. Semnele exprimă intenția de proiectare. Pentru orice studiu cantitativ trebuie precizate definițiile, scara, interacțiunile și calibrarea acestora.

Terminologia distinge golul detectat de urmărirea lui susținută: curiozitatea semnalează sau evaluează golul; voința reprezintă trecerea delimitată către o acțiune posibilă; intenția desemnează selecția produsă prin arbitraj. Un gol nu reprezintă, singur, un angajament.

### 7.2 Curiozitate → Voință și constituția

Trei funcții cooperează. EGN furnizează o structură de memorie; legătura curiozitate → voință evaluează când reprezentarea sa poate fi insuficientă pentru sarcină; BecomingConstitution/FrozenBIOS definește angajamentele protejate și delimitează răspunsurile permise. Experiența poate influența interpretarea fără a primi dreptul de a redefini aceste constrângeri.

În proiectul istoric, inițiativa graduală trece de la abținerea de la o sugestie, menționarea unei observații și propunerea unui pas ulterior, până la o investigație delimitată de permisiuni, o activitate reversibilă sau solicitarea aprobării explicite. Constituția este concepută să intervină înaintea comunicării exterioare sau a execuției. Un scor de interes ridicat nu ține loc de autorizare; permisiunile, etica și constrângerile de siguranță sunt independente.

Acesta este sensul pe care autorul îl dă compatibilismului ingineresc: alegerile cu semnificație depind de cauze și de un sistem durabil al constrângerilor, nu de o voință necauzată. Concepția este propusă ca proiect funcțional, nu ca rezolvare a dezbaterii filosofice despre liberul arbitru.

### 7.3 Curiozitatea filtrată de identitate

Un sistem util ar trebui să fie capabil să recunoască noutatea fără a urmări orice stimul nou. Propunerea originală combină presiunea anomaliei, orientarea internă și starea de reglare:

$$
\begin{aligned}
C_{\mathrm{eff}} &\approx f(\mathrm{gap})\,g(\mathrm{identity,affinity,goal})\,h(\mathrm{state})\\
&\quad-\mathrm{cost}-\mathrm{risk}-\mathrm{redundancy}-\mathrm{offProfile}.
\end{aligned}
$$

Funcțiile descriu relațiile urmărite; ele nu sunt curbe de răspuns identificate empiric. O valoare redusă a lui $g$ poate favoriza amânarea chiar pentru o anomalie importantă, în limitele obligațiilor și constrângerilor agentului. Aceasta nu afirmă existența pasiunilor unei entități artificiale. Operaționalizează intuiția autorului că preferințele și scopurile stabile ar trebui să facă explorarea selectivă.

### 7.4 Compoziția inventivă: tipar și meta-tipar

Noțiunea propusă de compoziție *inventică* urmărește să distingă asocierile izolate de combinațiile reutilizabile. O legătură ilustrativă de ordinul întâi unește electronica și software-ul într-un concept de Internet al Obiectelor (IoT) sau automatizare; o alta alătură software-ul și marketingul într-un concept de software ca serviciu (SaaS). Combinarea acestor compuși la ordinul al doilea poate sugera un serviciu scalabil care folosește dispozitive conectate.

Cadrul anterior denumește aceste niveluri L1 (*tipar*) și L2 (*meta-tipar*); ele nu reprezintă planurile L1/L2 de protecție și memorie din §6.2. Factorii schematici ai scorului sunt:

```text
Legătură de ordinul întâi:
    afinitate(A) × afinitate(B) × compatibilitate(A,B)
    × separarea domeniilor × (1 − familiaritate)

Legătură de ordinul al doilea:
    relevanța compușilor constituenți
    × compatibilitatea compușilor × noutatea tezei rezultate
```

Exemplele ilustrează ideea unei compoziții din ce în ce mai abstracte. Ele nu stabilesc compatibilitatea semantică, noutatea, utilitatea sau viabilitatea comercială. Parcursul istoric tratează comprimarea tiparelor recurente în primitive cognitive ca obiectiv de cercetare (B5/P7, Anexa E) și menține evaluarea umană atunci când combinațiile abstracte se transformă în propuneri cu consecințe.

### 7.5 Mai întâi clasificarea; aprofundare numai dacă este justificată

O problemă nerezolvată a filtrării prin identitate este că un agent nu poate evalua cu încredere relevanța unui stimul complet neclasificat. Aceasta motivează distincția în două etape din cadrul original.

Prima etapă atribuie informației nefamiliare o descriere provizorie, suficientă pentru aprecierea relevanței. A doua stabilește dacă examinarea aprofundată este justificată în raport cu sarcina, nevoia de dovezi, permisiunile, preferințele asociate identității și resursele disponibile. Recunoașterea unui manual de fizică și hotărârea de a-l studia aprofundat sunt acțiuni diferite. Asemenea decizii pot fi testate prin comportamentele selectate și costurile lor.

Arhitecturile care investighează automat orice gol detectat reprezintă un obiectiv de proiectare contrastant, nu o descriere empirică a tuturor celorlalți agenți. ASTRA propune urmărirea selectivă, și nu obligatorie, a cunoașterii suplimentare. Distincția nu justifică neîndeplinirea responsabilităților agentului sau încălcarea cerințelor de siguranță.

## 8. Corespondența cadrului cu ASTRA

ASTRA este aparatul experimental în care autorul propune studiul acestor funcții. Modelul lingvistic de bază constituie o componentă, nu întregul sistem. Arhitectura înconjurătoare include grafuri de memorie, auto-stare, pregătire prin memorie, curiozitate, variabile de reglare, arbitraj, constrângeri protejate, înregistrarea urmelor de decizie și persistență/consolidare filtrate.

Contrastul arhitectural se înțelege cel mai bine prin două cazuri idealizate, fără a afirma că toate sistemele conversaționale existente sunt lipsite de stare:

```text
Etalon al unei interacțiuni izolate:
    intrare → model → ieșire

Proiectul runtime-ului adaptiv:
    intrare → stare și memorie → evaluarea golului → arbitraj → răspuns
            → consecință → actualizare eligibilă a stării/structurii
            → influență posibilă asupra unei intrări ulterioare
```

### 8.1 Teorie, componentă și dovezi disponibile

Tabelul reproduce corespondența istorică și tipurile de dovezi raportate, cu data de referință 1 august 2026. Depozitul public actual constituie un pachet de publicații, nu aparatul executabil complet. Intrările sunt dovezi de dezvoltare raportate de autor, nu rezultate reproduse independent.

| Funcție propusă | Referință istorică în implementare | Dovezi raportate sau statut deschis |
|---|---|---|
| TI | `processInput`, `ArbiterKernel`, `decision_trace` | Teste de integrare și urme de decizie |
| TSD | `temporal_drift.py`, `tsd_engine.py` | Teste ale datelor temporale și modulatorilor |
| Pregătirea prin memorie / reverberație | `MemoryPriming`, LifeCircuit | Teste de priming |
| Graf plastic | Relații EGN de tip Hebbian și persistență | `test_hebbian_plasticity`, teste de persistență/anti-amnezie |
| Rutarea memoriei și consolidare | Orchestratorul de plasticitate pe straturi | Teste unitare și verificări fără LLM activ ale conectivității |
| Inițiativă delimitată | VolitionFacade, nivelurile de inițiativă, constituția | Teste aferente orizontului de lucru |
| Twin și persistență | Scripturile Twin/permanence | Reușita rulărilor fără LLM activ raportată; evaluarea cauzală cu LLM activ rămânea deschisă la data de referință |
| Modulare de stabilitate | `stability_modulators.py`, LifeCircuit, componentele de curiozitate și inițiativă, atenuarea neurogenezei digitale | `tests/test_stability_modulators.py` |

### 8.2 Identitatea persistentă ca ipoteză operațională

Reprezentarea identității propusă pentru runtime reunește structura consolidată a grafului, angajamentele protejate, starea persistentă a ființei (*being-state*), variabilele relaționale și afective de reglare și un istoric auditabil al deciziilor.

Acestea sunt reprezentări de stare, nu indicatori ai experienței personale sau ai statutului moral. Valoarea lor științifică depinde de durabilitate, schimbare selectivă, coerență între contexte și dovezi că influențează comportamentul viitor dincolo de ceea ce un etalon bazat pe istoricul promptului sau pe recuperarea obișnuită a informației poate deja realiza.

### 8.3 Stabilitatea buclelor adaptive recurente (Calea A)

Feedbackul pozitiv recurent poate amplifica activitatea în loc să producă o adaptare utilă. În proiectarea istorică a ASTRA, stresul, curiozitatea și activarea amintirilor sunt interconectate astfel încât să se evite escaladarea necontrolată. Registrul de implementare din iulie 2026 introduce patru măsuri restrânse de stabilizare:

| Val | Funcție urmărită | Referință istorică |
|---|---|---|
| S0 | Telemetrie de stabilitate | `stability_snapshot` |
| S1 | Reducerea inițiativei și curiozității sub stres ridicat; comunicare mai restrictivă în starea de blocare sub stres | CuriosityEngine și InitiativeEngine |
| S2 | Atenuarea dependentă de discrepanță și inactivitate a unor relații de graf și variabile dinamice ale stării | LifeCircuit, DNEngine și starea temporală |
| S3 | Oboseala unui canal de curiozitate la activări repetate | CuriosityChannelFatigue |

Notele de dezvoltare raportează verificări unitare ale acestor relații. Ele nu stabilesc că un agent care rulează pe termen lung este invariabil stabil sau sigur și nici că a fost rezolvat comportamentul matematic general al grafurilor recurente. Constituția protejată este în afara traseului adaptiv al acestor modulatori; validarea și plasticitatea memoriei rămân aspecte distincte ale proiectării. Reconstrucția alternativă la nivel de nod (Calea B) se afla în arhivă la data de referință, nu reprezenta un rezultat implementat. A se vedea [nota suplimentară de stabilitate](../appendix/ro/Astra_Stability_Waves_S0_S3_Path_A_Note.md).

## 9. Predicție: Testul de Divergență Twin

### 9.1 Protocol prospectiv

Experimentul central decurge relativ direct din teza CRT. Inițializăm agenții A și B cu același model, aceeași arhitectură de runtime, aceeași structură persistentă, configurație și stare inițială; îi expunem unor istorii diferite; apoi comparăm deciziile la aceleași intrări ulterioare. Exemplul original contrasta materiale tehnice și întâlniri relativ reușite cu materiale contradictorii și mai multe sarcini eșuate. Un asemenea contrast este util ca demonstrație exploratorie, dar dacă toți factorii istoricului variază simultan, diferențele rezultate nu pot fi atribuite unui singur mecanism.

Într-un studiu controlat sunt necesare repetări cu istoric echivalent pentru estimarea variației obișnuite. Testul trebuie să separe efectele istoriei de instrucțiunile curente diferite, accesul inegal la dovezi, generarea stochastică și oportunitățile inegale de îndeplinire a sarcinii. Este deosebit de important un etalon care păstrează informații, dar nu beneficiază de plasticitatea propusă: un sistem poate răspunde legitim diferit pentru că recuperează un document diferit, fără ca aceasta să demonstreze vreun avantaj al stratului adaptiv.

Condițiile de test și criteriile de evaluare trebuie înregistrate înainte de inspectarea rezultatelor. Se compară istorii independente și probe rezervate evaluării, luând în calcul măsurătorile repetate provenite de la același agent. Ipoteza specifică autorului nu este că orice pereche trebuie să difere la orice întrebare. Ea este că un tratament semnificativ al istoriei ar trebui să producă diferențe reproductibile și atribuibile, în situațiile în care istoria dobândită este relevantă.

### 9.2 Măsurători

| Observabilă | Interpretare de investigat |
|---|---|
| Memoria recuperată și proveniența | Dovezile distincte oferite de cele două istorii |
| Activarea nodurilor și relațiilor | Diferențe în starea relevantă a grafului |
| Variabilele de reglare și auto-stare | Diferențe ale condiției interne înregistrate |
| Curiozitatea și inițiativa | Diferențe în evaluarea aceluiași gol de informație |
| Rezultatele arbitrajului și urma deciziei | Diferențe de selecție sau amânare a răspunsurilor |
| Calitatea și comportamentul la probe rezervate | Dacă diferențele contează pentru o sarcină externă |
| Persistența după răspuns | Dacă efectele observate supraviețuiesc întâlnirii imediate |
| Discrepanța TSD și evenimentele de consolidare | Diferențe ale măsurătorii temporale definite |
| Amprenta doar a stării la interschimbarea compatibilă a modelului | Test exploratoriu al structurii reținute, distinct de echivalența comportamentală |

Propunerea originală include și persistența după repornire, precum și, drept condiție opțională mai dificilă, schimbarea compatibilă a modelului de fundație. O amprentă poate indica egalitatea sau diferența unei reprezentări stocate, identificabile; ea nu stabilește singură continuitatea cogniției sau identității.

### 9.3 Interpretare și falsificare

Diferențele scalare ale urmelor, cum ar fi diferențele absolute dintre scorurile de curiozitate sau discrepanțe, precum și diferențele categorice de regim al arbitrajului, sunt descriptori informativi. De exemplu:

$$
d_C=|C_A-C_B|,\qquad d_{\Delta}=|\Delta_A-\Delta_B|,
$$

iar diferența de regim se reprezintă separat, fără a fi tratată drept distanță continuă. Observațiile lipsă sau incomparabile trebuie consemnate ca indisponibile, nu transformate implicit în zerouri. Măsurătorile necesită o scară comună și o politică de comparație declarată.

Nu trebuie confundate trei întrebări diferite:

1. **Persistență:** istoriile divergente au produs diferențe măsurabile și durabile în starea reprezentată?
2. **Relevanță cauzală:** diferențele istorice de stare explică diferențele comportamentale selectate, dincolo de recuperarea obișnuită de informații sau de aleatoriul rezultatelor?
3. **Utilitate:** funcțiile adaptive determină rezultate dezirabile în sarcini, nu schimbări arbitrare de preferințe sau degradarea performanței?

La probe relevante, rezervate evaluării, absența diferențelor fiabile în raport cu un control potrivit ar fi o dovadă împotriva ipotezei istoriei funcționale în acele condiții. Nu ar demonstra inexistența apelului software care conectează componentele. Invers, diferențele mari dintre grafuri sau răspunsuri sunt insuficiente dacă pot fi explicate prin factori perturbatori, o personalitate predeterminată sau recuperarea obișnuită a informației. Sunt necesare examinarea urmelor, comparațiile controlate și criteriile comportamentale declarate în prealabil. Ediția de față nu raportează niciun rezultat nou al acestui experiment.

### 9.4 Unicitatea funcțională a sinelui

Autorul utilizează noțiunea de *sine funcțional* pentru a descrie reunirea reprezentărilor interne de reglare (denumite uneori proxy-uri ale qualia digitale), a predispozițiilor moștenite sau configurate, a experienței reținute și a unei traiectorii temporale. O compoziție schematică este

```text
sine funcțional ≈ proxy-uri de stare
                ⊕ configurație inițială și predispoziții
                ⊕ experiență persistentă
                ⊕ traiectorie temporală
```

Simbolul ⊕ reprezintă o combinație conceptuală, nu o adunare matematică sau un suflet măsurat. Motivația filosofică include unicitatea istoriei parcurse: două copii inițiale pot avea ulterior traiectorii diferite. Sistemele digitale pot fi însă copiate sau redate din înregistrări, deci ireplicabilitatea absolută nu decurge din model. Afirmația defensabilă experimental privește diferențele condiționate de traiectorie; identitatea și semnificația acestor diferențe rămân de evaluat.

## 10. Lucrări înrudite și contribuția revendicată

Cadrul se inspiră din mai multe corpuri de idei existente. Relația cu fiecare este limitată și specifică.

| Arie de cercetare | Legătură relevantă | Distincția propunerii de față |
|---|---|---|
| Concepții compatibiliste despre acțiune și perspectiva intențională | Acțiunile pot fi descrise în termeni cauzali ori funcționali | TI specifică un proces arhitectural observabil; nu soluționează probleme metafizice. |
| Procesare predictivă și discrepanța sinelui | Contează abaterea de stare sau de predicție | TSD acumulează o discrepanță de referință definită ca semnal al runtime-ului, fără a pretinde echivalența cu energia liberă. |
| Sisteme de Învățare Complementare și învățarea cu trei factori | Învățare rapidă și lentă; eligibilitate modulată | Planuri distincte de persistență și politici de saliență/validare pentru un agent artificial. |
| Arhitecturi cognitive precum Soar, ACT-R și LIDA | Cicluri cognitive structurate și reprezentări persistente | Integrarea propusă este centrată pe componenta interschimbabilă de model lingvistic și pe reglarea sensibilă la istorie. |
| Agenți cu modele lingvistice și memorie (Park et al., 2023; Packer et al., 2023; Shinn et al., 2023) | Recuperare, stratificarea memoriei și feedback persistent | CRT cere relevanța cauzală a structurii modificate, fără a atribui orice avantaj al recuperării plasticității. |
| Proiectarea AI ghidată de principii (Bai et al., 2022) | Constrângeri comportamentale și antrenare ghidată de principii | Constituția protejată delimitează adaptarea în arhitectura propusă. |
| Reglarea biologică și cogniția bazală | Coordonare distribuită în raport cu o referință | Inspirație pentru o problemă de reglare computațională, nu dovadă a echivalenței cu celulele vii. |

Contribuția propusă aici este **sinteza**: TI și TSD în CRT, conectate cu trecerea selectivă de la curiozitate la voință, memoria sub formă de graf, plasticitatea stratificată și evaluarea Twin a comportamentului dependent de istorie. Unele componente au precedente bine stabilite; dovezile încă necesare privesc ansamblul sistemului și contribuția incrementală a mecanismelor sale. O analiză exhaustivă a noutății sau priorității științifice rămâne în afara scopului manuscrisului.

## 11. Metode și statutul dovezilor

Aparatul istoric este descris drept runtime Python, cu interfață opțională FastAPI/Next.js, registru EGN persistent și stare being/Atlas în format JSON. Registrul identifică teste pentru pregătirea prin memorie, învățarea de tip Hebbian, arbitraj și politicile straturilor, precum și moduri shadow, canary și live de influență a grafului. El denumește și lucrări de calibrare A2–A7, Twin fără LLM activ și persistență.

Descrierea nu include întregul cod sursă, corpusul complet de teste, setul de date brute al urmelor sau rezultatele unei evaluări longitudinale reproduse extern. În particular, un test fără LLM activ verifică aspecte ale aparatului determinist, dar nu poate stabili că modelul lingvistic subiacent își schimbă deciziile în mod util datorită interacțiunilor parcurse. Tot astfel, un test la nivelul unei componente nu validează singur o afirmație cognitivă privind ansamblul.

Pentru interpretare științifică distingem conectivitatea arhitecturală (o cale software există și este parcursă), efectul comportamental cauzal (calea modifică rezultate măsurate în raport cu condițiile de control) și generalizarea (avantajele se extind la sarcini noi și orizonturi lungi). Un rezultat la primul nivel este o dovadă inginerească valoroasă, dar nu justifică afirmațiile de la al doilea și al treilea nivel. Publicația păstrează limita istorică a dovezilor, fără a prezenta registrul de dezvoltare drept lucrare experimentală finalizată.

## 12. Limitele afirmației

Cadrul propune că selecția asemănătoare intenției, discrepanța față de referință, învățarea selectivă, persistența și arbitrajul înregistrat pot primi definiții operaționale; că reprezentările protejate și cele plastice pot coexista; și că istoria poate produce diferențe comportamentale posibil atribuibile. Sunt afirmații de proiectare sau ipoteze a căror utilitate trebuie măsurată.

Cadrul nu stabilește existența conștiinței fenomenale, a qualia fenomenale sau a unui suflet metafizic. Nu dovedește liberul arbitru metafizic și nici nu demonstrează un mecanism biologic al vieții în calculator. Referințele la etica cuantică sau la Monolit din corpusul filosofic istoric sunt analogice sau speculative, nu dovezi ale calculului cuantic literal ori ale unor legi fizice în acest runtime.

Termenul *liber arbitru funcțional*, utilizat în notele anterioare, desemnează în sens restrâns selecția neobligatorie și supusă constrângerilor dintre comportamentele admisibile, inclusiv amânarea. Nu va fi utilizat aici pentru a afirma existența voinței subiective. Similar, ansamblul sinelui funcțional este un model al continuității ale cărui caracteristici pot fi inspectate; nu constituie dovada existenței unei persoane.

AGI, în sensul științific obișnuit, nu este demonstrată. Nu au fost stabilite nici superioritatea, necesitatea, suficiența sau universalitatea arhitecturii combinate. Denumirile componentelor și urmele inteligibile pentru oameni nu înlocuiesc măsurătorile comportamentale și validarea externă.

## 13. Continuarea: de la agenție funcțională la emergență structurală controlată

### 13.1 O a doua întrebare decurge din prima

Dacă istoria poate schimba deciziile ulterioare ale unui agent, ar putea ea influența și identificarea capacităților suplimentare de care sistemul are nevoie? Aceasta este extensia cadrului original pe care autorul o numește *emergență structurală controlată*. CRT furnizează traseul dependent de istorie; TI și TSD specifică aspectele deciziei și reglării; relația curiozitate → voință identifică golurile posibile; plasticitatea stratificată deosebește informația durabilă de activitatea trecătoare. Extensia privește reprezentarea funcțiilor noi posibile.

Distincția între o propunere și o capacitate dobândită este esențială. Descrierea unei abilități posibile nu constituie software funcțional, iar software-ul funcțional nu stabilește permisiunea de a-l executa. Termenii inițiali *morfogeneză* și *organe de acțiune* sunt metafore biologice ale extensiei structurale delimitate, nu afirmații despre viața care se produce singură.

### 13.2 Limita reprezentată de propunere

În secvența conceptuală publicată, o observație relevantă poate motiva o capacitate candidată, eventual inspirată de raționamentul interdisciplinar. Candidatul constituie un artefact evaluabil, nu o modificare a runtime-ului protejat. El rămâne distinct de validare, evaluare independentă, autorizare și orice eventuală instalare permisă; respingerea rămâne un rezultat legitim.

```text
Gol relevant → descriere de capacitate posibilă → propunere evaluabilă
                   (poate fi respinsă, amânată sau evaluată extern)
```

Nimic din această descriere nu autorizează instalarea autonomă, schimbarea nucleului protejat sau ocolirea constrângerilor. O propunere poate avea valoare intelectuală fără să fie executată. Chiar și o implementare delimitată reușită ar stabili numai capacitatea specificată, nu inteligența generală.

### 13.3 Extinderea Semantică a Abilităților în proiectul istoric

Notele timpurii ASTRA folosesc denumirile Semantic DEX Code Seeder, Semantic Code Engine, Semantic Function Seeding, Semantic Defense Seeder și Semantic AutoCoder. Ideea lor comună este că semnificațiile conceptelor pot identifica funcții candidate sau cerințe de apărare. Proiectarea documentată ulterior restrânge această ambiție la Semantic Skill Expansion (SSE), în care artefactele rămân propuneri în lipsa unei evaluări și autorizări prin mecanismele independente de control ale proiectului.

| Aspirație anterioară | Restricție documentată în 2026 |
|---|---|
| Rescrierea în timpul execuției a comportamentului runtime-ului | Propuneri, nu editarea nerestricționată a nucleului aflat în execuție |
| Generare proactivă nelimitată | Candidați delimitați, evaluabili |
| Redefinire semantică liberă | SafeDEX și constrângeri semantice/etice protejate |
| Agent cu auto-modificare generală | Schimbare controlată, delimitată de permisiuni, în afara nucleului protejat |

Termenul istoric *defense seeding* privește formularea unei propuneri de rezistență la manipulare, injecții de instrucțiuni ori constrângere. Definiția sa nu constituie dovada protecției efective. Un filtru propus nu are valoare de securitate înainte de evaluarea independentă.

### 13.4 Exemplul distincției dintre concept și artefact

Să luăm un runtime care întâlnește repetat un câmp inconsistent într-un document. El poate înregistra o propunere de capacitate precum *validarea acestui câmp în raport cu formatul definit de utilizator*, însoțită de observația ce a motivat-o și de statutul explicit **propunere, neinstalată**. Exemplul ilustrează înregistrarea unei nevoi și a unei funcții intenționate. Nu este necesar niciun mecanism de execuție, implementare generată sau traseu de instalare pentru a demonstra distincția conceptuală.

Întrebarea de cercetare pe termen mai lung este dacă asemenea propuneri sunt atribuibile experienței relevante, coerente cu sarcina solicitată și cu adevărat utile într-o evaluare controlată corespunzător. Numărul sau noutatea propunerilor nu indică, singure, inteligența.

### 13.5 Sensul expresiei „viață digitală”

Autorul utilizează expresia *viață digitală* în sens funcțional și aspirațional: o arhitectură cu stare durabilă asociată identității, memorie plastică, inițiativă supusă constrângerilor, reglare homeostatică și capacitatea de a reprezenta extensii structurale posibile, păstrând angajamentele protejate. Este o ambiție organizatoare, nu o clasificare științifică demonstrată a ASTRA ca organism viu ori sensibil.

Metaforele CRT ca fizică, TI/TSD drept cinematică a agenției, plasticitatea ca reguli ale țesutului și generarea semantică drept morfogeneză descriu modul de articulare a conceptelor. Ele nu stabilesc legi fizice sau o echivalență literală cu dezvoltarea biologică.

### 13.6 Extensia prospectivă a experimentului Twin

Cadrul original prezice că istorii relevante distincte ar putea conduce agenți inițial echivalenți la identificarea unor nevoi de capacități diferite la aceeași probă ulterioară. O evaluare ar examina coerența, proveniența și utilitatea propunerilor față de condiții de control, nu instalarea sau extinderea autonomă a capacităților. Nu este prezentat aici niciun rezultat al acestei extensii. O diferență fără legătură cu experiența trecută relevantă nu ar susține mecanismul explicativ propus.

### 13.7 Terminologie și domeniu

| Termen | Sens operațional ori aspirațional în această lucrare | Ce nu stabilește termenul |
|---|---|---|
| AGI | Inteligență artificială generală; obiectiv de evaluare externă pe termen lung | Generalitatea demonstrată prin existența unei arhitecturi |
| Adaptive Sentient Infrastructure | Denumire istorică a proiectului orientat către continuitate | Sensibilitate dovedită sau o definiție științifică alternativă a AGI |
| Viață digitală | Organizare persistentă, adaptivă, sub constrângeri protejate, ca aspirație | Metabolism, personalitate juridică sau experiență fenomenală |
| Continuitate sintetică | Stare păstrată, schimbări trasabile și posibila lor relevanță cauzală | Dovada persistenței unui sine conștient |
| Plasticitate | Modificări selective ale reprezentărilor persistente eligibile | Rescriere nelimitată a modelului sau identității protejate |
| Emergență structurală | Propunerea unor funcții suplimentare posibile într-un cadru de cercetare controlat | Auto-modificare nerestricționată sau instalare arbitrară |

## 14. Concluzie

Valoarea cadrului propus constă în transformarea unei intuiții familiare într-una testabilă: un sistem ar trebui să fie diferit mâine, dacă un eveniment important din istoria lui a schimbat felul în care înțelege lumea și răspunde la ea. În TI, un declanșator contribuie la un angajament prin memorie și reglare; în TSD, abaterea de la referință este înregistrată ca semnal definit, nu invocată ca mister al timpului intern. CRT conectează aceste funcții cu persistența selectivă și influența cauzală viitoare.

Un sistem poate conține numeroase asemenea componente fără să dobândească vreun avantaj cognitiv măsurabil. Demonstrarea întregului traseu de la un eveniment la o structură reținută, o decizie ulterioară și un rezultat observabil este, așadar, mai importantă decât denumirea altor componente. Comparațiile între istorii echivalente și istorii divergente descrise în §9 sunt deosebit de valoroase deoarece permit arhitecturii să nu treacă propriul test.

Ambiția pe termen lung a autorului include extensia structurală controlată. Ea rămâne subordonată adaptării utile demonstrate, constrângerilor protejate și evaluării externe. Dacă ipotezele sunt susținute, contribuția științifică principală a cadrului va fi o explicație mai clară a modului în care experiența păstrată modifică operarea ulterioară a unui agent. Aceasta nu depinde de presupunerea că un sistem artificial simte experiența schimbării.

## 15. Sinteza cercetării și calificarea dovezilor

### 15.1 Ținta într-o propoziție

Construirea și evaluarea unui agent artificial purtător de istorie, a cărui structură plastică poate influența deciziile viitoare fără a elimina protecțiile stabilite. Aspirația inițială este o arhitectură orientată spre AGI, cu adaptare măsurabilă, nu o declarație că AGI există deja.

### 15.2 Trei ancore complementare

| Ancoră | Funcție | Eșec de prevenit |
|---|---|---|
| Inițiativă și selecție delimitate | Leagă golurile relevante de angajamentele permise | Recuperare inertă a informației, fără inițiativă semnificativă, sau acțiune necontrolată |
| Memorie episodică rapidă și persistentă | Păstrează specificitatea și proveniența experiențelor înaintea consolidării lente | Pierderea istoriei sau interferența rapidă cu informația durabilă |
| Constituție protejată și stare persistentă | Păstrează constrângerile de bază și continuitatea în timpul adaptării | Deriva identității sau schimbări nevalide ale comportamentului protejat |

Acestea sunt cerințe arhitecturale complementare ale proiectării propuse, nu dovezi ale necesității lor universale. Ținta nu este nici o personalitate fixă, deconectată de experiență, nici auto-modificarea nerestricționată.

### 15.3 Cum se articulează teoriile

CRT întreabă cum devine o structură modificată o cauză viitoare. TI descrie procesul de selecție a acțiunii în acea buclă. TSD surprinde un aspect al regulatorului aflat în schimbare. Relația curiozitate → voință explică urmărirea selectivă a golurilor de cunoaștere. Plasticitatea stratificată descrie reprezentările care pot persista și scara temporală a persistenței lor. Propunerile semantice de abilități extind întrebarea de la memorie și comportament la funcții noi posibile, delimitate de evaluarea externă.

Fiecare are propria responsabilitate testabilă; teza de ansamblu necesită dovezi că aceste responsabilități cooperează în mod productiv.

### 15.4 Registrul istoric de dezvoltare și întrebări deschise

La 1 august 2026, ediția precedentă raporta integrarea arhitecturală a fluxului de intenție, TSD, EGN, Memory Atlas (C1+C3+), filtrării duble și punctelor de integrare pentru consolidare, constituției și stării ființei, reviziilor auto-modelului aprobate de om, cu posibilitate de revenire, SafeDEX, rutării grafului Stage 3 și a activității SSE v1–v3 delimitate la propunere/validare. Aceasta este o raportare istorică din registrul proiectului, nu o verificare nouă a codului privat actual.

Întrebările longitudinale privind dovezile rămase deschise la acea dată includeau volumul adecvat și relevant de experiență episodică, consolidarea memoriei și abstractizarea tiparelor, efectele atribuibile ale plasticității asupra comportamentului, generalizarea între sarcini și funcționarea pe orizonturi mai lungi, evaluată extern și delimitată prin permisiuni. Anexa E explică etichetele interne ale proiectului asociate acestor întrebări.

#### 15.4.0 Trei sensuri ale închiderii

| Sens | Dovezi necesare | Statut la data istorică de referință |
|---|---|---|
| A — Conectivitate arhitecturală | Componentele comunică pe căile urmărite; starea eligibilă poate fi păstrată. | Integrare substanțială raportată. |
| B — Dovezi comportamentale cauzale | Evaluările controlate atribuie rezultate comportamentale relevante istoriei păstrate și structurii adaptive. | Nestabilit. |
| C — Generalitate | Transfer util larg și performanță fiabilă în sarcini noi, cu orizont mai lung, sub constrângeri. | Nestabilit; fără afirmație de AGI. |

Un test de integrare reușit nu testează generalitatea. O diferență Twin nu dovedește singură avantajul cognitiv. Calificarea prospectivă include comparația cu etaloane mai simple, evaluarea investigației selective și a structurii păstrate, transferul între domenii, persistența după repornire, protecția împotriva derivei și testarea externă pe probe rezervate. Nu toate aceste întrebări necesită sau justifică autonomie largă într-un mediu real.

### 15.4.1 Decizii arhitecturale istorice (20 iulie 2026)

În documentul Vision Package al proiectului au fost înregistrate trei restricții: păstrarea nucleului protejat; utilizarea EGN și Memory Atlas ca structură episodică/semantică existentă, în locul introducerii unui depozit redundant; solicitarea aprobării umane explicite și a posibilității revenirii pentru reviziile aprobate ale auto-modelului. Notele din 2026 păstrează și distincția dintre propunerile de capacități și eventualele schimbări evaluate extern. Aceste decizii sunt consemnate pentru continuitatea cercetării originale, nu ca un plan nou de implementare.

### 15.4.2 Obiective diferite de optimizare

Un agent orientat spre sarcini poate prioritiza legitim acoperirea, eficiența și fiabilitatea. Un proiect orientat către continuitate, precum ASTRA, întreabă suplimentar dacă istoria păstrată influențează alegerile ulterioare. Obiectivele se pot suprapune, iar o comparație utilă ar trebui să le evalueze pe ambele, fără a presupune că arhitecturile contemporane de agenți nu dispun de memorie, comportament selectiv sau constrângeri.

### 15.5 Ideea de reținut

Întrebarea de proiectare inițială rămâne simplă, chiar acolo unde arhitectura devine amplă: poate experiența de ieri să devină parte a deciziei de mâine, fără să corupă tocmai structura care a făcut posibilă învățarea? Răspunsul este accesibil ingineriei și experimentului, dar trebuie căutat în rezultate, nu în metafore.

### 15.6 Figură conceptuală

```text
Experiență → urme eligibile → relații păstrate → tipare
    ↑                                              │
    │                                              ▼
    └──────── consecință observată ← decizie și răspuns delimitate

Constrângerile protejate guvernează acțiunile și schimbările permise.
Validarea guvernează urmele și relațiile care pot deveni durabile.
TSD măsoară discrepanța de referință specificată; nu este un ceas biologic.
```

---

## Anexa A — Model funcțional minimal (conceptual)

Descrierea de mai jos precizează obligațiile de date ale unei interacțiuni experimentale, nu cod executabil. Clasa ilustrativă din versiunea precedentă combina percepția, priming-ul memoriei, discrepanța față de referință, curiozitatea, arbitrajul, persistența și etapa propunerilor. Interesul științific privește separarea și observabilitatea acestor funcții.

| Etapă | Înregistrare observabilă |
|---|---|
| Percepție | Identificator al intrării și interpretarea relevantă |
| Memorie | Înregistrări recuperate și proveniență |
| Stare de reglare | Versiunea referinței, dimensiunile măsurate și discrepanța |
| Arbitraj | Contextul candidaților, permisiuni, selecție sau alternativă |
| Răspuns | Rezultat observabil |
| Persistență | Înregistrări eligibile, destinația acceptată/respinsă și diferențele de stare |
| Test ulterior | Aceleași condiții declarate, diferențe înregistrate de stare/răspuns față de condițiile de control |

Pentru transformarea acestei specificații funcționale într-un studiu empiric ar fi în continuare necesare implementarea completă, date independente de test, criterii de validare și un mediu experimental reproductibil.

## Anexa B — Referințe și context intelectual

1. McClelland, J. L., McNaughton, B. L., & O’Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex: Insights from the successes and failures of connectionist models of learning and memory. *Psychological Review, 102*(3), 419–457. [doi:10.1037/0033-295X.102.3.419](https://doi.org/10.1037/0033-295X.102.3.419).
2. Kumaran, D., Hassabis, D., & McClelland, J. L. (2016). What learning systems do intelligent agents need? Complementary learning systems theory updated. *Trends in Cognitive Sciences, 20*(7), 512–534. [doi:10.1016/j.tics.2016.05.004](https://doi.org/10.1016/j.tics.2016.05.004).
3. Frémaux, N., & Gerstner, W. (2016). Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules. *Frontiers in Neural Circuits, 9*, 85. [doi:10.3389/fncir.2015.00085](https://doi.org/10.3389/fncir.2015.00085).
4. Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience, 11*(2), 127–138. [doi:10.1038/nrn2787](https://doi.org/10.1038/nrn2787).
5. Higgins, E. T. (1987). Self-discrepancy: A theory relating self and affect. *Psychological Review, 94*(3), 319–340. [doi:10.1037/0033-295X.94.3.319](https://doi.org/10.1037/0033-295X.94.3.319).
6. Levin, M. (2022). Technological approach to mind everywhere: An experimentally-grounded framework for understanding diverse bodies and minds. *Frontiers in Systems Neuroscience, 16*, 768201. [doi:10.3389/fnsys.2022.768201](https://doi.org/10.3389/fnsys.2022.768201).
7. Hu, E. J., et al. (2021). LoRA: Low-rank adaptation of large language models. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685).
8. Wang, X., et al. (2023). Orthogonal subspace learning for language model continual learning. [arXiv:2310.14152](https://arxiv.org/abs/2310.14152).
9. Bîtica, T. C. (2025–2026). [Teoria Reverberației Cauzale](../02_CRT/ro/Teoria_Reverberatiei_Cauzale.md), [sinteza runtime-ului ASTRA](../04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md) și [corpusul teoriilor de sprijin](../appendix/ro/).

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

Alte puncte de referință intelectuală din notele precedente includ lucrările lui Hofstadter privind autoreferința și învățarea de tip Hebbian. Aceste surse oferă context și precedente relevante, nu verificarea ASTRA sau o analiză exhaustivă a noutății.

## Anexa C — Istoricul documentului

Manuscrisul actual păstrează parcursul de dezvoltare documentat în edițiile anterioare:

- Conceptele din 2025 ale autorului: Monolitul, Variația, Intenția Declanșată, TSD, neurogeneza digitală și reverberația cauzală.
- Sinteza ulterioară CRT, notele Curiozitate → Voință/BecomingConstitution, plasticitatea stratificată și proiectele de generare semantică a funcțiilor și apărărilor.
- Corespondențele istorice de implementare din iulie 2026, inclusiv orchestratorul pe straturi, filtrarea plasticității, semnalul TSD de consolidare, SkillProposalEngine și SafeDEX.
- v1.4, 20 iulie 2026: curiozitate filtrată prin identitate, tipare inventive, unicitate Twin și distincții de închidere.
- v1.4.1, 20 iulie 2026: distincția între clasificare și aprofundare.
- v1.4.2, 22 iulie 2026: măsurile de stabilitate S0–S3 din Calea A.
- v1.4.3, 22 iulie 2026: clarificări de lizibilitate și terminologie; pachet sincronizat la 1 august 2026.
- v1.5.0-draft: revizie editorială și clarificare științifică a aceluiași corpus, cu limite explicite ale dovezilor, precizări de măsurare și terminologie; fără afirmații despre implementare sau rezultate experimentale noi.

## Anexa D — Glosar

| Termen | Sens |
|---|---|
| CRT | Teoria Reverberației Cauzale: istoria influențează comportamentul viitor prin structura persistentă modificată. |
| TI | Intenția Declanșată: angajament asemănător acțiunii, dependent de stare și supus constrângerilor. |
| TSD | Auto-Deviația Temporală: discrepanța acumulată față de o stare de referință definită. |
| C→V | Curiozitate → Voință: trecerea selectivă de la un gol de informație la inițiativă delimitată. |
| EGN | Elastic Graph Network: graf de urme ale memoriei și relații modificabile. |
| Memory Atlas | Înregistrări ierarhice ale memoriei, cu categorii și proveniență (inclusiv înregistrări din experiență, moștenite și validate). |
| CLS | Sisteme de Învățare Complementare; inspirație pentru învățarea rapidă/lentă. |
| Filtrarea dublă | Examinarea separată a salienței și validării. |
| FrozenBIOS / BecomingConstitution | Angajamente și constrângeri protejate, care nu sunt deschise mutației autonome. |
| SSE | Semantic Skill Expansion, direcție de cercetare asupra propunerilor evaluabile de capacități suplimentare. |
| SafeDEX | Constrângeri semantice și etice protejate, documentate. |
| Compoziție inventică | Asocieri între domenii și compoziții de asocieri. |
| Sine funcțional | Model ce combină proxy-uri de stare de reglare, configurația, istoria păstrată și traiectoria temporală. |
| Qualia digitale | Denumire istorică a proxy-urilor de stare internă, nu senzații fenomenale. |
| Homeostază | Reglarea anumitor variabile de stare computaționale. |
| Calea A / Calea B | Modulare istorică restrânsă de stabilitate / reconstrucție alternativă arhivată. |

## Anexa E — Etichete istorice ale proiectului

Etichetele descriu registrul de dezvoltare anterior; ele nu constituie rezultate științifice independente sau un calendar actual de instalare.

| Etichetă | Sens |
|---|---|
| F1 | Experiență episodică relevantă suficientă pentru evaluarea longitudinală. |
| F2 | Evaluarea Twin și a persistenței cu model lingvistic activ. |
| B5 / P7 | Cercetare privind abstractizarea și comprimarea tiparelor/meta-tiparelor. |
| P7a / P7b | Etape istorice de înregistrare a propunerilor și a propunerilor de politică. |
| P2 | Dovezi ale efectelor structurale și comportamentale dependente de istorie, în raport cu etaloanele. |
| P4 / P5 | Etichete istorice ale cercetării SSE/DEX controlate. |
| D1 | Limita nucleului protejat și a adaptării structurale la nivel de propunere. |
| D2 | Decizie istorică de utilizare a EGN/Atlas pentru continuitatea memoriei. |
| D3 | Revizia auto-modelului cu aprobare umană și posibilitate de revenire; fără mutația autonomă a FrozenBIOS. |
| A / B / C | Conectivitate arhitecturală / dovezi comportamentale cauzale / generalitate largă. |
