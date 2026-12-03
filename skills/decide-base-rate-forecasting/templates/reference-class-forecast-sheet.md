# Reference-Class Forecasting & Meehl Algorithm Worksheet

## 1. Project / Forecast Target
- **Item:** `<e.g., Client ERP Migration / Q3 Pipeline>` | **Date:** `<YYYY-MM-DD>`
- **Raw Inside-View Estimate:** `<Duration / Cost / Probability>`

## 2. Historical Reference Class (`N >= 10` Preferred)
- **Pool Definition:** `<What comparable completed cases are included?>`
- **Historical Actuals:**
  - `Median (P50):` `<___>`
  - `Safe Commitment (P80):` `<___>`
  - `Worst Decile (P90):` `<___>`
  - `Average Overrun Multiplier (Actual / Initial Plan):` `<___x>`

## 3. Regressive Forecast Calculation
- **Signal Validity Weight (`r`, typical business range `0.25–0.45`):** `<0.__>`
- **Formula:** `Forecast = P50_Base + r * (Inside_View - P50_Base)` = `<___>`
- **Customer/Board Promise (P80 Buffer):** `<___>`
- **Internal Target (P50):** `<___>`

## 4. Quick Bayesian Base-Rate Update (For Binary Outcomes)
1. **Base Rate Prior `P(H)`:** `<___%>` -> `Prior Odds = P / (1 - P)` = `<___>`
2. **Diagnostic Evidence Likelihood Ratio (`P(E|H) / P(E|not H)`):** `<___x>`
3. **Posterior Odds (`Prior Odds * LR`):** `<___>` -> **Updated Probability (`Odds / (1 + Odds)`):** `<___%>`

## 5. Actuals Feedback Loop (Complete After Finish)
- **Actual Result:** `<___>` | **Forecast Error:** `<___%>` | **Added to Reference Class Log?** `[ ] YES`
