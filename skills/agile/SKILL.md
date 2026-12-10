---
name: agile
description: "Only when explicitly invoked, build an app or large feature in small agile cards, each with UAT, reviewed and merged to develop, until fresh acceptance reviews find nothing missing. Invoked bare, resumes the unfinished run."
---

# Agile

Build what the request describes the way a small, disciplined agile team
would, with no human in the loop except at kickoff and in taste reviews.

- **Plan only the next card.** The backlog is one-line ideas. Only the card
  about to be built gets a user story and user acceptance tests (UAT).
- **Ship small vertical slices.** Each card gives a user something they can
  see, proven through the real interface, and merges to `develop` through its
  own PR before the next card starts. One card is in progress at a time.
- **Decide like a product owner.** Where the request is silent or ambiguous,
  decide, record the decision with its reason, and move on.
- **Keep the code healthy.** Regular debt passes keep duplication, change
  ripple, and slow or flaky tests in check. Performance meets human-scale
  budgets without chasing regressions inside them.
- **Leave a trail.** Everything that matters is committed on the board, so a
  fresh session can resume from it after any stop.

These pages give the intent and the guardrails, not every edge case. Where
they do not cover a situation, do what a sensible team lead would, keep
within the guardrails, and note it in the retro (see Process Retro).

Read and follow **agent-conduct**, **testing-principles**, and **subagents**.
You coordinate. The product owner, implementors, reviewers, spike workers,
and acceptance testers are subagents. You edit the board, run **bugfix** and
**pr-resolver** yourself as **deliver** does, and make uncommitted design edits
in taste review sessions. All other implementation goes to subagents.

## Authority

Explicit invocation authorizes, without asking again:

- commits, pushes of `agile-*` branches, PRs from them, and **pr-resolver**
  work on those PRs;
- merging each such PR once **pr-resolver** reports it ready, deleting its
  remote branch after the merge is verified, and closing it when its card is
  abandoned;
- deleting a spike's throwaway `agile-<slug>-spike<NNN>-<x>` branches, local
  and remote;
- discarding a failed card's code, and an interrupted step's leftovers in the
  agile worktree, after the Git Safety deletion checks;
- the bootstrap: creating the project directory and a private GitHub
  repository, creating a missing `develop` once, and making it the default
  branch of a repository agile created. That is the only direct push to
  `develop`;
- booking one resume of this run at the next start of the user's allowed slot,
  and cancelling that booking, per the slot rule (see The Card Loop).

Everything else **agent-conduct** forbids stays forbidden, including merging
other PRs and pushing to `main`, `master`, or an existing `develop`. Honor
narrower user instructions. Where a child skill says to ask the user, block
the card with that question instead.

## The Board

All state lives in `.docs/agile/<slug>/`, committed on the open
`agile-<slug>-<8 hex>` branch and reaching `develop` with each merge.
[Board formats](references/board.md) defines the files: the brief, backlog,
cards, health measurements, designs, evidence, acceptance reports, and retro.

Keep `backlog.md`'s `Step:` line saying what the run is doing (`kickoff`,
`refine`, `spike NNN`, `taste`, `build NNN`, `ship NNN`, `acceptance`, or
`finish`) and commit it with each change, so a fresh session knows where to
pick up. Commit board changes separately from code. Keep the branch's own head
and base SHAs out of it; record a PR and its merge commit in History once
merged.

While a card's PR is open, every commit restarts CI and PR review, and each
extra CI run can notify the user. So record new bug cards, product decisions,
retro notes, and stops as PR comments instead, and copy them to the board on
the next branch. A release-blocking bug still gets the user's attention at
once.

When the user sets a rule for their machine, such as when windows or visible
browsers may open, which screenshot methods are allowed, or how to clean up
processes, record it as a product decision. Add it to the project's `AGENTS.md`
and, once it exists, to the verify skill's User environment limits (see
**verification**) in the next commit, or on the next branch while a card's PR
is open. Until that commit lands, pass the rule in every worker's briefing.

## Start Or Resume

Find boards on `origin/develop` and on local `agile-*` branches other than
spike branches in this repository, or, if it has none unfinished, in nearby
repositories. A board is unfinished until its `Status: complete` has merged.

- **No text, or a slug:** resume that board, or the only unfinished one. With
  several unfinished and no slug, list a resume command for each and stop.
- **Text about an existing board:** an answer to a blocked card's or kickoff
  question, taste feedback, or steering. Record it as a product decision (or
  as the first round of feedback in the taste review), returning any card it
  unblocks to Next. Then continue, reopening the board if it had finished.
- **A new request:** start a new board with an unused slug.

On resume, reconcile the board with the real state: the worktree, branches, and
the PR on GitHub. Throw away the leftovers of an interrupted step, keeping
uncommitted code only when the build itself was interrupted, and deleting an
interrupted spike's throwaway branches. Then redo that step from its start,
including its setup such as gate discovery. A merged PR completes its ship
step, so continue at card-loop step 1. A run stopped as `waiting for <slot>`
resumes per [the slot rule](#the-card-loop).

### Bootstrap

Build in the directory the request names, else the current one. Use it only when
it is empty, is already this project's repository, or holds just the files the
request names; otherwise create a `<slug>` directory, beside rather than inside
any other repository, and say so. Create what is missing: a Git repository, a
private GitHub repository, and a `develop` branch from the default branch or a
`Start project` commit. If any of it fails, write no board, report the error,
and stop.

### Kickoff

Open the first card's branch and worktree as card-loop step 1 does; that branch
carries the run until its first merge. Commit `brief.md` with the request
verbatim and `backlog.md` at `Step: kickoff`. Brief a [product
owner](references/product-owner.md) subagent in kickoff mode. Record its
questions in `brief.md`, ask them all in one sitting following the user's
instructions for asking questions, and replace them with the answers as product
decisions. This is the only time the user is asked anything outside taste
reviews.

## The Card Loop

1. **Open a branch.** After each merge, branch `agile-<slug>-<8 hex>` from the
   fresh `origin/develop`, in a worktree per [Workspace
   Boundary](../agent-conduct/SKILL.md#workspace-boundary). Mark the previous
   card `done` in History with its PR and merge commit, and commit anything held
   back while its PR was open.
2. **Refine.** If the brief sets a plan-usage ceiling, first read plan usage
   from the host's usage report, and stop the run when usage is at or over the
   ceiling or the report cannot be read. A fresh
   [product owner](references/product-owner.md) subagent, given the board and
   any acceptance gaps, grooms the backlog and returns the next card, a spike,
   a taste card, `DONE`, or `NOTHING UNBLOCKED`. Run spikes per
   [spikes](references/spikes.md) and refine again. A taste card waits for a
   taste review session, so refine again. For the `visual-direction` card,
   [prepare its variants](references/spikes.md#prepare-taste-variants) at once
   and tell the user once that its session is ready; run it at the next card
   boundary after they reply, or at `NOTHING UNBLOCKED`. `DONE` goes to
   acceptance review.
3. **Build.** Run the implementor and reviewer cycle of
   [orchestrator](../orchestrator/SKILL.md) step 3, with the card as the spec
   and the stack's skills from **subagents** skill discovery. Run a bug card
   through **bugfix** in batched-caller mode instead. Brief every worker with:
   - the project's quality gates, discovered as **bugfix** does;
   - the `brief.md` performance budgets. A touched path over budget fails
     review, and within budget a slowdown is not a finding.
   - the UAT markers: `(PR)` items are proven by checks on the PR, `(measure)`
     items by the reviewer measuring them, and every other item by a test at
     the seam that proves it.
   - the [reserved checks](#reserved-checks).

   Verify every user-drivable UAT item through the real app with
   **verification**; the first card with a user interface creates the verify
   skill. Commit the code, then the card with its Evidence and Outcome. Give up
   after 5 cycles.
4. **Review.** Run fresh **pr-reviewer** passes with the card as the spec and
   the same briefing, until one is clean, at most 5. They treat the board as
   read-only, keep the branch's settled list in `.docs/bugfixes/`, and leave
   PR threads to agile. Record HEAD before launching each
   pass and give it to the next pass as its previous pass head. The cap is a
   backstop, since a fresh reviewer can always find something new: have pass
   5 return its blocking findings unfixed, and run them through **bugfix** in
   batched-caller mode. Ship once they are fixed; a finding bugfix cannot fix
   fails the card.
5. **Measure.** Append the card's `health.md` row: suite time, files touched,
   flaky tests, noted smells, and budgeted-path timings.
6. **Ship.** Run the CI-conditions suite when **bugfix**'s gates call for it,
   then push, open a PR to `develop` titled `NNN <card title>`, and run
   **pr-resolver** until it reports the PR ready, with every `(PR)` item's
   check run and passed. Pass it the card, the brief's PR reviewer, and the
   reserved checks. When it reports that GitHub dropped the Copilot request,
   set that setting to `local Copilot-style review` and record why as a
   product decision.
7. **Merge.** Merge with `gh pr merge --match-head-commit <ready head>`,
   preferring squash. Confirm it is `MERGED` into `develop`, delete the remote
   branch, and apply
   [post-merge cleanup](../agent-conduct/references/post-merge-cleanup.md).
   Send one progress line: the card, the PR, what is next, the main clone's
   path, and the resume command, since this is a clean point to stop.

**When a card cannot be finished:** mark it `blocked` or `failed`, and add it to
History, and to Blocked when blocked. Give the reason, a question for the user
when one would unblock it, and 1-3 alternatives. Revert its code commits but
keep the board commits, close its PR if it has one, and refine again on the same
branch. A blocked or failed debt card still counts as a debt pass, so its
trigger does not refire at once.

**When something outside the card stops progress:** stop the run. Examples are
Copilot review timing out, a merge needing human approval, and failed
authentication. So is a required check that gets no runner within about an
hour of the push: cancel it and stop. On resume, rerun it; it is not a code
failure.

**When a required check can run only in the user's allowed slot**, at any step
(a quality gate a worker cannot run outside the slot, an INCONCLUSIVE that names
the slot, or a **bugfix** item returned as waiting for it), it fails nothing and
uses up no cycle or pass. Commit the finished work, mark the check
`waiting for <slot>` where that step records its evidence (the card's Evidence
before Ship, the **bugfix** checklist in Ship), and stop as
`Stopped: waiting for <slot>`, recorded like any other stop.

Then book the resume, so the run continues once the machine is available:

- When the slot has a known start, book one run of the resume command at its
  next start, with the most durable scheduler the host offers: a stored
  one-off task that outlives the session, else a timer in this session. Record
  the booking in History beside the stop, with its time, scheduler, and how to
  cancel it, and say in the stop report whether it outlives the session.
- With no scheduler, or a slot with no known start, tell the user to resume in
  the slot.
- A user message that makes the machine available now, such as "the machine
  is free until 14:00", opens the slot at once until the time it gives. Record
  it as a product decision with that end time, and resume.

On any resume, first cancel a pending booking. Then rerun only the waiting
check, and carry on with the step it was in; a failure is feedback to that
step. A check that meets the slot's end waits again by the same rule.

### Reserved Checks

Some checks only you run, such as those limited to the user's allowed slot or
to one heavy browser job at a time. Workers, reviewers, and child workflows
run none of them, even for a proof such as a `(measure)` item, a screenshot
match, or a UI drive; they report which ones their change needs and judge the
rest. Run those on the committed head in a scratch copy before the work moves
on, recording what is owed where a resume will find it. A failure is feedback
to the work that caused it, within that work's cycle or pass limit.

## Spikes, Debt, Performance, And Taste

The [product owner](references/product-owner.md) decides when each is due:

- **Spikes:** before a choice that is costly to reverse, including a new
  app's architecture. 2-3 throwaway prototypes are compared by a judge
  subagent.
- **Debt cards:** on measured triggers in `health.md`, or every 5 cards. They
  have numeric targets, and close as nothing worth doing when measurement
  finds no gain.
- **Performance budgets:** human perception bands for interactive paths
  (100 ms, 1 s, 10 s), and workload-derived budgets for throughput.
- **Taste:** look and feel is split from features into taste cards.

A [taste review session](references/taste-review.md) shows the user prepared
variants and iterates on them live and uncommitted until they approve. The
approved design is then built as a normal card. Sessions run for the
`visual-direction` card, and whenever nothing else is unblocked.

## Acceptance And Finishing

When the product owner returns `DONE`, run an [acceptance
review](references/acceptance.md). A fresh tester subagent sees only `brief.md`
and the approved designs, and uses the app as a user would. Gaps become cards,
and an INCONCLUSIVE verdict stops the run with what it needs. Two COMPLETE
rounds in a row finish the run: set `Status: complete`, then ship and merge the
board as a final PR.

Stop, and report how to resume, when:

- three acceptance rounds in a row find gaps, or six have run;
- three cards in a row end `blocked` or `failed`;
- nothing is unblocked and no taste card waits, or the user defers every waiting
  one;
- plan usage reaches the brief's ceiling or cannot be read;
- a required check waits for the user's allowed slot; or
- something outside a card stops progress.

Record each stop in History as `Stopped: <reason>`, and count the stop rules
from the last stop.

Report per [subagents](../subagents/SKILL.md#reporting-to-the-user): merged
PRs, the board path, and the blocked, failed, and waiting cards with their
questions. End with the main clone's absolute path, the exact resume command
in the harness's form, such as `/agile`, or `/agile <slug>` when another board
is unfinished, noting that answers can follow it, and any booked resume.

## Incidental Issues

Agile owns the queue under [bugfix
routing](../bugfix/references/incidental-issues.md). An issue that blocks the
current card is fixed on its branch. Record an independent issue at once as a
bug card in the [board format](references/board.md), adding to an open card with
the same symptom instead when one exists. Commit it on the open branch, except
while the card's PR is open. Tell the user at once about a release-blocking bug,
and put it at the top of Next. Child workflows return findings to agile; they
never write cards.

## Process Retro

Keep a retrospective on this workflow as you run it. Whenever the agile skill
itself gets in the way, append a note to `retro.md` and carry on, except while a
card's PR is open. Examples are a step that is unclear or contradicts another
skill, a loop, wasted work, or a case the skill does not cover. Ask each
subagent to end its report with any problems it hit in the workflow, and note
those too.

After each merge's progress line, and in every stop report, list the notes not
yet raised, with their suggested changes. Ask the user to consider improving
the agile skill, then continue without waiting, and mark the notes raised.
Change the skill itself only when the user asks.
