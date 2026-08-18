# Requirements — Customer Churn Prediction & Retention Analytics

## v1 Requirements

### Data Pipeline
- [ ] **DATA-01**: Load Kaggle Bank Customer Churn dataset (Churn_Modelling.csv, ~10K records)
- [ ] **DATA-02**: Handle missing values (impute or drop with documented rationale)
- [ ] **DATA-03**: Encode categorical variables (Geography, Gender) via label/one-hot encoding
- [ ] **DATA-04**: Define target variable: `Exited` (1 = churned, 0 = retained)

### Exploratory Data Analysis
- [ ] **EDA-01**: Overall churn rate visualization (bar chart with percentage annotation)
- [ ] **EDA-02**: Churn vs. tenure distribution (histogram or KDE showing retention decay)
- [ ] **EDA-03**: Churn vs. number of products (bar chart showing multi-product risk)
- [ ] **EDA-04**: Churn vs. activity status (IsActiveMember impact on retention)
- [ ] **EDA-05**: Churn vs. balance/estimated salary (boxplot or distribution comparison)
- [ ] **EDA-06**: Correlation heatmap of numeric features
- [ ] **EDA-07**: Geographic churn distribution (bar chart by country)
- [ ] **EDA-08**: Each plot followed by 1-2 sentence business interpretation in markdown

### Modeling
- [ ] **MOD-01**: Stratified train/test split (80/20) preserving class distribution
- [ ] **MOD-02**: Logistic Regression baseline with `class_weight="balanced"`
- [ ] **MOD-03**: XGBoost classifier with `scale_pos_weight` tuned for class imbalance
- [ ] **MOD-04**: No SMOTE or oversampling — handle imbalance through model parameters only

### Evaluation
- [ ] **EVAL-01**: Report ROC-AUC as primary metric for both models
- [ ] **EVAL-02**: Report Precision, Recall, F1-score for both models
- [ ] **EVAL-03**: Confusion matrix visualization for both models
- [ ] **EVAL-04**: Markdown cell explicitly rejecting accuracy as primary metric with explanation
- [ ] **EVAL-05**: Markdown cell explaining recall-vs-precision business tradeoff for churn

### Explainability
- [ ] **SHAP-01**: SHAP global feature importance summary plot (beeswarm)
- [ ] **SHAP-02**: SHAP force/waterfall plot for 1st high-risk customer with plain-English explanation
- [ ] **SHAP-03**: SHAP force/waterfall plot for 2nd high-risk customer with plain-English explanation

### Risk Tiering & Business Impact
- [ ] **RISK-01**: Assign risk tier to each customer: Low (0-30%), Medium (30-60%), High (60-100%)
- [ ] **RISK-02**: Output sample results table: Customer ID, Churn Probability, Risk Tier, Key Driver
- [ ] **BIZ-01**: Define scenario assumptions as labeled variables (avg customer value, campaign cost, retention rate)
- [ ] **BIZ-02**: Calculate: customers targeted → expected churners → customers saved → campaign cost → net value
- [ ] **BIZ-03**: Frame all outputs as "under these assumptions" — never guaranteed savings

### Deliverables
- [ ] **DEL-01**: Single Jupyter notebook (customer_churn_analysis.ipynb) with full analysis
- [ ] **DEL-02**: README.md covering problem, approach, key findings, business impact, how-to-run
- [ ] **DEL-03**: requirements.txt with all Python dependencies
- [ ] **DEL-04**: Save key visualizations to visuals/ as PNG files
- [ ] **DEL-05**: Minimal repo structure: data/, notebooks/, visuals/, README.md, requirements.txt

## v2 Requirements (Deferred)

- LightGBM as alternative gradient boosting model
- Feature engineering (interaction terms, binning)
- Hyperparameter tuning with Optuna/GridSearch
- Interactive Streamlit dashboard
- Automated model retraining pipeline

## Out of Scope

- SMOTE/oversampling — class_weight handles imbalance sufficiently
- Complex cross-validation — single split is adequate for portfolio project
- Interactive dashboards — static notebook is the deliverable
- Elaborate repo architecture (src/, tests/, CI/CD) — minimal structure only
- Production deployment — this is an analytical notebook, not a service
- Real-time prediction API — portfolio demonstration scope only

## Traceability

| Requirement | Phase | Status |
|------------|-------|--------|
| DATA-01..04 | Phase 1 | Pending |
| EDA-01..08 | Phase 2 | Pending |
| MOD-01..04 | Phase 3 | Pending |
| EVAL-01..05 | Phase 3 | Pending |
| SHAP-01..03 | Phase 4 | Pending |
| RISK-01..02 | Phase 4 | Pending |
| BIZ-01..03 | Phase 4 | Pending |
| DEL-01..05 | Phase 5 | Pending |

---
*Last updated: 2026-08-19 after initialization*
