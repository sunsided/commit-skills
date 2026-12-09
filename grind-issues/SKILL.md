---
name: grind-issues
description: >-
  Use this skill when the user wants the open GitHub issues of a repo worked off unattended: "grind the issues", "grind through the backlog", "work through all open issues", "implement every open ticket while I'm away", "clear the issue tracker", or "/grind-issues". It surveys all open issues (or only the issues or ranges the user names, e.g. "issues 5-12"), picks an order, implements them (independent ones in parallel), and opens a ready-for-review PR per unit of work, linking each PR so it closes the issue when it fully resolves it and only mentions it when it resolves it in part. Unimplementable issues are skipped with a comment; new findings are filed as issues. Epics are worked through their sub-issues, spikes are answered. It runs without asking, records decisions and open questions, and cleans up after itself. Each PR is landed while the grind goes on, the way grind-prs would: review findings addressed, conflicts resolved, merged. Use it for a backlog or a range of it, not for a single named issue.
metadata:
  version: "1.3.0"
---

# grind-issues

Works the issue backlog, or the part of it the user names, while the user is away. The deliverable is **one PR per unit of work, each correctly linked to its issue and merged** (or carrying the reason why it is still open), plus a backlog where every remaining issue says why it is still open.

Read `references/grinding.md` first. It holds the rules for unattended work that this skill shares with `grind-prs`: deciding without asking, the decisions and open-questions ledger, treating user input as a stack, following the repo's conventions, resource bounds, the watchdog, worktree cleanup, and the hard limits.

Implementing and landing **interleave**. A PR is not parked until the issue queue is empty: as soon as it is open it gets the treatment `grind-prs` gives a PR (reviews addressed, conflicts resolved, CI green, merged), while the next issues are already being implemented (see "Landing the PRs"). Issues may be worked **in parallel**, since opening PRs side by side is safe; landing them happens one at a time, in the top-level session.

## Work order

1. **Survey.**
   - Repo rules: `CONTRIBUTING.md`, `CLAUDE.md` / `AGENTS.md`, PR template, Taskfile / CI. Determine the base branch (`develop` if it exists, otherwise the default branch).
   - Issues: `gh issue list --state open --limit 200 --json number,title,labels,assignees,author,body,comments,updatedAt`.
   - **A given selection narrows the queue.** If the user named issues or ranges ("issues 5-12", "#3, #7 and 20-25"), the queue is exactly those, ranges inclusive, and not the whole backlog. Numbers in a range that are closed, or that are PRs (issues and PRs share one number space), are passed over. The rest of the survey still applies inside the selection. An epic in the selection brings its sub-issues with it. Nothing else is pulled in: an issue blocked by one outside the selection is skipped with that reason and goes into the open questions; findings are still filed as issues, but not worked; the re-list at the end checks the selection only.
   - Open PRs: `gh pr list --state open --json number,headRefName,baseRefName,closingIssuesReferences,body`, to see which issues are already being worked.
   - Relations: sub-issues and blocked-by links (`gh issue view <n> --json parent,subIssues,blockedBy` where available, otherwise `Depends on #n` lines and task lists in the bodies). They decide the order.
   - Set aside, with a note in the ledger: issues that already have an open PR, issues assigned to someone else, pure discussions or questions with nothing to implement, and issues labeled as later work (`future`, `someday`, `icebox`) unless the user asked for them.
   - **Epics are not work items.** An issue that only groups sub-issues (label `epic`, or it has sub-issues) is never implemented directly: its sub-issues are. When the last one is done, say so in a comment on the epic and leave closing it to the user, unless GitHub closes it by itself.

2. **Order the queue.** The order is yours to choose; pick the one that leaves the least rework:
   - Blockers before what they block; within that, issues that unblock the most first, then bugs, then the rest. Follow epic order where the backlog has one (`E0` before `E1`).
   - Spikes before the issues that wait for their answer.
   - Cheap, self-contained issues early: they produce reviewable PRs quickly.
   - Issues touching the same code next to each other, so their relation (independent, or stacked) is a deliberate choice.
   - Sort the queue into **lanes** (see "Working in parallel"): issues that are independent of each other go into different lanes and run side by side; issues that depend on or overlap each other share a lane and run in sequence.
   - Say the order, the lanes and the reasoning in a few lines, then start. Don't wait for approval.

3. **For each issue** (several at once, one per lane):
   1. **Triage.** Read the issue and its comments, then the code it concerns.
      - *Clear:* implement it.
      - *Clear enough with an assumption:* implement it, state the assumption in the PR body and the ledger.
      - *A spike* (label `spike`, or the issue asks a question instead of a change): do the investigation, write the answer and the evidence as a comment on the issue, file follow-up issues for what it implies, and close the spike. A prototype goes into a PR only if it is worth keeping.
      - *Not meaningfully implementable* (contradictory, no acceptance criteria you can infer, needs a product or security decision, needs access you don't have, already fixed): comment on the issue and move on. See "Skipped issues" in `references/issue-linking.md`. If it is already fixed, say where, and leave closing to the user.
   2. **Branch.** Independent off the base by default, freshly fetched: earlier PRs of this run have landed there in the meantime. **Stack on another open PR's branch only when this change needs that PR's code and that PR can't land yet** (it waits on an approval or a slow check); a stack costs a retarget and a rebase at merge time, so don't build one for tidiness. Create the branch with `gh issue develop` so it is linked to the issue. Every issue worked in parallel gets its own worktree; two agents never share a checkout.
   3. **Implement.** Follow the language skills and repo style from the start. Add or adjust tests. Run the repo's own checks (the ones CI runs), bounded as `references/grinding.md` describes. A PR that fails its own CI is not done.
   4. **Review before it leaves.** If the session has a review skill or tool (for example `ponytail-review`, `code-review`, `security-review`), run it on the change and fix what it finds that is real. Findings outside this issue's scope become new issues. See "Review and audit".
   5. **Commit and push**, following the `commit` skill's conventions.
   6. **Open the PR**, following the `pr` skill's conventions, **ready for review**, against the right base (the parent branch for a stacked PR; name the parent PR in the body).
   7. **Link it.** `Closes #N` if the PR fully resolves the issue, `Refs #N` plus an issue comment if only in part. Verify with `closingIssuesReferences`. Details and the traps are in `references/issue-linking.md`.
   8. **Queue it for landing.** The lane reports the PR to the top-level session, which lands it (see "Landing the PRs"). The lane does not wait for the merge.
   9. **Clean up.** Remove the worktree, temp files and oversized build output; sweep for stuck shells and subagents.

4. **File what you find.** Bugs, debt and follow-ups you notice along the way do not go into the PR in hand. Search for an existing issue (`gh issue list --search`), file a new one if there is none, and append it to the queue. An issue too large for one PR is split: several PRs with `Refs`, and `Closes` on the last.

5. **Land each PR as it comes.** See "Landing the PRs". This runs alongside step 3, not after it.

6. **Loop until the queue is empty**, then list the open issues once more; new ones may have arrived, including your own. Stop when every PR of this run is merged, armed for auto-merge or explained, and every issue left is skipped-with-comment, set aside, or waiting on an open question.

7. **Report.** PRs merged, armed for auto-merge, and left open and why (with their issues and whether they close or mention them), issues skipped and why, issues filed, decisions made, open questions, and confirmation that worktrees and background work are cleaned up.

## Working in parallel

Work on several issues at once wherever it is possible and pays off. A backlog of unrelated issues done strictly in sequence wastes most of the time waiting on builds and CI.

**Parallel when independent.** Two issues can run side by side when neither needs the other's code and they touch different parts of the codebase. Each gets its own subagent, its own worktree, its own branch off the base, and ends in its own PR.

**Sequential when coupled.** Put issues in the same lane, one after the other, when:

- one needs the other's change (the second starts from the base once the first has merged, or as a stack on its pushed branch if the merge is held up);
- they edit the same files or the same function, so their PRs would conflict with each other;
- they both touch a conflict magnet: lockfiles, generated code, numbered migrations, a changelog, a central registry or routing table, shared config.

When unsure whether two issues overlap, look at the files each would touch before deciding. Guessing "independent" and being wrong produces two PRs that can't both merge cleanly.

**Not everything is worth a lane.** A five-minute fix is done faster inline than briefed to a subagent. Parallelism is for work that takes real time.

**The machine sets the width.** Start with two or three lanes. Editing and reading in parallel is cheap; builds and test runs are not, so follow the resource rules in `references/grinding.md`: cap each lane's build jobs so the lanes together stay within the machine, queue heavy builds when they don't fit side by side, and drop to fewer lanes as soon as load, memory or disk get tight. Widen again only when a check shows room.

**The orchestrator stays single.** Lanes implement. The top-level session keeps the queue, assigns issues to lanes, checks each PR's issue link, lands the PRs, files new findings (after a duplicate search, so two lanes don't file the same issue), keeps the ledger, and sweeps for stuck lanes and leftover worktrees. A lane that finishes takes the next issue that is independent of everything still in flight.

## Landing the PRs

A backlog is only worked off when its PRs are merged, and later issues build on earlier ones. So PRs are landed **as they are opened, interleaved with the implementation**. Don't let them pile up for a `grind-prs` run at the end: a long unmerged queue conflicts with itself, and every issue started meanwhile starts from a stale base.

The top-level session keeps a **landing queue** next to the issue queue. A PR enters it when its lane opens it. While the lanes go on implementing, the top-level session takes one PR at a time from the landing queue and gives it the full per-PR treatment of the `grind-prs` skill (its step 4, with `references/merging.md`):

1. bring it up to date only if it conflicts or the repo requires it;
2. address the review findings from humans and bots, via `address-review` where installed, and reply in the threads;
3. wait for CI and re-review in the background, fix what fails, at most three rounds;
4. arm auto-merge or merge, using the repo's merge method;
5. confirm the merge, check that the linked issue closed, delete the branch, clean up.

What the interleaving changes:

- **Waiting is filled with issue work.** Review bots and CI take minutes. While a PR waits, the lanes implement, and the top-level session triages and briefs the next issue. Come back to the PR when its checks or reviews are in.
- **One PR at a time through the merge**, in the order they became ready, stack parents before their children. Conflicts are resolved only on the PR about to merge, as in `grind-prs`. A subagent may fix a conflict or a review finding; only the top-level session merges.
- **Each new issue starts from the base as it is now.** Fetch before branching. Lanes already in flight are not rebased for every merge: their PR is brought up to date when its turn in the landing queue comes, if it needs it at all.
- **A PR that can't merge yet doesn't stop the grind.** Missing a required approval: arm auto-merge, record it, go on. Issues that need its code are stacked on it; issues that don't are unaffected. A PR with a real objection standing stays open with the reason in the ledger.
- **Only this run's PRs.** PRs that were open before the run belong to a `grind-prs` run of their own. Touch one only when an issue in the queue is blocked behind it, and say so in the ledger.

At the end, look at the landing queue once more: auto-merges may have landed, a pending PR may now conflict.

If `grind-prs` is not installed, or the user said to open PRs only, don't merge: note in the ledger which PRs wait and which issues are blocked behind them.

## Review and audit

Use the review tooling the session offers; don't skip it because nobody is watching.

- **Per change, a review**, before the PR is opened (step 3.4). Fix real findings in the same branch. This catches what CI doesn't and saves a review round later.
- **Now and then, an audit** of the whole codebase, if an audit skill is available (for example `ponytail-audit`): after an epic is finished, or after every ten or so merged PRs, and once at the end. An audit looks at what the individual reviews can't see: duplication across PRs, things that should be merged or deleted, risky code without tests. **File its findings as issues** (after a duplicate search) and append them to the queue; they are then worked like any other issue. Don't fix audit findings ad hoc outside the queue.
- Run audits on the base branch with the PRs landed, in the top-level session or one subagent, not in every lane.
- A finding you judge wrong is not fixed; note it in the ledger in one line if it is a recurring one.

What this skill never does on its own is start broad research or ideation: skills such as `research-and-ideate` are run by the user only. If a backlog runs dry or an issue needs research beyond a spike, that goes into the open questions.

## Judgment calls

- **One issue, one PR is the default, not a law.** Two issues that are the same change get one PR closing both. One issue that is three changes gets three PRs.
- **Small and correct beats complete and sprawling.** If full resolution needs a decision you can't make, ship the part that doesn't, as a partial PR, and put the decision in the open questions.
- **Don't guess requirements into existence.** An assumption is fine when one reading is clearly the most plausible. When two readings are equally plausible and lead to different designs, skip with a comment that asks exactly that.
- **Subagents implement, the orchestrator decides.** Hand a subagent one issue with a complete brief: the issue text, base branch, branch name, conventions, resource caps, attribution rules, and what to report back. Keep ordering, linking checks and the ledger in the top-level session.

## Reference files

- `references/grinding.md` — rules for unattended work: decisions ledger, user input as a stack, repo conventions, resource bounds, watchdog, worktrees, untrusted text, hard limits.
- `references/issue-linking.md` — closing vs. mentioning, linked branches, the keyword traps, stacked and Git-Flow cases, comments for skipped issues.
