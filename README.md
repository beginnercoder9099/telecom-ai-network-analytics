# Telecom AI: Network KPI Forecasting, Anomaly Detection and RAG

## Project Overview

An end-to-end data science project using real-world LTE and 5G
radio access network telemetry.

The project investigates:
- LTE radio resource utilization forecasting.
- Network KPI anomaly detection using Isolation Forest.
- Model explainability using SHAP.
- A retrieval-augmented generation (RAG) assistant using
  ChromaDB, sentence-transformers and Ollama.

## Dataset

Source: Performance Management Counters from Live 5G, 4G
and 2G Radio Access Network.

- Repository: https://zenodo.org/records/17815388
- DOI: https://doi.org/10.5281/zenodo.17815388
- License: Creative Commons Attribution 4.0 International
  (CC BY 4.0)
- Research paper:
  https://www.nature.com/articles/s41597-026-07723-0

This project uses Dataset_01 LTE 2100 MHz and NR 1800 MHz
CSV files. The data contains anonymized network identifiers
and real-world performance-management counters.

Please cite both the dataset record and research paper when
reusing the dataset.

## Project Structure

```text
Project_01_Telecom_AI/
|
|-- data/
|   |-- raw/
|   |-- processed/
|
|-- notebooks/
|   |-- 01_telecom_ai_end_to_end.ipynb
|
|-- models/
|   |-- chroma_db/
|
|-- reports/
|   |-- project_results_summary.csv
|   |-- shap_feature_importance.csv
|   |-- rag_evaluation_results.csv
|
|-- documents/
|
|-- src/
|
|-- README.md
```

## Main Analysis

### 1. Data Exploration

- Inspected LTE and NR telemetry.
- Examined missing values and measurement gaps.
- Identified incomplete station-sector segments.
- Preserved genuine high KPI readings rather than
  automatically treating them as data errors.
- Excluded Site 135 from modelling because all KPI
  measurements were missing in its observed records.

### 2. LTE KPI Forecasting

Target: Next 15-minute LTE RB utilization for
Site 199, Sector 2.

Models compared:
- Persistence Baseline
- Random Forest
- Linear Regression

Reported final-test results:

| Model | MAE | RMSE | R2 |
|---|---:|---:|---:|
| Persistence Baseline | 2.1862 | 3.0871 | 0.2544 |
| Linear Regression | 2.3250 | 2.9679 | 0.3108 |

The Persistence Baseline achieved the lowest reported
test MAE. Linear Regression achieved the best reported
test RMSE and R2 among these models.

These results are exploratory. The original test period
was reused during model comparisons, so it is not an
untouched final evaluation. Results represent one
station-sector case study, not network-wide performance.

### 3. Anomaly Detection

Algorithm: Isolation Forest

- Evaluated observations: 1,383
- Detected anomalies: 123
- Detected proportion: approximately 8.89%

The detections represent unusual KPI observations.
They are not confirmed network failures or incidents.
No ground-truth anomaly labels were available.

### 4. SHAP Explainability

Top global features by mean absolute SHAP:

| Feature | Mean absolute SHAP |
|---|---:|
| utilization_change | 0.016408 |
| 4G RB utilization | 0.016367 |
| rolling_std_4 | 0.011852 |
| rolling_mean_4 | 0.011721 |

Mean absolute SHAP describes average contribution
magnitude. It does not establish causation.

### 5. RAG Assistant

Technologies:
- ChromaDB
- Sentence Transformers
- all-MiniLM-L6-v2 embeddings
- Ollama
- Llama 3.2 1B

The assistant retrieves project-result documents,
uses Python to verify numerical facts, and uses the
local language model to explain the evidence.

Supported question categories:
- Forecasting results
- Anomaly detection results
- Global SHAP importance

Unsupported questions are rejected when they cannot
be answered from the currently indexed project reports.

The current knowledge base contains three project-result
CSV documents. It is a project-results assistant, not
a general telecom knowledge assistant.

### RAG Evaluation

Six functional and prompt-quality checks passed:

- Forecasting result extraction
- Anomaly count extraction
- Global SHAP feature extraction
- Unsupported-question rejection
- Anomaly explanation quality
- SHAP explanation quality

Result: 6/6 programmed checks passed.

This is a small functional evaluation, not a claim of
100% general answer accuracy.

## Limitations

- Forecasting is evaluated on one LTE station-sector series.
- The original test period was reused during model comparisons.
- Results do not establish generalization to unseen sites.
- Isolation Forest detections lack ground-truth labels.
- Anomalies should not be interpreted as confirmed incidents.
- SHAP values describe model contributions, not causal effects.
- RAG currently indexes only three project-result documents.
- Small language models can produce unsupported explanations;
  Python verification is used to protect numerical facts.

## Reproducibility

The main workflow and analysis are documented in:

`notebooks/01_telecom_ai_end_to_end.ipynb`

The raw dataset must be downloaded separately from Zenodo.
Do not upload large raw data files or the local ChromaDB
database to GitHub unless there is a specific reason.

Install the required Python packages in the environment
used by the notebook before running it. Check the notebook
for the exact imports and model setup.

## Dataset Citation

Lehoczký, P. et al. (2026). Performance Management Counters
from Live 5G, 4G and 2G Radio Access Network.
Scientific Data, 13, 1480.
https://doi.org/10.1038/s41597-026-07723-0

Lehoczký, P. et al. (2026). Performance Management Counters
from Live 5G, 4G and 2G Radio Access Network [Dataset].
Zenodo. https://doi.org/10.5281/zenodo.17815388

Dataset license: CC BY 4.0.
