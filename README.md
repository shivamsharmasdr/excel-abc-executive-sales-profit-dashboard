# ABC Executive Sales & Profit Dashboard

An interactive Microsoft Excel dashboard for analyzing sales performance, profitability, product contribution, regional performance, sales channels, and customer segments.

> **Portfolio project:** Excel | PivotTables | PivotCharts | KPI Analysis | Data Visualization

## Project overview

This project transforms transactional sales data into an executive-level dashboard. It is designed to help business stakeholders monitor key performance indicators and explore sales trends through interactive slicers.

### Dashboard preview

![ABC Executive Sales & Profit Dashboard](assets/Dashboard.webp)

### Workbook structure

| Worksheet | Purpose |
|---|---|
| `Data` | Structured transaction-level sales dataset |
| `Pivot Table` | PivotTables used to aggregate and analyze the data |
| `Dashboard` | Executive dashboard with KPIs, charts, and interactive slicers |

## Business questions explored

- How do revenue and gross profit change month over month?
- Which sales channels contribute the most revenue and gross profit?
- Which regions and countries contribute most to revenue?
- Which products generate the highest gross profit?
- Which product categories contribute most to revenue?
- How do order volumes differ by sales channel and customer type?
- How do Business, New, and Returning customers contribute to revenue?

## Key dashboard metrics

The following values are displayed in the current dashboard. Recheck them against the refreshed workbook before publishing.

| KPI | Displayed value |
|---|---:|
| Total Revenue | $645,223.18 |
| Total Gross Profit | $296,384.25 |
| Total Gross Margin | 45.94% |
| Total Units Sold | 6,698 |
| Total Orders | 2,707 |
| Total Discount | $44,733.76 |
| Effective Discount | 6.48% |

## Dashboard features

- KPI cards for revenue, gross profit, margin, units, orders, and discounts.
- Monthly revenue and gross profit trend analysis.
- Revenue breakdown by sales channel and region.
- Top 10 products ranked by gross profit.
- Top 5 countries ranked by revenue.
- Revenue by product category.
- Orders by sales channel and customer type.
- Revenue by customer type.
- Interactive slicers for Month, Product Category, Sales Channel, and Customer Type.

## Tools and techniques

- **Microsoft Excel**
- Excel Tables and structured transactional data
- PivotTables and PivotCharts
- KPI calculations and percentage metrics
- Interactive slicers and dashboard filtering
- Business-focused data visualization

## Repository structure

```text
abc-executive-sales-profit-dashboard/
├── assets/
│   ├── Dashboard.webp
│   ├── Pivot_Tables.webp
│   └── Raw_Data.png
├── data/
│   └── README.md
├── ABC_Executive_Sales_Profit_Dashboard.xlsx
├── README.md
└── .gitignore
```

The workbook filename above is a suggested name. Rename the actual Excel workbook to match it, or update this README to use your real filename.

## How to use the project

1. Download or clone this repository.
2. Open the `.xlsx` workbook in Microsoft Excel (desktop recommended).
3. Open the `Dashboard` worksheet.
4. Use the slicers on the right to filter by month, product category, sales channel, and customer type.
5. Explore the `Pivot Table` worksheet to see the supporting aggregations.
6. To update the analysis with new records, add data to the source Excel Table and refresh the PivotTables (use **Data → Refresh All**).

Some Excel features, including slicers and PivotTable interactions, may not work fully in third-party spreadsheet viewers.

## Data dictionary

The visible source columns include:

| Field | Description |
|---|---|
| ID | Transaction or order-record identifier |
| Order Date | Date of the transaction |
| Year / Quarter | Calendar reporting period |
| Month Num / Month | Numeric and text month fields |
| Region | Sales region |
| Country | Country associated with the sale |
| Sales Channel | Channel through which the sale was made |
| Customer Type | Customer segment |
| Product Category | Product category |
| Product | Product name |
| Units Sold | Quantity sold |
| Unit Price | Selling price per unit |
| Discount % | Discount percentage |
| Unit Cost | Cost per unit |
| Discount Amt | Discount amount |

Add any additional fields from the complete workbook to this dictionary before publishing.

## Business insights

Use this section to document **verified** findings from the workbook. Good examples include the highest-performing channel, strongest month, leading product, and regional contribution. Avoid adding conclusions until the relevant PivotTables and filters have been checked.

## Data and privacy

The repository should contain only data you are permitted to share. If the workbook contains confidential, licensed, customer-identifiable, or employer-owned data, do not publish it publicly. Replace it with synthetic or anonymized sample data, or publish screenshots and a description without the raw workbook.

The screenshots currently show a 2026 reporting period. Confirm that the data is synthetic or authorized for public release before uploading it.

## Limitations and validation

- Dashboard values are based on the current workbook state and should be refreshed before publication.
- Validate that every PivotTable uses the intended measure and filter context.
- In the supplied screenshots, the country PivotTable grand total appears inconsistent with the dashboard's total revenue. Confirm whether it is using a different measure or filter.
- Confirm the definition and formula behind the 6.48% effective discount KPI; it does not equal total discount divided by total revenue.
- Document the exact gross profit, revenue, and discount formulas used in the workbook.

## Author

**Your Name**  
Aspiring Data Analyst

- LinkedIn: [Add your LinkedIn URL]
- GitHub: [Add your GitHub profile URL]
- Portfolio: [Optional portfolio URL]

---

If you found this project useful, feel free to ⭐ the repository.
