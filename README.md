# Farouk Pandor — Portfolio Site

Static [Hugo](https://gohugo.io/) site for the professional and enterprise portfolio of Farouk Pandor. No JavaScript build pipeline; Hugo's built-in asset pipeline handles CSS.

## Build

Requires Hugo extended ≥ 0.150 (tested with 0.172.1).

```sh
hugo --source site --destination ../dist --minify   # output in ./dist
hugo server --source site                            # local preview
```

## Layout

- `site/config.toml` — Hugo configuration
- `site/content/` — pages (Markdown)
- `site/layouts/` — templates and partials
- `site/assets/css/main.css` — the only stylesheet
- `.github/workflows/pages.yml` — builds on every push; deploys to GitHub Pages from `master`

## Content rules

Every substantive claim needs an evidence status: VERIFIED, DOCUMENTED, SELF-REPORTED, HISTORICAL, UNVERIFIED or REQUIRES CONFIRMATION. Historical material is labelled as such and is not presented as a current enterprise.

## Private material

Personal records, professional records and school/business registers are **not** stored in this public repository. They live in a git-ignored `private/` folder, or in a separate private repository. Never commit personal contact details, supplier quotations or confidential commercial terms here.

## Handover

See [docs/HANDOVER.md](docs/HANDOVER.md) for the state of the work, the repo map, decisions needed, and what an agent cannot do.

## Licence

MIT — see [LICENSE](LICENSE). Originally derived from the Victor Hugo boilerplate (deprecated upstream); the scaffold has been removed.
