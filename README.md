# Retail Sales Performance Dashboard | Power BI

An interactive retail analytics portfolio project covering revenue, profitability, product performance, customer behaviour and store performance. Developed as a guided learning project and refined following external feedback.

> Repository setup in progress: the dashboard, source workbook and screenshot assets listed below are pending upload.

## Dashboard preview

![Executive Overview](screenshots/01-executive-overview-summary.png)

## Business objectives

- Track retail revenue, gross profit and gross profit margin.
- Identify high-performing products and compare customer segments.
- Compare store revenue and profitability and investigate potential performance drivers.
- Provide interactive summary and detailed reporting views.

## Baseline results | January–March 2026

| Metric | Result |
|---|---:|
| Revenue | £24.80K |
| Gross profit | £9.33K |
| Gross profit margin | 37.62% |
| Sales records | 140 |
| Units sold | 398 |
| Customers | 20 |

Derby Riverside led revenue at approximately £7.0K, while Manchester Arndale achieved the highest gross profit margin (41.52%). This distinction suggests investigating product mix, discounts and unit costs; it does not establish a causal explanation.

## Report pages

| Page | Summary | Details |
|---|---|---|
| Executive Overview | [Preview](screenshots/01-executive-overview-summary.png) | [Preview](screenshots/02-executive-overview-details.png) |
| Product Performance | [Preview](screenshots/03-product-performance-summary.png) | [Preview](screenshots/04-product-performance-details.png) |
| Customer Analytics | [Preview](screenshots/05-customer-analytics-summary.png) | [Preview](screenshots/06-customer-analytics-details.png) |
| Store Performance | [Preview](screenshots/07-store-performance-summary.png) | [Preview](screenshots/08-store-performance-details.png) |

### Store performance

![Store Performance](screenshots/07-store-performance-summary.png)

The Store Details screenshot shows a selected store context; its KPI values should not be compared directly with the unfiltered baseline.

## Data and technical approach

Tools: Power BI Desktop, Power Query, DAX, Excel, dimensional data modelling and interactive visualisation.

The source workbook contains five tables:

| Table | Data rows | Purpose |
|---|---:|---|
| Sales | 140 | Sales records, quantities, prices, discounts and payment methods |
| Customer | 20 | Customer identifiers, cities, segments and age bands |
| Product | 15 | Product categories, prices and costs |
| Store | 4 | Store locations, regions and size |
| Date | 90 | Calendar attributes |

The report features slicers, KPI cards, summary/detail bookmarks, matrix tables, page navigation, a metric guide and a navy/teal theme.

## Improvements following review

- Standardised typography and chart titles.
- Improved page headings and navigation labels.
- Added a baseline store-performance takeaway to guide further analysis.

## How to use

1. Download [Retail Dashboard.pbix](dashboard/Retail%20Dashboard.pbix).
2. Open it in Microsoft Power BI Desktop.
3. Explore the pages, slicers and Summary/Details bookmarks.
4. To refresh the data, update the source workbook path in Power Query if necessary. The supplied workbook is in `data/`.

## Data and redistribution

This is a guided educational portfolio project. The source workbook contains customer-name fields, and the PBIX may embed the same data. Before sharing these files publicly, confirm that the dataset is synthetic or authorised for public redistribution, that the report contains no confidential information, and that you have permission to share the guided materials. No licence is asserted here for third-party materials.
