# WSJF Queue Calculator, LRU Cache Map & Overfitting Audit

## 1. Smith's Rule (WSJF) & Moore's Algorithm Queue Sheet
Compute `Density = Weight (1–10) / Processing_Hours`. Execute highest density first; if hard deadlines clash, sort by EDD and eject the single longest task causing cascade misses (Moore's Algorithm).

| Task | Business Weight (`1–10`) | Est. Hours (`H`) | Density (`W / H`) | Hard Due Date | Blocker for P1? (`Inherit P1!`) | Final Order |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| | | | | | `Y / N` | |
| | | | | | `Y / N` | |
| | | | | | `Y / N` | |
| | | | | | `Y / N` | |

## 2. Thrashing & Interrupt Coalescing Check
- **Active WIP Limit per Person:** `2` (Hard stop—finish one before pulling next)
- **Uninterrupted Execution Slice:** `90–120 minutes`
- **Coalesced Check Windows:** `<Time 1>` & `<Time 2>`

## 3. 3-Tier LRU (Noguchi) Workspace Hierarchy
- **L1 Hot (Top 5–7 active files/tabs — put used item back on left/top):** `<Location>`
- **L2 Warm (Evict untouched >14 days):** `<Location>`
- **L3 Cold (Evict untouched >90 days — NEVER manually sort; search only):** `<Location>`

## 4. Overfitting & Regularization Pruner
Check any SOP, dashboard, or forecast model:
- `[ ]` Does this rule/parameter improve **out-of-sample** accuracy on brand-new clients/months?
- `[ ]` Can we delete every exception added for a single past outlier (`Lasso simplicity cut`)?
- `[ ]` Are we stopping optimization early enough to stay robust under noisy real-world shifts?
