# Part 4: Tableau Executive Dashboard

## Business Problem Summary
Retail leadership needs visibility into what is driving revenue and where the business is losing money. This dashboard focuses on sales trends, regional gaps, category-level profitability, shipping delays, discount misuse, and return behavior — giving decision-makers a single view to act on.

## Dataset Description
File: dashboard_sales_data.xlsx
The dataset covers retail order transactions including customer, product, shipping, and financial details across 2024-2025.

## Field Types Identified

### Date Fields
- Order Date — when the order was placed
- Ship Date — when the order was shipped

### Geographic Fields
- State — mapped with geographic role in Tableau
- City — mapped with geographic role in Tableau

### Categorical Fields
- Category, Sub Category — product classification
- Customer Segment — Consumer, Corporate, Home Office
- Region — North, South, East, West
- Ship Mode — delivery method chosen
- Campaign Channel — marketing channel source

### Numerical Measures
- Sales — total revenue per order
- Profit — net profit per order
- Discount — discount applied
- Quantity — units ordered
- Delivery Days — days taken to ship
- Customer Rating — satisfaction score

### Binary/Flag Fields
- Return Flag — 1 indicates returned order, 0 means fulfilled

## Assumptions
- Return Flag 1 = returned, 0 = not returned
- Delivery Days reflects actual shipping lag between Order Date and Ship Date
- Discounts are applied at order level not product level

## Calculated Fields Created
Five calculated fields were created in Tableau to enable deeper analysis:

- **Profit Margin** — revenue converted to profit percentage
  Formula: SUM([Profit]) / SUM([Sales])
- **Cost** — derived cost since it was not in raw data
  Formula: [Sales] - [Profit]
- **Average Order Value** — revenue per unique order
  Formula: SUM([Sales]) / COUNTD([Order Id])
- **Return Rate** — proportion of returned orders
  Formula: SUM([Return Flag]) / COUNT([Order Id])
- **Shipping Delay Bucket** — delivery speed categories
  Formula: IF/ELSEIF logic categorizing Delivery Days into 1.Fast (0-3 days), 2.Standard (4-6 days), 3.Slow (7-10 days), 4.Very Slow (10+ days)

Full explanation of each field is in outputs/business_insights.md

## Tableau Workbook Description
File: tableau/executive_dashboard.twbx
The packaged workbook contains all data, calculated fields, 7 individual worksheets and 1 executive dashboard with filters and interactions.

## Dashboard Components

### KPI Cards (4)
- Total Sales — ₹217M
- Total Profit — ₹33.31M
- Profit Margin — 15.35%
- Return Rate — 4.55%

### Charts (6 on dashboard, 7 total)
1. Sales Trend Over Time — Line chart showing monthly sales across 2024-2025
2. Sales Performance by State — Filled map colored by sales intensity
3. Category & Sub-Category Profitability — Bar chart colored by category
4. Sales & Profit by Customer Segment — Bar chart with profit shown through color
5. Shipping Mode vs Delivery Speed Impact — Highlight table showing profit by shipping combination
6. Return Rate by Category & Customer Segment — Stacked bar chart colored by category
7. Discount vs Profit Relationship — Scatter plot with trend lines by category (available as worksheet)

## Filters and Interactions Used

### Interactive Filters (3)
- **Region** — filters all charts by East/North/South/West
- **Category** — filters all charts by product category
- **Order Date** — date range slider filtering all charts

### Action Interactions
- **Map as Filter** — clicking any state on the map filters all other charts to show only that state's data
- All filters are applied to All Worksheets using the same data source ensuring consistent cross-chart filtering

## Key Business Insights
1. Sales show a cyclical pattern of dips and strong recoveries — ₹6M dip in August 2024 recovering to ₹10M by September 2024, and ₹7M dip in April 2025 recovering to ₹11M by August 2025. Peaks are growing year over year.
2. Rajasthan is the highest-sales state nationally at ₹21M but its data splits across North and West regions — ₹10M under North and ₹11M under West — making regional comparison unreliable until this classification is resolved. The East region is the weakest geography with Odisha at ₹8M and Jharkhand at ₹9M being the lowest-sales states in the region.
3. Technology sub-categories generate 7x more profit than Office Supplies. Copiers lead at ₹7.31M profit.
4. All three customer segments perform similarly. Home Office leads at ₹75M sales and ₹11.56M profit.
5. Discounts above 20% produce negative profit especially in Furniture and Office Supplies.
6. Standard Class + Standard delivery dominates at ₹14.54M profit. Second Class Slow shows zero profit.
7. Furniture return rate of 9.14% for Home Office segment is the highest risk area given already thin margins.
8. Overall 15.35% margin faces pressure from returns, discounts and low-margin categories simultaneously.

Full insights with data evidence and recommendations are in outputs/business_insights.md

## Dashboard Story Summary
The business is growing with healthy overall metrics but is heavily concentrated in Technology products and the North region. Furniture returns and aggressive discounting are eroding margins. The East region and the Consumer-Technology combination represent the clearest growth opportunities. Immediate priorities are discount caps, Furniture return reduction, and an East region sales expansion plan. 
Full story is in outputs/dashboard_story.md

## Assumptions and Limitations
- Dataset covers only 2024-2025. Longer history would strengthen trend analysis.
- Return reasons not captured — only flag available.
- Cost is derived not directly measured.
- Campaign Channel data available but not analyzed in this dashboard.
- Customer lifetime value analysis not included.

## Screenshots Included
- screenshots/full_dashboard.png — Complete executive dashboard
- screenshots/sales_trend_view.png — Sales trend chart
- screenshots/regional_performance_view.png — State level map
- screenshots/category_profitability_view.png — Category bars
- screenshots/filter_interaction_view.png — Filter interaction showing West region + Furniture/Technology filter applied + selected Maharshtra as action filter + Date Filter applied