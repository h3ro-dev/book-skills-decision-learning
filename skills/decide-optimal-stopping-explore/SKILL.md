---
name: decide-optimal-stopping-explore
description: "Apply exact computer-science decision algorithms from Brian Christian and Tom Griffiths' Algorithms to Live By: Optimal Stopping (the 37% 1/e Look-Then-Leap rule, known-distribution threshold rules, recall-adjusted stopping, and search-cost rules) and Explore/Exploit Multi-Armed Bandit allocation (horizon-dependent regret, Upper Confidence Bound UCB, Gittins Index, and A/B test vs. bandit switching). Use when deciding when to stop interviewing candidates, evaluating vendor RFPs, leasing real estate, or splitting marketing/R&D/product budgets between new experiments and proven winners."
---

# Optimal Stopping (37% Rule) & Explore-Exploit Portfolio Allocator

> **Core Premise:** Knowing *when to stop searching* and *how much budget to spend testing new options versus milking proven winners* are not vague intuition games—they are solved mathematical problems where optimal policy shifts cleanly with **candidate pool structure**, **recall odds**, and **remaining time horizon**.

## When to Use

- Hiring a key role, screening acquisition targets, leasing office/warehouse space, or selecting a vendor sequentially where passing on an option risks losing it (**Optimal Stopping**).
- Allocating SMB marketing ad spend, outbound channels, sales scripts, or R&D product bets between **exploring** unproven ideas and **exploiting** existing cash cows (**Explore / Exploit**).
- Deciding whether a standard 50/50 A/B test is wasting too much traffic/budget compared to a dynamic **Upper Confidence Bound (UCB)** or multi-armed bandit reallocation.
- Calibrating strategic appetite as a business transitions from early-stage runway (long horizon -> explore aggressively) to pre-exit/cash-harvest or tight deadline (short horizon -> exploit proven winners).

**When NOT to Use:**
- When organizing desks, files, agent memory, or prioritizing a fixed task queue with deadlines/weights (use `decide-caching-scheduling`).
- When one catastrophic Black Swan loss can cause total ruin regardless of average bandit payoff (pair with `decide-black-swan-barbell`).

## Problem Solved

Operators lose money on both ends of search and experimentation:
1. **Stopping Too Early or Too Late**: Hiring the very first decent candidate without calibrating the market misses vastly stronger talent; interviewing 40 candidates after great ones accepted competing offers ends in settling for a weak leftover.
2. **Horizon Blindness in Explore/Exploit**: Running endless experiments right before a seasonal peak or cash crunch wastes precious exploitation time, while refusing to explore early in a multi-year market locks a company into a mediocre local maximum.
3. **Static A/B Testing Tax**: Classic A/B tests keep pouring 50% of expensive traffic into a clearly losing ad or landing page just to reach academic p-values, incurring massive unnecessary **regret**.

## Grounding & Source Attribution

Grounded strictly in computer science and operations research theorems as synthesized in **Brian Christian & Tom Griffiths**, *Algorithms to Live By: The Computer Science of Human Decisions* (2016, Ch. 1 *Optimal Stopping* & Ch. 2 *Explore/Exploit*) — and operationalized in NoticingMind Realm `00049` (*The Optimal Decision Workbench*):
- **Optimal Stopping (Secretary Problem & Variants)**:
  - **No-Recall, Unknown Distribution**: Observe and reject the first **`1/e ≈ 37%`** of candidates (or 37% of the search time window) to set the calibration bar, then immediately leap on the very next candidate who beats everyone seen so far (yields optimal `36.8%` probability of picking the single #1 option for any `N`).
  - **Known Score Distribution (Full-Information Game)**: When you already have an objective percentile benchmark (e.g., standardized work-sample scores or market comps), the optimal threshold drops smoothly from `~58%` with `N=2` up to `~95%+` with large `N`, lifting win odds to **`~58%`**!
  - **Partial Recall (Going Back Allowed With Probability `p`)**: When rejected offers have a 50% chance of still being available, extend the look phase toward **`~61%`** (if you fail to find better, loop back to the best seen so far).
  - **Search-Cost Stopping (Threshold / Reservation Value)**: When every interview/bid costs real money/time and there is no hard cap `N`, stop the instant marginal expected improvement falls below marginal search cost.
- **Explore / Exploit (Multi-Armed Bandits)**:
  - **Remaining Horizon Governs the Split**: *Explore when you have time left to use what you learn; exploit when the interval is closing.*
  - **Upper Confidence Bound (UCB — Optimism in the Face of Uncertainty)**: Score every arm by `Observed Mean + Uncertainty Bonus` (giving under-tested options the benefit of the doubt until data shrinks their confidence interval).
  - **Gittins Index**: Exact discounted-horizon optimal value for independent arms (quantifies the exact "value of information" of an untested option).
  - **Regret Minimization vs. Static A/B**: Shifting budget dynamically toward winning arms lowers cumulative opportunity cost (*regret*) compared to rigid 50/50 splits.

See [references/stopping-and-bandit-tables.md](references/stopping-and-bandit-tables.md) for exact lookup tables (`N`, recall adjustments, UCB formula, and horizon split bands).

## Diagnostic Intake Questions

1. **Which problem are you solving right now: Sequential Selection (Optimal Stopping) or Ongoing Portfolio Allocation (Explore / Exploit)?**
2. **For Optimal Stopping:** What is your expected candidate pool size `N` (or total search window `T`), do you already know the objective market benchmark distribution, can you go back to earlier options (recall probability `p`), and what does each evaluation cost?
3. **For Explore / Exploit:** What are the competing arms (channels, creatives, vendors, features), what is the **remaining time horizon** (days/months before payoff ends), and how quickly do you get clean reward feedback?
4. **Is the world stationary (stable conversion odds) or restless (ad fatigue / shifting competitor response)?**

## Step-by-Step Operational Protocol

### Track A: Optimal Stopping Protocol (Hiring, Leases, Vendors, Acquisitions)
1. **Classify the Stopping Regime** (do NOT blindly apply 37% if a better regime applies!):
   - *No Recall + Unknown Market*: Lock the **37% Look-Then-Leap Gate** (`Look = round(0.368 * N)` candidates OR first `37%` of your search calendar).
   - *Objective Benchmark Known*: Skip blind 37% rejection—set a **declining percentile threshold** based on remaining slots `r` (accept any candidate scoring in the top `1/(r+1)` tier immediately, even candidate #1!).
   - *Partial Recall (`p = 0.5`)*: Extend Look phase to **`~61%`** of `N`, keep top runner warm, and leap on any beat or recall best seen.
   - *High Evaluation Cost (No Fixed `N`)*: Compute exact **Reservation Value** (`Expected incremental gain < Cost of next search round -> Stop immediately`).
2. **Execute the Look Phase Cleanly**: During the Look window, calibrate real market quality rigorously without committing prematurely, while keeping candidate experience crisp.
3. **Pull the Leap Trigger**: The instant a post-gate candidate beats the Look-phase benchmark (or exceeds the full-information threshold), **commit immediately**—never "just look at 5 more" and lose the winner.

### Track B: Explore / Exploit Portfolio Protocol (Marketing, R&D, Sales Channels)
1. **Measure Remaining Horizon (`H`)**:
   - *Long Horizon (`H` = 12–36+ months, early product/market)*: Heavy Exploration (**35%–50%** of discretionary bets on untested high-variance arms).
   - *Medium Horizon (`H` = 1–4 quarters, scaling mode)*: Balanced **UCB / 75–25 Split** (75% exploiting proven winners, 25% exploring high-ceiling unknowns).
   - *Short Horizon (`H` = weeks / seasonal crunch / cash preservation)*: Hard Exploitation (**90%–100%** on proven winners; pause speculative exploration until runway widens).
2. **Score Competing Arms Using Upper Confidence Bound (UCB)**:
   For each channel, campaign, or initiative `i`:
   - `UCB_i = Observed_Mean_i + c * sqrt(ln(Total_Trials) / Trials_i)`
   - Untested or lightly tested arms automatically get a wider upper confidence ceiling ("optimism in the face of uncertainty"). Once tested enough times without performing, the upper bound shrinks below proven winners and the arm gets cleanly pruned.
3. **Account for Restless Bandits (Real-World Drift)**: Because ad channels fatigue and markets shift, never let exploration drop permanently to `0%` in an ongoing business—reserve a standing **10%–15% floor** to detect newly emerging winners before old channels decay.

## Structured Output Template

````markdown
# Optimal Stopping & Explore-Exploit Plan: <Decision / Portfolio>

## 1. Track A — Optimal Stopping Specification (If Sequential Selection)
- **Selection Target:** `<e.g., Senior Ops Manager / Warehouse Lease / 3PL Vendor>`
- **Pool / Time Horizon:** `N = <count>` or `T = <days>`
- **Regime Identified:** `37% No-Recall` | `Full-Information Threshold` | `Partial Recall (~61%)` | `Search-Cost Reservation`
- **Exact Look-Phase Gate:** Observe first `<K>` options (or until `<Date>`) to establish benchmark
- **Exact Leap Rule:** Commit immediately to first post-gate option scoring `> <Benchmark>` (or `>= <Threshold>`)
- **Backup / Fallback Trigger:** `<What happens if no post-gate beat arrives by 85% of window>`

## 2. Track B — Explore / Exploit Allocation (If Ongoing Portfolio)
- **Remaining Horizon (`H`):** `<e.g., 6 months / 180 days>` -> **Recommended Split:** `<X% Exploit / Y% Explore>`
- **Restless-World Drift Guard:** `<Standing 10–15% exploration floor if recurring channel>`

| Arm / Channel / Bet | Trials (`n_i`) | Observed Mean ROI | Confidence Uncertainty | UCB Priority Rank | Action (`EXPLOIT` / `EXPLORE` / `PRUNE`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `<Arm 1>` | `<n>` | `<Mean>` | `Low` | `#1` | `EXPLOIT (65%)` |
| `<Arm 2>` | `<n>` | `<Mean>` | `High` | `#2` | `EXPLORE (25%)` |
| `<Arm 3>` | `<n>` | `<Mean>` | `Low` | `#4` | `PRUNE (0%)` |

## 3. Regret-Minimization Rebalance Cadence
- **Feedback Interval:** `<Daily / Weekly>`
- **Reallocation Trigger:** `<Shift spend dynamically as UCB bounds narrow; cap downside on any single untested arm>`
````

## SMB Problem-Solving Applications

- **Disciplined Executive & Specialist Hiring**: Hiring for a 30-day search window (`N ≈ 12` qualified finalists) sets a clean **Day 1–11 (first 4 candidates)** calibration phase—preventing panic-hiring candidate #1 AND preventing losing candidate #6 while endlessly "seeing who else is out there."
- **Cutting Wasted Paid-Ad Testing Spend**: Replacing rigid 50/50 multi-week A/B splits across 6 ad creatives with weekly **UCB bandit reallocation** shifts budget rapidly toward winners while still testing fresh creatives with wide upside intervals, slashing wasted ad regret by 25–40%.
- **Q4 Peak Season Horizon Shift**: In Q1–Q2 (long horizon), an e-commerce SMB dedicates 30% of media budget to testing TikTok/YouTube/partnerships; on October 15 (short holiday horizon), the Horizon Sandglass flips cleanly to **95% Exploit** on proven high-ROAS campaigns.
- **Commercial Real Estate & Vendor RFPs**: Pairing **Search-Cost Stopping** (computing the daily cost of an unfilled warehouse or delayed migration) stops a founder from spending `$18,000` in delayed revenue hunting for a `$3,000` cheaper lease.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Chooses the **correct stopping variant** (37% no-recall vs. full-information threshold vs. recall-adjusted vs. search-cost) instead of blindly parroting "37%" for every situation.
- [ ] Explicitly connects **Explore/Exploit ratio** to the **remaining time horizon (`H`)** and uses **UCB uncertainty bounds** to justify each explore bet.
- [ ] Includes a **Restless Bandit** floor for ongoing markets where winners eventually decay.
- [ ] Specifies exact concrete numbers (`K` look count, dates, `%` split, pruning rule).

**Anti-Patterns to Reject:**
- **Dogmatic 37% Misuse**: Rejecting an unmistakably 99th-percentile dream candidate #1 when you *already* have objective market benchmarks (use Full-Information Threshold instead!).
- **Exploring on a Closing Horizon**: Launching speculative channel experiments 2 weeks before a critical product launch or cash runway cliff.
- **Zero-Exploration Complacency**: Setting exploration to 0% indefinitely in a restless ad/tech market until the single legacy channel collapses.
- **Confusing Bandit Exploration with Ruinous Gambling**: Never allocate ruinous tail-risk capital to an unexplored arm (cap every explore arm's downside via `decide-black-swan-barbell`).
