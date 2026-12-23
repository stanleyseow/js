# AGENTS.md

## What this repo is
- Static GitHub Pages gallery of students' p5.js / Phaser / CodePen projects.
- Single page: `index.html` + `index.css`. There is no `package.json`, bundler, build step or test suite.
- Standalone extra page: `ui-element.html` — a self-contained Tailwind (Play CDN) showcase of common UI elements, 5 per row, plus Lucide icons; linked from the `index.html` nav (opens in a new tab).
- Published from the **`gh-pages`** branch. Live at https://stanleyseow.github.io/js/ , repo `https://github.com/stanleyseow/js.git`.

## Page structure (`index.html`)
- Sections are `<details>` blocks with a `<summary>` title:
  - `#intro-to-coding` — **Intro To Coding Final Project** (CodePen links, cards in `<!-- INTRO-CODING:START -->` … `<!-- INTRO-CODING:END -->`).
  - `#multimedia-authoring-ii` — **Multimedia Authoring I — Student's Phaser3 Game** (cards in `<!-- STUDENT-GAMES:START -->` … `<!-- STUDENT-GAMES:END -->`, grouped by `<h3>`/`<h4>` categories).
  - `#other`, then a plain `p5.js` section.
- Card markup contract (styled in `index.css`):
  - `<div class="game-grid">` → `<a class="game-card" href="..." target="_blank" rel="noopener">`
  - inside: `<span class="game-thumb"><img data-src="previews/<slug>.jpg" alt="<name> preview" loading="lazy" onerror="this.classList.add('missing')" /></span>` then `<span class="game-name"><name></span>`.
  - `img.missing` paints a placeholder; a missing preview file is not fatal but always add a real one.
- Thumbnails live in `previews/<slug>.jpg`. The `data-src` path in the card must match the filename exactly.

## Data and scripts (`scripts/`)
- `scripts/games.json` is the structured source for both card sections. Each item: `{ name, url, category, slug }`; top level is an array of `{ title, items }`.
- `scripts/build-student-section.mjs` regenerates the two marked regions from `games.json` (`node scripts/build-student-section.mjs`). **Gotcha:** it writes compact single-line cards, while `index.html` is currently prettier-expanded — running it reformats the whole section and makes a huge diff. For adding one or two projects, hand-edit `index.html` **and** append the same entry to `games.json` (otherwise the next regeneration drops it).
- `scripts/extract-games.mjs` is legacy: it looks for old `<H2>Student's Game</H2>` / `<H2>p5.js</H2>` tags that no longer exist in the current HTML, so it fails against today's `index.html`. Don't rely on it; edit `games.json` directly.
- `scripts/capture-previews.mjs` screenshots every `games.json` entry that has no `previews/<slug>.jpg` yet:
  - `node scripts/capture-previews.mjs --only=<slug1>,<slug2> [--settle=4000] [--headed] [--limit=N] [--concurrency=N]`
  - CodePen pens are captured via `https://cdpn.io/<user>/fullpage/<pen>` (with a CodePen Referer) rather than `codepen.io/fullpage`. Failures are logged to `previews/failed.jsonl`.
  - Needs Playwright installed locally or in the global npm root (`npm root -g`). If only an npx cache has it, symlink `<global node_modules>/playwright` to the cached package.
- `scripts/check-previews.mjs [threshold]` flags near-uniform (blank/black/white) previews by pixel stddev and writes `previews/blank.json` (do not commit that file).

## Adding a student project (short version)
1. Pick a display name — **short first names are the convention** (e.g. `Mandy`, `Kang`, `Zhixuan`, `Sandra`, `Jackie`).
2. Slug convention: CodePen → `<codepen-user>-<pen-id>` (e.g. `Jie-Xi-Mandy-Lee-KwmKPLj`); GitHub-hosted game → `<github-user>-<folder>` (e.g. `sdral-MazeProblem`). Keep the original casing.
3. Add the card to the right grid in `index.html` (copy an existing card and change href / `data-src` / alt / name) and append the matching object to `scripts/games.json` under `category: "Intro To Coding Final Project"` (or the game's category heading).
4. Capture the thumbnail: `node scripts/capture-previews.mjs --only=<slug>`. Check it isn't blank (`node scripts/check-previews.mjs`, or eyeball the JPG).
5. Verify in a browser (or at least grep the 3 new hrefs/slugs). No lint/build command exists.

## Gotchas
- File line endings are CRLF and `git status` shows hundreds of "modified" files purely from CRLF/LF noise. **Do not reformat or re-save whole files**; make targeted edits and stage only the files actually changed (`index.html`, `scripts/games.json`, new `previews/*.jpg`).
- Add/commit/push only when asked; pushing to `gh-pages` publishes the site.
