# 🩺 Diabetes Prediction using Machine Learning

A Machine Learning project that predicts whether a person is **Diabetic** or **Non-Diabetic** using the **Support Vector Machine (SVM)** algorithm. The model is trained on the **PIMA Indians Diabetes Dataset** and includes data preprocessing, feature scaling, model training, evaluation, and prediction on new patient data.

---

## 📌 Project Overview

This project aims to build a classification model that can predict the likelihood of diabetes based on medical attributes such as glucose level, BMI, insulin, age, and blood pressure. It demonstrates a complete machine learning workflow from data analysis to prediction.

---

## 🚀 Features

- 📊 Data Collection and Analysis
- 📈 Exploratory Data Analysis (EDA)
- 📋 Statistical Summary of Dataset
- 🔍 Feature and Target Separation
- ⚖️ Data Standardization using StandardScaler
- ✂️ Train-Test Split
- 🤖 Support Vector Machine (SVM) Model
- 📉 Model Evaluation using Accuracy Score
- 🩺 Prediction for New Patient Data

---

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- StandardScaler
- Support Vector Machine (SVM)

---

## 📂 Dataset

**Dataset:** PIMA Indians Diabetes Dataset

### Features

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

### Target

- **0** → Non-Diabetic
- **1** → Diabetic

---

## 🔄 Project Workflow

<img width="326" height="253" alt="image" src="https://github.com/user-attachments/assets/356767e7-3342-4967-970d-14d8150cc34c" />


```
Diabetes Dataset
        │
        ▼
Data Collection & Analysis
        │
        ▼
Data Preprocessing
        │
        ▼
Feature & Target Separation
        │
        ▼
Train-Test Split
        │
        ▼
Data Standardization
        │
        ▼
Support Vector Machine (SVM)
        │
        ▼
Model Training
        │
        ▼
Model Evaluation
        │
        ▼
Prediction
```

---

## 📊 Model Performance

| Metric | Value |
|--------|-------:|
| Training Accuracy | **78.66%** |
| Testing Accuracy | **77.27%** |

---

## 📁 Project Structure

```
Diabetes-Prediction/
│
├── Diabetes_Prediction.ipynb
├── diabetes.csv
├── README.md
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/Diabetes-Prediction.git
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook Diabetes_Prediction.ipynb
```

or run it directly in **Google Colab**.

---

## 📦 Requirements

```
numpy
pandas
scikit-learn
```

---

## 🎯 Sample Prediction

The model accepts patient medical details as input and predicts:

- ✅ Non-Diabetic
- ✅ Diabetic

Example Input:

```python
(1,85,66,29,0,26.6,0.351,31)
```


## 👨‍💻 Author

**Tejaswini Yandapalli**

Passionate about Machine Learning, Data Science, and Artificial Intelligence.

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
