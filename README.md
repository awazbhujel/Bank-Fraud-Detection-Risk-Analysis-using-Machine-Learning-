# 💳 Bank Fraud Detection Using Machine Learning

## 📌 Business Problem Statement

Financial institutions face significant losses due to fraudulent transactions. The goal of this project is to build a **machine learning model** that can accurately detect fraudulent transactions in real time.

The objective is to:

* Identify fraudulent transactions (`isFraud = 1`)
* Minimize false negatives (missing fraud cases)
* 👉 Model says Not Fraud (0)
👉 But actually Fraud (1)
  problems arises:
1. Direct financial loss
2. Security risk
3. Regulatory/legal issues
4. Damage to company reputation

* Provide actionable insights to improve fraud prevention systems

---

## 📊 Dataset Information

* Total Rows: **6,362,620**
* Total Columns: **10**
* Dataset contains transactional data from a financial system

### 🔹 Features Description

| Column Name      | Description                                    |
| ---------------- | ---------------------------------------------- |
| `step`           | Time step (1 step = 1 hour)                    |
| `type`           | Type of transaction (TRANSFER, CASH_OUT, etc.) |
| `amount`         | Transaction amount                             |
| `nameOrig`       | Sender ID                                      |
| `oldbalanceOrg`  | Sender balance before transaction              |
| `newbalanceOrig` | Sender balance after transaction               |
| `nameDest`       | Receiver ID                                    |
| `oldbalanceDest` | Receiver balance before transaction            |
| `newbalanceDest` | Receiver balance after transaction             |
| `isFraud`        | Target variable (1 = Fraud, 0 = Not Fraud)     |
| `isFlaggedFraud` | Flagged by system                              |

---

## 🔍 Exploratory Data Analysis (EDA)

Key observations:

* Dataset is **highly imbalanced** (fraud cases are very rare)
* Fraud mainly occurs in:

  * `TRANSFER`
  * `CASH_OUT`
* Fraud transactions often:

  * Drain entire account balance
  * Show inconsistencies in balance updates

### 📈 Insights:

* Large transaction amounts are more likely to be fraudulent
* Sudden balance drops are strong fraud indicators
* Certain transaction types are more vulnerable

---

## 🧹 Data Cleaning

Steps performed:

* Checked for **missing values** → None found
* Removed **irrelevant columns**:

  * `nameOrig`, `nameDest` (high cardinality, no predictive power)
* Handled **outliers** using domain understanding
* Checked **multicollinearity** among balance features

---

## ⚙️ Feature Engineering

Created new meaningful features:

* `balanceDiffOrig = oldbalanceOrg - newbalanceOrig`
* `balanceDiffDest = newbalanceDest - oldbalanceDest`

Encoded categorical variables:

* Converted `type` using **One-Hot Encoding**

Handled imbalance:

* Used **stratified split** to maintain class distribution

---

## 🤖 Model Building

### 🔹 Train-Test Split

```python
X = df.drop(columns=['isFraud','isFlaggedFraud'])
y = df['isFraud']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
```

### 🔹 Models Used

* Logistic Regression
* Decision Tree
* Random Forest (Final Model)

---

## 📏 Model Evaluation

Since the dataset is imbalanced, accuracy alone is not sufficient.

### Metrics used:

* Accuracy
* Precision
* Recall (very important for fraud detection)
* F1-score
* ROC-AUC

### ✅ Results (example)

* Accuracy: ~99%
* Recall (Fraud Detection): High (important metric)
* ROC-AUC: Strong performance

---

## 🔑 Key Factors Predicting Fraud

Top important features:

* Transaction type (`TRANSFER`, `CASH_OUT`)
* Transaction amount
* Balance differences
* Zero balance after transaction

### ✔️ Do these make sense?

Yes:

* Fraudsters often **transfer or withdraw large amounts**
* Accounts are often **emptied completely**
* Balance inconsistencies indicate manipulation

---

## 🛡️ Fraud Prevention Strategies

Based on model insights:

* Monitor high-value transactions in real time
* Add **multi-factor authentication** for risky transactions
* Flag transactions where:

  * Entire balance is drained
  * Sudden large transfers occur
* Implement **rule-based + ML hybrid system**

---

## 📊 How to Measure Success

After deployment:

* Reduction in fraud losses
* Increase in fraud detection rate
* Decrease in false negatives
* Monitor model performance over time (model drift)

---

## 🚀 Final Conclusion

This project successfully builds a **fraud detection system** using machine learning.

* The model identifies suspicious patterns in transaction behavior
* Helps financial institutions **prevent fraud proactively**
* Provides actionable insights for improving security systems

👉 Overall, this solution helps in:

* Reducing financial losses
* Improving customer trust
* Strengthening fraud detection infrastructure

---

## 🧰 Tech Stack

* Python 🐍
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 📁 Project Structure

```
├── data/
├── notebook/
├── model/
├── README.md
```

---

## 👨‍💻 Author

Awaz Bhujel
