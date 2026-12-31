# Change Log

## 2026-12-21

* **Changed**: `website/site.toml` redirects only the old main page `/about` now; the `/elements` redirect named here is gone, and `schema/*` maps to itself.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `fix_sbe.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Prose**: reworded 13 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: Knowledge sources map, with the bundle's other first concepts, derived from the repository by a bootstrap pass.
* **Initialization**: Scaffolded the LOKF bundle for fix-sbe. Real concepts to follow.
