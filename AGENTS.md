# AGENTS.md

## Cursor Cloud specific instructions

This repo is a collection of small, self-contained front-end practice projects. Each top-level folder is an independent, purely static site (HTML/CSS/vanilla JS + jQuery). There is **no build system, package manager, lockfile, or test/lint tooling** — nothing to compile or install locally. All third-party libraries (jQuery, slick, AOS) load from CDNs, so internet egress is required for `ophthalmic_hospital`.

Projects:
- `guess_number` — Korean number-guessing game (fully local, no external calls).
- `momentum` — momentum clone: clock, name login (persisted in `localStorage`), todo list (`localStorage`), and a weather widget.
- `translator` — language translator UI; calls the public `api.mymemory.translated.net` API on "Translate Text" (needs network egress).
- `ophthalmic_hospital` — hospital landing page with a slick image slider + AOS scroll animations (CDN libs).

### Running (dev)
There is no `dev` script. Serve the repo root with any static server and open the per-project `index.html`. The repo's `.vscode/settings.json` uses VSCode Live Server on port 5502; the equivalent headless command is:

```
python3 -m http.server 5502   # run from repo root
```

Then open e.g. `http://localhost:5502/guess_number/index.html`.

### Lint / test / build
None configured. There are no automated tests, linters, or build steps in this repo. Verification is manual: serve the files and interact with each page in a browser.

### Non-obvious caveats
- `momentum` calls `navigator.geolocation` on load. In a headless VM geolocation is unavailable, so a browser alert `"Can't find you. No weather for you."` pops up on every load. This is expected (not an app bug); dismiss it with OK. The weather widget stays empty as a result.
- `momentum` renders todo items as a low-contrast horizontal list directly under the todo input — they are easy to miss visually but do render and persist in `localStorage`.
- `translator` and `ophthalmic_hospital` require outbound network access (external API / CDN assets); they will look broken offline.
