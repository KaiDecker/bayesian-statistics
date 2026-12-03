# Bayesian Statistics

[简体中文](README.zh-CN.md)

Student-prepared study materials for **Bayesian Statistics** at Beijing Forestry University, based on the course taught by **Liang Fang (方良)**, Department of Statistics, School of Economics and Management. The materials include course notes, blackboard transcriptions, worked exercises, and an exam reference, written in Chinese and typeset with LaTeX.

This is an independent study resource, not an official university or instructor publication. Lecture slides, textbook files, and original classroom photographs are not included. The blackboard transcription directory contains a source index and photo manifest for local cross-checking; those references do not make the photographs available in this repository.

## Read the materials

| Collection | Coverage | PDF | LaTeX source |
| --- | --- | --- | --- |
| [Course notes](bayes_notes/README.md) | Introduction, Chapter 1, and Chapter 2 through Section 2.6 | [Read](bayes_notes/main.pdf) | [Entry point](bayes_notes/main.tex) |
| [Blackboard transcription](board_transcription/README.md) | Available board material, organized by section | [Read](board_transcription/main.pdf) | [Entry point](board_transcription/main.tex) |
| [Chapter 1 exercises](homework_chapter1/README.md) | Exercises 1.1–1.3, 1.5–1.10, 1.12, 1.15, and 1.19 | [Read](homework_chapter1/main.pdf) | [Source](homework_chapter1/main.tex) |
| [Chapter 2 exercises](homework_chapter2/README.md) | Exercises 2.1–2.10 | [Read](homework_chapter2/main.pdf) | [Source](homework_chapter2/main.tex) |
| [Exam reference](exam_reference/README.md) | Three A4 pages for Chapters 1 and 2, including the joint normal model | [Read](exam_reference/main.pdf) | [Source](exam_reference/main.tex) |

Each directory contains its own `main.tex`, compiled `main.pdf`, and bilingual README. The notes and transcriptions prioritize the instructor's blackboard conventions; the worked solutions show the likelihood, prior, posterior kernel, and requested result in sequence. The transcription preserves board notation and records known ambiguities separately.

## Course coverage

The repository covers the introduction and the first two chapters. The course notes include the following topics; the blackboard transcription and exam reference have the narrower scopes described in their own guides.

| Chapter or section | Topics |
| --- | --- |
| Introduction | Classical and Bayesian statistics, Bayes' formula, introductory examples, development and applications |
| 1.1–1.2: Information and Bayes' formula | Population, sample, and prior information; discrete and continuous posterior distributions |
| 1.3: Conjugate priors | Normal, binomial, Gamma/Beta and inverse-Gamma models; posterior updates |
| 1.4–1.5: Hyperparameters and multiparameter models | Prior moments and quantiles; joint normal mean-variance and multivariate normal mean models |
| 1.6: Sufficient statistics | Conditional distributions, factorization, and posterior inference from sufficient statistics |
| 2.1–2.2: Conditioning and estimation | Posterior mean, median, mode, loss functions, and posterior mean squared error |
| 2.3: Interval estimation | Credible intervals, one-sided bounds, and highest posterior density intervals |
| 2.4: Hypothesis testing | Posterior probabilities, Bayes factors, decision losses, and simple and composite hypotheses |
| 2.5: Prediction | Prior and posterior predictive distributions; binomial and normal examples |
| 2.6: Likelihood principle | Proportional likelihoods and alternative sampling or stopping plans |

The [photo index](board_transcription/source_index.md) records the available board coverage, and [transcription checks](board_transcription/transcription_checks.md) record source ambiguities and discrepancies. Section 1.4 and Example 2.2.6 are included in the notes but are absent from the separate board transcription.

## Repository layout

```text
.
├── bayes_notes/
│   ├── README.md / README.zh-CN.md
│   ├── main.tex / main.pdf
│   ├── intro.tex
│   ├── chapter1.tex
│   └── chapter2.tex
├── board_transcription/
│   ├── README.md / README.zh-CN.md
│   ├── main.tex / main.pdf
│   ├── intro.tex
│   ├── chapter1/section1_*.tex
│   ├── chapter2/section2_*.tex
│   ├── administrative.tex
│   ├── source_index.md
│   ├── source_manifest.csv
│   └── transcription_checks.md
├── homework_chapter1/
│   ├── README.md / README.zh-CN.md
│   └── main.tex / main.pdf
├── homework_chapter2/
│   ├── README.md / README.zh-CN.md
│   └── main.tex / main.pdf
├── exam_reference/
│   ├── README.md / README.zh-CN.md
│   └── main.tex / main.pdf
├── CONTRIBUTING.md / CONTRIBUTING.zh-CN.md
├── LICENSE
└── README.md / README.zh-CN.md
```

Paired filenames above denote separate files. Keep the included chapter and section sources alongside each document's entry point.

## Build

Install a TeX distribution with XeLaTeX, `latexmk`, `ctex`, and the required Chinese fonts. Build a document from its own directory:

```powershell
Set-Location bayes_notes
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

Use the same command from the other document directories. Build outputs such as `.aux`, `.log`, and `.xdv` are ignored by Git; compiled PDFs are kept in version control.

The sources were built with TeX Live 2025 on Windows. The exam reference explicitly selects `fontset=windows`; on other systems, select an available Chinese font set (such as `fandol`) and check the resulting layout.

## Sources and mathematical conventions

The principal course sources are Liang Fang's introduction, Chapter 1 and Chapter 2 slides, and photographs of the classroom blackboard. The textbook used for cross-checks is **《贝叶斯统计》 (Bayesian Statistics), 2nd edition, by Mao Shisong and Tang Yincai (茆诗松、汤银才)**. The [exam reference guide](exam_reference/README.md) provides textbook section and page references.

The explanatory notes prioritize board work and identify slide-based supplements. The separate board transcription preserves source notation and records discrepancies rather than silently correcting them. Worked solutions follow the classroom calculation sequence. Gamma distributions use the rate parameterization, and the second parameter of a normal distribution denotes variance; read each formula with its stated support and existence conditions.

See each directory's README for its precise scope. Original photographs, textbook files, and course slides remain with their owners and are not redistributed here. Correction guidance is in [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for correction reports, transcription conventions, and build checks. Commit messages use English [Conventional Commits](https://www.conventionalcommits.org/).

## Licensing

Original contributions by the repository author are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt that material, including commercially, provided you give appropriate credit, link to the license, and indicate changes. For attribution, credit KaiDecker and link to [this repository](https://github.com/KaiDecker/bayesian-statistics).

Third-party textbook, lecture, and blackboard content is excluded from this license and remains subject to its original rights. The license covers only contributions the repository author has authority to license.
