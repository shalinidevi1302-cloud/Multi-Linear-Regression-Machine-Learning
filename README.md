Multiple Linear Regression: Sales Prediction

Predicts Sales from Quantity, Discount and Profit using the Superstore dataset.

Files
multiple_linear_regression.ipynb: the code
Sample - Superstore.csv: the data (9,994 rows, 21 columns)
Requirements
Python 3
VS Code with the Python and Jupyter extensions
Libraries: pip install pandas scikit-learn matplotlib
How to run
Keep the notebook and CSV in the same folder.
Open the notebook in VS Code.
Click Select Kernel and choose your Python.
Click Run All.
Steps
Load the data and check for missing values.
Select the independent variables (X) and dependent variable (y).
Split into 80% training and 20% testing data.
Train the LinearRegression model.
Predict and compare with actual sales.
Evaluate with MSE and R-squared, then plot.
Results
Item	Value (approx.)
Intercept	-18.10
Quantity coefficient	41.55
Discount coefficient	249.57
Profit coefficient	1.56
Mean Squared Error	680377
R-squared	-0.15
Limitations

The negative R-squared means the model does worse on the test data than predicting the average sales. Profit is also known only after a sale, so this model is not suited to real forecasting.
