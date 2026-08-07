# NYC Taxi Trip Duration Prediction

A distributed machine learning project built with PySpark and AWS EMR to predict NYC taxi trip duration across more than 1.45 million trips.

The project demonstrates large-scale data processing, feature engineering, regression modeling, and model evaluation using Apache Spark's MLlib framework.

---

## Overview

Predicting taxi trip duration is a regression problem influenced by factors such as pickup time, passenger count, trip location, and travel distance.

This project uses PySpark on AWS EMR to process the NYC Taxi dataset at scale, engineer predictive features, train multiple regression models, and compare their performance.

The complete dataset contains:

**1,458,644 taxi trips**

The modeling dataset was split into approximately:

- **1,166,987 training records**
- **291,657 testing records**

---

## Architecture

```text
NYC Taxi Dataset
        |
        v
Amazon S3
        |
        v
AWS EMR
        |
        v
Apache Spark / PySpark
        |
        v
Data Cleaning & Transformation
        |
        v
Feature Engineering
        |
        v
Spark MLlib
   /       |       \
  v        v        v
Linear   Random    Gradient
Regression Forest  Boosted Trees
        |
        v
Model Evaluation
RMSE | MAE | R²
        |
        v
Predictions & Visualizations
```

---

## Data Processing

The dataset was loaded directly from Amazon S3 into a Spark DataFrame.

The preprocessing workflow included:

- Schema inspection
- Missing-value validation
- Timestamp conversion
- Feature selection
- Categorical variable transformation
- Temporal feature extraction
- Distance approximation
- Feature-vector creation using `VectorAssembler`
- 80/20 train-test split

---

## Feature Engineering

The following features were used for prediction:

- Vendor ID
- Passenger count
- Pickup hour
- Pickup day of week
- Pickup month
- Pickup longitude
- Pickup latitude
- Drop-off longitude
- Drop-off latitude
- Store-and-forward flag
- Approximate trip distance

The prediction target was:

**Trip Duration**

---

## Machine Learning Models

Three regression models were trained using Spark MLlib:

### Linear Regression

A baseline linear model used to measure the relationship between engineered trip features and trip duration.

### Random Forest Regressor

An ensemble tree-based model capable of modeling nonlinear relationships between trip characteristics.

### Gradient-Boosted Trees

A sequential tree-based model designed to improve predictions by iteratively correcting previous model errors.

---

## Model Evaluation

The models were evaluated using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Linear Regression | 5255.09 | 476.60 | 0.0102 |
| Random Forest | 5305.12 | 426.60 | -0.0087 |
| Gradient-Boosted Trees | **5252.95** | **421.17** | **0.0110** |

Among the tested models, Gradient-Boosted Trees produced the lowest RMSE and MAE.

The relatively low R² scores also indicate that additional features, stronger geographic distance calculations, outlier treatment, and further model tuning could substantially improve predictive performance.

---

## Feature Importance

Random Forest feature importance showed that the most influential variables included:

1. Approximate trip distance
2. Drop-off latitude
3. Pickup month
4. Pickup hour
5. Pickup day of week
6. Drop-off longitude

Approximate trip distance was the strongest individual feature in the Random Forest model.

---

## Visual Analysis

The project includes visualizations for:

- Trip duration distribution
- Average trip duration by pickup hour
- Feature correlation
- Random Forest feature importance
- Sample model predictions

### Trip Duration Distribution

_Add screenshot here._

### Average Trip Duration by Pickup Hour

_Add screenshot here._

### Correlation Heatmap

_Add screenshot here._

### Feature Importance

_Add screenshot here._

---

## Technology Stack

### Programming

- Python
- PySpark

### Big Data

- Apache Spark
- Spark DataFrames
- Spark MLlib

### Cloud

- AWS EMR
- Amazon S3

### Machine Learning

- Linear Regression
- Random Forest Regression
- Gradient-Boosted Trees

### Data & Visualization

- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Key Takeaways

This project provided hands-on experience with:

- Processing more than 1.45 million records using distributed computing
- Running Spark workloads on AWS EMR
- Reading large datasets directly from Amazon S3
- Building scalable feature-engineering workflows
- Training machine learning models using Spark MLlib
- Comparing multiple regression algorithms
- Evaluating model performance using RMSE, MAE, and R²
- Analyzing feature importance and model limitations

---

## Challenges and Improvements

One of the main challenges was predicting trip duration accurately from the available features.

The current distance feature approximates geographic distance using differences in latitude and longitude. Future versions could improve performance by incorporating:

- Haversine distance
- Traffic conditions
- Weather data
- Pickup and drop-off neighborhoods
- Rush-hour indicators
- Outlier treatment
- Hyperparameter tuning
- Cross-validation
- Additional spatial features

These improvements could provide stronger predictive signals and improve model generalization.

---

## Author

**Saad Bebal**

Portfolio: https://www.saadbebal.com

LinkedIn: https://linkedin.com/in/saad-bebal-a5a582268

Email: saadbebal.work@gmail.com
