# Cost, billing, and data handling

Two things about running Claude Code or Codex on RCP surprise people: **two meters are
running at once**, and **the data rules depend on which account you signed in with**. This
page covers both.

---

## The two-meter problem

When you run Claude Code or Codex on RCP, two independent meters are running:

| Meter | What it charges for | Who bills you | Where you see it |
|---|---|---|---|
| **RCP compute** | The session's CPU/GPU/storage, per hour | HBS, to your project | **Cost to Date** on the session tile |
| **Claude Code usage** | Tokens: text Claude reads and writes | Counts against your Claude plan's limits | `/usage` in Claude Code |
| **Codex usage** | Text Codex reads and writes | Counts against your ChatGPT plan's limits | `/status` in Codex |

They are unrelated. A session sitting idle costs RCP compute and no usage. A heavy agent
session on a cheap node costs few RCP dollars and a lot of usage. **Watch both.**

---

## RCP compute costs

You choose the hourly rate when you create the session. The configuration dropdown lists
every option with its rate beside it. In the VSCode launcher, the options span a wide range.
A few of them:

| Configuration | Resources | Approx. rate |
|---|---|---|
| General-Purpose-t2.large | 2 vCPU, 8 GB RAM | ~\$0.09/h |
| Compute-Optimized-c7a.large | 2 vCPU, 4 GB RAM | ~\$0.10/h |
| Cost-Effective-g4dn.xlarge | 4 vCPU, 16 GB RAM, GPU | ~\$0.53/h |
| Cost-Effective-g4dn.12xlarge | 48 vCPU, 192 GB RAM, GPU | ~\$3.91/h |
| High-Performance-g6.12xlarge | 48 vCPU, 192 GB RAM, GPU | ~\$4.60/h |
| Memory-Optimized-r7i.48xlarge | 192 vCPU, 1536 GiB RAM | ~\$12.70/h |

*A partial list, with rates as shown in the RCP launcher at the time of writing. More
configurations are available, so check the dropdown for the full set and current pricing.*

**Claude Code and Codex need almost nothing.** Each is a text interface to a remote model,
and the computation happens at Anthropic or OpenAI. Size the configuration for your
*analysis*, not for the agent. A general-purpose node gives the same agent performance as a
`g6.12xlarge` at roughly 1/50th the rate, or as an `r7i.48xlarge` at roughly 1/140th.

The ClaudeCode launcher has two configurations: `t3.xlarge` at about \$0.17/h and
`t3.2xlarge` at about \$0.33/h. The Codex CLI launcher has a single configuration,
`t3.xlarge`, at about \$0.17/h. More configurations will be added to both launchers.

**A session left running overnight on a large node costs more than a month of general-purpose
use.** Stop your sessions.

---

## Usage costs

Claude Code usage with a Claude account, HBS enterprise or personal, **counts against your
plan's session and weekly usage limits**. It is measured in tokens: the more Claude reads,
writes, and processes, the sooner you reach those limits.

Codex usage **counts against your ChatGPT plan's usage limits**. Heavy use means reaching
those limits sooner.

The same things drive usage up for both tools:

- **Long conversations.** The entire history is re-sent with every turn. A conversation that
  has been running for two hours uses more *per message* than a fresh one.
- **Large files.** Asking the agent to read a big CSV or a long log file puts all of it into
  context.
- **Large codebases.** To find what it needs in a big project, the agent may open dozens of
  files, and each one adds to the context.
- **Repeated runs.** Asking the same broad question five different ways uses five times as
  much.
- **Larger models and higher effort.** More capable models, and higher reasoning effort, use
  more. Match the model to the task.

### Keeping it down

- **Check your usage.** Run `/usage` in Claude Code or `/status` in Codex. In Claude Code,
  `/usage` shows how much of your current session and weekly limits you have used, and when
  each resets. Its session cost figure is meant for API users and is not a charge to your
  Claude subscription. In Codex, `/status` shows how much of your 5-hour and weekly limits
  you have left, and when each resets.
- **Start fresh between unrelated tasks.** Run `/clear` in Claude Code or `/new` in Codex.
  This is the single biggest lever, because it drops the history you would otherwise re-send
  every turn.
- **Summarize long conversations.** If you are partway through a task and want to keep going,
  run `/compact` in Claude Code or Codex. It replaces the conversation so far with a short
  summary, so the agent keeps the key details but re-sends much less each turn.
- **Point at paths, don't paste contents.** `"read src/clean.R"` uses less than pasting the
  file, and the agent can read only the parts it needs.
- **Be specific.** A focused question uses less than an open-ended one and gets a better
  answer.
- **Break large tasks into steps** rather than asking for a whole project at once.
- **Don't let it run unattended for hours.** Check in on long agentic tasks.

---

## Data handling

### Which account are you using?

This determines what you may put into a session.

**Claude Code**

| Account | Data handling |
|---|---|
| **HBS Claude enterprise** | Covered by Harvard's agreement with Anthropic, which prohibits training on your data. Approved for data up to Level 3. |
| **Personal Claude Pro / Max** | Not covered by Harvard's agreement with Anthropic. **Do not use with unpublished research or confidential data.** |

**Codex**

| Account | Data handling |
|---|---|
| **HBS ChatGPT workspace** | Covered by Harvard's agreement with OpenAI, which prohibits training on your data. Approved for data up to Level 3. |
| **Personal ChatGPT account** | Not covered by Harvard's agreement with OpenAI. **Do not use with unpublished research or confidential data.** |

### Harvard policy

Use of AI tools at Harvard is governed by the
[Generative AI Guidelines](https://www.huit.harvard.edu/ai/guidelines) and
[Harvard's data risk classification](https://privsec.harvard.edu/classify-risk).

The rule people most often get wrong: **unpublished research data is not Level 1.** It
generally falls at Level 2 or above, and Level 2+ data is not to be shared with personal,
non-Harvard AI tools. Harvard-provided AI tools, including the HBS Claude enterprise account
and the HBS ChatGPT workspace, are vetted up to Level 3.

### What stays on RCP and what doesn't

Running Claude Code or Codex on RCP means the *files* stay on RCP. It does **not** mean the
*conversation* does. Anything the agent reads in order to answer you, such as file contents,
query results, or data you paste, is sent to Anthropic or OpenAI to generate the response.

So the containment benefit is real but specific:

- ✅ The agent can only read and write inside your session's scope.
- ✅ A bad command damages the session, not your laptop.
- ✅ Data isn't being copied to a personal machine to work on.
- ✅ Under Harvard's agreements, Anthropic and OpenAI may not train on what you send.
- ❌ It does **not** mean data never leaves RCP. What the agent reads, Anthropic or OpenAI
  receives.

Practical consequence: **be deliberate about what you point the agent at.** Asking it to
debug a script is different from asking it to read 10,000 rows of record-level data. Prefer
schemas, summary statistics, and small synthetic samples over real records whenever they'd
answer the question just as well.

---

## Best practices for responsible use

- **Stop sessions when you're done.** Don't leave them running indefinitely, because compute
  accrues whether or not you are using it.
- **Right-size the configuration.** Neither tool needs a large or GPU node.
- **Be specific and concise** in your requests. Focused prompts use less.
- **Avoid pasting very large files or datasets** into the conversation. Point the agent to
  the file path instead.
- **Break large tasks into smaller steps** rather than generating an entire project at once.
- **Check in periodically** on long-running tasks rather than letting a session run
  unattended for hours.
- **Use Git.** The agent can change many files quickly; Git lets you review and roll back.
- **Keep confidential data out of personal accounts.** If you are not on a Harvard account,
  do not share confidential, sensitive, or restricted information.
- **State data rules in your instruction file** (`CLAUDE.md` for Claude Code, `AGENTS.md` for
  Codex) so they apply to every session automatically. See
  [Tips and patterns](rcp_tips_tricks.md#instruction-files-claudemd-and-agentsmd).

---

## Getting help

Questions about cost, billing, or whether a particular dataset can be used with Claude Code
or Codex:

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
