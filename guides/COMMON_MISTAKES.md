# Common Mistakes

## The Real Problem

Most beginner mistakes with Claude Code come from moving too fast.

You ask for something vague. Claude Code fills in the blanks. Then you are surprised when it changes the wrong thing.

Wrong. The tool did what you asked. The ask was weak.

## Mistake 1: Giving Vague Prompts

Bad prompt:

```text
Clean this up.
```

Better prompt:

```text
Look at this folder and suggest a cleanup plan. Do not move, rename, edit, or delete anything until I approve the plan.
```

Why it matters: "Clean this up" means different things to different people. Claude Code needs boundaries.

## Mistake 2: Letting It Run Without Reading Output

Claude Code can ask for permission to run commands. Read them.

Bad response:

```text
Yes, do it.
```

Better response:

```text
Explain the command first. What does it do, what files can it affect, and how do I undo it?
```

If you would not hand someone your laptop and say "click anything," do not do that with command approval.

## Mistake 3: Not Using Git For Safety

Git sounds like developer territory. For beginners, think of it as a save point.

Before a bigger change, ask:

```text
Check whether this folder uses git. If it does, show me the current status. If it does not, explain whether creating a git save point would help before we change files.
```

If Claude Code says the folder is not a git repo, ask:

```text
Explain what git would do for safety in this folder. Do not initialize git until I approve.
```

You do not need to become a Git expert. You need to know when a save point exists.

## Mistake 4: Trusting Outputs Without Checking

If Claude Code organizes files, open the folders.

If it writes drafts, read them.

If it extracts PDF data, spot-check the numbers.

Use this prompt:

```text
Give me a manual review checklist so I can verify this worked before I trust the output.
```

Claude Code can be useful and still be wrong.

## Mistake 5: Starting With Your Most Important Files

Do not learn on your real tax folder, client folder, family photos, or work files.

Start with a copy.

Use this prompt:

```text
Before we touch real files, help me create a safe test copy and run the workflow there first.
```

The first run is where confusion shows up. Let it show up somewhere low risk.

## Mistake 6: Asking For Too Much At Once

Bad prompt:

```text
Organize all my files, rename them, delete duplicates, summarize the important ones, and build a tracker.
```

Better prompt:

```text
Start by inspecting the folder. Then give me a plan for organizing files only. Do not rename or delete anything.
```

One job at a time. You can always do the next job after you verify the first one.

## Mistake 7: Ignoring The Word "Delete"

Deleting feels normal until the wrong file is gone.

Safer prompt:

```text
Do not delete anything. If a file looks unnecessary, move it into REVIEW_BEFORE_DELETE and explain why.
```

Review folders are boring. Boring is good when your files matter.

## Mistake 8: Not Asking It To Explain Itself

Claude Code can explain what it did. Make that a habit.

Use this after every workflow:

```text
Explain what changed in plain English. List every file or folder you touched. Tell me what I should check manually.
```

If it cannot explain the change clearly, slow down before approving the next one.

## The Better Default Prompt

Use this whenever you are unsure:

```text
Inspect first. Explain what you see in plain English. Suggest a plan. Identify risks. Wait for approval before changing anything.
```

That prompt will not make you technical overnight.

It will keep you from handing the wheel to a tool you do not fully understand yet.
