# bot-sdk-docs

User documentation of the SDK, published as the project site on GitHub Pages
(<https://fherbreteau.github.io/bot-sdk-parent/>) by the [`pages.yml`](../.github/workflows/pages.yml) workflow.

- `mkdocs.yml`, `docs/`: the [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) site.
- `requirements.in`: the direct dependency (`mkdocs-material`, same version as the sibling projects).
- `requirements.txt`: the locked dependencies with hashes, generated from `requirements.in` with `pip-compile --allow-unsafe --generate-hashes`. Dependabot keeps it up to date.

This directory is **not a Maven module** and is not published to Maven Central.

## Writing pages

- **Status**: a page or section describing behavior that is not implemented yet starts with a "Planned" admonition naming the change that delivers it:

  ```markdown
  !!! warning "Planned"
      Delivered by `add-appservice-bot-foundation` — see the [roadmap](roadmap.md).
  ```

  The change that implements the behavior removes it.
- **Examples**: include real, compiled files instead of writing code inline, so the examples cannot drift from the code:

  ```markdown
  --8<-- "bot-sdk-sample/src/main/resources/application.yml"
  ```

  Paths are resolved from `bot-sdk-docs/`, then from the repository root. A missing file fails the strict build.
- **Guide pages**: add new pages under `docs/guide/` and list them in the `nav` of `mkdocs.yml`.

## Building the site locally

```bash
cd bot-sdk-docs
python3 -m venv .venv && . .venv/bin/activate
python3 -m pip install -r requirements.txt
mkdocs serve            # live preview on http://127.0.0.1:8000
mkdocs build --strict   # what the CI runs: fails on broken links and missing snippets
```
