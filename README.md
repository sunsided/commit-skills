# commit-skills

Six skills for Claude Code:

- **`commit`** — turns a dirty working tree into a clean series of well-described commits. Detects the repo's commit style, groups changes by intent, writes Why-first bodies, surfaces issue links, then stages and commits.
- **`pr`** — drafts pull-request titles and bodies oriented around what a human reviewer needs: summary, motivation, key changes, risks, and an explicit "where to start reading" section. Adds a small Mermaid diagram (often before/after) when the change has a shape worth seeing. Matches the repo's PR template if present. Never enumerates commits, never mentions tooling.
- **`address-review`** — works the *other* side of a PR: reads the review comments off the current branch's PR (or ones you paste in), judges each as a defect, suggestion, opinion, or question, fixes what's valid as repo-style commits, and replies in-thread to every actionable comment — citing the fixing commit's short SHA as a bare, auto-linking hash. Pushes back with reasoning instead of caving on wrong suggestions; never silently drops a comment; leaves thread-resolving to the reviewer.
- **`grind-issues`** — unattended mode for the issue backlog: surveys every open GitHub issue (or just the ones you name: "issues 5-12"), picks an order, implements them (independent issues in parallel, coupled ones in sequence) and opens a ready-for-review PR per unit of work. PRs that fully resolve an issue close it, partial ones only mention it. Issues that can't be implemented meaningfully get a comment; new findings are filed and worked later. Works epics through their sub-issues, answers spikes, runs available review and audit tooling in between, and lands each PR while the grind goes on, the way `grind-prs` would: review findings addressed, conflicts resolved, merged. Implementing and merging interleave; there is no separate merge pass at the end.
- **`research-and-ideate`** — manual only (`/research-and-ideate <topic>`): researches what the codebase could become, with parallel subagents covering the web, arXiv preprints and papers, competitors, standards and tangential questions, also reading the repo's own past issues and PRs, distills the findings with the strongest model available, and, after asking once, files the result as a GitHub backlog: epics (`E0 Name`), issues in them (`E1.3 Name`) linked as sub-issues with user story, use cases and requirements, dependencies, spikes and future-expansion items. Never starts by itself and is never called by another skill.
- **`grind-prs`** — the PR counterpart: takes every open PR, or just the ones you name: "PRs 3-5 and 7-10" (Dependabot included, release PRs and drafts excluded), resolves conflicts, addresses review findings from humans and bots, pushes, replies, then arms auto-merge or merges — one PR at a time, never cascading conflict resolution through a stack.

Built and validated with [`skill-creator`](https://github.com/anthropics/claude-code/tree/main/plugins/skill-creator).

## Layout

```
commit-skills/
├── commit/
│   ├── SKILL.md
│   └── references/   # style detection, splitting heuristics, issue links, message templates
├── pr/
│   ├── SKILL.md
│   └── references/   # body structure, review guidance, PR templates
├── address-review/
│   ├── SKILL.md
│   └── references/   # github comment APIs, triage taxonomy + reply cookbook
├── grind-issues/
│   ├── SKILL.md
│   └── references/   # unattended-work rules, issue linking (close vs. mention)
├── research-and-ideate/
│   ├── SKILL.md
│   └── references/   # research fan-out and distillation, backlog structure and linking
├── grind-prs/
│   ├── SKILL.md
│   └── references/   # unattended-work rules, merge order, stacks, conflicts
├── fixtures/         # reproducible git-repo scenarios used by evals
├── .github/workflows/release.yml  # on tag: package, attest, publish a release
└── Taskfile.dist.yaml # install, uninstall, build, versions, clean
```

The `*-workspace/` directories (`commit-workspace/`, `pr-workspace/`, `address-review-workspace/`) hold per-iteration eval results; they're not part of the installed skill.

## Installation

### Option A — symlink into the personal skills dir (recommended for local use)

```bash
task install      # links every skill into ~/.claude/skills
task uninstall    # removes those links again
```

`task install` is safe to re-run and picks up new skills automatically; it refuses to replace a real file or directory. `task uninstall` only removes links that point into this checkout. Both need [go-task](https://taskfile.dev).

Without go-task, link by hand, once per skill:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)/commit" ~/.claude/skills/commit
```

Restart Claude Code (or run `/reload-plugins` if loaded via plugin) to pick them up.

### Option B — install the packaged `.skill` files

Download them from the [latest release](https://github.com/sunsided/commit-skills/releases/latest), or build them yourself:

```bash
task build        # writes dist/<name>.skill for every skill
task clean        # removes dist/
```

Needs `zip` and [`yq`](https://github.com/mikefarah/yq). The build fails if a `SKILL.md` has invalid frontmatter or a description longer than 1024 characters, the limit Claude enforces on upload. Eval and benchmark data stay out of the bundles.

Use the resulting `.skill` files via the Claude Code skill installer (`/plugin install` or drag-and-drop in the UI, depending on your version).

Release bundles carry a build provenance attestation. To check that a download was built by this repository's release workflow:

```bash
gh attestation verify commit.skill --repo sunsided/commit-skills
```

### Option C — copy into a project's `.claude/skills/`

For a single repo:

```bash
mkdir -p /path/to/repo/.claude/skills
cp -r commit         /path/to/repo/.claude/skills/
cp -r pr             /path/to/repo/.claude/skills/
cp -r address-review /path/to/repo/.claude/skills/
cp -r grind-issues   /path/to/repo/.claude/skills/
cp -r grind-prs      /path/to/repo/.claude/skills/
```

Commit the result if the repo opts into per-project skills.

## Usage

The skills auto-trigger on natural-language requests. Examples:

| Request | Skill |
|---|---|
| "commit this" | `commit` |
| "split these changes into proper commits before I open a PR" | `commit` |
| "write a commit message for the auth refactor" | `commit` |
| "open a PR against main" | `pr` |
| "draft a PR description, base is develop" | `pr` |
| "make a pull request and link MED-481" | `pr` |
| "fix the review comments on my PR" | `address-review` |
| "go through the reviewer's feedback and reply in the threads" | `address-review` |
| "address the requested changes on #418, cite the fix commits" | `address-review` |
| "grind through all the open issues, I'm out for the afternoon" | `grind-issues` |
| "implement every open ticket, one PR each, skip what makes no sense" | `grind-issues` |
| "get all the open PRs merged while I'm away" | `grind-prs` |
| `/research-and-ideate streaming parsers for genomic file formats` | `research-and-ideate` (only this way) |
| "work off the PR queue: fix conflicts and review comments, then merge" | `grind-prs` |

The skills also respond to slash commands: `/commit`, `/pr`, `/address-review`, `/grind-issues`, and `/grind-prs`. `research-and-ideate` responds to its slash command only.

## How they work, briefly

The three single-step skills follow the same shape:

1. **Look at the actual state.** `git status`, `git log`, `git diff`, branch name—nothing is guessed. `address-review` adds the PR's review comments (`gh api` across inline threads, review summaries, and conversation comments).
2. **Detect the repo's style.** Conventional Commits vs. plain imperative vs. gitmoji (ticket IDs always go in a `Refs:` footer, never the subject); for PRs, the `.github/pull_request_template.md` if present. `address-review` reuses the same commit-style detection for its fix commits.
3. **Apply judgment.** Group commits by intent (a Taskfile alongside a benchmark is one commit; alongside an unrelated API change it's two). For PRs, lead with what a reviewer needs to know. For reviews, triage each comment into fix-and-reply vs. reply-only—and never silently drop one.
4. **Confirm, then execute.** The `commit` skill stages and commits per group. The `pr` skill emits the title + body as text and optionally runs `gh pr create`. The `address-review` skill shows a plan, then (on your go-ahead) pushes and posts in-thread replies citing the fix SHAs—push first, so the bare SHA auto-links.

The two `grind-*` skills sit on top of these and drop step 4: invoking them *is* the go-ahead. They run unattended, use `commit`, `pr` and `address-review` for the individual steps when those are installed, open PRs ready for review, keep a ledger of the decisions they made and the questions only you can answer, bound their CPU, memory and disk use, and clean up worktrees and background work. Ideas you drop in while they run are filed as issues and picked up in queue order. Merges always happen in the top-level session, never in a subagent.

### From idea to merged code

The skills chain up. You start the first two links; the rest follows on its own:

```
/research-and-ideate <topic>      you: research, then a backlog of epics and issues
        ↓
/grind-issues                     you: implement the backlog, one PR per unit of work
        ↓ uses
   commit → pr                    per change
        ↕ interleaved with
   grind-prs → address-review     per PR, as soon as it is open: conflicts, review findings, merge
```

`research-and-ideate` is deliberately not part of any automatic chain: it is expensive and creates many public issues, so it only runs when you type its name. It files the backlog and stops; it never starts `grind-issues`.

Each skill has a `references/` directory with the details:

- `commit/references/styles.md` — commit-style detection
- `commit/references/splitting.md` — when to split, when to keep together
- `commit/references/issue-links.md` — where to look for ticket IDs
- `commit/references/messages.md` — subject + body templates (Why-first)
- `commit/references/branching.md` — branch naming: the repo's pattern, else `feature/<slug>` (same file in `pr/`)
- `pr/references/body-structure.md` — PR body templates by change type
- `pr/references/review-guidance.md` — writing the "review notes" section
- `pr/references/pr-templates.md` — matching `.github/pull_request_template.md`
- `pr/references/diagrams.md` — Mermaid diagrams in the PR body: when, which type, before/after, keeping them short
- `address-review/references/github-api.md` — fetching the three comment surfaces and replying in-thread
- `address-review/references/triage.md` — the comment taxonomy and a reply cookbook
- `grind-issues/references/issue-linking.md` — closing vs. mentioning an issue, linked branches, the closing-keyword traps
- `grind-prs/references/merging.md` — which PRs are in scope, merge order, last-moment conflict resolution, stacked PRs, dependency bots
- `research-and-ideate/references/research.md` — research threads, briefing subagents, web and arXiv search, reading papers, distillation
- `research-and-ideate/references/backlog.md` — epic and issue numbering, spikes and future items, labels, body templates, sub-issue and dependency links
- `grind-*/references/grinding.md` — the shared rules for unattended work (same file in both skills)

## Re-running the evals

`commit`, `pr` and `address-review` each have `evals/evals.json` and a set of `fixtures/` shell scripts. The fixtures set up reproducible git repos with realistic working-tree states (mixed changes, coupled tooling, ticket-prefixed history, feature branch with template, etc.).

To regenerate a fixture into a target directory:

```bash
bash fixtures/commit/mixed-changes.sh /tmp/eval-repo
```

The `address-review` fixtures build a branch whose code contains the exact issues a reviewer would flag; the review comments themselves are supplied in the eval prompt (the skill's "user-provided comments" path), so the evals stay hermetic and don't need a live GitHub PR. The live `gh` fetch-and-reply path is therefore exercised by hand, not by the eval harness.

`research-and-ideate` has no evals: it can't be triggered by phrasing, and its behavior needs live web access and a GitHub repo. The `grind-*` skills only ship `evals/trigger-eval.json` (does the skill trigger on the right requests). Their behavior needs a live GitHub repo with real issues and PRs, so it is checked by hand, not by fixtures.

The evals themselves use `skill-creator`'s eval harness; see that plugin's documentation.

## Versions and releases

Each skill has its own version in its `SKILL.md` frontmatter (`metadata.version`, `MAJOR.MINOR.PATCH`); bump it when that skill's behavior changes. `task versions` lists them, and `task build` fails on a missing or malformed one.

The repository is released as a whole. Pushing a tag `v*` runs `.github/workflows/release.yml`, which packages every skill with `task build`, attests the bundles, and publishes a GitHub Release with the `.skill` files attached and the per-skill versions in its notes:

```bash
git tag v1.2.0 && git push origin v1.2.0
```

## What's intentionally not in the skills

- **No tooling attribution.** No "written with Claude", no `Generated-by:` trailers, no co-authored-by lines. Commit messages and PR descriptions are durable artifacts read by humans long after the tool that wrote them is forgotten.
- **No commit list in PRs.** The reviewer sees commits on the "Files changed" tab; restating them in the body wastes their attention.
- **No verification chatter in PRs.** "Verified by running `cargo test`" belongs in CI, not the PR body.
- **No backticked SHAs in review replies.** `address-review` writes the fixing commit hash bare (`Fixed in 4f2a1c8`), because GitHub only auto-links an unwrapped hex SHA. It also never auto-resolves a reviewer's thread, and never makes a change it disagrees with just to close one.

- **No going around the repo's rules while grinding.** The `grind-*` skills never merge with `--admin`, never bypass branch protection or required reviews, never dismiss a review or resolve a reviewer's thread, never touch release PRs, and never close someone else's PR. What they can't finish ends up in the open questions.

## License

[EUPL-1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12). See `LICENSE`.
