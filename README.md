# Decision-Tree-Regression-on-the-Diamonds-dataset
Built a Decision Tree Regression model to predict diamond prices using the Seaborn Diamonds dataset. Performed EDA, data cleaning, one-hot encoding, model training, evaluation (MAE, RMSE, R²), feature importance analysis, decision tree visualization, residual analysis, and hyperparameter tuning to reduce overfitting.


Project Summary

Project Title: Diamond Price Prediction using Decision Tree Regression

Objective

The objective of this project was to build a Decision Tree Regression model to predict the price of diamonds based on their physical characteristics and quality attributes, such as carat, cut, color, clarity, depth, table, and dimensions.

Data Understanding
Loaded the Diamonds dataset from Seaborn.
The dataset initially contained 53,940 observations and 10 features.
Performed Exploratory Data Analysis (EDA) to understand the dataset structure, data types, summary statistics, missing values, and duplicate records.
Found no missing values.
Removed 146 duplicate rows to improve data quality.

Interpretation:

The dataset was clean with no missing values, requiring only duplicate removal before model training.

Data Preprocessing

Since the Decision Tree algorithm only accepts numerical data:

Identified the categorical variables:
cut
color
clarity
Applied One-Hot Encoding to convert these categorical features into numerical format.

Next,

Separated the dataset into:
Features (X) – predictor variables
Target (y) – diamond price

Finally,

Split the dataset into:
80% Training Data
20% Testing Data

using

train_test_split(test_size=0.2, random_state=42)
Model Building

A Decision Tree Regressor was trained using the training dataset.

The model learned a series of decision rules that split the data based on feature values to minimize prediction error.

Unlike Linear Regression, the Decision Tree captures non-linear relationships between the features and the target variable.

Model Performance

The initial model produced the following evaluation metrics:

Metric	Value
MAE	353.99
MSE	512,334.58
RMSE	715.78
R² Score	0.9664
Interpretation
The model's predictions differed from the actual diamond prices by approximately 354 price units on average.
The RMSE of approximately 716 indicates relatively low prediction error considering the wide range of diamond prices.
The R² score of 96.64% indicates that the model explains almost all of the variation in diamond prices.

Overall, the model achieved excellent predictive performance.

Overfitting Analysis

Training Performance

R² = 0.999997

Testing Performance

R² = 0.966387
Interpretation

The training score was almost 100%, while the testing score was slightly lower.

This indicates that the Decision Tree learned the training data almost perfectly and exhibited overfitting.

Although the testing accuracy remained high, the difference between the training and testing scores suggested that the model was more complex than necessary.

Prediction Analysis

A comparison table containing

Actual Price
Predicted Price
Residual
Absolute Error

was created to evaluate individual predictions.

The model predicted most diamond prices very accurately, while a few observations showed larger prediction errors.

Actual vs Predicted Plot

The scatter plot showed that most observations were located very close to the 45-degree reference line.

Interpretation

This indicates that the predicted prices closely matched the actual prices, confirming the model's high predictive accuracy.

Residual Analysis

Residuals were calculated as

Residual = Actual Price − Predicted Price

The residual plot showed that the errors were distributed around the zero line without a strong systematic pattern.

Interpretation

This suggests that the model's prediction errors were generally random rather than consistently overestimating or underestimating prices.

Feature Importance

The feature importance analysis showed that carat was by far the most influential feature in predicting diamond prices.

Other variables such as the physical dimensions (x, y, z) and encoded quality attributes also contributed to the predictions but had lower importance.

Interpretation

The model identified carat as the primary driver of diamond price, which aligns with real-world expectations.

Decision Tree Visualization

The tree visualization illustrated how the model makes predictions through a sequence of decision rules.

The root node split the data using carat, confirming that it was the most informative feature.

Each subsequent split reduced the prediction error and grouped diamonds with similar prices.

Hyperparameter Tuning

To reduce overfitting, the following hyperparameters were tuned:

max_depth
min_samples_split
min_samples_leaf

After tuning:

Dataset	R²
Training	0.9684
Testing	0.9652
Interpretation

Although the testing R² score decreased slightly, the gap between the training and testing scores became much smaller.

This indicates that the tuned model generalized better and was less likely to memorize the training data.

The tuned model is therefore more reliable for predicting prices of unseen diamonds.

Overall Conclusion

The Decision Tree Regression model successfully predicted diamond prices with high accuracy.

The project demonstrated the complete machine learning workflow, including:

Data loading
Exploratory Data Analysis
Data cleaning
Categorical variable encoding
Feature selection
Train-test splitting
Model training
Performance evaluation
Prediction analysis
Residual analysis
Feature importance analysis
Decision tree visualization
Hyperparameter tuning

The initial model achieved excellent predictive accuracy but showed signs of overfitting. Hyperparameter tuning reduced the model's complexity, resulting in a more balanced model that generalized better to unseen data while maintaining strong predictive performance.

Key Takeaways
Decision Trees can model complex, non-linear relationships between features and the target.
Carat was the most important factor influencing diamond prices.
One-Hot Encoding allowed categorical variables to be used by the model.
Residual analysis confirmed that prediction errors were generally random.
Hyperparameter tuning reduced overfitting and improved the model's generalization ability.
The final model provides accurate, interpretable, and reliable predictions, making it suitable for practical regression tasks.

