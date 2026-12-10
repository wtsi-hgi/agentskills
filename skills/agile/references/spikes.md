# Spikes And Taste Variants

Both run 2-3 candidate subagents, each prototyping one option in its own
[scratch copy](../../agent-conduct/SKILL.md#scratch-copies), within
[shared concurrency limits](../../subagents/SKILL.md#concurrency). A judge
subagent decides a spike; the user decides taste variants in a taste review
session.

## Run A Spike

1. For each candidate, launch a writable subagent with the spike card path,
   its candidate, the agent-conduct path, the conventions skill path once the
   stack is known, the branch's HEAD SHA, and a scratch subfolder of its own:
   "Create a scratch copy of <SHA> in <subfolder>, and keep all your files
   there. Build only enough of <candidate> to answer the card's Question
   within its Time Box. Measure every Criterion as the card says, on the
   machines and CI routes it names. Listen on port 0 or another free port you
   discover, name binaries `<name>-<x>`, and leave shared caches, such as the
   Go build cache, intact. For CI proof, push a throwaway
   `agile-<slug>-spike<NNN>-<x>` branch from its own worktree, then remove
   that worktree. Return what you built, each measurement with the command
   that produced it, any branch you pushed, the problems you hit, and code
   excerpts of at most 80 lines that show the approach. Remove the scratch
   copy before returning."
2. Launch a fresh judge subagent with the spike card, the candidate reports,
   the worktree, and the `brief.md`, [board formats](board.md), and
   agent-conduct paths: "Compare the
   reports against the Criteria. Fill the card's Reports and Decision
   sections: the chosen candidate, why, and what the others showed. Append
   the decision to the product decisions in `brief.md`. When no candidate
   meets the Criteria, say so and propose one new candidate, or none."
3. When the judge proposed a new candidate, run steps 1 and 2 once for it.
4. Check the card and `brief.md` changes, delete the candidates' throwaway
   branches, and remove the spike from In Progress. When a candidate was
   chosen, set Status `done` and add the spike to History. Otherwise set
   Status `blocked` with the reason, a question for the user, and 1-3
   alternatives, add the spike to History and Blocked, and move the Next
   entries that depend on it to Blocked with the spike as their reason.

## Prepare Taste Variants

1. For each variant on the card, launch a writable subagent with the taste card
   path, the variant's direction, the conventions, verify skill, and
   agent-conduct paths, the **frontend-design** path for a web interface, the
   fetched `origin/develop` SHA, the worktree path, and the approved
   `visual-direction` design path once one exists: "Create a scratch copy of
   <SHA>. Restyle the card's Screens toward <direction>, changing only
   presentation code and the fixtures that reach them. Reach each screen with
   the card's fixtures, run `git add -A`, and save `git diff --cached --binary`
   as `designs/NNN/variant-<x>.patch` in the worktree. Then capture screenshots
   at its viewport or device straight into `designs/NNN/variant-<x>/` in the
   worktree, never inside the scratch copy. Remove the scratch copy before
   returning."
2. Write `designs/NNN/README.md` per [board formats](board.md#designsnnn), and
   commit.
