# Compromises and gaps (READ THIS)

This is the list of everything in the MyST site that is NOT a faithful reproduction
of the Sphinx site. Each entry states what changes, which pages are affected, why,
the evidence, and the follow-up. Items marked UNVERIFIED have not yet been tested
against a real build and must not be assumed to be fine.

Status legend: OPEN (needs a fix or a sign-off), ACCEPTED (user signed off),
FIXED (no longer a compromise), UNVERIFIED (not tested yet).

## C1. Visual theme changes from sphinx_rtd_theme to MyST book-theme — OPEN

Every page. The layout, fonts, sidebar and colours change. `docs/source/_static/custom.css`
only styled RTD-theme selectors and is dropped. Content and structure are unchanged.
Follow-up: theme/CSS polish after phase 1.

## C2. PDF and epub downloads are no longer produced — OPEN

RTD currently builds `pdf` and `epub` formats from the Sphinx site. mystmd can
export PDF (LaTeX/Typst) but that is a separate pipeline and not configured in
phase 1. Follow-up: evaluate `myst build --pdf`.

## C3. URL paths change; old paths are served by redirect stubs — OPEN

MyST builds `docs/source/technical_tutorials/search/catalog.md` as
`/technical-tutorials/search/catalog/` (lowercase, underscores to dashes, no
`.html`). Every old `<path>.html` URL gets a generated stub that redirects to the
new page and translates old-style `#Heading-Anchors` to the new lowercase form.
Deep links therefore keep working, but the canonical URLs are new.

## C4. Rich notebook outputs — PARTLY VERIFIED (spike), full pass pending

Spike (see `03-spike-results.md`): R htmlwidgets render as interactive Leaflet maps
in isolated iframes (full width after a one-line CSS fix), folium iframes, xarray
reprs, pandas and R tables all match the live site on the pages tested. Still to be
checked page by page in the full build: `text/latex`, `text/markdown`,
`application/geo+json`, `image/png`, pystac `<style>` outputs, the raw cell in
`direct_access.ipynb`, and every remaining notebook (automated output audit in
`05-verification.md`).

## C5. R htmlwidget maps are rendered inside iframes — FIXED (behavioural note)

Under nbsphinx the R Leaflet maps were injected into the page DOM (with Leaflet and
RequireJS loaded site-wide from CDNs). Under MyST each widget is an isolated iframe
with its own document, which is why the CDN injection is no longer needed and the
RequireJS "Mismatched anonymous define()" errors seen on the live site disappear.
The maps are interactive and full width. Difference for users: none expected;
recorded because the mechanism changed.

## C6. Sidebar shows "Finding and Accessing Data in R" once instead of three times — OPEN (minor)

Under Sphinx this stub page appeared in the sidebar under Search, Access and Working
with R. Under MyST it is listed once (Working with R). The inline lists on the Search
and Access pages still include it. Reason and alternatives in `02-decisions.md`.

## C7. Hidden orphan pages — FIXED (behaviour preserved)

Five notebooks were not in any Sphinx toctree but were built and reachable by URL
(`science/GEE/gee.ipynb`, `science/NISAR/Simulated_NISAR.ipynb`,
`system_reference_guide/Secrets_Manager.ipynb`,
`technical_tutorials/dps_tutorial/DPS_runner_template.ipynb`,
`technical_tutorials/dps_tutorial/dps_stac_metadata.ipynb`). They are now `hidden: true`
toc entries: built, linkable, not shown in the sidebar. Same as before.

`dps_stac_metadata.ipynb` was made visible on `develop` (PR #598, merged here
2026-10-15) and is now a normal toc entry after `dps_tutorial_demo.ipynb`.

## C8. Interactive NISAR_access widgets deferred (2026-10-15) — not a fidelity loss

The anywidget work on `science/NISAR/NISAR_access.ipynb` (commits `92965aa`,
`2721bcc`) was reverted, so the page is back to its original static outputs
(matplotlib PNG, `KeysView` text), exactly as on the Sphinx site. This is a
deferral of an *enhancement*, not a regression from Sphinx. The work lives on
branch `feat/nisar-widgets` (reference notes in `docs/widgets/README.md` there).
If `develop` has changed `NISAR_access.ipynb` by the time it is re-applied, take
develop's notebook, redo the source edits and re-execute on the hub rather than
hand-merging executed outputs.

**2026-10-20:** The widgets were re-applied temporarily in `c912b98` for the RTD
preview. **2026-11-23:** The demo was removed before merging this migration because
its scientific content has not been reviewed. The original widget work remains in
commits `92965aa` and `2721bcc` for a later, separately reviewed change.

## C9. RST admonitions inside markdown cells rendered as literal text — FIXED (2026-10-15)

Found while checking the deployed site after the 2026-10-15 `develop` sync. 24
`.. note::` / `.. warning::` / `.. important::` lines sit inside **markdown**
cells (not raw cells) in 10 notebooks: `getting_started/getting_started`,
`running_at_scale`, `writing_code`, `system_reference_guide/custom-environments`,
`jobs_maappy`, `jobsui`, `organizations`, `work_with_git`,
`technical_tutorials/dps_tutorial/dps_tutorial_demo`, `dps_stac_metadata`.
nbsphinx passes markdown through pandoc to RST, so Sphinx rendered each one as
an admonition (checked on the live `/en/latest/` pages). MyST showed the raw
`.. note::` text. **This was a fidelity loss in the migration from the start**
(23 of the 24 pre-date the sync; `01-inventory.md` wrongly said they render as
plain text). The deployed preview had it until this fix.

Fix: each directive's own paragraph (the directive line plus following lines up
to the next blank line, which is exactly what Sphinx put in the box) is wrapped
in a `:::{note}` / `:::{warning}` / `:::{important}` fence, with indentation
removed; nothing else in the cell changes. Verified against the live Sphinx
pages: all 24 have the same kind and text (the only difference is MyST's
zero-width break hints inside the auto-linked `support@maap-project.org`).

Behaviour kept as-is (content issue, not changed): in `getting_started.ipynb`
the `important` box is followed by an indented paragraph ("If you began at the
MAAP sign-up page…") that the author probably meant to be inside the box. Both
Sphinx and MyST render it as a code block *outside* the box. Worth a content
fix by the page owner: un-indent it, or move it into the box.

## C10. Lonboard maps in `visualize_lonboard` never rendered — FIXED (2026-12-15)

Not a migration regression: the Sphinx `master` site shows the same "Jupyter
kernel connection is required" placeholder for all 4 maps (cells 21, 22, 29, 33).
The notebook was saved without `metadata.widgets`, so each
`widget-view+json` output points at a model that was never stored. Neither
nbsphinx nor stock mystmd can draw it.

Fix (branch `fix/missing-lonboard`): the `myst-anywidget-static-export` plugin
(v0.3.2) in `myst.yml`, plus the `docs/widgets/strip_page_widgets.py` post-build
step, both taken from `feat/nisar-widgets` (`92965aa`, `2721bcc`). How it works:
`docs/widgets/README.md`. The notebook was re-executed on the hub with nbconvert
(Python 3.13.13, anywidget model `~0.9.*`). Source cells are unchanged; only outputs
and `metadata.widgets` changed. The plugin does nothing to other notebooks: a build
with it and one without differed only in random node `key`/`id` values.

Results (local `make build` + `make serve`, headless Chrome, no kernel):
- All 4 maps render and pan/zoom. Colours match the code: `viz()` default pink on
  the dark basemap; green; viridis_r by `m.agb`; tab20 by species.
- 5 reloads: no console errors, no deck.gl "Multiple new layers with same id".
  The multi-map race seen before (with raster layers) did not show up.
- After a TOC anchor click and after navigating away and back, the maps re-mount
  correctly. Dark theme is fine (the map keeps its own basemap).
- **Weight:** the notebook in git is now 15.4 MB (was about 60 KB). Almost all of
  it is the same 3.4 MB lonboard JS bundle stored once per map. On the site: page
  JSON 1.6 MB (`strip_page_widgets` removed 15.3 MB of duplicated state), plus one
  shared 3.5 MB JS sidecar. The "download notebook" copy of the `.ipynb` is 15.4 MB.

**Content note for the authors (not changed by us):** in the viridis map only 2
points are visible. The CalVal file has 58 rows at only 17 locations. 15 locations
have no `m.agb` (NaN, which matplotlib maps to a fully transparent colour), and at the
2 locations with values, the low-biomass yellow row is drawn last on top of the
others. The map shows what the code produces.

## Pre-existing content issues found during migration (not caused by it)

- `technical_tutorials/dps_tutorial/*.ipynb`: links written as
  `dps-stac.maap-project.org` / `titiler-dps-stac.maap-project.org` without `https://`
  resolve to nothing today. Left unchanged; maintainers may want to fix.
- `getting_started/getting_started.ipynb` links to
  `../system_reference_guide/ssh.ipynb#accessing-maap-workspaces-over-ssh`, an anchor
  that never resolved under nbsphinx. It resolves under MyST.
- A notebook links to `../granules.ipynb`, which does not exist at that path (see the
  link-rewrite report).
