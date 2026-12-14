# 💳 CreditWise – Loan Approval Prediction System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

CreditWise is a supervised machine learning project designed to predict loan approval outcomes based on an applicant's financial and personal information.

The project implements an end-to-end binary classification workflow involving data preprocessing, exploratory data analysis (EDA), feature engineering, model training and performance evaluation.

Multiple machine learning algorithms are implemented and compared to identify the best-performing model.

## 🎯 Project Objectives

- Predict loan approval outcomes using machine learning.
- Identify important factors associated with loan eligibility.
- Handle missing values and categorical features.
- Perform exploratory data analysis to understand data patterns.
- Compare multiple classification algorithms.
- Improve model performance through feature engineering.

## 📊 Dataset

The dataset consists of 1,000 applicant records and 20 original attributes, including:

- Applicant and Co-applicant Income
- Credit Score
- Employment Status
- Loan Amount
- Debt-to-Income Ratio (DTI)
- Savings
- Existing Loans
- Collateral Value
- Education Level
- Loan Purpose
- Other applicant information

**Target Variable:** `Loan_Approved`

- 0 — Loan Not Approved
- 1 — Loan Approved

## ⚙️ Machine Learning Workflow

### 1. Data Preprocessing

- Missing value handling using SimpleImputer.
- Mean imputation for numerical features.
- Most frequent imputation for categorical features.
- Label Encoding and One-Hot Encoding.
- Feature scaling using StandardScaler.

### 2. Exploratory Data Analysis (EDA)

- Target class distribution analysis.
- Income distribution analysis.
- Credit score analysis.
- Histograms and box plots.
- Correlation matrix and heatmap visualization.

### 3. Feature Engineering

Additional features were created to capture complex relationships within the dataset:

- Squared Credit Score
- Squared Debt-to-Income Ratio
- Logarithmic transformation of Applicant Income

### 4. Model Training

The dataset was divided into an 80:20 training and testing split.

The following supervised machine learning algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

### 5. Model Evaluation

Models were evaluated using the following classification metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## 📈 Model Performance

### Before Feature Engineering

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.50% | 78.33% | 77.05% | 77.69% |
| KNN | 74.00% | 59.18% | 47.54% | 52.73% |
| Gaussian Naive Bayes | 88.00% | 82.46% | 77.05% | 79.66% |

### After Feature Engineering

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 88.00% | 78.46% | 83.61% | 80.95% |
| Gaussian Naive Bayes | 86.00% | 81.13% | 70.49% | 75.44% |

### 🏆 Best Performing Model

Logistic Regression after feature engineering achieved the highest recorded F1 Score.

- **Accuracy:** 88.00%
- **Precision:** 78.46%
- **Recall:** 83.61%
- **F1 Score:** 80.95%

Feature engineering improved both the accuracy and recall of the Logistic Regression model.

These results represent preliminary notebook experiments. Further evaluation using leakage-free preprocessing and cross-validation is required to establish reliable generalization performance.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |
| Jupyter Notebook | Development environment |
| Anaconda | Environment management |
| Git & GitHub | Version control |

## 📁 Project Structure

```
CreditWise-Loan_System/
├── project.ipynb
├── loan_approval_data.csv
└── README.md
```

## 🚀 Installation and Usage

### Clone the repository

```bash
git clone https://github.com/adityadhope14/CreditWise-Loan_System.git
cd CreditWise-Loan_System
```

### Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyterlab
```

### Launch JupyterLab

```bash
jupyter lab
```

Open `project.ipynb` and execute the notebook cells sequentially to reproduce the machine learning workflow.

## 🔮 Future Improvements

- Deploy an interactive web application using Streamlit.
- Implement hyperparameter tuning using GridSearchCV.
- Perform K-Fold Cross-Validation.
- Integrate preprocessing and model training using a Pipeline.
- Prevent data leakage by fitting preprocessing only on training data.
- Explore Random Forest, XGBoost and other advanced algorithms.
- Evaluate model fairness and improve interpretability.

## ⚠️ Disclaimer

This project is developed for educational and learning purposes only. It is not intended to be used for real-world financial or loan approval decisions.

## 👨‍💻 Author

**Aditya Dhope**

GitHub: [@adityadhope14](https://github.com/adityadhope14)

## ⭐ Support

If you find this project useful, consider giving the repository a star!

---

*Built with Python, Machine Learning and a passion for Data Science.*
