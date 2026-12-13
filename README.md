# 🚖 Bengaluru Ola Ride Fare Prediction and Analysis

### Data Science | Exploratory Data Analysis | Machine Learning | Python

An end-to-end Data Science and Machine Learning project focused on analyzing Bengaluru Ola ride-booking data, discovering meaningful patterns, understanding fare behavior, and predicting ride booking values using Machine Learning algorithms.

The project combines **Exploratory Data Analysis (EDA), Data Visualization, Data Preprocessing, and Predictive Modeling** to explore the factors influencing ride fares.

---

## 📌 Project Overview

Ride-hailing platforms generate large amounts of booking data every day. Analyzing this data can help identify pricing patterns, understand customer booking behavior, and estimate ride fares.

This project explores Bengaluru Ola ride-booking data to:

- Analyze ride-booking patterns and trends.
- Understand the relationship between ride distance and booking value.
- Compare average booking values across vehicle types.
- Identify peak booking hours and demand patterns.
- Explore relationships between numerical variables.
- Build Machine Learning models to predict ride booking values.
- Evaluate model performance using standard regression metrics.

**Primary Objective:** Develop a Machine Learning model that predicts ride booking value based on available ride-related features.

---

## 🎯 Project Objectives

1. Perform Exploratory Data Analysis on Bengaluru Ola booking data.
2. Understand booking status and vehicle-type distributions.
3. Analyze ride distance and booking value relationships.
4. Identify hourly and daily booking trends.
5. Visualize important patterns using Python libraries.
6. Prepare data for Machine Learning.
7. Implement and compare regression algorithms.
8. Evaluate prediction accuracy using MAE, RMSE, and R².

---

## 🛠️ Technologies & Tools Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Algorithms | Linear Regression, Random Forest Regressor |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
ride-fare-prediction-and-analysis/
│
├── data/
│   └── Bengaluru_Ola_Booking_Data_Educational_Fare_updated.csv
│
├── notebooks/
│   └── Bengaluru_Ola_FDS_Fare_Analysis_Prediction_Final.ipynb
│
├── images/
│   ├── Actual_vs_predicted_bookingvalue.png
│   ├── Avg_bookingvalue_by_Hour.png
│   ├── Avg_bookingvalue_by_vehicletype.png
│   ├── booking_status_distribution.png
│   ├── correlation_heatmap.png
│   ├── distribution_booking_value.png
│   ├── distribution_of_ride_distance.png
│   ├── prediction_of_errordetection_in_predicted_value.png
│   ├── random_forest_features.png
│   ├── ridedistance_vs_bookingvalue.png
│   └── success_ride_by_vehicletype.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Exploratory Data Analysis (EDA)

The project explores several aspects of ride-booking data.

### 1. Booking Status Distribution

Analyzes the distribution of successful, cancelled, and other booking statuses.

![Booking Status Distribution](images/booking_status_distribution.png)

### 2. Ride Distance Distribution

Examines the distribution of ride distances to understand trip patterns.

![Ride Distance Distribution](images/distribution_of_ride_distance.png)

### 3. Booking Value Distribution

Analyzes how booking values are distributed across rides.

![Booking Value Distribution](images/distribution_booking_value.png)

### 4. Ride Distance vs Booking Value

Explores the relationship between ride distance and booking value.

![Ride Distance vs Booking Value](images/ridedistance_vs_bookingvalue.png)

### 5. Average Booking Value by Vehicle Type

Compares average booking values across different vehicle categories.

![Average Booking Value by Vehicle Type](images/Avg_bookingvalue_by_vehicletype.png)

### 6. Average Booking Value by Hour

Identifies hourly variations in average booking values.

![Average Booking Value by Hour](images/Avg_bookingvalue_by_Hour.png)

### 7. Correlation Heatmap

Visualizes correlations between numerical features.

![Correlation Heatmap](images/correlation_heatmap.png)

### 8. Successful Rides by Vehicle Type

Examines successful ride distributions across vehicle categories.

![Successful Rides by Vehicle Type](images/success_ride_by_vehicletype.png)

---

## 🤖 Machine Learning – Ride Fare Prediction

The main objective is to predict the `Booking Value` using regression algorithms.

### Models Implemented

**1. Linear Regression**

- Used as a baseline regression model.
- Learns linear relationships between input features and booking value.
- Provides a reference for comparing model performance.

**2. Random Forest Regressor**

- Uses multiple decision trees to make predictions.
- Captures complex relationships between input features.
- Helps identify important features influencing predictions.

### Model Evaluation Metrics

The models are evaluated using:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |

### Actual vs Predicted Booking Values

Compares actual booking values with model predictions.

![Actual vs Predicted](images/Actual_vs_predicted_bookingvalue.png)

### Random Forest Feature Importance

Highlights the relative importance of features used by the Random Forest model.

![Feature Importance](images/random_forest_features.png)

### Prediction Error Analysis

Examines prediction errors to understand model performance.

![Prediction Error Analysis](images/prediction_of_errordetection_in_predicted_value.png)

---

## ⚙️ Installation and Setup

Follow these steps to run the project on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/ShaikTabrez127/ride-fare-prediction-and-analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd ride-fare-prediction-and-analysis
```

### Step 3: Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` folder and execute the cells.

---

## 📈 Key Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Statistical analysis and data visualization.
- Identifying patterns in ride-booking data.
- Regression-based Machine Learning.
- Model evaluation and error analysis.
- Feature importance interpretation.
- Organizing and managing Data Science projects using Git and GitHub.

---

## 🔮 Future Improvements

- Experiment with additional regression algorithms.
- Perform hyperparameter tuning.
- Improve prediction accuracy.
- Explore advanced feature engineering.
- Develop an interactive fare prediction web application.
- Deploy the trained Machine Learning model.

---

## 👨‍💻 Author

**Shaik Tabrez**

B.E. Computer Science and Engineering Student

- GitHub: [@ShaikTabrez127](https://github.com/ShaikTabrez127)
- Project Repository: [Ride Fare Prediction and Analysis](https://github.com/ShaikTabrez127/ride-fare-prediction-and-analysis)
- LinkedIn: [Shaik Tabrez](https://www.linkedin.com/in/shaik-tabrez-5a5887316/)

---

## ⭐ Support

If you find this project interesting or useful:

- Give this repository a ⭐ on GitHub.
- Explore the Jupyter Notebook.
- Share your feedback and suggestions.

**Thank you for visiting!**