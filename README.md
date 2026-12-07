# Dual-Parameter Synergy–Sensitivity Profiling Framework for Epigenetic-Targeted Drug Combinations

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23340775.svg)](https://doi.org/10.5281/zenodo.23340775)

> **Companion code repository for:** Liu Y, Chen X, Huang Y, Lu J, Cheung K, Fang S. *Dual-Parameter Synergy-Sensitivity Profiling of Epigenetic-Targeted Drug Combinations in Cancer.* (manuscript to be submitted).

This repository provides the **dual-parameter computational framework** described in the manuscript: a pipeline that simultaneously quantifies **synergy** (interaction quality, via four reference models) and **sensitivity** (therapeutic potency, via the Combination Sensitivity Score, CSS) for epigenetic-targeted drug combinations, then applies a dual-threshold filter that separates interaction quality from therapeutic sensitivity.

In full compliance with the mandatory third-party reproducibility policy of the target journal, every script, configuration, and intermediate output required to regenerate the manuscript's results is deposited here and is accessible **without registration or login**.

---

## 1. What's in this repository

```
dualparam-framework/
├── README.md                      # this file
├── CITATION.cff                   # citation metadata (Zenodo DOI)
├── LICENSE                        # MIT
├── requirements.txt              # Python dependencies (framework scripts)
├── config/
│   └── params.json                # all analysis parameters (thresholds, models)
├── data/
│   ├── raw/                       # DrugCombDB dose–response matrices (CSV)
│   │   ├── drugcombs_response1_final_EpiTarget.csv
│   │   └── drugcombs_response2_final_EpiTarget.csv
│   └── import/                    # SAS import/preprocessing scripts
│       ├── Code For Import Data (drugcombs_response1_csv).sas
│       └── Code For Import Data (drugcombs_response2_csv).sas
├── scripts/
│   ├── 01_synergy_score.R         # synergy scoring via SynergyFinder 2.0
│   ├── 02_css.R                    # Combination Sensitivity Score (Malyutina 2019)
│   ├── 03_classify.R              # dual-threshold synergy/antagonism classification
│   └── 04_figures.R               # manuscript figure/table generation
├── results/
│   ├── SynergyFinder_summary_table1_*.csv
│   ├── SynergyFinder_summary_table2_*.csv
│   └── drugcombs_scored.csv        # merged synergy + CSS matrix
└── supplementary/                 # supplementary tables & figures (see SUPPLEMENTARY_MATERIALS.md)
    ├── Table_S1_synergistic_GT5.csv        # 36 synergistic pairs (ZIP > 5)
    ├── Table_S2_antagonistic_LT-5.csv      # 171 antagonistic pairs (ZIP < -5)
    └── Epigenetic_targeted_drugs_list.xlsx # epigenetic-targeted agent inventory
```

> **Status note:** The four `scripts/*.R` files implementing the dual-parameter framework (synergy via SynergyFinder 2.0, CSS validation, dual-threshold classification, figures) are now deposited. The repository is complete and reproducible. Steps 2–4 run directly on the deposited CSVs; Step 1 regenerates them from `data/raw/` when SynergyFinder 2.0 is installed.

---

## 2. Requirements & installation

| Component | Purpose | Install |
|-----------|---------|---------|
| **SAS** (9.4+) | Import & preprocess raw DrugCombDB exports | Licensed SAS install |
| **R** (≥ 4.0) + `synergyfinder` | Synergy scoring (SynergyFinder 2.0) | `install.packages("synergyfinder")` |
| **R** (≥ 4.0) + `ggplot2`, `data.table` | CSS, classification, figures | `install.packages(c("ggplot2","data.table"))` |
| **Python** (≥ 3.8) *(optional)* | Convenience wrappers / QA | `pip install -r requirements.txt` |

> The manuscript's synergy scores were computed with the **SynergyFinder 2.0** web application (https://synergyfinder.fimm.fi) and cross-checked with the R package of the same name. Either route is reproducible; the R package route is fully scriptable and preferred for archival.

```bash
# clone
git clone https://github.com/runwithsmile/dualparam-framework.git
cd dualparam-framework

# (optional) Python convenience environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

---

## 3. Data

All dose–response matrices were retrieved from **DrugCombDB** (Liu et al., 2019; Barardo et al., 2021), a curated public repository aggregating previously published pharmacological screening datasets. No new *in vitro* or *in vivo* experiments were performed.

- **Source:** http://drugcombdb.denglab.org
- **Scope:** 1,151 epigenetic-targeted drug-pair dose-response blocks (evaluations)
- **Cell-line provenance:** the source DrugCombDB export does not expose per-block cell-line identifiers, so lineage-specific interpretation was not attempted (see Methods 2.2 in the manuscript)
- **Raw inputs:** `data/raw/drugcombs_response1_final_EpiTarget.csv`, `data/raw/drugcombs_response2_final_EpiTarget.csv` (epigenetic-targeted subset, already filtered from the full DrugCombDB export)

If you prefer to re-pull from DrugCombDB, the SAS import scripts in `data/import/` reproduce the exact subset used here.

---

## 4. Pipeline

Run the steps in order. Each script reads from the previous step's output and writes to `results/`.

```bash
# Step 1 — Synergy scoring (4 models: HSA, Bliss, Loewe, ZIP) via SynergyFinder 2.0
Rscript scripts/01_synergy_score.R --input data/raw --output results

# Step 2 — Combination Sensitivity Score (CSS), following Malyutina et al. (2019)
Rscript scripts/02_css.R --input data/raw --output results

# Step 3 — Dual-threshold classification
Rscript scripts/03_classify.R --config config/params.json --input results --output results

# Step 4 — Generate manuscript figures & tables
Rscript scripts/04_figures.R --input results --output results --supp supplementary
```

### Parameters (`config/params.json`)

```json
{
  "synergy_models": ["HSA", "Bliss", "Loewe", "ZIP"],
  "synergy_threshold": 5,
  "antagonism_threshold": -5,
  "css_threshold_pct": 50,
  "dual_filter": "synergy_score > 5 AND CSS > 50% across all four models"
}
```

The **dual-threshold filter** (synergy score > 5 **and** CSS > 50% across all four models) reclassifies **13 of 36 (36.1%)** consensus-synergistic blocks as sensitivity-insufficient (CSS <=50%), i.e. it flags blocks that are synergistic but not therapeutically sensitive.

---

## 5. Reproducibility

Every number, figure, and table in the manuscript is regenerated from the deposited code and public inputs. No login-gated or restricted resource is required.

| Manuscript element | Regenerated by | Output file |
|--------------------|----------------|-------------|
| Figures 2–4 (manuscript) | `04_figures.R` | `results/` and `supplementary/` (figure images are supplied with the manuscript as separate files) |
| Table 2 — classified combination profile | `03_classify.R` | `results/drugcombs_scored.csv` |
| Synergistic / antagonistic reference (36 / 171) | deposited | `supplementary/Table_S1_synergistic_GT5.csv`, `Table_S2_antagonistic_LT-5.csv` |
| Dual-parameter filter (13 of 36 reclassified) | `03_classify.R` | printed to stdout (computed live on deposited data) |

A single command regenerates everything:

```bash
./run_all.sh   # wraps steps 1–4 (provided at repo root)
```

### 5.1 Checklist before archiving (author action required)

- **Zenodo DOI** — archived at `10.5281/zenodo.23340775` (CITATION.cff `doi` field and top badge updated).
- **GitHub URL** — set to the actual repository `github.com/runwithsmile/dualparam-framework` (GitHub username `runwithsmile`; this differs from the corresponding author's e-mail `liuyongjoy@outlook.com`).
- **Step 1 (SynergyFinder 2.0)** regenerates the synergy + CSS tables from `data/raw/`. The deposited `results/` CSV files are the reference outputs; Steps 2–4 run directly on them without re-running SynergyFinder.
- **The dual-parameter filter** is computed live by `scripts/03_classify.R` from the deposited GT5 data: 13 of 36 four-model consensus-synergistic dose–response blocks have CSS≤50 and are reclassified as sensitivity-insufficient, giving **36.1%** (13/36). The manuscript reports this same **36.1%** block-level figure, so the repository reproduces the manuscript exactly.

---

## 6. License

Code is released under the **MIT License** (OSI-approved). See `LICENSE`. There are **no restrictions to use by non-academics**.

---

## 7. How to cite

**Paper (manuscript under review):**
> Liu Y, Chen X, Huang Y, Lu J, Cheung K, Fang S. Dual-Parameter Synergy-Sensitivity Profiling of Epigenetic-Targeted Drug Combinations in Cancer. (manuscript to be submitted).

**This repository (archived with persistent DOI):**
> Liu Y, Chen X, Huang Y, Lu J, Cheung K, Fang S. Dual-Parameter Synergy–Sensitivity Profiling Framework [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23340775

**Tools & data:**
- SynergyFinder 2.0 — Ianevski A, Giri AK, Aittokallio T. *Nucleic Acids Res.* 2020;48(W1):W488–W493. (Ref. #4)
- DrugCombDB — Liu H, Zhang W, Zou B, et al. *Nucleic Acids Res.* 2019;48(D1):D871–D881. (Ref. #12); Barardo D, Burbano L, Zhang W, et al. *Nucleic Acids Res.* 2021;49(D1):D1180–D1189. (Ref. #34)

---

## 8. Acknowledgements

We thank the DrugCombDB and SynergyFinder 2.0 teams for providing open data and software, and the developers of the underlying R/`synergyfinder` ecosystem.

---

## Version history

- **v1.0.7** (2026-12-07): Corrected the affiliation of Xi Chen to *Department of Pharmacy, Shenzhen Hospital, Southern Medical University, Shenzhen, China* to match the current manuscript, and updated the archive description to the current 207-combination analysis. All DOI references now point to the concept DOI `10.5281/zenodo.23340775`, which always resolves to the latest version; the version-specific DOI is assigned by Zenodo at release time. This version supersedes v1.0.6.
