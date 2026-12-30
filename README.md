# Bank Customer Analytics & Churn Prediction

## Project Overview

This project focuses on analyzing bank customer data to identify patterns associated with customer churn and develop a machine learning model to predict the likelihood of customers leaving the bank.

The project combines exploratory data analysis, data preprocessing, machine learning, and an interactive Streamlit dashboard to support customer retention analysis and data-driven decision-making.

## Dataset

- **Source:** [Kaggle – Bank Customer Churn Dataset](https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling)
- **Records:** 10,000 customers
- **Features:** 14 columns
- **Target Variable:** `Exited`
- **Churn Rate:** 20.37%

## Tools & Technologies

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Plotly
- Streamlit
- Joblib

## Project Workflow

1. **Data Exploration:** Examined customer characteristics and churn distribution.
2. **Data Preprocessing:** Prepared and transformed the data for machine learning.
3. **Exploratory Data Analysis:** Investigated customer demographics, account activity, geography, and product usage.
4. **Model Development:** Trained and evaluated Logistic Regression and Random Forest models.
5. **Model Evaluation:** Compared model performance using classification metrics and ROC-AUC.
6. **Dashboard Development:** Built an interactive Streamlit application for customer analytics and churn prediction.

## Model Performance

Two machine learning models were evaluated:

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.80% | 84.00% |
| Precision | 58.91% | 61.54% |
| Recall | 18.67% | 57.00% |
| F1-Score | 28.36% | 59.18% |
| ROC-AUC | 0.7748 | 0.8508 |

**Selected Model:** Random Forest

The Random Forest model achieved better overall performance, particularly in identifying customers likely to churn.

A decision threshold of **0.35** was used for the Random Forest model to adjust the classification trade-off.

## Streamlit Dashboard

The interactive dashboard includes four main sections:

- **Dashboard:** Overview of customer churn patterns and key statistics.
- **Churn Prediction:** Predicts the probability of customer churn.
- **Model Insights:** Presents model comparisons and feature importance.
- **Customer Analytics:** Explores customer characteristics and behavioral patterns.

## Project Structure

```text
Bank-Customer-Analytics/
│
├── app.py
├── churn_model.joblib
├── requirements.txt
├── README.md
│
└── modeling/
    └── bank_customer_churn.ipynb
```

## Installation & Usage

1. Clone the repository:

```bash
git clone https://github.com/your-username/Bank-Customer-Analytics.git
```

2. Navigate to the project directory:

```bash
cd Bank-Customer-Analytics
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run app.py
```

**Note:** The application requires the dataset file (`Churn_Modelling.csv`) and the trained model (`churn_model.joblib`) to be available in the expected project directory. The dataset can be downloaded from the Kaggle source linked above.

## Key Takeaways

- Identified customer characteristics and behavioral patterns associated with churn.
- Compared machine learning models to evaluate churn prediction performance.
- Developed an interactive dashboard to explore customer data and prediction results.
- Demonstrated how data analysis and predictive modeling can support customer retention strategies.

---

**Author:** Rahaf Alzahrani
