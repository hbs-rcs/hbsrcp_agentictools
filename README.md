# Agentic AI Tools on the HBS Research Computing Platform

Guides for using [Claude Code](https://code.claude.com/docs/en/overview), Anthropic's
command-line AI coding assistant, on the **HBS Research Computing Platform (RCP)**.

Maintained by [HBS Research Computing Services](mailto:research@hbs.edu). These guides are
written for HBS researchers, RAs, and faculty who already have an RCP project space and want
to use Claude Code against the data and code that live there.

---

## Why run Claude Code on RCP?

Claude Code runs **entirely within your RCP project space**. That matters for three reasons:

- **Containment.** If Claude Code does something unintended — overwrites a file, runs a bad
  script — the damage is limited to that session's environment, not your laptop or your
  personal filesystem.
- **Scoped access.** Claude Code reads and writes inside the project space and nowhere else,
  which reduces the risk of data reaching unintended destinations. Note that this scopes
  which *files* Claude can touch — whatever it reads is still sent to Anthropic to generate a
  response. See [what this does and doesn't protect](cost_and_data.md#what-runs-in-your-project-space-does-and-doesnt-protect).
- **Scale.** An RCP session gives you far more memory and CPU than a laptop, and your project
  space is attached to it — so Claude Code works on your data where it already lives, at full
  size, rather than on a copy cut down to fit a local machine.

---

## AI use policy

Use of AI tools at Harvard is subject to the University's
[Generative AI Guidelines](https://www.huit.harvard.edu/ai/guidelines) and the
[Harvard data risk classification levels](https://privsec.harvard.edu/classify-risk).

**Most notably: do not put unpublished research data or other confidential material into a
personal, non-Harvard AI account.** Whichever account you use, what Claude reads is sent to
Anthropic. The difference is the agreement: under Harvard's, Anthropic may not train on your
data. A personal subscription carries no such protection, so keep restricted data out of it.

> **TODO — HBS-specific policy.** Add the HBS policy link and any HBS-specific language here
> before publishing:
> - HBS AI use policy: `<URL>`
> - HBS data classification / DUA guidance: `<URL>`
> - Which Harvard data levels are approved for the HBS Claude enterprise account: `<level>`
> - Named contact for data-use questions: `<name / email>`

See [Cost, billing, and data handling](cost_and_data.md) for the full treatment.

---

## Contents

| Guide | What it covers |
|---|---|
| **[Setup — start here](claude_code_setup.md)** | Prerequisites, choosing a launcher, accounts and authentication |
| [Claude Code launcher (Terminal)](claude_code_terminal.md) | The dedicated Claude Code launcher, run from a Terminal window |
| [Claude Code in VS Code](claude_code_vscode.md) | The VS Code launcher plus the Claude Code extension |
| [Tips, patterns, and `CLAUDE.md`](rcp_tips_tricks.md) | Getting good results; context management; reproducibility |
| [Cost, billing, and data handling](cost_and_data.md) | Token billing vs. compute billing; responsible use |

---

## Two ways to run Claude Code on RCP

RCP offers two launchers that can run Claude Code. They are not equivalent — pick based on
how you like to work:

| | **Claude Code launcher** | **VS Code launcher** |
|---|---|---|
| Interface | Linux desktop → Terminal → `claude` | VS Code (`code-server`) with the Claude Code extension |
| Best for | Terminal-native work, long agentic runs | Editing files side by side with Claude, reviewing diffs |
| Setup | Project owner enables the launcher | Install the extension yourself, once per session type |
| First launch | ~10 minutes to provision | Standard launcher startup |

Both bill Claude usage to your Claude account and compute to your RCP project. See
[the setup guide](claude_code_setup.md) for how to choose.

---

## Getting help

Questions about Claude Code or the RCP? The HBS Research Computing team can help.

📧 **[research@hbs.edu](mailto:research@hbs.edu)**

For Claude Code itself, see Anthropic's [documentation](https://code.claude.com/docs/en/overview).

---

## Contributing

These guides live in the open so they can be corrected quickly. If a screenshot is stale, a
step has changed, or you found a pattern worth sharing, open an issue or a pull request.
