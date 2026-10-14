# Codex CLI launcher (Terminal)

[Codex CLI](https://learn.chatgpt.com/docs/codex/cli) is OpenAI's command-line AI coding
agent. On the HBS Research Computing Platform (RCP), the **Codex CLI launcher** gives you a
Linux desktop where Codex runs from a Terminal window.

This guide walks through finding the launcher, opening a Terminal, signing in with your HBS
ChatGPT account, and starting a session.

> Prefer Claude? See the [Claude Code launcher guide](claude_code_terminal.md).

> **⚠️ Codex runs on your ChatGPT account.** Its usage counts against your ChatGPT plan's
> limits. Your RCP compute is billed separately, by the hour, for as long as the session is
> running.

---

## Why run Codex here?

Codex runs entirely within your RCP session. If it does something unintended, such as
overwriting a file or running a bad script, the damage is contained to that environment
rather than your local machine or personal filesystem.

---

## Step 1: Find Codex CLI on the RCP

> **⚠️ Prerequisite:** The project owner must enable the **Codex CLI** launcher under
> **Project Management → Configure Services** before it appears in the Workbench.
> Creating a new session takes about **10 minutes** to provision. Starting a session you
> previously **Stopped** is much faster.

Inside RCP, go to the **Workbench** tab and look for the **Codex CLI** launcher among the
available software options.

![The RCP Workbench launcher list, with Codex CLI among twelve launchers](img/codex-01-launcher-list.png)

Select **Codex CLI**, give the session a name, and pick a configuration.

![The Create a session dialog for Codex CLI with the configuration dropdown open, showing t3.xlarge](img/codex-02-create-session.png)

*There is currently one configuration for this launcher: `t3.xlarge`, with 4 vCPUs, 16 GB of
RAM, and 80 GB of storage, at about \$0.17/h.*

> **💡 Connect promptly.** Once the session starts, you need to connect to keep it running.
> If no connection occurs, the session stops automatically after 10 minutes to avoid
> unnecessary costs.

---

## Step 2: Connect to your session

Once your session is **Active**, click **Connect**.

![An RCP session tile for Codex CLI showing status Active, the t3.xlarge configuration, Cost to Date, and a Connect button](img/codex-03-connect.png)

> **💡 Tip:** **Cost to Date** on the session tile is your RCP compute cost only. Codex usage
> runs on your ChatGPT account and does not appear here.

---

## Step 3: Open a Terminal window

Codex runs inside a Linux desktop environment. To open a Terminal:

1. Click the **pill-shaped button** in the top-left corner of the desktop.

   ![The empty Linux desktop, with the pill-shaped button in the top-left corner](img/codex-04-desktop.png)

2. In the dock at the bottom of the screen, click the **grid of dots** to show all
   applications.

   ![The desktop overview, with a dock at the bottom holding Files, Text Editor, and the grid of dots](img/codex-05-overview.png)

3. Find and click **Terminal**.

   ![The application grid, with Terminal in the bottom row](img/codex-06-app-grid.png)

---

## Step 4: Launch Codex

Codex takes the directory you launch it from as its working folder, and that scopes what it
can see and change. Once you are in the directory you want to work in, start Codex:

```bash
codex
```

![A Terminal window with the codex command entered at the prompt](img/codex-07-codex-command.png)

---

## Step 5: Sign in with your HBS ChatGPT account

The first time you run `codex`, it asks how you want to sign in. Choose **1. Sign in with
ChatGPT** and press **Enter**.

![The Codex welcome screen offering Sign in with ChatGPT, Sign in with Device Code, and Provide your own API key](img/codex-08-sign-in-ChatGPT.png)

Codex then shows a sign-in link. Click it, and it opens in Firefox on the RCP desktop.

![The Codex terminal showing Finish signing in via your browser, with a long auth.openai.com link](img/codex-09-browser-link-press.png)

> **💡 No copy-paste needed.** The terminal mentions a *Device Code* option for remote or
> headless machines. You don't need it here: the RCP desktop has its own browser, so the
> link works directly.

In the browser:

1. **Verify you are human.** OpenAI's sign-in page may show a security check first. Tick the
   box to continue.

   ![The auth.openai.com security verification page with a Verify you are human checkbox](img/codex-10-browser-verification.png)

2. **Enter your HBS email address** and click **Continue**.

   ![The OpenAI Welcome back page with an Email address field and a Continue button](img/codex-11-put-hbs-email.png)

3. **Log in through HBS.** You are sent to the HBS login page. Sign in with **HarvardKey**.

   ![The Harvard Business School login page, with username and password fields and a HarvardKey option](img/codex-12-harvard-key.png)

4. **Approve the sign-in.** OpenAI asks you to confirm the details. Check that the account
   is your `@hbs.edu` address and the origin is `sso.hbs.edu`, then click **Approve
   sign-in**.

   ![The Verify it's you page showing the HBS account and sso.hbs.edu origin, with an Approve sign-in button](img/codex-13-approve-sign-in.png)

5. **Choose the HBS workspace.** Select **hbs-chatgpt-edu** and click **Continue**.

   ![The Sign in to Codex with ChatGPT page with the hbs-chatgpt-edu workspace selected](img/codex-14-continue.png)

   > **⚠️ Use the HBS workspace.** Signing in through the HBS workspace keeps your work
   > under Harvard's account rather than a personal one. See the
   > [AI use policy](README.md#ai-use-policy) for what that means for your data.

6. The browser shows **Signed in to Codex**. Close the tab and return to the Terminal.

   ![The browser page reading Signed in to Codex, You may now close this page](img/codex-15-signed-in-to-codex.png)

---

## Step 6: Finish setup in the Terminal

Back in the Terminal, Codex confirms you are signed in and lists a few things to know before
you start. Press **Enter** to continue.

![The Codex terminal showing Signed in with your ChatGPT account and a Before you start list](img/codex-16-press-enter.png)

Codex then asks whether to trust the folder you launched it from. Choose **1. Trust and
continue**.

![The Folder access prompt asking whether to trust /home/ec2-user, with Trust and continue selected](img/codex-17-enter-trust-continue.png)

> **⚠️ Only trust folders whose contents you trust.** Trusting a folder lets Codex read,
> edit, and run files there, within your permission settings. Settings stored in that folder
> can also run code automatically. Codex remembers your choice for that folder.

---

## Step 7: Start using Codex

Codex starts up and shows its version and a prompt box. The line below the prompt shows the
model in use and your working folder. Type requests at the **Ask Codex to do anything**
prompt.

![The OpenAI Codex start screen with the Ask Codex to do anything prompt and the model shown below it](img/codex-18-start-using.png)

From this session you can:

- Read, write, and edit files in your working folder
- Run and debug code
- Ask questions about your project

### Choosing a permission mode

Type `/permissions` to change how much Codex can do before checking with you:

- **Ask for approval:** Codex reads and edits files in your working folder and runs commands
  without asking. It asks before it accesses the internet or edits files outside that
  folder. This is the default.
- **Approve for me:** Codex only asks about actions it detects as potentially unsafe.
- **Full Access:** Codex can edit files outside your working folder and access the internet
  without asking. Use it with caution.

Even on **Ask for approval**, Codex changes files in your working folder without asking
first. Commit your work with Git before each task so you can review and undo what it changed.
See [Use Git as your undo button](rcp_tips_tricks.md#use-git-as-your-undo-button).

To see the current mode, along with the model, your remaining context, and your weekly usage
limit, type `/status`.

---

## Installing other software

You can install other software, such as R, Python packages, or command-line tools, by asking
Codex to install it for you or by installing it yourself in the Terminal.

> **⚠️ Stop, don't Terminate.** Everything you customize and install persists across sessions
> **only if you Stop** your session. **Terminating** resets the environment and removes your
> changes. See [Stop vs. Terminate](setup.md#one-thing-to-know-before-you-start-stop-vs-terminate).

Anything you want to keep permanently belongs in `/studies/<yourprojectspacename>`, ideally
under version control.

---

## Where to go next

- **[Codex CLI documentation](https://learn.chatgpt.com/docs/codex/cli)**: OpenAI's own guide
  to commands, settings, and permissions

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
