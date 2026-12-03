---
name: decide-base-rate-forecasting
description: "Defeat the Planning Fallacy, optimism bias, base-rate neglect, and uncalibrated clinical intuition using Daniel Kahneman and Bent Flyvbjerg's Outside-View Reference-Class Forecasting protocol, Bayesian anchor-and-adjust updating, regression-to-the-mean checks, and simple linear algorithmic scoring (Meehl's rule). Use when estimating project timelines, software build budgets, sales revenue forecasts, conversion targets, hiring success odds, or evaluating extreme performance swings."
---

# Outside-View Reference-Class Forecasting & Planning-Fallacy Guard

> **Core Premise:** Every team's **Inside View** builds a crisp, optimistic best-case scenario from its own unique plan while completely ignoring what actually happened to the last 50 similar projects (**Outside View**). Anchoring first to the external reference class—and adjusting conservatively only for verified diagnostic differences—slashes budget and timeline misses immediately.

## When to Use

- Estimating software builds, client implementations, office/facility build-outs, agency scopes, or fixed-fee bids that routinely blow past deadlines and budgets.
- Setting quarterly revenue, hiring-retention, or marketing-channel conversion forecasts where internal enthusiasm is high.
- Deciding whether to trust a senior manager's "clinical gut prediction" vs. a simple 4-to-6 variable equal-weight linear formula (Meehl's rule).
- Interpreting a sudden extreme performance swing (a rep's record month followed by a slump, or a terrible month bouncing back after a stern reprimand) to avoid the **Regression-to-the-Mean Illusion**.

**When NOT to Use:**
- When operating in an **Extremistan** fat-tailed regime where one rare Black Swan dominates the entire distribution and historical averages mislead (pair with `decide-black-swan-barbell`).
- When analyzing whether a metric streak is pure random noise or a reified composite score (use `decide-noise-vs-skill-audit`).

## Problem Solved

Daniel Kahneman's forecasting research exposes four interlocking statistical blunders that bleed SMB cash:
1. **The Planning Fallacy (Inside View Dominance)**: Teams plan by imagining every task going right sequentially (`"3 weeks if nothing breaks"`), ignoring unknown-unknowns, rework, vendor delays, and scope drift.
2. **Base-Rate Neglect & Representativeness**: A vivid story (*"This prospect looks just like our dream enterprise client"*) completely overrides prior probabilities (*"Cold outbound deals in this segment close at 3%"*).
3. **Illusion of Validity & Clinical Overconfidence**: In noisy, low-validity environments (hiring interviews, stock picking, startup forecasting), holistic human intuition consistently loses to simple mechanical checklists and equal-weight scoring formulas because humans add erratic inconsistency ("noise") on top of bias.
4. **Misreading Regression to the Mean**: Leaders falsely conclude that harsh criticism works and praise fails simply because unusually terrible performances naturally bounce back toward average while unusually awesome performances naturally cool off.

## Grounding & Source Attribution

Grounded directly in **Daniel Kahneman**, *Thinking, Fast and Slow* (Part II *Heuristics and Biases* & Part III *Overconfidence* — Base-Rate Neglect, Representativeness, Regression to the Mean, Illusion of Validity, **Intuitions vs. Formulas / Paul Meehl's Algorithmic Rule**, **Inside View vs. Outside View**, **Reference-Class Forecasting** developed with Bent Flyvbjerg, and Planning Fallacy — also explored in NoticingMind Realm `00005`, *Fast & Slow Lab*).

See [templates/reference-class-forecast-sheet.md](templates/reference-class-forecast-sheet.md) for the deployable 3-Step Reference-Class & Meehl Formula Worksheet.

## Diagnostic Intake Questions

1. **What exact target are you forecasting (project duration, capex budget, fixed-fee hours, conversion rate, retention, or hire success)?**
2. **What is the team's current Inside-View estimate (and what assumptions have to go right for it to hold)?**
3. **What is the cleanest historical Reference Class of 10–50+ completed similar projects (internal past projects first, external industry benchmarks second)?**
4. **What is the environment's regularity/feedback validity (high-validity like chess/firefighting vs. low-validity like long-horizon market or hiring prediction)?**
5. **Are you reacting to an extreme outlier period (top 10% or bottom 10%) where regression to the mean is guaranteed?**

## Step-by-Step Operational Protocol

### Step 1: Capture and Quarantine the Inside-View Estimate
1. Record the team's bottom-up Inside-View number (`T_inside`, `$B_inside`, or `P_inside`) and explicitly label it as a **Best-Case Floor**, never a median forecast.
2. List the hidden "everything goes right" assumptions baked into it (zero spec churn, zero key-person sickness, instant vendor approval, zero legacy-data surprises).

### Step 2: Execute Flyvbjerg & Kahneman's 3-Step Reference-Class Forecast (Outside View)
1. **Identify the Reference Class**: Select a broad, comparable pool of completed past endeavors (e.g., *"Our last 18 fixed-fee CRM migrations"* or *"SMB SaaS mid-market implementations under `$50k`"*). Avoid cherry-picking a tiny class of 2 favorite wins.
2. **Extract the Reference-Class Distribution**: Record the empirical **P50 (Median)**, **P80 (Safe Delivery Target)**, **P90 (High-Certainty Buffer)**, and average overrun multiplier (`Actual / Original Estimate`, commonly `1.3x–1.8x` in software/services).
3. **Anchor to Outside View & Adjust Conservatively (Regressive Adjustment)**:
   - Start from the Reference-Class P50/P80, *not* the Inside View.
   - Compute a disciplined adjustment strictly based on verified, measurable diagnostic edge (`r = estimated predictive validity` from `0.0` to `1.0`):
     `Adjusted Forecast = Outside_View_Base + r * (Inside_View_Signal - Outside_View_Base)`
   - In noisy business forecasting (`r ≈ 0.25–0.45`), pull the Inside View **55%–75% of the way back toward the Outside-View base rate**.

### Step 3: Run the Bayesian Base-Rate Update (For Binary Predictions)
When judging whether a prospect will close, a candidate will succeed, or a feature will convert:
1. Lock the **Prior Base Rate** (`P(H)`, e.g., *"10% of inbound agency RFPs close"*).
2. Score the concrete **Likelihood Ratio** of the new diagnostic evidence (`P(Evidence | H) / P(Evidence | not H)` — e.g., *"Prospect paid for a discovery audit: 4x more likely among buyers than tire-kickers"*).
3. Compute the updated **Posterior Odds** (`Prior Odds x Likelihood Ratio`) instead of jumping straight from a flattering anecdote to `"80% sure!"`.

### Step 4: Replace Holistic Gut Calls With a Simple Linear Algorithm (Meehl's Rule)
For recurring medium/low-validity predictions (hiring, credit/client underwriting, account health scoring, vendor ranking):
1. Pick **4 to 6 independent factual predictors** (never more than 6; redundancy adds noise).
2. Score each predictor on a crisp `1–5` scale using objective rubrics collected **independently** (preventing halo spill across dimensions).
3. Sum the scores mechanically (equal weights or simple fixed weights). Lock the rule: **close your eyes and follow the formula** unless a verifiable "broken-leg" exception exists (an objective external fact outside the model's inputs, like a sudden bankruptcy filing).

### Step 5: Apply the Regression-to-the-Mean Sanity Check
Before firing, promoting, or rewriting strategy after an extreme month/campaign:
- Check the long-run baseline average and sample variance.
- Ask: *"How much of this bounce-back or slump is pure mathematical regression toward the underlying mean rather than the effect of our intervention?"*

## Structured Output Template

````markdown
# Reference-Class Forecast & Base-Rate Calibration: <Project / Forecast>

## 1. Inside-View Quarantine
- **Raw Inside-View Estimate:** `<e.g., 6 weeks / $28,000 / 60% close odds>`
- **Fragile Best-Case Assumptions:** `<List 3 assumptions that rarely all hold>`

## 2. Outside-View Reference Class
- **Reference Class Selected:** `<Description + N historical cases>`
- **Empirical Distribution:**
  - `P50 (Median Actual):` `<Value>`
  - `P80 (Recommended Promise / Budget):` `<Value>`
  - `P90 (Safety Ceiling):` `<Value>`
  - `Historical Overrun Ratio (Actual / Estimate):` `<e.g., 1.48x>`

## 3. Regressive Adjustment & Bayesian Calibration
- **Estimated Signal Validity (`r`):** `<0.20 – 0.60 with rationale>`
- **Calibrated Forecast:** `<Outside_View + r * (Inside_View - Outside_View)>`
- **External Commitment / Quote Range:** `<Commit at P80; build internal stretch at P50>`
- **Bayesian Update (if binary event):** `Prior <X%> -> Evidence LR <Y:1> -> Posterior <Z%>`

## 4. Simple Mechanical Algorithm (Meehl Checklist — If Recurring Decision)
| Predictor (Max 6) | Objective Measurement Rule | Weight | Score (1–5) |
| :--- | :--- | :---: | :---: |
| 1. `<Factor 1>` | `<Factual rubric>` | `1x` | |
| 2. `<Factor 2>` | `<Factual rubric>` | `1x` | |
| 3. `<Factor 3>` | `<Factual rubric>` | `1x` | |
| 4. `<Factor 4>` | `<Factual rubric>` | `1x` | |
- **Mechanical Threshold & Broken-Leg Override Rule:** `<Pass >= X/20; override ONLY for verifiable external broken-leg facts>`

## 5. Regression-to-the-Mean & Post-Event Calibration Log
- **Regression Caution Flag:** `<Active / Not Applicable>`
- **Actual Outcome Tracking Date:** `<YYYY-MM-DD — feed back into internal Reference Class>`
````

## SMB Problem-Solving Applications

- **Ending Fixed-Fee Scope Bleed in Agencies & Dev Shops**: Tracking the last 20 completed client builds reveals a median `1.45x` overrun multiplier; anchoring quotes to Reference-Class P80 turns chronically unprofitable custom projects into predictable 45%+ gross margin work.
- **Honest Sales Pipeline Forecasting**: Replacing rep gut percentages (*"Feels like 75%!"*) with historical stage-by-stage Outside-View base rates adjusted only by verified buyer-commitment milestones stops end-of-quarter cash-flow shocks.
- **Hiring With a 5-Factor Mechanical Rubric**: Replacing freeform "culture vibe" interviews with 5 independently scored criteria (work sample, structured past-behavior proof, reference signal, role constraint fit, ramp readiness) cuts costly mis-hires substantially.
- **Stopping Bad Management Attribution (Regression to the Mean)**: Prevents an ops leader from abandoning coaching or adopting harsh micromanagement simply because a star technician regressed slightly after an extreme outlier month.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Explicitly quarantines the **Inside View** and anchors to a real historical **Reference Class** (`P50` / `P80` / `P90`).
- [ ] Applies conservative **regressive adjustment** (or explicit Bayesian Prior -> Likelihood Ratio -> Posterior update) instead of letting vivid stories override base rates.
- [ ] Uses a **4–6 variable mechanical scoring rule** for recurring noisy judgments with a strict broken-leg override gate.
- [ ] Logs the forecast date so actuals expand the company's own proprietary Reference Class over time.

**Anti-Patterns to Reject:**
- **"This Time Is Different" Special Pleading**: Shrinking the reference class until `N = 1` ("unique project") so you can keep your optimistic Inside View.
- **Padding Without Reference Data**: Arbitrarily multiplying by `2x` instead of measuring actual historical distribution (`P50/P80`).
- **Overriding the Formula Because of Vibe**: Scoring 5 objective hiring factors (`14/20 fail`) and then hiring anyway because "the handshake felt great" (unless a verifiable broken-leg fact exists).
- **Ignoring Fat Tails**: Treating a Mediocristan P80 estimate as safe in an Extremistan market with unbounded catastrophic ruin (route tail exposures to `decide-black-swan-barbell`).
