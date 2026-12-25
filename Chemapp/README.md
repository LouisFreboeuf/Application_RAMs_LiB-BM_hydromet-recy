# Chemapp — Stream Gibbs free energies and thermochemical exergies

ChemApp calculations of the exergy-dataset sensitivity (HSC versus ChemApp) reported in the supplementary material (SM-3, Section 5) and in the manuscript (Section 4.2).

## Contents

| File | Description |
|---|---|
| `chemapp.ipynb` | Consolidated notebook: formation Gibbs free energy (Delta G) and thermochemical exergy of the 34 flows of the flowsheet, and set-up check of the two ChemApp data files. Source of the ChemApp values of SM-2 |
| `LiBs_deltaG_v2_exergy_flows.csv` | Results with `INPUT_DATASET = 'SM2'` (values of the article), one row per flow and per database |
| `LiBs_deltaG_flows.csv` | Results with `INPUT_DATASET = 'HSC'` (earlier calculation, Delta G only), one row per flow and per database |
| `ref_exergy_hsc.xlsx` | Chemical exergy of the reference elements (HSC) |

`chemapp.ipynb` replaces the four notebooks of version 2.0.0 (`LiBs_deltaG_v2.ipynb`, `LiBs_deltaG.ipynb`, `New_db_all_phases_GTOx+FS.ipynb` and `New_db_solid_phase_GTOx+FS.ipynb`). The code they had in common is written once, and the input workbook is selected in the first code cell.

## Link with the other data files

- Inputs: `../SM2_LCI-data.xlsx` (masses and elemental compositions) and `../HSC_data.xlsx` (process temperatures missing in SM-2).
- Outputs: the columns `Delta_G_full_phases_kJ_per_FU` and `ChemApp_thermochemical_exergy_MJ_per_FU` of `../SM2_LCI-data.xlsx`, used by the sensitivity analysis of `../lca/lca.ipynb`.

## How to run

A valid ChemApp licence (GTT-Technologies) is needed for the calculations. The two ChemApp data files (`.cst`) are not shared. Without them, the saved outputs of the notebook and the CSV files give access to the results.

### How to obtain the `.cst` files with FactSage

1. In the Equilib module of FactSage, run an equilibrium calculation with the elements of the flowsheet: Al, C, Ca, Co, Cu, F, H, Li, Mn, Na, Ni, O, P and S.
2. Select the FactPS and GTOx databases.
3. Extract one `.cst` file per phase selection, and place both files in this folder with these names:

| File | Phases selected |
|---|---|
| `New_db_solid_phase_GTOx+FS.cst` | Solid phase only |
| `New_db_all_phases_GTOx+FS.cst` | The three phases: gas, liquid and solid |

The saved outputs are those of `LiBs_deltaG_v2.ipynb`, run before the notebooks were merged and before the data files were renamed: `hsc-FS_data_v2.xlsx` is now `SM2_LCI-data.xlsx`, and `hsc-FS_data.xlsx` is now `HSC_data.xlsx`. The calculations were not run again after the merge. `LiBs_input.ipynb`, mentioned in the text of the notebook, was a preliminary test on the feed composition and is no longer part of the repository.
