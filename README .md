# Capstone Project

## Vision Insurance Fraud Detection — Final Report

### 1. Define the Problem Statement

Vision insurance claims can contain suspicious billing, procedure combinations, eligibility information and repeated services. Reviewing every claim manually is resource intensive, while reviewing too few claims can leave fraud undetected. This project investigates whether machine learning can prioritize potentially fraudulent claims for human review.

The goal is to rank claims using information intended to be available at submission, then apply a review threshold that balances detection and false alerts. The principal challenges are rare fraud labels (approximately 3%), changing claim patterns over time, incomplete histories, and unequal detection across fraud schemes. High accuracy alone is insufficient because predicting every claim as non-fraud already achieves approximately 97% accuracy.

Potential benefits include a more focused review queue and earlier identification of suspicious patterns. These are intended benefits, not demonstrated operational savings. The project uses entirely synthetic data and does not establish real-world fraud, payment denial decisions or financial recoveries.

### 2. Model Outcomes or Predictions

This is **supervised binary classification**. Historical predictors are paired with the supplied target `is_fraud`: 1 represents a synthetic fraud label and 0 a synthetic non-fraud label. Regression is not used because the target is a category rather than a continuous amount. Unsupervised anomaly detection could be future work, but it was not evaluated because labeled examples are available.

For each claim, the selected Gradient Boosting model produces:

- A fraud score from `predict_proba`, used to rank claims. Its probability calibration on future claims has not been established.
- A review flag: score **≥ 0.50** is flagged; a lower score is not flagged under this policy.

A flag means “prioritize for review,” not “confirmed fraud.” The model does not predict the fraud category. 

### 3. Data Acquisition

The project uses the supplied **VisionInsurance_claims_dataset.csv** source: [https://www.kaggle.com/datasets/ashok0282/synthetic-vision-insurance-claims-fraud-detection](https://www.kaggle.com/datasets/ashok0282/synthetic-vision-insurance-claims-fraud-detection).

The dataset contains **38,476 claims, 47 columns, and 1,154 fraud labels**. There are 40 candidate predictors, six metadata columns and one binary target. One row represents one claim.

| Information included | Examples | Reason for inclusion |
|---|---|---|
| Billing and claim size | Total billed, amount per line, units | Identify unusual billing intensity and claim composition |
| Procedures and diagnoses | Exam flags, imaging, fitting/contact combinations | Capture potentially suspicious combinations |
| Member and plan context | Plan type, allowance, age, chronic-condition flag | Describe claim context; snapshot availability remains a limitation |
| Coverage | Outside-coverage flag, days after coverage end | Represent possible eligibility mismatches |
| Prior member/provider activity | Prior counts, imaging share, duplicate flag, time since exam | Represent repeat submissions and historical behavior |
| Target and audit metadata | `is_fraud`, `fraud_type`, identifiers and dates | Supervised learning, chronological splitting and traceable evaluation |

**Source limitation:** This project acquired one synthetic claim-level dataset plus its documentation. Different feature groups are not independent data sources. No external eligibility, provider registry or investigation records were joined. A future extension could combine raw claim lines, effective-dated eligibility and benefits, and adjudicated investigation outcomes using claim/member/provider keys and point-in-time controls. 

The dataset is suitable for demonstrating preprocessing, supervised model comparison, chronological evaluation and error analysis in a capstone. It is insufficient by itself to validate a production fraud-detection system.

### 4. Data Preprocessing/Preparation

**a. Missing values, inconsistencies and quality checks**

Dates were parsed as datetimes. Executed checks verified unique claim IDs, no duplicate rows, nonmissing dates/targets, binary target values, and submission dates on or after service dates. No duplicate records needed removal. Genuine repeated billing claims were retained because they may represent the behavior being detected.

| Feature group | Preparation | Rationale |
|---|---|---|
| Numeric | Impute missing values with training medians | Preserve claims without complete history |
| Missing history | Add five missingness indicators | Distinguish unavailable history from observed median-like values |
| Categorical | Fill missing values with “Not supplied,” then one-hot encode | Missing diagnosis does not establish absence of illness |
| Binary | Preserve 0/1 values; training-mode imputation if missing | Keep flag meaning |
| Numeric for LR, KNN and SVM | StandardScaler after imputation | Put measurements on comparable scales |
| Numeric for tree models | No scaling | Tree splits do not require standardization |

Missingness is handled in the model inputs rather than deleting incomplete claims or asserting that the underlying information is now known. Extreme billing values are retained because they may carry fraud signal; no percentile capping or outlier removal was applied. Numeric finiteness and binary-value checks were included. No oversampling was performed.

**b. Training, validation and holdout split**

Claims were sorted and split by **submission date**, which represents arrival in the scoring workflow. Service-date splitting could incorrectly make a late-submitted claim available for training too early.

| Partition | Submission dates | Claims | Fraud labels | Purpose |
|---|---|---:|---:|---|
| Training | Before 2025-01-01 | 18,480 | 556 | Fit pipelines and conduct internal chronological CV |
| Validation | 2025-01-01 through 2025-06-30 | 10,285 | 304 | Select model candidate and threshold |
| Development holdout | From 2025-07-01 | 9,711 | 294 | Evaluate the frozen approach on later claims |

The final partition serves the test role, but is called a **development holdout** because earlier exploration included these data. It is not an untouched independent test. Members/providers can recur across periods, so this does not test unseen-provider performance.

**c. Feature analysis, encoding and leakage prevention**

The CSV already contains engineered billing ratios, procedure flags and prior-history summaries; these were not reconstructed from raw claims. The guide defines history using earlier-day submissions. IDs, raw dates and `fraud_type` were excluded from model inputs. Integer-coded `claim_frequency_code` was treated as categorical. The 40 predictors became **58 transformed model columns** through one-hot encoding and history indicators.

Imputers, encoders and scalers were fitted only on training data, separately inside every cross-validation fold. Validation and holdout used the fitted transformations. Keeping preprocessing inside each scikit-learn pipeline prevents their statistics from entering training. Upstream historical-feature construction and label availability at each boundary remain assumptions; splitting cannot repair already leaky source features. Age and coverage snapshots require additional point-in-time verification.

### 5. Modeling

The notebook evaluates an always-non-fraud baseline and five supervised classifiers:

| Model | Why considered | Evaluated baseline configuration |
|---|---|---|
| Dummy classifier | Establish the accuracy achievable without fraud detection | Always predict non-fraud |
| Logistic Regression | Linear benchmark for relationships between predictors and target | Maximum 2,000 iterations; scaled numeric inputs |
| K-Nearest Neighbors | Test whether similar claims share fraud labels | Five neighbors; uniform weighting; scaled numeric inputs |
| Decision Tree | Capture nonlinear rules and feature interactions | Unrestricted tree; unscaled numeric inputs |
| Support Vector Machine | Test a nonlinear decision boundary | RBF kernel, probability estimates; scaled numeric inputs |
| Gradient Boosting | Combine shallow trees to learn nonlinear interactions | 100 trees, depth 3, learning rate 0.10, minimum leaf size 20 |

These are specified baselines rather than equally tuned models. 

Gradient Boosting led the baseline comparison by validation average precision. Its search tested depth **[2, 3]**, minimum leaf size **[20, 50]**, and learning rate **[0.05, 0.10]**, holding the number of trees at **100**. Eight configurations across three chronological folds required **24 fits**.

| Fold | Fit on earlier submissions | Evaluate on |
|---|---|---|
| 1 | Before July 2024 | July–August 2024 |
| 2 | Before September 2024 | September–October 2024 |
| 3 | Before November 2024 | November–December 2024 |

Whole submission dates stay together. The complete pipeline is refitted in each fold, assuming labels and historical inputs were available at that boundary.

CV selected depth 3, learning rate 0.10 and minimum leaf size 20, with mean AP **0.8263**. This matched the baseline settings. However, the depth-2 candidate achieved higher AP in all six months of the later validation period. The final choice was therefore **validation-selected, not the CV winner**.

| Final setting | Value |
|---|---|
| Algorithm | GradientBoostingClassifier |
| Trees | 100 |
| Maximum depth | 2 |
| Learning rate | 0.10 |
| Minimum leaf size | 20 |
| Review threshold | 0.50 |

The final fitted pipeline and threshold were frozen before the reported holdout evaluation. The model was not refitted on training plus validation.

### 6. Model Evaluation

**Evaluation metrics and selection criteria**

| Metric | Interpretation and use |
|---|---|
| Average precision (AP) | Summarizes precision–recall ranking performance; primary model-comparison and CV metric |
| Precision | Fraction of flagged claims with fraud labels; measures alert quality |
| Recall | Fraction of fraud-labeled claims detected; measures coverage |
| F1 | Harmonic mean of precision and recall; threshold-selection criterion |
| Accuracy | Overall correctness; secondary because non-fraud dominates |
| ROC AUC | Additional ranking diagnostic in the notebook; not the selection criterion |
| Review volume and confusion counts | Quantify claims flagged, fraud detected/missed and false alerts |

The always-non-fraud baseline achieves approximately **97.04% validation accuracy and zero recall**. This demonstrates why accuracy alone cannot identify the most useful classifier.

**Baseline validation comparison at threshold 0.50**

| model | average_precision | precision | recall | f1 | flagged_claims |
|---|---|---|---|---|---|
| Gradient Boosting | 0.5987 | 0.5954 | 0.6776 | 0.6338 | 346 |
| Logistic Regression | 0.3217 | 0.0909 | 0.6974 | 0.1608 | 2333 |
| SVM | 0.3199 | 0.1890 | 0.5987 | 0.2873 | 963 |
| Decision Tree | 0.1895 | 0.2486 | 0.7303 | 0.3709 | 893 |
| KNN | 0.1635 | 0.2292 | 0.3618 | 0.2806 | 480 |

**Interpretation.** Gradient Boosting has the highest AP and F1 among these baseline configurations. The unrestricted Decision Tree has higher recall but many false alerts, while Logistic Regression flags a large number of claims with low precision. 

**Final candidate and threshold selection**

Depth-2 Gradient Boosting improves validation AP from **0.5987 to 0.7237**, and F1 from **0.6338 to 0.7378**, compared with the depth-3 baseline. Thresholds 0.10, 0.20, 0.30, 0.40 and 0.50 were evaluated on validation. Threshold **0.50** had the highest F1 among these five values. It is not claimed to be optimal over every possible threshold or under unknown business costs.

**Validation versus development holdout**

| dataset | average_precision | precision | recall | f1 | flagged_claims | detected_fraud | missed_fraud | false_alerts |
|---|---|---|---|---|---|---|---|---|
| Validation (used for selection) | 0.7237 | 0.8565 | 0.6480 | 0.7378 | 230 | 197 | 107 | 33 |
| Development holdout | 0.6106 | 0.7626 | 0.5136 | 0.6138 | 198 | 151 | 143 | 47 |

**Interpretation.** On 9,711 development-holdout claims, the model flagged **198 (2.04%)**, detected **151 of 294 fraud labels (51.36%)**, and generated **47 false alerts**. Precision was **76.26%**. Reviewing a small share of claims concentrated fraud labels into the queue, but **143 fraud-labeled claims were missed**. AP and recall declined from validation, indicating weaker later-period performance without establishing its cause.

**Detection by fraud scheme**

| fraud_type | fraud_claims | detected | missed | recall |
|---|---|---|---|---|
| frequency_abuse | 47 | 0 | 47 | 0.0000 |
| ineligible_member | 29 | 3 | 26 | 0.1034 |
| excessive_billing | 74 | 27 | 47 | 0.3649 |
| unbundling | 43 | 24 | 19 | 0.5581 |
| upcoding | 56 | 53 | 3 | 0.9464 |
| duplicate_billing | 28 | 27 | 1 | 0.9643 |
| phantom_materials | 17 | 17 | 0 | 1.0000 |

**Interpretation.** Detection is strongest for duplicate billing, upcoding and phantom materials, but frequency abuse has zero detected cases and only 3 of 29 ineligible-member cases are detected. Frequency abuse, ineligible-member fraud and excessive billing account for **83.9% of missed fraud**. Small group counts make individual recall estimates uncertain. The binary model therefore does not provide comprehensive fraud-scheme coverage.

The highest training-based feature importance belongs to the prior exact duplicate flag (0.1434), followed by billed amount per line (0.0987), imaging with routine primary diagnosis (0.0941), and provider prior imaging share (0.0888). These are normalized impurity importances, not causal effects, probability changes or fractions of fraud detected. Correlated inputs and feature cardinality can affect them.

**Conclusion and limitations**

Depth-2 Gradient Boosting was the preferred evaluated candidate for this capstone because of its later-validation ranking performance and the precision–recall balance at the chosen threshold. 

The study is limited by synthetic labels, potentially generator-specific signals, unresolved point-in-time snapshot and label availability, repeated validation selection, prior holdout inspection, recurring providers and small fraud-scheme counts. No real-world financial benefit or probability calibration was established. Future work should validate historical construction, improve weak-scheme features, define actual review costs/capacity, and evaluate on a **new future period or independent investigated dataset**. Improvements informed by this holdout must not reuse it as independent confirmation.

**Reproducibility and project files**

- [Executed project notebook](notebook/VisionInsuranceFraudDetection.ipynb)
- [Dataset guide](dataset/Dataset_Guide.md) and [dataset](dataset/VisionInsurance_claims_dataset.csv)
- [Dependencies](requirements.txt)
- Results, fitted pipeline and model metadata: `artifacts/`

Extract the complete submission package, install dependencies with `python -m pip install -r requirements.txt`, and run the notebook cells in order. The notebook regenerates results and requires no pre-existing split files. All 32 code cells completed in a fresh IPython process; outputs and plots were captured and notebook format validated. A separate Jupyter kernel could not start in the execution environment, so interactive execution on the user's machine was not independently tested. Saved-model reload predictions matched the original pipeline. Load only trusted joblib files with compatible dependencies.
