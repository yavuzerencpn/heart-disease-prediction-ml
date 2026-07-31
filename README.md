# Heart Disease Prediction

This project predicts whether a patient has heart disease using classification models.

## Project Goal

The goal is to classify the target value from medical features such as age, cholesterol, blood pressure, chest pain type, and maximum heart rate.

## Dataset

The dataset contains patient health records and a binary target column.

## Workflow

- loaded the heart disease dataset
- checked shape, info, missing values, and target distribution
- visualized target count and age distribution
- split the data into train and test sets
- trained Logistic Regression and Random Forest Classifier models
- evaluated the models with accuracy, confusion matrix, and classification report

## Result

Random Forest Classifier gave the best result:

- Logistic Regression accuracy: about 0.79
- Random Forest accuracy: about 0.98

## Tools

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Files

- `heart_disease_prediction_ml.ipynb`: project notebook
- `README.md`: project summary
- `requirements.txt`: required Python libraries

