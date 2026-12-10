# Fresh Distribution – Supply Chain OTIF Analysis-Data-Model-KPI-Analysis | Power BI

##  Project Overview
A **Power BI Supply Chain Analytics project** focused on evaluating delivery performance, order fulfillment, and customer service levels.
The project analyzes **31,729 orders and 57,096 order lines** across March–August 2022, using a Star Schema data model and business-focused KPIs to measure operational performance against customer-specific service targets.

##  Business Objectives
- Monitor On-Time, In-Full, and OTIF delivery performance.
- Evaluate customer service-level compliance against targets.
- Identify delivery delays and order fulfillment gaps.
- Analyze product-level quantity shortfalls.
- Support data-driven operational decisions.

## Dataset & Data Model
- **Source:** 6 CSV files (2 fact tables and 4 dimension tables).
- **Customers:** 35 customer/branch IDs across 15 distributor chains.
- **Products:** 18 SKUs across Dairy, Food, and Beverages.
- **Orders:** 31,729 unique orders.
- **Order Lines:** 57,096 transactional records.
- **Data Model:** Star Schema with Customers, Products, Date, and Order Targets dimensions.

## Data Preparation & Validation
- Standardized inconsistent date formats and column names.
- Verified 100% referential integrity across customer and product keys.
- Confirmed zero duplicate records and null values.
- Validated delivery performance flags against actual dates and quantities.
- Reconciled both fact tables across all 31,729 unique orders.

## Key Performance Indicators
* **On-Time %** :- Measures delivery punctuality.
* **In-Full %** :- Measures complete order fulfillment.
* **OTIF %** :- Measures orders delivered both on time and in full.
* **Line Fill Rate** :- Measures delivered quantity against ordered quantity.
* **Shortfall Quantity** :- Tracks unmet customer demand.
* **OTIF Gap vs Target** :- Measures performance against customer commitments.
* **Average Delivery Delay** :- Tracks average delivery delay in days.

## Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX
- CSV / Excel

## Business Value
Provides management with a structured view of supply chain performance, helping identify service-level gaps, monitor fulfillment efficiency, evaluate customer performance, and improve delivery reliability.

**Project Domain:** Supply Chain Analytics | Business Intelligence | Operational Performance
* **Screenshot** :-
![Power BI Dashboard](https://github.com/mayankchandel1106/Supply-Chain-OTIF-Data-Model-KPI-Analysis/blob/main/Supply_chain_analysis_dashboard_screenshot.jpg)
