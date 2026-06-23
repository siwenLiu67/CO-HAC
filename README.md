# CO-HAC

This repository supports research on Dynamic Flexible Job-Shop Scheduling with Time-Definite Freight Reservation (DFJSP-TFR). The current paper draft studies a stochastic control setting in which make-to-order production decisions and time-definite freight reservation commitments are coupled through capacity, deadlines, and revision costs.

## Current Branch Purpose

The `paper/dfjsp-tfr-initial-design` branch establishes the initial LaTeX paper project for the DFJSP-TFR problem definition and the preliminary CO-HAC method design. It does not implement reinforcement learning training code.

## LaTeX Build

From the repository root:

```bash
cd paper
latexmk -pdf main.tex
```

If `latexmk` is unavailable, run:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Generated PDFs and LaTeX auxiliary files are ignored by Git.

## Current Scope

The present draft includes:

- a rigorous DFJSP-TFR problem description;
- an initial stochastic-control objective with risk-sensitive terms;
- the initial CO-HAC algorithm design;
- a compact notation table;
- design notes for modeling choices that remain open.

Future work includes environment implementation, baseline algorithms, ablation design, instance generation, and empirical evaluation.
