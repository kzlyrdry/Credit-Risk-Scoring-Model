# Credit-Risk-Scoring-Model
Logistic Regression model for consumer credit risk prediction.
## 💡 Project Overview: Consumer Credit Risk Scoring Model

This project implements an end-to-end Machine Learning pipeline to predict consumer credit default risk using the German Credit Data set. The primary goal is to provide a reliable scoring model for financial institutions to improve decision-making and minimize financial loss from defaults.

### 📊 Key Results and Performance

* **Algorithm:** Logistic Regression (A highly interpretable model, ideal for regulatory finance environments).
* **Discrimination Power:** The model achieved a strong **AUC-ROC Score of 0.7978**. This validates its high capability to distinguish between 'Good Risk' and 'Bad Risk' customers.
* **Feature Importance:** Coefficient analysis provided clear, actionable insights into risk drivers:
    * **Highest Risk Factor (Negative Coefficient):** `No_of_Credits_at_this_Bank` (Existing debt load is the strongest predictor of default).
    * **Strongest Mitigation Factor (Positive Coefficient):** `Account_Balance` (High liquidity is a key indicator of creditworthiness).

### 🛠️ Technologies & Methodology

* **Programming Language:** Python
* **Libraries:** Pandas, Scikit-learn, Matplotlib, Seaborn
* **Modeling:** Logistic Regression, One-Hot Encoding for categorical features.
* **Evaluation:** AUC-ROC analysis and Classification Report interpretation, focusing on **Recall (minimizing losses)** for the 'Bad Risk' class.
