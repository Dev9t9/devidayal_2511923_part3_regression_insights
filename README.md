# Part 3 — Regression-Based Business Insights & Model Interpretation

Regression analysis of retail store performance to identify which factors are most strongly
associated with monthly sales, ending in a business recommendation for leadership.

## 1. Business problem summary
A retail chain's leadership wants to understand what drives monthly sales across stores so they
can decide where to act — marketing spend, inventory availability, staffing, discounting, or
prioritising certain store types/regions. The task: use regression to find the factors most
strongly associated with `monthly_sales` and turn that into a recommendation, while being clear
about what the analysis can and cannot prove.

## 2. Dataset description
`data/business_regression_data.xlsx` — 320 store-months (80 stores × 4 months, Jan–Apr 2025),
14 columns: identifiers (`store_id`, `month`), categoricals (`region`, `store_type`), numeric
drivers (`marketing_spend`, `footfall`, `avg_discount_pct`, `staff_count`,
`inventory_availability_pct`, `competitor_distance_km`, `customer_rating`), a binary
`holiday_flag`, the dependent variable `monthly_sales`, and a secondary metric `monthly_profit`.

## 3. Dependent and independent variables (Task 1)
- **Dependent variable:** `monthly_sales`.
- **Numerical independents:** marketing_spend, footfall, avg_discount_pct, staff_count,
  inventory_availability_pct, competitor_distance_km, customer_rating.
- **Categorical independents:** region, store_type (converted to dummies).
- **Binary:** holiday_flag.
- **Needs cleaning/transformation:** `competitor_distance_km` (6 missing) and `customer_rating`
  (8 missing) filled with their medians; `month` parsed as a period; categoricals dummy-coded.
- **Not used as a predictor:** `monthly_profit` — it is an outcome that moves with sales
  (including it would be leakage), so it is excluded from the models.

## Tools used
- Microsoft Excel — `LINEST`, `SLOPE`, `RSQ`, live prediction/residual formulas, charts.
- OLS linear regression (simple & multiple) with dummy variables; markdown for documentation.

## 4. Data preparation
No duplicate rows and no duplicate store-month combinations. Missing values imputed with medians
(competitor_distance_km → 3.37; customer_rating → 3.9). All numeric ranges checked and sensible
(no negative sales, ratings 2.8–5.0, discount 0–29%, availability 71–99%). Original data is kept
unchanged in sheet `1_original_data`; cleaning is done in `2_cleaned_data`.

## 5. Regression approach
Built three **simple** regressions (one predictor each) and one **multiple** regression
(8 numeric predictors + store_type and region dummies), all on `monthly_sales`. Coefficients,
R², and p-values verified with an OLS fit; predictions and residuals computed with live Excel
formulas in `analysis/regression_workbook.xlsx`.

## 6. Dummy variable approach (Task 3)
Categorical fields are converted to 0/1 indicator columns, dropping one level per field as the
**reference category** to avoid the dummy-variable trap (perfect collinearity):
`store_type` → reference **High Street**; `region` → reference **East**. Each dummy coefficient
reads as the sales difference versus that reference, holding other factors constant. Full
explanation in `outputs/model_equations.md`.

## 7. Model comparison summary
| Model | Independent variable(s) | R² |
|---|---|---|
| Simple 1 | footfall | 0.736 |
| Simple 2 | marketing_spend | 0.167 |
| Simple 3 | staff_count | 0.652 |
| **Multiple (final)** | 8 numeric + store_type & region dummies | **0.857** |

Detail in `analysis/model_comparison.md` and `outputs/regression_summary.xlsx`.

## 8. Final model selected
The **multiple regression** (R² = 0.857, Adjusted R² = 0.850). Chosen because it explains far
more variation than any single-variable model and isolates each driver's effect while holding the
others constant. Equation in `outputs/model_equations.md`.

## 9. Business recommendation
**Footfall** is the dominant, most reliable driver, followed by **inventory availability** and
(more modestly) **marketing spend**; customer rating and holidays also help. Leadership should
prioritise footfall growth and stock availability, spend marketing where it converts (Mall/Airport,
with ROI tracking), and study the over-/under-performing stores flagged by residuals. **Discounting
and competitor-distance should not be over-interpreted.** Full reasoning in
`outputs/final_recommendation.md`.

## 10. Assumptions and limitations
- Regression shows **association, not causation**; confirming causal levers needs an experiment.
- Only 4 months of data — no full seasonality/trend.
- footfall and staff_count overlap (multicollinearity), so their individual coefficients are
  indicative, not exact.
- ~14% of variation is unexplained (unmeasured local factors); use predictions for ranking/screening.
- Median imputation on two columns; `monthly_profit` excluded to avoid leakage.

## 11. Repository structure
```
part3_regression_insights/
├── data/business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx   (7 sheets: original, cleaned, dummies, simple, multiple, predictions/residuals, comparison)
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx    (clean comparison table of all models)
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```

## 12. Screenshots included
- `simple_regression_output.png` — simple regression (footfall) output.
- `multiple_regression_output.png` — full multiple-regression coefficient table with p-values.
- `residuals_preview.png` — predicted values and largest residuals.
- `model_comparison_preview.png` — model comparison table.
