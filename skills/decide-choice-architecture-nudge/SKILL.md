---
name: decide-choice-architecture-nudge
description: "Audit and redesign user onboarding flows, checkout screens, internal SOPs, benefits/savings programs, and operational forms using Richard Thaler and Cass Sunstein's 6-point NUDGES Choice Architecture checklist (iNcentives, Understand mappings, Defaults, Give feedback, Expect error, Structure complex choices), ethical Opt-In vs. Opt-Out defaults, friction engineering, and Save More Tomorrow pre-commitment mechanisms (paired with Scott Huettel's hyperbolic-discounting guards). Use when users drop off in complex flows, staff skip compliance SOPs, or you want to eliminate dark-pattern 'sludge' while boosting desired adoption."
---

# NUDGES Choice Architecture & Ethical Default Designer

> **Core Premise:** There is no such thing as a "neutral" form, workflow, menu, or dashboard—every layout nudges human choices somewhere. Great choice architects make the highest-value, error-resistant path the path of least friction while strictly banning deceptive **sludge** (friction engineered to trap users).

## When to Use

- Redesigning a customer onboarding flow, checkout page, intake form, or SaaS settings panel where drop-off or misconfiguration is high.
- Fixing internal SMB operational workflows (CRM logging, QA sign-offs, expense coding, security hygiene, retirement/savings enrollment) that staff neglect despite repeated email reminders.
- Simplifying a complex multi-attribute product catalog or proposal where buyers suffer choice overload and walk away without deciding.
- Auditing an existing funnel to strip out manipulative **sludge** (hidden opt-outs, labyrinthine cancellations) and replace it with transparent, high-trust defaults.

**When NOT to Use:**
- When setting commercial price tiers, decoys, or `$0` promotions specifically (use `decide-behavioral-pricing`).
- When diagnosing unconscious cognitive biases in strategic leadership meetings (use `decide-system-bias-audit`).

## Problem Solved

Teams routinely treat broken adoption as a "motivation" or "education" problem—writing longer training memos or blaming lazy users—when the real culprit is **hostile choice architecture**: bad defaults, missing real-time feedback, unmapped technical jargon, unforgiving error paths, and 20-option menus that paralyze human decision-making. Conversely, unscrupulous growth hacks pile on **sludge** (making cancellation 12 clicks while signup is 1 click), trading short-term retention for chargebacks and ruined reputation.

Thaler and Sunstein's **NUDGES** framework turns choice environments into silent, ethical force multipliers that respect freedom of choice while dramatically lifting follow-through.

## Grounding & Source Attribution

Grounded in two complementary behavioral-economics foundations:
- **Richard H. Thaler & Cass R. Sunstein**, *Nudge: Improving Decisions About Health, Wealth, and Happiness* (2008; including later *Final Edition* emphasis on **Sludge** vs. Nudge): Libertarian Paternalism (transparent, easy-to-opt-out nudges that make choosers better off as judged by themselves), the **6-Point NUDGES Checklist** (**iNcentives**, **Understand mappings**, **Defaults**, **Give feedback**, **Expect error**, **Structure complex choices**), **Opt-In vs. Opt-Out vs. Prompted Choice** defaults, **Friction Reduction / "Make It Easy"**, and **Save More Tomorrow (SMarT)** pre-commitment escalating into future gains so loss aversion never triggers.
- **Scott A. Huettel**, *Behavioral Economics: When Psychology and Economics Collide* (Hyperbolic intertemporal discounting and pre-commitment devices that bind present-biased future behavior before temptation arrives).

See [templates/nudges-flow-audit-sheet.md](templates/nudges-flow-audit-sheet.md) for the reusable 6-Point NUDGES & Anti-Sludge Audit Sheet.

## Diagnostic Intake Questions

1. **What exact choice environment are we auditing (onboarding screen, checkout, internal SOP, CRM workflow, benefits/savings, or complex catalog)?**
2. **What is the current default (what happens if the user does nothing), and where do people currently abandon or make mistakes?**
3. **Where does unnecessary friction currently sit on the desired action—and is there any hidden "sludge" blocking user exits or transparency?**
4. **Are technical units or options clearly mapped into everyday human outcomes (e.g., megapixels -> print size; Mbps -> simultaneous video calls)?**
5. **What is the #1 predictable human error in this workflow, and does the system forgive it gracefully?**

## Step-by-Step Operational Protocol

### Step 1: Run the Ethical Transparency & Anti-Sludge Gate (Step 0)
Before optimizing a single click, verify Thaler & Sunstein's **Publicity Principle** (Rawlsian test):
- Would we be proud to explain this exact default and friction layout publicly to our customers or staff?
- Is opting out or canceling just as clear and low-friction as opting in?
- Flag and eliminate any **sludge** (pre-checked paid add-ons, buried unsubscribe buttons, confusing double negatives) immediately.

### Step 2: Execute the 6-Point NUDGES Diagnostic & Redesign
Walk the target flow sequentially through all six levers:
1. **i — iNcentives (Salience & Alignment)**: Who chooses, who pays, who uses, and who profits? Make hidden costs or delayed rewards immediately visible at the exact moment of choice (e.g., showing real-time monthly cost impact or SLA consequence right beside the toggle).
2. **U — Understand Mappings (Specs -> Human Welfare)**: Translate abstract specs, technical tiers, or financial percentages into vivid, comparable human outcomes (e.g., *"Standard Plan: handles up to 15 team members & 3,000 monthly orders"* instead of *"500k API units"*).
3. **D — Defaults (Opt-Out, Smart Preset, or Prompted Choice)**:
   - Use **Smart Opt-Out Defaults** when one option clearly serves 80%+ of users (auto-enabling 2FA, automatic cloud backups, pre-filling standard safe billing/shipping templates, auto-enrolling employees in matched retirement savings with easy 1-click opt-out).
   - Use **Prompted / Required Choice** when user preferences vary widely and no single default fits everyone (forcing a clean, simple choice rather than guessing).
4. **G — Give Feedback**: Tell users instantly when they are doing well and *especially* right before they make a mistake (inline validation, visual progress meters, battery/capacity warnings before exhaustion, immediate confirmation receipts).
5. **E — Expect Error (Post-Completion & Forcing Functions)**: Assume tired, distracted humans will slip up. Build **forcing functions** and graceful recovery:
   - *Post-completion errors* (forgetting attachments, leaving keys/cards behind): trigger automated *"You mentioned 'attached'—no file found"* prompts or require the card/step before releasing the result.
   - *Undo buffers*: 10-second `"Undo Send"` or 1-click rollback instead of irreversible cliff clicks.
6. **S — Structure Complex Choices (Collaborative Filtering & Staged Narrowing)**: When facing >5 options or multi-attribute trade-offs, group choices into 2–3 curated tracks, offer smart filter sliders (*"Elimination by Aspects"*), or show trusted peer presets (*"Most 10–25 person service firms pick..."*).

### Step 3: Engineer Friction & Pre-Commitment ("Make It Easy" + SMarT)
1. **Slash Friction on Good Actions**: Cut required form fields by 50%, pre-populate known context, place the recommended action right inside the existing daily workspace (never behind a separate login).
2. **Apply Save More Tomorrow (SMarT) Pre-Commitment** *(Thaler + Huettel)*: Whenever an action hurts today (saving cash reserves, dedicating QA refactor time, increasing marketing reinvestment, automating debt paydown) due to hyperbolic discounting and loss aversion, get a **commitment today tied strictly to a future gain** (e.g., *"Automatically route 15% of every future revenue/price increase into the tax & cash reserve account"*).

## Structured Output Template

````markdown
# NUDGES Choice Architecture Blueprint: <Flow / Workflow Name>

## 1. Anti-Sludge & Publicity Principle Gate
- **Publicity Check:** `<Can we explain every default openly to the user? YES / FIX>`
- **Sludge Identified & Eliminated:** `<Dark patterns or pointless friction removed>`

## 2. Six-Point NUDGES Audit & Redesign
| Lever | Current Failure / Friction | Concrete Choice-Architecture Fix | Expected Behavioral Lift |
| :--- | :--- | :--- | :--- |
| **i — iNcentives** | `<Hidden cost or misaligned chooser/payer>` | `<Surface real-time cost/value at click>` | `<...>` |
| **U — Understand Mappings** | `<Raw specs / opaque jargon>` | `<Translate into plain outcome equivalents>` | `<...>` |
| **D — Defaults** | `<Blank / unsafe / opt-in friction>` | `<Smart safe default OR clean Prompted Choice>` | `<...>` |
| **G — Give Feedback** | `<Silent errors or delayed lag>` | `<Instant inline validation & confirmation>` | `<...>` |
| **E — Expect Error** | `<Irreversible slips / forgotten steps>` | `<Forcing function + 1-click Undo recovery>` | `<...>` |
| **S — Structure Choices** | `<12+ unstructured options>` | `<3 curated tracks + Elimination-by-Aspects>` | `<...>` |

## 3. Friction Engineering & Pre-Commitment Hook
- **Steps / Fields Deleted:** `<Exact count removed to Make It Easy>`
- **SMarT Pre-Commitment Mechanism:** `<Commitment locked today triggered on future gain/milestone>`

## 4. A/B Measurement & Guardrails
- **Primary Adoption Metric:** `<Completion rate / error rate / opt-out stability>`
- **Trust Guardrail Metric:** `<Refunds, support tickets, or opt-out complaints must stay <= baseline>`
````

## SMB Problem-Solving Applications

- **Fixing Broken Internal CRM & QA Compliance**: Instead of nagging reps to log call notes, pre-populating a 3-field smart default template inside the post-call screen with instant Slack completion feedback and error checks raises logging compliance from 35% to >90%.
- **Doubling Self-Serve Onboarding Completion**: Replacing a 14-option blank setup screen with **3 curated industry presets (Structure)**, plain-language outcome labels (**Understand Mappings**), and safe pre-checked backup/notification settings (**Defaults**) cuts Day-1 drop-off in half.
- **Automated SMB Profit & Reserve Building (SMarT)**: Founders bypass hyperbolic spending temptation by pre-committing an automatic sweep of 20% of every *new* recurring client's revenue into tax and emergency reserves before it ever hits the operating checking balance.
- **Preventing Expensive Operations Mistakes (Expect Error)**: Adding a post-completion checklist forcing function before dispatching technicians or sending client invoices catches missing parts and wrong billing rates before they hit the customer.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Passes the **Publicity Principle / Anti-Sludge Gate** (explicitly bans deceptive defaults and exit friction).
- [ ] Addresses all **6 NUDGES levers** with concrete interface or workflow changes (never generic advice).
- [ ] Distinguishes cleanly between **Smart Opt-Out Defaults** (one clearly optimal standard) and **Prompted Choice** (heterogeneous user needs).
- [ ] Includes concrete friction cuts and, where intertemporal willpower is involved, a **SMarT pre-commitment** device.

**Anti-Patterns to Reject:**
- **Sludge Disguised as Nudging**: Pre-checking paid add-ons, hiding cancel buttons, or making opt-out require a phone call.
- **One-Size-Fits-All Forced Defaults**: Setting an aggressive default when customer needs legitimately diverge (use Prompted Choice instead).
- **Nagging Instead of Redesigning**: Sending monthly policy reminder emails while leaving a clunky 15-field form and missing feedback intact.
- **Assuming Nudges Replace Core Value**: Using defaults to paper over a genuinely broken product or unfair compensation structure.
