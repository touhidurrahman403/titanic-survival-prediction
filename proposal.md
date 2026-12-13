# Project Proposal: Titanic Survival Prediction

## 1. Research question

Can passenger characteristics—particularly sex, age, passenger class, and fare—be used to predict whether a passenger survived the Titanic disaster?

This project frames the task as **supervised binary classification**. The target variable is `Survived`, where `0` represents a passenger who did not survive and `1` represents a passenger who survived.

## 2. Dataset and source

The project will use the public Titanic dataset supplied through Kaggle's **Titanic: Machine Learning from Disaster** getting-started competition.

- **Dataset page:** https://www.kaggle.com/competitions/titanic/data
- **Competition overview:** https://www.kaggle.com/competitions/titanic
- **Source/host:** Kaggle
- **Training data:** 891 labeled passenger records (`train.csv`)
- **Test data:** 418 passenger records (`test.csv`), with survival labels withheld
- **Important fields:** `Survived`, `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, and `Embarked`

The training file will be used for exploration, model training, and validation. The test file can be used for final predictions if the project is extended to a Kaggle submission. Kaggle requires users to join the competition and accept its rules to access the files. The repository will not redistribute the CSV files; users should obtain them from the original source and follow the current competition terms.

## 3. Brief scan of existing work (two sources)

### Source 1: Kaggle – Titanic: Machine Learning from Disaster

Kaggle presents this as a beginner-friendly machine-learning challenge. It asks participants to predict passenger survival from passenger information such as name, age, sex, and socio-economic class. The official dataset description identifies the labeled training set and an unlabeled test set, and defines `Survived` as the outcome. This establishes the task as a supervised binary-classification problem and provides the original dataset and evaluation context.

Link: https://www.kaggle.com/competitions/titanic

### Source 2: A Machine Learning Project Predicting the Survival of Passengers on the Titanic

This independent project describes an end-to-end workflow using the Kaggle Titanic passenger data. It reports trying several classifiers, including Random Forest, a neural-network classifier, Support Vector Machine, and Gradient Boosting. Its discussion illustrates that preprocessing, model choice, and parameter tuning can affect predictive performance. This project provides an example of approaches that can be explored, but its reported results are from that author's own workflow and are not treated as a guaranteed benchmark for this project.

Link: https://hendejac.github.io/titanic_ml/

## 4. Proposed approach

1. Load `train.csv` using Pandas and inspect rows, columns, data types, and missing values.
2. Explore survival patterns by sex, passenger class, age, and fare using Pandas, Matplotlib, and Seaborn.
3. Prepare features by imputing missing values and encoding categorical variables.
4. Create a reproducible training/validation split.
5. Train a simple baseline classifier, then compare it with one or more additional classifiers covered in class.
6. Evaluate models using accuracy, precision, recall, F1-score, and a confusion matrix.
7. Discuss limitations, including missing data, class imbalance, and the fact that historical passenger records cannot capture every factor affecting survival.

## 5. Expected outcome

The expected outcome is a documented, reproducible classification workflow and an evidence-based discussion of which available passenger characteristics are associated with survival and how well a basic classifier predicts the target variable. No model performance result is claimed before the analysis is conducted.

## References

- Kaggle. *Titanic: Machine Learning from Disaster*. https://www.kaggle.com/competitions/titanic
- Hendejac. *A Machine Learning Project Predicting the Survival of Passengers on the Titanic*. https://hendejac.github.io/titanic_ml/
