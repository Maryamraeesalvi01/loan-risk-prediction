Loan Risk Prediction using Logistic Regression
📌 Project Overview

This project predicts whether a borrower is likely to default on a loan using a Logistic Regression model. The objective is to support data-driven lending decisions by identifying high-risk applicants while considering the business cost of missed defaults.

The project follows an end-to-end machine learning workflow, including data exploration, preprocessing, model development, threshold tuning, and performance evaluation.


🎯 Business Problem

Financial institutions must identify borrowers who are likely to default before approving loans.

A missed defaulter can lead to significant financial losses, making it more important to maximize the detection of risky borrowers than to simply maximize overall accuracy.

This project demonstrates how adjusting the decision threshold can improve recall for the default class, reflecting a practical business-oriented approach to credit risk prediction.

📊 Dataset

- **Source:** Kaggle Loan Default Dataset
- **Total Records:** 255,347
- **Target Variable:** `Default`
  - 0 → No Default
  - 1 → Default

> Note: The dataset is not included in this repository. Download it from Kaggle and place it inside the `data/` folder.

---

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Plotly
- Matplotlib
- Jupyter Notebook

---

 📂 Project Structure

```
loan-risk-prediction/
│
├── data/
│
├── notebooks/
│   └── 01_data_loading_and_eda.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

⚙️ Machine Learning Workflow

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Train-Test Split
- Feature Scaling
- Logistic Regression Model
- Threshold Tuning
- Model Evaluation
- ROC Curve Analysis

---

 📈 Results

 Model

- Logistic Regression

 Performance

- ROC-AUC Score: 0.74

Business Insight

Instead of relying solely on accuracy, the model was evaluated using recall and ROC-AUC due to the imbalanced nature of the dataset.

Threshold tuning was performed to increase the model's ability to identify potential defaulters, demonstrating the trade-off between recall and precision in financial risk prediction.

📊 Visualizations

The project includes:

- Loan Default Distribution
- Confusion Matrix
- ROC Curve
- Recall vs Threshold Analysis

🚀 Future Improvements

- Feature Engineering
- Hyperparameter Tuning
- Random Forest & XGBoost Comparison
- SHAP Explainability
- Streamlit Deployment

👩‍💻 Author

Maryam Raees Alvi

Software Engineer | Machine Learning Engineer

GitHub: https://github.com/Maryamraeesalvi01

LinkedIn: https://www.linkedin.com/in/maryamraeesalvi/

---

## ⭐ If you found this project helpful, consider giving it a star.
