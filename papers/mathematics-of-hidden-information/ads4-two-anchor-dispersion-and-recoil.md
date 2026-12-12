# Two-anchor force dispersion, golden depth, and retuned recoil

A causal two-anchor spectral model reduces the between-pole force discrepancies of the earlier retuned fit by several orders of magnitude. It uses positive absorptive data and Euclidean force samples. The real-axis force, the driven contact positions, and the third golden depth are held out. A separate Gaussian recoil calculation shows which part of the deep-contact fluctuations the two force records leave unobserved. Force spectrum ([archive reference 1](#research-archive-1)) · Driven bulk read ([archive reference 2](#research-archive-2)) · Contact recoil ([archive reference 3](#research-archive-3))

## Fit absorption and predict dispersive force

Keep the retuned support, the scalar bath, and both physical boundary strings. Let the complex anchor displacement vector be \(X=(X_s,X_m)\), ordered shallow then main. Write \(K(\nu)\) for the three-contact admittance and \(B(\nu)\) for the two boundary-to-contact transmission columns built from the two string Dirichlet problems. Eliminating the contact displacement gives a symmetric boundary force matrix

$$
\mathsf F(\nu)=B^{\mathsf T}K^{-1}B-\operatorname{diag}(b_s f_s,b_m f_m).
$$

For real frequency the scalar radiation flux gives a positive semidefinite \(\operatorname{Im}\mathsf F_R(E)\) from the same mode fields. Quadrature uses the arctangent coordinate around each of the four archived poles to retain the narrow lines. Below the high-energy split \(E_b=15.5\), the saved positive matrix spectrum provides the dispersive kernel. Use a two-subtraction representation

$$
\mathsf F(\nu)=\mathsf F_0+\mathsf F_2\nu^2+
\frac{2\nu^4}{\pi}\int_0^\infty
\frac{\operatorname{Im}\mathsf F_R(E)}{E^3(E^2+\nu^2)}\,dE .
$$

The base-109 extrapolation fixes \(\mathsf F_2\) from small Euclidean frequencies. Four further Euclidean samples determine a positive high-energy spectral approximation. Divide the high-energy matrix measure by \(\prod_j(t+x_j)\) for \(t=E^2/E_b^2\) and the four known Euclidean \(x_j\) in those units. A base-109 solve recovers its first four matrix moments. The corresponding block Hankel pencil gives positive rank-one residues with effective energies 20.226, 20.743, 54.756 and 56.982. All are above the split. These are quadrature nodes for the tail. Absorption quadrature and moment solve ([archive reference 4](#research-archive-4))

Interpolate the square root of the positive sample matrices, after removing the narrow pole factors, to estimate absorption at held-out real frequencies. The real part then follows from the principal-value integral. There are no real-axis force targets in the Euclidean fit.

| Held-out \(\omega\) | Previous main-force error | New main-force error | New full matrix error |
| ---: | ---: | ---: | ---: |
| 4.0 | 28.3% | 0.49 ppm | 0.72 ppm |
| 5.8 | 599% | 40.8 ppm | 15.4 ppm |
| 7.8 | 23.3% | 6.29 ppm | 6.42 ppm |
| 8.8 | 121.7% | 59.5 ppm | 37.2 ppm |
| 14.9 | — | 1.13% | 1.18% |

The 14.9 row is a useful limit on the fitted spectral band. The large old relative error at 5.8 occurs near a small main-force real part. Three calibrations with 640, 1120 and 1760 spectral nodes retain the error reduction. Previous pole fit ([archive reference 5](#research-archive-5)) · New real-axis and complex-frequency holdouts ([archive reference 1](#research-archive-1))

## Match the boundary operator at low frequency

At zero frequency the shallow force drive has a nonzero translated scalar moment \(M_s=-0.246884\), while the retuned main drive cancels its corresponding moment. The scalar dipole read therefore starts with one normal-momentum power in the shallow amplitude and two extra powers in the main amplitude. The \(2\times2\) positive-frequency spectral matrix has diagonal powers 5 and 9, and cross power 7. The limit of the shallow coefficient is \(M_s^2/(30\pi^2)=2.05856\times10^{-4}\) in the Wightman convention \(\rho=\operatorname{Im}\mathsf F_R/\pi\).

The first spectral calibration used the same \(\omega^9\) stress coordinate for both anchors. Its shallow multiplier grew as \(\omega^{-2}\). Use two independent unit-normalized ABJM stress coordinates with order-zero and order-two spatial smearings. Their spectra start at \(\omega^5\) and \(\omega^9\). A lower-triangular factor maps them to the measured shallow and main force covariance. The off-diagonal multiplier vanishes as \(\omega^2\) and the two diagonal multipliers remain finite. On the recorded nodes below 0.05 the maximum multiplier decreases from \(1.16\times10^5\) to 0.22229. The new factors reproduce the same positive spectrum on every sampled node to \(4.47\times10^{-16}\) relative. As a result the factor change leaves the dispersive predictions intact. This construction uses the normalized two-point stress factors and a calibrated spectral filter. The native interacting loaded operator still needs its own derivation. Separate infrared stress smearings and factorization ([archive reference 6](#research-archive-6))

## The force powers are slots in the 109 root family

The shallow radiative force amplitude is one power of \(\omega\) before integrating phase space. The tuned cancellation delays the main amplitude by two powers. Their Gram matrix, including the common phase-space factor, starts at powers \(5,7,9\). Step the real frequency by \(\varphi\) and divide the read by the central \(\omega^7\). The diagonal entries then advance by \(\varphi^{-2}\) and \(\varphi^2\), while the mixed entry advances by 1. These are the three products of the two normalized amplitude multipliers \(\varphi^{-1},\varphi\). The previous depth bridge has the two outer roots. The force bridge adds the center, so first differences of its leading read obey the same golden recurrence as depth. With \(S\) denoting a ladder shift, the leading read obeys

$$
(S-1)(S^2-3S+1)R = (S^3-4S^2+4S-1)R = 0.
$$

Each fixed contraction of the spectral matrix obeys this equation at leading infrared order after removing \(\omega^7\). On the two base-109 golden branches \(r=11\) and \(99=-11^{-1}\), the roots are \((100,1,12)\) and \((12,1,100)\). Conjugation exchanges the two outer phases and fixes the center. Golden depth transfer ([archive reference 7](#research-archive-7)) · Existing golden bridge and solver ([archive reference 8](#research-archive-8))

The golden phase \(r=11\) and its inverse, decimal 10, have order 108. The base-six radix satisfies \(6^3=-2\) in the same field and \(6^3=2(109-1)\) as integers. In the published golden–Eisenstein quotient, \(3-\sqrt5-\sqrt{-3}\) has norm 109 and vanishes with the residues 21 and 91 for the two square roots. That quotient joins the decimal golden phase to the cubic fold by an order-nine multiplier. The ninth-root generator is exactly \(\zeta=6^{12}=-11^6=16\), and \(11^{12}=\zeta^2=10/6=38\). Thus for every odd power \(k\), the stride-six phase obeys

$$
-6\,r^{6k}=6\zeta^k\pmod{109}.
$$

The right side is the published indexing formula for the roots of \(T^9+8\). The force powers \(5,7,9\) occupy **slots \(5,7,0\)**. The other golden branch reverses the fold indices. Stepping by 18 samples the order-three subclock, where the same three powers cover **all** roots of \(T^3+2\) after the same rescaling. At stride nine, the centered phases are \(64,1,46\). The outer values are the two roots of \(T^2-T+1\) that already label the depth-18 primitive fold families. Published fold tables ([archive reference 9](#research-archive-9)) · Lattice quotient ([archive reference 10](#research-archive-10)) · Prime-power golden clock ([archive reference 11](#research-archive-11))

| Golden stride | Raw phases for \(5,7,9\) | What the modular samples determine |
| ---: | --- | --- |
| 1 | \(58,42,68\) | All three amplitudes |
| 6 | \(4,43,-1\) | All three, with fold roots \(85,69,6\) after multiplying by \(-6\) |
| 18 | \(64,46,-1\) | All three, with cubic roots \(52,51,6\) after the same rescaling |
| 27 | \(76,33,76\) | Two combinations. The difference between the outer amplitudes is invisible. |
| 54 | \(-1,-1,-1\) | Only the sum |

At stride 27 the exponent difference \(9-5=4\) closes the 108-clock and the two outer reads merge. A change \((a,b,c)\mapsto(a+d,b,c-d)\) leaves all such first-digit samples identical. The golden-root lift separates that example at the next base-109 digit. The digit solver recovers all three injected coefficients to four digits from steps \(0,18,36\) and predicts three further samples exactly. It also recovers the hidden difference by adding step 18 to the coarse steps 0 and 27. The first new spectral power \(11\) shares the cubic slot of \(5\), but occupies slot \(2\) in the ninth-root family. Four stride-six readings recover all four injected amplitudes and predict three held-out readings modulo \(109^4\). Among the five comparison primes, 61 and 151 also split the golden polynomial and recover three coefficients at unit stride. Only 109 has this \(3,2,1\) rank sequence at strides \(18,27,54\). Exact solver witnesses and prime controls ([archive reference 12](#research-archive-12)) · Comparison prime catalogue ([archive reference 13](#research-archive-13))

The shared phase audit also finds a coarser divisor stride that works for all four powers. At stride \(s\) the order of the first-digit clock is \(108/\gcd(108,s)\). The exponent labels \(5,7,9,11\) must occupy distinct residues of that order. Stride 12 gives order nine and distinct labels, while every larger divisor of 108 leaves a collision. The native digit routine recovers the injected coefficients \((17,-29,61,-8)\) from steps \(0,12,24,36\) and reproduces steps \(48,60,72\) modulo \(109^4\). This is a modular schedule for normalized force powers. The physical ladder below uses adjacent real-frequency ratios. Shared rank and held-out digit replay ([archive reference 14](#research-archive-14))

### The corresponding real-frequency check

Recompute the scalar flux at seven positive real frequencies \(\omega_n=\omega_0\varphi^n\). Use a single fixed mixture of the two force records for each ladder. The weights equalize the leading diagonal powers at the start using the earlier infrared calculation. The first three readings fix the three amplitudes. A second prediction includes the first correction and uses the first four. An even correction by two powers of \(\omega\) moves the three normalized exponents from \((-2,0,2)\) to \((0,2,4)\). It adds exactly one new root, \(\varphi^4\), whose residue on the 11 branch is 35. The same solver fits the real Vandermonde system using base-109 fixed-point elimination.

| Starting frequency | Leading maximum relative holdout error | With the \(\varphi^4\) root |
| ---: | ---: | ---: |
| 0.006 | 0.292% | 6.09 ppm |
| 0.012 | 1.16% | 97.1 ppm |
| 0.024 | 4.61% | 1,537 ppm |

Doubling the starting frequency grows the leading error by about four and the corrected error by about sixteen. Doubling the flux quadrature order changes the corrected maximum error on the middle ladder by less than \(8\times10^{-11}\) in relative units. Evaluating the same string modes by their regular series near zero removes avoidable cancellation in the tuned force. These real-frequency checks test the infrared force inputs on the reference-AdS support. The modular alias and repair concern the finite observer schedule. Together the checks give a readout control for testing whether a microscopic response carries the same leading and subleading channels. Native frequency sweeps and modular recovery report ([archive reference 12](#research-archive-12)) · Reproduction code ([archive reference 14](#research-archive-14))

### Test the three amplitudes in the ABJM stress spectrum

The powers alone leave a measurable distinction. Take the same unit-\(C_T\) stress coordinate with a common transverse test function \(f\). The two apertures \(f\) and \(-\Delta f\) multiply the Fourier amplitude by 1 and \(k^2\) before forming the covariance. The leading coefficients of the \(5,7,9\) terms are \(1/240,1/504,1/756\) in the adopted shear normalization. The squared coherence \(b^2/(ac)\) is exactly \(5/7\), invariant under separate scalar gains on the two channels. The retuned force flux gives \(0.997628\) at the lowest checked frequency. The simpler spatial-derivative coupling therefore gets the root support and fails the amplitude ratio. The archived one-port radial stress and scalar defect models each have a \(7\) law for their respective forces and supply separate microscopic controls. Radial ABJM coupling ([archive reference 15](#research-archive-15)) · Rank-one scalar defect ([archive reference 16](#research-archive-16))

Allow the main port to combine \(-\partial_t^2\) and \(-\Delta\) on the same stress field. Its \(\omega^2\) piece is parallel to the shallow port on each frequency shell, so it can increase coherence. The transverse derivative supplies the nonzero Schur complement. Fitting each real local coefficient through first order in \(\omega^2\) includes two more temporal derivatives and accounts for the new root. With coefficients determined at 0.006 and 0.012, the stress covariance predicts all three entries on the lowest ladder within 4.53 ppm for either sign of the spatial coupling. The middle and highest ladders have worst-entry errors of 74.1 and 1,189 ppm. This is a local effective coupling using the unit-normalized ABJM stress two-point function. The coupling constants come from the reference flux, and the interacting compact-state connected terms require additional data. Both derivative branches and all three held-out entries ([archive reference 12](#research-archive-12))

## Predict the driven depth from the two forces

Drive each boundary string with a fixed complex displacement. The causal model predicts its two forces at \(\omega=4\) and 7.8. Those two forces and the declared drives give the shallow and middle displacements through their physical string transmissions \(D_a=b_a(Y_a-f_a X_a)\). Close the unanchored deep contact with its independently specified zero-external-force equation. The base-109 solve uses the real and imaginary parts of these three simultaneous relations. Using the exact force records instead of the spectral prediction reproduces the bulk displacement to \(1.72\times10^{-14}\) absolute.

Use the reconstructed motion to form the scalar cloud and all four string currents at \(p=1.25\omega\). Their source-completed tensor response at the first two depths and their separately integrated scalar-tail correction predict the third shifted depth in the golden recurrence. The independent direct bulk run keeps the third aperture and the original 0.95 aperture held out. The third errors are 1.18 and 8.45 ppm, respectively. Omitting the source correction raises them to 98.2 and 34.4 ppm. At depth 0.95 the independent metric-action pairing and the constraint completion differ by at most 2.03 ppm of the native read. These figures describe the driven, resolved odd transfer on reference AdS at the two tested frequencies. Complex drives, two depth predictions and source terms ([archive reference 2](#research-archive-2))

## The fluctuating deep contact needs an extra read

For the quantized Gaussian scalar support with fixed anchor positions, the deep force equation contains an incoming scalar force. Each normal mode \(q\) drives the three contacts with amplitudes proportional to their distinct smeared sine transforms. Applying the retuned outgoing admittance to these three forces gives the linear recoil covariance. Projecting the deepest contact's amplitude on the span of the two complex force amplitudes leaves a strictly positive orthogonal residual. Independence follows from the disjoint scalar supports and uniqueness of the sine transform. The determinant-free projection computes the residual directly even when a resonance dominates both force records.

At frequency 5.8 the residual is 0.405% of the deep-contact spectral variance. It is 2.18% at 12.1. Over the measured band with the original Gaussian time window, the two force records leave \(1.4092\times10^{-16}\) of deep variance unresolved, about \(6.08\times10^{-12}\) of that window's total. The original window strongly weights the resonances. A fixed incoming scalar dipole with radial coefficient \(q\) would reduce the remaining variance to \(2.1654\times10^{-19}\) when this additional input channel is accessible. The orthogonal residual itself identifies the single matched bath mode that an ideal observer would need to keep. The independently calculated Gaussian force spectrum agrees with the causal force matrix, and the computed deep drive satisfies its inhomogeneous equation. This is the contact-motion contribution in the reference bulk model. The fluctuating metric, stress of the resolved scalar field, and loaded microscopic ABJM covariance supply further terms. All contact and force covariance matrices ([archive reference 3](#research-archive-3))

The separate radial ABJM model for the bead-and-string support has also made progress on the physical origin of the needed shear read. A positive radial coupling reproduces both exterior branches on that benchmark. The retuned three-contact support has two force channels with different infrared powers and a distributed scalar tail. Those data specify what a radial realization of this apparatus must reproduce. Radial stress bridge ([archive reference 17](#research-archive-17))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/abjm-retuned-force-dispersion/job-a17799b87883/report.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/ads-retuned-boundary-force-to-depth/job-0a239fb0adf3/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/ads-retuned-recoil-observers/job-583c747506c4/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/abjm_retuned_force_dispersion.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/ads4-retuned-common-poles-and-curvature.md#fit-the-retuned-force-instead-of-inheriting-the-bead-and-string-frequency`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-retuned-infrared-ports.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/ads4-abjm-golden-bridge-audit.md`
- <a id="research-archive-8"></a>Archive reference 8 · `obsidian/timestamps/2026/11/23/1338-ten-findings-from-the-golden-ratio-bridge-and-base-b.md`
- <a id="research-archive-9"></a>Archive reference 9 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#the-nine-root-bridge-to-the-decimal-radix`
- <a id="research-archive-10"></a>Archive reference 10 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md#one-quotient-carries-three-phases`
- <a id="research-archive-11"></a>Archive reference 11 · `obsidian/timestamps/2026/11/25/154135-what-iwasawa-theory-offers-the-base-109-observer-tower.md#the-golden-ladder-generates-the-109-adic-units`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/abjm-retuned-golden-roots.json`
- <a id="research-archive-13"></a>Archive reference 13 · `obsidian/timestamps/2026/11/25/130210-the-free-properties-of-the-base-109-observer-tower-a-measured-catalogue.md#what-is-owed-to-109`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/abjm_retuned_golden_roots.py`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/abjm-radial-stress-bridge.md#couple-a-positive-finite-interval-and-derive-the-force`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/abjm-rank-one-kinetic-defect.md#recover-the-low-frequency-law-and-test-the-full-force-read`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/abjm-radial-stress-bridge.md`
