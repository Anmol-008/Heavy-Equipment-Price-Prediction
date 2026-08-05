# 🚜 Heavy Equipment Selling Price Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![LightGBM](https://img.shields.io/badge/LightGBM-Gradient%20Boosting-green)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This project focuses on predicting the selling price of heavy construction equipment using Machine Learning techniques. The project was developed as part of the **IIT Madras Machine Learning Practice Kaggle Competition**.

The objective is to build a robust regression model capable of accurately estimating equipment selling prices using historical auction records, equipment specifications, operational details, and engineered features.

The complete workflow includes:

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Handling
- Feature Engineering
- Frequency Encoding
- Ordinal Encoding
- Model Comparison
- Hyperparameter Tuning
- Final LightGBM Model

---

# 🎯 Problem Statement

Predict the selling price of heavy construction equipment using historical auction data and equipment-related features.

The target variable is:

**TargetValue (Selling Price)**

---

# 📂 Dataset

The dataset consists of historical auction records containing information such as:

- Transaction Date
- Manufacture Year
- Operational Hours
- Product Configuration
- Vendor Information
- Equipment Specifications
- Inventory Information
- Region Information

> **Note:**  
> The competition dataset is **not included** in this repository due to Kaggle competition rules.

---

# 🔍 Exploratory Data Analysis

The following analyses were performed before model building:

- Missing Value Analysis
- Duplicate Record Check
- Target Variable Distribution
- Correlation Analysis
- Year-wise Selling Price Trend
- Feature Distribution Analysis
- Categorical Feature Analysis

---

# ⚙️ Data Preprocessing

The preprocessing pipeline includes:

### Missing Value Handling

- Median Imputation for Numerical Features
- Missing Category Handling for Categorical Features

### Feature Engineering

Created new features from Transaction Date:

- TransactionYear
- TransactionMonth
- TransactionQuarter
- TransactionDayOfWeek

Created additional engineered features to improve model performance.

---

# 🔠 Encoding Techniques

Two encoding techniques were used.

### Frequency Encoding

Applied to high-cardinality categorical features.

Advantages:

- Reduces dimensionality
- Memory efficient
- Suitable for tree-based models
- Handles high-cardinality categories

### Ordinal Encoding

Applied to remaining categorical variables after frequency encoding.

Unknown categories in the test dataset were safely handled using:

```python
unknown_value = -1
```

---

# 🤖 Models Implemented

The following regression models were trained and evaluated.

| Model | Purpose |
|--------|----------|
| Dummy Regressor | Baseline Model |
| Random Forest Regressor | Ensemble Learning |
| HistGradientBoosting Regressor | Gradient Boosting |
| LightGBM Regressor | Final Model |

---

# 🚀 Final Model

The final model selected for prediction was:

## ✅ LightGBM Regressor

Reasons for selection:

- Fast Training
- Excellent Performance on Tabular Data
- Efficient Memory Usage
- Histogram-based Learning
- Leaf-wise Tree Growth
- Strong Generalization Performance

---

# 📊 Evaluation Metric

The competition uses:

## Root Mean Squared Logarithmic Error (RMSLE)

Lower RMSLE indicates better prediction performance.

RMSLE is particularly suitable because it:

- Penalizes relative prediction errors
- Reduces the impact of very large target values
- Handles skewed target distributions effectively

---

# 📈 Project Workflow

```text
Raw Dataset
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Missing Value Handling
      │
      ▼
Feature Engineering
      │
      ▼
Encoding
      │
      ▼
Train Validation Split
      │
      ▼
Model Training
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Final LightGBM Model
      │
      ▼
Prediction
```

---

# 📦 Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- LightGBM

---

# 📁 Repository Structure

```
Heavy-Equipment-Price-Prediction/

│── notebooks/
│      Heavy_Equipment_Price_Prediction.ipynb
│
│── images/
│
│── README.md
│── requirements.txt
│── LICENSE
```

---

# 💡 Key Machine Learning Concepts Used

- Exploratory Data Analysis
- Missing Value Imputation
- Feature Engineering
- Frequency Encoding
- Ordinal Encoding
- Histogram Gradient Boosting
- LightGBM
- Hyperparameter Tuning
- Early Stopping
- RMSLE Evaluation

---

# 🔮 Future Improvements

Potential enhancements include:

- K-Fold Cross Validation
- Bayesian Hyperparameter Optimization
- SHAP Explainability
- Feature Selection
- Model Ensembling
- Automated ML Pipeline
- FastAPI Deployment

---

# ▶️ How to Run

1. Clone this repository

```bash
git clone https://github.com/<your-username>/Heavy-Equipment-Price-Prediction.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```
notebooks/Heavy_Equipment_Price_Prediction.ipynb
```

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

- End-to-End Machine Learning Workflow
- Exploratory Data Analysis
- Data Cleaning
- Feature Engineering
- Handling Missing Values
- Categorical Encoding Techniques
- Tree-Based Ensemble Models
- Hyperparameter Tuning
- Model Evaluation
- Working with Large Structured Datasets

---

# 👨‍💻 Author

**Anmol Agarwal**

- B.Tech – Computer Science & Engineering
- BS in Data Science and Applications – IIT Madras

LinkedIn: *(Add your LinkedIn URL)*

GitHub: *(Add your GitHub Profile URL)*

---

## ⭐ If you found this project useful, consider giving it a star!