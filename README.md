# TelcoChurnPredictor

Customer Churn Analysis and Prediction using Machine Learning  
Built as part of the **SaiKet Systems ML Internship Program**.

---

## Project Overview
This project analyzes customer churn in a telecommunications company and builds
predictive ML models to identify at-risk customers — helping reduce churn and
improve customer retention.

---

## Tasks Completed
- Task 1: Data Preparation (missing values, encoding)
- Task 2: Train/Test Split (80/20 with stratify)
- Task 3: Feature Selection (Random Forest importance)
- Task 4: Model Selection
- Task 5: Model Training
- Task 6: Model Evaluation (Accuracy, Precision, Recall, F1, ROC-AUC)

---

## Models Used
| Model | Description |
|-------|-------------|
| Logistic Regression | Baseline binary classifier |
| Random Forest | Ensemble tree-based model |
| Gradient Boosting | Boosted ensemble model |

---

## Results
- Best Model: **Random Forest**
- Evaluation Metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Key churn drivers: tenure, MonthlyCharges, Contract type

---

## Dataset
Telco Customer Churn Dataset — 7,043 rows, 21 features  
Target variable: `Churn` (Yes / No)

---

## Tech Stack
Python | Pandas | NumPy | Scikit-learn | Matplotlib | Seaborn

---

## Files
| File | Description |
|------|-------------|
| `churn_cells.py` | Main analysis code (all 6 tasks) |
| `Telco_Customer_Churn_Dataset___1_.csv` | Dataset |
| `feature_importance.png` | Top 15 features chart |
| `roc_curve_comparison.png` | ROC-AUC comparison chart |
| `confusion_matrix.png` | Confusion matrix heatmap |

---

*SaiKet Systems Internship — Machine Learning Track*  
#saiketsystems #saiket #saiketsys
