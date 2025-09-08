# 🧠 Stroke Prediction using Random Forest

Hi, I’m **Swapnil Sudhakar Patil** 👋  

This project applies a **Random Forest Classifier** to predict the likelihood of a **stroke** based on patient health records.  
It’s part of my ongoing journey in **Data Analytics & Machine Learning**, where I focus on learning through practical, real-world datasets.  

---

## 📊 Dataset

The dataset contains medical and demographic attributes such as:
- Gender  
- Age  
- Hypertension  
- Heart disease  
- Marital status  
- Work type  
- Residence type  
- Average glucose level  
- BMI  
- Smoking status  
- **Stroke** (target variable: 1 = stroke, 0 = no stroke)  

> Source: Publicly available Stroke Prediction dataset (e.g., Kaggle).  

---

## ⚙️ Project Workflow

1. **Data Preprocessing**
   - Handling missing values (especially BMI)
   - Encoding categorical features
   - Train-test split

2. **Exploratory Data Analysis (EDA)**
   - Distribution of stroke vs non-stroke cases
   - Correlation between risk factors and stroke occurrence

3. **Modeling**
   - Random Forest Classifier
   - Hyperparameter tuning with GridSearchCV
   - Cross-validation

4. **Evaluation**
   - Accuracy, Precision, Recall, F1-score
   - Confusion Matrix
   - Feature Importance analysis

---

## 📈 Results

- Achieved **strong accuracy** in classifying stroke vs non-stroke cases.  
- Identified **top health risk factors** that contribute most to stroke prediction.  
- Like in real-world healthcare datasets, class imbalance is a challenge, making **recall for stroke cases** especially important.
- ## 📈 Results

After training and tuning the Random Forest model, here’s what I found:

- **Best Hyperparameters:**  
  - `max_depth = 20`  
  - `n_estimators = 100`  

- **Accuracy:** ~95%  

- **Key Insights:**  
  - **Age**, **BMI**, and **Average Glucose Level** are the most important features correlated with the occurrence of a stroke.  
  - With tuned parameters, Random Forest provides strong predictive power and generalizes well across the dataset.  

---

### 🔎 Interpretation

- The model achieves **high accuracy** in predicting stroke occurrence.  
- The most influential features align with real-world medical knowledge, which increases confidence in the model’s reliability.  
- Future work should also focus on **handling class imbalance** to improve recall for minority stroke cases.  

---

## 🛠️ Requirements

Install the dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn



