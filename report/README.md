Report build instructions

Requirements:
- A LaTeX distribution (TeX Live, MiKTeX) with `minted` support.
- `pygments` Python package for syntax highlighting (used by minted).

Build (PowerShell):

pdflatex -shell-escape -interaction=nonstopmode main.tex
pdflatex -shell-escape -interaction=nonstopmode main.tex

Or use `latexmk` if available:

latexmk -pdf -shell-escape main.tex
