🌐 Live Application: customer-churn-prediction-bina.streamlit.app

🚀 Project Overview
Customer retention is vital for maximizing Customer Lifetime Value (CLV) and boosting profitability. This project implements a full data science workflow—from exploratory data analysis and handling class imbalance to model deployment.

The resulting interactive web app allows stakeholders, account managers, and customer support representatives to input a customer’s profile information and immediately obtain a churn risk assessment. It eliminates the ambiguity of raw probabilities by bucketing individuals into distinct risk tiers alongside real-time strategic recommendations.

🛠️ Tech Stack & Architecture
Frontend UI: Streamlit (For a clean, responsive, multi-column web layout)

Machine Learning Framework: Scikit-learn, XGBoost

Data Engineering & Imbalance Handling: Pandas, NumPy, SMOTE (Synthetic Minority Over-sampling Technique)

Interactive Visualizations: Plotly Graph Objects (Real-time dynamic probability charting), Matplotlib, Seaborn

Model Serialization: Joblib (For saving trained models and label encoders)

📉 Data & Modeling Workflow
Dataset: Trained using the industry-standard Telco Customer Churn dataset containing records for 7,043 customers across 19 feature attributes.

Handling Class Imbalance: The initial training dataset exhibited a severe class imbalance ratio of 2.77:1 (Non-churners vs. Churners). To avoid a biased model, SMOTE was applied during data preprocessing to synthetically generate a balanced training distribution.

Model Selection: An XGBoost Classifier was selected for its superior capability with tabular data and complex feature interactions.

Performance Metrics: - Training Accuracy: ~82.7%

Test Accuracy: ~76.8% (~77%)

💡 Key Application Features
Granular Feature Inputs: Captures comprehensive user inputs divided neatly into three descriptive categories:

Demographics: Gender, Senior Citizen status, Partner, and Dependents.

Services: Phone lines, Internet type (DSL/Fiber Optic), Online Security, Online Backup, Device Protection, Tech Support, and Movie/TV streaming subscriptions.

Account Terms: Tenure slider (0-72 months), Contract duration (Month-to-month, 1 Year, 2 Year), Billing choices, Payment methods, and custom numeric fields for Monthly and Total charges.

Real-Time Risk Categorization: Computes and categorizes churn risks on the fly based on prediction confidence:

🔴 High Risk: Churn Probability > 70%

🟡 Medium Risk: Churn Probability between 40% and 70%

🟢 Low Risk: Churn Probability < 40%

Dynamic Probability Visualizations: Renders side-by-side interactive Plotly bar graphs comparing active probabilities of staying vs. churning.

Prescriptive Prescriptions: Automatically triggers tailored corporate mitigation tactics based on the final prediction:

For high risk profiles: Prompts targeted retention incentives, contract extension options, or priority customer support tiers.

For low risk profiles: Recommends routine survey campaigns, loyalty benefit structures, and continuous up-selling opportunities.

📈 Top Features Influencing Churn
The XGBoost model highlights the following features as primary drivers for predicting whether a customer stays or leaves:

Contract Type: (Month-to-month contracts demonstrate substantially higher churn vulnerabilities)

Tenure Duration: (Longer relationship durations drastically lower churn risks)

Monthly Charges: (Higher monthly expense metrics drive customer migration)

Internet Service: (Fiber optic connections reflect higher churn correlations if unsupported by auxiliary security services)

Payment Method: (Electronic checks correlate with a higher tendency to churn compared to automated bank transfers or credit cards)
