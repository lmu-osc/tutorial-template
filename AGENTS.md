# AGENTS.md: OSC tutorial (tutorial-template)

Instructions for AI coding agents (and a quick orientation for people) working on an LMU
Open Science Center tutorial. This file applies to `lmu-osc/tutorial-template` and to every
tutorial created from it. The last section applies only to the template repository itself.
Human documentation: `README.md`, `.github/workflows/README.md`, and the "Authoring
Tutorials" section of the OSC manual.

## Structure

- `_quarto.yml`: site configuration; `project: type: tutorial-template` comes from the
  bundled Quarto extension.
- `index.qmd` (landing page), `about.qmd` (license, citation, contributors), topic folders
  with the tutorial pages, `references.bib` (bibliography), `assets/`.
- `CITATION.cff`, `LICENSE.md` (CC BY-SA 4.0, content), `LICENSE-CODE.md` (CC0, code).
- `matomo-analytics.html`: analytics snippet managed by OSC staff; don't edit.
- `_extensions/lmu-osc/tutorial-template/` in a tutorial is a **copy** of the extension
  (which itself embeds the `osc-brand` extension). Don't edit it: it is replaced monthly by
  `update-extension.yml`. Fix problems upstream in `lmu-osc/tutorial-template`.

## Build and publishing

- `quarto preview` renders and serves the site locally. Rendering executes the R/Python
  code in the pages; if there is a `renv.lock`, run `renv::restore()` first (downloads
  packages).
- `.github/workflows/publish.yaml` renders and publishes to the `gh-pages` branch on every
  push to `main` (and weekly): **merging into `main` publishes** to
  `https://lmu-osc.github.io/<repo>/`. Never edit `gh-pages`, `_site/` or `_freeze/` by hand.
- `style.yaml` (Air formatter) and `update-extension.yml` commit to the repository by
  themselves; pull before you start working.

## Conventions

- File and folder names: lowercase kebab-case, ASCII. CI limits content files to path
  length ≤ 65 and depth ≤ 2 (`filename-check.yml`); exceptions go into `.filenameignore`.
- Citations: cite from `references.bib`; never invent authors, titles or DOIs. Keep
  existing citation keys. If the `.bib` is exported from Zotero, change the Zotero item
  instead of the file.
- `CITATION.cff` is validated on push (`citation-check.yml`). Don't change versions,
  DOIs or release metadata without a maintainer.
- Branch names: `<issue-number>-<kebab-title>` when there is an issue; small changes
  without one use `fix/…`, `feature/…`, `docs/…` or `refactor/…`. Significant changes
  start with an issue. Pull request with at
  least one review; never commit directly to `main`.

## Rules for AI agents

- Don't push, open, merge or close PRs or issues, or change repository settings, without
  explicit approval from a maintainer. Show the diff before every commit.
- Ask before anything that needs network access or credentials (`renv::restore()`,
  `quarto update`, fetching, external link checks).
- Render the pages you changed and report what you checked and what you couldn't.

## Only in `lmu-osc/tutorial-template` itself

(In a tutorial created from the template, this section doesn't apply and can be deleted.)

- This repository is the **source** of the extension (`_extensions/tutorial-template/`) and
  the reference copy of the shared workflows used by about 20 tutorials. Tutorials pull
  extension updates monthly via `update-extension.yml`; workflow changes are copied to
  them by hand. Changes sometimes start in a tutorial and are back-ported here: keep both
  in sync and say which tutorials still differ.
- `osc-brand` is **embedded** in the extension
  (`_extensions/tutorial-template/_extensions/lmu-osc/osc-brand/`) and refreshed monthly
  by `update-branding.yml`. Fix branding in `lmu-osc/osc-brand`, not here.
- `README-template.md` and `CITATION-template.cff` become `README.md` and `CITATION.cff`
  of a new tutorial; `.quartoignore` keeps this repository's own `README.md` and
  `CITATION.cff` out of `quarto use template`.
- A change here reaches many published tutorials. Render this repository and, for
  extension changes, one existing tutorial with the changed extension before merging.
