# Insurance-claims-analytics-prediction
Insurance claims data analysis and cost prediction using Python, Pandas, Data Visualization

# Insurance Claims Analytics & Cost Prediction

 

## Project Overview

 

This project explores how Python, data analytics, and machine learning can be used to analyze insurance claims and predict claim costs.

 

Using a synthetic dataset of 1,000 automobile insurance claims, the project demonstrates data cleaning, exploratory data analysis, visualization, and predictive modeling.

 

The project was developed as part of my data science portfolio.

 

## Business Problem

 

Insurance companies manage large volumes of claims with varying costs and settlement durations.

 

Understanding claim cost patterns can help identify financial trends and opportunities for improved claims management.

 

This project investigates:

 

- Which claim types have the highest average costs?

- How does claim severity affect claim amounts?

- How do settlement times differ across claim types?

- Can machine learning predict insurance claim costs?

 

## Technologies Used

 

- Python

- Pandas

- NumPy

- Matplotlib

- Seaborn

- Scikit-learn

- Google Colab

- GitHub

 

## Dataset

 

The project uses 1,000 fictional insurance claims.

 

Dataset features include:

 

- Claim ID

- Incident Date

- Claim Type

- Claim Severity

- Claim Amount

- Deductible

- Claim Status

- Settlement Days

- State

 

All data is synthetic and does not contain actual customer information.

 

## Project Workflow

 

### 1. Data Exploration

- Imported the dataset using Pandas.

- Examined column names and data types.

- Reviewed descriptive statistics.

 

### 2. Data Cleaning

- Identified missing values.

- Investigated missing settlement durations.

- Removed records with invalid claim amounts.

- Checked for duplicate records.

 

### 3. Exploratory Data Analysis

- Analyzed claim costs.

- Compared open and closed claims.

- Examined average costs by claim type and severity.

- Investigated settlement durations.

 

### 4. Data Visualization

Created charts showing:

 

- Open versus closed claims

- Average claim costs by claim type

- Average costs by severity

- Claim amount distribution

- Average settlement duration by claim type

 

### 5. Machine Learning

Developed two regression models:

 

- Linear Regression

- Random Forest Regression

 

Models were evaluated using:

 

- Mean Absolute Error (MAE)

- Root Mean Squared Error (RMSE)

- R² Score

 

## Key Findings

 

The exploratory analysis suggested:

 

1. Liability claims had the highest average claim amounts.

2. Severe claims were associated with higher claim costs.

3. Claim amounts showed a right-skewed distribution.

4. Comprehensive claims appeared to have the longest average settlement durations.

 

These findings are based on synthetic data and should not be generalized to actual insurance operations.

 

## Business Recommendations

 

- Monitor high-cost claim categories.

- Analyze severe claims to understand cost patterns.

- Track settlement durations across claim types.

- Explore predictive analytics to support claim cost estimation.

 

## Project Limitations

 

- The dataset is synthetic.

- The models have not been validated on real insurance claims.

- Additional variables and testing would be required before practical implementation.

 

## How to Run the Project

 

1. Download the Jupyter Notebook from this repository.

2. Download the synthetic insurance claims CSV file.

3. Open the notebook in Google Colab.

4. Upload the CSV file to the Colab session.

5. Run the notebook cells in order.

 

## Author

 

**Khizar Hanif**

 

Aspiring Data Scientist | Insurance Claims Professional

 

Interested in applying data analytics and machine learning to solve business problems.
