# Predicting Six-Hour Hypoglycemia Risk in Insulin-Treated ICU Patients Using EHR-Derived Clinical Features

Can an hourly review of the electronic health record identify an insulin-treated adult ICU patient whose glucose will fall below 70 mg/dL in the next six hours? This retrospective MIMIC-IV v3.1 project compares three models for an early-warning alert. Each prediction represents one eligible hour in one ICU stay. The outcome is a **documented** low glucose during follow-up.

**Note:** The [MIMIC-IV](https://physionet.org/content/mimiciv/3.1/) dataset is a credentialed access only dataset from PhysioNet, and actual data is not included in this submission. Proper authorization and training is needed to obtain this data.

The final random forest achieved **AUROC 0.8141** and **average precision 0.0962**. At the screening cutoff, it detected **78.65%** of positive test windows and flagged **30.98 of every 100** eligible windows. Only **5.08%** of flagged windows contained a subsequent low. The model ranked windows by risk, but its raw scores systematically exceeded observed event frequencies.

[Project notebook](6_hour_hypoglycemia_prediction.ipynb) · [Presentation slides (PDF)](predicting_six-hour_hypoglycemia_risk_in_insulin_treated_ICU_patients.pdf) · [Presentation (Recording)](predicting_six-hour_hypoglycemia_risk_in_insulin_treated_ICU_patients.mp4)

## Cohort and Outcome

The analysis used hospital and ICU records from MIMIC-IV v3.1, a single-center deidentified dataset. It included **30,925 patients**, **39,956 ICU stays**, and **2,094,386 eligible hourly windows**. Patients were split 70/15/15, stratified by whether they had any positive window. All stays for a patient remained together. [MIMIC-IV v3.1](https://doi.org/10.13026/kpb9-mt58)

| Partition | Patients | ICU stays | Eligible windows | Positive windows | Prevalence |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 21,647 | 28,001 | 1,458,841 | 27,402 | 1.88% |
| Validation | 4,639 | 5,987 | 313,760 | 5,562 | 1.77% |
| Test | 4,639 | 5,968 | 321,785 | 6,445 | 2.00% |
| **Total** | **30,925** | **39,956** | **2,094,386** | **39,409** | **1.88%** |

At each whole clock hour, an adult needed a documented insulin administration or qualifying completed ICU insulin input segment in the previous 12 hours. The most recent glucose available in the previous six hours had to be at least 70 mg/dL. The patient had to remain in the ICU for the following six hours and have at least one glucose measurement during that interval. A measurement strictly below 70 mg/dL in `(prediction time, prediction time + 6 h]` made the window positive. An hour with no follow-up measurement was excluded.

## Model Development

Training data determined predictor eligibility, feature screening, and fitted preprocessing. The 36 eligible variables described glucose history, insulin exposure, other labs and vitals, patient characteristics, and elapsed ICU time. Mutual information, L1 logistic regression, and prespecified clinical features produced a reduced set of 28. Four logistic-regression comparisons assessed the incremental contribution of feature groups. The full search compared logistic regression, random forest, and histogram-based gradient boosting on the reduced and full sets.

The table shows the configuration with the highest validation average precision (AP) within each family. The selection rule prioritized AP for a rare outcome and used AUROC to break ties.

| Model | Features | Configuration | Validation AP | Validation AUROC |
| --- | ---: | --- | ---: | ---: |
| **Random forest** | **36** | **250 trees, minimum leaf size 30, balanced subsample weights** | **0.1036** | **0.8246** |
| Gradient boosting | 36 | Learning rate 0.05, maximum 31 leaves, minimum leaf size 50 | 0.1005 | 0.8248 |
| Logistic regression | 28 | L2 regularization, C = 0.1, balanced class weights | 0.0648 | 0.7677 |

The 28-feature forest had a slightly higher validation AUROC (0.8249) and a slightly lower AP (0.1028) than the winner. The final model used all 36 features. Numerical differences describe this validation sample.

**Admission and diagnosis-history comparison:** The 36-feature forest already included age and recorded gender. I tested five additional predictors: admission type, hours in the hospital before ICU entry, any prior coded hospitalization, prior diabetes coding, and prior chronic kidney disease coding. Both forests used the same settings and were evaluated on the same 313,760 validation windows.

| Validation measure | Original forest (36 features) | Expanded forest (41 features) |
| --- | ---: | ---: |
| Average precision (primary selection metric) | 0.1036 | 0.1014 |
| AUROC | 0.8246 | 0.8266 |
| Sensitivity | 80.01% | 80.01% |
| Positive predictive value | 4.66% | 4.72% |
| Alerts per 100 eligible windows | 30.47 | 30.06 |

Both forests detected 4,450 of 5,562 positive windows. The expanded forest produced 1,270 fewer false-positive windows, but average precision declined and processing the additional tables increased runtime. I retained the 36-feature forest for the final model. The comparison did not record elapsed times.

## Held-Out Performance and Alert Burden

The test set contained **6,445 positive windows out of 321,785**. Its prevalence of 0.0200 is the reference for average precision. The forest's AP of 0.0962 was **4.80 times** that reference. AUROC and AP summarize the same test scores across thresholds. The two operating points below show how choosing a cutoff changes detection and workload.

| Measure | Screening cutoff | Higher cutoff |
| --- | ---: | ---: |
| Locked score cutoff | 0.17781 | 0.35396 |
| Validation sensitivity target | 80% | 50% |
| Achieved validation sensitivity | 80.01% | 50.00% |
| **Test sensitivity** | **78.65%** | **47.29%** |
| Test specificity | 69.99% | 89.48% |
| **Positive predictive value (PPV)** | **5.08%** | **8.41%** |
| Negative predictive value (NPV) | 99.38% | 98.81% |
| F1 score | 0.0955 | 0.1428 |
| **Alerts per 100 eligible windows** | **30.98** | **11.26** |
| Alerted windows | 99,696 | 36,232 |
| True positives / false positives | 5,069 / 94,627 | 3,048 / 33,184 |
| False negatives / true negatives | 1,376 / 220,713 | 3,397 / 282,156 |

Test sensitivity fell **1.35 percentage points** below the screening target and **2.71 points** below the higher-cutoff target. Raising the cutoff removed **63,464 alerted windows**. Of those, **61,443** had no documented low and **2,021** did. The higher-cutoff alerts are a subset of screening alerts. One patient can contribute several alerted hours before the same low measurement, so estimating clinical workload requires an episode definition and an alert-suppression rule.

**Calibration:** The ten-bin test reliability plot placed the observed frequencies below the ideal line. In the highest score bin, the mean score was about **0.51**, while about **9%** of windows had a documented low. These values are read approximately from the plot. Class weighting can change a forest's score scale. Use the cutoffs as model scores. Displaying a six-hour probability would require calibration on separate development predictions and evaluation in a fresh cohort.

## What the Model Used

In the 50,000-window training sample, median latest glucose was **133.5 mg/dL** in positive windows and **164 mg/dL** in negative windows. The median six-hour minimum was **116 vs. 157 mg/dL**. Monitoring also differed. Positive windows had a median of three prior six-hour readings, compared with one in negative windows. These are descriptive comparisons of overlapping observations.

In a 20,000-window validation sample, shuffling latest glucose reduced AP by **0.0090** on average. The next largest drops came from six-hour minimum glucose (**0.0060**), completed insulin infusion units (**0.0038**), glucose slope (**0.0036**), and latest creatinine (**0.0034**). Each value averages three shuffles. Glucose summaries were strongly correlated and can share importance. These changes describe the fitted model's reliance on its inputs, without identifying causal effects.

**Literature context:** Mantena et al. studied critically ill patients in eICU (AUROC approximately 0.85). Mathioudakis et al. studied near-term hypoglycemia across five hospitals (C-statistic approximately 0.90). Differences in population, prediction horizon, monitoring, and alert denominator limit numerical comparisons. Comparable operating-point figures for sensitivity, PPV, and alerts per 100 eligible hours were unavailable for these benchmarks in the project materials. [Mantena et al. (2022)](https://doi.org/10.1007/s10877-021-00760-7) · [Mathioudakis et al. (2021)](https://doi.org/10.1001/jamanetworkopen.2020.30913)

## Run the Notebook

1. Place `6_hour_hypoglycemia_prediction.ipynb` in the project directory. Set `MIMIC_DATA_DIR` in the first code cell or environment to the MIMIC-IV v3.1 directory containing `hosp/` and `icu/`. The default is `raw_data/`. Compressed and plain CSV tables are supported.
2. Use the commands below in the project directory. The first runs pip with the chosen Python interpreter to install the notebook environment and analysis packages. The second opens the notebook in JupyterLab. The pinned analysis packages were used for functional checks with Python 3.12.
3. Run section 1 and the dictionary-review and template cells in section 2. Before **2.2) Validate the Mapping and Identify the Run**, place the reviewed `mappings.json` beside the notebook. To construct a mapping, verify both glucose source lists, other item IDs, insulin input IDs, and the eMAR name pattern against the v3.1 dictionaries. The generated blank template requires these entries before extraction. Exact reproduction depends on using the same reviewed mapping.
4. Resume at mapping validation and run through section 7. Outputs default to `runs/submission_v1/`. Source extraction reads large files in chunks. Event indexing and model fitting on the full cohort still require substantial memory.

```bash
python -m pip install jupyterlab ipykernel numpy pandas scipy matplotlib seaborn scikit-learn
python -m jupyterlab 6_hour_hypoglycemia_prediction.ipynb
```

| Module | Source tables |
| --- | --- |
| `hosp/` | `d_labitems`, `patients`, `labevents`, `emar`, `emar_detail` |
| `icu/` | `d_items`, `icustays`, `chartevents`, `inputevents` when insulin input IDs are configured |

Use one run directory per concurrent analysis. Complete stages reuse their files. Window construction resumes at the last committed batch. Change `HYPO_RUN_DIR` when changing input data, mappings, features, model settings, or analysis code. Keep patient-linked extracts, windows, and individual split assignments in the credentialed workspace.

## Temporal Safeguards and Limitations

- **Availability at prediction:** A predictor must be charted and stored by the index time. For a completed insulin segment, both completion and storage must precede or coincide with prediction. A delayed lab result cannot displace a same-time bedside glucose that was already available. Same-time retrospective labels use the lab-first tie rule.
- **Insulin encoding:** No qualifying completed segment in six hours yields zero documented units, even if a later infusion occurs. An entirely unknown amount on a qualifying segment remains missing. The input definition does not independently verify route, delivery status, or rate. Ongoing infusions contribute only after completion. Mixed known and unknown amounts yield partial totals.
- **Population and follow-up:** Requiring documented follow-up selects monitored ICU hours. A negative window means that no retained follow-up reading was below threshold. Single-center retrospective data limit generalizability. Window-level detection and alert frequency do not establish distinct episodes caught, bedside pages, or patient benefit.
- **Evaluation independence:** Training, validation, and test patients were disjoint in this run. The boosted-tree candidate used a row-level early-stopping subset within training. Test performance had been examined during earlier project development, so this final evaluation is internal. A prospective silent evaluation could assess calibration, episode-level detection, and alerts per patient-day without acting on alerts.

## Output Guide

Paths below are relative to the run directory. The reported cohort, model selection, importance rankings, and test results come from these aggregate artifacts.

| Path | Contents |
| --- | --- |
| `review/` and `run_manifest.json` | Candidate dictionaries, eMAR frequency tables, reviewed configuration, and source identity |
| `extracted/`, `windows.csv`, `cohort_flow.json` | Adult stays, cleaned events, eligible stay-hours, and aggregate exclusion counts |
| `eda/split_summary.csv`, `eda/features.json` | Cohort by split and the 36 eligible and 28 reduced predictors |
| `eda/` and `eda/figures/` | Training missingness, distributions, univariate comparisons, correlations, mutual information, and L1 screening |
| `final/validation_model_comparison.csv`, `final/validation_permutation_importance.csv`, `final/locked_decisions.json` | Model search, feature reliance, validation targets, and locked cutoffs |
| `final/test_metrics.json` | Both test operating points, confusion counts, discrimination, and window-level alert rates |
| `final/test_roc.png`, `final/test_precision_recall.png`, `final/test_calibration.png` | Test ROC, precision–recall, and reliability plots |

**Verification:** The patient assignment counts match the split summary, the saved finalist follows the validation selection rule, and both held-out operating points use the locked cutoffs. Both confusion matrices reproduce the reported sensitivity, specificity, predictive values, F1, and alert rate. AUROC and AP are the saved full-run values. Functional checks of time boundaries, checkpoint recovery, and end-to-end execution used synthetic records.
