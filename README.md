# Thesis LaTeX Source

`main.tex` assembles the thesis chapters and produces `main.pdf`. Build it with XeLaTeX because the document uses Times New Roman:

```sh
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```

The front matter includes the abstract, table of contents, lists of tables and figures, and the nomenclature in that order.

Chapter files are content fragments, not standalone documents. To add a chapter, create a file such as `chapter3.tex` containing its `\chapter{...}` and content, then add `\input{chapter3}` to `main.tex` in the desired order.

Store figures in `Image/` as `<chapter>_<figure>.png`, such as `Image/2_1.png` for Figure 2.1. Include them from the corresponding chapter with `\includegraphics`.

The numbered bibliography is maintained in `references.tex`. In-text citation numbers use the same numbering as the bibliography entries.
