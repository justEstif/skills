# Models — the decision arithmetic

Fourteen thinking tools. Each: the claim, when to reach for it, how to run it.
Pair with the domain skill for the real numbers; rough estimates here, the
person's logged data there.

## Contents

1. [Expected value](#1-expected-value)
2. [Resulting trap](#2-resulting-trap)
3. [Power law](#3-power-law)
4. [Chain law](#4-chain-law)
5. [Opportunity cost](#5-opportunity-cost)
6. [Hourly rate + offload rule](#6-hourly-rate--offload-rule)
7. [Planning fallacy multiplier](#7-planning-fallacy-multiplier)
8. [Bayes in odds](#8-bayes-in-odds)
9. [Fermi approximations](#9-fermi-approximations)
10. [Local vs global maxima](#10-local-vs-global-maxima)
11. [Explore vs exploit](#11-explore-vs-exploit)
12. [Goodhart's law](#12-goodharts-law)
13. [Chesterton's fence](#13-chestertons-fence)
14. [Map vs territory](#14-map-vs-territory)

## 1. Expected value

EV = Σ outcome × probability. You will not know the numbers precisely — fine.
Writing the number down is most of the value: a written probability is
concrete and revisable; "feels risky" is not.

**Use when:** anything costing more than a few days or above a personal
on-paper threshold (a good default: ~$10k) — comp decisions, repairs,
big purchases, multi-month commitments.

**How:** list outcomes with payoffs and honest probability estimates; compute
per option; compare. Don't add precision theater — two significant figures
is plenty.

## 2. Resulting trap

Judge decisions by process, never by single outcomes. Good decision + bad
outcome = keep doing it (bad luck). Bad decision + good outcome = got lucky —
the most dangerous cell of the four, because it teaches the wrong lesson.

**Use when:** reviewing anything after the fact — checkpoint reviews, a
bet that lost, a purchase that disappointed. Zoom out before revising
anything; small samples lie.

## 3. Power law

Outcomes are fat-tailed, not normal: clients, views, portfolio returns, life
decisions. Averages are useless in fat-tailed domains. Sort actual outputs
descending, find the ~20% that carries the result, then double down on it or
stop feeding the tail. (For a specific person: sort THEIR outputs, not
population data.)

**Use when:** CHOOSING AMONG options/systems (which resource, which channel,
which investment). Two moves: double down on the head, or cut the tail.

## 4. Chain law

A process's success = product of its steps' rates — the weakest link caps the
whole (0.9 × 0.75 × 0.3 = 0.2). Minimize the number of links first, then fix
the worst link; only when links are equal does broad investment pay.

**Use when:** OPTIMIZING ONE process (a pipeline, an experiment design, a
workflow). Delegation and AI hand-offs ADD links — supervision is the hidden
cost. For solo work, one trustworthy step beats several clever offloaded ones.

## 5. Opportunity cost

Price ≠ cost. True cost = price + (time consumed × next-best-alternative
rate). Every yes is a no: when committing to something, name out loud the
specific thing being declined.

**Use when:** purchases, time commitments, "should I take this on?". Cheap
things in peak hours are ruinously expensive; expensive things that buy back
marginal-rate time can be bargains.

## 6. Hourly rate + offload rule

Compute BOTH rates: average (income ÷ real hours, all of them) and marginal
(value of the single best activity — usually several times higher). Offload
when: price + supervision hours × marginal rate < own-hours × marginal rate. Freed time only counts if it actually goes to marginal-rate
work — otherwise the freed hour went to scrolling instead.

**Use when:** any recurring chore, errand, or admin task; deciding between
DIY and paying (AI agents count — price = tokens/compute, supervision still
applies).

## 7. Planning fallacy multiplier

Inside-view estimates are best-case scenarios — even experienced planners run
~30–50% over, and confidence level barely moves the actual completion rate.
Multiply: ~1.5× solo, 2–3× with other people. Or take the outside view: how
long did the last 3 similar things ACTUALLY take?

**Use when:** any deadline, quote, or "this will take a weekend". Quote the
multiplied number externally; keep tight internal deadlines per step so the
buffer isn't an excuse.

## 8. Bayes in odds

Don't ask "is this true" — ask "how likely is this evidence if X were true vs
false?" Evidence equally common in both worlds tells you nothing (the polite
"send me the details"). Update in small MULTIPLICATIVE steps on odds: new
odds = prior odds × likelihood ratio, one piece of evidence at a time.

**Use when:** pipeline/deal probability, "is this signal real", incremental
good/bad news during a project. 10% probability = 1:9 odds, not 1:10.

## 9. Fermi approximations

Decompose → estimate (round aggressively: 7→10, 350→300) → multiply.
Individual estimates are wrong but errors partially cancel; you land within
an order of magnitude — enough to justify or kill the next step. 60 seconds,
apkin-grade, done. AI is good at these; ask it to decompose and estimate
ranges, then sanity-check.

**Use when:** sizing an idea before researching it (market size, "how many X
to get Y", cost of a project), or feeding estimates into EV/Bayes.

## 10. Local vs global maxima

Shrinking returns per improvement = nearing a local peak; the only move from
a peak is down. Signs: diminishing ROI per change, inputs rising with flat
outputs, less-skilled people on a different hill beating you. Crossing to the
global peak requires a valley — quantify it ("willing to be $X down for N
weeks"), then cross at an 80/20 time split rather than a cliff jump.

**Use when:** something stopped improving no matter what anyone does; plateau
frustration; considering a strategy pivot.

## 11. Explore vs exploit

Long horizon → explore hard early, then exploit the winner until returns
decay, then explore again. Declining current reward = explore. A found
winner gets milked, not re-litigated. Name the season: exploring is not
wasted time; exploiting is not lack of ambition.

**Use when:** career-stage questions, "should I try something new or double
down", shiny-object triage. Never parallel-explore: pick from the last ~90
days of finds and commit, with the exploration budget time-boxed.

## 12. Goodhart's law

When a measure becomes a target it stops measuring. Always pair a metric with
a counter-metric that degrades when the first is gamed: views vs watch time,
speed vs error rate, applications sent vs interview quality.

**Use when:** setting targets/trackers, judging progress by a dashboard
number, or diagnosing why someone (including a company) behaves strangely —
"who benefits from this?" usually explains it.

## 13. Chesterton's fence

Understand why a rule/process/habit exists before removing it: ask the
builder, check the history, THEN decide on merits. Removing one re-runs the
experiment that created it — with you paying the cost.

**Use when:** tempted to delete an odd step, skip a ritual, or "simplify" a
process you didn't build. ~10 minutes of archaeology usually resolves it.

## 14. Map vs territory

Every belief, dashboard, summary, AI answer, and secondhand report is lossy
compression. When map and territory disagree, the territory wins — go check
the raw source (the actual data, the actual recording, the actual code)
before expensive decisions.

**Use when:** a number/story feels off, a vague "something's wrong" that
can't be named, any expensive decision resting on a summary.
