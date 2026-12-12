---
title: "From Schwarzschild Maxwell waves to single-photon counts"
type: research-note
status: numerical-result
date: 2026-11-27
tags: [schwarzschild, maxwell, single-photon, base-109, hidden-information]
---

# From Schwarzschild Maxwell waves to single-photon counts

A finite-bandwidth photon centered at the top of the Schwarzschild electromagnetic barrier has a **52.1362% horizon probability** in our $\ell=8$ test. The returning probability is 47.8638%. A detector matched to the original spectrum and calibrated with one reference delay collects **45.3592%** of the incident probability. The remaining 2.5046% arrives outside that temporal mode. The finite-frequency wave also rounds off the sharp capture boundary and the growing delay of the geometric ray. Complex amplitudes and raw detector results ([archive reference 1](#research-archive-1))

![A smooth Maxwell capture transition around the geometric ray threshold, and the two single-photon detector fringes at different packet bandwidths.](figures/geometry-109/schwarzschild-photon-detector.png)

## Which equations do the work

The physical equations are source-free Maxwell on a fixed Schwarzschild geometry, linear quantum evolution of its field modes, and the Born rule. The background is a vacuum solution of Einstein's equation, $G_{\mu\nu}=0$. The test field satisfies $dF=0$ and $\nabla_\mu F^{\mu\nu}=0$ on that background. The new calculation specifies the **observer**. The radial solution retains the outgoing amplitudes, then a finite set of detector modes decides which combinations become count probabilities. This replaces the previous detector input of a prescribed phase delay by the two complex scattering amplitudes computed from the wave equation.

The broader 109 program contributes a model of precision and aliasing, including the golden return law $|\langle\psi_j|\psi_{j'}\rangle|^2=109^{-(e-\min(e,1+v_{109}(j'-j)))}$ for its finite Weyl register. Here 109 sets a test grid in the impact parameter. The real wave transfer determines how fine a distinction the detector can resolve. [Golden return theorem and photon-orbit calibration](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md)

Use units $G=c=M=1$ in the solver, with dimensionless angular frequency $\omega M$ on the reported axes. Let $x=r+2\ln(r/2-1)$ be the normalized tortoise coordinate. For each angular multipole $\ell\ge1$ and either electromagnetic parity, the Maxwell radial master equation is

$$
\frac{d^2\psi}{dx^2}+\bigl[\omega^2-V_\ell(r)\bigr]\psi=0,\qquad
V_\ell(r)=\left(1-\frac{2}{r}\right)\frac{\ell(\ell+1)}{r^2}.
$$

For the time convention $e^{-i\omega t}$, set $\psi\sim e^{-i\omega x}$ at the horizon and $\psi\sim A_{\rm in}e^{-i\omega x}+A_{\rm out}e^{i\omega x}$ at infinity. The normalized scattering amplitudes are $\mathcal R=A_{\rm out}/A_{\rm in}$ and $\mathcal T=1/A_{\rm in}$. The conserved radial Wronskian gives $|\mathcal R|^2+|\mathcal T|^2=1$. This scattering problem keeps the two physical outcomes, an outgoing exterior mode and a horizon mode. [Electromagnetic scattering on Schwarzschild](https://arxiv.org/abs/0905.3339) · [Electromagnetic absorption on Schwarzschild](https://doi.org/10.1103/PhysRevD.75.104012)

For a normalized positive-frequency one-photon input $f(\omega)$ in one angular mode and an empty auxiliary incoming port, the exterior and horizon amplitudes are $g=f\mathcal R$ and $h=f\mathcal T$. Let $d_\tau(\omega)=f(\omega)e^{i\omega\tau}$ be the detector's temporal mode. The relevant probabilities and overlap are

$$
\begin{aligned}
P_{\rm ext}&=\|g\|^2,\qquad P_{\rm H}=\|h\|^2,\qquad
z(\tau)=\langle d_\tau,g\rangle,\\
P_{\rm mode}&=|z|^2,\qquad P_{\rm ext\perp}=P_{\rm ext}-P_{\rm mode},\\
P_\pm(\chi)&=\tfrac14\bigl(1+P_{\rm ext}\pm 2\operatorname{Re}[e^{-i\chi}z]\bigr),\qquad
P_{\rm erasure}=P_{\rm H}/2.
\end{aligned}
$$

The first two lines concern a photon sent entirely toward the black hole. The third concerns a photon split equally between the black-hole arm and a lossless reference arm, then recombined at a balanced beam splitter. Its two outputs are frequency-integrated probabilities per launched photon. The reference delay maximizes $|z(\tau)|$ over the searched range. A constant phase then finds the fringe extrema. Cauchy–Schwarz gives $|z|^2\le P_{\rm ext}$. Equality requires the entire return to have the reference's spectral shape and linear spectral phase up to a constant complex gain.

## Predictions for finite-bandwidth packets

Use $\ell=8$ and take $|f|^2$ Gaussian in positive frequency. The barrier has its maximum at $r=3M$, with $\omega_cM=\sqrt{72/27}\simeq1.632993$. The entrance and detector are prescribed angular modes at infinity. The numbers describe a single incoming excitation on a fixed, nonrotating background. Background photons, apparatus noise, and gravitational backreaction are outside this model.

| Center $\omega M$ | RMS bandwidth $\sigma_\omega M$ | Horizon | Any exterior mode | Matched temporal mode | Fringe contrast |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1.4900 | 0.03 | 1.5487% | 98.4513% | 98.3550% | 99.9480% |
| 1.6330 | 0.03 | 52.1362% | 47.8638% | 45.3592% | 91.0964% |
| 1.6330 | 0.08 | 51.2625% | 48.7375% | 39.1719% | 84.1583% |
| 1.7800 | 0.03 | 98.7942% | 1.2058% | 0.9666% | 19.4290% |

For the narrow packet at the peak, the detector's bright port swings from 3.2913% to 70.6406% per launch, and horizon erasure is 26.0681% in the two-arm setup. Widening the spectrum at the same center slightly *increases* the overall return and *decreases* collection in the specified temporal mode. Of the returned photons, 94.7673% match the calibrated temporal mode in the narrow case and 80.3732% in the broader one. A power read alone would miss that drop. A ray model that applies a sharp capture step separately to each incident frequency would give horizon probability $9.38\times10^{-7}$ for the $\omega M=1.49$ packet. The wave solve gives $0.015487$, measuring propagation through the barrier below its peak.

An independent angular read sends an equal coherent superposition of $\ell=8$ and $\ell=9$ modes with the narrow spectrum centered at the $\ell=8$ peak. The two angular ports have amplitudes $f(\mathcal R_8\pm\mathcal R_9)/2$. The original angular mode gets **67.2616%**, the orthogonal mode **6.5196%**, and the horizon **26.2188%**. A dephasing control that preserves both multipole powers yields **36.8906%** in each angular port with the same horizon probability. These port counts measure the cross term $\operatorname{Re}(\mathcal R_8\mathcal R_9^*)$ which the individual multipole powers discard.

## Where the 109 ray law stops tracking the wave

For a fixed multipole, use $b_{\rm eff}/b_c=\omega_c/\omega=1\pm109^{-e}$ to put frequencies on the two sides of the geometric capture threshold. The positive offset labels the escaping side of the ray calculation. The wave always retains both channels at finite frequency around this threshold.

| Depth $e$ | Horizon probability on ray escape side | Horizon probability on ray capture side | Reflection group delay on ray escape side, in $M$ |
| ---: | ---: | ---: | ---: |
| 1 | 40.58750% | 64.51930% | 20.79150 |
| 2 | 52.50063% | 52.72455% | 20.91650 |
| 3 | 52.61157% | 52.61363% | 20.91528 |
| 4 | 52.61259% | 52.61261% | 20.91527 |

The two sequences converge to the same central wave absorption probability, 52.61260%. The reflection phase derivative $d\arg\mathcal R/d\omega$ tends to $20.91527M$ in the specified tortoise-coordinate convention. Successive steps therefore cease to add a fixed delay at this multipole. The earlier $3\sqrt3 M\ln109$ travel-time increment describes geometric rays at a fixed matching sphere. The group delay here is the phase slope of a resolved outgoing wave mode. Its absolute value refers to the asymptotic time convention, while the convergence of successive differences is unchanged by a common constant delay. The wave crossover puts a physical resolution scale on the 109 refinement. [Earlier ray replay](ln109-and-logarithmic-geometry.md#photon-sphere-and-horizon-give-different-logarithms)

## Numerical evidence and reproduction

The solver uses DOP853 and an outgoing asymptotic series in inverse areal radius to fix complex phases at infinity. The finer grid has 433 frequencies. The coarser calculation uses 217 frequencies, an earlier outer match, a later horizon match, fewer asymptotic terms, and looser tolerance. Across the four packets, the horizon probability changes by at most $1.82\times10^{-10}$ between these settings. Flux closure was within $3.26\times10^{-11}$ for both multipoles. Integrating from infinity toward the horizon independently reproduced the complex transmission and reflection at five frequencies within $9.75\times10^{-13}$. With the potential switched off, spurious reflection was below $5.55\times10^{-15}$. The earlier reflectometry solver, with its separate asymptotic matching method and horizon-radius units, gave monochromatic horizon probabilities within $1.65\times10^{-10}$ at the three central frequencies. Prior radial solver ([archive reference 2](#research-archive-2)) · Archived report ([archive reference 1](#research-archive-1))

The archived run is mrun job **job-0c2c38b7a66b** on Beast's CPU under strict preflight. The local CPU smoke agreed with its four main horizon probabilities within $2.0\times10^{-15}$. Run schwarzschild_photon.py ([archive reference 3](#research-archive-3)) with Python, NumPy, and SciPy to emit the results as JSON.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/schwarzschild-photon.json`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2026-11-24/horizon-reflectometry/run.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/schwarzschild_photon.py`
