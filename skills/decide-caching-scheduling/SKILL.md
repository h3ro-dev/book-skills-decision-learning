---
name: decide-caching-scheduling
description: "Optimize founder/team task queues, workspaces, knowledge bases, and decision models using computer-science algorithms from Brian Christian and Tom Griffiths' Algorithms to Live By: LRU Caching & the Noguchi Filing System, Search-vs-Sort cost math, Optimal Scheduling (Earliest Due Date EDD, Moore's Algorithm, Shortest Processing Time SPT, Weighted WSJF / Smith's Rule), Priority Inversion & Thrashing elimination (Interrupt Coalescing), and Overfitting / Regularization guards (early stopping, cross-validation, simplicity penalties). Use when teams are thrashing under interrupts, drowning in backlogs, over-sorting folders, or overfitting forecasts and SOPs to noisy past data."
---

# LRU Caching, Anti-Thrashing Queue Scheduling & Overfitting Guard

> **Core Premise:** Most productivity chaos is not a willpower failure—it is running the wrong scheduling, caching, or complexity algorithm. Ordering a backlog by **Weighted Shortest Job First (Smith's Rule)**, filing active knowledge by **Least Recently Used (LRU)**, eliminating **thrashing** via interrupt coalescing, and regularizing overfitted rules immediately multiplies real throughput.

## When to Use

- Engineering, agency, or operations queues have ballooning wait times, missed deadlines, and constant **thrashing** (burning 70% of the day switching tasks while finishing almost nothing).
- A team wastes hours obsessively alphabetizing or tagging wikis, Google Drive folders, and desks (**over-sorting** when search/LRU beats sorting).
- A crucial high-priority project is blocked waiting on a tiny low-priority dependency (**Priority Inversion**).
- Teams keep adding complex exceptions, extra KPIs, or hyper-tuned models to match last quarter's noisy data—only to perform *worse* next quarter (**Overfitting**).

**When NOT to Use:**
- When deciding *which* candidate/vendor to choose sequentially or splitting exploration vs. exploitation budgets (use `decide-optimal-stopping-explore`).
- When redesigning personal biological RAM capture and daily deep-work blocks (pair with `decide-organized-mind-triage`).

## Problem Solved

Teams routinely sabotage throughput with four classic algorithmic bugs:
1. **Wrong Queue Metric (FIFO Chaos)**: Answering tasks First-In-First-Out (FIFO) causes one giant 20-hour task to trap ten 15-minute high-value tasks behind it, exploding total customer and team waiting time.
2. **Thrashing & Priority Inversion**: Accepting unlimited WIP and instant Slack interrupts causes "meta-work" (switching, reloading context, re-reading threads) to consume nearly 100% of CPU cycles—producing **zero completed output** while VIP projects sit frozen behind unprioritized micro-blockers.
3. **Sunk-Cost Sorting**: Spending hours maintaining elaborate alphabetical taxonomies when **LRU (Least Recently Used)**—putting the item you just used straight back on the top/left—approximates clairvoyant optimal caching automatically.
4. **Overfitting to Noise**: Believing that a 19-rule policy or 12-variable forecast that perfectly explains *last* year's anomalies will predict *next* year—when high noise mathematically demands **regularization** (simpler models, fewer parameters, early stopping).

## Grounding & Source Attribution

Grounded strictly in computer science scheduling, memory-hierarchy, and statistical-learning theorems from **Brian Christian & Tom Griffiths**, *Algorithms to Live By: The Computer Science of Human Decisions* (2016, Ch. 3 *Sorting*, Ch. 4 *Caching*, Ch. 5 *Scheduling*, Ch. 7 *Overfitting*) — and operationalized in NoticingMind Realm `00049` (*The Optimal Decision Workbench*):
- **Sorting vs. Searching** *(Ch. 3)*: Sort only when repeated lookup savings exceed the `O(n log n)` sorting cost; otherwise leave unsorted and search/scan on demand (or use bucket/merge structures).
- **Caching & Noguchi Filing System** *(Ch. 4)*: Memory hierarchy (L1 Desk/Pinned Tabs -> L2 Active Folder -> L3 Cold Archive) managed by **LRU (Least Recently Used)**—which closely tracks Belady's theoretically optimal clairvoyant algorithm because recency strongly predicts near-future reuse.
- **Scheduling Theorems** *(Ch. 5)*:
  - **Earliest Due Date (EDD)**: Proven optimal for minimizing *maximum lateness* across fixed deadlines.
  - **Moore's Algorithm**: Proven optimal for minimizing the *total number of late jobs* (run EDD; if a job will miss, eject the single longest job so far into a deferred overflow bucket).
  - **Shortest Processing Time (SPT)**: Proven optimal for minimizing *sum of completion times* (clearing backlog weight fast).
  - **Weighted SPT / Smith's Rule (WSJF)**: Order strictly by **`Value_Weight / Processing_Time`** (highest density first) to maximize value delivered per unit of wait time.
  - **Priority Inversion & Inheritance**: When a low-priority task holds a lock needed by a high-priority task, immediately inherit the high priority onto the blocker!
  - **Thrashing & Interrupt Coalescing**: Enforce minimum uninterrupted time slices and batch non-urgent interrupts so meta-work stays `< 15%`.
- **Overfitting & Regularization** *(Ch. 7)*: Complexity penalties (Lasso / Occam's simplicity), cross-validation, and **Early Stopping**—the noisier the data and the shorter the horizon, the *simpler* your model, SOP, or forecast MUST stay.

See [templates/wsjf-and-cache-audit.md](templates/wsjf-and-cache-audit.md) for the deployable WSJF Queue Calculator, LRU Hierarchy Map, and Overfitting Audit.

## Diagnostic Intake Questions

1. **What exact objective matters most for this queue right now?** (Minimize *max lateness* [EDD], minimize *number of missed deadlines* [Moore], minimize *total backlog wait* [SPT], or maximize *value delivered per hour* [WSJF / Smith's Rule]?)
2. **List the active tasks/tickets with estimated processing time (`Hours`), business value/cost-of-delay (`1–10`), due date, and any upstream blockers.**
3. **Roughly what percentage of the team's day is currently spent on context switching, status updates, and reloading work (thrashing check)?**
4. **Where are teams wasting time sorting/tagging files or hunting across buried directories (caching check)?**
5. **What complex SOP, scoring model, or dashboard currently has too many rules/variables tuned to past one-off incidents (overfitting check)?**

## Step-by-Step Operational Protocol

### Step 1: Pick the Exact Scheduling Metric & Re-Order the Queue
Stop defaulting to FIFO ("whatever arrived first") or Loudest-Voice-First. Pick the single governing mathematical rule for the queue:
1. **Value-Maximizing Queue (Default for Product, Ops, Founders) -> Smith's Rule / WSJF**:
   - Compute **`Density = Importance_or_CostOfDelay / Processing_Hours`** for every active item.
   - Sort strictly descending. Knock out high-density quick wins first—total value-weighted waiting time collapses immediately!
2. **Strict SLA / Hard-Deadline Queue -> EDD + Moore's Algorithm**:
   - Sort strictly by **Earliest Due Date (EDD)**.
   - Check cumulative duration vs. due dates. The moment a job breaches its deadline, **drop the single longest job in the prefix** (Moore's Algorithm) and renegotiate/defer it rather than letting one monster job make five other clients late!
3. **Resolve Priority Inversion Immediately**:
   - Scan every P1 task for a tiny blocked dependency (a 15-minute legal sign-off, DNS update, or schema review sitting in a P3 queue). Apply **Priority Inheritance**: promote that micro-blocker instantly to P1.

### Step 2: Kill Thrashing With Minimum Time Slices & Interrupt Coalescing
1. **Detect Thrashing**: If active WIP per person exceeds `2–3` concurrent tasks or average uninterrupted work block is `< 45 minutes`, declare a thrashing emergency.
2. **Install Interrupt Coalescing**: Set a hard **minimum unbroken execution slice** (`90–120 minutes`) and coalesce all non-Sev1 pings, approvals, and code reviews into scheduled batch release windows (e.g., `11:30 AM` and `4:00 PM`).
3. **Cap WIP**: Finish and ship 1 active item before starting another so context-swap overhead drops below 15%.

### Step 3: Deploy an LRU / Noguchi Caching Hierarchy (Stop Over-Sorting)
1. **Run the Sort-vs-Search Check**: Stop manually organizing giant archives into 5-level alphabetical trees if search handles occasional lookups in 2 seconds.
2. **Install 3-Tier LRU Memory**:
   - **L1 Hot Cache (Pinned Top Bar / Active Desk Tray — Max 5–7 items)**: Active daily files/docs/prompts. Every time you use an item, return it to the **far left / top** (Noguchi Filing System).
   - **L2 Warm Cache (Current Quarter Workspace)**: Auto-evict anything untouched for 14 days down from L1 into L2.
   - **L3 Cold Archive (Searchable Storage)**: Auto-evict untouched L2 folders after 90 days. Never manually alphabetize L3—rely on clean naming (`YYYY-MM-DD-slug`) + instant search.

### Step 4: Regularize Overfitted Rules, SOPs & Models
Inspect any bloated checklist, forecast spreadsheet, or incentive formula for **Overfitting**:
1. **Cross-Validation Test**: Did this rule/model actually predict *out-of-sample* new months/clients accurately, or did it just explain last quarter's quirks?
2. **Apply Lasso Regularization (Prune Weak Factors)**: Force a strict cap—delete every rule, KPI, or special-case exception added after a single rare anecdote until only the top **3–5 robust drivers** remain.
3. **Apply Early Stopping**: When underlying data is noisy or early-stage, stop optimizing early and ship a clean, robust 80% rule instead of chasing fragile 99% precision that shatters on contact with new customers.

## Structured Output Template

````markdown
# Algorithmic Queue, Cache & Regularization Plan: <Team / Workflow>

## 1. Scheduling Objective & Queue Re-Order
- **Governing Algorithm Selected:** `WSJF / Smith's Rule` | `EDD` | `Moore's Algorithm` | `SPT`
- **Priority Inversions Promoted to P1:** `<Micro-blocker inherited P1 status>`

| New Rank | Task / Ticket | Weight (`1–10`) | Est. Hours | WSJF Density (`W/H`) | Due Date | Action (`EXECUTE` / `DEFER via Moore`) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `1` | `<High-density item>` | `9` | `1.5h` | `6.0` | `<Date>` | `EXECUTE NOW` |
| `2` | `<...>` | `8` | `2.0h` | `4.0` | `<Date>` | `EXECUTE NEXT` |
| `X` | `<Monster blocker>` | `5` | `24.0h` | `0.21` | `<Date>` | `DEFER / RESCOPE` |

- **Total Wait-Time Reduction vs. FIFO:** `<Calculated hours saved across queue>`

## 2. Anti-Thrashing & Interrupt-Coalescing Rules
- **WIP Ceiling per Operator:** `<Max 2 active items>`
- **Minimum Protected Time Slice:** `<90 min unbroken>`
- **Coalesced Interrupt Windows:** `<11:30 AM & 4:00 PM>` (Exceptions: `<Sev-1 definition only>`)

## 3. 3-Tier LRU / Noguchi Knowledge Hierarchy
- **L1 Hot Cache (Max 7 active, return-to-left rule):** `<Pinned workspace / top tray>`
- **L2 Warm Cache (14-day eviction):** `<Current quarter folder>`
- **L3 Cold Archive (90-day eviction, zero manual sorting — search only):** `<Archive root>`

## 4. Overfitting & Regularization Audit
- **Overfitted Rules / KPIs Pruned:** `<List fragile one-off exceptions deleted>`
- **Simplified Core Model (3–5 Robust Factors):** `<Retained signal variables>`
- **Early-Stopping Boundary:** `<Point at which extra tuning stops and live testing starts>`
````

## SMB Problem-Solving Applications

- **Slashing Agency & Dev Ticket Wait Times (WSJF + Moore's Algorithm)**: Re-ordering a 12-ticket backlog from FIFO to Smith's Rule (`Value / Hours`) and deferring one massive 30-hour spec via Moore's Algorithm immediately unblocks 7 client deliverables in 48 hours and cuts average wait time by >50%.
- **Rescuing a Thrashing Senior Engineer or Founder**: Cutting WIP from 9 concurrent threads to 2, installing 90-minute coalesced interrupt windows, and applying Priority Inheritance to one 20-minute DevOps blocker restores shipping velocity overnight.
- **Fixing Company Wiki & Google Drive Rot (LRU / Noguchi)**: Replacing a broken 80-folder taxonomy nobody maintains with a flat L1 Active (`<=7` items) / L2 Quarter / L3 Search-Only Archive eliminates 30 minutes/day of file hunting per employee.
- **Stopping Overfitted SOP Bloat**: Auditing a 14-page customer onboarding SOP built from every one-off client quirk over 3 years and regularizing it down to 1 page of 5 universal checkpoints cuts new-hire errors and speeds delivery.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Explicitly selects the right mathematical scheduling rule (**WSJF / Smith's Rule**, **EDD**, **Moore**, or **SPT**) matched to the business objective and computes explicit priority order.
- [ ] Audits and resolves **Priority Inversion** and installs concrete **WIP + Interrupt Coalescing** bounds to stop thrashing.
- [ ] Replaces manual over-sorting with a **3-tier LRU / Noguchi** caching workflow.
- [ ] Applies **Regularization / Early Stopping** to prune at least one overfitted policy, KPI, or model.

**Anti-Patterns to Reject:**
- **Starving Long Important Projects via Naive SPT**: Always pair Shortest Processing Time with **Value Weighting (WSJF)** and aging/priority protection so strategic multi-week projects are never starved forever by trivial 5-minute errands.
- **Endless Folder Reorganization**: Spending a Friday afternoon re-sorting L3 archives alphabetically instead of relying on LRU + search.
- **False-Precision Overfitting**: Treating a 15-variable spreadsheet forecast with `0.01%` decimal places as accurate when inputs have `±25%` noise.
- **Ignoring Priority Inversion**: Leaving a critical revenue launch blocked for 6 days because a 10-minute approval sat at the bottom of someone's low-priority inbox.
