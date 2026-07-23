# Salary Prediction using Polynomial Regression

**Author:** Aditya Shukla

**Registration Number:** 23BAI10155

**Application Number:** IN26011099

**Batch Number:** 1(A)

**Email ID:** aditya.23bai10155@vitbhopal.ac.in

## Objective
The objective of this project is to build a Polynomial Regression model to predict employee salaries based on position level, given that the relationship between the two is non-linear.

## Dataset Link
- [Kaggle: Position Salaries Dataset](https://www.kaggle.com/datasets/akram24/position-salaries)

## Libraries Used
- `pandas`
- `numpy`
- `matplotlib`
- `scikit-learn`

## Methodology
1. **Data Understanding**: Loaded the dataset and identified `Level` as the input feature and `Salary` as the target variable. Inspected structure and summary statistics using `.info()` and `.describe()`.
2. **Data Preprocessing**:
   - Checked for missing values (none found).
   - Selected `Level` as the feature (X) and `Salary` as the target (y).
   - Split the dataset into 80% training and 20% testing using `train_test_split`.
3. **Model Development**:
   - Transformed `Level` into polynomial features of degree 3 using `PolynomialFeatures`.
   - Trained a `LinearRegression` model on the transformed features (Polynomial Regression).
   - Generated salary predictions on the test set.
4. **Model Evaluation**: Evaluated the model using MAE, MSE, and R2 Score, and visualized the fit with a scatter plot of actual salaries against the polynomial regression curve.

## Results
- **MAE:** 70,635.25
- **MSE:** 6,263,853,282.86
- **R2 Score:** 0.8763

## Conclusion
Polynomial Regression of degree 3 was able to capture the sharp, non-linear rise in salary at senior position levels, something a straight-line model cannot represent. Linear Regression assumes a constant rate of change between input and output, while Polynomial Regression fits curved features (Level², Level³, etc.) while remaining linear in its coefficients, keeping it easy to train and interpret. The main advantage of Polynomial Regression here is its ability to bend to match the steep salary jump at senior roles, giving more realistic predictions across both junior and senior positions. A key limitation of this evaluation is the dataset's small size (only 10 rows, leaving just 2 points for testing), which makes the reported metrics somewhat sensitive to individual data points.
