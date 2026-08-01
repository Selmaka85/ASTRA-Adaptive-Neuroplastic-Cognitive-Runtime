# Hartă documente / Document map — Pachet publicare A.S.T.R.A.

**Versiune pachet:** TI/TSD v1.4.3 · layout minimal · sync 2026-08-01  
**Licență publică:** [CC BY-NC-ND 4.0](LICENSE) — © 2025–2026 Teodor Cătălin Bîtica  
**Regulă:** copii din repo; sursa canonică = `teorii personale/`, `personal theories/`, cod + teste (link extern la depunere).  
**Excluded (by design):** `.ai_ram.md`, README dev, atelier/dezbatere, `semantic_*`, duplicate preprint `_IP`/`.integrity.json`.

---

## Structură / Layout

```text
PUBLICATION_PACKAGE_TI_TSD_v1.3/
├── 01_preprint/              TI/TSD v1.4.3 — față publică (EN cite + RO)
├── 02_CRT/                   Teoria Reverberației Cauzale (RO + EN)
├── 04_runtime_synthesis/     ASTRA Adaptive Cognitive Runtime Synthesis (RO + EN)
├── appendix/                 Subteorii citate de mamă (RO + EN unde există)
├── LICENSE · NOTICE.md · README.md · CITATION.cff
└── 00_DOCUMENT_MAP.md        (acest fișier)
```

---

## Documente mamă (3)

| Folder | Rol | Fișier |
|--------|-----|--------|
| **01_preprint** | Lucrare citable TI+TSD în CRT | `Triggered_Intention...Preprint.md` (EN) · `*_RO.md` |
| **02_CRT** | Constituție teoretică | `Teoria_Reverberatiei_Cauzale.md` · `Causal_Reverberation_Theory_EN.md` |
| **04_runtime_synthesis** | **Cum se construiește runtime-ul** (bucle, scheme, scaffold) | `ASTRA_Adaptive_Cognitive_Runtime_Synthesis.md` (RO) · `*_EN.md` (EN) |

**One-liner:** CRT = de ce · Preprint = ce publici · Synthesis = cum se construiește.

**Cod + teste live:** link repo la depunere — nu README dev integral în ZIP.

---

## Appendix (subteorii sursă)

Citite/consolidate din CRT (footer) + preprint (§7, §8.3) + EGN:

| Fișier | Temă |
|--------|------|
| `TSD_Framework_Time_as_Self_Deviation.md` | TSD |
| `liber_arbitru_reflexie.md` / `Free_Will_Reflection.md` | TI / liber arbitru |
| `declansarea_asimetriei_trigger.md` / `Triggered_Asymmetry_Activation.md` | Trigger |
| `Teoria_Variatiei_Final.md` / `Variation_Theory_Final.md` | Variație |
| `teoria_monolitului.md` / `Monolith_Theory.md` | Monolit (tehnic) |
| `Monolitul_Binelui_Raului_Superpozitia_Etica.md` | Etică superpoziție |
| `philosophy_of_monolith_ethics.md` | Filozofie etică |
| `Curiosity_to_Volition_Loop.md` | Curiozitate → voință |
| `Astra_Stability_Waves_S0_S3_Path_A_Note.md` | Stabilitate §8.3 |
| `filosofie_bine_rau.md` / `Philosophy_of_Good_and_Evil.md` | Filozofie bine/rău |
| `TSD_engine_scaffold.md` | Scaffold TSD (EN) |
| `Quantum_Ethical_Logic_and_Monolithic_Networks.md` | Logică etică cuantică |
| `Digital_Neurogenesis.md` | DN v1 istoric |
| `Digital_Neurogenesis_EGN_v2.md` | DN/EGN runtime v2 |

---

## Depunere Zenodo / OSF

1. ZIP acest folder.  
2. **Primary:** preprint EN (`01_preprint/*.md` sau DOCX).  
3. **Supplementary:** `02_CRT/` + `04_runtime_synthesis/` + `appendix/`.  
4. **Implementation evidence:** link repo (cod + teste) — câmp separat.

**Sync:** `python scripts/sync_publication_package.py` · EN build: `python scripts/build_synthesis_en.py`

---

**© 2025–2026 Teodor Cătălin Bîtica — [CC BY-NC-ND 4.0](LICENSE)**
