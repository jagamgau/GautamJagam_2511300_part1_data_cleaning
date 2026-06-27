# Cleaning Log

## 1. Issues Found

- Inconsistent date formats in `order_date` and `ship_date` (mixed text formats, separators, and some unrecognized dates).
- Missing values in key fields: `region`, `ship_mode`, and `discount`.
- Duplicate data issues:
  - Exact duplicate rows (all fields identical).
  - Duplicate `order_id` values with potentially conflicting details.
- Date quality problems:
  - Missing dates.
  - Invalid dates.
  - `ship_date` earlier than `order_date`.
- Discount issues:
  - Missing discount values.
  - Negative discounts.
  - Discounts above the allowed range.
- Status‑related issues:
  - Cancelled orders.
  - Failed payments.
  - Refunded orders requiring separate treatment.
- Potential sales/profit calculation mismatches between:
  - Source `sales` and `profit`.
  - Recalculated values based on quantity, unit price, discount, and cost.

## 2. Cleaning Actions Performed

- Kept the raw dataset unchanged and performed all transformations in `cleaned_orders.xlsx`.
- Standardized `order_date` and `ship_date`:
  - Converted text and mixed formats into real Excel dates using helper columns.
  - Applied a consistent display format to both date columns.
- Created `shipping_delay_days`:
  - Calculated as `ship_date - order_date`.
  - Reformatted as a numeric day count (not a date).
- Added `date_issue_flag` to classify:
  - Missing dates.
  - Invalid dates.
  - Records where `ship_date < order_date` (“Ship before order”).
- Handled missing dimension values:
  - Filled missing `region` with `Unknown`.
  - Filled missing `ship_mode` with `Unknown`.
- Built duplicate‑detection helpers:
  - `row_signature` (concatenation of key fields for exact‑row comparison).
  - `exact_duplicate_flag` (Exact duplicate vs Unique).
  - `order_id_count` (number of occurrences per `order_id`).
  - `order_conflict_flag` (Single order_id / Non‑conflicting duplicate / Conflicting duplicate).
- Created calculated columns:
  - `cleaned_discount` (standardized discount value).
  - `calculated_sales` (from quantity, unit price, and cleaned discount).
  - `calculated_profit` (from calculated_sales and cost).
  - `profit_margin` (profit divided by sales).
  - `order_month` and `order_year` (extracted from `order_date`).
  - `data_quality_flag` (Clean / Warning / Invalid).
- Added mismatch flags:
  - `sales_mismatch_flag` to compare original vs calculated sales.
  - `profit_mismatch_flag` to compare original vs calculated profit.

## 3. Business Rules Applied

- Missing `region`:
  - Filled as `Unknown`.
  - Treated as a warning in data quality review.
- Missing `ship_mode`:
  - Filled as `Unknown`.
  - Treated as a warning.
- Missing `discount`:
  - Treated as `0` in cleaned/calculated fields when other sales fields were valid.
- Negative discount:
  - Flagged as invalid.
- Discount above allowed range:
  - Flagged as invalid.
- Ship date before order date:
  - Flagged as an invalid shipping record via `date_issue_flag` and `business_rule_flag`.
- Cancelled orders:
  - Excluded from completed‑sales summaries.
- Failed payments:
  - Excluded from completed‑sales summaries.
- Refunded orders:
  - Identified and summarized separately.
- Duplicate handling:
  - Exact duplicate rows identified with `row_signature` and `exact_duplicate_flag`.
  - Conflicting duplicate `order_id` records flagged via `order_conflict_flag`.
  - No conflicting records deleted silently.

## 4. Assumptions Made

- Using `Unknown` for missing `region` and `ship_mode` is acceptable because it preserves the record while signalling incomplete data.
- Treating missing discounts as `0` is appropriate for this assignment when other sales fields are valid.
- A small numeric tolerance is acceptable when checking sales/profit mismatches, to avoid false positives from rounding.
- Cancelled, failed, refunded, and invalid‑shipping records should remain in the cleaned dataset for audit/auditability, even when excluded from certain summaries.
- Duplicate handling should prioritize traceability over automatic deletion, especially for conflicting `order_id` records.
- The “allowed range” for discounts is taken from the assignment’s rule descriptions; if not explicitly defined, a reasonable upper bound is used.

## 5. Records Removed

- No records were deleted during the cleaning process.
- All identified duplicates, invalids, and exceptions were preserved and flagged rather than removed.

## 6. Records Flagged

- Date issues:
  - Rows flagged in `date_issue_flag` as Missing date, Invalid date, or Ship before order.
- Business rule exceptions:
  - Rows flagged in `business_rule_flag` for:
    - Missing region / ship_mode / discount.
    - Negative or above‑range discounts.
    - Cancelled orders.
    - Failed payments.
    - Refunded orders.
    - Invalid shipping records.
- Overall data quality:
  - Rows classified in `data_quality_flag` as:
    - `Clean` – no major issues.
    - `Warning` – minor issues (e.g., Unknown region/ship_mode, missing discount).
    - `Invalid` – serious business rule or date violations.
- Duplicates:
  - Rows flagged via `exact_duplicate_flag` as Exact duplicate.
  - Rows flagged via `order_conflict_flag` as Conflicting duplicate for review.
- Calculation mismatches:
  - Rows flagged via `sales_mismatch_flag` and `profit_mismatch_flag` where original and recalculated values differ beyond tolerance.

## 7. Limitations of the Cleaning Process

- The cleaning and validation were performed entirely in Excel, so:
  - Some complex edge cases still rely on manual review.
  - Automated checks are limited to the defined helper columns and rules.
- Conflicting duplicate `order_id` records were not merged or consolidated:
  - They are flagged for review instead of edited, to avoid distorting source data.
- The upper bound for “discount above allowed range” is based on the assignment’s description; if the true business maximum differs, additional clarification would be needed.
- Some sales/profit mismatches may result from upstream rounding or export behaviour rather than genuine data errors.
- All flagged records remain in the cleaned dataset:
  - This preserves auditability but means summary views must explicitly filter on data‑quality flags to avoid mixing invalid rows into KPIs.