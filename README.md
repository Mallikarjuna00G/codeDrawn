# codeDrawn

A modular, multi-layered LaTeX diagramming system built on TikZ and listings to draw beautiful, highly detailed representations of C++ source files, directories, and program execution flows.

---

## Key Features

- **Multi-Layer Stacking**: Configures a robust custom background layer stack (`level0` through `level14` + `main`) to draw complex nested structures without overlapping or layout collisions.
- **Visual Design System**:
  - **Preprocessor Layer**: Styled as miniature folded-corner document pages (purple borders) connected by dashed purple double arrows (`inFileFlowArrow`).
  - **Executable Logic Layer**: Functions are wrapped in rounded function blocks (blue borders) and connected by solid blue control-flow arrows (`style_arrow`).
  - **Specific Nodes**: Standard output (`std::cout`) statements are rendered as parallelograms, and `return` statements as rounded capsules.
- **Centralized & Modular Design**:
  - Central styling definitions and reusable drawings are defined in [cpp_styles.tex](file:///home/mg_m00g/MG_m00g/latexLearnings/codeDrawn/cpp_styles.tex).
  - Custom drawing macros—`\drawIncludeBlock` and `\drawFileOutline`—deduplicate boilerplate TikZ path code.
- **Workspace Editor Snippets**: Includes predefined workspace snippets inside [.vscode/latex.code-snippets](file:///home/mg_m00g/MG_m00g/latexLearnings/codeDrawn/.vscode/latex.code-snippets) with prefix shortcuts and selection-wrapping support to automate diagramming tasks.

---

## Directory Structure

```text
├── codeDrawn.tex              # Main compilation entry point (preamble, document, tikzpicture)
├── cpp_styles.tex             # Central TikZ styling definition sheet and drawing macros
├── main_cpp_tex.tex           # Node drawing container for main.cpp
├── main_cpp_edges.tex         # Flow edges / connections for main.cpp
├── example_cpp.tex            # C++ listings saveboxes for example.cpp
├── example_cpp_tex.tex        # Node drawing container for example.cpp
├── example_cpp_edges.tex      # Flow edges / connections for example.cpp
├── example2_cpp_tex.tex       # Node drawing container for example2.cpp
├── example2_cpp_edges.tex     # Flow edges / connections for example2.cpp
├── include/                   # Header files directory
│   ├── add_hpp.tex            # Savebox listings for add.hpp
│   ├── add_hpp_tex.tex        # Node container drawing for add.hpp
│   ├── add_hpp_edges.tex      # Flow edges / connections for add.hpp
│   ├── sub_hpp.tex            # Savebox listings for sub.hpp
│   ├── sub_hpp_tex.tex        # Node container drawing for sub.hpp
│   ├── sub_hpp_edges.tex      # Flow edges / connections for sub.hpp
│   └── include_folder.tex     # Draw includes folder container fitting add_hpp and sub_hpp
├── src/                       # Source files directory
│   ├── add_cpp.tex            # Savebox listings for add.cpp
│   ├── add_cpp_tex.tex        # Node container drawing for add.cpp
│   ├── add_cpp_edges.tex      # Flow edges / connections for add.cpp
│   └── src_folder.tex         # Draw src folder container fitting add_cpp_file
├── .vscode/
│   └── latex.code-snippets    # IDE snippets for include nodes, file containers, saveboxes, etc.
├── JOURNAL.md                 # Project work logs and daily entry history
├── CHANGELOG.md               # Semantic version release changelog
└── RELEASE_NOTES.md           # Highlights of each released version
```

---

## How to Compile

To compile the LaTeX diagram into a PDF, run the following command from the root directory:

```bash
pdflatex -interaction=nonstopmode -output-directory=build codeDrawn.tex
```

The output PDF and generated preview files will be saved in the `build/` subdirectory.

---

## Editor Snippets Usage

In your text editor/IDE (e.g. Antigravity IDE 2), you can use the following shortcuts when editing `.tex` files:

| Shortcut | Description | Target |
| :--- | :--- | :--- |
| `cppbox` / `tikz-cppbox` | Creates a new listings savebox block | Code Listing Saveboxes |
| `tkinc` / `tikz-include` | Generates a layered include block and calls the draw macro | Include Header Shapes |
| `tkfile` / `tikz-file` | Generates a file box container with the outline draw macro | File Container Shapes |
| `tkfunc` / `tikz-func` | Generates a layered function block with a style_functionBlock container | C++ Logic Shapes |

> [!TIP]
> The `cppbox` snippet supports wrapping selected text. Select a line of code, open the **Command Palette (Ctrl+Shift+P)**, run **`Insert Snippet`**, and choose **`C++ Listings Savebox`** to automatically wrap the selection in the savebox and listing code blocks.
