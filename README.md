# FreshBite Power BI Dashboard

## Overview
Multi-page Power BI dashboard built for FreshBite, a fictional food delivery startup, to track order performance, revenue trends, and customer behaviour.

## Tools
- Power BI Desktop
- DAX (calculated measures)
- Power Query (M code)

## Dataset
Custom 500-row CSV covering orders, delivery status, item categories, and customer segments.

## Dashboard Features
- 3-page report: Executive Summary · Category Detail · Restaurant Performance
- 7 DAX measures: Total Revenue, Avg Order Value, Churn Rate, MoM Growth, and more
- Drill-through from summary to order-level detail
- Row-level security (RLS) — City Manager role restricted to region-specific data
- Star schema data model (fact + dimension tables)

## Key Insights
- Weekend orders account for 40%+ of weekly revenue
- Premium customers have 2.3× higher average order value than standard
- Delivery delays spike on Fridays — operational bottleneck identified

## Screenshots
![Executive Summary](Executive%20Summary.png)
![Category Detail](Category%20Detail.png)
![Restaurant Performance](Restaurant%20Performance.png)

## Files
| File | Description |
|------|-------------|
| `FreshBite_Dashboard.pbix` | Power BI report file |
| `Executive Summary.png` | Dashboard page 1 screenshot |
| `Category Detail.png` | Dashboard page 2 screenshot |
| `Restaurant Performance.png` | Dashboard page 3 screenshot |

> **To view:** Download the `.pbix` file and open in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
