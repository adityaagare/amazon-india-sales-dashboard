# Amazon India Sales Dashboard

**Student:** Aditya Santosh Agare  
**Tool Used:** Microsoft Excel  

## 1. Project Overview
I built this Excel dashboard — *Executive Management Overview* — to analyze Amazon India sales data across categories, products, payment methods, fulfillment types, and monthly trends. The goal was to get a clear picture of sales and profit, see which categories and products bring in the most money, and keep an eye on returns and cancellations.

## 2. Dataset
* **Rows & Columns:** 10,000 rows and 14 columns (`Main` sheet)
* **Date Range:** 1 January 2024 to 30 August 2026
* **Main Columns:** Order_ID, Order_Date, Year, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State

## 3. Data Preparation
* **Basic Checks:** I checked the `Main` sheet for missing values and duplicate orders — found 0 blanks and 0 duplicates across all 10,000 rows.
* **Dates:** Left the `Order_Date` column as it was in the original file so dragging or formatting wouldn't mess up the monthly trend.
* **Pivot Structure & Slicers:** Created 10 Pivot Tables across three helper tabs (`Objective 1 and 2`, `Objective 3`, and `Objective 4`) and linked them to the three slicers (**Category**, **Fulfillment**, and **Order_Status**) on the Dashboard using Report Connections.
* **Returned & Cancelled Orders:** My overall sales and profit numbers reflect the full dataset. However, for **Order Status & Revenue Loss** (`Objective 3`), I filtered out *Delivered* and *Shipped* orders so the chart focuses only on **Returned (485)** and **Cancelled (500)** orders by category.
* **Chart Readability:** Because `Count of Quantity` is much smaller than Sales and Profit values, I used a **Combo Chart** with a **Line with Markers** on a **Secondary Axis** so all three metrics stay easy to read together. I also removed gridlines and matched the dashboard around a clean Deep Navy, Warm Orange, and Slate Gray palette.

## 4. KPI Definitions
* **Total Sales:** `=SUM(Total_Sales_INR)` → **₹15,57,89,894** (₹15.58 Cr)
* **Total Profit:** `=SUM(Profit_INR)` → **₹3,31,67,008** (₹3.32 Cr)
* **Total Orders:** `=COUNTA(Order_ID)` → **10,000**
* **Total Units Sold:** `=SUM(Quantity)` → **24,926**
* **Average Order Value (AOV):** `=IFERROR(SUM(Total_Sales_INR) / COUNTA(Order_ID), 0)` → **₹15,578.99**
* **Profit Margin %:** `=IFERROR(SUM(Profit_INR) / SUM(Total_Sales_INR), 0)` → **21.29%**
* **Delivered Orders:** **8,147** (81.47%) | **Shipped Orders:** **868** (8.68%)
* **Return Rate %:** `=IFERROR(Returned Orders / Total Orders, 0)` → **4.85%** (485 / 10,000)
* **Cancellation Rate %:** `=IFERROR(Cancelled Orders / Total Orders, 0)` → **5.00%** (500 / 10,000)

## 5. Dashboard Preview
![Dashboard](screenshots/Screenshot1.png)  
*(A full one-page export is also available in `screenshots/dashboard.pdf`.)*

## 6. Key Findings
1. **Electronics drives most of the revenue:** *Electronics & Mobiles* alone brings in **₹12.36 Cr** (**79.32%** of total sales) and **₹2.63 Cr** in profit. *Home & Kitchen* comes second at **₹1.80 Cr** (11.54%), followed by *Apparel & Fashion* at **₹98.31 L** (6.31%). Top products in the dashboard include *5G Smartphone*, *Smartwatch*, *Wireless Earbuds*, *Power Bank 20000mAh*, and *Water Purifier*.
2. **Volume doesn't always mean revenue:** *Apparel & Fashion* sold **6,452 units** (second highest after Electronics' 7,579 units), but because unit prices are lower, it only makes up **6.31%** of total sales.
3. **UPI and Amazon (FBA) dominate orders:** Among payment methods, **UPI** leads by a wide margin (close to ₹7.8 Cr in sales), followed by **Credit/Debit Card**, **Cash on Delivery (COD)**, **Net Banking**, and **Amazon Pay Later**. For fulfillment, **Amazon (FBA)** generates the bulk of sales (over ₹10.7 Cr), well ahead of **Seller Flex** and **Merchant (FBM)**.
4. **Monthly trend peaks in July and dips after August:** Sales and order quantities stay strong from January through August (peaking around **July**), then drop noticeably from **September to December** because the dataset stops at 30 August 2026 — so Sept–Dec only include 2024 and 2025 data.
5. **Almost 10% orders don't complete:** Out of 10,000 orders, **8,147** are *Delivered* and **868** are *Shipped*. That leaves **985 orders (9.85%)** either *Cancelled* (500) or *Returned* (485).

## 7. Recommendations
1. **Don't rely only on Electronics:** Since nearly 80% of sales come from one category, running bundle offers or promotions in *Home & Kitchen* and *Beauty & Personal Care* can help spread out the revenue.
2. **Look into the 9.85% returns and cancellations:** The filtered chart in *Order Status & Revenue Loss* makes it easy to spot which categories have the most issues. Checking product quality or delivery delays there will help cut down wasted shipping costs.
3. **Keep UPI checkout smooth and expand FBA:** Since customers clearly prefer **UPI** and **Amazon (FBA)** orders dominate, ensuring smooth UPI payment reliability and moving high-demand Seller Flex/FBM items to FBA could improve delivery speed and reduce cancellations.

## 8. How to Use the Dashboard
There are three slicers on the `Dashboard` sheet that filter the visuals together:
* **Category:** Pick one or more product categories to zoom in on their numbers.
* **Fulfillment:** Compare orders fulfilled by *Amazon (FBA)*, *Seller Flex*, and *Merchant (FBM)*.
* **Order_Status:** Filter between *Delivered*, *Shipped*, *Returned*, and *Cancelled*.

## 9. Limitations
* The data stops at **30 August 2026**, which is why the September–December months on the monthly chart appear lower (they only include two years of data instead of three).
* There is no customer demographic data, ad spend, or specific reason listed for why an order was returned or cancelled.
```[cite: 8]
