# Market Basket Analysis using Apriori Algorithm

This project implements **Market Basket Analysis** using the **Apriori Algorithm** to discover relationships between items in transactional datasets.  
The goal is to identify **frequent itemsets** and generate **association rules** that reveal purchasing patterns.

This type of analysis is widely used in **retail analytics, recommendation systems, and business intelligence** to improve product placement, marketing strategies, and cross-selling.

---

## Project Overview

Market Basket Analysis helps businesses understand **which products are frequently purchased together**.

Example insight:
Customers who buy **bread and butter** may also be likely to buy **milk**.

Using the **Apriori algorithm**, this project:
- Identifies frequent item combinations
- Calculates support, confidence, and lift
- Generates meaningful association rules

---

## Technologies Used

- **Python**
- **Snowflake**
- **Pandas**
- **Apriori Algorithm**
- **Data Mining Techniques**

---

## Dataset

The dataset used contains **transactional purchase records**, where each row represents items purchased in a single transaction.

Example structure:

| Transaction ID | Items |
|----------------|------|
| 1 | Bread, Milk |
| 2 | Bread, Diapers, Beer |
| 3 | Milk, Diapers, Beer |
| 4 | Bread, Milk, Diapers |

The dataset was cleaned and transformed before applying the Apriori algorithm.

---

## Methodology

The following steps were followed in this project:

### 1 Data Preprocessing
- Cleaned the transactional dataset
- Converted transactions into a suitable format for analysis
- Removed duplicates and handled missing values

### 2 Data Transformation
- Converted transactions into a **binary matrix format**
- Each column represents an item
- Each row represents a transaction

### 3 Frequent Itemset Generation
Applied the **Apriori algorithm** to identify itemsets that satisfy a minimum support threshold.

### 4 Association Rule Mining
Generated rules using:

- **Support**
- **Confidence**
- **Lift**

These metrics help determine the strength of relationships between products.




