# synent-task4-titanicdashboard-snehaR
Interactive Titanic dashboard built in Power BI with KPI cards, charts and slicers. Synent Data Science Internship, Task 4.
# Titanic Data Cleaning and Preprocessing

Synent Technologies Data Science Internship - Task 1

## Problem Statement
Clean and prepare the raw Titanic passenger data so it is ready for analysis.

## Dataset
Titanic dataset (891 passengers, 12 columns), from the Kaggle competition
"Titanic - Machine Learning from Disaster".

- Kaggle: https://www.kaggle.com/competitions/titanic
- Copy used in the notebook: https://github.com/datasciencedojo/datasets
  (titanic.csv, same structure as Kaggle's train.csv)

## Approach
1. Loaded the data and inspected shape, missing values, duplicates and types.
2. **Missing values:**
   - Dropped `Cabin` (about 77% missing).
   - Filled `Age` with the median age of each passenger class.
   - Filled `Embarked` with the most common port (2 rows).
3. **Duplicates:** checked, none found.
4. **Data types:** converted `Age` to integer and `Survived`, `Pclass`, `Sex`
   and `Embarked` to category.
5. **Renamed columns** to lowercase snake_case.

## Results
| Metric | Before | After |
|---|---|---|
| Rows | 891 | 891 |
| Columns | 12 | 11 |
| Missing values | 866 | 0 |
| Duplicate rows | 0 | 0 |

Output: `titanic_cleaned.csv` (891 rows, 11 columns).

## Files
- `task1_titanic_cleaning.ipynb` - notebook with explanations
- `titanic_cleaned.csv` - cleaned dataset

## Tech Stack
Python, pandas, Google Colab

synent-task1-titanicdatacleaning-snehaR/
├── README.md
├── task1_titanic_cleaning.ipynb
└── titanic_cleaned.csv

## Author
[Sneha R] - [www.linkedin.com/in/sneha-achar25]
