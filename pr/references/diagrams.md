# Diagrams in the PR body

A diagram earns its place when it shows a *shape* that prose can only describe: who calls whom in what order, which states exist and how you move between them, how tables relate, how a structure looked before and how it looks now. A reviewer takes that in at a glance and then reads the diff knowing where each piece belongs.

GitHub renders a fenced code block tagged `mermaid` as a diagram in PR bodies, issues, comments and Markdown files. That is the tool to use.

## When to draw, when not to

Draw when the change alters one of these, and the summary would need a paragraph to say what the picture says at once:

- An interaction between components, services or threads (ordering, new hop, removed hop, a race).
- A lifecycle or state machine (new state, changed transition).
- A data model (new table, changed relation, migration).
- The structure of types or modules (a refactor that moves responsibilities).
- A pipeline or control flow with real branching.

Don't draw for a one-line fix, a dependency bump, a rename, a config change, or anything the Summary already makes obvious. A diagram that restates the bullet list is decoration, and decoration costs the reviewer a scroll.

**Budget:** most PRs get no diagram. A PR that benefits gets one, or one before/after pair. More than that goes into a collapsed block (below) or stays out.

## Choosing the type

Pick by what changed, not by habit. The flowchart is the default everyone reaches for and usually the wrong one.

| What the PR changes | Diagram | Notes |
|---|---|---|
| Call order, protocol, request path, a race | `sequenceDiagram` | Best fit for "before, X happened implicitly; now there is an explicit step". Compact and read top to bottom like the code. |
| Lifecycle, status field, state machine | `stateDiagram-v2` | Add `direction LR` to keep it flat. |
| Tables, relations, a migration | `erDiagram` | Show only the tables touched and their direct neighbors. |
| Types, traits, modules, ownership | `classDiagram` | Add `direction LR`. Names and relations only; leave out member lists unless a member is the point. |
| Branching logic, pipeline, data flow | `flowchart LR` | Use sparingly, see below. |
| Branch or release topology | `gitGraph` | Rarely relevant to a PR body. |
| Measured numbers (benchmark before/after) | a Markdown table | A table reads faster than a chart and always renders. |

Newer Mermaid types (`xychart`, `sankey`, `block`, `architecture`, `timeline`, `mindmap`, `quadrantChart`, …) depend on the Mermaid version GitHub happens to run, which lags upstream and can't be queried from the command line. Stay with the types in the table unless you have seen the newer one render on GitHub.

## Keep diagrams short on the page

GitHub scales a diagram to the width of the PR body. A narrow diagram is blown up until it fills that width, so its height grows with it: a five-node top-down flowchart can fill a whole screen and push the rest of the description out of sight. This is the main way diagrams hurt a PR body.

- **Make them wide, not tall.** `flowchart LR`, never `TD`/`TB`. `direction LR` inside state and class diagrams.
- **Keep them small.** Up to about eight nodes in a flowchart, four participants and eight messages in a sequence diagram, six entities in an ER diagram. If it needs more, it is showing too much: cut it down to the part that changed.
- **Flowcharts are the worst offender.** They are useful for real branching logic, but prefer a sequence or state diagram when either fits, and reach for a flowchart only when the branching itself is the change.
- **Collapse what isn't essential.** A diagram that helps but isn't needed to follow the summary goes into a `<details>` block, so it costs one line until the reviewer opens it:

  ````markdown
  <details>
  <summary>Diagram: booking flow after this change</summary>

  ```mermaid
  sequenceDiagram
      Client->>API: POST /sessions/book
      API->>Redis: SET slot lock (NX, 5 min)
      Redis-->>API: OK
      API-->>Client: session_id
  ```

  </details>
  ````

  The blank lines after `</summary>` and before `</details>` are required, otherwise the block isn't parsed as Markdown.

## Before and after

The most useful picture in a PR is often the difference. Three ways, in order of preference:

1. **One diagram, the change marked.** Draw the *after* state and mark what is new or gone. This is the shortest form and keeps the context in one place.

   ```mermaid
   sequenceDiagram
       participant C as Client
       participant A as API
       participant R as Redis
       rect rgba(46, 160, 67, 0.15)
           Note over C,R: new: explicit booking
           C->>A: POST /sessions/book
           A->>R: SET slot lock (NX)
           A-->>C: session_id
       end
       C->>A: POST /messages (session_id)
   ```

   In a flowchart or class diagram, mark with a class instead: `classDef added stroke-width:3px` and `classDef removed stroke-dasharray: 5 5`, then `class BookingService added`. Mark with stroke width and dashes, not fill colors; fills chosen for the light theme are unreadable in the dark one.

2. **Two small diagrams under `**Before**` and `**After**` labels.** Use when the shape itself changed so much that marking doesn't work. Keep both to the same layout and the same node names, so the eye finds the difference.

3. **Side by side in an HTML table**, when both are narrow (which also keeps them from being scaled up):

   ````markdown
   <table><tr><th>Before</th><th>After</th></tr><tr><td>

   ```mermaid
   stateDiagram-v2
       direction LR
       [*] --> Active
   ```

   </td><td>

   ```mermaid
   stateDiagram-v2
       direction LR
       [*] --> Booked
       Booked --> Active
   ```

   </td></tr></table>
   ````

   The blank lines around each fenced block are required. Check the rendered PR after opening it: this layout depends on GitHub's renderer more than the other two.

## Where it goes

- Directly under the paragraph it illustrates: usually after **Summary** or inside **Key changes**. Not at the very top (the summary must be readable first, also in notification emails, where a diagram shows up as code) and not at the end.
- One sentence above it saying what to look at: "The new booking step, in green, happens before any message is sent."
- If the repo has a PR template, the diagram goes inside the fitting existing section. Don't add a "Diagram" heading the template doesn't have.
- The prose must stand without the diagram. Emails, the `gh` CLI and some clients show the source, not the picture.

## Syntax that survives GitHub

A diagram with a syntax error renders as a red error box, which is worse than no diagram.

- Quote labels containing punctuation: `A["POST /sessions/book (new)"]`, `A -->|"409 if missing"| B`.
- Don't use `end` as a node ID, and keep IDs alphanumeric (`BookingSvc`, not `booking-svc`).
- No `%%{init: ...}%%` theme overrides, no hard-coded fill colors: GitHub picks light or dark per viewer.
- No icons (`fa:fa-…`), no `click` handlers, no HTML beyond `<br/>` in labels. They are stripped or break rendering.
- Keep labels short; a long label widens every node in its rank.
- If `mmdc` (mermaid-cli) is installed, render the diagram once before posting (`mmdc -i diagram.mmd -o /tmp/out.svg`). If it complains about a missing headless Chrome, point it at the system browser with `-p <file>` where the file holds `{"executablePath": "/usr/bin/google-chrome"}`. A local `mmdc` is usually newer than GitHub's Mermaid, so a clean render proves the syntax, not that a recent diagram type is available there. If `mmdc` isn't installed, stay with plain syntax and re-read the block for unbalanced brackets and quotes.
- After the PR is open, look at it once. If a diagram failed to render, fix or remove it right away.

## SVG and other images

Inline SVG does not work. GitHub's sanitizer removes `<svg>` elements from Markdown entirely, and it empties the `src` of an `<img>` that uses a `data:` URI. Both were checked against GitHub's Markdown rendering.

An SVG is only shown when an `<img>` (or `![]()`) points at a **file with a URL**:

- A file uploaded as an attachment by dragging it into the PR text box. This is a browser feature with no API, so it is something the user does, not something to script.
- A file that lives in the repository, referenced by an absolute URL pinned to a commit: `https://github.com/<owner>/<repo>/blob/<sha>/docs/arch.svg?raw=true`. Relative paths don't resolve in a PR body.

So: never write inline SVG into a PR body, and never commit an image to the branch just to decorate the description. Use an image only when the PR itself adds or changes that image (a UI screenshot the user supplies, an architecture diagram under `docs/`), and then reference the file. For everything else, Mermaid.
