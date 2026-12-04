# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development

This is a static HTML/CSS website with no build step. To preview locally:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Then open `http://<vm-ip>:8080` in a browser. If the port is blocked, open it temporarily with:

```bash
firewall-cmd --add-port=8080/tcp --temporary
```

To publish changes, commit and push to `main` — the site deploys automatically via GitHub Pages to `cemforge.com`.

## Architecture

Pure static site: no framework, no bundler, no JavaScript dependencies.

- `index.html` / `contact.html` — English root pages
- `books/*.html` — Individual English book detail pages
- `de/index.html` / `de/contact.html` — German equivalents of root pages
- `de/books/*.html` — German book detail pages
- `fr/index.html` / `fr/contact.html` / `fr/books/*.html` — French pages (same depth rules as `de/`)
- `css/styles.css` — Single shared stylesheet for all pages (EN and DE)
- `images/books/` — Book cover images; German editions are named with `DE` in the filename
- `details/books.txt` — Canonical book summaries and taglines (source of truth for copy)
- `details/links.txt` — Amazon purchase links for all editions
- `61584bf0d00e/` — Private gym log app; not part of the book site (see below)

## Language structure

English pages live at the root; German pages live under `de/`. Path depth affects relative URLs:

| Page type | CSS path | Images path |
|---|---|---|
| Root (`index.html`) | `css/styles.css` | `images/...` |
| `books/*.html` | `../css/styles.css` | `../images/...` |
| `de/index.html` | `../css/styles.css` | `../images/...` |
| `de/books/*.html` | `../../css/styles.css` | `../../images/...` |

Only books with a German edition show the EN/DE language switcher. Echoes of the Veil → Widerhalle des Schleiers; The Chosen keeps its English title in German with subtitle "Eine Dokumentation (Aus Versehen)". Roko → "Roko, die Vampirin" (DE) and "Roko, la vampire" (FR); Roko is currently the only French title, and its pages show an EN | DE | FR switcher. Craving, In Their Place, and In Their Name have no German editions.

## Book series

- **Echoes of the Veil** series: Echoes of the Veil (book 1), Craving (book 2)
- **In Their Place** series: In Their Place (book 1), In Their Name (book 2), In Their Blood (book 3 — on pre-order, releases December 8, 2026). All English only.

New books should be added to `index.html` in series order. Unpublished books should use placeholder text and a `href="#"` for the Amazon link, and must not be committed/pushed until ready.

## Gym log app (`61584bf0d00e/`)

A standalone personal workout tracker, unrelated to the book site. It is a
self-contained PWA — `index.html` (inline CSS and JS), `manifest.webmanifest`,
`sw.js`, and two PNG icons. It does **not** use `css/styles.css`, and the path
conventions in the table above do not apply to it. The folder name is
deliberately opaque so the page is not stumbled upon.

Rules for this folder:

- **Never link to it** from `index.html`, `contact.html`, or any German page.
- **Never add it to `robots.txt`.** A `Disallow` line would publish the exact
  path at `cemforge.com/robots.txt`, defeating the point. The page carries a
  `noindex` meta tag instead.
- **Never commit workout data.** All data lives in the browser's
  `localStorage`; the committed files are an empty app shell. That is what
  makes hosting it in a public repo acceptable.
- `sw.js` is network-first, so a normal reload always picks up a new deploy.
  Bump the `CACHE` constant only if the caching strategy itself changes.
- **The app is in daily use with months of real history in `localStorage`
  (`gymlog.v1`).** Any data-model change must keep old saved data and
  imported backups working — read old shapes, don't migrate destructively.

How it works (all in `index.html`):

- State is `{ schema, activities, templates, sessions, current }`. The theme
  is a separate per-device key (`gymlog.theme`) and is excluded from backups.
- One delegated `click` handler dispatches on `data-act`; one `input` handler
  writes fields straight into `state` without re-rendering (keeps focus).
  Text fields must be handled before its number parsing.
- A template's `items` order is the order a new workout lists its
  activities; the editor reorders them with ↑/↓ buttons.
- Strength entries still store a `sets` array, but the UI treats every set
  as identical: one Sets / Reps / kg row (`strengthBody` / `setStrength`).
  Older sessions with varied sets still display; prefill uses the last set.
- The template editor sheet is marked by `sheet.dataset.tpl`; leaving it
  (Done or tapping outside) goes through `closeTemplate()`.
- No test suite. Check syntax by extracting the second `<script>` block and
  running `node --check` on it; the user tests on their phone after deploy.

## Git / deploy

The repo uses a deploy key (not a user key) scoped to this repo. The SSH host alias `github-cemforge` is configured in `~/.ssh/config` and the remote URL uses it:

```
git remote get-url origin
# git@github-cemforge:cemichelcontact-design/cemforge.git
```
