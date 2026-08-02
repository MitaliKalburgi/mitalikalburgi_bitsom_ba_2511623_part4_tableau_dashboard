# Chart Selection Justification

## 1. Sales Trend View — Line Chart

**Question it answers:** How are sales changing over time?

**Why this chart type:** Line charts are ideal for showing continuous data over time. They make it easy to spot trends,
seasonal patterns and turning points. A bar chart would make time comparison harder to read across 24 months of data.

**Fields used:**
- Columns: Year and Month of Order Date
- Rows: SUM(Sales)
- No color needed — single measure keeps it clean

**Design principle applied:** Clear hierarchy — time on X axis, revenue on Y axis follows natural reading direction. Labels
added only at peaks and troughs to highlight key points without cluttering every data point.

**Mistake avoided:** Did not use Quarter + Month + Year all at once which caused broken zigzag lines initially. Kept only
Year and Month for clean continuous trend.

---

## 2. Regional Performance View — Filled Map

**Question it answers:** Which states generate the most sales and where are the geographic gaps? The map also reveals Chhattisgarh as a completely uncolored state — meaning zero recorded sales — making the geographic gap literally visible rather than requiring a separate analysis.

**Why this chart type:** A filled map (choropleth) is the most natural way to show geographic distribution. Color intensity immediately communicates which states are high vs low performers without requiring the viewer to read numbers. A bar chart would lose the geographic context entirely.

**Fields used:**
- Geographic: State (with Tableau geographic role)
- Color: SUM(Sales) —> darker = higher sales
- Tooltip: Profit, Profit Margin for additional context

**Design principle applied:** Consistent color usage — single color gradient from light to dark teal. Added Profit Margin to tooltip so leadership gets profitability context on hover without cluttering the map visually.

**Mistake avoided:** Did not use Year + Quarter + Month drill down which caused fragmented map. Kept state level only for clean geographic view.

---

## 3. Category & Sub-Category Profitability — Bar Chart

**Question it answers:** Which categories and sub-categories drive profit and which are underperforming?

**Why this chart type:** Bar charts are ideal for comparing discrete categories. The length of each bar directly encodes profit value making comparisons instant. A pie chart would make it impossible to compare 13 sub-categories accurately.

**Fields used:**
- Columns: Sub Category
- Rows: SUM(Profit) 
- Color: Category — Technology blue, Furniture orange, Office Supplies red for consistent encoding across dashboard

**Design principle applied:** Consistent color usage — Category colors are used here and maintained in Return Analysis chart as well as Discount Vs Profit chart, so leadership can connect insights across charts. Sorted descending by profit within each category group.

**Mistake avoided:** Did not use stacked bar which would have made individual sub-category comparison impossible. Avoided adding Category and Profit both on rows which creates redundancy when adding color — used Profit on bars and color for category grouping instead.

---

## 4. Sales & Profit by Customer Segment — Bar Chart

**Question it answers:** Which customer segment generates most revenue and which is most profitable?

**Why this chart type:** With only 3 segments, a vertical bar chart gives clear side-by-side comparison. Each bar height shows sales while color intensity shows profit — two dimensions of information without redundancy.

**Fields used:**
- Columns: Customer Segment
- Rows: SUM(Sales)
- Color: SUM(Profit) —> darker = more profitable segment

**Design principle applied:** Avoidance of redundancy — Customer Segment is already on axis so it was not added to Color. Profit on Color adds new information (profitability dimension) without repeating what axis already shows.

**Mistake avoided:** Avoided horizontal bars which made segments look like thick blocks. Switched to vertical bars for cleaner professional appearance.

---

## 5. Shipping Mode vs Delivery Speed Impact — Highlight Table

**Question it answers:** Which shipping mode and delivery speed combination generates most profit?

**Why this chart type:** A highlight table (heat map with numbers) shows the intersection of two categorical variables instantly. Color shows which cells are high vs low while numbers provide exact values. A bar chart would require grouping which makes cross-dimensional comparison harder.

**Fields used:**
- Columns: Shipping Delay Bucket (calculated field)
- Rows: Ship Mode
- Color: SUM(Sales) —> darker = higher sales
- Label: SUM(Profit) —> shows exact profit per cell

**Design principle applied:** Color and label serve different purposes — Color shows sales intensity, Label shows profit. No redundancy since they are different measures.

**Mistake avoided:** Avoided using same measure for both color and label which would have been redundant. Ensured Shipping Delay Bucket was ordered logically 1.Fast → 2.Standard → 3.Slow by adding numbers to bucket names.

---

## 6. Discount vs Profit Relationship — Scatter Plot

**Question it answers:** Does giving higher discounts actually hurt profit and which categories are most affected?

**Why this chart type:** Scatter plots are the only chart type that clearly shows relationship between two continuous variables. The trend line makes the direction of relationship immediately visible. A bar chart cannot show this correlation.

**Fields used:**
- Columns: Discount
- Rows: Profit
- Color: Category — shows which category suffers most from discounting
- Trend lines: One per category showing direction

**Design principle applied:** Focus on business interpretation — trend lines added to make the discount-profit relationship explicit rather than leaving leadership to interpret scattered dots. Category colors maintained from Category Profitability chart.

**Mistake avoided:** Did not add Sub Category to Detail which created hundreds of overlapping dots with no additional insight. Kept it at order level for meaningful scatter distribution.

---

## 7. Return Rate by Category & Customer Segment — Horizontal Stacked Bar

**Question it answers:** Which customer segment has highest return risk and which category is most returned?

**Why this chart type:** A horizontal stacked bar shows both the total return rate per segment and the category breakdown within each segment simultaneously. The horizontal layout makes percentage labels readable without rotation, and stacking allows the viewer to see both the individual category contribution and the total segment return rate in a single bar.

**Fields used:**
- Columns: AGG(Return Rate) — calculated field
- Rows: Customer Segment
- Color: Category — consistent with other charts (Technology blue, Furniture orange, Office Supplies red)
- Label: AGG(Return Rate) — calculated field — to see the percentage of returns

**Design principle applied:** Consistent color encoding — Category colors maintained from Category Profitability chart so leadership can instantly connect that Furniture (orange) high returns matches Furniture low profit from the profitability chart.

**Mistake avoided:** Initially added Region to Color which created overly complex stacked bars with 4 colors per segment. Simplified to Category only for cleaner more actionable view.

---

