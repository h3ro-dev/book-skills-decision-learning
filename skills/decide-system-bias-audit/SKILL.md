---
name: decide-system-bias-audit
description: "Run a structured System 1 vs. System 2 pre-flight cognitive bias, ego-defense, and confabulation audit on any high-stakes hiring, pricing, capital, or strategy decision. Detects WYSIATI, anchoring, availability, substitution, halo drift, self-serving attribution, unconscious packaging/label bias, and post-hoc rationalization, then installs blind evaluation and independent pre-vote guardrails. Use when a team feels suspiciously certain about a major bet, when auditing a strategy memo or post-mortem for hidden bias, or before approving an irreversible hire, vendor, or investment."
---

# System 1 / System 2 Pre-Flight Bias & Confabulation Audit

> **Core Premise:** Fast intuition (System 1) constructs an effortlessly coherent story out of whatever sparse evidence happens to be on the table (WYSIATI — *What You See Is All There Is*) and treats that coherence as truth. Deliberate scrutiny (System 2) is lazy by default and only catches systematic distortion when forced through an externalized checklist and blind evaluation gates.

## When to Use

- Before committing capital, signing an annual vendor contract, making a senior hire, or launching a major strategic pivot where intuition feels unusually confident.
- When a leadership meeting converges quickly around the first number spoken (anchoring) or the most recent vivid customer anecdote (availability).
- When reviewing a quarterly retrospective, churn analysis, or investor memo that credits wins to internal skill and blames misses on external luck.
- When designing candidate evaluations, creative reviews, or RFP scorecards that must resist halo drift, packaging bias, and group conformity.

**When NOT to Use:**
- When you specifically need to reframe risk, pricing, or offers around gain/loss asymmetry (use `decide-prospect-framing` or `decide-behavioral-pricing`).
- When you need a full end-to-end 4-stage option-widening and tripwire decision workflow (use `decide-wrap-protocol`).
- When you need to quantify project timelines or conversion odds against external base rates (use `decide-base-rate-forecasting`).

## Problem Solved

Decision-makers rarely fail because they lack intelligence; they fail because System 1 silently swaps hard analytical questions for easy emotional proxies (*"Is this strategic bet sound?"* becomes *"Do I like the founder presenting it?"*), locks onto arbitrary initial anchors, and recruits System 2 as a defense lawyer to confabulate plausible rationalizations after the choice is already made. Left unchecked, packaging labels, in-group familiarity, ego-protective memory edits, and social conformity turn leadership reviews into rubber stamps.

This protocol converts cognitive-science research into a repeatable pre-flight audit and institutional guardrail sheet so teams stop relying on willpower to "try not to be biased."

## Grounding & Source Attribution

Grounded in five complementary works in judgment, cognitive distortion, and unconscious evaluation:
- **Daniel Kahneman**, *Thinking, Fast and Slow* (Parts I–II: Two Systems, WYSIATI, Anchoring, Availability Cascade, Attribute Substitution, Halo Effect, Coherence vs. Validity, Cognitive Ease, Premature Consensus — also explored in NoticingMind Realm `00005`, *Fast & Slow Lab*).
- **Cordelia Fine**, *A Mind of Its Own: How Your Brain Distorts and Deceives* (Vain, Emotional, Pigheaded, and Deluded ego-defense mechanics; self-serving attribution bias where teams attribute wins to competence and losses to bad luck).
- **Leonard Mlodinow**, *Subliminal: How Your Unconscious Mind Rules Your Behavior* (Unconscious packaging/label halo effects on perceived quality, in-group/out-group categorization, and blind-evaluation remedies; note: this protocol intentionally relies on robustly replicated framing, labeling, and blind-audition evidence and excludes failed social-priming claims).
- **Shankar Vedantam**, *The Hidden Brain* (Implicit association, bystander and social conformity pressures, and why institutional process guardrails beat conscious goodwill).
- **Eliezer J. Sternberg**, *NeuroLogic: The Brain's Hidden Rationale Behind Our Irrational Behavior* (Unconscious rule-following and post-hoc confabulated explanations that feel like deliberate reasoning).

See [templates/pre-flight-bias-scorecard.md](templates/pre-flight-bias-scorecard.md) for the reusable pre-vote and blind-review scorecard.

## Diagnostic Intake Questions

1. **What exact decision, recommendation, or post-mortem is being audited, and what is the irreversible downside if wrong?**
2. **What single headline number, story, or personality currently dominates the room's narrative?** (Identifies the active anchor, availability trigger, or halo source.)
3. **What crucial evidence is NOT currently on the table?** (Direct counter to WYSIATI.)
4. **Who has a career, ego, or sunk-cost stake in defending the current thesis?**
5. **Were evaluators polled independently before group discussion, and were identifying labels/status cues stripped from the work samples?**

## Step-by-Step Operational Protocol

### Step 1: Question-Substitution & WYSIATI Exposure
1. Write down the **Target Question** (the actual hard business question, e.g., *"Will this enterprise tier hit 65% gross margin and <8% annual churn over 24 months?"*).
2. Identify the **Heuristic Question** System 1 is secretly answering instead (e.g., *"How enthusiastic did our two favorite prospects sound on Tuesday's call?"*).
3. Run the **WYSIATI Missing-Denominator Scan**: list at least 5 concrete pieces of off-screen evidence not currently in the deck (silent non-buyers, uncontacted churned accounts, hidden implementation hours, baseline industry failure rates, competitor counter-moves).

### Step 2: Six-Trap System 1 Diagnostic Scan
Audit the proposal across six specific System 1 failure modes and score each (`LOW`, `MEDIUM`, `HIGH`):
1. **Anchoring Distortion**: Was the budget, salary, valuation, or timeline anchored to an arbitrary first number (vendor list price, previous year's bloated spend, competitor headline) rather than bottom-up unit economics?
2. **Availability & Vivid-Anecdote Trap**: Is one dramatic recent win, outage, or client complaint outweighing twelve months of structured telemetry?
3. **Halo & Packaging Drift**: Are polished slides, prestigious logos/pedigrees, or high personal warmth masking weak operational substance?
4. **Sunk-Cost & Status-Quo Lock**: Is the recommendation defending past time, money, or identity instead of evaluating marginal forward ROI from zero?
5. **Self-Serving Attribution & Ego Defense** *(Fine)*: In retrospectives or diagnoses, are wins credited to "our execution/talent" while misses are blamed exclusively on "macro conditions, bad leads, or uncooperative clients"?
6. **Post-Hoc Confabulation & Conformity** *(Sternberg / Vedantam)*: Did the group pick a preferred answer intuitively first and assemble supporting bullets backward, or defer silently to the highest-paid person's view?

### Step 3: Strip Labels & Install Blind Evaluation
Apply Mlodinow and Vedantam's institutional-safeguard rule (never ask humans to simply "ignore" bias — remove the biasing cue from view):
1. **Blind Work-Sample Gate**: For hiring, vendor RFPs, agency pitches, and creative tests, strip names, brand logos, current compensation, and prior relationship labels before scoring.
2. **Criterion Lock Before Inspection**: Lock 4–6 observable scoring dimensions and minimum pass thresholds *before* viewing candidates, demos, or options so System 1 cannot rewrite criteria mid-review to favor an early favorite.

### Step 4: Force Independent Pre-Vote Tally (Anti-Halo / Anti-Conformity)
1. Require every decision participant to submit a written `1–5` score per locked criterion **privately and asynchronously** before any group discussion begins.
2. Publish the variance across independent scores before anyone speaks. Any spread `>= 2` points triggers structured evidence inspection rather than loudest-voice consensus.

### Step 5: Re-Decide From Scratch ("Zero-Base & Outsider Switch")
1. **Fresh-CEO Test**: *"If a new operator took over this desk tomorrow with zero sunk cost or pride in prior decisions, would they choose this exact path?"*
2. **Confidence-Calibration Tag**: Force the team to convert vague words (`"very likely"`, `"pretty safe"`) into explicit numeric probabilities (`0%–100%`) and record the exact observable disconfirming signal that would force a reversal.

## Structured Output Template

````markdown
# System 1 / System 2 Pre-Flight Bias Audit: <Decision Title>

## 1. Decision Scope & Question-Substitution Check
- **Decision & Stakes:** `<Exact choice + reversible vs. irreversible cost>`
- **Hard Target Question:** `<What actually determines business success>`
- **Detected Heuristic Substitution:** `<Easy proxy question System 1 was answering>`
- **WYSIATI Off-Screen Evidence Missing:**
  1. `<Missing denominator / silent cohort 1>`
  2. `<Missing operational constraint 2>`
  3. `<Missing baseline or counter-evidence 3>`

## 2. Six-Trap Cognitive & Confabulation Scan
| Bias / Distortion | Severity | Literal Evidence Found in Proposal / Room | Mandatory Debiasing Remedy |
| :--- | :---: | :--- | :--- |
| **Anchoring** | `LOW / MED / HIGH` | `<Arbitrary first number detected>` | `<Reset via bottom-up unit math>` |
| **Availability Cascade** | `LOW / MED / HIGH` | `<Vivid recent anecdote overriding data>` | `<Pull 12-month full-cohort base rate>` |
| **Halo & Packaging Drift** | `LOW / MED / HIGH` | `<Pedigree / slide polish masking weak data>` | `<Run blind work-sample / criterion lock>` |
| **Sunk Cost / Pigheaded Ego** | `LOW / MED / HIGH` | `<Defending legacy spend or pet idea>` | `<Apply Fresh-CEO zero-base test>` |
| **Self-Serving Attribution** | `LOW / MED / HIGH` | `<Skill for wins, external luck for losses>` | `<Separate controllable process from luck>` |
| **Confabulation & Conformity** | `LOW / MED / HIGH` | `<Post-hoc rationale or HiPPO convergence>` | `<Mandate silent independent pre-vote>` |

## 3. Institutional Safeguards Installed
- **Blind-Evaluation Protocol:** `<Exact cues stripped before scoring>`
- **Locked Scoring Criteria (Pre-Inspection):** `<4-6 measurable criteria + weights>`
- **Independent Pre-Vote Spread:** `<Summary of silent ratings before discussion>`

## 4. Calibrated Verdict & Reversal Signal
- **Audit Verdict:** `PROCEED AS-IS` | `HOLD FOR MISSING DATA` | `RE-EVALUATE BLIND` | `REJECT`
- **Explicit Confidence Band:** `<X%>` probability of hitting `<measurable outcome>` by `<date>`
- **Falsifying Signal (Reversal Trigger):** `<Exact metric or observation that proves this thesis wrong>`
````

## SMB Problem-Solving Applications

- **Senior Hiring Without Halo Bias**: An SMB stops hiring charismatic interviewees who underdeliver by locking a 5-dimension technical/operational rubric, running a blind paid work sample with candidate names removed, and collecting silent written scores before the debrief.
- **Vendor & Agency RFP Reset**: When a shiny agency pitches a `$12,000/month` retainer (high anchor + halo packaging), the team re-anchors from unit-economic CAC payback math and scores three blinded deliverables side by side.
- **Honest Quarterly Post-Mortems**: Strips self-serving attribution (*"Q2 beat target because our sales script is genius; Q3 missed because August was slow"*) by auditing both quarters against identical lead-mix and activity-process metrics.
- **Stopping HiPPO Product Bets**: Replaces founder-led pitch meetings with a 5-minute silent written pre-vote from Ops, CS, and Engineering before anyone reveals their preference.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Explicitly exposes the **Target Question vs. Heuristic Substitution** and lists at least 3 concrete WYSIATI off-screen unknowns.
- [ ] Audits all 6 cognitive, ego, and confabulation traps with literal evidence rather than generic disclaimers.
- [ ] Installs at least one structural **institutional guardrail** (blind evaluation, locked pre-inspection criteria, or silent independent pre-vote) instead of lecturing people to "be objective."
- [ ] Replaces vague confidence words with an explicit probability estimate and falsifying reversal trigger.

**Anti-Patterns to Reject:**
- **Bias-Naming Theater**: Listing Latin bias names without changing the underlying evaluation process or collecting missing evidence.
- **Willpower Moralizing**: Advising a team to "set ego aside and stay unbiased" while keeping identifying logos, loud anchors, and open hand-raising votes intact.
- **Weaponizing Bias Labels**: Dismissing a teammate's legitimate evidence as "confirmation bias" instead of inspecting the data neutrally.
- **Pop-Science Overreach**: Claiming weak subliminal primes secretly mind-control buyers instead of focusing on replicated framing, halo, anchor, and conformity effects.
