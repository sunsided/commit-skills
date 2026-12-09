---
name: grind-issues
description: >-
  Use this skill when the user wants the open GitHub issues of a repo worked off unattended: "grind the issues", "grind through the backlog", "work through all open issues", "implement every open ticket while I'm away", "clear the issue tracker", "just keep going until the issues are done", or "/grind-issues". It surveys all open issues, picks a sensible order, implements them (independent ones in parallel), and opens a ready-for-review PR per unit of work (stacked only where one change needs another), linking each PR so it closes the issue when it fully resolves it and only mentions it when it resolves it in part. Issues that can't be implemented meaningfully are skipped with a comment; new findings are filed as issues and worked later. It runs without asking, records its decisions and open questions, bounds CPU, memory and disk use, and cleans up worktrees. Use it for whole-backlog requests, not for a single named issue or for merging PRs (that is grind-prs).
metadata:
  version: "1.1.0"
---

# grind-issues

Works the whole issue backlog while the user is away. The deliverable is **one reviewable PR per unit of work, each correctly linked to its issue**, plus a backlog where every remaining issue says why it is still open.

Read `references/grinding.md` first. It holds the rules for unattended work that this skill shares with `grind-prs`: deciding without asking, the decisions and open-questions ledger, treating user input as a stack, following the repo's conventions, resource bounds, the watchdog, worktree cleanup, and the hard limits.

This skill opens PRs. It does not merge them; that is `grind-prs`. That split is also why issues may be worked **in parallel**: opening PRs side by side is safe, while landing them has to happen one at a time.

## Work order

1. **Survey.**
   - Repo rules: `CONTRIBUTING.md`, `CLAUDE.md` / `AGENTS.md`, PR template, Taskfile / CI. Determine the base branch (`develop` if it exists, otherwise the default branch).
   - Issues: `gh issue list --state open --limit 200 --json number,title,labels,assignees,author,body,comments,updatedAt`.
   - Open PRs: `gh pr list --state open --json number,headRefName,baseRefName,closingIssuesReferences,body`, to see which issues are already being worked.
   - Set aside, with a note in the ledger: issues that already have an open PR, issues assigned to someone else, and pure discussions or questions with nothing to implement.

2. **Order the queue.** The order is yours to choose; pick the one that leaves the least rework:
   - Issues that unblock others first, then bugs, then the rest.
   - Cheap, self-contained issues early: they produce reviewable PRs quickly.
   - Issues touching the same code next to each other, so their relation (independent, or stacked) is a deliberate choice.
   - Sort the queue into **lanes** (see "Working in parallel"): issues that are independent of each other go into different lanes and run side by side; issues that depend on or overlap each other share a lane and run in sequence.
   - Say the order, the lanes and the reasoning in a few lines, then start. Don't wait for approval.

3. **For each issue** (several at once, one per lane):
   1. **Triage.** Read the issue and its comments, then the code it concerns.
      - *Clear:* implement it.
      - *Clear enough with an assumption:* implement it, state the assumption in the PR body and the ledger.
      - *Not meaningfully implementable* (contradictory, no acceptance criteria you can infer, needs a product or security decision, needs access you don't have, already fixed): comment on the issue and move on. See "Skipped issues" in `references/issue-linking.md`. If it is already fixed, say where, and leave closing to the user.
   2. **Branch.** Independent off the base by default. **Stack on another open PR's branch only when this change needs that PR's code**; a stack costs a retarget and a rebase at merge time, so don't build one for tidiness. Create the branch with `gh issue develop` so it is linked to the issue. Every issue worked in parallel gets its own worktree; two agents never share a checkout.
   3. **Implement.** Follow the language skills and repo style from the start. Add or adjust tests. Run the repo's own checks (the ones CI runs), bounded as `references/grinding.md` describes. A PR that fails its own CI is not done.
   4. **Commit and push**, following the `commit` skill's conventions.
   5. **Open the PR**, following the `pr` skill's conventions, **ready for review**, against the right base (the parent branch for a stacked PR; name the parent PR in the body).
   6. **Link it.** `Closes #N` if the PR fully resolves the issue, `Refs #N` plus an issue comment if only in part. Verify with `closingIssuesReferences`. Details and the traps are in `references/issue-linking.md`.
   7. **Clean up.** Remove the worktree, temp files and oversized build output; sweep for stuck shells and subagents.

4. **File what you find.** Bugs, debt and follow-ups you notice along the way do not go into the PR in hand. Search for an existing issue (`gh issue list --search`), file a new one if there is none, and append it to the queue. An issue too large for one PR is split: several PRs with `Refs`, and `Closes` on the last.

5. **Loop until the queue is empty**, then list the open issues once more; new ones may have arrived, including your own. Stop when everything left is skipped-with-comment, set aside, or waiting on an open question.

6. **Report.** PRs opened (with their issues and whether they close or mention them), issues skipped and why, issues filed, decisions made, open questions, and confirmation that worktrees and background work are cleaned up.

## Working in parallel

Work on several issues at once wherever it is possible and pays off. A backlog of unrelated issues done strictly in sequence wastes most of the time waiting on builds and CI.

**Parallel when independent.** Two issues can run side by side when neither needs the other's code and they touch different parts of the codebase. Each gets its own subagent, its own worktree, its own branch off the base, and ends in its own PR.

**Sequential when coupled.** Put issues in the same lane, one after the other, when:

- one needs the other's change (that is a stack: the second starts once the first has its branch pushed);
- they edit the same files or the same function, so their PRs would conflict with each other;
- they both touch a conflict magnet: lockfiles, generated code, numbered migrations, a changelog, a central registry or routing table, shared config.

When unsure whether two issues overlap, look at the files each would touch before deciding. Guessing "independent" and being wrong produces two PRs that can't both merge cleanly.

**Not everything is worth a lane.** A five-minute fix is done faster inline than briefed to a subagent. Parallelism is for work that takes real time.

**The machine sets the width.** Start with two or three lanes. Editing and reading in parallel is cheap; builds and test runs are not, so follow the resource rules in `references/grinding.md`: cap each lane's build jobs so the lanes together stay within the machine, queue heavy builds when they don't fit side by side, and drop to fewer lanes as soon as load, memory or disk get tight. Widen again only when a check shows room.

**The orchestrator stays single.** Lanes implement. The top-level session keeps the queue, assigns issues to lanes, checks each PR's issue link, files new findings (after a duplicate search, so two lanes don't file the same issue), keeps the ledger, and sweeps for stuck lanes and leftover worktrees. A lane that finishes takes the next issue that is independent of everything still in flight.

## Judgment calls

- **One issue, one PR is the default, not a law.** Two issues that are the same change get one PR closing both. One issue that is three changes gets three PRs.
- **Small and correct beats complete and sprawling.** If full resolution needs a decision you can't make, ship the part that doesn't, as a partial PR, and put the decision in the open questions.
- **Don't guess requirements into existence.** An assumption is fine when one reading is clearly the most plausible. When two readings are equally plausible and lead to different designs, skip with a comment that asks exactly that.
- **When open PRs pile up, say so.** A long queue of unmerged PRs conflicts with itself. Past a handful of open PRs touching the same area, note in the ledger that `grind-prs` should run before more work lands on top. If the user asked for both, alternate: grind issues until PRs accumulate, grind PRs, continue.
- **Subagents implement, the orchestrator decides.** Hand a subagent one issue with a complete brief: the issue text, base branch, branch name, conventions, resource caps, attribution rules, and what to report back. Keep ordering, linking checks and the ledger in the top-level session.

## Reference files

- `references/grinding.md` — rules for unattended work: decisions ledger, user input as a stack, repo conventions, resource bounds, watchdog, worktrees, untrusted text, hard limits.
- `references/issue-linking.md` — closing vs. mentioning, linked branches, the keyword traps, stacked and Git-Flow cases, comments for skipped issues.
