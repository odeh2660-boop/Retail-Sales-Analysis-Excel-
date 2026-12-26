# Retail Sales Analysis – Excel

## Overview

This project focuses on analyzing retail sales data from 2023 to 2024. The goal is to clean, transform, model, and visualize sales data using Microsoft Excel tools.

I used Power Query for data cleaning and transformation, Power Pivot to build a Star Schema data model, and Pivot Tables and Charts to summarize and visualize the data.

## Tools & Technologies

- Microsoft Excel
- Power Query – Data Cleaning and Transformation
- Power Pivot – Data Modeling
- Pivot Tables – Data Summarization
- Pivot Charts – Data Visualization

## Dataset

The dataset consists of separate Excel files covering the period from January 2023 to December 2024.

It includes the following tables:

- Sales (2023 and 2024)
- Customers
- Products
- Brands
- Branches
- Payment Methods

## Data Processing

I used Power Query to:

- Append the 2023 and 2024 sales files into one table named `All Sales`.
- Handle missing values by removing columns with a large proportion of null values and replacing missing values in other cases.
- Split customer names and email addresses into separate columns using a semicolon delimiter.
- Use the Fill Down feature to fill missing brand names.
- Clean and prepare the data for analysis.

## Data Model

I built a Star Schema using Power Pivot.

- **Fact Table:** All Sales
- **Dimension Tables:** Customers, Products, Brands, Branches, Payment Methods, and Date.

I added a Date table to support time-based analysis.

![Star Schema](Docs/Star_Schema.png)

## Dashboard

The dashboard provides an interactive view of retail sales performance through KPIs, charts, and filters.

It includes sales analysis by category, brand, branch, payment method, and month.

Interactive filters allow users to explore the data using Slicers and a Timeline.

![Retail Sales Dashboard](Docs/Dashboard.png)

## Data Workflow

The project follows these main steps:

1. Import raw Excel files.
2. Clean and transform data using Power Query.
3. Build the data model using Power Pivot.
4. Create Pivot Tables and Charts.
5. Build the interactive dashboard.

![Data Workflow](Docs/Data_Flowchart.png)
