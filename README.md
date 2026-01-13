# Boston Housing Price Prediction – End-to-End ML Pipeline

## Project Overview
This project implements a complete machine learning pipeline to predict house prices using the Boston Housing dataset. The workflow includes data loading, preprocessing, feature analysis, scaling, model training, evaluation, visualization, and interpretation of results.

The objective is to build an interpretable regression model and understand which features most strongly influence house prices.

---

## Dataset
The Boston Housing dataset contains information about housing characteristics and neighborhood attributes.

Target variable:
- PRICE – Median value of owner-occupied homes in $1000s.

Key features include:
- CRIM – Crime rate
- RM – Average number of rooms
- NOX – Pollution level
- TAX – Property tax rate
- PTRATIO – Pupil-teacher ratio
- LSTAT – Lower income population percentage
- DIS – Distance to employment centers
- RAD – Highway accessibility
- AGE – Building age
- CHAS – River proximity indicator

---

## Tools and Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Machine Learning Workflow

### 1. Data Collection
- Load dataset from sklearn or external source.
- Separate features and target variable.

### 2. Data Preprocessing
- Check for missing values and perform imputation if required.
- Encode categorical variables if present.
- Validate dataset integrity.

### 3. Feature Analysis
- Compute correlation with target variable.
- Visualize correlation matrix using heatmap.
- Identify influential features.

### 4. Train-Test Split and Scaling
- Split data into training and testing sets (80/20).
- Standardize features using StandardScaler.

### 5. Model Training
- Train Linear Regression model.
- Extract model coefficients and intercept.

### 6. Prediction and Evaluation
- Generate predictions on training and test data.
- Evaluate using:
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - Mean Absolute Error (MAE)
  - R² Score

### 7. Visualization
- Correlation heatmap
- Actual vs Predicted price plot
- Residual analysis plot
- Feature importance plot

### 8. Interpretation
- Analyze important features affecting house prices.
- Summarize model accuracy and predictive strength.

---

## How to Run
1. Clone the repository.
2. Install dependencies:
pip install numpy pandas scikit-learn matplotlib seaborn

3. Run the Python script or Jupyter Notebook.

---

## Results
- Achieved strong predictive performance on test data.
- Identified key features influencing house prices.
- Visualized model behavior and residual patterns.

---

## Future Improvements
- Try regularized regression models (Ridge, Lasso).
- Feature selection optimization.
- Hyperparameter tuning.
- Cross-validation.
- Deployment as a web application.

---

## Author
Manya Sondhi  
AI & ML Engineering Student  
