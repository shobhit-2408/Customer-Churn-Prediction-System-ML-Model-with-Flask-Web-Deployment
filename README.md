📊 Customer Churn Prediction System using Machine Learning & Flask

A production-ready Machine Learning + Web App project that predicts whether a telecom customer is likely to churn using a trained ML model deployed through a Flask interface.

🚀 Project Overview

Customer churn prediction helps businesses identify customers who are likely to leave their service so they can take preventive action.

This project builds an end-to-end ML pipeline:

Data preprocessing

Exploratory Data Analysis

Model training & comparison

Class imbalance handling

Model selection

Model deployment via Flask UI

## Web App Preview-Input
![UI Screenshot](Images/UI-Input.png)

## Web App Preview-Output
![UI Screenshot](Images/UI-Output.png)

## Project Architecture
![Architecture Preview](Images/System_Architecture.png)

🧠 Machine Learning Models Tested

Model	Accuracy
Decision Tree	0.78
Random Forest	0.79
Random Forest + SMOTEENN	0.94 (Final Model)
🏆 Final Model Selected

Random Forest Classifier + SMOTEENN Resampling

Why chosen?

Best performance on minority class

Balanced precision & recall

Highest overall accuracy

📈 Final Model Performance
Accuracy: 0.94

Class 0:
Precision: 0.93
Recall:    0.92
F1-score:  0.93

Class 1 (Churn):
Precision: 0.93
Recall:    0.94
F1-score:  0.93


Confusion Matrix:

[[504 43]
 [ 38 582]]

⚙️ Techniques Used

One-Hot Encoding

Feature Engineering (tenure groups)

Train-Test Split

SMOTEENN (Handling Class Imbalance)

Hyperparameter tuning

Model Serialization (Pickle)

📂 Project Structure
Customer Churn Prediction
│
├── Dataset/
│     └── Telecom_Customer_Dataset.xlsx
│
├── EDA & Model Building/
│     ├── Churn Analysis - EDA.ipynb
│     └── Churn Analysis - Model Building.ipynb
│
├── Model/
│     ├── app.py
│     ├── model.sav
│     └── model_columns.pkl
│
└── UI
      └── Churn Predictor UI.html

🧾 Features Used for Prediction
SeniorCitizen
MonthlyCharges
TotalCharges
gender_Female
gender_Male
Partner_No
Partner_Yes
Dependents_No
Dependents_Yes
PhoneService_No
PhoneService_Yes
MultipleLines_No
MultipleLines_No phone service
MultipleLines_Yes
InternetService_DSL
InternetService_Fiber optic
InternetService_No
OnlineSecurity_No
OnlineSecurity_No internet service
OnlineSecurity_Yes
OnlineBackup_No
OnlineBackup_No internet service
OnlineBackup_Yes
DeviceProtection_No
DeviceProtection_No internet service
DeviceProtection_Yes
TechSupport_No
TechSupport_No internet service
TechSupport_Yes
StreamingTV_No
StreamingTV_No internet service
StreamingTV_Yes
StreamingMovies_No
StreamingMovies_No internet service
StreamingMovies_Yes
Contract_Month-to-month
Contract_One year
Contract_Two year
PaperlessBilling_No
PaperlessBilling_Yes
PaymentMethod_Bank transfer (automatic)
PaymentMethod_Credit card (automatic)
PaymentMethod_Electronic check
PaymentMethod_Mailed check
tenure_group_1 - 12
tenure_group_13 - 24
tenure_group_25 - 36
tenure_group_37 - 48
tenure_group_49 - 60
tenure_group_61 - 72

🌐 Running the Web App
Step 1 — Install dependencies
pip install flask scikit-learn pandas numpy

Step 2 — Run Flask app
python app.py

Step 3 — Open browser
http://127.0.0.1:5000/

🛠 Tech Stack

Python

Scikit-learn

Pandas

NumPy

Flask

HTML/CSS UI

💡 Real-World Use Case

Telecom companies can use this system to:

Identify high-risk customers

Offer targeted retention campaigns

Reduce revenue loss

Improve customer satisfaction

📌 Key Learning Outcomes

Handling imbalanced datasets professionally

Choosing model based on business metrics

Deploying ML models as web apps

Building full ML pipelines

👨‍💻 Author

Shobhit Sharma
Aspiring Data Scientist