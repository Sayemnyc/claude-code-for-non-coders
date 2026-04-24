# Automate A Boring Task

## What this does

Turns a repetitive weekly task into a simple automation you understand and control.

## Who this is for

Someone who does the same computer task every week and thinks, "There has to be a better way," but does not know where to start.

## What you need before starting

- Claude Code installed
- A task you can describe step by step
- A test folder or sample files

## Time required

60 to 120 minutes for the first version.

## The workflow

### Step 1: Describe the boring task

Prompt to use:

```text
I want to automate a boring task. First, interview me about the task. Ask one question at a time until you understand the inputs, steps, outputs, and risks. Do not build anything yet.
```

What you should see:

Claude Code asks practical questions before proposing a solution.

### Step 2: Turn the task into steps

Prompt to use:

```text
Turn my answers into a plain English workflow. Show the manual steps, the parts that can be automated, and the parts that should stay human-reviewed.
```

What you should see:

A split between automation and human judgment.

### Step 3: Choose the simplest automation

Prompt to use:

```text
Suggest the simplest safe automation for this task. Avoid complex setup. Explain what it will do, what it will not do, and how I can stop it.
```

What you should see:

A small plan you can understand.

### Step 4: Build in a test folder

Prompt to use:

```text
Build the first version using only the sample files in this test folder. Do not touch real files. Explain every file you create.
```

What you should see:

A first version running against sample data only.

### Step 5: Add a review step

Prompt to use:

```text
Add a review step before the automation changes real files or sends anything. I want to approve the output first.
```

What you should see:

The automation pauses for review instead of acting blindly.

## What to do when it goes wrong

- If it wants to automate everything, say: `Keep the judgment step manual. Automate only the boring mechanical part.`
- If setup gets complicated, say: `Simplify this to the smallest local version that works.`
- If it touches real files too early, say: `Wrong. Use sample files only until I approve the real workflow.`

## How to adapt this for your own work

Use this for weekly reports, file prep, content repurposing, invoice sorting, reminder lists, research cleanup, or repeated exports. The win is not a fancy system. The win is getting one boring task off your plate without losing control.
