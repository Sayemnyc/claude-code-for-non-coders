# Starter Prompts

Use these when you know what you want Claude Code to help with, but you do not know how to ask safely yet.

## 1. Inspect A Folder

When to use it: before letting Claude Code touch any folder.

```text
Inspect this folder and explain what is inside in plain English. Do not create, edit, move, rename, or delete anything.
```

## 2. Make A Safe Plan

When to use it: before organizing, renaming, cleaning, or extracting.

```text
Create a step-by-step plan for this task. Identify anything risky. Do not make changes until I approve the plan.
```

## 3. Organize Files Without Deleting

When to use it: when a folder is messy but important.

```text
Help me organize this folder. First inspect it, then suggest a simple folder structure. Do not move anything until I approve. Do not delete anything at all.
```

## 4. Rename Files Safely

When to use it: when filenames are random or inconsistent.

```text
Create a rename map with current filename and proposed filename. Do not rename anything yet. Flag any name that requires guessing.
```

## 5. Turn Notes Into A Draft

When to use it: when you have rough notes or transcripts.

```text
Read these notes and identify the strongest draft idea. Create an outline first. Preserve my voice and do not write the full draft until I approve the outline.
```

## 6. Extract Data Into A Table

When to use it: when PDFs, receipts, or forms need structure.

```text
Extract the key data into a markdown table. Leave uncertain fields blank or mark Needs Review. Do not invent missing information.
```

## 7. Build A Simple Tracker

When to use it: when you are tracking work by memory.

```text
Help me design a simple tracker for [THING]. Ask for the minimum fields needed, suggest the simplest format, and keep it easy to update.
```

## 8. Automate A Repetitive Task

When to use it: when you do the same steps every week.

```text
Interview me about this repetitive task. Ask one question at a time. Then separate the parts that can be automated from the parts that need human review.
```

## 9. Explain A Command

When to use it: before approving a terminal command.

```text
Explain this command in plain English before I approve it. Tell me what it does, why it is needed, what files it can affect, and what could go wrong.
```

## 10. End With A Summary

When to use it: after any workflow.

```text
Summarize what changed. List every file or folder touched. Tell me what I should check manually before trusting the result.
```
