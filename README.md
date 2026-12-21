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

[Download the Power BI dashboard](FCA-Complaints-Dashboard.pbix)

**Data Source:** Financial Conduct Authority (FCA)

**Dataset:** FCA Aggregate Complaints Data

**Reporting Period:** 2021 H2 – 2026 H1

**Tools Used:**
- Microsoft Excel
- Power Query
- Power BI
- DAX

**SQL Server:** Planned for the next project stage.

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

The analysis produced the following KPIs across
the reporting periods 2021 H2 to 2026 H1.

| KPI | Value |
|---|---:|
| Complaints Opened | 18.5M |
| Complaints Closed | 18.4M |
| Complaints Upheld | 10.7M |
| Upheld Rate | 58.0% |
| Upheld Redress | Approximately £2.2bn |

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

``` DAX
Total Complaints Closed =
CALCULATE(
    SUM('Firm Type'[Volume]),
    'Firm Type'[Variable type] = "Complaints closed"
)
```

**Explanation:** Calculates the total volume recorded under the Complaints Closed category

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
    [Total Complaints Closed]
)
```

**Explanation:** Calculates upheld complaints as a percentage of complaints closed.
This follows the FCA definition, which measures upheld complaints as a percentage 
of complaints closed in the period.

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

## Dashboard Development and Visualisation

I developed dashboards in Excel and Power BI to examine
financial services complaints from different perspectives.

### Excel Dashboard

![Excel Financial Complaints Dashboard](Screenshots/excel_dashboard.png)

I used Excel to explore the data and build the first
version of the dashboard.

The dashboard includes:

- PivotTables to summarise complaint figures.
- PivotCharts to compare complaint volumes across firm types.
- A line chart showing complaint trends by semester.
- Upheld rate analysis.
- Redress payment comparisons.
- A 100% stacked chart showing resolution timeliness.

The Excel dashboard helped me understand the data
and determine which visualisations were most useful
for communicating the findings.

### Power BI Dashboard

![Power BI Financial Complaints Dashboard](Screenshots/powerbi_dashboard.png)

I then developed an interactive version of the
dashboard using Power BI

### Power BI Dashboard Demonstration

The video below demonstrates the interactive
features of my Power BI dashboard.

It shows how users can filter financial complaints
data by reporting period and firm type, and how
the dashboard responds to these selections.

https://github.com/user-attachments/assets/2ceb844d-b37a-4fba-806b-ad70d4fdc670

The dashboard includes:

- Five KPI cards.
- Semester and firm type slicers.
- Complaint trends by semester.
- Complaints opened and upheld by firm type.
- Upheld rate comparisons.
- Redress payment analysis.
- Complaint resolution timeliness.

I used DAX to calculate key metrics and Power Query
to prepare the data.

One challenge was ensuring that the reporting periods
appeared in chronological order.

I resolved this by creating a SemesterSort column.

I also organised the resolution categories using
green, amber and red to make the different
complaint resolution times easier to compare.

### Dashboard Design

I selected visualisations based on the questions
I wanted to answer.

- **Line chart:** To examine complaint volumes over time.
- **Horizontal bar charts:** To compare different firm types.
- **100% stacked bar chart:** To compare the proportion
  of complaints resolved within different timeframes.

The aim was to present the findings clearly without
overcrowding the dashboards.

### Excel and Power BI Dashboard Comparison

The project involved developing dashboards using both
Microsoft Excel and Power BI.

Excel was used for the initial data exploration,
analysis and dashboard development using PivotTables
and PivotCharts.

Power BI was subsequently used to develop an
interactive dashboard using Power Query, DAX measures
and slicers to filter reporting periods and firm types.

Both dashboards analyse financial services complaints
covering the reporting period 2021 H2 to 2026 H1.

## Challenges and Solutions

### 1. Understanding the Dataset

One challenge was understanding the different
complaint measures within the FCA dataset.

Before developing the analysis, I reviewed the
available variables to ensure that my calculations
reflected the intended measures.

This helped me avoid making assumptions about
the data.

### 2. Reporting Period Sorting

When developing the Power BI dashboard, I needed
to ensure that the reporting periods appeared
in chronological order.

I resolved this by creating a SemesterSort column,
which allowed the semesters to be displayed
correctly from 2021 H2 to 2026 H1.

### 3. KPI Validation

I wanted to ensure that the KPI calculations
were consistent with the underlying data.

To validate the complaints-opened measure,
I created a separate table in Power BI showing
complaint volumes by semester.

The total of 18,507,708 matched the rounded
18.5M displayed on the KPI card.

This confirmed that the measure was producing
consistent results.

### 4. Dashboard Visualisation

Another consideration was selecting suitable
visualisations to communicate the analysis.

I used line charts to examine complaint trends,
horizontal bar charts to compare firm types,
and 100% stacked bar charts to examine complaints
resolution times.

## Key Findings and Insights

### 1. Complaint Volumes

Across the reporting periods from 2021 H2 to
2026 H1, approximately 18.5 million complaints
were opened.

Complaint volumes fluctuated across reporting
periods rather than following a consistent
upward or downward trend.

### 2. Complaints by Firm Type

Banks and building societies recorded the
highest number of complaints opened.

They accounted for **8,429,111** complaints opened,
which was **45.5%** of the **18,507,708** complaints opened across all firm types.
They also paid **£1,145,210,668** in upheld redress, 
representing **51.2%** of the **£2,238,386,613** total. 

Complaint outcomes in banks 
and building societies drive the overall totals, 
and their share of redress was higher than their 
share of complaints opened.

This highlights the significant contribution
of this firm category to overall complaint activity.

### 3. Upheld Complaints

Approximately 10.7 million complaints were
recorded as upheld during the reporting periods.

The ratio of upheld complaints to complaints
closed was approximately 58%.

Life insurers had the highest upheld rate at **68.8%** 
(546,103 complaints upheld from 793,925 closed).

Securities and futures firms had the lowest upheld rate at **20.1%** 
(2,337 upheld from 11,621 closed).

The gap between the highest and lowest rates
was **48.7 percentage points**. The likelihood of having a 
complaint upheld varied substantially by sector. 
However, the securities and futures rate is 
based on far fewer closed complaints, 
so it should be interpreted with caution.

### 4. Latest half-year change

Complaints opened rose from **1,741,337 in 2025 H2** 
to **1,851,357 in 2026 H1**. 
This was an increase of **110,020 complaints**, or **6.3%**.

Over the same period, the upheld rate fell 
from **55.5%** to **54.7%**, a decrease 
of **0.8 percentage points**. 
Redress was broadly flat at **£205,167,780**, 
compared with **£205,689,969** in 2025 H2.

Complaint volumes rebounded in the latest half-year, 
but a slightly smaller share of closed complaints
was upheld, and total redress did not rise with volume. 
2025 H2 was the lowest-volume 
half-year in the data.

### 5. Complaint Resolution Timeliness

**1,109,852** complaints took more than eight 
weeks to close. This was **6.0%** of the 
**18,415,127** complaints closed across the period.

Eight weeks is an important complaint-handling deadline. 
Although most complaints were closed within eight weeks,
about **1 in every 17** closed complaints 
took longer, which can point to backlogs and
increase the risk of customers taking their
complaint to the Financial Ombudsman Service.

## Skills Demonstrated

This project allowed me to develop and apply
practical data analysis and visualisation skills.

- **Data Exploration:** Understanding dataset
  structures, variables, and reporting periods.

- **Microsoft Excel:** Using PivotTables, PivotCharts
  and formulas to analyse financial complaints data.

- **Power Query:** Preparing and transforming data
  for analysis and reporting.

- **Power BI:** Developing interactive dashboards
  with slicers and visualisations.

- **DAX:** Creating measures to calculate complaints
  volumes, upheld rates and redress payments.

- **Data Validation:** Checking calculations against
  the underlying dataset to ensure consistency.

- **Data Visualisation:** Selecting appropriate charts
  to communicate trends and comparisons.

- **Analytical Problem-Solving:** Resolving reporting
  period sorting and calculation challenges.

## Limitations

1. The totals are summed across ten half-years, 
from 2021 H2 to 2026 H1, so they describe the 
whole period rather than a single reporting period.
2. Complaints upheld and complaints closed do not
   line up perfectly period by period, because
   a complaint opened in one period may close in a later period.
   The upheld rate is therefore calculated as
   complaints upheld divided by complaints
   closed, following the FCA definition.
3. Rates for firm types with small numbers
   of closed complaints, such as securities and
   futures, are based on much smaller bases
   and should be interpreted more cautiously.

## Future Improvements

The next stage of this project will focus on
developing my SQL Server skills.

I plan to:

1. Import the FCA complaints dataset into SQL Server.
2. Use SQL queries to explore and analyse complaint data.
3. Apply filtering, grouping, and aggregation techniques.
4. Compare SQL query results with the existing Excel
   and Power BI analysis.
5. Explore connecting SQL Server to Power BI for
   further reporting and analysis.

These improvements will allow me to expand the
project while building additional practical
data analytics skills.
