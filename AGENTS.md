# AGENTS.md

## Cursor Cloud specific instructions

AetherPrompt is a single self-contained static app: everything lives in `index.html`
(vanilla HTML/CSS/JS, no framework). There are **no dependencies, no build step, no
lint config, and no automated tests**. `package.json`, lockfiles, and bundlers do not
exist; the `.gitignore` Deno entries are boilerplate and unused.

### Running (development)
Serve the repo root as static files and open `index.html`. Any static server works;
the README documents `python3 -m http.server 8080` (then open
`http://localhost:8080/index.html`). Python 3 and Node are preinstalled.

There is no hot reload — after editing `index.html`, just refresh the browser.

### Testing / verifying
No test/lint/build commands exist. Verify changes manually in the browser: the app is a
4-step wizard (Core Stack, Identity/Vibe, Color, Navigation/Layout) whose right-hand
panel live-updates a "Generated Prompt" and JSON "Live State" as options change, plus a
"COPY PROMPT" button. A meaningful smoke test is to change a few options and confirm the
generated prompt/JSON reflect them.
