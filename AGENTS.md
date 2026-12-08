# Agents

This repository is a starter for Grok Build skills. A skill is a reusable procedure in `.grok/skills/<name>/SKILL.md`. Grok loads the skills in this repo when the folder is trusted, and follows a skill when the task matches its description or the user runs its slash command.

## Purpose

Keep shared, project-scoped skills in version control. The skills here are working examples to run as-is or copy:

- `summarize-document` turns a long document, especially a compliance, policy, or technical document, into a sourced brief.
- `apex-page-description` writes a structured description of an Oracle APEX page or a Power Apps screen from an export, a control list, or a screenshot.

Add a new procedure by copying a skill folder. One workflow per skill.

## How to use the skills

Start Grok Build from the repo root with `grok`. Trust the folder so project skills load.

Run a skill by name. Pass the source after the command, or attach it with `@`:

- `/summarize-document` with a file path or an attached document
- `/apex-page-description` with the page or screen name and its export, notes, or screenshot

A plain request is enough when it matches a skill description. Examples: "Summarize the access-control policy" and "Describe APEX page 42".

`grok inspect` lists the skills Grok discovered. Skills in this repo show up as project skills.

## Conventions

- Put each skill at `.grok/skills/<name>/SKILL.md`.
- Use a `name` of lowercase letters, digits, and hyphens, and use the same name for the folder.
- In `description`, state what the skill does, when to use it, and the slash command.
- Write the skill body as steps and an output shape for the agent. Keep the human introduction in `README.md`.
- Treat the source the user provides as the authority. Leave unknown facts unknown.
- Keep secrets, dependency trees, and build output out of context. The patterns are in `.grokignore`.
