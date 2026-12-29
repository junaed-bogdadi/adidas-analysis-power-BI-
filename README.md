<div align="center">

# ADIDAS — Sales Performance Analytics

### Retail Business Intelligence | Sales Strategy | Profitability Analysis

An interactive Power BI project designed to explore
sales performance, regional market distribution,
retailer contribution, and product-level business insights.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-181717?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge)
![Retail Analytics](https://img.shields.io/badge/Retail_Analytics-1565C0?style=for-the-badge)

[Dashboard](#dashboard-preview) •
[Business Insights](#key-business-insights) •
[DAX Measures](#dax-measure-library) •
[Download Project](#download-project)

</div>

---

## Executive Summary

This project transforms historical Adidas US sales data
into an interactive business intelligence reporting
solution using Microsoft Power BI.

The report examines sales distribution across geographic
regions, retailers, product categories, and reporting periods.

The objective is to identify meaningful sales patterns,
evaluate market contribution, and support evidence-based
retail business decisions.

---

## Executive Performance Snapshot

<div align="center">

| Approximate Sales | Analysis Period | Sales Regions |
|:-----------------:|:---------------:|:-------------:|
| **$900M** | **2020–2021** | **05** |

| Retailers | Product Categories | Leading Region |
|:---------:|:------------------:|:--------------:|
| **06** | **06** | **West** |

</div>

> Approximate total sales are derived from the rounded
> regional values displayed in the dashboard.
> Exact financial totals require source-level verification.

---

## Dashboard Preview

<div align="center">

<img src="./screenshort%201.jpeg" alt="Adidas Sales Performance Analytics Dashboard" width="100%">

*Interactive retail sales dashboard developed using Microsoft Power BI.*

</div>

### Dashboard Capabilities

- Sales and operating profit monitoring
- Units sold and pricing analysis
- Regional sales distribution
- State-level geographic visualization
- Retailer performance comparison
- Product category rankings
- Monthly sales distribution
- Interactive region and invoice-date filters

---

## Business Objectives

- Identify high-performing geographic markets.
- Evaluate retailer-level sales contribution.
- Analyze product category performance.
- Explore monthly sales fluctuations.
- Monitor operating profit and sales volume.
- Evaluate pricing and operating margin metrics.
- Identify opportunities for further business analysis.

---

## Dataset Architecture

**Source Table:** `Data Sales Adidas`

| Business Dimension | Data Attributes |
|:-------------------|:----------------|
| Retailer | Retailer, Retailer ID |
| Transaction | Invoice Date |
| Geography | Region, State, City |
| Product | Product |
| Sales Performance | Total Sales, Units Sold |
| Pricing | Price per Unit |
| Profitability | Operating Profit, Operating Margin |
| Distribution | Sales Method |
| Time Analysis | Month |

The data represents Adidas sales records within
the United States sales dataset.

---

## Analytical Workflow

```mermaid
flowchart LR
    A[Excel Dataset] --> B[Power Query]
    B --> C[Data Transformation]
    C --> D[Power BI Model]
    D --> E[DAX Measures]
    E --> F[Sales Dashboard]
    F --> G[Business Insights]
    G --> H[Strategic Recommendations]
```

---

## Data Preparation

The documented data preparation process includes:

- Importing source Excel data into Power BI.
- Promoting the first row to column headers.
- Configuring date and financial data types.
- Preparing geographic and retailer attributes.
- Deriving month labels from invoice dates.
- Developing price and margin measures.
- Building interactive analytical visualizations.

---

## Regional Sales Performance

| Region | Sales | Approximate Contribution |
|:-------|------:|-------------------------:|
| West | $270M | 30.0% |
| Northeast | $186M | 20.7% |
| Southeast | $163M | 18.1% |
| South | $145M | 16.1% |
| Midwest | $136M | 15.1% |
| **Total** | **$900M** | **100%** |

> Contribution percentages are calculated using
> rounded regional sales figures.

---

## Retailer Performance

| Retailer | Displayed Sales |
|:---------|----------------:|
| West Gear | $243M |
| Foot Locker | $220M |
| Sports Direct | $182M |
| Kohl's | $102M |
| Amazon | $78M |
| Walmart | $75M |

West Gear leads the displayed retailer ranking,
followed by Foot Locker and Sports Direct.

---

## Product Category Performance

| Product Category | Displayed Sales |
|:-----------------|----------------:|
| Men's Street Footwear | $209M |
| Women's Apparel | $179M |
| Men's Athletic Footwear | $154M |
| Women's Street Footwear | $128M |
| Men's Apparel | $124M |
| Women's Athletic Footwear | $107M |

The product sales figures are independently rounded
and may not sum exactly to the overall sales total.

---

## Key Business Insights

### 01 — Regional Market Leadership

The West region generates approximately
**$270 million in sales**, representing around
30% of the displayed regional sales total.

The Midwest records the lowest displayed sales
at approximately $136 million.

**Business Implication:** Investigate regional product
demand, retailer coverage, and distribution strategies
before considering resource allocation decisions.

---

### 02 — Retailer Contribution

West Gear generates approximately **$243 million**
in sales, followed by Foot Locker at $220 million.

**Business Implication:** Evaluate retailer contribution
alongside operating profit, distribution costs,
and channel effectiveness.

Sales contribution alone does not establish
retailer profitability.

---

### 03 — Product Category Leadership

Men's Street Footwear generates the highest
displayed product sales at approximately **$209 million**.

Women's Apparel follows with approximately $179 million.

**Business Implication:** Evaluate inventory requirements,
product availability, and category-specific margins
to support merchandising decisions.

---

### 04 — Monthly Sales Distribution

July records the highest displayed monthly sales
at approximately **$95 million**.

March records the lowest displayed monthly sales
at approximately $57 million.

The existing month chart combines month names
across the selected reporting years and is not
arranged chronologically.

A correctly sorted Year-Month axis is recommended
before interpreting changes over time.

---

## DAX Measure Library

The following measures are proposed enhancements
using the documented source table and field names.

### 01. Total Sales

```dax
Total Sales =
SUM(
    'Data Sales Adidas'[Total Sales]
)
```

### 02. Total Operating Profit

```dax
Total Operating Profit =
SUM(
    'Data Sales Adidas'[Operating Profit]
)
```

### 03. Total Units Sold

```dax
Total Units Sold =
SUM(
    'Data Sales Adidas'[Units Sold]
)
```

### 04. Average Recorded Price

```dax
Average Recorded Price =
AVERAGE(
    'Data Sales Adidas'[Price per Unit]
)
```

### 05. Overall Operating Margin

```dax
Overall Operating Margin =
DIVIDE(
    [Total Operating Profit],
    [Total Sales],
    BLANK()
)
```

### 06. Sales per Unit

```dax
Sales per Unit =
DIVIDE(
    [Total Sales],
    [Total Units Sold],
    BLANK()
)
```

### 07. Average Record-Level Margin

```dax
Average Record-Level Margin =
AVERAGE(
    'Data Sales Adidas'[Operating Margin]
)
```

> Average Record-Level Margin and Overall Operating
> Margin are different analytical measures.
> Overall Operating Margin reflects total operating
> profit divided by total sales.

---

## Date Intelligence Improvements

### Month Number

```dax
Month Number =
MONTH(
    'Data Sales Adidas'[Invoice Date]
)
```

### Year-Month Label

```dax
Year Month =
FORMAT(
    'Data Sales Adidas'[Invoice Date],
    "MMM yyyy"
)
```

### Year-Month Sorting Column

```dax
Year Month Sort =
YEAR('Data Sales Adidas'[Invoice Date]) * 100 +
MONTH('Data Sales Adidas'[Invoice Date])
```

### Sorting Implementation

1. Select the existing Month column.
2. Open Column Tools.
3. Select Sort by Column.
4. Choose Month Number.
5. For multi-year reporting, select Year Month.
6. Sort Year Month using Year Month Sort.

A dedicated calendar table is recommended
for advanced time intelligence analysis.

---

## KPI Formatting Standards

| Metric | Recommended Format |
|:-------|:-------------------|
| Total Sales | Currency |
| Operating Profit | Currency |
| Units Sold | Whole Number |
| Average Recorded Price | Currency |
| Sales per Unit | Currency |
| Operating Margin | Percentage |

Financial measures and quantity measures should
use consistent, appropriate formatting throughout
the dashboard.

---

## Strategic Business Recommendations

| Business Area | Recommended Action |
|:--------------|:-------------------|
| Regional Strategy | Investigate stronger sales in the West region |
| Market Development | Evaluate lower-sales regional markets |
| Retailer Management | Compare retailer sales and operating profit |
| Inventory Planning | Review demand for leading product categories |
| Product Strategy | Evaluate category-level profitability |
| Pricing | Compare recorded price with realized sales per unit |
| Sales Channels | Analyze Sales Method performance |
| Reporting | Implement chronological time intelligence |

---

## Tools & Technologies

| Technology | Business Application |
|:-----------|:---------------------|
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data preparation and transformation |
| DAX | Sales and profitability measures |
| Microsoft Excel | Referenced data source |
| Data Visualization | Retail performance reporting |

---

## Repository Structure

```text
adidas-analysis-power-BI-/
│
├── adidas analysis .pbit
├── screenshort 1.jpeg
└── README.md
```

---

## Download Project

<div align="center">

[![Download Power BI Template](https://img.shields.io/badge/Download_Power_BI_Template-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](./adidas%20analysis%20.pbit)

[![View Repository](https://img.shields.io/badge/View_GitHub_Repository-181717?style=for-the-badge&logo=github)](https://github.com/junaed-bogdadi/adidas-analysis-power-BI-)

</div>

---

## How to Open the Project

1. Download the Power BI template.
2. Open the `.pbit` file using Power BI Desktop.
3. Obtain a compatible Adidas US Sales dataset.
4. Open Power Query Editor.
5. Update the Excel source file path.
6. Confirm the expected `Data Sales Adidas` worksheet.
7. Verify field names and data types.
8. Apply changes and refresh the dashboard.

> The original Excel source workbook is not included
> in this repository. A compatible dataset is required
> to refresh the Power BI template.

---

## Analytical Limitations

- Dashboard sales figures are rounded.
- Some original KPI values are visually truncated.
- Source data has not been independently recalculated.
- The original month visualization requires chronological sorting.
- Average margin differs from overall operating margin.
- Geographic values require validation.
- Sales contribution alone does not establish profitability.

---

## Future Enhancements

- Year-over-year sales growth analysis
- Month-over-month performance monitoring
- Dedicated calendar-based time intelligence
- Regional operating profit analysis
- Retailer profitability comparison
- Sales method performance analytics
- Product contribution margin analysis
- Automated data quality validation
- Improved KPI card and product label readability

---

## Project Disclaimer

This is an independent educational portfolio project
using an Adidas-labelled sales dataset.

It is not an official report published by Adidas
and does not establish the company's actual
corporate financial performance.

---

## About the Author

<div align="center">

### Junaed Bogdadi

**Data Analytics & Business Intelligence Portfolio**

Power BI · DAX · Retail Analytics · Data Visualization

[![GitHub Profile](https://img.shields.io/badge/GitHub-Junaed_Bogdadi-181717?style=for-the-badge&logo=github)](https://github.com/junaed-bogdadi)

---

**Transforming Retail Data into Strategic Business Intelligence**

</div>
