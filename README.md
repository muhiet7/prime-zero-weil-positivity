# Prime–Zero Duality and Weil Positivity
### An Independent Computational Investigation

**Researcher:** Dr. Mohammed Yassin  
**Research area:** Analytic Number Theory · Computational Mathematics · Spectral Positivity  
**Status:** Preliminary computational investigation

## Abstract

This project investigates the Weil positivity framework associated with the Riemann Hypothesis through computational experiments involving Gaussian test functions, prime-power contributions, and symmetric matrices.

The objective is to explore the numerical structure of the associated quadratic form, examine its positivity properties, and investigate the challenges of obtaining rigorous interval-certified results.

The computations use Python, `python-flint`, Arb interval arithmetic, and high-precision numerical integration.

## Research Objectives

1. Explore the connection between prime powers and nontrivial zeros through explicit formulas.
2. Construct finite-dimensional matrices from Gaussian test functions.
3. Investigate midpoint eigenvalues and $LDL^T$ decompositions.
4. Evaluate interval uncertainty and numerical conditioning.
5. Improve rigorous bounds for integral and prime-power truncation.
6. Develop reproducible experiments that can be independently examined.

## Current Computational Findings

One preliminary experiment used:

* **12** Gaussian test functions
* **9,700** prime powers in the finite prime sum
* Gaussian width $a = 0.025$
* Integration interval initially $[-64, 64]$
* **192-bit** arithmetic for the completed matrix calculation

The normalized midpoint matrix had a smallest eigenvalue of approximately:

$$1.5227284484 \times 10^{-35}$$

The maximum normalized row-sum uncertainty was approximately:

$$1.0347895226 \times 10^{-22}$$

All 12 midpoint $LDL^T$ pivots were enclosed above zero. However, the interval uncertainty was substantially larger than the smallest eigenvalue.

**Conclusion:** Positive definiteness of the full interval matrix has not yet been certified.

A subsequent calculation configured 384-bit precision and an integration interval of $[-80, 80]$. Its complete recomputation and error bounds remain pending.

## Mathematical Scope

The investigation concerns the Weil positivity criterion and its relationship to the Riemann Hypothesis.

Finite-dimensional numerical positivity is not equivalent to universal positivity over the full admissible test-function class.

This project does not claim to prove or disprove the Riemann Hypothesis.

## Reproducibility

The repository will contain:

* Complete computational notebooks
* Mathematical derivations and normalization conventions
* Prime-power summation procedures
* Integral and truncation error analysis
* Matrix construction and eigenvalue diagnostics
* Interval-certification attempts
* Experiment logs and limitations

## Collaboration

Independent verification, mathematical criticism, and collaboration are welcome, particularly in:

* Analytic number theory
* Weil explicit formulas
* Spectral theory
* Rigorous numerical computation
* Interval arithmetic and matrix analysis

> *Research principle: Reproducibility before claims. Mathematical rigor before conclusions.*
