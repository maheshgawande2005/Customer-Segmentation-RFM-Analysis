# Customer Segmentation & RFM Analysis

## 📄 Project Report

[View Customer Segmentation & RFM Analysis Report (PDF)](https://github.com/maheshgawande2005/Customer-Segmentation-RFM-Analysis/blob/main/Customer_Segmentation_and_RFM_Analysis_Project_Report.pdf)

## 1. Project Overview

This project focuses on analyzing online retail transaction data to understand customer purchasing behaviour, identify valuable customer groups, and develop data-driven customer retention strategies.

Using Python and Power BI, I performed data cleaning, exploratory data analysis (EDA), Recency-Frequency-Monetary (RFM) analysis, customer scoring, and customer segmentation.

The objective is to help businesses understand:

- Who their most valuable customers are.
- Which customers purchase frequently.
- Which customers have not purchased recently.
- Which customer segments generate the most revenue.
- What marketing and retention strategies can be implemented for different customer groups.

## 2. Business Problem

Businesses often have thousands of customers with different purchasing behaviours. Treating every customer equally can result in ineffective marketing campaigns and missed revenue opportunities.

This project addresses the following business questions:

1. Which customer segments generate the highest revenue?
2. Who are the most valuable customers?
3. Which customers are potentially at risk of becoming inactive?
4. How are customers distributed across different segments?
5. Which customer groups should receive targeted marketing campaigns?
6. How can customer purchasing behaviour support retention strategies?

## 3. Dataset Description

**Dataset:** Online Retail II

The dataset contains online retail transaction records covering two years.

The original Excel workbook contains two sheets:

- Year 2009-2010
- Year 2010-2011

**Original dataset size:** 1,067,371 transaction rows.

### Dataset columns

| Column | Description |
|---|---|
| Invoice | Invoice number identifying a transaction |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Transaction date and time |
| Price | Unit price |
| Customer ID | Unique customer identifier |
| Country | Customer's country |

Additional columns created during analysis:

- Revenue
- Month

**Revenue calculation:**

Revenue = Quantity × Price

## 4. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI
- DAX (Power BI measures and calculations)

## 5. Data Cleaning & Preprocessing

The original dataset was inspected and cleaned using Pandas.

### Cleaning steps

1. Combined the two Excel sheets into a single DataFrame.
2. Removed records with missing Customer IDs.
3. Identified and removed duplicate transactions.
4. Identified cancelled invoices using invoice numbers beginning with `C`.
5. Excluded cancelled transactions.
6. Removed records with non-positive quantities.
7. Removed records with non-positive prices.
8. Converted InvoiceDate into datetime format.
9. Converted Customer ID into integer format.
10. Created a Revenue column.
11. Created a Month column for monthly revenue analysis.

### Data cleaning results

| Metric | Result |
|---|---:|
| Original transaction rows | 1,067,371 |
| Missing Customer IDs identified | 243,007 |
| Duplicate rows identified | 26,479 |
| Cancelled invoice rows identified | 18,390 |
| Non-positive quantity rows after cancellation filtering | 0 |
| Non-positive price rows after cancellation filtering | 70 |
| Final cleaned transaction rows | 779,425 |

*The counts above follow the notebook's sequential cleaning process. They should not be added together because the filters are applied at different stages.*

### Final validation

- Missing values in the cleaned dataset: 0
- Duplicate rows in the cleaned dataset: 0
- Final cleaned records: 779,425

## 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand overall business performance and identify revenue patterns.

### Overall business performance

| Metric | Result |
|---|---:|
| Total Revenue | £17,374,804.27 |
| Total Orders | 36,969 |
| Total Customers | 5,878 |
| Unique Products | 4,631 |
| Average Order Value | £469.98 |

### Key EDA findings

**Monthly Revenue**

- November 2010 generated the highest monthly revenue.
- Revenue for November 2010 was approximately £1,166,460.02.

**Top Revenue-Generating Product**

- Regency Cake Stand 3 Tier.
- Revenue: £277,656.25.

**Top Revenue-Generating Country**

- United Kingdom.
- Revenue: approximately £14,389,234.92.
- Contributed approximately 82.82% of total revenue.

**Highest Revenue-Generating Customer**

- Customer ID: 18102.
- Total Revenue: £580,987.04.

These findings highlight the importance of understanding product performance, geographical revenue distribution, and high-value customers.

## 7. RFM Analysis

RFM analysis was used to evaluate customers based on three purchasing dimensions.

### Recency (R)

Measures how recently a customer made a purchase.

Calculation:

Snapshot Date − Customer's Last Purchase Date

A lower Recency value indicates a more recent purchase.

### Frequency (F)

Measures how frequently a customer makes purchases.

Calculation:

Number of Unique Invoices per Customer

A higher Frequency value indicates more repeat purchases.

### Monetary (M)

Measures how much a customer has spent.

Calculation:

Sum of Revenue per Customer

A higher Monetary value indicates greater historical spending.

### RFM scoring

Customers were assigned scores from 1 to 5 using quintile-based scoring.

| Metric | Score Interpretation |
|---|---|
| Recency | 5 = Most recent purchase |
| Frequency | 5 = Highest purchase frequency |
| Monetary | 5 = Highest spending |

The Recency scoring direction was reversed because lower recency values represent better customer engagement.

The three individual scores were combined into an RFM Score.

Example:

- 555: High Recency score, high Frequency score, high Monetary score.
- 111: Low scores across all three dimensions.
- 255: Less recent customer with high frequency and monetary scores.

## 8. Customer Segmentation

Customers were classified into seven segments using rule-based RFM segmentation.

| Customer Segment | Segmentation Logic |
|---|---|
| Champions | R ≥ 4, F ≥ 4, M ≥ 4 |
| At Risk | R ≤ 2, F ≥ 3 |
| Loyal Customers | F ≥ 4, M ≥ 3 |
| New Customers | R ≥ 4, F ≤ 2 |
| Big Spenders | M = 5 |
| Lost Customers | R ≤ 2, F ≤ 2 |
| Others | Customers not matching the above rules |

**Note:** The segmentation conditions are evaluated in order. When a customer satisfies multiple conditions, the first matching rule determines the assigned segment. Big Spenders therefore represents customers with M = 5 who were not assigned to an earlier segment.

### Customer distribution

| Segment | Customers | Percentage |
|---|---:|---:|
| Lost Customers | 1,510 | 25.69% |
| Champions | 1,297 | 22.07% |
| Others | 1,103 | 18.76% |
| At Risk | 824 | 14.02% |
| Loyal Customers | 650 | 11.06% |
| New Customers | 443 | 7.54% |
| Big Spenders | 51 | 0.87% |
| **Total** | **5,878** | **100%** |

### Revenue by customer segment

| Segment | Total Revenue |
|---|---:|
| Champions | £11,859,591.50 |
| Loyal Customers | £1,833,826.47 |
| At Risk | £1,589,384.31 |
| Others | £822,583.64 |
| Lost Customers | £562,387.41 |
| New Customers | £392,267.02 |
| Big Spenders | £314,763.92 |

## 9. Key Insights & Findings

### 1. Champions are the most valuable segment

Champions account for 22.07% of customers but generate approximately 68.3% of total revenue.

This indicates that a relatively small customer segment contributes a substantial proportion of business revenue.

### 2. Lost Customers represent the largest customer segment

Lost Customers account for 25.69% of the customer base.

This indicates a significant group of customers with low purchase frequency and long periods since their last purchase.

### 3. Loyal Customers contribute significant revenue

Loyal Customers generate approximately £1.83 million in revenue.

Encouraging repeat purchases and increasing customer engagement could help maintain this revenue contribution.

### 4. At Risk customers represent a retention opportunity

There are 824 customers classified as At Risk.

These customers have relatively high purchase frequency but have not purchased recently according to the RFM scoring rules.

They may represent an opportunity for targeted retention campaigns.

### 5. Revenue is concentrated geographically

The United Kingdom contributes approximately 82.82% of total revenue.

This highlights the importance of the UK market in the analyzed transaction data.

### 6. Customer spending varies significantly across segments

Champions have the highest average Monetary value, followed by Big Spenders and Loyal Customers.

This demonstrates why customer segmentation is more informative than treating all customers as one group.

## 10. Business Recommendations

| Segment | Recommended Business Action |
|---|---|
| Champions | Provide exclusive loyalty rewards, early access to products, and personalized offers. |
| Loyal Customers | Encourage repeat purchases through loyalty programs and product recommendations. |
| At Risk | Launch targeted reactivation campaigns and personalized retention offers. |
| Lost Customers | Analyze historical purchasing behaviour and test win-back campaigns. |
| New Customers | Encourage second purchases through onboarding campaigns and introductory offers. |
| Big Spenders | Provide premium customer experiences and personalized product recommendations. |
| Others | Analyze their purchasing behaviour and identify opportunities to improve engagement. |

### Overall business recommendation

The business should prioritize retaining Champions while developing targeted campaigns for At Risk and Lost Customers.

Customer retention strategies should be evaluated using future purchase behaviour and revenue rather than assuming that every inactive customer will return.

## 11. Power BI Dashboard

An interactive Power BI dashboard was developed to present the RFM analysis and customer segmentation findings.

The dashboard contains four analytical pages:

1. **Overview:** Business performance and customer segment overview.
2. **RFM Matrix:** Exploration of Recency, Frequency, Monetary scores and customer groups.
3. **Retention:** Customer recency and retention-related analysis.
4. **Customers:** Customer-level details and segment exploration.

### Dashboard Screenshot

## Power BI Dashboard

### 1. Overview
![Dashboard Overview](Screenshots/Dashboard_overview.png)

### 2. RFM Matrix
![RFM Matrix](Screenshots/RFM_Matrix_Dashboard.png)

### 3. Retention & Revenue
![Retention and Revenue](Screenshots/Retention_Revenue_Dashboard.png)

### 4. Customer Details
![Customer Details](Screenshots/Customer_Details_Dashboard.png)

The dashboard enables users to explore customer segments, compare purchasing behaviour, and identify customer retention opportunities.

## 12. Project Files

```text
Customer-Segmentation-RFM-Analysis/
│
├── Raw_data/
│   └── online_retail.xlsx
│
├── Data/
│   ├── cleaned_data.csv
│   └── RFM_Final_Data.csv
│
├── Notebook/
│   └── Customer_Segmentation_RFM.ipynb
│
├── Power_Bi/
│   └── Customer_Segmentation_Dashboard.pbix
│
├── Screenshots/
│   └── dashboard.png
│
├── Customer_Segmentation_and_RFM_Analysis_Project_Report.pdf
├── README.md
└── requirements.txt


```

## 13. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Place the original Excel workbook inside the `Raw_data` folder.
4. Open the Jupyter Notebook.
5. Run the notebook cells in order.
6. The notebook generates the cleaned transaction CSV and final RFM CSV.
7. Open the Power BI project file to explore the dashboard.

Make sure the notebook's file paths match your local folder structure.

## 14. Conclusion

This project demonstrates an end-to-end customer analytics workflow, from raw transaction data processing to customer segmentation and interactive business reporting.

By combining Python-based analysis with Power BI visualization, the project identifies valuable customer groups, highlights revenue concentration, and provides actionable recommendations for customer retention and engagement.

The analysis demonstrates how transaction-level data can be transformed into meaningful business insights to support data-driven decision-making.

---

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn | Power BI | Jupyter Notebook