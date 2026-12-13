# Tips, patterns, and instruction files

Practical advice for getting good results from Claude Code and Codex on RCP without using up
your usage or breaking your project. This is a living document. Both tools change quickly,
and so will this page.

Most of this applies anywhere these tools run. The RCP-specific parts are flagged.

---

## Contents

- [Slash commands](#slash-commands)
- [Instruction files: `CLAUDE.md` and `AGENTS.md`](#instruction-files-claudemd-and-agentsmd)
- [Managing context](#managing-context)
- [Use Git as your undo button](#use-git-as-your-undo-button)
- [Safety](#safety)
- [Patterns that work](#patterns-that-work)
- [Reproducibility](#reproducibility)
- [RCP-specific gotchas](#rcp-specific-gotchas)

---

## Slash commands

Typing `/` at the prompt lists the built-in commands in either tool. The ones worth knowing
on day one:

| What you want to do | Claude Code | Codex |
|---|---|---|
| Start a new conversation with a clear context | `/clear` | `/new` |
| Summarize the conversation so far to free up context | `/compact` | `/compact` |
| Check usage | `/usage` | `/status` |
| Generate a starting instruction file | `/init` (creates `CLAUDE.md`) | `/init` (creates `AGENTS.md`) |
| Switch models and reasoning effort | `/model` | `/model` |
| Change what the agent may do without asking | `/permissions` | `/permissions` |

The Codex column lists commands for the Codex CLI. In the Codex panel in VS Code, typing `/`
opens a different menu: it includes **Init**, **Status**, and **Reasoning**, but not New or
Compact. Some actions are buttons instead:

- **New chat:** click the pencil icon at the top right of the panel.
- **Change the model:** click **Select model**, the round icon on the right side of the prompt
  box, or press **Ctrl+Shift+M**.
- **Change permissions:** click the hand icon in the prompt box (see
  [Codex in VS Code](codex_vscode.md#choosing-a-permission-mode)).

Full lists: [Claude Code commands](https://code.claude.com/docs/en/commands) and
[Codex CLI commands](https://learn.chatgpt.com/codex/developer-commands?surface=cli).

---

## Instruction files: `CLAUDE.md` and `AGENTS.md`

Both tools read an instruction file from your project at the start of every session: Claude
Code reads `CLAUDE.md`, and Codex reads `AGENTS.md`. It is the single highest-leverage thing
you can do to improve results, because it stops you re-explaining your project every time.
The two files work the same way, so if you use both tools, you can keep the same content in
each.

Run `/init` to generate a starting point, then edit it. A useful instruction file for an RCP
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

## Rules
- NEVER modify anything under data/raw/.
- NEVER commit data files to Git. Only code.
- Ask before installing new packages.
- This data is <Harvard data level N>. Do not paste record-level data into the conversation.
```

That last section matters. Both tools follow explicit prohibitions well, and writing them
down once is cheaper than catching a mistake later.

### Global instruction files

Instructions that apply across every project go in a global file: `~/.claude/CLAUDE.md` for
Claude Code, or `~/.codex/AGENTS.md` for Codex. On RCP this is a good place for things about
the *platform* rather than the project:

```markdown
- This is the HBS Research Computing Platform. Project storage is under /studies/.
- Don't install system packages without asking; the environment resets on Terminate.
```

> **⚠️ RCP-specific:** Global instruction files live in the session's home directory, which
> is wiped on **Terminate**. Keep the real copy in your project space and symlink it, or
> accept that you will rewrite it.

---

## Managing context

Both tools have a finite context window. As a conversation grows, it fills with old file
contents and tool output, and two things happen: responses get worse, and each turn uses
more because the whole history is re-sent.

**Watch for it.** In Claude Code, type `/context` to see how much of the context window is in
use. It also warns you as you approach the limit. In Codex, type `/statusline`, select
**context-remaining**, press **Space** to turn it on, and press **Enter** to save. The line
below the prompt then shows how much context is left, for example *Context 100% left*.

**Fix it with:**

- **`/clear` (Claude Code) or `/new` (Codex)** when you finish one task and start an
  unrelated one. Cheap and total. Use this far more often than you think you should.
- **`/compact`** when you want to keep going on the *same* task but the history is bloated.
  It summarizes what came before.

**Avoid filling it in the first place:**

- Point the agent at file *paths* rather than pasting file contents.
- Don't ask it to read a 200MB CSV. Ask it to read the first 50 rows, or `head` the file.
- Start a new session for a new task rather than continuing a four-hour conversation.

---

## Use Git as your undo button

Claude Code and Codex can change many files across a project in a single turn. Git is what
makes that safe rather than terrifying.

```bash
git init
git add .
git commit -m "state before agentic work"
```

Then, as you work:

- **Commit before** letting the agent make a large or speculative change.
- **Review the diff** (`git diff`) before committing what it produced. Read it. This is the
  step people skip and regret.
- **Branch** for anything experimental: `git checkout -b agent/refactor-cleaning`.
- **`git checkout .`** discards everything uncommitted if a change goes wrong.

> **⚠️ Never commit data.** Add a `.gitignore` that excludes `data/`, `*.csv`, `*.dta`,
> `*.rds`, and anything else large or confidential. Research repos get polluted fast, and a
> committed dataset is difficult to remove from history.

---

## Safety

**Review before you accept.** Both tools can ask before they act, but they draw the line in
different places. Claude Code sessions start in **Auto**, which runs what it judges
lower-risk and rarely asks; its **Manual** mode asks before file edits and most commands.
Codex's default, **Ask for approval**, edits files and runs commands in your workspace
without asking, and only asks before using the internet or editing files outside it. When a
prompt appears, read what the agent is about to do, particularly for anything that deletes,
moves, or overwrites.

**Keep permissions strict while you're learning.** In Claude Code, switch to **Manual** or
**Plan** mode. In Codex, stay on **Ask for approval** and avoid **Full Access**. Since neither
tool's default asks before editing files in your workspace, commit with Git before each task
so you can review and undo its changes. Loosening permissions is reasonable once you know what a task involves;
loosening them on day one is how files disappear.

**Be careful with software installs.** Either tool will happily `pip install` or `apt-get`
its way out of a problem. On RCP that is usually fine, since the environment is disposable,
but check what it is installing and from where.

**Verify the analysis, not just the code.** The most dangerous failure mode is not a crash;
it is code that runs cleanly and produces a wrong number. Guard against it:

- Plot the result. Look at it.
- Check row counts before and after a merge or filter.
- Check that summary statistics are physically plausible.
- Spot-check a few records by hand against the source.
- Ask the agent to explain what a transformation does, then verify that against the data.

An LLM will write a confident `left_join` that silently duplicates rows. Only you will notice.

---

## Patterns that work

**Be specific.** "Fix the bug in `clean_survey.R`" beats "fix my code." Focused prompts use
less and produce better results.

**One task per conversation.** Finish, start fresh, then start the next one.

**Break big work into steps.** Rather than "build my analysis pipeline," go step by step:
load and validate → clean → merge → model → figures. Check the output of each before moving
on. You catch errors when they are cheap.

**Plan before you build.** For anything non-trivial, ask for a plan first: *"Don't write code
yet. Describe how you'd approach this and what files you'd change."* Correcting a plan is
cheap; correcting a finished implementation is not.

**Give it an example.** If you have one script written the way you like, point the agent at
it: *"Write this following the same structure as `01_load_data.R`."* This is the cheapest way
to get consistent style across a project.

**Ask for tests on anything that matters.** For a function doing real work, such as a
weighting scheme or a matching algorithm, ask for tests with known inputs and expected
outputs. It turns "looks right" into "is right."

**Let it read the error.** Paste the full traceback rather than describing the problem.

**Check in on long runs.** Don't let an agentic session run unattended for hours.
Periodically confirm progress, both because it may have gone off-track and because usage is
accruing.

---

## Reproducibility

Agentic coding creates two specific reproducibility problems in research projects. Both are
avoidable if you know to look for them.

### Problem 1: File bloat

Over a long session, the agent produces scratch scripts, alternative versions, and throwaway
helpers. Three months later nobody, including you, knows which script produced Table 3.

**What to do:**

- Separate **exploratory** work from your **reproducible pipeline**. Use a `scratch/` or
  `sandbox/` directory that is explicitly not part of the analysis, and gitignore it.
- When something works, promote it deliberately: clean it up, name it in sequence, commit it.
- Periodically ask the agent: *"Which files in `src/` are not called by anything?"* Then
  delete them.

### Problem 2: Unclear data provenance

The agent will helpfully write an intermediate file to move a task along. Do that twenty
times and you have a `data/` directory where nobody can say what generated what.

**What to do:**

- State the rule in your instruction file: every script reads from a documented location and
  writes to a documented location, and nothing is modified in place.
- Keep raw data read-only and say so explicitly in your instruction file.
- Prefer one pipeline script that runs end to end over a pile of scripts run in a remembered
  order.
- Record the environment: `renv::snapshot()` for R, a lockfile for Python.

### The discipline that makes it work

Before you finish a project, confirm you can delete everything derived and regenerate it from
raw data and code alone. If you can't, the pipeline isn't reproducible yet, and that is true
whether or not an AI wrote it.

---

## RCP-specific gotchas

**Stop, don't Terminate.** Installed packages and config survive a **Stop** and die on a
**Terminate**. Anything durable belongs in `/studies/<yourprojectspacename>`.

**Two meters are running.** RCP bills your project for compute by the hour, while Claude Code
and Codex usage count against your Claude or ChatGPT plan's limits. Idle sessions cost RCP
money even when the agent is doing nothing. See [Cost, billing, and data handling](cost_and_data.md).

**Don't pay for a node you aren't using.** Neither tool needs a GPU or a large machine. Pick a
general-purpose configuration unless your analysis specifically requires more.

**The working directory scopes the agent's access.** Both tools work from the directory you
launch them in, or the folder you open in VS Code. That choice sets both what the agent can
help with and what it can break.

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
