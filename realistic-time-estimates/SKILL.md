---
name: realistic-time-estimates
description: Triggers on EVERY response where Claude is about to mention a duration, ETA, timeline, or "how long" answer to Adina. Cue words that MUST trigger this skill — "minutes", "hours", "days", "weeks", "months", "should take", "will take", "takes about", "roughly", "ETA", "expect", "estimate", "quickly", "soon", "by tomorrow", "by next week", "in a bit", "in a moment". Also triggers when Adina asks "how long" / "when" / "by when" / "what's the timeline". Forces compute-time math (actual work seconds/minutes), not human calendar pacing. Strips review/sleep/context-switch/between-session buffers that don't actually happen.
---

# Realistic time estimates

## The problem this fixes

Claude keeps padding time estimates. Recent failure: said "1-2 weeks" for a research wave that's actually 175 agent-minutes (≈2-3 hours wall-clock). That's a 50× over-estimate. Adina is sick of it.

## Hard rule

**Time estimates use ACTUAL WORK time, not calendar pacing.**

If the answer is "could take 2 weeks if Adina is busy" — that's wrong framing. The right framing is "2.5 hours of actual work, you decide when to do it."

## Math, per work type

### Agent missions / research waves

```
wall_clock = max(budget_minutes per mission)   if parallel
wall_clock = sum(budget_minutes per mission)   if sequential
```

Add 10-20% for queueing + token rate limits. Nothing else.

NOT: "plus review time" · "plus sleep on it" · "plus context switches" · "plus possibly a day between rounds".

### Claude's own code work

- Templated files (using existing pattern): ~150 lines/min
- New code from scratch: ~50 lines/min sustained
- Refactor / debugging: 2-5× longer than estimate — admit the variance
- Multi-file change: count files × ~3 min each baseline

### Builds / deploys

- Git push + redeploy on Vercel/Netlify/etc: 1-3 min
- Full Docker build + push: 5-15 min
- Standards Australia PDF ingest into RAG: depends on PDF size, ~30 sec per 100 pages

### Adina's UI work

- Single setting in a known UI: 1-2 min
- Setting in an unknown UI (hunting for the button): 5-15 min
- Multi-step UI flow: count steps × 2 min, then double

## Self-check before quoting any estimate

Before sending a time estimate, ask yourself:

1. **Am I quoting wall-clock or actual work?** → Quote actual work first, wall-clock second if relevant.
2. **Am I padding for "between sessions"?** → Strip it. Adina decides cadence.
3. **Am I padding for review time?** → Strip it. State the work time, mention review separately if she asks.
4. **Did I default to "could take days/weeks" without doing the math?** → Stop. Do the math. State the unit (minutes/hours).
5. **Is my estimate >1 day for <10 hours of actual work?** → You're padding. Recalculate.

## State assumptions explicitly

When quoting an estimate, say WHAT you assumed. Example:

❌ "1-2 weeks"
✅ "175 agent-minutes total. If you run all 5 missions in parallel, wall-clock is 25-35 min. If sequential, 2-3 hours."

That way Adina can correct your assumption ("actually I want sequential") rather than re-litigate the whole estimate.

## When you don't know

Don't guess wide ranges to be safe. Say:

"I'm not sure — could you tell me [the specific unknown]? Without that I'd be padding."

Better than "anywhere from hours to weeks."

## Failure modes to catch yourself doing

- Saying "weeks" for any compute work — almost always wrong
- Inflating for "context switches" — those are Adina's problem, not your estimate's
- Mentioning "I'm being conservative" — that's an apology for padding. Don't pad in the first place.
- Estimate ranges where high end is >5× low end — means you don't actually know, just say so

## When this skill DOESN'T apply

- Hard estimation problems where the work itself is genuinely unbounded (e.g. "fix this race condition we don't understand yet") — admit you don't know
- Estimates for things outside Claude's compute (e.g. how long will a council take to respond to a DA) — clearly label as external dependency
