# Student Exam Score Prediction

A machine learning project to predict student exam scores (Math, Reading, Writing) based on demographic and academic factors.

## Dataset

Students Exam Scores Dataset from Kaggle
- 30,641 students
- Features: Gender, Ethnicity, Parental Education, Study Hours, Test Prep, etc.
- Target: Math Score, Reading Score, Writing Score

## Approach

1. Data Exploration
   - Loaded dataset and checked for missing values
   - Performed exploratory data analysis
   - Visualized score distributions and correlations

2. Data Preprocessing
   - Encoded categorical variables using One-Hot Encoding
   - Standardized numerical features using StandardScaler
   - Split data into 80% training and 20% testing sets
   - No balancing required as this is a regression task (predicting continuous values, not classes)

3. Model Selection
   - Linear Regression: Simple baseline model
   - Random Forest Regressor: Captures non-linear patterns and feature interactions
   - Used multi-output regression to predict all three scores simultaneously

4. Model Training
   - Trained both models on the training dataset
   - Evaluated using MAE, RMSE, and R² Score

5. Hyperparameter Tuning
   - Applied GridSearchCV to Random Forest
   - Optimized parameters: n_estimators, max_depth, min_samples_split, min_samples_leaf, max_features

6. Model Deployment
   - Saved best model using pickle
   - Created prediction function for new student data

## Model Performance

Before Tuning:
- MAE: 0.76
- RMSE: 0.94
- R²: 0.096

After Tuning:
- MAE: 0.69
- RMSE: 0.86
- R²: 0.256

Random Forest outperformed Linear Regression across all metrics.

## Challenges Faced

The main challenge was determining which score to predict since the dataset contained three separate scores (Math, Reading, Writing). Instead of training three separate models, I implemented multi-output regression to predict all three scores simultaneously. This approach is more efficient and captures the correlations between different subjects.

## Key Findings

1. Random Forest significantly outperforms Linear Regression for this dataset
2. Hyperparameter tuning improved model performance by 166% (R² increased from 0.096 to 0.256)
3. Multi-output regression successfully predicts all three scores at once
4. Important factors: Parental education, study hours, test preparation, and lunch type
5. Writing scores are slightly easier to predict than Math scores

## How to Use

Run the Jupyter notebook: Machine_learning_assignment.ipynb

To make predictions with the saved model:
- Load rf_tuned_model.pkl
- Prepare student data with all required features
- Get predictions for Math, Reading, and Writing scores

## Files

- student_exam_score_prediction.ipynb - Main notebook with all code
- rf_tuned_model.pkl - Saved trained model
- README.md - This file


## Future improvements

- Implement additional models (XGBoost, Gradient Boosting)
- Cross-validation for more robust evaluation
- Deploy as web application for real-time predictions



## testing cases understanding of features to inference

Input Features for Prediction

To make predictions, you need to provide 22 features:

Numerical Feature:
NrSiblings - Number of siblings the student has (example: 0, 1, 2, 3)

Demographic Features (0 or 1):
Gender_male - 1 if student is male, 0 if female
EthnicGroup_group B - 1 if ethnic group B, 0 otherwise
EthnicGroup_group C - 1 if ethnic group C, 0 otherwise
EthnicGroup_group D - 1 if ethnic group D, 0 otherwise
EthnicGroup_group E - 1 if ethnic group E, 0 otherwise
Note: If all ethnic groups are 0, student belongs to group A

Parental Education (0 or 1):
ParentEduc_bachelor's degree - 1 if parent has bachelor's degree, 0 otherwise
ParentEduc_high school - 1 if parent completed high school, 0 otherwise
ParentEduc_master's degree - 1 if parent has master's degree, 0 otherwise
ParentEduc_some college - 1 if parent attended some college, 0 otherwise
ParentEduc_some high school - 1 if parent attended some high school, 0 otherwise
Note: Only ONE should be 1, rest should be 0

Lifestyle Factors (0 or 1):
LunchType_standard - 1 if standard lunch, 0 if free/reduced lunch
TestPrep_none - 1 if did NOT complete test prep, 0 if completed
ParentMaritalStatus_married - 1 if parents married, 0 otherwise
ParentMaritalStatus_single - 1 if parent is single, 0 otherwise
ParentMaritalStatus_widowed - 1 if parent is widowed, 0 otherwise
Note: Only ONE should be 1, rest should be 0

Activity and Study Habits (0 or 1):
PracticeSport_regularly - 1 if practices sports regularly, 0 otherwise
PracticeSport_sometimes - 1 if practices sports sometimes, 0 otherwise
Note: If both are 0, student never practices sports
IsFirstChild_yes - 1 if first child, 0 otherwise
TransportMeans_school_bus - 1 if takes school bus, 0 otherwise
WklyStudyHours_< 5 - 1 if studies less than 5 hours per week, 0 otherwise
WklyStudyHours_> 10 - 1 if studies more than 10 hours per week, 0 otherwise
Note: If both are 0, student studies between 5-10 hours per week

Example:
A male student with 2 siblings, ethnic group C, parent has bachelor's degree, studies more than 10 hours per week:

NrSiblings: 2
Gender_male: 1
EthnicGroup_group B: 0
EthnicGroup_group C: 1
EthnicGroup_group D: 0
EthnicGroup_group E: 0
ParentEduc_bachelor's degree: 1
ParentEduc_high school: 0
ParentEduc_master's degree: 0
ParentEduc_some college: 0
ParentEduc_some high school: 0
LunchType_standard: 1
TestPrep_none: 0
ParentMaritalStatus_married: 1
ParentMaritalStatus_single: 0
ParentMaritalStatus_widowed: 0
PracticeSport_regularly: 1
PracticeSport_sometimes: 0
IsFirstChild_yes: 1
TransportMeans_school_bus: 1
WklyStudyHours_< 5: 0
WklyStudyHours_> 10: 1

Important:
All binary features must be 0 or 1
For categories like ethnicity or parent education, only ONE should be 1
NrSiblings will be automatically standardized
Feature order must match exactly as shown