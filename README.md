# Bank Customer Churn Prediction

A comprehensive machine learning project to predict customer churn in the banking sector using classification algorithms.

## 📋 Project Overview

This project analyzes a bank customer dataset containing 10,000 customer records to identify and predict which customers are likely to leave the bank. The analysis includes exploratory data analysis (EDA), feature engineering, and comparison of multiple machine learning models.

**Dataset:** `Churn_Modelling.csv`  
**Primary Deliverable:** `customer_churn.ipynb` (Jupyter Notebook)

---

## 🎯 Objectives

1. **Exploratory Data Analysis (EDA)**
   - Analyze customer demographics and financial characteristics
   - Identify patterns and correlations with churn behavior
   - Visualize key distributions and relationships

2. **Data Preprocessing**
   - Handle categorical variables (Geography, Gender)
   - Feature scaling using MinMaxScaler
   - Train-test split (70-30)

3. **Model Development & Comparison**
   - Logistic Regression
   - Decision Tree Classifier
   - Random Forest Classifier
   - K-Nearest Neighbors

4. **Model Evaluation**
   - Compare performance using accuracy, precision, recall, and F1-score
   - Identify the best-performing model

---

## 📊 Key Findings

### Data Insights
- **Age** is the strongest predictor of churn (correlation: 0.29)
- **IsActiveMember** negatively correlates with churn (-0.16) - active members are more loyal
- **Geographic Distribution:** France (50%), Spain (25%), Germany (25%)
- **Customer Tenure:** Distributed across years, with varying churn rates
- **No missing values or duplicates** - clean, reliable dataset


### Model Performance Comparison

| Model | Train Accuracy | Test Accuracy | Precision | Recall | F1-Score |
|-------|---|---|---|---|---|
| **Random Forest** ⭐ | 100% | **87.1%** | **0.78** | **0.47** | **0.588** |
| Decision Tree | 100% | 80.8% | 0.51 | 0.53 | 0.516 |
| K-Nearest Neighbors | 86.4% | 81.7% | 0.56 | 0.29 | 0.386 |
| Logistic Regression | 81.0% | 81.3% | 0.56 | 0.19 | 0.286 |

### 🏆 Winner: Random Forest Classifier

**Why it outperforms:**
- Highest test accuracy (87.1%)
- Highest precision (0.78) - minimizes false positives
- Best F1-score (0.588) - optimal precision-recall balance
- Strong generalization despite training overfitting
- Ensemble approach reduces bias and variance

---

## 💡 Business Recommendations

1. **Deploy Random Forest Model**
   - Production-ready with 87% accuracy
   - 78% precision means reliable churner identification
   - Suitable for proactive retention campaigns

2. **Target High-Risk Segments**
   - Customers aged 40+ (highest churn correlation)
   - Inactive members (negative engagement pattern)
   - Single-product customers (less invested in bank)

3. **Retention Strategies**
   - Encourage multi-product enrollment
   - Increase engagement programs for inactive accounts
   - Personalized service offerings for older customers
   - Regular value communication to vulnerable segments

4. **Model Monitoring**
   - Track prediction accuracy in production
   - Monitor for data drift and demographic changes
   - Retrain model quarterly with new customer data
   - A/B test retention interventions on flagged customers

---

## 📂 Project Structure

```
Bank_Dataset_for_Customer_Churn_Prediction/
├── customer_churn.ipynb          # Main analysis notebook
├── Churn_Modelling.csv           # Input dataset
├── README.md                      # Project documentation
└── requirements.txt               # Python dependencies
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+


### Installation

1. Clone or download the project repository

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `customer_churn.ipynb` and run cells sequentially

---

## 📊 Visualizations Generated

The notebook produces comprehensive visualizations:

1. **Correlation Heatmap** - Feature relationships with churn
2. **Pair Plot** - Multi-dimensional feature relationships
3. **Histograms** - Age, Credit Score, and Salary distributions
4. **Count Plot** - Geographic customer distribution
5. **Box Plot** - Balance distribution by product count

---

## 🔧 Technologies & Libraries

- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Machine Learning:** scikit-learn
- **Preprocessing:** MinMaxScaler for feature normalization
- **Models:**
  - LogisticRegression
  - DecisionTreeClassifier
  - RandomForestClassifier
  - KNeighborsClassifier

---

## 📈 Model Details

### Random Forest Configuration
- Default parameters (optimal for this dataset)
- Ensemble of decision trees
- Robust to outliers and missing patterns
- Captures non-linear relationships

### Evaluation Metrics Explained

- **Accuracy:** Overall correctness (87.1%)
- **Precision:** True positives / All positives (78%)
- **Recall:** True positives / Actual positives (47%)
- **F1-Score:** Harmonic mean of precision and recall (0.588)

---

## 🎓 Learning Outcomes

This project demonstrates:
- End-to-end machine learning workflow
- EDA techniques for customer data
- Feature engineering and scaling
- Multi-model comparison methodology
- Performance evaluation and interpretation
- Business application of ML models

---

## 📝 Notes

- The dataset is imbalanced (79.6% vs 20.4%), which is typical for churn prediction
- Random Forest's high precision (0.78) is valuable for business - only ~22% false positives
- Recall of 47% means the model identifies ~half of actual churners
- Consider ensemble methods or threshold tuning for higher recall if needed

---

## 📜 License

This project is provided as-is for educational and business analysis purposes.

**Last Updated:** February 2026  
**Python Version:** 3.13.7
