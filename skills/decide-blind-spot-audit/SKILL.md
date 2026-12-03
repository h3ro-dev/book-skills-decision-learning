---
name: decide-blind-spot-audit
description: "Audit executive dashboards, product specs, QA workflows, hiring pitches, and team plans against all six cognitive illusions from Christopher Chabris and Daniel Simons' The Invisible Gorilla (Attention/Inattentional Blindness, Memory/Change Blindness, Confidence, Knowledge/Illusion of Explanatory Depth IOED, Cause, and Potential), enriched with Dean Buonomano's Brain Bugs and Leonard Mlodinow's Subliminal pre-frame hygiene. Use when single-metric focus hides giant off-screen threats, teams claim to understand complex systems they cannot explain step-by-step, or charismatic certainty substitutes for proof."
---

# Invisible Gorilla Blind-Spot & Illusion-of-Knowledge Audit

> **Core Premise:** Human awareness is not a high-definition video camera recording reality—it is a narrow, task-driven **spotlight** paired with a quiet associative editor that stitches over blind spots while reporting near-total confidence. Auditing for the **Six Everyday Illusions** exposes giant "gorillas" walking straight across center court before they blindside the business.

## When to Use

- A team is laser-focused on optimizing one loud KPI (MRR, click-through rate, ticket speed, sprint velocity) and needs a **Single-Metric Blindness Check** to spot massive off-screen risks or shifts.
- Leaders, vendors, or engineers claim *"we totally understand how that pipeline/pricing/AI system works"*—requiring an **Illusion of Explanatory Depth (IOED)** step-by-step walk-through before building or signing.
- Reviewing revised contracts, financial spreadsheets, code diffs, or UI updates after an interruption (**Change Blindness / Side-by-Side Diff Rule**).
- Auditing hiring interviews, board decks, or project reviews where **Illusion of Confidence** (charisma/certainty) or **Illusion of Potential** ("effortless shortcut" hype) is overriding substance.

**When NOT to Use:**
- When verifying external vendor claims for logical fallacies or manufactured FUD (use `decide-baloney-detection`).
- When reconstructing eyewitness accounts or interviewing surrogates about future emotional satisfaction (use `decide-memory-surrogation`).

## Problem Solved

Chabris and Simons' experimental psychology proves that smart, attentive professionals get blindsided by six deeply wired intuitive errors:
1. **Illusion of Attention (Inattentional Blindness)**: Counting passes intently causes ~50% of viewers to miss a gorilla strolling dead center across the court—and even worse (**Monkey Business Round 2**), once you hunt specifically for the gorilla, you miss the background curtain changing color and a player walking off stage!
2. **Illusion of Memory & Change Blindness**: A brief 120ms blink or distraction erases motion transients so huge structural changes go unnoticed—and subjective confidence in recall stays stubbornly high even as factual fidelity decays.
3. **Illusion of Confidence**: Humans unconsciously use a speaker's *speed, volume, and outward confidence* as a proxy for actual accuracy—even though confidence correlates poorly with competence in complex domains.
4. **Illusion of Knowledge (Illusion of Explanatory Depth — IOED)**: People rate their understanding of familiar systems (zippers, toilets, pricing funnels, attribution pipelines, RAG architectures) at `7/10` until asked to trace every step on a blank sheet of paper—when understanding collapses to `2/10`.
5. **Illusion of Cause**: Jumping straight from raw pattern, temporal order, or single anecdote to a confident causal story.
6. **Illusion of Potential**: Falling for effortless silver-bullet myths ("unlock 90% unused brainpower", "one-prompt magic growth") instead of disciplined capability building.

## Grounding & Source Attribution

Grounded across three cognitive-science works — and operationalized in NoticingMind Realm `00013` (*The Invisible Gorilla & Blind Spots*):
- **Christopher Chabris & Daniel Simons**, *The Invisible Gorilla: And Other Ways Our Intuitions Deceive Us* (2010; Simons & Chabris 1999; Rensink, O'Regan & Clark 1997 flicker change blindness; Simons & Levin 1998; Rozenblit & Keil 2002 Illusion of Explanatory Depth): Complete **Six Everyday Illusions** framework, Single-Metric Blindness / Round-2 Monkey Business check, Side-by-Side Diff Rule, and Blank-Sheet IOED Mechanism Walkthrough.
- **Dean Buonomano**, *Brain Bugs: How the Brain's Flaws Shape Our Lives* (2011): Associative network pre-activation, memory-vs-computer-RAM contrast, and numeracy/scale blindness.
- **Leonard Mlodinow**, *Subliminal: How Your Unconscious Mind Rules Your Behavior* (2012): Context-tilted perception of genuinely ambiguous cues (Bugelski & Alampay Rat-Man expectation priors) and pre-frame inspection before judging unclear tone, resumes, or pitches. *(Epistemic boundary: intentionally relies on robustly replicated lexical/context framing and perceptual expectation science while excluding failed social-priming claims.)*

See [templates/six-illusions-qa-audit.md](templates/six-illusions-qa-audit.md) for the deployable Six-Illusions QA & IOED Walkthrough Sheet.

## Diagnostic Intake Questions

1. **What system, dashboard, plan, spec, or high-stakes review are we auditing?**
2. **What single loud metric or urgent deliverable currently locks 80%+ of the team's visual and mental spotlight?**
3. **Which complex mechanism in this plan is everyone nodding along to without anyone having traced every handoff step-by-step from blank paper?**
4. **Where are documents, configs, pricing sheets, or versions being checked by "visual memory" across breaks instead of programmatic side-by-side diffs?**
5. **Who in the room sounds extraordinarily confident—and what pre-frame, rumor, or label entered the room right before judging ambiguous data?**

## Step-by-Step Operational Protocol

### Step 1: Run the Inattentional Blindness & Round-2 Spotlight Scan (Illusion of Attention)
1. Name the **Active Counting Task** (the 1–2 headline KPIs or fires absorbing team attention).
2. Assign an explicit **"Off-Court Gorilla Scanner"**: drop the primary metric for 10 minutes and inspect three ignored peripheral zones:
   - Silent non-users / non-buyers / quiet churning segments.
   - Downstream operational collateral damage caused by hitting the headline KPI (e.g., ticket speed improving because reps close unresolved tickets early).
   - **Round-2 Shift Check** *(Monkey Business)*: What background environment variable (competitor model, channel cost, platform policy, compliance rule) quietly changed color while everyone watched the known risk?

### Step 2: Enforce the Blank-Sheet IOED Mechanism Walkthrough (Illusion of Knowledge)
1. Pick the 1–2 most load-bearing mechanisms in the strategy, architecture, or onboarding plan (e.g., *"How does an inbound lead actually convert to paid cash without manual intervention?"*).
2. Have the owner rate confidence (`1–10`), then **close all slides and trace every concrete causal step A -> B -> C -> D from blank paper** (inputs, owner, tool, edge case, failure mode).
3. Mark every hand-waved leap (`"...and then Ops handles it"`, `"...and then the AI syncs it"`) in bold **`[IOED GAP]`**. Resolve every gap before greenlighting budget or code.

### Step 3: Install Side-by-Side Diffs & Pre-Frame Hygiene (Memory, Change & Subliminal Context)
1. **Change-Blindness Diff Rule**: Ban "eyeballing" edited contracts, financial models, ad settings, or UI releases after a break or interruption. Require programmatic side-by-side diffs or line-by-line written checklists.
2. **Pre-Frame Context Check** *(Mlodinow / Buonomano)*: Before evaluating an ambiguous client email, candidate interview, or performance issue, explicitly name the **prior mood, label, or rumor** that entered the room first (recognizing bistable Rat-Man perception where expectation flips identical input).

### Step 4: Strip Charisma, Causal Leaps & Silver-Bullet Myths (Confidence, Cause, Potential)
1. **Illusion of Confidence Decoupling**: Grade the presenter's *track record and raw evidence* separately from their delivery polish—explicitly invite the quietest technical/frontline observer to speak first.
2. **Illusion of Cause Check**: Require at least one control comparison or plausible alternative cause before crediting a single intervention (`decide-baloney-detection`).
3. **Illusion of Potential Reality Check**: Reject any vendor or plan promising massive capability jumps without deliberate practice, real engineering, or structural workflow change (`decide-deliberate-practice`).

## Structured Output Template

````markdown
# Six-Illusions Blind-Spot & IOED Audit: <Plan / System / Dashboard>

## 1. Illusion of Attention — Off-Court Gorilla & Round-2 Scan
- **Current Focal Spotlight ("Counting Passes"):** `<Primary KPI / fire>`
- **Gorillas Spotted Outside Spotlight:**
  1. `<Ignored peripheral threat or opportunity 1>`
  2. `<Collateral damage hidden by headline KPI 2>`
- **Round-2 Background Shift ("Curtain Changed Color"):** `<Quiet macro/platform/policy shift>`

## 2. Illusion of Knowledge (IOED) — Blank-Sheet Mechanism Test
- **Mechanism Tested:** `<Core workflow / system claim>`
- **Pre-Test Confidence:** `<X/10>` -> **Post-Walkthrough Reality:** `<Y/10>`
- **Step-by-Step Trace & `[IOED GAP]` Exposes:**
  1. `<Step 1: verified>`
  2. `<Step 2: [IOED GAP — hand-waved owner/data handoff]>`
  3. `<Step 3: verified>`
- **Required Pre-Build Closure:** `<Exact proof required to close each IOED gap>`

## 3. Memory, Confidence, Cause, Potential & Pre-Frame Checks
| Illusion / Bias | Risk Level | Concrete Exposure Found | Operational Safeguard Installed |
| :--- | :---: | :--- | :--- |
| **Change Blindness / Memory** | `H / M / L` | `<Eyeballing contract/sheet changes>` | `<Mandatory programmatic diff / log check>` |
| **Pre-Frame Context Tilt** | `H / M / L` | `<Ambiguous cue framed by rumor/label>` | `<Inspect raw artifact blind of framing>` |
| **Illusion of Confidence** | `H / M / L` | `<Loud certainty overriding thin data>` | `<Separate calibration score; quietest speaks 1st>` |
| **Illusion of Cause** | `H / M / L` | `<Single-anecdote causal jump>` | `<Check control group / alternative cause>` |
| **Illusion of Potential** | `H / M / L` | `<Silver-bullet shortcut promise>` | `<Require concrete training/build plan>` |

## 4. Top 3 Immediate Blind-Spot Closures
1. `<Action 1 + Owner>`
2. `<Action 2 + Owner>`
3. `<Action 3 + Owner>`
````

## SMB Problem-Solving Applications

- **Catching Silent Margin Bleed Behind a Loud Revenue KPI**: An agency obsessed with hitting `$200k/mo` top-line billings runs an Off-Court Gorilla scan and discovers delivery rework hours quietly jumped 40%, erasing net profit while everyone celebrated sales passes.
- **Killing Broken Software Specs Before Engineering Starts (IOED)**: Forcing a founder and product lead to trace an "automated billing & provisioning sync" step-by-step on blank paper uncovers 4 fatal edge-case `[IOED GAP]`s (partial refunds, failed retries, timezone rollovers) in 20 minutes instead of 6 weeks into coding.
- **Eliminating Costly Contract & Ad-Config Slips (Change Blindness)**: Mandating automated side-by-side redline diffs on every revised SOW and ad-account update catches a dropped SLA cap and a `10x` daily budget typo that human eyeballing missed completely.
- **Hiring Past Polished Bluffers (Illusion of Confidence)**: Stripping delivery charisma via a scored work sample and IOED mechanism probing (*"Walk me step-by-step through how you actually built X"*) exposes confident generalists who cannot execute.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Runs an explicit **Off-Court Gorilla + Round-2 Background Shift** scan outside the current headline KPI.
- [ ] Executes a real **Blank-Sheet IOED Walkthrough** exposing concrete `[IOED GAP]`s rather than accepting high-level summaries.
- [ ] Enforces **Side-by-Side Diffs** for change blindness and **Pre-Frame inspection** for ambiguous cues.
- [ ] Audits Confidence, Cause, and Potential with honest epistemic boundaries (zero reliance on debunked social-priming myths).

**Anti-Patterns to Reject:**
- **Checking Only Last Year's Gorilla**: Patting yourself on the back for watching one known risk while missing the brand-new Round-2 background shift.
- **Allowing Slide-Deck IOED**: Letting someone say *"the API handles it"* or *"marketing drives qualified demand"* without forcing a step-by-step concrete mechanism trace.
- **Eyeballing Revisions After Interruptions**: Trusting visual familiarity that "nothing else changed" in a modified contract, spreadsheet, or deployment config.
- **Confusing Quietness With Weakness**: Letting the fastest, most confident talker dominate technical or operational diagnosis.
