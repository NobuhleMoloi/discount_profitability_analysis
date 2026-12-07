# Discount & Profitability Analysis

## Project Overview

This project uses Tableau to explore profit patterns in the Sample Superstore dataset, with a focus on how discount rates relate to profit margins.

The business has an overall profit margin of 13%. The analysis found a clear pattern: profit margins fall as discounts rise. This raised the question of whether discounting is holding profitability back. An interactive simulation shows how a lower discount rate could change margin and profit, assuming sales stay the same.

Discounting is treated as a possible contributing factor, not a proven cause.

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/nobuhle.moloi/viz/DiscountProfitabilityAnalysis_17948395838370/CategoryInspection)

![Dashboard](https://github.com/NobuhleMoloi/discount_profitability_analysis/blob/main/Dashboard.png)

## Project Context

This was an independent project, built from my own idea on Tableau's Sample Superstore dataset. I built it to practise calculated fields, LOD expressions and parameters on a real business question.

**Business question:** How might lower discount rates improve profitability, given the link between discounts and profit margins?

## Dataset

[Sample Superstore (Orders)](https://public.tableau.com/app/sample-data/sample_-_superstore.xls), a transactional dataset containing:

- Order and shipping information
- Customer and geographical details
- Product categories and subcategories
- Sales, quantity, discount and profit

## Tools Used

- Tableau Public

## Dashboard Components

- **KPI cards:**
  - Current Profit: total company profit
  - Current Margin: overall profit margin
  - Profit @ Simulated Discount: estimated profit at the slider's discount rate
  - Margin @ Simulated Discount: estimated profit margin at the slider's discount rate
- **As Discount Rises, Margin Falls:** profit margin by discount band (0-5%, 5-10%, 10-20%, 20-30%, 30%+)
- **Average Discount & Profit Margin by State:** map shaded by average discount and labelled with profit margin
- **Discount Impact by Category:** average discount and profit margin for each category
- **Simulated Discount Rate slider (0-16%):** drives the two simulation cards
- **Category filter:** applies to the state map only. The KPI cards and other charts show whole-company figures.

## Calculations

| Field | Formula | What it does |
|---|---|---|
| Simulated Discount Rate | Parameter, range 0-16% | The slider: the discount rate to test. |
| Simulated Margin | `AVG([Current Margin]) + (AVG([Discount]) - [Simulated Discount Rate])` | Current margin plus the margin gained by lowering the average discount to the slider value. |
| Simulated Profit | `[Simulated Margin] * SUM([Sales])` | The simulated margin applied to total sales. |

The Current Profit and Current Margin cards use `FIXED` calculations, so they show whole-company figures and do not change with filters.

## Key Insights

**1. Higher discounts go with lower profit margins.**
![Chart](https://github.com/NobuhleMoloi/discount_profitability_analysis/blob/main/As%20Discount%20Rises%2C%20Margin%20Falls%20Chart.png)

Orders with a 0-5% discount earn a profit margin of about 30%. The profit margin falls in every higher discount band, reaching about -10% in the 20-30% band and about -48% above 30%. This points to heavy discounting as a possible contributor to weak profitability.

**2. Furniture has the lowest profit margin of the three categories.**
![Chart](https://github.com/NobuhleMoloi/discount_profitability_analysis/blob/main/The%20Discount%20Impact%20by%20Category%20Chart.png)

| Category | Average Discount | Profit Margin |
|---|---:|---:|
| Furniture | 17% | 3% |
| Office Supplies | 16% | 17% |
| Technology | 13% | 17% |

Furniture's average discount is only slightly higher than Office Supplies' (17% vs 16%), but its profit margin is far lower (3% vs 17%). So discounting alone does not explain Furniture's weak margin. Technology earns the same profit margin as Office Supplies with the lowest average discount.

**3. Some states have negative profit margins.**
![Chart](https://github.com/NobuhleMoloi/discount_profitability_analysis/blob/main/The%20State%20Map.png)

| State | Profit Margin |
|---|---:|
| Texas | -15% |
| Illinois | -16% |
| Colorado | -20% |

These states are also among the darker-shaded states on the map, meaning higher average discounts.

**4. The simulation shows what lower discounts could do.**

At a simulated discount rate of 1%, the overall profit margin rises from 13% to 27%, and profit rises from 292,297 to 638,907. This is a best-case figure because it assumes sales volume does not change.

**What this suggests:** discounts above 20%, the Furniture category and the states with negative profit margins are sensible places to look first. Discounting is not proven to be the only cause of weak profitability, and more analysis would be needed to test the effect on sales volume.

## Limitations

- The Sample Superstore dataset is sample data and may not reflect actual business performance.
- The analysis shows relationships between discounting and profitability, not cause and effect.
- The simulation is a best-case what-if, not a forecast. It assumes every percentage point of discount removed becomes a percentage point of margin, and that sales volume stays the same. It does not account for changes in customer demand.
- The simulated profit and margin depend on where the slider is set. The figures quoted above use a 1% discount rate.
- Average discount is a simple average of discounts, not weighted by sales.
- Other factors that affect profit, such as product costs, shipping and product mix, were not analysed.

## Files in Repository

- `discount-profitability-analysis.twbx`: packaged Tableau workbook
- `dashboard.png`: dashboard screenshot

## Author

Nobuhle Moloi
