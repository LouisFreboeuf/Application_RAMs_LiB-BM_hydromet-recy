# Assessing Resource Dissipation in Lithium-Ion Battery Recycling

Data and code repository for the research article:

> **Assessing Resource Dissipation in Lithium-Ion Battery Recycling: Integrating Statistical Entropy Analysis and Exergy Cost Analysis into Life Cycle Assessment**
> Louis Freboeuf (Univ. Bordeaux, CNRS, Bordeaux INP, ISM, UMR 5255), Yvonne Kaye Perocillo (PEPs, University of Liège), Guido Sonnemann (Univ. Bordeaux, CNRS, Bordeaux INP, ISM, UMR 5255), Angélique Léonard (PEPs, University of Liège), Eric Pirard (GeMMe, University of Liège), Antoine Beylot (BRGM – French Geological Survey).

The article assesses resource dissipation in the hydrometallurgical recycling of Li-ion battery black mass by combining three complementary perspectives: **Statistical Entropy Analysis (SEA)**, **Exergy Cost Theory / Exergy Cost Analysis (ECA)**, and **Life Cycle Assessment (LCA)** with exergy-based resource indicators (Cumulative Exergy Demand, CExD, and Cumulative Exergy Dissipation). The case study is a simulated hydrometallurgical recycling flowsheet of 12 unit processes (U1–U12), from black-mass pulping to lithium carbonate precipitation, transcribed into the Brightway LCA framework under three system-boundary definitions (system-, process- and product-type transcriptions).

![Figure 2: Flowsheet of the hydrometallurgical recycling process with the different boundaries](figures/Figure_2_flowsheet-&-boundaries.png)

*Figure 2: Flowsheet of the hydrometallurgical Li-ion battery recycling process with the different system boundaries (product system, transformative product system, and simulated flowsheet) and the flows linking the unit processes to the technosphere background database (ecoinvent) and the ecosphere.*

## Repository structure

The repository is organised by assessment method, with one section folder per resource assessment method (`sea/`, `eca/`, `lca/`), each documented by its own `README.md`. Each method section is covered by a single consolidated Jupyter notebook whose section titles state which part of the manuscript or of the supplementary material (SM) they address (the ECA requires no notebook, see `eca/README.md`); the notebook reads its input data from the folder it belongs to, and the code used to generate a manuscript figure is always placed in a section whose title is preceded by the 📰 emoji (e.g. `📰 Figure 4: ...`).

```text
.
├── figures/                          Figure 2: process flowsheet & system boundaries (PNG)
├── SM2_LCI-data.xlsx                 Supplementary Material 2: life cycle inventory of the 12 unit
│                                     processes, with HSC and ChemApp exergy data (last two columns)
├── HSC_data.xlsx                     HSC flowsheet data (stream compositions and process temperatures)
├── Chemapp/                          ChemApp calculations of the stream Gibbs free energies and
│   │                                 thermochemical exergies (SM-3, Section 5)
│   ├── chemapp.ipynb                 Consolidated ChemApp notebook: Delta G and thermochemical
│   │                                 exergy of all flows (ChemApp values of SM-2), and set-up
│   │                                 check of the ChemApp data files (valid ChemApp licence
│   │                                 needed, .cst files not shared: see Chemapp/README.md)
│   ├── LiBs_deltaG_v2_exergy_flows.csv  Results with the SM-2 input, per stream and database
│   ├── LiBs_deltaG_flows.csv         Results with the HSC input (Delta G only)
│   ├── ref_exergy_hsc.xlsx           Reference-element chemical exergies (HSC, Szargut)
│   └── README.md                     Section README: files ↔ SM sections, how to run
├── sea/                              Statistical Entropy Analysis (SEA)
│   ├── sea.ipynb                     Consolidated SEA notebook: input-data harvesting,
│   │                                 stage-diagram construction (📰 Figure S1), SEA calculation,
│   │                                 analysis (📰 Figures 3a, 3b) and robustness assessment
│   │                                 (📰 Figures S2, S3, S3.4)
│   ├── sea.xlsx                      Input data: elemental mass balance of the 12 unit processes
│   ├── 32B21520                      Duplicate copy of the sea.xlsx workbook
│   ├── data/                         ei.csv: economic importance scores (EU CRM) for the
│   │                                 economically weighted SEA
│   ├── results/                      Final SEA outputs: figures (SVG, PNG), underlying data (CSV)
│   └── README.md                     Section README: notebook sections ↔ manuscript / SM sections
├── eca/                              Exergy Cost Analysis (Exergy Cost Theory)
│   ├── traditional_ECA.xlsx          Thermoeconomic ECA model of the flowsheet (traditional approach)
│   ├── residue_ECA.xlsx              ECA model with residue/waste cost allocation
│   ├── ModelResults.xlsx             Exergy cost results (flows, streams, processes, unit costs)
│   └── README.md                     Section README: data files ↔ manuscript / SM sections
│                                     (no notebook is required for the ECA)
├── lca/                              Life Cycle Assessment (Brightway / ecoinvent 3.12)
│   ├── lca.ipynb                     Consolidated LCA notebook: LCI creation (3 transcription
│   │                                 types), LCIA methods (CExD, CExD+, CExD-, GWP), LCIA
│   │                                 results & contribution trees, and sensitivity to the
│   │                                 exergy dataset (HSC vs. ChemApp, SM-3, Section 5)
│   ├── biosphere_own.xlsx            Custom biosphere flows for the exergy-based indicators
│   ├── README.md                     Section README: notebook sections ↔ manuscript / SM
│   │                                 sections, and Brightway project backup restoration
│   └── settings.json                 Editor settings (Markdown link validation off)
├── contrib_data/
│   └── contrib_data.xlsx             Contribution analysis input data exported from the
│                                     Activity Browser (beta) "Tiers" panel, used for the
│                                     path contribution analyses of Figures 4, 5, 6 and SM-4
├── contrib_results.ipynb            Path contribution analysis from contrib_data.xlsx
│                                     (📰 Figure 4 and Figure 5)
├── results/                          Outputs of contrib_results.ipynb: Figures 4 and 5 (SVG, PNG)
│                                     and underlying data (CSV)
├── figures_style.py                  Shared matplotlib style and figure export helpers
├── pyproject.toml / uv.lock          Python environment definition (uv)
└── LICENSE                           CC BY 4.0
```

## Requirements and how to run

The notebooks run with Python 3.12 and the dependencies declared in `pyproject.toml` (Brightway stack: `bw2data`, `bw2io`, `bw2calc`, `bw-functional`, `wurst`, plus `pandas`, `numpy`, `matplotlib`, `openpyxl`, `mendeleev`). Reproduce the environment with [uv](https://docs.astral.sh/uv/):

```bash
uv sync
uv run jupyter lab
```

Notes:

- `sea/sea.ipynb` and `contrib_results.ipynb` only need the Excel/CSV files of this repository and run as-is.
- `lca/lca.ipynb` additionally requires a licensed copy of **ecoinvent 3.12** and the Brightway project backup of the case study (see `lca/README.md`). The backup archive and the ecoinvent database are **not** redistributed here because of licence restrictions; the notebook documents how to restore them (`bw2io.backup.restore_project_directory`).
- `Chemapp/chemapp.ipynb` requires a valid ChemApp licence. The `.cst` data files are not shared; `Chemapp/README.md` explains how to obtain them with FactSage.
- Figures are exported by `figures_style.py` (`save_figure`) as SVG/EPS (+ CSV of the underlying data) into a local `results` folder.

## License and citation

This repository (code, notebooks and data) is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license — see [LICENSE](LICENSE). The ecoinvent database is not included and remains covered by its own license.

If you use this work, please cite the article and this repository (see [CITATION.cff](CITATION.cff)).
