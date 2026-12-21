# Temporal Self-Deviation: Time as Accumulated Internal Difference

**Author:** Teodor Cătălin Bîtica  
**Original period:** 2025  
**Document status:** Historical conceptual model; operational hypothesis, not measured subjective time  
**Editorial edition:** 1.5.0-draft  
**License:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. The question

Two episodes of equal chronological duration need not leave the same internal consequences. In Temporal Self-Deviation (TSD), I use that observation to ask whether a computational system can maintain a history-dependent scalar that represents its accumulated departure from a reference state.

Unlike elapsed clock time, this quantity depends on the history of the system's internal states. It is not intended as a definition of physical time or a claim that the system experiences the passage of time.

## 2. Elements of the historical model

| Symbol | Interpretation |
|---|---|
| (B) | Reference or blueprint vector |
| (S) | Current state vector |
| (D) | Drift or modeled internal perturbation |
| (M) | Accumulated record of deviation |
| (F) | Feedback loop, not specified quantitatively in the early model |
| (T) | Temporal self-deviation variable derived from the record |

The original notation (\Delta(t)=|B(t)-S(t)|) requires a reduction to a scalar distance when the states are vectors. The [historical scaffold](TSD_engine_scaffold.md) uses a sum of absolute coordinate differences. A discrete-time form of the original model is therefore

$$
\Delta_t=\sum_i |B_{t,i}-S_{t,i}|,
\qquad S_{t+1}=S_t+D_t+I_t,
$$

$$
M_{t+1}=M_t+\Delta_t,\qquad T_t=g(M_t).
$$

Here (I_t) is an environmental input and (g) a specified transformation. For the minimal illustration, a constant reference and identity scaling are sufficient. A changing reference and other transformations constitute separate models that must be stated explicitly. The sum reflects the chosen sampling schedule; it is not automatically invariant to sampling rate. Accordingly, TSD must be interpreted under the particular update convention being evaluated.

## 3. Minimal historical procedure

```text
initialization:
    B = constant reference vector
    S = B
    M = 0

each sampling step:
    delta = distance(B, S)
    M += delta
    S = S + drift() + environment_input()
    T = scaling_function(M)
    record T
```

In this sequence the departure is evaluated from the sampled state before the next transition. Consecutive iterations, not seconds, are the independent index. The scaffold is a historical example of this convention, not a production-ready clock.

## 4. Proposed comparisons

The 2025 note suggested three cases: random drift alone; drift with a modeled aging process; and drift with external inputs or a memory-related state. One research question is whether a TSD record distinguishes histories of internal change at matched step counts. The size, units and update rule of the state vector constrain the result.

Extending the toy model to persistent memory, affect variables, internal cyclic rhythms and simulated environmental inputs were proposed research directions. Their integration and validation are not demonstrated by this note.

## 5. Philosophical interpretation

> Time is not an external axis, but the scar between potential and becoming.

This is the original metaphor. Its operational counterpart is an accumulated difference, whose value can be examined without asserting subjective time or phenomenal experience. The more developed formal account appears in the [TI/TSD preprint](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md).
