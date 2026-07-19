# E-Commerce Sales Forecasting with Linear Models

## Project Overview

E-Commerce Sales Forecasting with Linear Models is a data analytics project that predicts future sales using historical transaction data from multiple retail branches. The project applies feature engineering techniques to extract meaningful information from dates, such as day, month, season, and holiday indicators, and uses Linear Regression to forecast sales for the upcoming business quarter.

## Objectives

* Analyze historical daily sales transaction data.
* Extract time-based features from sales records.
* Identify seasonal and holiday effects on sales performance.
* Build a Linear Regression model for sales prediction.
* Forecast regional sales targets for the next business quarter.
* Support business decision-making through predictive analytics.

## Technologies Used

* **Programming Language:** R
* **Libraries:** data.table, ggplot2, dplyr, caret, lubridate
* **Machine Learning Model:** Linear Regression
* **Data Analysis:** Statistical and Predictive Analytics

## Dataset Description

The dataset contains historical daily sales transactions from multiple retail branches.

### Attributes

| Column Name | Description              |
| ----------- | ------------------------ |
| Date        | Transaction date         |
| BranchID    | Unique branch identifier |
| Region      | Sales region             |
| SalesAmount | Total sales value        |
| DayOfWeek   | Day of the week          |
| Month       | Month number             |
| Season      | Seasonal category        |
| Holiday     | Holiday indicator (0/1)  |

## Methodology

### 1. Data Collection

Historical sales transaction records are collected from various retail branches.

### 2. Data Preprocessing

* Handle missing values.
* Remove duplicate records.
* Convert date fields into proper format.
* Prepare data for analysis.

### 3. Feature Engineering

The following features are extracted:

* Day of Week
* Month
* Quarter
* Season
* Holiday Indicator
* Weekend Indicator

### 4. Model Development

A Linear Regression model is trained using historical sales data and engineered features.

### 5. Model Evaluation

Performance is measured using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R-Squared (R²)

### 6. Sales Forecasting

The trained model predicts future sales values and estimates sales targets for the next business quarter.

## Project Workflow

1. Load Dataset
2. Clean and Prepare Data
3. Extract Features
4. Train Linear Regression Model
5. Evaluate Model Performance
6. Generate Sales Forecasts
7. Visualize Results
8. Produce Business Insights

## Expected Outcomes

* Accurate sales predictions for upcoming periods.
* Better inventory and resource planning.
* Identification of seasonal sales trends.
* Improved regional sales target setting.
* Data-driven business decision-making.
* 
<img width="704" height="470" alt="image" src="https://github.com/user-attachments/assets/32514fe5-fc63-419c-b7ca-33eae0c13696" />
<img width="704" height="470" alt="image" src="https://github.com/user-attachments/assets/40e4e5a3-3def-44e9-9fb9-a5f98d80175a" />
<img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/f171da35-5e45-4650-891b-d8c254b5dd27" />



## Key Features

* Automated feature extraction from dates.
* Seasonal and holiday impact analysis.
* Sales trend visualization.
* Forecast generation for future quarters.
* Easy-to-understand Linear Regression implementation.

## Future Enhancements

* Implement Multiple Linear Regression.
* Compare with Random Forest and XGBoost models.
* Integrate real-time sales data.
* Build an interactive dashboard using Shiny.
* Add advanced forecasting techniques such as ARIMA and Prophet.

## Conclusion

This project demonstrates how Linear Regression can be used to forecast e-commerce sales using historical transaction data. By leveraging time-based feature engineering and predictive analytics, organizations can make informed decisions regarding sales targets, inventory management, and strategic planning.

## Author

**D. Pradeepa**
