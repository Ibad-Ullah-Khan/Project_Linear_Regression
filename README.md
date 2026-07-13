# California Housing Price Prediction using Linear Regression

## Project Overview

This project demonstrates the complete machine learning workflow for predicting house prices using the California Housing dataset. The objective is to build a Linear Regression model, evaluate its performance using standard regression metrics, and visualize the relationship between actual and predicted house prices.

The project includes data preprocessing, handling missing values, categorical feature encoding, model training, prediction, evaluation, and visualization.

---

## Project Objectives

* Load and inspect the California Housing dataset.
* Perform data cleaning and preprocessing.
* Handle missing values.
* Encode categorical features using One-Hot Encoding.
* Split the dataset into training and testing sets.
* Train a Linear Regression model.
* Generate predictions on unseen data.
* Evaluate model performance using:

  * Root Mean Squared Error (RMSE)
  * Mean Absolute Error (MAE)
  * R² Score
* Visualize Actual vs Predicted house prices.

---

## Dataset

**Dataset:** California Housing Dataset

### Features

* Longitude
* Latitude
* Housing Median Age
* Total Rooms
* Total Bedrooms
* Population
* Households
* Median Income
* Ocean Proximity

### Target

* Median House Value

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## Machine Learning Workflow

1. Import Libraries
2. Data Loading
3. Data Inspection
4. Missing Value Handling
5. Feature and Target Separation
6. Train-Test Split
7. Feature Encoding (One-Hot Encoding)
8. Linear Regression Model Training
9. Prediction
10. Model Evaluation
11. Visualization
12. Result Interpretation

---

## Model Performance

| Metric   | Value     |
| -------- | --------- |
| RMSE     | 70,060.52 |
| MAE      | 50,670.74 |
| R² Score | 0.6254    |

### Interpretation

* The model explains approximately **62.54%** of the variation in house prices.
* The average prediction error is approximately **$50,671 (MAE)**.
* RMSE of **$70,060** indicates that some larger prediction errors exist, but overall the model performs reasonably well for a baseline Linear Regression model.

---

## Visualization

The project includes a scatter plot comparing actual house prices with predicted house prices. A diagonal reference line is included to help visualize how closely the predictions match the actual values.

---

## Project Structure

```
Linear_Regression_California_Housing/
│
├── data/
│   └── housing.csv
│
├── notebook/
│   └── Linear_Regression_Project.ipynb
│
├── images/
│   └── predicted_vs_actual.png
│
├── requirements.txt
│
└── README.md
```

---

## Future Improvements

* Apply feature scaling where appropriate.
* Experiment with advanced regression models such as Decision Tree Regressor, Random Forest Regressor, and Gradient Boosting.
* Perform hyperparameter tuning.
* Apply cross-validation for more robust model evaluation.

---

## Author

**Ibad Ullah Khan**

Bachelor of Science in Computer Science (Artificial Intelligence)

Passionate about Machine Learning, Data Science, and Artificial Intelligence.
