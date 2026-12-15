# SkySearch: UAV Generalized Object Search Using Multimodal Language Models

LaTeX source for the SkySearch paper (arXiv format). SkySearch lets a UAV find and fly to
open-vocabulary objects described in plain language, using zero-shot detection with multimodal
LLMs instead of a fixed set of trained classes.

- Paper source: `template.tex`, bibliography: `references.bib`, style: `arxiv.sty`
- Code: https://github.com/ZachFara/SkySearch

## Build

```sh
latexmk -pdf template.tex
```

## Notes

This is the 2026-02-22 version. `duncan-edits-2026-03-05.diff` holds a later round of line edits
to the abstract and introduction, kept for reference.
