# Cinnabar

Cinnabar is a customized fork of [Skia](https://github.com/google/skia), maintained under the SharkRift organization.

## What this is

Skia is a mature 2D graphics engine. Cinnabar does not rewrite it. Instead, we customize it at the extension seams Skia already exposes, with the goal of providing a rendering kernel for a new web language.

- **Upstream:** `google/skia`, BSD-3-Clause. `LICENSE` and `AUTHORS` are preserved verbatim.
- **Baseline:** the upstream commit at the time of the shallow clone is recorded below.
- **Home:** SharkRift organization. SharkRift is a for-profit organization, and Cinnabar is released as open source under the upstream BSD-3-Clause license.

## Customization direction

Skia is layered by design. Our changes land on the seams it deliberately exposes, not on its core:

1. **Text stack** — `modules/skshaper`, `modules/skparagraph`, and the `SkFontMgr` / `SkScalerContext` seam. This is the deepest layer and the most valuable one to own; it is also where the new language's semantics will land.
2. **Effect layer** — the `SkFlattenable` family (`SkPathEffect` / `SkShader` / `SkImageFilter`, etc.) and its `Register(name, factory)` mechanism, used to register custom effects.
3. **Backend** — evaluate a custom backend (for example wgpu) beyond Ganesh / Graphite / raster.

The core `Canvas` / `Path` / `Paint` geometry and rasterization semantics stay stable.

## Principles

- Preserve upstream copyright and license; every change stays traceable in this repository's history.
- Prefer Skia's extension points over a divergence that can never be merged back.
- Every change must be built, run, and visually verified.

## Upstream baseline

- Upstream: https://github.com/google/skia
- Branch: `main`
- Starting commit: `fe4aaabb3deae04881f91bbd0141f91537411ee1`
