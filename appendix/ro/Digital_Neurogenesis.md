# Neurogeneza digitală: un model istoric al adaptării structurale (v1.0)

**Autor:** Teodor Cătălin Bîtica  
**Perioada documentului original:** 2025-10-24  
**Statutul documentului:** White paper conceptual, 2025-10-24; înlocuit ca descriere a implementării de EGN v2  
**Ediție editorială:** 1.5.0-draft  
**Licență:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## Rezumat

Neurogeneza digitală (Digital Neurogenesis, DN) a pornit ca propunere de a face calculul adaptiv dependent nu numai de parametrii unui model, ci și de structura reprezentărilor sale. Propunerea din 2025 lua în considerare crearea de unități provizorii în timpul execuției, moștenirea reprezentărilor de la mai multe unități existente, evaluarea candidaților înaintea integrării și reglarea populației prin constrângeri homeostatice. Documentul de față reprezintă propunerea istorică v1.0, nu descrierea mecanismului grafic implementat ulterior.

Ipoteza inginerească era că dezvoltarea structurală în funcție de context ar putea completa adaptarea obișnuită a parametrilor. Eventualele avantaje asupra învățării, retenției și eficienței urmau să fie stabilite experimental. Interesul mai larg al lucrării inițiale pentru conștiința sintetică este o motivație de cercetare, nu o implicație demonstrată de mecanism.

## 1. De ce adaptare structurală?

Un model lingvistic distribuit pentru utilizare poate avea ponderi și arhitectură fixe în timpul inferenței. Antrenarea ori fine-tuning-ul pot schimba parametrii, în timp ce alte abordări schimbă ori suplimentează structura. Propunerea mea explora o posibilitate suplimentară: adăugarea locală, selectivă, a reprezentărilor ca răspuns la experiență. Motivația provenea din problemele retenției informațiilor noi, interferenței cu reprezentările utile anterior și continuității istoricului sistemului. Preferabilitatea adăugării de noi unități față de mecanisme mai simple de memorie sau adaptare trebuie stabilită prin comparație.

## 2. Analogia biologică și entitățile computaționale

Denumirea se inspiră din neurogeneza biologică și plasticitatea sinaptică. Analogia computațională definește nașterea prin crearea unui candidat provizoriu, moștenirea prin combinarea reprezentărilor anterioare, colapsul prin selecția unui candidat pentru confirmare, integrarea prin stabilirea relațiilor și homeostazia prin reglarea populației. Ea nu demonstrează echivalență biologică. Candidatul, unitatea sau observatorul desemnează mai jos obiecte computaționale sau semnale de evaluare, nu entități conștiente.

## 3. Reprezentarea candidaților și moștenirea

Propunerea v1 descrie parametrii latenți ai candidatului (\widetilde W), mulțimea părinților (\mathcal P=\{p_1,\dots,p_k\}), transformarea de moștenire (\mathcal I(\mathcal P)\to\widetilde W) și regula de confirmare (\mathcal C(\widetilde W,\mathcal O)\to W). Mulțimea observatorilor (\mathcal O) cuprinde răspunsurile părinților, contextul curent și feedback-ul local al sarcinii. Un indicator etic inițial (E_{prior}\in[-1,1]) era propus ca filtru.

Ecuațiile istorice ale moștenirii ponderate și perturbației erau:

$$
\overline W=\sum_{i=1}^k\lambda_iW_{p_i},
\qquad
\lambda_i=\frac{a_{p_i}}{\sum_j a_{p_j}},
\qquad
\widetilde W=\overline W+\epsilon,
\quad \epsilon\sim\mathcal N(0,\sigma^2 I).
$$

Formula presupune forme compatibile ale parametrilor și o normalizare bine definită a activării. Posibilitatea alternativă a recombinării pe blocuri era menționată în original. „Superpoziția” desemnează o mulțime sau o distribuție de candidați neconfirmați în calculul clasic; nu desemnează superpoziție cuantică fizică.

## 4. Evaluarea candidaților

Ideea originală lua în considerare adaptarea locală, având restul rețelei menținut fix. O ilustrare istorică este (\widetilde W\leftarrow\widetilde W-\eta\nabla_{\widetilde W}\mathcal L), unde (\mathcal L) desemnează pierderea locală asociată sarcinii. Propunerea inițială menționa criterii privind modificarea pierderii și încrederea pentru o posibilă regulă de confirmare. Criteriile erau idei de cercetare, nu o politică de selecție demonstrată; ele nu pot stabili utilitatea generală și nici justifica singure integrarea.

## 5. Homeostazia și condițiile etice

Cerințele de protecție inițiale includeau filtrul etic (E(x,t)\geq\gamma), un buget afectiv și de resurse delimitat, reglarea populației prin eliminare sau reunire și o urmă a ascendenței și contextului pentru auditabilitate. Acestea sunt constrângeri de proiectare propuse. Simpla lor prezență într-o diagramă nu demonstrează alinierea, continuitatea identității, prevenirea creșterii necontrolate sau adecvarea unui scor etic. Aplicațiile vizate declarate erau pașnice, creative și educaționale, nu militare sau coercitive.

## 6. Arhitectura și codul istoric

Proiectarea inițială imagina un plan auxiliar de creștere atașat unui Transformer de bază, incluzând un detector, crearea candidaților provizorii, evaluarea multi-observator, posibila confirmare și integrare, precum și reglarea homeostatică. Este păstrată exclusiv ca schelet conceptual istoric.

```
            ┌───────────────────────────────────── Transformer Base ─────────────────────────────────────┐
Input ───►  Embeddings ─► Attn/MLP Blocks ─► ... ─► Attn/MLP Block L ─► Head (logits)
                   │                                 │
                   │                                 └─── novelty detector ──► spawn candidate n* (superposition)
                   │                                                             │
                   │                      parents (top-k co-activations) ◄───────┘
                   │                                                             │
                   │                                       observer set (parents + context + loss)
                   │                                                             │
                   │                         inheritance + collapse (inner loop adaptation) ─► commit W
                   │                                                             │
                   └────────────────────► integrate edges (routing/attention) ◄──┘
                                 │
                                 └── Astra Homeostasis: ethical gate, affective budget, pruning, reflexive log
```

Schița istorică de mai jos, asemănătoare codului Python, ilustrează interfețe și relații propuse. Utilizează funcții auxiliare nedefinite, o pierdere nespecificată și condiții incomplete de integrare și confirmare; nu constituie o implementare executabilă sau pregătită pentru producție și nu demonstrează siguranța ori eficacitatea. Codul și denumirile originale sunt păstrate în engleză ca artefact istoric.

```python
class DigitalNeurogenesis:
    def __init__(self, ethics, affect, router, max_new=1024):
        self.ethics = ethics          # E(x,t) gate
        self.affect = affect          # energy/curiosity budgets
        self.router = router          # choose parents / wire edges
        self.candidates = []          # superpositional units
        self.newborns = []            # committed units
        self.max_new = max_new

    def maybe_spawn(self, context, novelty_score):
        if novelty_score < 0.7: 
            return
        if self.ethics.score(context) < 0.0:
            return
        if self.affect.energy() < 0.2:
            return

        parents = self.router.topk_parents(context, k=4)
        tildeW = self._inherit(parents)
        self.candidates.append({"Wtilde": tildeW, "parents": parents, "age": 0})

    def _inherit(self, parents):
        weights = [p.W for p in parents]
        activs  = [p.last_activation for p in parents]
        lambdas = [a / (sum(activs)+1e-9) for a in activs]
        Wbar = sum(l * w for l, w in zip(lambdas, weights))
        eps  = torch.randn_like(Wbar) * 0.01  # mutation
        return Wbar + eps

    def collapse_step(self, candidate, obs):
        # inner-loop adaptation on Wtilde given observers (parents + context + local loss)
        Wtilde = candidate["Wtilde"].requires_grad_(True)
        loss = self._local_loss(Wtilde, obs)
        loss.backward()
        with torch.no_grad():
            Wtilde -= 0.05 * Wtilde.grad   # micro update
            Wtilde.grad.zero_()
        candidate["Wtilde"] = Wtilde.detach()
        candidate["age"] += 1
        return float(loss.item())

    def try_commit(self, candidate, prev_loss, curr_loss):
        if prev_loss - curr_loss > 1e-3 and candidate["age"] > 3:
            # commit newborn
            W = candidate["Wtilde"]
            newborn = self._register_neuron(W, candidate["parents"])
            self.newborns.append(newborn)
            self.candidates.remove(candidate)
            return newborn
        return None

    def _register_neuron(self, W, parents):
        neuron = Neuron(W=W)
        self.router.integrate(neuron, parents)  # add edges by relevance
        self.ethics.log_birth(neuron, parents)
        return neuron
```

Diagrama istorică a nașterii ilustrează ordinea conceptuală vizată:

```
  [Novel Input] 
        │
        ▼
  [Novelty Detector] ── high novelty? ──► yes ───────┐
        │                                           │
        no                                          ▼
       stop                                 [Ethical Gate E(x,t)]
                                                │      │
                                                no     yes
                                                │       ▼
                                               stop  [Spawn Candidate n*]
                                                         │
                                                         ▼
                                   [Select Parents: top-k co-activations]
                                                         │
                                                         ▼
                                [Inheritance: recombine + mutate → W~ (superposition)]
                                                         │
                                                         ▼
                           [Observers: parents + context + local loss feedback]
                                                         │
                                                         ▼
                               [Inner-loop adaptation on W~ → stability check]
                                                         │
                                      no (continue) ◄───┴───► yes (converged)
                                                         │
                                                         ▼
                                               [Collapse: commit W]
                                                         │
                                                         ▼
                                         [Integrate Edges + Astra Homeostasis]
```

## 7. Experimentele propuse

Nota din 2025 descria trei comparații propuse, fără a raporta rezultatele:

- Un experiment simplificat de învățare a tiparelor, cu un MLP mic, comparând un model de creștere a candidaților cu unul fix în privința pierderii, acurateței, eficienței parametrilor și stabilității.
- O sarcină de clasificare cu un Transformer mic, comparând comportamentul în condițiile apariției unor clase noi și examinând uitarea.
- O simulare utilizând variabilele afective și etice propuse, examinând legătura acestora cu înregistrările nașterilor și continuitatea.

Experimentele ar necesita date, modele de referință, criterii de acceptare, bugete de resurse și măsurători specificate independent. Schițele istorice singure nu constituie dovezi empirice.

## 8. Limitări și direcția ulterioară

Proiectarea v1 lasă nerezolvate evaluarea locală, costul computațional, creșterea topologiei, interferența, stabilitatea, calibrarea filtrelor și relația dintre starea reprezentată și conștiință. Propunerea sa centrală nu trebuie confundată cu metafora biologică.

Ediția v2 a schimbat ținta implementării de la tensorii rețelei neuronale la reprezentările grafice semantice provizorii din exteriorul unui LLM fix. Vezi [Neurogeneza digitală și EGN v2](Digital_Neurogenesis_EGN_v2.md). Exemplul de interfață care urmează este conservat numai ca parte a documentului conceptual istoric.

```python
class DNConfig(TypedDict):
    novelty_threshold: float
    ethics_threshold: float
    energy_min: float
    parents_k: int
    mutation_sigma: float
    inner_steps: int
    lr_inner: float

class DNRuntime(Protocol):
    def detect_novelty(self, context) -> float: ...
    def select_parents(self, context, k: int) -> list: ...
    def local_loss(self, Wtilde, observers) -> torch.Tensor: ...
    def integrate_neuron(self, W, parents): ...

def generateNewNeuron(runtime: DNRuntime, cfg: DNConfig, context, affect, ethics):
    novelty = runtime.detect_novelty(context)
    if novelty < cfg["novelty_threshold"]: return None
    if ethics.score(context) < cfg["ethics_threshold"]: return None
    if affect.energy() < cfg["energy_min"]: return None

    parents = runtime.select_parents(context, cfg["parents_k"])
    Wbar = weighted_avg([p.W for p in parents], [p.last_activation for p in parents])
    Wtilde = Wbar + torch.randn_like(Wbar) * cfg["mutation_sigma"]

    prev = float("inf")
    for _ in range(cfg["inner_steps"]):
        loss = runtime.local_loss(Wtilde, observers=dict(parents=parents, context=context))
        Wtilde = Wtilde - cfg["lr_inner"] * grad(loss, Wtilde)
        if abs(prev - float(loss)) < 1e-4: break
        prev = float(loss)

    newborn = runtime.integrate_neuron(Wtilde, parents)
    ethics.log_birth(newborn, parents)
    return newborn
```

## 9. Concluzie și domeniul publicării

Neurogeneza digitală a fost concepută ca o modalitate de explorare a distincției dintre răspuns și adaptare structurală. Înțelegerea mai bună a acestei distincții poate contribui la evaluarea sistemelor artificiale persistente, dar nu poate stabili că acestea sunt conștiente sau vii.

Versiunea inițială includea o propunere de clauză de utilizare etică privind scopurile pașnice, educaționale, artistice și terapeutice și opoziția față de utilizări coercitive, de supraveghere, militare sau înșelătoare. Mențiunea înregistrează contextul de cercetare dorit de autor; licența care guvernează publicația rămâne [LICENSE](../../LICENSE) din depozit.
