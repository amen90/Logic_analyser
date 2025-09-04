# LogicAnalyzer 6.5.0 - Analysis Report

This repository folder contains a modular LaTeX report documenting a forensic analysis of the `LogicAnalyzer 6.5.0` Windows x64 package.

## Contents
- `main.tex` — top-level LaTeX file (modular, includes chapters in `chapters/`).
- `chapters/` — modular chapter files (ch1.tex ... ch9.tex).
- `README.md` — build instructions for LaTeX.

## Building the report
Requirements:
- LaTeX distribution (TeX Live or MiKTeX) with `minted` and `tikz` packages.
- Python `pygments` for minted highlighting.

Build (PowerShell):

```powershell
cd report
pdflatex -shell-escape -interaction=nonstopmode main.tex
pdflatex -shell-escape -interaction=nonstopmode main.tex
```

Or use `latexmk`:

```powershell
cd report
latexmk -pdf -shell-escape main.tex
```

## Notes
- The report is modular; update individual `chapters/ch*.tex` files to refine content.
- Diagrams are implemented with TikZ in the chapters; ensure TikZ is installed in your LaTeX distribution.

## Licensing and distribution
This report is an analysis artifact. It includes no source code from the original `LogicAnalyzer` project beyond small excerpts for documentation and fair-use reporting purposes.

