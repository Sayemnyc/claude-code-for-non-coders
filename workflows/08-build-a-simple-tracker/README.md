# Build A Simple Tracker

## What this does

Builds a simple local tracker for applications, outreach, clients, projects, habits, or anything else you need to follow up on.

## Who this is for

Someone tracking things in their head, across sticky notes, or in a messy spreadsheet they do not trust.

## What you need before starting

- Claude Code installed
- A clear thing you want to track
- A preference for markdown or a simple local command line tool

## Time required

45 to 90 minutes.

## The workflow

### Step 1: Define the tracker

Prompt to use:

```text
Help me design a simple tracker for [THING I TRACK]. Ask me for the minimum fields needed. Do not create files yet.
```

What you should see:

A short list of fields, not a huge database plan.

### Step 2: Pick the format

Prompt to use:

```text
Compare two options for this tracker: a markdown table and a simple local command line tool. Explain which one is better for my use case and why.
```

What you should see:

A recommendation you can understand.

### Step 3: Create the first version

Prompt to use:

```text
Create the simplest working version of this tracker. Include sample entries and clear instructions for adding a new entry. Keep it local and easy to edit.
```

What you should see:

A usable tracker file or tiny local workflow.

### Step 4: Add status rules

Prompt to use:

```text
Add simple status rules so I know what needs attention next. Keep the statuses limited to five or fewer.
```

What you should see:

Statuses like New, Contacted, Waiting, Follow Up, Closed.

### Step 5: Make it usable weekly

Prompt to use:

```text
Add a weekly review section that shows what I should update, follow up on, and archive.
```

What you should see:

A tracker you can use without remembering the system.

## What to do when it goes wrong

- If it builds something too technical, say: `Wrong. Make this usable by a non-developer. No complex setup.`
- If there are too many fields, say: `Cut this to the minimum fields I will actually update.`
- If it creates code you do not understand, say: `Explain every file and command in plain English.`

## How to adapt this for your own work

Track job applications, outreach, prospects, content ideas, invoices, workouts, or study sessions. The best tracker is the one you update when you are tired.
