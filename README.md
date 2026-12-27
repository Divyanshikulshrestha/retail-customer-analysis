# Retail Customer and Product Analysis

**Question:** Which customers and products should a retailer focus on?

**Data:** [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), December 2009 to 9 December 2011

**Tools:** Python (pandas, NumPy), SQLite, Power BI

## Process
1. Combined both sheets and removed the overlapping dates
2. Separated cancellations and flagged missing Customer IDs
3. Removed non-product codes and invalid prices
4. Loaded the data into SQLite
5. Analysed trends, products, cancellations, retention and RFM
6. Built a three-page Power BI dashboard

## Key findings
- Sales were £19.70M before cancellations, with a peak in November in both years
- 1,383 Champion customers generated 69% of net spend from identified customers
- 395 high-value customers are at risk, having spent £1.26M net
- Cancellations were 3.65% of sales, and two products made up about a third of that value

## Recommendations
1. Give Champions early access to new and seasonal products
2. Win back At risk customers with offers based on past purchases
3. Send new customers a follow-up offer within 30 days
4. Stock up on top products before September
5. Require confirmation for unusually large orders

Full details, expected effects and measures are in `recommendations.docx`.

## Dashboard
### Overview
![Overview](overview.png)

### Customers
![Customers](customers.png)

### Products
![Products](products.png)

## Limitations
- About 13% of sales have no Customer ID
- No cost or profit data, so results are based on revenue
- December 2011 is incomplete
- Expected effects are assumptions, not tested results

## Files
- `retail_analysis.ipynb`: cleaning and analysis
- `retail dashboard.pbix`: Power BI dashboard
- `recommendations.docx`: findings and actions
