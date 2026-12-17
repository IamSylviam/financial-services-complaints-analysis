# financial-services-complaints-analysis
Analysis of FCA financial services complaints using Excel and Power BI dashboards.

## Project Overview

This project examines financial services complaints data
covering the period 2021 H2 to 2026 H1.

I analysed the data using Microsoft Excel and Power BI
to understand complaint trends, compare complaint volumes
across firm types, examine upheld rates, and assess
redress payments and complaint resolution timeliness.

The aim was to explore what the figures reveal about
complaint activity and present the findings through
clear and interactive dashboards.

### Project Information

**Dataset:** FCA Aggregate Complaints Data

**Reporting Period:** 2021 H2 – 2026 H1

**Tools Used:**
- Microsoft Excel
- Power Query
- Power BI
- DAX

**SQL Server:** Planned for the next stage of the project.

## Business Problem

Financial institutions receive complaints relating to a
wide range of products and services.

Understanding complaint volumes, outcomes, and resolution
times is important for identifying patterns and comparing
complaint handling across different financial sectors.

This project examines these areas using aggregated
financial services complaints data.

## Project Objectives

The analysis focuses on answering the following questions:

1. How have complaint volumes changed over time?
2. Which firm types record the highest complaint volumes?
3. Which firm types have the most upheld complaints?
4. How do upheld rates compare across firm types?
5. Which firm types account for the highest redress payments?
6. How quickly are complaints resolved across different firm types?
7. How can these findings be communicated through dashboards?

## Data Preparation and Cleaning

Before starting the analysis, I reviewed the dataset
to understand its structure, reporting periods, and
the different complaint measures.

The dataset was already fairly structured, so
extensive cleaning was not required. My focus was
on checking the data and preparing it for analysis.

### Steps Taken

1. **Data Exploration:** Reviewed the Firm Type and
   Product Group sheets to understand the available
   categories and complaint measures.

2. **Data Types:** Checked that complaint volumes
   and redress amounts were stored as numerical values.

3. **Reporting Periods:** Extracted the year and
   half-year from the Semester column to support
   time-based analysis.

4. **Data Transformation:** Used Power Query to
   prepare the dataset for Power BI reporting.

5. **Chronological Sorting:** Created a SemesterSort
   column to ensure reporting periods appeared in
   the correct order.

6. **Metric Validation:** Reviewed the meaning of
   different complaint measures before using them
   in DAX calculations.

### Key Learning

One important lesson from this project was that
understanding what a variable represents is just
as important as calculating it.

Rather than making assumptions about the data,
I focused on understanding the available measures
and checking that my calculations reflected
the intended analysis.

## Data Analysis and KPI Development

After preparing the dataset, I used Power BI and DAX
to calculate key complaints metrics and compare
performance across financial firm types.

The analysis focused on complaint volumes, upheld
complaints, upheld rates, and redress payments.

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Complaints Opened | 18.5M |
| Complaints Upheld | 10.7M |
| Upheld Rate | 57.7% |
| Upheld Redress | Approximately £2.2bn |

These values represent the combined reporting periods
from 2021 H2 to 2026 H1.

### DAX Measures

I created DAX measures to calculate the main KPIs.

**Total Complaints Opened**

``` DAX
Total Complaints Opened =
CALCULATE(
    SUM('Firm Type'[Volume]),
    'Firm Type'[Variable type] = "Complaints opened"
)
```

**Explanation:** Calculates the total volume recorded under the Complaints Opened category

**Total Complaints Upheld**

``` DAX
Total Complaints Upheld =
CALCULATE(
    SUM('Firm Type'[Volume]),
    'Firm Type'[Variable type] = "Complaints upheld"
)
```

**Explanation:** Calculates the total number of complaints recorded as upheld.

**Upheld Rate**

``` DAX
Upheld Rate =
DIVIDE(
    [Total Complaints Upheld],
    [Total Complaints Opened]
)
```

**Explanation:** Calculates upheld complaints as a percentage of complaints opened.

**Total Upheld Redress**

``` DAX
Total Upheld Redress =
CALCULATE(
    SUM('Firm Type'[Volume]),
    'Firm Type'[Variable] =
        "Total redress paid for upheld complaints"
)
```

**Explanation:** Calculates the total redress paid for upheld complaints.

These measures allow the dashboard to update its
calculations when users select different reporting
periods or firm types.

### KPI Validation

To check the complaints-opened calculation, I
created a separate validation table in Power BI.

The table displayed complaints opened for each
semester from 2021 H2 to 2026 H1.

The total was **18,507,708**, matching the
rounded **18.5M** displayed on the KPI card.

This confirmed that the DAX measure and KPI card
were producing consistent results.

The analysis also included comparisons of complaint
volumes, upheld rates, redress payments, and
resolution timeliness across firm types.
