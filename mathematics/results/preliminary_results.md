# Preliminary Computational Results

This document records the parameters, numerical diagnostics, and certification status of the finite-dimensional Weil positivity matrix experiments using Gaussian test functions and `python-flint` (Arb) interval arithmetic.

> **Status:** Preliminary computational investigation. Positive definiteness of the full interval matrix has **not yet been certified**.

## Run Comparison

| Parameter / Diagnostic | Run 1 (Completed) | Run 2 (In Progress) |
| :--- | :--- | :--- |
| **Precision** | 192-bit | 384-bit |
| **Matrix Dimension ($N$)** | $12 \times 12$ | $12 \times 12$ |
| **Gaussian Width ($a$)** | $0.025$ | $0.025$ |
| **Prime Powers ($K$)** | $9{,}700$ | $9{,}700$ *(verify if updated)* |
| **Integration Interval** | $[-64, 64]$ | $[-80, 80]$ |
| **Completion Status** | Complete (78/78 upper-triangle) | In progress (35/78 upper-triangle) |
| **Prime-Tail Bound** | *(Record exact value)* | $\approx 2.47 \times 10^{-144}$ |
| **Integral-Tail Bound** | *(Record exact value)* | $\approx 3.55 \times 10^{-53}$ |
| **Smallest Midpoint Eigenvalue ($\lambda_{\min}$)** | $1.5227284484 \times 10^{-35}$ | *Pending* |
| **Max Normalized Row-Sum Uncertainty** | $1.0347895226 \times 10^{-22}$ | *Pending* |
| **Midpoint $LDL^T$ Pivots** | All 12 enclosed $> 0$ | *Pending* |
| **Interval Positivity Certified?** | **No** | *Pending* |

## Run 1 Summary (192-bit, $[-64, 64]$)

* **Eigenvalue vs. Uncertainty:** The smallest normalized midpoint eigenvalue was approximately $1.5227284484 \times 10^{-35}$, whereas the maximum normalized row-sum uncertainty was approximately $1.0347895226 \times 10^{-22}$.
* **Diagnosis:** Although all 12 midpoint $LDL^T$ pivots were strictly positive, the interval uncertainty exceeded the smallest midpoint eigenvalue by roughly 13 orders of magnitude. Therefore, positive definiteness of every matrix inside the interval enclosure could not be certified.

## Run 2 Summary (384-bit, $[-80, 80]$)

* **Objective:** Increase working precision from 192-bit to 384-bit and widen the integration domain from $[-64, 64]$ to $[-80, 80]$ to shrink truncation and rounding radii below $\lambda_{\min}$.
* **Current Progress:** **35 of 78** unique upper-triangle entries computed (Row 1: 12/12, Row 2: 11/11, Row 3: 2/10; **43 remaining**).
* **Tail Bounds:** Prime-tail bound $\approx 2.47 \times 10^{-144}$ (negligible) and integral-tail bound $\approx 3.55 \times 10^{-53}$.

## Certification Criterion (To Be Checked Upon Completion)

Once all 78 unique upper-triangle entries of the symmetric $12 \times 12$ matrix are computed, certification requires:

1. All 12 interval $LDL^T$ pivots strictly bounded above zero, **and**
2. $\lambda_{\min}(M_{\text{mid}}) > \max_j \sum_{k=1}^{12} r_{jk}$ (Gershgorin bound), or a tighter spectral-norm bound:

$$\|M - M_{\text{mid}}\|_2 < \lambda_{\min}(M_{\text{mid}})$$

## Next Steps

* Complete the remaining **43/78** upper-triangle entries of the 384-bit run.
* Record the final $\lambda_{\min}$, max row-sum uncertainty, and $LDL^T$ pivot enclosures in the table above.
* Document the full derivation of the prime-tail and integral-tail bounds in `mathematics/error_analysis.md`.
