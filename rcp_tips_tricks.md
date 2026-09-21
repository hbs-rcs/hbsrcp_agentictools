# Tips, patterns, and `CLAUDE.md`

Practical advice for getting good results from Claude Code on RCP without burning tokens or
breaking your project. This is a living document — Claude Code changes quickly, and so will
this page.

Most of this applies anywhere Claude Code runs. The RCP-specific parts are flagged.

---

## Contents

- [Slash commands](#slash-commands)
- [The `CLAUDE.md` file](#the-claudemd-file)
- [Managing context](#managing-context)
- [Use Git as your undo button](#use-git-as-your-undo-button)
- [Safety](#safety)
- [Patterns that work](#patterns-that-work)
- [Reproducibility](#reproducibility)
- [RCP-specific gotchas](#rcp-specific-gotchas)

---

## Slash commands

Typing `/` at the Claude Code prompt lists the built-in commands. The ones worth knowing on
day one:

| Command | What it does |
|---|---|
| `/help` | List available commands |
| `/clear` | Wipe the conversation history and start fresh |
| `/compact` | Summarize the conversation so far to free up context |
| `/cost` | Show token usage and cost for the current session |
| `/init` | Generate a starting `CLAUDE.md` for the current project |
| `/model` | Switch models |
| `/config` | Change settings, including permission mode |

`/cost` is the one to build a habit around on RCP — see
[Cost, billing, and data handling](cost_and_data.md).

Full list: [Claude Code slash commands](https://code.claude.com/docs/en/slash-commands).

---

## The `CLAUDE.md` file

A `CLAUDE.md` file in your project root is loaded automatically at the start of every
session. It is the single highest-leverage thing you can do to improve results, because it
stops you re-explaining your project every time.

Run `/init` to generate a starting point, then edit it. A useful `CLAUDE.md` for an RCP
research project covers:

```markdown
# Project: <name>

## What this is
One paragraph: the research question, the method, the current stage.

## Where things live
- Raw data (read-only, never modify): /studies/myproject/data/raw/
- Derived data:                       /studies/myproject/data/derived/
- Analysis scripts:                   /studies/myproject/src/
- Output tables and figures:          /studies/myproject/output/

## Conventions
- R 4.5, tidyverse style. Python 3.12, ruff-formatted.
- Every script reads from data/ and writes to output/. Never in place.
- Filenames: snake_case, prefixed with a two-digit step number.

## Tools
- Use `renv` for R dependencies, `uv` for Python.
- Long jobs go to PCS via Slurm, not the interactive session.

## Rules
- NEVER modify anything under data/raw/.
- NEVER commit data files to Git. Only code.
- Ask before installing new packages.
- This data is <Harvard data level N>. Do not paste record-level data into the conversation.
```

That last section matters. Claude Code follows explicit prohibitions well, and writing them
down once is cheaper than catching a mistake later.

### Global `CLAUDE.md`

Settings that apply across every project go in `~/.claude/CLAUDE.md`. On RCP this is a good
place for things about the *platform* rather than the project:

```markdown
- This is the HBS Research Computing Platform. Project storage is under /studies/.
- Long-running or parallel work goes to the PCS cluster via Slurm, not the local session.
- Don't install system packages without asking; the environment resets on Terminate.
```

> **⚠️ RCP-specific:** `~/.claude/CLAUDE.md` lives in the session's home directory, which is
> wiped on **Terminate**. Keep the real copy in your project space and symlink it, or accept
> that you will rewrite it.

---

## Managing context

Claude Code has a finite context window. As a conversation grows, it fills with old file
contents and tool output, and two things happen: responses get worse, and each turn costs
more because the whole history is re-sent.

**Watch for it.** Claude Code shows context usage as you approach the limit.

**Fix it with:**

- **`/clear`** — when you finish one task and start an unrelated one. Cheap and total. Use
  this far more often than you think you should.
- **`/compact`** — when you want to keep going on the *same* task but the history is bloated.
  Summarizes what came before.

**Avoid filling it in the first place:**

- Point Claude at file *paths* rather than pasting file contents.
- Don't ask it to read a 200MB CSV. Ask it to read the first 50 rows, or `head` the file.
- Start a new session for a new task rather than continuing a four-hour conversation.

---

## Use Git as your undo button

Claude Code can change many files across a project in a single turn. Git is what makes that
safe rather than terrifying.

```bash
cd /studies/<yourprojectspacename>
git init
git add .
git commit -m "state before agentic work"
```

Then, as you work:

- **Commit before** letting Claude make a large or speculative change.
- **Review the diff** (`git diff`) before committing what it produced. Read it. This is the
  step people skip and regret.
- **Branch** for anything experimental: `git checkout -b claude/refactor-cleaning`.
- **`git checkout .`** discards everything uncommitted if a change goes wrong.

> **⚠️ Never commit data.** Add a `.gitignore` that excludes `data/`, `*.csv`, `*.dta`,
> `*.rds`, and anything else large or confidential. Research repos get polluted fast, and a
> committed dataset is difficult to remove from history.

---

## Safety

**Review before you accept.** Claude Code asks permission before editing files or running
commands, depending on your permission mode. Those prompts are not a formality — read what
it is about to do, particularly for anything that deletes, moves, or overwrites.

**Keep permission mode strict while you're learning.** The default asks before each action.
Loosening it is reasonable once you know what a task involves; loosening it on day one is
how files disappear.

**Be careful with software installs.** Claude Code will happily `pip install` or `apt-get`
its way out of a problem. On RCP that is usually fine — the environment is disposable — but
check what it is installing and from where.

**Verify the analysis, not just the code.** The most dangerous failure mode is not a crash;
it is code that runs cleanly and produces a wrong number. Guard against it:

- Plot the result. Look at it.
- Check row counts before and after a merge or filter.
- Check that summary statistics are physically plausible.
- Spot-check a few records by hand against the source.
- Ask Claude to explain what a transformation does, then verify that against the data.

An LLM will write a confident `left_join` that silently duplicates rows. Only you will notice.

---

## Patterns that work

**Be specific.** "Fix the bug in `clean_survey.R`" beats "fix my code." Focused prompts use
fewer tokens and produce better results.

**One task per conversation.** Finish, `/clear`, start the next one.

**Break big work into steps.** Rather than "build my analysis pipeline," go step by step:
load and validate → clean → merge → model → figures. Check the output of each before moving
on. You catch errors when they are cheap.

**Plan before you build.** For anything non-trivial, ask for a plan first: *"Don't write code
yet. Describe how you'd approach this and what files you'd change."* Correcting a plan costs
a few hundred tokens; correcting a finished implementation costs thousands.

**Give it an example.** If you have one script written the way you like, point Claude at it:
*"Write this following the same structure as `01_load_data.R`."* This is the cheapest way to
get consistent style across a project.

**Ask for tests on anything that matters.** For a function doing real work — a weighting
scheme, a matching algorithm — ask for tests with known inputs and expected outputs. It turns
"looks right" into "is right."

**Let it read the error.** Paste the full traceback rather than describing the problem.

**Check in on long runs.** Don't let an agentic session run unattended for hours. Periodically
confirm progress — both because it may have gone off-track, and because tokens are accruing.

---

## Reproducibility

Agentic coding creates two specific reproducibility problems in research projects. Both are
avoidable if you know to look for them.

### Problem 1: File bloat

Over a long session, Claude Code produces scratch scripts, alternative versions, and
throwaway helpers. Three months later nobody — including you — knows which script produced
Table 3.

**What to do:**

- Separate **exploratory** work from your **reproducible pipeline**. Use a `scratch/` or
  `sandbox/` directory that is explicitly not part of the analysis, and gitignore it.
- When something works, promote it deliberately: clean it up, name it in sequence, commit it.
- Periodically ask Claude: *"Which files in `src/` are not called by anything?"* Then delete
  them.

### Problem 2: Unclear data provenance

Claude Code will helpfully write an intermediate file to move a task along. Do that twenty
times and you have a `data/` directory where nobody can say what generated what.

**What to do:**

- State the rule in `CLAUDE.md`: every script reads from a documented location and writes to
  a documented location, and nothing is modified in place.
- Keep raw data read-only and say so explicitly in `CLAUDE.md`.
- Prefer one pipeline script that runs end to end over a pile of scripts run in a remembered
  order.
- Record the environment: `renv::snapshot()` for R, a lockfile for Python.

### The discipline that makes it work

Before you finish a project, confirm you can delete everything derived and regenerate it from
raw data and code alone. If you can't, the pipeline isn't reproducible yet — and that is true
whether or not an AI wrote it.

---

## RCP-specific gotchas

**Stop, don't Terminate.** Installed packages, config, and SSH keys survive a **Stop** and
die on a **Terminate**. Anything durable belongs in `/studies/<yourprojectspacename>`.

**Two meters are running.** RCP bills your project for compute by the hour; Anthropic bills
your Claude account for tokens. Idle sessions cost RCP money even when Claude is doing
nothing. See [Cost, billing, and data handling](cost_and_data.md).

**Don't pay for a GPU you aren't using.** Claude Code doesn't need one. Pick a
general-purpose configuration unless your analysis specifically requires GPU compute.

**Interactive sessions are not the cluster.** If a job is long or parallel, it belongs on
PCS. Say so in your `CLAUDE.md`, or Claude will run it in your interactive session.

**Launch from your project directory.** `cd /studies/<yourprojectspacename>` before running
`claude`, or open that folder in VS Code. The working directory is what scopes Claude's
access — both what it can help with and what it can break.

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
