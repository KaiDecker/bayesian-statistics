# Course Notes

[简体中文](README.zh-CN.md) · [Repository overview](../README.md)

[Read the PDF](main.pdf) · [Edit the LaTeX entry point](main.tex)

This directory contains the complete LaTeX source for the course notes and the compiled PDF.

## Coverage

- Introduction
- Chapter 1: Prior and Posterior Distributions
- Chapter 2: Bayesian Inference, through Section 2.6 (the likelihood principle)

The notes prioritize the instructor's blackboard notation and derivations. Lecture slides are used to verify exercise numbering and to supply explicitly identified derivations where the board material is incomplete. The chapter sources are split into `intro.tex`, `chapter1.tex`, and `chapter2.tex`, included by `main.tex`.

## Sources and corrections

The notes follow Liang Fang's Bayesian Statistics course at Beijing Forestry University. Course slides and blackboard photographs are the principal sources; textbook cross-checks use *Bayesian Statistics*, 2nd edition, by Mao Shisong and Tang Yincai (《贝叶斯统计》, 茆诗松、汤银才).

For comparison with the faithful transcription, consult its [photo index](../board_transcription/source_index.md) and [reading decisions](../board_transcription/transcription_checks.md). When reporting a correction, identify the chapter, example, or formula and explain the proposed change.

## Build

From this directory, run:

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

Use a TeX distribution with XeLaTeX, `latexmk`, `ctex`, and the required Chinese fonts. Original course files and classroom photographs are not included.
