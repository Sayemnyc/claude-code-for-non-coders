# Extract Data From PDFs

## What this does

Pulls useful details from PDFs into a spreadsheet-style table or markdown file.

## Who this is for

Someone with invoices, receipts, forms, statements, or application PDFs who needs the important fields in one place.

## What you need before starting

- Claude Code installed
- A folder of PDFs copied into a test folder
- A list of fields you want to extract

## Time required

45 to 90 minutes, depending on the number and quality of PDFs.

## The workflow

### Step 1: Inspect the PDFs

Prompt to use:

```text
Inspect the PDFs in this folder. Do not rename, move, edit, or delete anything. Tell me how many PDFs are here and what type of documents they appear to be.
```

What you should see:

A count and a plain English summary of the PDFs.

### Step 2: Define the fields

Prompt to use:

```text
Based on these PDFs, suggest the fields worth extracting. Include only fields that are likely to appear consistently. Do not extract data yet.
```

What you should see:

Fields like date, vendor, invoice number, total, category, due date, or notes.

### Step 3: Extract a small sample

Prompt to use:

```text
Extract data from three sample PDFs first. Put the results in a markdown table. Include a confidence note for any field that is unclear.
```

What you should see:

A sample table you can verify manually.

### Step 4: Extract the full batch

Prompt to use:

```text
Extract the approved fields from all PDFs. Save the result as extracted-data.md. Add a Needs Review column for anything uncertain.
```

What you should see:

A full table with review flags.

### Step 5: Verify the numbers

Prompt to use:

```text
Create a manual verification checklist for extracted-data.md. Tell me which rows need the most review and why.
```

What you should see:

A review plan before you trust the data.

## What to do when it goes wrong

- If it cannot read a PDF, say: `Mark this PDF as Needs Review and move on.`
- If fields are missing, say: `Leave blank fields empty. Do not invent data.`
- If totals look wrong, say: `Show the source text you used for each questionable total.`

## How to adapt this for your own work

Use this for expense reviews, client invoices, receipt tracking, forms, or research PDFs. Always sample first. Bad PDF extraction at scale creates a confident mess.
