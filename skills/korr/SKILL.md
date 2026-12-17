---
name: critic-markup
description: >
  Review, proofread and revise Markdown and Quarto
  documents using CriticMarkup syntax.
---

# Syntax

## Highlighting

`{==Highlighted text==}` {==Highlighted text==}

`{== Highlighted text with a comment==}{>>First comment<<}` {== Highlighted text with a comment==}{>>First comment<<}

`{>>Single comment <<}` {>>Single comment <<}

## Addition

`{++This is added text++}` {++This is added text++}

`{++This is added text with some removed++}{-- removed--}` {++This is added text with some removed++}{-- removed--}

## Deletion

`{--This is removed text--}` {--This is removed text--}

`{--This is removed text with some added--}{++added ++}` {--This is removed text with some added--}{++added ++}

## Replacement

`{~~This is original text~> this is the replacement~~}` {~~This is original text~> this is the replacement~~}

# Rules

- Render the file after the changes been made
- Never delete original content, just add things to the file.
