source "https://rubygems.org"

# This site is built with Jekyll directly rather than the `github-pages` meta-gem.
# The versions pinned here are the versions that actually build the site, both
# locally and in CI (see .github/workflows/jekyll.yml) — GitHub Pages' classic
# builder, which ignored this file and used its own Jekyll 3.x, is no longer used.
#
# Run Jekyll through Bundler so these pins are respected:
#     bundle exec jekyll serve
gem "jekyll", "~> 4.4"
gem "minima", "~> 2.5"

# webrick was removed from Ruby's standard library in 3.0, but `jekyll serve`
# still needs it for the local preview server. Harmless in CI, required locally.
gem "webrick", "~> 1.9"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
  # Provides the {% seo %} tag used in _includes/head.html. Previously this came
  # along for free inside the github-pages gem; now it must be declared here AND
  # listed under `plugins:` in _config.yml, or the build fails on an unknown tag.
  gem "jekyll-seo-tag", "~> 2.8"
end
