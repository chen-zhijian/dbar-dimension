# Logarithmic lower bounds for sup norm estimates for ∂̄ on finite-dimensional balls

**Zhijian Chen** · Research draft · Version 1 · 12 December 2026

[Read the paper](papers/paper_v1.pdf) · [LaTeX source](papers/src/main.tex) · [Personal website](https://chen-zhijian.github.io/#dbar-dimension)

For the ∂̄ equation on the unit ball of ℓᵖ in dimension N, the best sup norm constant is at least (log N)/p for every positive integer p when forms are measured in the dual norm. The paper also gives logarithmic lower bounds for real p greater than one, with uniform control of first derivatives.

This draft addresses Problem 2.31 and a quantitative aspect of Problem 2.25 in [*Some problems in complex variables*](https://github.com/chen-zhijian/scv-problem-list). The numbering follows the 10 December 2026 version. The arguments are offered for independent verification.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.
