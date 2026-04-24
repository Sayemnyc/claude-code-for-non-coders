# Gotchas

## What went wrong the first time

I asked Claude Code to "clean up my folder." That was too vague. It tried to be helpful, but helpful is dangerous when the tool has permission to move files.

## Watch for this

If it creates too many folders, the system becomes another mess.

If it guesses based on file names, it can put things in the wrong place.

If it suggests deleting duplicates, stop. Duplicate cleanup is a separate workflow.

## Recovery prompt

```text
Stop. Show me every file that moved, where it came from, and where it went. Do not make more changes.
```
