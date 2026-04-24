# Gotchas

## What went wrong the first time

I tried to automate the whole job instead of the boring part. That made the workflow fragile.

## Watch for this

If the task requires judgment, keep that part manual.

If the automation sends messages, deletes files, or edits important records, add approval first.

If you cannot explain how to stop it, it is not ready.

## Recovery prompt

```text
Stop. Separate this into automated steps and human review steps. Remove anything that changes real files without approval.
```
