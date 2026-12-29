# Amazon India Sales Dashboard

**Student:** Abhay Singh Solanki  
**Tool used:** Microsoft Excel

## 1. Project overview
This project presents an interactive sales analytics dashboard for an Amazon India-style e-commerce dataset. It helps management review sales, profit, order volume, product categories, customer order status, payment methods, fulfillment channels and state-wise performance. The dashboard uses Excel formulas, charts and dropdown filters so key measures can be explored without manually changing the source data.

## 2. Dataset
- Source file: `Amazon Sales Data India.xlsx`
- Records: 10,000 orders
- Columns: 13 fields
- Date range: 01 Jan 2024 to 30 Aug 2026
- Measures and dimensions include order ID/date, category, product, quantity, unit price, discount, sales, profit, payment method, fulfillment, order status and shipping state.
- The source workbook is preserved unedited in `data/Amazon_Sales_Data_India.xlsx`.

## 3. Data preparation
- Checks performed: missing values, duplicate full rows, duplicate order IDs, date range and data types.
- Result: 0 missing cells, 0 duplicate full rows and 0 duplicate order IDs were found.
- The dashboard workbook contains a `Sales_Data` sheet with the imported source records and a derived `Month` field for filtering.
- The original date values are retained as dates in the dashboard workbook; the original dataset file in `data/` is not edited.
- Cancelled and returned orders remain in the overall recorded sales totals because the supplied dataset contains `Total_Sales_INR` for those rows. They are separately identified in the order-status analysis. Therefore, total sales should be interpreted as recorded sales value, not as net realized revenue after returns/cancellations.

## 4. KPI definitions
- **Total Sales** = SUM of `Total_Sales_INR` for records matching the selected filters.
- **Total Profit** = SUM of `Profit_INR` for records matching the selected filters.
- **Total Orders** = COUNT of `Order_ID` records matching the selected filters.
- **Units Sold** = SUM of `Quantity` for records matching the selected filters.
- **Profit Margin %** = Total Profit / Total Sales × 100. Overall dataset margin: 21.29%.
- **Return Rate %** = Returned orders / Total orders × 100. Overall dataset rate: 4.85%.
- **Cancellation Rate %** = Cancelled orders / Total orders × 100. Overall dataset rate: 5.00%.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Recorded sales total **₹155,789,893.89** and recorded profit total **₹33,167,008.49**, across **10,000 orders** and **24,926 units**. Overall profit margin is **21.29%**.
2. **Electronics & Mobiles** is the largest category, contributing **79.3%** of recorded sales.
3. **Maharashtra** is the highest-sales shipping state, contributing **19.0%** of recorded sales.
4. **8,147 orders (81.5%)** are marked Delivered; **485 (4.9%)** are Returned and **500 (5.0%)** are Cancelled.
5. **UPI** is the most frequently recorded payment method with **4,972 orders (49.7%)**. **Amazon (FBA)** is the largest fulfillment channel with **7,054 orders (70.5%)**.

## 7. Recommendations
1. Review the return and cancellation reasons at product and state level; prioritize corrective action for products with above-average return rates before increasing promotion spend.
2. Protect availability and delivery capacity in **Maharashtra** and other high-sales states, while testing targeted campaigns in lower-sales states to improve geographic reach.
3. Maintain a smooth UPI checkout experience while monitoring payment failures and comparing conversion across other payment methods.

## 8. How to use the dashboard
Open `dashboard/Amazon_India_Dashboard.xlsx` in Microsoft Excel. On the `Dashboard` sheet, use the dropdowns for Month, State, Category and Payment. KPI cards and charts are formula-linked and recalculate when filters change. The `Sales_Data` sheet contains the imported records. The `Chart_Data` sheet is hidden and supports the charts.

## 9. Limitations
- The dataset covers only the supplied records and should not be treated as complete Amazon company reporting.
- The data has no customer identifiers, city-level details, delivery timestamps, marketing spend or return/cancellation reason fields.
- Sales totals include records marked Cancelled and Returned; they are not adjusted to net realized sales.
- The Excel dashboard is designed for desktop Excel; formula recalculation may vary in third-party spreadsheet viewers.
- Findings describe this dataset and do not establish causal relationships.
