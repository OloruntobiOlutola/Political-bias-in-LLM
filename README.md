# Political Bias and Temporal Dynamics in Large Language Models

A Université Paris-Saclay research project on how sentiment toward political entities varies across model families and generations.

**Authors:** Abderrahmane Moujar, Hasti Hosseinpour, Oloruntobi Olutola, and Ran Lu.

[Read the paper (PDF)](docs/paper.pdf) · [Browse the LaTeX source](latex/acl_latex.tex) · [View the evaluation pipeline (PDF)](images/Fairness_AI_pipeline.pdf)

## What the study measures

The study pairs 60 sentence templates with 250 political entities to create 15,000 test instances. Models classify the sentiment toward the named entity as positive, neutral, or negative using a fixed nine-example prompt. The paper uses an entropy-based Prediction Inconsistency (IC) metric to study how classifications vary under entity substitution, then compares patterns by region and across model generations.

This repository contains the paper, its source files, and figures. It does not contain the inference code, full test set, or raw predictions needed to rerun the experiments.

## Browse the results

| Figure | What it shows |
| --- | --- |
| [Dataset diversity](images/dataset-diversity.png) | How the evaluation inputs are distributed |
| [Regional heatmap](images/heatmap.jpeg) | Differences across models and regions |
| [Temporal comparison](images/bias-temporal-evolution.jpeg) | Changes across model generations |
| [Sentiment comparison](images/bias-comparison-screenshot.png) | Sentiment patterns across evaluated models |

## Repository layout

| Path | Contents |
| --- | --- |
| [`docs/paper.pdf`](docs/paper.pdf) | Compiled paper |
| [`latex/`](latex/) | Manuscript, bibliography, and ACL style files |
| [`images/`](images/) | Pipeline diagram and figures |

## Build the paper

Install a TeX distribution with pdfLaTeX, BibTeX, and `latexmk` (for example, TeX Live or MacTeX). From the repository root:

```sh
cd latex
latexmk -pdf -interaction=nonstopmode -halt-on-error acl_latex.tex
```

This writes `latex/acl_latex.pdf` relative to the repository root. The checked-in copy is [`docs/paper.pdf`](docs/paper.pdf). The manuscript uses the [ACL LaTeX style files](https://github.com/acl-org/acl-style-files).
