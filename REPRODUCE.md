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

### Event sequence analysis

Run after both raw event catalogues and the offline match data have been created:

1. `14_analyse_event_sequences.ipynb`

The notebook pairs consecutive PDE/PFE events for the same affected team within the same match and half. Its additive expectation is estimated from raw PDE/PFE events that have no other event for that team within five minutes, regardless of event family, and have complete within-half metric windows. Events for the opposing team do not disqualify an event. It writes the metric-enriched baseline and type counts, sequence metrics, tests, and heatmaps to `output/sequence/analysis/`.

### Event sequence controls

Run after notebook `14_analyse_event_sequences.ipynb`:

1. `15_analyse_event_sequence_controls.ipynb`

The notebook matches each sequence to one nearest first-event-only control from another match, requiring the same first-event family and type, period, score difference, and a start time within 15 minutes. A control has no later target-team PDE/PFE through the matched follow-up window. It compares each sequence with its control using paired Wilcoxon signed-rank tests and rank-biserial effect sizes, with FDR correction across metric and composite tests. Since a match can contribute multiple sequences and controls may be reused, the test does not model match-level clustering; interpret p-values as exploratory. It writes matched controls, contrasts, tests, and a heatmap to `output/sequence/analysis/`.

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
- `output/sequence/analysis/`: event-sequence metric tables, statistical tests, and figures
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
