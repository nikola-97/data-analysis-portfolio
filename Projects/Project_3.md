## Project Overview

**Context:** The main objective of this project is to visualize the relationships among savings, credit amount, credit duration, credit risk, installment rate, investment purposes, and selected demographic characteristics of borrowers. 

**Outcome:** The findings demonstrate that effective data visualization helps clarify patterns and relationships within the dataset, thereby supporting more accurate assessments and informed decision-making.


## Table of Contents

1. [General Information](#1-general-information)
2. [Power BI: Diagramms & Comments](#2-power-bi-diagramms--comments)
3. [Tableau: Diagramms & Comments](#3-tableau-diagramms--comments)
4. [Key Insights](#4-key-insights)
5. [Limitations & Future Enhancements](#5-limitations--future-enhancements)
6. [Author](#6-author)
---

## 1. General Information

### Tools

| Category | Tool(s) Used |
|----------|-------------|
| Data Storage | CSV |
| Data Processing | Power BI, PowerQuery, Python (Pandas) |

### Data Workflow

1. **Source:** Kaggle, [German Credit Data](https://www.kaggle.com/datasets/jumpingdino/german-credit-dataset)
2. **Data Transformation with PowerQuery:**
3. **Dividing the Age column into Age Groups:**
4. **Manipulating the dataset:**

---

## 2. Power BI: Diagramms & Comments

### Dashboard Overview

<img width="764" height="431" alt="image" src="https://github.com/user-attachments/assets/62c0de72-dd7e-4901-82a7-2223dc07974c" />

2.1

### Average Credit Amount (in DM)

<img width="692" height="422" alt="image" src="https://github.com/user-attachments/assets/8521f76b-d3a2-4d55-87e1-67c29e54c42a" />

2.2

The Y-axis displays the average credit amount of borrowers while the X-axis represents the age groupings. Each bar demonstrates the investment purposes for the given age group. Especially when analyzing consumer behavior, this bar chart helps to understand which are the purposes of loan investment. In the context of banking management, one could derive important information about loan demand and investment preferences across age groups. 

Debtors from the age group 30-39 seem to be the ones who invest the most. Surprisingly, debtors aged between 60-68 years show the highest average investment of 14.8k Deutsche Mark (DM) for buisness purposes.  

Importantly, one would automatically ask questions concerning the interaction between financial and demographic factors. 
Diagramm 2.3 below demonstrates to what extent average credit amount differs across Sex/Martial Status by Savings:

<img width="767" height="353" alt="image" src="https://github.com/user-attachments/assets/fdaf9f03-4c25-4f5e-9714-37e1bcc375ad" />

2.3

...

### Relationship of Savings, Credit Risk, Loan Duration and Credit History across Age Groups

<img width="499" height="323" alt="image" src="https://github.com/user-attachments/assets/59eb5cd8-d9ca-42c6-a657-92dea0cdfdb4" />

2.4 

Within the same age group, borrowers classified as high risk generally have higher average credit amounts than borrowers classified as low risk. One could suggest that larger credit amounts may be associated with increased credit risk independent of age. By adding Loan Duration the diagramm in 2.4 changes to:

### Average Loan Duration (in months) 

<img width="459" height="324" alt="image" src="https://github.com/user-attachments/assets/5cd70791-a2d4-4689-b1c1-76c784520230" />

2.5

...

<img width="336" height="257" alt="image" src="https://github.com/user-attachments/assets/eba36d84-8643-482e-b0a7-25375752af27" />

2.6

...

---

## 3. Tableau: Diagramms & Comments

...

---

## 4. Key Insights

...

---

## 5. Limitations & Future Enhancements

### Limitations


### Enhancements

Future Enhancements could manipulate/correct the dataset in terms of credit risk classification. 

---

## 6. Author

**Nikola Richev**

Currently looking for a job as (Junior) Data Analyst/Scientist (Consultant).

- 🔗 You can find me on [LinkedIn](www.linkedin.com/in/nikola-richev-1347a6443)

---

*Last updated: 04.12.2026*
