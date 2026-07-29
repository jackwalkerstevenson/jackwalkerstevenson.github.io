# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal website: Jekyll 4 static site using the `minima` theme, published at
https://jackwalkerstevenson.github.io via GitHub Pages. There is no test suite and no linter;
CI exists only to build and deploy the site.

## Commands

```bash
bundle install                 # first-time setup
bundle exec jekyll serve       # local preview at http://localhost:4000, live-reloads on file edits
bundle exec jekyll build       # write the site to _site/ (gitignored)
```

Always go through `bundle exec` so the pinned versions in `Gemfile.lock` are the ones that run.

Ruby is pinned by `.ruby-version` and managed with rbenv; CI reads the same file, so local and
production never drift.

`_config.yml` is not reloaded by `jekyll serve`; restart the server after editing it.

## Deployment

Pushing to `main` triggers `.github/workflows/jekyll.yml`, which builds with this repo's pinned
Jekyll and uploads the result to Pages. The repo's Pages source is set to **GitHub Actions**, not
"Deploy from a branch".

This replaced Pages' classic built-in builder in July 2026. Two consequences worth knowing:

- **`Gemfile.lock` now genuinely controls production.** Under the classic builder it did not —
  GitHub used its own `github-pages` gem version (the lockfile said Jekyll 3.9.3 while the live
  site served 3.10.0).
- **The plugin allowlist no longer applies.** Any plugin works, but it must be declared in *both*
  the `Gemfile` and `plugins:` in `_config.yml` — nothing is installed implicitly anymore. That is
  why `jekyll-seo-tag` (which supplies the `{%- seo -%}` tag in `_includes/head.html`) is now
  listed explicitly; it used to arrive free inside the `github-pages` meta-gem.

A failed build now goes red in the Actions tab and leaves the previous version serving, rather
than silently publishing something wrong.

## Structure and conventions

**Pages** are top-level Markdown files with front matter (`index.md`, `resources.md`,
`spaced_repetition.md`). Each declares `layout:` (`home` for the index, `page` for the rest) and a
`permalink:`. Layouts come from the minima gem, not from this repo.

**Nav links are opt-in.** A new page appears in the header only if its filename is added to
`header_pages:` in `_config.yml`. Creating the file is not enough.

**Theme overrides live in `_includes/`.** Files there shadow the gem's versions of the same name.
The three present are all lightly modified copies of minima's:
- `head.html` — adds the favicon link
- `social.html` — adds an ORCID entry driven by `orcid:` in `_config.yml` (minima has no built-in ORCID support)
- `footer.html` — two-column footer (name/email + social)

To override anything else, copy the file out of the installed gem (`bundle info minima --path`)
into the matching path here and edit it. Keep overrides minimal so theme upgrades stay easy.

**`_posts/` is effectively unused.** The one file there is the stock "Welcome to Jekyll" sample, and
its `test_` filename prefix breaks Jekyll's required `YEAR-MONTH-DAY-title.md` pattern, so Jekyll
skips it. There are no published posts and the homepage's post list is empty. Renaming that file to
a valid date-prefixed name would publish it — don't do that accidentally.

**Styling** is `assets/main.scss`, which must keep its empty `---` front matter block or Jekyll
won't compile it to `main.css`. It imports minima and then adds custom rules. Those rules are all
nested under a `.contact-form` class so they only affect the home page's suggestion form; keep new
component styles class-scoped the same way rather than styling bare elements site-wide.

Jekyll 4 compiles sass with dart-sass, and minima 2.5 predates it — the theme's internal
`@import`s and `/`-division emit deprecation warnings that aren't ours to fix, so
`sass: quiet_deps: true` in `_config.yml` silences warnings from dependencies while leaving ours
visible. Our own entry point uses the modern `@use "minima"` and the build is currently
warning-free; if a build starts emitting sass warnings, they are coming from our code. Upgrading
to minima 3.x is the real fix if the theme's own usage ever becomes a hard error.

## The contact form (index.md)

`index.md` embeds a Formspree form with inline `<style>` and `<script>` — the POST target
(`https://formspree.io/f/...`) and all submit-handling JS are hardcoded in the page. The JS
intercepts submit, POSTs via `fetch` with `Accept: application/json`, and flashes a status message
next to the button. If a change touches submission behavior or error messages, it goes here, not in
a shared asset. Layout/appearance of the form fields, however, comes from the `.contact-form` block
in `assets/main.scss` — the form carries both `id="my-form"` (used by the JS) and
`class="contact-form"` (used by the styles).
