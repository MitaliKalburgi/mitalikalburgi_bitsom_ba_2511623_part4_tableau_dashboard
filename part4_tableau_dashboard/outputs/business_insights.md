# Business Insights

## Calculated Fields Created

### 1. Profit Margin
Formula: SUM([Profit]) / SUM([Sales])
Shows what percentage of revenue actually becomes profit. 
Helps identify which regions or categories are generating revenue but bleeding margin.

### 2. Cost
Formula: [Sales] - [Profit]
Derives the cost of goods from available data since cost wasn't directly available in the dataset.

### 3. Average Order Value
Formula: SUM([Sales]) / COUNTD([Order Id])
Measures how much revenue each unique order brings in on average. Useful for tracking customer spending behavior across segments.

### 4. Return Rate
Formula: SUM([Return Flag]) / COUNT([Order Id])
Percentage of orders that were returned. Flags problem areas in specific categories or regions.

### 5. Shipping Delay Bucket
Formula: IF/ELSEIF logic on Delivery Days
Categorizes delivery speed into Fast, Standard, Slow, and Very Slow. Makes shipping performance easier to visualize and filter.

---

## Business Insights

### Insight 1: Sales Trend — Cyclical Dips with Strong Recovery

**Observation:** Sales show a cyclical pattern of dips followed by strong recoveries. A dip hit ₹6M in August 2024 recovering to ₹10M by September 2024. In 2025 a similar dip occurred in April at ₹7M before peaking at ₹11M in August 2025.

**Data Evidence:** Sales Trend chart shows ₹6M low in August 2024 recovering to ₹10M in September 2024. In 2025 sales dropped to ₹7M in April before climbing to a new high of ₹11M in August 2025.

**Business Interpretation:** The business experiences periodic demand dips but recovers strongly each time. The dips are not occurring at fixed calendar months suggesting they may be driven by internal factors like campaign timing, stock availability or order cycles rather than external seasonal demand.

**Recommended Action:** Investigate root cause of dips — are they linked to campaign end dates, stock outages or payment cycles? Understanding the trigger will allow proactive planning to smooth revenue rather than accepting the dip as inevitable.
---

### Insight 2: Regional Performance — Balanced Northen & Western Strength

**Observation:** Rajasthan is the highest-sales state nationally at ₹21M (Profit ₹3.28M, Margin 15.76%), but its sales data spans both the North and West regions in the dataset — contributing ₹10M under North and ₹11M under West. The South region shows the most stable and consistent multi-state sales performance. The East is the weakest region, with Odisha and Jharkhand being the two lowest-sales states in the East Region.

**Data Evidence:** With all regions selected, Rajasthan shows ₹21M total sales. Filtering to North only shows Rajasthan at ₹10M (Profit ₹1.47M, Margin 15.37%). Filtering North + West together shows Rajasthan at ₹21M, confirming the cross-regional split. The South filter reveals a tight cluster — Telangana ₹15M, Karnataka ₹13M, Andhra Pradesh ₹12M, Tamil Nadu ₹12M. The East shows a descending tier: West Bengal ₹12M, Bihar ₹11M, Assam ₹10M, Jharkhand ₹9M, Odisha ₹8M.

**Business Interpretation:** The fact that Rajasthan's sales straddle two operational regions suggests either a data mapping issue or genuine cross-territory business activity — both of which need clarity before regional sales targets are set. The South's consistency is a strength worth studying. The East's underperformance is a clear growth opportunity — several states remain well below the national average in sales.

**Recommended Action:** Clarify Rajasthan's regional classification in the data to ensure accurate regional performance reporting. Apply the South's distribution and account management approach to lift Odisha and Jharkhand, which are the most accessible growth levers in the East. Additionally, Chhattisgarh appears as a blank/uncolored state on the regional map — meaning the business has 
zero recorded sales there. This is not a low-performing state — it is a completely untapped market. The absence of data itself is the insight. Before expanding in Odisha or Jharkhand, leadership should determine whether Chhattisgarh represents a deliberate strategic exclusion or an overlooked opportunity. If the latter, even modest entry-level sales activity there could immediately 
lift the East region's overall contribution.

---

### Insight 3: Category Profitability — Technology Far Ahead

**Observation:** Technology sub-categories completely dominate profitability, led by Copiers at ₹7.31M, Accessories at ₹7.187M, Phones at ₹7.10M, and Machines at ₹6.45M. Furniture sub-categories yield significantly lower profits ranging from ₹0.71M to ₹1.06M, while Office Supplies generate the lowest returns, tightly clustered between ₹0.32M and ₹0.37M.

**Data Evidence:** The Category & Sub-Category Profitability bar chart shows profit across all sub-categories sorted from highest to lowest. The four Technology sub-categories each hover around the ₹7M profit mark, while the lowest Office Supplies sub-categories — Paper at ₹0.32M and Binders at ₹0.33M — sit below ₹0.40M. This reveals a 22x profit gap between the highest and lowest performing sub-categories in the business.

**Business Interpretation:** Technology is the absolute profit engine of this business. Office Supplies and Furniture contribute far less to overall profitability, and the gap is not marginal — it is structural, meaning pricing or cost strategy in these two categories needs a fundamental review.

**Recommended Action:** Prioritise marketing investment and product expansion within the Technology category to protect and grow the highest-margin lines. Conduct a pricing and margin review for Office supplies and Furniture — specifically identify low-profit sub-categories that consume resources for negligible returns and consider rationalising or repricing them.

---

### Insight 4: Customer Segment — Balanced but Home Office Leads

**Observation:** All three segments perform within a narrow band — Home Office leads at ₹75M in sales, Consumer at ₹72M, and Corporate at ₹71M — less than 6% difference between highest and lowest. However, profit color intensity tells a different story: Home Office is the darkest bar at ₹11.555M profit, Consumer sits in the middle, and Corporate is the lightest at ₹10.721M despite nearly identical sales.

**Data Evidence:** The Sales & Profit by Customer Segment chart shows sales bars of similar height across all three segments. The color gradient (darker = higher profit) confirms Home Office as the most profitable segment and Corporate as the least, with a ₹0.834M profit gap between them on comparable sales volumes.

**Business Interpretation:** The sales balance across segments is a sign of healthy diversification — the business is not over-dependent on any single customer type.However, Corporate generating the lowest profit on nearly the same sales as Home Office suggests Corporate orders may involve higher discounts, more returns, or a less favourable product mix. This is worth investigating before assuming all three segments are equally valuable.

**Recommended Action:** Investigate the Corporate segment's product mix and discount patterns to understand why it generates the lowest profit despite comparable sales. If Corporate orders are driving higher discounts, apply the same discount governance recommended in the discount analysis. Develop targeted campaigns for the Home Office segment to maintain and grow the highest-profit customer base.
---

### Insight 5: Discount Impact — Discounts Eroding Margins

**Observation:** Scatter plot shows clear negative relationship between discount and profit. As discounts increase from 0% to 35%, profits decline across all categories. Some orders at 30-35% discount show negative profit.

**Data Evidence:** Discount vs Profit scatter plot shows downward trend lines for all three categories. Negative profit values appear from 0% discount onwards in Furniture, at 25-30% discount levels in Technology and Office Supplies.

**Business Interpretation:** Discounting is actively destroying value across all three categories, but in different ways. Furniture is the most concerning — negative profit orders exist even at 0% discount, meaning the margin problem is structural, not just discount-driven. Technology, despite being the highest-profit category as seen in the Category & Sub-Category Profitability chart where it leads at ₹7.31M, is being discounted into loss-making territory at 25-30% — meaning the business is actively destroying its own strongest asset. Office Supplies, already thin-margined throughout, tips negative at 30% discount.

**Recommended Action:** For Furniture, the issue goes beyond discounting — a full pricing and cost review is needed since losses occur even without any discount applied. Cap Furniture discounts at 15% while that review is underway. For Technology, set a hard cap at 20% discount to protect the highest-margin category from unnecessary value erosion. For Office Supplies, cap at 25% and require management approval for anything above 15% across all three categories.

---

### Insight 6: Shipping Performance — Standard Class Drives Profit

**Observation:** Standard Class shipping delivered within the standard 4-6 day window is the single largest profit contributor at ₹14.537M, also showing the highest sales intensity on the highlight table. Second Class Fast (0-3 days) outperforms both First Class and Same Day in absolute profit at ₹5.381M. When deliveries slip into the Slow (7-10 day) bucket, profit collapses — Standard Class Slow drops to ₹1.633M and Second Class Slow falls to just ₹0.005M — a negligible profit contribution that makes those shipments commercially pointless. First Class has no data in the Slow bucket at all, suggesting it consistently delivers within fast or standard timeframes.

**Data Evidence:** The Shipping Mode vs Delivery Speed highlight table shows Sales via color intensity and Profit via labels. Standard Class + Standard (4-6 days) is the darkest cell at ₹14.537M profit. Second Class fast deliveries generate ₹5.381M profit, First Class fast ₹4.200M, Same Day ₹2.194M. In the Slow bucket: Standard Class drops to ₹1.633M, Second Class falls to ₹0.005M, and First Class shows no orders at all. No orders appear in the Very Slow (10+ days) bucket for any shipping mode.

**Business Interpretation:** The business runs on Standard Class efficiency — when it delivers on time, it is highly profitable. Delays directly destroy profit, as seen in Second Class where a shift from Fast to Slow reduces profit from ₹5.381M to nearly nothing at ₹0.005M. First Class consistently avoids slow delivery, which justifies its premium positioning. Same Day only appears in the Fast bucket, which is expected and healthy.

**Recommended Action:**
- Audit Second Class fulfillment to identify what causes orders to fall into the Slow bucket — the drop from ₹5.381M to ₹0.005M profit represents a near-total loss of value for that shipping tier.
- Protect Standard Class throughput as the primary profit engine — any operational disruption here has the largest business impact.
- Consider promoting First Class to customers currently on Standard Class, given First Class shows no Slow deliveries and maintains solid profit in the Fast bucket.

---

### Insight 7: Return Pattern — Furniture is High Risk

**Observation:** Furniture has the highest return rate across all customer segments — Home Office 9.14%, Consumer 6.95%, Corporate 6.79%. Office Supplies sits in the middle range — Home Office 4.47%, Consumer 3.38%, Corporate 3.11%. Technology has the lowest return rate across all segments — Consumer 2.00%, Corporate 2.87%, Home Office 4.15%.

**Data Evidence:** The Return Rate by Category & Customer Segment chart shows Furniture (orange) bars consistently the longest across all three segments, Office Supplies (red) in the middle, and Technology (blue) consistently the shortest. Home Office has the highest return rate in all three categories compared to Corporate and Consumer segments.

**Business Interpretation:** Furniture's return rate of up to 9.14% is 3-4x higher than Technology's return rate in the same segment. This is particularly damaging because Furniture already operates on thin margins and — as seen in the Discount vs Profit chart — even generates losses at 0% discount. High return rates compound that problem further by adding reverse logistics costs on top of already weak margins. Home Office customers returning Furniture at 9.14% is the single highest risk combination in the dataset.

**Recommended Action:** Conduct a root cause analysis on Furniture returns — specifically for Home Office customers. Improve product imagery, dimensions, and assembly information to set accurate expectations before purchase. Consider enhanced packaging to prevent delivery damage. Target a return rate below 5% for Furniture across all segments, which would meaningfully reduce the cost burden on an already low-margin category.

---

### Insight 8 — Business Risk & Opportunity

**Observation:** The business headline metrics look solid — ₹217M in sales, ₹33.31M profit, 15.35% margin, and 4.55% return rate. However, the margin is under pressure from multiple structural directions simultaneously. At the same time, clear opportunities exist at the segment and category level that remain untapped.

**Data Evidence:** KPI cards confirm the headline numbers. The Discount vs Profit scatter plot confirms all three categories turn loss-making at high discount levels — Furniture at 35% (₹-10K), Office Supplies at 30% (₹-1K), and Technology at 30% (₹-7K). The Category Profitability chart shows Furniture generating losses even before any discount is applied. The Return Rate chart shows Furniture Corporate returns at 11.11% and Home Office Furniture at 9.09% for the interactive filter where only Maharashtra, along with category and dates has been filtered as shown in the screenshot filter_interaction_view.png
The regional map confirms East region states Odisha (₹8M) and Jharkhand (₹9M) are the two lowest-sales states nationally.

**Business Interpretation:** The 15.35% overall profit margin masks compounding structural problems. As observed in Discount Vs Profit chart, Furniture is loss-making even without discounts, Technology is being discounted into losses despite being the highest-profit category at ₹7.31M, and Office Supplies operates on margins too thin to absorb any discounting. These three risks exist simultaneously and are each eroding the overall margin independently. Left unaddressed, total profit will compress even if sales continue to grow.

**Opportunity:** The Consumer segment has the lowest return rates almost across all categories — Technology at just 2.00% — making it the most operationally efficient segment to grow. Expanding Technology sales to Consumer customers with controlled discounts represents the clearest path to margin improvement. Additionally, the East region states of Odisha and Jharkhand represent untapped geographic growth potential given they are significantly below the national sales average.

**Recommended Action:** Establish a quarterly margin review by category so that structural issues in Furniture and discount erosion in Technology are visible to leadership before they compound further. Set minimum profit thresholds by category before any discount is approved. Treat Furniture as a priority structural review — it is the only category generating losses without any discount applied. Grow the Consumer-Technology combination as the highest-efficiency opportunity, and develop a targeted sales expansion plan for the East region.

---