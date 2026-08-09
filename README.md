# Supply_Chain_Analysis
https://drive.google.com/drive/folders/17MG1iE83OmOjiCGtXrCaUGkq55S3wo3L?usp=sharing
# DataCo Supply Chain — Analytics & Dashboard Project

An end-to-end Excel analytics project built on the **DataCo Global Supply Chain** transactional dataset. The workbook takes ~180K raw order-line records through cleaning, aggregation (PivotTables), and visualization, resulting in three role-specific dashboards: **Operations**, **Sales**, and **CEO / Executive**.

---

## 1. Project Overview

The goal of this project is to turn a large, messy, transaction-level supply chain dataset into decision-ready insights for three different audiences:

| Audience | Core question they need answered |
|---|---|
| **Operations team** | Are we delivering on time? Where exactly are the delays? |
| **Sales team** | What's selling, to whom, where, and how are they paying? |
| **CEO / Executives** | Are we profitable? By region, by year — where should we focus? |

The workbook is self-contained: raw data → cleaned data → pivot tables → charts → interactive dashboards, all inside a single `.xlsx` file.

---

## 2. File Structure (Sheets)

| # | Sheet name | Purpose |
|---|---|---|
| 1 | `DataCoSupplyChainDataset` | Raw source data — 180,519 rows × 53 columns |
| 2 | `cleand_data` | Cleaned working dataset — 180,519 rows × 38 columns |
| 3 | `Pivot_Ops` | PivotTables feeding the Operations dashboard |
| 4 | `Pivot_Sales` | PivotTables feeding the Sales dashboard |
| 5 | `Pivot_CEO` | PivotTables feeding the CEO dashboard |
| 6 | `Dashboard_Operations` | Operations Command Center (charts + KPIs) |
| 7 | `Dashboard_Sales` | Sales Performance dashboard |
| 8 | `Dashboard_CEO` | CEO Strategic Overview dashboard |

All three dashboard sheets share the same top navigation tabs (**Operations Command Center / Sales Performance / CEO Strategic Overview**) so a user can jump between views from any of them.

---

## 3. Data Source & Scale

- **Grain:** one row = one order line item (an order can span multiple rows if it contains multiple products).
- **Volume:** 180,519 rows.
- **Time span:** order dates from 2015 through early 2018 (2018 is a partial year in the data).
- **Geography:** customers and orders across 5 markets — *USCA, Europe, LATAM, Pacific Asia, Africa* — spanning dozens of countries/regions.
- **Original columns (53):** order, customer, product, shipping, and financial fields, including some PII (customer email, password, street address, zip code) and internal IDs.

---

## 4. Data Cleaning Steps (`DataCoSupplyChainDataset` → `cleand_data`)

The following steps were applied to move from raw to analysis-ready data:

1. **Removed personally identifiable information (PII):**
   - `Customer Email`, `Customer Password`, `Customer Zipcode`, `Order Zipcode` were dropped for privacy/compliance.
2. **Removed redundant or non-analytical identifier columns:**
   - `Order Id`, `Order Item Cardprod Id`, `Order Customer Id`, `Product Category Id`, `Product Status`, `Product Image`, `Product Description`, `Order Item Total`, `Order Item Discount`, `Benefit per order` were dropped where the same information existed in another retained column (e.g., `Order Profit Per Order` replaces `Benefit per order`).
3. **Standardized date fields:**
   - `order date (DateOrders)` → `order Date`
   - `shipping date (DateOrders)` → `shipping Date`
4. **No row-level deduplication was needed** — row count is identical before and after cleaning (180,519 rows), confirming the cleaning was purely a column-level reduction (removing noise/PII), not de-duplication.
5. **Result:** a 38-column dataset retaining every field needed for delivery, sales, and profitability analysis while dropping anything sensitive or duplicated.

**Key retained fields include:** `Type` (payment method), `Days for shipping (real)`, `Days for shipment (scheduled)`, `Delivery Status`, `Late_delivery_risk`, `Category Name`, `Customer Segment`, `Market`, `Order Region`, `Order Status`, `Sales`, `Order Profit Per Order`, `Order Item Profit Ratio`, `Order Item Discount Rate`, `Product Name`, `Product Price`, `Shipping Mode`.

---

## 5. Analysis Approach (PivotTables)

Three separate PivotTable sheets were built, one per dashboard, each aggregating the cleaned data along the dimensions that dashboard's audience cares about:

- **`Pivot_Ops`** — delivery status counts, late delivery risk %, average shipping-day gap (real vs. scheduled), order status breakdown, shipping mode vs. days.
- **`Pivot_Sales`** — sales by customer segment, top 10 products by sales volume, sales by payment type, top customer cities.
- **`Pivot_CEO`** — profit and sales by market/region, sales by year, order status/delivery counts at a company-wide level.

---

## 6. Dashboards

### 🚚 Dashboard: Operations Command Center
**Story it tells:** *Are we delivering on time? Where exactly is the problem?*

Charts included:
- Delivery Status Distribution (bar)
- Scheduled vs. Real Shipping Days by Shipping Mode (bar)
- Order Status Distribution (pie)
- Delivery Performance by Region (bar, all 23 order regions)
- Delivery Status Breakdown (doughnut)
- **Map: Late Delivery Risk Rate by Country**

### 💰 Dashboard: Sales Performance
**Story it tells:** *What's selling, to whom, and how are they paying?*

Charts included:
- Sales Breakdown by Customer Segment (doughnut)
- Top 10 Products by Sales Volume (bar)
- Total Sales by Payment Type (bar)
- Top Customer Cities by Sales (bar)
- Sales Trend Over Time (line, by year)

### 📈 Dashboard: CEO Strategic Overview
**Story it tells:** *Are we profitable, and where should we focus?*

Charts included:
- Sales & Profitability by Market (combo bar + line)
- Top 10 Product Categories by Profit Margin Ratio (bar)
- Sales Trend Over Time (line)
- Order Status / Delivery Status summary counts

---

## 7. Key Insights

### Delivery & Operations
- **54.8% of all orders (98,977 of 180,519) arrive late** — this is the single biggest operational red flag in the dataset. `Late_delivery_risk` flags the same ~55% of orders.
- Only **17.8%** of orders shipped exactly on time; **23%** shipped in advance; **4.3%** were cancelled in shipping.
- The average shipping gap (real days vs. scheduled days) is small in aggregate (~3.50 real vs. ~2.93 scheduled days), but it hides a pattern by shipping mode:
  - **Standard Class** is the most reliable — scheduled for 4 days, actual average ≈ 4.0 days (meets promise).
  - **Same Day, First Class, and Second Class** shipments consistently take **longer than promised** (e.g., "Same Day" is scheduled for 0 days but averages ~0.48 days; "Second Class" is scheduled for 2 days but averages ~3.99 days) — premium/faster shipping tiers are the ones most likely to break their own promise, which is counter-intuitive and worth investigating (carrier capacity, order processing bottlenecks, etc.).
- **Order status:** only ~33% of orders are `COMPLETE` (59,491). Large volumes sit in `PENDING_PAYMENT` (39,832) and `PROCESSING` (21,902), and a notable ~2.3% (4,062) are flagged `SUSPECTED_FRAUD`.

### Sales
- Total sales across the dataset: **≈ $36.78M**.
- **Consumer** segment drives the majority of revenue (**$19.1M, ~52%**), followed by **Corporate** ($11.2M, ~30%) and **Home Office** ($6.5M, ~18%).
- **Debit** is the leading payment type by sales value (**$14.1M, ~38%**), ahead of Transfer ($10.2M), Payment ($8.5M), and Cash ($4.0M).
- Revenue is heavily product-concentrated: the **top product**, *Field & Stream Sportsman 16 Gun Fire Safe*, alone generated **~$6.9M**, roughly 19% of tracked top-10 product sales; the top 10 products account for the large majority of itemized sales.
- **Caguas** (Puerto Rico) is by far the top customer city by sales (**~$13.6M**) — an order of magnitude above the next city (Chicago, ~$798K), suggesting either a genuine regional hub or a data concentration worth double-checking.
- Sales were essentially flat year-over-year from 2015–2017 (~$12.3M, $12.3M, $11.8M respectively); 2018 shows only ~$332K, consistent with the data simply ending early in that year rather than a real decline.

### Profitability (CEO view)
- Total profit across all orders: **≈ $3.97M**, an overall margin of **~10.8%** on sales.
- By market, **Europe** and **LATAM** generate the most profit (~$1.17M and ~$1.12M respectively) on strong sales bases (~$10.9M and ~$10.3M), while **Africa** is both the smallest market and lowest absolute profit contributor (~$252K profit on ~$2.29M sales).
- Profit margins are fairly consistent across markets (roughly 10–11%), meaning the profitability gap between regions is driven mainly by **sales volume**, not by regional margin differences.
- By category, **Golf Bags & Carts** has the highest profit margin ratio (**~19%**), notably higher than the next tier (Toys, Fitness Accessories, Women's Clothing, all ~15–16%) — a strong candidate for promotional focus if the goal is margin, not just volume.

---

## 8. Tools & Techniques Used

- **Microsoft Excel** for the entire pipeline: data cleaning, PivotTables, PivotCharts, and a native Excel **Map Chart** (for the late-delivery-risk-by-country visual).
- **PivotTables** as the aggregation engine — no external BI tool required; everything is native to the workbook.
- Dashboard sheets act as a lightweight, clickable "front end" with tab-style navigation across the three views.

---

## 9. How to Use This Workbook

1. Open the file in Excel (charts rely on native Excel PivotTable/Map Chart features — best viewed in Excel 2016+ or Excel 365).
2. Start from any `Dashboard_*` sheet and use the top navigation tabs to switch between **Operations**, **Sales**, and **CEO** views.
3. To explore the underlying numbers behind any chart, go to the matching `Pivot_*` sheet and use the PivotTable field list to slice by any dimension (region, segment, category, shipping mode, year, etc.).
4. To do custom analysis, work from `cleand_data` — it's already free of PII and redundant columns, ready for new PivotTables, formulas, or export to Power BI/Python.

---

## 10. Suggested Next Steps

- Investigate the root cause of late deliveries in premium shipping modes (Same Day / First / Second Class) — this is the highest-impact operational fix available in the data.
- Audit the `Caguas` sales concentration to confirm it reflects real demand and not a data entry/default-value artifact.
- Review the `SUSPECTED_FRAUD` and `PENDING_PAYMENT` order segments — together they represent a meaningful share of orders not converting to `COMPLETE`.
- Consider tiered strategies by market: Europe/LATAM (scale further), Africa (evaluate whether to grow volume or focus on margin), given similar margins but very different sales bases.
