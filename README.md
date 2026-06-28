# 📦 Demand Forecasting for Supermarket–SKU Combinations
 
![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/Model-XGBoost-orange?logo=xgboost)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)
 
> Forecasting daily product demand for each supermarket–SKU combination using historical demand patterns, seasonality signals, and promotional data.
 
---
 
## 📌 Table of Contents
 
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Feature Engineering](#-feature-engineering)
- [Model](#-model)
- [Evaluation](#-evaluation)
- [Key Findings](#-key-findings)
- [Limitations](#-limitations)
- [Future Work](#-future-work)
- [Repository Structure](#-repository-structure)
---
 
## 🎯 Problem Statement
 
Retail inventory management depends on accurate demand forecasting. Poor forecasts lead to:
 
- **Stock-outs** → lost sales
- **Over-production** → unnecessary inventory write-offs
The goal is to forecast daily demand for each **supermarket–SKU combination**, accounting for historical demand patterns, seasonality, and promotional activity.
 
---
 
## 📂 Dataset
 
Two datasets are used in this project:
 
### `demand.csv`
Historical daily demand records.
 
| Column | Description |
|---|---|
| `Date` | Date of the record |
| `Supermarket` | Supermarket identifier |
| `SKU` | Product identifier |
| `Demand` | Units demanded |
 
### `promotions.csv`
Promotional campaign start dates.
> Each promotion remains **active for 7 consecutive days** from its start date.
 
---
 
## 🔄 Project Workflow
 
```
Data Understanding → EDA → Feature Engineering → Model Training → Evaluation
```
 
### 1. 🔍 Data Understanding
- Dataset inspection
- Duplicate detection
- Missing value analysis
- Data quality assessment
### 2. 📊 Exploratory Data Analysis
- Overall demand trend
- Demand distribution
- Weekly & monthly seasonality
- Promotion impact (overall, by SKU, by supermarket)
- Supermarket–SKU demand heatmap
- Outlier analysis
---
 
## ⚙️ Feature Engineering
 
<details>
<summary><strong>Calendar Features</strong></summary>
- Day of week, Day of month, Month, Quarter
- Week of year
- Weekend indicator
- Year
</details>
<details>
<summary><strong>Trend Feature</strong></summary>
- Days since start
</details>
<details>
<summary><strong>Lag Features</strong></summary>
| Feature | Description |
|---|---|
| `lag_1` | Demand 1 day ago |
| `lag_7` | Demand 7 days ago |
| `lag_14` | Demand 14 days ago |
| `lag_28` | Demand 28 days ago |
 
</details>
<details>
<summary><strong>Rolling Statistics</strong></summary>
| Feature | Window |
|---|---|
| Rolling Mean | 7, 14, 28 days |
| Rolling Std Dev | 7, 14 days |
 
</details>
<details>
<summary><strong>Promotion Features</strong></summary>
- Promotion active indicator
- Promotion lag
- Promotion activity in the previous 7 days
</details>
---
 
## 🤖 Model
 
**XGBoost Regressor**
 
A **time-based validation strategy** was used — the final **8 weeks** of historical data were held out as the validation set, ensuring no future data leakage during training.

**Why XGBoost?**
XGBoost was chosen because it effectively models complex, non-linear relationships between historical demand, promotions, and calendar features. It also performs well on structured tabular data while handling feature interactions with minimal preprocessing.
 
---
 
## 📈 Evaluation
 
| Metric | Description |
|---|---|
| **MAE** ⭐ | Primary metric — average forecasting error in units (interpretable for inventory planning) |
| **RMSE** | Penalizes larger errors more heavily |
| **R² Score** | Overall variance explained by the model |
 
> MAE was selected as the primary business metric for its direct interpretability in inventory planning contexts.
 
---
 
## 💡 Key Findings
 
- 📈 Promotions **generally increase demand**, though impact varies by store and product
- 🥛 **Organic Milk** shows the strongest promotional response
- 🏪 **DailyNeeds** supermarket benefits most from promotional campaigns
- 📅 **Monthly seasonality** is moderate; weekly seasonality is relatively weak
- 🗺️ Demand differs significantly across supermarket–SKU combinations — store and product context both matter
- ⚡ Rare demand spikes remain unexplained, likely driven by holidays or local events
---
 
## ⚠️ Limitations
 
The dataset lacks external context such as:
- 📅 Holidays and festivals
- 🌦️ Weather conditions
- 🎉 Local events
As a result, the model cannot reliably predict **rare extreme demand spikes** not linked to promotions or historical patterns.
 
---
 
## 🚀 Future Work
 
- [ ] Recursive multi-step forecasting for true 8-week prediction
- [ ] Incorporate holiday and festival calendars
- [ ] Weather-based demand features
- [ ] Hyperparameter optimization (Optuna / GridSearch)
- [ ] Compare with LightGBM, CatBoost, Prophet, or Temporal Fusion Transformers
---
 
## 🗂️ Repository Structure
 
```
📁 demand-forecasting/
│
├── 📁 notebooks/
│   ├── 01_Data_Understanding_and_EDA.ipynb
│   ├── 02_Feature_Engineering.ipynb
│   └── 03_Model_Training_and_Evaluation.ipynb
│   
├── 📁 images/
│   ├── demand_distribution.png
│   ├── feature_importance.png
│   ├── promotion_effect.png
│   └── actual_vs_predicted.png
│
├── 📁 data/
│   ├── demand.csv
│   └── promotions.csv
│
└── README.md
```
---
 
<p align="center">Made as part of the <strong>Transvolt Demand Forecasting Case Study</strong></p>
