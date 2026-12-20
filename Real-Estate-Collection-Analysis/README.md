# Real Estate Collection Analysis | Power BI

## Project Overview

This project focuses on analyzing installment collections and sales performance across 8 real estate projects using Microsoft Power BI.

The main objective is to help management monitor collected payments, outstanding balances, issued invoices, payment methods, and overall project performance through an interactive report.

## Business Objectives

- Analyze sales and collection performance across 8 real estate projects.
- Monitor collected amounts and outstanding balances.
- Compare cash and bank payment collections.
- Analyze installment performance across 7 installments.
- Track project completion and sold units.
- Compare collection performance across selected date periods.
- Identify outstanding payments and potential collection risks.

## Dataset Overview

The dataset contains information about 8 real estate projects, including:

- 3,088 customer records.
- 73,943 total adopted units across the projects.
- Customer and unit information.
- Unit prices and sales contract details.
- Seven installment columns.
- Payment schedules and payment methods.
- Collected and outstanding amounts.
- Project completion percentages and reporting dates.

## Tools & Technologies

- **Microsoft Power BI** – Data visualization and reporting.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Measures and business calculations.
- **Data Modeling** – Organizing and managing analytical tables.

## Data Cleaning & Preparation

The data preparation process included:

- Removing non-customer control rows from customer tables.
- Separating control totals into a dedicated table.
- Cleaning installment values and payment statuses.
- Handling missing and null values.
- Splitting payment schedules into separate installment percentage columns.
- Standardizing project names and data types.
- Combining the eight project datasets into a unified customer table.

## Dashboard Structure

The Power BI report contains 35 pages:

### Global Pages
1. Home – Main navigation page.
2. Global Summary – Overall comparison of all projects.
3. Collection By Date Summary – OLD vs. NEW collection analysis.

### Project-Level Pages

Each of the 8 projects has four analytical pages:

1. **Overall** – Complete collection and installment performance.
2. **Cash** – Cash payment analysis.
3. **Bank** – Bank payment analysis.
4. **Bank-wise** – Collection and outstanding balance by bank.

## Key Performance Indicators (KPIs)

- Issued Invoices
- Collected Invoices
- Collected Amount
- Collection Rate
- Outstanding Invoices
- Outstanding Amount
- Outstanding Percentage
- Total Invoice Amount
- Sold Units
- Sold Percentage
- Project Completion Percentage

## Business Validation

The report includes validation checks to ensure calculation accuracy:

- Issued Amount = Collected Amount + Outstanding Amount.
- Outstanding Invoices = Issued Invoices - Collected Invoices.
- Cash Outstanding + Bank Outstanding = Total Outstanding.
- Sold Percentage is calculated using the adopted total units.
- Project Completion Percentage is based on average POC.

## Project Files

- `Real Estate Collection Analysis.pbix` – Power BI report.
- `Screenshots/` – Dashboard screenshots (if included).

## Key Learning Outcomes

Through this project, I practiced:

- Data cleaning and transformation using Power Query.
- Building analytical data models.
- Writing DAX measures.
- Designing interactive Power BI reports.
- Applying business rules and validating financial calculations.
- Translating business requirements into meaningful insights.

---

**Project Type:** Data Analytics / Business Intelligence  
**Tool:** Microsoft Power BI  
**Focus:** Real Estate Sales & Installment Collection Analysis
