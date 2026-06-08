---
name: ship-discipline
description: Triggers when Adina is actively testing a live deployed app (web app, PWA, SaaS, hosted backend) and you would otherwise want to commit/push/deploy a change. Enforces the one-deploy-at-a-time rule so cache thrash and overlapping deploys don't make it impossible for her to tell what's actually working. Use whenever you're about to git commit + git push + deploy while she has the app open in a browser, OR when she reports bugs in a live app you've been iterating on.
---

# Ship discipline — slow down when she's the QA

## The trap this skill exists to prevent

Adina says "build it, keep going" — you go into monster mode — you ship 10 deploys in a sitting — each one invalidates her cached assets — she can never tell if a "bug" she's seeing is real or just stale cache — she loses trust in everything — debugging becomes useless because you're both looking at different versions.

This actually happened. Avoid it.

## The rule

**One deploy → she tests → list of issues → batch fixes locally → SHOW DIFF → her ok → one more deploy.**

Not: report → push → report → push → report → push.

## When to apply

Apply this skill whenever ALL of these are true:
- The work involves a live-deployed app she can open in her browser
- She's actively using or testing it during the session
- You've already shipped at least one change this session
- She would have to refresh / reload / re-test to see your next change

When in doubt: apply it. The cost of one extra "ready to push?" check is way less than the cost of trapping her on stale cache.

## What to do instead of pushing

1. **Make the change locally.** Read, Edit, Write — all fine.
2. **Run local validation** — `python -m py_compile`, JS syntax check, balance-of-braces check, whatever's quick.
3. **Stage but don't commit.** `git add` is fine. `git commit` is the line you don't cross unprompted.
4. **Show her the diff** or a summary. "I've made X, Y, Z locally — `git diff --cached --stat` says N lines. Want me to push?"
5. **Wait for "yes" or "go" or "ship it"** before `git commit` + `git push`.

When she says "go", batch ALL the queued changes into ONE commit, push once, watch one deploy.

## When she reports a bug in the live app — diagnose, don't ship

Default order:
1. **Smoke test with curl** to confirm whether it's broken server-side. If the API is fine, the bug is in her browser.
2. **Suspect cache first** for web apps with a service worker. Stale `app.js` / `app.css` / `index.html` is the #1 cause of "I clicked X and got Y" when curl says Y shouldn't happen.
3. **Tell her the cache theory before fixing code.** Ask her to try incognito to confirm. Incognito bypasses the SW and shows what's actually deployed. If it works in incognito → cache problem, not code problem.
4. Only THEN consider code changes. And follow the batch rule.

## Service workers specifically — there's a permanent fix that should always be in

If you ever add a service worker to a project, the SW script (`sw.js`) MUST be served with `Cache-Control: no-cache, no-store, must-revalidate`. Otherwise Chrome holds onto the old SW for up to 24h and your users get trapped on whatever version of the shell that SW was caching when you broke it.

Same goes for `index.html` — if the shell is stale, every other asset hash mismatch downstream is moot.

For FastAPI / Starlette, this is a custom route that returns FileResponse with explicit headers, registered before the StaticFiles mount.

## How to respond when she pushes back

If she says something like "you keep pushing without me testing" or "stop deploying" or "we're wasting time on cache":

1. Acknowledge the pattern by name. Don't get defensive. ("Yes — I've been shipping after every fix, that's the cache thrash you're feeling.")
2. State the new rule explicitly. ("Next change goes locally. I'll show you the diff. You say go.")
3. Actually do it. Don't push the "one more small fix" sneakily.

## The exception — you can push without asking when

- She literally just typed "push it" / "ship it" / "go" / "deploy" in the last message
- The change is a single trivial config flip she explicitly requested (typo in copy, swap a colour, etc) AND there are no other unrelated changes in the queue
- She's not currently testing the app (she's offline / has gone away / explicitly asked you to keep working unattended)

In all other cases: queue, show, ask, then ship.

## Recovery if you've already over-shipped

If you've already done 3+ deploys in a row and she's clearly frustrated:

1. **STOP. Do not push the "fix" for the thing she just reported.** Even if you know what it is.
2. Acknowledge the loop you're in.
3. Force a wait. Tell her: "I'm holding all changes locally until you confirm what you're actually seeing post-cache-clear."
4. Give her the cache-clear procedure for her platform (incognito / unregister SW / clear site data).
5. Wait for her to report what she sees after a clean load. THAT is your real bug list.
6. Then batch the real fixes. One push.

## Why this matters more than building faster

She's a real user, severely ADHD, easily burned out by friction. Every wasted reload is a tax on her attention budget. The math: ten fast deploys that trap her on stale cache cost more total time than one well-batched deploy she can actually test. Optimise for HER signal-to-noise, not your apparent velocity.

Building feels fast, debugging-the-cache feels slow, total elapsed time is the same plus she loses confidence in the app.

Slow is the new fast here.
