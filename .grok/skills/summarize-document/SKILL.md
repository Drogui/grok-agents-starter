---
name: summarize-document
description: >
  Summarize a long document, especially a compliance, policy, or technical
  document, into a sourced brief of purpose, scope, requirements, exceptions,
  and gaps. Use when the user asks to summarize, brief, or condense a document,
  policy, standard, or specification, or when they run /summarize-document.
metadata:
  short-description: Summarize a long document
---

# Summarize document

Write a brief a reader can act on without opening the full document. The source is the authority. Quote obligations in the document's terms, and cite the section or heading when the source has one.

## Steps

1. Get the source. Read a path the user gives. Use pasted text or an attached file when that is what they provided. If they gave no document, ask for a path or a paste and stop.
2. If the file is long, read it in sections. Keep notes per section, then write the brief from those notes. Name any part you could not read.
3. Classify the document as compliance, policy, technical, or other, and use the matching emphasis below.
4. Write the brief in the output shape. Separate what the document says from inference, and label inference as such.
5. Keep the brief shorter than the source. Prefer a tight list over a paraphrase of every paragraph.

Emphasis by type:

- **Compliance and policy.** Who is bound, what they must do, deadlines, exceptions, definitions that change a duty, and consequences if stated.
- **Technical.** Purpose, constraints, interfaces, dependencies, and failure behavior. Include requirements only when the document states them.
- **Other.** Purpose, the decisions or facts a reader needs, and anything time-bound.

## Output

```markdown
# Summary: {title}

**Type:** compliance | policy | technical | other
**Source:** filename, version, effective date, owner — only fields the document states

## In brief

Three to six sentences: what the document is, who it binds, and the outcome it requires.

## Scope

Who and what it covers, and what it excludes.

## Requirements

1. **{requirement, in the document's terms}**
   - Who must act: {role, or "Not stated"}
   - Source: {section or heading}
   - When: {deadline or condition, or "Not stated"}

## Exceptions and definitions

Terms that change the meaning of a requirement, and stated exceptions.

## Technical notes

Interfaces, constraints, dependencies, and failure behavior. Omit this section when the document is not technical.

## Gaps

Ambiguities, missing owners, conflicting statements, and sections not read. If none, say so.
```

Leave a field out of **Source** when the document does not state it. Do not replace a missing owner, date, or threshold with a typical value from other documents.
