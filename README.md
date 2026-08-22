\# 🏠 Housing Price Prediction — End-to-End Machine Learning



An end-to-end machine learning project for predicting housing prices using regression models, preprocessing pipelines, hyperparameter tuning, and model evaluation.



\## 📌 Project Overview



This project demonstrates a complete supervised machine learning workflow for housing price prediction.



The workflow includes:



\- Exploratory Data Analysis (EDA)

\- Train/test splitting

\- Stratified sampling

\- Data preprocessing

\- Feature scaling and transformation

\- Regression model comparison

\- Random Forest hyperparameter tuning with GridSearchCV

\- Final test-set evaluation

\- Feature importance analysis

\- Error analysis

\- Residual analysis



The final model is a tuned \*\*Random Forest Regressor\*\*.



\---



\## 🎯 Objective



The objective is to develop a regression model capable of predicting the target housing value from the available housing-related features and to evaluate the model using multiple regression metrics.



\---



\## 🤖 Models Evaluated



The project compares the following regression approaches:



| Model | Purpose |

|---|---|

| Linear Regression | Baseline regression model |

| Decision Tree Regressor | Non-linear tree-based model |

| Random Forest Regressor | Ensemble model |

| Tuned Random Forest | Final optimized model |



\---



\## 🏆 Final Model Performance



After hyperparameter tuning using `GridSearchCV`, the tuned Random Forest achieved the following results on the held-out test set:



| Metric | Score |

|---|---:|

| \*\*MAE\*\* | \*\*2.076\*\* |

| \*\*RMSE\*\* | \*\*2.938\*\* |

| \*\*R²\*\* | \*\*0.878\*\* |



An R² of 0.878 means that the model explains approximately 87.8% of the variance in the target variable on this test set.



\### Final Hyperparameters



```text

n\\\_estimators = 200

max\\\_depth = 10

max\\\_features = 1.0

min\\\_samples\\\_split = 2

random\\\_state = 42


