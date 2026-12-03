# Optimal Stopping & Explore-Exploit Quick Reference Tables

## 1. Exact Optimal Stopping Cutoff Table (Classic No-Recall Secretary Problem)
Observe and reject the first `r - 1` options (calibration set), then commit to the **very first subsequent option** that beats every option in the calibration set:

| Pool Size (`N`) | Look Count (`r - 1`) | Leap Starting At (`r`) | Win Probability (Picking #1) |
| :---: | :---: | :---: | :---: |
| `3` | `1` | `#2` | `50.0%` |
| `5` | `2` | `#3` | `43.3%` |
| `8` | `3` | `#4` | `41.0%` |
| `10` | `3` | `#4` | `39.9%` |
| `15` | `5` | `#6` | `38.9%` |
| `20` | `7` | `#8` | `38.4%` |
| `30` | `11` | `#12` | `37.9%` |
| `50` | `18` | `#19` | `37.4%` |
| `100` | `37` | `#38` | `37.1%` |
| `N -> inf` | `36.8% of N` | `> 36.8%` | `1/e = 36.8%` |

## 2. Regime Selector (When NOT to Use 37%)
| Condition | Optimal Adjustment | Win Rate |
| :--- | :--- | :---: |
| **No recall, unknown quality scale** | Classic `37%` Look-Then-Leap | `~37%` |
| **Full information (objective percentile known)** | Threshold rule: accept #1 if above `~90–95%` (for `N=10–20`), lowering threshold smoothly as options dwindle | `~58%` |
| **50% recall probability (can return to earlier pick)** | Extend Look phase to **`~61%`**, then leap on beat or recall best seen | `~61%` |
| **Explicit search cost per round, unbounded `N`** | Stop immediately when `E[improvement] < Cost_of_next_round` | Cost-optimal |

## 3. Upper Confidence Bound (UCB1) Scoring Rule
For ongoing marketing, product, or vendor arms normalized to `[0, 1]` reward:
- `UCB(arm) = Mean_Reward(arm) + sqrt( (2 * ln(Total_Pulls)) / Pulls(arm) )`
- **Practical Interpretation:** Pick the arm with the highest **plausible ceiling**, not just the highest current average. Every test shrinks the uncertainty term; strong arms keep winning, weak arms get dropped cleanly without wasting 50% static A/B traffic.

## 4. Horizon-Based Explore / Exploit Bands
- **Early / Long Horizon (12+ months remaining):** `35–50%` Explore / `50–65%` Exploit
- **Growth / Medium Horizon (1–4 quarters):** `15–25%` Explore / `75–85%` Exploit
- **Harvest / Short Horizon (Weeks left or tight cash):** `0–5%` Explore / `95–100%` Exploit
- **Steady-State Restless Market (Ad fatigue / churn):** Maintain a `10–15%` Explore floor to discover replacement winners early.
