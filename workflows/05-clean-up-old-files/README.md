# Clean Up Old Files

## What this does

Finds stale files safely so you can decide what to archive or delete.

## Who this is for

Someone with years of old downloads, screenshots, duplicate exports, outdated drafts, and storage anxiety.

## What you need before starting

- Claude Code installed
- A backup or test copy of the folder
- Permission from yourself to review before deleting

## Time required

45 to 90 minutes.

## The workflow

### Step 1: Inspect without changing

Prompt to use:

```text
Inspect this folder for old or stale files. Do not move, rename, or delete anything. Group files by age, file type, and likely usefulness.
```

What you should see:

A report, not changes.

### Step 2: Create review categories

Prompt to use:

```text
Create cleanup categories: KEEP, ARCHIVE, REVIEW_BEFORE_DELETE, and UNKNOWN. Explain the rule for each category. Do not move files yet.
```

What you should see:

Clear decision rules.

### Step 3: Build a cleanup plan

Prompt to use:

```text
Make a file-by-file cleanup plan using the categories. Anything uncertain must go into UNKNOWN or REVIEW_BEFORE_DELETE. Do not delete anything.
```

What you should see:

A reviewable list.

### Step 4: Move into review folders

Prompt to use:

```text
Create the cleanup folders and move files according to the plan. Do not delete anything. After moving, summarize every move.
```

What you should see:

Files sorted into review folders.

### Step 5: Decide manually

Prompt to use:

```text
Create a manual review checklist for the REVIEW_BEFORE_DELETE and UNKNOWN folders. Include what I should open, verify, or keep.
```

What you should see:

A checklist for your final human decision.

## What to do when it goes wrong

- If it suggests deleting, say: `Wrong. This workflow identifies stale files. It does not delete them.`
- If it cannot tell whether a file matters, say: `Put it in UNKNOWN and explain why.`
- If it makes too many categories, say: `Use only KEEP, ARCHIVE, REVIEW_BEFORE_DELETE, and UNKNOWN.`

## How to adapt this for your own work

Use this for downloads, old project folders, exports, and screenshots. For family photos, client files, financial records, or legal documents, inspect only and decide yourself.
