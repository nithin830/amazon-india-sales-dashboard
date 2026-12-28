# Amazon India Sales & Business Performance Dashboard

**Internship Organization:** SapphireIQ  
**Project Author:** NITHIN

## Project Overview

The Amazon India Sales & Business Performance Dashboard is an interactive data analytics project developed to help users explore business performance across sales, profit, products, orders, payment methods, fulfillment, and geographic regions.

The dashboard converts the supplied sales dataset into key performance indicators (KPIs), charts, and management-oriented insights.

## Objectives

- Monitor overall sales and profit performance.
- Identify high-performing product categories and products.
- Analyze order statuses, including delivered, returned, and cancelled orders.
- Compare payment methods and fulfillment methods.
- Explore sales and profit performance across states.
- Support business decision-making through interactive filtering.

## Dashboard Features

### Executive KPIs
- Total Sales
- Total Profit
- Total Orders
- Units Sold
- Average Order Value
- Profit Margin

### Interactive Analysis
- Monthly sales and profit trend
- Sales by category
- Profit by category
- Top 10 products by sales
- Orders by status
- Returned and cancelled order analysis
- Sales and profit by payment method
- Sales and profit by fulfillment method
- Top 10 states by sales
- Top 10 states by profit

### Filters
- Date range
- Product category
- State
- Order status
- Payment method
- Fulfillment method

## Technology Stack

- HTML
- CSS
- JavaScript
- Chart.js
- Microsoft Excel dataset

## Project Structure

```text
amazon-india-sales-dashboard/
├── index.html
├── README.md
└── .gitignore
```

## How to Run Locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Use the filter controls to explore the dashboard.

The dashboard loads Chart.js from a CDN, so an internet connection is required for the charts to render.

## Dataset and Privacy

This project was created using the Amazon Sales Data India Excel dataset supplied for the assignment. The dashboard currently embeds the dataset in `index.html` so it can run without a separate spreadsheet.

**Before making this repository public, confirm with SapphireIQ or your internship mentor that you are authorized to publish the dataset.** If the data is confidential, proprietary, or contains personal information, keep the repository private or replace the embedded data with an approved, sanitized dataset before publishing.

## Metric Definitions and Interpretation

- **Total Orders:** Count of distinct order IDs.
- **Average Order Value:** Total sales divided by distinct order IDs.
- **Profit Margin:** Total profit divided by total sales.
- **Returned/Cancelled Sales:** The dashboard displays gross sales value associated with returned and cancelled order statuses. This is not necessarily the same as verified accounting loss or net revenue loss.

## Author

**NITHIN**  
Internship Organization: **SapphireIQ**
