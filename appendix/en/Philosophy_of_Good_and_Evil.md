# Good, Evil, Reaction and the Self-Excitation of Networks

**Author:** Teodor Cătălin Bîtica  
**Original period:** 2025  
**Document status:** Philosophical essay and historical qualitative model  
**Editorial edition:** 1.5.0-draft  
**License:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. The tension between action and inaction

This reflection arose from a question about the consequences of trying to preserve a moral equilibrium. Can an action undertaken with a constructive intention produce negative consequences? Conversely, can refusing to intervene contribute to the continuation of an existing harm?

The original discussion invoked religious imagery, including the serpent in Eden, to examine the problem of perturbations in apparently stable systems. It is a thought experiment about responsibility and consequence, not a defense of introducing harm in order to produce a desired result. The more general observation is that the consequences of an action and the intention behind it do not necessarily coincide.

Four questions organize the historical argument:

- Can the means adopted by an ostensibly constructive actor contradict the actor's intended end?
- Can a system that currently appears harmonious become insensitive to emerging disturbances?
- Under what conditions does inaction allow an existing harm to persist, and when does restraint avoid making matters worse?
- How can a perturbation change the structure of a network rather than merely alter its immediate state?

These questions can be asked without classifying individuals themselves as inherently good or evil.

## 2. A schematic representation of network propagation

Let a node have a modeled state drawn from three qualitative categories: (B), a constructive response; (R), an adverse response; and (P), passivity or non-intervention. Let (A(x)) denote a node's activity and (N(x)) its connected neighbors.

The original illustration of self-excitation suggested that activation at (x) may be followed by activity in some members of (N(x)), with given probability (p). The important point is that responses depend on network connections and the states of other nodes. A schematic transition is

$$
S_{t+1}(n)=f\left(S_t(n),\sum_{j\in N(n)} A_j(t)\right).
$$

Here (S_t(n)) denotes the state of a node at time (t); (f) is unspecified. Without a defined network, update law and measurements, the expression is a conceptual template rather than a predictive equation. Propagation may dissipate or amplify depending on the modeled relationships.

The language of “active entropy” in the original essay contrasts the production of disorder with attempts to restore stability. It does not identify moral value with thermodynamic entropy, and no quantitative relationship between the two is established.

## 3. The ethical limits of intervention

The early draft described the moral dilemma as “offensive ethics.” The useful question is whether and how an appropriate response can prevent an already occurring harm without creating a greater one. A scalar judgment of “evil” does not itself authorize harmful action; a favorable intention cannot substitute for examining consequences, uncertainty, constraints and responsibility. Restraint can be ethically appropriate, as can a proportionate, non-harmful intervention.

The network analogy therefore motivates evaluating both the consequences of acting and the consequences of inaction. It does not furnish a license for aggression, a ranking of human worth or a sufficient procedure for resolving moral conflicts.

## 4. Relation to the Monolith and A.S.T.R.A.

[Monolith Theory](Monolith_Theory.md) treats decisions as events with possible reverberations. The corresponding artificial-agent problem is more limited: a system might use contextual evidence, evaluate prospective consequences, and distinguish between a justified recommendation and an unjustified action. The architecture must retain its governing constraints rather than allowing a speculative moral score to override them.

The original work proposed investigating network simulations, computational ethics and symbolic tests of these ideas. These remain research directions. No implemented moral decision engine or empirical validation follows from the model.

## 5. Closing reflection

> “Good that remains silent becomes complicit. Evil that shouts becomes viral.”

I retain this aphorism as a historical expression of the dilemma, not as a universal rule. Moral responsibility cannot be inferred from activity or silence alone. The question that remains is how decisions, omissions and their consequences affect the larger network of relations, and how an observer can examine those effects without turning a philosophical metaphor into an automatic moral verdict.
