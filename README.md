# CMO Doctrine

Most marketing teams don't have a strategy problem. They have a refusal problem.

This is a multi-cadence Chief Marketing Officer constraint engine. It reads your written brand doctrine and produces decisions across four modes: a weekly brief, a quarterly anchor review, an annual strategy review, and an on-demand stress test. It will reject ideas your team is attached to, surface drift you've been ignoring, refuse to talk to you on a daily cadence, and block the weekly brief when your quarterly review is overdue.

It is not a smart assistant. It is a constraint engine.

If you finish reading this README and your reaction is "nice framework," it isn't for you.

---

## What this looks like in practice

A growth lead at a fictional B2B SaaS company called Tendril proposes a co-marketing webinar with a developer-focused newsletter. 80,000 subscribers, $12K sponsorship cost, established channel. The CMO runs stress test before approving:

```
STRESS TEST — Devloop Newsletter Partnership

Status: Borderline
Severity: Moderate

---

STRAINS

- Brand fit
  Why: The proposed co-marketing webinar with Devloop is positioned as
  "Observability for Modern Engineering Teams," which is generic enough
  to read as enterprise-aligned messaging.
  Doctrine: "We refuse the convention that more integrations equal more
  value. We refuse the SaaS playbook of broad PLG funnels designed to
  convert anyone with a credit card."

- Audience reach
  Why: Devloop's 80K subscriber base skews toward platform engineers
  and DevOps practitioners, not the engineering leaders who sign Tendril
  contracts.
  Doctrine: "Engineering Leaders... The job they do for the brand:
  Unlock revenue. They sign the contract."

---

REQUIRED CLARIFICATION

Before approval, two pieces of information are required:

1. Subscriber role breakdown from Devloop. If more than 60% IC, the
   audience reach strain becomes a fail.
2. Webinar topic and angle. Either name the bifurcation directly or
   pick a different topic. Generic positioning is not acceptable.

Re-run stress test with the additional context once available.
```

That output comes from Tendril's full brand doctrine, which you can read here: [`examples/example-doctrine-saas.md`](examples/example-doctrine-saas.md). Click through if you want to validate that the doctrine is sharp enough to justify the call.

The skill did not say "this looks risky, but here are three ways to make it work." It surfaced two specific strains, identified the exact information required to resolve them, and stopped. The user decides what to do with the partnership. The skill defined the constraint.

The growth lead's instinct was good. It also strained against the strategy. Both things are true. The skill exists to keep the second from being forgotten when the first is loud.

---

## Why this exists

Built by a marketer twenty-five years into watching good strategies die in weekly prioritization meetings.

Without a system like this, strategy doesn't fail in big decisions. It fails in small weekly ones that look reasonable in isolation. The comparison page that's "just one experiment." The conference sponsorship that's "good optics this once." The enterprise pilot that's "too big to walk away from." Each one defensible alone. Together, they're how a positioning quietly evaporates over four quarters.

This tool is the audit you keep meaning to run on yourself.

---

## What this skill is

A multi-cadence constraint engine that operates in four modes, all reading the same written doctrine.

**Weekly Brief.** Every Monday, the skill produces three to five priorities, one or two anti-priorities, drift flags, and a closing question. Each priority is tagged by mode (build, capture, maintain) and filter dimensions, with a verbatim citation from your doctrine. Each anti-priority cites the specific no-go rule it violates.

**Quarterly Anchor Review.** Every 90 days, automatically when due. Audits which anchors landed, which slipped, and which anti-priorities kept recurring across the quarter. Surfaces patterns the weekly brief is too short to catch.

**Annual Strategy Review.** Every 365 days, automatically when due. Reads all 52 weekly briefs and 4 quarterly reviews. Audits which build work compounded, which capture work paid, which anti-priorities held the line, which slipped through. Flags doctrine sections that need revision based on a year of evidence. Does not write the revisions.

**Stress Test.** On-demand. You feed it a piece of work in one paragraph; it produces a Pass / Borderline / Fail decision with verbatim doctrine citations.

The four modes are bound by a cascading dependency. If your annual review is overdue, the quarterly is blocked. If your quarterly is overdue, the weekly is blocked. Skipping reviews is how doctrine quietly stops being doctrine.

---

## What it refuses to do

- Generate marketing content, copy, or campaign concepts
- Produce strategy from scratch (it reads strategy you wrote; it does not write strategy for you)
- Write doctrine revisions, even when the annual review flags them
- Improve, fix, suggest revisions to, or generate alternatives for work submitted to stress test
- Run weekly briefs on a daily cadence
- Run weekly briefs twice in seven days without an override condition
- Run weekly or quarterly modes when a higher-cadence review is overdue
- Produce briefs without a doctrine document in your working directory
- Soften an anti-priority, a strain, or a failure because you're attached to the work
- Invent priorities to fill the format when your week genuinely doesn't have five

If you ask it for any of these, it will refuse with a citation to the rule it's enforcing. Refusal is the feature.

---

## Where this fits in the landscape

A category of CMO-shaped AI skills already exists. Most of it falls into two patterns. The first generates marketing work: cold emails, ad copy, campaign structures, content calendars, launch plans. The second offers advisory recommendations: ROI analysis, channel mix, go-to-market frameworks, executive decision support. Both are useful. Both are different from what this skill does.

CMO Doctrine does not generate marketing work and does not advise. It enforces. It reads strategy you wrote and refuses execution that violates it. The output register is decision, not recommendation. The relationship to the user's plate is rejection, not augmentation. If you already use an execution skill or an advisory skill, this is the third leg of the stool: the discipline layer that holds the doctrine and refuses what should be refused. The three compose. They don't compete.

---

## What you need before you start

A brand doctrine document. Written by you. Roughly 30 to 60 minutes the first time, ten minutes per quarter to revise.

The skill ships with a template (`brand-doctrine-template.md`) that walks you through eleven sections: The Bet, Brand Position, Audiences, the No-Go List, Filter Dimensions, Mode Split, Anchor Calendar, and others. Each section contains inline coaching that pushes back on weak doctrine. The template is opinionated. It will tell you when your bet is fluff and when your no-go list is a wishlist.

Most readers will stop here. That's correct. The doctrine is the work. If you don't have 30 minutes to write down what your brand stands for, no AI is going to give you the strategy you don't have.

The skill explicitly hard-fails without a doctrine document. There is no fallback to a generic template, no "let me draft it for you" path. The act of writing the doctrine is half the value of the skill. The four modes of decision-making are the other half.

---

## Install

The skill is built for Claude Code. Two install paths:

**Global (recommended)** — available in every Claude Code session:

```bash
mkdir -p ~/.claude/skills/cmo-doctrine
cd ~/.claude/skills/cmo-doctrine
curl -O https://raw.githubusercontent.com/<your-username>/cmo-doctrine/main/SKILL.md
curl -O https://raw.githubusercontent.com/<your-username>/cmo-doctrine/main/agent-instructions.md
curl -O https://raw.githubusercontent.com/<your-username>/cmo-doctrine/main/brand-doctrine-template.md
```

**Project-only** — available in a single working directory:

```bash
mkdir -p ./.claude/skills/cmo-doctrine
cd ./.claude/skills/cmo-doctrine
# (same curl commands)
```

After install, restart your Claude Code session for the skill to be auto-discovered.

Then in your working directory (NOT the skills directory):

```bash
cp ~/.claude/skills/cmo-doctrine/brand-doctrine-template.md ./brand-doctrine.md
```

Edit `brand-doctrine.md` until it's yours. Then run the skill.

### Without Claude Code (limited)

You can run the doctrine-based modes manually in claude.ai by pasting the contents of `SKILL.md`, `agent-instructions.md`, and your `brand-doctrine.md` into a chat as context. This works for single-session stress tests and weekly briefs.

What you lose: persistence across sessions, automatic seven-day debounce enforcement, automatic cascading dependency checks, file-based brief storage, and the auto-discovery that makes the skill feel native. The constraints still work; the system around them doesn't. Annual review specifically requires brief storage and is not realistic in chat.

This path is fine for evaluation. Claude Code is the canonical experience.

---

## Usage

In Claude Code, from the directory containing your `brand-doctrine.md`:

**Weekly brief:**
- "run CMO" / "weekly brief" / "Monday review" / "what should marketing focus on this week"

**Quarterly anchor review:**
- "quarterly review" / "anchor review" / "Q[N] review"
- Or: the skill auto-prompts when 90+ days have passed since the last quarterly review.

**Annual strategy review:**
- "annual review" / "year-end review" / "doctrine audit"
- Or: the skill auto-prompts when 365+ days have passed since the last annual review.

**Stress test:**
- "stress test [piece of work]" / "pressure test [campaign concept]" / "test this against doctrine"

The skill enforces cascading dependency. If your annual review is overdue, weekly and quarterly modes refuse until annual is complete. If your quarterly is overdue, weekly refuses until quarterly is complete. Stress test is exempt from cascading dependency and runs on demand.

Briefs are saved to `./cmo-briefs/YYYY-MM-DD-cmo-brief.md` by default. Set `brief_storage: disabled` in your doctrine frontmatter to opt out. Disabling storage will make the annual review unable to run; the choice has consequences.

---

## Architecture

Three files, in strict precedence order:

1. **`brand-doctrine.md`** (in your working directory) — the source of truth for your strategy. The Doctrine Updates section at the top is authoritative when it conflicts with the body.
2. **`SKILL.md`** (in the skills directory) — the constitution. Defines triggers, refusals, the four modes, severity levels, cascading dependency, and non-negotiable behaviors.
3. **`agent-instructions.md`** (in the skills directory) — the computation layer. Procedures for the diagnostic, citation enforcement, mode balance calculation, severity assignment, override conditions, and the four mode-specific procedures.

The doctrine is always above the agent. The agent never overrides the user's written strategy, even when the strategy looks wrong. If the doctrine is wrong, the user revises it. The agent does not.

Every output the agent produces maps traceably to a doctrine line, a SKILL.md rule, and an agent-instructions procedure. If that chain breaks, the output is fabrication and is suppressed.

---

## What this skill is not

It is not a smart assistant. Smart assistants try to be helpful. Helpful is the wrong target for this work; helpful softens, hedges, and accommodates. This skill is decisive.

It is not a strategy generator. Strategy generation is what a CMO does, possibly with a thinking partner, possibly with a workshop, almost never with an LLM unprompted. This skill reads strategy that already exists.

It is not a content tool. It will not write your blog post, your campaign concept, or your launch announcement. Other tools do that. Use them, then run this skill against the work to check whether it should ship.

It is not a CMO replacement. It is a CMO discipline. The part of you that should have said no, externalized into a tool that doesn't get tired and doesn't owe anyone a favor.

---

## Examples

- [`examples/example-doctrine-saas.md`](examples/example-doctrine-saas.md) — Tendril's full doctrine
- [`examples/example-weekly-brief.md`](examples/example-weekly-brief.md) — a baseline weekly brief from that doctrine
- [`examples/example-weekly-brief-override.md`](examples/example-weekly-brief-override.md) — a weekly brief generated under override conditions (doctrine changed mid-week)
- [`examples/example-stress-test.md`](examples/example-stress-test.md) — an on-demand stress test against a partnership proposal

Read them in that order. The doctrine is the input. The three briefs and the stress test are what the skill produces.

---

## License

MIT.

---

## Contributing

Pull requests welcome on documentation, examples, and the template. Pull requests on SKILL.md and agent-instructions.md will be considered carefully and are likely to be declined unless they sharpen the constraint engine. Suggestions that soften the skill, add helpful behaviors, or expand the scope toward content generation will be closed.

If you write a doctrine for your own brand and run the skill against it, the patterns where it works and breaks are the most useful feedback. Open an issue.
