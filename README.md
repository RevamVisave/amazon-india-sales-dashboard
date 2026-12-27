
# Amazon India Sales Dashboard
**Student:** Revam Visave |  **Tool used:** Excel
## 1. Project overview
This dashboard analyzes Amazon India sales performance to help stakeholders track revenue, order fulfillment, customer purchasing patterns, and return/cancellation trends. It is designed for business managers and decision-makers who need a clear, interactive view of sales health across categories, states, and payment methods.

## 2. Dataset
Original Source File: [data](Amazon_Sales_Data_India.xlsx) (preserved untouched as received)
Dataset Dimensions: 10,000 rows × 13 columns

Date Range: 01 January 2024 to 12 April 2026

Scope Covered: Overall sales performance with monthly trends, category and top product analysis, order status (return and cancellation rates), payment methods, fulfillment types, and state-wise performance.

## 3. Data preparation- Checks done: Data Quality Checks: Audited the dataset for missing values, duplicate order entries, inconsistent text formatting, and column data types. Cross-checked the first and last dates against the original file to confirm no accidental date alterations occurred.

Derived Fields Created:

Month-Year — Extracted from the order date to enable chronological monthly trend analysis.

Is_Cancelled — Binary flag (=IF([@Status]="Cancelled", 1, 0)) to count cancelled orders.

Is_Returned — Binary flag (=IF([@Status]="Returned", 1, 0)) to count returned orders.

Net Sales — Revenue field excluding cancelled and returned orders (=IF(OR([@Status]="Cancelled", [@Status]="Returned"), 0, [@Amount])).

Treatment of Cancelled and Returned Orders:

Cancelled and returned orders were retained in the dataset rather than deleted so that operational performance could be accurately tracked via Cancellation Rate % and Return Rate %. However, both statuses were excluded from Net Sales so that reported revenue reflects only valid, completed orders.


## 4. KPI definitions- Total Sales (Net Sales) =SUM([Net Sales]), Total Orders = COUNTA([Order ID]), Profit Margin % [Insert your Profit / Net Sales formula], Cancellation Rate % = SUM([Is_Cancelled]) / [Total Orders]Return Rate % =SUM([Is_Returned]) / [Total Orders]

## 5. Dashboard preview
![Dashboard](screenshot/dashboard.png)
## 6. Key findings
1. [A finding with a number, for example: Category X gives Y% of total sales]
2. [Finding 2]
3. [Finding 3]
## 7. Recommendations
1. Business can take action in categorizing Age and Purchasing range in Ages, the Expence people do 
2. Rating and Feedback towards the Product
## 8. How to use the dashboard
Interactive Slicers / Filters: Product, Ship State (state_ship), Order Status, Payment Methods, and Categories.

Selecting any slicer option dynamically filters all KPI cards and PivotCharts across the dashboard. Click the Clear Filter icon in the top-right corner of any slicer to reset the view.
## 9. Limitations
Discount Analysis Not Covered: The dashboard does not include discount data or promotional pricing breakdowns, so the impact of discounts on total revenue, order volume, and profit margins cannot be evaluated.