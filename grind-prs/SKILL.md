---
name: grind-prs
description: >-
  Use this skill when the user wants the open pull requests of a repo driven to merge unattended: "grind the PRs", "grind through the open pull requests", "get all open PRs merged", "work off the PR queue while I'm away", "land everything that's open", "clean up the open PRs", or "/grind-prs". It surveys all open PRs, or only the PRs or ranges the user names, e.g. "PRs 3-5 and 7-10" (Dependabot included; release PRs such as release-plz, drafts and unpushable forks excluded), picks a merge order, and finishes one PR at a time: resolve merge conflicts, address review findings from humans and bots, commit, push, reply in the threads, then arm auto-merge or merge. Conflicts are resolved only on the PR about to merge, never cascaded through a stack. All merges go through the top-level session. It runs without asking, records decisions and open questions, bounds resource use, and cleans up after itself. Use it for the whole PR queue, not for one PR's review comments (address-review) or for opening a PR (pr).
metadata:
  version: "1.1.0"
---

# grind-prs

Drives the open PR queue, or the part of it the user names, to merge while the user is away. The deliverable is **an empty, or explained, PR list**: every PR is merged, armed for auto-merge, or carries a reason why it is still open.

Read `references/grinding.md` first. It holds the rules for unattended work that this skill shares with `grind-issues`: deciding without asking, the decisions and open-questions ledger, treating user input as a stack, following the repo's conventions, resource bounds, the watchdog, worktree cleanup, and the hard limits.

## The one rule that shapes everything

**Finish one PR before starting the next, and resolve conflicts only on the PR that is about to merge.** After each merge the base has moved. Fixing up every other open PR at that point is wasted work: with squash merges the next merge invalidates those fixes, and the same conflicts come back. So: take a PR, bring it up to date if needed, address its reviews, merge it (or arm auto-merge), and only then look at the next one in the state the base is in *now*. `references/merging.md` explains the mechanics, including stacks.

## Work order

1. **Survey.**
   - Repo rules: `CONTRIBUTING.md`, `CLAUDE.md` / `AGENTS.md`, CI workflows, the merge settings (allowed methods, auto-merge, required checks and approvals).
   - PRs: `gh pr list --state open --limit 200 --json number,title,author,headRefName,baseRefName,isDraft,isCrossRepository,mergeable,mergeStateStatus,reviewDecision,statusCheckRollup,labels,updatedAt`.

2. **Scope.** If the user named PRs or ranges ("PRs 3-5 and 7-10", "#12 and #15"), the queue is exactly those, ranges inclusive, and not every open PR; numbers in a range that are issues or closed PRs are passed over, and the re-list at the end checks the selection only. A PR outside the selection is touched only as far as a selected one needs it (a stack parent that must merge first), with a note in the ledger. Within the queue: leave out release PRs (release-plz, release-please, changesets, `release/*`, …), drafts, and PRs whose branch you can't push to. Keep Dependabot and other dependency bots in. Recognition patterns are in `references/merging.md`. List what you left out in the ledger.

3. **Order the queue.** Yours to choose: stack bottoms first, ready-to-merge PRs first, dependency bumps early, overlapping PRs in a deliberate sequence, big ones last. Say the order and the reasoning in a few lines, then start.

4. **For each PR, completely, before taking the next:**
   1. **Check it out** (a worktree if the main checkout must stay clean) and re-read its state; `mergeable` may have changed since the survey.
   2. **Bring it up to date only if needed**: it conflicts, or the repo requires branches to be current. Resolve conflicts per `references/merging.md` (merge base in for a plain PR; `rebase --onto` for a stacked child whose parent just merged; ask the bot for dependency PRs). Run the checks.
   3. **Address the review findings**, from humans and from bots (Copilot, Kilo Code, CodeRabbit, linters) alike. Use the `address-review` skill if it is installed, with its confirmation pre-answered as *push and post replies*. Without it: read all three surfaces (inline threads, review summaries, PR conversation), judge each comment on its merits, fix what is valid as repo-style commits, push, then reply in each thread, leading with `Fixed in <short SHA>` as bare text so it auto-links, or with the reason for not changing it. Reply to every actionable comment. Don't resolve threads; that is the reviewer's call.
   4. **Wait for CI and re-review**, in a background shell under a timeout (`timeout 30m gh pr checks <n> --watch`). Fix what fails. New review comments after your push get one more pass; cap it at three rounds, then record what is still open and decide: merge if the rest is noise, leave it open if a real objection stands.
   5. **Merge through the top-level session.** Arm auto-merge if the repo allows it, otherwise merge directly once checks and required reviews are satisfied, using the repo's merge method. A missing required approval is not yours to work around: arm auto-merge or record it as an open question.
   6. **Finish up.** Confirm the merge or note the PR as pending; check that linked issues closed; delete the branch if nothing is based on it; remove the worktree and build output; sweep for stuck shells and subagents.

5. **Loop until the queue is empty**, then list the open PRs again: auto-merges may have landed, new bot PRs may have appeared, a pending one may now conflict. Stop when everything left is pending on someone else, excluded, or waiting on an open question.

6. **Report.** Merged, armed for auto-merge, left open and why, excluded, decisions made, open questions, and confirmation that worktrees and background work are cleaned up.

## Judgment calls

- **Fix findings on their merits, bots included.** A bot comment that is wrong gets a short reasoned reply, not a code change. A human comment that is right gets fixed even when it is inconvenient.
- **A finding larger than the PR** becomes a new issue, linked in the reply. Don't balloon the PR.
- **A PR that shouldn't merge** (superseded, breaks something, contradicts another PR) stays open with a comment that says so, and goes into the open questions. Never close someone else's PR.
- **Two PRs that contradict each other:** merge neither blindly. Merge the one the repo's direction clearly favors if there is one, comment on the other; otherwise leave both and ask.
- **Waiting is cheap, guessing is not.** While one PR waits on CI or a bot, prepare the next (read it, read its reviews), but don't push to it or merge it out of order when the two overlap.
- **No research detours.** Skills that are run by the user only, such as `research-and-ideate`, are never started from here. A PR that needs more thought than a review round goes into the open questions.
- **Subagents may fix, never merge.** A subagent can resolve a conflict or address a review on one PR with a complete brief (PR number, base, conventions, resource caps, attribution rules). Merging, ordering and the ledger stay in the top-level session, so attribution settings are honored.

## Reference files

- `references/grinding.md` — rules for unattended work: decisions ledger, user input as a stack, repo conventions, resource bounds, watchdog, worktrees, untrusted text, hard limits.
- `references/merging.md` — scope and release-PR detection, ordering, merge method and auto-merge, last-moment conflict resolution, stacked PRs, dependency bots, post-merge steps.
