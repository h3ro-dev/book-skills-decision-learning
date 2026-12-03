# KPI Noise, Natural-Frequency Bayes & Metric Reification Audit Sheet

## 1. Small-Sample Noise Quick Check
- **Variant / Cohort A:** `k_A = ___` successes out of `N_A = ___` -> `p_A = ___%` | `±1.96 * SE = ±___%`
- **Variant / Cohort B:** `k_B = ___` successes out of `N_B = ___` -> `p_B = ___%` | `±1.96 * SE = ±___%`
- **Do the 95% intervals overlap?** `YES (Likely Noise — Keep Testing)` | `NO (Candidate Real Separation)`
- **How many variants/reps/metrics were scanned to pick this "winner"?** `M = ___` *(If `M >= 10`, require tighter threshold before acting!)*

## 2. 1,000-Case Natural-Frequency Grid (Conditional Probability)
- **True Event Base Rate:** `___%` -> Out of `1,000` cases: **`A = ___` Real Cases**, **`B = ___` Non-Cases**
- **Detector True-Positive Rate:** `___%` -> Flags **`TP = ___`** of `A`
- **Detector False-Positive Rate:** `___%` -> Falsely flags **`FP = ___`** of `B`
- **Real Precision When Alarm Fires:** `TP / (TP + FP)` = **`___%`**

## 3. Reification & Goodhart Decomposition (Gould)
- **Composite Score Audited:** `<Name>`
- **Decomposed Raw Metrics (Do NOT Average Together):**
  1. `<Dimension 1>`
  2. `<Dimension 2>`
  3. `<Dimension 3>`
- **Gaming Risk & Paired Counter-Metric:** `<If gamed via X, counter-metric Y exposes it>`

## 4. Skill vs. Structural Tailwind Control (Mlodinow + Outliers)
- **Process Inputs Controlled by Operator:** `<Verified>`
- **Hidden Tailwinds / Cumulative Advantages Adjusted Out:** `<Territory, season, prior warm pipeline, timing wave>`
