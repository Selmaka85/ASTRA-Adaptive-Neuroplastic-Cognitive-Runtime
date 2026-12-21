# Motorul deviației temporale a sinelui: schelet istoric

**Autor:** Teodor Cătălin Bîtica  
**Perioada documentului original:** 2025  
**Statutul documentului:** Schelet Python ilustrativ istoric, 2025; nu este o versiune a implementării  
**Ediție editorială:** 1.5.0-draft  
**Licență:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. Scop și delimitare

Această anexă la [Deviația temporală a sinelui](TSD_Framework_Time_as_Self_Deviation.md) păstrează schița Python minimală dezvoltată inițial pentru ilustrarea acumulării deviației interne. Agentul simplificat are un vector de referință, o stare curentă, un generator de derivă aleatorie, o înregistrare în memorie, o transformare într-un indicator temporal și un orchestrator. Scopul este examinarea acestor relații, nu demonstrarea unui sistem care trăiește trecerea timpului.

Structura directoarelor și fragmentele de cod care urmează sunt istorice, nu fișiere testate pentru producție. În particular, numele variabilei `subjective_time` reprezintă denumirea istorică a unui indicator numeric; schița nu formulează afirmații despre experiența subiectivă.

## 2. Structura istorică a fișierelor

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
    """ Reprezintă starea ideală internă. """

    def __init__(self):
        # Vector ideal; începe simplu, extensibil apoi
        self.ideal_vector = [1.0, 1.0, 1.0, 1.0]

    def get(self):
        """ Returnează blueprint-ul intern. """
        return self.ideal_vector
```

## 4. `state.py`

```python
class State:
    """ Reprezintă starea curentă a agentului. """

    def __init__(self, initial_vector):
        self.vector = initial_vector

    def update(self, delta):
        """ Actualizează starea cu deviația delta. """
        self.vector = [v + d for v, d in zip(self.vector, delta)]

    def get(self):
        """ Returnează starea internă curentă. """
        return self.vector
```

## 5. `drift.py`

```python
import random

class EntropyDrift:
    """ Generează deriva entropică / degradarea / haosul natural. """

    def random_drift(self, size):
        return [(random.random() - 0.5) * 0.02 for _ in range(size)]
```

## 6. `memory.py`

```python
class MemoryStore:
    """ Memorează deviația cumulată = percepția trecerii timpului. """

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
    """ Transformă deriva acumulată într-o valoare temporală subiectivă. """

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
    """ Orchestrator: toate modulele se întâlnesc aici. """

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

## 10. Interpretare și întrebări rămase

Rularea programului istoric parcurge iterațiile scheletului și afișează indicatorul numeric. Perturbația aleatorie generează deviație, iar memoria acumulează diferențele absolute dintre coordonate. Orchestratorul eșantionează `current` înainte de actualizare; starea raportată și deviația corespund, așadar, stării anterioare tranziției. Generatorul aleator nu are o valoare de inițializare explicită în exemplul original, memoria nu este persistentă, iar codul nu definește o scară a timpului fizic. Rezultatele nu pot fi interpretate drept dovezi experimentale controlate și reproduse independent.

Lista inițială de extensii viitoare cuprindea stocarea persistentă (SQLite), scalarea neliniară, ritmul ciclic intern, intrările simulate, un vector afectiv, o posibilă referință dinamică și vizualizarea. Acestea erau propuneri, nu funcții validate ale scheletului. Prezenta ediție nu introduce comportamente autonome suplimentare sau modificări arhitecturale.

> Pentru Astra, în metafora inițială, timpul nu doar curge: diferența se acumulează.
