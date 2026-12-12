# Bengaluru Ride Fare Prediction and Analysis

## Project Overview

This project focuses on analyzing ride-booking data from Bengaluru and developing machine learning models to predict ride fares.

The project explores different factors that influence ride fares, including ride distance, vehicle type, pickup and drop locations, booking time, and other ride-related attributes.

The goal is to perform Exploratory Data Analysis (EDA), identify useful patterns, and build predictive models that estimate the booking value of a ride.

## Objectives

- Analyze ride-booking patterns in Bengaluru.
- Understand the factors affecting ride fares.
- Identify trends based on vehicle type, distance, time, and location.
- Perform data cleaning and preprocessing.
- Visualize important patterns and relationships.
- Build machine learning models to predict booking value.
- Compare model performance using evaluation metrics.

## Project Structure

```text
ride-fare-prediction-and-analysis/
│
├── data/
│   └── Bengaluru_Ride_Hailing_Realistic_Synthetic_Case_Study.csv
│
├── notebooks/
│   └── Bengaluru_Ola_FDS_Fare_Analysis_Prediction_Final.ipynb
│
├── images/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset Description

The dataset contains ride-booking information related to Bengaluru, including booking details, ride distance, vehicle categories, pickup and drop locations, customer and driver ratings, and booking value.

### Key Features

| Feature | Description |
|---|---|
| Booking ID | Unique identifier for each booking |
| Booking Status | Status of the ride booking |
| Vehicle Type | Category of vehicle selected |
| Pickup Location | Ride pickup location |
| Drop Location | Ride destination |
| Ride Distance | Total ride distance |
| Booking Value | Total booking amount |
| Payment Method | Mode of payment |
| Driver Ratings | Rating given to the driver |
| Customer Rating | Customer rating |
| Avg VTAT | Average Vehicle Time at Arrival |
| Avg CTAT | Average Customer Time at Arrival |

## Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine learning
- **Jupyter Notebook** – Development environment

## Exploratory Data Analysis (EDA)

The following analyses are performed:

- Distribution of booking statuses.
- Analysis of different vehicle categories.
- Distribution of booking values.
- Ride distance analysis.
- Relationship between ride distance and booking value.
- Fare comparison across vehicle types.
- Hourly and daily booking trends.
- Pickup and drop location analysis.
- Correlation analysis between numerical features.

## Data Preprocessing

The preprocessing stage includes:

- Checking missing values.
- Handling duplicate records.
- Converting categorical variables into numerical representations.
- Selecting relevant features.
- Preparing training and testing datasets.

## Machine Learning Models

The following regression algorithms are used:

1. **Linear Regression**
2. **Random Forest Regressor**

The models are trained to predict the `Booking Value` based on selected ride-related features.

## Model Evaluation

Model performance is evaluated using:

- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**
- **R² Score**

The models are compared to understand their prediction accuracy and overall performance.

Additional visualizations include:
- Actual vs Predicted Values
- Residual Analysis
- Feature Importance

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ShaikTabrez127/ride-fare-prediction-and-analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd ride-fare-prediction-and-analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` folder and execute the cells.

## Future Improvements

- Experiment with additional machine learning algorithms.
- Improve prediction accuracy through hyperparameter tuning.
- Perform more detailed geographical analysis.
- Develop an interactive dashboard.
- Build a simple web application for ride fare prediction.

## Author

**Shaik Tabrez**

- GitHub: [ShaikTabrez127](https://github.com/ShaikTabrez127)
- LinkedIn: [Shaik Tabrez](https://www.linkedin.com/in/shaik-tabrez-5a5887316/)
- LeetCode: [shaik_Tabrez_714](https://leetcode.com/u/shaik_Tabrez_714/)

---

⭐ If you find this project useful, consider giving it a star!