# ML_Projects
My Data Science &amp; Analytics Projects

Credit Card Fraud Detection


📌 Project Overview

This project aims to detect fraudulent credit card transactions using Machine Learning techniques. Fraud detection is a critical task in the financial sector to prevent financial losses and protect customers. The project uses historical transaction data to train models that can identify suspicious activity in real-time.

🛠️ Tools & Technologies

Programming Language: Python

Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn, imbalanced-learn

Machine Learning Models: Logistic Regression, Random Forest, XGBoost

Environment: Jupyter Notebook / Google Colab

💡 Dataset

The dataset contains credit card transactions, labeled as fraud or non-fraud.

Features include transaction amount, time, and anonymized numerical features (V1, V2, ... V28).

Dataset is highly imbalanced, with only a small fraction of transactions being fraudulent.

Source: Kaggle Credit Card Fraud Detection Dataset

🔍 Data Exploration & Preprocessing

Checked for missing values and handled them.

Performed data visualization to understand patterns in fraudulent transactions.

Scaled features using StandardScaler to improve model performance.

Addressed class imbalance using SMOTE (Synthetic Minority Oversampling Technique).

🤖 Machine Learning Models
Model	Accuracy	Precision	Recall	F1-Score
Logistic Regression	xx%	xx%	xx%	xx%
Random Forest	xx%	xx%	xx%	xx%
XGBoost	xx%	xx%	xx%	xx%

Note: Recall and F1-Score are prioritized due to the imbalanced nature of the dataset. Detecting fraud (True Positives) is more important than overall accuracy.

📈 Results

Visualized confusion matrix to show true positives vs false positives.

Plotted ROC-AUC curves to evaluate model performance.

Best model selected based on Recall and F1-Score for fraud detection.
