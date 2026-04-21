# 🧠 Mental Health Risk Prediction

## 📌 Project Overview
This project implements a **Multiclass Classification** pipeline to predict mental health risk levels. Using a dataset of 25,000 individuals, the model categorizes risk into three levels:
* **0**: Low Risk
* **1**: Moderate Risk
* **2**: High Risk

The core focus is on identifying **High-Risk** cases with maximum recall to ensure clinical safety and early intervention.

---

## 📊 Dataset Insights
**Source:** [Kaggle - Mental Health Disorder Dataset](https://www.kaggle.com/datasets/guriya79/mental-health-disorder/data)

The features are organized into four strategic domains:
1.  **Demographics:** Age, Gender, Education, Employment.
2.  **Lifestyle:** Sleep hours, Physical activity, Screen time.
3.  **Stressors:** Financial stability, Work/Academic pressure.
4.  **Clinical History:** Anxiety/Depression scores, Panic attacks, Family history.

---

## ⚙️ Methodology & Pipeline

### 🔍 1. Exploratory Data Analysis (EDA)
* Analyzed class distribution (identified imbalance in the High-Risk category).
* Visualized correlations between lifestyle habits and psychological scores using Seaborn heatmaps.
* Outlier detection using Boxplots for numerical features.

### 🛠️ 2. Data Preprocessing
* **Imputation:** Mean/Mode strategy for handling missing values.
* **Robustness:** Simulated data loss to test pipeline stability.
* **Encoding:** Applied transformation techniques for categorical variables.

## 🤖 Modeling & Performance

I evaluated a wide spectrum of algorithms, moving from simple linear baselines to advanced ensemble methods to find the most robust solution.

### 1. Baseline Models
* **Logistic Regression:** Used as an initial benchmark. While interpretable, it struggled to capture the non-linear dependencies between lifestyle habits and risk.
* **Decision Tree:** Provided a clear view of decision rules but was prone to overfitting on the high-dimensional data.

### 2. Ensemble & Boosting Methods
* **Random Forest:** Improved stability through *bagging*, reducing variance and highlighting feature importance.
* **AdaBoost (Adaptive Boosting):** The first boosting step, which focused on correcting the errors of previous weak learners by re-weighting difficult samples.
* **XGBoost:** Refined the boosting process with regularization, significantly increasing the accuracy and handling gradients efficiently.

### 3. The Winning Model
* **CatBoost:** 🏆 **Top Performer**. 
    * Successfully handled categorical features natively.
    * Achieved the highest **Recall for Class 2 (High Risk)**.
    * Minimized False Negatives to nearly zero, which is the most critical metric for clinical safety.

---

## 📈 Results Comparison

| Model | Algorithm Type | Status |
| :--- | :--- | :---: |
| Logistic Regression | Linear Model | Baseline ❌ |
| Decision Tree | Tree-based | Overfitting ⚠️ |
| Random Forest | Bagging | Reliable ✅ |
| **AdaBoost** | **Boosting** | **Consistent** ✅ |
| XGBoost | Gradient Boosting | Excellent ✅ |
| **CatBoost** | **Gradient Boosting** | **Winner** 🏆 |

---

## ⚙️ Methodology
1.  **Exploratory Data Analysis (EDA):** Identified class imbalances and analyzed correlations using Seaborn heatmaps.
2.  **Preprocessing:** Implemented Mean/Mode imputation and simulated data loss to test pipeline robustness.
3.  **Cross-Validation:** Used K-fold strategies to ensure the models generalize well to unseen data.

---

## 🚀 Future Roadmap
- [ ] Implement Deep Learning architectures using **PyTorch**.
- [ ] Analyze higher-order interactions (e.g., Sleep x Anxiety synergy).
- [ ] Deploy the model as a REST API using **FastAPI**.

---

## 📂 Project Structure
```text
├── data/                   # Dataset source files
├── notebooks/              
│   └── mental_health_risk.ipynb  # Main analysis and modeling
├── requirements.txt        # Dependencies
└── README.md               # Project documentation
