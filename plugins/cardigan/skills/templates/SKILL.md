---
name: templates
description: "Use, save or tidy templates: a card, checklist, project or board kept to start from again. Use when the same work comes round again."
---

<!-- Written by npm run plugin:build from app/lib/mcp/guides/templates.ts. Edit the guide there. -->

# Templates for work that repeats

A template is work saved to start from again: a card, a checklist, a project or a whole board. Cardigan also has a few of its own
(a weekly newsletter, an investor update), which any workspace can use.

## Find one

fetch `templates` lists the templates of the workspace with each one's id, its kind, what it holds and whether the person can change it,
and Cardigan's own at the end. fetch `template:<id>` says what one makes, by the titles in it. Neither shows a card's text. Only the
templates of the workspace the person is working in are there.

## Use one

Draft `template.use` with the template's `templateId` and where it goes, one place for its kind:

- A card template makes a card: `projectId`, and `column` if it should not start in the first one.
- A checklist template adds its checklist to a card: `cardId`.
- A project template makes a project on a board: `boardId`, with `name` and `start` (a day, YYYY-MM-DD) if they gave them.
- A board template makes a new board: `name` and `start`, no place.

Every date moves to keep its distance from the start day. To change a word the template uses ("Acme" for the new client's name),
add `fill`: a list of `{ "from": "Acme", "to": "Birch" }`. It changes titles, steps and text everywhere the word appears, and only the new work.

It waits for the person like any draft. Say in one sentence which template, where it goes and what it will make. The person's own Undo
takes a card or checklist back (Ctrl+Z), and a project or board by its line in History.

## Save one

Draft `template.save` with one of `cardId` (add `checklistId` to save only that checklist), `projectId` or `boardId`. Only an Admin of the board
saves a template from it. It keeps the work's structure and what a template keeps, and never files, comments, costs or who did what.

## Tidy

`template.rename` (`templateId`, `name`), `template.duplicate` and `template.delete` each take the template's `templateId`, and each is for an
Admin of the board it came from. Delete is not final: History keeps the template and its Undo brings it back. Cardigan's own cannot be renamed or deleted;
duplicate one to make the workspace's own copy.

## When it will not work

Say what is in the refusal, in the person's words: a template of another workspace is not offered, an Editor can use templates but not save them, and
a Viewer cannot make anything.

<!-- guide version 334cc3c6c7 -->
