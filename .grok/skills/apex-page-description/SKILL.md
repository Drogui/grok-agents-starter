---
name: apex-page-description
description: >
  Write a clear, structured description of an Oracle APEX page or a Power Apps
  screen from an export, a control list, or a screenshot. Use when the user
  asks to describe, document, or explain an APEX page or a Power Apps screen,
  or when they run /apex-page-description.
metadata:
  short-description: Describe an APEX page or Power Apps screen
---

# APEX page and Power Apps screen description

Write one description a developer, tester, or business owner can use without opening the builder. Describe only controls, processes, and rules present in the source. If a fact is missing, write "Not stated".

## Steps

1. Get the source. Accept an APEX page export (SQL, YAML, or a readable export), a Power Apps screen definition or control list, a written inventory, or a screenshot. Read files and images the user points to. If they name a page and provide no source, ask for an export, a control list, or a screenshot and stop.
2. Detect the platform from the source. Use Oracle APEX terms or Power Apps terms to match. If the source contains more than one page or screen, describe each one separately.
3. Extract the items in the checklist for that platform, then fill the output shape.
4. For a screenshot, describe only what is visible. Mark anything off-screen as not visible.

### Oracle APEX

Collect the page id, name, alias, and mode. Then regions in visual order. Then items (name, label, type, source, required), buttons and their actions, validations, processes (type and process point), dynamic actions (event and effect), and branches. Note an authorization scheme when the export names one.

### Power Apps

Collect the screen name. Then controls in visual order (label or name, type, default, Visible, DisplayMode). Then formulas that matter: OnVisible, OnSelect, OnChange, Items, and Text. Then data sources, collections, variables, and navigation (`Navigate`, `Back`).

## Output

```markdown
# {App} — {Page or screen name}

**Platform:** Oracle APEX | Power Apps
**Identifier:** {page number or screen name}
**Type:** form | report | dashboard | dialog | navigation | other

## Purpose

One short paragraph: what the user does here and when they open it.

## Who uses it

{Role, or "Not stated"}

## How you arrive and leave

- **Entry:** {how the user gets here, or "Not stated"}
- **Primary actions:** {button or control, and where it goes}
- **Back or cancel:** {control, or "None shown"}

## Layout

Regions or groups, in the order a user sees them.

## Fields and controls

- **{Label}** — {control type}; required: {yes/no/not stated}; source: {binding or item source}; behavior: {default, visibility, or read-only, when stated}

## Rules and processing

One line each: trigger, what it checks or does, and what the user sees on failure. If the source shows none, say so.

## Data

Tables, queries, collections, connectors, or items, using the names in the source.

## Notes

What a tester should try, or a dependency a developer should check before changing the screen. Omit this section when there is nothing to add.
```

Use the app name only when the source states it. Otherwise use the page or screen name as the title.
