# Setup — start here

Before you launch anything, three things need to be true. This page covers them, then helps
you pick a launcher for Claude Code or Codex.

---

## 1. You need an RCP project space

Claude Code and Codex on RCP run inside a project. If you do not have one yet, or you are not sure
which project you belong to, email [research@hbs.edu](mailto:research@hbs.edu).

Your project's storage lives at:

```
/studies/<yourprojectspacename>
```

---

## 2. Your project owner must enable the launcher

> **⚠️ Important:** Launchers are enabled per project. The **project owner** must enable each
> launcher you want to use (**ClaudeCode**, **Codex CLI**, or **VSCode**) under **Project
> Management → Configure Services** before it appears in the Workbench.

If you open the Workbench and do not see the launcher you expect, this is almost always why.

> **⏱️ Provisioning is slow.** Creating a new session takes about **10 minutes**
> to provision. Starting a session you previously **Stopped** is much faster.

---

## 3. You need an account for the tool you use

RCP does not supply an account for either tool. Claude Code signs in with a Claude account,
and Codex signs in with an OpenAI account.

### Getting an HBS account

**Codex.** Codex is part of every HBS ChatGPT account.

- **Faculty and full-time staff** receive ChatGPT when they join HBS, so there is nothing to
  request.
- **Contractors and other non-full-time staff** can request ChatGPT and Codex through a
  [ticket to IT Help](https://hbs.service-now.com/support?id=sc_cat_item&sys_id=2c32127cdb29881009442c86059619b0).
  The contractor's department must also approve the request.

**Claude.** HBS has a limited number of Claude licenses, so Claude accounts are not broadly
available.

- **Faculty** can request an account through the [Faculty Claude Access Request Form](https://hbs.service-now.com/support?id=sc_cat_item&sys_id=394b19ab2b000b10e888f985d391bf3b).
- **Staff** should use Codex and ChatGPT first. Staff requests for Claude are still accepted
  through the [Staff Claude Code Access Request Form](https://hbs.service-now.com/support?id=sc_cat_item&sys_id=c9d760e047464b10ee2343f4116d43bf), but they go on a waitlist and are processed
  as licenses become available.
- **RAs** should talk to their faculty member. Research Staff Services (RSS) works with faculty to decide whether an RA
  needs a Claude account, and submits the request if so.

If you are not sure which applies to you,
[submit a ticket to IT Help](https://hbs.service-now.com/support?id=sc_cat_item&sys_id=2c32127cdb29881009442c86059619b0)
or email [ithelp@hbs.edu](mailto:ithelp@hbs.edu).

> **⚠️ Personal accounts are permitted on RCP, but they are not covered by Harvard's
> agreements.** That means Anthropic or OpenAI may use your data to train their models. Keep
> confidential, sensitive, and restricted data out of personal accounts.

### Claude Code

| Account type | How you log in | Data handling |
|---|---|---|
| **HBS Claude enterprise** | `Claude.ai Subscription` → HBS SSO | Covered by Harvard's agreement with Anthropic |
| **Personal Claude Pro / Max** | `Claude.ai Subscription` → your own credentials | Not covered by Harvard's agreement with Anthropic. Keep restricted data out |
| **Anthropic Console (API key)** | `Anthropic Console` | Depends on whose Console account. Check before using with project data. |

If you are not on an HBS enterprise account, **do not share confidential, sensitive, or
restricted information** with Claude Code.

### Codex

| Account type | How you sign in | Data handling |
|---|---|---|
| **HBS ChatGPT workspace** | Codex CLI launcher: `Sign in with ChatGPT` → HarvardKey → `hbs-chatgpt-edu` | Covered by Harvard's agreement with OpenAI |
| **Personal ChatGPT account** | Codex CLI launcher: `Sign in with ChatGPT` → your own credentials | Not covered by Harvard's agreement with OpenAI. Keep restricted data out |
| **HBS ChatGPT workspace (device code)** | VS Code launcher: `More options` → `Use device code` → HBS account | Covered by Harvard's agreement with OpenAI |
| **Personal ChatGPT account (device code)** | VS Code launcher: `More options` → `Use device code` → your own credentials | Not covered by Harvard's agreement with OpenAI. Keep restricted data out |

`Sign in with ChatGPT` only works in the Codex CLI launcher. The VS Code launcher has no
browser on the RCP machine to complete that sign-in, so Codex there uses a device code
instead: you finish signing in on your own computer and enter a short code to link the two.
Use your HBS account to stay covered by Harvard's agreement.

If you are not on a Harvard account, **do not share confidential, sensitive, or restricted
information** with Codex.

> **⚠️ Your RCP project pays only for compute.** Claude Code usage is billed to your Claude
> account, and Codex usage runs on your ChatGPT or OpenAI account. Read
> [Cost, billing, and data handling](cost_and_data.md) before you start long or repeated
> sessions.

---

## Which launcher should I use?

Each tool has its own terminal launcher, and both can also run as an extension in the VS Code
launcher. Either way, you get the same underlying tool.

### Use the **ClaudeCode** or **Codex CLI** launcher if…

- You are comfortable in a terminal.
- You want to do no-code or low-code work.
- You want the full command-line experience, including long agentic runs.
- You want a lean environment with nothing else in the way.

→ **[Claude Code launcher guide](claude_code_terminal.md)**

→ **[Codex CLI launcher guide](codex_terminal.md)**

### Use the **VS Code launcher** if…

- You want to see and edit files next to the conversation.
- You want to review the agent's diffs in a real editor before accepting them.
- You are already using VS Code on RCP for other work.

→ **[Claude Code in VS Code guide](claude_code_vscode.md)**

→ **[Codex in VS Code guide](codex_vscode.md)**

You can run more than one. They are separate sessions with separate environments, and each
bills compute separately.

---

## One thing to know before you start: Stop vs. Terminate

This catches everyone once.

| Action | What happens to your environment |
|---|---|
| **Stop** | Session pauses. Installed software, config, and files you created **persist**. |
| **Terminate** | Session is destroyed. The environment **resets** — installs and customizations are gone. |

Anything you install inside a session (R, extra Python packages, VS Code extensions, SSH
keys) survives a **Stop** but not a **Terminate**. Work you care about belongs in
`/studies/<yourprojectspacename>`, not in the session's home directory.

> **💡 Tip:** Use Git for anything you would be upset to lose. Claude Code and Codex can
> change many files quickly, and Git is what lets you review and roll back. See
> [Tips and patterns](rcp_tips_tricks.md#use-git-as-your-undo-button).

---

## Next steps

1. Confirm your project owner has enabled the launcher.
2. Pick a launcher and follow its guide.
3. Read [Tips, patterns, and instruction files](rcp_tips_tricks.md). It is the difference
   between the agent being useful and being expensive.
