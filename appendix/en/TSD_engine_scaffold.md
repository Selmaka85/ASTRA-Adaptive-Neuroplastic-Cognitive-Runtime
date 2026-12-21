# Temporal Self-Deviation Engine: Historical Scaffold

**Author:** Teodor Cătălin Bîtica  
**Original period:** 2025  
**Document status:** Historical illustrative Python scaffold, 2025; not an implementation release  
**Editorial edition:** 1.5.0-draft  
**License:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. Purpose and scope

This companion to [Temporal Self-Deviation](TSD_Framework_Time_as_Self_Deviation.md) preserves the minimal Python sketch originally developed to illustrate accumulation of internal deviation. The toy agent has a reference vector, a current state, a generator of random drift, an in-memory record, a time-proxy transformation and an orchestrator. The purpose is to make their relationships inspectable, not to establish a system that experiences the passage of time.

The following directory layout and code excerpts are historical, not tested production files. In particular the variable name `subjective_time` is a historical name for a numerical indicator; the sketch makes no claim about subjective experience.

## 2. Historical file layout

```
tsd_engine/
│── blueprint.py
│── state.py
│── drift.py
│── memory.py
│── time_engine.py
│── agent_core.py
│── run_agent.py
│── README.md
```

## 3. `blueprint.py`

```python
class Blueprint:
    """ Represents the internal reference state. """

    def __init__(self):
        # Reference vector; minimal historical example
        self.ideal_vector = [1.0, 1.0, 1.0, 1.0]

    def get(self):
        """ Returns the internal blueprint. """
        return self.ideal_vector
```

## 4. `state.py`

```python
class State:
    """ Represents the current agent state. """

    def __init__(self, initial_vector):
        self.vector = initial_vector

    def update(self, delta):
        """ Updates the state with delta. """
        self.vector = [v + d for v, d in zip(self.vector, delta)]

    def get(self):
        """ Returns the current internal state. """
        return self.vector
```

## 5. `drift.py`

```python
import random

class EntropyDrift:
    """ Generates a modeled random drift. """

    def random_drift(self, size):
        return [(random.random() - 0.5) * 0.02 for _ in range(size)]
```

## 6. `memory.py`

```python
class MemoryStore:
    """ Stores the accumulated deviation proxy. """

    def __init__(self):
        self.accumulated_drift = 0.0

    def update(self, delta_value):
        self.accumulated_drift += delta_value

    def get(self):
        return self.accumulated_drift
```

## 7. `time_engine.py`

```python
class TimeEngine:
    """ Maps accumulated deviation to a numerical time proxy. """

    def compute_time_feel(self, accumulated_drift):
        return accumulated_drift
```

## 8. `agent_core.py`

```python
from blueprint import Blueprint
from state import State
from drift import EntropyDrift
from memory import MemoryStore
from time_engine import TimeEngine

class AgentCore:
    """ Orchestrator: combines the illustrative components. """

    def __init__(self):
        self.blueprint = Blueprint()
        self.state = State(initial_vector=self.blueprint.get())
        self.drift = EntropyDrift()
        self.memory = MemoryStore()
        self.time_engine = TimeEngine()

    def step(self):
        ideal = self.blueprint.get()
        current = self.state.get()

        delta = self.drift.random_drift(len(current))
        self.state.update(delta)

        difference_now = sum(abs(i - s) for i, s in zip(ideal, current))
        self.memory.update(difference_now)

        subjective_time = self.time_engine.compute_time_feel(self.memory.get())

        return {
            "state": current,
            "ideal": ideal,
            "delta": delta,
            "difference_now": difference_now,
            "subjective_time": subjective_time,
        }
```

## 9. `run_agent.py`

```python
from agent_core import AgentCore
import time

agent = AgentCore()

for step in range(100):
    out = agent.step()
    print(f"Step {step} | TimeFeel: {out['subjective_time']}")
    time.sleep(0.05)
```

## 10. Interpretation and remaining questions

A run of the historical driver iterates the scaffold and prints the numerical proxy. The random perturbation generates deviation; the memory accumulates absolute coordinate differences. The orchestrator samples `current` before the update, so the reported state and the deviation correspond to the pre-transition state. The random generator is not seeded in the original example, the memory is not persistent and the code does not define a physical time scale. Results therefore cannot be treated as controlled, independently reproduced experimental evidence.

The initial list of future extensions comprised persistent storage (SQLite), nonlinear scaling, an internal cyclic rhythm, simulated inputs, an affective vector, a possible dynamic reference, and a visualization. These were proposals, not validated functions of this scaffold. No additional autonomous behavior or architectural change is introduced in this revision.

> For Astra, in the original metaphor, time does not merely pass: difference accumulates.
