# AGENTS.md

Notes for any future contributor or AI agent picking this codebase up. The
README is the user-facing pitch; this file is the operator's manual; and
`PROGRESS.md` is the live state board (current focus, backlog, known issues,
decision log). Update `PROGRESS.md` in the same commit as the work it describes.

## What this is

A small React + TypeScript + Vite + Tailwind site that browses fruits,
vegetables, herbs, spices, nuts, mushrooms, legumes, grains, and seeds
across **three data tiers**:

1. **Curated** - 114 hand-written entries in `src/data/curated.ts`.
2. **Snapshot** - ~1,870 items frozen from Wikidata into
   `src/data/wikidata-snapshot.json`. Bundled with the app.
3. **Live** - fetched from Wikidata SPARQL on demand, with localStorage
   caching, in `src/services/wikidata.ts`.

Deployed to GitHub Pages at <https://stalevski.github.io/produce-gallery/>
under the base path `/produce-gallery/` (see `vite.config.ts`).

## Quick start

```sh
npm install            # node >= 20 (engines field)
npm run dev            # local dev server, http://localhost:5173
npm run build          # tsc -b + vite build, outputs dist/
npm run preview        # serves dist/ at the production base path
npm run test:e2e       # headless Playwright smoke suite
npm run test:shuffle   # same suite in random order (--shuffle)
npm run snapshot       # regenerates src/data/wikidata-snapshot.json
```

Always run `npm run build && npm run test:e2e` before committing UI changes.
The smoke tests are fast (~15s) and have caught real regressions every time.

## Source layout

| Path                              | Purpose                                                                                   |
| --------------------------------- | ----------------------------------------------------------------------------------------- |
| `src/App.tsx`                     | Top-level layout, source/theme toggles, filter state                                      |
| `src/components/`                 | `ProduceCard`, `FilterBar`, `Pagination`, `DetailView`, `SkeletonCard`, `HighlightedText` |
| `src/services/wikidata.ts`        | Live SPARQL client, cache key, generic-label filtering                                    |
| `src/services/wikipedia.ts`       | REST summary fetch for the modal                                                          |
| `src/data/curated.ts`             | The hand-written dataset (formerly `produce.ts`)                                          |
| `src/data/wikidata-snapshot.json` | Frozen Wikidata bundle                                                                    |
| `src/data/category-qids.json`     | **Single source of truth** for category → QID                                             |
| `src/types.ts`                    | `Category`, `Source`, `ProduceItem`                                                       |
| `src/index.css`                   | CSS variables, fonts, gradient on `html`, motion keyframes                                |
| `tailwind.config.js`              | Class-based dark mode, palette via CSS variables                                          |
| `scripts/generate-snapshot.mjs`   | Snapshot generator (run via `npm run snapshot`)                                           |

## Single source of truth files

Touching one of these without touching its consumers is how bugs creep in.

- **`src/data/category-qids.json`** - every consumer of category QIDs
  (snapshot generator, live SPARQL client) imports from here. Do **not**
  hardcode QIDs anywhere else.

- **`src/data/category-defaults.ts`** - `CATEGORY_EMOJI` and
  `CATEGORY_DEFAULT_HEX`, both consumed by `ProduceCard` _and_
  `DetailView`. Pre-2026-05 these were duplicated in both files and
  drifted apart (the modal had a hardcoded herb-leaf 🌿 fallback
  regardless of category, so spice items showed 🌶 on the card but 🌿
  in the modal). Single source of truth eliminates that bug class.

- **Adding a new category** - extend `Category` in `src/types.ts`,
  `category-qids.json`, `category-defaults.ts`, the `CATEGORY_LABEL`
  map in `DetailView.tsx`, the chips in `FilterBar.tsx`, and the
  default colour in `wikidata.ts`. TypeScript will fail to compile
  until each `Record<Category, X>` map has the new key, which makes the
  list discoverable.

- **Wikidata cache key** - `src/services/wikidata.ts` keys localStorage by
  a versioned string (currently `v6`). **Bump the version any time the
  cached value's shape or contents would change** (new category, fixed
  QID, new generic-label filter). Otherwise users hit stale cache.

- **Snapshot sanity gate** - `scripts/generate-snapshot.mjs` aborts if any
  category has fewer than 15 items. If that fires, the QID is wrong; fix
  the QID, do not lower the threshold.

## Style conventions that have already burned us

- **`ring-ink/X` flips with theme.** `ink` is light in dark mode, so the
  same ring becomes a faint white line. Use `ring-ink/X` when you _want_
  the ring to flip (focus rings); use `ring-black/X` only when you want
  it dark in both modes. The static card rings are intentionally
  `ring-ink/5` - kept deliberately for the subtle dark-mode highlight in
  2026-04. Do not "fix" it without asking.

- **Dark-mode surface contrast is deliberately subtle.** `--c-surface`
  vs `--c-cream` differ by ~20 RGB units in dark mode. Bumping it to make
  cards "more visible" was tried and reverted. Don't relitigate.

- **The page background lives entirely on `body`**: `body` paints the
  cream base colour and `body::before` paints the warm radial gradients
  as a fixed-position pseudo-element. We tried moving cream to `html`
  and reserving scrollbar gutter to fix two related cosmetic bugs (a
  ~16px page shift on modal open, and a faint Dark Reader gutter seam)
  but both fixes were rolled back because the dark-mode page colour
  felt off afterwards. **Known cost**: opening the detail modal sets
  `body { overflow: hidden }`, which removes the scrollbar and reflows
  the page ~16px wider. Don't reintroduce `scrollbar-gutter: stable`
  without checking first; the visual cost in dark mode wasn't
  worth the layout-stability fix.

- **Modal entry/exit needs two-phase mount.** `DetailView` keeps a
  `displayItem` separate from the `itemProp` so the modal can keep
  rendering through its 200ms exit fade. The `TRANSITION_MS` constant
  must match the Tailwind `duration-200` classes on the panel and
  backdrop.

- **The detail-view emoji has three composed motions, on three separate
  elements:** outer span = continuous float, inner span = one-shot pop
  entrance + hover transform. **Never put two transform-animating rules
  on the same element**, they will fight. The `key={item.id}` on the
  inner span is intentional - re-fires the entrance when navigating
  between related items.

- **`prefers-reduced-motion` guard** at the bottom of `src/index.css`
  zeroes every animation and transition for users who request it. Test
  any new motion under that media query (Chrome devtools → Rendering →
  Emulate CSS prefers-reduced-motion).

- **Theme initialization runs inline in `index.html` _before_ React
  mounts**, otherwise users on dark preference get a flash of light
  mode. Don't move the theme bootstrap into the React tree.

- **Fonts are self-hosted** Fontsource WOFF2 files in `src/assets/fonts/`,
  loaded via `@font-face` in `src/index.css` with `font-display: swap`.
  No Google Fonts CDN.

## Commit conventions

- Conventional-commits prefixes: `feat`, `fix`, `revert`, `chore`, `docs`,
  `refactor`, `style`, `test`. Lowercase after the colon.
- Subject ≤ ~72 chars, terse.
- Body explains the **why** and the tradeoff, not what the code does.
  Reviewers can see the diff.
- On Windows PowerShell, multi-line `-m` arguments get mangled by dashes
  and quotes. Use a here-string piped to a buffer file, then `git commit
-F <file>`. The buffer filenames `.git-commit-msg.tmp` and
  `.commit-msg-buffer` are already gitignored for this purpose.

## CI / deployment

- `.github/workflows/ci.yml` - build, run Playwright, deploy to Pages on
  push to `main`. `pages-build-deployment` is the GitHub-managed step
  triggered by the artifact upload.
- `.github/workflows/health-check.yml` - scheduled run that detects
  upstream Wikidata changes (e.g. QID drift) before they bite real users.
- **Every job must set `timeout-minutes`, and every Playwright step needs its
  own.** A runner that dies mid-job leaves the run "in progress" for GitHub's
  6-hour default and cannot be cancelled, because no runner is alive to
  acknowledge the cancel request. The job value is only a backstop - keep it
  above the sum of its step timeouts.
- `globalTimeout` in `playwright.config.ts` (CI only) fails a wedged suite with
  a report instead of stalling the job; the report upload runs on `failure() ||
cancelled()` so a timeout still leaves evidence.
- Cache busting is automatic via Vite's hashed asset filenames, but the
  HTML itself is cached on the GitHub Pages CDN for ~10 minutes. After a
  push, expect a hard refresh to be needed for that long.

## Things that are _not_ in this repo, on purpose

- No CHANGELOG.md (git log serves the same purpose for one developer).
- No SECURITY.md (static site, no user data).
- No CODE_OF_CONDUCT.md or PR/issue templates yet (revisit if community
  contributions appear).
- No `ARCHITECTURE.md` (this file plus the README cover it).

## Verify (required before claiming done)

`npm run verify` = `lint → format:check → typecheck → check:assertions → build →
test:e2e`. Exit 0 = done. It needs all three browsers installed
(`npx playwright install`).

`typecheck` is `tsc -b`, **not** `tsc -b --noEmit`: the referenced
`tsconfig.node.json` is composite, so `--noEmit` fails with TS6310. Emitted
config artifacts are gitignored.

`check:assertions` fails when a diff weakens a spec (`test.skip`, `toBeTruthy`,
`force: true`, `waitForTimeout`). There is no unit-test tier in this repo — the
Playwright smoke file is the suite.

## Commit messages

- Never add a `Co-authored-by: Copilot` (or any AI co-author) trailer to a commit message -
  owner rule (2026-12-20). A global `commit-msg` hook rejects it.
