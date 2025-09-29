
# Titanic Dataset - Exploratory Data Analysis (EDA)

## Overview
This project performs exploratory data analysis (EDA) on the famous **Titanic: Machine Learning from Disaster** dataset from Kaggle.  
The goal of this analysis is to understand the dataset, explore relationships between variables, and extract key insights that may help in building predictive models.

## Dataset
The dataset contains information about passengers aboard the Titanic, including demographic details, family relations, ticket information, and survival status.

### Columns
| Column       | Description |
|--------------|-------------|
| PassengerId  | Unique identifier for each passenger |
| Survived     | Target variable (0 = did not survive, 1 = survived) |
| Pclass       | Passenger class (1 = Upper, 2 = Middle, 3 = Lower) |
| Name         | Passenger name |
| Sex          | Gender of the passenger |
| Age          | Age in years |
| SibSp        | Number of siblings/spouses aboard |
| Parch        | Number of parents/children aboard |
| Ticket       | Ticket number |
| Fare         | Ticket fare paid |
| Cabin        | Cabin number (often missing) |
| Embarked     | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

### Engineered Features
| Column       | Description |
|--------------|-------------|
| FamilySize   | Total family members aboard including the passenger (`SibSp + Parch + 1`) |
| IsAlone      | Indicator variable for passengers traveling alone (`1 = Alone, 0 = With Family`) |

## Analysis Steps
1. **Data Loading and Inspection**  
   - Load dataset using Pandas  
   - Check shape, info, missing values, and summary statistics  

2. **Target Variable Analysis**  
   - Distribution of the `Survived` column  
   - Calculation of survival rates  

3. **Categorical Feature Exploration**  
   - Survival by `Sex`, `Pclass`, and `Embarked`  
   - Visualization using count plots  

4. **Numerical Feature Exploration**  
   - Distributions of `Age` and `Fare`  
   - Boxplots to compare distributions across survival groups  

5. **Feature Engineering**  
   - Creation of `FamilySize` and `IsAlone` features  
   - Analysis of survival rates across these features  

6. **Correlation Analysis**  
   - Correlation heatmap for numerical variables  
   - Examination of relationships between predictors and `Survived`  

## Key Insights
- Women had a significantly higher survival rate compared to men.  
- Passengers in higher classes (Pclass 1) had better survival chances than those in lower classes.  
- Younger passengers and children tended to survive more often.  
- Higher ticket fares correlated with higher survival.  
- Passengers traveling with family members had better odds of survival than those traveling alone.  

## Requirements
- Python 3.7+  
- Libraries: pandas, numpy, matplotlib, seaborn  

Install dependencies with:
```bash
pip install pandas numpy matplotlib seaborn
````

## How to Run

1. Clone this repository or download the notebook and dataset.
2. Place `train.csv` in the same folder as the notebook.
3. Open Jupyter Notebook and run all cells in `Titanic_EDA.ipynb`.

## References

* [Kaggle: Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic)

