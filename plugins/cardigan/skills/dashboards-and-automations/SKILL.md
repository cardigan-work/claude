---
name: dashboards-and-automations
description: "Make a Cardigan dashboard or automation from the person's words, send a bigger ask as one draft, or write a regular report onto a card. Use when the person asks for a dashboard, a rule that acts when a card moves or on a schedule, several changes at once, or a weekly summary."
---

<!-- Written by npm run plugin:build from app/lib/mcp/guides/dashboards-and-automations.ts. Edit the guide there. -->

# Dashboards, automations, bigger asks and reports

## A dashboard

1. fetch `dashboards` gives the person's dashboards and every widget: what it shows, its widths, its settings and the
   plain words it answers ("overdue", "who is busy").
2. Pick the few widgets asked for, in reading order, and filter them to what they named: a project
   (`projectIds`), a board (`boardIds`) or a person.
3. Draft `dashboard.create` with propose_additions: `workspaceId`, `name`, `boardIds`, `widgets`. "Shared with the
   team" is `shared: true`, which everyone in the workspace sees.
4. To share one of their own, or make it private again, draft `dashboard.update` with `shared`. One someone else made
   stays theirs: say who made it.
5. "Which cards are behind that number?" is fetch `dashboard:<id>:<widget id>`, the figure's list; add `:<segment>` for one bar, slice or `:overdue`.
6. `dashboard.delete` (to Trash for 30 days), `dashboard.restore` and `dashboard.add_guest` (with `email`, for
   someone outside the workspace) each take `workspaceId` and `dashboardId`.

## An automation

An automation is a board's rule: when something happens (the trigger), if the card matches (the conditions), do these
steps.

1. fetch `rules:<board id>` gives the rules there, the ready-made ones, and every trigger, condition and step with its
   fields. Check a like rule is not already there.
2. Draft `automation.create` with propose_changes: `boardId`, `name`, `trigger`, `conditions` and `actions`. "A due
   date 2 days from now" is the step `card.set_due` with `inDays: 2`. "Every Monday at 9" is the trigger `scheduled` with `cadence: "weekly"`, `weekday: 1` and
   `hour: 9`, and its steps act on every card the conditions match.
3. It always waits for an Admin of the board: say so, and what it will do, in one sentence.
4. A ready-made rule that fits is one step: `automation.run` with its `starterId` and the `boardId`.
5. "Did it run, and why not on #2101?" is fetch `rules:<rule id>`: its matching cards and last runs, with what each
   changed or why it stopped. An Admin of the board reads it.
6. `automation.delete` moves a rule to Trash for 30 days and `automation.restore` brings it back; `automation.copy`
   makes a copy, switched off; `automation.set_owner` puts another Admin of the board in charge. Each takes `ruleId`.
7. "Run it on the cards already there" is `automation.run_on_cards` with `ruleId`, under one Undo.

## A bigger ask

When the person asks for several things at once ("set up the launch board, with a column for QA, a rule for it and a
dashboard"), draft them in order in one propose_changes draft: one approval, one Undo. Give a change `as` and write `{ "ref": "<as>" }` where a later change needs what it makes. A
dashboard, or a run on the cards there, goes in a draft of its own.

## A regular report

Cardigan sends no report of its own. When the person wants a weekly or monthly summary ("set up a weekly summary of the
Acme board"):

1. Offer to keep it on your own schedule, if this app has scheduled tasks. Say what it will cover and when.
2. Each time, read where_things_stand for that board and write the summary as a comment on a card the person chooses,
   or a new card, with propose_additions. It waits for them like any draft, unless they let comments through.
3. If this app has no scheduled tasks, say so, and offer to write it whenever they ask.

<!-- guide version 86508a93d0 -->
