# CLAUDE.md

Personal academic website for Chenming Tang at jamydon.online. Jekyll + AcademicPages (Minimal Mistakes fork), GitHub Pages. Pages: Home, CV, Publications, Musings, Contact.

## Build

Requires **Ruby 3.x** (not 4.x). Changes to `_config.yml` require server restart.

```bash
export PATH="/usr/local/opt/ruby@3.3/bin:/usr/local/lib/ruby/gems/3.3.0/bin:$PATH"
bundle exec jekyll serve -l -H localhost   # http://127.0.0.1:4000/
```

## Content Structure

- `_pages/` — `about.md`, `cv.md`, `publications.md`, `musings.md`, `contact.md`
- `_data/publications.yml` — All publications (title, authors, venue, venue_full, date, links)
- `_data/cv.yml` — Education + Honors (single source for both home and CV; `home_selected: true` on the home-page subset)
- `_data/navigation.yml` — Top nav menu
- `_musings/YYYY-MM-DD-slug.md` — Blog-like posts (Jekyll collection, has individual pages)
- `_includes/publication-data-single.html` — Renders one publication from data file
- `_includes/musing-single.html` — Renders one musing in compact list

## Publications Schema (`_data/publications.yml`)

```yaml
- title: "Paper Title"
  authors: "**Chenming Tang**, Coauthor"  # markdown bold for self
  venue: "ACL 2026"                       # short venue label (used on home page)
  venue_full: "Proceedings of the 64th..."
  date: YYYY-MM-DD                         # publication date; newest appears first
  cv_group: refereed | preprint           # which CV section
  home_selected: true                     # (optional) show on home page
  links:
    - { label: Publication, url: "..." }  # first link = title href
    - { label: Preprint, url: "..." }
    - { label: Code, url: "..." }
```

## Musings Front Matter

```yaml
---
title: "Post Title"
collection: musings
permalink: /musings/slug
date: YYYY-MM-DD
excerpt: "Preview text."
---
```

## Styling Notes

- Single-column, no sidebar. All CSS lives in `_sass/_site.scss` (imported by `assets/css/main.scss`); old AcademicPages SCSS and vendor libs were removed.
- Colors are CSS variables in `:root` / `html[data-theme="dark"]` (`--bg`, `--text`, `--text-muted`, `--heading`, `--border`, `--border-strong`, `--link`, `--link-hover`, `--underline`, `--surface`, `--selection`). Never hardcode colors; no per-component dark overrides.
- Type scale: 14 / 16 / 20 / 28 px only. Content column max-width is `--content-width` in `:root` (currently 860px, chosen so publication titles fit on one line on wide screens).
- Links: one style — accent color + subtle 1px underline; hover strengthens the underline. No color-coded pills or buttons.
- Reusable components: `.hero` (home header), `.links-row` + `.sep` (inline `·` link rows), `.entry-list` / `.entry` (publications, musings; `publication-data-single.html` accepts `compact=true` to show short `venue` instead of `venue_full`), `.cv-list` / `.cv-entry` (date column + body; `inline_meta=true` appends `meta` after title), `.score-line`, `.contact-list`.
- Dark mode: `head/custom.html` sets `data-theme` before paint; `masthead.html` toggles it and saves to `localStorage`.

## Important Caveats

- **compress.html** minifies HTML to one line — use `/* */` not `//` in inline scripts.
- **JS**: only inline scripts remain (theme init in `head/custom.html`, toggle in `masthead.html`, email assembly in `contact.md`). No MathJax / jQuery / external scripts are loaded.
- **Email protection**: contact page uses `data-u`/`data-d` + JS assembly; no plain email in HTML.
- **Paths**: use `relative_url` for in-site URLs (`/`, `/cv/`, `/images/...`, `/assets/...`) and `absolute_url` for canonical/og/JSON-LD. Don't hardcode root-relative paths or reintroduce `base_path`.
- **Published files**: `_config.yml` `exclude` keeps `CLAUDE.md`, `README.md`, `.claude/`, `.workbuddy/` out of the build (github-pages renders root `.md` files unless excluded). Check `_site/sitemap.xml` if adding new root files.
- **Bilingual musings**: the English companion carries `original_path`; everything else (list filtering, excerpt, toggle) keys off that single field.

## Deployment

Push to `master` → GitHub Pages auto-builds.
