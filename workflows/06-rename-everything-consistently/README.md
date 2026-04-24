# Rename Everything Consistently

## What this does

Renames files using a clear naming system while keeping a record of old and new names.

## Who this is for

Someone with photos, invoices, scans, content drafts, or project files named things like `final_final_2.pdf`, `IMG_4921.jpg`, and `Untitled document.md`.

## What you need before starting

- Claude Code installed
- A test copy of the files
- A naming pattern you can understand

## Time required

30 to 75 minutes.

## The workflow

### Step 1: Inspect names

Prompt to use:

```text
Inspect the file names in this folder. Do not rename anything. Tell me the patterns, problems, and what information seems available from the existing names.
```

What you should see:

A plain English diagnosis of the naming mess.

### Step 2: Pick a naming pattern

Prompt to use:

```text
Suggest three simple naming patterns for these files. Explain the pros and cons of each. Do not rename anything.
```

What you should see:

Options like `YYYY-MM-DD_topic_description.ext` or `client_project_document-type.ext`.

### Step 3: Create a rename map

Prompt to use:

```text
Create a rename map with two columns: current filename and proposed filename. Do not rename anything yet. Flag any files where the new name is a guess.
```

What you should see:

A reviewable map before anything changes.

### Step 4: Rename approved files

Prompt to use:

```text
Rename only the files with confident proposed names. Do not rename files marked as guesses. Save the rename map as rename-log.md.
```

What you should see:

Renamed files and a log showing what changed.

### Step 5: Review leftovers

Prompt to use:

```text
List files that were not renamed and explain what information is missing for each one.
```

What you should see:

A short list of files needing your input.

## What to do when it goes wrong

- If it guesses too much, say: `Only rename files where the new name is clearly supported by the old name or file content.`
- If the names get too long, say: `Shorten the naming pattern while keeping date, topic, and type.`
- If you need to undo, say: `Use rename-log.md to create an undo plan. Wait for approval before renaming anything.`

## How to adapt this for your own work

This works for photos, scans, drafts, exports, and client files. The rename log is the safety net. Never bulk rename without one.
