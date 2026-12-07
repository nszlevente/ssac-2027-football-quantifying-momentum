# Football PDE Analysis

This repository contains the analysis pipeline for studying behavioural change following Psychological Disruption Events (PDEs) and Positive Flow Events (PFEs). The project covers event detection, behavioural metrics, control windows, individual-level analyses andseverity analysis.

## Repository contents

The notebooks are organised into event-level pipelines and individual-level event extraction and analysis. See [REPRODUCE.md](REPRODUCE.md) for the dependency-aware execution order.

- `00_download_standard_data.ipynb`: Downloads and stores StatsBomb match data offline.
- `01_detect_pde_events.ipynb`: Detects PDE events and creates raw and filtered catalogues.
- `02_detect_pfe_events.ipynb`: Detects PFE events and creates raw and filtered catalogues.
- `03_calculate_behavioural_metrics.ipynb`: Calculates behavioural metrics before and after events.
- `04_find_cross_match_controls.ipynb`: Finds cross-match control windows and calculates their metrics.
- `05_detect_behavioural_change.ipynb`: Compares behavioural change before and after events and against controls.
- `06_pde_extract_individual_events.ipynb`: Extracts affected players for individual PDE events.
- `07_pfe_extract_individual_events.ipynb`: Extracts protagonists for individual PFEs, excluding team-level Let-Off events.
- `08_calculate_individual_metrics.ipynb`: Calculates individual player behavioural metrics within event windows.
- `09_find_individual_controls.ipynb`: Creates and enriches player-level controls for individual events.
- `10_analyse_contagion.ipynb`: Analyses the spread of behavioural change between players.
- `11_analyse_individual_change.ipynb`: Analyses individual performance and behavioural change.
- `12_fit_mixed_effects_model.ipynb`: Fits mixed-effects statistical models for individual changes.
- `13_analyse_severity.ipynb`: Analyses the severity and correlations of PDE event types.
- `14_analyse_event_sequences.ipynb`: Tests whether consecutive PDE/PFE events for the same team have compounding or cancelling effects on behavioural momentum, using team-isolated event baselines.
- `15_analyse_event_sequence_controls.ipynb`: Compares event sequences with one nearest cross-match first-event-only control using paired Wilcoxon tests and rank-biserial effect sizes.

## Data source and usage

The analysis uses open football event data made available by StatsBomb. The data are available from the [StatsBomb Open Data repository](https://github.com/statsbomb/open-data). The download notebook retrieves the data and stores a local offline copy in `sb_offline_data/`.

## Output structure

All generated artefacts are grouped by analysis family and processing stage.

### PDE event-level outputs

- `output/pde/catalogue/events_raw.csv`: all detected PDE candidates before isolation and full-window filtering
- `output/pde/catalogue/events_filtered.csv`: isolated PDEs with complete pre/post analysis windows
- `output/pde/catalogue/events_with_metrics.csv`: PDE events enriched with pre-event, post-event, and change metrics
- `output/pde/controls/controls.csv`: cross-match control windows matched to PDE events
- `output/pde/controls/controls_with_metrics.csv`: control windows enriched with the same behavioural metrics
- `output/pde/analysis/`: PDE behavioural-change heatmaps and severity-correlation results

### PFE event-level outputs

- `output/pfe/catalogue/events_raw.csv`: all detected PFE candidates before filtering
- `output/pfe/catalogue/events_filtered.csv`: isolated PFEs with complete analysis windows
- `output/pfe/catalogue/events_with_metrics.csv`: PFE events enriched with behavioural metrics
- `output/pfe/controls/controls.csv`: cross-match control windows matched to PFE events
- `output/pfe/controls/controls_with_metrics.csv`: metric-enriched PFE control windows
- `output/pfe/analysis/`: PFE behavioural-change figures

### Event sequence outputs

- `output/sequence/analysis/`: sequence metrics, composite and metric-specific tests, heatmaps, and matched control results
- `output/sequence/analysis/team_isolated_event_baseline.csv`: metric-enriched PDE/PFE events with no same-team psychological event within five minutes in the same half
- `output/sequence/analysis/team_isolated_baseline_counts.csv`: team-isolated baseline event counts by family and type
- `output/sequence/analysis/event_sequence_control_heatmap.png`: paired rank-biserial effects versus cross-match first-event-only controls
- `output/sequence/analysis/event_sequence_control_windows.csv`: selected first-event-only control events from other matches
- `output/sequence/analysis/event_sequence_control_metric_tests.csv`: metric-level paired Wilcoxon tests and rank-biserial effects

### Individual-level outputs

Individual outputs are separated by event family under `output/individual/pde/` and `output/individual/pfe/`. Set `MODE` to the corresponding event family in notebooks 08–12 to run that branch.

- `output/individual/pde/catalogue/protagonists_raw.csv`: player/event records before final protagonist filtering
- `output/individual/pde/catalogue/protagonists_master.csv`: final individual PDE event catalogue
- `output/individual/pde/controls/controls_catalogue.csv`: player-level control windows
- `output/individual/pde/controls/control_catalogue_with_metrics.csv`: metric-enriched player-level controls
- `output/individual/pde/analysis/`: individual change, contagion, coverage, and mixed-effects model tables and figures
- `output/individual/pfe/catalogue/protagonists_raw.csv`: PFE protagonist records from the filtered event catalogue
- `output/individual/pfe/catalogue/protagonists_master.csv`: PFE protagonists enriched with individual metrics
- `output/individual/pfe/controls/`: PFE individual control catalogues
- `output/individual/pfe/analysis/`: PFE contagion, coverage, individual-change, and mixed-effects results

## Output naming conventions

- `_raw` identifies rows before filtering.
- `_filtered` identifies isolated or full-window event rows.
- `_with_metrics` identifies metric-enriched tables.
- `.csv` files contain tabular results, `.png` files contain figures, and `.md` files contain human-readable summaries.

## Reproducibility notes

- Use the Python environment described in `requirements.txt`.
- The download notebook requires network access and uses the permitted StatsBomb open-data source.
- Several stages are computationally intensive and may require substantial memory and storage.
