# End-to-End Machine Learning Pipeline

## 📖 Overview
This project was developed as part of a university Machine Learning course in collaboration with two colleagues. It demonstrates a complete machine learning workflow, starting from raw data and progressing through preprocessing, analysis, modeling, and interpretation.

The objective was to go beyond simply training models by understanding the full pipeline: how data is prepared, how features impact performance, and how different algorithms compare in practice.

---

## ⚙️ Project Workflow

The project is structured into multiple stages:

1. **Data Preprocessing**
   - Data cleaning
   - Handling missing values
   - Encoding categorical variables
   - Feature scaling

2. **Exploratory Data Analysis (EDA)**
   - Understanding feature distributions
   - Identifying correlations
   - Detecting patterns and anomalies

3. **Feature Engineering**
   - Creating new features
   - Selecting relevant variables
   - Improving model input quality

4. **Modeling**
   - Training multiple machine learning models
   - Hyperparameter tuning
   - Comparing performance

5. **Evaluation**
   - Accuracy, precision, recall, F1-score
   - Confusion matrix analysis
   - Model comparison

6. **Interpretation**
   - Feature importance analysis
   - Understanding model behavior
   - Identifying limitations

---

## 🧠 Models Implemented

- Decision Tree  
- Random Forest  
- Support Vector Machine (SVM)  
- Logistic Regression  
- AdaBoost  
- Voting Classifier (Ensemble)

All trained models are saved as `.pkl` files for reuse.

---

## 📊 Results

### 🏆 Best Model
- **Model:** Random Forest
- **Accuracy:** 87.5%  
- **F1 Score:** 0.865  

### 📈 Model Comparison

| Model               | Accuracy | Notes |
|--------------------|----------|------|
| Decision Tree      | 87.1%      | Overfitting observed |
| Random Forest      | 87.5%      | Best overall performance |
| SVM                | 86.2%      | Sensitive to scaling |
| Logistic Regression| 85.7%      | Baseline model |
| AdaBoost           | 87.5%      | Improved weak learners |

---

## 🔍 Key Insights
 
- Ensemble models outperformed individual models  
- Data preprocessing significantly improved performance  
- Some models (e.g., Decision Trees) showed overfitting  

---

## 📁 Project Structure
