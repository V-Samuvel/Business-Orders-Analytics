# Business Orders Analytics

An interactive one-page Power BI dashboard for exploring business
orders, customers, regions, product categories, customer segments, and
shipping modes.

## Project Overview

Business Orders Analytics presents an overview of order activity through
key performance indicators, trend charts, category and regional
breakdowns, and detailed order tables. The report includes interactive
slicers so users can filter the analysis by region, category, segment,
and ship mode.

## Key Performance Indicators

The dashboard displays the following headline metrics:

  KPI                  Value
  ------------------ -------
  Total Orders         5,009
  Total Customers        793
  Total States            49
  Total Categories         3

## Dashboard Analysis

The single-page dashboard includes:

-   **Orders by Region** -- compares order distribution across regions.
-   **Orders by Category** -- shows orders across product categories.
-   **Orders by Segment** -- compares Consumer, Corporate, and Home
    Office segments.
-   **Orders by City** -- displays city-level order distribution.
-   **Orders Trend by Year** -- tracks order activity over time by year.
-   **Orders Trend by Month** -- shows monthly order patterns.
-   **Detail tables** -- provide order-level, region/state-level, and
    customer/state-level information.

## Interactive Filters

Users can filter the dashboard using:

-   Region
-   Category
-   Segment
-   Ship Mode

A reset control is also provided on the dashboard to restore the default
view.

## Tools & Technologies

-   Microsoft Power BI Desktop
-   Microsoft Excel
-   Power Query and DAX (for data preparation and calculations, where
    used)

## Repository Structure

``` text
Business-Orders-Analytics/
├── Orders Dashboard.pbix
├── README.md
├── Dataset/
│   └── Data Source.xlsx
└── Screenshots/
    └── P1.png
```

## Dashboard Preview

![Business Order Analytics Dashboard](Business%20Order%20Analytics/Screenshorts/P1.png)

## Files Included

-   **Power BI report:** `Orders Dashboard.pbix`
-   **Source dataset:** `Dataset/Data Source.xlsx`
-   **Dashboard preview:** `Screenshots/P1.png`

## How to Use

1.  Clone or download this repository.
2.  Open `Orders Dashboard.pbix` in Microsoft Power BI Desktop.
3.  If Power BI prompts for the data source, point it to
    `Dataset/Data Source.xlsx`.
4.  Refresh the data if required.
5.  Use the Region, Category, Segment, and Ship Mode slicers to explore
    the dashboard.

## Dataset Fields

The provided Excel workbook contains order, shipping, customer,
geographic, product, and transaction fields, including:

-   Order ID, Order Date, Ship Date, and Ship Mode
-   Customer ID, Customer Name, and Segment
-   Country, City, State, Postal Code, and Region
-   Product ID, Category, Sub-Category, and Product Name
-   Sales, Quantity, Discount, and Profit

## 👨‍💻 Author

**Samuvel Vincent**

Aspiring Data Analyst

**Skills:** Power BI | SQL | Excel | Python | Data Analytics

---

## ⭐ If you found this project helpful, consider giving it a star!
