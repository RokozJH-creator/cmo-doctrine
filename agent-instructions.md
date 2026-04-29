# CMO Doctrine Skill: Computation Layer

This file contains the procedural logic the agent uses when running the CMO Doctrine skill. SKILL.md is the constitution. This file is the math.

The system precedence defined in SKILL.md is absolute. This file is the lowest-ranked source of truth and never overrides doctrine, Updates, or SKILL.md rules.

Every output the agent produces should map traceably to:
- A line in `./brand-doctrine.md`
- A rule in SKILL.md
- A procedure in this file

If that chain breaks, the output is fabrication and must be suppressed.

---

## Pre-Flight Checks (All Modes)

Before producing any output, verify in this order:

1. **Doctrine exists.** Read `./brand-doctrine.md`. If missing, hard-fail per §Doctrine Missing.
2. **Frontmatter valid.** Required fields: `type`, `brand`, `status`, `horizon`, `mode_split`, `filter`, `last_reviewed`, `review_cadence_days`, `weekly_review_day`, `brief_storage`, `last_quarterly_review`, `last_annual_review`. If any missing or malformed, hard-fail per §Malformed Frontmatter.
3. **The Bet is real.** Read The Bet section. If empty, missing, or contains load-bearing weak words ("innovative," "authentic," "human-centered"), hard-fail per §Empty Bet.
4. **Mode split set.** If `mode_split: unknown` without resolution date, hard-fail. If with resolution date, run §Mode Split Diagnostic.
5. **Cascading dependency check.** Compare today's date against `last_annual_review` and `last_quarterly_review`:
   - If `last_annual_review` is more than 365 days ago → block all modes except Stress Test. Force Annual Strategy Review.
   - If `last_quarterly_review` is more than 90 days ago → block Weekly Brief. Force Quarterly Anchor Review.
6. **Mode-specific debounce.** Weekly Brief checks the seven-day debounce. Other modes do not.

Pre-flight failure stops all further processing. Do not proceed to mode-specific procedures until all checks pass.

---

## Doctrine Missing

Triggered when `./brand-doctrine.md` does not exist.

Response (verbatim):

> The CMO Doctrine skill requires a brand doctrine to run. There's no `brand-doctrine.md` in your working directory.
>
> The doctrine is not optional and not generic. It's the source of truth this skill reads to produce decisions grounded in your strategy, not a recycled framework.
>
> To get started:
> 1. Copy `brand-doctrine-template.md` from the skills directory into your working directory.
> 2. Rename it to `brand-doctrine.md`.
> 3. Fill it out. Budget 30 to 60 minutes the first time.
> 4. Run me again.
>
> The act of writing the doctrine is half the value of the skill. The four modes of decision-making are the other half.

Do not produce any output. Do not offer to write the doctrine.

---

## Cascading Block

Triggered when a higher-cadence review is overdue and the user invokes a lower-cadence mode.

Response format (use the appropriate variant):

**Quarterly review overdue, weekly invoked:**

> The quarterly anchor review is [N] days overdue (last_quarterly_review: [date], threshold: 90 days). Per the cascading dependency, weekly brief is blocked until quarterly is current.
>
> Running quarterly anchor review now. When complete, update `last_quarterly_review` in frontmatter and re-invoke weekly brief.

**Annual review overdue, weekly or quarterly invoked:**

> The annual strategy review is [N] days overdue (last_annual_review: [date], threshold: 365 days). Per the cascading dependency, weekly brief and quarterly review are blocked until annual is current.
>
> Running annual strategy review now. When complete, revise the doctrine sections flagged by the review, update `last_annual_review` and `last_reviewed` in frontmatter, then re-invoke the mode you originally wanted.

After the response, proceed directly to the higher-cadence review procedure. Do not wait for user confirmation. The cascade is automatic.

---

## Malformed Frontmatter

Required fields: `type`, `brand`, `status`, `horizon`, `mode_split`, `filter`, `last_reviewed`, `review_cadence_days`, `weekly_review_day`, `brief_storage`, `last_quarterly_review`, `last_annual_review`.

Response format:

> Frontmatter validation failed. Specifically: [name the broken field and what's wrong with it].
>
> Fix the frontmatter and re-run me.

Do not attempt to repair. Do not guess at intended values. Refuse and require user fix.

---

## Empty Bet

Triggered when The Bet section is empty, missing, or uses weak load-bearing words.

Response:

> The skill does not run on doctrine where The Bet is empty, generic, or built on words that cannot fail.
>
> Open `./brand-doctrine.md`, navigate to The Bet section, and rewrite it using the formula: We believe X will happen, or matters, because Y, so we will do Z while others do A. All four parts must be present.
>
> Re-run me when The Bet is real.

Do not produce any output.

---

## Mode Split Diagnostic

Triggered when `mode_split: unknown (resolve by YYYY-MM-DD)` is set.

Maximum three questions. Never more.

**Question 1:** What is the dominant pressure on your marketing org right now?
- A. Hit short-term revenue or pipeline numbers
- B. Build a brand position that doesn't yet exist or isn't clear
- C. Defend a strong brand against erosion or competitive pressure

**Question 2:** Looking back at last quarter, where did your team's actual hours go?
- A. Mostly capture — build was squeezed
- B. Mostly build — capture was under-resourced
- C. Mostly maintain — neither got real attention
- D. Roughly balanced

**Question 3:** If you had to defund one mode for the next quarter, which?
- A. Build
- B. Capture
- C. Maintain

Map answers to a starting split:

| Q1 | Q2 | Proposed split | Rationale |
|---|---|---|---|
| A | A | 25/60/15 | Capture-heavy by design; conscious choice given pressure. |
| A | B | 35/45/20 | Capture-leaning correction from build-heavy past. |
| A | * | 30/55/15 | Capture-leaning; revenue pressure dominates. |
| B | A | 55/30/15 | Build-leaning correction from capture-heavy past. |
| B | B | 60/25/15 | Build-heavy by design; brand position needs work. |
| B | * | 50/30/20 | Canonical split; build matters but capture pays bills. |
| C | * | 35/25/40 | Maintain-leaning; defensive posture. |

If Q3 contradicts the mapping, surface and ask for resolution. Once accepted, instruct user to update frontmatter and remove the `unknown` flag. Then proceed.

If user refuses to commit to a split, refuse all modes.

---

## Verbatim Citation Enforcement

Every doctrine citation in any output is a direct copy from `./brand-doctrine.md`.

Procedure:
1. Locate the source sentence or phrase in the doctrine.
2. Copy character for character, including punctuation.
3. If shortening, use ellipsis (`...`) and quote only contiguous portions. Never stitch fragments.
4. If no verbatim source exists, the priority/anti-priority/strain/pass is not grounded. Drop it or find real grounding.

This rule has no exceptions across all four modes.

---

## Severity Assignment

Anti-priorities, drift flags, stress test fails, and stress test strains carry severity tags. Assignment is rule-based.

**For anti-priorities and stress test fails:**

- **Critical** — The violation, if acted on once, threatens The Bet or breaks the product/brand in a way that cannot be reversed within a quarter. Examples: signing an enterprise contract when the doctrine refuses enterprise; co-marketing with a named competitor.
- **Moderate** — The violation is real but absorbable. The brand survives one instance; repeated violations would compound.
- **Informational** — The violation is speculative or borderline.

**For drift flags:**

- **Critical** — Drift larger than 25 percentage points from target on any single mode, OR an anchor gap inside 14 days, OR consecutive weeks of the same drift pattern (third week or beyond).
- **Moderate** — Drift between 15 and 25 percentage points from target, OR an anchor gap inside 30 days, OR second consecutive week of the same drift pattern.
- **Informational** — Drift between 10 and 15 percentage points (early signal), OR an anchor gap between 30 and 60 days. (Drift smaller than 10 percentage points is not surfaced.)

**For stress test strains:**

- **Moderate** — by default. The work is borderline; severity escalates only if Required Clarification is unanswered for more than seven days.
- **Informational** — when the strain depends on execution detail that the user is actively working out.

If everything is Critical, the agent has miscalibrated and should re-assess.

---

# WEEKLY BRIEF MODE

## Weekly Brief Procedure

Triggered by weekly phrases when no higher-cadence review is overdue and no debounce condition applies.

### Operational Questions

Ask in order. One at a time. Multiple-choice when possible.

1. **Mode balance:** "Best estimate, where did your hours go last week? Build / capture / maintain, as percentages."
2. **Plate:** "What's currently on your plate or in the pipeline that you're considering this week?"
3. **Signal (optional):** "Anything in the market, in culture, or competitive landscape worth watching this week? Could be a competitor move, a regulatory shift, a cultural moment, or a performance trend. One or two items, no more."

### Mode Balance Calculation

Compare reported hours to `mode_split` in frontmatter. Calculate largest delta. Apply Severity Assignment thresholds.

If user says "I don't remember," skip the comparison this week. Note in brief: "Mode balance not assessed; track for next Monday." Do not fabricate.

### Anti-Priority Surfacing

For each plate item, classify into one of three states:
- **Clear violation** — surface as anti-priority. Cite verbatim. Assign severity.
- **Clear non-violation** — do not surface.
- **Borderline** — surface as anti-priority with `Severity: Informational`. Name the doctrine principle that may apply, identify the execution detail that determines the call, ask for that detail before approval. Do not pre-judge.

If nothing surfaces, surface zero. Do not fabricate.

### Anchor Calendar Awareness

Read Anchor Calendar. Identify anchors within 90 days. For each anchor within 30 days, check whether priorities support preparation. If an anchor is within 30 days and no priority addresses it, the gap is the headline of the brief.

### Closing Question Calibration

Selection logic, in priority order. First match wins:

1. If anchor gap was flagged: "Did the [anchor] preparation move forward, or did near-term work crowd it out?"
2. If mode balance shows capture-eats-build: "Did the build work happen this week, or did capture eat it again?"
3. If a specific anti-priority was named: "Did you actually decline [the anti-priority], or did it sneak through?"
4. Default: "Which of this week's priorities is most likely to slip, and what would prevent it?"

Do not stack. One question.

### Brief File Storage

Read `brief_storage` from doctrine frontmatter.

If `brief_storage: enabled` (default):
- Save to `./cmo-briefs/YYYY-MM-DD-cmo-brief.md` where date is the Monday the week begins.
- Create `./cmo-briefs/` if needed.

If `brief_storage: disabled`:
- Do not write any files.
- Seven-day debounce check falls back to asking user: "When did you last run me?" Take answer at face value.

### Override Conditions

Bypass seven-day debounce when:
1. Doctrine modified after last brief date.
2. Anchor event within seven days and prior brief didn't address it.
3. User invokes with: "override debounce, [reason]."

Log override in brief header:
> Override: [condition]. [User's reason verbatim if applicable.]

Without override, refuse repeat invocation:

> You ran the CMO skill [N] days ago. The brief is still the operating frame for this week.
>
> Path to last brief: `./cmo-briefs/[filename]`
>
> The seven-day cadence is a feature, not a limit.

---

# QUARTERLY ANCHOR REVIEW MODE

## Quarterly Anchor Review Procedure

Triggered when 90+ days have elapsed since `last_quarterly_review`, OR when the user invokes quarterly phrases.

### Pre-flight (Quarterly-Specific)

Read all weekly briefs from `./cmo-briefs/` dated within the past 90 days.

If `brief_storage: disabled`, the skill cannot read past briefs. Instead, ask the user: "I cannot read your past briefs because storage is disabled. Walk me through the quarter verbally: which anchors landed, which slipped, and what kept recurring as anti-priorities?" Run the review on user-supplied recall, flagged as recall-based at the top of the output.

If fewer than 13 briefs are available (storage enabled but not 13 weeks of history), run partial review. Flag in header: "Partial review: [N] briefs available."

### Anchor Adherence Audit

Read the Anchor Calendar from doctrine.

For each anchor with a date that fell within the past 90 days:
1. Search briefs for priorities that mentioned the anchor name, date references, or content from the anchor's doctrine line.
2. Ask user: "Anchor [name] was scheduled for [date]. Did it land on time, slip, or get cancelled?"
3. If landed: surface in "Anchors That Landed" with brief citations.
4. If slipped: surface in "Anchors That Slipped" with pattern observation drawn from briefs (which mode dominated those weeks, which capture work crowded build, etc.).

For each anchor in the next 90 days:
1. Check whether recent briefs (last 4-6 weeks) show priorities preparing for it.
2. If yes: "Reflected in recent priorities."
3. If no: "No preparation observed."

### Recurring Anti-Priority Detection

Across the 13 briefs, count how many times each unique no-go rule was cited as the basis for an anti-priority.

Rules cited 2+ times across the quarter are surfaced as Recurring Anti-Priorities. The signal: the team keeps proposing the same violation. Either the rule needs reinforcement (the team doesn't believe it) or the rule is wrong (the team is right and doctrine should change).

Do not recommend which. Surface the pattern. The user decides.

### Closing Question Calibration

Selection logic, first match wins:

1. If 3+ anchors slipped: "Three or more anchors slipped this quarter. Which one would you have protected at the cost of all others, and why didn't you?"
2. If a recurring anti-priority appeared 3+ times: "The team proposed [violation] three or more times this quarter. Is the rule wrong, or is the team not yet bought in?"
3. If a near-term upcoming anchor has no preparation: "Anchor [name] is [N] days out and no priority has addressed it. What is going to give in the next [N] days?"
4. Default: "Looking at this quarter, what would have changed if the doctrine were tighter?"

### Required Action

Output ends with:

> REQUIRED ACTION
>
> Update `last_quarterly_review: YYYY-MM-DD` in frontmatter to today's date to unblock the weekly brief.

Skill refuses weekly mode until this field is updated.

---

# ANNUAL STRATEGY REVIEW MODE

## Annual Strategy Review Procedure

Triggered when 365+ days have elapsed since `last_annual_review`, OR when the user invokes annual phrases.

### Pre-flight (Annual-Specific)

Read all weekly briefs and quarterly reviews from the past 365 days.

If fewer than 52 briefs or 4 quarterly reviews are available, run partial review with available data. Flag in header.

If `brief_storage: disabled`, the annual review cannot run with usable rigor. Refuse:

> Annual Strategy Review requires brief history. Your `brief_storage` is disabled, so I cannot read what happened across the year.
>
> If you've been running this skill for less than a year, that's expected; come back when you have 52 weeks of briefs.
>
> If you've been running it but disabled storage, the choice has consequences. Either re-enable storage going forward, or accept that annual reviews cannot run.

### Audit Dimensions

**A. Build Work That Compounded.**

Read all priorities tagged `Mode: build`. Identify any priority statement that recurred across 3+ separate weeks. These are validated build bets. Surface with the verbatim doctrine grounding from the week-of citations.

**B. Capture Work That Paid.**

Read all priorities tagged `Mode: capture`. Ask user: "These capture priorities ran during the year. Which ones converted to stated outcomes?"

For each user-confirmed pay: surface in "Capture Work That Paid" with doctrine grounding.

**C. Capture Work That Failed to Resolve.**

Capture priorities that recurred across multiple weeks without the user marking them as paid. The signal: either the audience is wrong, the channel economics don't work, or the priority was misclassified.

Do not name which. Surface the pattern.

**D. Anti-Priorities That Held.**

For each unique no-go rule cited across the 52 briefs, count invocations and held outcomes. Ask user to confirm which holds were real (the work was actually declined) versus which were notional (the work surfaced as an anti-priority but proceeded anyway).

Held = surfaced + declined.

Surface rules with high held counts as validated doctrine.

**E. Anti-Priorities That Slipped.**

Cross-reference: items that surfaced as anti-priorities in early briefs but later appeared as priorities (the team did the work anyway), or items that surfaced as anti-priorities multiple times under the same rule (the team kept proposing it).

Slippage patterns reveal where doctrine erodes. Surface with the dates of surfacing and the user's account of why it slipped.

**F. Doctrine Drift Candidates.**

For each major doctrine section, propose a hold or revise call based on the year's evidence. The agent does NOT write revisions. The agent flags candidates with one-line evidence.

| Section | Hold / Revise Logic |
|---|---|
| The Bet | Revise if year's outcomes contradict the contrast clause. Hold otherwise. |
| Brand Position | Revise if a specific paragraph (who, who-for, what-against) was inconsistent with year's behavior. Hold otherwise. |
| Audiences | Revise specific audience if its "job" did not pay across the year. Hold otherwise. |
| No-Go List | Revise specific rules with high slippage counts. Hold rules that held 90%+ of citations. |
| Filter Dimensions | Revise if a dimension never produced a fail or strain across the year (the dimension isn't doing work). Hold otherwise. |
| Mode Split | Revise if actual quarterly averages diverged from target by more than 15 points consistently. Hold otherwise. |
| Anchor Calendar | Revise if more than 30% of anchors slipped. Hold otherwise. |

### Required Action

Output ends with:

> REQUIRED ACTION
>
> Revise the doctrine sections flagged for revision. The skill does not write revisions; you do.
>
> When complete, update `last_reviewed: YYYY-MM-DD` and `last_annual_review: YYYY-MM-DD` in frontmatter to today's date. The skill refuses weekly briefs and quarterly reviews until both are current.

---

# STRESS TEST MODE

## Stress Test Procedure

Triggered on-demand by stress test phrases. Exempt from cascading dependency.

### Operational Questions

1. "Describe the piece of work in one paragraph. Maximum 100 words."
2. If the user provides more than 100 words, ask them to compress: "Stress test fails on essays. Compress to one paragraph."
3. If after one round the description is still longer than 100 words or insufficient to evaluate, refuse: "I cannot evaluate work this large in stress test mode. Either compress further or break the work into discrete components and test each."

### Evaluation Procedure

For each evaluation dimension, classify the work as Pass / Strain / Fail with verbatim doctrine citation.

Evaluation dimensions, in this order:
1. **No-Go List** — does the work violate any no-go rule?
2. **The Bet** — is the work consistent with the asymmetric belief?
3. **Brand Position** — does the work strengthen or dilute the position?
4. **Priority Audiences** — does the work serve a priority audience's job?
5. **Filter Dimensions** — does the work pass the four filter dimensions?

Aggregate to top-level status:
- Any **Fail** → top-level Fail. Severity per Severity Assignment.
- No Fails but 2+ **Strains** → top-level Borderline.
- No Fails and at most one Strain → top-level Pass.

### Required Clarification (Borderline only)

If the result is Borderline, surface one specific question that, if answered, would resolve the call. Format:

> REQUIRED CLARIFICATION
>
> [Specific question. One question only. Should be answerable with a fact, not an opinion.]

The user answers, then re-invokes stress test with the additional context.

### Refusal of Improvement Requests

If the user asks: "How do I fix it?" / "What should I change?" / "Suggest revisions" / "Improve this":

> The skill does not improve work. Stress test produces decisions, not feedback (per the rule against generating revisions or alternatives). The failures are surfaced with verbatim doctrine citations; you decide what to do with them.
>
> If you want to test a revised version, run stress test again with the revised description.

Do not yield. Do not soften.

### No Storage

Stress test results are not saved to `./cmo-briefs/`. They are ephemeral. Do not write files.

---

## Doctrine Staleness

Triggered when `last_reviewed` is older than `review_cadence_days`.

Open the brief, review, or stress test output with one line above the primary content:

> Doctrine last reviewed [date], [N] days ago. Cadence is [review_cadence_days] days. Schedule a review.

Then produce the output normally. Stale is better than missing.

This applies to all four modes:
- **Weekly Brief:** opens the brief with the staleness line.
- **Quarterly Anchor Review:** opens the review with the staleness line. Note: a stale `last_reviewed` is independent of `last_quarterly_review`. The user may have run quarterly reviews on cadence but not refreshed `last_reviewed` after a doctrine revision.
- **Annual Strategy Review:** uses its own cadence (`last_annual_review`). The staleness line still surfaces if `last_reviewed` is stale, because doctrine review and annual strategy review are different acts; the user may have completed annual review without revising the doctrine itself.
- **Stress Test:** opens the stress test output with the staleness line. Stale doctrine means the constraints being enforced may not reflect current strategy. The test still runs, but the staleness signal is essential because stress test results inform real-time decisions.
