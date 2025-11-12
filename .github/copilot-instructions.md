## Quick context

- This repository is a tiny single-page static site: the app is implemented in `calculator.html` at the repository root.
- There is no build system, package manager, or tests in the workspace. The page uses Bootstrap from a CDN and currently has no JavaScript application code.

## What an AI assistant should know (actionable)

1. Single-file app: make changes in `calculator.html` unless you explicitly add new assets. The page contains the HTML skeleton, Bootstrap CDN links (CSS + bundle JS), and an empty `<section>` intended for the calculator UI.

2. No build step: changes are visible by opening `calculator.html` in a browser. For a lightweight local dev server use:

   - `python -m http.server 8000` (serve the repository root) or use an editor Live Server extension. There is no `npm`, `package.json`, or similar files.

3. Keep existing CDN integrity/crossorigin attributes when editing external includes. The page uses Bootstrap v5.3.x from jsDelivr — preserve or intentionally update both the URL and the integrity value together.

4. UI / markup patterns to follow

   - Navigation uses a Bootstrap navbar (`<nav class="navbar navbar-expand-lg ...">`). When adding pages or anchors, follow the same class conventions and container structure.
   - The calculator view belongs in the existing `<section>` placeholder. Prefer adding markup inside that section or, if adding JS, place a `script` just before `</body>`.

5. Adding assets

   - If you add CSS/JS files, create `css/` and `js/` directories at the repo root and reference them with relative paths in `calculator.html`.
   - Example: add `js/app.js` and include `<script src="js/app.js"></script>` before the closing `</body>` tag.

6. Small refactor guidance

   - If turning this into a multi-file app, update this file to add a short README or README.md describing the new layout. For PRs, include a short paragraph explaining why files were split.

7. Testing & debugging

   - Manual testing: open `calculator.html` and use the browser console for JS debugging. There are no automated tests; create a minimal `tests/` folder and a short README if you add test tooling.

8. Commit / PR notes for the maintainer

   - Keep changes small and focused: this repo is tiny. A single PR that introduces app logic should include:
     - the new file(s) (e.g., `js/app.js`, `css/styles.css`) and
     - a short explanation in the PR description of run steps and why the change was needed.

## Examples taken from this repo

- Bootstrap includes to preserve or update carefully:
  - CSS: `<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" ...>`
  - JS: `<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" ...></script>`
- Edit the empty `<section>` element (near the top-level of `calculator.html`) to add the calculator UI.

## When to ask the user (clarifying questions)

- If you plan to add a build tool (npm/Webpack/Vite) or automated tests, ask whether they want to keep the repo minimal or migrate to a project scaffold.
- If a change requires adding credentials, secret keys, or external APIs, ask for explicit instructions — none are present in the repository now.

---

If any section is unclear or you'd like me to expand this with a few starter files (separate `js/` and `css/` with a tiny app scaffold and a short README), tell me which approach you prefer and I will update this file accordingly.
