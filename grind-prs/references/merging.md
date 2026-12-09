# Merging: order, stacks, conflicts

## Which PRs are in scope

**Excluded: release PRs.** They are cut on purpose, by a person or a release tool, at a time someone chose. Recognize them by any of:

- Author or branch of a release tool: release-plz (`release-plz-*`), release-please (`release-please--*`), changesets (`changeset-release/*`), semantic-release and similar.
- Head branch `release/*` or `hotfix/*`, or a Git-Flow `develop` → `main` PR.
- A title like `chore: release`, `Release v1.2.3`, `Version Packages`, or a diff that only bumps versions and the changelog.

When unsure whether a PR is a release PR, skip it and list it in the report.

**Excluded: drafts.** A draft is the author saying "not ready". Skip and list it.

**Excluded: PRs you can't push to** (forks without maintainer edit access). Review findings there belong to the author. Skip and list it; merge it only if it is already green, approved and conflict-free.

**Included: Dependabot and other dependency bots** (Renovate too), with the special handling below.

## Order

You choose the order. Aim for the fewest conflicts and the least repeated CI:

1. Stack bottoms before the PRs built on them. Find stacks by matching each PR's `baseRefName` against other PRs' `headRefName`.
2. Green, approved, conflict-free PRs first: they merge at once and shrink the field.
3. Dependency bumps early, lockfile-only ones together, since every other PR then rebuilds against the new lockfile once instead of conflicting with it later.
4. Among PRs touching the same files, the smaller or older one first.
5. Large or contentious PRs last.

Re-read the list after every merge; `mergeable` changes as the base moves.

## Merge method

Take it from the repo, in this order: a documented rule, the allowed methods (`gh api repos/{owner}/{repo} -q '{squash: .allow_squash_merge, merge: .allow_merge_commit, rebase: .allow_rebase_merge, auto: .allow_auto_merge}'`), what merged PRs in history used. If all are silent, squash.

```bash
gh pr merge <n> --auto --squash      # auto-merge available: arms it, merges when requirements are met
gh pr merge <n> --squash             # no auto-merge: only once checks and required reviews are satisfied
```

Add `--match-head-commit <sha>` on a direct merge so nothing pushed in the meantime slips in unreviewed. Never `--admin`.

If a required human approval is missing, arm auto-merge where available and move on; otherwise record the PR under open questions as "ready, waiting for approval".

## Conflicts: resolve once, at the last moment

**Resolve conflicts only on the PR that is about to merge, right before it merges.** Do not walk through the other open PRs "fixing them up" after each merge.

Why this matters: with squash merges, every merge replaces a branch's commits with one new commit on the base. Any branch rebased or merged earlier is immediately out of date again and conflicts again, often in the same lines. Resolving ahead of time means resolving the same conflict once per PR merged in front, and re-running CI for each. Resolving at the last moment means once.

### A PR straight off the base

Follow the repo's habit (rebase vs. merge). Default: merge the base into the branch. It needs no force-push and keeps review comments attached to their lines.

```bash
git fetch origin
git switch <branch> && git merge origin/<base>
# resolve, run the checks, commit, push
```

Resolve by understanding both sides. If the two changes genuinely disagree (same function, different intent), don't pick a winner by coin toss: keep both intents where possible, otherwise skip the PR with a comment and an open question.

### A stacked PR whose parent just squash-merged

The child branch still contains the parent's original commits, which now exist on the base as one different commit. A plain merge or rebase replays them and conflicts with itself. Replay only the child's own commits instead:

```bash
git fetch origin
gh pr edit <child> --base <base>                 # if GitHub hasn't retargeted it already
git rebase --onto origin/<base> <old-parent-tip> <child-branch>
git push --force-with-lease
```

`<old-parent-tip>` is the last commit of the parent branch before it was merged. Note it down before merging the parent (`git rev-parse origin/<parent-branch>`), because the branch may be deleted afterwards.

Do this for the **direct child only, and only when it is that child's turn**. Grandchildren stay as they are until their own parent has merged. Retarget children before deleting a parent branch, so no PR is closed by its base disappearing.

### Dependency-bot PRs

- **Conflict:** comment `@dependabot rebase` (or `@dependabot recreate` if the branch was edited), and move on; come back when it has updated. Pushing your own conflict resolution makes Dependabot stop maintaining that PR. Renovate: tick the rebase checkbox in the PR body, or leave it to its schedule.
- **The bump breaks the build or tests:** fix it with a commit on the bot's branch. That is real work the bot can't do.
- **Major-version bumps** with breaking changes: treat as a normal PR; if the migration is large, skip with a comment and an open question.

## After each merge

1. Confirm it merged (`gh pr view <n> --json state,mergedAt`). An armed auto-merge is not a merge yet: keep the PR on a "pending" list and check it during the sweeps.
2. Linked issues: check they closed. Keywords don't act on PRs merged into a non-default branch, so close those by hand: `gh issue close <i> --reason completed --comment "Resolved by #<n>."`. Issues the PR only mentioned stay open.
3. Delete the branch if the repo doesn't do it automatically and no open PR is based on it.
4. Remove the worktree, clean build output, `git fetch --prune`.
