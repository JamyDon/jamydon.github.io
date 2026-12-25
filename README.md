# jamydon.online

Personal academic website of Chenming Tang — Jekyll, published via GitHub Pages.

Pages: Home (`/`), CV (`/cv/`), Publications (`/publications/`), Musings (`/musings/`), Contact (`/contact/`).

## Local preview

Requires Ruby 3.x (`ruby@3.3`).

```bash
export PATH="/usr/local/opt/ruby@3.3/bin:/usr/local/lib/ruby/gems/3.3.0/bin:$PATH"
bundle exec jekyll serve -l -H localhost   # http://localhost:4000/
```

## Editing

See [CLAUDE.md](CLAUDE.md) for content structure, the publications schema, and styling conventions. In short:

- `_pages/` — page bodies; `_data/publications.yml`, `_data/cv.yml`, `_data/navigation.yml` — structured content
- `_musings/` — posts (collection with individual pages)
- `_sass/_site.scss` — all CSS (tokens, layout, components)
- `_includes/`, `_layouts/` — templates

Pushing to `master` triggers a GitHub Pages rebuild.

## Credits

Derived from [Academic Pages](https://academicpages.github.io/) (a fork of Minimal Mistakes, MIT License — see `LICENSE`). The theme has since been rewritten; only the Jekyll/GitHub Pages plumbing remains.
