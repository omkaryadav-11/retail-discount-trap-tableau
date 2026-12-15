# \# The Discount Trap: Superstore Profitability \& Discounting Analysis

# 

# An interactive one-page Tableau dashboard built to identify where heavy discounting erodes retail profit margins across discount tiers, sub-categories, regions, and individual products in the Sample Superstore dataset.

# 

# > \*\*Dashboard Preview:\*\* !\[Dashboard Screenshot](dashboard\_preview.png)  

# > \*\*Interactive Dashboard:\*\* \[View on Tableau Public](https://public.tableau.com/views/DiscountTrapdashboard/DiscountTrapDashboard?:language=en-GB\&:sid=\&:redirect=auth\&:display\_count=n\&:origin=viz\_share\_link)

# 

# \---

# 

# \## Business Problem

# Retail teams use discounts to drive sales volume, but steep discounts can push profitable products into net losses—creating a \*\*"Discount Trap"\*\* where sales look strong while profits drop.

# 

# Instead of cutting promotions across the entire store, this dashboard helps a manager answer four practical questions using global \*\*`Order Date`\*\* and \*\*`Region`\*\* filters and four headline KPIs (\*\*Total Sales\*\*, \*\*Total Profit\*\*, \*\*Overall Profit Margin\*\*, and \*\*Heavy Discount Loss\*\*):

# 

# 1\. \*\*Chart 1 — Discount Tiers vs. Profit Margin (`Discount Bucket` vs. `Profit Margin` + `SUM(Sales)`):\*\* At what discount percentage do margins turn negative, and how much revenue sits in each tier?

# 2\. \*\*Chart 2 — Sub-Category Discount vs. Margin (`AVG(Discount)` vs. `Profit Margin`):\*\* Which of the 17 sub-categories combine high average discounts with low or negative profit margins?

# 3\. \*\*Chart 3 — Regional \& Category Heatmap (`Region × Category`):\*\* Which regions are over-discounting specific departments? \*(Hovering over a cell reveals sub-category profit and average discount rates.)\*

# 4\. \*\*Chart 4 — Bottom 10 Loss-Making Products (`Product Name` vs. `SUM(Profit)`):\*\* Which specific products are losing the most money inside a selected sub-category?

# 

# \---

# 

# \## Key Findings

# \* \*\*Profitability drops once discounts pass 20% (Chart 1):\*\* Orders discounted above 20% push margins into negative territory. Displaying `SUM(Sales)` alongside `Profit Margin` confirms which negative tiers represent major revenue volume rather than a few small orders.

# \* \*\*Sub-category results differ sharply inside the same category (Chart 2):\*\* Looking at all 17 sub-categories shows that \*\*Tables\*\* and \*\*Bookcases\*\* sit in the high-discount, negative-margin zone, while \*\*Chairs\*\* (also in Furniture) remain profitable.

# \* \*\*Central Region drives Furniture losses (Chart 3):\*\* While Furniture margins hold up well in other regions, the \*\*Central region\*\* shows heavy margin losses due to high average discounting—pointing to a regional discounting issue rather than a product-wide flaw.

# \* \*\*Losses concentrate in specific SKUs (Chart 4):\*\* Clicking \*\*Tables\*\* or \*\*Bookcases\*\* in Chart 2 filters Chart 4 to show the exact 10 products driving the biggest losses so teams know what to reprice first.

# 

# \---

# 

# \## Why I Built It This Way (Design \& Tableau Logic)

# \* \*\*Showing `SUM(Sales)` with `Profit Margin` (Chart 1):\*\* A `-40%` margin on `$500` in sales is minor, while a `-40%` margin on `$350,000` in sales is a major loss. Showing sales volume alongside margin percentages keeps focus on real dollar impact.

# \* \*\*Balancing Detail vs. Readability (Chart 2 vs. Chart 3):\*\* Plotting only 3 Categories on a scatter plot hides problem sub-categories like Tables, so Chart 2 uses all \*\*17 Sub-Categories\*\*. In contrast, a `Region × Sub-Category` heatmap would create 68 cramped boxes, so Chart 3 uses a clean \*\*4 × 3 (`Region × Category`)\*\* grid that is easy to scan on one screen.

# \* \*\*Using `AVG(Discount)` Instead of `SUM(Discount)`:\*\* Adding up discount percentages across orders (e.g., ten 20% discounts = `200%`) has no practical meaning. `AVG(Discount)` shows the typical discount rate given per order line.

# \* \*\*Fixing Drill-Down Rankings with a Context Filter (Chart 4):\*\* In Tableau's Order of Operations, Top/Bottom N filters run \*before\* standard dashboard action filters—which initially caused sub-category clicks to show only 3–4 products or go blank. Adding the sub-category action filter to \*\*Context\*\* forces Tableau to filter to the clicked sub-category \*first\* and then rank the Bottom 10 products inside it.

# 

# \---

# 

# \## Recommendations \& Limitations

# \* \*\*Set a 20% Discount Approval Limit:\*\* Require manager review before applying discounts above \*\*20%\*\* on high-volume orders.

# \* \*\*Tighten Central Region Furniture Discounts:\*\* Audit and cap discount rates specifically for \*\*Central region Furniture\*\* instead of changing prices in profitable regions.

# \* \*\*Reprice or Bundle Top Loss-Making Products:\*\* Review base pricing, vendor costs, and promo eligibility for the Bottom 10 SKUs in \*\*Tables\*\* and \*\*Bookcases\*\*.

# 

# \*\*Note on Data Limitations:\*\* This dataset shows a clear link between heavy discounting and negative profit, though shipping costs, regional pricing, and returns can also affect order-level profit.

# 

# \---

# 

# \## Tools \& Skills

# \* \*\*Tools:\*\* Tableau Desktop, Tableau Public

# \* \*\*Techniques:\*\* Calculated fields, discount bucketing, KPI cards, interactive filter actions, Context Filters (Order of Operations)

