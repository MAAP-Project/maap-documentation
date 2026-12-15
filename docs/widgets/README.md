# Interactive widgets on the static docs site

Notebook widgets (ipywidgets/anywidget outputs, such as lonboard maps) only render on
the static site if **both** of these are true:

1. the executed notebook was saved **with widget state** (`metadata.widgets`), and
2. the `myst-anywidget-static-export` plugin is configured in `docs/source/myst.yml`
   (it is, pinned to a release).

If a notebook lacks (1), each widget output shows the "Jupyter kernel connection is
required" placeholder. Stock mystmd can't render anywidget state without a kernel,
so (2) is needed too. The plugin does nothing to notebooks without saved state.

Pages using it today: `technical_tutorials/visualization/visualize_lonboard.ipynb`.

Plugin source: https://github.com/developmentseed/myst-anywidget-static-export
(the single deliverable is `plugin.mjs`, attached to GitHub Releases).

## 1. Where widget state lives in an `.ipynb`

- Displaying a widget produces a cell output with mime
  `application/vnd.jupyter.widget-view+json` = `{"model_id": "<uuid>", ...}` plus a
  `text/plain` fallback (`Map(layers=...)`, `Table(...)`) that is what renders when
  no state is available.
- The state of every model in the kernel is saved under
  `notebook.metadata.widgets["application/vnd.jupyter.widget-state+json"].state[model_id]`
  = `{model_name, model_module, model_module_version, state: {...}, buffers?: [...]}`.
- Binary traits (`DataView`/`ArrayBuffer`, e.g. lonboard's Arrow tables) are stored
  out-of-band as `buffers: [{path: ["trait", 0], data: "<base64>", encoding: "base64"}]`.
- **Which execution paths capture this state:**
  - `jupyter nbconvert --to notebook --execute --inplace nb.ipynb` (nbclient):
    captures everything, including buffers. **This is the path to use.**
  - mystmd's own executor (`project.execute`): captures **nothing**, it drops all
    widget comm messages (`packages/myst-execute/src/kernel.ts`). Do not rely on it.
  - JupyterLab *Settings → Save Widget State Automatically*: saves JSON state but
    **silently drops binary buffers** (`WidgetModel.serialize` does
    `JSON.parse(JSON.stringify(v))`, turning `DataView`s into `{}`). lonboard
    stores its data as binary buffers, so **lonboard notebooks must use nbconvert**.
    It also saves *every* live model, including stale ones from earlier runs, so
    restart the kernel and run all once before saving.
- Consequence for widgets we write ourselves: **keep every trait JSON-only** (encode
  arrays as base64 strings inside JSON, never as binary traits). Then both the
  nbconvert and the JupyterLab paths produce complete state.

Quick check that a notebook has usable state:

```bash
python3 - docs/source/<path/to/notebook>.ipynb <<'EOF'
import json, sys
nb = json.load(open(sys.argv[1]))
state = nb["metadata"].get("widgets", {}).get("application/vnd.jupyter.widget-state+json", {}).get("state", {})
print("models in state:", len(state))
views = [o["data"]["application/vnd.jupyter.widget-view+json"]["model_id"]
         for c in nb["cells"] if c["cell_type"] == "code"
         for o in c.get("outputs", []) if "application/vnd.jupyter.widget-view+json" in o.get("data", {})]
for mid in views:
    m = state.get(mid)
    if m is None:
        print("MISSING state for view", mid); continue
    size = len(json.dumps(m))
    print(f"{mid}  {m['model_module']}.{m['model_name']}  {size/1e6:.2f} MB  buffers={len(m.get('buffers', []))}")
print("total widget state:", len(json.dumps(state))/1e6, "MB")
EOF
```

## 2. The `myst-anywidget-static-export` plugin

Source: the plugin repo above (TypeScript; `npm test` builds and
runs vitest; `nox -s docs` builds the demo site). The single deliverable is
`dist/plugin.mjs`, attached to GitHub Releases. There is no npm package. The
"9 hacks" that make it work are documented in its `docs/design-notes.md`.

Consumer configuration (`docs/source/myst.yml`), always pinned to a release:

```yaml
project:
  plugins:
    - https://github.com/developmentseed/myst-anywidget-static-export/releases/download/v0.3.2/plugin.mjs
```

### What it does at build time

1. One `project`-stage transform runs over every `.ipynb` page. It re-reads the
   raw notebook JSON from disk and takes `metadata.widgets[...].state`. No state →
   no-op for that notebook (so adding the plugin changes nothing for notebooks
   without saved state).
2. For each AST `output` node carrying `widget-view+json`, it takes the `model_id`.
   If that model is an ipywidgets `VBox`/`HBox`, it recurses into `children` and
   uses the **first** model with `model_module === "anywidget"`, dropping the
   siblings (this exists for lonboard's `Map`, which displays as a VBox). So
   ipywidgets boxes are not a usable layout tool.
3. It builds the renderer-visible model: the root state minus `_`-prefixed keys,
   plus `_myst_buffers`, `_myst_submodels` (a BFS of every `IPY_MODEL_<id>`
   reference; children's `_esm`/`_css` ride along here, inline in the page JSON),
   `_myst_links` (jslink/jsdlink `LinkModel`s), `_myst_root_id`,
   `_myst_anywidget_id`, `_myst_css_text`.
4. It writes content-hashed sidecars into `_widget_assets/` **next to the source
   notebook** (so inside `docs/source/`; gitignore `**/_widget_assets/`):
   `<hash>.source.mjs`, `<hash>.wrapper.mjs`, `<hash>.css`, `<hash>.state.json`,
   `myst-anywidget-static-host.mjs`, `manifest.json`.
5. It rewrites the node to `{type: "anywidget", esm: "_widget_assets/<h>.wrapper.mjs", model}`.
   mystmd copies the ESM into `_build/html/build/`, and `@myst-theme/anywidget`
   mounts it inside a shadow DOM (`.myst-anywidget` host element).

### The browser host runtime

- No-ops `model.save_changes` / `model.send` / `model.off` (the theme's
  `MystAnyModel` throws "not implemented" for them) and installs `widget_manager`
  via `Object.defineProperty` (the prototype has a throwing getter).
- Hydrates base64 buffers back into `DataView`s (a port of ipywidgets `put_buffers`).
- Provides sub-model proxies and `widget_manager.get_model(id)` from `_myst_submodels`.
- Injects CSS as a `<style>` element in the **shadow root**. Never a `<link>` inside
  the render target `el`: React's `createRoot(el)` (lonboard) wipes it.
- Keeps a page-scoped registry: `host.getModel(ref)`, `host.waitForModel(ref)`
  (5 s timeout), `host.getWidget`, `host.renderChild(ref, el)` (for containers),
  `host.on/off/emit`. Roots are keyed by `widget_id`, model UUID and
  `_anywidget_id`; sub-models by `model_id`.
- Installs jslinks with an initial source→target push.
- `model.receiveCustomMessage(content, buffers)` is a local stand-in for kernel
  custom messages (added for lonboard `fly_to`).

### Limits and known bugs

- **No kernel**: Python callbacks never run. Browser-side state still changes, so
  jslinks respond (lonboard pan/zoom is all client-side).
- **No size guards.** Everything is inlined. One lonboard `Map` is ~3.4 MB of
  `_esm` + ~337 KB of CSS (the JS goes to a shared sidecar, but each map's data
  buffers are inlined in the page JSON). Budget page weight explicitly.
- Pages must be served over HTTP (dynamic `import()` and absolute asset URLs).
  `make serve` is fine; `file://` is not.
- Only `.ipynb` pages get widgets; a `python` code fence in Markdown renders nothing.
- The MyST theme **remounts widgets on a URL hash change** (TOC anchor click), so
  a reader's pan/zoom resets to the saved view. Theme behaviour, not the plugin.
  (An earlier registry-keying bug triggered by hash changes is fixed in v0.3.2.)
- **deck.gl duplicate layer ids**: two or more lonboard maps initialising at once on
  a page have been seen to intermittently render no layers (deck.gl logs
  "Multiple new layers with same id"). Seen with raster `BitmapTileLayer`s; the
  bug is inside deck.gl, not lonboard. Check any page with several maps for this.
  (`visualize_lonboard`: 4 `ScatterplotLayer` maps, clean over 5 reloads.)
- lonboard `RasterLayer` (COG) fetches tiles from the kernel via `on_msg`, so it
  cannot work statically. Serve rasters as XYZ tiles (TiTiler) with
  `BitmapTileLayer`, or precompute the pixels into the widget state.
- lonboard `DataFilterExtension` *category* filters break under static export
  (playground note); use one layer per category.
- `host.getWidget` does not resolve children; use `renderChild`.

### Duplicate widget state in the page JSON (post-build step)

mystmd copies the notebook's whole `metadata.widgets` state into the page JSON as
`page.widgets`, for the theme's own live-kernel rendering. This is *in addition to* the
plugin's `anywidget` nodes, so every ESM bundle and data buffer would ship twice. The
plugin can't remove it: mystmd attaches `widgets` after plugin transforms run.
`docs/widgets/strip_page_widgets.py` (run from `make build` and `.readthedocs.yml`, after
`add_ad_slot.py`) replaces `widgets` with `{}` on every page that has `anywidget` nodes
and no un-exported `widget-view` output left. In an earlier trial on a widget page this took
the page JSON from 6.2 MB to 2.5 MB.

## 3. Executing a widget notebook on the MAAP hub

Notebooks are never executed locally or in CI; auth only works on the hub.

1. In a hub terminal, in a checkout of the branch, make sure the notebook kernel
   env has the widget packages (the notebooks install them with `!pip install ...`
   in an early code cell, e.g. `!pip install lonboard pyogrio`).
2. Execute with nbclient so widget state (including any buffers) is captured:

   ```bash
   jupyter kernelspec list   # find the kernel name, e.g. the "Python [conda env:notebook]" one
   jupyter nbconvert --to notebook --execute --inplace \
     --ExecutePreprocessor.kernel_name=<name> --ExecutePreprocessor.timeout=1800 \
     docs/source/<path/to/notebook>.ipynb
   ```

   Nothing may prompt under nbconvert (e.g. `earthaccess.login()`: check
   `~/.netrc` or the `EARTHDATA_*` env vars first).
3. Fallback when nbconvert is not an option: in JupyterLab enable *Save Widget
   State Automatically*, **restart the kernel, run all once**, save. Only safe for
   JSON-only widgets, **not lonboard** (§1).
4. Run the state check in §1. Every view's `model_id` must exist in the state.
5. Copy the notebook back (git on the hub, or download) and commit.
6. Locally: `make build && make serve`, open the page with no kernel, exercise
   the widgets, click a TOC anchor and navigate away/back, check light and dark
   themes, then check the RTD PR preview (widgets + version flyout + ad slot).
