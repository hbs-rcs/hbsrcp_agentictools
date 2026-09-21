# Scheduling PCS jobs over SSH

If you want Claude Code to schedule jobs on a **PCS (Parallel Computing Service) cluster**,
you need SSH configured between your Claude Code session and a PCS head node. This is a
one-time setup per Claude Code session environment.

> **Prerequisite:** A working Claude Code session
> ([Terminal](claude_code_terminal.md) or [VS Code](claude_code_vscode.md)) and access to the
> **AWS PCS** launcher in your project's Workbench.

---

## Why this is needed

A Claude Code session and a PCS head node are two separate RCP sessions on two separate
machines. Claude Code can't submit jobs to the cluster until it can reach the head node, and
SSH key authentication is how you give it that reach — without Claude ever handling a
password.

---

## Setup

### 1. Generate an SSH key in your Claude Code session

Connect to your Claude Code session and open a Terminal:

```bash
ssh-keygen -t ed25519 -C "your@email.address"
```

This creates an Ed25519 key — elliptic-curve cryptography, faster and more secure than older
RSA keys. The key is written to the session's `~/.ssh` folder.

> **💡 Passphrase.** You will be prompted for one. A passphrase protects the key but means
> you (or an `ssh-agent`) must supply it for each connection, which complicates unattended
> agentic runs. For a key that only reaches a PCS head node inside RCP, an empty passphrase
> is a common and defensible choice — but understand that you are trading some security for
> convenience.

### 2. Copy the public key

```bash
cd ~/.ssh
cat id_ed25519.pub
```

Copy the entire output. It is one long line beginning `ssh-ed25519`.

> **🔒 Copy the `.pub` file only.** `id_ed25519` (no extension) is your *private* key. It
> never leaves the session and never gets pasted anywhere.

### 3. Launch a PCS head node

From the RCP Workbench, launch a new **AWS PCS** session and connect to it.

### 4. Add the public key to the head node

Open a Terminal on the head node and go to the SSH folder:

```bash
cd ~/.ssh
ls
```

You should see an `authorized_keys` file.

<img width="562" alt="A terminal listing of the .ssh folder on a PCS head node showing an authorized_keys file" src="https://github.com/user-attachments/assets/1836bc76-99f1-4ca9-9dcf-51dd0d6c216b" />

Edit `authorized_keys` and add the public key from step 2 as a new line:

```bash
nano ~/.ssh/authorized_keys
```

> **⚠️ Append, don't overwrite.** Existing lines in this file are other keys that may still
> be in use. Add yours on its own new line and leave the rest alone.

### 5. Get the head node's hostname

Still on the head node:

```bash
hostname
```

Note the result — you need it to connect.

---

## Test the connection

Back in the Claude Code Terminal:

```bash
ssh <hostname_PCS_headnode>
```

The first connection asks you to confirm the host fingerprint. Accept it, and you should land
on the head node.

---

## What persists, and what doesn't

This is the part that trips people up:

| | Survives **Stop** | Survives **Terminate** |
|---|---|---|
| **PCS head node** `~/.ssh` | ✅ | ✅ — home directory is mounted from persistent storage |
| **Claude Code session** `~/.ssh` | ✅ | ❌ — environment resets, keys are gone |

Because the PCS head node's home directory is mounted from persistable storage, **terminating
the PCS session does not remove the `.ssh` folder**. Subsequent connections keep working even
after the head node is terminated and relaunched.

**That is not true of the Claude Code session.** If you terminate it, the key is gone and you
start at step 1 again.

> **💡 Back up your keys.** Copy the keypair somewhere durable in your project space:
>
> ```bash
> mkdir -p /studies/<yourprojectspacename>/.ssh-backup
> cp ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub /studies/<yourprojectspacename>/.ssh-backup/
> chmod 600 /studies/<yourprojectspacename>/.ssh-backup/id_ed25519
> ```
>
> **Only do this if your project space access is limited to people who should have your
> key.** A private key in shared project storage is readable by everyone who can read that
> directory. If in doubt, regenerate the key instead of backing it up — it takes ten seconds.
>
> Never commit a private key to Git.

---

## Working this way with Claude Code

Once SSH works, you can ask Claude Code to write and submit cluster jobs — build a Slurm
submission script, `ssh` in to submit it, poll for status, and pull results back.

A few cautions specific to this setup:

- **Cluster jobs cost real compute.** Claude Code submitting jobs on your behalf means it can
  spend your project's compute budget quickly. Review submission scripts before they run.
- **Keep the permission mode strict.** This is exactly the situation where you want Claude
  asking before each action rather than running unattended.
- **Check resource requests.** An agent that guesses at `--mem` or `--time` may request far
  more than a job needs. Read the script.
- **Test on small inputs first.** Confirm the pipeline works end to end at small scale before
  letting it loose on the full dataset.

---

## Getting help

📧 **[research@hbs.edu](mailto:research@hbs.edu)**
