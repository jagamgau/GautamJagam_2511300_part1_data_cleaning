# Retail Orders Data Cleaning and Analysis

## 1. Problem Summary

A retail company has exported order‑level sales data from multiple internal systems into a single Excel file.  
The raw dataset contains inconsistent formats, missing values, duplicates, invalid discounts, calculation mismatches, and order status issues that make analysis unreliable.

The goal of this project is to:

- Clean and standardize the dataset (`cleaned_orders.xlsx`).
- Validate business rules for dates, discounts, and order statuses.
- Document data quality issues and decisions.
- Produce summary pivot reports for management review.

---

## 2. Dataset Description

**Source file**

- `raw_orders.xlsx` (provided via shared drive).
- Each row represents a single order line.

**Key columns**

- Order details: `order_id`, `order_date`, `ship_date`, `order_status`, `payment_status`.
- Customer info: `customer_id`, `customer_name`, `segment`, `region`, `state`, `city`.
- Product info: `category`, `sub_category`, `product_name`, `ship_mode`.
- Measures: `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`.

**Cleaned file**

- `cleaned_orders.xlsx` – all cleaning, flags, and calculated columns were applied here, while the raw file remained unchanged.

---

## 3. Tools Used

- **Microsoft Excel**
  - Data cleaning, formulas, and helper columns.
  - PivotTables and PivotCharts for summary reports.
- **Basic Excel features**
  - Tables, filters, Go To Special (Blanks), conditional formatting.
  - Functions: `IF`, `OR`, `AND`, `ISBLANK`, `ISERROR`, `DATEVALUE`, `MONTH`, `YEAR`, `COUNTIF`, `ABS`.

No external libraries or code were required; all work was performed inside Excel.

---

## 4. Cleaning Steps Performed

1. **Preserved raw data**
   - Raw file placed in `data/raw_orders.xlsx`.
   - All changes performed in `data/cleaned_orders.xlsx`.

2. **Date cleaning and validation**
   - Converted mixed `order_date` and `ship_date` formats to real Excel dates using helper columns and `DATEVALUE`.
   - Standardized display format for both date columns.
   - Created `shipping_delay_days` = `ship_date - order_date`, formatted as numeric days.
   - Added `date_issue_flag` to classify:
     - Missing dates.
     - Invalid dates.
     - Ship date earlier than order date.

3. **Missing values handling**
   - Filled missing `region` with `Unknown`.
   - Filled missing `ship_mode` with `Unknown`.
   - Treated missing `discount` as `0` in cleaned/calculated fields when other sales fields were valid.

4. **Duplicate detection**
   - Built `row_signature` by concatenating key fields to identify exact duplicate rows.
   - Added:
     - `exact_duplicate_flag` (Exact duplicate vs Unique).
     - `order_id_count` (number of occurrences per `order_id`).
     - `order_conflict_flag` (Single order_id / Non‑conflicting duplicate / Conflicting duplicate).
   - Duplicates were flagged, not deleted.

5. **Calculated columns**
   - `cleaned_discount` – standardized discount (missing → 0, invalid flagged separately).
   - `calculated_sales` – `quantity * unit_price * (1 - cleaned_discount)`.
   - `calculated_profit` – `calculated_sales - cost`.
   - `profit_margin` – `profit / sales` (or using calculated values).
   - `order_month` and `order_year` – derived from `order_date`.
   - `data_quality_flag` – overall classification (Clean / Warning / Invalid).

6. **Mismatch checks**
   - `sales_mismatch_flag` – compares original vs calculated sales with tolerance.
   - `profit_mismatch_flag` – compares original vs calculated profit.

---

## 5. Business Rules Applied

- **Missing region**
  - Fill as `Unknown`.
  - Flag as a warning in data quality review.

- **Missing ship_mode**
  - Fill as `Unknown`.
  - Flag as a warning.

- **Missing discount**
  - Treat as `0` only if other sales fields are valid.

- **Negative discount**
  - Flag as invalid.

- **Discount above allowed range**
  - Flag as invalid.

- **Ship date before order date**
  - Flag as an invalid shipping record.

- **Cancelled orders**
  - Do not contribute to completed‑sales summaries.

- **Failed payments**
  - Do not contribute to completed‑sales summaries.

- **Refunded orders**
  - Summarize separately from normal completed orders.

- **Duplicate handling**
  - Exact duplicate rows documented via `exact_duplicate_flag`.
  - Conflicting duplicate `order_id` records flagged via `order_conflict_flag`.
  - No conflicting duplicates removed silently.

---

## 6. Summary of Data Quality Issues Found

- **Missing / Unknown values**
  - Region and ship_mode missing in several records (standardized to `Unknown`).
  - Discount missing in some orders (treated as 0 for calculations).

- **Date issues**
  - Multiple orders with invalid date text or inconsistent formats.
  - Some records with missing `order_date` or `ship_date`.
  - A small number of records where `ship_date` is earlier than `order_date`.

- **Discount issues**
  - Negative discount values.
  - Discounts exceeding the allowed range.

- **Order and payment status issues**
  - Cancelled orders present alongside completed orders.
  - Failed payments and refunded orders that needed special treatment.

- **Duplicates**
  - Exact duplicate rows identified.
  - Duplicate `order_id` values with conflicting non‑key fields.

- **Sales/profit mismatches**
  - Rows where original `sales` / `profit` did not match recalculated values based on quantity, price, discount, and cost.

---

## 7. Summary of Final Pivot Reports (`outputs/pivot_summary.xlsx`)

1. **Sales and profit by region**
   - Pivot summarizing total sales and total profit per region.
   - Often filtered to completed and paid orders, sorted by highest sales.

2. **Sales and profit by category and sub‑category**
   - Pivot showing sales and profit by product category and sub‑category.
   - Used to identify top‑performing product groups.

3. **Order count by ship mode**
   - Pivot counting orders per shipping mode (`Standard Class`, `Second Class`, `Same Day`, etc.).
   - Highlights logistics preferences and volume distribution.

4. **Profit margin by customer segment**
   - Pivot calculating average profit margin by segment (Consumer, Corporate, Small Business, Home Office).
   - Used to compare segment‑level profitability.

5. **Refunded / cancelled / failed orders by region**
   - Pivot summarizing the count of problematic orders by region (cancelled, failed, refunded).
   - Helps identify regions with higher operational or payment risks.

6. **Monthly sales trend**
   - Pivot using `order_year` and `order_month` to show monthly sales over time.
   - Often filtered to completed and paid orders and presented as a trend (line) chart.

---

## 8. Key Business Insights (Examples)

- **Regional performance**
  - Some regions consistently generate higher sales and profit than others.
  - Profit margins may vary significantly by region, highlighting areas with pricing or cost challenges.

- **Product category behavior**
  - Certain categories/sub‑categories (e.g., technology or office supplies) drive the majority of revenue.
  - Some product groups show strong sales but weaker profit margins, indicating discounting or cost issues.

- **Shipping and logistics**
  - Particular ship modes handle the bulk of orders, which may influence carrier negotiations and capacity planning.
  - Same‑day or faster modes may correspond to higher‑value orders or specific segments.

- **Customer segments**
  - Segments such as Corporate or Small Business may show higher average profit margins compared to Consumer.
  - Segment analysis clarifies where marketing and relationship‑management efforts deliver the best financial returns.

- **Risk and exception patterns**
  - Certain regions or segments have higher counts of cancelled, failed, or refunded orders.
  - These patterns can inform fraud checks, payment gateway optimization, or customer communication improvements.

- **Time trends**
  - Monthly sales trends reveal seasonality and peaks (e.g., year‑end or festival periods).
  - Insight into trend patterns supports forecasting and inventory planning.

---

## 9. Assumptions and Limitations

**Assumptions**

- `Unknown` is an acceptable standardized value for missing `region` and `ship_mode`, preserving rows while signalling incomplete information.
- Missing discounts can be treated as `0` where other sales fields are valid, as guided by the assignment.
- A small tolerance in mismatch checks (e.g., 0.01) is reasonable to account for rounding differences.
- Cancelled, failed, refunded, and invalid shipping records should remain in the cleaned dataset, but be excluded from “completed sales” summaries.

**Limitations**

- Cleaning relies on Excel‑based formulas and manual review; complex anomalies may require deeper investigation or scripting.
- Conflicting duplicate `order_id` records were not merged; they remain flagged for manual resolution to avoid changing source facts.
- The “allowed range” for discount values is based on assignment guidance; real‑world business rules may differ.
- Some sales/profit mismatches may be due to upstream system rounding or export behaviour rather than true errors.
- Pivot summaries depend on correct filtering (e.g., excluding invalid or non‑completed orders); incorrect filters can mis‑state metrics.

---

## 10. Screenshots Included

Screenshots (referenced separately) illustrate:

- Raw vs cleaned date formats.
- Example rows with shipping delay and date flags.
- Duplicate detection helpers (`row_signature`, `exact_duplicate_flag`, `order_conflict_flag`).
- Business rule flags and `data_quality_flag` values.
- Example PivotTables for region, category/sub‑category, ship mode, segment, status, and monthly trends.

These visuals help evaluators quickly see how the cleaning steps and business rules were implemented.