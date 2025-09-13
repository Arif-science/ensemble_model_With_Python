# ensemble_model_With_Python
ensemble_model_With_Python
 1. Import Libraries and load the data 

## 2. Pre Processing 

- Descriptive
- Drop unnecessary columns
- Target from categoric to numeric conversion
- Check Missing Values

## 3. Pre processing steps for individual Model

- Logistic Regression
- KNN
- Random Forest
- Xgboost
- Catboost

## 4. Declare output and inputs for all models

## 5. Train and evaluate function

## 6. Import default models and check results

- For Logistic Regression check univariate analysis, if there are variables which Test Gini is below 10% and gap between train and test is hisgher than 5% , then drop them and train model again.

## 7. Hyperparameter optimization for given models

- Combine all models default and optimized result
- For the best tree based model check feature importance and shapley value. Drop not important features and train model again.

## 8. Train Voting Classifier both hard and soft and check results

## 9. Train Stacking Classifier (passthrough=True) with best models and check results
