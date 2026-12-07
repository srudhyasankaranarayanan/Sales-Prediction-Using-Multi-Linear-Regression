# Multiple Linear Regression – Sales Prediction

## Project Overview

This project implements **Multiple Linear Regression** using Python and Scikit-learn to predict product sales using multiple independent variables.

The project uses the Sample Superstore dataset and demonstrates the complete machine learning workflow, from data exploration and preprocessing to model training, prediction, evaluation, and visualization.

## Objective

To understand and implement Multiple Linear Regression by analyzing how different input features relate to product sales.

## Dataset

**Dataset:** Sample Superstore

- Total records: 9,994
- Total columns: 21
- Target variable: Sales
- Input features in the revised model:
  - Quantity
  - Discount

The dataset contains sales, product, customer, quantity, discount, and profit information.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Machine Learning Algorithm

**Multiple Linear Regression**

Multiple Linear Regression is a supervised machine learning algorithm that predicts a numerical target variable using two or more independent variables.

General equation:

`Y = b0 + b1X1 + b2X2 + ... + bnXn`

For this project:

- X1 = Quantity
- X2 = Discount
- Y = Sales

## Project Workflow

1. Import required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset using Pandas.
4. Inspect column names, data types, and statistical summaries.
5. Check for missing values.
6. Select independent and dependent variables.
7. Split the dataset into training and testing sets.
8. Create a Linear Regression model.
9. Train the model using the training dataset.
10. Generate sales predictions.
11. Compare actual and predicted values.
12. Evaluate the model using MSE and R-squared.
13. Visualize actual versus predicted sales.

## Model Evaluation

The project uses the following evaluation metrics:

**Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted values. A lower value is generally better.

**R-squared (R²)**

Measures how well the model explains the variation in the target variable. A value closer to 1 generally indicates a better fit.

The final evaluation results should be updated after running the revised model.

## Project Structure

```text
Multiple-Linear-Regression/
│
├── multi_linear_regression.ipynb
├── Sample - Superstore.csv
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Multiple-Linear-Regression
```

3. Install the required libraries:

```bash
pip install pandas scikit-learn matplotlib jupyter
```

4. Keep `Sample - Superstore.csv` in the project folder.

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `multi_linear_regression.ipynb` and run the cells in order.

## Key Learnings

- Understanding Simple Linear Regression and Multiple Linear Regression.
- Selecting independent and dependent variables.
- Exploring and understanding datasets using Pandas.
- Splitting data into training and testing sets.
- Training a machine learning model using Scikit-learn.
- Understanding coefficients and intercepts.
- Making predictions using a trained model.
- Evaluating regression models using MSE and R².
- Visualizing actual and predicted values using Matplotlib.
- Understanding data leakage and feature selection.

## Conclusion

This project provided practical experience in implementing Multiple Linear Regression using Python. It helped develop an understanding of the machine learning workflow, model training, prediction, evaluation, and visualization.

This project is part of my hands-on learning journey in Machine Learning and Data Science.

## Author

**Srudhya Sankaranarayanan**
