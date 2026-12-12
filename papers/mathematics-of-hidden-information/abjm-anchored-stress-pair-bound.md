# A Euclidean anchor for the signed ABJM stress-pair response

A single complex Euclidean cross measurement can narrow the interval for a later signed stress-pair response. On the archived rank-two interacting stress-family bank, the two reference apertures alone fix six of eight held-out signs. Adding the cross measurement at the original Euclidean delay \(0.15\) fixes all eight. The interval is sharp for the positive spectral data and the supplied anchor. The original compact calculation still needs those measurements for the complementary interacting sector and matching for the loaded detector. Original rest-window read ([archive reference 1](#research-archive-1)) · Clock and curvature comparison ([archive reference 2](#research-archive-2))

## Form the positive spectral disks

Use the same source and detector ports, spectral projection, and oscillator normalization for every reading. For example, one of the original positive-energy cuts uses \(v_i=r(H)\mathcal Q_y^W r(H)L_i|0\rangle\). At an energy bin \(j\), let \(G_j\) be the spectral Gram of these states, \(z_j=(G_j)_{uv}\) the missing source-to-depth cross element, and \(u,v\) the two ports. With a reference block \(B_j\) and known rows \(x_j=(G_j)_{u,\rm ref}\), \(y_j=(G_j)_{v,\rm ref}\), positive Gram completion gives

$$
|z_j-c_j|\leq r_j,\qquad
c_j=x_j B_j^+ y_j^\dagger,\qquad
r_j^2=\bigl((G_j)_{uu}-x_jB_j^+x_j^\dagger\bigr)
       \bigl((G_j)_{vv}-y_jB_j^+y_j^\dagger\bigr).
$$

The known rows must be in the range of the reference block. This identity comes from the \(2\times2\) Schur complement after projecting both ports onto the reference span. With the two diagonals only, \(c_j=0\) and \(r_j^2=(G_j)_{uu}(G_j)_{vv}\). Each point in the disk has a positive Gram completion in that bin. Bins can be realized on orthogonal spectral subspaces. [Existing positive-Gram recovery](abjm-finite-rank-cubic-theorem.md#certify-the-cross-records-needed-to-finish)

Apply this construction to an inclusive Gram or to the positive orthogonal complement of known families. For the complement, use the existing factor subtraction, including restoration of the isolated interacting disconnected term \(D_i=(4/7)^2D_{\rm tot}\). That restoration turns the connected subtraction into a positive spectral Gram before the individual family projectors are removed. Restore the corresponding known terms with their required signs after bounding the residual. Rank-two subtraction and conventions ([archive reference 1](#research-archive-1))

## Solve for the sharp signed interval

Set \(a_j=e^{-\tau_*(E_j+\Omega)}/(2\Omega)\) and \(w_j=e^{-(\tau+it)(E_j+\Omega)}/(2\Omega)\). The Euclidean anchor is \(A_*=\sum_j a_jz_j\), and the target is \(Y=\operatorname{Re}\sum_j w_jz_j\). Write \(Z_j=a_j(z_j-c_j)\), \(d_j=a_jr_j\), and \(b=A_*-\sum_j a_jc_j\), so \(\sum_j Z_j=b\) and \(|Z_j|\leq d_j\). Identify a complex number with its real and imaginary coordinates and put \(p_j=(\operatorname{Re}(w_j/a_j),-\operatorname{Im}(w_j/a_j))\). For the residual maximum, define

$$
U(p,b)=\inf_{\nu\in\mathbb R^2}
\left[\nu\cdot b+\sum_j d_j|p_j-\nu|\right].
$$

For any chosen \(\nu\), the objective bounds the maximum since \(p_j\cdot Z_j=(p_j-\nu)\cdot Z_j+\nu\cdot Z_j\). Maximizing over each disk gives its norm term. When \(|b|<\sum d_j\), the point \(Z_j=d_j b/\sum d_j\) is strictly feasible on every nonzero disk. Convex duality then gives equality. At \(|b|=\sum d_j\) the individual disks must all align with \(b\) and the residual is determined directly. With \(Y_c=\operatorname{Re}\sum_j w_j c_j\), the sharp interval is

$$
\bigl[Y_c-U(-p,b),\;Y_c+U(p,b)\bigr].
$$

The numerical replay solves the two-dimensional optimization for each endpoint and also constructs a primal witness. To make a trial \(Z\) feasible, first distribute the anchor discrepancy \(e=b-\sum_jZ_j\) across the disks with weights \(d_j/\sum d_j\). Before taking the corrected value, mix in the proportional interior point with fraction \(|e|/(\sum d_j-|b|+|e|)\). The triangle inequality bounds the resulting coordinate by \(d_j\) and its sum is \(b\). Thus the primal and dual bracket the endpoints. Any fixed multiplier also gives a valid outer bound for an anchor error of magnitude at most \(\sigma\) by adding \(\sigma|\nu|\) to its objective. A remaining bin-width or tail error must be charged independently.

For energy integrated over bins, a continuous read \(f(H)\) can use the midpoint transfer \(f(E_j)\) with absolute error at most

$$
\sum_j \sup_{E\in I_j}|f(E)-f(E_j)|\sqrt{(G_j)_{uu}(G_j)_{vv}} .
$$

This follows from Cauchy–Schwarz on each spectral projection for the total variation of its cross measure. Bounds on omitted positive masses supply a separate tail charge. The formula applies to the Euclidean anchor as well as the target. The archive results below concern their recorded energy quadrature.

## Separate the two previously ambiguous signs

Withhold the entire source-to-depth-\(0.95\) cross spectrum for each original source in the 436-bin interacting stress-family bank. The anchor uses only its single contraction at \(\tau_*=0.15\). No later-time target entry enters the fit. The reference ports are depths \(0.40\) and \(0.65\). As an independent check, decode the known entries from the archived base-109 occupation and phase records with all six occupation slots for the target pair removed. Stress-family bank and phase settings ([archive reference 3](#research-archive-3))

Across both sources and four target delays, the two diagonals alone give zero resolved signs. Adding the Euclidean anchor to the diagonals gives four. With the two reference ports included, adding the anchor increases the count from six to eight and reduces interval widths by **31.3% to 59.6%**. The two signs that needed the anchor are at \(\tau=0.04\), \(t=1.40\).

| Source at depth 0.95 | Two-reference interval | With Euclidean anchor | Held-out signed value |
| --- | ---: | ---: | ---: |
| Compact pulse | \([-3.2235,\,+0.3811]\times10^{-4}\) | \([-2.8051,\,-0.3291]\times10^{-4}\) | \(-1.5511\times10^{-4}\) |
| Signed pair | \([-2.5491,\,+0.1109]\times10^{-4}\) | \([-2.2352,\,-0.4266]\times10^{-4}\) | \(-1.3185\times10^{-4}\) |

For those two rows, the sign remains fixed for anchor errors below \(9.81\times10^{-6}\) and \(1.26\times10^{-5}\), respectively, at the sampled Gram and before other error charges. The largest interval endpoint difference after independently decoding the known phase records is \(4.03\times10^{-16}\) absolute. The largest relative primal–dual endpoint gap with the two references is \(2.77\times10^{-10}\) of the held-out magnitude. Replay code ([archive reference 4](#research-archive-4)) · All intervals and endpoint checks ([archive reference 5](#research-archive-5))

## What an anchor can identify

The anchor gives a conditional bound. To see its information limit, use two energy bins at \(E_1=3\) and \(E_2=8\) with zero disk centers and radii \(1/a_j\). Take phase-opposed cross terms satisfying \(a_1z_1=-a_2z_2\) with modulus one, and reverse the signs of both for a second Gram. The two completions have the same nonnegative diagonal weights and exactly zero Euclidean anchor. Choose the common phase to align the residual with the real-time transfer. At \(\tau=\tau_*\) and \(t=0.60\), their signed outputs are \(\pm2|\sin(1.5)|=\pm1.99498997\) in this normalization. The support solver gives those exact extrema to displayed precision. These are admissible positive spectral completions of the declared records. ABJM crossing and the choice of physical detector impose further conditions.

For the native compact experiment, evaluate the inclusive source and depth diagonals and the complex Euclidean cross read for the same projection. The cross read can use coherent sums of the two prepared ports at relative phases \(0,\pi/2\) and the two known diagonals. Those coherent phase settings are separate from the spatial rotations that select the desired angular weight. Carry the protected-family and Wick subtractions through the same normalization. Then apply the bound to the desired residual and add the independently calibrated detector and metric terms when comparing against a curvature response. The published finite-rank results supply protected coefficients, some long-operator information and integrated constraints on a stress-multiplet correlator. The original archive still has an empty native input hash and mixed-curvature field. [Finite-rank bootstrap and localization](https://arxiv.org/html/2412.14094#S2) · Original one-shot receipt ([archive reference 6](#research-archive-6)) · [Six loaded orderings](abjm-loaded-four-point-cuts.md#carry-all-six-contour-placements)

## Reproduce the bound

From the paper directory run

    OPENBLAS_NUM_THREADS=1 python3 -B code/abjm_anchored_stress_pair_bound.py --out /tmp/abjm-anchored-stress-pair-bound.json

The optional measured-input argument accepts an NPZ file with the positive per-bin Gram in its declared projected sector. Supply the arrays energies, gram and references, scalar port indices source and target, and scalars anchor and anchor_error. The specified anchor is evaluated at the supplied Euclidean delay and its center must be feasible inside the disk sum. The target cross entries in the Gram are ignored. The reported interval includes the stated anchor error. Other uncertainties in the Gram and transfer have their own error budget. The default run uses the held-out stress-family archive.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#calculate-the-rest-window-subtractions-on-the-original-ports`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/abjm-clock-and-curvature-map.md`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#earlier-phase-cycled-work-and-the-interacting-continuation`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/abjm_anchored_stress_pair_bound.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-anchored-stress-pair-bound.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-mixed-one-shot.json`
