# Build A Personal Knowledge Base

## What this does

Turns scattered notes into a simple markdown folder with useful links between ideas.

## Who this is for

Someone with notes spread across apps, random text files, saved articles, voice note summaries, and half-finished ideas.

## What you need before starting

- Claude Code installed
- A folder of exported notes or copied markdown files
- A willingness to start simple

## Time required

60 to 90 minutes for the first pass.

## The workflow

### Step 1: Collect notes in one folder

Put copied or exported notes into a folder called `notes-inbox`.

Prompt to use:

```text
Inspect notes-inbox. Do not edit anything. Group these notes by topic and tell me which notes seem related.
```

What you should see:

A topic map of your notes.

### Step 2: Ask for a simple structure

Prompt to use:

```text
Suggest a simple markdown knowledge base structure. Use no more than six top-level folders. Do not move or edit files yet.
```

What you should see:

A structure such as `Ideas`, `Projects`, `People`, `Resources`, `Writing`, and `Archive`.

### Step 3: Create index notes

Prompt to use:

```text
Create a plan for index notes that would help me navigate this knowledge base. Include one home note and one index note per major topic. Do not create files yet.
```

What you should see:

A list of planned index files and what each one should contain.

### Step 4: Build the first version

Prompt to use:

```text
Create the knowledge base structure and index notes. Move copied notes into the right folders. Do not delete originals unless they are exact duplicates inside this test folder.
```

What you should see:

Folders, index notes, and organized markdown files.

### Step 5: Add links

Prompt to use:

```text
Add useful markdown links between related notes. Keep the links practical. Do not over-link every phrase.
```

What you should see:

Notes with links to related notes and topic indexes.

## What to do when it goes wrong

- If the structure is too big, say: `Reduce this to four top-level folders.`
- If it over-links everything, say: `Only link notes that someone would naturally want to read next.`
- If it changes your writing too much, say: `Preserve the original note text. Only add headings and links.`

## How to adapt this for your own work

This works well with Obsidian because markdown links are portable. Start with navigation before beauty. A knowledge base you can actually use beats a perfect system you abandon.
