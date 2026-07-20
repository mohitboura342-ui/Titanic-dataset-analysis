# 🚢 Titanic Survival EDA

> An exploratory data analysis project that uncovers the key factors behind passenger survival on the Titanic.

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-2E8B57?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)

</div>

---

## ✨ Project Overview

This project performs an end-to-end exploratory data analysis on the Titanic dataset to understand which factors most influenced passenger survival. The notebook includes data cleaning, feature engineering, visualization, and correlation analysis. [file:1]

---

## 🎯 Objective

The goal of this analysis is to identify the strongest survival patterns using passenger features such as:

- Sex
- Pclass
- Age
- Fare
- Embarked
- Family-related variables

These factors were highlighted as the most important in the notebook’s findings. [file:1]

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Python | Core analysis language |
| Pandas | Data cleaning and feature engineering |
| Matplotlib | Visualizations |
| Seaborn | Statistical plots and heatmaps |
| Jupyter Notebook | Interactive analysis workflow |

---

## 📊 Key Findings

- Female passengers had a much higher survival rate than male passengers. [file:1]
- Passengers in 1st class had better survival chances than those in 2nd and 3rd class. [file:1]
- Younger passengers, especially children and teenagers, were more likely to survive. [file:1]
- Higher fare was associated with higher survival probability. [file:1]
- Family structure mattered, and engineered features like `FamilySize`, `IsAlone`, and `FarePerPerson` improved the analysis. [file:1]

---

## 🧹 Data Cleaning

The notebook applies several preprocessing steps to make the data more useful:

- Extracted `Title` from the `Name` column.
- Filled missing `Age` values using median age grouped by `Sex` and `Pclass`.
- Filled missing `Embarked` values with the mode.
- Removed `Cabin` and `Ticket` because they contained too many missing or noisy values.
- Removed `PassengerId` and `Name` after feature extraction.
- Created `AgeGroup`, `FamilySize`, `FarePerPerson`, and `IsAlone`. [file:1]

---

## 📈 Dataset Insights

| Insight | Description |
|---|---|
| Sex | Females had significantly higher survival counts. [file:1] |
| Pclass | First-class passengers survived more often. [file:1] |
| Age | Children and younger passengers had better survival odds. [file:1] |
| Fare | Higher fares were linked with better outcomes. [file:1] |
| Family features | `FamilySize` and `IsAlone` added extra predictive value. [file:1] |

---

## 🧠 Conclusion

Survival on the Titanic was strongly influenced by `Sex`, `Pclass`, `Age`, and `Fare`. The analysis suggests that women, children, and higher-class passengers had the greatest chance of surviving. [file:1]

---

## 📁 Project Structure

```bash
Titanic-survival-EDA.ipynb
Cleaned Titanic Dataset.csv
README.md
```

---

## 🚀 How to Run

1. Clone the repository.
2. Open the notebook in Jupyter Notebook or JupyterLab.
3. Run the cells step by step.
4. Review the plots, feature engineering, and final conclusions.

---

## 🌟 Future Improvements

- Add machine learning models for survival prediction.
- Compare multiple imputation methods for missing values.
- Build an interactive dashboard for the analysis.
- Deploy the project as a portfolio showcase on GitHub Pages or Netlify.

---

## 👨‍💻 Author

**Mohit Boura**  
Data Scientist | AI Tools | Web Development | Esports Analytics
