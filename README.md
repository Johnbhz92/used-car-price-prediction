# 🚗 Used Car Price Prediction

Machine Learning project focused on predicting the market value of used vehicles using historical automobile listings data.

## Project Overview

Rusty Bargain, a used car sales service, is developing an application that allows customers to quickly estimate the market value of their vehicles.

The objective of this project is to build and compare multiple machine learning models capable of predicting vehicle prices while balancing:

- Prediction quality;
- Training time;
- Prediction speed.

## Business Problem

Customers want fast and reliable vehicle price estimates.

The company needs a model that provides accurate predictions without excessive computational costs.

## Dataset

The dataset contains historical used car advertisements, including technical specifications and vehicle characteristics.

### Features

- VehicleType
- RegistrationYear
- Gearbox
- Power
- Model
- Mileage
- RegistrationMonth
- FuelType
- Brand
- NotRepaired
- PostalCode

### Target

- `Price` (Euro)

## Project Workflow

1. Data loading and exploration;
2. Data cleaning and preprocessing;
3. Missing value treatment;
4. Categorical feature encoding;
5. Train-validation-test split;
6. Model training;
7. Hyperparameter tuning;
8. Performance and speed comparison;
9. Final model selection.

## Models Evaluated

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- LightGBM
- CatBoost *(if applicable)*
- XGBoost *(if applicable)*

## Evaluation Metric

The models were evaluated using:

- RMSE (Root Mean Squared Error)

In addition to accuracy, training and prediction times were considered.

## Results

Final selected model:

- Best Model: **XXX**
- Test RMSE: **XX.XX**
- Training Time: **XX seconds**
- Prediction Time: **XX seconds**

*(Replace with your actual results.)*

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- LightGBM
- Jupyter Notebook

## Repository Structure

```
used-car-price-prediction/
│
├── data/
│   └── car_data.csv
├── notebooks/
│   └── used_car_price_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/yourusername/used-car-price-prediction.git
cd used-car-price-prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

## Key Skills Demonstrated

- Regression Modeling
- Feature Engineering
- Hyperparameter Tuning
- Model Benchmarking
- Gradient Boosting
- Computational Performance Analysis
- Business-Oriented Machine Learning

## Conclusion

This project demonstrates how different machine learning approaches can be compared not only in terms of predictive accuracy but also considering operational efficiency, allowing businesses to select models that best balance performance and computational cost.