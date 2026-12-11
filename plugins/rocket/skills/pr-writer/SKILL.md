---
name: pr-writer
description: Generate a self-contained, English, product-first PR description (What, Behavior table, Implementation) a non-technical reader can follow. Use this skill whenever the user invokes "/rocket:pr-writer", "/rocket:pr-writer rebase" (pick which commits since the default branch define the scope), asks for a pull request description, a PR summary, a PR body, says "write a PR description", "rédige une description de PR", "prépare un descriptif de PR", "PR body", "pull request body", or any similar request. The skill scans the current git changes, the selected commits, or accepts context provided by the user.
---

# PR Description Writer

Produce a PR description a reviewer reads in under a minute and understands without opening
anything else: the problem as a user met it, what changes for whom, and how it was done. A
non-technical reader follows the first two sections; the third is for the reviewer. Essential,
not exhaustive: the body gives what a human mind needs to hold the change as one object and to
ask the next question — it never tries to answer every question in advance.

## Output contract

- **Format**: a single markdown code block, ready to paste into a GitHub PR body. No preamble, no
  commentary around it.
- **Language**: English. Product words in `What` and `Behavior` (what a user sees, does, gets);
  technical words only in `Implementation`.
- **Self-contained**: everything the reviewer needs to understand the change is in the body. A
  card, a spec or a sibling PR may be linked under `Related:`, never relied on: "the QA case" or
  "see the card" is a failure, the sentence that explains it is the deliverable.
- **Load**: the fewest words that carry the fact — short declarative sentences, one idea per cell
  or bullet, common words over precise jargon when both are true, no adjectives doing the work of
  facts, no parenthesis anywhere in the body (a parenthesis is a second idea: it gets its own
  sentence or it goes). Structure bounds the length: a `What` of 2–3 sentences, a `Behavior` table
  of the cases that matter (typically 3–6 rows), an `Implementation` of 2–4 bullets. A longer
  description is a sign the PR carries two changes, not a reason to write more.

## Shape

```
## What
<2–3 sentences: the situation a user met; what the PR changes, in one sentence.>

## Behavior
| Case | Before | After |
|---|---|---|
| <situation, in the user's words> | <what happened> | **<what happens now>** |
| <neighbouring case that does not change> | <same> | Unchanged |

## Implementation
- **<part, as the product names it>:** <what it now does, one clause>.
- **Unchanged:** <names of the neighbouring parts the reviewer may wonder about>.

Related: <card or spec or sibling PR links, or omitted>
```

- **What** — two short sentences: the problem as a user met it (where, what went wrong), then
  the change. Plain words a child could follow; one clause per sentence, no "and" chaining two
  facts, no parenthesis. An error a user saw may be quoted. No history of the code, no reason
  that needs the card.
- **Behavior** — the cases that make the change understandable: each case that changes, plus the
  one or two neighbouring cases that show where the change stops (`Unchanged`, no bold). Not every
  case the code can reach: a reviewer who wants the rest asks. A cell states what the user sees,
  never why (a technical cause belongs to `Implementation` or nowhere); no parenthesis in a cell.
  The `After` of a changed row is bold. Several independent concerns in one PR: one table, rows
  grouped by a first-column prefix, never one table per concern. User-facing texts are quoted as
  shipped, in their language.
- **Implementation** — one bullet per part that matters to the review, named as the product or
  the module names it (a page, a picker, a store action, a shared hook); file paths never. Each
  bullet is one sentence of one clause: the part, what it now does. The mechanism only when the
  review turns on it, as a second short sentence. What a part stops doing, a prop or class
  removed with its last use, a helper moved: left out unless the reviewer would otherwise look
  for it. A part whose change is obvious from the table gets no bullet. The last bullet is
  `Unchanged:` followed by names only, no sentence. A pure refactor says what moved and why the
  new shape is better.
- **Related** — links only (card, spec, sibling PR), one line, after the sections.

## Hard rules

- Density beats enumeration: one dense cell or bullet over two sparse ones; essential beats
  exhaustive: a fact the reviewer does not need to understand the change is left out, not
  compressed in.
- No "Test plan", no "Summary", no "Out of scope / follow-ups" unless explicitly asked, no emojis,
  no labels like `**Context:**`, no heading other than the three above.
- No file-by-file changelog; skip incidental edits (typos, formatting, irrelevant bumps).
- The `Behavior` table never names a function, a file or a library: a reader who does not code
  reads it whole.
- Caller-supplied context lines are honoured as given: `RELATED: <links>` fills the `Related:`
  line; `PROOF: <image url>` adds a last section `## Before / after` holding the image.

## Workflow

### Step 1 — Gather context

**Case A — the argument is `rebase`**: resolve the scope with the [scope selection procedure](#scope-selection--rebase-mode) below, then continue at Step 2 with the resulting diff.

**Case B — context provided by the user** (a diff, a description, a spec, previous session content, `RELATED:` / `PROOF:` lines): use it directly. Do NOT run git commands.

**Case C — no argument, no context**: run in order, use whichever yields content:

1. `git diff HEAD` (staged + unstaged vs HEAD)
2. `git diff --cached` (staged only)
3. `git diff @{upstream}..HEAD` (commits ahead of remote)

Also run `git log --oneline @{upstream}..HEAD 2>/dev/null || git log --oneline -5` for commit context. If nothing yields output, tell the user no changes are detected and ask for context.

### Scope selection — `rebase` mode

1. Detect the base branch: `git symbolic-ref refs/remotes/origin/HEAD --short` (strip the `origin/` prefix); if unset, use `main`, then `master`, whichever exists.
2. List the commits ahead of the base with `git log <base>..HEAD --oneline`, and check for uncommitted changes with `git status --porcelain`.
3. If there are no commits ahead and no uncommitted changes, inform the user and stop.
4. Print the commit list numbered from 1 (oldest first) so entries can be referenced by number.
5. Ask exactly **one** `AskUserQuestion` (`multiSelect: true`, header `Scope`):
   - With 1-2 commits ahead: one option per commit, plus `Uncommitted changes` if any exist.
   - With 3+ commits ahead: `All commits since <base>`, plus `Uncommitted changes` if any exist.
   - The automatic `Other` option lets the user type specific numbers (e.g. `1, 3`); resolve them against the printed list.
6. Build the scope: concatenate `git show <sha>` for each selected commit; append `git diff HEAD` when uncommitted changes are selected.

### Step 2 — Write

1. Find the situation the change answers: what a user met, where, what went wrong. If the diff
   does not say and no context does, ask one short question instead of inventing it.
2. List the cases the diff changes and the one or two neighbouring cases that bound them; write
   the `Behavior` rows, then `What` from them, then `Implementation` from the diff.
3. Re-read twice: as someone who has not seen the card (every sentence stands on its own, or it
   is rewritten), then as someone in a hurry (every row, bullet and word that the understanding
   survives without is cut).
4. Return **only** the markdown code block.

## Good example

````md
```md
## What

On the requester page, Esc did not close the ticket sidebar. It now does, as on the operator board.

## Behavior

| Case (requester page) | Before | After |
|---|---|---|
| Esc, focus outside a field | Sidebar stays open | **Sidebar closes** |
| Esc from inside the sidebar | Sidebar stays open | **Sidebar closes, the ticket row takes the focus** |
| Esc in a text field, a menu or the creation modal | Sidebar stays open | Unchanged |
| Esc with unsaved edits or a pending comment | Sidebar stays open | **Leave modal shows first** |
| Operator board, every Esc case | Unchanged | Unchanged |

## Implementation

- **Close-on-Escape hook:** one hook shared by both ticket pages.
- **Operator page:** moves its Esc handling into the hook.
- **Unchanged:** the sidebar's close button, the operator board.
```
````

(The outer fences make the example readable here; the actual output is a single ```md...``` block.)

## Bad examples (do not produce these)

- `## What` that says "QA-TV2-80, device form part" and nothing of what a user met: the reader
  has to open the card.
- A `Behavior` row naming `ResourcePicker` or `handleEscape`: that belongs to `Implementation`.
- A table with only the changed rows: the reviewer cannot tell where the change stops. A table
  with every reachable case: the reviewer cannot tell which ones matter.
- Three sparse `Implementation` bullets where one names the part and its mechanism; a bullet
  that lists what a part lost (`filesLayout prop removed with its last consumer`).
- A `What` first sentence that chains the place, the symptom and its cause with "and" and a
  parenthesis: split it, drop the cause.
- A `Behavior` cell explaining why ("the file still sits at its temporary upload path").
- An `Implementation` bullet with a parenthesis or a semicolon: two ideas, one of them is not
  needed.
- An `Unchanged:` line that tells what moved ("the helpers move to the shared utils"): names only.
- A "Test plan", a "Summary", a changelog of files.
