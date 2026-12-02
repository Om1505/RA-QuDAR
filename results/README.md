# Experimental Results

This directory contains the exported experimental results of the RA-QuDAR project.

## Directory Structure

- **smoke/** — Initial functional validation and small-scale evaluation.
- **full/** — Complete benchmark evaluation on FiQA and SciDocs, including baseline comparisons, ablation studies, hyperparameter sensitivity, reliability calibration, statistical significance tests and computational cost analysis.
- **noise/** — Exploratory noise robustness evaluation using topic drift and negation with frozen FULL-mode hyperparameters.

Each directory includes the corresponding experimental configurations, evaluation metrics and generated visualizations.

Raw datasets, model checkpoints, retrieval indexes and runtime caches are excluded because they can be regenerated using the provided notebooks.
