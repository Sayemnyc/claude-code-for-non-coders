# Before And After Examples

These are realistic examples of how the workflows should feel. The point is not perfection. The point is turning a messy situation into something you can review and use.

## Example 1: Desktop With 400 Files

### Before

The desktop had screenshots, PDFs, receipts, old downloads, draft documents, images, random exports, and files named things like `Screen Shot 2024-11-03 at 8.42.19 PM.png`.

The user did not know what was safe to delete, so nothing got cleaned.

### Prompt Used

```text
I want to organize this folder safely. First, inspect what is here. Do not move, rename, edit, or delete anything. Give me a plain English summary of the file types and obvious groups.
```

Then:

```text
Create a move plan. For each proposed folder, list which files would move there. Anything uncertain should go into REVIEW instead of being guessed. Do not move anything yet.
```

Then:

```text
Proceed with the move plan. Do not delete anything. Put uncertain files into REVIEW. After moving, show me what changed.
```

### After

The desktop became:

```text
Desktop/
  Images/
  PDFs/
  Screenshots/
  Receipts/
  Drafts/
  REVIEW/
```

### Output

```text
Moved 183 screenshots into Screenshots.
Moved 72 PDFs into PDFs.
Moved 41 likely receipt files into Receipts.
Moved 63 image files into Images.
Moved 19 draft documents into Drafts.
Moved 22 uncertain files into REVIEW.
Deleted nothing.
```

### What The User Still Had To Do

Open the `REVIEW` folder and decide what mattered. Claude Code organized the mess. It did not replace judgment.

## Example 2: Voice Note Dump To Three Blog Drafts

### Before

The user had seven voice memo transcripts from walks. Each transcript had rambling thoughts about work, AI tools, career change, and learning in public.

The ideas were useful, but they were not drafts.

### Prompt Used

```text
Inspect the voice-notes folder. Do not edit anything. Tell me how many transcript files are here and summarize the main idea in each one.
```

Then:

```text
Based on these transcripts, identify the three strongest draft ideas. Explain why each is strong, who it is for, and what format it should become.
```

Then:

```text
Create outlines for the three strongest ideas. Preserve my point of view and plain speaking style. Do not write the full drafts yet.
```

Then:

```text
Write first drafts from the approved outlines. Keep my voice. Clean up rambling, but do not make it sound polished in a fake way. Save them as draft-01.md, draft-02.md, and draft-03.md.
```

### After

The folder became:

```text
voice-notes/
  original-transcripts/
  draft-01.md
  draft-02.md
  draft-03.md
  voice-check.md
```

### Output

```text
Draft 1: Why non-technical people freeze when tools get powerful
Draft 2: What restaurant operations taught me about AI workflows
Draft 3: The difference between using AI and hiding behind AI
```

### What The User Still Had To Do

Read the drafts out loud. Anywhere it sounded too clean, the user asked Claude Code to bring back the original phrasing.

## Example 3: Years Of Expense PDFs To A Tracked Spreadsheet

### Before

The user had years of invoice and receipt PDFs in one folder. Some were scans. Some were downloaded invoices. Some had unclear filenames.

The goal was not accounting perfection. The goal was a usable review table.

### Prompt Used

```text
Inspect the PDFs in this folder. Do not rename, move, edit, or delete anything. Tell me how many PDFs are here and what type of documents they appear to be.
```

Then:

```text
Based on these PDFs, suggest the fields worth extracting. Include only fields that are likely to appear consistently. Do not extract data yet.
```

Then:

```text
Extract data from five sample PDFs first. Put the results in a markdown table. Include a confidence note for any field that is unclear.
```

Then:

```text
Extract the approved fields from all PDFs. Save the result as extracted-data.md. Add a Needs Review column for anything uncertain.
```

### After

The folder became:

```text
expense-pdfs/
  PDFs/
  extracted-data.md
  needs-review.md
```

### Output

```text
Extracted 214 rows.
Flagged 37 rows as Needs Review.
Left 12 unclear totals blank instead of guessing.
Created a manual verification checklist.
```

### What The User Still Had To Do

Check the flagged rows against the original PDFs. The table made review faster. It did not make the numbers automatically trustworthy.

## The Pattern

The best workflows all follow the same shape:

1. Inspect first.
2. Make a plan.
3. Review the plan.
4. Change files only after approval.
5. Summarize what changed.
6. Manually check anything important.

That is the whole game.
