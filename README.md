# Satellite Telemetry Anomaly Detection

Feature extraction, feature selection, and feature-set evaluation for satellite
telemetry anomaly detection, built on the OPS-SAT-AD dataset.

## Contents

- `feature_extraction.ipynb` — extracts 77 candidate features from raw telemetry segments
- `genetic_feature_selection.ipynb`, `forward_backward_selection.ipynb`,
  `unsupervised_feature_selection.ipynb` — feature-selection experiments
- `featureset_evaluation.ipynb` — evaluates XGBoost on the selected feature sets
  (5-fold CV on train + held-out test), and compares `backward list_2` against the
  original OPS-SAT-AD feature set

## Data

- `data/dataset.csv`, `data/segments.csv` — the feature table and raw telemetry used by
  the notebooks in this repo
- `data/ops-sat-ad/dataset.csv` — the original OPS-SAT-AD feature set (18 features)
  used for the benchmark comparison in `featureset_evaluation.ipynb`

## Citation

- Ruszczak, B., Kotowski, K., Evans, D., Nalepa, J.: *The OPS-SAT benchmark for
  detecting anomalies in satellite telemetry*, 2024, Scientific Data, Springer Nature,
  [DOI:10.1038/s41597-025-05035-3](https://doi.org/10.1038/s41597-025-05035-3)
- Dataset: *OPSSAT-AD — anomaly detection dataset for satellite telemetry*,
  [Zenodo:12588359](https://doi.org/10.5281/zenodo.12588359)