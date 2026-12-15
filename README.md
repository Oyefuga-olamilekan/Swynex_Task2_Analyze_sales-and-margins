# Task 02: Swynex_Analyze Sales and Margins

## 1. Objective
This task is to compute net sales, gross profit, gross margin % and return rate by month and category for a simulated retail business (Jan to May 2026).

## 2. Files
| File | Purpose |
|---|---|
| retail-sales-raw.csv | Original input, unchanged |
| task02-sales-analysis.xlsx | Analysis workbook |
| validation-template.csv | Validation test results |

Workbook sheets: **raw** (untouched copy of input), **clean** (cleaned data plus calculation columns), **analysis** (pivot tables), **log** (cleaning record), **validation** (tests).

## 3. Tools
Microsoft Excel: Remove Duplicates, filters, formulas, PivotTables and a calculated field.

## 4. Workflow (original to output)
1. Saved the CSV as a working workbook and kept the original in the **raw** sheet.
2. Copied raw to **clean** and cleaned it there:

| Step | Action | Rows affected | Rows remaining |
|---|---|---|---|
| Start | Raw input | | 525 |
| 1 | Removed exact duplicate rows | 25 | 500 |
| 2 | Removed rows with date = "invalid-date" | 10 | 490 |
| 3 | Removed rows with missing unit_price | 7 | 483 |
| 4 | Standardised category capitalisation (e.g. "home" to "Home") | 9 corrected | 483 |

Note: 8 rows had a missing price, but 1 was already removed in step 2 because it also had an invalid date.

3. Added columns: month, net_sales, cost, gross_profit.
4. Built PivotTables by month and category, plus a return-rate pivot.

## 5. Definitions and formulas
- **Net sales** = quantity x unit_price, for non-returned rows only
- **Cost** = quantity x unit_cost, for non-returned rows only
- **Gross profit** = net sales - cost
- **Gross margin %** = gross profit / net sales (shows N/A if net sales is 0)
- **Return rate** = returned transactions / all valid transactions

## 6. Assumptions
- Rows with returned = 1 are excluded from net sales and cost, but counted in the return rate.
- Rows with invalid dates or missing prices cannot be assigned to a month or valued, so they were excluded and logged, not guessed.
- Category spelling differences were treated as formatting errors and corrected, not deleted.
- Duplicates are rows identical in every column.

## 7. Results
**Overall:** net sales 699,180.00; cost 454,517.12; gross profit 244,662.88; margin 35.0%; return rate 8.1% (39 of 483).

| Month | Net sales | Gross profit | Margin |
|---|---|---|---|
| 2026-01 | 122,380 | 43,818.59 | 35.8% |
| 2026-02 | 138,590 | 51,457.25 | 37.1% |
| 2026-03 | 150,400 | 49,831.21 | 33.1% |
| 2026-04 | 140,890 | 47,995.62 | 34.1% |
| 2026-05 | 146,920 | 51,560.21 | 35.1% |

| Category | Net sales | Gross profit | Margin | Return rate |
|---|---|---|---|---|
| Home | 190,450 | 68,606.18 | 36.0% | 6.4% |
| Electronics | 180,580 | 64,139.99 | 35.5% | 10.1% |
| Office | 172,420 | 58,465.05 | 33.9% | 6.0% |
| Accessories | 155,730 | 53,451.66 | 34.3% | 9.7% |

(Full month x category figures are in the **analysis** sheet.)

## 8. Key findings
1. **Home** leads in net sales (190,450) and margin (36.0%); **Office** has the lowest margin (33.9%).
2. **March** had the highest net sales (150,400) but the lowest margin (33.1%), driven by Home (29.2%) and Office (30.4%).
3. **Electronics (10.1%) and Accessories (9.7%)** have the highest return rates, compared with 6.0% for Office. February had the highest monthly return rate (11.7%).

## 10. Limitations
- 17 rows (about 3% of the unique records) were dropped for bad dates or missing prices, so totals understate activity in the period.
- Only 5 months of data, so trends are indicative, not conclusive.
- Return handling is simplified: returned rows are zeroed out entirely, with no partial refunds.
- Data is synthetic and fictional.


