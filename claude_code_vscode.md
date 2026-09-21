# Claude Code in VS Code

The RCP **VS Code launcher** runs [`code-server`](https://github.com/coder/code-server) — VS
Code in the browser. You can install the **Claude Code for VS Code** extension into it and
work with Claude alongside your files, with diffs shown in the editor.

This route has one wrinkle: because VS Code is running on a remote machine with no browser of
its own, the login flow needs a manual copy-paste step. Steps 4–8 below handle it. It looks
alarming the first time and is routine after that.

> Prefer a plain terminal? See the [Claude Code launcher guide](claude_code_terminal.md).
> New to all of this? Start with [Setup](claude_code_setup.md).

> **⚠️ Claude Code usage is billed separately to your HBS or personal Claude account**, and
> metered by tokens. Your RCP compute is billed separately again. See
> [Cost, billing, and data handling](cost_and_data.md).

---

## Step 1 — Launch a VS Code session

Inside RCP, go to the **Workbench** tab and find **VSCode** among the available software
options.

![The RCP Workbench launcher list showing VSCode among eleven launchers](img/vscode-01-launcher-list.png)

Select it, give the session a name, and pick a configuration.

![The Create a session dialog with a session name and the configuration dropdown open](img/vscode-02-create-session.png)

> **💰 The configuration you pick is what you pay RCP per hour.** The dropdown shows the
> hourly rate next to each option — from roughly \$0.09/h for `General-Purpose-t2.large` up
> to \$4.60/h for a large GPU node. **Claude Code itself does not need a GPU.** Unless your
> actual analysis requires one, a general-purpose configuration is the right choice.

---

## Step 2 — Connect to your session

Once the session is **Active**, click **Connect**.

![An RCP session card showing status Active, the configuration, Cost to Date, and a Connect button](img/vscode-03-connect.png)

> **💡 Tip:** **Cost to Date** on this card is your RCP compute cost only. Claude token usage
> is billed to your Claude account and does not appear here.

---

## Step 3 — Install the Claude Code extension

In VS Code, open the **Extensions** panel and search for `claude`. Select **Claude Code for
VS Code** by **Anthropic** and click **Install**.

![The VS Code Extensions marketplace filtered to claude, with Claude Code for VS Code by Anthropic selected](img/vscode-04-extension-marketplace.png)

> **⚠️ Check the publisher.** Search results include several community extensions with
> similar names. You want the one published by **Anthropic**.

Once installed, the orange Claude starburst icon appears in the top-right of the editor and
in the left activity bar.

![VS Code with the Claude starburst icon visible in the top-right of the editor toolbar](img/vscode-05-extension-installed.png)

> **⚠️ The extension does not survive a Terminate.** It persists if you **Stop** the session,
> but a terminated session resets to a clean environment and you will reinstall it. See
> [Stop vs. Terminate](claude_code_setup.md#one-thing-to-know-before-you-start-stop-vs-terminate).

---

## Step 4 — Start logging in

Click the Claude icon. The panel opens and asks how you want to log in.

![The Claude Code panel asking how do you want to log in, with Claude.ai Subscription, Anthropic Console, and Bedrock/Foundry/Vertex options](img/vscode-06-login-options.png)

For an **HBS enterprise or personal Claude subscription**, click **Claude.ai Subscription**.

Choose **Anthropic Console** instead only if you are paying for API usage through your own
Console account.

---

## Step 5 — Cancel the browser popup

VS Code will offer to open an external website. **Click Cancel.**

![A dialog asking Do you want code-server to open the external website, with the Cancel button circled](img/vscode-07-cancel-external-browser.png)

> **Why cancel?** `code-server` is running on a remote RCP machine that has no browser of its
> own. Letting it try to "open" the URL there does nothing useful. You need that URL in the
> browser on *your* computer instead — which is the next step.

---

## Step 6 — Copy the authorization URL

After cancelling, the panel shows a **Continue in browser** screen with the URL in a text
field and a copy button beside it.

![The Continue in browser screen showing the authorization URL, a copy button, and a field to paste an authorization code](img/vscode-08-continue-in-browser.png)

Click the copy button to copy the full URL. **Leave this panel open** — you will come back to
the code field at the bottom.

---

## Step 7 — Authorize in your own browser

Paste the URL into a new tab in the browser **on your local machine** and log in with your
Claude credentials. You will see the authorization screen:

![The Claude authorization screen listing the permissions Claude Code is requesting, with Authorize and Decline buttons](img/vscode-09-authorize.png)

Click **Authorize**.

You will then be shown an authentication code.

![The Authentication code screen with the code redacted and a Copy code button](img/vscode-10-auth-code.png)

Click **Copy code**.

> **🔒 Treat this code like a password.** It grants access to your Claude account. Do not
> paste it into a shared document, a ticket, or a chat.

---

## Step 8 — Paste the code back into VS Code

Return to the Claude Code panel in RCP and paste the code into the **Or, paste your
authorization code manually** field, then click **Continue**.

![The Continue in browser panel with the authorization code pasted into the manual entry field](img/vscode-11-paste-code.png)

---

## Step 9 — Start using Claude Code

Claude Code is now authenticated. The panel shows the model in use and a prompt box.

![The Claude Code panel in VS Code, docked to the right of the editor, showing the model selector and the Ask Claude to edit prompt box](img/vscode-12-claude-panel.png)

A few things worth noticing in that panel:

- **Model selector** (bottom left of the prompt box) — shows which model you are talking to.
  Larger models cost more per token.
- **Permission mode** (bottom right, e.g. *Manual*) — controls how much Claude can do without
  asking you first. **Manual** asks before each action. Keep it there until you trust what
  a given task is doing to your project space.
- **Terminal fallback** — the panel notes you can switch to the terminal experience in
  Settings, or just run `claude` in VS Code's integrated terminal.

---

## Opening your project space

By default the VS Code workspace may be empty. To work against your project data, use
**File → Open Folder** and open:

```
/studies/<yourprojectspacename>
```

Claude Code scopes itself to the open workspace, so opening the right folder is what gives it
access to your project — and what keeps it out of everything else.

---

## Where to go next

- **[Tips, patterns, and `CLAUDE.md`](rcp_tips_tricks.md)** — getting good results efficiently
- **[Cost, billing, and data handling](cost_and_data.md)** — the two-meter problem
- **[Scheduling PCS jobs over SSH](claude_code_pcs.md)**

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
