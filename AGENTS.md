# box-viewer

## What this is

The browser viewer for a Souvenance Box (`.mem`): Records, Connect (graph and list) and Data. Plain JavaScript, no
framework, no dependencies, no build step, no `package.json`.

The four files are byte-identical to `../box_cli/box_cli/viewer/`, which other places copy from: box-cli's export
(`html.viewer_files()` in `../box_cli/box_cli/html.py`), the website (`../Website/souvenance/viewer`) and the app
(`../Souvenance/Packages/BoxesCore/Sources/BoxesCore/Resources/`, where `ROCrateTests` fails when the copies drift).
A change here has to land in `../box_cli/box_cli/viewer/` too, or the other way round; `diff -rq ../box_cli/box_cli/viewer . -x .git -x CLAUDE.md` shows drift.

## Commands

- Run: open `index.html` in a browser (works from `file://`) and drop a `.mem` on it. Boxes to try: `../box-fixtures/mem/`, `../box-examples/`.
- `?box=<url of a .mem>` only works over http(s): `python3 -m http.server` here, then `http://localhost:8000/?box=…`.
- Tests: there are none in this repo. The model's tests are `../box_cli/tests/viewer.test.js`, which loads
  `../box_cli/box_cli/viewer/model.js` (not this copy) against `../box-fixtures`: `cd ../box_cli && node --test tests/`.
  One test: `node --test --test-name-pattern='<name>' tests/`.

## Architecture

Two scripts, loaded in order by plain `<script>` tags, each an IIFE:

- `model.js` → `window.SouvModel` (or `module.exports` under Node). No DOM, so Node can test it. Holds the zip reader
  (`unzip`, with the size limits of `../box-fixtures/Format.md` §10), the `Box` class (items from `*.meta.json`
  sidecars, `relations.jsonl`, `relation-labels.json`, the class lineage, `path`, `table`), and the Markdown, RTF,
  CSV and ICS readers. It reads a Box the way `../box_cli/box_cli/box.py` does; `Format.md` is the spec.
- `viewer.js` — all DOM. One `state` object, a hash router (`#records/<id>`, `#connect/list|graph`, `#data/<class>`),
  and `render()` rebuilds the whole page from `state` on every change. `h()` and `s()` create HTML and SVG elements.

A Box reaches the viewer through a *source* (`{name, names, read(path), url(path)}`), of which there are two:
`embeddedSource(window.SOUV_BOX)` when an export put `ro-crate-preview_files/box.js` beside the page, and `zipSource`
for a dropped, chosen or fetched `.mem`. `standalone` in `viewer.js` says which one it is.

## Rules the code depends on

- A Box is untrusted input. The readers return plain trees (`{t, a, c}` or a string) that `build()` turns into
  elements and text nodes. Never `innerHTML` with text from a Box; links go through `M.link` (http, https, mailto only).
- No ES modules and no `fetch` of files beside the page: neither works from `file://`.
- The CSP in `index.html` is `default-src 'none'`: no inline scripts or `<style>`, no external hosts. Styles set from
  script (`e.style.…`) are fine.
- Every CSS class is under `.sv` / `sv-`, because the files are also embedded in the website and in exports.
- Ids are compared upper-cased: pass them through `uid()`.
