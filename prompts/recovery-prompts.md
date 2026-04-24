# Recovery Prompts

Use these when Claude Code gets confusing, too confident, too technical, or too fast.

## Stop Everything

```text
Stop immediately. Do not run commands. Do not edit files. Do not move, rename, or delete anything. Show me the current state and the safest next step.
```

## Explain What Just Happened

```text
Explain what you just did in plain English. List every file you touched and every command you ran.
```

## Undo The Last Change

```text
Can the last change be undone safely? If yes, show me the undo plan first. Do not undo anything until I approve.
```

## Show The Current State

```text
Stop and show me the current folder structure. Do not make more changes.
```

## Slow Down

```text
Slow down. Give me one step at a time. Wait for my approval before each action that changes files.
```

## Explain A Command

```text
Before I approve this command, explain what it does, why it is needed, what files it can affect, and what could go wrong.
```

## No Deleting

```text
Do not delete anything. If something looks unnecessary, move it into REVIEW_BEFORE_DELETE and explain why.
```

## Too Technical

```text
Explain that again like I am smart but not technical. Define every technical word you used.
```

## It Is Looping

```text
Stop the current approach. Summarize what you tried, what failed, what files changed, and the simplest next step. Do not run another command.
```

## It Changed The Wrong Thing

```text
Stop. Identify the exact file or folder that changed incorrectly. Explain whether it can be restored safely and show the restore plan before doing anything.
```

## It Wants To Push To GitHub

```text
Stop. Explain what repository you are trying to push to, whether it is public or private, what files would be uploaded, and whether any private information is included.
```

## Final Safety Check

```text
Before we finish, give me a safety summary: what changed, what did not change, what needs manual review, and what I should not trust yet.
```
