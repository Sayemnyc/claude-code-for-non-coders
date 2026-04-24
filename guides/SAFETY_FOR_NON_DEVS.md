# Safety For Non-Devs

## Read This First

Claude Code can help you move fast. It can also make a mess fast if you approve things you do not understand.

The goal is not fear. The goal is control.

## Never Let Claude Code Run Commands You Do Not Understand

When Claude Code asks to run a command, read it.

If you do not understand it, paste this:

```text
Before I approve this command, explain what it does in plain English, why it is needed, what files it can affect, and what could go wrong.
```

If the answer is still unclear, do not approve it.

## Always Work In A Test Folder First

Before using Claude Code on real files, make a copy.

On Mac, you can duplicate a folder in Finder by right-clicking the folder and choosing Duplicate.

You can also use the terminal:

```bash
cp -R Important-Folder Important-Folder-test-copy
```

What that command means: `cp` copies. `-R` means copy the whole folder and everything inside it.

Work inside the test copy first.

## Back Up Before Letting Claude Code Touch Anything

Use this prompt before a risky task:

```text
Before changing anything, create a safety plan. Tell me which files could be affected, how to back them up, and how to undo the change if I do not like it.
```

For file cleanup, ask it to move files into a review folder instead of deleting:

```text
Do not delete files. Move anything questionable into a folder called REVIEW_BEFORE_DELETE and explain why it was moved.
```

## Red Flag Commands

You do not need to memorize the terminal. But you should recognize commands that deserve extra caution.

### `rm`

This deletes files.

Example:

```bash
rm old-file.txt
```

Be extra careful with:

```bash
rm -rf
```

That can delete folders and everything inside them. Do not approve it unless you fully understand the target path.

### `mv`

This moves or renames files.

Example:

```bash
mv draft.txt archive/draft.txt
```

This is safer than deleting, but it can still make files feel missing if you do not know where they moved.

### `chmod`

This changes file permissions.

Example:

```bash
chmod +x tool.sh
```

If you are not running scripts, you usually do not need this.

### `sudo`

This asks for administrator power.

Example:

```bash
sudo npm install -g some-tool
```

Be skeptical. If Claude Code needs admin power, make it explain why.

### `git push`

This sends your local files to GitHub.

Example:

```bash
git push origin main
```

If the repo is public, the files can become visible online.

## How To Stop A Session Safely

Use this prompt:

```text
Stop here. Do not run more commands or edit more files. Summarize what changed, what files were touched, and what I should check manually.
```

If you are in the terminal and Claude Code is still running, press `Control` and `C` together. That usually stops the current process.

## Private Information Rule

Do not use Claude Code on folders with passwords, tax records, medical files, client secrets, bank statements, or private family documents unless you know exactly what you are doing.

When in doubt, use fake sample files first.

## The Safety Habit

Before every real task, say:

```text
Inspect first. Make a plan. Wait for approval before changing files.
```

That one sentence prevents most beginner mistakes.
