# Claude Code launcher (Terminal)

*Authors: Liz Kernan and Melissa Velez*

[Claude Code](https://code.claude.com/docs/en/overview) is Anthropic's command-line AI coding
assistant. On the HBS Research Computing Platform (RCP), the **Claude Code launcher** gives
you a Linux desktop where Claude Code runs from a Terminal window.

This guide walks through finding the launcher, opening a Terminal, and starting a session.

> Prefer working in an editor? See [Claude Code in VS Code](claude_code_vscode.md) instead.
> New to all of this? Start with [Setup](claude_code_setup.md).

> **⚠️ Claude Code usage is billed separately to your HBS or personal Claude account.**
> Usage is metered by **tokens** — the units of text Claude reads and writes — and costs add
> up quickly on long sessions, large codebases, or big files. Please review
> [Cost, billing, and data handling](cost_and_data.md) before starting long or repeated
> sessions.

---

## Why run Claude Code here?

Claude Code runs entirely within your project space. If it does something unintended —
overwrites a file, runs a bad script — the damage is contained to that environment rather
than your local machine or personal filesystem. Claude Code can only read and write within
that space, which also reduces the risk of data reaching unintended destinations.

---

## Step 1 — Find Claude Code on the RCP

> **⚠️ Prerequisite:** The project owner must have
> [enabled the Claude Code launcher](claude_code_setup.md#2-your-project-owner-must-enable-the-launcher).
> The **first** time you launch a Claude Code session, it takes about **10 minutes** to
> provision.

Inside RCP, go to the **Workbench** tab and look for the **Claude Code** launcher among the
available software options.

<img width="734" alt="The RCP Workbench launcher list, with the ClaudeCode launcher among the options" src="https://github.com/user-attachments/assets/024e7dde-6ed4-4690-b803-734680da968a" />

Select **Claude Code** and launch a new session as you would for any other RCP launcher.

*There is currently only one configuration in this launcher. Please let us know if additional
configurations would be helpful for your use case — we are continually upgrading the system.*

---

## Step 2 — Connect to your session

Once your session has started, click **Connect**.

<img width="630" alt="An RCP session card showing status Active and a Connect button" src="https://github.com/user-attachments/assets/f9b40ac7-f793-459c-bfad-c1af41c0b49d" />

> **💡 Tip:** Keep an eye on the **Cost to Date** field on the session card. That figure is
> your **RCP compute** cost. It is *separate* from Claude Code's token usage, which is billed
> to your Claude account. Two meters, two bills.

---

## Step 3 — Open a Terminal window

Claude Code runs inside a Linux desktop environment. To open a Terminal:

1. Click the **oval/grid button** in the top-left corner of the desktop to open the
   application menu.

   <img width="900" alt="The Linux desktop with the application menu button highlighted in the top-left corner" src="https://github.com/user-attachments/assets/4b9e01d3-3c92-4431-ad2a-2eaaee559ac4" />

2. In the app grid at the bottom right of the screen, find and click the **Terminal** icon.

   <img width="600" alt="The application grid with the Terminal icon" src="https://github.com/user-attachments/assets/13811b66-9f1f-4756-899f-6cb868deb64c" />

---

## Step 4 — Launch Claude Code

**Navigate to your project space first.** Claude Code takes the directory you launch it from
as its working directory, and that scopes what it can see and change:

```bash
cd /studies/<yourprojectspacename>
```

Then start Claude Code:

```bash
claude
```

<img width="900" alt="A Terminal window with the claude command entered" src="https://github.com/user-attachments/assets/961b501e-8653-41f6-8f8b-61fa324d0b01" />

> **💡 First run.** The first time you run `claude`, you will be asked to pick a text color
> preference and then how you want to log in. Most users select **option 1** (Claude.ai
> subscription) for an HBS or personal subscription. This opens a browser where you log in,
> then paste a token back into the Terminal if prompted.

---

## Step 5 — Start using Claude Code

Claude Code starts up and displays a welcome screen with the model name, your account, and
the working directory. Type requests directly at the prompt.

<img width="900" alt="The Claude Code welcome screen showing model, account, and working directory" src="https://github.com/user-attachments/assets/51875e94-e488-491b-934e-7a95823845c0" />

From this session you can:

- Read, write, and edit files in your project space
- Run and debug code
- Ask questions about your project
- [Schedule jobs on a PCS cluster over SSH](claude_code_pcs.md)

---

## Installing other software

**The Claude Code launcher has Python installed by default.** You can install other software
— R, additional Python packages, command-line tools — by asking Claude Code to install it for
you, or by installing it yourself in the Terminal.

> **⚠️ Stop, don't Terminate.** Everything you customize and install persists across sessions
> **only if you Stop** your session. **Terminating** resets the environment and removes your
> changes. See [Stop vs. Terminate](claude_code_setup.md#one-thing-to-know-before-you-start-stop-vs-terminate).

Anything you want to keep permanently belongs in `/studies/<yourprojectspacename>`, ideally
under version control.

---

## Where to go next

- **[Tips, patterns, and `CLAUDE.md`](rcp_tips_tricks.md)** — how to get good results without
  burning tokens
- **[Scheduling PCS jobs over SSH](claude_code_pcs.md)** — driving the cluster from Claude Code
- **[Cost, billing, and data handling](cost_and_data.md)** — the two-meter problem, in detail

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
