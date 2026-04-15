# Corporate Sales Team Performance Dashboard (Power BI)

## Project Overview

This project presents a Corporate Sales Team Performance Dashboard developed using Power BI. The objective of this dashboard is to analyze and visualize sales performance across different dimensions, enabling better understanding and decision-making.

The dashboard provides insights into sales achievements, target comparisons, regional performance, and trends over time. It is designed to be interactive and user-friendly, allowing users to filter and explore the data efficiently.

---

## Dataset Description

The dataset consists of sales transaction records with the following attributes:

| Column Name      | Description                             |
| ---------------- | --------------------------------------- |
| Date             | Transaction date                        |
| Month            | Month name (e.g., Jan, Feb)             |
| Month_Number     | Numeric representation of the month     |
| Sales_Rep        | Name of the sales representative        |
| Region           | Sales region (East, West, North, South) |
| Product          | Product category                        |
| Sales_Target     | Assigned sales target                   |
| Sales_Achieved   | Actual sales achieved                   |
| Achievement_%    | Performance percentage                  |
| Incentive Status | Indicates eligibility for incentives    |

Note: The dataset used in this project is a partial sample intended for demonstration purposes.

---

## Dashboard Features

### Key Performance Indicators

* Total Sales Achieved
* Achievement Percentage
* Count of Sales Achieved
* Average Revenue per Sales Representative

### Visualizations

* Sales Trend by Month (Line Chart)
* Target vs Achieved by Sales Representative (Bar Chart)
* Sales Distribution by Region (Pie Chart)
* Incentive Eligibility (Donut Chart)
* Daily Growth Trend (Line Chart)

### Filters

* Sales Representative slicer for interactive filtering

---

## DAX Measures Used

```DAX
Achievement % = 
DIVIDE(SUM(Sales_Achieved), SUM(Sales_Target)) * 100

Count Achieved = 
COUNT(Sales_Achieved)

Avg Revenue = 
AVERAGE(Sales_Achieved)
```

---

## Tools and Technologies

* Power BI Desktop
* Microsoft Excel (Data Source)
* DAX (Data Analysis Expressions)

---

## Dashboard Design

The dashboard follows a clean and structured layout with consistent color usage. Key metrics are highlighted using KPI cards, and visualizations are arranged to provide a logical flow of information. Interactive elements such as slicers improve usability.

---

