# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Keep this file current.** Whenever a decision, convention, or piece of project state changes (branding, structure, narrative arc, pending TODOs, hard-won gotchas), update the relevant section here in the same session, before context is lost. Treat CLAUDE.md as the durable memory between sessions: if something would be worth telling a fresh Claude, it belongs here. Prune anything that becomes wrong.

## Project Overview

This is a **Slidev** presentation project for an **AP-CCN 2026** oral talk by Sina Mansour L. (NUS / University of Melbourne).

- **Talk length**: 20 to 25 minutes, within a 30-minute slot (the remaining 5 to 10 minutes are Q&A). This is a *longer* slot than the OHBM 2026 oral (10 min), so this deck is an expanded, more detailed version of the same body of work.
- **Title**: From Graph Spectra to Brain Growth Charts: Multiscale Normative Mapping of the Human Cerebral Cortex
- **Date / venue**: 27 July 2026, National University of Singapore (AP-CCN 2026; conference info: https://neuroimaginglab.org/apccn.html).
- **Topic**: The same Spectral Normative Modelling (SNM) research as the OHBM 2026 oral, expanded for the longer slot. Intended narrative arc:
  1. **Background & motivations** (cortical thickness across the lifespan; mirrors cortical hierarchies; the gap).
  2. **Brief intro to the SNM method** (graph-spectral extension of normative modelling; the lifespan MRI sample).
  3. **High-resolution growth charts and growth gradients** (vertex-resolution normative estimates; TGG1 to TGG3; alignment with cortical hierarchies; normative retrogenesis).
  4. **Applications in personalised medicine and neurodegenerative disorders (Alzheimer's disease)** — new material beyond the OHBM deck.
  The OHBM oral `slides.md` is the narrative backbone; sections 1 to 3 expand it, section 4 is new. Build these out slide by slide.

**`slides.md` is the single source of truth for slide content.**

### Current status (as of the initial setup session)

- The full OHBM oral scaffold has **already been copied in** (`theme/`, `components/`, `public/`, `assets/`, `snippets/`, `patches/`, `.github/`, `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, config files, `slides.md`). `node_modules`, `dist`, tests, and `plan.md` were **not** copied. The repo was cloned by the user, so `.git` and `README.md` already exist locally.
- `package.json` name and `--base` are set to `ap_ccn_2026_oral` / `/AP_CCN_2026_oral/`.
- The title slide and frontmatter are re-branded for AP-CCN (new title, subtitle, date/venue, wordmark). The Thank-You caption URL is repointed to the AP-CCN Pages URL.
- **The Disclosures slide has been removed** (not wanted for this talk) and replaced by an **Overview / talk-outline slide** (slide 2), listing the five parts: Background and Motivation; The Spectral Normative Model (Method); Cortical Thickness Growth Gradients; Practical Insights in Alzheimer's Disease; Concluding Remarks. It uses the `BulletItem` + sliding-arrow pattern (same as the BGD Lab talk's outline slide). The QR image now appears only on the Thank-You slide.
- **Slides 3 to 5 are a new "Background" primer**, ported from the BGD Lab talk's background slides (`slides/bgd_lab_2026/slides.md` lines ~90 to 135) and extended: (3) *Normative Modelling / ℹ️ Background* with `normative_chart.webp` + `normative_landscape.webp` (Marquand 2019); (4) *Normative Modelling / 🎯 The promise* with `deviation_patterns.webp` (Marquand 2016); (5) *Brain Charting / 📈 Background* with `brainchart.webp` (Bethlehem 2022). All three assets were already present in `assets/`. **Note:** slide 5 and the motivation slide both use `brainchart.webp` — deliberate continuity for now, revisit if it reads as repetition.
- **Slides 6 and 7 continue the ported primer**, also from the BGD Lab talk: (6) *Conventional Normative Modelling / 🎯 The direct model*, building `equation.webp` (Dinga 2021) → `phenotype.webp` → `direct.webp`, ending on an orange one-line limitation that sets up SNM; (7) *Spectral Normative Modelling (SNM) / 💡 The idea*, the `bridge.webp` slide with "Normative Modelling" and "Brain Eigenmodes" flanking it. **No bullet text on slide 7 (the picture carries it), and the animation is the point**: the two labels fly in from off-slide left and right (`initial` `x: ∓300`), then the bridge stretches between them via a `scaleX: 0 → 1` spring (`stiffness: 120, damping: 7`), exactly as in the BGD original. Slide 7 shares its title with the later *⚙️ Method* SNM slide, which is intentional.
- **Slide 8 is the method-in-brief**, ported from BGD Lab slide 7: *Spectral Normative Modelling (SNM) / ⚙️ The method in brief*, building `idea.webp` (eigenmodes by graph frequency) → `reconstruction.webp` (the truncated-sum equation) → `snm.webp` (the full framework figure).
- **Three OHBM slides were deleted** when slide 8 went in (the user's call): *Cortical thickness changes across the lifespan* (🧠 Motivation), *Cortical thickness mirrors cortical hierarchies* (🧭 Background & gap), and the old *Spectral Normative Modelling (SNM) / ⚙️ Method* slide. `slides.md` is **untracked in git**, so the only copy of the first two is the OHBM deck's `slides.md` (its slides 3 and 4) if they are ever wanted back. The hierarchy material still appears later in *Convergence with cortical hierarchies*.
- **Slides 18 to 22 are the Alzheimer's section**, ported from BGD Lab slides 12 to 15 and split into five: *Personalised normative assessment* (`personalized.webp`), then four *Clinical application in Alzheimer's disease* slides covering transfer learning (`transfer.webp`), population-level findings (`group-level.webp`), individual-level assessments (`individual.webp`), and individual heterogeneity (`variability.webp` → `empirical.webp` → `heterogeneity.webp` → `landscape.webp`). BGD's last AD slide packed the whole heterogeneity build onto one slide with hand-placed white overlay masks; that was split in two here and the masks dropped. BGD slide 16 is Code & Data, which this deck already has, so it was not ported.
- **The deck no longer opens on cortical thickness.** The arc is now: Overview → normative modelling primer (3 to 5) → conventional NM and its limits (6) → SNM as a bridge (7) → the method (8) → training sample (9) → results. Cortical-thickness-specific motivation is currently absent from the opening; flag it if the talk needs it reinstated.
- **The rest of the slide *content* is still the OHBM 10-minute narrative, just retitled.** The main outstanding work is expanding it into the arc above (sections 1 to 3 expand existing slides; section 4 on personalised medicine / Alzheimer's is new). Build slide by slide.
- **The deck is deployed.** GitHub Actions built and published it to https://sina-mansour.github.io/AP_CCN_2026_oral/ on push to `main`. All four QR codes point at live URLs.

### TODO (picked up 27 July 2026, unfinished)

1. **Per-click PDF fallback.** The user wants a PDF with one page per click as a backup for the talk. `slidev export --with-clicks` has failed for them before, so they have been screenshotting each click in a browser by hand and assembling a PDF. **Not yet diagnosed** — start by establishing *why* it fails rather than repeating advice. Things to check on the user's machine (the sandbox cannot run headless Chrome at all, so Claude cannot reproduce it): whether the Playwright browser is actually installed (`ls ~/.cache/ms-playwright`, else `pnpm exec playwright install chromium`); whether system deps are missing (`playwright install --with-deps` needs sudo); the exact error text. Options once the cause is known: (a) plain `pnpm export --with-clicks`; (b) `--format png --with-clicks` to get one image per click, then assemble a PDF, which automates exactly what they were doing by hand; (c) `--executable-path` pointing at a system Chrome instead of Playwright's; (d) raise `wait` in the frontmatter (currently 2000ms) since this deck has long CSS transitions and an animated webp that could be captured mid-animation. Frontmatter already sets `export: withClicks: true, scale: 2, wait: 2000`.
2. **Figures still look soft on slide** (`cluster_convergence.webp`, `strata_charts_TGG1.webp`, `strata_characteristics_TGG1.webp`). **Do not re-tread these dead ends**: the source files are fine (they hold genuine detail, confirmed by a halving-loss test) and pre-resampling them with Lanczos gains ±2%, so new exports and re-encoding are both wasted effort. Root cause is Slidev's fixed 980x552 canvas plus `transform: scale()` on the slide container (`SlideContainer.vue:137`): rasterising at canvas scale and then upscaling costs 15x to 23x the high-frequency detail versus rasterising at device scale. **Tried and failed:** clearing the leftover `v-motion` transform at rest via an `.at-rest` class in `SlideImage.vue` (commit `2eee19a`) on the theory that transform-promoted layers rasterise at canvas scale — no visible improvement, so it was **reverted** (see the `Revert "Drop the leftover transform..."` commit). `SlideImage.vue` is back to its pre-fix state; do not reintroduce this approach. **Untried levers, cheapest first:**
   - **`image-rendering: high-quality`** on the `<img>` (one line in `imgStyle` in `SlideImage.vue`, or a global style block). Genuinely untested: the earlier ±2% result came from a PIL simulation of *pre-resampling*, which says nothing about which filter Chromium picks when it downscales 6:1 itself. Cheap, reversible, worth trying first. Expect modest gains at best, since Chromium's `auto` is already high quality for most downscales, and `high-quality` may simply parse as `auto`. **Do not use `crisp-edges` or `pixelated` here** — they disable smoothing, which is right for pixel art but wrong for these anti-aliased plots and brain renders, and at 6:1 they would alias badly and look worse.
   - Show the three figures larger, or crop/zoom them across clicks with `cropStates`, the way slide 9 walks the performance figure. More layout px is the one thing certain to help.
   - Raise Slidev's `canvasWidth` above 980 so layout px approach device px. Most likely to work, but a deck-wide reflow: all `rem`-based typography would need rescaling to match.

### Branding decisions

- **AP-CCN has no real conference logo** (confirmed from the website). The full name is the *2026 Asia-Pacific Computational and Cognitive Neuroscience Conference (AP-CCN26)*, 27 to 28 July 2026, Singapore.
- Instead of a logo image, the deck uses a **bold "AP-CCN26" text wordmark**: white on the dark title slide (with the "26" in `text-teal-200`), and `text-primary` cyan (`#1ab3cc`, matching the darkest footer bar) in `myFooter.vue`.
- The previous OHBM logo-image markup is **kept but commented out** (restorable) in both `slides.md` (title slide) and `myFooter.vue`, in case a real logo is wanted for a future version.

## Working Relationship (read this first)

- **The user runs all Slidev commands themselves** (dev server, build, export). Claude prepares and edits content and applies requested changes; Claude does **not** run the dev server long-running.
- **Claude may commit locally** (the user asked for this on 26 July 2026, so work is tracked as it goes). Commit to `main`, in focused chunks, staging modified files **by path**. Do **not** use `git add -A`: the sandbox masks a set of dotfiles (`.gitconfig`, `.mcp.json`, `.bashrc`, `.zshrc`, `.idea`, `.vscode`, ...) as `/dev/null` character devices, so they appear untracked to Claude but do not exist for the user. **Never push, and never deploy** — those stay with the user. The sandbox also masks the global `.gitconfig`, so git cannot auto-detect an identity; pass it per commit with `git -c user.name='sina-mansour' -c user.email='sina.mansour.lakouraj@gmail.com' commit ...` rather than writing to the user's config.
- The user does manual local checks (opens the dev server / build output and eyeballs slides). Do not assume a change is verified until the user confirms it looks right.
- Work **incrementally, one step at a time**. Ask before making sweeping or structural changes. Change slides slowly and deliberately.

## Development Commands

These are run **by the user**, not by Claude.

```bash
pnpm dev          # start dev server with hot reload (opens browser)
pnpm build        # build static site to dist/
pnpm run deploy   # build with base /<REPO>/ and push dist/ to gh-pages (NOT `pnpm deploy` — reserved)
pnpm export --with-clicks --output ap_ccn_oral.pdf   # PDF; --with-clicks captures every reveal
```

If Claude needs to sanity-check a build, use: `pnpm build 2>&1 | grep -iE "built in|error"`. The two `INVALID_ANNOTATION` warnings from `@vueuse/core` under Rolldown are harmless.

## Deployment

- GitHub repo: https://github.com/sina-mansour/AP_CCN_2026_oral. **git push and deploy are done by the user, never from here.**
- Deploy base URL / `--base` flag: `/AP_CCN_2026_oral/` (already set in `package.json`'s `build`/`deploy` scripts). Pages will serve at `https://sina-mansour.github.io/AP_CCN_2026_oral/`.
- **Pending assets (carried over from OHBM):**
  - **Logos** — handled: replaced by the "AP-CCN26" wordmark (see Branding decisions). The old `assets/white_logo.png` / `assets/LOGO.png` files are unused but left in place (markup commented out).
  - **`public/header.webp`** (title-slide background) — still the OHBM image (abstract teal field of extruded glyphs). To be replaced. The user usually wants something abstract, sometimes brain/connectome-related. Any replacement must keep: cool teal/cyan palette (`#1ab3cc`), mid-to-dark value (white overlaid text must read), no bright focal point in the centre, 16:9, high resolution. Good motifs discussed: connectome eigenmodes / standing waves, tractography streamlines, brain network graphs, growth-chart curve fields. Workflow: user generates (e.g. Nano Banana / Gemini), drops raw file in `tmp/`, Claude removes any generator watermark (crop or PIL clone-patch on the abstract texture) and converts to `header.webp` (lossy `quality≈90`, since it is photographic/abstract not text) and wires it in.
  - **QR images — all four are now done**, regenerated at 492x492 (41 modules, scale 12) so they stay crisp at the ~245px they render at. *Code & Data Availability* carries `https://sina-mansour.github.io/spectranorm/`, `https://github.com/sina-mansour/normative_brain_charts`, and `https://www.medrxiv.org/content/10.1101/2025.01.16.25320639v2`; the Thank-You slide's `qr_oral.png` carries `https://sina-mansour.github.io/AP_CCN_2026_oral/`, matching its caption. Re-run these if the Pages URL ever changes.
  - Generate with `node_modules/.bin/qrcode -o assets/<name>.png -t png -s 12 -q 4 "<url>"`, and **always verify with `zbarimg --quiet --raw assets/<name>.png`** (installed at `/usr/bin/zbarimg`; its "Connection Error" chatter in the sandbox is harmless). `zbarimg` also reads what an existing code encodes, so never guess a URL from the filename.
  - QR containers must be **square**: `SlideImage` uses `object-fit: cover`, so a non-square container clips the quiet zone. On this slide that means `:w="22.5" :h="40"`.
- The intended pipeline mirrors OHBM: `pnpm run deploy` builds with the `--base` flag, writes `dist/.nojekyll`, and publishes `dist/` to the `gh-pages` branch via the `gh-pages` package. A GitHub Actions workflow (`.github/workflows/deploy.yml`) can also deploy on push to `main`.
- **PDF export cannot run in this sandbox** (headless Chrome is blocked from creating its control socket); the user runs it on their own machine. `playwright-chromium` is a devDependency but its browser binary must be fetched there (`pnpm exec playwright install chromium`).

## Project Structure (mirrors OHBM oral)

```
.
├── CLAUDE.md           # this file
├── slides.md           # all slide content — the live source of truth
├── package.json        # pnpm; @slidev/cli, vue, theme, @vueuse/motion; dev: qrcode, gh-pages, playwright-chromium
├── theme/              # ejected @slidev/theme-seriph, customised (primary teal, light mode)
├── components/         # custom Vue components (see below)
├── assets/             # webp/png figures referenced by slides.md (committed)
├── public/             # header background, favicon
└── tmp/                # scratch: raw source PNGs before webp conversion — gitignored, do not commit
```

## Components (carried over from OHBM oral)

**Always prefer these components over hand-rolled positioned `<div>`s and raw `<img>` tags.** They exist so positioning, click-bound motion, and asset-URL resolution behave consistently. `SlideImage` in particular resolves asset paths through an eager `import.meta.glob`, which a raw `<img src="./assets/...">` does not, so raw tags can 404 on the deployed sub-path even though they work under `pnpm dev`. When porting slides in from another deck (BGD Lab, OHBM), rewrite their raw HTML onto these components rather than copying it verbatim.

- `myFooter.vue` — teal striped header/footer bars, title chip, slide counter, and the "AP-CCN26" text wordmark (`text-primary` cyan) bottom-left. Dropped on every content slide as `<myFooter />`. (The old OHBM logo-image markup is commented out inside it.)
- `SlideImage.vue` — the workhorse for positioned figures. Props: `cx/cy/w/h` (centre + size as % of slide), `x0/x1/y0/y1` (CSS crop fractions), `cropStates`/`containerStates` (per-click overrides keyed by absolute click number), `duration` (ms). `containerStates` entries take `cx/cy/w/h/opacity`, so parking a figure to the side and dimming it is one entry. Used for column-by-column reveals and for "park the previous figure while the next takes the stage".
  - **Never combine `clickStates` with `containerStates` on the same image.** `clickStates` drives `v-motion`, which writes to the same element Vue styles from `containerStates`; they fight and the container silently stops moving. Use `containerStates.opacity` for fades instead.
  - The `<img>` inside is sized in pixels by a `ResizeObserver` as the container transitions, so it must **not** have a `width`/`height` transition, otherwise it chases its own container with a half-second lag and the picture visibly sloshes. Only `object-position` and `opacity` are transitioned.
- `SlideText.vue` — positioned text with `appear-at`/`disappear-at` click binding, and optional `initial`/`enter`/`leave` motion states (same API as `SlideImage`; `initial` defaults to `{ x: -50, opacity: 0 }`, so override it when an element should fly in from the right). NOTE: it animates on appear; for a truly static element use a plain positioned `<div>` instead.
- `BulletItem.vue` + `BulletArrow.vue` — animated bullet list with a sliding arrow tracker (`v-click`, `hide-arrow-at`).
- `SlideHighlight.vue` — a rounded outline box that glides between positions, one per click, to walk the audience around a figure. Syntax follows Slidev's own: `v-click="[start, end]"` controls visibility, and each position is a `:click-N` variant taking effect once `$clicks >= N`, like `v-motion`'s click-bound variants. Coordinates are **fractions of the slide, 0 to 1**, not of the figure, given as `{ x0, y0, x1, y1 }` (or `{ left, top, right, bottom }`; a bare `[x0, y0, x1, y1]` array also works). Optional `border` / `glow` / `halo` / `inner` / `fill` / `thickness` / `glowBlur` / `haloBlur` / `radius` / `duration` / `fade` / `settle`. Animates `left/top/width/height` rather than transforms, deliberately: `v-motion` would scale the box and stretch its hairline and glow when regions differ in size. Glass is the **box-shadow method** ([dev.to/rolandixor](https://dev.to/rolandixor/creating-glass-with-css-3-methods-styles-2kdm), method 1): tinted inset and outset shadows, unfilled centre, **no `backdrop-filter` and no masks**, so it survives PDF export. Earlier frosted-bezel and tinted-fill versions were both rejected; do not reintroduce them. `rects[0]` shows on `appear-at`, `rects[1]` on `appear-at + 1`, and so on, clamping at the last entry. No Slidev built-in does this: `v-mark` boxes an element's content rather than slide coordinates, and `v-drag` positions statically without animating between states. To find coordinates quickly, drop a temporary `<div v-drag="[x,y,w,h]">` on the slide, drag it in `pnpm dev`, and divide the written-back pixel values by 980 and 552.

## Slidev Architecture

**slides.md** is the single file where all slide content lives. Slides are separated by `---`. The frontmatter of the first slide sets global config (theme, title, transitions, katex, mdc, favicon, export).

**Animation pattern**: `v-click` for step-by-step reveals; `v-motion` for enter/leave transitions; `v-mark` for sketched annotations. KaTeX (`katex: true`) and MDC (`mdc: true`) are enabled globally.

**Carbon icons** (e.g. `<carbon:brain />`, `<carbon:chart-line />`) are available without any extra import.

### Gotchas (learned the hard way on the OHBM deck)

- **Markdown breaks raw HTML blocks** if lines are indented ≥4 spaces (parsed as code) or contain blank lines inside the block (terminates it, leaks literal HTML onto the slide). Keep multi-element HTML blocks flat (column 0) with no blank lines between tags.
- **`v-motion` overrides the element's `transform`.** Inline `transform: translate(-50%,-50%)` centring gets clobbered when `v-motion` is also on the element. Fix: put the centring `transform` on a plain wrapper `div` (no `v-motion`) and keep `v-motion` on an inner child.
- **Match container aspect to image aspect** when using `SlideImage` (it uses `object-fit: cover`, so a mismatched container crops the image). Compute `w`/`h` so `(w*980)/(h*552)` ≈ the image's width/height ratio, i.e. `h = w * 1.7754 / aspect`. The canvas is 980×552; UnoCSS `rem` = 16px.
- **`SlideImage` renders the image only** — no caption slot, and its root is `pointer-events-none`, so citation links must live in a sibling `SlideText` (right-aligned `text-3 text-teal-600`) placed just below the figure. Keep content above roughly `y = 88%`, where `myFooter`'s wordmark and title chip sit.
- **`v-click="0"` / `appear-at="0"`** shows immediately (no click needed).
- **State only `:initial`; `enter` and `leave` are derived.** In `SlideImage`/`SlideText`, an omitted `enter` returns every property `initial` animates to its rest value (`x/y → 0`, `scale/scaleX → 1`, `opacity → 1`, ...), and an omitted `leave` rewinds to `initial`. So `:initial="{ scaleX: 0 }"` alone grows in and collapses out. Pass `enter`/`leave` explicitly **only** for deliberate asymmetry (slide 7's bridge keeps an explicit `enter` for its spring, nothing else). With no `:initial` at all the historical defaults are untouched: enters from `{ x: -50 }`, exits to `{ x: 50 }` (`SlideImage`) or `{ x: -50 }` (`SlideText`).
- **`SlideImage` inflate-on-remount (fixed).** The `<img>` is sized in pixels only after the image loads *and* the ResizeObserver reports, so it starts 0×0. With the `width/height` CSS transition live, that first real size animated 0 → full, i.e. the figure scaled up out of nothing. Invisible going forward (the element is still behind its `v-click`), but very visible when navigating **back** into a slide whose clicks are already spent, because Slidev unmounts and remounts off-range slides. Fixed with a `sized` flag that holds `transition: none` until the first real size has painted (double `requestAnimationFrame`). Do not remove the guard, and keep any new size-driven CSS transition behind it.

### Figure / asset workflow

- Source images are dropped in `tmp/` (raw PNGs, often huge), converted to `assets/*.webp` with a small PIL script, then referenced from `slides.md`. `tmp/` is gitignored.
- **Use lossless webp (`lossless=True`) for text-heavy figures** (heatmaps, plots, labelled panels) — lossy webp blurs fine text. Use lossy `quality≈90` only for photographic brain renders.
- Trim baked-in whitespace from logos before laying them out (flatten onto white, crop to non-white bbox). Normalize logos by **height**, not width; balance visual weight per-logo (wide wordmarks shorter, square marks taller).

## Reference Templates

Use these when in doubt about visual conventions rather than improvising.

1. **Gold standard — OHBM 2026 oral** (start here): `/mnt/local_storage/Research/Original_Work/Conference/2026/OHBM/Oral/Oral_slides/`
   - Same author, same research, shorter slot. The theme, components, layouts, `v-click`/`v-motion`/`v-mark` patterns, footer, and figure pipeline should all be carried over. Its `slides.md` is the narrative backbone to expand from.
2. **BGD Lab talk**: `/mnt/local_storage/Research/Original_Work/Talks/2026/BGD_Lab/` — an earlier related talk in the same style.
3. **OHBM 2026 poster**: `/mnt/local_storage/Research/Original_Work/Conference/2026/OHBM/Poster/` — the companion poster; useful for figures, phrasing, and the fuller set of results that a longer talk can draw on.

## Working Style

- Incremental, one-step-at-a-time; ask before making sweeping changes.
- British English in prose ("modelling", "organisation", "behaviour", "colour").
- No em-dashes or en-dashes in prose content.
- Push back on choices that won't render well or harm the narrative.
- Never push to GitHub or run deploy; local commits are fine (see Working Relationship). The user owns all Slidev commands and does manual local checks.
