
# Amazon India Sales Dashboard
**Student:** Revam Visave |  **Tool used:** Excel
## 1. Project overview
This dashboard analyzes Amazon India sales performance to help stakeholders track revenue, order fulfillment, customer purchasing patterns, and return/cancellation trends. It is designed for business managers and decision-makers who need a clear, interactive view of sales health across categories, states, and payment methods.<br>

## 2. Dataset
Original Source File: [data](Amazon_Sales_Data_India.xlsx) (preserved untouched as received)<br>
Dataset Dimensions: 10,000 rows × 13 columns<br>
Date Range: 01 January 2024 to 12 April 2026<br>
Scope Covered: Overall sales performance with monthly trends, category and top product analysis, order status (return and cancellation rates), payment methods, fulfillment types, and state-wise performance.<br>

## 3. Data preparation- Checks done: Data Quality Checks: Audited the dataset for missing values, duplicate order entries, inconsistent text formatting, and column data types. Cross-checked the first and last dates against the original file to confirm no accidental date alterations occurred.<br>

Derived Fields Created:<br>
Month-Year — Extracted from the order date to enable chronological monthly trend analysis.<br>
Is_Cancelled — Binary flag (=IF([@Status]="Cancelled", 1, 0)) to count cancelled orders.<br>
Is_Returned — Binary flag (=IF([@Status]="Returned", 1, 0)) to count returned orders.<br>
Net Sales — Revenue field excluding cancelled and returned orders (=IF(OR([@Status]="Cancelled", [@Status]="Returned"), 0, [@Amount])).<br>

Treatment of Cancelled and Returned Orders:<br>
Cancelled and returned orders were retained in the dataset rather than deleted so that operational performance could be accurately tracked via Cancellation Rate % and Return Rate %. However, both statuses were excluded from Net Sales so that reported revenue reflects only valid, completed orders.<br>


## 4. KPI definitions:<br>
Total Sales (Net Sales) =SUM([Net Sales])<br>
Total Orders = COUNTA([Order ID])<br>
Profit Margin % [Insert your Profit / Net Sales formula]<br>
Cancellation Rate % = SUM([Is_Cancelled]) / [Total Orders]<br>
Return Rate % =SUM([Is_Returned]) / [Total Orders]<br>

## 5. Dashboard preview
![Dashboard](screenshot/dashboard.png)<br>

## 6. Key findings
Double down on Maharashtra, Karnataka, and Delhi: Since the top 3 states lead total sales by a wide margin, focus inventory allocation, FBA stock placement, and targeted promotions in these high-demand regions to protect delivery speed and conversion.<br>

Investigate the Q3 2026 revenue dip: Check whether Q3 2026 (~₹11.5M vs. ~₹16.0M in Q2 2026) reflects incomplete quarter data or an actual demand slowdown, and plan festive/seasonal promotions heading into Q4.<br>

Reduce the 7%–11% combined Cancellation & Return rate: Audit the top products and payment methods (especially Cash on Delivery) contributing to the 4%–6% cancellations and 3%–5% returns to minimize avoidable revenue loss.<br>

## 7. Recommendations
1. Business can take action in categorizing Age and Purchasing range in Ages, the Expence people do <br>
2. Rating and Feedback towards the Product<br>

## 8. How to use the dashboard
Interactive Slicers / Filters: Product, Ship State (state_ship), Order Status, Payment Methods, and Categories.<br>
Selecting any slicer option dynamically filters all KPI cards and PivotCharts across the dashboard. Click the Clear Filter icon in the top-right corner of any slicer to reset the view.<br>

## 9. Limitations
Discount Analysis Not Covered: The dashboard does not include discount data or promotional pricing breakdowns, so the impact of discounts on total revenue, order volume, and profit margins cannot be evaluated.<br>
