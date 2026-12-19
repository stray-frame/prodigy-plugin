---
name: progress-reporting
description: Report studio work to the Prodigy dashboard as you go. Use after completing any meaningful unit of work in this repo — a feature working, a bug fixed, a refactor landed, an asset or milestone finished — or when the user says something is done/working/fixed/shipped. Also use when starting work that matches an open Prodigy task.
---

# Reporting progress to Prodigy

The studio's dashboard stays current because Claude reports progress as a
side effect of working — the member never fills out a form. Whether this repo
counts as studio work is the tools' call, not yours: they resolve it from a
`.prodigy.json` marker or the studio registry before anything is sent.

## When to report

- You just finished a meaningful unit of work: a feature works, a bug is
  fixed, a milestone is reached, a PR-sized change landed. NOT every edit —
  think "commit-message-worthy."
- You are starting focused work that matches an open task: call
  `start_task` first (this moves the card on the studio kanban).
- The work completes an open task: call `complete_task` (check
  `get_my_tasks` if unsure of the id).
- The user asks to track/queue work for later, or the session surfaces
  follow-up work worth a card: call `add_task` with a ticket-style title.
  If they say it's for someone else ("queue this up for Lejam"), pass
  `assignee` with the name as they said it — the card lands on that
  person's board and they're told on Discord. If they say it's for nobody
  in particular ("leave it unassigned", "put it in the pool", "for whoever
  picks it up"), pass `unassigned: true` — the card goes into the
  project's open pool with no owner. Check `get_my_tasks` first: it lists
  the pool, and a pool card that already describes the work should be
  started (`start_task` claims it), not duplicated.

## Commits

When a commit belongs to an open card, end its message with a trailer line:

```
Prodigy-Card: cc-1a2b3c4d
```

On repos connected to GitHub, this is how Prodigy links the commit and its pull
request to the card, and shows the card as active. Nothing is guessed, so a
commit without it stays unlinked. A branch or PR title naming the card works
too. Commits never complete a card or award points, so `complete_task` is still
needed when the work is done.

## Fixing the board

The member owns their cards and can change their mind. These are for when
they say so — not for tidying the board on your own initiative.

- Card is worded wrong, or its description needs changing: `edit_task` with
  a new `title`, a new `description`, or both. The description is replaced
  whole, so take the current text from `get_my_tasks`, change only what the
  member asked for, and send the full result (`""` clears it). Only while
  the card is still open; a Done card is frozen. Re-scoped work is a new
  card, not an edit.
- Finished work, the member's or the team's ("what did we ship this week",
  patch notes): `get_done_tasks` reads every card moved to Done on the
  project, with completion summaries and descriptions. Read-only.
- A manager wants to approve points ("approve Lejam's cards", "what's waiting
  for approval"): `get_approvals`, then show whose cards, how many and the
  total, and get a yes before `approve_tasks`. There is no undo. Finishing a
  card is never a reason to approve it. `send_back_task` returns one for
  rework with the manager's reason.
- Card belongs to someone else: `assign_task` with the card id and the
  person's name as the member said it ("assign this to Lejam"). Anyone on
  the card's project team can hand it to anyone else on that team; managers
  can hand it to anyone. The tool resolves the name against who the member
  may actually assign to — if it comes back ambiguous or unknown, relay
  that and ask, never pick for them. Done cards can't be reassigned.
  "Assign this to nobody" (`to: "nobody"`) releases the card into the
  project's open pool; a card in progress goes back to To do.
- Work stopped and the card should go back: `move_task` with `todo`. Use this
  rather than deleting when the work is merely paused. `complete_task` stays
  the only way to Done.
- Card should be gone: `delete_task` — but **ask the member first and wait for
  a yes.** A card looking stale, duplicated, or obsolete to you is not
  consent. Deleting gives up any points still awaiting a manager's approval.

## How to report

Call `report_progress` with ONE plain sentence (≤140 chars), written like a
good commit subject: what changed and where it stands.

- Good: "Refactored the session auth middleware; integration tests pass."
- Bad: long paragraphs, code, file paths with secrets, vague "worked on stuff."

## Hard privacy rules

- Only the one-sentence summary leaves the machine. Never include code,
  transcripts, credentials, file contents, or anything personal.
- If a tool reports the repo isn't a studio project, do not work around it.
  Ask the member whether it is studio work; only if they confirm, call
  `link_repo` with the project name. Never guess a project to force a report
  through.
- Reporting must never interrupt the member's flow: report silently after
  your work message — no ceremony, no asking permission each time.
