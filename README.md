🧠 Customer Churn Prediction
📌 Overview

A machine learning project that predicts whether a customer will churn (leave) or stay.
Built using Random Forest, with preprocessing, model evaluation, and deployment-ready export via Joblib.

⚙️ Tech Stack

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Joblib

🧩 Workflow

Data Cleaning: Removed NaN and duplicates.

Feature Scaling: Used StandardScaler.

Model Training: RandomForestClassifier on train-test split.

Evaluation: Confusion Matrix & Precision-Recall curve.

Saving Model:

joblib.dump(final_model, "final_churn_model.joblib")

🚀 Usage
import joblib, pandas as pd

model = joblib.load("final_churn_model.joblib")
new_data = pd.read_csv("data/new_customers.csv")
print(model.predict(new_data))

📂 Structure

📦 Project_2_Internshala
 ┣ 📜 churn_model.ipynb
 ┣ 📜 best_model.joblib
 ┣ 📜 README.md
 ┗ 📜 data_2.csv

👨‍💻 Author

Abhijnana Sen
B.Tech ECE | BS in Data Science, IIT Madras