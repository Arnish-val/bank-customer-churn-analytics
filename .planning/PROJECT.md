# Customer Churn Prediction & Retention Analytics for Retail Banking

## What This Is

A decision-support solution for retail banking that predicts customer churn probability, segments customers by risk tier, identifies key churn drivers via SHAP explainability, and estimates the business impact of targeted retention campaigns. Positioned as an end-to-end analytics pipeline — not a standalone ML model — designed as an overnight portfolio project demonstrating senior data science consulting capabilities.

## Core Value

Translate churn predictions into actionable retention strategy with quantified business impact — the pipeline from raw data to "here's who to call, why they're leaving, and what saving them is worth."

## Business Context

- **Customer**: Hiring managers and technical interviewers evaluating data science portfolio quality
- **Revenue model**: Portfolio project — demonstrates consulting-grade analytical thinking
- **Success metric**: A reviewer can follow the entire narrative from business problem → data → model → SHAP → business impact in under 10 minutes
- **Strategy notes**: Frame as decision-support, not prediction accuracy — business framing over Kaggle-style leaderboard thinking

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Load and clean public retail-banking churn dataset with appropriate feature columns
- [ ] Produce 5-7 EDA visualizations with 1-2 sentence business interpretations each
- [ ] Train Logistic Regression baseline (class_weight="balanced") and XGBoost (scale_pos_weight)
- [ ] Evaluate on ROC-AUC, Precision, Recall, F1, Confusion Matrix — explicitly reject accuracy as primary metric
- [ ] SHAP explainability: global summary plot + 2 individual high-risk customer explanations
- [ ] Risk tiering: Low (0-30%), Medium (30-60%), High (60-100%) with sample results table
- [ ] Business impact calculation with clearly labeled scenario assumptions
- [ ] Professional README.md with problem, approach, key findings, business impact, how-to-run
- [ ] requirements.txt with all dependencies
- [ ] Save key plots to visuals/ as PNGs

### Out of Scope

- SMOTE or other oversampling techniques — class_weight/scale_pos_weight handles imbalance sufficiently for portfolio scope
- Complex cross-validation (k-fold, stratified k-fold tuning) — single train/test split is sufficient
- Interactive dashboards (Streamlit, Plotly Dash) — static notebook is the deliverable
- Elaborate repo architecture (src/, tests/, CI/CD) — minimal structure: data/, notebooks/, visuals/
- Hyperparameter tuning beyond scale_pos_weight — diminishing returns for one-night project
- Feature engineering beyond encoding — keep it clean and interpretable

## Context

- **Dataset**: Kaggle "Bank Customer Churn Prediction" dataset (Churn_Modelling.csv) — ~10K records, columns include CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary, target: Exited
- **Pipeline flow**: Customer data → Churn probability → Risk segmentation → Key churn drivers → Retention strategy → Estimated business impact
- **Timeline**: 8-hour overnight execution (1hr setup, 2hrs EDA, 2hrs modeling, 1hr SHAP, 1hr business impact, 1hr GitHub polish)
- **Tech stack**: Python, pandas, scikit-learn, XGBoost, SHAP, matplotlib, seaborn
- **Deliverable format**: Single Jupyter notebook + supporting files, no separate Python modules

## Constraints

- **Timeline**: 8 hours total — one overnight session
- **Complexity ceiling**: No feature beyond what a single notebook can cleanly contain
- **Imbalance handling**: class_weight and scale_pos_weight only — no synthetic sampling
- **Evaluation**: ROC-AUC primary metric — accuracy explicitly rejected with explanation
- **Business impact**: All numbers labeled as scenario assumptions, never presented as guaranteed savings

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Single notebook over modular src/ | Portfolio reviewers want to read top-to-bottom, not navigate a repo | — Pending |
| XGBoost over LightGBM | More widely recognized in interviews; both valid | — Pending |
| SHAP over LIME | Better global + local explanation story; industry standard | — Pending |
| Reject accuracy as metric | Imbalanced dataset makes accuracy misleading; ROC-AUC tells the real story | — Pending |
| No SMOTE | class_weight handles imbalance cleanly without adding pipeline complexity | — Pending |
| Scenario-based impact framing | Avoids overpromising; shows business maturity | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-08-19 after initialization*
