# 🏥 Healthcare Utilization Analytics

> End-to-end exploratory data analysis of 55,500 hospital patient records (2019–2024) to uncover actionable insights for hospital operations, patient care, and cost management.

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.3.3-green?style=flat&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13.2-orange?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.10.9-red?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

---

## 📌 Project Overview

This project performs a structured analysis of hospital data to answer key business questions around patient demographics, treatment costs, admission patterns, and insurance distribution. The goal is to support data-driven decision-making in hospital management.

---

## 🎯 Key Questions Answered

| # | Question |
|---|----------|
| Q1 | What is the distribution of patient ages? |
| Q2 | What is the frequency of medical conditions by age group? |
| Q3 | What is the average billing amount per medical condition? |
| Q4 | How long is the average hospital stay by admission type? |
| Q5 | What is the insurance provider distribution by condition? |
| Q6 | What are the admission trends over time (2019–2024)? |
| Q7 | What is the test result distribution across conditions? |
| Q8 | Distribution of categorical features (Pie Charts) |
| Q9 | Univariate Analysis — Numerical Features |
| Q10 | Univariate Analysis — Categorical Features |
| Q11 | Bivariate Analysis — Billing vs Length of Stay |
| Q12 | Correlation Heatmap — Numerical Features |

---

## 🔍 Key Findings

- 📊 **Age 51–60** has the highest patient count (6,710) — middle-aged adults dominate
- 💰 **Obesity** is the most expensive condition to treat (₹25,805 avg billing)
- 🏥 All admission types have nearly **identical stay duration (~15.5 days)**
- 🏦 **Cigna** dominates Asthma (1,907) and Arthritis; **Medicare** leads Diabetes
- 📅 **Summer months (Jun–Aug)** show consistent peak admissions every year
- 📉 **Zero correlation** between billing amount and length of stay (r = -0.01)
- ⚖️ **Gender is perfectly balanced** — 50% Male, 50% Female
- 🧪 **Arthritis** has the highest abnormal test results (3,188)

---

## 🗂️ Project Structure

```
HealthcareAnalysis/
│
├── data/
│   └── healthcare_dataset.csv        # Source dataset (Kaggle)
│
├── notebooks/
│   └── main.ipynb                    # Main analysis notebook (56 cells)
│
├── reports/
│   ├── chart1_age_distribution.png
│   ├── chart2_medical_condition.png
│   ├── chart3_avg_billing.png
│   ├── chart4_length_of_stay.png
│   ├── chart5a_insurance_heatmap.png
│   ├── chart5b_insurance_bar.png
│   ├── chart6_admission_trends.png
│   ├── chart7_test_results.png
│   ├── pie_charts.png
│   ├── correlation_heatmap.png
│   └── bivariate_billing_stay.png
│
├── requirements.txt                  # Python dependencies
└── README.md                         # Project documentation
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.10 | Core language |
| Pandas | 2.3.3 | Data manipulation |
| NumPy | 2.2.6 | Numerical computing |
| Matplotlib | 3.10.9 | Base visualizations |
| Seaborn | 0.13.2 | Statistical charts |
| Scikit-learn | 1.7.2 | Future ML modeling |

---

## ⚙️ Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/nikhileshh02/healthcare-utilization-analytics.git
cd healthcare-utilization-analytics

# 2. Create conda environment
conda create --prefix healthcareVenv python=3.10
conda activate healthcareVenv

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch notebook
jupyter notebook notebooks/main.ipynb
```

---

## 📊 Sample Visualizations

### Age Distribution
![Age Distribution](reports/chart1_age_distribution.png)

### Average Billing by Condition
![Billing](reports/chart3_avg_billing.png)

### Admission Trends Over Time
![Trends](reports/chart6_admission_trends.png)

---

## 📁 Dataset

- **Source:** [Kaggle — Healthcare Dataset by Prasad](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)
- **Records:** 55,500 patients
- **Features:** 15 columns
- **Period:** 2019–2024

---

## 👤 Author

**Nikhilesh Chouhan**
- GitHub: [@nikhileshh02](https://github.com/nikhileshh02)

---

## 📄 License

This project is licensed under the MIT License.
