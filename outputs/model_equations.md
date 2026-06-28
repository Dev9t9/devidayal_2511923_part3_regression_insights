# Model Equations

Dependent variable: **monthly_sales** (₹ per store-month). 320 store-months, 80 stores, Jan–Apr 2025.

## 1. Simple regression equations
```
monthly_sales = 446,410.58 + 35.678 × footfall                 (R² = 0.736)
monthly_sales = 560,777.35 +  2.130 × marketing_spend          (R² = 0.167)
monthly_sales = 400,551.47 + 16,984.029 × staff_count          (R² = 0.652)
```

## 2. Multiple regression equation (final model)
```
monthly_sales =  61,843.31
              +     27.336 × footfall
              +      1.210 × marketing_spend
              +  3,508.40  × staff_count
              - 41,243.15  × avg_discount_pct
              +  3,062.21  × inventory_availability_pct
              -  3,438.11  × competitor_distance_km
              + 12,509.46  × customer_rating
              + 15,157.29  × holiday_flag
              + 24,475.84  × (store_type = Airport)
              + 12,613.59  × (store_type = Mall)
              - 20,219.26  × (store_type = Residential)
              +  9,948.71  × (region = North)
              + 21,089.57  × (region = South)
              + 25,291.42  × (region = West)
```
R² = 0.857 · Adjusted R² = 0.850 · F-test p < 0.001 · N = 320.

## 3. Explanation of each coefficient
- **Intercept (61,843):** baseline sales for the reference store (High Street, East) with all numeric drivers at 0 — not literally meaningful, just the anchor.
- **footfall (+27.3):** each additional monthly visitor is associated with ~₹27 more sales, holding everything else constant. The dominant driver.
- **marketing_spend (+1.21):** each extra ₹1 of marketing is associated with ~₹1.21 more sales — a positive but modest return once footfall and staff are accounted for.
- **staff_count (+3,508):** each extra staff member is associated with ~₹3,508 more sales (smaller than the simple model, because footfall now absorbs much of the store-size effect).
- **avg_discount_pct (−41,243, not significant):** direction suggests deeper discounting is associated with lower sales, but p = 0.22, so we do **not** treat this as a reliable effect.
- **inventory_availability_pct (+3,062):** each extra percentage point of product availability is associated with ~₹3,062 more sales — keeping shelves stocked matters.
- **competitor_distance_km (−3,438):** stores farther from a competitor show slightly lower sales — likely because competitors cluster in high-traffic commercial zones; interpret with care (association, not a lever to pull).
- **customer_rating (+12,509):** higher satisfaction is associated with higher sales once other factors are held constant.
- **holiday_flag (+15,157):** holiday periods add ~₹15k in sales.
- **Store-type dummies (vs High Street):** Airport (+24,476) and Mall (+12,614) out-sell High Street; Residential (−20,219) under-performs it.
- **Region dummies (vs East):** West (+25,291) and South (+21,090) out-sell East; North (+9,949) is not statistically distinguishable from East (p = 0.13).

## 4. Explanation of dummy variables
Categorical fields cannot enter a regression as text, so each is converted to 0/1 indicator
columns. For a category with k levels we create k − 1 dummies and leave one out as the
**reference category** — including all k would make the columns perfectly collinear (the "dummy
variable trap") and the model could not be estimated.

- **store_type** (4 levels) → 3 dummies; reference = **High Street**.
- **region** (4 levels) → 3 dummies; reference = **East**.

Each dummy coefficient is read as "sales difference versus the reference category, holding
everything else constant."

## 5. Reference categories used
- store_type → **High Street** (the most common type, 116 rows — a natural baseline).
- region → **East** (the most common region, 104 rows).

## 6. Final model selected
The **multiple regression** above is the final model.

## 7. Reason for selecting the final model
It explains ~86% of the variation in monthly sales (vs 74% for the best single-variable model),
and — unlike the simple models — it isolates the effect of each driver while holding the others
constant. That separation is what lets leadership see, for example, that marketing still adds
value *after* footfall is accounted for, and that store type and region matter independently.
