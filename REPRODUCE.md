# Reproduction guide

This guide describes how to recreate the analysis outputs from a clean local environment.

## 1. Requirements

- Python 3.13 or a compatible Python version supported by the listed packages
- A Jupyter Notebook or JupyterLab installation
- Network access for the data-download notebooks
- Sufficient disk space for the local StatsBomb data cache and generated outputs

Install the Python dependencies described in `requirements.txt`:

## 2. Data source and acquisition

The event data come from the [StatsBomb Open Data repository](https://github.com/statsbomb/open-data).

Run `00_download_standard_data.ipynb` to download and cache standard event data.

The notebook stores local files in:

- `sb_offline_data/`

## 3. Pipeline order

Run the notebooks from the repository root. The `MODE` cells in notebooks `03` and `04` select either `PDE` or `PFE`; run those notebooks once for each event family when both sets of results are required.

### Common preparation

1. `00_download_standard_data.ipynb`

### PDE branch

Run this branch first if individual-level analyses are required:

1. `01_detect_pde_events.ipynb`
2. `03_calculate_behavioural_metrics.ipynb` with `MODE = 'PDE'`
3. `04_find_cross_match_controls.ipynb` with `MODE = 'PDE'`
4. `05_detect_behavioural_change.ipynb` with `MODE = 'PDE'`

The PDE branch must finish through notebook `05` before starting the individual PDE branch. Notebook `13_analyse_severity.ipynb` depends on the PDE metric and control outputs, so it should be run after notebook `04` and before or after the individual branch.

### PFE branch

Run this branch independently after the common preparation:

1. `02_detect_pfe_events.ipynb`
2. `03_calculate_behavioural_metrics.ipynb` with `MODE = 'PFE'`
3. `04_find_cross_match_controls.ipynb` with `MODE = 'PFE'`
4. `05_detect_behavioural_change.ipynb` with `MODE = 'PFE'`
5. `07_pfe_extract_individual_events.ipynb` to extract PFE protagonists after the filtered PFE catalogue has been created
6. `08_calculate_individual_metrics.ipynb` with `MODE = 'PFE'`
7. `09_find_individual_controls.ipynb` with `MODE = 'PFE'`
8. `10_analyse_contagion.ipynb` with `MODE = 'PFE'`
9. `11_analyse_individual_change.ipynb` with `MODE = 'PFE'`
10. `12_fit_mixed_effects_model.ipynb` with `MODE = 'PFE'`

### Individual PDE branch

Run only after the PDE branch has produced the standard PDE catalogues and metric-enriched outputs:

1. `06_pde_extract_individual_events.ipynb`
2. `08_calculate_individual_metrics.ipynb` with `MODE = 'PDE'`
3. `09_find_individual_controls.ipynb` with `MODE = 'PDE'`
4. `10_analyse_contagion.ipynb` with `MODE = 'PDE'`
5. `11_analyse_individual_change.ipynb` with `MODE = 'PDE'`
6. `12_fit_mixed_effects_model.ipynb` with `MODE = 'PDE'`

## 4. Expected outputs

The pipeline writes derived tables and figures under `output/`:

- `output/pde/catalogue/`: raw, filtered, and metric-enriched PDE event tables
- `output/pde/controls/`: PDE cross-match controls and metric-enriched controls
- `output/pde/analysis/`: PDE behavioural-change figures and severity results
- `output/pfe/catalogue/`: raw, filtered, and metric-enriched PFE event tables
- `output/pfe/controls/`: PFE cross-match controls and metric-enriched controls
- `output/pfe/analysis/`: PFE behavioural-change figures
- `output/individual/pde/catalogue/`: raw and final individual PDE protagonist catalogues
- `output/individual/pde/controls/`: individual PDE control catalogues before and after metric enrichment
- `output/individual/pde/analysis/`: PDE contagion, coverage, individual-change, and mixed-effects results
- `output/individual/pfe/catalogue/protagonists_raw.csv`: extracted PFE protagonist records
- `output/individual/pfe/catalogue/protagonists_master.csv`: PFE protagonists enriched with individual metrics
- `output/individual/pfe/controls/`: PFE individual control catalogues
- `output/individual/pfe/analysis/`: PFE contagion, coverage, individual-change, and mixed-effects results

The output tables use the following conventions:

- `_raw`: rows before filtering
- `_filtered`: isolated or full-window event rows
- `_with_metrics`: metric-enriched tables
