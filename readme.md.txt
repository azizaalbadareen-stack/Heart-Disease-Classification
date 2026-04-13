📄 Heart Disease Classification - Project Overview
🎯 Project Goal
The objective of this project is to build a machine learning model capable of predicting the presence of heart disease in patients based on clinical parameters such as age, cholesterol levels, and blood pressure.

📊 Dataset Description
The dataset used is the Heart Disease Dataset (from Kaggle). It contains 1,025 samples with 14 features, including:

Age, Sex, CP (Chest Pain type)

Trestbps (Resting blood pressure)

Chol (Serum cholesterol)

Target (0 = No disease, 1 = Disease present)

🛠️ Tech Stack
Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn

ML Library: Scikit-learn

🚀 Machine Learning Pipeline
Exploratory Data Analysis (EDA): Visualized feature distributions and correlations.

Data Preprocessing: * Handled missing values.

Feature scaling using StandardScaler.

Model Selection: Compared multiple models:

Baseline: Logistic Regression.

Advanced: Random Forest Classifier (Tuned using GridSearchCV).

📈 Key Results
Best Model: Random Forest.

Evaluation Metrics: Accuracy, F1-Score, and Confusion Matrix.

The model focuses on minimizing False Negatives to ensure high sensitivity in medical diagnosis.