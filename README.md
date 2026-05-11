# Air Fare Price Prediction Using Machine Learning

## Overview

This project predicts airline ticket prices using Machine Learning algorithms. It is a desktop-based Python application developed using **Tkinter** for the graphical user interface and several regression algorithms from **Scikit-learn**.

The application allows users to:

* Upload airline datasets
* Preprocess and clean the data
* Train multiple machine learning models
* Compare prediction accuracy
* Visualize predicted vs actual airfare prices

---

# Technologies Used

* Python
* Tkinter
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

# Machine Learning Algorithms Used

The project compares multiple regression algorithms:

1. MLP Regressor
2. Random Forest Regressor
3. Decision Tree Regressor
4. Bagging Regressor
5. Linear Regression
6. Support Vector Regressor (SVR)

---

# Dataset

The project uses an airline fare dataset containing features such as:

* Airline
* Source
* Destination
* Route
* Departure Time
* Arrival Time
* Duration
* Total Stops
* Additional Information
* Price

Dataset file:

```text
Airline_dataset.csv
```

---

# Features

* GUI-based application
* Upload CSV dataset
* Data preprocessing and encoding
* Train/test split
* Multiple ML model training
* Prediction accuracy comparison
* Graph visualization using Matplotlib

---

# Project Structure

```text
air fare price prediction/
│
├── Airline_dataset.csv
├── Main.py
├── test.py
├── run.bat
└── README.md
```

---

# Installation

## Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/air-fare-price-prediction.git
```

## Step 2: Navigate to Project Folder

```bash
cd air-fare-price-prediction
```

## Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

# How to Run the Project

Run the following command:

```bash
python Main.py
```

Or double-click:

```text
run.bat
```

---

# Application Workflow

1. Upload Dataset
2. Preprocess Dataset
3. Train ML Models
4. Predict Airfare Prices
5. Compare Results
6. Visualize Predictions

---

# Output

The application displays:

* Prediction accuracy
* Execution time
* Actual vs predicted prices
* Graphical comparison plots

---

# Future Enhancements

* Add Deep Learning models
* Improve GUI design
* Deploy as a web application
* Add real-time airline API integration
* Improve prediction accuracy

---

---

# Author

ADITYA VARMA

---

# License

This project is for educational and learning purposes.
