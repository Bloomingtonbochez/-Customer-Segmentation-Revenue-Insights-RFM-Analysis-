# Customer Segmentation Revenue Insights RFM Analysis
## 🔍 Project Overview

This project focuses on customer segmentation using analysis. Goal is to identify high-value customers, at-risk customers, and overall customer behavior pattern to support  business decisions.  Using SQL Server for data transformation and Power BI for visualization, the project builds a complete pipeline from raw data to an interactive dashboard.

## Problem Statement

Businesses often collect large amounts of sales data but struggle to turn it into meaningful insights about customer behavior. Without proper analysis, it becomes difficult to:

Identify high-value customers

Detect customers who are becoming inactive

Understand purchasing patterns over time

Allocate marketing resources effectively

As a result, companies may lose valuable customers, miss revenue opportunities, and make decisions based on assumptions rather than data.
## Objestives

The main goal of this project is to use RFM (Recency, Frequency, Monetary) analysis to transform raw sales data into actionable customer insights.

Specific Objectives:

Combine fragmented sales data into a single structured dataset

Calculate key customer metrics:

Recency (how recently a customer purchased)

Frequency (how often they purchase)

Monetary (how much they spend)

Rank and score customers using a standardized method (deciles)

Segment customers into meaningful groups such as:

Champion

Loyal

At Risk

Inactive

Build a dashboard to visualize customer behavior and revenue contribution

Support data-driven decision making in marketing and customer retention

## 📁 Dataset Description

The dataset consists of monthly sales tables (202501 – 202512) containing:

OrderID

CustomerID

OrderDate

ProductType

OrderValue

## 🛠️ Tools & Technologies

SQL Server (Data cleaning & transformation)
Power BI (Dashboard & visualization)
Excel (Data inspection)

# ⚙️ Project Workflow
## Data Consolidation
Combined multiple monthly sales tables into one unified dataset to ensure consistency and completeness.

## RFM Metrics Calculation

Calculated key customer metrics:

Recency → Days since last purchase

Frequency → Number of transactions

Monetary → Total amount spent

 ## Customer Ranking
Ranked customers based on each metric to understand relative performance:

Recency (most recent customers ranked highest)

Frequency (most frequent buyers ranked highest)

Monetary (highest spenders ranked highest)

## Scoring 

Converted rankings into standardized scores on a scale of 1–10 to allow fair comparison across customers.

Total RFM Score

Combined individual scores into a single RFM score to represent overall customer value.

## Customer Segmentation

## Final Dataset Creation
Produced a final structured table containing all metrics, scores, and segments, ready for visualization and analysis.

## codes
```
--step one combining the tables

IF OBJECT_ID('dbo.Sales_combined', 'U') IS NOT NULL
DROP TABLE dbo.Sales_combined;

SELECT
    OrderID,
    CustomerID,
    OrderDate,
    ProductType,
    OrderValue
INTO dbo.Sales_combined
FROM (
    SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202501]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202502]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202503]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202504]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202505]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202506]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202507]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202508]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202509]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202510]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202511]
    UNION ALL SELECT OrderID, CustomerID, OrderDate, ProductType, OrderValue FROM [202512]
) AS combined;

GO

--- calculate recency,frequency,monetary
--- combine views with cte
IF OBJECT_ID('dbo.sale_metrics', 'V') IS NOT NULL
DROP VIEW dbo.sale_metrics;

GO

CREATE VIEW dbo.sale_metrics AS
WITH RFM AS (
    SELECT
        CustomerID,
        MAX(OrderDate) AS last_orderdate,
        DATEDIFF(DAY, MAX(OrderDate), CAST(GETDATE() AS DATE)) AS Recency,
        COUNT(*) AS Frequency,
        SUM(OrderValue) AS Monetary
    FROM dbo.Sales_combined
    GROUP BY CustomerID
)
SELECT
    CustomerID,
    Recency,
    Frequency,
    Monetary,
    RANK() OVER (ORDER BY Recency ASC) AS R_rank,
    RANK() OVER (ORDER BY Frequency DESC) AS F_rank,
    RANK() OVER (ORDER BY Monetary DESC) AS M_rank
FROM RFM;

GO

--- step 3 assign deciles 10= best 1= worst
IF OBJECT_ID('dbo.RFM_score', 'V') IS NOT NULL
DROP VIEW dbo.RFM_score;

GO

CREATE VIEW dbo.RFM_score AS
SELECT
    *,
    NTILE(10) OVER(ORDER BY R_rank DESC) AS r_score,
    NTILE(10) OVER(ORDER BY F_rank DESC) AS f_score,
    NTILE(10) OVER(ORDER BY M_rank DESC) AS m_score
FROM dbo.sale_metrics;

GO

--- step 4 total score
IF OBJECT_ID('dbo.RFM_totalscores', 'V') IS NOT NULL
DROP VIEW dbo.RFM_totalscores;

GO

CREATE VIEW dbo.RFM_totalscores AS
SELECT
    CustomerID,
    Recency,
    Frequency,
    Monetary,
    r_score,
    f_score,
    m_score,
    (r_score + f_score + m_score) AS rfm_totalscore
FROM dbo.RFM_score;

GO
--step 5 BI ready rfm segement
IF OBJECT_ID('dbo.final_table', 'U') IS NOT NULL
DROP TABLE dbo.final_table;

SELECT
    CustomerID,
    Recency,
    Frequency,
    Monetary,
    r_score,
    f_score,
    m_score,
    rfm_totalscore,
    CASE 
        WHEN rfm_totalscore >= 28 THEN 'Champion'
        WHEN rfm_totalscore >= 24 THEN 'Loyal'
        WHEN rfm_totalscore >= 20 THEN 'Potential Loyal'
        WHEN rfm_totalscore >= 16 THEN 'Promising'
        WHEN rfm_totalscore >= 12 THEN 'Engaged'
        WHEN rfm_totalscore >= 8 THEN 'Requires Attention'
        WHEN rfm_totalscore >= 4 THEN 'At Risk'
        ELSE 'Inactive'
    END AS rfm_segment
INTO dbo.final_table
FROM dbo.RFM_totalscores;

```
## 📊 Dashboard Insights (Power BI)

The dashboard provides:

📌 Customer distribution by segment

📌 Revenue (Monetary) by segment

📌 Average frequency analysis

📌 Identification of high-value vs at-risk customers

Key Insights:
Loyal and Potential Loyal customers contribute a large share of revenue

At Risk customers show declining engagement

Champions represent the most valuable segment

## 📌 Recommendations
Retain high-value customers (Champions & Loyal)-Prioritize them with rewards, exclusive offers, and personalized engagement since they drive most of the revenue.

Nurture potential loyal customers-Encourage repeat purchases through targeted promotions and consistent communication to move them into loyal segments.

Re-engage at-risk customers-Use discounts, reminders, or special campaigns to win them back before they become inactive.

Address inactive customers strategically-Attempt reactivation with strong incentives, but avoid overspending on customers unlikely to return.

Personalize marketing efforts-Tailor campaigns based on RFM segments instead of using a one-size-fits-all approach.

Optimize revenue focus-Allocate more resources to high-performing segments and apply upselling or cross-selling strategies.
Monitor customer behavior continuously

Regularly update RFM analysis to track changes and adjust strategies accordingly.



