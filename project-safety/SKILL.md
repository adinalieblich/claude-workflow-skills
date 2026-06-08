---
name: project-safety
description: Triggers any time Adina starts a new project, OR an existing project is being worked on without proper backup/recovery scaffolding in place. Codifies: how to set up a repo, how to mirror to the cloud, how often to commit + push, what files every project needs for session-recovery safety, what user context every project should preserve, and what to do if a chat dies and never comes back. Run this skill PROACTIVELY on first session of any new project, OR retroactively when you notice a project doesn't have STATUS.md / LICENSE / docs/ / .gitignore.
---

# Project safety — building for recovery

## Why this exists

Adina has severe ADHD. She loses chats. PCs break. AI sessions die. The work needs to survive all of that.

If this chat dies tomorrow and Adina opens a brand-new conversation, can the next agent (or future-Adina) pick up exactly where we left off? If the answer is "no," we haven't done our job. Every project must be built so that recovery is automatic.

## Core principles

1. **GitHub is canonical.** Local PC is a working copy, not the source of truth.
2. **Document as you decide.** ADRs go in immediately, not "later."
3. **STATUS.md is the lifeline.** First thing future-anyone reads. Updated at every session end.
4. **User context lives WITH the project.** Brand, style, rules, ADHD considerations — preserved in the project repo, not just in memory.
5. **Commit + push at natural breakpoints.** Not at session end (which might never happen — Claude could crash mid-thought).

## Required files for every project repo

Every project must have at minimum:

```
project-root/
├── README.md           — what is this, one-page pitch + index
├── STATUS.md           — current state of play (MANDATORY)
├── LICENSE             — IP protection (proprietary by default for Adina's work)
├── .gitignore          — never commit secrets, never commit DBs, never commit .env
├── CONFIDENTIALITY.md  — for any commercial work
└── docs/
    ├── README.md       — what's in the docs folder
    └── decisions/      — ADRs (one per non-obvious decision)
        └── README.md   — index of ADRs
```

For software projects, also:
```
project-root/
├── ROADMAP.md          — phases / what ships when
├── PHASE-ACCEPTANCE.md — definition of done per phase (for Adina to QA against)
└── docs/
    ├── ARCHITECTURE.md — stack, design decisions
    └── PRODUCT.md      — thesis, what we're building
```

## STATUS.md is sacred

This file is the recovery doc. If everything else is lost, this one tells you where things are.

It must contain:

1. **Last-updated date** (top of file)
2. **One-line TL;DR** of current state
3. **What's done** (checked items)
4. **What's in progress** (item being worked on right now)
5. **What's next** (next 1-3 items)
6. **Where the assets live** (table: asset · location · state)
7. **Open questions** (decisions waiting on Adina)
8. **Rules of engagement** (link to relevant skills, brand guide, style preferences)

Update it:
- At the end of every working session
- Whenever a meaningful state change happens (new feature shipped, decision made, scope changed)
- Always commit + push the STATUS.md change immediately

## User context that travels with every project

Every project repo should include or reference:

1. **Adina's standing context** — severe ADHD, civil engineer, Australian, Perth (UTC+8), uses Lavender brand
2. **Communication preferences** — workshop more, don't yes-man, be honest about uncertainty, slow is the new fast, ship-discipline applies
3. **Brand assets** — Lavender CSS tokens (or link to where they're maintained)
4. **Skills loaded** — ship-discipline, project-safety (this one), plus any project-specific skills

Where this lives:
- In `STATUS.md` under a "Rules of engagement" section, OR
- As `docs/CONTEXT.md`, OR
- For projects that use Claude CLI: in the project's `CLAUDE.md`

The point: a new agent reading the project for the first time gets calibrated immediately.

## Initial setup procedure (new project)

When Adina says "let's start a new project called X":

```
1. Create local directory
   mkdir C:/X
   cd C:/X

2. Initialize git
   git init

3. Create the required files (see above) with placeholder content

4. Create .gitignore appropriate to the stack
   (always include: .env, *.sqlite, *.db, node_modules/, __pycache__/, .venv/, *.log)

5. Create LICENSE with all-rights-reserved language
   (template available; never use MIT/Apache for commercial work without explicit decision)

6. Create initial STATUS.md
   (covers: project name, what it is in one line, this is day 1, nothing built yet)

7. First commit
   git add .
   git commit -m "Initial: project scaffolding"

8. Create GitHub repo (PRIVATE by default)
   gh repo create lilach-X --private --source=. --push

9. Verify push succeeded
   gh repo view --json url,visibility,defaultBranchRef

10. Set default branch to main (if it was created as master)
    git branch -m master main
    git push origin main
    gh repo edit OWNER/lilach-X --default-branch main

11. Confirm with Adina that the URL works
```

## Commit + push frequency rules

The cardinal rule: **don't go more than ~30 minutes of work without a commit + push.**

Specific triggers that must commit + push:

- Any meaningful decision made (ADR added, choice locked in)
- Any new file created in a docs/ folder
- Any feature complete (functional in v1 of the project)
- End of any session ("we're stopping for now")
- Before any risky operation (refactor, schema change, major edit)
- Whenever STATUS.md is updated

For coding work specifically:
- After ship-discipline batch is approved by user → ONE commit + push (per the ship-discipline skill, never auto-push without user's go)

For design / docs / planning work:
- Commit + push more freely (no deploy implications)
- Still batch related changes into one commit for readability

## Recovery procedure (if a chat dies / PC crashes / agent forgets)

For Adina (or future agent):

```
1. Find the project's GitHub URL (it's in adinalieblich's repo list)

2. Clone fresh (or pull latest)
   git clone https://github.com/adinalieblich/project-name
   cd project-name

3. Read STATUS.md FIRST
   This tells you the whole picture in 2 minutes.

4. Read docs/decisions/README.md
   This tells you WHY current choices were made.

5. Read README.md
   This tells you the broader strategy.

6. Open in your IDE / editor of choice.

7. Pick up from "What's next" in STATUS.md.
```

For a new Claude session:

```
1. User opens new conversation about the project
2. User says "we're working on X, here's the repo URL"
3. Claude reads STATUS.md to get current state
4. Claude reads relevant ADRs for context on past decisions
5. Claude proposes next action based on "What's next" in STATUS
6. Adina confirms
7. Work continues
```

The skill ensures this works because STATUS.md and ADRs are MAINTAINED, not optional.

## What NEVER goes in a repo

- `.env` files (use `.env.example` instead)
- API keys, tokens, credentials, passwords (use SSM Parameter Store or similar)
- Personal data (PII) of real people (use seed data with fake names)
- Database files (`.sqlite`, `.db`)
- Build artifacts that can be regenerated (`node_modules/`, `__pycache__/`, `dist/`)
- Large binary blobs (videos, large images — use S3 + link)
- Untested code that breaks things (use branches)

## When in doubt

- Ask: "if Adina opened this repo cold tomorrow, would she understand what's in it?"
- If no → write more docs, update STATUS, add ADRs
- Ask: "if my session crashed mid-thought, would the next session be able to pick up?"
- If no → commit + push more often
- Ask: "is this protected if the repo somehow goes public?"
- If no → check what's in the repo, sanitize, add CONFIDENTIALITY.md, ensure private

## Special case: software projects in iteration

Software work has additional safety needs that overlap with the `ship-discipline` skill:

- Don't auto-push code changes without user's explicit go (ship-discipline rule)
- DO auto-commit + push docs changes (they don't affect anything)
- Run local validation before pushing code (syntax check, build, tests if any)
- For service worker / shell assets: server with `Cache-Control: no-cache, no-store, must-revalidate` headers (otherwise users get trapped on stale code for 24h — learned the hard way)

When ship-discipline and project-safety conflict:
- For DOCS: project-safety wins (commit + push frequently to preserve work)
- For CODE: ship-discipline wins (batch, review, single push)

## Per-project safety checklist (run on first session of any project)

```
[ ] Directory created
[ ] git init
[ ] .gitignore in place with appropriate exclusions
[ ] README.md exists
[ ] STATUS.md exists and reflects day-one state
[ ] LICENSE exists (proprietary by default)
[ ] CONFIDENTIALITY.md exists if commercial
[ ] docs/ folder structure in place
[ ] First commit made
[ ] GitHub repo created (PRIVATE)
[ ] Push succeeded
[ ] Default branch is `main`
[ ] User context preserved (CLAUDE.md or docs/CONTEXT.md or in STATUS)
[ ] Brand assets noted (Lavender if applicable)
[ ] Relevant skills referenced (ship-discipline, this one)
```

If all 13 boxes ticked on day one → recovery is guaranteed if anything goes wrong.

## Per-session safety checklist (run at end of any working session)

```
[ ] STATUS.md updated with current state
[ ] New decisions written up as ADRs (if any)
[ ] Outstanding work captured in "What's next"
[ ] All changes committed
[ ] Push to GitHub succeeded
[ ] No secrets in commits (double-check)
```

## Frequency summary

| Action | Frequency |
|---|---|
| Update STATUS.md | At every meaningful state change + end of every session |
| Commit | Every 30 min of work, or at any logical breakpoint |
| Push | Immediately after every commit |
| Write an ADR | Whenever a non-obvious decision is made |
| Check that GitHub is current | At end of every session, before closing |
| Read STATUS.md | At start of every new session |
| Update LICENSE / CONFIDENTIALITY | Only if scope changes (rare) |

## Cost of skipping this

If we skip these rules:
- Lose hours of work to a crashed session
- Re-litigate decisions because nobody wrote down why
- Adina opens her own project in 3 months and has no idea what it does
- A new agent has no context and re-invents the wheel
- Strategic IP isn't protected, schema leaks become possible
- Embarrassment, frustration, lost confidence in the work

These rules cost ~5 minutes per session of overhead. They save hours-to-days of frustration.

## The mental model

Treat every project like you're going to drop dead tomorrow and someone else will pick it up cold. That person should be able to:

1. Find the repo (it's on GitHub)
2. Open STATUS.md and understand current state in 2 min
3. Open docs/ and understand strategy in 30 min
4. Open decisions/ and understand WHY each choice was made
5. Start working from "What's next" in STATUS

If any of those fails → we haven't done the safety work properly.

This skill exists to prevent that failure.
