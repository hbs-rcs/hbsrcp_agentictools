# Cost, billing, and data handling

Two things about running Claude Code on RCP surprise people: **you are being billed twice**,
and **the data rules depend on which Claude account you logged in with**. This page covers
both.

---

## The two-meter problem

When you run Claude Code on RCP, two independent meters are running:

| Meter | What it charges for | Who bills you | Where you see it |
|---|---|---|---|
| **RCP compute** | The session's CPU/GPU/storage, per hour | HBS, to your project | **Cost to Date** on the session tile |
| **Claude tokens** | Text Claude reads and writes | Anthropic, to your Claude account | `/cost` in Claude Code; your Claude account |

They are unrelated. A session sitting idle costs RCP compute and zero tokens. A heavy Claude
session on a cheap node costs few RCP dollars and many tokens. **Watch both.**

---

## RCP compute costs

You choose the hourly rate when you create the session. The configuration dropdown shows it:

| Configuration | Resources | Approx. rate |
|---|---|---|
| General-Purpose-t2.large | 2 vCPU, 8 GB RAM | ~\$0.09/h |
| Compute-Optimized-c7a.large | 2 vCPU, 4 GB RAM | ~\$0.10/h |
| Cost-Effective-g4dn.xlarge | 4 vCPU, 16 GB RAM, GPU | ~\$0.53/h |
| Cost-Effective-g4dn.12xlarge | 48 vCPU, 192 GB RAM, GPU | ~\$3.91/h |
| High-Performance-g6.12xlarge | 48 vCPU, 192 GB RAM, GPU | ~\$4.60/h |

*Rates shown in the RCP launcher as of this writing — check the dropdown for current pricing.*

**Claude Code itself does not need a GPU.** It is a text interface to a remote model; the
computation happens at Anthropic. Pick a GPU configuration only when your *analysis* needs
one. Running Claude Code on a `g6.12xlarge` costs roughly 50× a general-purpose node for
identical Claude performance.

**A session left running overnight on a GPU node costs more than a month of general-purpose
use.** Stop your sessions.

---

## Claude token costs

Claude Code usage is tied to your Claude account (HBS enterprise or personal) and **billed
separately to that account**. Unlike a fixed-cost license, it is **metered by tokens** — the
more Claude reads, writes, and processes, the more it costs.

What drives token cost up:

- **Long conversations.** The entire history is re-sent with every turn. A conversation that
  has been running for two hours costs more *per message* than a fresh one.
- **Large files.** Asking Claude to read a big CSV or a long log file puts all of it into
  context.
- **Large codebases.** Searching across many files reads many files.
- **Repeated runs.** Asking the same broad question five different ways costs five times.
- **Larger models.** More capable models cost more per token. Match the model to the task.

### Keeping it down

- **`/cost`** shows usage for the current session. Check it.
- **`/clear`** between unrelated tasks. This is the single biggest lever — it resets the
  history that you are otherwise paying to re-send every turn.
- **`/compact`** when you need continuity but the history has grown.
- **Point at paths, don't paste contents.** `"read src/clean.R"` costs less than pasting the
  file, and Claude can read only the parts it needs.
- **Be specific.** A focused question uses fewer tokens than an open-ended one and gets a
  better answer.
- **Break large tasks into steps** rather than asking for a whole project at once.
- **Don't let it run unattended for hours.** Check in on long agentic tasks.

---

## Data handling

### Which account are you using?

This determines what you may put into a Claude Code session.

| Account | Data handling |
|---|---|
| **HBS Claude enterprise** | Covered by HBS's agreement with Anthropic, which prohibits training on your data. Approved data levels per HBS policy. |
| **Personal Claude Pro / Max** | Not covered by HBS's agreement with Anthropic. **Do not use with unpublished research or confidential data.** |
| **Anthropic Console (API key)** | Depends on whose Console account. Check before using with project data. |

### Harvard policy

Use of AI tools at Harvard is governed by the
[Generative AI Guidelines](https://www.huit.harvard.edu/ai/guidelines) and
[Harvard's data risk classification](https://privsec.harvard.edu/classify-risk).

The rule people most often get wrong: **unpublished research data is not Level 1.** It
generally falls at Level 2 or above, and Level 2+ data is not to be shared with personal,
non-Harvard AI tools.

> **TODO — HBS-specific policy.** Fill in before publishing:
> - HBS AI use policy: `<URL>`
> - Highest Harvard data level approved for the HBS Claude enterprise account: `<level>`
> - Handling of data under a DUA or IRB protocol — does the protocol permit AI tool use? `<guidance>`
> - Contact for data-use questions: `<name / email>`
> - Whether personal Claude accounts may be used with any project data: `<yes/no>`

### What "runs in your project space" does and doesn't protect

Running Claude Code on RCP means the *files* stay on RCP. It does **not** mean the
*conversation* does. Anything Claude reads in order to answer you — file contents, query
results, data you paste — is sent to Anthropic's API to generate the response.

So the containment benefit is real but specific:

- ✅ Claude can only read and write inside your session's scope.
- ✅ A bad command damages the session, not your laptop.
- ✅ Data isn't being copied to a personal machine to work on.
- ✅ Under the HBS enterprise agreement, Anthropic may not train on what you send.
- ❌ It does **not** mean data never leaves RCP. What Claude reads, Anthropic receives.

Practical consequence: **be deliberate about what you point Claude at.** Asking it to debug a
script is different from asking it to read 10,000 rows of record-level data. Prefer schemas,
summary statistics, and small synthetic samples over real records whenever they'd answer the
question just as well.

---

## Best practices for responsible use

- **Stop sessions when you're done.** Don't leave them running indefinitely — compute accrues
  whether or not you are using it.
- **Right-size the configuration.** No GPU for Claude Code.
- **Be specific and concise** in your requests. Focused prompts use fewer tokens.
- **Avoid pasting very large files or datasets** into the conversation. Point Claude to the
  file path instead.
- **Break large tasks into smaller steps** rather than generating an entire project at once.
- **Check in periodically** on long-running tasks rather than letting a session run
  unattended for hours.
- **Use Git.** Claude Code can change many files quickly; Git lets you review and roll back.
- **Keep confidential data out of personal accounts.** If you are not on an HBS enterprise
  account, do not share confidential, sensitive, or restricted information.
- **State data rules in your `CLAUDE.md`** so they apply to every session automatically. See
  [Tips and patterns](rcp_tips_tricks.md#the-claudemd-file).

---

## Getting help

Questions about cost, billing, or whether a particular dataset can be used with Claude Code:

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
