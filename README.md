# Thesis LaTeX Source

`main.tex` assembles the thesis and produces `main.pdf`. Build it from the project root with XeLaTeX because the document uses Times New Roman. Auxiliary files are kept in `build/`, while standalone chapter-preview PDFs are in `previews/`:

```sh
mkdir -p build
xelatex -output-directory=build -interaction=nonstopmode main.tex
xelatex -output-directory=build -interaction=nonstopmode main.tex
cp build/main.pdf main.pdf
```

The front matter includes the abstract, table of contents, lists of tables and figures, and the nomenclature in that order.

Chapter files are content fragments in `chapters/`, not standalone documents. To add a chapter, create a file such as `chapters/chapter9.tex` containing its `\chapter{...}` and content, then add `\input{chapters/chapter9}` to `main.tex` in the desired order. Front-matter sources are in `frontmatter/`; the bibliography is in `backmatter/`.

Store figures in `Image/` as `<chapter>_<figure>.png`, such as `Image/2_1.png` for Figure 2.1. Include them from the corresponding chapter with `\includegraphics`.

The numbered bibliography is maintained in `backmatter/references.tex`. In-text citation numbers use the same numbering as the bibliography entries.
