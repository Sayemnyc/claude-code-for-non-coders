![Claude Code for Non-Coders banner](assets/banner.svg)

# Claude Code for Non-Coders

![License](https://img.shields.io/badge/license-MIT-8A4A32)
![Workflows](https://img.shields.io/badge/workflows-9-D9855B)
![Made for](https://img.shields.io/badge/made%20for-non--technical--users-8FAE8B)

Claude Code playbook for non-developers. Written by Sayem Islam, a restaurant operator turned builder, for people who want to use Claude Code for real work without pretending they are programmers.

This repo is for writing automation, file organization, personal tooling, content workflows, simple trackers, and the kind of everyday computer work that eats hours when you are doing it by hand.

> [!NOTE]
> I am not a developer. I am a restaurant operator who learned Claude Code by doing. If these playbooks save you hours, star the repo.

## Who This Is For

This is for non-technical people who know their work is repetitive but do not know how to turn that frustration into a usable workflow.

You are in the right place if you have a messy downloads folder, voice notes you never turn into drafts, PDFs you need to pull data from, client follow-ups you track by hand, or weekly tasks you keep avoiding because the setup feels too technical.

## Who This Is Not For

This is not a software engineering course. It will not teach advanced coding patterns, deployment pipelines, architecture, or how to become a professional developer.

If you already live in the terminal every day, these walkthroughs will feel slow. That is the point. They are written for the person opening Claude Code and thinking, "What am I allowed to click without breaking something?"

## The 9 Workflows

| # | Workflow | What You Get |
|---|---|---|
| 1 | [Organize a Messy Folder](workflows/01-organize-a-messy-folder/) | Sort a chaotic desktop or downloads folder into meaningful folders without deleting anything. |
| 2 | [Turn Voice Notes Into Drafts](workflows/02-turn-voice-notes-into-drafts/) | Turn rough transcripts into clean first drafts that still sound like you. |
| 3 | [Build a Personal Knowledge Base](workflows/03-build-a-personal-knowledge-base/) | Move scattered notes into a simple linked markdown folder. |
| 4 | [Weekly Content Batch](workflows/04-weekly-content-batch/) | Turn one idea into platform-specific posts for the week. |
| 5 | [Clean Up Old Files](workflows/05-clean-up-old-files/) | Find stale files safely before you decide what to delete. |
| 6 | [Rename Everything Consistently](workflows/06-rename-everything-consistently/) | Apply a clean naming system to photos, documents, or work files. |
| 7 | [Extract Data From PDFs](workflows/07-extract-data-from-pdfs/) | Pull invoice, receipt, or form details into a spreadsheet or markdown table. |
| 8 | [Build a Simple Tracker](workflows/08-build-a-simple-tracker/) | Create a local tracker for applications, outreach, clients, or habits. |
| 9 | [Automate a Boring Task](workflows/09-automate-a-boring-task/) | Build a small automation you understand and control. |

## How To Use This Repo

Start with the guides. Do not skip the safety guide. Claude Code is powerful, and powerful tools need adult supervision.

Read these first:

1. [Getting Started](guides/GETTING_STARTED.md)
2. [First Hour](guides/FIRST_HOUR.md)
3. [Safety for Non-Devs](guides/SAFETY_FOR_NON_DEVS.md)
4. [When Claude Code Gets Weird](guides/WHEN_CLAUDE_CODE_GETS_WEIRD.md)
5. [Common Mistakes](guides/COMMON_MISTAKES.md)

Then pick one workflow that matches a real problem you have today. Not a theoretical one. A real folder, real notes, real files, real mess.

## Quick Start

Install Claude Code from your terminal:

```bash
npm install -g @anthropic-ai/claude-code
```

What that means: `npm` is a tool that installs command line apps. This command installs Claude Code globally, which means your computer can open it from any folder.

Go to a safe test folder:

```bash
mkdir claude-code-test
cd claude-code-test
claude
```

What that means: `mkdir` creates a folder. `cd` moves you into that folder. `claude` opens Claude Code there.

For your first workflow, try [Organize a Messy Folder](workflows/01-organize-a-messy-folder/). Use a copy of a folder, not your real desktop.

## Why I Built This

Every tutorial I found was written by engineers for engineers. The assumptions were everywhere. Use this command. Check this config. Fix the path. Easy.

Wrong. It is only easy once you already know what the words mean.

This repo is the guide I wanted when I was learning by doing after years of running restaurants, not writing software.

## Author

**Sayem Islam**  
Builder in New York. Fifteen years running restaurants, now building with AI tools. Writing for people who learned by doing.

- GitHub: [@sayemnyc](https://github.com/sayemnyc)
- Website: [mysecondact.io](https://mysecondact.io)

## Related Repos

- [claude-skills-for-writers](https://github.com/sayemnyc/claude-skills-for-writers)
- [claude-skills-toolkit](https://github.com/sayemnyc/claude-skills-toolkit)
- [claude-code-starter](https://github.com/sayemnyc/claude-code-starter)
- [prompt-engineering-patterns](https://github.com/sayemnyc/prompt-engineering-patterns)

## Start Here

Read [Safety for Non-Devs](guides/SAFETY_FOR_NON_DEVS.md), then run the messy folder workflow on a copy of a real folder.
