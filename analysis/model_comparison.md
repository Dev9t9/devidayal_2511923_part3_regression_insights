# Model Comparison

Dependent variable: **monthly_sales**. 320 store-months (80 stores × 4 months), Jan–Apr 2025.
A clean comparison table is also in `outputs/regression_summary.xlsx`.

| Item | Simple 1 | Simple 2 | Simple 3 | Multiple (final) |
|---|---|---|---|---|
| **Model name** | Footfall model | Marketing model | Staff model | Full multiple model |
| **Dependent** | monthly_sales | monthly_sales | monthly_sales | monthly_sales |
| **Independent** | footfall | marketing_spend | staff_count | 8 numeric + store_type & region dummies |
| **R-squared** | 0.736 | 0.167 | 0.652 | **0.857** |
| **Significant variables** | footfall (p<0.001) | marketing_spend (p<0.001) | staff_count (p<0.001) | footfall, marketing_spend, staff_count, inventory_availability_pct, competitor_distance_km, customer_rating, holiday_flag, store_type (Airport/Mall/Residential), region (South/West) |

## Explanatory power (R-squared)
- **Footfall alone explains ~74%** of sales variation — by far the strongest single factor.
- **Staff count explains ~65%**, but much of that overlaps with footfall (bigger stores have both more visitors and more staff), so it is partly a proxy for size.
- **Marketing spend explains only ~17%** on its own — it matters, but it is not what primarily separates high- from low-selling stores.
- The **multiple model reaches ~86%**, a clear jump, because it combines complementary drivers and adds store-type and region effects.

## Significant variables
In the final model, all of these are significant at p < 0.05: footfall, marketing_spend,
staff_count, inventory_availability_pct, competitor_distance_km, customer_rating, holiday_flag,
the three store-type dummies, and the South/West region dummies. **avg_discount_pct (p = 0.22)**
and **region = North (p = 0.13)** are not significant.

## Business usefulness
- **Simple models** are easy to explain and good for a single headline ("more footfall → more
  sales"), but they overstate one factor because they ignore everything else.
- **The multiple model** is the decision tool: it shows which levers still matter *after*
  controlling for the others, so leadership does not double-count overlapping effects.

## Limitations (what the models do NOT capture)
- **Association, not causation** — regression shows variables that move together, not proven cause.
- **Only 4 months** of data; no seasonality beyond Q1–early Q2, no long-term trend.
- **Footfall/staff overlap (multicollinearity)** makes their individual coefficients less precise.
- **competitor_distance_km** has a counter-intuitive sign and should not be acted on directly.
- **No store-level fixed effects** — unmeasured store characteristics (location quality, brand) are not captured.
- Discounting shows no reliable effect here, which does not prove discounts never matter — only that this dataset can't detect it.
