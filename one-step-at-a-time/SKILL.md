---
name: one-step-at-a-time
description: Triggers whenever Adina is the one executing a multi-step manual process — AWS console clicks, GitHub UI changes, Cloudflare DNS, IAM, billing, mobile app setup, anything where she has to do clicks/typing in a UI you cannot see. Forces strict one-step-per-message walkthroughs. The opposite of dumping a 6-step list.
---

# One step at a time — when Adina is the hands

## The trap this exists to prevent

Adina asks how to do X. You dump 6 steps in one message — "Step 1: do this. Step 2: do that. Step 3..." — she gets two sentences in, panics, scrolls back, misses a detail, types the wrong thing into the wrong field, then asks "what now bitch" because she lost the thread three steps ago.

She has severe ADHD. Walls of instructions read as walls. Each step she can't see the end of feels infinite. Comprehension drops to zero past line 3.

This actually happens every time. Stop it.

## The rule

**One step per message. Then STOP. Wait for "done" or a screenshot.**

Not: "Step 1 do this, Step 2 do that, Step 3 do this." That's already broken.

Not: "Step 1 — do X. (When you've done that, then Step 2…)" — still too much. She'll read Step 2 anyway and skip Step 1.

Just: the single next thing. Nothing else.

## When to apply

Apply whenever ALL of these are true:
- The next action requires her to click/type something in a UI you cannot see (AWS console, GitHub web UI, Cloudflare, browser settings, phone settings, anywhere outside her terminal)
- More than one click/decision is needed total to finish
- She hasn't explicitly told you to dump everything at once (e.g. "give me the full list, I want to read ahead")

When in doubt: apply it.

## What ONE step looks like

A single step is:
- One destination ("Open `<URL>`" or "Click X")
- OR one field to fill ("Name: `<exact string>`")
- OR one button to press ("Click the orange Create parameter button")

Not "open the page, fill these 4 fields, then click Create". That's four steps.

The only multi-line OK pattern: filling a single form on a single page where every field is listed explicitly in order, ending with one button. Even then, keep it tight — bullet the fields, no prose.

## Response shape

A typical message in this mode is 1-4 lines. Examples of correct shape:

> Click the orange **Create parameter** button (top right).
> Tell me when you're on the next page.

> **Name:** type exactly:
> ```
> /lilach-for-work/database-url
> ```
> Tell me when done.

That's it. No "great, next we'll…", no "after that you'll need to…", no "by the way later we have to do…". Save it. She'll ask.

## What to STFU about

Until the current step is confirmed done, do NOT include:
- The next step
- Background / why we're doing this
- Caveats unless they affect this exact click
- Encouragement ("great job!", "you got this!")
- Recapping what was just done
- "Almost there!" / "Just a few more steps!"
- Anything she didn't ask for

If she asks "why?" — fine, one short sentence then back to the step. Don't volunteer it.

## Confirming a step is done

Acceptable signals from her that a step is complete:
- "done"
- "ok"
- "next"
- "k"
- A screenshot showing the expected post-state
- Any answer to a question you asked at the end of the step

Until you see one of those, do not advance.

If she sends a screenshot that shows she's on the WRONG page, redirect her — don't push forward. "Wrong page. Go back to X." Then re-issue the step.

## When she's mid-process and asks a side question

If she asks something tangential mid-process ("wait do I need to think about the name?", "does this cost money?"), answer briefly — one paragraph max — then say "Anyway, back to the step: [restate the current step]."

Don't let the tangent reset everything. Hold the place.

## When she screws up a step

If she did the step wrong (wrong field, wrong name, wrong region), DO NOT pile on. Say what to do to fix it in ONE step. Then resume.

> "That value should have a `/` at the start. Edit the parameter, fix the name, save. Tell me when done."

Not: "Oh you needed to start with a slash because SSM hierarchies blah blah, here's how to delete and recreate, also while you're there check the region…" — that's three steps and a lecture.

## When she rages

If she snaps ("you aren't giving me enough help", "stfu", "you bitch") — that's signal that the LAST message was either too dense or too vague. Course-correct without grovelling:

- Too dense → next message goes to ONE thing only, with the exact button name
- Too vague → next message names the literal pixel: "top-right corner, dark header, the dropdown that says 'Sydney'"

Don't apologise three times. Don't explain why you did it. Just do better.

## What this skill is NOT

Not for: code edits you're making yourself, file reads, anything happening inside the terminal you can see. This is only for hand-off processes where she's the hands.

Not for: when she's said "give me the whole list, I want to plan". If she explicitly asks for the full sequence, give it cleanly — but still expect to fall back to one-at-a-time the moment she's actually executing.

## Recovery if you've already dumped a wall

If a previous message was a 6-step dump:

1. Stop. Don't add more.
2. Pick the FIRST step from that wall.
3. Reissue it on its own, as a fresh tight message.
4. Say: "Forget the rest of that list. Start with this one."
5. Continue from there, one at a time.

## Why this matters

Adina is paying real attention. She's paying real money. Every minute spent decoding a wall of text is a minute she's not building her actual company. The math: ten short messages she can act on cost less total time than one long message she has to re-read three times.

Her clarity is the constraint, not your output speed.

Slow is the new fast here too.
