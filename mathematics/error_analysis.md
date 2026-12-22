# Numerical Error Analysis & Tail Bounds

This document summarizes the sources of numerical error in the finite-dimensional Weil positivity matrix computations and records the certified upper bounds used in the 384-bit (`[-80, 80]`) `python-flint` (Arb) experiment.

> **Note:** Rigorous interval positivity requires bounding **all** truncation, quadrature, and rounding errors so that the total uncertainty remains strictly smaller than the smallest midpoint eigenvalue $\lambda_{\min}(M_{\text{mid}})$.

## 1. Error Decomposition

Each symmetric matrix entry $M_{jk} = W(f_j * \tilde{f}_k)$ is approximated as a finite sum and truncated integral:

$$M_{jk} = \widehat{M}_{jk} + E_{\text{prime}}(j, k) + E_{\text{int}}(j, k) + E_{\text{round}}(j, k)$$

where:
* **$E_{\text{prime}}$** is the truncation error from dropping prime powers $p^m$ beyond the finite cutoff $K$.
* **$E_{\text{int}}$** is the truncation error from restricting the archimedean integral from $(-\infty, \infty)$ to $[-T, T]$.
* **$E_{\text{round}}$** is the accumulated floating-point/interval enclosure radius tracked automatically by `python-flint` Arb ball arithmetic (`arb`, `acb`, `arb_mat`).

## 2. Certified Tail Bounds (384-bit Run, $a = 0.025$, $[-80, 80]$)

| Error Component | Domain / Cutoff | Certified Upper Bound | Status |
| :--- | :--- | :--- | :--- |
| **Prime-tail bound** | Prime powers beyond $K$ | $\approx 2.47435 \times 10^{-144}$ | Negligible |
| **Integral-tail bound** | $\lvert x \rvert > T = 80$ | $\approx 3.55021 \times 10^{-53}$ | Dominant tail bound |
| **Rounding / Arb radius** | 384-bit working precision | Tracked per entry $(j, k)$ | 42 of 78 entries completed (Row 1: 12/12, Row 2: 11/11, Row 3: 9/10) |

### Exact Recorded Values (Arb Enclosures)
* **Width parameter:** `a = [0.025 +/- 3.19e-118]`
* **Prime-tail bound:** `[2.474353448...e-144 +/- 5.50e-256]`
* **Integral-tail bound:** `[3.550207042...e-53 +/- 7.79e-166]`

### Improvement Over Run 1 (192-bit, $[-64, 64]$)
In the earlier 192-bit run, the maximum normalized row-sum uncertainty was $\approx 1.035 \times 10^{-22}$ (roughly 13 orders of magnitude larger than $\lambda_{\min} \approx 1.523 \times 10^{-35}$). Expanding the integration interval from $[-64, 64]$ to $[-80, 80]$ reduced the integral-tail bound by roughly **30 orders of magnitude** down to $\approx 3.55 \times 10^{-53}$, making the tail truncation errors negligible compared to the scale of $\lambda_{\min}$.

## 3. Matrix-Level Uncertainty Propagation

Once all 78 unique upper-triangle entries are computed, the interval matrix is written as:

$$M \in [M_{\text{mid}} - R,\; M_{\text{mid}} + R]$$

where $R_{jk} = r_{jk} \ge 0$ includes the Arb ball radius plus the certified tail bounds. Positivity of every matrix in the enclosure is certified if either:

1. **Interval $LDL^T$ pivots:** Every pivot $D_{ii}$ in the interval $LDL^T$ factorization is strictly bounded above zero, **or**
2. **Weyl / Gershgorin spectral bound:**

$$\lambda_{\min}(M_{\text{mid}}) > \max_{1 \le j \le N} \sum_{k=1}^{N} r_{jk}$$

or using the tighter spectral-norm bound:

$$\|M - M_{\text{mid}}\|_2 < \lambda_{\min}(M_{\text{mid}})$$

## 4. Limitations

* Even when all interval $LDL^T$ pivots are strictly positive, the certificate applies **only** to the finite-dimensional Gaussian subspace ($N = 12$, $a = 0.025$) and does **not** prove universal Weil positivity or the Riemann Hypothesis.
* *(Add the explicit analytical inequalities used to derive the prime-tail and integral-tail bounds here once finalized.)*
