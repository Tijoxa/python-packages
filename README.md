# Tijoxa Python Packages

A [Simple Repository API](https://packaging.python.org/en/latest/specifications/simple-repository-api/) index hosted on GitHub Pages. The index serves HTML and links to wheels on GitHub Releases.

## Use with uv

Add the index and the package sources you need to your `pyproject.toml`.

```toml
[[tool.uv.index]]
name = "tijoxa"
url = "https://tijoxa.github.io/python-packages/simple/"
explicit = true

[tool.uv.sources]
denki-client = { index = "tijoxa" }
snowpark-rs = { index = "tijoxa" }
snowpark-rs-session = { index = "tijoxa" }
polars-cactus = { index = "tijoxa" }
polars-smart-cache = { index = "tijoxa" }
mosecapy = { index = "tijoxa" }
tui = { index = "tijoxa" }
```

To install `snowpark-rs[session]`, include both Snowpark source entries and list `snowpark-rs-session` as a direct dependency in `project.dependencies`. This lets uv apply its source entry when resolving the extra from the explicit index.

Polars SmartCache ships a pure Python wheel for Python 3.13 or newer. Snowpark builds wheels for Windows and Linux x86-64 and for Apple Silicon macOS. Denki Client builds wheels for Windows and Linux x86-64 and for Intel and Apple Silicon macOS. Denki Client requires CPython 3.12 or newer. Snowpark and Polars Cactus require CPython 3.13 or newer. Polars Cactus is available here for Windows x86-64. Mosecapy is a pure Python wheel that requires Python 3.9. Use a separate project or environment for Mosecapy.

## Publish a wheel

Polars SmartCache and Denki Client wheels are published by the manual **Release Python wheels** workflows in [Tijoxa/polars-smart-cache](https://github.com/Tijoxa/polars-smart-cache/releases) and [Tijoxa/denki-client](https://github.com/Tijoxa/denki-client/releases). The Polars SmartCache repository also hosts historical releases for `snowpark-rs` and `snowpark-rs-session`, which keep their own pages in the Simple index. This repository refreshes the index from the public releases hourly. Run the **Publish package index** workflow to refresh it on demand.

Tui publishes CPython 3.14 wheels through its manual **Release Python wheels** workflow. Its public release assets are hosted in this repository, and the same index refresh adds them to the Simple API.

For other packages, follow these steps.

1. Build a distribution wheel with `uv build --wheel` in the package's source repository.
2. Upload the wheel to a public GitHub Release.
3. Add a link to `simple/<normalized-package-name>/index.html` with the filename as link text, a `#sha256=` fragment with the wheel's hash, and an HTML-escaped `data-requires-python` attribute matching its metadata. Keep existing links for older wheels. For a new package, also add it to `simple/index.html`.
4. Push the index update to `main` to trigger GitHub Pages deployment.
