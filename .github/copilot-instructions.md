# Copilot instructions

## Project overview

This repository is the French-language Hugo website for the Orchestre Symphonique du Hainaut. The root project owns the site content, configuration, assets, and layout overrides; `themes/blowfish` is a git submodule containing the upstream Blowfish theme and should normally be treated as third-party code. `assets/img` is a second submodule containing the site's photo repository.

Hugo mounts the root `content/`, `static/`, `layouts/`, `data/`, `assets/`, `i18n/`, and `archetypes/` directories into the site. Root layouts override or extend Blowfish partials: the custom homepage, upcoming-concert cards, date metadata, footer/hero pieces, and gallery-related shortcodes are under `layouts/`. Theme behavior is configured in `config/_default/`, with the French language and menu files defining the public navigation. `assets/css/custom.css` contains the site's CSS overrides.

Concerts are content pages below `content/concerts/`, generally as page bundles (`.../index.md`) so each concert can keep its `feature.jpg` beside its Markdown. Upcoming concerts are selected from their front matter dates; historical concerts live below `content/concerts/historique/`. The homepage uses the custom layout and site parameters in `config/_default/params.toml` to display upcoming concerts and shared imagery.

## Build, preview, and validation

- Install Hugo Extended 0.162.1 to match CI. The local build also needs the Blowfish submodule initialized: `git submodule update --init --recursive`.
- Build the production site with `make build` (equivalent to `hugo build --gc --minify`).
- Preview drafts locally with `make serve`; this runs `hugo serve -D --bind 0.0.0.0`.
- Remove generated output with `make clean`. `public/` and Hugo's `resources/` cache are ignored.
- There is no root unit-test or lint framework, so there is no single-test command. Use the Hugo build as the relevant validation for content, templates, configuration, and asset changes.
- GitHub Pages builds use Hugo Extended 0.162.1, run with `--gc --minify` on `main`, and build drafts with `-D` on `draft`. The workflows initialize submodules and install Dart Sass.

## Content and template conventions

- Write public content in French and keep locale-specific strings in `i18n/fr.yaml`; do not hard-code reusable UI text in templates.
- Use the front matter shape established by `archetypes/default.md`: `title`, `date`, `showTime`, `summary`, `draft`, and `tags`. Concert dates are significant to homepage ordering, so preserve the full ISO date/time when the event time is known.
- Keep concert images inside the matching page bundle and reference them with the `figure` shortcode (`src="feature.jpg"`). The local `galleryItem` shortcode handles both page resources and global Hugo resources and performs responsive image resizing.
- Use Hugo/Blowfish shortcodes and partials before adding duplicated template logic. Site-specific partials should remain in root `layouts/` so theme updates do not overwrite them.
- Follow the existing two-space template/config style and the theme's Prettier conventions. In Go templates, keep spaces inside template delimiters and extract reusable markup into partials.
- Use relative asset paths without a leading slash. Existing configuration uses paths such as `img/orchestre2.jpg`, resolved from Hugo's mounted assets/static resources.
- Configure navigation in `config/_default/menus.fr.toml` with `pageRef` and explicit `weight`; keep menu labels and other user-facing text localized.
- Keep drafts as `draft = true`; local preview includes drafts, while production and the `main` Pages deployment do not. The `draft` branch workflow intentionally publishes drafts under `/draft/`.

## Repository boundaries

- Prefer changing root content, configuration, layouts, assets, or localization. Do not edit generated files under `public/`.
- Avoid modifying `themes/blowfish` for site behavior. If a theme change is genuinely required, preserve it as a deliberate submodule change or use a root override.
- Preserve both submodule references in `.gitmodules`; media changes belong in the `assets/img` repository rather than being copied into the site.
