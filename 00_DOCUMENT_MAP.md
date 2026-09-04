# Hartă documente / Document map — Pachet publicare A.S.T.R.A. vNext

**Versiune pachet:** TI/TSD v1.4.3 · architecture sync 2026-09-04  
**Branch vNext:** `publication/reorg-adaptive-architecture-2026-09-04`  
**Historical provenance:** `main` rămâne neschimbat ca snapshot al organizării/publicației anterioare.  
**Licență publică:** [CC BY-NC-ND 4.0](LICENSE) — © 2025–2026 Teodor Cătălin Bîtica  
**Regulă:** documentele publice separă explicit teoria, arhitectura, runtime wiring și subteoriile focalizate.

---

## Structură / Layout

```text
ASTRA-Adaptive-Neuroplastic-Cognitive-Runtime/
├── 01_preprint/                  TI/TSD v1.4.3 — lucrare citable (EN + RO)
├── 02_CRT/                       Causal Reverberation Theory (RO + EN)
├── 03_adaptive_architecture/     guvernanța schimbării: plasticitate, routing, sectoare, EGN, consolidare
├── 04_runtime_synthesis/         wiring/runtime: bucle, module, scaffold, implementation boundaries
├── appendix/                     subteorii și lucrări focalizate (RO + EN unde există)
├── LICENSE · NOTICE.md · README.md · CITATION.cff
└── 00_DOCUMENT_MAP.md            (acest fișier)
```

---

## Documente canonice (4)

| Folder | Rol | Fișier |
|--------|-----|--------|
| **01_preprint** | Lucrare citable TI+TSD | `Triggered_Intention_and_Temporal_Self_Deviation_Preprint.md` (EN) · `*_RO.md` |
| **02_CRT** | Constituția teoretică / de ce | `Causal_Reverberation_Theory_EN.md` · `Teoria_Reverberatiei_Cauzale.md` |
| **03_adaptive_architecture** | Guvernanța schimbării: plasticitate, routing, sectoare, EGN, consolidare, homeostazie | `ASTRA_Adaptive_Neuroplastic_Cognitive_Architecture_EN.md` |
| **04_runtime_synthesis** | Cum se cablează mecanismele în runtime | `ASTRA_Adaptive_Cognitive_Runtime_Synthesis_EN.md` · varianta RO |

**One-liner:** CRT = de ce · Preprint = agenție/timp · Architecture = cum este guvernată schimbarea · Runtime Synthesis = cum se cablează mecanismele.

---

## Claim taxonomy

Documentele tehnice vNext folosesc aceeași taxonomie:

```text
IMPLEMENTED / VERIFIED
THIN / PARTIAL
BLUEPRINT
HYPOTHESIS
STRONG_UNPROVEN
```

Pentru EGN 2.1, statusul public corect este:

```text
sector orchestration core + Meta-EGN = IMPLEMENTED / VERIFIED (SHADOW-FIRST)
authoritative production routing      = NOT PROMOTED
physical multimodal sensor stacks     = BLUEPRINT / NOT VERIFIED LIVE
```

---

## Appendix — lucrări focalizate și subteorii sursă

Pe lângă fișierele existente, vNext adaugă:

| Fișier | Temă |
|--------|------|
| `CDSEE_Cross_Domain_Synthesis_Entanglement_Engine.md` | goal-driven cross-domain synthesis; “entanglement” = constraint coupling |
| `Qualia_as_Individually_Calibrated_Perception.md` | ipoteza calibrării individuale + functional proxy; phenomenal claim = unproven |

Documentul scurt `Qualia_Emergent_Integrated_Process_Hypothesis` nu este publicat ca a doua teorie canonică; ideile distincte sunt absorbite în lucrarea Qualia mai completă.

Documentele brute EGN 2.0 / plasticitate stratificată sunt consolidate în `03_adaptive_architecture` pentru a evita scheme paralele și contradicții de nomenclatură.

---

## Ordine de lectură recomandată

```text
CRT
→ TI/TSD Preprint
→ Adaptive Neuroplastic Cognitive Architecture
→ Runtime Synthesis
→ focused appendices as needed
```

---

## Depunere Zenodo / OSF

1. Pentru snapshot istoric al pachetului anterior, folosește `main` / tag-ul asociat acelei depuneri.  
2. Pentru vNext, arhivează branch-ul sau un tag dedicat după review final.  
3. **Primary citation target:** preprint EN din `01_preprint/`.  
4. **Supplementary canonical architecture:** `02_CRT/` + `03_adaptive_architecture/` + `04_runtime_synthesis/` + `appendix/`.  
5. **Implementation evidence:** link separat către cod/teste când este publicabil.

`CITATION.cff` rămâne neschimbat în această reorganizare; preprintul rămâne lucrarea principală de citat.

---

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](LICENSE)**