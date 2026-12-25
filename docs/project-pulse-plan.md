# Project Pulse Dashboard Implementation Plan

## Goal

Build Mona's lightweight, static **Project Pulse** dashboard so contributors can
quickly scan active projects, owners, status, recent activity, priority or risk,
and a short contributor-friendly summary. The dashboard should be polished,
accessible, responsive, and launchable from VS Code without showing a server
directory listing.

## Roles and file assignments

| Role | Assignment |
| --- | --- |
| **Planner** | Research and maintain this plan only. Do not implement application code. |
| **Designer** | Define the dashboard's information hierarchy, card layout, typography, spacing, colors, status and priority treatments, responsive behavior, and accessibility acceptance criteria. Give Coder a concise design handoff; do not edit implementation files unless the Orchestrator explicitly assigns a separate, non-overlapping design artifact. |
| **Coder** | Implement the app and runnable preview in the four files below, following the Designer's handoff and the contracts in this plan. Validate the implementation and report changes and remaining risks. |
| **Orchestrator** | Approve the plan, make the assignments explicit, coordinate handoffs and sequencing, resolve blockers, and verify the integrated app. Do not take over implementation. |

| File | Owner | Scope and acceptance criteria |
| --- | --- | --- |
| `app/project-data.json` | Coder | Provide a valid JSON object with a top-level `projects` array and multiple contributor-friendly sample records. Each record must include non-empty `name`, `owner`, `status`, `recentActivity`, and `priority` values. Include a concise `summary` field to satisfy the brief's summary need, while retaining all required fields. Keep values deterministic and suitable for display. |
| `app/styles.css` | Coder, guided by Designer | Implement the approved visual design, including `.dashboard` and `.project-card` hooks, clear status badges and priority treatment, readable spacing and typography, rounded cards (`border-radius`), subtle depth (`box-shadow`), visible focus states, and responsive layouts. Use sufficient contrast and do not rely on color alone to communicate status or priority. |
| `app/index.html` | Coder, guided by Designer | Build the semantic, accessible dashboard shell with the exact title **Project Pulse**, a clear page heading, and a project-card collection rendered from `project-data.json`. Link `styles.css`; show each project's name, owner, status, recent activity, priority, and summary. Include a useful loading or fetch-error message and an empty-state message. Use the `.dashboard` and `project-card` hooks. |
| `.vscode/launch.json` | Coder | Add strict JSON (no comments) with a deterministic configuration named **Run Project Pulse Dashboard**. Serve from `${workspaceFolder}/app` using `python3 -m http.server 5500`; set the working directory to `${workspaceFolder}/app`; configure `serverReadyAction` to open `http://localhost:%s/index.html` so the browser shows the app rather than a directory listing. |

## Ordered implementation steps and dependencies

1. **Orchestrator confirms scope.** Use the Project Pulse brief and this plan as
   requirements. Confirm the Designer's visual/accessibility handoff and the
   data fields before implementation starts.
2. **Designer supplies the design handoff.** Specify the page hierarchy, card
   content order, responsive behavior, and accessible status/priority
   treatments. The handoff establishes the selectors and component expectations
   Coder must honor; it does not add another implementation file.
3. **Coder establishes the data contract and preview configuration.** Create
   `app/project-data.json` with the required project fields plus `summary`, and
   `.vscode/launch.json` with the required command, working directory, and
   browser URL. These are independent of each other and of the visual design.
4. **Coder integrates the dashboard.** After the data contract and Designer
   handoff are available, implement `app/index.html` and `app/styles.css`.
   Ensure the HTML consumes the agreed JSON shape and the CSS matches the
   agreed layout and selectors. Keep markup, data, and styling in the assigned
   files; do not introduce a framework or build step.
5. **Orchestrator and Coder validate the integrated result.** Run the checks
   below, launch the dashboard, inspect responsive and accessibility behavior,
   and resolve any integration issues before handoff.

### Dependencies

- The HTML data renderer depends on the `projects` array and field names agreed
  for `app/project-data.json`.
- The HTML class names and component structure must align with the Designer's
  handoff and the selectors in `app/styles.css`.
- The launch configuration depends on the app being served from `app/` and
  opening `index.html`; it does not depend on a build or package install.
- Loading `project-data.json` with `fetch` requires the HTTP server. Validate
  through the launch configuration (or an equivalent local HTTP server), not
  by opening the HTML directly with `file://`.

## Parallel work decisions

- **May run in parallel after the Orchestrator confirms scope:** Designer can
  prepare the design/accessibility handoff while Coder creates
  `app/project-data.json` and `.vscode/launch.json`. These tasks have separate
  file ownership and no data dependency.
- **Must run sequentially:** Coder starts `app/index.html` and
  `app/styles.css` after both the Designer handoff and JSON shape are available.
  Integration and browser validation follow implementation; do not treat
  independently written files as complete until the joined app is exercised.
- Keep file ownership non-overlapping. If the Orchestrator later assigns the
  Designer direct CSS edits, do so as a distinct phase and have Coder wait
  before touching `app/styles.css`.

## Edge cases and risks

- Missing, malformed, empty, or failed-to-load project data should not leave a
  blank dashboard; show a clear empty or error state without exposing raw
  implementation errors to contributors.
- Treat project field values as text in the UI, not trusted HTML.
- Keep status and priority understandable without color, including for
  keyboard users and people using assistive technology.
- Ensure narrow screens do not cause clipped cards or horizontal page
  scrolling, and that focus indicators remain visible.
- A browser preview can fail if the configured port is already occupied; report
  the issue clearly and use the assigned deterministic port unless the
  Orchestrator approves a change.
- Preserve repository conventions: plain static files, existing `.vscode`
  configuration style, and no extra runtime dependencies or build tooling.

## Validation expectations

1. Confirm all four assigned files exist and the HTML references `styles.css`
   and `project-data.json`.
2. Run `python3 -m json.tool app/project-data.json` and
   `python3 -m json.tool .vscode/launch.json`; verify the required project keys,
   launch name, app working directory, server command, and `index.html` URL.
3. Check the page title, semantic heading, visible project cards, required
   fields, loading/error/empty states, and `.dashboard` / `project-card` hooks.
4. Inspect the dashboard at desktop and narrow viewport widths; verify card
   hierarchy, readable spacing, status/priority clarity, contrast, keyboard
   focus, and responsive reflow.
5. Start **Run Project Pulse Dashboard** and confirm the browser reaches the
   Project Pulse UI at `index.html` rather than a directory listing. Stop the
   preview server after checking it.
6. Run `scripts/validate-exercise.sh` when the complete app files are present
   and available in the learner workspace; address any relevant failures.

## Repository-specific assumptions

- `.github/project-pulse-brief.md` and `.github/steps/3-step.md` define the
  required app fields, exact page title, CSS hooks, and launch behavior.
- The repository's Step 3 workflow parses both JSON files and checks required
  content; strict JSON is required for `.vscode/launch.json`.
- No application, package manifest, or existing launch configuration is
  present in the template, so the solution should remain dependency-free and
  static.
- The Designer owns design decisions and acceptance criteria; Coder owns
  implementation files. The Orchestrator should preserve this separation and
  resolve any change in ownership before work begins.
