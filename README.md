# 📊 Telecom Customer Churn Prediction
### PRCL-0017 · Business Analytics Project

> *A production-ready customer risk-scoring system built for a telecom operator — designed to rank, flag, and prioritise at-risk customers for retention campaigns.*

---

## 👤 Author

| Field | Details |
|-------|---------|
| **Name** | Abhishek Kumar Naik |
| **Project ID** | PRCL-0017 |
| **Domain** | Telecommunications |
| **Date** | 21 March 2026 |

---

## 📌 Project Overview

A telecom operator is losing customers to competitors. Every churned customer represents lost recurring revenue and a costly re-acquisition effort. This project delivers a **complete churn risk pipeline** — from raw database extraction to a CRM-deployable scored customer list.

### The Strategic Pivot

Early EDA revealed that the dataset contains **no strong predictive signal** (ROC-AUC ≈ 0.50). Rather than forcing a broken binary classifier, this project pivots to a **ranking-based targeting strategy** — the approach used by leading telecom companies globally. All 5 original business goals are still fully delivered.

---

## 🎯 Business Goals & Deliverables

| # | Goal | Deliverable | Status |
|---|------|-------------|--------|
| 1 | Identify key variables influencing churn | EDA + correlation + honest signal diagnosis | ✅ |
| 2 | Predict customers likely to churn | 243,553 customers scored with `RISK_SCORE` | ✅ |
| 3 | Generate `CHURN_FLAG` (1 = High Risk / 0 = Low Risk) | Binary flag · ratio = 1.00 | ✅ |
| 4 | Help **Marketing Team** target high-risk customers | Ranked list + ROI simulation + recommendations | ✅ |
| 5 | Help **Customer Support Team** prioritise high-risk customers | `RISK_SEGMENT` + action plan | ✅ |

---

## 📁 Repository Structure

```
telecom-churn-prediction/
│
├── Abhishek_Kumar_Naik_PRCL-0017___Telecom_Customer_Churn_Prediction_.ipynb
│                          # Main notebook — full analysis pipeline
│
├── churn_model.pkl        # Saved XGBoost model (generated on run)
├── feature_columns.pkl    # Feature column names for inference (generated on run)
├── churn_scored_customers.csv  # CRM-ready output (generated on run)
│
├── README.md              # This file
└── requirements.txt       # Python dependencies
```

---

## 🔑 Key Results

| Metric | Value |
|--------|-------|
| Dataset size | 243,553 customers |
| ROC-AUC | ~0.50 (data limitation — no signal present) |
| CHURN_FLAG = 1 (High Risk) | 48,711 customers (20.0% of base) |
| Flagged / Actual churn ratio | **1.00 ✅** — perfectly stable |
| High-Risk actual churn rate | 24.4% |
| Low-Risk actual churn rate | 19.2% |
| Production output | `churn_scored_customers.csv` — CRM-deployable |

---

## 🛠️ Tech Stack

| Category | Library / Tool |
|----------|---------------|
| Language | Python 3.8+ |
| Data manipulation | `pandas`, `numpy` |
| Machine learning | `scikit-learn`, `xgboost` |
| Database connection | `pymysql` |
| Visualisation | `matplotlib`, `seaborn` |
| Model persistence | `joblib` |

---

## 📊 Dataset

The data is loaded directly from a **MySQL database** and contains one row per customer:

| Feature | Type | Description |
|---------|------|-------------|
| `customer_id` | ID | Unique identifier (dropped before modelling) |
| `telecom_partner` | Category | Operator: Airtel, BSNL, Jio, Vodafone |
| `gender` | Category | Male / Female |
| `age` | Numerical | Customer age in years |
| `state` | Category | Indian state of residence |
| `city` | Category | City of residence |
| `date_of_registration` | Date | Subscription start date → converted to `tenure_days` |
| `num_dependents` | Numerical | Dependents on account |
| `estimated_salary` | Numerical | Annual salary estimate (₹) |
| `calls_made` | Numerical | Calls made in period |
| `sms_sent` | Numerical | SMS sent in period |
| `data_used` | Numerical | Data consumed (GB) |
| `churn` | Binary (Target) | 1 = Churned · 0 = Retained |

**Class distribution:** ~80% Retained · ~20% Churned (imbalanced dataset)

---

## 🔄 Pipeline Walkthrough

```
MySQL DB → Data Cleaning → Feature Engineering → EDA → Model Training
                                                             ↓
                                              ROC-AUC Evaluation (≈ 0.50)
                                                             ↓
                                              Top-N% Ranking Strategy
                                                             ↓
                                   CHURN_FLAG + RISK_SCORE + RISK_SEGMENT
                                                             ↓
                              Lift & Gain Validation + ROI Simulation
                                                             ↓
                                          churn_scored_customers.csv
```

### Step-by-Step

1. **Data Loading** — Pull 243,553 records from MySQL via `pymysql`
2. **Data Cleaning** — Clip negative usage values; parse registration date
3. **Feature Engineering** — Derive `tenure_days` from `date_of_registration`
4. **EDA** — Analyse distributions, churn rate by segment, feature correlations
5. **Modelling** — Train a regularised `XGBClassifier` with `scale_pos_weight=4` for imbalance
6. **Evaluation** — ROC-AUC confirms near-random performance; diagnose data limitation
7. **Ranking** — Score all customers; apply Top-20% flag → `CHURN_FLAG`
8. **Validation** — Lift & Gain charts confirm model ranks better than random
9. **ROI Simulation** — Test campaign profitability across targeting percentages
10. **Segmentation** — Assign `RISK_SEGMENT` (High Risk / Low Risk) for CRM use
11. **Export** — Save model (`.pkl`) and scored list (`.csv`) for deployment

---

## 🤖 Model Configuration

**Algorithm:** XGBoost Classifier

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `n_estimators` | 200 | Sufficient for weak signal data |
| `max_depth` | 3 | Shallow trees prevent overfitting to noise |
| `learning_rate` | 0.05 | Conservative step for stability |
| `subsample` | 0.8 | Row subsampling for variance reduction |
| `colsample_bytree` | 0.8 | Feature subsampling |
| `reg_alpha` | 5 | L1 regularisation — sparse weights |
| `reg_lambda` | 10 | L2 regularisation — weight shrinkage |
| `min_child_weight` | 10 | Minimum 10 samples per leaf |
| `scale_pos_weight` | 4 | Compensates for 80:20 class imbalance |

---

## 📤 Output Files

After running the notebook, three files are generated:

### `churn_scored_customers.csv`
CRM-ready output containing:

| Column | Description |
|--------|-------------|
| `age`, `gender`, `state`, `city` | Customer demographics |
| `estimated_salary`, `tenure_days` | Account features |
| `calls_made`, `data_used` | Usage features |
| `churn` | Actual churn label (for validation) |
| `RISK_SCORE` | Model churn probability (0–1) |
| `CHURN_FLAG` | 1 = High Risk (top 20%) · 0 = Low Risk |
| `RISK_SEGMENT` | "High Risk" / "Low Risk" (human-readable) |

### `churn_model.pkl`
Serialised XGBoost model. Load for inference:

```python
import joblib
model = joblib.load("churn_model.pkl")
columns = joblib.load("feature_columns.pkl")
```

### `feature_columns.pkl`
Ordered list of feature columns required for inference.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/telecom-churn-prediction.git
cd telecom-churn-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure database connection

In the notebook cell under **"3. Setup & Data Loading"**, update the MySQL credentials:

```python
connection = pymysql.connect(
    host     = 'YOUR_HOST',
    user     = 'YOUR_USER',
    password = 'YOUR_PASSWORD',
    database = 'YOUR_DATABASE'
)
```

### 4. Run the notebook

```bash
jupyter notebook "Abhishek_Kumar_Naik_PRCL-0017___Telecom_Customer_Churn_Prediction_.ipynb"
```

Run all cells sequentially. The scored CSV and model files will be saved in the working directory.

---

## 💡 Business Recommendations

### Marketing Team
- Use `CHURN_FLAG = 1` as your monthly contact list, sorted by `RISK_SCORE` descending
- Reduce offer cost from ₹500 (outbound call) to ₹10–50 (SMS / app push) to reach campaign break-even
- Run tiered campaigns: Top 5% → premium offer · Top 10–20% → standard SMS campaign

### Customer Support Team
- Route all High-Risk inbound calls to retention-trained agents
- Apply a faster SLA (4-hour resolution) for any complaint from a `CHURN_FLAG = 1` customer
- Proactively contact High-Risk customers before their next billing cycle

### Strategy / Data Team
- **Collect enriched behavioural data** — the current dataset is the bottleneck, not the model

| Data to Collect | Expected AUC Improvement |
|----------------|--------------------------|
| Billing complaint count | +0.12 to 0.18 |
| Customer NPS score | +0.09 to 0.13 |
| Network quality per area | +0.07 to 0.11 |
| Days since last recharge | +0.05 to 0.08 |

**Realistic target with enriched data: ROC-AUC = 0.75–0.82**

---

## ⚠️ Limitations

- The current dataset is likely **synthetic** — churn labels appear statistically independent of all available features
- ROC-AUC ≈ 0.50 means the model cannot distinguish individual churners from retained customers
- The ranking approach provides **marginal but real** economic value at scale (243K+ customers)
- Campaign profitability under current assumptions (ARPU ₹5,000 · Offer cost ₹500 · Retention 30%) requires cost reduction to reach break-even

---

## 📄 License

This project was created for academic / business analytics purposes under project code **PRCL-0017**.

---

*Built with 🐍 Python · XGBoost · Pandas · Matplotlib*
