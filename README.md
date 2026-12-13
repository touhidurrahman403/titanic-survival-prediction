# Titanic Survival Prediction

> **Project status:** Proposal stage

## Project overview

This project investigates whether passenger information can be used to predict survival in the Titanic disaster. It treats survival prediction as a **binary classification** problem.

**Research question:** Can passenger characteristics such as sex, age, passenger class, and fare help predict whether a passenger survived?

## Dataset

- **Source:** [Kaggle – Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data)
- **Files:** `train.csv` and `test.csv`
- **Target:** `Survived` (`0` = did not survive, `1` = survived)
- **Note:** Join the Kaggle competition and accept its rules before downloading. Check the dataset's current terms before redistributing it.

Download the files and place them in `data/`. The `.gitignore` excludes CSV files so that the dataset is not accidentally committed.

## Planned methods

1. Inspect the data and explore survival patterns.
2. Handle missing values and encode categorical variables.
3. Split the labeled training data into training and validation sets.
4. Train a baseline classifier (such as Logistic Regression), then compare it with a Decision Tree or Random Forest.
5. Evaluate with accuracy, precision, recall, F1-score, and a confusion matrix.

## Repository structure

```text
.
├── data/                 # Downloaded dataset (CSV files are git-ignored)
├── notebooks/            # Exploratory analysis notebooks
├── src/                  # Reusable project code
├── proposal.md           # Research proposal
├── CONFLICT_NOTES.md     # Git merge-conflict documentation
├── README.md
└── .gitignore
```

## Current status

The repository setup and research proposal are being prepared. Model training and evaluation are planned future work.

## References

1. [Kaggle Titanic competition and dataset](https://www.kaggle.com/competitions/titanic)
2. [A Machine Learning Project Predicting the Survival of Passengers on the Titanic](https://hendejac.github.io/titanic_ml/)
