# Amazon India Sales Dashboard

**Student:** Aditya Santosh Agare  
**Tool Used:** Microsoft Excel  

## 1. Project Overview
I built this Excel dashboard to analyze Amazon India sales data across categories, products, payment methods, fulfillment types, and states. The goal was to get a clear view of monthly sales and profit trends, see which categories actually bring in the money, and keep an eye on returns and cancellations.

## 2. Dataset
* **Rows & Columns:** 10,000 rows and 14 columns (`Main` sheet)
* **Date Range:** 1 January 2024 to 30 August 2026
* **Main Columns:** Order_ID, Order_Date, Year, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State

## 3. Data Preparation
* **Basic Checks:** I checked the `Main` sheet for missing values and duplicate orders — found 0 blanks and 0 duplicates across all 10,000 rows.
* **Dates:** Left the `Order_Date` column as it was in the original file so dragging or formatting wouldn't mess up the monthly trend.
* **Pivot Structure:** Created 10 Pivot Tables across three helper tabs (`Objective 1 and 2`, `Objective 3`, and `Objective 4`) and linked them to the slicers on the Dashboard using Report Connections.
* **Returned & Cancelled Orders:** My overall sales and profit numbers reflect the full dataset (gross orders). However, for **Objective 3**, I filtered out *Delivered* and *Shipped* orders so the chart only shows **Returned (485)** and **Cancelled (500)** orders by category.

## 4. KPI Definitions
* **Total Sales:** `=SUM(Total_Sales_INR)` → **₹15.58 Cr** (₹155,789,893.89)
* **Total Profit:** `=SUM(Profit_INR)` → **₹3.32 Cr** (₹33,167,008.49)
* **Total Units Sold:** `=SUM(Quantity)` → **24,926**
* **Profit Margin %:** `=IFERROR(SUM(Profit_INR) / SUM(Total_Sales_INR), 0)` → **21.29%**
* **Average Order Value (AOV):** `=IFERROR(SUM(Total_Sales_INR) / COUNTA(Order_ID), 0)` → **₹15,578.99**
* **Return Rate %:** `=IFERROR(Returned Orders / Total Orders, 0)` → **4.85%** (485 / 10,000)
* **Cancellation Rate %:** `=IFERROR(Cancelled Orders / Total Orders, 0)` → **5.00%** (500 / 10,000)

## 5. Dashboard Preview
![Dashboard](screenshots/dashboard.png)

## 6. Key Findings
1. **Electronics drives most of the revenue:** *Electronics & Mobiles* alone brings in **₹12.36 Cr** (**79.32%** of total sales) and **₹2.63 Cr** in profit. *Home & Kitchen* comes second at **₹1.80 Cr** (11.54%), followed by *Apparel & Fashion* at **₹98.31 L** (6.31%).
2. **Volume doesn't always mean revenue:** *Apparel & Fashion* sold **6,452 units** (second highest after Electronics' 7,579 units), but because prices are lower, it only makes up **6.31%** of total sales.
3. **Good overall margin:** Across all orders, the profit margin holds steady at **21.29%** (₹3.32 Cr profit on ₹15.58 Cr sales).
4. **Almost 10% orders don't complete:** Out of 10,000 orders, **8,147 (81.47%)** are *Delivered* and **868 (8.68%)** are *Shipped*. That leaves **985 orders (9.85%)** either *Cancelled* (500) or *Returned* (485).

## 7. Recommendations
1. **Don't rely only on Electronics:** Since nearly 80% of sales come from one category, running bundle offers or promotions in *Home & Kitchen* and *Beauty & Personal Care* can help spread out the revenue.
2. **Look into the 9.85% returns and cancellations:** The filtered chart in *Objective 3* makes it easy to spot which categories have the most issues. Checking product quality or delivery delays there will help cut down wasted shipping costs.
3. **Cross-sell with Apparel:** *Apparel & Fashion* gets a lot of order volume (6,452 units), so suggesting small add-on items or higher-margin accessories at checkout could help bump up the average order value.

## 8. How to Use the Dashboard
There are three slicers on the `Dashboard` sheet that filter the visuals together:
* **Category:** Pick one or more product categories to zoom in on their numbers.
* **Fulfillment:** Compare orders fulfilled by *Amazon (FBA)* versus *Seller Flex*.
* **Order_Status:** Filter between *Delivered*, *Shipped*, *Returned*, and *Cancelled*.

## 9. Limitations
* The data stops at **30 August 2026**, so 2026 numbers don't cover the full year.
* There is no customer demographic data, ad spend, or specific reason listed for why an order was returned or cancelled.