# Turkey Wildfire Analysis and FRP Prediction

## Overview

This project analyzes wildfire observations recorded across Turkey from 2000 to 2021 and predicts Fire Radiative Power (FRP). The notebook combines exploratory data analysis, statistical modeling, machine-learning regression, PySpark aggregation, and a comparison of sequential versus parallel processing.

The analysis uses brightness, scan, track, and confidence as input features. The target variable is FRP, a measure of the radiative energy released by active fire pixels.

## Dataset

- **File:** `2000-2021 SINGLE TURKEY FIRE_M-C61_214067.csv`
- **Original records:** 211,309
- **Columns:** 15

The dataset includes geographic coordinates, satellite observation attributes, acquisition date and time, brightness values, confidence, FRP, day/night status, and fire type.

### Target and Features

| Role | Columns |
|---|---|
| Target | `frp` |
| Features | `brightness`, `scan`, `track`, `confidence` |

## Analysis Workflow

1. Import data-processing and machine-learning libraries.
2. Upload and load the CSV dataset into a pandas DataFrame.
3. Inspect the data and remove missing values.
4. Detect outliers with the interquartile range (IQR) method.
5. Examine correlations and distributions.
6. Identify the years with the highest total FRP.
7. Split the cleaned data into training and test sets.
8. Train Linear Regression and Random Forest Regressor models.
9. Evaluate both models with MAE, MSE, RMSE, and R-squared.
10. Use PySpark for distributed aggregation and yearly brightness analysis.
11. Compare sequential and parallel model execution.

After removing missing values and IQR outliers, the notebook uses 133,412 records for modeling. The training and test split uses 80% of the cleaned data for training and 20% for testing.

## Results

### Regression Performance

| Model | MAE | MSE | RMSE | R-squared |
|---|---:|---:|---:|---:|
| Linear Regression | 4.7270 | 38.1253 | 6.1746 | 0.7550 |
| Random Forest | 2.8225 | 16.7359 | 4.0910 | 0.8924 |

The Random Forest model performed better on every reported metric and explained approximately 89.2% of variance in FRP.

### Random Forest Feature Importance

| Feature | Importance |
|---|---:|
| `confidence` | 0.5369 |
| `scan` | 0.1644 |
| `brightness` | 0.1537 |
| `track` | 0.1450 |

Confidence was the strongest predictor in the Random Forest model.

### Sequential and Parallel Processing

| Model | Sequential Training | Parallel Training |
|---|---:|---:|
| Linear Regression | 0.0162 s | 0.0162 s |
| Random Forest | 27.9803 s | 22.8831 s |

Sequential and parallel predictions produced the same accuracy values. Linear Regression does not expose an `n_jobs` training option in this workflow, so it was fitted normally and its predictions were parallelized with Joblib. Random Forest used `n_jobs=-1` for parallel execution.

## Technologies

- Python
- pandas and NumPy
- Matplotlib and seaborn
- statsmodels
- scikit-learn
- PySpark
- Joblib
- Google Colab

## How to Run

1. Open `ITS66604_0369827_INDVASGNMT.ipynb` in Google Colab or Jupyter.
2. Place `2000-2021 SINGLE TURKEY FIRE_M-C61_214067.csv` in the notebook's working directory.
3. Install the required packages if they are not already available:

   ```bash
   pip install pandas numpy matplotlib seaborn statsmodels scikit-learn pyspark joblib
   ```

4. Run the notebook cells from top to bottom.

For PySpark, use an environment with Java and Spark dependencies available.
