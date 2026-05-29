# Release Notes

## Release v0.16.0 (2026-05-29)

### Highlights
- **Workspace-Level Editor Snippets**: Added a customized code snippets configuration file containing macros for include blocks (`tkinc`), file container boxes (`tkfile`), C++ Listings saveboxes (`cppbox` with selection wrapping), and TikZ function blocks (`tkfunc`) to standardise and accelerate diagramming.
- **Created sub.hpp Diagram Structure**: Integrated a brand new `sub.hpp` diagram component into the `include` folder, creating separate files for the listings data, layout container, and flow connections.
- **Side-by-Side Header Layout**: Configured the headers `add.hpp` and `sub.hpp` to render side-by-side (using a horizontal offset) and dynamically expanded the `include` folder to wrap them both.

---

## Release v0.15.0 (2026-05-29)

### Highlights
- **Centralized File Outline Macro**: Created a custom reusable LaTeX macro `\drawFileOutline` to encapsulate the drawing commands for file/document outline shapes with dog-ear corners.
- **Widespread Code Deduplication**: Replaced 5 instances of duplicate multi-line TikZ drawing code blocks (representing file outlines) with clean, single-line macro calls across all C++ diagram nodes.

---

## Release v0.14.0 (2026-05-29)

### Highlights
- **Centralized Include Block Macro**: Defined a custom reusable LaTeX macro `\drawIncludeBlock` to draw document shapes with dog-ear corner folds for preprocessor headers.
- **Widespread Code Deduplication**: Replaced 14 instances of duplicate 6-line TikZ drawing code blocks inside the C++ package drawings with clean, single-line macro calls, significantly reducing file sizes and improving maintainability.

---

## Release v0.13.0 (2026-05-29)

### Highlights
- **LaTeX Savebox Naming Syntax Fix**: Corrected savebox naming in `src/add_cpp.tex` to use camelCase (`\addCppInclude`, etc.) instead of snake_case with underscores, making them valid control sequences and resolving compiler errors.
- **Separated Fit & At Constraints**: Resolved a critical layout issue where folder boundaries and file containers were shifted away from their inner contents. Removed the conflicting `at` coordinates on `fit` nodes, allowing containers to wrap contents symmetrically.
- **Strict Compilation Execution Flow**: Rearranged the drawing structure in `codeDrawn.tex` to process coordinates and child nodes in a logical dependency-first order. Moved the outer `codeDrawn_folder` to the end of the drawing sequence so all its elements exist in memory.
- **Standardized Node Naming Conventions**: Harmonized shape naming and relative positioning references across all sub-files using a consistent snake_case schema (e.g. `add_hpp_file` instead of `addHppFile`, and `add_cpp_` edge markers).
- **Self-Centering File Layouts**: Restored proper horizontal centering inside `main.cpp`, `example.cpp`, and `example2.cpp` by placing their innermost elements directly on the coordinate stack, rather than applying coordinate overrides on the outer file box outlines.

---

## Release v0.12.3 (2026-05-29)

### Highlights
- **Subdirectory Restructuring**: Reorganized the repository layout by moving `add_cpp` files to the `src/` directory and `add_hpp` files to the `include/` directory. Path references in `codeDrawn.tex` have been updated accordingly.

---

## Release v0.12.2 (2026-05-29)

### Highlights
- **C++ Files Modular Segregation**: Extracted drawing layout and control flow edges for `example.cpp`, `example2.cpp`, and `main.cpp` into dedicated sub-files (`_tex.tex` and `_edges.tex` respectively) to finalize modularization of the codeDrawn package files.

---

## Release v0.12.1 (2026-05-29)

### Highlights
- **Modular Drawing Extraction**: Extracted the folder/file structural drawings into `add_cpp_tex.tex` and `add_hpp_tex.tex`, and separated the flow connections/edges into `add_cpp_edges.tex` and `add_hpp_edges.tex` to make the main diagram file more readable, maintainable, and to resolve layering issues.

---

## Release v0.12.0 (2026-05-29)

### Highlights
- **C++ Add Function Files**: Created `add_hpp.tex` and `add_cpp.tex` containing C++ function declaration and definition for summing two integers, complete with header guards and inclusions.
- **Structured Subfolders Representation**: Placed `add.hpp` inside an `includes` subfolder and `add.cpp` inside a `src` subfolder within the main `codeDrawn` package.
- **Layered Code Shapes**: Formatted preprocessor guards and inclusions inside miniature document shapes, the function definition inside a rounded function block, and the return statement inside a capsule terminator shape.
- **Code Flow Arrow Visuals**: Linked header guards, declarations, inclusions, and function statements with dashed file-level execution flow and solid inner function control flow arrows.
- **Overlap Prevention Spacing**: Configured a `24.0cm` top offset from `example.cpp` to stack folders vertically without any coordinate overlaps or rendering collisions.

---

## Release v0.11.1 (2026-05-29)

### Highlights
- **Folder Icon Style Extraction**: Extracted inline styling for the main folder container body and top-left tab label into central reusable styles (`style_folderBody` and `style_folderTab`) in `cpp_styles.tex`, completing modular styling for all major components.

---

## Release v0.11.0 (2026-05-29)

### Highlights
- **Control Flow Arrows**: Placed thick, solid blue arrows with Stealth tips to connect sequential execution steps (`main` declaration -> `cout` outputs -> `return` statement -> closing brace) inside the function block of both `example.cpp` and `example2.cpp`.
- **File-Level Execution Flow Arrows**: Added a new style `inFileFlowArrow` to connect file sections (sequential preprocessor `#include` directives down to the main function container). These are styled as dashed, purple arrows to clearly differentiate preprocessor execution/import flow from inner function control flow.
- **Spacious Flowchart Spacing**: Standardized the vertical spacing between all adjacent blocks in `example.cpp` and `example2.cpp` to a minimum of `45pt` (with a distinct `65pt` separation between include headers and function blocks) to give the arrows breathing room and optimize visual balance.
- **Arrows.meta TikZ Library Integration**: Imported the modern `arrows.meta` TikZ library to render crisp, customizable Stealth arrow tips.

---

## Release v0.10.1 (2026-05-29)

### Highlights
- **Center-Aligned Flowchart Layout**: Centered all function block statements (declaration, output blocks, return statement, and closing brace) horizontally to create a symmetric flowchart design.
- **Strict Container Boundary Containment**: Reconfigured function blocks to fit the exact `north west` and `south east` corner anchors of the statement shapes (using helper coordinates with `90pt` offsets on the wide `cout` statement), ensuring no shape outlines (like the wide preprocessor parallelogram) extend outside the function container boundaries.
- **Vertical Include Spacing**: Stacked include headers vertically (eliminating the diagonal "stairs" effect) and positioned them relative to the previous include block's `south` anchor with `yshift=-26pt` to maintain clean vertical margins.
- **Eliminated File Container Overlaps**: Resolved container overlap by increasing relative horizontal offsets to `12.0cm` and fitting the file shape boundaries directly to the outer anchors of the contents.
- **Increased Shape Margins**: Set clean vertical gaps (`yshift=-22pt`) between statement blocks to prevent them from touching or overlapping.
- **Readability Font Sizing**: Boosted global code listing line numbers font size to `\footnotesize` for improved visual hierarchy.

---

## Release v0.10.0 (2026-05-29)

### Highlights
- **10 Additional Background Layers**: Expanded the layer stack with layers `level5` through `level14` in `codeDrawn.tex` to allow complex layering and multi-tier background shapes.
- **Output Parallelogram Nodes**: Introduced `style_coutBlock` (using the `trapezium` shape) to display standard output (`std::cout`) statements as parallelograms.
- **Capsule Terminator Nodes**: Introduced `style_returnBlock` (using the `rounded rectangle` shape) to represent `return` statement termination elements as capsule/stadium shapes.
- **Miniature Document Imports**: Introduced `style_includeBox`/`style_includeShape` to render `#include` preprocessor header statements inside small document-style boxes with page-folded corners.
- **Multi-Level Nesting**: Rendered include, output, and return blocks on higher overlay layers (`level3`/`level4` and `level5`/`level6`) with automatic vertical positioning to prevent overlapping.

---

## Release v0.9.0 (2026-05-29)

### Highlights
- **Centralized Style Sheet**: Created a dedicated `cpp_styles.tex` file to define and maintain all TikZ style configurations separately from the main drawing code.
- **Independent Padding Control**: Reconfigured the function block using `style_functionBlock` with independent horizontal (`inner xsep=15pt`) and vertical (`inner ysep=8pt`) separation to improve text margins.
- **Modular File Icon Styling**: Extracted file layout settings into reusable styles (`style_fileBox`, `style_fileShape`, `style_fileCorner`, and `style_fileLabel`) applied globally across all drawing scopes.
- **Improved Visual Layering**: Shifted C++ main function nodes from `level2` to `level3` layer inside both `example.cpp` and `example2.cpp` file blocks, allowing finer vertical stacking depth control in the package diagram.

---

## Release v0.8.3 (2026-05-29)

### Highlights
- **Sequential Line Numbering**: Added line numbers to all code listings inside the document nodes. Configured the numbering globally (`numbers=left`) to flow as a continuous sequence within each file.
- **Header Include Box Division**: Split the reusable `#include` box into five individual saveboxes (`\headerIncludeBoxOne` to `\headerIncludeBoxFive`) with an explicit reset (`firstnumber=1`) on the first box to kick off and continue the line numbers correctly from 1 to 20.

---

## Release v0.8.2 (2026-05-29)

### Highlights
- **Granular Savebox Splitting**: Split the single monolithic C++ main function box into five granular saveboxes to allow fine-grained layout control and absolute alignment of code lines.
- **Syntax Highlighting**: Activated C++ syntax coloring in listings for keywords, comments, strings, and preprocessor directives.
- **Improved Code Wrapping & Spacing**: Enabled auto-wrapping for long string literals using a `14cm` minipage and fixed a line-breaking conflict caused by the `hyphenat[none]` package. Disabled visible string space placeholders (`␣`).
- **Left-aligned Code Layout**: Realigned individual code lines to anchor to the left margin of the file containers instead of center-aligning.

---

## Release v0.8.1 (2026-05-29)

### Highlights
- **Grouped Scope Nesting**: Nested the inner `level2` contents scope inside the outer `level1` file scope for both `example.cpp` and `example2.cpp` to keep file components logically grouped.

---

## Release v0.8.0 (2026-05-29)

### Highlights
- **Relative Anchor Positioning**: Avoided manual shifts and circular layout dependencies by anchoring the nested content directly to the parent folder's top-right (`north east`) offset. This ensures perfect side-by-side alignment of file boxes.
- **Horizontal Scaling with Three Files**: Added a third nested document `example2.cpp` (`B3`) to demonstrate clean horizontal layout scaling. 
- **Restored Custom File Shape**: Standardized `example.cpp` (`B2`) and `example2.cpp` (`B3`) to use the custom orange dog-ear document shape.
- **Dynamic Bounding Box**: Configured folder `A` to automatically envelop all three files (`B`, `B2`, and `B3`) using `fit=(B) (B2) (B3)`.

---

## Release v0.7.0 (2026-05-25)

### Highlights
- **UML Activity Diagram Action Block**: Converted the `B2` shape (`example.cpp`) into a standard rounded rectangle action block (blue fill and border).

---

## Release v0.6.0 (2026-05-25)

### Highlights
- **Multi-file Nesting**: Added support for drawing multiple separate files (`main.cpp` and `example.cpp`) side-by-side.
- **Dynamic Folder Fitting**: Scaled the outer `codeDrawn` folder layout using `fit=(B) (B2)` to envelope all containing files dynamically.

---

## Release v0.5.0 (2026-05-25)

### Highlights
- **Draw.io File / Document Shape**: Redesigned node `B` to resemble a standard Draw.io document shape with a 3D folded corner.
- **Top-left Label with Word-wrapping**: Placed the file label inside the top-left margin of the box and configured line wrapping (`text width=2.6cm`, `align=left`) to prevent overflow across the folded corner.

---

## Release v0.4.0 (2026-05-25)

### Highlights
- **UML Package / Folder representation**: Replaced the circular shape for node `A` with a custom-built, two-part folder structure (fitting main container + top-left label tab) commonly used in UML/Draw.io package diagrams.
- **Word-wrapped Folder Labels**: Enabled auto-wrapping at word boundaries on folder labels using `text width`, `align=left`, and the `hyphenat` package to globally disable hyphenation, ensuring long text wraps nicely without hyphenation or mid-word breaks.

---

## Release v0.3.0 (2026-05-25)

### Highlights
- **Reversed Layer Numbering**: Standardized the layer stack hierarchy so that `level0` is the bottom-most layer (deepest background) and higher numbers correspond to frontmost layers.
- **Improved Code Consistency**: Realigned node rendering scopes to map correctly to this reversed hierarchy.

---

## Release v0.2.0 (2026-05-25)

### Highlights
- **Multi-layer Nested Fit Support**: Solved a core TikZ ordering limitation when nesting fitting nodes. By creating a custom layer stack (`level5`, `level4`, `level3`, `level2`, `level1`, `main`), nodes can be successfully fit to child nodes and rendered in the correct back-to-front visual order.
- **Generic `on layer` scope helper**: Introduced a custom TikZ style `on layer` that simplifies scope targeting and keeps code clean of verbose raw `pgfonlayer` blocks.

### Details
- Declared custom drawing layers in `codeDrawn.tex`.
- Replaced manual `\begin{pgfonlayer}` markup with clean scope style.
- Created a 5-layer nested fit structure demonstrating depth scaling.

---

## Release v0.1.0 (2026-05-25)

### Highlights
- Initial project setup with a basic TikZ structure containing standard nodes.
