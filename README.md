# Hotel Booking Cancellation Prediction

## Project Overview

A Python-based Machine Learning project designed to predict hotel booking cancellations using historical reservation data from two hotels in Portugal.

The project applies data preprocessing, exploratory data analysis, feature transformation, hyperparameter tuning, and predictive modeling to solve a real-world binary classification problem.

## Dataset

- Total observations: 119,390 hotel bookings
- Original features: 31
- Resort hotel: 40,060 bookings
- City hotel: 79,330 bookings
- Period: July 2015 – August 2017
- Target variable: IsCanceled

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data collection and dataset integration.
2. Exploratory Data Analysis (EDA).
3. Missing value handling.
4. Feature selection and data preprocessing.
5. Categorical encoding and numerical scaling.
6. Stratified train-test splitting.
7. Machine Learning pipeline development.
8. Hyperparameter tuning using GridSearchCV.
9. Five-fold cross-validation.
10. Model evaluation and performance comparison.

## Machine Learning Models

| Model | Algorithm |
|---|---|
| Logistic Regression | Classification |
| K-Nearest Neighbors | Distance-based classification |
| Decision Tree | Tree-based classification |
| Random Forest | Ensemble learning |

## Evaluation Metrics

- Precision
- Recall
- F1 Score
- Confusion Matrix

## Key Findings

According to the notebook's reported conclusions:

- Decision Tree achieved the highest recall.
- Random Forest achieved the highest F1 score.
- Recall is particularly important for identifying potential booking cancellations.

## Business Value

The project demonstrates how predictive analytics can help hotels identify potential cancellations, improve reservation planning, and support revenue management decisions.

## How to Run

1. Clone or download this repository.
2. Obtain the H1.csv and H2.csv datasets.
3. Install the required Python libraries.
4. Open hotels1.ipynb using Jupyter Notebook or Google Colab.
5. Run the notebook cells sequentially.

## Skills Demonstrated

Python Programming | Data Cleaning | Data Visualization | Machine Learning | Statistical Analysis | Feature Engineering | Model Evaluation | Hyperparameter Tuning

## Author

**Manar Othman Abbas**
