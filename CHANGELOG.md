# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.0] - 2026-05-25
### Added
- Added support for multiple files nested side-by-side (`main.cpp` and `example.cpp`) inside the main `codeDrawn` folder.
- Configured folder `A` to dynamically fit both nested files using `fit=(B) (B2)`.

## [0.5.0] - 2026-05-25
### Changed
- Replaced node `B`'s rectangular layout with a custom Draw.io-style file/document shape featuring a 3D folded corner (dog-ear).
- Positioned the file label `B` inside the top-left of the document layer with a `text width` of `2.6cm` and `align=left` to wrap long names cleanly.

## [0.4.0] - 2026-05-25
### Changed
- Converted node `A` from a standard circle to a custom UML package / folder shape (main fitting body + top-left tab).
- Added `text width` and `align=left` styling combined with the `hyphenat` package (with `[none]` option) to disable hyphenation globally and wrap folder tab labels strictly at word boundaries.


## [0.3.0] - 2026-05-25
### Changed
- Reversed the layer numbering system so `level0` is the bottom-most (deepest) and `level4` / `main` are the top-most (frontmost).

## [0.2.0] - 2026-05-25
### Added
- Multi-layer nested background rendering support using a custom TikZ layer stack.
- Generic `on layer` style helper to cleanly switch layers in TikZ scopes.
- 5-layer nesting (`A` -> `B` -> `C` -> `D` -> `E`) demonstration in `codeDrawn.tex`.

## [0.1.0] - 2026-05-25
### Added
- Initial project commit with a basic TikZ diagram structure.
