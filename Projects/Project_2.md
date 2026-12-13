## Project Overview

**Context:** Data cleaning is a critical step in the data analysis process, as data quality issues can affect the reliability of subsequent analyses. To demonstrate common cleaning techniques, a purpose-built dataset containing several intentional errors was used. The dataset consists of transaction data collected in Iran during September 2025.

**Outcome:** Resolved key data quality issues including duplicates, missing values, inconsistent formatting, and non-unique identifiers. The final dataset was standardized, validated, and prepared for reliable exploratory and statistical analysis.

## Table of Contents

1. [General Information](#1-general-information)
2. [MySQL: Tables & Comments](#2-mysql-tables--comments)
3. [Handling NULL-Values and Extreme Outliers in SQL](#3-handling-null-values-and-extreme-outliers-in-sql)
4. [Python: Data Frames & Comments](#4-python-data-frames--comments)
5. [Mistakes & Future Enhancements](#5-mistakes--future-enhancements)
6. [Author](#6-author)
---

## 1. General Information

### Tools

| Category | Tool(s) Used |
|----------|-------------|
| Data Storage | CSV |
| Data Processing | MySQL, Python |

### Data Workflow

1. **Source:** Kaggle, [Iranian Transactions](https://www.kaggle.com/datasets/hosseinbadrnezhad/dirty-iranian-transactions-dataset)
2. **Cleaning:** As already mentioned, this dataset was made purposely "unclean" in order to simulate a real-world data cleaning process, which contains the following steps:
   1. Standardization issues (MasterCard vs Master Card, succeed vs success, teh@n vs Tehran)
   2. NULL values
   3. Duplicate transactions
   4. Non-unique ID field
   5. (Extreme outliers)
   6. (Negative transaction values)

**Notice:** The points in parentheses are specific to the context due to the value of the Iranian Rial currency. Extreme outliers and negative transaction values therefore are not subjects of the data cleaning process.


### Data Model & Schema

#### Columns Overview (before)

| Index | Column Name | Data Type in MySQL | Data Type in Python | Description |  
|-------|-------------|--------------------|---------------------|-------------|
| 1 | `status` | text | str | Indicates whether the transaction was a fail or a success. |
| 2 | `time` | text | str | Date and time of the transaction. |
| 3 | `card_type` | text | str | Type of the card used for the transaction. |
| 4 | `city` | text | str | Location or where was the transaction made. |
| 5 | `amount` | double | float64 | Amount of money (Iranian Rial). |
| 6 | `id` | int | int64 | Non-unique transaction ID. |

#### Columns Overview (after)

| Index | Column Name | Data Type in MySQL | Data Type in Python | Description | 
|-------|-------------|--------------------|---------------------|-------------|
| 1 | `status` | text | str | Indicates whether the transaction was a fail or a success. |
| 2 | `card_type` | text | str | Type of the card used for the transaction. | 
| 3 | `city` | text | str | Location or where was the transaction made. | 
| 4 | `amount` | decimal (15,2) | float64 | Amount of money (Iranian Rial). | 
| 5 | `trans_date` | date | datetime64[us] | Date, when the transaction was made. | 
| 6 | `trans_time` | time | object | Time, when the transaction was made. | 
| 7 | `trans_id` | int | index | Unique ID for each transaction, allowing future joins with other datasets. | 

**Row count:** 10.000 rows (raw data); 9.974 rows (cleaned data), 26 duplicated rows in total

**Notice:** Although trans_time was reformatted to resemble a SQL time field, Python classifies the resulting values as objects because it does not support an equivalent standalone time data type in this context.

---

## 2. MySQL: Tables & Comments 

The table below visualizes the iranian_transactions dataset. 

<img width="427" height="292" alt="image" src="https://github.com/user-attachments/assets/15175cc7-0cfe-42c9-a5b7-d13fa9b3465b" />

2.1

The **status** column contained multiple variations of the values *success* and *fail*, resulting in inconsistent categorization. Similar standardization issues were identified in the **card_type** and **city** columns. These inconsistencies were resolved through data cleaning procedures, resulting in a standardized and reliable dataset, as shown in the table below.

<img width="507" height="313" alt="image" src="https://github.com/user-attachments/assets/d260e19d-6110-4c61-9610-215483876cad" />

2.2: **Final Result** (iran_trans_copy1)

---

## 3. Handling NULL-Values and Extreme Outliers in SQL 

### Why?
Extreme outliers and NULL values have to be treated with caution as they are context-specific. Within the dataset, extreme outliers ​​are possible because the value of the Iranian currency is much lower than that of the euro. However, in a different context, extreme values ​​could indicate an error or, for example, represent possible money laundering attempts. 

A really helpful rule for NULL values: Does NULL mean "the value is 0" or "the value is unknown"?
* If it means 0, replace it.
* If it means unknown, keep NULL or rename to *Unknown*.

A NULL value may be replaced with 0 in numerical columns if zero is a meaningful value and the substitution does not distort the analysis. However, replacing missing values with zero can bias aggregation results when the missing value does not truly represent zero. In text columns, NULL values can be replaced with "Unknown" to indicate that the information is unavailable rather than absent.

Therefore, it is essential to first understand the dataset's structure and context so that these specific values ​​can be properly corrected. These decisions are crucial because they determine the quality of the statistical analysis. The statistical analysis, in turn, provides results that inform future decisions. 

### How?
For this reason, and for demonstration purposes, the following steps were taken to make data analysis in Project 4 more interesting:
   1. Check whether NULL values exist;
   2. Check the extreme outliers: Do they appear frequently?
   3. Create a new column called *risk* as indicator for suspicious transactions;
   4. Determine the risk severity by using CASE in SQL;

**Step 1:** NULL values do not exist, except at the bottom of the table, which could be percieved as a placeholder for new rows.

**Step 2: Check the extreme outliers**

<img width="182" height="208" alt="image" src="https://github.com/user-attachments/assets/ddf122ea-3d96-4de8-86ce-6b8cd1f5e69e" />
<img width="184" height="213" alt="image" src="https://github.com/user-attachments/assets/d1ebe39a-4da4-416e-b7e0-2546266370e9" />

left: 3.1 | right: 3.2

Important decisions have to be made regarding the structure of the dataset. Because the dataset is used only for demonstration and the data cleaning process does not rely on specific guidelines (such as working place reglements), the extreme outliers will be categorized based on risk level. By doing so, future visualizations will help to understand the dataset in a greater detail, facilitating more space for argumentation. 

**Step 3 & 4: Invent the reliability indicator**

The *risk* column contains the following indicators:

| Value | Indication | Reality Example |
|-------|------------|-----------------|
| 9999999999 | unusually | money fraud, error |
| 0 | no-value | check bank account without withdrawing money |
| -1 | invalid | It is impossible that these are service charges, and besides, such a small amount of money cannot be withdrawn. => invalid |
| -5000 | suspicious | Its frequency is 722 times within a month, always the same amount. => suspicious |
| -999999 | unusually | money fraud, error |
| every other value | no risk | usual transaction amounts |

Unlike *status*, *risk* is not binary. Visually, this would allow to compare status across reliability categories. 

### Result: Table Overview

<img width="566" height="295" alt="image" src="https://github.com/user-attachments/assets/808923c7-7fec-41f4-82f3-2832cf20a060" />

3.3

---

## 4. Python: Data Frames & Comments

That is how the DataFrame of Iranian_Transactions looks like in Python:

<img width="480" height="165" alt="image" src="https://github.com/user-attachments/assets/0527e99c-68c2-4a95-b63d-631e9afda196" />

3.1

And the DataFrame below is the result:

<img width="561" height="394" alt="image" src="https://github.com/user-attachments/assets/70da9f1a-bd96-4a68-b373-483e40bff375" />

3.2

---

## 5. Mistakes & Future Enhancements

### Mistakes
| SQL | Python |
|-----|--------|
| The DISTINCT command did not show all unique values of **card_type** and there was no further investigation. Therefore a card type named as MasterCard existed in the table. | Did not check if there is a time format in Python. Consequently, **trans_time** is being classified as an object. |
| Added a trans_id column without ordering by date and time first. In addition, decisions on handling NULL values and extreme outliers were made after being ready with the *trans_id* column. | Resetting the index before ordering by date and time. Thereafter, the index needed to be reset again. |

### Enhancements
| SQL | Python |
|-----|--------|
| Always make sure that all values are being standardized, and check why DISTINCT does not show every unique value. Furthermore, a pre-established workflow plan is a fundamental component of good organization and clean results. | Reset the index after every other modification that changes the consistent order of the index. |

---

## 6. Author

**Nikola Richev**

Currently looking for a job as (Junior) Data Analyst/Scientist (Consultant).

- 🔗 You can find me on [LinkedIn](www.linkedin.com/in/nikola-richev-1347a6443)

---

*Last updated: 13.12.2026*
