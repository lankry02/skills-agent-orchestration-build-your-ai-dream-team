# Project Pulse — Implementation Plan

## 1. Summary

Project Pulse is a small static dashboard that lets Mona's team see each project's status at a glance:
which projects are active, who owns them, current status, recent activity, and priority/risk.

It is built from four files:

| File | Purpose | Owner |
|---|---|---|
| `app/index.html` | Page structure, plus an inline script that fetches and renders data | **Coder** |
| `app/styles.css` | Visual design, layout, badges, responsive behavior, accessibility styling | **Designer** |
| `app/project-data.json` | Project data with a top-level `projects` array | **Coder** |
| `.vscode/launch.json` | "Run Project Pulse Dashboard" launch config that serves `app/` and opens `index.html` | **Coder** |

How it works: `index.html` loads `styles.css` and calls `fetch("project-data.json")`.
It then renders one `<article class="project-card">` per project inside a `.dashboard` container.
`fetch` does not work over `file://`, so the dashboard must be served over HTTP.
The launch config runs `python3 -m http.server 5500` from `${workspaceFolder}/app`.
It then opens `http://localhost:%s/index.html`, so the learner sees the dashboard instead of a directory listing.

No build step, framework, or npm dependency is used. Python 3 and Node are already in the
`mcr.microsoft.com/devcontainers/universal:2` Codespace image.

Repo research notes:
- `app/` is empty, so there is no existing dashboard to match. Follow the brief and the agent files.
- `scripts/validate-exercise.sh` requires that the learner files are **not** tracked in the template.
  That is expected; nothing in the plan needs to change because of it.
- The step 3 workflow checks only for exact phrases, without running anything. The CSS and HTML must contain these literal strings:
  `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`,
  `priority`, `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
  `launch.json` must contain `Run Project Pulse Dashboard` and `index.html`, and both JSON files must parse.

---

## 2. Shared contract (decide BEFORE parallel work)

Designer and Coder work on separate files at the same time, so they must agree on class names and the data format first.
The Orchestrator should pass this section to both agents unchanged.

### 2.1 Data schema (`app/project-data.json`)

```json
{
  "projects": [
    {
      "name": "string (required)",
      "owner": "string (required)",
      "status": "On Track | At Risk | Blocked | Completed",
      "recentActivity": "string (short sentence, required)",
      "priority": "High | Medium | Low",
      "summary": "string (optional, contributor-friendly one-liner)",
      "updated": "YYYY-MM-DD (optional)"
    }
  ]
}
```

- Use 5–6 sample projects that cover **every** status and priority value, so all badge styles are visible.
- Write the field names exactly as shown (camelCase `recentActivity`).

### 2.2 Value → CSS modifier mapping

The script lowercases each value and replaces spaces with hyphens. Unknown values fall back to `unknown`.

| Data value | Status class | Priority class |
|---|---|---|
| On Track | `badge--status-on-track` | — |
| At Risk | `badge--status-at-risk` | — |
| Blocked | `badge--status-blocked` | — |
| Completed | `badge--status-completed` | — |
| High / Medium / Low | — | `badge--priority-high` / `-medium` / `-low` |
| missing/unrecognized | `badge--status-unknown` | `badge--priority-unknown` |

### 2.3 Markup / class contract

```
body
└─ main.dashboard
   ├─ header.dashboard__header
   │   ├─ h1.dashboard__title            "Project Pulse"
   │   └─ p.dashboard__subtitle
   ├─ section.dashboard__summary (aria-label="Status summary")
   │   └─ div.summary-stat  (×N: Total, On Track, At Risk, Blocked…)
   │       ├─ span.summary-stat__value
   │       └─ span.summary-stat__label
   ├─ p.dashboard__message (role="status", aria-live="polite")   ← loading / error / empty
   └─ section.project-grid (aria-label="Projects")
       └─ article.project-card  (×N, plus modifier project-card--<status-slug>)
           ├─ header.project-card__header
           │   ├─ h2.project-card__name
           │   └─ span.badge.badge--status-<slug>       (text = status)
           ├─ p.project-card__summary                    (optional)
           ├─ dl.project-card__meta
           │   ├─ dt "Owner"            dd.project-card__owner
           │   ├─ dt "Priority"         dd > span.badge.badge--priority-<slug>
           │   └─ dt "Recent activity"  dd.project-card__activity
           └─ footer.project-card__footer (optional "Updated <date>")
```

---

## 3. Designer Responsibilities

**File scope: `app/styles.css` only.**

1. **Design tokens:** set CSS custom properties on `:root` for colors, spacing scale (4/8/12/16/24/32px),
   radius, shadow, and font stack (system UI stack, so there are no web-font dependencies).
2. **Page layout:** add a `.dashboard` selector (required by the step 3 check). Center it with a max-width of about 1200px, add generous
   padding, and use a light neutral background so the cards stand out.
3. **Visual hierarchy:** make the `h1` title clearly the most prominent element, keep the subtitle muted, then the summary stats,
   then the card grid. Inside each card, the project name and status badge come first and the metadata after.
4. **Project cards:** add a `.project-card` selector (required) with a white surface, `border-radius` (for example 12px),
   a soft `box-shadow`, internal padding, and a slight lift and stronger shadow on hover or `:focus-within`.
   Add a colored left accent border based on `project-card--<status>`.
5. **Badges:** make `.badge` a pill (`border-radius: 999px`), small uppercase/semibold text, and add every status and priority
   modifier from §2.2, including `unknown`. Each badge combination needs a text/background contrast of at least 4.5:1 (WCAG AA).
   Color must never be the only signal, because the badge text always shows the value.
6. **Summary bar:** small stat tiles with large numbers and muted labels, laid out in a wrapping row.
7. **Responsive layout:** set `.project-grid` to `display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap`.
   Add a `@media (max-width: 600px)` rule that reduces padding and font sizes. Long names and activity text must
   wrap (`overflow-wrap: anywhere`) and never overflow horizontally.
8. **Accessibility styling:** add a visible `:focus-visible` outline, respect `prefers-reduced-motion` (disable the hover
   transform and transitions), and keep body text at 16px or larger with a line height around 1.5.
   Optionally support `prefers-color-scheme: dark`.
9. **State styling:** style `.dashboard__message` for loading, error, and empty states. Error uses a
   `.dashboard__message--error` modifier and must be readable and noticeable without being alarming.
10. **Report** design decisions and any class names the Designer needs that are not in §2.3. The Orchestrator
    then decides whether the Coder needs a follow-up.

---

## 4. Coder Responsibilities

**File scope: `app/index.html`, `app/project-data.json`, `.vscode/launch.json`.**

### 4.1 `app/project-data.json`
- Strict JSON with a top-level `"projects"` array. Use 5–6 realistic projects that follow the schema in §2.1.
- Every project has `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Must pass `python3 -m json.tool app/project-data.json`.

### 4.2 `app/index.html`
- `<!DOCTYPE html>`, `<html lang="en">`, `<meta charset="utf-8">`, viewport meta,
  `<title>Project Pulse</title>`, and `<link rel="stylesheet" href="styles.css">`.
- Semantic structure exactly as in §2.3: `<main class="dashboard">`, the `h1` reading "Project Pulse", the summary section,
  the message element, and the grid section.
- One inline `<script>` at the end of `body` (no separate JS file, because none is assigned) that:
  1. Shows "Loading projects…" in `.dashboard__message`.
  2. Calls `fetch("project-data.json", { cache: "no-store" })` with a **relative** path.
  3. Checks `response.ok`, parses the JSON, and checks that `data.projects` is an array.
  4. Builds each card with `document.createElement` and `textContent`, **not** `innerHTML` with data values,
     so the data cannot inject HTML.
  5. Renders `project.status`, `project.recentActivity`, `project.priority`, `project.owner`, and `project.name`.
     The field names appear literally in the script, which the step 3 check needs.
  6. Applies the slug modifiers from §2.2 and falls back to "Unknown" or "Not set" for missing fields.
  7. Computes the summary counts (total and one per status).
  8. On empty, error, or `file://` problems, shows a helpful message in `.dashboard__message` and adds
     `--error` for errors (for example: "Couldn't load project-data.json. Start the dashboard with
     'Run Project Pulse Dashboard'.").
  9. Clears and hides the message once the cards render.
- Optionally include a `<noscript>` message.

### 4.3 `.vscode/launch.json`
Use **strict JSON with no comments**. Recommended content:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "env": { "PYTHONUNBUFFERED": "1" },
      "serverReadyAction": {
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html",
        "action": "openExternally"
      }
    }
  ]
}
```

Reasons for each setting:
- `node-terminal` comes with VS Code's built-in JavaScript debugger. The Python debugger extension is
  **not** in `devcontainer.json` extensions, so a `debugpy` or `python` type might fail.
- `cwd` set to `${workspaceFolder}/app` is what the Coder agent definition requires. The server's root is `app/`.
- The custom `pattern` captures only the port number. The default pattern could match the
  `http://0.0.0.0:5500/` URL that Python prints and open the wrong address.
- `uriFormat` ending in `/index.html` makes the browser open the dashboard, not a directory listing.
- In Codespaces, `openExternally` with a `localhost` URL is forwarded automatically and opens in the browser tab.
- `PYTHONUNBUFFERED=1` makes sure the "Serving HTTP…" line appears right away so the pattern matches.
- `.vscode/tasks.json` already exists. Do **not** modify it.

---

## 5. Implementation Steps

| # | Phase | Step | Agent | Files |
|---|---|---|---|---|
| 1 | Contract | Orchestrator confirms the §2 contract (schema, slugs, class names) and sends it to both agents | Orchestrator | — (no files) |
| 2a | Build (parallel) | Create sample data per §2.1 | Coder | `app/project-data.json` |
| 2b | Build (parallel) | Create HTML structure and render script per §2.3 / §4.2 | Coder | `app/index.html` |
| 2c | Build (parallel) | Create launch configuration per §4.3 | Coder | `.vscode/launch.json` |
| 2d | Build (parallel) | Create full stylesheet per §3 | Designer | `app/styles.css` |
| 3 | Integrate | Orchestrator compares Designer's reported classes with Coder's markup and lists mismatches | Orchestrator | — (read only) |
| 4 | Fix-up (sequential, only if needed) | Fix class-name mismatches. Each file goes to its owning agent only | Coder → `app/index.html`; Designer → `app/styles.css` | as noted |
| 5 | Validation | Run static checks and a manual preview (§8) | Coder (runs commands), Designer (visual/a11y review) | none, or fixes in owned files only |
| 6 | Report | Orchestrator summarizes the result. The learner handles git | Orchestrator | — |

Within the Coder's work, the order 2a → 2b → 2c is the natural sequence: the data shape informs the render code.
Because §2 fixes the schema ahead of time, 2b could also be written before 2a.

---

## 6. Dependencies

- **Step 1 → all of Step 2:** the shared contract must exist before parallel work, otherwise class names and field
  names will drift.
- **2b (`app/index.html`) depends on 2a's schema** (field names and allowed values), but this is satisfied by the §2 contract
  rather than by the file itself.
- **2d (`app/styles.css`) depends on the class contract**, not on `index.html` being written.
- **2c (`.vscode/launch.json`) depends only on** the folder layout (`app/index.html` path) and the port (5500).
- **Step 3 depends on 2b and 2d** both being finished.
- **Step 4 depends on Step 3** finding mismatches.
- **Step 5 depends on all four files existing.** The manual preview needs `launch.json`, `index.html`, and the data file.
- Runtime dependency: `fetch` requires HTTP serving. Opening `index.html` directly from disk shows the error state,
  which is expected.

---

## 7. Parallel Work Decisions

**Can run in parallel (Phase 2):**
- **Designer → `app/styles.css`** runs alongside **Coder → `app/index.html`, `app/project-data.json`, `.vscode/launch.json`**.
- This is safe because the file scopes do not overlap, and the only shared dependency (class names and data values) is set in advance by §2.

**Must run sequentially:**
- Step 1 (contract) before Phase 2.
- Step 3 (integration review) after both Phase 2 agents report back.
- Step 4 fix-ups: each file is edited only by its owner. If both files need changes, run them one at a time (Coder, then Designer)
  so the Designer styles the final markup.
- Step 5 validation after all edits.

**Not allowed:**
- Designer editing `app/index.html`, or Coder editing `app/styles.css`. Inline `style=""` attributes and `<style>` blocks
  in HTML count as editing the Designer's work.
- Either agent editing `.vscode/tasks.json`, `.devcontainer/*`, `.github/*`, or `docs/*`.

---

## 8. Validation Expectations

### 8.1 Static checks (these match the step 3 workflow)
```bash
python3 -m json.tool app/project-data.json >/dev/null && echo data-ok
python3 -m json.tool .vscode/launch.json  >/dev/null && echo launch-ok
grep -q "Project Pulse"      app/index.html
grep -q "styles.css"         app/index.html
grep -q "project-data.json"  app/index.html
grep -q "project-card"       app/index.html
grep -q "status"             app/index.html
grep -q "recentActivity"     app/index.html
grep -q "priority"           app/index.html
grep -q "\.dashboard"        app/styles.css
grep -q "\.project-card"     app/styles.css
grep -q "border-radius"      app/styles.css
grep -q "box-shadow"         app/styles.css
grep -q "Run Project Pulse Dashboard" .vscode/launch.json
grep -q "index.html"         .vscode/launch.json
python3 -c "import json;d=json.load(open('app/project-data.json'));assert isinstance(d['projects'],list) and d['projects'];[p[k] for p in d['projects'] for k in ('name','owner','status','recentActivity','priority')];print('schema-ok')"
```

### 8.2 Runtime checks
- Start a temporary server with `cd app && python3 -m http.server 5500`.
  `curl -s localhost:5500/index.html` should return HTML containing "Project Pulse", and
  `curl -s localhost:5500/project-data.json` should return the data. Stop the server afterwards.
- Manual check: **Run and Debug → Run Project Pulse Dashboard → ▶**. The browser should open at `…/index.html`
  (not a directory listing) and show the title, summary counts, and one card per project with status badge, owner,
  priority badge, and recent activity. Stop the server when done.
- Browser DevTools console shows no errors, and the Network tab shows `project-data.json` returning 200.

### 8.3 Visual / accessibility review (Designer)
- Narrow the window to about 360px: a single column with no horizontal scrollbar. Around 768px: 2 columns. 1200px or wider: 3–4 columns.
- Tab through the page: a visible focus indicator appears.
- Badge contrast is at least 4.5:1, and the status is readable without relying on color.
- There is a single `h1`, each card has an `h2`, the page has `lang` set and a `main` landmark.
- With reduced motion turned on, the hover transitions are disabled.

### 8.4 Error-path checks
- Temporarily rename the data file or break its JSON: the error message shows and the page does not stay blank. Then restore the file.
- `{"projects": []}`: the empty-state message shows and the summary counts are 0.

---

## 9. Edge Cases

| Case | Expected handling |
|---|---|
| Page opened via `file://` (fetch blocked) | Error message tells the user to use "Run Project Pulse Dashboard" |
| `project-data.json` missing / 404 | `response.ok` check → error message showing the HTTP status |
| Invalid JSON | Caught in `try/catch` → error message, logged with `console.error` |
| Missing `projects` key or not an array | Treated as a data-format error with a clear message |
| Empty `projects` array | Friendly "No projects yet" empty state; summary counts show 0 |
| Missing field on a project | Fallback text ("Unknown owner", "No recent activity", "Not set"); the card still renders |
| Unrecognized status/priority value | Shows the raw text in an `--unknown` neutral badge |
| Mixed case / extra spaces in values (`"at risk "`) | Trim, lowercase, and hyphenate before mapping to a class |
| HTML/script in data strings | Render with `textContent` only, never inserted as HTML |
| Very long names/activity text | Wrap with `overflow-wrap: anywhere`; cards don't stretch the grid |
| Many projects (50+) | Grid wraps naturally; no fixed heights |
| Port 5500 already in use | Python exits with `OSError: Address already in use` and the browser never opens. Fix: stop the earlier session or kill the process (this is documented as a known limitation) |
| Directory listing shown instead of dashboard | Prevented by `cwd: ${workspaceFolder}/app` and `uriFormat` ending in `/index.html` |
| Codespaces port forwarding | `localhost` URL is forwarded automatically; if the browser blocks the pop-up, open it from the **Ports** panel |
| Stale cached data | `fetch(..., { cache: "no-store" })` |
| Dark-mode or high-contrast OS settings | Optional `prefers-color-scheme` support; badge text stays readable either way |

---

## 10. Open Questions / Risks

1. **Launch debugger type:** the plan uses `node-terminal` because it ships with VS Code. If it isn't
   available in a given Codespace, a fallback is a `preLaunchTask` that runs the server plus a
   `chrome` launch config. That would require editing `.vscode/tasks.json`, which is out of scope unless approved.
2. **The pop-up may be blocked** in the browser-based Codespace. If so, the learner opens port 5500 from the Ports panel and adds `/index.html`.
3. **Optional fields** (`summary`, `updated`) go beyond the required five fields. They help meet the brief's goal of a
   "contributor-friendly summary" but are not checked by the step 3 workflow.
4. **Dark mode** is optional. The Designer decides based on time.
5. The step 3 workflow only checks file contents and never runs the app, so the manual Run and Debug check is the only proof that the launch configuration actually works.
