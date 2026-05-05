# Data Analytics Knowledge System

**End-to-End Data Analytics Journey — From Foundations to Advanced Analysis**

---

## Tools Used
Excel --- SQL --- R --- Tableau --- 

---

## Project Overview

This knowledge system is designed to guide learners through the complete data analytics process — from understanding raw data to delivering business insights.

It covers:
- Foundations of data
- Data cleaning and preparation
- SQL analysis
- Data visualization
- Statistical concepts
- R programming
- Career and interview preparation

---

## Table of Contents

1. [Foundations](#foundations)
2. [SMART Questions](#smart-questions)
3. [Prepare Data](#prepare-data)
4. [Data Cleaning](#data-cleaning)
5. [SQL Analysis](#sql-analysis)
6. [Data Visualization](#data-visualization)
7. [R Programming](#r-programming)
8. [Capstone Project](#capstone-project)
9. [Career Preparation](#career-preparation)
10. [Interview Questions](#interview-questions)

---

#  Foundations

## What is Data?

Data is raw information that becomes meaningful when analyzed.

### Types of Data

- **Qualitative** → categories (happy, neutral, unhappy)
- **Quantitative** → numbers (revenue, age)
- **Structured** → tables (SQL, Excel)
- **Unstructured** → text, images
- **Semi-structured** → JSON, XML

---

## Tools Ecosystem

| Tool | Best Use |
|------|---------|
| Excel | Small datasets |
| SQL | Large structured data |
| Python/R | Advanced analytics |
| Tableau/Power BI | Visualization |
| Looker Studio | Free dashboards |

---

## File Structure

```
project_name/
├── 01_raw_data/
├── 02_cleaned_data/
├── 03_analysis/
├── 04_visualizations/
└── 05_final_report/
```

---

#  SMART Questions

## Data Analysis Process

1. Ask → Define problem  
2. Prepare → Collect data  
3. Process → Clean data  
4. Analyze → Find patterns  
5. Share → Communicate  
6. Act → Decision making  

---

## SMART Framework

- **S** → Specific  
- **M** → Measurable  
- **A** → Actionable  
- **R** → Relevant  
- **T** → Time-bound  

---

## Types of Questions

- Descriptive  
- Diagnostic  
- Predictive  
- Prescriptive  

---

# Prepare Data

## Data Validation

- Data type check  
- Range validation  
- Format validation  
- Consistency  
- Completeness  

---

## Excel Functions

```excel
=VLOOKUP()
=XLOOKUP()
=INDEX(MATCH())
=COUNTIF()
=SUMIF()
=IF()
```

---

#  Data Cleaning

## Dirty Data Issues

- Missing values  
- Duplicates  
- Inconsistent formatting  
- Incorrect data  
- Outdated data  

---

## SQL Example

```sql
SELECT email, COUNT(*)
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

---

## Cleaning Functions

- TRIM()  
- PROPER()  
- UPPER() / LOWER()  
- SUBSTITUTE()  

---

#  SQL Analysis

## SQL Roadmap

- Beginner → SELECT, WHERE  
- Intermediate → JOIN, GROUP BY  
- Advanced → CTE, Window Functions  
- Expert → Indexing, MERGE  

---

## Example Query

```sql
SELECT customer_id, SUM(amount)
FROM orders
GROUP BY customer_id;
```

---

## JOIN Types

- INNER JOIN  
- LEFT JOIN  
- RIGHT JOIN  
- FULL JOIN  

---

## Window Functions

- ROW_NUMBER()  
- RANK()  
- DENSE_RANK()  
- LAG() / LEAD()  

---

#  Data Visualization

## Chart Types

| Goal | Chart |
|------|------|
| Comparison | Bar |
| Trend | Line |
| Distribution | Histogram |
| Correlation | Scatter |

---

## Best Practices

- Focus on business question  
- Keep visuals simple  
- Highlight key insights  
- Use minimal colors  

---

#  R Programming

```r
mean(x)
median(x)
sum(x)
```

```r
library(dplyr)

df |>
 filter(city == "London") |>
 summarise(avg = mean(amount))
```

---

# Capstone Project

## Steps

1. Define problem  
2. Collect data  
3. Clean data  
4. Analyze  
5. Visualize  
6. Recommend  

---

# Career Preparation

## CV Tips

- Show impact  
- Use metrics  
- Add portfolio links  

---

## Interview Framework

1. Problem  
2. Data  
3. Cleaning  
4. Analysis  
5. Insight  
6. Recommendation  

---

#  Interview Questions

## SQL

- What is JOIN?  
- WHERE vs HAVING?  
- What is index?  
- How to find duplicates?  

---

## Excel

- VLOOKUP vs XLOOKUP  
- Pivot tables  
- Conditional formatting  

---

## Statistics

- Mean, Median, Mode  
- Standard deviation  
- Correlation  
- p-value  

---

#  Author

Jeewan Gurung

---

# ⭐ Support

If you found this useful, give it a ⭐ on GitHub!
