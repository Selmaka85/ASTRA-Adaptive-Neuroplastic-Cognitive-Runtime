# Deviația temporală a sinelui: timpul ca diferență internă acumulată

**Autor:** Teodor Cătălin Bîtica  
**Perioada documentului original:** 2025  
**Statutul documentului:** Model conceptual istoric; ipoteză operațională, nu măsurătoare a timpului subiectiv  
**Ediție editorială:** 1.5.0-draft  
**Licență:** [CC BY-NC-ND 4.0](../../LICENSE) — © 2025–2026 Teodor Cătălin Bîtica

## 1. Întrebarea

Două episoade de durată cronologică egală nu trebuie să lase aceleași consecințe interne. În cadrul deviației temporale a sinelui (Temporal Self-Deviation, TSD), folosesc această observație pentru a întreba dacă un sistem computațional poate întreține o mărime scalară dependentă de istoric, reprezentând îndepărtarea acumulată față de o stare de referință.

Spre deosebire de timpul scurs măsurat cu ceasul, această mărime depinde de istoricul stărilor interne ale sistemului. Nu propune o definiție a timpului fizic și nu afirmă că sistemul trăiește experiența trecerii timpului.

## 2. Elementele modelului istoric

| Simbol | Interpretare |
|---|---|
| (B) | Vectorul de referință (blueprint) |
| (S) | Vectorul stării curente |
| (D) | Derivă sau perturbație internă modelată |
| (M) | Înregistrarea acumulată a deviației |
| (F) | Buclă de reacție, nespecificată cantitativ în modelul timpuriu |
| (T) | Variabila deviației temporale a sinelui, derivată din înregistrare |

Notația inițială (\Delta(t)=|B(t)-S(t)|) necesită reducerea la o distanță scalară atunci când stările sunt vectori. [Scheletul istoric](TSD_engine_scaffold.md) utilizează suma diferențelor absolute dintre coordonate. O formă discretă a modelului inițial este, prin urmare,

$$
\Delta_t=\sum_i |B_{t,i}-S_{t,i}|,
\qquad S_{t+1}=S_t+D_t+I_t,
$$

$$
M_{t+1}=M_t+\Delta_t,\qquad T_t=g(M_t).
$$

Aici (I_t) este o intrare din mediu, iar (g) o transformare specificată. Pentru ilustrarea minimală sunt suficiente o referință constantă și transformarea identitate. O referință variabilă și alte transformări constituie modele distincte care trebuie declarate explicit. Suma depinde de programul de eșantionare ales; nu este automat invariantă la rata acestuia. TSD trebuie interpretată, așadar, în raport cu convenția de actualizare evaluată.

## 3. Procedura istorică minimală

```text
inițializare:
    B = vector de referință constant
    S = B
    M = 0

la fiecare pas de eșantionare:
    delta = distanță(B, S)
    M += delta
    S = S + derivă() + intrare_mediu()
    T = funcție_scalare(M)
    înregistrează T
```

În această succesiune, îndepărtarea se evaluează din starea eșantionată înainte de următoarea tranziție. Indicele independent este numărul de iterații consecutive, nu numărul de secunde. Scheletul este un exemplu istoric al acestei convenții, nu un ceas pregătit pentru producție.

## 4. Comparațiile propuse

Nota din 2025 sugera trei cazuri: derivă aleatorie pură; derivă împreună cu un proces modelat de îmbătrânire; și derivă împreună cu intrări externe sau cu o stare asociată memoriei. O întrebare de cercetare este dacă registrul TSD distinge istorii diferite ale schimbării interne la același număr de pași. Dimensiunea, unitățile și regula de actualizare ale vectorului de stare condiționează rezultatul.

Extinderea modelului simplificat către memorie persistentă, variabile afective, ritmuri ciclice interne și intrări simulate din mediu constituia o direcție de cercetare propusă. Integrarea și validarea acestor componente nu sunt demonstrate în nota de față.

## 5. Interpretarea filosofică

> Timpul nu este o axă externă, ci cicatricea dintre potențial și devenire.

Aceasta este metafora inițială. Corespondentul ei operațional este o diferență acumulată, a cărei valoare poate fi examinată fără a afirma existența timpului subiectiv sau a experienței fenomenale. Descrierea formală mai dezvoltată apare în [preprintul TI/TSD](../../01_preprint/Triggered_Intention_and_Temporal_Self_Deviation_Preprint_RO.md).
