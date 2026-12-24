# SEA — Statistical Entropy Analysis

Statistical Entropy Analysis of the hydrometallurgical Li-ion battery black-mass recycling case study, as reported in the manuscript (Section 3.1) and in the supplementary material (SM-1, Section 2; SM-3).

## Contents

| File | Description |
|---|---|
| `sea.ipynb` | Consolidated SEA notebook (see section map below) |
| `sea.xlsx` | Input data: elemental mass balance of the 12 unit processes (flowsheet simulation) |
| `32B21520` | Duplicate copy of the `sea.xlsx` workbook |
| `data/ei.csv` | Economic importance (EI) scores of the chemical elements, EU critical raw materials assessment, used by the economically weighted SEA |
| `results/` | Outputs of `sea.ipynb`: figures (SVG; PNG for SM-3), underlying data (CSV) and mass balances per stage (`mass_balance_results.xlsx`). `Figure_S3_2_original-processes`, `Figure_S3_3` and `figure_S3_4_*` are the SM-3 figures S2, S3 and S3.4 |

## Notebook section map (`sea.ipynb`)

`sea.ipynb` consolidates the former `main_sea.ipynb` (stage-diagram construction, SEA calculation and analysis) and `sea_v2.ipynb` (robustness and sensitivity, SM-3). Every section title in the notebook also states the manuscript or SM section it addresses.

| # | Notebook section | Manuscript / SM section |
|---|---|---|
| 0 | Initialisation | Setup: libraries, local paths, input data (`sea.xlsx`) |
| 1 | SEA: Input-data Harvesting | SM-1, Section 2.2 |
| 2 | Stage-diagram Construction | SM-1, Section 2.3; 📰 stage diagram: SM-3, Section 1 (Figure S1) |
| 3 | SEA: Calculation | SM-1, Section 2.4 |
| 4 | SEA: Analysis and Results | SM-1, Section 2.5; manuscript, Section 3.1 (📰 Figures 3a, 3b) |
| 5 | Robustness and Sensitivity Assessment | SM-3, Sections 2, 3 and 4 (📰 Figures S2, S3, S3.4); SM-1, Section 2.6 |

## How to run

The notebook only needs the Excel/CSV files of this repository and runs as-is (see the root `README.md` for the Python environment). Figures are exported by the shared `figures_style.py` helpers (`save_figure`) as SVG/EPS plus a CSV of the underlying data.
