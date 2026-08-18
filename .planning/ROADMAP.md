# Roadmap — Customer Churn Prediction & Retention Analytics

## Milestone 1: Complete Portfolio Project (v1.0)

### Phase 1: Project Setup & Data Pipeline
**Goal:** Repository structure, dataset acquisition, data cleaning, and feature preparation
**Mode:** mvp
**Success Criteria**:
1. Repo has data/, notebooks/, visuals/ directories with .gitkeep files
2. Dataset loaded and cleaned with documented missing value handling
3. Categoricals encoded, features ready for modeling
4. requirements.txt contains all needed packages

**Requirements:** DATA-01, DATA-02, DATA-03, DATA-04, DEL-03, DEL-05

---

### Phase 2: Exploratory Data Analysis
**Goal:** Produce 5-7 publication-quality visualizations with business interpretations
**Mode:** mvp
**Success Criteria**:
1. 5-7 EDA plots generated with seaborn/matplotlib
2. Each plot has a markdown cell with 1-2 sentence business interpretation
3. Key plots saved to visuals/ as PNGs
4. Churn rate, tenure, products, activity, balance, correlation, and geography covered

**Requirements:** EDA-01, EDA-02, EDA-03, EDA-04, EDA-05, EDA-06, EDA-07, EDA-08, DEL-04

---

### Phase 3: Modeling & Evaluation
**Goal:** Train baseline and advanced models, evaluate with business-appropriate metrics
**Mode:** mvp
**Success Criteria**:
1. Logistic Regression trained with class_weight="balanced"
2. XGBoost trained with scale_pos_weight for imbalance
3. Both models evaluated on ROC-AUC, Precision, Recall, F1, Confusion Matrix
4. Markdown explains why accuracy is rejected and the recall-vs-precision tradeoff

**Requirements:** MOD-01, MOD-02, MOD-03, MOD-04, EVAL-01, EVAL-02, EVAL-03, EVAL-04, EVAL-05

---

### Phase 4: SHAP Explainability, Risk Tiering & Business Impact
**Goal:** Explain model decisions, segment customers by risk, and quantify retention campaign value
**Mode:** mvp
**Success Criteria**:
1. SHAP global importance plot shows top churn drivers
2. 2 individual high-risk customers explained in plain English
3. Risk tiers assigned (Low/Medium/High) with sample output table
4. Business impact calculated with labeled scenario assumptions
5. All financial outputs framed as "under these assumptions"

**Requirements:** SHAP-01, SHAP-02, SHAP-03, RISK-01, RISK-02, BIZ-01, BIZ-02, BIZ-03

---

### Phase 5: GitHub Polish & README
**Goal:** Professional README, final notebook cleanup, publication-ready repository
**Mode:** mvp
**Success Criteria**:
1. README.md covers problem, approach, key findings, business impact, how-to-run
2. Notebook has clean markdown narrative flow top-to-bottom
3. All visuals saved to visuals/ directory
4. Repository is clone-and-run ready

**Requirements:** DEL-01, DEL-02, DEL-04, DEL-05

---

## Execution Timeline

| Phase | Estimated Time | Cumulative |
|-------|---------------|------------|
| Phase 1: Setup & Data | 1 hour | 1 hour |
| Phase 2: EDA | 2 hours | 3 hours |
| Phase 3: Modeling | 2 hours | 5 hours |
| Phase 4: SHAP + Business | 2 hours | 7 hours |
| Phase 5: Polish | 1 hour | 8 hours |

---
*Last updated: 2026-08-19 after initialization*
