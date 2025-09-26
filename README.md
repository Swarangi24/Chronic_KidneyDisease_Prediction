# Chronic Kidney Disease Prediction

## 📌 Project Overview

Chronic Kidney Disease (CKD) is a medical condition where the kidneys gradually lose their ability to filter waste and excess fluids from the blood. Early detection is critical for effective treatment and management.

This project uses **machine learning algorithms** to build predictive models for CKD classification based on clinical and physiological patient data.

---

## 📊 Dataset

* **Source:** UCI Machine Learning Repository – Chronic Kidney Disease dataset
* **Samples:** 400
* **Features:** 24 attributes (numerical & categorical)
* **Target:** `ckd` (disease present) / `notckd` (disease absent)

---

## ⚙️ Methodology

### 1. Data Preprocessing

* Handling missing values with **mean/mode imputation**
* **Normalization** of numerical features
* **Label Encoding** of categorical variables

### 2. Model Building

### 3. Hyperparameter Tuning using **GridSearchCV**

---

## 💻 Installation & Setup

### Prerequisites

Make sure you have Python 3.x installed.

### Clone the Repository

```bash
git clone https://github.com/your-username/ckd-prediction.git
cd ckd-prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt** should include:

```
numpy  
pandas  
matplotlib  
seaborn  
scikit-learn  
jupyter  
```
