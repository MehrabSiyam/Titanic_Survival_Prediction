# Titanic Survival Prediction 🚢

A beginner end-to-end data science project that predicts which Titanic passengers survived, based on features like sex, age, passenger class, and fare.

## Project Overview

This project walks through a full mini data science workflow:

1. **Data loading** — the classic Titanic dataset (via seaborn, no download required)
2. **Exploratory Data Analysis (EDA)** — visualizing survival rates by sex, class, and age
3. **Data cleaning** — handling missing values in `age` and `embarked`
4. **Feature encoding** — turning categorical columns into numbers
5. **Modeling** — a Logistic Regression classifier
6. **Evaluation** — accuracy, precision/recall, confusion matrix, and feature importance

## Result

The model achieves **~81% accuracy** on the held-out test set. Sex and passenger class turned out to be the strongest predictors of survival — consistent with the historical "women and children first, and 1st class had better access to lifeboats" story.

## Tech Stack

- Python
- pandas / numpy — data manipulation
- seaborn / matplotlib — visualization
- scikit-learn — modeling and evaluation

## How to Run

1. Clone this repo:
   ```
   git clone https://github.com/YOUR-USERNAME/titanic-survival-prediction.git
   cd titanic-survival-prediction
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Open `notebooks/titanic_survival_prediction.ipynb` in VS Code (or Jupyter) and run all cells.

## Project Structure

```
titanic-survival-prediction/
├── notebooks/
│   └── titanic_survival_prediction.ipynb   # Main analysis notebook
├── requirements.txt
├── .gitignore
└── README.md
```

## Possible Next Steps

- Try other models (Random Forest, Gradient Boosting) and compare performance
- Engineer new features (e.g. extract titles from names, family size from sibsp/parch)
- Use cross-validation and hyperparameter tuning
- Deploy the model behind a simple API or Streamlit app

## About

Built as a portfolio project while learning data science, following a structured roadmap toward Werkstudent (student worker) data roles in Germany.
