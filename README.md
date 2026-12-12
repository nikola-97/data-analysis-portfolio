# Portfolio Projects

Welcome to my portfolio projects! Here you will find brief summaries of my projects. Each project includes a link to its main page, where you can explore the methodology, analysis, and results in greater detail.

I will start easy and I will try to make each subsequent project* more complex than the previous one.

*This only applies to the new datasets.

*Last updated: 12.12.2026*

## Contents

* **Python**
    + [German Credit Data (Data Science)](#project-1-german-credit-data-data-science)
    + [Iranian Transactions (Data Cleaning)](#project-2-iranian-transactions-data-cleaning)
    + Iranian Transactions (Data Science)
 
* **SQL**
    + [Iranian Transactions (Data Cleaning)](#project-2-iranian-transactions-data-cleaning)
    + [Iranian Transactions (Improving Data)](#project-3-iranian-transactions-improving-data) (coming soon)
 
* **Power-BI**
    + [German Credit Data](#project-3-german-credit-data-visualizations) 
    + Iranian Transactions 
    + KPI

* **Tableau**
    + [German Credit Data](#project-3-german-credit-data-visualizations)
    + Iranian Transactions

* **Machine Learning:**
    + ...
--- 

## Project 1: German Credit Data (Data Science)

**Code:** [project_1.ipynb](Projects/Codes/project_1.ipynb)

**Research Question:** To what extent do demographic and financial characteristics influence credit risk?

**Description:** This project investigates whether demographic and financial characteristics can predict customer credit risk using the German Credit dataset. Logistic regression models were applied to evaluate the relationship between borrower characteristics and the probability of belonging to the low-risk or high-risk credit group. Model performance was assessed through odds ratios, confusion matrices, and threshold analysis.

**Skills:** data analysis, logistic regression, data visualization

**Technology:** Python, Pandas, Scipy, Matplotlib 

**Results:** The odds-ratio analysis indicates that financial characteristics provide stronger information about creditworthiness than demographic characteristics. Higher savings categories exhibit substantially elevated odds of belonging to the low-risk credit group relative to the reference category. In contrast, occupational categories remain close to the no-effect threshold (Odds Ratio = 1), suggesting limited predictive value after controlling for other variables. Several loan-purpose categories display meaningful positive effects, although some estimates are accompanied by wide confidence intervals, indicating greater uncertainty.

**Project Duration:**
* dataset analysis and visualization: 13,5 hours (26.10.26 - 29.10.26)
* interpretation: ~ 6 hours (30.10., 02.11.26 - 05.11.26)

**More about the Project:** [Project 1](Projects/Project_1.md)

**Related Projects:**
* using the same dataset: [Project 3](#project-3-german-credit-data-visualizations) 
* in the same topic (Data Science): Project 5

---

## Project 2: Iranian Transactions (Data Cleaning)

**Code:**
* SQL: [ir_transactions_dc.sql](Projects/Codes/ir_transactions_dc.sql)
* Python: [iran_trans.ipynb](Projects/Codes/iran_trans.ipynb)

**Description:** This project examines data cleaning procedures using SQL and Python. The dataset was deliberately designed for data cleaning practice and contains common data quality issues, including inconsistent formatting, missing values (NULLs), duplicate records, extreme transaction amount outliers, negative transaction values, and non-unique identifiers.

**Skills:** data cleaning

**Technology:** MySQL, Python (Pandas)

**Results:** Successfully identified and corrected all major data quality issues using SQL and Python. The final dataset was standardized, free of duplicate records, contained unique identifiers, and was prepared for reliable analysis.

**Project Duration:**
  * SQL: 4 hours (15.11.2026)
  * Python: 2 hours (19.11.2026)

**More about the Project:** [Project 2](Projects/Project_2.md)

---

## Project 3: German Credit Data (Visualizations)

**Description:** The influence of additional factors weakens the causal link between having savings and being classified as low-risk. In Project 1, a forecast indicated that individuals who have taken out a loan — despite having no savings — would be classified as low-risk with a probability of over 75% to 80%. These observations prompted a more in-depth analysis of the relationships between various financial and demographic factors and banking information regarding loans. Visually, the findings reveal some counterintuitive patterns — outcomes that deviate not only from standard banking theory but also from common behavioural patterns. 

**Skills:** data visualization

**Technology:** Power-BI, Tableau

**Results:** It is suggested that the results point to the single conclusion that counterintuitive patterns exist in the dataset due to a **misclassification** between the high-risk and low-risk categories. Importantly, these insights were largely brought to light through the visual presentation of the dataset, underscoring the importance of visualization in statistical analysis. Furthermore, these findings provide a rationale for analyzing data from the finance and banking sector concerning the characterization of different risk levels among borrowers.

**Project Duration:**
  * Visualizations:
    + Power BI: 3 hours (04.12.2026)
    + Tableau: 2 hours (09.12.2026)
  * Interpretation (and understanding of the diagrams):
    + Power BI: 5 hours (05.12. & 08.12.2026) 
    + Tableau: 1,5 hours (10.12.2026)

**More about the Project:** [Project 3](Projects/Project_3.md)

---

## Project 4: Iranian Transactions (Improving Data)

**Code:**

**Description:**

**Skills:** data updating, table joins

**Technology:** MySQL

**Project Duration:**

**Results:**

---

## Project 5: Iranian Transactions (Data Science)

**Code:**

**Description:**

**Skills:** data analysis, regression, prognoses

**Technology:** Python (Pandas, Scipy, Matplotlib)

**Results:**

---

## Project 6: Iranian Transactions (Visualizations)

**Description:**

**Skills:** data visualization

**Technology:** Tableau, Power-BI

**Results:**

**Project Statistics:**

**More about the Project:**
