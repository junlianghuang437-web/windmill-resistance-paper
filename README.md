# Two-Valued Effective Resistance and the Spectral Determination of Windmill Graphs

**Author:** Junliang Huang (Huazhong University of Science and Technology, Wuhan 430074, China)

## Overview

Let $G$ be a finite connected simple graph whose edges are unit resistors, and suppose that the effective resistances $R_G(x, y)$ over all distinct vertex pairs take exactly two values $0 < a < b$.

This manuscript proves the sharp bound $b \le 2a$ and characterizes the equality case:

- **Theorem 1.** Under the hypotheses above, $b \le 2a$. Equality holds if and only if $G$ has a cut vertex, or equivalently if $G$ is isomorphic to the windmill graph $W(m, k)$ (formed by $m$ copies of $K_k$ sharing a single vertex) for some $m, k \ge 2$, in which case $k = 2/a$.
- **Corollary 5.** For every $m, k \ge 2$, the resistance spectrum of $W(m, k)$ determines it up to isomorphism among finite connected simple unit-resistance graphs, resolving the general windmill case ($k \ge 5$) raised by Li, Pan, and Liu (2026).
- **Weighted counterexample (Section 5).** A triangle with edge resistances $1, t, t$ ($t > 1$) has two-valued effective resistance with ratio $(1+t)/2$, showing that the bound $b \le 2a$ depends on equal edge resistances.

## Repository Contents

- [`windmill-resistance.pdf`](./windmill-resistance.pdf) — Compiled manuscript (5 pages)
- [`windmill-resistance.tex`](./windmill-resistance.tex) — LaTeX source (including TikZ figure for $W(2,5)$)
- [`references.bib`](./references.bib) — BibTeX bibliography

## Building the PDF

Requires a standard TeX distribution (e.g., TeX Live) with `pdflatex`, `bibtex`, `tikz`, and `natbib`:

```bash
pdflatex windmill-resistance.tex
bibtex windmill-resistance
pdflatex windmill-resistance.tex
pdflatex windmill-resistance.tex
```

Or using `latexmk`:

```bash
latexmk -pdf windmill-resistance.tex
```

## Generative AI Disclosure

As noted in the manuscript acknowledgments, OpenAI Codex was used to identify the published problem, develop and check the proof, and prepare the manuscript draft.
