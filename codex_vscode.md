# Codex in VS Code

You can install OpenAI's **Codex** into RCP's **VSCode** launcher as an extension. Codex
works in a panel beside your files, where you can ask it to read, edit, and run code in your
workspace.

> Prefer a plain terminal? See the [Codex CLI launcher guide](codex_terminal.md).

> **⚠️ This guide signs in with an OpenAI API key.** Signing in with your HBS ChatGPT
> account does not work in this launcher (see [Step 4](#step-4-reload-the-window-and-choose-an-api-key)).
> API usage is billed per use to the OpenAI account and project that own the key, not to a
> ChatGPT plan. Your RCP compute is billed separately again, by the hour.

---

## Step 1: Launch a VS Code session

> **⚠️ Important:** Please ensure that the project owner has
> [enabled the VS Code launcher](claude_code_setup.md#2-your-project-owner-must-enable-the-launcher).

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

> **💡 Tip:** **Cost to Date** on this tile is your RCP compute cost only. Codex API usage is
> billed to the OpenAI account that owns your key and does not appear here.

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

Once installed, a panel opens on the right of the editor with **CHAT** and **CODEX** tabs.

![VS Code with a new panel on the right showing CHAT and CODEX tabs, the CODEX tab still empty](img/codex-vscode-07-extension-installed.png)

> **⚠️ The extension does not survive a Terminate.** It persists if you **Stop** the session,
> but a terminated session resets to a clean environment and you will reinstall it. See
> [Stop vs. Terminate](claude_code_setup.md#one-thing-to-know-before-you-start-stop-vs-terminate).

---

## Step 4: Reload the window and choose an API key

The **CODEX** tab stays empty until you reload VS Code. Open the menu (☰) in the top-left,
choose **Help → Show All Commands**, then type `Reload Window` and select **Developer: Reload
Window**.

After the reload, the **CODEX** tab shows the sign-in options. Click **Use API Key**.

![The Codex panel showing Sign in with ChatGPT, Use API Key, and More options](img/codex-vscode-08-login-options.png)

> **Why not Sign in with ChatGPT?** It does not work in this launcher. ChatGPT sign-in needs
> to open a browser on the RCP machine itself, and the VSCode launcher is VS Code running in
> your web browser, with no browser of its own on that machine. To use your HBS ChatGPT
> account instead of an API key, use the [Codex CLI launcher](codex_terminal.md), which has a
> desktop browser for signing in.

A field appears asking for your OpenAI API key. If you already have one, skip to
[Step 6](#step-6-paste-the-key-into-vs-code). Otherwise, click **Get API Key**.

![The Codex panel with an Enter your OpenAI API key field and a Get API Key link](img/codex-vscode-09-get-api-key.png)

> **💡 Note:** The panel says *Cloud chats disabled with API key*. With an API key, Codex
> works on the files in your session, but OpenAI's cloud tasks are not available.

VS Code asks whether to open `platform.openai.com/api-keys`. Click **Open**. The page opens
in the browser on your own computer.

![A dialog asking Do you want code-server to open the external website platform.openai.com/api-keys, with an Open button](img/codex-vscode-10-create-new-secret-key.png)

---

## Step 5: Create a key on the OpenAI platform

Log in if prompted. On the **API keys** page, click **Create new secret key**.

![The OpenAI platform API keys page with a Create new secret key button](img/codex-vscode-11-create-secret-key.png)

> **⚠️ Check whose account you are in.** A key created under a personal OpenAI account is
> not covered by Harvard's agreements, and its usage is billed to you. See the
> [AI use policy](README.md#ai-use-policy) before using Codex with project data.

Fill in the form:

1. **Owned by:** leave it on **You**.
2. **Name:** give the key a name you will recognize, such as `rcp-codex`.
3. **Project:** choose the OpenAI project the usage should be billed to.
4. **Expiration:** choose how long the key lasts. A short expiration limits the damage if
   the key leaks. Avoid **Never**.

   ![The Create new secret key form with the Expiration dropdown open, showing 1 day, 7 days, 30 days, Never, and Custom](img/codex-vscode-12-create-key-set-expiration.png)

5. **Permissions:** choose what the key may do, then click **Create secret key**.

   ![The Create new secret key form showing Permissions options All, Restricted, and Read only, and a Create secret key button](img/codex-vscode-13-create-key-set-permissions.png)

OpenAI shows the key once. Click **Copy**, then **Done**.

![The Save your key dialog, with the key blacked out and a Copy button](img/codex-vscode-14-save-key.png)

> **🔒 Treat this key like a password.** Anyone who has it can use your OpenAI account and
> run up charges on it. Do not paste it into a shared document, a ticket, a chat, or a
> screenshot. If it leaks, delete it on the API keys page and create a new one.

---

## Step 6: Paste the key into VS Code

Return to the **CODEX** tab in RCP, paste the key into **Enter your OpenAI API key**, and
click **OK**.

![The Codex panel with an API key pasted into the entry field and an OK button](img/codex-vscode-15-paste-key.png)

---

## Step 7: Start using Codex

Codex is now signed in. The panel shows a **Do anything** prompt box at the bottom. Type
requests there.

![The Codex panel in VS Code, docked to the right of the editor, with an empty Do anything prompt box](img/codex-vscode-16-codex-panel.png)

---

## What Codex can reach

Codex works from the folder that is open in VS Code. That folder, and everything below it, is
what Codex can read and change.

To point Codex somewhere else, use **File → Open Folder** and choose the directory you want
to work in.

---

## Where to go next

- **[Codex CLI documentation](https://learn.chatgpt.com/docs/codex/cli)**: OpenAI's own guide
  to Codex commands, settings, and permissions

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
