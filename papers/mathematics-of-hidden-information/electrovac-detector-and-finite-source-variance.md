---
title: "Einstein–Maxwell detector calibration and finite-source quantum stress"
type: research-note
status: perturbative-result
date: 2026-11-25
tags: [hidden-information, einstein-maxwell, base-109, curvature, quantum-gravity]
---

# Einstein–Maxwell detector calibration and finite-source quantum stress

The existing vacuum solvers make three parts of the research program concrete. An exact Einstein–Maxwell solution calibrates a physical free-fall gradiometer. The 109-channel fermion model gives an exact stress variance at finite golden twist. ABJM localization gives an exact finite-rank comparison between two normalizations of the boundary curvature read. Each calculation has its own state and observer. Program write-up ([archive reference 1](#research-archive-1))

## A free-fall gradiometer on an exact Einstein–Maxwell solution

Reuse the exact null electromagnetic solution and add a harmonic transverse profile to the Brinkmann metric:
$$
\begin{aligned}
ds^2&=-2\,du\,dv+dx^2+dy^2+
 \big[-4\pi G_4 A(u)^2(x^2+y^2)+\kappa(u)(x^2-y^2)\big]\,du^2,\\
F&=A(u)\,du\wedge\big(\cos\theta(u)\,dx+\sin\theta(u)\,dy\big).
\end{aligned}
$$
The trace-free addition leaves $R_{uu}=8\pi G_4A^2$ and the two source-free Maxwell equations intact for arbitrary smooth $A,\theta,\kappa$. The original symbolic Ricci-tensor and Maxwell-stress routines verify the full equations on this extended family. $A=0$ gives the vacuum gravitational wave. $\kappa=0$ gives electromagnetic focusing with zero transverse Weyl contrast. Changing $\theta$ keeps the metric and all neutral free-fall records the same. A phase-marked electromagnetic reference can distinguish the hidden polarization by the earlier crossed-wave stress read. Existing electrovac solution and crossed reference ([archive reference 2](#research-archive-2)) · [Null electrovac nonuniqueness](https://arxiv.org/abs/1308.2323) · Symbolic replay ([archive reference 3](#research-archive-3))

Launch a central freely falling clock in the flat incoming region. Set $u=\tau$ on its axis and parallel transport the two marked transverse axes. Two neutral test masses follow $S_{\rm det}=-m\int d\tau$ with zero initial transverse velocities and equal initial arm lengths. Measure their separations $X,Y$ in the transverse screen of a common null phase, using the central clock to label that phase. The transverse metric on the screen is Euclidean. The exact geodesic equations for this quadratic profile are
$$
X''/X=-4\pi G_4A^2+\kappa,\qquad Y''/Y=-4\pi G_4A^2-\kappa
$$
as long as the arms stay clear of a zero. Hence the aperture average of $-X''/X+Y''/Y$ reads the signed electric Weyl difference $-2\kappa$. The corresponding sum $-X''/X-Y''/Y$ reads $R_{\hat0\hat0}=8\pi G_4A^2$. The finite time aperture is part of the target. For errors bounded by $\eta_X,\eta_a$ in an arm's separation and acceleration, its instantaneous curvature error is bounded by $(\eta_a+|X''/X|\eta_X)/(|X|-\eta_X)$ whenever $|X|>\eta_X$. A unit-integral positive switching weight transfers the bound to the smeared output.

The replay integrated the two armed geodesics at finite wave amplitude. At 257 clock samples the maximum absolute Weyl error was $2.8\times10^{-9}$ and the maximum Ricci error was $6.8\times10^{-9}$ in the declared units. The true Weyl difference was $-1.459156531$ for the positive-shear preparation with or without the electromagnetic source. Reversing the shear reversed the read. The electromagnetic-only case had zero Weyl difference and a Ricci sum of $0.331429251$. The smallest arm remained above $81.6\%$ of its launch separation. These errors compare the clocked finite-difference read with direct curvature on the same aperture. The instrument assumes ideal location and time data and a test-mass limit. Four preparations and refinement rows ([archive reference 4](#research-archive-4))

The same local coupling gives a candidate detector for the compact AdS shear. In four dimensions the spatial Weyl component $C_{\hat z\hat x\hat z\hat y}$ equals the off-diagonal electric component $C_{\hat0\hat x\hat0\hat y}$ in the common orthonormal frame. Half the electric tidal difference of arms oriented along $(\hat x\pm\hat y)/\sqrt2$ reads that component. The common cosmological-constant term cancels in the difference. Realizing the same space-time and depth aperture requires marked events with a common boundary reference. The nonlinear dressed implementation and the detector's own stress, clock noise, and readout noise remain open on the compact ABJM states. Target bulk observable ([archive reference 5](#research-archive-5))

## Exact finite-twist variance in the 109-channel model

In the existing massless Dirac loop of optical circumference $L$, take the step-27 golden holonomy $V^{27}$, where $V=-P_{11}$ on the 109 labels. Its quarter-turn phases have multiplicities $(27,27,28,27)$. Assign the 28 half-turns equal numbers of signed half-turn representatives and write the signed phase fractions as $u_j$. The interpolation has boundary twist $s u_j$ with antiperiodic spin structure. For $0\le s<1$, each channel is in the ground state of its twisted chiral sector with no occupied level crossing. In one chirality, $c=109$ and
$$
h(s)=\frac{1}{2}\sum_j(su_j)^2=\frac{83}{16}s^2.
$$
The finite-field calculation supplies the phase multiplicities. The physical idealization is a free conformal loop with an imposed unitary boundary condition. Golden holonomy and original Casimir calculation ([archive reference 6](#research-archive-6)) · Stationary reduced Einstein–Maxwell throat ([archive reference 7](#research-archive-7))

A local chiral stress read smeared by a real unit-integral test function $f$ along the null coordinate has mean and variance
$$
\begin{aligned}
\langle T[f]\rangle&=\frac{2\pi}{L^2}(h-c/24),\\
{\rm Var}(T[f])&=\left(\frac{2\pi}{L^2}\right)^2
\sum_{n\ge1}|\widehat f_n|^2
\left[2nh+\frac{c}{12}(n^3-n)\right].
\end{aligned}
$$
The first expression gives the earlier chiral stress $\pi L^{-2}[-109/12+(83/8)s^2]$. The second follows from the Virasoro norm of $L_{-n}|h\rangle$. An independent evaluation sums the squared particle–hole matrix elements across the $n$ levels that cross zero for each channel. For a channel of twist $s u_j$ this sum is $n(n^2-1)/12+n(su_j)^2$. The replay checks both formulas with rational arithmetic on the first twelve modes. [Smeared chiral stress and highest-weight states](https://arxiv.org/abs/1805.04281)

For a periodized Gaussian of width $\sigma$, $|\widehat f_n|^2=e^{-(2\pi n\sigma/L)^2}$. At fixed $c$ the resulting variance is exactly a vacuum term plus a finite-twist quadratic term, throughout $0\le s<1$. For fixed phase distribution and fixed aperture, the variance of the channel-averaged stress scales as $1/c$. The relative fluctuation of the total stress also depends on its mean.

| Twist $s$ | Mean in units $\pi/L^2$ | rms / absolute mean at $\sigma/L=0.12$ | rms / absolute mean at $\sigma/L=0.22$ |
| ---: | ---: | ---: | ---: |
| 0.0 | −9.0833 | 0.582 | 0.0356 |
| 0.5 | −6.4896 | 0.926 | 0.1979 |
| 0.9 | −0.6796 | 10.862 | 3.327 |

At $s=0.9$ the mean negative stress is small while the local smeared rms is larger than its magnitude at either width. The original archive used a doubled mean with the one-chirality variance, which gave the earlier ratio 5.43 at the narrower aperture. The table uses the one-chirality normalization of both formulas. At $s=\sqrt{218/249}$ the mean vanishes and any nonuniform aperture retains strictly positive variance. The uniformly averaged mode has zero variance on this energy eigenstate. In the spherical model the reduced radial stress is $t_{kk}=4\pi r^2T^{(4)}_{kk}$. At fixed background radius $r$, its contribution to the projected null Ricci source is $2G_4 t_{kk}/r^2$. Its variance at the same aperture follows by squaring that transfer factor. Propagating this source noise into a self-consistent moving-wall geometry requires the metric and wall response. The interacting charged sector and the compact ABJM stress four-point function are separate calculations. Original archived rows ([archive reference 4](#research-archive-4)) · Corrected replay ([archive reference 3](#research-archive-3)) · Reduced field equations ([archive reference 8](#research-archive-8))

## Finite-rank normalization of the ABJM boundary read

Keep the Fourier profile of the linear boundary stress smear fixed. Let $m_{\rm unit}$ and $v$ be the rank-independent coefficients after dividing the stress read by the exact $C_T$, so that its linear response is $m_{\rm unit}$ and its vacuum variance is $v/C_T$. This dependence is exact for the declared CFT observable because both results use only the stress two-point function. If the same shape is normalized by the sphere entropy instead, the read is multiplied by $\eta=\widetilde C_T/a^*$. Its response and variance obey
$$
m_{\rm sph}(N,k)=\eta\,m_{\rm unit},\qquad
V_{\rm sph}(N,k)=\eta^2\,\frac v{C_T(N,k)}.
$$
The signal-to-noise ratio is invariant under this overall calibration. Along the published mass deformation, $\eta=F''(0)/F(0)=1+3/(2kN)+O_k(\log N/N^{3/2})$ at fixed $k$. This establishes a finite-$N$ boundary correction to the read under sphere calibration. Identifying the read with the finite-$N$ bulk Weyl operator needs additional dynamics. Previous normalization check ([archive reference 9](#research-archive-9)) · [Localization and mass Ward identity](https://arxiv.org/html/2004.13603#S3)

An exact finite-rank check is available independently of the large-$N$ expansion. For the full rank-one $U(1)_k\times U(1)_{-k}$ theory, the one-particle trace gives $Z_1(m,0)=[4k\cosh(\pi m/2)]^{-1}$. Consequently $F(0)=\log(4k)$, $c_T=16$, and $\eta=\pi^2/[4\log(4k)]$. This example checks the two boundary normalizations at finite rank. The 109 free channels above determine a central charge in a two-dimensional stress model. $N$ here is the rank of a three-dimensional gauge theory. [One-particle localization trace, Eq. 3.5](https://arxiv.org/html/2004.13603#S3)

For the compact ABJM preparation, let $|1\rangle$ and $|2\rangle$ be the first and second derivatives of the unnormalized Euclidean ket at $\epsilon=0$, with the preparation's contact terms included. The vacuum stress expectation makes $\langle0|1\rangle=0$. Let $W$ be the fixed boundary read, $V_0=\langle0|W^2|0\rangle$, and $m=2\operatorname{Re}\langle0|W|1\rangle$. The coefficient of $\epsilon^2$ in its normalized variance is
$$
\langle1|W^2|1\rangle+\operatorname{Re}\langle0|W^2|2\rangle
-V_0\big(\langle1|1\rangle+\operatorname{Re}\langle0|2\rangle\big)-m^2 .
$$
This is the sourced, normalization-subtracted four-point integral needed for the compact states. In the displaced linear theory it vanishes. The follow-up computes it in the $k=1$ free ABJM factor for both compact sources and derives the pointer's reciprocal energy transfer. The interacting part requires the spin-two four-point data and the specified preparation. Free ABJM and dressed pointer ([archive reference 10](#research-archive-10)) · Compact read and variance scope ([archive reference 11](#research-archive-11))

## Replay

The symbolic field-equation check, free-fall trajectories, and chiral particle–hole calculation ran in one CPU job. The report includes source digests and an adjacent strict preflight receipt. Astra independently checked the finite-rank ABJM normalization against the localization formulas. Replay code ([archive reference 3](#research-archive-3)) · Report ([archive reference 4](#research-archive-4)) · Receipt ([archive reference 12](#research-archive-12))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/semiclassical-geometry-experiment-proposal.md`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/timestamps/2026/11/25/041025-what-gravity-cannot-read-in-a-light-pulse.md`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/electrovac_detector_and_109_variance.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/electrovac-detector-and-109-variance/job-8eaead75860e/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/finite-depth-weyl-recovery.md#boundary-observable-and-bulk-target`
- <a id="research-archive-6"></a>Archive reference 6 · `prime-spf-exploration/2027-03-18/four-dimensional-bridge/GOLDEN-HOLONOMY.md`
- <a id="research-archive-7"></a>Archive reference 7 · `prime-spf-exploration/2027-03-18/four-dimensional-bridge/MATCHED-CASIMIR-BRIDGE.md`
- <a id="research-archive-8"></a>Archive reference 8 · `prime-spf-exploration/2027-03-18/four-dimensional-bridge/LOADED-SCHWINGER-THROAT.md`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/boundary-curvature-recovery.md#dynamics-still-to-derive-on-the-same-sector`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/abjm-sourced-variance-and-dressed-detector.md`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/finite-depth-weyl-recovery.md#mean-fluctuation-and-reconstruction-bounds`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/electrovac-detector-and-109-variance/job-8eaead75860e/preflight.json`
