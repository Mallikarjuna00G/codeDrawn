# Release Notes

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
