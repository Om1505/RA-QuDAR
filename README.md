# RA-QuDAR: Evidence-Grounded Reliability-Aware Query Expansion for Adaptive Hybrid Retrieval

Individual semester-long undergraduate Information Retrieval course project.

## Overview

This project implements an adapted reproduction of QuDAR and investigates a reliability-aware extension (RA-QuDAR). It combines original and expanded queries with sparse BM25 and dense Contriever retrieval, yielding four signals. A consistency (C), evidence support (E) and retrieval usefulness (U) estimator determines how strongly expanded-query scores are weighted. The expansion gate scales expanded-query weights by R^eta and renormalizes all weights.

## Repository contents

| Notebook | Purpose |
|---|---|
| [01_RA_QuDAR_SMOKE.ipynb](notebooks/01_RA_QuDAR_SMOKE.ipynb) | Functional check, 12 queries per split |
| [02_RA_QuDAR_FULL.ipynb](notebooks/02_RA_QuDAR_FULL.ipynb) | Main benchmark evaluation, development tuning, ablations, calibration and statistics |
| [03_RA_QuDAR_Noise_Robustness.ipynb](notebooks/03_RA_QuDAR_Noise_Robustness.ipynb) | Exploratory topic-drift and negation stress test with frozen FULL parameters |

The notebooks retain their executed results. GitHub renders them statically; execute them in Colab for live inference. Core code is contained in the notebooks; no separate application server is required.

## Experimental setup

- FiQA: 57,638 documents, 500 development and 648 test queries in FULL mode.
- SciDocs: 25,657 documents and 1,000 test queries in FULL mode.
- Sparse retrieval: BM25. Dense retrieval: `facebook/contriever`. Query expansion: `Qwen/Qwen2.5-1.5B-Instruct`.
- Reliability models: `sentence-transformers/all-MiniLM-L6-v2`, `cross-encoder/nli-deberta-v3-base`, and `cross-encoder/ms-marco-MiniLM-L6-v2`.
- Retrieval depth: 1,000 per signal; seed: 42. Models and data download from public sources; no paid API is used in the submitted runs.
- FULL reliability weights selected on FiQA development: C=0.5, E=0.3, U=0.2; eta=1; evidence/usefulness k=3; gamma=0; usefulness temperature=0.1; constraint mix=0.5; confidence temperature=2. Constant-gate control: 0.6.

## Main results (FULL)

| Dataset | QuDAR-confidence nDCG@10 | RA-QuDAR-confidence nDCG@10 | Relative change | Paired randomization p-value |
|---|---:|---:|---:|---:|
| FiQA | 0.218477 | 0.222218 | +1.71% | 0.323935 |
| SciDocs | 0.156022 | 0.158216 | +1.41% | 0.224155 |

The improvements are modest and not statistically significant. The constant-gate ablation is a strong control; the additional benefit of evidence-based reliability is not established in the main experiment. The separate robustness study uses 12 test queries per dataset, topic drift and negation, and requested corruption levels of 0%, 25% and 50%. It is exploratory rather than definitive evidence of robustness. See the executed noise notebook for exact tables, including changes from clean scores.

## How to reproduce

1. Download or clone this repository. Open the notebooks in Google Colab (`File > Upload notebook`) and select a GPU runtime (the saved experiments used a Tesla T4).
2. Use a Google Drive account you control and authorize `drive.mount('/content/drive')`. The workspace is `/content/drive/MyDrive/RA_QuDAR`. Keep the same workspace for all runs. Do not run simultaneous writers to the SQLite cache.
3. Run notebook 01 from top to bottom (optional smoke check before the full run). Package installation and BEIR dataset download cells are included. A fresh workspace must download datasets/models and build indexes, even in SMOKE mode.
4. Run notebook 02 from top to bottom for the full experiment. Its active configuration uses FULL mode, Qwen, and development-set sensitivity tuning. The submitted run ID is `07fdb65525`. Do not switch optional flags on if reproducing the reported experiment. Runtime depends on cache availability, hardware and download speed.
5. Run notebook 03 after notebook 02 has exported its outputs. Notebook 03 expects `results/FULL/07fdb65525/` inside the Drive workspace, with `config.json`, `frozen_parameters.json`, `fiqa_reliability.json`, and `scidocs_reliability.json`. It also requires the existing `data/` and `cache.sqlite3`; existing `indexes/` speed up execution. If deliberately changing FULL configuration, update both hard-coded FULL-run path references in notebook 03 to the new run ID. Do not retune parameters on test queries.
6. Results are exported to the workspace `results/SMOKE/19e9d012f2/`, `results/FULL/07fdb65525/`, and `results/NOISE_SMALL/07fdb65525_12/`. The notebooks also create ZIP exports. The saved notebook outputs can be inspected without running models.

The notebook installation cells are the primary environment setup. `requirements.txt` lists dependencies for reference, not an exact environment lockfile. CUDA/PyTorch compatibility and remote model revisions can affect reproducibility. Google Colab's built-in PyTorch installation is normally sufficient.

## Limitations

This is an adapted reproduction, not an exact replication of the original paper. Published baselines and locally measured results differ. Model calibration, heuristic splitting, retrieved-evidence quality and small noise samples constrain conclusions. Oracle grid search, paid LLM weighting, alternative retrievers, downstream RAG and the original full-scale noise experiment were not executed in the submitted main runs.

## References and attribution

- QuDAR paper: https://aclanthology.org/2026.acl-long.1791/
- Official QuDAR repository: https://github.com/kaist-dmlab/QuDAR
- DAT reference: https://arxiv.org/abs/2503.23013v1
- BEIR FiQA: https://huggingface.co/datasets/BeIR/fiqa
- BEIR SciDocs: https://huggingface.co/datasets/BeIR/scidocs

Respect upstream code, dataset and model licenses. Raw datasets, checkpoints, indexes, private credentials and runtime caches are not distributed here.
