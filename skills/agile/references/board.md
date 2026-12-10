# Board Formats

The board lives in `.docs/agile/<slug>/`, where `<slug>` is a short
kebab-case name for the request. Paths inside board files are
repository-relative. Board files follow **unslop** mechanics.

A new card takes the highest existing card number plus one. Agile, the product
owner, and the other subagents edit the board as their procedures say, parallel
subagents only their own files, and agile commits after each subagent returns.
Nobody deletes a numbered card; a card that is no longer wanted is closed with
its reason.

## brief.md

```markdown
# <Product Or Feature Name>

## Request

<the user's request, verbatim>

## Settings

- Debt suite-time trigger: 125% of the baseline, once the suite takes 60 s
- Debt files-touched trigger: 8 non-test source files, not counting the
  walking skeleton or taste cards
- Debt cadence: 5 merged cards
- Budget headroom trigger: past 50% of budget and at least double its
  measurement at the latest debt pass, or its first measurement before any
- PR reviewer: Copilot
- Plan-usage ceiling: none

## Performance Budgets

- Search results appear: 1 s, with 10,000 entries (interactive)
- Nightly import: 1 hour, for 1,000,000 rows (throughput)

## Product Decisions

- 2026-12-03, kickoff: <decision>. Reason: <why>.
```

Settings start at these defaults; the request, kickoff answers, or later product
decisions may change them. PR reviewer is `Copilot` or
`local Copilot-style review` (see **pr-resolver**). A plan-usage ceiling is a
share of a plan's usage window, such as `60% of weekly usage`. While kickoff
questions await answers, a `## Kickoff Questions` section holds them; the
answers replace it. Product decisions are appended, never edited; a decision
that reverses an earlier one says which.

## backlog.md

```markdown
# Backlog

Status: active
Step: build 007

## In Progress

- Branch `agile-myapp-1a2b3c4d`, worktree `../myrepo-agile-myapp-1a2b3c4d`
- 007 Export to CSV (feature)

## Next

- 009 Crash on empty import (bug, release-blocking)
- Filter the list by date

## Later

- Export to PDF

## Waiting For Taste Review

- 006 List screen look and feel (taste)

## Blocked

- 004 Calendar sync (feature): no API access

## History

- 001 Storage engine (spike): done, chose SQLite
- 002 Walking skeleton (feature): done, PR <url>, merged <sha>
- 003 Add an entry (feature): done, PR <url>, merged <sha>
- 004 Calendar sync (feature): blocked
- Acceptance round 1: GAPS
- Stopped: Copilot review timed out
- 005 Duplicated date parsing (debt): done, PR <url>, merged <sha>
```

`Status` is `active` or `complete`; `Step` is one of the values the skill lists.
Next is in the product owner's order, first to build first. An unnumbered entry
is a one-line idea; it becomes a card only when chosen. Later holds entries the
request covers but acceptance will not require. History lists, in order, every
card that ended with its final status (done, closed, blocked, or failed), every
acceptance round with its verdict, and every stop.

## cards/NNN-slug.md

```markdown
# 007 Export To CSV

- Type: feature
- Status: ready

## Story

As a <user>, I want <capability>, so that <value>.

## UAT

- [ ] Given <state>, when <action through the real interface>, then
  <observable outcome>.
- [ ] (PR) CI passes on the PR.

## Out Of Scope

- <what a later card handles>

## Notes

- <product decisions and constraints the implementor needs>

## Evidence

- <UAT item>: <verdict>, <command or committed evidence path>

## Outcome

- <what was learned, backlog entries added, health numbers>
```

Status is one of `ready`, `in progress`, `in review`, `done`, `waiting` (taste),
`blocked`, `failed`, or `closed`. A UAT item marked `(PR)` can only be proven on
the PR, so it stays unchecked on the branch. When its check cannot get a runner,
such as a hosted macOS job that capacity leaves queued, its Evidence verdict is
`blocked on runner capacity`, with the run's link and how long it queued, and it
does not hold the card. A `(measure)` item is a budget, a debt target, or a
taste card's screenshot match, proven by the reviewer measuring it, against the
card's Baseline for a debt card, not by a test or drive.

Other card types replace or add sections:

- **Spike:** Question, Candidates, Criteria (each with how it is measured), and
  Time Box, in place of Story and UAT. The judge adds Reports and Decision; the
  writer leaves them out.
- **Debt:** Baseline, with the measurements its UAT targets improve on.
- **Bug:** a `Priority: release-blocking` line when it is, then Symptom, with
  bounded redacted evidence, and Sources. Its UAT states the corrected behaviour
  through the real interface. Notes names the bugfix checklist once one exists.
  Before writing one, check open cards (`ready`, `in progress`, `in review`, or
  `blocked`) for the same symptom; when one matches, add the new source to it
  instead. A match with a finished card gets a new card that cites it.
- **Taste:** a `Feature:` line naming the feature cards it styles, Screens (each
  with the fixture and route that reaches it), and Variants (2-3 directions and
  what differs), as in the template below.

```markdown
# 006 List Screen Look And Feel

- Type: taste
- Status: waiting
- Feature: 003, 004

## Story

As a <user>, I want <look and feel>, so that <value>.

## Screens

- <screen>: fixture `<command>`, route `<route>`

## Variants

- a: <direction>, differing in <what>
- b: <direction>, differing in <what>

## UAT

- [ ] Given the approved design, when <existing user path> is driven, then it
  behaves as before.
- [ ] Given each screen, when its text and controls are sampled, then each
  reaches <contrast ratio> against its background.
- [ ] Given each screen, when it loads, then it makes no network fetches.
```

Its decidable UAT items are written with the card, before review. The taste
review session adds the Approved section and the screenshot UAT items on
approval.

## health.md

```markdown
# Health

| Card | Date | Suite s | Flaky tests | Source files | Smells | Budgets | Debt pass |
|---|---|---|---|---|---|---|---|
| 003 | 2026-12-03 | 41 | none | 3 | date parsing duplicated | search 0.3 s (30%) | no |
| 005 | 2026-12-04 | 39 | none | 5 | none | search 0.3 s (30%) | yes |
```

Debt triggers count rows after the latest debt pass. The suite-time baseline
is that debt pass row, or the first row before any. Source files counts the
non-test source files the card adds lines to; name any file it only deletes
from beside the count, uncounted. The Budgets column gives each budgeted path
the card touched, as its measurement and share of budget.

## designs/NNN/

- `README.md`: the base `develop` SHA, the fixture command, the viewport or
  device, how to apply and run each variant, and after approval the approved
  screens, each marked when a later card's approval replaces it.
- `variant-<x>.patch` and `variant-<x>/`: one variant's diff against the base
  SHA, and its screenshots.
- After approval: `approved.patch`, `approved/` screenshots with the script
  that captured them, and `feedback.md` summarizing each round of feedback.

These are the only committed copies of design code. Product source changes
only through a built card. Reach screens with synthetic fixtures, and keep
each screenshot under 5 MiB.

## evidence/NNN/

Bounded, redacted files that prove card NNN's UAT, per **bugfix** evidence
hygiene, cited from the card's Evidence.

## retro.md

```markdown
# Retro

- 2026-12-03, `ship 007`, raised: pr-resolver timed out twice waiting for
  Copilot on a docs-only change. Skill text: SKILL.md, The Card Loop, Ship. Suggestion: skip
  the Copilot wait when a push changes only `.docs/agile/`.
```

Each note gives the date, the step, `new` or `raised`, what happened, the
skill text involved, and a suggested change. Notes are appended, and only
their `new` or `raised` mark changes.

## acceptance/NNN.md

The acceptance tester writes it. `NNN` is the review round. Give the date,
the `develop` SHA, and the verdict, then one row per requirement:

```markdown
| Requirement | How exercised | Observed | Verdict | Evidence |
|---|---|---|---|---|
| "users can export to CSV" | Exported 3 rows from the list | File had 3 rows | met | `acceptance/003/export.csv` |
```

Committed evidence goes in `acceptance/NNN/`, bounded and redacted per
**bugfix** evidence hygiene. Otherwise cite the command and its result.
