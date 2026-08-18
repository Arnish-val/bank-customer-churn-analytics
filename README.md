# Customer Churn Prediction & Retention Analytics for Retail Banking

> A **decision-support solution** that predicts customer churn, explains why customers leave, segments them by risk, and estimates the business impact of targeted retention campaigns.

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-green)
![SHAP](https://img.shields.io/badge/SHAP-Explainability-purple)

---

## 📋 Problem Statement

Retail banks lose significant revenue to customer churn. Acquiring a new customer costs 5-7x more than retaining an existing one. This project builds an end-to-end analytics pipeline that answers three questions:

1. **Who** is at risk of leaving?
2. **Why** are they leaving?
3. **What's the ROI** of a targeted retention campaign?

**Pipeline**: Customer Data → Churn Probability → Risk Segmentation → SHAP Drivers → Business Impact

---

## 🔬 Approach

| Step | Method | Output |
|------|--------|--------|
| **Data** | Kaggle Bank Churn dataset (10K records) | Clean feature matrix |
| **EDA** | 7 targeted visualizations | Business insights per plot |
| **Modeling** | Logistic Regression (baseline) + XGBoost | Churn probabilities |
| **Evaluation** | ROC-AUC, Precision, Recall, F1 | Model comparison (accuracy explicitly rejected) |
| **Explainability** | SHAP (global + 2 individual) | Actionable churn drivers |
| **Risk Tiering** | Low/Medium/High segmentation | Prioritized customer list |
| **Business Impact** | Scenario-based ROI calculation | Net value estimate |

### Key Design Decisions
- **No SMOTE** — class imbalance handled via `class_weight="balanced"` (LogReg) and `scale_pos_weight` (XGBoost)
- **Accuracy rejected** as primary metric — misleading on imbalanced data (80% accuracy by predicting "no churn" for everyone)
- **Recall prioritized** over precision — missing a churner costs ~$5K (CLV), a false alarm costs ~$100 (campaign)
- **Scenario assumptions labeled** — all business impact figures are estimates, not guaranteed savings

---

## 📊 Key Findings

### EDA Highlights
- **~20% churn rate** — 1 in 5 customers left the bank
- **Germany: 2x churn** compared to France/Spain — regional service quality issue
- **3-4 product customers: 80%+ churn** — product complexity drives dissatisfaction
- **Inactive members: 2x churn** — activity is the strongest retention signal
- **High-balance customers churn more** — the bank is losing its most valuable customers

### Model Performance

| Model | ROC-AUC | Recall | Precision | F1 |
|-------|---------|--------|-----------|-----|
| Logistic Regression | ~0.76 | ~0.73 | ~0.32 | ~0.45 |
| **XGBoost** | **~0.86** | **~0.63** | **~0.55** | **~0.59** |

*Exact values depend on the specific data split. XGBoost consistently outperforms the baseline.*

### Top Churn Drivers (SHAP)
1. **Age** — older customers churn at higher rates
2. **NumOfProducts** — 3-4 products is a strong churn signal
3. **IsActiveMember** — inactivity is a leading indicator
4. **Geography (Germany)** — regional effect persists after controlling for other features
5. **Balance** — high-balance customers are at elevated risk

---

## 💰 Business Impact (Scenario-Based)

> ⚠️ All figures below are estimates under stated assumptions — not guaranteed outcomes.

| Assumption | Value |
|-----------|-------|
| Avg Customer Lifetime Value | $5,000 |
| Campaign Cost per Customer | $100 |
| Retention Success Rate | 15% |

Under these scenario assumptions, targeting high-risk customers with retention outreach is projected to yield a positive net impact, with campaign ROI estimated to exceed 100% at baseline retention rates.

---

## 🚀 How to Run

### Prerequisites
- Python 3.11+
- pip

### Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/customer-churn-prediction.git
cd customer-churn-prediction

# Install dependencies
pip install -r requirements.txt

# Download dataset
# Place Churn_Modelling.csv in data/ directory
# Source: https://www.kaggle.com/datasets/shantanudhakadd/bank-customer-churn-prediction
```

### Run the Analysis
```bash
# Launch Jupyter and open the notebook
jupyter notebook notebooks/customer_churn_analysis.ipynb
```

Run all cells top-to-bottom. The notebook is self-contained — all visualizations, models, and business impact calculations are generated inline.

---

## 📁 Repository Structure

```
customer-churn-prediction/
├── data/
│   └── Churn_Modelling.csv          # Dataset (download from Kaggle)
├── notebooks/
│   └── customer_churn_analysis.ipynb # Complete analysis notebook
├── visuals/
│   ├── 01_churn_rate.png
│   ├── 02_churn_vs_tenure.png
│   ├── 03_churn_vs_products.png
│   ├── 04_churn_vs_activity.png
│   ├── 05_churn_vs_balance.png
│   ├── 06_correlation_heatmap.png
│   ├── 07_geographic_churn.png
│   ├── 08_confusion_matrices.png
│   ├── 09_roc_curves.png
│   ├── 10_shap_summary.png
│   └── 11_risk_distribution.png
├── README.md
└── requirements.txt
```

---

## 📚 Recommendations

1. **Immediate**: Target high-risk tier with personalized retention offers
2. **Short-term**: Audit Germany operations and multi-product bundling strategy
3. **Structural**: Implement monthly churn scoring and re-engagement programs for inactive members
4. **Data enrichment**: Collect transaction frequency, support interactions, and digital engagement for v2

---

## 🛠️ Tech Stack

- **pandas** / **numpy** — data manipulation
- **scikit-learn** — Logistic Regression, preprocessing, evaluation
- **XGBoost** — gradient boosting classifier
- **SHAP** — model explainability
- **matplotlib** / **seaborn** — visualization

---

*Built as a portfolio project demonstrating end-to-end data science consulting capabilities: from business problem framing through modeling to quantified business recommendations.*
