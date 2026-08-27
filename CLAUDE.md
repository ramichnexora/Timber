# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This is Shopify's **Timber** theme framework — a Liquid-based starter theme for Shopify stores. It is **no longer maintained** (deprecated in favor of [Slate](https://github.com/Shopify/slate)/Shopify Theme Kit); PRs against the upstream repo are not addressed. Keep this in mind when suggesting dependency upgrades or large architectural changes.

## Commands

```bash
bundle install   # install Ruby test dependencies (nokogiri, htmlentities, rspec)
bundle exec rspec spec   # run the full test suite (rspec spec also works if bundler binstubs are set up)
```

There is no JS/CSS build step, linter, or asset pipeline in this repo — Liquid, SCSS, and JS assets are edited directly and uploaded to Shopify as-is (e.g. via [Shopify Theme Kit](https://github.com/Shopify/themekit) or the `shopify_theme` gem, configured via `config.yml`, sample in `config-sample.yml`).

The only automated tests are the i18n/locale consistency checks in `spec/i18n_validity_spec.rb`, run via CircleCI (`circle.yml`) on every PR. To run just that spec:

```bash
bundle exec rspec spec/i18n_validity_spec.rb
```

## Architecture

This is a standard Shopify theme directory layout, rendered server-side by Shopify's Liquid engine — there's no local dev server or app code to run.

- `layout/theme.liquid` — the single layout wrapper for (almost) all pages: `<head>`, nav drawer, header, footer, and the `{{ content_for_layout }}` hook where `templates/*.liquid` gets injected.
- `templates/` — one file per Shopify page type (`index`, `product`, `collection`, `cart`, `blog`, `article`, `search`, `page`, `404`, `gift_card`, `list-collections`, plus `templates/customers/*` for account pages). Shopify selects a template based on the resource being viewed (customizable per-page/product/collection via the admin).
- `snippets/` — reusable Liquid partials included with `{% include 'snippet-name' %}` (e.g. `search-bar`, `breadcrumb`, `product-grid-item`, `ajax-cart-template`).
- `assets/` — JS, SCSS, and images referenced from Liquid via the `asset_url` filter. Notably `timber.scss.liquid` (styles) and `timber.js.liquid` / `ajax-cart.js.liquid` (site behavior, including the AJAX cart drawer).
- `config/settings_schema.json` — defines the theme editor's customizable settings (sections/fields shown in Shopify admin); `config/settings_data.json` holds the current values. `settings.*` referenced throughout Liquid templates come from this schema.
- `locales/*.json` — translation strings, keyed hierarchically (`general`, `blogs`, `cart`, `collections`, `contact`, `customer`, `homepage`, `layout`, `products`, `gift_cards`, `date_formats`). `en.default.json` is the reference locale; all other locale files (`de`, `es`, `fr`, `pt-BR`, `pt-PT`) must have exactly matching keys.

### i18n convention enforced by tests

`spec/i18n_validity_spec.rb` (with helpers in `spec/helpers/`) scans every `.liquid` file for `{{ 'some.key' | t }}` usages and cross-checks them against `locales/en.default.json`:

- Every key used in Liquid via the `t` filter must exist in `en.default.json`, and vice versa (no unused or missing keys).
- Every non-English locale file must have the exact same key set as `en.default.json`.
- Any translation key ending in `_html` is validated as well-formed HTML5 (via Nokogiri), since these are rendered unescaped.
- Pluralized keys (`zero`/`one`/`two`/`other` sub-keys) and the `date_formats` namespace are treated specially/excluded from the flat key comparison.

When adding or renaming a translation string, update `en.default.json` **and** every other locale file, or the test suite will fail.
