# Heart-Stroke-Prediction-System
Built a machine learning model to predict heart stroke risk using 5000+ patient records. Performed data preprocessing, feature engineering, and compared multiple algorithms (Logistic Regression, KNN, Random Forest), achieving ~82% accuracy. Deployed the model using Streamlit for real-time prediction.
📌 Overview
This project focuses on building a machine learning model to predict the risk of heart stroke based on patient health data. The goal was to understand how different health factors contribute to stroke risk and to develop a system that can assist in early prediction.

🎯 Objective
Predict whether a patient is at risk of stroke
Compare multiple machine learning models
Identify key health indicators affecting stroke risk
Build an interactive application for real-time predictions
📊 Dataset
Healthcare dataset containing 5000+ patient records
Features include: age, gender, BMI, glucose level, hypertension, heart disease, and lifestyle-related attributes
Target variable: Stroke (0 = No, 1 = Yes)
⚙️ Project Workflow
1️⃣ Data Preprocessing
Handled missing values in BMI and other fields
Removed or treated outliers
Applied feature scaling where required
Encoded categorical variables for model compatibility
2️⃣ Exploratory Data Analysis (EDA)
Analyzed distribution of key features like age and glucose levels
Identified correlations between health conditions and stroke occurrence
Visualized patterns using Matplotlib and Seaborn
3️⃣ Model Building
Implemented and compared multiple supervised learning algorithms:
Logistic Regression
K-Nearest Neighbors (KNN)
Random Forest

4️⃣ Model Evaluation
Used train-test split for validation
Evaluated models using:
Accuracy
Confusion Matrix
Classification Report
👉 Best Model Accuracy: ~82%

5️⃣ Deployment (Streamlit App)
Integrated the trained model into a Streamlit web application
Built a simple UI to take user input (age, glucose level, BMI, etc.)
Enabled real-time stroke risk prediction
📈 Key Insights
Age and glucose level were strong indicators of stroke risk
Patients with hypertension showed higher probability of stroke
Feature importance helped in understanding critical health factors
🛠️ Tech Stack
Programming: Python
Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
Deployment: Streamlit
Environment: Jupyter Notebook
