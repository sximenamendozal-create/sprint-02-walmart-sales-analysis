# sprint-02-walmart-sales-analysis
Retail sales performance analysis, KPI development, interactive dashboard, and executive reporting using spreadsheets. TripleTen Sprint 2.

# Walmart – Retail Sales Performance Analysis

## Project Overview

This project was developed as part of Sprint 2 of the TripleTen Data Analytics Bootcamp. It focuses on analyzing Walmart's weekly sales performance during 2012 to generate actionable business insights and support commercial decision-making.

The project integrates data cleaning, data enrichment, KPI development, interactive dashboard design, quality assurance, and executive reporting using spreadsheets.

## Business Context

Walmart's Commercial Management team needs to evaluate sales performance across stores and departments to identify opportunities for budget allocation, inventory optimization, and operational efficiency.

The analysis focuses on understanding which departments generate sales more efficiently, which contribute the most to overall revenue, and how consistent sales performance is.

## Business Questions

- Which departments demonstrated the highest sales efficiency in 2012?
- Which departments contributed the most to total sales?
- Which departments showed greater variability in weekly sales?
- How can these insights support budget and inventory allocation decisions?

## Project Objectives

- Clean and standardize transactional sales data.
- Integrate multiple datasets into a consolidated analytical source.
- Develop relevant business performance indicators.
- Create pivot tables to summarize sales performance.
- Build an interactive dashboard with dynamic KPIs and visualizations.
- Communicate findings through an executive summary.
- Document data quality checks and analytical methodology.

## Dataset Description

| Attribute | Description |
|---|---|
| Company | Walmart |
| Industry | Retail |
| Analysis period | 2012 |
| Granularity | Weekly sales by store and department |
| Data sources | Sales transactions, department catalog, and store catalog |
| Main dimensions | Store, department, date, store type, store size, and holiday indicator |

## Tools and Technologies

- Google Sheets
- Microsoft Excel workbook format
- Spreadsheet formulas and functions
- VLOOKUP
- Pivot tables
- Calculated fields
- Conditional formatting
- Data validation and dropdown menus
- Interactive dashboards
- Descriptive statistics
- Quality Assurance (QA)

## Key Performance Indicators

| KPI | Calculation | Business Purpose |
|---|---|---|
| Total Sales | Sum of weekly sales | Measure overall sales performance. |
| Average Sales | Mean of weekly sales | Understand typical sales performance. |
| Sales per Square Meter | Total sales / Average store size | Evaluate sales efficiency using the project's methodology. |
| Department Sales Share | Department sales / Total sales × 100 | Measure each department's contribution to overall revenue. |
| Standard Deviation | Standard deviation of weekly sales | Measure absolute sales variability. |
| Coefficient of Variation | Standard deviation / Mean × 100 | Evaluate relative sales volatility and consistency. |

## Project Methodology

### 1. Data Cleaning

Preparation and standardization of transactional data, including date formats, monetary values, and relevant analytical fields.

### 2. Data Enrichment

Integration of sales transactions with department and store reference tables using lookup functions.

Additional attributes include department names, store types, and store sizes.

### 3. KPI Development and Data Aggregation

Creation of pivot tables and calculated metrics to evaluate sales performance, efficiency, contribution, and volatility.

### 4. Interactive Dashboard Development

Development of a dynamic dashboard that allows users to select a store or department and review relevant performance indicators.

The dashboard combines KPIs, visualizations, dropdown menus, and conditional formatting to facilitate business interpretation.

### 5. Executive Reporting

Preparation of an executive summary using the Context–Finding–Implication (CFI) framework.

- **Context:** Establish the business question and analytical scope.
- **Finding:** Present the relevant analytical result and supporting evidence.
- **Implication:** Explain the business impact and potential actions.

### 6. Quality Assurance

Documentation of data quality validations designed to identify:

- Missing department assignments.
- Negative or missing sales values.
- Invalid store sizes.
- Potential inconsistencies in calculations.
- Data integrity and dashboard functionality.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| README | Project documentation, KPI definitions, and QA validations. |
| Resumen | Executive summary and business recommendations. |
| Dashboard | Interactive dashboard displaying key performance indicators. |
| Pivot | Pivot tables and aggregated performance metrics. |
| clean_ventas | Cleaned, enriched, and consolidated sales dataset. |
| raw_ventas | Original weekly sales transactions. |
| raw_departamento | Department reference table. |
| raw_tiendas | Store reference table. |

## Skills Demonstrated

- Data cleaning and transformation
- Data integration and enrichment
- Business intelligence
- KPI development
- Descriptive statistics
- Retail performance analysis
- Interactive dashboard design
- Data visualization
- Quality Assurance
- Executive reporting
- Business-oriented analytical thinking

## Project Deliverable

The complete spreadsheet analysis is available in the following workbook:

`Walmart_2012_Sales_Analysis.xlsx`

The workbook contains the analytical methodology, supporting calculations, dashboard, and executive summary.

## About This Project

This is an educational project completed as part of the TripleTen Data Analytics Bootcamp, designed to simulate a real-world retail business analysis scenario.

## Author

**Ximena Mendoza**

Data Analytics Portfolio | TripleTen Bootcamp

Sprint 02 – Retail Sales Performance and Executive Reporting
