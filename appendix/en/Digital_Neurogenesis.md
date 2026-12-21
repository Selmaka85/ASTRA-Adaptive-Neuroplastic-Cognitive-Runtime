# Digital Neurogenesis: A Historical Model of Structural Adaptation (v1.0)

**Author:** Teodor Cătălin Bîtica  
**Original period:** 2025-10-24  
**Document status:** Conceptual white paper, 2025-10-24; superseded as implementation description by EGN v2  
**Editorial edition:** 1.5.0-draft  
**License:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## Abstract

Digital Neurogenesis (DN) originated as a proposal for making adaptive computation dependent not only on the parameters of a model but also on the structure of its representations. The 2025 proposal considered creating provisional units at runtime, inheriting representations from multiple existing units, evaluating the candidates before integration and regulating the population through homeostatic constraints. This document is the historical v1.0 proposal, not a description of the subsequently implemented graph mechanism.

The engineering hypothesis was that context-specific structural growth could complement ordinary parameter adaptation. Whether that would yield advantages in learning, retention and efficiency was to be established experimentally. The broader original interest in synthetic consciousness is a research motivation, not an implication demonstrated by the mechanism.

## 1. Why consider structural adaptation?

A deployed language model may use weights and architecture that remain fixed during inference. Training or fine-tuning may change the parameters, while other approaches change or augment structure. My proposal explored a further possibility: local, selective addition of representations in response to experience. It was motivated by issues of retaining new information, interference with previously useful representations and continuity of a system's history. Whether adding new units is preferable to simpler memory or adaptation mechanisms must be determined by comparison.

## 2. Biological analogy and computational entities

The name draws inspiration from biological neurogenesis and synaptic plasticity. The computational analogy defines birth as creating a provisional candidate, inheritance as combining prior representations, collapse as selecting a candidate for commitment, integration as establishing relationships, and homeostasis as regulating the population. It does not establish biological equivalence. A candidate, unit or observer below is a computational object or evaluation signal, not a conscious entity.

## 3. Candidate representation and inheritance

The v1 proposal describes latent candidate parameters (\widetilde W), a parent set (\mathcal P=\{p_1,\dots,p_k\}), an inheritance map (\mathcal I(\mathcal P)\to\widetilde W), and a commitment rule (\mathcal C(\widetilde W,\mathcal O)\to W). The observer set (\mathcal O) comprises parent responses, current context and local task feedback. An ethical prior (E_{prior}\in[-1,1]) was proposed as a gate.

The historical weighted-inheritance and perturbation equations were

$$
\overline W=\sum_{i=1}^k\lambda_iW_{p_i},
\qquad
\lambda_i=\frac{a_{p_i}}{\sum_j a_{p_j}},
\qquad
\widetilde W=\overline W+\epsilon,
\quad \epsilon\sim\mathcal N(0,\sigma^2 I).
$$

The formula presumes compatible parameter shapes and a well-defined activation normalization. The possible alternative of block-wise recombination was noted in the original. “Superposition” means a set or distribution of uncommitted candidates in ordinary computation; it does not mean physical quantum superposition.

## 4. Candidate evaluation

The original idea contemplated a local adaptation process with the rest of the network held fixed. A historical illustration is (\widetilde W\leftarrow\widetilde W-\eta\nabla_{\widetilde W}\mathcal L), where (\mathcal L) denotes a local task loss. The original proposal mentioned loss-change and confidence criteria for a possible commitment rule. Those criteria were research ideas, not a demonstrated selection policy; they cannot establish general usefulness or justify integration on their own.

## 5. Homeostasis and ethical conditions

The original protective requirements included an ethical gate (E(x,t)\geq\gamma), a bounded affective and resource budget, population control through pruning or merging, and a trace of ancestry and context for auditability. These are proposed design constraints. Their mere presence in a diagram does not prove alignment, identity continuity, prevention of uncontrolled growth or the adequacy of an ethical score. The expressed intended applications were peaceful, creative and educational rather than military or coercive.

## 6. Historical architecture and code

The original design envisaged an auxiliary growth plane attached to a Transformer base, including a detector, provisional candidate creation, a multi-observer evaluation, possible commitment and integration, and homeostatic regulation. It is retained here solely as a historical conceptual scaffold.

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

The original Python-like sketch below illustrates proposed interfaces and relationships. It relies on undefined helpers, unspecified loss, and incomplete integration and commitment conditions; it is not an executable or production-ready implementation and does not establish safety or efficacy.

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

The original birth diagram conveys the intended conceptual order:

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

## 7. Proposed experiments

The 2025 note described three proposed comparisons, without reporting their results:

- A toy pattern-learning task with a small MLP, comparing a candidate-growth model with a fixed baseline for loss, accuracy, parameter efficiency and stability.
- A small Transformer classification task, comparing behavior under new classes and examining forgetting.
- A simulation using the proposed affective and ethical state variables, inspecting their relationship to birth records and continuity.

Those experiments would require independently specified data, baselines, acceptance criteria, resource budgets and measurements. The historical sketches alone are not empirical evidence.

## 8. Limitations and later direction

The v1 design leaves unresolved local evaluation, computation cost, topology growth, interference, stability, calibration of gates and the relation between represented state and consciousness. Its core proposal and its biological metaphor must not be confused.

The v2 edition changed the implementation target from neural-network tensors to provisional semantic graph representations outside a fixed LLM. See [Digital Neurogenesis and EGN v2](Digital_Neurogenesis_EGN_v2.md). The following interface example is retained as part of the historical conceptual record only.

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

## 9. Conclusion and publication scope

Digital Neurogenesis was conceived as a way of exploring the distinction between response and structural adaptation. A better understanding of that distinction may help evaluate persistent artificial systems, but cannot establish that they are conscious or alive.

The original draft included a proposed ethical-use clause concerning peaceful, educational, artistic and therapeutic purposes and opposition to coercive, surveillance, weapon or deceptive uses. This statement records the author's intended research context; the publication's governing license remains the repository's [LICENSE](../../LICENSE).
