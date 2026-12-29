# Elevate Labs Internship – Task 5: Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python. It explores passenger information, survival patterns, missing values, and relationships between different passenger characteristics.

## Objectives

- Understand the dataset structure and summary statistics.
- Identify and handle missing values.
- Check for duplicate records.
- Analyze survival patterns based on gender, passenger class, age, and embarkation port.
- Study numerical relationships using correlation analysis.
- Create visualizations to understand data patterns and trends.

## Dataset Information

- **Dataset:** Titanic Passenger Dataset
- **Total Records:** 891
- **Original Columns:** 12
- **Final Columns:** 11
- **Source:** [Titanic Dataset on GitHub](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Data Cleaning and Preprocessing

- Checked the dataset structure, data types, and summary statistics.
- Identified missing values in `Age`, `Cabin`, and `Embarked`.
- Filled 177 missing `Age` values using the median age of 28.
- Filled 2 missing `Embarked` values using the most frequent value, `S`.
- Removed the `Cabin` column because 77.10% of its values were missing.
- Checked for duplicate records; none were found.
- Verified that no missing values remained in the cleaned working dataset.

## Key Findings

- **Overall Survival Rate:** 38.38%.
- **Female Survival Rate:** 74.20%.
- **Male Survival Rate:** 18.89%.
- **First-Class Survival Rate:** 62.96%.
- **Second-Class Survival Rate:** 47.28%.
- **Third-Class Survival Rate:** 24.24%.
- **Highest Survival by Age Group:** Children, at 57.97%.
- **Survival Rate by Embarkation Port:** Cherbourg 55.36%, Queenstown 38.96%, and Southampton 33.90%.
- Fare showed a positive correlation with survival (0.26), while passenger class showed a negative correlation (-0.34).

These findings indicate associations in the dataset and do not establish causation.

## Visualizations

The notebook includes:

- Passenger survival count and percentage charts.
- Survival comparison by gender.
- Survival analysis by passenger class.
- Age and fare distribution histograms.
- Age and fare boxplots.
- Survival rate by age group.
- Survival analysis by embarkation port.
- Family relationship analysis using `SibSp` and `Parch`.
- Correlation heatmap of numerical variables.
- Pairplot of selected numerical variables.
- Scatterplot comparing passenger age, fare, survival, and class.
- Survival rate comparison by gender and passenger class.

## Project Files

- `Elevate_Labs_Task_5_EDA.ipynb` – Jupyter Notebook containing data exploration, cleaning, analysis, and visualizations.
- `Elevate_Labs_Task_5_EDA_Report.pdf` – PDF report summarizing the EDA process and findings.

## Conclusion

The analysis highlights differences in survival outcomes across gender and passenger classes. Data cleaning and visualization helped identify patterns, explore relationships, and understand the Titanic dataset. This project demonstrates the practical use of Python libraries for exploratory data analysis and data-driven insights.

## Author

Data Analyst Intern – Elevate Labs Internship
