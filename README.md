# Coffee Shop Sales & Margin Analysis (Q4 2026)



> **Note on data honesty:** This project uses a **simulated 120-order practice dataset** (Oct 1 – Dec 29, 2026, in PKR) created for learning and portfolio demonstration.

## Business Problem
Analyze Q4 2026 sales across three Islamabad coffee shop branches (**Blue Area**, **F-7 Markaz**, and **DHA Phase 2**) to identify top-performing branches, compare category profit margins, and see where discounting erodes profitability.

## Tools & Approach
- **Microsoft Excel / Google Sheets** (`coffee_shop_sales_analysis.xlsx`)
- Live calculated columns on `Raw_Data`: `net_revenue_pkr`, `total_cost_pkr`, `gross_profit_pkr`, and `margin_pct`
- Summary KPIs & dynamic tables on `Summary_KPIs` using `COUNTIF`, `SUMIF`, and `AVERAGEIF` formulas plus embedded charts

## Key Findings
- **Overall Q4 Performance:** 120 orders (213 units sold) generated **PKR 91,258** in net revenue and **PKR 53,602** in gross profit (**58.7%** overall margin).
- **Top vs. Bottom Branch:**
  - **Blue Area:** 48 orders | PKR 38,884 revenue | PKR 22,474 profit (57.8% margin, 3.2% avg discount)
  - **F-7 Markaz:** 42 orders | PKR 30,567 revenue | PKR 18,342 profit (60.0% margin, 3.2% avg discount)
  - **DHA Phase 2:** 30 orders | PKR 21,806 revenue | PKR 12,786 profit (58.6% margin, 5.3% avg discount)
- **Category Margins:**
  - **Tea:** 66.5% margin (4.5% avg discount)
  - **Coffee:** 61.2% margin (1.7% avg discount)
  - **Cold Drinks:** 60.9% margin (5.3% avg discount)
  - **Bakery:** 47.8% margin (5.0% avg discount)
- **Discount Impact:** Bakery items already carry lower base margins, and heavy discounting—especially at DHA Phase 2 (Bakery avg discount **10.0%**, margin **45.7%**)—compresses profitability further.
- **Payment Mix:** Cash (49.2%), Card (26.7%), Digital Wallet (24.2%).

## Actionable Recommendations
1. **Cap standalone Bakery discounts:** Instead of steep discounts on Bakery items, bundle them with high-margin Coffee or Tea drinks to protect gross margin.
2. **Focus growth promotions on DHA Phase 2:** Test targeted morning bundles rather than blanket discounts to lift order volume without sacrificing margin.
3. **Track net margin alongside revenue:** Review `Summary_KPIs` weekly so discount campaigns are evaluated by gross profit contribution, not top-line sales alone.

## Files in This Repository
- `coffee_shop_sales.csv` — Original 120-row simulated dataset
- `coffee_shop_sales_analysis.xlsx` — Complete Excel workbook with live formulas & charts
- `dashboard.png` — Summary visual of branch profit, category margins, and payment mix
- `README.md` — Project documentation and findings
