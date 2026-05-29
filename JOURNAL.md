# Project Journal

## 2026-05-29 (Friday)

### Entries

#### 22:30 - Release v0.16.0: Adding sub.hpp Diagram and Workspace Snippets
* **Workspace Snippets configuration**: Created `.vscode/latex.code-snippets` with custom prefix mappings to quickly generate TikZ include blocks (`tkinc`), file container boxes (`tkfile`), C++ Listings saveboxes (`cppbox`) with selected text wrapper (`$TM_SELECTED_TEXT`), and TikZ function blocks (`tkfunc`).
* **Created sub.hpp Layout and Edges**: Created `sub_hpp.tex` for C++ savebox declarations, `sub_hpp_tex.tex` for the diagram file container, and `sub_hpp_edges.tex` for file flow arrows inside `sub.hpp`.
* **Side-by-Side Header Layout**: Positioned `sub_hpp_file` to the east of `add_hpp_file` inside the `include` folder. Updated `include_folder.tex` to change the tab label to `include` and automatically fit both header files side-by-side.

#### 21:12 - Release v0.15.0: Reusable Macro-based File Outline Refactoring
* **Reusable File Outline Macro**: Defined a central reusable `\drawFileOutline` command in `cpp_styles.tex` to draw file document shapes with folded page corners.
* **Refactored File Outlines**: Refactored `add_cpp_tex.tex`, `add_hpp_tex.tex`, `main_cpp_tex.tex`, `example_cpp_tex.tex`, and `example2_cpp_tex.tex` to use the new macro, replacing 5 duplicated multi-line outline drawing code blocks with clean, single-line macro calls.

#### 21:05 - Release v0.14.0: Reusable Macro-based Include Block Refactoring
* **Reusable Include Macro**: Extracted repeated TikZ drawing logic for C++ include header document shapes into a centralized `\drawIncludeBlock` command in `cpp_styles.tex`.
* **Diagram Code De-duplication**: Refactored `add_cpp_tex.tex`, `add_hpp_tex.tex`, `example_cpp_tex.tex`, and `example2_cpp_tex.tex` to use the new macro, cleaning up 14 duplicated code blocks into single-line macro calls and making the drawing source files much more readable.

#### 20:30 - Release v0.13.0: TikZ Alignment, Positioning, and Syntax Fixes
* **Valid LaTeX Savebox Names**: Renamed C++ saveboxes in `src/add_cpp.tex` and their references from `\add_cppInclude`, `\add_cppFuncDef`, etc. to camelCase (`\addCppInclude`, `\addCppFuncDef`, etc.) because LaTeX command/macro names cannot contain underscores by default.
* **Separation of Fit and At keys**: Fixed layout displacement where folder and file nodes used both `fit` and `at (coordinate)`. Combining them forced the center of the bounding boxes to the top-anchored coordinate, shifting the outlines away from the contents (leaving empty space at the top and cutting off contents at the bottom). Resolved this by positioning the innermost contents at the coordinate and letting container nodes `fit` naturally.
* **Compilation Order & Coordinates**: Reordered inputs in `codeDrawn.tex` and defined top coordinates (`include_folder_top`, `src_folder_top`) in a strict top-down sequence to resolve circular coordinate/node dependencies. Moved the main background `codeDrawn_folder` fitting node to the end of the drawing to ensure all referenced shapes exist.
* **Unified Naming Conventions**: Standardized all package files to use snake_case for node names (e.g. `add_hpp_file` and `add_cpp_file`), updating all edge drawings in `src/add_cpp_edges.tex` to match.
* **Relative Content Anchoring**: Updated `example_cpp_tex.tex` and `example2_cpp_tex.tex` to position their first statements relative to `example_cpp_top` and `example2_cpp_top` coordinates respectively, removing manual file offsets and keeping content centered in the file shape.

#### 17:05 - Release v0.12.3: Subdirectory Restructuring
* **Subdirectory Restructuring**: Organized C++ package files into standard directory structure by moving `add_cpp` files to the `src/` directory and `add_hpp` files to the `include/` directory. Path references in `codeDrawn.tex` were updated to keep compilation working seamlessly.

#### 16:15 - Release v0.12.2: C++ Files Layout and Flow Separation
* **C++ Files Modular Segregation**: Extracted drawing layout and control flow edges for `example.cpp`, `example2.cpp`, and `main.cpp` into dedicated sub-files (`example_cpp_tex.tex`, `example_cpp_edges.tex`, `example2_cpp_tex.tex`, `example2_cpp_edges.tex`, `main_cpp_tex.tex`, and `main_cpp_edges.tex` respectively), finalizing the modularization of the package diagram files.

#### 16:05 - Release v0.12.1: Modular Drawing Extraction and Layer Separation
* **Modular Drawing Extraction**: Extracted the folder/file structural drawings into `add_cpp_tex.tex` and `add_hpp_tex.tex`, and separated the flow connections/edges into `add_cpp_edges.tex` and `add_hpp_edges.tex` to make the main diagram file more readable, maintainable, and to resolve layering issues.

#### 15:26 - Release v0.12.0: C++ Add Function Diagramming and Formatting
* **C++ Add Function Files**: Created `add_hpp.tex` (declaring `int add(int a, int b);` with header guards) and `add_cpp.tex` (defining the function definition returning `a + b` with header inclusion).
* **Inner Content Formatting**: Redesigned files inside the drawing to style preprocessor macros/inclusions inside `style_includeBox` shapes (document icons), wrap functions inside `style_functionBlock` boxes, and style return statements as capsules (`style_returnBlock`).
* **Visual Execution Flows**: Connected file components and statements with dashed double file-execution arrows (`inFileFlowArrow`) and solid control-flow arrows (`style_arrow`) to represent program control paths.
* **Vertical Layout Stack spacing**: Set a yshift starting offset of `24.0cm` above `example.cpp` to stack `includes` and `src` folders vertically with zero overlaps.

#### 14:56 - Release v0.11.1: Folder Style Extraction
* **Folder Icon Style Extraction**: Extracted inline styling for the main folder container body and top-left tab label into central reusable styles (`style_folderBody` and `style_folderTab`) in `cpp_styles.tex`, completing modular styling for all major components.

#### 14:00 - Release v0.11.0: Control Flow and File Flow Arrows
* **Control Flow Arrows**: Placed thick, solid blue arrows with Stealth tips connecting sequential execution steps (`main` declaration -> `cout` outputs -> `return` statement -> closing brace) inside the function block of both `example.cpp` and `example2.cpp`.
* **File-Level Execution Flow Arrows**: Added a new style `inFileFlowArrow` to connect file sections (sequential preprocessor `#include` directives down to the main function container). These are styled as dashed, purple arrows to clearly differentiate preprocessor execution/import flow from inner function control flow.
* **Spacious Flowchart Spacing**: Standardized the vertical spacing between all adjacent blocks in `example.cpp` and `example2.cpp` to a minimum of `45pt` (with a distinct `65pt` separation between include headers and function blocks) to give the arrows breathing room and optimize visual balance.
* **Arrows.meta TikZ Library Integration**: Imported the modern `arrows.meta` TikZ library to render crisp, customizable Stealth arrow tips.

#### 13:45 - Release v0.10.1: Centered Flowchart Layout, Overlap & Sizing Fixes
* **Centered Function Block**: Centered the main declaration, cout parallelograms, return capsule, and closing brace horizontally inside the function content box using vertical center (`north`/`south`) anchors.
* **Vertical Include Spacing**: Resolved the staircase stacking of `#include` blocks by vertically aligning their centers and positioning each subsequent block relative to the previous include block's `south` anchor with `yshift=-26pt`, ensuring consistent vertical margins.
* **Container Bounding Box Containment**: Fixed shape outlines (like the wide preprocessor output parallelogram) extending outside the function block boundaries by defining helper coordinates with a `90pt` horizontal offset (`ex_coutExplainLeft` and `ex_coutExplainRight`) and fitting `ex_functionContent` to them.
* **Eliminated File Overlap**: Shifted the horizontal relative position of file containers by `12.0cm` relative offsets to accommodate the wide content blocks and completely prevent overlaps.
* **Sized Shape Margins**: Set clean vertical spacing between statement blocks (`yshift=-22pt`).
* **Line Number Font Size**: Increased the global code listing line numbers font size to `\footnotesize`.

#### 13:25 - Release v0.10.0: Layered Statement Shapes (cout, return, includes)
* **Expanded Layers**: Added 10 more background layers (`level5` to `level14`) to the layer stack in `codeDrawn.tex`.
* **Output Parallelogram**: Defined and applied `style_coutBlock` (using the `trapezium` shape from `shapes.geometric`) to standard output statements on layers `level5`/`level6`.
* **Capsule Terminator**: Defined and applied `style_returnBlock` (using the `rounded rectangle` shape from `shapes.misc`) to return statements on layers `level5`/`level6`.
* **Miniature Document Imports**: Defined and applied include directive styles (`style_includeBox`, `style_includeShape`, `style_includeCorner`) to wrap include headers on layers `level3`/`level4`.

#### 13:05 - TikZ Styles Modularization & Separation
* **Separate Style Sheet**: Extracted styling options into a new standalone file `cpp_styles.tex` to maintain drawings clean and modular.
* **Function Block Style**: Defined `style_functionBlock` with independent padding control (`inner xsep=15pt` for horizontal and `inner ysep=8pt` for vertical space) to achieve clean margins around code lines.
* **Document Icon Styles**: Defined `style_fileBox`, `style_fileShape`, `style_fileCorner`, and `style_fileLabel` styles. Refactored all three file outline drawings (`main.cpp`, `example.cpp`, and `example2.cpp`) to inherit these centralized style sheets.

#### 12:40 - Layering Adjustment (main function to level 3)
Moved the main function code block nodes (`mainDecl` through `closeBrace`) from layer `level2` to layer `level3` in both `example.cpp` and `example2.cpp`. This adjusts the drawing depth of the C++ main function content nodes to sit on a higher layer.

#### 12:28 - Continuous Line Numbering in Files
* **Sequential Numbering**: Configured global listings settings to enable line numbers on the left (`numbers=left`, `numberstyle=\tiny\color{gray}`, `numbersep=5pt`, `firstnumber=last`).
* **Include Box Division**: Split the single `#include` savebox into five separate saveboxes (`\headerIncludeBoxOne` to `\headerIncludeBoxFive`). Set `firstnumber=1` on the first one to start the sequence at 1. Since subsequent boxes default to `firstnumber=last`, they automatically continue the numbering sequence (1 to 20) across all split code boxes.
* **TikZ Layout Update**: Updated `codeDrawn.tex` to render `headerIncludeBoxOne` to `Five` sequentially.

#### 12:05 - Granular Savebox Splitting & Listings Fixes
* **Savebox Splitting**: Split `\functionMainBox` into five separate saveboxes in `example_cpp.tex` to align `int main() {`, `std::cout` statements, `return 0;`, and `}` as individual layout elements in the diagram.
* **Layout Left-alignment**: Replaced the center-aligning `below=of` positioning for code blocks with left-aligned `anchor=north west, at={(prev.south west)}` offsets to ensure a clean, natural code look.
* **Line Wrapping & Visible Spaces**: Fixed a line-wrapping bug inside strings by setting `showstringspaces=false` and `linewidth=\linewidth`. Added a `PreSet` listings hook `\lst@AddToHook{PreSet}{\hyphenpenalty=50\exhyphenpenalty=50}` to reset the hyphenation block from the `hyphenat[none]` package inside code blocks.
* **Syntax Highlighting**: Configured color styling (`keywordstyle`, `commentstyle`, `stringstyle`, `directivestyle`) inside `\lstset` for C++ formatting.

#### 11:20 - nested scopes for file blocks
Reorganized the `codeDrawn.tex` TikZ tree structure. Nested the inner `level2` scope (which draws file code/contents) directly inside the outer `level1` scope (which defines the file boundary and outline shape). This cleanly scopes each file's drawing logic together as a single block in the LaTeX source.

#### 10:40 - Relative Positioning & Horizontal Scaling
Resolved a layout overlapping issue where nested contents for `example.cpp` were appearing too low and overlapping with `main.cpp`.
* **Root Cause**: The layout had a circular dependency where `headerInclude1` was positioned relative to `exampleFileContent`'s top-left, but `exampleFileContent` was a `fit` node that determined its position and size based on `headerInclude1`. This caused rendering displacement.
* **Fix**: Positioned the first nested code line (`headerInclude1`) relative to the previous file container's top-right corner (`B.north east`) with a constant offset (`xshift=1.8cm, yshift=-25pt`). Removed manual positioning from the `fit` node.
* **Horizontal Scaling**: Validated the solution by scaling the package diagram horizontally: added `example2.cpp` (`B3`) positioned to the right of `example.cpp` (`B2`) using the same relative positioning schema.
* **Folder fitting**: Extended folder `A`'s fitting range to `fit=(B) (B2) (B3)`. Both files (`B2` and `B3`) were restored to the custom orange dog-ear shape.

## 2026-05-25 (Monday)

### Entries

#### 20:05 - UML Activity Diagram Action Block
Converted node `B2` from a custom file shape to a UML action block (rounded rectangle) using TikZ's `rounded corners=8pt` style. Styled it with a blue border (`draw=blue!80!black`) and a light blue fill (`fill=blue!10`), aligning the action name to the top-left corner.

#### 19:50 - Nesting Multiple File Shapes in a Folder
Tested layout scalability by adding a second document node `B2` (`example.cpp`) positioned to the right of `B` using `right=of B`.
Updated folder `A`'s fitting bounds to `fit=(B) (B2)` to dynamically wrap around both file nodes side-by-side. Changed the folder label to `codeDrawn`. The layout remains fully responsive and nested correctly.

#### 19:40 - Draw.io File Shape & Aligned Labels
Implemented a custom document/file shape for node `B` featuring a folded top-right corner. The main body is a custom path, and the corner fold is drawn as an overlapping shaded triangle.
Positioned the label inside the top-left corner (`anchor=north west`). To accommodate long filenames (e.g. `main.cppjkasdad ashdadasd`) without overlapping the folded corner, we increased node `B`'s `inner sep` padding to `25pt` and set the label's `text width` to `2.6cm` with `align=left` for clean line breaks.

#### 18:50 - Word Wrapping in Folder Labels
Addressed an issue with long labels overflowing the folder tab. By adding `text width=3.2cm` and `align=left` to the folder label node, we enabled automatic line breaking. Initially tried setting `\hyphenpenalty=10000` (both in TikZ options and inside the text block), but encountered compiler parsing limitations and layout issues. Resolved by importing the `hyphenat` package with the `[none]` option in the preamble to globally disable hyphenation, ensuring text wraps strictly at space boundaries.

#### 17:50 - UML Package/Folder Shape Style
Replaced node `A`'s circular layout with a custom folder/package representation. Since TikZ has no native "folder" shape in its standard libraries, implemented a multi-node composite layout: a main fitting rectangle box and an overlapping top-left label tab. Standardized styling to use purple borders and semi-transparent fills.

#### 17:45 - Reversing Layer Numbering
Reversed the layer numbering schema to make it more intuitive. Instead of descending level numbers where level 5 was the bottom, `level0` is now the bottom-most layer, and `level4` (and `main`) are the top-most layers. Re-fit all nodes to match this hierarchy.

#### 17:00 - Implementing TikZ Background Layers
Investigated how to draw node `A` behind node `C` using the `backgrounds` TikZ library. Successfully wrapped the background node in `on background layer` scope.

#### 17:10 - Nesting Fit Constraints
Faced an issue where node `C` needed to fit node `D`, while node `A` needed to fit node `C`. Because `fit` requires referenced coordinates to be declared beforehand, drawing order is coupled to node declaration order. If both `C` and `A` are drawn on the same `background` layer, the late-declared `A` overlaps and obscures `C`.
To solve this, we declared a custom `back` layer and ordered them: `back`, `background`, `main`.

#### 17:20 - Introducing Generic `on layer` helper
To avoid the verbose `\begin{pgfonlayer}{...}` environment, defined a custom TikZ style `on layer` using `execute at begin scope` and `execute at end scope`.
Scaled the solution to a clean 5-layer nested fit demonstration.
Created the project changelog, release notes, and journal files to track progress and versioning.
