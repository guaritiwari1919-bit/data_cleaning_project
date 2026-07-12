# Superstore Sales — Excel Data Cleaning & Analysis

A portfolio project demonstrating data cleaning, PivotTables, and chart-building in Excel, using the classic Sample Superstore dataset (9,800 orders).

## Dataset

- **Source:** Sample Superstore dataset (`train.csv`, Kaggle)
- **Size:** 9,800 rows × 18 columns
- **Fields:** Order details, customer info, geography, product category, and Sales
- **Note:** This version includes Sales only — no Profit, Quantity, or Discount columns, so the analysis focuses on sales volume and distribution rather than margin.

## Files

| File | Description |
|---|---|
| `superstore_raw.xlsx` | Original, untouched dataset (the "before") |
| `superstore_cleaned.xlsx` | Cleaned dataset with PivotTables and charts (the "after") |
| `Superstore_Portfolio/` | Before/after screenshots used as evidence of each fix |

## Data Quality Issues Found

| Issue | Details | Fix Applied |
|---|---|---|
| Dates stored as text | `Order Date` and `Ship Date` were text strings in DD/MM/YYYY format, left-aligned, not usable for time-based analysis | Converted using Text to Columns (Delimited → Date: DMY) into real Excel date values |
| Missing Postal Codes | 11 rows, all for Burlington, Vermont, had blank Postal Code | Filtered to blanks, filled with the correct ZIP (05401) using Ctrl+Enter |
| Unverified duplicates | No exact duplicate rows expected, but not yet confirmed | Ran Remove Duplicates to formally verify; 9,800 unique rows confirmed intact |
| Category-field consistency | Ship Mode, Segment, Region, Category could contain inconsistent spellings/casing | Verified via quick PivotTable unique-value counts: Ship Mode (4), Segment (3), Region (4), Category (3) — all clean, no fixes needed |

## Cleaning Process

1. Preserved the original file as `superstore_raw.xlsx` (before) and worked on a separate copy for all edits
2. Converted Order Date and Ship Date from text to real date values
3. Filled 11 missing Postal Codes for Burlington, VT
4. Ran Remove Duplicates to confirm no duplicate rows existed
5. Spot-checked categorical columns via PivotTable unique-value counts to confirm clean, consistent values
6. Converted the cleaned range into a formal Excel Table (`tbl_Superstore`) for dynamic, auto-expanding PivotTable sources

## PivotTables Built

1. **Sales by Category & Sub-Category** — identifies which product lines drive the most revenue
2. **Sales by Region & State** — geographic breakdown of sales performance
3. **Sales by Segment** — revenue split across Consumer, Corporate, and Home Office
4. **Sales by Month/Year** — time trend, grouped from daily order dates into monthly buckets

## Charts

- **Sub-Category Sales** — horizontal bar chart (17 sub-categories read better horizontally)
- **Region Sales** — column chart
- **Monthly Sales Trend** — line chart, highlighting seasonal spikes (notably Nov/Dec)

*(Note: Pivot_Segment table was built but not charted in this version — a pie/donut chart could be added as a future enhancement.)*

## Tools & Techniques Used

Text to Columns · Go To Special (Blanks) · Ctrl+Enter fill · Remove Duplicates · Excel Tables · PivotTables · PivotCharts · Date grouping

## Key Insights

- **Total Sales: $2,261,536.78** across 9,800 orders (2015–2018)
- **Technology is the top category** at $827,456 (36.6% of total sales), narrowly ahead of Furniture ($728,659) and Office Supplies ($705,422)
- **Phones is the top sub-category** ($327,782), followed by Chairs ($322,823); Fasteners is the smallest at just $3,002
- **West is the strongest region** ($710,220), driven heavily by California alone ($446,306 — nearly 20% of total company sales)
- **Clear seasonality**: September and November are consistent yearly spikes, with November 2018 the single highest month on record ($117,938) — likely holiday-driven
- **Steady growth**: annual sales rose from $479,856 (2015) to $722,052 (2018), roughly 50% growth over four years, after a flat 2016

---
*Project completed as an Excel skills portfolio piece — cleaning workflow and analysis performed manually in Excel to demonstrate practical data-cleaning and PivotTable proficiency.*
