# Amazon India Sales Dashboard

**Student:** Mahak | **Tool used:** Microsoft Excel

## 1. Project overview

This project analyses Amazon India order performance to help retail and operations managers understand sales, profitability, product demand, order outcomes and regional performance. The interactive dashboard brings the major indicators into one place, helping identify sales opportunities, revenue at risk and areas for operational improvement.

## 2. Dataset

The analysis uses 10,000 order records from 1 January 2024 to 30 August 2026, with 13 original columns and two additional derived fields (Month and Year) in the dashboard workbook. It covers five product categories, 25 products, ten states, five payment methods, three fulfilment methods and four order statuses. The main areas analysed are overall sales and profit over time; category and product performance; order status and revenue at risk; and payment, fulfilment and state performance.

The original course dataset is included as [Amazon_Sales_Data_India.xlsx](data/Amazon_Sales_Data_India.xlsx). It was supplied as Raw data.xlsx and copied without changing its contents. All 10,000 records and all 13 original fields match the dashboard workbook after converting the original date text to Excel date values. The two derived fields (Month and Year) are retained in the dashboard workbook.

## 3. Data preparation

- **Missing values:** No blank or missing cells were found across the 13 original data columns or the two derived fields.
- **Duplicates:** No identical rows or duplicate Order_ID values were found. Each record therefore represents one order in this dataset.
- **Data types and dates:** Order_Date was converted from ISO-formatted date text in the source to actual dates in the dashboard workbook; comparison confirmed that all 10,000 dates retain the original calendar day. Month was checked as a date, Year and Quantity as integers, sales and profit as numeric rupee values, Discount_Pct as a decimal percentage, and the descriptive fields as text. The Month and Year fields match Order_Date for all 10,000 records; no calendar dates were changed.
- **Derived fields:** Month is the first day of the order's month, allowing records to be grouped by month and year. Year is the calendar year of Order_Date. The Calc sheet uses these fields and named ranges for formula-based reporting, filtering, category totals and product rankings.
- **Sales validation:** Quantity × Unit_Price_INR × (1 − Discount_Pct) agrees with Total_Sales_INR to within ₹0.02 per order, consistent with rounding.
- **Cancelled and returned orders:** Both are retained for accurate order-status analysis. Total sales, recorded profit and units include all four statuses, matching the workbook's stated KPI definitions. Returned and cancelled orders carry zero recorded profit. Their full order values are shown separately as sales at risk; this figure is not a verified accounting loss or net revenue.

## 4. KPI definitions

All KPIs use the selected filter criteria unless otherwise noted. One crore equals ₹10,000,000.

| KPI | Calculation | All orders |
| --- | --- | ---: |
| Total sales | SUM(Total_Sales_INR) ÷ 10,000,000 | ₹15.58 Cr |
| Total profit | SUM(Profit_INR) ÷ 10,000,000 | ₹3.32 Cr |
| Total orders | COUNTIFS of matching order records | 10,000 |
| Units sold | SUM(Quantity) | 24,926 |
| Average order value | Total sales in INR ÷ Total orders | ₹15,579 |
| Profit margin % | Total profit ÷ Total sales × 100 | 21.29% |
| Delivered orders | COUNTIFS(Order_Status, "Delivered") | 8,147 |
| Shipped orders | COUNTIFS(Order_Status, "Shipped") | 868 |
| Returned orders | COUNTIFS(Order_Status, "Returned") | 485 |
| Cancelled orders | COUNTIFS(Order_Status, "Cancelled") | 500 |
| Return rate % | Returned orders ÷ Total orders × 100 | 4.85% |
| Cancellation rate % | Cancelled orders ÷ Total orders × 100 | 5.00% |
| Sales at risk | SUM(Total_Sales_INR for returned and cancelled orders) ÷ 10,000,000 | ₹1.56 Cr |
| Sales at risk % | Sales at risk ÷ Total sales × 100 | 10.04% |

Category and product sales shares use their sales divided by total sales; category-specific return and cancellation rates use the category's own order count. The workbook uses SUMIFS and COUNTIFS for dynamic aggregates, and IFERROR to avoid division-by-zero errors. The top products and categories are ranked by sales, not quantity.

## 5. Dashboard preview

![Complete dashboard](screenshots/dashboard.png)

[View the full dashboard PDF](screenshots/dashboard.pdf) | [Open the Excel workbook](dashboard/Amazon_India_Dashboard.xlsx)

## 6. Key findings

1. **Performance is improving over the most recent six months.** Sales for March–August 2026 were ₹3.21 Cr, 13.90% higher than ₹2.82 Cr for September 2025–February 2026. July 2026 was the strongest month (₹0.64 Cr). Total recorded profit was ₹3.32 Cr with a 21.29% profit margin.
2. **Sales are concentrated in Electronics & Mobiles.** This category generated ₹12.36 Cr (79.32% of total order value) from 3,045 orders. Laptop Backpack was the leading product by sales, contributing ₹2.65 Cr (17.03%). The concentration creates exposure to demand or supply changes in a small set of high-value products.
3. **Returns and cancellations represent a significant leakage risk.** Of 10,000 orders, 485 were returned (4.85%) and 500 cancelled (5.00%). Combined, they represent 985 orders and ₹1.56 Cr in order value, or 10.04% of total sales. Beauty & Personal Care had the highest combined return and cancellation rate (10.61% of its orders).
4. **UPI and Amazon fulfilment dominate their respective channels.** UPI accounted for ₹7.85 Cr (50.40%) of sales, while Amazon (FBA) accounted for ₹10.75 Cr (69.02%). Reliability in these channels is especially important because of their share of order value.
5. **Maharashtra is the highest-value state.** It generated ₹2.96 Cr (18.97% of overall sales), followed by Karnataka at ₹2.44 Cr (15.67%) and Delhi at ₹2.24 Cr (14.35%). These three states together contributed roughly 49% of sales, highlighting priority markets without implying higher sales per resident.

## 7. Recommendations

1. Maintain inventory availability for the leading Electronics & Mobiles products while tracking category concentration. Test selected promotions in other categories and evaluate both profitability and unit demand rather than relying solely on total sales.
2. Reduce avoidable returns and cancellations by reviewing product information, dispatch accuracy and fulfilment processes. Prioritise Beauty & Personal Care for a root-cause review because it has the highest combined order-loss rate; measure the improvement using category-level rates.
3. Monitor checkout reliability for UPI and fulfilment performance for FBA, and plan inventory and service capacity around Maharashtra, Karnataka and Delhi. Compare their performance with lower-sales states before deciding where to invest further.

## 8. How to use the dashboard

1. Open the workbook in Microsoft Excel and select the **Overview** tab.
2. Choose a value in any of the five filter dropdowns: Year, Category, State, Payment Method and Fulfilment. Select **All** to clear a filter.
3. Open **Complete Dashboard** for the full set of charts, KPI cards, top-ten products, category-level order outcomes and state-level sales, profit and order counts. It uses the selections from Overview.
4. The monthly trend deliberately ignores the Year filter so the full Jan 2024–Aug 2026 timeline remains visible; it respects the other four filters.
5. For a simple validation, selecting Year = 2025 with all other filters set to All should display 3,744 orders and approximately ₹5.74 Cr in sales after recalculation. Set Year back to All before sharing. Use automatic calculation (Formulas → Calculation Options → Automatic) or press F9 if values do not refresh.

## 9. Limitations

- The dataset ends on 30 August 2026; 2026 is a partial year, so full-year comparisons against 2024 and 2025 would not be like-for-like.
- The all-status sales figure measures recorded order value, not necessarily realised revenue. The dataset does not provide actual refunds, reverse-logistics costs or payment settlement details.
- Customer-level identifiers, acquisition costs, detailed inventory, delivery times and return reasons are not available, so this dashboard cannot establish customer retention, marketing ROI or the causes of returns.
- Sales and profit are descriptive results of the supplied records, not proof of causal relationships or a prediction of future performance.
- The workbook's raw data was reconciled with the original dataset (after converting date text to date values), and all-filter KPI totals were checked independently. Live Excel dropdown/recalculation behaviour should be verified in Excel before submission; static exports show the All-filter view.
