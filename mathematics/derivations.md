# Mathematical Derivations & Weil Explicit Formula

This document outlines the analytical framework, sign conventions, and finite-dimensional matrix formulation used in the `prime-zero-weil-positivity` computational experiments.

> **Scope:** Finite-dimensional positivity of the truncated Weil matrix is a necessary diagnostic, not a sufficient condition for universal positivity over the full admissible test-function class.

## 1. The Weil Explicit Formula

Let $\rho = \beta + i\gamma$ denote the nontrivial zeros of the Riemann zeta function $\zeta(s)$. For a suitable even test function $g$ with Fourier transform $\hat{g}$, the Weil explicit formula relates a sum over nontrivial zeros to a sum over prime powers plus an archimedean term:

$$\sum_{\rho} \hat{g}\left(\frac{\rho - 1/2}{i}\right) = \hat{g}\left(\frac{i}{2}\right) + \hat{g}\left(-\frac{i}{2}\right) - \sum_{p, m \ge 1} \frac{\ln p}{p^{m/2}} \left( g(m \ln p) + g(-m \ln p) \right) + \mathcal{A}(g)$$

where $\mathcal{A}(g)$ is the archimedean integral contribution involving the digamma function $\psi = \Gamma'/\Gamma$.

## 2. Weil Positivity Criterion

The Riemann Hypothesis is equivalent to the positivity condition:

$$W(f * \tilde{f}) \ge 0$$

for all admissible test functions $f$ in the chosen function class, where:
* $(f * \tilde{f})(x) = \int_{-\infty}^{\infty} f(t) \overline{f(t - x)} \, dt$ is the convolution with the involution $\tilde{f}(x) = \overline{f(-x)}$.
* Under the Fourier transform, $\widehat{f * \tilde{f}}(\xi) = |\hat{f}(\xi)|^2 \ge 0$.

## 3. Gaussian Test-Function Basis

We construct a finite-dimensional subspace spanned by $N$ Gaussian test functions (in the preliminary experiment, $N = 12$ with width parameter $a = 0.025$):

$$f_j(x) = \exp\left(-a (x - c_j)^2\right) \quad \text{for } j = 1, \dots, N$$

*(Document the exact center offsets $c_j$, parity/symmetrization rules, and scaling factors used in the notebook here.)*

## 4. Symmetric Matrix Formulation

Evaluating the Weil quadratic form on linear combinations $f = \sum_{j=1}^{N} v_j f_j$ yields a symmetric $N \times N$ matrix $M$ with entries:

$$M_{jk} = W(f_j * \tilde{f}_k)$$

Each matrix entry decomposes into:
1. **Pole terms** from $\hat{g}(\pm i/2)$
2. **Prime-power sum** truncated to $K$ prime powers (in the preliminary run, $K = 9{,}700$)
3. **Archimedean integral** truncated to a finite interval $[-T, T]$ (initially $[-64, 64]$, pending $[-80, 80]$)

## 5. Interval Certification & $LDL^T$ Criterion

Using `python-flint` (Arb ball arithmetic), each entry $M_{jk}$ is enclosed as an interval $[m_{jk} - r_{jk},\, m_{jk} + r_{jk}]$. To rigorously certify that every matrix in the interval enclosure is positive definite:
* All pivots of the interval $LDL^T$ (or Cholesky) decomposition must remain strictly above zero, **and**
* By Gershgorin's circle theorem, the smallest midpoint eigenvalue $\lambda_{\min}(M_{\text{mid}})$ must strictly exceed the maximum row-sum uncertainty:

$$\lambda_{\min}(M_{\text{mid}}) > \max_j \sum_{k=1}^{N} r_{jk}$$

In the 192-bit preliminary run, $\lambda_{\min}(M_{\text{mid}}) \approx 1.52 \times 10^{-35}$ while $\max_j \sum_k r_{jk} \approx 1.03 \times 10^{-22}$, leaving certification pending higher precision and tighter truncation bounds.
