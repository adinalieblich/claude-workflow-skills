# Claude workflow skills

Personal Claude Code skills I use day-to-day. Drop them into `~/.claude/skills/` (or `%USERPROFILE%\.claude\skills\` on Windows) and they auto-trigger.

These are **workflow skills** — they shape how Claude works *with me*, not what it builds. They're not product code.

## What's in here

| Skill | What it does |
|---|---|
| `brevity` | Hard cap responses to ~10 lines. Piecemeal if bigger. ADHD-friendly default. |
| `realistic-time-estimates` | Forces compute-time math, strips calendar padding. No more "1-2 weeks" for 2 hours of work. |
| `one-step-at-a-time` | When I'm clicking through a UI Claude can't see, force one step per message. |
| `open-what-you-make` | Auto-open files Claude generates (PDFs / HTML / .docx) via PowerShell. |
| `build-project-index` | When a project has 5+ artifacts, auto-build a Lavender-styled landing PDF. |
| `project-safety` | Repo + backup scaffolding for any new project (git, STATUS.md, .gitignore). |
| `ship-discipline` | One-deploy-at-a-time when actively testing a live app. |

## Install

Clone into your skills directory:

```bash
git clone https://github.com/adinalieblich/claude-workflow-skills.git
cp -r claude-workflow-skills/* ~/.claude/skills/
```

Restart Claude Code (or it'll pick up new skills next session).

## Customise

Most skills reference me by name (Adina). Fork the repo, find/replace, ship your own version.

The `build-project-index` and `open-what-you-make` skills reference my "Lavender" brand styling — swap to your own colour palette.

## Philosophy

Each skill follows one rule: **every line must change Claude's behaviour, else cut**. No padding, no preamble, no examples that don't teach. If a skill is bloated, it's broken.

If you write your own skills in this style, PRs welcome.

## Licence

MIT — do what you want.
