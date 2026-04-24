# Gotchas

## What went wrong the first time

I treated PDF extraction like magic. It is not magic. Scanned PDFs, blurry receipts, and weird layouts can break the output.

## Watch for this

Blank fields are better than invented fields.

Totals need manual spot checks.

Receipts and invoices often use different labels for the same thing.

## Recovery prompt

```text
Stop. For every uncertain value, mark Needs Review instead of guessing. Show me the source text used for the fields you extracted.
```
