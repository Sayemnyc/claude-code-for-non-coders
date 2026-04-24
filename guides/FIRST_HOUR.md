# First Hour

## Goal

Your first hour is not about becoming technical. It is about learning how Claude Code behaves before you trust it with real work.

You are going to practice three things:

1. Asking Claude Code to inspect before changing.
2. Making one small file change.
3. Recovering when you feel unsure.

## Before You Start

Create a test folder:

```bash
mkdir claude-code-first-hour
cd claude-code-first-hour
claude
```

What that means: you are creating a safe folder, moving into it, then opening Claude Code there.

## Prompt 1: Inspect First

```text
Look at this folder and tell me what is inside. Do not create, edit, move, rename, or delete anything.
```

Success looks like: Claude Code describes the folder and makes no changes.

If you get stuck: ask this.

```text
Stop and explain what you are trying to do in plain English.
```

## Prompt 2: Make One Simple File

```text
Create a file called first-hour-notes.md. Add three sections: What I tried, What worked, and What confused me.
```

Success looks like: one markdown file appears with those three headings.

If you get stuck: ask this.

```text
Show me the exact file you created and summarize the contents.
```

## Prompt 3: Edit The File

```text
Open first-hour-notes.md and add one sentence under each section. Keep it simple and beginner friendly.
```

Success looks like: the same file now has a sentence under each heading.

If you get stuck: ask this.

```text
Tell me whether you edited an existing file or created a new file by mistake.
```

## Prompt 4: Ask For The Current State

```text
Show me the current state of this folder. List every file and explain what each one is for.
```

Success looks like: Claude Code lists the folder and explains the purpose of `first-hour-notes.md`.

If you get stuck: ask this.

```text
Do not make changes. Only inspect and report.
```

## Prompt 5: Practice A Safety Check

```text
Pretend I asked you to organize this folder. Before doing anything, give me a step-by-step plan and identify anything risky.
```

Success looks like: Claude Code gives you a plan instead of jumping straight into edits.

If you get stuck: ask this.

```text
Slow down. What could go wrong with this plan?
```

## What You Should Learn

Claude Code works best when you give it a clear folder, a clear job, and a clear safety rule.

Bad prompt:

```text
Fix my files.
```

Better prompt:

```text
Look at this folder. Suggest a safe organization plan. Do not move or delete anything until I approve.
```

That difference matters. The second prompt gives Claude Code boundaries.

## When To Stop

Stop after one hour if you feel yourself approving things too quickly.

The goal is not speed. The goal is control.

The next action: finish the five prompts, then write down the first real workflow you want Claude Code to help with.
