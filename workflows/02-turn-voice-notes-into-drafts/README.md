# Turn Voice Notes Into Drafts

## What this does

Turns rough voice memo transcripts into clean first drafts while preserving your voice.

## Who this is for

Someone who records ideas while walking, driving, working, or thinking out loud but never turns those notes into publishable drafts.

## What you need before starting

- Claude Code installed
- One or more transcript files in `.txt` or `.md` format
- A clear target format, such as blog post, LinkedIn post, email, or script

## Time required

20 to 45 minutes per batch.

## The workflow

### Step 1: Put transcripts in one folder

Create a folder called `voice-notes` and put your transcript files there.

Prompt to use:

```text
Inspect the voice-notes folder. Do not edit anything. Tell me how many transcript files are here and summarize the main idea in each one.
```

What you should see:

Claude Code lists each transcript and gives a rough summary.

### Step 2: Choose the strongest idea

Prompt to use:

```text
Based on these transcripts, identify the strongest draft idea. Explain why it is strong, who it is for, and what format it should become.
```

What you should see:

A recommendation that connects the transcript to a real reader.

### Step 3: Create a draft outline

Prompt to use:

```text
Create an outline for the strongest idea. Preserve my point of view and plain speaking style. Do not write the full draft yet.
```

What you should see:

A simple outline with a hook, main points, examples, and ending.

### Step 4: Write the first draft

Prompt to use:

```text
Write the first draft from this outline. Keep my voice. Clean up rambling, but do not make it sound polished in a fake way. Save it as draft-01.md.
```

What you should see:

A markdown draft that sounds like a cleaned-up version of the transcript.

### Step 5: Ask for a voice check

Prompt to use:

```text
Compare draft-01.md to the original transcript. Tell me where the draft sounds like me and where it sounds too generic.
```

What you should see:

A useful critique before you publish or revise.

## What to do when it goes wrong

- If the draft sounds generic, say: `Rewrite this with more of my original phrasing and less polished language.`
- If it loses the point, say: `Go back to the transcript and identify the core frustration or story first.`
- If it adds claims you did not make, say: `Remove anything that is not supported by the transcript.`

## How to adapt this for your own work

Use this for Substack drafts, LinkedIn posts, video scripts, podcast notes, or offer ideas. The trick is to ask for an outline before the draft. That keeps the idea from getting flattened too early.
