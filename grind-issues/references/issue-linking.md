# Linking PRs to issues

A PR either **closes** an issue or **mentions** it. Getting this wrong is costly in both directions: an issue closed by a PR that did half the work disappears from the backlog, and a finished issue that stays open gets implemented twice.

## Fully resolves: close it

1. Create the branch from the issue, so GitHub records the link as an object and not only as text:

   ```bash
   gh issue develop <n> --name feature/<slug> --base <base> --checkout
   # or straight into a worktree:
   gh issue develop <n> --name feature/<slug> --base <base> --checkout --worktree <path>
   ```

   The branch shows up under the issue's *Development* section, and a PR opened from it is linked to the issue.

2. Put a closing keyword in the PR body, one per issue, each on its own line:

   ```
   Closes #123
   Closes #124
   ```

   `Closes`, `Fixes` and `Resolves` all work; use `Fixes` for bugs if the repo does. `Closes #123, #124` closes only the first.

3. **Verify the link exists:**

   ```bash
   gh pr view <pr> --json closingIssuesReferences -q '.closingIssuesReferences[].number'
   ```

   The issue number must be in the output. If it isn't, see "When the keyword doesn't link" below.

## Partially resolves: mention it

Use a neutral reference in the PR body and leave the issue open:

```
Refs #123
```

`Part of #123` and `See #123` work too. Then comment on the issue: what this PR covers, and what remains.

**Keyword trap:** GitHub matches the keyword, not the sentence. "Partially fixes #123", "Does not close #123" and "First step to resolve #123" all close the issue on merge. Keep `fix`, `close` and `resolve` (in any form) away from the issue number unless you mean it.

When a large issue is split over several PRs, only the PR that completes it carries `Closes`. All earlier ones use `Refs`.

## When the keyword doesn't link

Closing keywords only take effect on PRs that target the repository's **default branch**. That excludes two common cases:

- **Stacked PRs**, whose base is another feature branch.
- **Git-Flow repos**, where PRs target `develop` and `main` is the default.

In both cases keep the `Closes #N` line (it documents intent, and takes effect if the PR is later retargeted to the default branch) and rely on the linked branch from `gh issue develop` for the Development link. If `closingIssuesReferences` is still empty, add the issue to the ledger as "close manually after PR #M merges". Whoever merges (`grind-prs`, or the user) then closes it:

```bash
gh issue close <n> --reason completed --comment "Resolved by #<pr>."
```

## Other trackers

IDs from Jira, Linear, YouTrack and the like are not GitHub issues. They go in a `Refs: KEY-123` commit footer and the PR body, the same way the `commit` skill handles them.

## Skipped issues

An issue you decide not to implement gets a comment, never silence and never a close:

- What is missing or contradictory, concretely.
- The one question whose answer would unblock it.
- If you explored: what you found, so the next person doesn't repeat it.

Leave labels, assignees and state alone unless the repo has an obvious label for this (`needs-info`, `blocked`) that is already in use.
