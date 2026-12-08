# Jobsite Weather Planner — Submission Checklist

## Project checklist

### Set up and document
- [ ] Create `AGENTS.md`, `spec.md`, `prompts.md`, and `index.html`.
- [ ] Initialize Git and make the setup commit.
- [ ] In `AGENTS.md`, require the agent to append every exact prompt with its date/time to `prompts.md`, preserve earlier entries in chronological order, and confirm each prompt was logged.
- [ ] Draft a simple, intentionally incomplete spec. Do not write code during this step.
- [ ] Hold and log the three spec discussions: missing inputs, rating edge cases, and expected manager outputs. Do not edit the spec during these discussions.
- [ ] Update the spec with the decisions, then commit it.

### Plan and build in order
- [ ] Add a short app overview and five build stages to the spec. Each stage must say what to build and what to test. Commit.
- [ ] **Stage 1 — Mockup:** labeled sections and reasonable mobile layout. Test layout, labels, and mobile view. Commit.
- [ ] **Stage 2 — Map selection:** Leaflet map, click-to-place marker, and coordinate updates. Test each. Commit.
- [ ] **Stage 3 — Weather retrieval:** Open-Meteo forecast request and displayed data. Test the request and forecast display. Commit.
- [ ] **Stage 4 — Activity ratings:** crane, roofing, and concrete ratings with Good/Caution/No-Go colors. Test each rating. Commit.
- [ ] **Stage 5 — Final interface:** polish, mobile behavior, reason popups, and no console errors. Test each. Commit.
- [ ] Complete the spec's validation section: identify forecast values, calculate ratings by hand, perform the validation, and record results. Commit.
- [ ] Build **Custom Work Hours** as the only scope of Feature 1. Commit.
- [ ] Build **Best Three-Day Pour Window** as the only scope of Feature 2. Commit.
- [ ] Add a third feature (for example, a seven-day Project Weather Risk Score); update the spec before implementing it. Commit.

### Publish and submit
- [ ] Confirm `index.html`, `spec.md`, and `prompts.md` are present and ready to submit.
- [ ] Confirm validation results and at least two custom features are included.
- [ ] Confirm the prompt log includes the spec discussions and build prompts.
- [ ] Confirm there are at least five meaningful commits (the staged process should produce more).
- [ ] Push the repository to GitHub.
- [ ] In **Settings → Pages**, select **Deploy from a branch**, `main`, and `/(root)`.
- [ ] Open the published URL and verify the app loads.
- [ ] Upload `index.html`, `spec.md`, and `prompts.md` to Learning Suite; paste the live Pages URL into the submission comments.

## Submission-ready template

Replace the bracketed fields before submitting:

**Project:** Jobsite Weather Planner  
**GitHub Pages URL:** https://kaylenturley.github.io/Weather-app/  
**Status:** Pending Pages setup in repository settings; the URL currently returns 404.

**Files uploaded**
- [ ] `index.html`
- [ ] `spec.md`
- [ ] `prompts.md`

**Completion check**
- [ ] Validation performed and results recorded in `spec.md`
- [ ] Custom Work Hours feature complete
- [ ] Best Three-Day Pour Window feature complete
- [ ] Third custom feature: [feature name]
- [ ] Prompt log includes required discussions and build prompts
- [ ] At least five commits
- [ ] Live Pages link opened and checked

**Notes / known limitations:** [None, or describe briefly]

## Troubleshooting

| Problem | Try this |
|---|---|
| Map is blank | Check the browser console and network connection; confirm the Leaflet CSS/JS and tile-layer URLs load and the map container has a nonzero height. |
| Clicking the map does not place or move a marker | Check for JavaScript errors and confirm the map click handler updates both the marker and displayed latitude/longitude. |
| Weather request fails or forecast is empty | Check the browser Network panel for the Open-Meteo request and response; verify the coordinates, requested variables, date range, and API response format. Retry after checking connectivity. |
| Ratings look wrong or are missing | Compare the displayed forecast values against the spec's thresholds; check units, missing values, boundary conditions, and the hand-calculated validation examples. |
| Work hours or pour-window results are unexpected | Verify the selected hours/time zone and that consecutive forecast days and all required concrete conditions are included. Compare with the spec. |
| Layout breaks on mobile | Use browser responsive mode, check viewport settings and overflowing fixed-width elements, and confirm the relevant CSS breakpoint is applied. |
| Browser console shows errors | Read the first error and its source location, fix that cause, then reload and retest the affected feature. |
| Git commit or push fails | Run `git status`; confirm files are staged, a commit exists, the branch is `main`, and the remote URL is correct. Resolve authentication or merge conflicts before retrying. |
| GitHub Pages shows 404 or an old version | Confirm Pages is deploying `main` from `/(root)`, `index.html` is at the repository root, and the deployment has completed. Check the Actions/Pages deployment status, then reload the URL. |
| Prompt is missing from `prompts.md` | Append the exact prompt with its date/time in chronological order without removing or rewriting prior entries; confirm it was logged. |

