---
name: critic-markup
description: >
  Review, proofread and revise Markdown and Quarto
  documents using CriticMarkup to track proposed
  editorial changes without losing the original text.
---

# CriticMarkup

## Purpose

Make editorial changes transparent, reversible
and easy to review.

## Syntax

- Addition: {++new text++}
- Deletion: {--old text--}
- Substitution: {~~old text~>new text~~}
- Comment: {>>comment<<}
- Highlight: {==text==}

## Instructions

1. Read the original document.
2. Load relevant language and writing skills.
3. Identify necessary improvements.
4. Mark all proposed changes using CriticMarkup.
5. Preserve the original meaning and factual content.
6. Validate the markup before completing the task.

## Editing rules

- Never silently replace original prose.
- Prefer small, precise substitutions.
- Avoid marking entire paragraphs when only a few
  words need changing.
- Do not nest CriticMarkup expressions.
- Preserve YAML headers.
- Preserve R and Python code chunks.
- Preserve inline executable code.
- Preserve LaTeX equations.
- Preserve citations and cross-references.
- Preserve Quarto shortcodes and fenced divs.
- Do not modify existing CriticMarkup without
  explicit instructions.

## Comments

Use comments to explain substantial changes,
ambiguities or alternative formulations.

Do not comment on every minor correction.

## Quarto rendering

Render proposed changes:

    quarto render FILE -M critic-mode=markup

Render the original:

    quarto render FILE -M critic-mode=original

Render the revised version:

    quarto render FILE -M critic-mode=edited

## Safety

Never accept or reject proposed changes permanently
without explicit user approval.

Do not commit or push changes automatically.
