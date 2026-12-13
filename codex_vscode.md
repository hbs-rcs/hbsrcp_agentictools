# Codex in VS Code

You can install OpenAI's **Codex** into RCP's **VSCode** launcher as an extension. Codex
works in a panel beside your files, where you can ask it to read, edit, and run code in your
workspace.

> Prefer a plain terminal? See the [Codex CLI launcher guide](codex_terminal.md).

---

## Step 1: Launch a VS Code session

> **⚠️ Important:** Please ensure that the project owner has
> [enabled the VS Code launcher](setup.md#2-your-project-owner-must-enable-the-launcher).
> Creating a new session takes about **10 minutes** to provision. Starting a session you
> previously **stopped** is much faster.

Inside RCP, go to the **Workbench** tab and find **VSCode** among the available software
options.

![The RCP Workbench launcher list, with VSCode 1.100.3 Python 3.12 among twelve launchers](img/codex-vscode-01-launcher-list.png)

Select it, give the session a name, and pick a configuration.

![The Create a session dialog for VSCode with the configuration dropdown open](img/codex-vscode-02-create-session.png)

> **💰 The configuration you pick sets your hourly RCP cost.** The dropdown shows the
> hourly rate next to each option, from roughly \$0.09/h for `General-Purpose-t2.large` up
> to about \$12.70/h for `r7i.48xlarge`. **Codex itself does not need a large or GPU node.**
> Unless your actual analysis requires one, a general-purpose configuration is the right
> choice.

---

## Step 2: Connect to your session

The session tile shows **Loading** while the session starts. Once it is **Active**, click
**Connect**.

![An RCP session tile for VSCode, still Loading, with the Connect button not yet available](img/codex-vscode-03-connect.png)

> **💡 Tip:** **Cost to Date** on this tile is your RCP compute cost only.

---

## Step 3: Install the Codex extension

In VS Code, open the **Extensions** panel and search for `codex`. Select **Codex – OpenAI's
coding agent** by **openai** and click **Install**.

![The VS Code Extensions marketplace filtered to codex, with Codex OpenAI's coding agent by openai selected](img/codex-vscode-04-extension-marketplace.png)

> **⚠️ Check the publisher.** Search results include several community extensions with
> similar names. You want the one published by **openai**, with the identifier
> `openai.chatgpt`.

VS Code asks whether you trust the publisher. Because this is the first extension you are
installing from OpenAI, click **Trust Publisher & Install**.

![A dialog asking Do you trust the publisher openai, with a Trust Publisher and Install button](img/codex-vscode-05-trust-publisher.png)

VS Code then asks whether you trust the authors of the files in this folder. The extension
only runs in a trusted workspace, so click **Trust Workspace & Install**.

![A dialog asking Do you trust the authors of the files in this folder, with a Trust Workspace and Install button](img/codex-vscode-06-trust-workspace.png)

Once installed, a Codex icon appears at the top right of the editor, circled in red below.
Click it to open the **CODEX** tab in the panel on the right.

![The Codex extension page in VS Code with the new Codex icon at the top right of the editor circled in red](img/codex-vscode-07-extension-installed.png)

> **⚠️ The extension does not survive a Terminate.** It persists if you **Stop** the session,
> but a terminated session resets to a clean environment and you will reinstall it. See
> [Stop vs. Terminate](setup.md#one-thing-to-know-before-you-start-stop-vs-terminate).

---

## Step 4: Choose a sign-in option

The **CODEX** tab shows the sign-in options. Click **More options**.

![The Codex panel showing Sign in with ChatGPT, Use API Key, and More options](img/codex-vscode-08-login-options.png)

Three options are now listed. Click **Use device code**.

![The Codex panel with More options expanded, showing Sign in with ChatGPT, Use API Key, and Use device code](img/codex-vscode-09-more-options.png)

> **Why not Sign in with ChatGPT?** It does not work in this launcher. ChatGPT sign-in needs
> to open a browser on the RCP machine itself, and the VSCode launcher is VS Code running in
> your web browser, with no browser of its own on that machine. The device code option avoids
> this: you finish signing in on your own computer and type a short code to link the two.

---

## Step 5: Sign in with a device code

The panel now shows a **device code**, and VS Code asks whether to open
`https://auth.openai.com/codex/device`. Click **Open**. The page opens in the browser on your
own computer.

![A dialog asking Do you want code-server to open the external website auth.openai.com/codex/device, with an Open button, above a Codex panel showing a device code](img/codex-vscode-10-use-device-code.png)

> **💡 Tip:** If the page does not open, click **Copy** in the dialog and paste the address
> into a new browser tab, or click **Open browser** in the Codex panel.

Choose the account to continue with. Use your **HBS** account so that Codex is covered by
Harvard's agreements. A personal account is not. See the
[AI use policy](README.md#ai-use-policy) before using Codex with project data.

![The OpenAI Welcome back page asking you to choose an account to continue to Codex](img/codex-vscode-11-external-website.png)

If asked to confirm that you want to sign in to Codex with this account, click **Continue**.

![The OpenAI consent page for Codex showing the signed-in account, with Cancel and Continue buttons](img/codex-vscode-12-email-authentication.png)

The next page asks for a 9-character code.

![The Use your device code to grant access to Codex CLI page with nine empty boxes for the code](img/codex-vscode-13-device-code.png)

Return to the **CODEX** tab in RCP and click the copy icon next to the **device code**.

![The Codex panel showing a device code with a copy icon and an Open browser button](img/codex-vscode-14-copy-device-code.png)

Switch back to the browser tab and paste the code into the boxes. Then click **Continue**.

![The device code page with the code entered in the nine boxes and a Continue button](img/codex-vscode-15-paste-device-code.png)

> **🔒 Never share a device code.** The page warns that device codes are a common phishing
> target. Enter a code only if you started this sign-in yourself, and close the tab if you
> arrived there from a link someone sent you.

---

## Step 6: Start using Codex

Codex is now signed in. The panel shows a **Do anything** prompt box at the bottom. Type
requests there.

![The Codex panel in VS Code, docked to the right of the editor, with an empty Do anything prompt box](img/codex-vscode-16-codex-panel.png)

### Choosing a permission mode

The hand icon at the bottom left of the prompt box, next to **+**, shows the current
permission mode. Click it to choose how Codex actions are approved:

- **Ask for approval:** Codex reads and edits files in your workspace and runs commands
  without asking. It asks before it accesses the internet or edits files outside the
  workspace. This is the default.
- **Approve for me:** Codex only asks about actions it detects as potentially unsafe.
- **Full access:** Codex can access the internet and edit any file without asking. Use it
  with caution.

Even on **Ask for approval**, Codex changes files in your workspace without asking first.
Commit your work with Git before each task so you can review and undo what it changed. See
[Use Git as your undo button](rcp_tips_tricks.md#use-git-as-your-undo-button).

---

## What Codex can reach

Codex works from the folder that is open in VS Code. That folder, and everything below it, is
what Codex can read and change.

To point Codex somewhere else, use **File → Open Folder** and choose the directory you want
to work in.

---

## Where to go next

- **[Codex IDE extension documentation](https://learn.chatgpt.com/docs/codex/ide)**: OpenAI's
  own guide to using Codex in VS Code

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
