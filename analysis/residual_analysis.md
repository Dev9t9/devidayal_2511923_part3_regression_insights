# Residual Analysis — Final Multiple Model

**Predicted sales** = intercept + Σ(coefficient × value) from the final model.
**Residual** = actual monthly_sales − predicted monthly_sales.
A positive residual means the model **under-predicted** (the store did better than expected);
a negative residual means it **over-predicted** (the store did worse than expected).
Live calculations are in `analysis/regression_workbook.xlsx`, sheet `6_predictions_residuals`.
Model fit: R² = 0.857, residual RMSE ≈ ₹39,000.

## Top 5 largest POSITIVE residuals (model under-predicts)
| Store | Region | Store type | Actual sales | Predicted | Residual |
|---|---|---|---|---|---|
| STR-1058 | East | High Street | 870,937 | 759,920 | **+111,017** |
| STR-1028 | East | Mall | 713,611 | 610,532 | **+103,079** |
| STR-1073 | East | Residential | 813,317 | 721,416 | **+91,901** |
| STR-1051 | East | Airport | 787,716 | 701,381 | **+86,334** |
| STR-1026 | East | Mall | 625,514 | 540,235 | **+85,279** |

## Top 5 largest NEGATIVE residuals (model over-predicts)
| Store | Region | Store type | Actual sales | Predicted | Residual |
|---|---|---|---|---|---|
| STR-1023 | South | Mall | 627,172 | 764,039 | **−136,867** |
| STR-1017 | West | High Street | 685,379 | 805,280 | **−119,901** |
| STR-1012 | West | Residential | 595,468 | 709,914 | **−114,446** |
| STR-1007 | West | Mall | 800,452 | 912,345 | **−111,893** |
| STR-1060 | West | Mall | 721,079 | 808,022 | **−86,942** |

## What these residuals mean in business terms
- A residual of **+₹111,000** (STR-1058) means this store sold about ₹111k *more* than a store
  with its footfall, staffing, marketing and type would normally sell. Something good and
  unmeasured is happening there — a strong local manager, a captive location, loyal customers —
  worth investigating and copying.
- A residual of **−₹137,000** (STR-1023) means the store sold ₹137k *less* than expected given
  its inputs. It has the ingredients to do better but isn't — a turnaround/diagnostic candidate.

## Is the model systematically under- or over-predicting certain store types?
- The **largest positive residuals are concentrated in the East region** (4 of the top 5):
  the model tends to **under-predict East stores** — they out-perform their inputs, so the East
  effect may be slightly understated by the average.
- The **largest negative residuals are concentrated in the West (and one South) Mall stores**:
  the model **over-predicts some West/Mall stores** — a few high-footfall West malls convert
  traffic into sales less efficiently than the model expects.
- Across the four store types the *average* residual is ≈ 0 (the dummies absorb each group's
  mean), so there is no broad bias by type — the misses are **store-specific**, not type-wide.
  That is the useful takeaway: the outliers are individual stores to examine, not a flaw in how
  the model treats a whole category.

## Caveats
Residuals this large (±₹100k+) on a ₹400k–950k sales range show the model is good but not
precise at the individual-store level; ~14% of variation remains unexplained, consistent with
unmeasured local factors. Use predictions for ranking and screening, not exact targets.
