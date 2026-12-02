# Flight Price Prediction

**Project ID:** PRCP-1025  
**Project type:** Machine Learning – Regression

## Project Overview

This project analyzes historical flight ticket prices and develops machine learning models to estimate fares in Indian rupees based on airline, source, destination, journey date, departure and arrival times, duration, and number of stops.

## Objectives

- Perform exploratory data analysis and data cleaning.
- Extract useful numerical features from flight details.
- Train and evaluate three regression models.
- Compare model performance and recommend the best-performing candidate.
- Save the trained model for reuse.

## Dataset

The dataset is `Flight_Fare.xlsx`. It contains 10,683 records and 11 columns. After removing 220 duplicate records, 10,463 records remain. Missing values in Route and Total_Stops are filled using the mode.

| Column | Description |
| --- | --- |
| Airline | Airline or service category |
| Date_of_Journey | Journey date |
| Source | Departure city |
| Destination | Arrival city |
| Route | Flight route |
| Dep_Time | Departure time |
| Arrival_Time | Arrival time |
| Duration | Journey duration |
| Total_Stops | Number of stops |
| Additional_Info | Additional flight information |
| Price | Ticket price in INR (target variable) |

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Openpyxl, Joblib, Jupyter Notebook and Google Colab.

## Project Workflow

1. Import libraries and load the dataset.
2. Explore fare distributions and average prices by airline, source and destination.
3. Remove duplicates and handle missing values.
4. Extract journey day and month, departure and arrival hours and minutes, duration in minutes, and numeric stop counts.
5. Exclude original date/time/duration columns, Route and Additional_Info from the model inputs.
6. Split the data into 80% training and 20% testing sets.
7. Apply One-Hot Encoding and Standard Scaling through independent model pipelines.
8. Train Linear Regression, Decision Tree and Random Forest regressors.
9. Evaluate models using MAE, RMSE and R².
10. Demonstrate a sample prediction and save the best model.

## Model Performance

Results from the executed outputs of the final corrected notebook:

| Model | MAE (INR) | RMSE (INR) | R² Score |
| --- | ---: | ---: | ---: |
| Linear Regression | 1957.16 | 2881.82 | 0.6020 |
| Decision Tree | 1441.25 | 2565.53 | 0.6845 |
| Random Forest | 1197.76 | 1996.32 | 0.8090 |

**Recommended model: Random Forest Regressor.** It achieved the lowest MAE and RMSE and highest R² among the tested models. It explains approximately 80.90% of the price variation in the test set; this is not classification accuracy.

## Project Files

```text
Flight-Price-Prediction/
├── README.md
├── Flight_Fare.xlsx
├── PRCP-1025-FlightPricePrediction_Final.ipynb
└── flight_price_prediction_model.pkl
```

The PKL file is generated when the final notebook is executed.

## How to Run

### Google Colab

1. Open https://colab.research.google.com/.
2. Upload `PRCP-1025-FlightPricePrediction_Final.ipynb`.
3. Upload `Flight_Fare.xlsx` using the Files sidebar.
4. Select Runtime > Run all.
5. Review the graphs, evaluation results and sample prediction.
6. Download the newly generated `flight_price_prediction_model.pkl` if needed.

### Local Jupyter Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl joblib notebook
```

Place the dataset and notebook in the same folder, launch `jupyter notebook`, open the notebook and run all cells.

## Challenges and Solutions

- Missing values: mode imputation.
- Duplicate records: duplicate removal.
- Mixed date and time formats: numerical feature extraction.
- Mixed duration units: conversion to minutes.
- Categorical data: One-Hot Encoding.
- Model selection: comparison using regression evaluation metrics.

## Limitations and Future Scope

The model estimates historical fares and does not provide live ticket prices. Excluding Route and Additional_Info may discard useful information. The reported results are based on a single held-out split, and production readiness requires further validation. Future improvements include cross-validation, hyperparameter tuning, newer flight data and a user-friendly prediction application.

## Conclusion

Random Forest performed best in this experiment. The project demonstrates how data analysis, feature engineering and regression techniques can be combined to estimate flight ticket prices.
