# Amazon India E-Commerce Sales & Operations Dashboard (Power BI)

An end-to-end **Microsoft Power BI** analytics report built on **Amazon India apparel & ethnic wear sales data** (`128K+` domestic order transactions), featuring a custom Spotify-inspired landing page, Amazon-themed Fluent Bento layouts, a Star Schema data model, and DAX KPIs.

---

## Dashboard Preview

### 1. Home / Landing Page
<img width="620" height="358" alt="Screenshot 2026-12-05 172420" src="https://github.com/user-attachments/assets/fcfbe5df-9440-4be9-ae46-f920b656aaee" />


### 2. Executive Overview
<img width="620" height="355" alt="Screenshot 2026-12-05 172506" src="https://github.com/user-attachments/assets/4031aed6-ceeb-41ba-a1cd-5385790f8c94" />

### 3. Logistics & Geography
<img width="617" height="355" alt="Screenshot 2026-12-05 172527" src="https://github.com/user-attachments/assets/62a2ae60-193d-4dbd-b85d-f2ba88e4d845" />


### 4. Product & Pricing
<img width="621" height="358" alt="Screenshot 2026-12-05 172548" src="https://github.com/user-attachments/assets/a9bb1388-81c0-46a9-ad72-2fd776b9bf20" />


---

## Key Business Insights

- **Revenue & Order Scale:** Generated **₹72M Net Revenue** across **120K Orders** (**117K Units Sold**) with an **Average Order Value (AOV) of ₹652.88** and a **14.28% Cancellation Rate**.
- **Top Categories & Size Curve:** **Set (₹36M)** and **Kurta (₹19M)** contribute the bulk of revenue, with sizes **M (20.4K)**, **L**, and **XL (18.9K)** driving peak demand.
- **Logistics & Fulfilment Health:** Achieved an **84.93% Fulfillment Rate** (**102K Shipped Orders**), with **69.78% Fulfilled by Amazon (FBA)** and **68.88% Expedited** shipping vs **31.12% Standard**.
- **Top Revenue Cities:** **Bengaluru (₹6.7M)**, **Hyderabad (₹5.1M)**, **Mumbai (₹4.0M)**, **New Delhi (₹3.6M)**, and **Chennai (₹3.3M)** lead regional sales across India.
- **Product Pricing & Inventory:** Catalog metrics show **74.19% Avg Product Margin** (**₹2.25K Avg Amazon MRP** vs **₹580 Avg Cost TP**) and **12K Warehouse Stock**, with interactive drill-down exploration via a **Decomposition Tree**.

---

## Data Model & Tables

- **`Amazon Sale Report`** *(Fact — 128,975 rows)*: Domestic orders, status, fulfilment, category, size, SKU, city/state, and amount.
- **`May-2022`** *(Dimension — 1,330 rows)*: SKU-level cost (`TP`) and marketplace MRPs.
- **`Sale Report`** *(Dimension — 342 rows)*: SKU stock availability and design details.
- **`International sale Report`** *(37,432 rows)*: Export / B2B transaction records.
- **`Dim_Date`** *(DAX Calendar Table)*: Custom date hierarchy for time-series analysis.

---

## Key DAX Measures Used

```dax
Total Revenue = SUM('Amazon Sale Report'[Amount])

Net Revenue =
CALCULATE(
    [Total Revenue],
    'Amazon Sale Report'[Status] <> "Cancelled"
)

Total Orders = DISTINCTCOUNT('Amazon Sale Report'[Order ID])
Total Units Sold = SUM('Amazon Sale Report'[Qty])
AOV = DIVIDE([Total Revenue], [Total Orders], 0)

Cancelled Orders = CALCULATE([Total Orders], 'Amazon Sale Report'[Status] = "Cancelled")
Cancellation Rate % = DIVIDE([Cancelled Orders], [Total Orders], 0)

Shipped Orders = CALCULATE([Total Orders], 'Amazon Sale Report'[Courier Status] = "Shipped")
Fulfillment Rate % = DIVIDE([Shipped Orders], [Total Orders], 0)
FBA Orders % = DIVIDE(CALCULATE([Total Orders], 'Amazon Sale Report'[Fulfilment] = "Amazon"), [Total Orders], 0)

Avg Amazon MRP = AVERAGE('May-2022'[Amazon MRP])
Avg Cost (TP) = AVERAGE('May-2022'[TP])
Total Stock = SUM('Sale Report'[Stock])
```

---

## Repository Structure

```text
Amazon-India-PowerBI-Dashboard/
├── README.md
├── E-Commerce.pbix                # Main Power BI Desktop file (add your .pbix here)
├── screenshots/                   # Dashboard page screenshots (01_home.png .. 04_product_pricing.png)
└── templates/                     # Custom Power BI backgrounds & JSON color theme
    ├── Amazon_Home_Spotify_Search_V2.png
    ├── Amazon_Fabric_Page1_BG.png
    ├── Amazon_Fabric_Page2_BG.png
    ├── Amazon_Fabric_Page3_BG.png
    └── Amazon_Fabric_Theme.json
```

---

## Tools & Skills Showcased
- **Microsoft Power BI Desktop** (Power Query data cleaning, Locale date parsing, Star Schema modeling)
- **DAX** (Calculated measures, time intelligence, custom sort columns)
- **UI/UX Design** (Custom Amazon-themed Fluent Bento backgrounds, synced slicers, page navigation, Decomposition Tree)

- Created by Deepanshu Saini  |  Data Analyst • Power BI & DAX
