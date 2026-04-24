# Prompts

## Inspect

```text
Inspect this folder for old or stale files. Do not move, rename, or delete anything. Group files by age, file type, and likely usefulness.
```

## Categories

```text
Create cleanup categories: KEEP, ARCHIVE, REVIEW_BEFORE_DELETE, and UNKNOWN. Explain the rule for each category. Do not move files yet.
```

## Plan

```text
Make a file-by-file cleanup plan using the categories. Anything uncertain must go into UNKNOWN or REVIEW_BEFORE_DELETE. Do not delete anything.
```

## Move Safely

```text
Create the cleanup folders and move files according to the plan. Do not delete anything. After moving, summarize every move.
```

## Review

```text
Create a manual review checklist for the REVIEW_BEFORE_DELETE and UNKNOWN folders. Include what I should open, verify, or keep.
```
