---
name: build-project-index
description: Triggers when a project has accumulated 5+ artifacts (PDFs, .docx outputs, wireframes, key docs) that Adina would need to navigate between. Build a single Lavender-styled HTML index page that lists every important artifact with a 1-line description and a clickable file:// link, then convert to PDF and open it. Also applies when Adina says "where's the X" / "find me the Y" / "build an index" / "give me a landing page for everything". Re-run periodically as the project grows — stale indexes are worse than no index.
---

# Build a project index

## When to fire

- After a working session that produced 5+ artifacts (PDFs, .docx outputs, wireframes, decision docs)
- When Adina asks "where's the X" or "show me everything"
- When the previous index is older than a week and meaningful new artifacts exist
- Proactively at session end if the artifact set has grown significantly

If the project has fewer than 5 artifacts: don't build an index, just list them in chat. The index is a navigation tool, not a content tool — it loses its value if it covers trivial sets.

## What goes in the index

For every artifact:
- **Title** (filename or human title)
- **One-line description** (what it is, what it's for)
- **Category** (PDF · wireframe · docx output · code module · skill · decision doc · etc.)
- **Date** (when last meaningfully updated)
- **`file://` link** to open from the index in the browser

Group by category. Lead with the most-recently-updated category.

## Categories to scan

Standard set — adjust per project:
1. **Sales-facing PDFs** — demo packs, dashboards, decision logs, results
2. **Wireframes** — HTML mockups
3. **Output artifacts** — drafted .docx, provenance.md, timing.log
4. **Reference docs** — architecture, decisions locked, session audits
5. **Code modules of interest** — the running entrypoints (e.g. `run_demo_a.py`) — NOT every source file
6. **Skills + agent files** — the AI training layer

If a category has zero artifacts, omit the section. Don't pad.

## Format

Lavender styling — match the existing PDF aesthetic (`wireframes/v3-founder-consultant/*.pdf`):
- Cream paper background
- Purple accents
- Orange highlights for "newly added"
- Monospaced labels for dates / paths
- Georgia/serif for body

Output one HTML file → PDF. Open the PDF (per `open-what-you-make` skill).

## File naming

`project-index-YYYY-MM-DD.html` and `.pdf` in `wireframes/` or a project-root `index/` folder. Older indexes are NOT deleted (they're a record of project state over time), but only the latest one is opened by default.

## Anti-staleness rule

When firing this skill, FIRST check git log + file modification times for the relevant project folders. Don't trust your context — files may have changed since you last looked. Build from ground truth.

## What NOT to include

- Source code files in bulk (too many, low signal)
- Build artifacts (`__pycache__`, etc.)
- Test fixtures unless they're a feature
- Locked / legacy directories the user has marked DO NOT TOUCH

## After building

One line in chat: "Index built. Opened." Don't recap what's in it — she'll see it.

## Why this skill exists

Working sessions produce a LOT of artifacts. Adina (severe ADHD) loses track of where things are. The index is her landing page when she comes back. Without it, "where's the X" eats her attention. With it, she opens one PDF and clicks through.

The skill also reinforces good project hygiene — building an index forces the assistant to confirm everything is actually FINDABLE and described in plain language.
