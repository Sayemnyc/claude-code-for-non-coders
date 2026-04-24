# Organize A Messy Folder

## What this does

Sorts a chaotic folder into meaningful folders without deleting anything.

## Who this is for

Someone with a desktop, downloads folder, or project folder full of screenshots, PDFs, drafts, images, and random files.

## What you need before starting

- Claude Code installed
- A test copy of the messy folder
- Ten minutes to review the plan before anything moves

## Time required

30 to 60 minutes, depending on how many files you have.

## The workflow

### Step 1: Make a copy

Do not start on the real folder. Duplicate it first.

Prompt to use:

```text
I want to organize this folder safely. First, inspect what is here. Do not move, rename, edit, or delete anything. Give me a plain English summary of the file types and obvious groups.
```

What you should see:

Claude Code lists the folder contents, notices patterns, and does not change files.

### Step 2: Ask for a folder plan

Prompt to use:

```text
Suggest a folder structure for organizing these files. Keep it simple. Do not create folders yet. Explain why each folder should exist.
```

What you should see:

A short folder plan such as `Images`, `PDFs`, `Receipts`, `Drafts`, `Screenshots`, and `Review`.

### Step 3: Ask for a safe move plan

Prompt to use:

```text
Create a move plan. For each proposed folder, list which files would move there. Anything uncertain should go into REVIEW instead of being guessed. Do not move anything yet.
```

What you should see:

A file-by-file plan you can read before approving.

### Step 4: Approve the move

Prompt to use:

```text
Proceed with the move plan. Do not delete anything. Put uncertain files into REVIEW. After moving, show me what changed.
```

What you should see:

New folders appear. Files move into them. Nothing disappears.

### Step 5: Review the result

Prompt to use:

```text
Summarize the final folder structure. List anything placed in REVIEW and explain why.
```

What you should see:

A clear summary and a list of files needing your judgment.

## What to do when it goes wrong

- If Claude Code wants to delete files, say: `Stop. Do not delete anything. Move questionable files to REVIEW only.`
- If the folder plan is too complicated, say: `Simplify this to no more than six folders.`
- If it guesses file categories badly, say: `Use file names and extensions only. Do not guess meaning from weak clues.`

## How to adapt this for your own work

Use the same flow for any messy folder: inspect, plan, review, move, summarize. The safety rule stays the same every time. Nothing gets deleted on the first pass.
