# Titanic Survival Prediction using Logistic Regression

This project implements **Logistic Regression** to predict whether a passenger survived the Titanic disaster. The task demonstrates a complete **binary classification pipeline** including data preprocessing, feature engineering, model training, and performance evaluation.

---

## 📌 Objective

To build a Logistic Regression model that predicts passenger survival based on important features such as age, sex, passenger class, fare, and embarkation port, and to evaluate the model using proper classification metrics.

---

## 🛠️ Tools & Libraries Used

- Python
- Pandas
- Seaborn & Matplotlib
- Scikit-learn

---

## 📂 Dataset

- Source: Seaborn built-in Titanic dataset (`sns.load_dataset('titanic')`)
- Target Variable: `survived`

---

## ⚙️ Steps Performed

1. Loaded the Titanic dataset and selected relevant features.
2. Handled missing values in `age` and `embarked` using median and mode.
3. Encoded categorical variables using One-Hot Encoding.
4. Applied StandardScaler to numerical features (`age`, `fare`).
5. Split the data into training and testing sets using stratified sampling.
6. Trained a Logistic Regression model.
7. Evaluated the model using:
   - Confusion Matrix
   - Precision, Recall, F1-Score
   - ROC Curve and AUC Score

---

## 📊 Model Evaluation

- Confusion Matrix used to visualize prediction performance.
- ROC Curve plotted to analyze True Positive Rate vs False Positive Rate.
- AUC score calculated to measure model reliability.

---

## ✅ Results

The Logistic Regression model achieved good classification performance with a strong AUC score, indicating effective separation between survivors and non-survivors.

---

## 📸 Outputs Included

- Confusion Matrix plot
- ROC Curve plot with AUC score
- Jupyter Notebook with complete implementation

---

## 🧠 Key Learning

This task helped in understanding:
- Binary Classification using Logistic Regression
- Data preprocessing and encoding techniques
- Importance of evaluation metrics beyond accuracy

---

## 🚀 How to Run

1. Install required libraries: `pandas`, `seaborn`, `matplotlib`, `scikit-learn`
2. Run the notebook step by step.
3. View the evaluation plots and metrics.

