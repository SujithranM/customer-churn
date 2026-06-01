# 📉 Telecom Customer Churn Analysis

An end-to-end data science project that predicts which telecom customers are likely to churn using machine learning, with an interactive Power BI dashboard for business stakeholders.

**Model AUC Score: 0.8436**

---

## 🚀 Project Overview

Customer churn is one of the biggest challenges in the telecom industry. This project analyzes 7,043 customer records to identify churn patterns, builds a machine learning model to predict churn probability, and presents findings through an interactive Power BI dashboard.

---

## 📁 Project Structure

```
customer_churn/
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv    # Raw dataset
│   ├── telco_filled.csv                         # Cleaned data
│   └── telco_with_predictions.csv               # Data with ML predictions
	
├── notebooks/
│   ├── 01_load_and_inspect.ipynb                # Day 1 - Data loading
│   ├── 02_eda.ipynb                             # Day 2 - Exploratory analysis
│   └── 03_model.ipynb                           # Day 3 - ML model
├── DashBoard_Churn/
│   └── Churn_Of_Telco_Dashboard.pbix            # Power BI dashboard file
├── requirements.txt
└── README.md
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualisation |
| Scikit-learn | ML models & evaluation |
| XGBoost | Best performing model |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Development environment |

---

## 📊 Key Findings

| Insight | Detail |
|---|---|
| Overall churn rate | 26.5% of customers churned |
| Highest risk group | Month-to-month contract customers |
| Most loyal customers | Tenure 48+ months |
| Highest churn by payment | Electronic check users |
| Revenue at risk | Customers with high monthly charges |

---

## 🤖 Model Results

| Model | AUC Score |
|---|---|
| Logistic Regression | 0.8408 |
| Random Forest | 0.8227 |
| **XGBoost** | **0.8436** |

XGBoost was selected as the final model. Each customer received a churn probability score and was segmented into Low, Medium, or High risk categories.

---

## 📈 Power BI Dashboard

The dashboard includes:
- Overall churn rate KPI card
- Monthly revenue at risk KPI card
- Churn distribution donut chart
- Churn by contract type bar chart
- Churn by tenure group bar chart
- Churn by payment method bar chart
- High risk customers table with churn probability scores
- Risk segment slicer for interactive filtering

---

## ⚙️ How to Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/SujithranM/customer-churn.git
cd customer-churn
```

**2. Create and activate virtual environment**
```bash
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Download the dataset**
```bash
kaggle datasets download -d blastchar/telco-customer-churn
tar -xf telco-customer-churn.zip -C data\
```

**5. Run notebooks in order**
- `01_load_and_inspect.ipynb`
- `02_eda.ipynb`
- `03_model.ipynb`

**6. Open dashboard**
- Open `dashboard/Churn_Of_Telco_Dashboard.pbix` in Power BI Desktop

---

## 🔍 Key Learnings

- **Contract type is the strongest churn predictor** — month-to-month customers churn at 3x the rate of two-year contract customers
- **Early churn is the biggest problem** — customers in their first 12 months are most at risk
- **Class imbalance handling is critical** — using `scale_pos_weight` in XGBoost improved detection of churners significantly
- **Churn probability scores are more useful than binary predictions** — they allow businesses to prioritise retention efforts

---

## 👤 Author

**Sujithran Madhiwanan**
- GitHub: [@SujithranM](https://github.com/SujithranM)
- LinkedIn: [Sujithran Madhiwanan](https://linkedin.com/in/sujithran-madhiwanan)