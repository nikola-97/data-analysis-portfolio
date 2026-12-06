## Project Overview

**Context:** The main objective of this project is to visualize the relationships among savings, credit amount, credit duration, credit risk, installment rate, investment purposes, and selected demographic characteristics of borrowers. 

**Outcome:** The findings demonstrate that effective data visualization helps clarify patterns and relationships within the dataset, thereby supporting more accurate assessments and informed decision-making.


## Table of Contents

1. [General Information](#1-general-information)
2. [Columns' Definitions](#2-columns-definitions)
3. [Power BI: Diagrams & Comments](#3-power-bi-diagrams--comments)
4. [Tableau: Diagrams & Comments](#4-tableau-diagrams--comments)
5. [Key Insights](#5-key-insights)
6. [Limitations & Future Enhancements](#6-limitations--future-enhancements)
7. [Author](#7-author)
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

## 2. Columns' Definitions

| Index | Column Name | Definition |
|-------|-------------|------------|
| 1 | `status` | status of existing checking account in DM (Deutsche Mark) |
| 2 | `duration` | duration in months for the loan/credit, duration range: 4 - 72 |
| 3 | `credit_history` | credit history of the applicant |
| 4 | `purpose` | purpose of the credit |
| 5 | `amount` | credit amount of the loan |
| 6 | `savings` | status of savings account in DM (Deutsche Mark) |
| 7 | `employment_duration` | present employment since |
| 8 | `installment_rate` | payment-to-income ratio in percentage of disposable income |
| 9 | `personal_status_sex` | categories with personal status and sex |
| 10 | `other_deptors` | secondary obligators / guarantors |
| 11 | `present_residence` | present residence since |
| 12 | `property` | possible collateral for loan |
| 13 | `age` | age in years, age range: 19 - 75 |
| 14 | `other_installment_plans` | other installment plans |
| 15 | `housing` | indicator of the current housing |
| 16 | `number_credits` | number of existing credits at this bank |
| 17 | `job` | int64 | categories of job |
| 18 | `people_liable` | number of people being liable to provide maintenance for |
| 19 | `foreign_worker` | flag indicating foreign worksers |
| 20 | `credit_risk` | Low Risk for customers that properly paid the loan, High Risk otherwise |

---

## 3. Power BI: Diagrams & Comments

### Dashboard Overview

<img width="764" height="431" alt="image" src="https://github.com/user-attachments/assets/62c0de72-dd7e-4901-82a7-2223dc07974c" />

2.1

### Average Credit Amount (in DM)

<img width="692" height="422" alt="image" src="https://github.com/user-attachments/assets/8521f76b-d3a2-4d55-87e1-67c29e54c42a" />

2.2

The Y-axis displays the average credit amount of borrowers while the X-axis represents the age groupings. Each bar demonstrates the investment purposes for the given age group. Especially when analyzing consumer behavior, this bar chart helps to understand which are the investment purposes of loans. In the context of banking management, one could derive important information about loan demand and investment preferences across age groups. 

Debtors from the age group 30-39 seem to be the ones who invest the most. Surprisingly, debtors aged between 60-68 years show the highest average investment of 14.8k Deutsche Mark (DM) for buisness purposes.  

Importantly, one would automatically ask questions concerning the interaction between financial and demographic factors. 
Diagram 2.3 (below) demonstrates to what extent average credit amount differs across Sex/Martial Status by Savings:

<img width="767" height="353" alt="image" src="https://github.com/user-attachments/assets/fdaf9f03-4c25-4f5e-9714-37e1bcc375ad" />

2.3

...

### Relationship of Savings, Credit Risk, Loan Duration and Credit History across Age Groups

<img width="499" height="323" alt="image" src="https://github.com/user-attachments/assets/59eb5cd8-d9ca-42c6-a657-92dea0cdfdb4" />

2.4.1 

Within the same age group, borrowers classified as high risk generally have higher average credit amounts than borrowers classified as low risk. One could suggest that larger credit amounts may be associated with increased credit risk independent of age. By adding Loan Duration the diagram in 2.4.1 changes to:

<img width="721" height="404" alt="image" src="https://github.com/user-attachments/assets/363f0c40-4640-46c9-a3e8-15d9c3f26898" />

2.4.2

...

<img width="718" height="397" alt="image" src="https://github.com/user-attachments/assets/bab0a089-5f26-402f-9e8e-b52f79103183" />

2.4.3

...

<img width="719" height="405" alt="image" src="https://github.com/user-attachments/assets/4a34d198-5a72-4b0e-811f-f6f7ccb75adf" />

2.4.4

...


Borrowers aged 30-39:

<img width="722" height="404" alt="image" src="https://github.com/user-attachments/assets/22ce8f3f-28d3-4ba6-8768-9db4410a27e3" />

2.4.5

...

<img width="721" height="400" alt="image" src="https://github.com/user-attachments/assets/4439a85b-1bb5-429f-a20b-e0ece594abfe" />

2.4.6

...

### Average Loan Duration (in months) 

<img width="459" height="324" alt="image" src="https://github.com/user-attachments/assets/5cd70791-a2d4-4689-b1c1-76c784520230" />

2.5

Figure 2.5 presents the average loan duration by age group. The value shown in the center of the donut chart (20.9 months) indicates the overall mean loan duration across all age groups.

<img width="336" height="257" alt="image" src="https://github.com/user-attachments/assets/eba36d84-8643-482e-b0a7-25375752af27" />

2.6

The tree map (2.6) depicts the average loan duration by housing status and credit risk. Although it is not very informative on its own, together with the other diagrams it provides an additional representation of credit risk.

---

## 4. Tableau: Diagrams & Comments

...

---

## 5. Key Insights

...

---

## 6. Limitations & Future Enhancements

### Limitations


### Enhancements

Future Enhancements could manipulate/correct the dataset in terms of credit risk classification. 

---

## 7. Author

**Nikola Richev**

Currently looking for a job as (Junior) Data Analyst/Scientist (Consultant).

- 🔗 You can find me on [LinkedIn](www.linkedin.com/in/nikola-richev-1347a6443)

---

*Last updated: 06.12.2026*
