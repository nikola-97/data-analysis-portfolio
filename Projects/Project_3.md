## Project Overview

**Context:** The main objective of this project is to visualize the relationships among savings, credit amount, credit duration, credit risk, installment rate, investment purposes, and selected demographic characteristics of borrowers. 

**Outcome:** The findings demonstrate that effective data visualization helps clarify patterns and relationships within the dataset, thereby supporting more accurate assessments and informed decision-making.


## Table of Contents

1. [General Information](#1-general-information)
2. [Columns' Definitions](#2-columns-definitions)
3. [Power BI: Diagrams & Comments](#3-power-bi-diagrams--comments)
4. [Tableau: Diagrams & Comments](#4-tableau-diagrams--comments)
5. [Key Insights](#5-key-insights)
6. [Author](#6-author)
---

## 1. General Information

### Tools

| Category | Tool(s) Used |
|----------|-------------|
| Data Storage | CSV |
| Data Processing | Power BI, PowerQuery, Python (Pandas), Tableau |

### Data Workflow

1. **Source:** Kaggle, [German Credit Data](https://www.kaggle.com/datasets/jumpingdino/german-credit-dataset)
2. **Data Transformation with PowerQuery and Python:** As part of the data preprocessing procedure, column names were translated into English, the telephone_number variable was excluded, and numerical encodings were recoded into verbally descriptive categories. These modifications were implemented to improve dataset readability and minimize potential statistical confusion. The same transformation process was conducted using Python to ensure consistency and reproducibility.
3. **Dividing the Age column into Age Groups in Power BI**
4. **Manipulating the dataset:** In the original dataset, savings were reported in categorical intervals (0-100 DM, 200-500 DM, 500-1,000 DM, and 1,000 DM or more). For visualization purposes, each category was converted into a single representative value using its midpoint. This approach assumes that the calculated midpoints (e.g., (0 + 200)/2 = 100) provide a reasonable approximation of the underlying savings amounts, thereby enabling a more intuitive representation of the relationships observed in the data.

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

3.1

### Average Credit Amount (in DM)

<img width="692" height="422" alt="image" src="https://github.com/user-attachments/assets/8521f76b-d3a2-4d55-87e1-67c29e54c42a" />

3.2

The Y-axis displays the average credit amount of borrowers while the X-axis represents the age groupings. Each bar demonstrates the investment purposes for the given age group. Especially when analyzing consumer behavior, this bar chart helps to understand which are the investment purposes of loans. In the context of banking management, one could derive important information about loan demand and investment preferences across age groups. 

Debtors from the age group 30-39 are the ones who invest the most. Surprisingly, debtors aged between 60-68 years show the highest average investment of 14.8k Deutsche Mark (DM) for buisness purposes.  

Importantly, one would automatically ask questions concerning the interaction between financial and demographic factors. 
Diagram 3.3 (below) demonstrates to what extent average credit amount differs across Sex/Martial Status by Savings:

<img width="767" height="353" alt="image" src="https://github.com/user-attachments/assets/fdaf9f03-4c25-4f5e-9714-37e1bcc375ad" />

3.3

One limitation of this analysis is the ambiguous structure of certain sex-status categories, such as *female: non-single/male: single*. Because multiple demographic groups are combined into a single category, interpreting differences in average credit amounts becomes difficult. For instance, this category records the highest average credit amount (approximately 3.2k DM) among individuals with savings of roughly 300 DM.

The visualization also reveals notable patterns among *divorced/separated* and *married/widowed men*, who receive comparatively high credit amounts despite representing groups with substantially different savings levels. While these findings may reflect broader socioeconomic dynamics, the dataset does not provide sufficient information to determine the factors driving these differences. Consequently, the results should be interpreted as exploratory observations rather than explanatory evidence.

### Relationship of Savings, Credit Risk, Loan Duration and Credit History across Age Groups

<img width="499" height="323" alt="image" src="https://github.com/user-attachments/assets/59eb5cd8-d9ca-42c6-a657-92dea0cdfdb4" />

3.4.1 

Within the same age group, borrowers classified as high risk generally have higher average credit amounts than borrowers classified as low risk. One could suggest that larger credit amounts may be associated with increased credit risk independent of age. By adding Loan Duration the diagram for borrowers aged 40-49 in 3.4.1 changes to:

<img width="721" height="404" alt="image" src="https://github.com/user-attachments/assets/363f0c40-4640-46c9-a3e8-15d9c3f26898" />

3.4.2

As already mentioned earlier, credit risk assessment is not only based on amount of savings. It depends from additional factors such as loan duration, credit history, number of credit aprovals in the past and their disbursement. Furthermore, *purpose* was added to the diagram (as drill-down) to investigate the risk assessment and to what extent it could be classified as trustworthy. 

<img width="718" height="397" alt="image" src="https://github.com/user-attachments/assets/bab0a089-5f26-402f-9e8e-b52f79103183" />

3.4.3

Among borrowers aged 40-49, an average credit amount of approximately 12 000 DM was classified as low risk despite a recorded delay in repaying previous loans. One possible explanation is the stated loan purpose, retraining, which may have been perceived as less risky than more speculative activities such as stock market investments or entrepreneurial ventures.

Nevertheless, an individual's repayment history remains an important factor in credit risk assessment, particularly for long-term loans with repayment periods of up to 48 months. Delays in previous repayments may indicate a higher probability of future repayment difficulties, making such cases relevant for lenders' risk evaluation processes.
 

<img width="719" height="405" alt="image" src="https://github.com/user-attachments/assets/4a34d198-5a72-4b0e-811f-f6f7ccb75adf" />

3.4.4

From a banking perspective, long-term lending decisions should consider not only the loan purpose and borrower characteristics but also the applicant's credit history. While modern banking systems benefit from regulatory frameworks and liquidity management mechanisms designed to mitigate financial risks, prudent lending practices still require careful consideration of adverse scenarios when assigning risk classifications to different borrower profiles.

**Excursion:** Banks use to perform maturity transformation. This is the process by which banks fund long-term loans with short-term deposits. It is a trade-off between rentability and liquidity.

Borrowers aged 30-39:

<img width="722" height="404" alt="image" src="https://github.com/user-attachments/assets/22ce8f3f-28d3-4ba6-8768-9db4410a27e3" />

3.4.5


<img width="721" height="400" alt="image" src="https://github.com/user-attachments/assets/4439a85b-1bb5-429f-a20b-e0ece594abfe" />

3.4.6

Similarly, among borrowers aged 30-39, an average credit amount of approximately 8,000 DM with a repayment period of 48 months was classified as low risk, despite a previous delay in loan repayment and the existence of two to three active credits at the same bank. 

### Average Loan Duration (in months) 

<img width="459" height="324" alt="image" src="https://github.com/user-attachments/assets/5cd70791-a2d4-4689-b1c1-76c784520230" />

3.5

Figure 2.5 presents the average loan duration by age group. The value shown in the center of the donut chart (20.9 months) indicates the overall mean loan duration across all age groups.

<img width="336" height="257" alt="image" src="https://github.com/user-attachments/assets/eba36d84-8643-482e-b0a7-25375752af27" />

3.6

The tree map (3.6) depicts the average loan duration by housing status and credit risk. Although it is not very informative on its own, together with the other diagrams it provides an additional representation of credit risk.

---

## 4. Tableau: Diagrams & Comments

### Sum vs. Mean Analysis

The interpretation changes considerably depending on the level of aggregation. Sum analysis identifies the most economically significant age group, while mean analysis reveals differences in individual credit behavior. In contrast to the analysis in Power BI, the following diagrams in Tableau focus mainly on summed Credit Amount rather than the average values. The Tableau-part of the analysis contributes therefore to an overall statistical analysis of the *German Credit Dataset* by observing averages as well as summed values.

### Renamed Categories

**Credit History:**
| Original Category Name | Renamed To |
|------------------------|------------|
| all credits at this bank paid back duly | Repaid |
| critical account/other credits elsewhere | External Risk |
| delay in paying off in the past | Past Delay |
| existing credits paid back duly until now | Good Standing |
| no credits taken/all credits paid back duly | Clean History |

**Job:**
| Original Category Name | Renamed To |
|------------------------|------------|
| unemployed/unskilled - non-resident | Unskilled Nonresident |
| unskilled - resident | Unskilled Resident |
| skilled employee/official | Skilled |
| manager/self-employed/highly qualified employee | Managerial |

### Dashboard Overview

<img width="1346" height="722" alt="image" src="https://github.com/user-attachments/assets/949aa420-152d-41c6-88b4-af4248971bdd" />

4.1

### Credit Profiles: Amount (Sum), History, Risk

<img width="1107" height="496" alt="image" src="https://github.com/user-attachments/assets/b6a310e0-16cc-4130-8907-8b3eeb243cf0" />

4.2

The bar chart in 4.2 illustrates the summed credit amount across credit history profiles, divided into credit risk. In every profile the total amount of lended credits is classified as low risk. Profiles with clean credit history indicate the highest summed credit amount for both low and high risk categories, whereas risky profiles show the lowest summed amounts, which is intuitive. 

### Credit Profiles: Amount (Sum) and Risk across Age Groups

<img width="957" height="490" alt="image" src="https://github.com/user-attachments/assets/2c831011-32fa-47cc-b744-646d7b753fb2" />

4.3

As in 4.3 shown, borrowers aged between 30 and 39 recieved the highest low-risk credit amount and the second-highest high-risk credit amount. In contrast, 70 y.o. and older borrowers recieve much less credit amount. The reason is simply the number of borrowers within each age group (see 4.4). Importantly, the youngest age group (19-29) recieves the highest sum of credit amount in total due to its number of borrowers. Further evidence indicated that younger borrowers have higher consumption needs, particularly regarding expenditures for household equipment, furniture, and residential improvements (see 3.2).

<img width="632" height="516" alt="image" src="https://github.com/user-attachments/assets/51d4c11f-e672-46ab-967f-9715b6f10522" />

4.4

### Credit Risk across Age Groups

<img width="1159" height="523" alt="image" src="https://github.com/user-attachments/assets/60d84011-24e8-44be-acba-b9da190ca45c" />

4.5

This visualization shows what part of each age group belongs to the low-risk and high-risk group.

### Box Plot: Credit Amount (Sum) and Employment Duration across Jobs

<img width="1145" height="536" alt="image" src="https://github.com/user-attachments/assets/94bc8a51-d102-45e9-a6ae-29f23805b88d" />

4.6

The box plot indicates substantial differences in loan amounts across job categories. Skilled workers with work experience (WE) of 4 to 7 years exhibit the highest median amount and the greatest variability, suggesting both larger and more dispersed loan values. Managerial workers, having work experience of 1 to 4 years, have intermediate amounts, while unskilled residence (WE of 4 to 7 years) and especially unskilled nonresidence groups (WE of less than a year) show considerably lower median amounts. The distribution for skilled workers appears right-skewed, with relatively high values extending the upper tail.

**Values:**
| Box Plot \ Job | Managerial | Skilled | Unskilled Nonresident | Unskilled Resident |
|----------------|------------|---------|-----------------------|--------------------|
| Upper Whisker | 179 875 | 688 478 | 50 459 | 115 523 |
| Upper Hinge | 179 875 | 471 021 | 29 547 | 115 523 |
| Median | 169 346 | 419 394 | 8 635 | 82 178 |
| Lower Hinge | 125 123 | 325 872 | 4 967 | 72 474 |
| Lower Whisker | 57 792 | 325 872 | 1 299 | 72 474 |

---

## 5. Key Insights

**1. Insight:** Visualizations revealed counterintuitive patterns of credit risk assessment, leading to the conclusion that diagrams contribute to a greater understanding of datasets and the following decision-making process.

**2. Insight:** Both sum and mean analysis illustrated different ways of analysis, supporting the overall understanding of the data.

---

## 6. Author

**Nikola Richev**

Currently looking for a job as (Junior) Data Analyst/Scientist (Consultant).

- 🔗 You can find me on [LinkedIn](www.linkedin.com/in/nikola-richev-1347a6443)

---

*Last updated: 10.12.2026*
