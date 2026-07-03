# credit-card-deliquecy-prediction-model
Machine Learning project for predicting credit card delinquency using Python, EDA, Logistic Regression, and Random Forest.
# 💳 Credit Card Delinquency Prediction using Machine Learning

## 📌 Overview

This project predicts whether a customer is likely to become delinquent on their credit card payments using Machine Learning. It helps financial institutions identify high-risk customers early, enabling better credit risk management and informed lending decisions.

---

## 🚀 Project Highlights

- Performed Exploratory Data Analysis (EDA) to understand customer behavior.
- Cleaned and preprocessed the dataset by handling missing values and encoding categorical variables.
- Built and trained Machine Learning models for delinquency prediction.
- Evaluated model performance using multiple classification metrics.
- Predicted whether a customer is likely to become delinquent.

---

## 🎯 Problem Statement

Credit card delinquency occurs when customers fail to make their payments on time. Predicting delinquency in advance allows banks and financial institutions to minimize financial losses and improve customer risk assessment.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```
Credit-Card-Delinquency-Prediction/
│
├── dataset/
│   └── credit_card_delinquency.csv
│
├── notebook/
│   └── Credit_Card_Delinquency_Prediction.ipynb
│
├── src/
│   └── model.py
│
├── images/
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 📊 Dataset Features

The dataset contains customer financial and demographic information such as:

- Age
- Gender
- Annual Income
- Employment Type
- Credit Score
- Loan Amount
- Outstanding Balance
- Monthly EMI
- Number of Credit Cards
- Existing Defaults
- Marital Status

### Target Variable

| Value | Meaning |
|-------|---------|
| 0 | Non-Delinquent Customer |
| 1 | Delinquent Customer |

---

## ⚙️ Machine Learning Workflow

1. Import Dataset
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Prediction

---

## 📈 Exploratory Data Analysis

EDA includes:

- Missing Value Analysis
- Duplicate Record Removal
- Distribution Plots
- Correlation Heatmap
- Feature Relationships
- Outlier Detection

---

## 🔄 Data Preprocessing

- Handling Missing Values
- One-Hot Encoding
- Feature Scaling
- Standardization
- Train-Test Split (80:20)

---

## 🤖 Machine Learning Models

- Logistic Regression
- Random Forest Classifier

---

## 📏 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## 📉 Results

The trained model successfully classifies customers based on their likelihood of becoming delinquent. It can assist financial institutions in reducing credit risk by identifying potential defaulters before payment defaults occur.

---

## 📷 Sample Output

- Customer Risk Prediction
- Confusion Matrix
- Correlation Heatmap
- Feature Importance Graph

---

## ▶️ How to Run the Project

### Clone Repository

```bash
git clone https://github.com/yourusername/Credit-Card-Delinquency-Prediction.git
```

### Move to Project Folder

```bash
cd Credit-Card-Delinquency-Prediction
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

or run

```bash
python src/model.py
```

---

## 📌 Future Enhancements

- Hyperparameter Tuning
- XGBoost Classifier
- LightGBM Implementation
- Model Deployment using Streamlit
- REST API using Flask
- Real-Time Prediction Dashboard

---

## 📚 Skills Demonstrated

- Machine Learning
- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Classification
- Data Visualization
- Model Evaluation
- Python Programming

---

## 👨‍💻 Author

**Prashant Khari**

B.Tech Computer Science Engineering

Skills:
- Python
- Machine Learning
- SQL
- Power BI
- Java
- Data Structures & Algorithms

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile

---

## 📜 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, don't forget to **Star ⭐ the repository**.
