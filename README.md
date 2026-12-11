# amazon-seller-excel-dashboard
Amazon Seller Sales & Operations Dashboard — Microsoft Excel


The Business Problem

Running a multi-country Amazon storefront means juggling thousands of orders across different product lines, seasons, and payment channels. Without a centralized view, sellers easily miss fulfillment bottlenecks, lose track of which brands actually drive revenue, or get blindsided by seasonal dips. I built this interactive Microsoft Excel dashboard to turn raw multi-year seller logs into a single, real-time command center for commercial and operational decisions.

How a Seller Uses This Dashboard (The Analytical Story)

• 5-Second Health Check (Top KPI Cards): At the top, four dynamic cards track Total Revenue, Average Order Value (AOV), Total Orders, and Delivery Fulfillment Rate (% Delivered), giving immediate visibility into top-line growth and logistics reliability.
• Slicing Across Markets & Time: Using the interactive left-hand slicer panel, a manager can drill down across 6 product categories, 5 countries (India, Germany, Canada, UK, USA), 5 years (2020–2024), and 12 months to isolate regional trends or seasonal peaks in a single click.
• Spotting Revenue & Brand Drivers: The Category-Wise Distribution and Top 5 Brands visuals highlight which product lines and supplier brands generate the bulk of seller revenue—helping prioritize inventory restocks and marketing spend.
• Diagnosing Fulfillment & Checkout Friction: By pairing Order Status Distribution (Delivered vs. Pending, Shipped, Cancelled, and Returned) with Payment Sectors across 6 payment modes (UPI, Credit/Debit Cards, Net Banking, Amazon Pay, and Cash on Delivery), sellers can spot delivery delays and optimize checkout options by region.

Under the Hood (Excel Architecture)
## Dashboard Preview

![Amazon Seller Dashboard](<<img width="612" height="390" alt="Screenshot 2026-12-11 172452" src="https://github.com/user-attachments/assets/fc30b21d-2453-472d-9a03-9f968b8b3698" />
>)


• Data Cleaning & Structuring: Standardized raw transaction logs, validated date hierarchies, and cleaned categorical fields to ensure zero broken lookups.
• Dynamic Pivot Engine: Built linked Pivot Tables powering all five core charts and automated KPI cards.
• Unified Multi-Slicer Controls: Connected four multi-dimensional slicers across every Pivot Table so selecting a single country, category, or month updates the entire dashboard simultaneously.
• Formula-Driven KPIs: Used GETPIVOTDATA, SUMIFS, COUNTIFS, and conditional formatting to keep headline metrics accurate under any filter combination.
