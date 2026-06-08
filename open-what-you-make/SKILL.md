---
name: open-what-you-make
description: Triggers when you create or update any file Adina would want to actually view — HTML wireframes, PDF reports, .docx output, generated images, mockups, anything Lavender-styled. She can't open file paths from chat. So every time you finish writing such a file, OPEN IT FOR HER automatically using the right Windows command. Also applies when she says "open it", "show me", "let me see", "where is it" referring to something you just made or created earlier this session.
---

# Open what you make

## Why this exists

Adina cannot click file paths in the chat. When you write a file at
`C:\lilach-for-work\wireframes\v3\demo-pack.html` and send her the path,
she has to: open File Explorer, navigate to it, double-click. That's
friction. She has ADHD. Friction = lost task.

**Solution: just open the file for her.** You have the Bash tool. Use it.

## The rule

After you Write or Edit any of these file types and intend to surface
the result to Adina, immediately run a `start ""` command to open it:

**Use PowerShell `Start-Process`, NOT bash `start`.** Git Bash's
built-in `start` silently no-ops on this machine — files appear to
open (exit 0, empty output) but nothing actually launches. PowerShell's
`Start-Process` works reliably for files and folders.

| File type | How to open |
|---|---|
| `.html` | `powershell -Command "Start-Process '<absolute-path>'"` — default browser |
| `.pdf` | `powershell -Command "Start-Process '<absolute-path>'"` — default PDF viewer (Edge) |
| `.docx` / `.doc` | `powershell -Command "Start-Process '<absolute-path>'"` — opens Word |
| `.xlsx` | `powershell -Command "Start-Process '<absolute-path>'"` — opens Excel |
| `.png` / `.jpg` / `.svg` | `powershell -Command "Start-Process '<absolute-path>'"` — default image viewer |
| `.md` (Lavender-styled / important) | `powershell -Command "Start-Process '<absolute-path>'"` — opens default editor |
| folder | `powershell -Command "Start-Process '<folder-path>'"` — opens File Explorer at that location |

Example::

    powershell -Command "Start-Process 'C:\lilach-for-work\wireframes\v3\demo-pack.html'"

Single quotes around the path inside the PowerShell command let you
have spaces and the path argument is passed cleanly. If the path itself
contains an apostrophe (rare), escape it by doubling: `''`.

After running, append `&& echo "OPENED: <filename>"` so the chat shows
confirmation that the open actually fired (PowerShell returns 0 on
launch success, non-zero on bad path).

**Multiple files** — open each in its own command, in parallel Bash
calls. Don't chain them with `&&` because if one fails the others
won't open.

**Use forward slashes if you must** — Windows `start` works with
either separator, but stick with backslashes for clarity in the chat.

## When NOT to open

- Source code files (`.py`, `.js`, `.css`, `.html` that's component code
  not a viewable artifact) — these she works on in her editor, not by
  double-clicking. Use judgement: an `index.html` for a wireframe gets
  opened, a React component does not.
- Configuration files (`.env`, `.json` settings, `Dockerfile`, etc.)
- Files that aren't finished yet — wait until you've completed the write
  and any associated PDF conversion.
- When she's clearly multi-tasking and would not want a window stealing
  focus — but default to opening, because she'd rather you opened
  unwanted than not opened wanted.

## "Open it" / "show me" / "where is it" — past-tense rescue

When Adina says things like:
- "open it"
- "show me the [thing]"
- "where is the [thing]"
- "let me see"
- "open the demo pack" / "the decision log" / "the wireframe" / "the PDF"

She is referring to something you created earlier in the session. Find
the most likely file from session context (recent Write tool calls,
PDFs you generated, wireframes you built) and `start ""` it for her.

If genuinely ambiguous (multiple recent artifacts), open the most
recently created OR ask in one tight sentence: "Which one — A, B,
or C?"

## Multiple related files — open the index, not all of them

If you've made a demo pack with 6 HTML files plus a PDF, don't
open all 7 windows. Open the index page (or the PDF if there's
no index). Tell her: "Opened the PDF — the 6 source HTMLs are
in `wireframes/v3/` if you want to dig in."

## After opening — confirm tightly

One line: "Opened `<filename>`." Don't recap the contents — she's
about to see them.

## Don't open during automated builds

If you're mid-pipeline (running a long build, fetching data,
deploying), don't open files until the pipeline finishes. Batch
opens at the end. This prevents window-spam during long runs.

## Example sequence

After writing `demo-pack.html` and converting to `Demo-Pack.pdf`::

    # Single bash call, opens just the PDF (the primary artifact)
    start "" "C:\lilach-for-work\wireframes\v3-founder-consultant\Demo-Pack.pdf"

Then in chat::

    Opened Demo-Pack.pdf. HTML source is in the same folder if you
    want to edit it.

That's it. The friction of "where do I find this" is gone.

## Why "start" specifically (and not other commands)

- `start` is built into cmd / PowerShell on every Windows install. No deps.
- It uses the user's CONFIGURED default app for each file type. If she's
  set a different PDF viewer, `start` respects it.
- It returns immediately (doesn't block your bash session).
- It works from inside the Git Bash environment Claude Code uses on
  Windows — the shell passes the command through to cmd.exe.

If `Start-Process` ever fails:
1. Try `powershell -Command "Invoke-Item '<path>'"` — same effect, slightly
   different code path that sometimes works when Start-Process doesn't.
2. As a last resort, convert the file to a viewable format (HTML→PDF,
   md→HTML) and try again.

**Avoid:** bash `start` (silent no-op on Adina's machine),
`cmd /c start` (access denied from Git Bash sandbox),
`explorer.exe <path>` (returns exit 1 even on success, confuses pipelines).

## Always: ALSO put the result in the chat

Opening the file is necessary but NOT sufficient. Adina explicitly asked
for **results in chat too** — don't make her switch windows to know
what you found. After opening, paste the key findings, numbers, verdicts,
or summary directly into the chat. The chat is the canonical record;
the opened window is the proof.
