---
name: clear-thinking
description: "Use when weighing money, health, learning, or career bets."
version: 1.2.0
author: justEstif
license: MIT
metadata:
  tags: [decision-making, rationality, mental-models, thinking, expected-value]
---

# Clear thinking (decision OS)

## When to Use

The THINKING layer for non-trivial decisions: how to frame, quantify, attack,
and commit to a choice. Domain skills own the domain data and rules
(a finance skill owns money, a health skill owns health,
an experiments skill owns behavior-change protocol) — this skill owns HOW to
decide, and always runs ALONGSIDE the relevant domain skill, never instead of
it. Without a domain skill, pair with whatever owns the person's real
numbers.

Source: "How to Think Clearly" video transcript
(https://www.youtube.com/watch?v=QLLuZbuTIRc).

## Core claims (load-bearing, no reference needed)

- Cognition = attention + working memory (~4 chunks; meaning/chunking is how
  experts hold more) + executive function. The brain is metabolically stingy:
  it prefers habit over decision, guess over calculation — design systems,
  never rely on willpower.
- Willpower is not a reservoir. High self-control = temptation engineered
  away. Any plan step of the form "I'll resist X in the moment" is a hope.
- Friction is proportionate: trivial inconvenience stops most behavior most
  of the time. More of X = remove friction; less of X = add it.
- Defaults: for every daily transition ask "what happens if I do nothing?" A
  do-nothing outcome serving someone else's KPI is a default to change —
  once, clear-headed, pays dividends forever.
- Ulysses contracts: decide today, with today's clarity, to bind tomorrow's
  tired self.
- Written numbers beat precise feelings: a rough written probability is
  concrete and revisable; "feels risky" is neither.

## Routing table — load the reference (and domain skill) for the task

| The decision involves... | Load from this skill | Pair with |
|---|---|---|
| Spending/investing money, a purchase, comp decision | `references/models.md` §EV, §Opportunity cost, §Hourly rate | a finance skill (the person's real numbers) or a deals skill (purchase EV) |
| A health intervention or protocol change | `references/models.md` §Chain law | a health skill (experiment protocol, logged baselines) |
| What to learn/build next; a career bet | `references/models.md` §Power law, §Explore vs exploit, §Local maxima | a jobs or experiments skill |
| A plan that could fail; a big commitment | `references/techniques.md` §Premortem | — |
| Time/cost/scale estimates | `references/models.md` §Planning fallacy, §Fermi | — |
| "Can I trust this number/signal/story?" | `references/models.md` §Map vs territory, §Goodhart, §Bayes | — |
| Knowing-but-not-doing; procrastination | `references/techniques.md` §TAPs, §Resolve cycles | a habit/coaching skill, if one exists |
| Using AI on a decision | `references/techniques.md` §AI anti-sycophancy | — |

## Decision procedure (medium freedom — adapt to the ask)

1. **Frame.** What is actually being decided? What does "no" look like —
   name the specific next-best alternative being declined (opportunity cost).
2. **Ground.** Pull the real numbers from the domain skill FIRST (budget
   pull, wearable trend, logged rates) — never decide from vibes or
   memory.
3. **Quantify.** EV, odds, or Fermi — decompose, estimate rough, multiply,
   and WRITE IT DOWN. Rough-and-written beats precise-and-unspoken.
4. **Attack.** Premortem the plan; red-team the idea (AI attacks, never
   validates — see `references/techniques.md` §AI anti-sycophancy).
5. **Stress the estimate.** Multiply by the planning-fallacy multiplier;
   quote the multiplied number externally, keep tight internal deadlines.
6. **Commit in the decider's own words.** The human writes the final
   decision and reasoning themselves (consequences are theirs;
   rationalization risk is real). Pre-register the checkpoint, then
   Ulysses-contract the implementation: TAPs, defaults, friction — never
   in-the-moment resisting.

## Handoff rules (how this interlocks with domain skills)

- This skill NEVER restates a domain rule — if a rule lives in a domain
  skill (finance, health, experiments, jobs), cite it and defer;
  duplication here will drift from the source of truth.
- Domain skills route UP here for decision frameworks (their When-to-Use
  sections point back); this skill routes DOWN there for data and domain
  guardrails.
- The domain skill's hard guardrails always win in its domain (e.g. a
  health skill's advisor-not-doctor rule, a finance skill's real-numbers
  rule).

## Pitfalls

- Don't fake precision — the written number is a commitment device, not a
  forecast.
- Power-law logic is for CHOOSING AMONG outcomes/systems; chain-law logic is
  for IMPROVING ONE process. Swapping them is the classic misfire.
- An unmultiplied estimate is a fantasy — inside-view plans are best-case
  scenarios.
- Don't stack explorations: one track; everything else parks with a
  checkpoint payoff date.
- If a TAP keeps failing, the trigger was bad — replace the trigger, never
  blame resolve.
