# Claude Code launcher (Terminal)

[Claude Code](https://code.claude.com/docs/en/overview) is Anthropic's command-line AI coding
assistant. On the HBS Research Computing Platform (RCP), the **ClaudeCode** launcher gives
you a Linux desktop where Claude Code runs from a Terminal window.

This guide walks through finding the launcher, signing in with your HBS Claude account, and
starting a session.

> Prefer working in an editor? See [Claude Code in VS Code](claude_code_vscode.md) instead.
> New to all of this? Start with [Setup](setup.md).

> **⚠️ Claude Code usage counts against your HBS or personal Claude plan.** Your plan sets
> session and weekly limits, and usage is measured in **tokens**, the units of text Claude
> reads and writes. Long sessions, large codebases, and big files use them up quickly. Your RCP compute is billed separately, by the hour. Please review [Cost, billing, and data handling](cost_and_data.md)
> before starting long or repeated sessions.

---

## Why run Claude Code here?

Claude Code runs entirely within your RCP session. If it does something unintended, such as
overwriting a file or running a bad script, the damage is contained to that environment
rather than your local machine or personal filesystem.

---

## Step 1: Find Claude Code on the RCP

> **⚠️ Prerequisite:** The project owner must have
> [enabled the ClaudeCode launcher](setup.md#2-your-project-owner-must-enable-the-launcher).
> Creating a new session takes about **10 minutes** to provision. Starting a session you
> previously **stopped** is much faster.

Inside RCP, go to the **Workbench** tab and look for the **ClaudeCode** launcher among the
available software options.

![The RCP Workbench launcher list, with ClaudeCode among twelve launchers](img/cc-01-launcher-list.png)

Select **ClaudeCode**, give the session a name, and pick a configuration.

![The Create a session dialog for ClaudeCode with the configuration dropdown open, showing t3.2xlarge and t3.xlarge](img/cc-02-create-session.png)

*There are currently two configurations for this launcher:*

- *`t3.xlarge`: 4 vCPUs, 16 GB of RAM, and 80 GB of storage, at about \$0.17/h*
- *`t3.2xlarge`: 8 vCPUs, 32 GB of RAM, and 80 GB of storage, at about \$0.33/h*

*Claude Code itself runs well on `t3.xlarge`. Choose the larger one only if your own analysis
needs the extra memory.*

> **💡 Connect promptly.** Once the session starts, you need to connect to keep it running.
> If no connection occurs, the session stops automatically after 10 minutes to avoid
> unnecessary costs.

---

## Step 2: Connect to your session

Once your session is **Active**, click **Connect**.

![An RCP session tile for ClaudeCode showing status Active, the t3.xlarge configuration, Cost to Date, and a Connect button](img/cc-03-connect.png)

> **💡 Tip:** **Cost to Date** on the session tile is your RCP compute cost only. Claude Code
> usage counts against your Claude plan's limits and does not appear here.

---

## Step 3: Claude Code opens on the desktop

The Linux desktop opens with Claude Code already running in a Terminal window. It asks you
to choose a text style. Pick one and press **Enter**.

![The Linux desktop with a Claude Code icon and a Terminal window showing Welcome to Claude Code and a list of text styles, with Dark mode selected](img/cc-04-desktop.png)

> **💡 Closed the window?** Double-click the **Claude Code** icon on the desktop to open it
> again.

---

## Step 4: Sign in with your HBS Claude account

Claude Code then asks how you want to sign in. Choose **1. Claude account with
subscription** and press **Enter**.

![The Claude Code login screen with Claude account with subscription selected, above Anthropic Console account and 3rd-party platform](img/cc-05-login.png)

Claude Code then shows a sign-in link. Click it, and it opens in Firefox on the RCP desktop.

![The Claude Code terminal showing a long claude.com sign-in link and a Paste code here if prompted line](img/cc-06-browser-link-press.png)

> **💡 No code to paste.** The terminal says *Paste code here if prompted*. You won't be
> prompted: the browser runs on the same RCP desktop, so Claude Code picks up the sign-in on
> its own.

In the browser:

1. **Enter your HBS email address** and click **Continue with SSO**.

   ![The Claude Log in page with an hbs.edu email address entered, above the Continue with email and Continue with SSO buttons](img/cc-07-put-hbs-email.png)

2. **Log in through HBS.** You are sent to the HBS login page. Sign in with **HarvardKey**.

3. **Authorize Claude Code.** Claude asks you to let Claude Code connect to your Claude
   account. Click **Authorize**.

   ![The Claude Code would like to connect to your Claude chat account page, listing what the account will be used for, with an Authorize button](img/cc-09-authorize.png)

   > **⚠️ Use your HBS account.** Signing in with your HBS account keeps your work under
   > Harvard's agreement with Anthropic rather than a personal one. See the
   > [AI use policy](README.md#ai-use-policy) for what that means for your data.

4. The browser shows **You're all set up for Claude Code**. Close the tab and return to the
   Terminal.

---

## Step 5: Finish setup in the Terminal

Back in the Terminal, Claude Code confirms which account you are logged in as. Check that it
is your `@hbs.edu` address, then press **Enter**.

![The Claude Code terminal reading Logged in as an hbs.edu address, Login successful, Press Enter to continue](img/cc-11-back-to-terminal.png)

Claude Code shows two security notes. Read them and press **Enter**.

![The Claude Code Security notes screen: Claude can make mistakes, and only use it with code you trust because of prompt injection risks](img/cc-12-security-notes.png)

Claude Code then asks whether to trust the folder it was started in, `/home/ec2-user`.
Choose **Yes, I trust this folder** and press **Enter**.

![The Accessing workspace prompt for /home/ec2-user, with Yes, I trust this folder selected](img/cc-13-access-workspace.png)

> **⚠️ Only trust folders whose contents you trust.** Trusting a folder lets Claude Code read,
> edit, and run files there. Claude Code remembers your choice for that folder.

---

## Step 6: Start using Claude Code

Claude Code starts up and shows its version, the model, your account type, and the folder it
is working in. Type requests at the prompt.

![The Claude Code start screen showing Opus 5.5, Claude Enterprise, and /home/ec2-user, with a note that auto mode is the default permission mode](img/cc-14-start-using.png)

From this session you can:

- Read, write, and edit files in your working folder
- Run and debug code
- Ask questions about your project

### Changing the model

The start screen shows the current model (*Opus 5.5* in the screenshot above). Type `/model`
to choose a different model or effort level, which is how much work Claude puts into each
response. Larger models and higher effort both use more tokens.

### Choosing a permission mode

The line below the prompt shows the current permission mode (*auto mode on* in the
screenshot above). Press **Shift+Tab** to cycle through the modes and change how much Claude
can do before checking with you:

- **Manual:** Claude checks with you before it edits a file and before most commands, and
  nothing happens until you approve it.
- **Accept edits:** Claude edits and deletes files in your working folder without asking,
  but still waits for your approval before most commands.
- **Plan:** Claude reads files to understand your project, then proposes a plan for you to
  approve before it makes any changes. It won't edit files directly, but read any command it
  asks to run, since a command can still change files.
- **Auto:** Claude runs what it judges lower-risk, blocks the rest, and rarely asks. A
  second AI model reviews each action before it runs and blocks risky ones, but that review
  does not replace your own.

For the full details of each mode, see Anthropic's
[permission modes documentation](https://code.claude.com/docs/en/permission-modes).

If you are new to Claude Code, switch to **Manual** or **Plan** before your first task, since
sessions start in Auto. Move to the more automatic modes once you have seen how it handles
your project.

> **A mode you won't see.** [Anthropic's documentation](https://code.claude.com/docs/en/permission-modes)
> describes a *Bypass permissions* mode that turns off every permission check. It is disabled
> on Harvard's deployment, so Shift+Tab does not reach it.

Whatever the mode, commit your work with Git before each task so you can review and undo what
Claude Code changed. See
[Use Git as your undo button](rcp_tips_tricks.md#use-git-as-your-undo-button).

---

## Installing other software

**The ClaudeCode launcher has Python installed by default.** You can install other software,
such as R, Python packages, or command-line tools, by asking Claude Code to install it for
you or by installing it yourself in the Terminal.

> **⚠️ Stop, don't Terminate.** Everything you customize and install persists across sessions
> **only if you Stop** your session. **Terminating** resets the environment and removes your
> changes. See [Stop vs. Terminate](setup.md#one-thing-to-know-before-you-start-stop-vs-terminate).

Anything you want to keep permanently belongs in `/studies/<yourprojectspacename>`, ideally
under version control.

---

## Where to go next

- **[Tips, patterns, and instruction files](rcp_tips_tricks.md)**: how to get good results
  without burning tokens
- **[Cost, billing, and data handling](cost_and_data.md)**: the two-meter problem, in detail
- **[Claude Code documentation](https://code.claude.com/docs/en/overview)**: Anthropic's own
  guide to commands, settings, and permissions

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
