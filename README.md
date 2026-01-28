# predicting-small-business-loan-default
# Small Business Loan Default Prediction

Applied machine learning project focused on **credit risk modeling** for small business lending using LendingClub data (2007–2018).

---

## Project Summary
This project formulates loan default prediction as a binary classification problem and evaluates models commonly used in financial services, with emphasis on **class imbalance**, **model performance**, and **interpretability**.

---

## Methods
- Logistic Regression (baseline, interpretable)
- Random Forest
- XGBoost with SHAP explainability

---

## Data
- LendingClub loan data (2007–2018)
- Small business loan subset
- Target:
  - `1` = Charged Off / Default  
  - `0` = Fully Paid

---

## Key Results
- All models achieve comparable ROC-AUC (~0.66)
- Logistic Regression achieves the highest recall for defaults
- SHAP identifies interest rate, loan term, and credit variables as primary risk drivers

---

## Business Implications
Higher recall models reduce the risk of **missed defaults**, which is critical in lending decisions. Model explainability supports **transparent risk assessment** and responsible use in regulated financial environments.

---

## Files
Predicting_Small_Business_Loan_Default.ipynb
Final_Project_Report.pdf


---

## Tools
Python, pandas, scikit-learn, XGBoost, SHAP

---

## Author
**Gracious Zigara**
**Bright Musanhi**
