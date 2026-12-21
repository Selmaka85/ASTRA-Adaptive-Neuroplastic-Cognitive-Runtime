# De la curiozitate la voință și BecomingConstitution: inițiativă delimitată și identitate

**Autor:** Teodor Cătălin Bîtica  
**Perioada documentului original:** 2026-06 – 2026-08-01  
**Statutul documentului:** Propunere arhitecturală (iunie 2026), cu istoric de implementare până la 2026-08-01  
**Ediție editorială:** 1.5.0-draft  
**Licență:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. Motivație

Problema pe care am urmărit să o abordez nu era adăugarea unei personalități simulate unui agent și nici determinarea lui să acționeze fără constrângeri. Era explicarea modului în care un sistem ar putea iniția o investigație fără o instrucțiune primită exact în acel moment, rămânând totodată răspunzător în raport cu un set stabil de condiții de guvernanță.

Într-un agent adaptiv, o nepotrivire între situația curentă și o reprezentare internă poate constitui un gol de cunoaștere. Dacă discrepanța este relevantă, persistentă și nerezolvată, sistemul poate avea un motiv pentru a investiga. Informațiile rezultate din investigație pot modifica la rândul lor reprezentările de care depind deciziile ulterioare. Arhitectura propusă Curiosity-to-Volition leagă acest proces de o constituție fundamentală distinctă.

Numesc această combinație agenție delimitată. Rezultatul vizat nu este liberul arbitru metafizic și nici conștiința demonstrată. Este un proces funcțional a cărui dependență de stare, memorie, relevanță și guvernanță poate fi investigată. Curiozitatea, învățarea activă, eroarea de predicție și guvernanța etică au tradiții importante de cercetare; nota descrie sinteza propusă pentru A.S.T.R.A., nu revendică inventarea domeniilor respective.

## 2. Trei roluri complementare

| Componentă | Întrebare |
|---|---|
| Elastic Graph Network (EGN) | Ce reprezintă agentul intern și unde este reprezentarea insuficientă? |
| Curiosity-to-Volition | Când justifică o discrepanță o investigație suplimentară sau o inițiativă limitată? |
| BecomingConstitution | Ce trebuie să rămână invariant în timp ce reprezentările adaptive se schimbă? |

Rolurile abordează componente diferite ale aceluiași proces. O reprezentare internă fără mecanism de investigație poate rămâne pasivă. Inițiativa fără o reprezentare bazată pe dovezi are puține temeiuri de evaluare. Plasticitatea fără constrângeri poate submina angajamentele comportamentale stabile ale sistemului.

## 3. De la golul de cunoaștere la inițiativă

Analogia umană de la care am pornit este copilul care întâlnește un animal necunoscut și începe să distingă trăsăturile recurente de detaliile irelevante. Interpretarea provizorie se revizuiește pe măsură ce apar observații noi. Analogia nu presupune că graful artificial învață în același mod ca un creier biologic.

Nota anterioară despre curiozitate descria stimulul, predispoziția, variația, memoria și starea internă drept factori ai curiozității. În propunerea EGN, graful oferă o reprezentare semantică internă în interiorul căreia o intrare necunoscută sau inconsistentă poate fi identificată ca anomalie. O reprezentare provizorie poate rămâne tranzitorie, poate primi consolidare justificată sau se poate degrada în absența dovezilor care să o susțină.

Succesiunea conceptuală istorică este:

```text
Stimul → activarea grafului → gol de cunoaștere / anomalie
→ curiozitate → propunere de explorare
→ reprezentare provizorie → consolidare sau degradare
→ dovezi privind identitatea adaptivă → evaluarea inițiativei
→ filtru constituțional → răspuns autorizat → feedback
```

Este o hartă funcțională, nu o garanție că fiecare anomalie reclamă o acțiune. Nici actualizarea dovezilor privind identitatea adaptivă nu presupune modificarea constituției fundamentale.

## 4. Scoruri euristice

Modelul conceptual din 2026 propunea două scoruri aditive. Mărimile denumite reprezintă caracteristici destinate evaluării; formula nu furnizează de la sine unitățile, normalizarea, ponderile sau calibrarea lor.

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

Scopul scorurilor distincte este delimitarea evaluării discrepanței de evaluarea justificării unui răspuns. Un semnal de noutate nu este suficient singur. Folosirea conceptuală a termenului *determinist* privește regula decizională evaluată pentru intrări, stare și configurație specificate. Nu implică faptul că un runtime întreg, bazat pe LLM, ar fi determinist.

## 5. Evaluarea constituțională și nivelurile

Proiectarea istorică plasează evaluarea constituțională înaintea emiterii inițiativei, incluzând observațiile și propunerile, nu numai înaintea execuției. Prin urmare, nivelul inițiativei nu constituie el însuși permisiune.

| Interval al scorului (praguri conceptuale) | Nivel | Clasă de răspuns vizată |
|---|---:|---|
| Sub T0 | 0 | Nu se emite inițiativă |
| T0–T1 | 1 | Menționarea unei observații |
| T1–T2 | 2 | Propunerea unui pas ulterior |
| T2–T3 | 3 | Investigație autorizată numai pentru citire |
| T3–T4 | 4 | Schimbare autorizată, limitată și reversibilă |
| T4 sau superior | 5 | Solicitarea aprobării explicite pentru o schimbare substanțială |

Un scor nu trebuie să autorizeze activități care depășesc permisiunile agentului. Filtrul poate bloca sau limita nivelul emis. Selectarea pragurilor era destinată calibrării, nu deducerii din tabelul ilustrativ. O propunere obișnuită de nivel inferior ar putea identifica o sarcină lipsă dintr-un site și întreba utilizatorul dacă dorește rezolvarea ei; nu ar executa singură o modificare neaprobată.

## 6. BecomingConstitution: nucleul formativ

Metafora românească de la care a pornit constituția este *cei șapte ani de acasă*, expresie pentru educația formativă pe care copilul o primește înainte de intrarea într-un mediu social mai amplu. Analogia sugerează că un sistem adaptiv poate dobândi abilități și reprezentări fără ca angajamentele sale comportamentale fundamentale să fie supuse aceleiași plasticități.

Am comparat acest nucleu și cu BIOS-ul unui calculator. Analogia este limitată: BIOS-ul nu conține un caracter moral, ci ilustrează un set de condiții fundamentale distinct de modificările obișnuite ale aplicațiilor. În runtime-ul propus, BecomingConstitution și FrozenBIOS delimitează acel strat stabil de starea adaptabilă.

Este o expresie inginerească a unei intuiții compatibiliste: existența constrângerilor nu exclude o gamă semnificativă de alegeri în interiorul lor. Nu rezolvă problema filosofică a libertății. Constitutional AI este un termen de comparație relevant, deoarece ambele abordări privesc principii care influențează comportamentul modelelor. Distincția propusă aici este un filtru explicit la nivelul runtime-ului, separat de substratul adaptiv de cunoaștere. Ea este arhitecturală, nu o afirmație comparativă de performanță.

## 7. Convergența semnificativă

Un graf poate crește fără a deveni mai util. O structură internă recurentă poate înregistra o relație autentică, o asociere redundantă sau o eroare persistentă. Am propus, prin urmare, evaluarea consolidării în raport cu recurența, predicția, contradicțiile, reutilizarea utilă, feedback-ul și degradarea.

Euristica inițială pentru stabilitatea conceptelor era:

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

Întrebarea este dacă structurile acumulate contribuie demonstrabil la performanța în sarcini și la consistența sistemului. Depășirea unui prag al scorului propus nu dovedește, singură, validitatea structurii. Proiectarea distingea conceptele provizorii de cele reținute și lua în considerare degradarea sau eliminarea celor care nu îndeplineau criteriile de consolidare.

Direcțiile înrudite menționate în documentul inițial erau ideile lui Schmidhuber privind progresul compresiei, motivația intrinsecă bazată pe eroarea predicției la Pathak și colaboratorii săi (ICM), procesarea predictivă și abordările bazate pe energia liberă asociate lui Friston, memoria temporală ierarhică a lui Hawkins și Constitutional AI. Arhitectura de față combină idei motivate de acele domenii și de cadrul A.S.T.R.A. existent; nu raportează experimente comparative cu ele.

## 8. Istoricul implementării și calificarea afirmațiilor

Tabelul următor redă conținutul esențial al tabelelor de stare din iunie–august 2026. Sunt afirmații privind instantaneul implementării din acea perioadă, nu o inspecție actuală a runtime-ului privat.

| Suprafață | Modul / dovadă raportată | Statut istoric calificat |
|---|---|---|
| Curiozitate și detectarea anomaliilor | `CuriosityEngine`, `anomaly_detector.py`, `PredictionErrorEngine` | Componente implementate; traseu integral doar parțial |
| Graf semantic și legături Hebbiene | `egn_graph.py`, `DNEngine` | Componente implementate |
| Gol de cunoaștere către reprezentare provizorie | `CognitiveUniversalMapper`, `concept_stability.py` | Parțial; componenta stabilității raportată implementată |
| Fundație | `becoming_constitution.py`, `frozen_bios.py` | Implementate conform notei; calibrarea în experiență reală deschisă |
| Nivelurile inițiativei și ieșirea constituțională | `initiative_engine.py`, `constitutional_output_gate.py` | Filtru runtime și telemetrie raportate; domeniul/valoarea implicită a emiterii în conversație diferă între intrările datate |
| Voința unificată | `VolitionFacade`, `WillEngine`, FrozenBIOS | Traseu live delimitat raportat în nota din 2026-07-02 |
| Evenimente shadow și atlas de memorie | `shadow_event_log.py`, `memory_atlas.py`, `atlas_synonyms.py`, `sliding_window.py` | Componente raportate; calibrarea în experiență reală deschisă |
| Feedback de explorare și promovarea grafului | `exploration_feedback.py`, `graph_promotion_gate.py`, `stage3_readiness.py` | Implementare raportată în iulie; feedback efemer în calibrare; raportul nu este mecanismul runtime de rezolvare |
| Arbitrajul grafului | `graph_arbiter_mode.py`, `arbiter_kernel.py` | Conectare shadow/canary/live raportată; fallback păstrat |
| Puntea de insight | `insight_bridge_detector.py`, `learn_commit_to_egn` | Implementare raportată în iulie |
| Inițierea funcțiilor semantice | `skill_graph.py`, `skill_proposal_engine.py` | Traseu restrâns v1–v3: propunere, schelet în memorie, evaluare AST/compilare; fără instalare |
| Revizuirea modelului de sine | `self_model_revision_gate.py`, `identity_delta_engine.py` | Raportată cu aprobare umană explicită și rollback |
| Calibrarea Protocol A | `calibration_harness_v0.py` | 17/17 PASS raportat în iunie și menținut în iulie |

Nota sursă indică `tests/test_horizon_ab_modules.py` și cronologia implementării ca materiale de sprijin. Aceste artefacte nu sunt incluse în depozitul public. Coexistența descrierilor „live bounded” și „parțial” reflectă suprafețe și instantanee de implementare diferite; nu trebuie transformată într-o afirmație că inițiativa continuă nesupravegheată sau autoextinderea arhitecturală ar fi fost validate. Observarea shadow, limitele calibrate, evaluarea riscului și costului, consolidarea controlată și aprobarea umană a schimbărilor semnificative rămân esențiale în proiectarea descrisă.

## 9. Concluzie de cercetare

Contribuția propusă constă în organizarea unui proces al golului de cunoaștere, a reprezentării interne adaptive, a inițiativei delimitate și a constituției fundamentale într-o relație funcțională comună. Întrebarea de cercetare relevantă este dacă această relație produce schimbări comportamentale măsurabile, păstrând în același timp constrângerile urmărite. O diagramă arhitecturală completă sau un test de componentă trecut nu constituie dovezi suficiente ale acestui efect.

[Nota despre neurogeneza digitală și EGN v2](Digital_Neurogenesis_EGN_v2.md), [nota de stabilizare](Astra_Stability_Waves_S0_S3_Path_A_Note.md) și [sinteza runtime-ului](../../04_runtime_synthesis/ro/ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md) dezvoltă mecanismele înrudite.
