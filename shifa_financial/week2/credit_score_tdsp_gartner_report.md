# Credit Score Classification Model
## Technical Report · Financial Analytics Framework (TDSP × Gartner Analytics Maturity)

---

### Document Control

| Field | Detail |
|---|---|
| Document Title | Credit Score Classification — Technical Report (Step 1–14) |
| Source Artifact | `TDSP-gartner.ipynb` |
| Dataset | Kaggle `parisrohan/credit-score-classification` (synthetic data) |
| Version / Date | v1.0 · 14 December 2026 |
| Classification | Internal — raw data contains PII fields (`Name`, `SSN`) |
| Framework | Microsoft TDSP Lifecycle · Gartner Analytics Ascendancy Model |
| Status | Modeling completed · Interpretation cell not executed · Batch scoring and acceptance pending |
| Environment | Python 3 (ipykernel) · pandas 3.0.3 · numpy 2.4.6 · scikit-learn 1.9.0 · xgboost 3.4.1 · lightgbm 4.7.0 · catboost 1.2.10 |

### Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Business Understanding](#2-business-understanding)
3. [Solution Architecture](#3-solution-architecture)
4. [Data Acquisition & Understanding (Step 1–5)](#4-data-acquisition--understanding-step-15)
5. [Modeling (Step 6–14)](#5-modeling-step-614)
6. [Deployment](#6-deployment)
7. [Quality Gates & Governance](#7-quality-gates--governance)
8. [Notebook Review Findings](#8-notebook-review-findings)
9. [Risk Register](#9-risk-register)
10. [Roadmap](#10-roadmap)
11. [Appendix](#11-appendix)

---

## 1. Executive Summary

### KPI Scorecard

| Valid Macro F1 | Valid Accuracy | Valid Macro ROC-AUC | Features (Final) | Model Configurations Compared | Residual Missing |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **0.6817** | **0.6954** | **0.8358** | **49** (no PCA) | **16** (8 models × 2 feature sets) | **0** |

| Dimension | Summary |
|---|---|
| **Objective** | Classify customer credit score (`Poor` / `Standard` / `Good`) from monthly credit-behaviour records. Train covers Jan–Aug (100,000 rows); test covers Sep–Dec (50,000 rows). |
| **Approach** | Clean synthetic noise → engineer financial ratios and lag features → time-based split → leak-free preprocessing → benchmark 8 algorithms on full features and on PCA features. |
| **Selected Model** | **XGBoost on full features (no PCA)**, picked automatically by highest validation Macro F1. |
| **Main Finding** | Gradient-boosted trees clearly win. PCA at 98% variance cut the data from 49 features to only **2 components** and hurt 7 of 8 models. |
| **Key Risks** | PCA collapse · single hold-out validation with no tuning · XGBoost and LightGBM are statistically tied · `Good` class is the weakest (F1 0.63). |
| **Gaps** | Feature-importance cell was never run · test set not scored · pipeline and model not saved. |
| **Recommendation** | Drop PCA, tune the top two boosters with time-aware CV, run the interpretation step, then save the pipeline and score Sep–Dec. |

---

## 2. Business Understanding

| Topic | Detail |
|---|---|
| Problem Statement | Estimate a customer's credit-score tier from historical credit behaviour to support lending review and risk management. |
| Task Type | Multiclass classification (3 ordered classes: Poor < Standard < Good) |
| Primary KPI | Validation **Macro F1** (classes are imbalanced: Standard 53.2% · Poor 29.0% · Good 17.8% in train) |
| Secondary KPIs | Accuracy · Macro ROC-AUC (one-vs-rest) · per-class F1 · training time |
| Key Constraint | The test set contains the *same customers in future months*, so every split and every fitted transformer must respect time order. |

### Analytics Maturity Coverage (Gartner)

| Gartner Level | Question | Coverage | Evidence in Notebook |
|---|---|:---:|---|
| Descriptive | What happened? | ◐ | Shapes, target distribution, data-quality sampling (Step 1–2). No aggregate KPIs or dashboards. |
| Diagnostic | Why did it happen? | ○ | Feature-importance cell (Step 14) has no output. |
| Predictive | What will happen? | ● | Steps 6–13: 16 benchmarked configurations, champion evaluation. |
| Prescriptive | What should be done? | ○ | Not in scope of the notebook. |

● covered · ◐ partial · ○ not covered

---

## 3. Solution Architecture

```mermaid
flowchart LR
    A[train.csv / test.csv<br/>Kaggle via kagglehub] --> B[Step 2-3<br/>Audit & Clean]
    B --> C[Step 4-5<br/>Ratios · Lag Features]
    C --> D[Step 6<br/>Time-based Split]
    D --> E[Step 7-8<br/>Impute · Winsorize · Scale · Encode]
    E --> F[Step 10<br/>PCA 98%]
    E --> G[Step 11<br/>8 Models on Full Features]
    F --> H[Step 11<br/>8 Models on PCA]
    G --> I[Step 12-13<br/>Compare · Champion]
    H --> I
    I --> J[Step 14<br/>Interpretation]
```

### TDSP Stage Mapping

| TDSP Stage | Gartner Alignment | Step | Status |
|---|---|---|:---:|
| Business Understanding | Descriptive · Prescriptive | Section 2 of this report | 🟡 |
| Data Acquisition & Understanding | Descriptive · Diagnostic | 1–5 | ✅ |
| Modeling | Diagnostic · Predictive | 6–14 | ✅ |
| Deployment | Predictive · Prescriptive | — | ⬜ |
| Customer Acceptance | All four levels | — | ⬜ |

🟡 The business framing is not written in the notebook itself; it is reconstructed here from the data and task.

---

## 4. Data Acquisition & Understanding (Step 1–5)

### Step 1 — Environment Setup and Ingestion

| Objective | Method | Output |
|---|---|---|
| Reproducible environment and data load | `kagglehub` download · `pandas` · `numpy` · `scikit-learn` · `RANDOM_STATE = 42` | Train `(100000, 28)` · Test `(50000, 27)` |

| Dataset | Shape | Customers (implied) | Months | Target |
|---|---|---:|---|:---:|
| Train | 100,000 × 28 | 12,500 | 8 (Jan–Aug) | ✔ |
| Test | 50,000 × 27 | 12,500 | 4 (Sep–Dec) | ✘ |

*Customer counts are implied by rows ÷ months, not printed by the notebook.*

### Step 2 — Data Quality Audit

| Item | Finding |
|---|---|
| Target distribution (train) | Standard 53,174 · Poor 28,998 · Good 17,828 |
| Time split of raw files | Train = Jan–Aug · Test = Sep–Dec (no overlap) |
| Corrupt numerics | `Age`: `-500`, `28_` · `Annual_Income`: `34847.84_` |
| Hidden placeholders | `Occupation`: `_______` · `Credit_Mix`: `_` · `Payment_of_Min_Amount`: `NM` · `Payment_Behaviour`: `!@9#%8` |

### Step 3 — Cleaning

| # | Process | Detail |
|:---:|---|---|
| 1 | PII removal | Drop `ID`, `Name`, `SSN` (keep `Customer_ID` and `Month` for lagging and splitting) |
| 2 | Placeholder replacement | `_`, `_______`, `NM`, `!@9#%8`, `nan`, `None`, empty → `NaN` |
| 3 | Numeric repair | Strip `_`, convert 16 numeric columns with `pd.to_numeric(errors='coerce')` |
| 4 | Domain range rules | Out-of-range → `NaN` (table below); negative `Delay_from_due_date` → 0 |
| 5 | Customer-level repair | `Age`, `Occupation`, `Annual_Income`, `Monthly_Inhand_Salary` filled with the customer's own mode |

| Column | Valid Range |
|---|---|
| `Age` | 14 – 100 |
| `Num_Bank_Accounts` · `Num_Credit_Card` · `Num_of_Loan` | 0 – 15 |
| `Interest_Rate` | 0 – 50 |
| `Num_of_Delayed_Payment` | 0 – 50 |
| `Num_Credit_Inquiries` | 0 – 30 |

Remaining `NaN` values are deferred to the leak-free imputers in Step 7.

### Step 4 — Domain Feature Engineering

| Feature | Logic |
|---|---|
| `Credit_History_Months` | Parse "X Years and Y Months" → total months (replaces `Credit_History_Age`) |
| `Num_Loan_Types` | Count of distinct loan types; 0 for "Not Specified" (replaces `Type_of_Loan`) |
| `Debt_to_Income_Ratio` | `Outstanding_Debt` ÷ `Annual_Income` |
| `EMI_to_Salary_Ratio` | `Total_EMI_per_month` ÷ `Monthly_Inhand_Salary` |

### Step 5 — Time-Series Lag Features

Train and test are concatenated, sorted by `Customer_ID` and month, and lagged *within each customer* so that September can reference August.

| Feature | Logic |
|---|---|
| `Prev_Outstanding_Debt` · `Prev_Delay_from_due_date` · `Prev_Credit_Utilization_Ratio` | Value from the previous month (t−1) |
| `Debt_Change_MoM` | `Outstanding_Debt` − `Prev_Outstanding_Debt` |
| `Delay_Change_MoM` | `Delay_from_due_date` − `Prev_Delay_from_due_date` |

**Check printed by the notebook:** for three September customers, `Prev_Outstanding_Debt` equals `Outstanding_Debt`. See [Finding F2](#8-notebook-review-findings) for why this does not by itself prove the link works.

---

## 5. Modeling (Step 6–14)

### Step 6 — Time-based Split (before any fitting)

| Set | Months | Shape (rows × features) |
|---|---|---|
| Train | Jan–Jun | 75,000 × 29 |
| Valid | Jul–Aug | 25,000 × 29 |
| Test | Sep–Dec | 50,000 × 29 |

Target mapping: `Poor = 0`, `Standard = 1`, `Good = 2`. Validation class mix: Standard 51.8% · Poor 28.9% · Good 19.3%. Columns excluded from training: `Customer_ID`, `Month`, `Month_Num`, `Credit_Score`.

### Step 7 — Preprocessing Pipeline (fit on train only)

| Group | Columns | Pipeline |
|---|---:|---|
| Numeric | 25 | Median impute → **Winsorize (P1/P99)** → `RobustScaler` |
| Ordinal | 1 (`Credit_Mix`) | Most-frequent impute → ordinal encode (Bad < Standard < Good) |
| Nominal | 3 (`Occupation`, `Payment_of_Min_Amount`, `Payment_Behaviour`) | Most-frequent impute → one-hot (23 columns) |

A custom `Winsorizer` stores its percentile bounds during `fit`, so bounds come from the training months only.

### Step 8 — Fit and Transform

| Set | Shape | NaN remaining |
|---|---|:---:|
| Train | 75,000 × 49 | No |
| Valid | 25,000 × 49 | No |
| Test | 50,000 × 49 | No |

Feature count: 25 numeric + 1 ordinal + 23 one-hot = **49**.

### Step 9 — Library Installation
`xgboost`, `lightgbm` and `catboost` installed (no analytical output).

### Step 10 — Dimensionality Reduction

| Setting | Result |
|---|---|
| `PCA(n_components=0.98)`, fit on train only | **49 → 2 components** (98.42% variance) |

Two components for 49 features is unusually aggressive and is the likely driver of the poor PCA results below. See [Finding F1](#8-notebook-review-findings).

### Step 11 — Model Training (8 algorithms × 2 feature sets)

| # | Model | Key Parameters | Imbalance Handling |
|:---:|---|---|---|
| 1 | Logistic Regression | `max_iter=1000` | `class_weight='balanced'` |
| 2 | Gaussian Naive Bayes | defaults | — |
| 3 | KNN | `k=15`, distance weights | — |
| 4 | Decision Tree | depth 12 · min leaf 20 | balanced |
| 5 | Random Forest | 200 trees · depth 16 · min leaf 10 | balanced |
| 6 | XGBoost | 250 trees · depth 7 · lr 0.08 · subsample 0.8 · colsample 0.8 | — |
| 7 | LightGBM | 250 trees · depth 8 · 63 leaves · lr 0.08 | balanced |
| 8 | CatBoost | 350 iterations · depth 7 · lr 0.08 | `Balanced` |

### Step 12 — Model Comparison (validation Jul–Aug, sorted by Macro F1)

| Rank | Feature Set | Model | Accuracy | Macro F1 | Weighted F1 | Macro ROC-AUC | Train Time (s) |
|:---:|---|---|---:|---:|---:|---:|---:|
| 1 | Full | **XGBoost** | 0.6954 | **0.6817** | 0.6954 | 0.8358 | 17.06 |
| 2 | Full | LightGBM | 0.6853 | 0.6814 | 0.6858 | **0.8414** | 11.01 |
| 3 | PCA | KNN | 0.6656 | 0.6392 | 0.6628 | 0.8089 | 0.11 |
| 4 | Full | CatBoost | 0.6397 | 0.6355 | 0.6410 | 0.8144 | 29.54 |
| 5 | Full | Random Forest | 0.6343 | 0.6297 | 0.6359 | 0.8181 | 19.94 |
| 6 | Full | Decision Tree | 0.6236 | 0.6191 | 0.6242 | 0.7858 | 3.67 |
| 7 | Full | KNN | 0.6330 | 0.6041 | 0.6309 | 0.7873 | 0.01 |
| 8 | Full | Logistic Regression | 0.5738 | 0.5693 | 0.5761 | 0.7441 | 12.73 |
| 9 | PCA | Random Forest | 0.5481 | 0.5481 | 0.5456 | 0.7549 | 11.40 |
| 10 | Full | Gaussian Naive Bayes | 0.5444 | 0.5460 | 0.5431 | 0.7182 | 0.06 |
| 11 | PCA | LightGBM | 0.5079 | 0.5094 | 0.5011 | 0.7309 | 4.41 |
| 12 | PCA | Decision Tree | 0.4590 | 0.4612 | 0.4510 | 0.6855 | 0.60 |
| 13 | PCA | CatBoost | 0.4234 | 0.4248 | 0.4017 | 0.6703 | 16.62 |
| 14 | PCA | Logistic Regression | 0.4276 | 0.4000 | 0.4361 | 0.5593 | 0.91 |
| 15 | PCA | XGBoost | 0.5331 | 0.3853 | 0.4715 | 0.6496 | 7.14 |
| 16 | PCA | Gaussian Naive Bayes | 0.5115 | 0.2410 | 0.3615 | 0.5601 | 0.05 |

#### Full Features vs PCA — Macro F1 by Model

| Model | Full | PCA | Change |
|---|---:|---:|---:|
| XGBoost | 0.6817 | 0.3853 | −0.2964 |
| Gaussian Naive Bayes | 0.5460 | 0.2410 | −0.3050 |
| CatBoost | 0.6355 | 0.4248 | −0.2107 |
| LightGBM | 0.6814 | 0.5094 | −0.1720 |
| Decision Tree | 0.6191 | 0.4612 | −0.1579 |
| Logistic Regression | 0.5693 | 0.4000 | −0.1693 |
| Random Forest | 0.6297 | 0.5481 | −0.0816 |
| KNN | 0.6041 | 0.6392 | **+0.0351** |
| **Average** | **0.6209** | **0.4511** | **−0.1698** |

> **Insight:** KNN is the only model that benefits from PCA, which is expected for a distance-based method working in a compact space. Every other model loses 0.08–0.31 Macro F1.

### Step 13 — Champion Evaluation: XGBoost (Full Features)

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| Poor | 0.70 | 0.70 | 0.70 | 7,216 |
| Standard | 0.72 | 0.72 | 0.72 | 12,960 |
| Good | 0.63 | 0.62 | 0.63 | 4,824 |
| **Macro avg** | 0.68 | 0.68 | **0.68** | 25,000 |
| **Accuracy** | | | **0.70** | 25,000 |

#### Confusion Matrix (rows = actual, columns = predicted)

| Actual \ Predicted | Poor | Standard | Good | Recall |
|---|---:|---:|---:|---:|
| **Poor** | **5,050** | 1,937 | 229 | 70.0% |
| **Standard** | 2,074 | **9,331** | 1,555 | 72.0% |
| **Good** | 44 | 1,775 | **3,005** | 62.3% |

**Error profile (derived from the matrix):**

| Error Type | Count | Share of 7,614 Errors |
|---|---:|---:|
| Adjacent tier (Poor↔Standard, Standard↔Good) | 7,341 | 96.4% |
| Two-tier jump (Poor↔Good) | 273 | 3.6% |

Most mistakes are one-tier misses. Severe two-tier errors are rare (1.1% of all validation rows). The weakest point is `Good`: 36.8% of true `Good` customers are predicted `Standard`.

### Step 14 — Model Interpretation

The notebook defines a feature-importance step that selects the best tree model on full features and plots the top 15 drivers. **The cell was not executed and has no output**, so no driver ranking is reported here. Running it is the first item in the [Roadmap](#10-roadmap).

---

## 6. Deployment

| Item | Status |
|---|---|
| Champion model selected | ✅ XGBoost, full features |
| Test (Sep–Dec) predictions generated | ⬜ `X_test_processed` is built but never scored |
| Pipeline and model persisted | ⬜ `joblib` is imported but never used |
| API or batch job | ⬜ |
| Drift and performance monitoring | ⬜ |

The test set has no labels, so validation Macro F1 (≈ 0.68) is the only performance reference once it is scored.

---

## 7. Quality Gates & Governance

| Control | Evidence | Status |
|---|---|:---:|
| Residual missing values | 0 NaN in processed train, valid, test | ✅ |
| Leakage control in transformers | Imputers, winsorizer, scaler, encoder and PCA all fit on train only | ✅ |
| Temporal validity | Train Jan–Jun, valid Jul–Aug, test Sep–Dec | ✅ |
| Reproducibility | `RANDOM_STATE = 42` on all models | ✅ |
| PII handling | `Name`, `SSN`, `ID` dropped in Step 3 | ✅ |
| Customer-level imputation before split | Mode fill in Step 3 uses all months of a customer | 🟡 |
| Lag feature integrity | Needs verification (Finding F2, F3) | 🟡 |
| Generalization evidence | Train scores not reported, so no overfitting check | 🟡 |
| Explainability | Step 14 not executed | ⬜ |
| Model persistence and monitoring | Not present | ⬜ |
| Business acceptance and sign-off | Not present | ⬜ |

✅ pass · 🟡 partial / needs review · ⬜ not done

---

## 8. Notebook Review Findings

| ID | Finding | Why it matters | Suggested Check |
|:---:|---|---|---|
| F1 | PCA keeps only **2 of 49** components at 98% variance. | Strongly suggests a few features dominate variance. One hypothesis: features with near-zero spread (for example `Debt_Change_MoM`) get an IQR of 0, so `RobustScaler` leaves them unscaled. Not confirmed. | Inspect `pca_98.explained_variance_ratio_` and `pca_98.components_` loadings; check `scale_` of the scaler. |
| F2 | The September lag check prints `Prev_Outstanding_Debt == Outstanding_Debt`. | This can be legitimate if the balance is constant per customer, but it cannot distinguish a working Aug→Sep link from a failed one. | Repeat the check on a column that varies by month, such as `Delay_from_due_date`. |
| F3 | `full_df[col].fillna(..., inplace=True)` is a chained inplace call, and warnings are suppressed. | In pandas 3.x (copy-on-write) this likely does **not** update `full_df`. January lag values would then stay `NaN` and be median-imputed later, with no visible error. | Count `Prev_*` NaNs for January before Step 7. Use `full_df[col] = full_df[col].fillna(...)`. |
| F4 | XGBoost (0.6817) and LightGBM (0.6814) differ by 0.0003 Macro F1. | The gap is far below any plausible noise; LightGBM has the higher AUC (0.8414) and trains faster (11.0 s vs 17.1 s). | Compare both with time-aware CV and several seeds before naming a final champion. |
| F5 | Single hold-out split and no hyperparameter search. | Results depend on one two-month window. | `TimeSeriesSplit` or rolling-origin evaluation. |
| F6 | Only validation metrics are reported. | Overfitting cannot be assessed. | Log train metrics next to validation metrics. |
| F7 | `warnings.filterwarnings('ignore')` is set globally. | Hides issues like F3. | Limit suppression to known harmless warnings. |

---

## 9. Risk Register

| ID | Risk | Impact | Likelihood | Mitigation |
|:---:|---|:---:|:---:|---|
| R1 | PCA degrades models (average Macro F1 −0.17) | High | High | Use full features; investigate F1 before reusing PCA |
| R2 | Champion choice not robust (XGBoost ≈ LightGBM) | Medium | High | Time-aware CV, multiple seeds |
| R3 | `Good` class under-detected (recall 62%) | Medium | High | Threshold or class-weight tuning; review cost of Good→Standard errors |
| R4 | Silent lag-feature defects (F2, F3) | Medium | Medium | Add assertions and unit checks on lag construction |
| R5 | Data drift between Aug and Sep–Dec | Medium | Medium | Monthly Macro F1 and PSI monitoring |
| R6 | Dataset is synthetic, so real-world performance is unknown | High | Medium | Re-validate on real portfolio data before any decision use |
| R7 | PII present in raw files | Medium | Low | Restrict access to source CSVs |

---

## 10. Roadmap

| Phase | Action | TDSP Stage | Expected Outcome |
|:---:|---|---|---|
| 1 | Run Step 14 and record the top drivers | Modeling | First Diagnostic evidence |
| 2 | Fix and verify lag features (F2, F3) and diagnose PCA (F1) | Data Understanding | Trustworthy features |
| 3 | Tune XGBoost and LightGBM with `TimeSeriesSplit` | Modeling | Stable champion, smaller error on `Good` |
| 4 | Save preprocessor and model with `joblib`; score Sep–Dec | Deployment | `test_predictions.csv` with `Customer_ID`, `Month`, predicted tier |
| 5 | Add monitoring (Macro F1, PSI, class mix) | Deployment | Drift detection |
| 6 | Stakeholder review and sign-off | Customer Acceptance | Approved use |
| 7 | Add recommendations for improving a customer's tier | Prescriptive | Move from predicting to advising |

---

## 11. Appendix

### A. Feature Inventory (29 model inputs → 49 encoded)

| Group | Count | Features |
|---|:---:|---|
| Raw numeric | 16 | Age · Annual_Income · Monthly_Inhand_Salary · Num_Bank_Accounts · Num_Credit_Card · Interest_Rate · Num_of_Loan · Delay_from_due_date · Num_of_Delayed_Payment · Changed_Credit_Limit · Num_Credit_Inquiries · Outstanding_Debt · Credit_Utilization_Ratio · Total_EMI_per_month · Amount_invested_monthly · Monthly_Balance |
| Engineered | 4 | Credit_History_Months · Num_Loan_Types · Debt_to_Income_Ratio · EMI_to_Salary_Ratio |
| Lag / change | 5 | Prev_Outstanding_Debt · Prev_Delay_from_due_date · Prev_Credit_Utilization_Ratio · Debt_Change_MoM · Delay_Change_MoM |
| Categorical | 4 | Occupation · Credit_Mix · Payment_of_Min_Amount · Payment_Behaviour |

Encoded: 25 numeric + 1 ordinal + 23 one-hot = 49.

### B. Gartner × TDSP × IPO Summary for This Project

| Gartner Stage | TDSP Phase | Input | Processing | Output |
|---|---|---|---|---|
| Descriptive | Data Acquisition & Understanding | Raw train/test CSVs | Audit, placeholder and range cleaning | Clean tables, class distribution |
| Diagnostic | Data Understanding / Modeling | Clean data with engineered features | Ratio and lag features; feature importance (not run) | Candidate drivers |
| Predictive | Modeling | Train/valid features, labels | Preprocessing, PCA, 16 model runs | Champion model, metrics, confusion matrix |
| Prescriptive | Deployment & Acceptance | Scores and business rules | — | Not yet implemented |

### C. Glossary

| Term | Definition |
|---|---|
| Macro F1 | Unweighted mean of per-class F1; suited to imbalanced classes |
| Winsorizing | Capping extreme values at percentile bounds without deleting rows |
| RobustScaler | Scales by median and IQR, so it resists outliers |
| Lag Feature | A customer's value from a previous month |
| PCA | Projection onto uncorrelated components that retain most variance |
| PSI | Population Stability Index, a measure of distribution shift |
| Data Leakage | Using information from outside the training window when fitting, which inflates results |

### D. Sign-off

| Role | Name | Date | Signature |
|---|---|---|---|
| Data Scientist | | | |
| Model Reviewer | | | |
| Business Owner | | | |
