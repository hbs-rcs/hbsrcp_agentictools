# Agentic AI Tools on the HBS Research Computing Platform

Guides for using AI coding agents on the **HBS Research Computing Platform (RCP)**:
[Claude Code](https://code.claude.com/docs/en/overview), Anthropic's coding assistant, and
[Codex](https://openai.com/codex/), OpenAI's coding agent.

Maintained by [HBS Research Computing Services](mailto:research@hbs.edu). These guides are
written for HBS researchers, RAs, and faculty who already have an RCP project space and want
to use these tools against the data and code that live there.

---

## Why run these tools on RCP?

Claude Code and Codex run **entirely within your RCP project space**. That matters for three
reasons:

- **Containment.** If the agent does something unintended, such as overwriting a file or
  running a bad script, the damage is limited to that session's environment, not your laptop
  or your personal filesystem.
- **Scoped access.** The agent reads and writes inside the project space and nowhere else,
  which reduces the risk of data reaching unintended destinations. Note that this scopes
  which *files* it can touch. Whatever it reads is still sent to Anthropic or OpenAI to
  generate a response. See [what stays on RCP and what doesn't](cost_and_data.md#what-stays-on-rcp-and-what-doesnt).
- **Scale.** You can choose a session with as much memory and CPU as your work needs, and your
  project space is attached to it, so the agent works on your data where it already lives, at full
  size, rather than on a copy cut down to fit a local machine.

---

## AI use policy

Use of AI tools at Harvard is subject to the University's
[Generative AI Guidelines](https://www.huit.harvard.edu/ai/guidelines) and the
[Harvard data risk classification levels](https://privsec.harvard.edu/classify-risk).

**Most notably: do not put unpublished research data or other confidential material into a
personal, non-Harvard AI account.** Whichever account you use, what the agent reads is sent
to Anthropic (for Claude Code) or OpenAI (for Codex). The difference is the agreement: under
Harvard's, neither company may train on your data. A personal account carries no such
protection, so keep restricted data out of it.

**Harvard-provided AI tools are vetted for data up to Level 3.** That includes Claude,
OpenAI, and others accessed through a Harvard account. Use them rather than a personal
account whenever your data classification is uncertain.

> **Example:** You collected survey responses for a paper that is not yet published, and you
> want Claude Code or Codex to help clean them. That data is at least Level 2, or Level 3 if
> it asks about sensitive topics like salary. Working on it with your HBS account is fine.
> Working on it with a personal Claude or ChatGPT account is not, even for routine cleaning.
> If the files also held Social Security numbers or health records, they would be Level 4,
> beyond what Harvard's AI tools are vetted for. Remove those fields first, or ask
> [research@hbs.edu](mailto:research@hbs.edu) before you start.

See [Cost, billing, and data handling](cost_and_data.md) for the full treatment.

---

## Contents

| Guide | What it covers |
|---|---|
| **[Setup — start here](setup.md)** | Prerequisites, choosing a launcher, accounts and authentication |
| [Claude Code launcher (Terminal)](claude_code_terminal.md) | The dedicated Claude Code launcher, run from a Terminal window |
| [Claude Code in VS Code](claude_code_vscode.md) | The VS Code launcher plus the Claude Code extension |
| [Codex CLI launcher (Terminal)](codex_terminal.md) | OpenAI's Codex CLI, run from a Terminal window |
| [Codex in VS Code](codex_vscode.md) | The VS Code launcher plus the Codex extension |
| [Tips, patterns, and instruction files](rcp_tips_tricks.md) | Getting good results; context management; reproducibility |
| [Cost, billing, and data handling](cost_and_data.md) | Usage vs. compute billing; data handling; responsible use |

---

## Two ways to run each tool on RCP

Claude Code and Codex can each run in two ways: in a terminal, using the tool's own launcher,
or as an extension in the VS Code launcher. They are not equivalent, so pick based on how you
like to work:

| | **Dedicated launcher** | **VS Code launcher** |
|---|---|---|
| Claude Code | **ClaudeCode** launcher → Terminal → `claude` | **VSCode** launcher with the Claude Code extension |
| Codex | **Codex CLI** launcher → Terminal → `codex` | **VSCode** launcher with the Codex extension |
| Best for | Terminal-native work, no-code or low-code work, long agentic runs | A more hands-on workflow: editing files side by side with the agent, reviewing diffs |
| Setup | Project owner enables the launcher | Project owner enables the launcher, then you install the extension yourself |
| Signing in | Claude Code: the HBS Claude enterprise workspace. Codex: the HBS ChatGPT workspace | Claude Code: the HBS Claude enterprise workspace. Codex: the HBS ChatGPT workspace, via a device code |

Compute is billed to your RCP project by the hour, whichever tool and launcher you use. See
[the setup guide](setup.md) for how to choose.

---

## Getting help

Questions about Claude Code, Codex, or the RCP? The HBS Research Computing Services team can help.

📧 **[research@hbs.edu](mailto:research@hbs.edu)**

For Claude Code, see Anthropic's [documentation](https://code.claude.com/docs/en/overview).
For Codex, see OpenAI's documentation for the [CLI](https://learn.chatgpt.com/docs/codex/cli)
and the [VS Code extension](https://learn.chatgpt.com/docs/codex/ide).

---

## Contributing

If a screenshot is stale, a step has changed, or you found a pattern worth sharing, open an
issue or a pull request.
