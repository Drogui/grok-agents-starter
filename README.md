# Grok agents starter

A starter repository for Grok Build skills. It holds two example skills and the project instructions Grok reads while you work in this folder.

This repository was created as a first project with Grok Build.

## Contents

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | What this repo is for, and how to use the skills |
| `.grok/skills/` | Project skills. Each skill is a folder with a `SKILL.md` |
| `.grokignore` | Gitignore-style patterns for files Grok should skip |

### Skills

- **summarize-document** summarizes a long document, with extra care for compliance, policy, and technical material. Run `/summarize-document` and point it at the file.
- **apex-page-description** writes a clear, structured description of an Oracle APEX page or a Power Apps screen. Run `/apex-page-description` and provide an export, a control list, or a screenshot.

## Use it with Grok Build

1. Install Grok Build and sign in.
2. Open a terminal in this folder and run `grok`.
3. Trust the folder when asked. Project skills load in a trusted folder.
4. Run `/summarize-document` or `/apex-page-description`, or describe the task in your own words.

Run `grok inspect` to confirm Grok discovered the skills.

To add a skill, create `.grok/skills/<name>/SKILL.md`. Put `name` and `description` in the frontmatter, then the steps the agent should follow. Grok reloads skills when those files change.

## Ignore file

`.grokignore` uses gitignore syntax. It keeps secrets, local environments, dependency folders, and build output out of the files Grok reads for context. Add a pattern when a file should stay on disk and stay out of the conversation.
