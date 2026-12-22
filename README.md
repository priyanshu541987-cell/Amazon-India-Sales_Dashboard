# Indian Amazon Product Dashboard

**Student:** Priyanshu Kumari Sharma S | **Tool used:** Excel

## 1. Project overview
This dashboard analyzes Indian Amazon product sales to give business stakeholders a clear view of overall revenue, profitability, category and product performance, order statuses, and regional trends. It helps identify primary revenue drivers, monitor return and cancellation losses, and guide actionable business decisions.

## 2. Dataset
- **Size:** 10,000 orders across 24,926 total units sold
- **Date range:** January 2024 – August 2026
- **Scope covered:** Overall KPIs with a monthly sales and profit trend, category-wise sales/profit and units sold, top 10 products, order status breakdown (delivered, shipped, returned, cancelled), category-wise return and cancellation volume/rates, and payment, fulfilment, and state performance insights.

## 3. Data preparation
- **Checks done:** Verified data types, checked for missing values and duplicate order entries, and kept the original dataset date column intact.
- **Fields I created:** Month-Year (for the monthly sales and profit trend), Average Order Value (AOV), Profit Margin %, Return Rate %, and Cancellation Rate %.
- **How I treated cancelled and returned orders:** Kept cancelled and returned orders in the total order count (10,000) to accurately measure the Return Rate (4.85%) and Cancellation Rate (5.00%), while separately tracking their financial impact on lost revenue (₹1.56 Cr combined).

## 4. KPI definitions
- **Total Sales** = `=SUM(Total_Sales_INR)` → **₹15,57,89,893.89**
- **Total Profits** = `=SUM(Profit_INR)` → **₹3,31,67,008.49**
- **Total Orders** = `=COUNTA(Order_ID)` → **10,000**
- **Total Units Sold** = `=SUM(Quantity)` → **24,926**
- **Average Order Value (AOV)** = `=Total Sales / Total Orders` → **₹15,578.99**
- **Profit Margin %** = `=Total Profits / Total Sales` → **21.29%**
- **Return Rate %** = `=COUNTIF(Order_Status, "Returned") / Total Orders` → **4.85%**
- **Cancellation Rate %** = `=COUNTIF(Order_Status, "Cancelled") / Total Orders` → **5.00%**

## 5. Dashboard preview
 ![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **Overall Performance & Trend:** The business generated **₹15.58 Cr** in total sales and **₹3.32 Cr** in profit (**21.29%** profit margin) across **10,000 orders** (**24,926 units**, **₹15,579 AOV**). Sales remained steady in 2024–2025, rising **+7.2%** in 2026 (Jan–Aug YoY), peaking in **July 2026 (₹64.44 L)** and dipping in **April 2025 (₹39.99 L)**.
2. **Category & Product Performance:** **Electronics & Mobiles** leads with **73.5%** of sales (7,579 units), followed by **Home & Kitchen** (₹1.80 Cr) and **Apparel & Fashion** (6,402 units). **Pantry & Groceries** lags behind (2,477 units, ₹15.27 L). Margins stay ~21% across all categories. Among products, **Laptop Backpack** is #1 (**₹2.65 Cr**, 17% of sales) and the top 5 electronics products dominate overall revenue, while **Mixer Grinder 750W** is #10 (₹38.22 L).
3. **Order Status & Revenue Loss:** **90.15%** of orders were fulfilled (**8,147 Delivered**, **868 Shipped**), while **4.85%** were **Returned (485)** and **5.00%** were **Cancelled (500)**—resulting in **₹1.56 Cr** in lost revenue (₹79.68 L from returns, ₹76.88 L from cancellations). **Electronics** drives **79.4%** of total revenue loss (returns + cancellations at 54.7%); **Apparel** leads in cancellations (57.4%).
4. **Payment, Fulfilment & Geography:** **UPI** leads payment methods (**50.4%** of sales, ₹7.86 Cr), followed by **Cards (19.9%)**. **Amazon FBA** drives **69.0%** of sales (₹10.75 Cr). The top 3 states—**Maharashtra (₹2.96 Cr)**, **Karnataka (₹2.48 Cr)**, and **Delhi (₹2.24 Cr)**—generate **49%** of total sales.

## 7. Recommendations
1. **Cut Electronics Returns:** Improve product specifications and quality checks in Electronics & Mobiles to reduce the **₹64.36 L** in return losses.
2. **Reduce Apparel Cancellations:** Sync stock levels accurately and speed up order dispatch to bring down the high cancellation share in Apparel & Fashion.
3. **Grow Weak Categories & Top Markets:** Bundle Pantry & Groceries items to lift order volume and focus Amazon FBA stock in the top 3 states (Maharashtra, Karnataka, and Delhi) that drive 49% of total sales.

## 8. How to use the dashboard
Use the **Category** slicer on the left panel (`Apparel & Fashion`, `Beauty & Personal Care`, `Electronics & Mobiles`, `Home & Kitchen`, `Pantry & Groceries`) to dynamically filter the KPI cards and charts. Click the clear-filter icon on the slicer to return to the full dataset view.

## 9. Limitations
The dataset does not include customer-level demographics, marketing ad spend, exact shipping costs, or specific reason codes behind returns and cancellations.
