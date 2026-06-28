# Final Recommendation — Drivers of Monthly Store Sales

**To:** Retail Leadership · **From:** Business Analytics · **Based on:** regression of 320
store-months (80 stores, Jan–Apr 2025). Final model R² = 0.857.

## 1. Which factors are most strongly associated with monthly sales?
In order of strength and reliability:
1. **Footfall** — the dominant driver. Alone it explains ~74% of sales variation; in the full
   model each extra visitor is worth ~₹27 in sales. Getting more people through the door is the
   single biggest lever.
2. **Staff count** — strongly associated (+₹3,508 per staffer in the full model), though it
   partly reflects store size that also drives footfall.
3. **Inventory availability** — +₹3,062 per percentage point of availability; well-stocked
   stores sell more.
4. **Marketing spend** — positive and significant (+₹1.21 per ₹1) but a *modest* return once
   footfall is accounted for.
5. **Customer rating** and **holiday periods** — both add meaningfully (+₹12.5k per rating
   point, +₹15k on holidays).
6. **Store type & region** — Airport and Mall stores out-sell High Street; West and South
   regions out-sell East. These are structural context, not levers.

## 2. Which variables should leadership focus on?
The **controllable, reliable** levers: **footfall, inventory availability, and marketing spend**
(with disciplined ROI tracking), supported by **staffing** and **customer experience/rating**.
Footfall and availability give the clearest, most dependable association with higher sales.

## 3. Which variables should NOT be over-interpreted?
- **avg_discount_pct** — not statistically significant (p = 0.22). Do **not** conclude that
  discounting raises or lowers sales from this data.
- **competitor_distance_km** — significant but with a counter-intuitive sign (farther competitor
  ↔ slightly lower sales), almost certainly because competitors cluster in high-traffic areas.
  It is a symptom of location, not a lever to pull.
- **region = North** — not distinguishable from the East baseline (p = 0.13).
- **Marketing's** modest coefficient means "spend more" is not a guaranteed win — track ROI.

## 4. Recommended business action
1. **Prioritise footfall growth** (catchment marketing, location/format decisions, hours) — it
   is the highest-leverage, most reliable driver.
2. **Protect inventory availability** — treat stock-outs as direct lost sales; each point of
   availability is worth ~₹3k/store/month.
3. **Spend marketing where it converts** — keep it, but allocate to high-footfall formats
   (Mall/Airport) and measure incremental ROI rather than scaling blindly.
4. **Replicate the over-performers** — study the East stores with large positive residuals
   (e.g. STR-1058, +₹111k) and diagnose the West/South negative-residual stores (e.g. STR-1023,
   −₹137k) as turnaround candidates.

## 5. Risks and limitations leadership should keep in mind
- **Association ≠ causation** (see §6).
- **Only 4 months** of data — no full-year seasonality or trend.
- **Footfall and staff overlap**, so their individual numbers are indicative, not exact.
- **~14% of variation is unexplained** — local factors the data doesn't capture; predictions are
  for ranking/screening, not precise targets.
- Acting on the discount or competitor-distance variables would be over-reading the data.

## 6. Why does regression show association but not automatically prove causation?
Regression measures how variables **move together** while holding others constant; it cannot rule
out that a third, unmeasured factor drives both, or that the causality runs the other way. For
example, footfall and sales rise together, but a great location could be driving both — so
"add footfall and sales will follow" is a reasonable hypothesis, not a proven mechanism.
Confirming causation needs a controlled experiment (e.g. an A/B test on marketing or inventory),
which is the recommended next step before committing large budgets.
