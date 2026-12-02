# CLAUDE.md — LAHS Performing Arts Boosters website

Guidance for AI agents and future sessions working in this repo.

## What this is

A small (7-page) **static marketing/info site** for the **Los Altos High School
Performing Arts Boosters (PAB)** — a parent-led 501(c)(3) (EIN 77-0525170) supporting the
school's Marching Band & Color Guard, Instrumental Music, Choir, and Drama programs.

- **Live:** https://lahsperformingartsboosters.org (apex is canonical; `www` 301s to it; HTTP→HTTPS enforced)
- **Repo:** `github.com/chondl/lahsperformingartsboosters-www` (public), production branch `main`
- **Overriding goal:** stay **simple and maintainable enough to hand off to a non-technical
  maintainer.** Bias every change toward that. Content is editable as Markdown in GitHub's
  web UI; no local tooling needed to update copy.

## Commands

```bash
npm run dev       # local dev server (astro dev)
npm run build     # build static site to dist/
npm run preview   # preview the built site
npm test          # node --test — post-build assertions (run AFTER npm run build)
npx wrangler deploy --dry-run   # validate the Worker/assets deploy config
```

Deploy is automatic: **push to `main` → Cloudflare Workers Builds runs `npm run build` then
`npx wrangler deploy`.** Do not deploy by hand.

## Tech stack & gotchas

- **Astro 6** (static output). **Use the modern Content Layer API**, not the legacy one:
  collections are defined in `src/content.config.ts` with `glob()` loaders; render with
  `import { render } from 'astro:content'` and `await render(entry)` (NOT `entry.render()`);
  entry identifier is **`entry.id`** (NOT `entry.slug`). The legacy API is removed in Astro 6.
  Page bodies are **MDX** (`@astrojs/mdx`), which is what lets content files use the block
  palette; program pages stay plain Markdown.
- **Node 24+.** The test script must use a glob (`node --test "test/**/*.test.mjs"`); bare
  `node --test test/` is broken on Node 24.
- **Cloudflare Workers + Static Assets** (not classic Pages). Hosting/deploy contract is
  `wrangler.jsonc`. Fonts are self-hosted via `@fontsource` (Raleway + Nunito Sans).
- **No SSR / no server runtime.** Pure static output; the only Worker logic is host
  canonicalization (see `worker/index.js`).

## Layout

```
src/
  content.config.ts          # collection schemas (programs, pages) — Content Layer API
  content/
    pages/{home,donate}.mdx  # singleton page bodies (Markdown + content blocks)
    pages/about.md           # plain Markdown — needs no blocks
    programs/{instrumental-music,choir,drama}.md  # one file per program
    programs/mbcg.mdx         # MDX only because it carries a <Sponsors /> block
    sponsors.yaml             # sponsor names + logos for every <Sponsors /> block
  lib/season-calendar.mjs    # parses season tables → iCalendar feeds (docs/{mbcg,pab}-calendar-feed.md)
  pages/
    index.astro              # Home — a thin shell; structure lives in home.mdx
    about.astro, donate.astro# render pages/*.{md,mdx}
    programs/[slug].astro     # ONE route renders all four program pages
    calendar/mbcg.ics.js      # static endpoint: builds /calendar/mbcg.ics from mbcg.mdx
    calendar/pab.ics.js       # static endpoint: builds /calendar/pab.ics from home.mdx's season table
  layouts/BaseLayout.astro    # <head>, fonts, header+footer wrapper; renders <h1> per page
  components/                 # Header (nav), Footer, HeroCarousel, ProgramCard
    content/                  # THE BLOCK PALETTE — tags usable in content files
  styles/global.css           # design tokens + base styles
public/
  _redirects                  # /donate/* short links (see below)
  images/                     # logos (logo-eagle.png, logo-seal.png); hero/ for photos; sponsors/ for sponsor logos
worker/index.js               # entry Worker: fetch=www→apex 301 + serve ASSETS; email=donate@ fan-out
wrangler.jsonc                # deploy config (assets, workers_dev:false, run_worker_first)
test/build.test.mjs           # asserts the 7 pages + _redirects build, and that no block dropped
test/mbcg-calendar.test.mjs   # asserts the season table parses into the /calendar/mbcg.ics feed
test/pab-calendar.test.mjs    # asserts home.mdx's season table parses into the /calendar/pab.ics feed
test/content-purity.test.mjs  # asserts content files stay pure Markdown + palette tags
test/email-worker.test.mjs    # asserts donate@ email fan-out (DONATE_FORWARD_TO)
docs/                         # spec, plan, Cloudflare config record (see References)
content-drafts/               # original first-pass drafts (source for the content/ files)
```

## Editing content (the common task)

Content lives in Markdown so non-technical maintainers can edit it in GitHub's web editor.

- **Page copy:** `src/content/pages/{home,donate}.mdx` and `about.md`. Each has `title`
  frontmatter (rendered as the page `<h1>` for about/donate; Home's h1 is the hero). Don't add
  a duplicate top-level `#`/`##` title in the body.
- **Programs:** `src/content/programs/<slug>.md`. Frontmatter schema (`src/content.config.ts`):
  `title`, `order` (nav/card order), `summary` (home card text), `icon` (emoji),
  `showDonate` (defaults true), optional `donateUrl` + `donateLabel` (a program's *own*
  campaign button, used with `showDonate: false`; MBCG uses it), optional `googleGroupUrl`,
  optional `volunteerSheetUrl`,
  optional `updatesFormUrl` + `updatesFormLabel` (a program-news sign-up form; MBCG uses it).
  The URL fields render buttons at the page bottom; `googleGroupUrl`/`volunteerSheetUrl` are
  **omitted for now** because the real URLs don't exist yet — adding the line back per
  program restores the button, no code change needed. The body is the page
  prose; **don't repeat the title as a heading** (the template renders `<h1>{title}`).
- **Nav** is generated from the `programs` collection ordered by `order` — change it in one
  place (`Header.astro` + frontmatter), never in 7 files.

### Per-season content — the refresh map

Most content is evergreen (see Conventions), but **current-season detail now lives in five
content files and feeds two calendars.** Don't strip any of it thinking it violates
"evergreen" — refresh it. Each new season, work through ALL of these together:

| File | What's per-season in it |
|---|---|
| `programs/mbcg.mdx` | The whole current-season layer: fall show theme + images; the "Support the *year* season" ask (suggested amount, key-donor levels, what-it-funds — from the JotForm form); the season-calendar table (feeds `/calendar/mbcg.ics`); the weekly-rehearsal bullet list; frontmatter anchors `seasonYear:` / `rehearsalsFrom:` / `rehearsalsThrough:` |
| `pages/home.mdx` | `seasonYear:` frontmatter; the "Boosters meetings" dates prose (linked from About); the `## Season calendar` table (feeds `/calendar/pab.ics`); the Fall Festival date |
| `pages/donate.mdx` | The "Marching Band & Color Guard" section repeats the MBCG campaign ask — same amounts and what-it-funds as `mbcg.mdx` |
| `programs/choir.md` | The dated concert list (from the choir teacher) |
| `programs/drama.md` | The dated Broken Box season list (from the drama teacher) and the musical-status line (biennial — says which year is next) |

**Facts that appear in more than one place must agree** (tests catch the parse-level
problems, not disagreements):

- **Boosters meeting dates** — home's prose *and* home's season table.
- **Fall Festival date** — home's prose, home's season table, the choir concert list, and
  two MBCG table rows (shortened rehearsal + festival).
- **MBCG campaign amounts** — the `mbcg.mdx` ask and the donate page's MBCG section, both
  refreshed from the JotForm form.
- **Musical status** — the drama page and the "musical is biennial" convention bullet.

Both season-calendar tables are **load-bearing** — dates must parse and weekday labels must
match or the build fails (see the two calendar sections below). Hero photos can also carry
show-specific content (see Roadmap).

### Content blocks — the MDX palette

`home.mdx` and `donate.mdx` are Markdown *plus a small set of block tags*. The tags are the
page's structure: **delete a tag and that block disappears; put it back and it returns; move it
and the page reorders.** No code change either way.

The palette is exactly the files in **`src/components/content/`** — that directory *is* the list
of allowed tags:

| Tag | What it renders | Attributes |
|---|---|---|
| `<Hero title="…" subtitle="…" />` | Home hero: rotating photos + headline. Photos are code-side (see below). | `title` (required), `subtitle` |
| `<FindYourProgram eyebrow="…" heading="…" />` | The four program cards. The grid comes from the `programs` collection — never hand-listed. | `eyebrow`, `heading` |
| `<Prose>` … `</Prose>` | A body-copy section. Wraps home's Markdown; other pages get it from their template. | none |
| `<Reasons title="…">` … `</Reasons>` | The tinted "reasons to give" box on donate. Children are Markdown. | `title` |
| `<CTAButton href="/bts" label="…" />` | The primary donate button. | `href`, `label` (both required) |
| `<Sponsors title="…" />` | Centered row of sponsor logos from `src/content/sponsors.yaml`. On home and MBCG, above each season calendar. | `title` (defaults to "Thank you to our sponsors") |

Rules for content files — a test ([test/content-purity.test.mjs](test/content-purity.test.mjs))
enforces them:

- **Attributes are quoted strings.** No `{…}` expressions anywhere.
- **No `import` or `export`.** The route injects the components
  (`<Content components={{ Hero, … }} />`); content files never reach for them.
- **Only palette tags.** A tag with no matching `src/components/content/<Tag>.astro` fails the test.
- **Blank lines around Markdown children.** `<Reasons title="…">` needs an empty line before and
  after its bullet list, or MDX treats the children as raw text.

Adding a *new* block type is a developer task: create the component in `src/components/content/`,
add it to the route's `components={{…}}` map, and document it in the table above. Design record:
[docs/superpowers/specs/2026-07-24-content-blocks-mdx-design.md](docs/superpowers/specs/2026-07-24-content-blocks-mdx-design.md).

### Sponsor logos

Every `<Sponsors />` block (home and MBCG, each above its season calendar) renders the one
list in `src/content/sponsors.yaml`, alphabetical by name. **To add a sponsor:** put the
logo in `public/images/sponsors/<slug>.png` and add an entry (`id`, `name`, `logo`, optional
`url` to make the logo a link). Prepare the logo first: trim transparent padding
(`sharp(...).trim()`) and keep it web-sized (~800px wide, or 480px for a square). The block
sizes every logo into one 120px-high, max 280px-wide box, so squares and wide wordmarks
balance without per-logo CSS. `sharp` is already in `node_modules`; ImageMagick/ffmpeg are
not in the agent container.

### Home hero photos

The home hero is a rotating carousel of real ensemble photos. The human drops camera
originals into `src/images/<year>/<Program>/` and expects **you to look at them, choose
the crop and focal point per image, and wire them in** — that is the job, don't hand it
back. Full procedure, including the ffmpeg recipes and why each slide needs its own
focal point: **[docs/hero-images.md](docs/hero-images.md)**. Read it before touching hero images.

Short version: uniform 16:9 at 2400×1350 into `public/images/hero/`; each slide carries a
`position` (CSS `background-position`) because the hero is ~4:1 on desktop and only ~43%
of the image height is visible there; show the human a review page in Chrome and get
approval before pushing; originals are gitignored.

### Home program-card photos

Each program card on the home page shows a cropped photo, set by `cardImage:` in that
program's frontmatter. Swapping one is a one-line frontmatter edit plus a file in
`public/images/programs/` — no code change. Remove the line and the card falls back to the
`icon:` emoji. Full procedure, the 92px-band constraint, and the ffmpeg recipes:
**[docs/program-card-images.md](docs/program-card-images.md)**.

Short version: uniform 1200×400; tight horizontal detail only (texture survives the crop,
smooth silhouettes don't); no identifiable students; colour-correct in the crop, never as a
CSS filter. **Drama is a placeholder** pending photos from the drama teacher.

### MBCG season calendar — the table feeds `/calendar/mbcg.ics`

The season-calendar table in `programs/mbcg.mdx` is parsed at build time into a
subscribable iCalendar feed (the Google/Apple subscribe links below the table), and the
weekly rehearsals are generated into the feed from the page's rehearsal bullet list —
never listed as table rows. **The table's and bullet list's formats are load-bearing:**
date cells must parse and their weekday labels must match the date, or the build fails on
purpose; odd time cells safely degrade to all-day events. Frontmatter anchors:
`seasonYear:` (year for the year-less dates), `rehearsalsFrom:`/`rehearsalsThrough:`
(rehearsal span; skipped on days a table event covers) — bump all three each season.
Every feed title is prefixed `MBCG:`.
Full contract: [docs/mbcg-calendar-feed.md](docs/mbcg-calendar-feed.md).

### Home-page season calendar — the table feeds `/calendar/pab.ics`

The home page's `## Season calendar` table (every concert, show, and Boosters meeting
*except* MBCG's season) is parsed by the same library into a second feed,
`/calendar/pab.ics` ("LAHS Performing Arts"). Same load-bearing contract, plus: a fourth
`Where` column (`LAHS`/`MVHS`/`Zoom`) becomes the event `LOCATION`; titles are written in
full and used verbatim, and every one must start with `LAHS` + who is performing (a test
enforces it); time cells are start-only by design (one-hour default block, repeated
per-night on date ranges); the year anchor is `seasonYear:` in `home.mdx` frontmatter.
Full contract: [docs/pab-calendar-feed.md](docs/pab-calendar-feed.md).

### Donation links — `/bts` for everything, `/donate-mbcg` for MBCG

The donation short links are Cloudflare Single Redirect rules (NOT in `_redirects`) — see
[docs/cloudflare-configuration.md](docs/cloudflare-configuration.md) §7b:

- `/bts` → the Back-to-School JotForm. Every page except MBCG links here.
- `/donate-mbcg` → the Marching Band & Color Guard campaign JotForm, which is separate
  from Back-to-School. The MBCG page and the donate page's MBCG section link here.
- `/sponsor-mbcg` → a Square payment link for MBCG sponsorships (not linked from any
  page; shared directly).
- `/programs/mbcg/banquet` → the MBCG banquet JotForm (not linked from any page; shared
  directly).
- `/programs/instrumental-music/string-camp` → the orchestra string camp donation JotForm
  (not linked from any page; shared directly).

Always link to the short path — never a JotForm/Square URL directly — so traffic stays on
our own domain and the target can be changed in one place each year.

The old per-program `/donate/mbcg|instrumental|choir|drama` short links were removed;
donors pick their program *on the form*. `public/_redirects` is now empty of rules.

**How the MBCG page carries its link:** `showDonate: false` (no `/bts` button) plus
`donateUrl: /donate-mbcg` + `donateLabel:` in its frontmatter, which renders the primary
button in the bottom action row. The "Support the 2026 season" section near the top of
the page repeats the ask with an inline button — plain Markdown can't make a button, so
that one line is raw HTML: `<a class="btn btn-primary btn-lg" href="/donate-mbcg">…</a>`.
Refresh the section's amounts and what-it-funds list from the JotForm form each season.

**Buttons are one shared component.** `.btn` (outline) / `.btn-primary` (filled royal
blue) / `.btn-lg` (the one big call to action on a page — full-width on phones) live in
`src/styles/global.css` and are the *only* button styles. Don't add per-component button
CSS; the donate page's `<CTAButton>` and the MBCG ask both use `btn btn-primary btn-lg`.
When you add or restyle a button, build and screenshot it (headless Chrome:
`"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new
--screenshot=… --window-size=1280,4700 http://localhost:4321/…`) at desktop and 390px
widths before committing.

### Who receives `donate@` email

`donate@lahsperformingartsboosters.org` fans out to several board members via the Worker's
`email()` handler. **To add/remove a recipient, edit the `DONATE_FORWARD_TO` array in
`worker/index.js` and push** — but a new address must first be a *verified* Cloudflare Email
Routing destination. Full steps: [docs/cloudflare-configuration.md](docs/cloudflare-configuration.md) §6d.
(A single Cloudflare rule can only forward to one address, which is why this is done in code.)

### `www` → apex redirect is in code (not a Cloudflare rule)

`worker/index.js` 301s `www` to the apex. `wrangler.jsonc` sets `run_worker_first: true` so
the Worker runs before asset matching. This avoids depending on a Cloudflare Single-Redirect
permission. See `docs/cloudflare-configuration.md` §9.

## Conventions (don't regress these)

**Content voice & accuracy**
- Content is **evergreen by default** — describe what the org does in any year; avoid
  specific dates, scores, or one-off show titles. But per-season detail is now a
  deliberate, sizable layer of the site — five content files carry it and two calendar
  feeds are built from it. The complete list of what's dated where, and the facts that
  must agree across files, is **"Per-season content — the refresh map"** above. Don't
  strip dated content from those places thinking it violates "evergreen"; refresh it
  each season instead.
- **The school runs the performances and curriculum; the Boosters _support_.** Never imply
  the Boosters run programs or "host" the Fall Festival (the school hosts it).
- **Marching Band & Color Guard is organizationally part of Instrumental Music** but has its
  own page due to its size; the two pages cross-reference each other.
- **Instrumental Music** is the umbrella for the bands, orchestras, and jazz band — say so.
- The **musical is biennial** (most recently 2026; next expected in 2027–28). It is not
  necessarily in the spring — don't call it the "spring musical".
- Program **directors are credited** on each program page (update if staff change).
- **Two org names — use the right one.** *Los Altos High Eagle Band Boosters* is the
  **legal name**; *Los Altos High School Performing Arts Boosters* (LAHS PAB) is the
  **DBA** and the name the school community knows. Use the **legal name** wherever money or
  legal identity is involved — check payees, donor-advised fund grant recipients, employer
  matching portal lookups, and any statement of the EIN or 501(c)(3) status. Use the **DBA**
  everywhere else: page titles, nav, headings, prose, **and the mailing address** — school
  staff route mail by the DBA, so an envelope addressed to the legal name may not reach us.
  A mailed check therefore carries *both*: payable to the legal name, addressed to the DBA.
  `test/build.test.mjs` asserts the EIN never ships alongside the DBA alone.
- Org emails are domain addresses: `president@` / `treasurer@` / `donate@lahsperformingartsboosters.org`
  (forwarding aliases via Cloudflare Email Routing — see [docs/cloudflare-configuration.md](docs/cloudflare-configuration.md) §6).

**Design** (matches the approved mockup; see spec §4)
- Palette: navy `#103A6B`, royal blue `#2E6DB4`, **gold `#F4A81E` only as a subtle accent**
  (eyebrow underline, hover) — never as a fill. Fonts: Raleway (headings) + Nunito Sans (body).
- Every page must have exactly one `<h1>`. Keep the Programs dropdown keyboard-accessible.

## Deployment & Cloudflare

- Auto-deploy on push to `main`. The `*.workers.dev` URL is **disabled** (`workers_dev:false`)
  — the site serves only on the custom domain.
- **Cloudflare account config is NOT in version control.** Custom domains, Always Use HTTPS,
  and Email Routing were applied via the dashboard + REST API and are fully documented in
  **`docs/cloudflare-configuration.md`** (with exact API calls, verify commands, and undo
  steps). Read it before touching Cloudflare.
- **Never commit secrets.** The Cloudflare API token is the `CLOUDFLARE_API_TOKEN`
  environment variable; read it at runtime, never echo or commit it.

## Roadmap / pending

- **Plan 2 — JotForm form-sync tool** (`docs/superpowers/specs` §8): **superseded.** The
  four per-program forms were collapsed into one Back-to-School form with a program picker,
  reached via `/bts`, so there is nothing left to sync. Don't build it.
- **Google Group + volunteer-sheet buttons — coming back.** Both were removed because only
  `PLACEHOLDER` URLs existed. The schema and template still support them: add
  `googleGroupUrl:` / `volunteerSheetUrl:` to a program's frontmatter and the button
  returns. The MBCG volunteer sheet went out via the Marching Band Google Group in Aug 2026
  (the page says so and points non-members to `president@`); Google Group links are still
  pending.
- **MBCG campaign — launched Aug 2026.** `/donate-mbcg` is live; the MBCG page and the
  donate page's MBCG section carry the ask (suggested $1,000/student, key-donor levels,
  what donations fund). Refresh both from the JotForm form each season.
- **Hero photos — ongoing.** The first six shipped (2026 season). More originals will be
  dropped into `src/images/` for cropping; see [docs/hero-images.md](docs/hero-images.md).
  The "Hexed" field shot is 2025-26 show content and should be swapped once a new show exists.
- **Drama photos — August 2026 batch landed.** Six camera originals arrived 2026-08-05 and
  the resolution problem is gone: the home hero now carries a drama slide (`drama-oz-cast.jpg`,
  mirrored left–right by design) and the drama program page carries three photos. Per-file
  verdicts and recipes: **[docs/drama-photos.md](docs/drama-photos.md)** — read it before
  touching drama images.
- **Drama card photo — placeholder, by choice.** The home card still uses the flat
  lit-stage crop. A 1200×400 slice of the hand-painted porch backdrop was cut and reviewed
  in Aug 2026 and **declined — don't re-propose it** (recipe kept in
  [docs/drama-photos.md](docs/drama-photos.md)). See
  [docs/program-card-images.md](docs/program-card-images.md).

## Process notes

- This project was built with the **superpowers** workflow (brainstorm → spec → plan →
  subagent-driven implementation). The spec and plan are the design record:
  - Spec: `docs/superpowers/specs/2026-06-11-lahs-pab-website-design.md`
  - Plan: `docs/superpowers/plans/2026-06-11-lahs-pab-website.md`
- `.superpowers/` is **gitignored scratch** (visual-companion mockups); ignore it.
- For new features, follow the same flow (brainstorm → spec → plan) rather than coding
  straight away. Keep commits small and conventional (`feat:`, `fix:`, `chore:`, `docs:`).
- User preference: **do not put time estimates or priorities** in plans/todos.
- **Push every commit to GitHub right away** (`git push origin main`) — GitHub should
  always have the latest. The auto-deploy a push triggers is expected, not a reason to hold
  a commit back locally.
