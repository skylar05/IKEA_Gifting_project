<div align="center">
  <img src="Images/IKEA%20Logo.png" alt="IKEA Gifting educational project logo" width="180" />
  <h1>IKEA Gifting</h1>
  <h3>Customer Analytics &amp; RFM Segmentation</h3>
  <p>From retail transactions to customer insights with SQL, Python, and Power BI.</p>
  <p>
    <img src="https://img.shields.io/badge/SQL-Server-CC2927?style=flat-square" alt="SQL Server" />
    <img src="https://img.shields.io/badge/Python-pandas-3776AB?style=flat-square" alt="Python and pandas" />
    <img src="https://img.shields.io/badge/Power_BI-DAX-F2C811?style=flat-square" alt="Power BI and DAX" />
    <img src="https://img.shields.io/badge/Project-Educational-0058A3?style=flat-square" alt="Educational portfolio project" />
  </p>
  <p>
    <a href="#overview">Overview</a> ·
    <a href="#dashboard">Dashboard</a> ·
    <a href="#quick-start">Quick Start</a> ·
    <a href="#project-files">Project Files</a> ·
    <a href="#methodology">Methodology</a> ·
    <a href="#credits-and-data-source">Credits</a>
  </p>
  <p>
    <a href="IKEA%20Customer%20Analytics.pbix"><b>Open Power BI Report</b></a> ·
    <a href="RFM_segmentation.ipynb"><b>Explore the Notebook</b></a> ·
    <a href="IKEA%20Gifting%20BRD.pdf"><b>Read the Business Requirements</b></a>
  </p>
</div>

> [!NOTE]
> **Educational case study.** IKEA Gifting is a fictional business used for a portfolio project. It is not affiliated with or endorsed by IKEA. The data and metrics describe a public retail dataset, not IKEA's business performance. Visual branding is used for educational design and storytelling.

## Overview

This project follows an analytics workflow for a fictional UK gifting and home decor retailer: define the business questions, clean transaction data in SQL, segment customers in Python, and explore the results in Power BI.

The business objective is to understand **who drives customer value, who may be lapsing, and where retention efforts should focus**.

| Business question | Analytical approach |
| --- | --- |
| Which customers contribute the most value? | RFM scores, segment revenue, and average customer value |
| Which customers have become inactive? | Recency measured against a fixed snapshot and a 90-day inactivity rule |
| How do sales and customers vary over time? | Monthly, quarterly, and yearly dashboard views |
| How do markets and segments differ? | Country, segment, and churn-status filters |

### At a glance

| Cleaned rows loaded in the saved notebook | Customer segments | Inactivity rule | Report pages |
| :---: | :---: | :---: | :---: |
| **1,033,036** | **6** | **Recency > 90 days** | **3** |

The row count comes from the notebook's saved import output, before its customer and quantity filters. It is a transaction-row count, not a customer count.

## Workflow


~~~mermaid
flowchart LR
    A[Business requirements] --> B[SQL cleaning and validation]
    B --> C[Cleaned CSV]
    C --> D[Python RFM segmentation]
    D --> E[Excel export]
    E --> F[Power BI report]
~~~

## Dashboard

A three-page walkthrough of the actual Power BI report, presented as a visual story: **navigate → understand the business → explore customer segments**. The analytical screenshots use **All** for every slicer. Click an image to view it at full size.

### 01 · Home

**Start with the business story.** The landing page connects the Business Overview and RFM Analysis views and explains the customer metrics used throughout the report.

[![Actual Power BI Home page with navigation cards and key metrics glossary](Images/dashboard-home.png)](Images/dashboard-home.png)

### 02 · Business Overview

**See performance at a glance.** The unfiltered report displays **5,881 customers**, **$17.37M total revenue**, **50.86% inactivity-based churn**, and **$2,954 average customer value**, as formatted in the dashboard.

[![Actual Power BI Business Overview with customer KPIs, segment revenue, retention breakdown, and monthly, quarterly, and yearly revenue charts](Images/dashboard-business-overview.png)](Images/dashboard-business-overview.png)

Compare segment revenue and retention status, then explore the monthly, quarterly, and yearly views. The revenue/customer toggle supports two perspectives on the business.

### 03 · RFM Analysis

**Turn customer behavior into segment-level insight.** The report shows all six segments, their customer counts, revenue, and average R/F/M scores, alongside customer value comparisons and the displayed churn time views.

[![Actual Power BI RFM Analysis with six customer segments, RFM scores, average customer value, and churn charts](Images/dashboard-rfm-analysis.png)](Images/dashboard-rfm-analysis.png)

In this view, **Champions include 1,291 customers and $11,836,648 in revenue**. Use the segment and country views to compare customer value. RFM membership and the inactivity flag are calculated at the fixed snapshot date described in [Methodology](#methodology).

### Report Details


The interactive report is available as [IKEA Customer Analytics.pbix](IKEA%20Customer%20Analytics.pbix). Download it and open it in **Power BI Desktop**; GitHub does not provide an interactive PBIX preview.

| Page | What it shows |
| --- | --- |
| **Home** | Navigation and definitions of Recency, Frequency, Monetary value, and churn |
| **Business Overview** | Customer and revenue KPIs, churn, average customer value, segment breakdowns, and time trends |
| **RFM Analysis** | Segment performance, customer counts, revenue, average R/F/M scores, and customer value comparisons |

The report supports country, time, segment, and churn-status exploration. Its blue and yellow design assets are included in [Images](Images/) and [IKEA Project Theme.json](IKEA%20Project%20Theme.json).

<details>
<summary><b>View the included report layout assets</b></summary>

These PNG files are background templates for the Power BI pages. Charts, measures, and filters are supplied by the PBIX report.

**Business Overview layout**

![Business Overview background template](Images/IKEA%20Overview%20Page.png)

**RFM Analysis layout**

![RFM Analysis background template](Images/IKEA%20RFM.png)

</details>

<details>
<summary><b>Reference findings from the original project write-up</b></summary>

The original tutorial documentation reports the following findings. These are reference results; refresh the report and check its filters before quoting them for a reproduced run.

- Champions account for roughly **22% of customers** and close to **68% of revenue**.
- The reported overall inactivity-based churn rate is **50.86%**.
- Average customer value differs substantially between Lost customers and Champions.
- Revenue has seasonal peaks in Q4.

Possible business responses include protecting high-value relationships, prioritizing reactivation for At Risk customers, and planning campaigns around seasonal demand. These are suggested actions, not measured campaign outcomes.

</details>

## Quick Start

### 1. Explore the existing report

1. Download this repository using **Code → Download ZIP**, or clone it:

   ~~~bash
   git clone https://github.com/skylar05/IKEA_Gifting_project.git
   cd IKEA_Gifting_project
   ~~~

2. Open [IKEA Customer Analytics.pbix](IKEA%20Customer%20Analytics.pbix) in Power BI Desktop.
3. To refresh it, update the source path for [EcommerceDashboardData.xlsx](EcommerceDashboardData.xlsx) to your local copy in Power Query / Data source settings, then refresh.

### 2. Reproduce the Python analysis

Install Python with pandas, an Excel writer, and a notebook environment:

~~~bash
python -m pip install pandas openpyxl jupyterlab
python -m jupyterlab
~~~

1. Extract [Retail Cleaned.zip](Retail%20Cleaned.zip) and place **Retail Cleaned.csv** beside [RFM_segmentation.ipynb](RFM_segmentation.ipynb), or update the notebook's input path.
2. Open the notebook and run the cells in order. It reads a headerless CSV with **10 columns**:

   ~~~text
   Invoice, StockCode, Description, Quantity, InvoiceDate,
   Price, Customer_ID, Country, SourceSheet, RowNum
   ~~~

3. The final cell writes **EcommerceDashboardData.xlsx** in the working directory. It replaces a file with the same name, so use a separate working copy if you want to retain the supplied export.
4. Refresh the Power BI report against the generated Excel file.

### 3. Rebuild the SQL cleaning stage

Use the raw data in [IKEA Gifting Dataset](IKEA%20Gifting%20Dataset/IKEA%20Gifting%20Dataset/) or the original UCI dataset, then follow [Retail queries.sql](Retail%20queries.sql) in SQL Server / SSMS. Match your imported table names to those used in the script, review its validation queries, and export the cleaned data in the notebook's expected column order above.

## Project Files

| File or directory | Purpose |
| --- | --- |
| [IKEA Gifting BRD.pdf](IKEA%20Gifting%20BRD.pdf) / [DOCX](IKEA%20Gifting%20BRD.docx) | Business questions, scope, and requirements |
| [Retail queries.sql](Retail%20queries.sql) | SQL cleaning, validation, and exploration |
| [Retail Cleaned.zip](Retail%20Cleaned.zip) | Cleaned data archive for the notebook |
| [RFM_segmentation.ipynb](RFM_segmentation.ipynb) | Customer aggregation, scoring, segmentation, and Excel export |
| [EcommerceDashboardData.xlsx](EcommerceDashboardData.xlsx) | Transaction data enriched with customer-level RFM attributes |
| [IKEA Customer Analytics.pbix](IKEA%20Customer%20Analytics.pbix) | Interactive Power BI report |
| [IKEA Project Theme.json](IKEA%20Project%20Theme.json) | Power BI visual theme |
| [Images/](Images/) | Logo and dashboard background templates |
| [IKEA Gifting Dataset/](IKEA%20Gifting%20Dataset/IKEA%20Gifting%20Dataset/) | Source dataset files |

## Methodology

### RFM definitions

The notebook uses **2011-12-10** as its fixed snapshot date and keeps rows where the customer identifier is present and quantity is positive.

| Dimension | Definition | Scoring direction |
| --- | --- | --- |
| **Recency** | Days since the customer's latest invoice, relative to the snapshot date | Fewer days → higher score |
| **Frequency** | Number of distinct invoices per customer | More invoices → higher score |
| **Monetary** | Sum of Quantity × Price per customer | More value → higher score |

Each dimension receives a score from **1 to 5** using pandas quantiles. Frequency uses `rank(method='first')` before quantile scoring to handle repeated invoice counts.

### Segment rules

Rules are applied in the following order; the first matching rule determines the segment.

| Segment | Rule | Example retention focus |
| --- | --- | --- |
| **Champions** | R ≥ 4, F ≥ 4, M ≥ 4 | Reward and retain valuable relationships |
| **Loyal** | R ≥ 3, F ≥ 3, after Champions | Encourage repeat purchases |
| **At Risk** | R ≤ 2, F ≥ 3 | Test targeted reactivation |
| **New** | R ≥ 4, F ≤ 2 | Support a second purchase |
| **Needs Attention** | R = 3, F ≤ 2 | Re-engage before inactivity grows |
| **Lost** | All remaining customers | Evaluate selective win-back efforts |

### Metric interpretation

- **Churn is a rule-based inactivity flag:** `Recency > 90`, not a predictive model or observed cancellation.
- RFM attributes are calculated once at the snapshot date, then merged onto transaction rows. Time filters do not recalculate historical RFM membership.
- Use **distinct Customer_ID counts** for customer KPIs. Customer-level Monetary values repeat after the merge; sum the transaction-level **Revenue** field for sales totals.
- Revenue reflects the notebook's retained positive-quantity transactions. It should not be interpreted as audited net sales after all returns and adjustments.

## Tech Stack

| Tool | Role |
| --- | --- |
| **SQL Server / SSMS** | Import, type conversion, cleaning, deduplication, and validation |
| **Python / pandas** | RFM aggregation, quantile scoring, customer segments, and inactivity flags |
| **Jupyter Notebook** | Analysis workflow and saved execution output |
| **openpyxl** | Excel export support for pandas |
| **Power BI / Power Query / DAX** | Data loading, report measures, filters, and interactive presentation |

## Credits and Data Source

**Repository:** maintained by [skylar05](https://github.com/skylar05).

**Original tutorial and project narrative:** Mansi Goel, [Mansi G. on YouTube](https://www.youtube.com/@Mansi.goel.offical). This repository is an educational implementation; the original tutorial attribution is retained here.

**Dataset:** Online Retail II, UCI Machine Learning Repository, donated by Daqing Chen. The source describes an anonymized UK online retailer selling giftware from December 2009 to December 2011, with 1,067,371 raw transaction rows across two sheets. The original project documentation identifies the dataset license as **CC BY 4.0**; refer to the source dataset's terms when redistributing data. Dataset licensing does not by itself license this repository's code or branding.

<div align="center">
  <a href="#ikea-gifting">Back to top ↑</a>
</div>
