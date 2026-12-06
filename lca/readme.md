# LCA — Life Cycle Assessment (Brightway 2.5 / ecoinvent 3.12)

Life Cycle Assessment of the hydrometallurgical Li-ion battery black-mass recycling case study, as reported in the manuscript (Sections 2.2, 3.3 and 3.4) and in the supplementary material (SM-1, Section 4; SM-3, Section 5).

## Contents

| File | Description |
|---|---|
| `lca.ipynb` | Consolidated LCA notebook (see section map below) |
| `biosphere_own.xlsx` | Custom biosphere flows for the exergy-based indicators (CExD, CExD+, CExD-) |
| `settings.json` | Editor settings (Markdown link validation off) |
| `results/` | Computed outputs (scores, contribution analyses, sensitivity results) |

## Notebook section map (`lca.ipynb`)

`lca.ipynb` consolidates the former `LCAs.ipynb` (LCI creation, LCIA methods, results) and `LCAs_2.ipynb` (sensitivity to the exergy dataset). Every section title in the notebook also states the manuscript or SM section it addresses.

| # | Notebook section | Manuscript / SM section |
|---|---|---|
| 0 | Project Management and Setup | Brightway project, backups, ecoinvent access |
| 1 | Life Cycle Inventory Creation | SM-1, Section 4.2 (system-, process-, product-type transcriptions) |
| 2 | LCIA Method Creation | SM-1, Section 4.3 (CExD, CExD+, CExD-, GWP100); manuscript, Section 2.2.2 |
| 3 | Results and Interpretation | SM-1, Section 4.4; manuscript, Section 3.3 (process-oriented) and Section 3.4 (product-oriented) |
| 4 | Sensitivity to the Exergy Dataset | SM-3, Section 5 (HSC vs. ChemApp thermochemical exergies) |

## Setup: restore the Brightway project

The notebook requires a licensed copy of **ecoinvent 3.12** and the Brightway project backup of the case study. Both are not redistributed here because of licence restrictions. Restore the backup (e.g. `brightway2-project-RA_ei-3.12-backup20-May-2026-10-22AM.tar.gz`) with:

```python
import bw2io as bi
bi.backup.restore_project_directory(fp="<backup_path>", project_name="RA_ei-3.12")
```

See the root `README.md` for the Python environment (`uv sync`, `uv run jupyter lab`).
