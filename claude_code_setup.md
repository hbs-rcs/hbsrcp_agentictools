# Setup — start here

Before you launch anything, three things need to be true. This page covers them, then helps
you pick which of the two RCP launchers to use.

---

## 1. You need an RCP project space

Claude Code on RCP runs inside a project. If you do not have one yet, or you are not sure
which project you belong to, email [research@hbs.edu](mailto:research@hbs.edu).

Your project's storage lives at:

```
/studies/<yourprojectspacename>
```

This is the directory you will normally want Claude Code to work in.

---

## 2. Your project owner must enable the launcher

> **⚠️ Important:** Launchers are enabled per project. The **project owner** must enable the
> Claude Code launcher (and/or the VS Code launcher) under **Project Management → Configure
> Services** before it appears in the Workbench.

If you open the Workbench and do not see the launcher you expect, this is almost always why.
Ask your project owner, or email [research@hbs.edu](mailto:research@hbs.edu).

> **⏱️ First launch is slow.** The *first* time anyone in the project launches a Claude Code
> session, it takes about **10 minutes** to provision. Subsequent launches are fast. Start it
> before you need it.

---

## 3. You need a Claude account

Claude Code authenticates against your own Claude account. RCP does not supply one.

| Account type | How you log in | Data handling |
|---|---|---|
| **HBS Claude enterprise** | `Claude.ai Subscription` → HBS SSO | Covered by HBS's agreement with Anthropic |
| **Personal Claude Pro / Max** | `Claude.ai Subscription` → your own credentials | A third-party service — keep restricted data out |
| **Anthropic Console (API key)** | `Anthropic Console` | Pay-as-you-go API billing |

> **⚠️ Claude usage is billed to *your* Claude account, not to your RCP project.** RCP bills
> you for compute; Anthropic bills you for tokens. These are two separate meters running at
> the same time. Read [Cost, billing, and data handling](cost_and_data.md) before you start
> long or repeated sessions.

If you are not on an HBS enterprise account, **do not share confidential, sensitive, or
restricted information** with Claude Code.

> **TODO — HBS account provisioning.** Add the local details here before publishing:
> - How to request an HBS Claude enterprise seat: `<URL or process>`
> - Who approves it: `<role / email>`
> - Whether personal accounts are permitted for project data: `<yes/no + conditions>`

---

## Which launcher should I use?

RCP has two launchers that can run Claude Code. Both give you the same underlying tool.

### Use the **Claude Code launcher** if…

- You are comfortable in a terminal.
- You want the full Claude Code CLI experience, including long agentic runs.
- You want the leanest environment, with Python preinstalled and nothing else in the way.
- You plan to SSH out to a PCS cluster to schedule jobs.

→ **[Claude Code launcher guide](claude_code_terminal.md)**

### Use the **VS Code launcher** if…

- You want to see and edit files next to the conversation.
- You want to review Claude's diffs in a real editor before accepting them.
- You are already using VS Code on RCP for other work.

→ **[Claude Code in VS Code guide](claude_code_vscode.md)**

You can run both. They are separate sessions with separate environments, and each bills
compute separately.

---

## One thing to know before you start: Stop vs. Terminate

This catches everyone once.

| Action | What happens to your environment |
|---|---|
| **Stop** | Session pauses. Installed software, config, and files you created **persist**. |
| **Terminate** | Session is destroyed. The environment **resets** — installs and customizations are gone. |

Anything you install inside a session (R, extra Python packages, the VS Code extension, SSH
keys) survives a **Stop** but not a **Terminate**. Work you care about belongs in
`/studies/<yourprojectspacename>`, not in the session's home directory.

> **💡 Tip:** Use Git for anything you would be upset to lose. Claude Code can change many
> files quickly, and Git is what lets you review and roll back. See
> [Tips and patterns](rcp_tips_tricks.md#use-git-as-your-undo-button).

---

## Next steps

1. Confirm your project owner has enabled the launcher.
2. Pick a launcher and follow its guide.
3. Read [Tips, patterns, and `CLAUDE.md`](rcp_tips_tricks.md) — it is the difference between
   Claude Code being useful and being expensive.
