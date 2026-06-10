# Restaurant Data Analysis and Machine Learning Projects

## Overview

This repository contains four end-to-end machine learning and data analysis projects performed on a restaurant dataset containing **9,551 restaurant records**. The projects focus on predictive analytics, recommendation systems, classification models, and geographical analysis.

---

## Dataset

The dataset includes restaurant information such as:

* Restaurant Name
* City and Locality
* Latitude and Longitude
* Cuisines
* Aggregate Ratings
* Price Range
* Online Delivery Availability
* Table Booking Availability
* Votes and Customer Engagement Metrics

Dataset File:

```text
Dataset.csv
```

---

## Project Structure

```text
restaurant-data-analysis/
│
├── Dataset.csv
│
├── Task1_Rating_Prediction.ipynb
├── Task2_Restaurant_Recommendation.ipynb
├── Task3_Cuisine_Classification.ipynb
│
├── Location_Analysis/
│   ├── Task4_Location_Analysis.ipynb
│   └── restaurant_map.html
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Task 1: Restaurant Rating Prediction

### Objective

Develop machine learning models to predict restaurant ratings using restaurant-related features.

### Techniques Used

* Data Preprocessing
* Missing Value Handling
* Feature Encoding
* Linear Regression
* Decision Tree Regression

### Evaluation Metrics

* Mean Squared Error (MSE)
* R-Squared (R²)

### Key Outcome

Built predictive models and evaluated model performance using regression metrics to identify factors influencing restaurant ratings.

---

# Task 2: Restaurant Recommendation System

### Objective

Create a content-based recommendation system that suggests restaurants based on user preferences.

### Techniques Used

* Content-Based Filtering
* Feature Engineering
* Cosine Similarity
* Restaurant Similarity Analysis

### Recommendation Criteria

* Cuisine Preference
* Price Range
* City
* Online Delivery Availability
* Table Booking Availability

### Key Outcome

Developed a recommendation engine capable of suggesting similar restaurants based on restaurant attributes.

---

# Task 3: Cuisine Classification

### Objective

Classify restaurants according to their cuisine categories using machine learning algorithms.

### Techniques Used

* Data Preprocessing
* Label Encoding
* Logistic Regression
* Random Forest Classifier

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* Classification Report

### Key Outcome

Built classification models capable of predicting cuisine categories based on restaurant features.

---

# Task 4: Location-Based Analysis

### Objective

Perform geographical analysis of restaurant locations and identify patterns across cities and localities.

### Techniques Used

* Geospatial Data Analysis
* Latitude and Longitude Visualization
* City-wise Restaurant Concentration Analysis
* Rating and Price Range Analysis
* Interactive Mapping using Folium

### Outputs

* Interactive Restaurant Location Map
* City-Level Insights
* Locality-Level Restaurant Density Analysis

### Generated Map

```text
Location_Analysis/restaurant_map.html
```

Open the HTML file in a web browser to interactively explore restaurant locations.

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Folium

---

## Installation

Clone the repository:

```bash
git clone https://github.com/SaiHarshith01/restaurant-data-analysis.git
```

Navigate to the project directory:

```bash
cd restaurant-data-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Results Summary

* Developed regression models for restaurant rating prediction.
* Built a content-based restaurant recommendation system.
* Implemented cuisine classification using supervised machine learning.
* Conducted location-based analysis using geographical restaurant data.
* Generated interactive visualizations and maps for restaurant distribution analysis.

---

## Author

**Sai Harshith**

Machine Learning | Data Analytics | Python Development
