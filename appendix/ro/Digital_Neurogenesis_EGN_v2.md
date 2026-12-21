# Neurogeneza digitală și Elastic Graph Network (EGN): v2.0

**Autor:** Teodor Cătălin Bîtica  
**Perioada documentului original:** 2026-07  
**Statutul documentului:** Proiectare istorică a runtime-ului și instantaneu de implementare raportat în iulie 2026  
**Ediție editorială:** 1.5.0-draft  
**Licență:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## Rezumat

A doua ediție a neurogenezei digitale (DN) schimbă obiectul central al implementării: în loc să dezvolte tensori în interiorul modelului lingvistic, construiește un graf semantic persistent, extern modelului. Graful cuprinde reprezentări vectoriale, noduri candidate și confirmate, genealogie contextuală, muchii adaptive și înregistrări ale tranzițiilor. Conform notei de implementare din iulie 2026, candidații sunt evaluați de observatori afectivi, strategici și etici și sunt supuși mecanismelor de întreținere și filtrare. Ediția descrie proiectarea istorică și instantaneul raportat; nu formulează afirmații despre ultimul runtime privat sau despre prezența conștiinței fenomenale.

## 1. De ce un graf extern?

Lucrarea timpurie lua în considerare modificarea rețelei neuronale înseși. Proiectarea revizuită separă modelul verbal, care produce și interpretează limbaj, de o reprezentare adaptivă persistentă. Reprezentările contextuale pot fi stocate și asociate fără a modifica ponderile LLM-ului de bază. Distincția motivează utilizarea unui graf cu legături modificabile, alături de persistență, regăsire, întreținere și filtre explicite.

Aceasta poate contribui la abordarea diferențelor dintre contextul tranzitoriu al inferenței și experiența persistentă. Nu demonstrează superioritatea față de arhitecturile de memorie existente, generarea augmentată prin regăsire ori metodele de învățare continuă.

## 2. Semnificația operațională a neurogenezei

Implementarea raportată utiliza corespondențele următoare, în care fiecare termen desemnează calcul clasic, nu un proces biologic.

| Concept | Suprafața raportată în iulie 2026 |
|---|---|
| Naștere | `ElasticGraphNetwork.spawn()`, reprezentare candidată provizorie |
| Moștenire | `get_parents_for_context`, ascendență semantică bazată pe similaritate |
| Mutație | `_mutate_vector()`, perturbație vectorială reglată de starea afectivă |
| Colaps | Selecția candidaților prin evaluări ale observatorilor și veto |
| Integrare | `commit()`, nod în graf, genealogie și înregistrarea evenimentului |
| Adaptare sinaptică | Consolidarea muchiilor coactivate; normalizare delimitată |
| Homeostazie | Eliminarea nodurilor, degradarea nodurilor și muchiilor; modulare TSD |
| Uitare | Eliminarea urmelor neutilizabile și întreținerea carantinei |

„Superpoziția” desemnează candidații multipli neconfirmați. „Colapsul” desemnează selecția și confirmarea unuia dintre acești candidați. Niciunul dintre termeni nu descrie un proces cuantic.

## 3. Reprezentarea candidaților și ascendența

Instantaneul descrie o înregistrare candidată care conține o listă de părinți, un vector, o înregistrare `NeuronMeta` și un câmp de generație. Raportează embeddings cu 384 dimensiuni prin `paraphrase-multilingual-MiniLM-L12-v2`, precum și un `EGNNeuron` confirmat cu informații suplimentare de proveniență, activare și apartenență la cluster. Identificatorul de proveniență SHA-256 trunchiat și muchiile grafului sunt raportate ca mecanisme de evidență, nu ca dovezi ale unei identități semnificative.

Intrarea este reprezentată printr-un motor de embeddings; proiectarea distinge consolidarea unei reprezentări existente aproape duplicate de considerarea unui candidat nou. Strămoșii semantici sunt selectați în funcție de similaritate, iar reprezentările candidate sunt perturbate în jurul reprezentării intrării. Nota inițială identifică drept detalii de implementare cache-ul, fallback-ul istoric bazat pe hash și generarea aleatorie cu inițializare explicită. Sunt proprietăți raportate ale unei revizii trecute, nu dependențe verificate aici.

## 4. Evaluarea multi-observator

Instantaneul v2 înlocuiește adaptarea locală prin gradient din v1 cu evaluarea candidaților de către trei observatori. Observatorul afectiv estimează proprietăți ale candidatului, gardianul strategic HK consideră consistența și deriva, iar observatorul etic evaluează metadatele privind consecințele modelate, suferința și reversibilitatea. Proiectarea acordă veto-ului prioritate față de clasament. Pentru candidații rămași, agregarea istorică este

$$
score(c)=w_{aff}A(c)+w_{HK}H(c)+w_{eth}E(c).
$$

Numele observatorilor și scorurile lor sunt abstracții ale implementării. Expresia nu demonstrează independența, calibrarea sau corectitudinea morală a evaluării. În particular, clasamentul nu înlătură veto-ul, iar scorurile observatorilor nu trebuie interpretate ca judecăți morale privind persoanele.

## 5. Stabilitatea și întreținerea

Istoricul proiectării descrie un filtru etic global asupra conținutului, metadate specifice candidaților, constrângeri afective și de resurse privind crearea candidaților, un cost energetic raportat al nașterii și regenerarea în timpul întreținerii. Raportează și muchii adaptive delimitate și degradare reglată de TSD. Acestea urmăresc reducerea creșterii redundante ori instabile; nu constituie dovezi ale stabilității pe termen lung sau ale adecvării etice.

Straturile fundamentale rămân distincte de aceste suprafețe grafice adaptive. În proiectarea raportată, creșterea grafului nu reprezintă o procedură de schimbare a ponderilor LLM-ului sau de rescriere a constituției de guvernanță a agentului.

## 6. Arhitectura instantaneului istoric

Proiectarea inițială leagă modelul verbal de reprezentările semantice externe prin următoarele componente conceptuale:

```text
Intrare → embedding → motor DN ← stare afectivă și TSD
                           │
                    filtru conținut
                           │
                           ▼
                  candidați provizorii
                           │
                  evaluare afectivă / HK /
                      etică și veto
                           │
                           ▼
                Elastic Graph Network
              noduri, genealogie, muchii, clustere
                           │
                   evaluare și întreținere
                           │
                   registru persistent
```

Nota de implementare raporta un evaluator distinct al stării grafului și un traseu de consolidare a muchiilor în DreamCycle. Suprafața de persistență denumită inițial era `egi_ledger` în SQLite. Aceste denumiri descriu instantaneul, nu module disponibile independent în această publicație.

## 7. Schița istorică de implementare

Pseudocodul inițial este păstrat mai jos ca material istoric explicativ; denumirile și constantele se referă la implementarea privată citată. Este incomplet și neverificat ca program independent. Ediția nu adaugă și nu modifică algoritmul său. Codul original și identificatorii sunt păstrați în limba engleză.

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

## 8. Muchiile plastice și regăsirea

Graful v1 era descris ca având genealogie statică. Proiectarea v2 adaugă muchii simetrice, delimitate, ale căror ponderi pot fi consolidate prin coactivare. Nota sursă descrie produsul activărilor scalat de un factor de învățare, o limită superioară și un buget per nod inspirat de Oja. Filtrul de plasticitate poate împiedica persistența. Regăsirea utilizează vectori normalizați, cu un pas opțional de propagare amortizată prin muchii. Întreținerea cuprinde degradarea muchiilor și posibila consolidare în DreamCycle. Aceste caracteristici păstrează distincția dintre activarea tranzitorie și actualizarea persistentă autorizată.

## 9. Harta implementării raportate

| Modul | Rol raportat |
|---|---|
| `dn_engine.py` | Coordonarea ciclului DN |
| `egn_graph.py` | Ciclul candidaților și grafului, adaptarea muchiilor, întreținere, regăsire |
| `egn_neuron.py` | Metadatele și proveniența nodului |
| `hk_guardian.py` | Evaluare strategică și veto |
| `meta_reflector.py` | Analiza grafului și semnale de contradicție |
| `embeddings_real.py` | Embeddings și fallback |
| `graph_state_evaluator.py` | Semnale shadow de arbitraj, distincte de nașterea nodurilor |
| `egn_convergence.py` | Maturitatea grafului și calificarea COUNT_ONLY |
| `ethics/ethics_engine.py` | Politica de creare a candidaților |
| `astra_core/core.py` | Integrarea raportată în tură și intrarea de stabilitate TSD |

Instantaneul identifica următoarele familii de configurații: pragurile etic și de energie minimă, similaritatea duplicatelor, amploarea mutației, ponderile observatorilor, învățarea/bugetul/degradarea/propagarea Hebbiană, modul de eliminare și nivelul de referință al degradării de stabilitate. Rolurile urmărite sunt documentate în sursa istorică; nu este afirmată optimalitatea vreunuia dintre ele. Activitatea experimentală cu neuroni PyTorch era menționată ca traseu distinct, nu traseul principal raportat al runtime-ului.

## 10. Diferențele față de v1 și calificarea afirmațiilor

| Ipoteza din 2025 (v1) | Descrierea din iulie 2026 (v2) |
|---|---|
| Tensori candidați în modelul neuronal | Vectori candidați în graful semantic |
| Adaptare locală prin gradient | Evaluarea observatorilor și veto |
| Criteriu abstract de noutate | Similaritate și considerare a candidaților asociată afectului |
| Câmp etic generic | Filtru explicit asupra conținutului și evaluare per candidat |
| Integrarea grafului propusă | Muchii adaptive, genealogie, persistență și întreținere |

Un graf mare nu trebuie să aibă o structură utilă. Nota raportează explicit condiția COUNT_ONLY pentru reluare organică insuficientă, un mod shadow de eliminare care poate doar raporta ștergerile și dependența de calitatea embeddings. Plasticitatea completă, performanța comparativă și experiența fenomenală nu decurg din aceste caracteristici.

Referințele de testare a componentelor raportate sunt păstrate:

```bash
pytest tests/test_hebbian_plasticity.py tests/test_egi_pruning_phases.py tests/test_graph_state_evaluator.py -q
```

Depozitul implementării și rezultatele testelor sale nu sunt incluse în publicație; testele nu au fost reluate independent pentru ediția editorială de față. Domeniul lor de aplicare nu ar demonstra singur o cogniție globală îmbunătățită. Afirmația funcțională rămâne o ipoteză care trebuie evaluată alături de referințe comparabile, dovezi de retenție și de stabilitate pe termen mai lung.
