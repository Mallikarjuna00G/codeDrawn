# Project Journal

## 2026-05-25 (Monday)

### Entries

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
