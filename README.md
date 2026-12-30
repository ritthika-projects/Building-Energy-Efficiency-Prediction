# Building Energy Efficiency Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning techniques to predict the Heating Load and Cooling Load of buildings based on their design and structural characteristics.

The main goal is to understand how building features influence energy consumption and identify a model that provides accurate predictions.

## Objectives
- Predict building Heating Load.
- Predict building Cooling Load.
- Analyse building design features.
- Compare different Machine Learning regression algorithms.
- Identify the best-performing prediction model.

## Dataset
- **Dataset:** UCI Energy Efficiency Dataset
- **Total records:** 768
- **Input features:** 8
- **Target variables:** 2

Target variables:
- Y1 – Heating Load
- Y2 – Cooling Load

Dataset source: https://archive.ics.uci.edu/dataset/242/energy+efficiency

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Machine Learning

## Data Preprocessing
- Checked missing values.
- Checked duplicate records.
- Performed outlier analysis using the IQR method.
- Separated input features and target variables.
- Split the dataset into 80% training data and 20% testing data.

## Machine Learning Algorithms
Three regression algorithms were implemented:

1. Linear Regression
2. Random Forest Regression
3. Gradient Boosting Regression

## Model Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 2.1887 | 3.0860 | 0.9027 |
| Random Forest | 0.7566 | 1.3931 | 0.9792 |
| Gradient Boosting | 0.7208 | 1.1303 | 0.9864 |

## Best Model
Gradient Boosting Regression achieved the best performance among the three tested models.

- MAE: 0.7208
- RMSE: 1.1303
- R² Score: 0.9864 (98.64%)

## Conclusion
This project demonstrates how Machine Learning can help predict building Heating Load and Cooling Load.

Among the three algorithms, Gradient Boosting achieved the best results on the test dataset.

## Project File
`Building_Energy_Efficiency_Prediction.ipynb`

## Author
Project developed as part of a Machine Learning workshop.

