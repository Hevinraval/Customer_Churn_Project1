# Telecom Customer Churn Prediction 📊

##  Project Overview

Telecom Customer Churn Prediction is a Machine Learning project designed to predict whether a customer is likely to leave a telecom service. It uses the XGBoost classification algorithm to analyze customer information, service usage, contract details, and billing patterns.

The project includes Exploratory Data Analysis (EDA), data preprocessing, model training, performance evaluation, and SHAP explainability to understand the factors influencing customer churn.

##  Key Features

- **Data Analysis:** Explores customer data and identifies important patterns.
- **Data Preprocessing:** Handles missing values, categorical encoding, and feature scaling.
- **Churn Prediction:** Uses XGBoost to predict customer churn.
- **Data Visualization:** Generates interactive charts and graphs using Plotly.
- **Model Evaluation:** Evaluates performance using accuracy, precision, recall, and F1-score.
- **Confusion Matrix:** Visualizes correct and incorrect predictions.
- **Explainable AI:** Uses SHAP to identify the most influential features affecting customer churn.

##  Technologies Used

| Category                | Technologies                    |
| ----------------------- | ------------------------------- |
| Programming Language    | Python                          |
| Data Analysis           | Pandas, NumPy                   |
| Data Visualization      | Matplotlib, Seaborn, Plotly     |
| Machine Learning        | Scikit-learn                    |
| ML Algorithm            | XGBoost                         |
| Explainable AI          | SHAP                            |
| Development Environment | Jupyter Notebook / Google Colab |

##  Dataset

**Telco Customer Churn Dataset**

- Total Records: 7,043
- Total Columns: 21
- Target Variable: Churn

The dataset contains customer information such as:

- Gender and Senior Citizen Status
- Partner and Dependents
- Customer Tenure
- Internet and Phone Services
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Customer Churn Status

##  Project Workflow

1. **Data Loading:** Import the Telco Customer Churn dataset.
2. **Exploratory Data Analysis:** Analyze customer behavior through visualizations.
3. **Data Preprocessing:** Handle missing values and encode categorical features.
4. **Feature Scaling:** Apply StandardScaler to numerical features.
5. **Model Development:** Train the XGBoost classification model.
6. **Model Evaluation:** Evaluate predictions using classification metrics and a confusion matrix.
7. **Explainability:** Apply SHAP to understand feature importance.

##  Model Performance

The XGBoost model achieved the following results on the test dataset:

| Evaluation Metric   |  Score |
| ------------------- | -----: |
| Accuracy            | 79.42% |
| Precision (Churned) |    64% |
| Recall (Churned)    |    52% |
| F1-Score (Churned)  |    57% |

**Dataset Split:**

- Training Data: 80% (5,634 records)
- Testing Data: 20% (1,409 records)
- Processed Features: 30

##  SHAP Explainability

SHAP (SHapley Additive exPlanations) is used to understand how different customer features influence churn predictions.

The analysis identifies important factors such as:

- Customer Tenure
- Contract Type
- Monthly Charges
- Total Charges
- Internet Service
- Payment Method

##  Visualizations

The project includes:

- Customer Churn Distribution
- Customer Tenure Distribution by Churn
- Monthly Charges by Churn
- Contract Type Analysis
- Confusion Matrix
- SHAP Feature Importance Chart

##  Installation & Setup

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Run the Jupyter Notebook In Your Colab**

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

##  Project Objective

The main objective is to develop a predictive Machine Learning model that identifies customers who are likely to discontinue telecom services. The insights can help telecom companies understand customer behavior, identify churn-related factors, and improve customer retention strategies.

##  Project Information

**Project:** Telecom Customer Churn Prediction

**Domain:** Machine Learning & Data Analytics

**Algorithm:** XGBoost Classifier

**Explainability:** SHAP

---

*Developed for educational and learning purposes.*
