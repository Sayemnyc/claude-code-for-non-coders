# Getting Started

## What Claude Code Is

Claude Code is a tool you run from your terminal. You open it inside a folder, then ask it to inspect files, explain what it sees, write drafts, organize content, or make changes with your approval.

Plain English version: it is like having a careful assistant sitting inside a folder on your computer.

The important part is this: Claude Code can touch files. That is useful. That is also why you need a few safety habits before you point it at anything important.

## What You Need Before Installing

You need a terminal app and Node.js.

On a Mac, the terminal app is already installed. Open Spotlight search, type `Terminal`, and press Enter.

Check if Node.js is installed:

```bash
node -v
```

What that command means: it asks your computer which version of Node.js is installed.

If you see something like `v20.11.0`, you have Node.js.

If your computer says `command not found`, install Node.js from [nodejs.org](https://nodejs.org/). Use the recommended LTS version.

## Install Claude Code

Run this command:

```bash
npm install -g @anthropic-ai/claude-code
```

What that command means: `npm` installs tools. `install` means install. `-g` means install it for your whole computer, not just one folder. `@anthropic-ai/claude-code` is the package name.

After it finishes, check that Claude Code is available:

```bash
claude --version
```

If you see a version number, the install worked.

## Make A Test Folder First

Do not start in your real desktop, downloads folder, or work folder.

Start with a test folder:

```bash
mkdir claude-code-test
cd claude-code-test
```

What those commands mean:

`mkdir claude-code-test` creates a new folder.

`cd claude-code-test` moves you into that folder.

Now open Claude Code:

```bash
claude
```

The first time you open it, it can ask you to sign in, approve permissions, or choose settings. Read the screen slowly. If it asks to run a command you do not understand, stop and ask it to explain the command in plain English before approving.

## Five Things To Try In Your First Hour

Try these inside your test folder.

### 1. Ask It To Explain The Folder

```text
Look at this folder and explain what is inside in plain English. Do not make any changes.
```

Success looks like: Claude Code lists the folder contents and explains them without editing anything.

### 2. Create A Tiny Note

```text
Create a markdown file called test-note.md with a short checklist for learning Claude Code safely.
```

Success looks like: a file named `test-note.md` appears in the folder.

### 3. Ask What Changed

```text
Explain exactly what you changed, which file you changed, and why.
```

Success looks like: Claude Code names the file and describes the change clearly.

### 4. Ask For A Safer Version

```text
Before making any future changes, show me the plan first and wait for my approval.
```

Success looks like: Claude Code agrees to show a plan before editing.

### 5. Practice Stopping

```text
Stop. Do not run commands or edit files. Show me the current state of the folder.
```

Success looks like: Claude Code pauses and summarizes the folder.

## What Not To Do Yet

Do not point Claude Code at your whole home folder.

Do not let it delete files until you understand exactly what it plans to delete.

Do not paste private client files, passwords, tax documents, medical records, or anything you would not want exposed.

Do not approve commands just because Claude Code sounds confident.

## The First Real Workflow To Try

Start with [Organize a Messy Folder](../workflows/01-organize-a-messy-folder/). Use a copied folder with fake or low-risk files.

The next action: make a test folder, open Claude Code inside it, and ask it to explain what it sees without changing anything.
