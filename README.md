Sri Lanka Road Accident Severity Prediction
Project Overview-

This project predicts the severity of road accidents in Sri Lanka (Fatal, Major, Minor) using machine learning.
It includes data cleaning, feature engineering, exploratory data analysis (EDA), and model comparison using Random Forest, Decision Tree, and Logistic Regression.

Objective: Build models to predict accident severity and identify key contributing factors like road type, weather, and time of day.

Dataset-
Source: Sri Lanka Road Accidents Dataset
Features (after preprocessing):
 Road_Type, Vehicle_Type, District, Weather (one-hot encoded)
 Hour, Month, DayOfWeek
 Target: Severity (0 = Fatal, 1 = Major, 2 = Minor)

Methodology-
Data Cleaning: Handle missing values, remove duplicates, extract time features.
Feature Engineering: Encode categorical features, create numerical time-based features.
Exploratory Data Analysis (EDA):
 Severity distribution
 Accidents by hour, month, and day of week
 Road type vs severity
Model Training & Evaluation:
 Random Forest, Decision Tree, Logistic Regression
 Metrics: Accuracy, Classification Report, Confusion Matrix, Cross-Validation
Feature Importance: Identify top contributing factors to accident severity.

How to Use-
Clone the repository:
git clone https://github.com/AnuradaMishel/sri-lanka-road-accident-severity-prediction.git

Navigate to the folder:
cd sri-lanka-road-accident-severity-prediction

Install dependencies:
pip install -r requirements.txt

Alternatively, install manually:
pip install pandas numpy matplotlib seaborn scikit-learn

Open the Jupyter Notebook:
jupyter notebook

Run the notebook to see the data analysis, model training, and evaluation.

Results-
Random Forest: Best performance overall (Accuracy ~61%)
Decision Tree: Moderate performance (~51%)
Logistic Regression: Lower accuracy (~41%)
Time-based features (Hour, Month, DayOfWeek) were the most predictive.
Class imbalance affected Minor and Fatal accident predictions.

Discussion-
Random Forest captures nonlinear relationships, giving the best performance.
Class-weight balancing was used due to dataset imbalance.
Lower accuracy is expected in real-world accident datasets due to variability and noise.
This project demonstrates predictive modeling and feature analysis for real-world accident data.
