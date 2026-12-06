# Technical Report: Telecom AI Project

## 1. Objective

This project investigates real-world LTE and 5G network telemetry
using data science, machine learning, explainability and a
retrieval-augmented generation (RAG) assistant.

The main objectives are:
1. Explore network KPI quality and measurement gaps.
2. Forecast the next 15-minute LTE RB utilization observation.
3. Identify unusual network KPI observations.
4. Explain model behaviour using SHAP.
5. Build a local RAG assistant for querying project results.

## 2. Dataset and Scope

Dataset:
Performance Management Counters from Live 5G, 4G and 2G
Radio Access Network.

Source: https://zenodo.org/records/17815388
Dataset DOI: 10.5281/zenodo.17815388
Research paper:
https://doi.org/10.1038/s41597-026-07723-0

License: CC BY 4.0.

This analysis uses Dataset_01 LTE 2100 MHz and NR 1800 MHz.

The extracted LTE and NR datasets each contain:
- 151,026 records
- 19 columns
- 25 base stations

The records cover March to October 2023.

The data contains station-sector timestamp measurements.
The dominant measurement interval is 15 minutes.

## 3. Data Quality and Exploration

The analysis examined:
- Missing KPI values
- Missingness by base station
- Measurement intervals and time gaps
- Station-sector record counts
- LTE and NR KPI distributions

Site 135 contained 3,556 records in which all KPI
measurements were missing. It was excluded from modelling.

Long measurement gaps were not interpolated automatically.
High KPI readings were not removed merely because they
appeared extreme.

LTE was selected for the initial forecasting and anomaly
detection case study because its RB utilization showed
greater variation in the analysed data.

## 4. Forecasting Methodology

### 4.1 Forecasting task

The task predicts the next 15-minute LTE RB utilization
observation for Site 199, Sector 2.

### 4.2 Data preparation

- Records were ordered chronologically.
- Only consecutive 15-minute timestamp pairs were retained
  for target construction.
- Longer measurement gaps were treated as separate
  continuous segments.
- Lag and rolling features were constructed within segments.
- Rolling statistics used previous observations.
- Data was divided chronologically into training and testing.

### 4.3 Models

The following approaches were compared:
- Persistence Baseline
- Random Forest
- Linear Regression

TimeSeriesSplit was used for chronological validation
on the training portion.

### 4.4 Reported final-test results

| Model | MAE | RMSE | R2 |
|---|---:|---:|---:|
| Persistence Baseline | 2.1862 | 3.0871 | 0.2544 |
| Linear Regression | 2.3250 | 2.9679 | 0.3108 |

The Persistence Baseline achieved the lowest reported
final-test MAE.

Linear Regression achieved the best reported final-test
RMSE and R2 among the compared models.

There is no single model that was best on every metric.

### 4.5 Forecasting limitations

The original test period was reused during model comparisons.
Therefore, these results are exploratory and the test set
should not be described as a completely untouched final
evaluation.

The experiment covers one LTE station-sector series.
It does not establish generalization to unseen network sites.

## 5. Anomaly Detection

### 5.1 Method

Isolation Forest was applied to four KPI-derived features:
- 4G RB utilization
- utilization_change
- rolling_mean_4
- rolling_std_4

Feature engineering respected continuous time segments.

### 5.2 Results

- Evaluated observations: 1,383
- Detected anomalies: 123
- Detected proportion: approximately 8.89%

Anomalies represent observations identified as unusual
by the fitted Isolation Forest model.

### 5.3 Interpretation and limitations

No ground-truth anomaly labels were available.

Consequently:
- Detected anomalies are not confirmed network failures.
- The results do not establish incident detection accuracy.
- The contamination setting and model assumptions affect
  the number of flagged observations.

The results should be interpreted as exploratory
unsupervised anomaly detection.

## 6. SHAP Explainability

SHAP was used to examine feature contributions
to the Isolation Forest model output.

### 6.1 Global feature importance

| Feature | Mean absolute SHAP |
|---|---:|
| utilization_change | 0.016408 |
| 4G RB utilization | 0.016367 |
| rolling_std_4 | 0.011852 |
| rolling_mean_4 | 0.011721 |

The two highest global mean absolute SHAP values
belong to utilization_change and 4G RB utilization.

Mean absolute SHAP represents average contribution
magnitude. It does not establish causal relationships.

### 6.2 Individual observation

For the examined Site 199, Sector 2 observation
on October 11, the largest absolute SHAP contributions
were:

| Feature | Absolute SHAP |
|---|---:|
| rolling_std_4 | 0.144506 |
| 4G RB utilization | 0.132930 |
| rolling_mean_4 | 0.131425 |
| utilization_change | 0.004862 |

These values describe the examined model output
and observation. They should not be generalized
to all network observations.

## 7. RAG Assistant Architecture

### 7.1 Components

- Sentence Transformers: all-MiniLM-L6-v2
- Vector database: ChromaDB
- Local language model: Ollama, llama3.2:1b
- Numerical verification: Python

### 7.2 Knowledge base

The ChromaDB collection is named:

telecom_project_results

It currently indexes three project-result documents:
- project_results_summary.csv
- shap_feature_importance.csv
- shap_oct11_site199_sector2_1215.csv

### 7.3 Query workflow

1. Receive a user question.
2. Identify the supported question category.
3. Retrieve relevant project evidence from ChromaDB.
4. Extract and verify numerical facts using Python.
5. Pass verified facts to Ollama for explanation.
6. Return the explanation, verified facts and source.
7. Reject unsupported questions when no supported
   question category is identified.

Python verification is authoritative for numerical
results. Ollama is used to explain, not independently
establish, project metrics.

### 7.4 Supported categories

- Forecasting results
- Anomaly detection results
- Global SHAP importance

The current assistant is limited to the three indexed
project-result documents. It is not a general-purpose
telecom knowledge assistant.

## 8. RAG Evaluation

Six programmed functional and prompt-quality checks
were completed.

| Test | Result |
|---|---|
| Forecasting extraction | PASS |
| Anomaly detection extraction | PASS |
| Global SHAP extraction | PASS |
| Unsupported question handling | PASS |
| Anomaly prompt quality | PASS |
| SHAP prompt quality | PASS |

Result: 6/6 programmed checks passed.

This is a small functional evaluation. It does not
represent comprehensive answer accuracy, retrieval
benchmarking or statistical validation.

## 9. Overall Limitations

1. Forecasting focuses on one station-sector series.
2. The original test period was reused during model comparisons.
3. Network-wide forecasting generalization is unverified.
4. Anomaly detections have no ground-truth labels.
5. SHAP contributions do not imply causation.
6. The RAG knowledge base contains only three documents.
7. Small local language models may generate unsupported
   explanations without evidence constraints.
8. The current RAG evaluation contains only six programmed
   checks.

## 10. Conclusion

The project demonstrates an end-to-end workflow combining
telecom data exploration, time-series forecasting,
unsupervised anomaly detection, model explainability
and a local RAG assistant.

The forecasting results show that a simple persistence
baseline achieved the lowest reported MAE, while Linear
Regression achieved the best reported RMSE and R2.

Isolation Forest identified unusual KPI observations,
and SHAP provided global and individual feature
contribution analysis.

The RAG assistant connects project reports to a local
language model while using Python to verify numerical
facts and source attribution.

The work is an exploratory case study and provides
a foundation for future evaluation on additional sites,
longer time periods and labelled network events.

## 11. References

Lehoczký, P. et al. (2026). Performance Management Counters
from Live 5G, 4G and 2G Radio Access Network.
Scientific Data, 13, Article 1480.
https://doi.org/10.1038/s41597-026-07723-0

Lehoczký, P. et al. (2026). Performance Management Counters
from Live 5G, 4G and 2G Radio Access Network [Dataset].
Zenodo.
https://doi.org/10.5281/zenodo.17815388

Dataset license: Creative Commons Attribution 4.0
International (CC BY 4.0).
