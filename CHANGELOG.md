# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.16.0] - 2026-05-29
### Added
- Configured a workspace-level snippets file at `.vscode/latex.code-snippets` with customizable shortcuts for TikZ includes (`tkinc`), TikZ file containers (`tkfile`), C++ Listings saveboxes (`cppbox`) with `$TM_SELECTED_TEXT` selection support, and TikZ function blocks (`tkfunc`).
- Created `include/sub_hpp.tex` declaring listings saveboxes for the `sub.hpp` preprocessor guards and function declaration.
- Created `include/sub_hpp_tex.tex` rendering the `sub.hpp` file container with two preprocessor blocks, a function block, and an end-guard block.
- Created `include/sub_hpp_edges.tex` drawing preprocessor and function flow arrows within `sub.hpp`.

### Changed
- Replaced the folder label tab `includes` in `include/include_folder.tex` with `include` to match the subdirectory name.
- Updated `include/include_folder.tex` to dynamically fit both `add_hpp_file` and `sub_hpp_file` side-by-side using the `fit` list.
- Included `include/sub_hpp.tex` and `include/sub_hpp_tex.tex` inside the main tikzpicture in `codeDrawn.tex`.

## [0.15.0] - 2026-05-29
### Added
- Created a custom LaTeX command `\drawFileOutline` inside `cpp_styles.tex` to encapsulate the drawing commands for file/document outline shapes with dog-ear corners.

### Changed
- Refactored `add_cpp_tex.tex`, `add_hpp_tex.tex`, `main_cpp_tex.tex`, `example_cpp_tex.tex`, and `example2_cpp_tex.tex` to use `\drawFileOutline` instead of repeating duplicate shape-drawing and corner-folding code, reducing 5 multi-line outline drawing codeblocks to clean, single-line calls.

## [0.14.0] - 2026-05-29
### Added
- Created a custom LaTeX command `\drawIncludeBlock` inside `cpp_styles.tex` to encapsulate the drawing commands for preprocessor `#include` shapes.

### Changed
- Refactored `add_cpp_tex.tex`, `add_hpp_tex.tex`, `example_cpp_tex.tex`, and `example2_cpp_tex.tex` to use `\drawIncludeBlock` instead of repeating duplicate shape-drawing and corner-folding code, reducing 14 separate 6-line codeblocks to concise single-line calls.

## [0.13.0] - 2026-05-29
### Added
- Defined `include_folder_top` and `src_folder_top` directly in `codeDrawn.tex` to simplify path structures and decouple coordinate definitions from sub-file inputs.

### Fixed
- Fixed LaTeX savebox naming syntax in `src/add_cpp.tex` and `src/add_cpp_tex.tex` by switching from snake_case (`\add_cppInclude`, `\add_cppFuncDef`, etc.) to camelCase (`\addCppInclude`, `\addCppFuncDef`, etc.), resolving syntax and compilation errors.
- Fixed TikZ layout displacement in `includes`, `src`, and main `codeDrawn` folders by removing `at` positioning overrides from the `fit` nodes, allowing container outlines to align perfectly with their contents.
- Fixed shape offset alignment in `main.cpp`, `example.cpp`, and `example2.cpp` by positioning their innermost contents directly at their top coordinates, and letting the file boxes center themselves using pure `fit` constraints.
- Resolved TikZ circular dependency issues by rearranging input and coordinate execution order inside `codeDrawn.tex`, placing the outermost `codeDrawn_folder` at the very end of the file/folder node definition.
- Fixed mismatched node names and snake_case references across all packages and sub-files (e.g. `add_hpp_file` instead of `addHppFile`, and `addCpp_` edge shapes in `src/add_cpp_edges.tex` to `add_cpp_` shapes).

## [0.12.3] - 2026-05-29
### Changed
- Moved C++ function files for `add` (`add_cpp.tex`, `add_cpp_tex.tex`, and `add_cpp_edges.tex`) into the `src/` subdirectory.
- Moved C++ header files for `add` (`add_hpp.tex`, `add_hpp_tex.tex`, and `add_hpp_edges.tex`) into the `include/` subdirectory.
- Updated path references in `codeDrawn.tex` to point to the new subdirectories.

## [0.12.2] - 2026-05-29
### Added
- Created `example_cpp_tex.tex`, `example2_cpp_tex.tex`, and `main_cpp_tex.tex` containing the TikZ drawing structure and layout definitions for the `example.cpp`, `example2.cpp`, and `main.cpp` file containers respectively.
- Created `example_cpp_edges.tex`, `example2_cpp_edges.tex`, and `main_cpp_edges.tex` containing the control and file flow arrows for the respective files.

### Changed
- Refactored `codeDrawn.tex` by extracting the inline TikZ drawing code and flow arrows for `example.cpp`, `example2.cpp`, and `main.cpp` into separate modular sub-files.

## [0.12.1] - 2026-05-29
### Added
- Created `add_cpp_tex.tex` containing the TikZ drawing structure and layout definitions for the `src` folder and `add.cpp` file container.
- Created `add_hpp_tex.tex` containing the TikZ drawing structure and layout definitions for the `includes` folder and `add.hpp` file container.
- Created `add_cpp_edges.tex` containing the control and file flow arrows for `add.cpp`.
- Created `add_hpp_edges.tex` containing the control and file flow arrows for `add.hpp`.

### Changed
- Refactored `codeDrawn.tex` by extracting the TikZ drawing code and flow arrows for `add.cpp` and `add.hpp` into separate modular files (`add_cpp_tex.tex`, `add_hpp_tex.tex`, `add_cpp_edges.tex`, and `add_hpp_edges.tex`) to improve code organization and layering.

## [0.12.0] - 2026-05-29
### Added
- Created `add_hpp.tex` containing C++ header guards (`#ifndef`, `#define`, `#endif`) and function declaration for the sum of two integers (`add`).
- Created `add_cpp.tex` containing preprocessor inclusion (`#include "add.hpp"`) and function definition for the `add` function returning the sum of its two parameters.
- Designed structured representations of `add.hpp` and `add.cpp` inside `includes` and `src` subfolders inside the `codeDrawn` UML package diagram.
- Formatted preprocessor statements inside `style_includeBox` shapes (document icon styling), function definition inside `style_functionBlock` (rounded rectangle), and return statement inside `style_returnBlock` (capsule shape).
- Connected the elements of both `add.hpp` and `add.cpp` with dashed double file-level execution flow arrows (`inFileFlowArrow`) and solid control flow arrows (`style_arrow`) to represent correct code flow.
- Spaced the stacked folders vertically with a `24.0cm` top offset from `example.cpp` to prevent any layout overlaps.

## [0.11.1] - 2026-05-29
### Changed
- Extracted inline styling for the main folder container body and tab label into central reusable styles (`style_folderBody` and `style_folderTab`) in `cpp_styles.tex` to improve code maintainability and separation of concerns.

## [0.11.0] - 2026-05-29
### Added
- Added the `arrows.meta` library to the TikZ library list in `codeDrawn.tex`.
- Defined `style_arrow` in `cpp_styles.tex` as a thick, solid blue arrow (`draw=blue!80!black, -{Stealth[scale=1.2]}, thick`) for control flow between function statement blocks.
- Defined `inFileFlowArrow` in `cpp_styles.tex` as a thick, dashed purple arrow (`draw=purple!80!black, -{Stealth[scale=1.2]}, dashed, thick`) for file-level execution flow.
- Added control flow arrows connecting the statements within the main function (`mainDecl` -> `coutHelloBlock` -> `coutExplainBlock` -> `returnStmtBlock` -> `closeBrace`) in both `example.cpp` and `example2.cpp`.
- Added file-level execution flow arrows connecting the `#include` blocks sequentially and pointing to the top of the main function container block (`headerInclude1` -> `headerInclude2` -> `headerInclude3` -> `headerInclude4` -> `headerInclude5` -> `functionContent`) in both `example.cpp` and `example2.cpp`.
- Increased vertical spacing between all adjacent blocks in `example.cpp` and `example2.cpp` to a minimum of `45pt` (and `65pt` between include headers and function blocks) for a cleaner, balanced layout.

## [0.10.1] - 2026-05-29
### Fixed
- Vertically aligned include headers (eliminating the "stairs" diagonal layout) and positioned each relative to the previous raw include statement's `south` anchor with a `yshift=-26pt` offset to ensure consistent vertical gaps.
- Centered all function block statements horizontally and expanded the horizontal fit of the function blocks by defining helper coordinates with `90pt` offsets from the wide `std::cout` statement's `west`/`east` anchors, keeping the sloped parallelograms fully contained.
- Realigned layout positions inside `example.cpp` and `example2.cpp` to introduce clean vertical margins (`yshift=-22pt`) between all statement shape blocks.
- Shifted the file containers horizontally by `12.0cm` relative offsets and simplified file box fitting to completely eliminate overlaps between expanding files.
- Increased listing line number text sizes to \footnotesize globally for improved readability.

## [0.10.0] - 2026-05-29
### Added
- Expanded the layer stack in `codeDrawn.tex` with 10 additional custom drawing layers (`level5` through `level14`).
- Defined `style_coutBlock` in `cpp_styles.tex` to render preprocessor/standard output nodes as parallelograms.
- Defined `style_returnBlock` in `cpp_styles.tex` to render the function's return statements as capsule shapes (terminator notation).
- Defined preprocessor include styles (`style_includeBox`, `style_includeShape`, `style_includeCorner`) in `cpp_styles.tex` to render imports as miniature document page icons.

### Changed
- Wrapped preprocessor include statements in a `level3`/`level4` layer hierarchy and fit them with miniature document shapes in both `example.cpp` and `example2.cpp`.
- Wrapped `cout` output and `return` statements inside a `level5`/`level6` layer hierarchy, fitting them with their respective parallelogram and capsule shape containers.
- Realigned layout positions inside `example.cpp` and `example2.cpp` to anchor nodes relative to the bounds of the preceding shape containers.
- Refactored all node names in `example.cpp` and `example2.cpp` to use unique file-specific prefixes (`ex_` and `ex2_`), resolving coordinate conflicts and overlapping file containers.
- Increased listing line number text sizes from `\tiny` to `\scriptsize` globally.

## [0.9.0] - 2026-05-29
### Added
- Created `cpp_styles.tex` to define central, reusable TikZ styles for function blocks and document shapes.
- Introduced `style_functionBlock` for custom rounded rectangle styles with independent horizontal (`inner xsep`) and vertical (`inner ysep`) padding.
- Introduced `style_fileBox`, `style_fileShape`, `style_fileCorner`, and `style_fileLabel` to modularize file/document icons.

### Changed
- Moved C++ main function code block nodes (`mainDecl` through `closeBrace`) from layer `level2` to layer `level3` in both `example.cpp` and `example2.cpp` for improved visual layering control.
- Refactored `codeDrawn.tex` to import `cpp_styles.tex` and apply the modular style definitions across `main.cpp`, `example.cpp`, and `example2.cpp`, eliminating duplicated drawing configurations.

## [0.8.3] - 2026-05-29
### Added
- Enabled line numbering in code listings globally (`numbers=left`) with continuous sequence line numbers within each file (`firstnumber=last`).
- Split the include savebox into five separate saveboxes (`\headerIncludeBoxOne` to `\headerIncludeBoxFive`) with `firstnumber=1` set on the first include box to start and continue numbering correctly.

## [0.8.2] - 2026-05-29
### Added
- Added `example_cpp.tex` containing C++ code block saveboxes.
- Enabled listings syntax highlighting with colors for C++ keywords, comments, strings, and preprocessor directives.
- Added `showstringspaces=false` and `linewidth=\linewidth` to listings settings.
- Added a listings hook to restore normal hyphenation penalties inside code blocks, resolving a conflict with the `hyphenat[none]` package option.

### Changed
- Split the single `\functionMainBox` savebox into five separate saveboxes (`\mainDeclarationBox`, `\coutHelloBox`, `\coutExplainBox`, `\returnBox`, `\closeBraceBox`).
- Left-aligned the C++ code blocks inside the file shape outlines using absolute anchor positioning instead of center-aligning.
- Wrapped the long explanation string box in a `14cm` minipage to enforce correct word wrapping.

## [0.8.1] - 2026-05-29
### Changed
- Nested the inner `level2` content scopes inside their respective outer `level1` file outline scopes to improve code organization.

## [0.8.0] - 2026-05-29
### Added
- Added support for a third nested file `example2.cpp` (`B3`) positioned to the right of `example.cpp` (`B2`).
- Configured folder `A` to dynamically fit all three nested files (`B`, `B2`, `B3`).

### Changed
- Restored custom file/document shape (orange fill with folded corner) for `example.cpp` (`B2`) and applied it to `example2.cpp` (`B3`).
- Refactored positioning of nested contents using relative anchor-based positioning (`at={([xshift=1.8cm, yshift=-25pt]X.north east)}`) to resolve a layout circular dependency and ensure side-by-side alignment.

## [0.7.0] - 2026-05-25
### Changed
- Replaced node `B2`'s custom file/document shape with a standard UML activity diagram action block representation (rounded rectangle styled with blue borders and light blue fill).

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
