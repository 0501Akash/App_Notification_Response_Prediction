#  App Notification Response Prediction System

##  Project Overview
This project predicts whether a user will respond to an app notification using demographic and behavioral data. The model helps businesses target notifications effectively and improve user engagement.

##  Problem Statement
Modern applications send many push notifications, but not all users respond positively. Sending irrelevant notifications can annoy users and reduce retention. This project builds a machine learning model to predict user response and optimize notification targeting.

##  Dataset
The project uses a real-world marketing campaign dataset containing user demographics, purchase history, and engagement metrics.

##  Technologies Used
- Python
- Pandas
- Scikit-learn
- Logistic Regression
- Jupyter Notebook

##  Model Workflow
1. Data Cleaning and Feature Engineering
2. Handling Missing Values
3. Encoding Categorical Variables
4. Train-Test Split
5. Feature Scaling
6. Logistic Regression Model Training
7. Model Evaluation using Accuracy, Confusion Matrix, Precision, Recall, and F1-score

##  Results
- Accuracy: ~86.8%
- The model effectively identifies users likely to ignore notifications.
- Some responsive users are missed, indicating scope for further improvement.

## Business Impact
- Reduces spam notifications
- Improves marketing targeting
- Enhances user engagement and satisfaction

##  Future Improvements
- Handle class imbalance
- Tune classification threshold
- Try advanced models like Random Forest or XGBoost
