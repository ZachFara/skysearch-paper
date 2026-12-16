# SkySearch: UAV Generalized Object Search Using Multimodal Language Models

LaTeX source for the SkySearch paper (arXiv format). SkySearch lets a UAV find and fly to
open-vocabulary objects described in plain language, using zero-shot detection with multimodal
LLMs instead of a fixed set of trained classes.

- **PDF:** https://github.com/ZachFara/skysearch-paper/releases/latest/download/skysearch.pdf
- Paper source: `template.tex`, bibliography: `references.bib`, style: `arxiv.sty`
- Code: https://github.com/ZachFara/SkySearch

## Build

```sh
latexmk -pdf template.tex
```

A GitHub Action builds the PDF on every push to `main` and attaches it to the `latest` release.

## Notes

This version starts from the 2026-02-22 draft and takes the mechanical fixes from a later review
pass (hyphenation, articles, verb agreement, acronyms spelled out on first use). The review's full
set of edits is kept in `duncan-edits-2026-03-05.diff` for reference.
