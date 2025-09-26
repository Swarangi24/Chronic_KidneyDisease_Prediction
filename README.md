Chronic Kidney Disease Prediction
📌 Project Overview

Chronic Kidney Disease (CKD) is a medical condition where the kidneys gradually lose their ability to filter waste and excess fluids from the blood. Early detection is critical for effective treatment and management.

This project uses machine learning algorithms to build predictive models for CKD classification based on clinical and physiological patient data.

📊 Dataset

Source: UCI Machine Learning Repository – Chronic Kidney Disease dataset

Samples: 400

Features: 24 attributes (numerical & categorical)

Target: ckd (disease present) / notckd (disease absent)

⚙️ Methodology
1. Data Preprocessing

Handling missing values with mean/mode imputation

Normalization of numerical features

Label Encoding of categorical variables

2. Model Building

Trained and evaluated the following classifiers:

Logistic Regression

Decision Tree

Random Forest

Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

3. Hyperparameter Tuning

Optimized model performance using GridSearchCV. Key hyperparameters:

Random Forest: n_estimators, max_depth, min_samples_split

Decision Tree: max_depth, criterion

SVM: kernel, C, gamma

KNN: n_neighbors, metric

Logistic Regression: C, penalty, solver

4. Evaluation Metrics

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

🚀 Results

Random Forest & SVM → Best performance with ~98% accuracy after tuning

Logistic Regression & KNN → Achieved ~95% accuracy

Decision Tree → Good results but slightly prone to overfitting without depth control

💻 Installation & Setup
Prerequisites

Make sure you have Python 3.x installed.

Clone the Repository
git clone https://github.com/your-username/ckd-prediction.git
cd ckd-prediction

Install Dependencies
pip install -r requirements.txt


requirements.txt should include:

numpy  
pandas  
matplotlib  
seaborn  
scikit-learn  
jupyter  

Run the Notebook
jupyter notebook Chronic_Kidney_Disease_Prediction.ipynb
