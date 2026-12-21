# Box viewer

Open a [Souvenance](https://sunshine-it.eu/souvenance/) Box (`.mem`) in the browser: its records, how they relate
(Connect, as a graph or a list) and its data. Plain JavaScript: no framework, no dependencies, no build step.
Cite as: Bas Meijer, *box-viewer*, Zenodo, [doi:10.5281/zenodo.25502918](https://doi.org/10.5281/zenodo.25502918) (all versions).

Open `index.html` and drop a `.mem` on it; `file://` works. Over http, `?box=<url of a .mem>` opens that Box. A Box on
another site has to be on https, and that site has to allow it (`Access-Control-Allow-Origin`). The Box
is read in the page and is not uploaded. Boxes to try: [box-examples](https://github.com/souvenance-org/box-examples).

The same four files are in [box_cli](https://github.com/souvenance-org/box_cli) (`box_cli/viewer/`), which puts the
viewer into every export; a change has to land in both.

More for developers: <https://sunshine-it.eu/souvenance/developers/>
