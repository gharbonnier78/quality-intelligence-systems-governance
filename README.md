# Quality Intelligence LaTeX Package

This package contains an arXiv/scientific-style whitepaper:

**Quality Intelligence: An Epistemic, Economic, and Governance Architecture for Evidence-Driven Software-Intensive Systems**

<p align="center">
  <a href="./main.pdf">
    <img src="https://img.shields.io/badge/Open-Article-0B5FFF?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Open PDF">
  </a>
</p>

## Research notes

- [From Detection to Actionability: Evidence Signals at Industrial Scale](notes/industrial-evidence-signals-calibre-vision-ai.md) — a sanitized industrial case and falsifiable research design connecting coverage, detection power, evidence actionability and accountable decisions.

## Build

Run:

```bash
pdflatex main.tex
pdflatex main.tex
```

or:

```bash
make
```

## Files

- `main.tex`: main LaTeX entry point
- `sections/`: paper sections and appendices
- `notes/`: exploratory research notes that may inform future paper revisions
- `refs_manual.tex`: self-contained bibliography for environments without BibTeX
- `refs.bib`: BibTeX bibliography source retained for future use
- `figures/`: reserved for generated figures; current diagrams are TikZ/PGFPlots in the source
- `anc/`: reserved for future code/data/notebooks

## Note

This is a conceptual and methodological whitepaper. It should be sanitized and legally reviewed before external distribution if internal project details or proprietary artifacts are added.
