# Backlog: epics, issues, links

The research ends up as GitHub issues that someone, or `grind-issues`, can pick up and build without having been part of the research. Each issue must stand on its own.

No human has cross-checked these requirements. Work as if one will: thorough enough that a reviewer finds nothing to fix, and honest enough to mark what is a proposal.

## Structure

```
E0 Foundations                      ← epic
├── E0.1 Define the core data model          ← issue, sub-issue of E0
├── E0.2 Spike: benchmark parser approaches  ← spike
└── E0.3 …
E1 <first capability area>
├── E1.1 …
└── E1.2 …
E7 Future: <later expansion>        ← future epic
```

- **Epics** describe an area and the functionality it should provide. Titles: `E<n> <Name>`. Start at `E0`; if the repo already has epics, continue after the highest number.
- **Issues** are units of work inside an epic. Titles: `E<n>.<m> <Name>`, numbered from 1 within the epic. An issue belongs to exactly one epic. Numbers are identifiers, not a ranking; later additions get the next free number.
- **Epic order follows the strategy**: `E0` is what everything else needs (foundations, architecture, quality gates). The next epics win the niche. Later ones expand from it. Future epics come last.
- **Size**: an issue should be one reviewable PR, a few at most. Something bigger is split, or becomes its own epic. An epic with more than about a dozen issues is probably two epics.

## Kinds of issue

| Kind | When | Label |
|---|---|---|
| **Epic** | A capability area. Holds the rationale and the sub-issues. | `epic` |
| **Issue** | A feature, capability or piece of infrastructure that can be built now. | — |
| **Spike** | A question that must be answered before something can be specified: a feasibility check, a benchmark, a comparison of approaches, a claim from the research that needs verifying. Time-boxed; the deliverable is an answer written into the issue, plus follow-up issues. | `spike` |
| **Future** | Worth doing, not now: an expansion beyond the niche, something that depends on adoption, or an idea whose time depends on outside developments. Can be a single issue in an epic or a whole epic (`E7 Future: …`). | `future` |

Add a spike wherever a requirement would otherwise rest on a guess. Add future items generously: they are cheap, they show where the project could go, and they keep good ideas from being lost or from bloating the present scope.

Every issue this skill creates also gets one **provenance label**, `ideated`, so the whole batch can be filtered, reviewed, and if need be closed again in one go.

Before creating labels, look at what the repo has (`gh label list`). Reuse an existing label with the same meaning (`type: epic`, `research`, `enhancement`) instead of adding a near-duplicate. Create only what is missing:

```bash
gh label create epic    --description "Capability area grouping several issues" --color 5319E7
gh label create spike   --description "Time-boxed investigation; the result is an answer" --color FBCA04
gh label create future  --description "Later expansion, not in current scope" --color C5DEF5
gh label create ideated --description "Created by research-and-ideate; requirements not yet human-reviewed" --color BFDADC
```

If the repo uses GitHub issue types (`gh issue create --type`), set the fitting type in addition.

## Epic body

```markdown
## Goal

<Two or three sentences: what this area gives the user once it exists, and why it matters for the project's position.>

## Why

<What the research found: the gap, the state of the art, what competitors do or fail to do. Cite sources as links. Mark anything that rests on a single or unreviewed source.>

## Scope

- <Capability in scope>
- <…>

**Not in scope:** <what is deliberately left out, and where it lives instead (another epic, a future item)>

## Done when

<Observable outcome that tells a reader the epic is complete.>

## Depends on

<Other epics that must come first, as #numbers. Omit if none.>

> Proposed by research; not yet reviewed by a human. Scope and requirements are negotiable.
```

Sub-issues are shown by GitHub under the epic; don't maintain a hand-written list of them in the body.

## Issue body

```markdown
## User story

As a <who>, I want <what>, so that <why>.

## Use cases

- <Concrete situation in which this is used, with the trigger and the expected result.>
- <…>

## Requirements

- <Verifiable statement of behavior. "Parses files up to 4 GB in constant memory", not "is efficient".>
- <…>

## Notes

<Background from the research that the implementer needs: the technique to consider, the paper or tool it comes from (linked), known pitfalls. Keep design decisions open where the research doesn't settle them.>

## Depends on

<#numbers of issues that must be done first, each with a half-sentence why. Omit if none.>

> Proposed by research; not yet reviewed by a human. Requirements are negotiable.
```

Writing rules:

- **Short.** One user story; two to four use cases; three to eight requirements. An issue that needs more is two issues.
- **Requirements say what, not how.** Behavior a test or a reviewer can check. Leave the implementation to the implementer unless the research gives a specific reason for one approach; then give the reason.
- **Only the quality requirements that apply.** Don't paste performance, security and accessibility onto every issue; name them where this issue has a real one.
- **Sources as links**, at the claim they support. No source, no claim.
- **Self-contained.** Don't write "as discussed" or "see the research"; the reader has only this issue and its links.
- If a ticket-writing skill is installed (for example `ticket-engineering`), follow it for stories and requirements.

A **spike** replaces *Requirements* with:

```markdown
## Question

<The one question this spike answers.>

## Approach

<How to find out: what to build, measure, read or compare. A time box.>

## Deliverable

<The answer as a comment on this issue, with the evidence, and follow-up issues for what it implies.>
```

## Creating and linking

File only after the confirmation in the skill's step 7. Order matters, because links need issue numbers:

1. **Labels**, as above.
2. **Search for duplicates** before each creation: `gh issue list --state all --search "<key terms>"`. An existing open issue is linked or extended with a comment, not duplicated. A closed one that covers the idea is referenced, with a sentence on why the idea is raised again.
3. **All epics**, in order, without dependencies yet. Note each number.
4. **Issues**, epic by epic, each attached to its epic as it is created:

   ```bash
   gh issue create \
     --title "E1.3 Streaming decoder for chunked input" \
     --label ideated \
     --parent <epic-number> \
     --body-file <file>
   ```

   `--parent` makes it a sub-issue of the epic: a real link GitHub tracks, shown with progress on the epic. Write bodies to temp files and pass `--body-file`; long bodies in a shell argument get mangled.

5. **Dependencies**, once both ends exist:

   ```bash
   gh issue edit <number> --add-blocked-by <number>[,<number>…]
   ```

   Also for epics that depend on epics. Record a dependency only where one thing truly cannot start before the other is done; "related" is a mention in the body, not a blocker. No cycles: if two issues block each other, they are one issue or need a spike in front.

6. **Fill in the cross-references** in the bodies (`Depends on #12`) now that numbers exist, with `gh issue edit --body-file`.

7. **Verify**: every non-epic issue has a parent, every `Depends on` in a body has a matching blocked-by link, no issue blocks itself through a chain.

If the installed `gh` lacks `--parent` or `--add-blocked-by`, use the REST API: `POST /repos/{owner}/{repo}/issues/{number}/sub_issues` with the child's issue **id** (not its number) as `sub_issue_id`, and `POST /repos/{owner}/{repo}/issues/{number}/dependencies/blocked_by` with the blocking issue's id as `issue_id`. If the repository has neither feature, fall back to task lists in the epic body and `Depends on #n` lines, and say so in the report.

Creating many issues in a burst can hit GitHub's secondary rate limits. Create them sequentially with a short pause, and on a rate-limit response wait as told and continue; don't retry in a tight loop.

## Handing over

The backlog is meant to be worked. So that `grind-issues` can take it as it is:

- Dependencies are real links, so the order can be derived.
- Epics carry no implementation work of their own; all work is in sub-issues.
- Spikes come before the issues that need their answer, linked as blockers.
- Future items are labeled, so they can be left for later.
