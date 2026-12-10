# Taste Review Session

A session gets the user's approval for waiting taste cards through fast,
uncommitted iteration. It covers every card waiting when it starts.

## Prepare

1. Fetch. For each waiting card with no variants, or whose variant patches no
   longer apply to the current `origin/develop` tip, or whose Screens changed,
   or whose variants predate the current `visual-direction` approval, even
   one given in this session,
   [prepare its variants](spikes.md#prepare-taste-variants).
2. Order the cards with `visual-direction` first, then by backlog value.
3. When Next is empty, list the blocked and failed cards first, each with its
   question and alternatives. An answer from the user becomes a product
   decision and returns that card, with Status `ready`, and every Blocked entry
   whose reason names it, to Next.

## Review Each Card

Take one card at a time, following the user's instructions for asking
questions.

1. Create a [scratch copy](../../agent-conduct/SKILL.md#scratch-copies) of the
   `origin/develop` tip, launch the app with the card's fixtures per the verify
   skill, and keep it running with hot reload where the stack supports it.
2. Show the variants' screenshots, sent as files where the harness can, and
   how to see each one running by applying its patch in the scratch copy. Say
   what differs between them and which you recommend.
3. Take the user's feedback. They may pick one variant, combine several, or
   ask for changes. A "why X?" asks for the reason: answer it, and change
   course only when the user decides to.
4. Apply the chosen patch to the scratch copy, then make the requested
   changes yourself. In `feedback.md`, state layout rules per role, such as
   primary connector versus secondary branch. Recapture the affected
   screenshots and show them.
5. Repeat steps 3 and 4 until the user approves. Approval is an explicit
   "approved" or equivalent; further feedback means another round.
6. Run `git add -A` in the scratch copy and save `git diff --cached --binary`
   against the `origin/develop` tip as `designs/NNN/approved.patch`, so new and
   binary files are kept. Check it applies to a fresh scratch copy before
   removing this one. Also save `approved/` screenshots with the script that
   captured them, and `feedback.md`, summarizing each round, under
   `designs/NNN/`. Fill the card's Approved section. Add one `(measure)` UAT
   item per screen, requiring that its recapture by that script, side by side
   with its approved screenshot, shows no visible difference in layout,
   colour, type, or spacing. List the approved screens in
   `designs/NNN/README.md`, and mark any earlier approval of the same screen
   there as replaced by this one. Record choices that reach beyond this card,
   such as a palette, as product decisions. Set Status `ready` and move the
   card from Waiting For Taste Review to the top of Next.
7. Stop the processes you started and remove the scratch copy. Commit.

When preparing variants or running the session hits a blocker for a card,
such as screenshots that cannot be captured or an app that will not launch,
set its Status `blocked` with the reason, a question for the user, and 1-3
alternatives, move it to Blocked, add it to History, and go on with the other
cards.

When the user defers a card, it stays waiting, and the next session offers it
again. When the user drops a card, close it with their reason as a product
decision, and add it to History.
