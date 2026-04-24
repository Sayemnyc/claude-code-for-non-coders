# When Claude Code Gets Weird

## The Problem

Claude Code will sometimes sound more certain than it should. It can loop, overcomplicate a simple task, ask to install tools you do not recognize, or try to push code to a GitHub repo you do not have.

Do not panic. Slow it down.

Your job is not to understand every technical detail. Your job is to stay in control.

## When It Tries To Install Something You Do Not Understand

Use this prompt:

```text
Stop. Do not install anything yet. Explain what this tool is, why you need it, what command you want to run, and what could go wrong. Then give me a safer option that avoids installing anything.
```

Good answer: it explains the tool in plain English and gives you a no-install option.

Bad answer: it repeats the command and tells you it is required without explaining why.

If the explanation still feels fuzzy, say no.

## When It Wants To Delete A File

Use this prompt:

```text
Stop. Do not delete anything. Show me the exact files you want to delete, why each file is safe to delete, and how I can back them up first.
```

Before deleting anything, ask for a backup plan:

```text
Create a backup plan first. Move files to a review folder instead of deleting them.
```

For non-developers, moving to a review folder is usually better than deleting.

## When It Loops Or Gets Confused

Signs of a loop:

It keeps trying the same fix.

It says something worked, then immediately says it failed.

It keeps asking for more context but does not use what you already gave it.

Use this prompt:

```text
Stop the current approach. Summarize what you tried, what failed, what files changed, and the simplest next step. Do not run another command.
```

Then decide if the task still matters. Sometimes the honest move is to stop and simplify the goal.

## When It Wants To Push To A Repo You Do Not Have

Claude Code can talk about GitHub like everyone already has a repo ready.

Use this prompt:

```text
I do not know if I have a GitHub repo for this. Stop and explain what repo you are trying to use, whether it exists, and what pushing would do.
```

If you do want a repo, ask:

```text
Walk me through creating the repo step by step. Do not push anything until I approve the repo name, visibility, and files.
```

Public repo means anyone can see it. Private repo means only approved people can see it.

## When It Makes A Change You Did Not Expect

Use this prompt:

```text
Stop. Show me every file you changed in this session. Explain each change in plain English. Do not make more changes.
```

Then ask:

```text
Can this change be undone safely? If yes, show the undo plan first and wait for approval.
```

## When It Uses Words You Do Not Know

Use this prompt:

```text
Explain that again like I am smart but not technical. Define every technical word you used.
```

That phrase matters. You are not asking to be talked down to. You are asking for translation.

## Emergency Stop Prompt

Use this any time you feel lost:

```text
Stop immediately. Do not run commands. Do not edit files. Do not delete files. Show me the current folder, the files changed in this session, and the safest next step.
```

## The Rule

If Claude Code gets weird, your next move is not to push through.

Your next move is to pause, inspect, and make it explain itself.
