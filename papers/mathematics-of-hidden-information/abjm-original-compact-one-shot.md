# A base-109 solve on the original compact Weyl comparison

The original comparison uses two compact shear preparations, three depth windows, and readout times 0 and 0.60. Keep the spatial, temporal and radial smearing and the boundary-normal frame of that comparison. The shared Maxwell/ABJM one-shot solver recovers the mixed shear–load coefficient on this panel when given native readings. The available archive supplies the classical target. The corresponding loaded interacting finite-rank readings are absent, so the report leaves the quantum result empty. Original comparison ([archive reference 1](#research-archive-1)) · The existing phase and base-109 solver ([archive reference 2](#research-archive-2))

## Solve for the mixed coefficient

Let \(R(\epsilon,\lambda)\) be the expectation of the same relational curvature measurement in the loaded state prepared with the prescribed source amplitude \(\epsilon\). The leading target is \(c_{11}=[\epsilon\lambda]R\). Use \(\epsilon_* =0.02\), \(\lambda_*=0.001\) and the signed readings at \(\epsilon=\pm a\epsilon_*\), \(\lambda=b\lambda_*\) with \(a=1,2,3,4\) and \(b=0,1,2,3\). This remains within the original comparison's maximum source amplitude 0.08 and benchmark load 0.003. Define

$$
Y_{ab}=\frac{R(a\epsilon_*,b\lambda_*)-R(-a\epsilon_*,b\lambda_*)}{2a\epsilon_*}.
$$

Take the constant coefficient in \(a^2\) and the linear coefficient in \(b\). The two transposed Vandermonde solves give

$$
A=(8/5,-4/5,8/35,-1/35),\qquad
B=(-11/6,3,-3/2,1/3),\qquad
\widehat c_{11}=\lambda_*^{-1}\sum_{a,b}A_a B_b\,Y_{ab}.
$$

The determinant residues are 17 and 12 in \(\mathbb F_{109}\). The existing digit lift recovers both sets of rational weights and they pass an exact forward check over \(\mathbb Q\). The solve is exact for odd source powers through seven and load powers through three. For a Taylor expansion, the first terms that leak into the result are \(-576\,\epsilon_*^8c_{91}\) and \(6\,\lambda_*^3c_{14}\). A physical finite-amplitude estimate still needs a truncation check. Independent equal-rms raw read errors are amplified by \(2.240\times10^5\) in the extracted coefficient, using the declared amplitude units. Weights, exact aliases and noise propagation ([archive reference 3](#research-archive-3))

The source-sign difference removes a source-independent static offset. The same measurements, if they also record the variance, recover the even source-power coefficient \([\epsilon^2]\operatorname{Var}C\) at each load. Use the coefficient of \(a^2\) in the sign-averaged variance. The first leak into this coefficient is \(820\,\epsilon_*^6[\epsilon^8]\operatorname{Var}C\). The load derivative applies to this variance coefficient as well.

An absolute loaded calibration still matters. For example, multiplying the curvature operator at load \(\lambda\) by \(1+a\lambda/C_T\) preserves its empty calibration and changes \(c_{11}\) by \(a[\epsilon]R(\epsilon,0)/C_T\). That is a conditional ambiguity of a calibration specified only at zero load. A microscopic prescription for the operator or an independent absolute gain calibration at load fixes it.

## Keep a test that a common gain cannot fake

Let \(m_t(\lambda)=[\epsilon]R_t\) for one source profile and depth. The cross ratio

$$
\frac{m_{0.60}(\lambda)m_0(0)}
     {m_{0.60}(0)m_0(\lambda)}-1
$$

cancels any common multiplicative gain between the two read times, even if the gain depends on load. Its first-order coefficient is \(c_{11}(0.60)/m_{0.60}(0)-c_{11}(0)/m_0(0)\). The base-109 solve applied to the archived classical target gives these first-order changes at the benchmark load, in parts per million.

| Depth | Compact pulse | Signed pair |
| ---: | ---: | ---: |
| 0.40 | 892 | 1,105 |
| 0.65 | 934 | 1,128 |
| 0.95 | 584 | 722 |

Thus the known classical target changes its time dependence at every original depth. This is a necessary check for a future microscopic result even when its overall gain is unknown. It does not replace the absolute mixed coefficient or give the interacting quantum measurements. Classical reference and refinement spans ([archive reference 4](#research-archive-4)) · Decoded time contrasts ([archive reference 3](#research-archive-3))

The next calibration control allows a common gain plus a leading time-reflection-even derivative term. In the test use \(a\,m_t(0)+b\,\partial_t^2m_t(0)\) as the load correction, with separate \(a,b\) at each depth. The derivative follows by inserting \(-\omega^2\) into the exact unloaded stress spectral transfer. Fit \(a,b\) in base 109 using only the two compact-pulse reads. Then predict the signed pair at its two original times.

| Depth | Fitted gain \(a\) | Fitted derivative coefficient \(b\) | Signed-pair error at 0 | Signed-pair error at 0.60 |
| ---: | ---: | ---: | ---: | ---: |
| 0.40 | 0.0018003 | 0.0008135 | −262 ppm | −302 ppm |
| 0.65 | 0.0019421 | 0.0020954 | −294 ppm | −445 ppm |
| 0.95 | −0.0033236 | −0.0006545 | +203 ppm | +372 ppm |

Errors are relative to the signed unloaded mean in each held-out row. The deeper residuals keep their signs throughout the sampled classical refinement ranges, even when the training and held-out ranges vary independently. At depth 0.40 the time-zero range includes zero, and the time-0.60 range comes close to zero. This rules out the tested two-term calibration explanation in the deeper classical apertures. The result does not exclude general detector corrections and assigns no measured finite-rank coefficient to them. Clock controls and held-out error ranges ([archive reference 3](#research-archive-3))

## What enters the native quantum solve

In the proposed ABJM impurity, the loaded stress variation contains the connected metric four-point functional \(\tfrac12g^2\operatorname{Tr}[D B^* W_0^{(4)}[u,v]B]\), with the metric scheme and lower derivatives fixed as in the impurity derivation. The contracted defect and the two original external smears set its actual integration kernel. The available localization result gives a different integral of the stress multiplet, and the numerical conformal bootstrap constrains parts of the OPE spectrum. Neither supplies the needed loaded readings. The resonant impurity also needs a stable microscopic load. Once such a detector and its renormalized relational operator are specified, the same solve accepts directly evaluated \(R\) values without using the classical comparator on the quantum side. Loaded stress derivation ([archive reference 5](#research-archive-5)) · [Finite-rank bootstrap and its integrated constraint](https://arxiv.org/html/2412.14094) · [Protected Wilson-loop localization](https://arxiv.org/abs/2602.10196)

## The pole calibration leaves a finite detector ambiguity

Let $\tau$ be the marked receiver's proper clock, $X=-D_\tau^2/\Omega^2$, and $x_\star=(\omega_\star/\Omega)^2$ for the calibrated complex pole. Use two real response polynomials

$$
P(x)=x(x-1)^2[(x-x_\star)(x-\bar x_\star)]^2,\qquad xP(x).
$$

At load order $\lambda$, the finite readout change $\lambda[\kappa_0P(X)+\kappa_1XP(X)]W^{(1)}$ uses the same marked clock and acts locally on the time argument of the linear Weyl read $W^{(1)}$, before time smearing. Both real polynomials vanish at zero and have double zeros at the real on-shell point, at the archived second-sheet pole, and at its conjugate. The change preserves the unloaded linear calibration, the stationary mean, and the calibrated pole data. It leaves every separated bare ABJM correlator unchanged. These are finite readout choices, and their coefficients can be assigned a factor vanishing in the classical limit. Thus a complete separated contour would still leave an ambiguity under the observed detector calibration. [Calibrated pole and first band](abjm-stable-pole-and-lapse.md#restore-the-mixed-pole-and-the-original-deep-read)

On the original compact profiles and all twelve apertures, apply the polynomials directly inside the unloaded stress spectral integral. Multiplying the resulting linear expectations by $\lambda$ supplies their shifts in $[\epsilon\lambda]\langle W\rangle$. For the compact pulse at depth $0.95$ and time zero, the two mixed-coefficient shifts per unit detector coefficient are $-2.56106\times10^{-5}$ and $-3.28357\times10^{-6}$. These correspond to $-7.68318\times10^{-8}$ and $-9.85070\times10^{-9}$ at load $0.003$ per unit source. All twelve rows reproduce each shift under the original exact signed one-shot weights. Together with the original gain and clock-derivative directions, the two new response columns have rank four, with smallest singular value $0.00857$ after unit-column scaling. Original-aperture audit and quadrature refinement ([archive reference 6](#research-archive-6))

In this two-coefficient model, subtract the detector's reference transfer at two distinct frequencies where $P(x)\ne0$, and divide the residuals by the load and $P(x)$. The two residuals are $\kappa_0+x\kappa_1$ and the normalized determinant is $x_2-x_1$. At $\omega/\Omega=1/2,5/4$, the raw condition number is 3.35. The golden inverse and the existing digit solver recover the injected control on both branches modulo $109^4$ and verify the $2/3$ frequency. The physical coefficients still need matched detector data. Implementation and held-out matching read ([archive reference 7](#research-archive-7)) · [Independent cubic detector example](abjm-finite-rank-golden-contour-inverse.md#calibrate-a-marked-receiver-contact-on-the-original-sources)

### A normalized three-frequency detector check

For the same marked calibration, write $s(x)$ for the reference-subtracted detector response divided by the calibrated load and $P(x)$. The two retained detector terms give $s(x)=\kappa_0+\kappa_1 x$. At the three archived frequencies $1/2,5/4,2/3$ in units of $\Omega$, the held-out prediction error is

$$
d=s(4/9)-\frac{23}{27}s(1/4)-\frac{4}{27}s(25/16).
$$

This vanishes for every affine $s$. A third term $\kappa_2X^2P(X)$ gives $d=-1127\kappa_2/5184$. The three settings are minimal for this specific check. With two distinct $x$ values an affine function can match both readings of any quadratic. If the normalized readings have absolute errors at most $\delta$ and an independent material calculation gives $|s''|\le M_2$ across the interval, interpolation gives the sharp bound $|d_{\rm observed}|\le2\delta+1127M_2/10368$. A constant second derivative and suitable signs of the read errors attain the bound.

On the saved absolute design, the contrast on the unnormalized reads per unit load uses weights $(-19.1529737,-2.9907582,76.5670531)$. The weights annul the two archived detector columns to $1.2\times10^{-16}$. Their absolute sum is $98.7108$, the worst-case gain for equal absolute errors on those raw readings. The replay uses injected controls. The independent response bound and physical calibration still have to be supplied on the loaded detector. Archived design ([archive reference 6](#research-archive-6)) · Derivation and replay summary ([archive reference 8](#research-archive-8))

## A single additional read tests the compact Weyl contrast

Allow the gain, second clock derivative, $P(X)$, and $XP(X)$ coefficients to vary independently with depth. Within one depth, take them to be shared by the two source preparations and the two read times. Let $N$ be the four response columns divided rowwise by the unloaded Weyl read, and let $c$ be the classical mixed response in the same relative units at the benchmark load. The model for the four relative compact reads is $y=N\theta+\alpha c$, with $\alpha$ the amplitude of the fixed classical response shape. This models a particular response shape and a restricted detector family.

The base-109 lift gives rank four on the digit-rounded response at each depth. The nonsingular leading determinants are 57, 86, and 13 modulo 109 at depths 0.40, 0.65, and 0.95. The real unit-column condition numbers are 963, 1721, and 424. Inserting $\theta=N^{-1}c$ reproduces all four original classical readings at each depth to within $5\times10^{-11}$ ppm on the sampled matrices. The compact scan alone therefore leaves $\alpha$ free in this model. This explicit fit includes the two pole-blind directions missing from the earlier gain-and-clock check.

An independent, matched off-pole detector calibration adds a read $z=h^\mathsf{T}\theta+\alpha z_c$, with $h=(1,-\omega^2,P(x),xP(x))^\mathsf{T}$ and $x=(\omega/\Omega)^2$. Here $z_c$ is the physical response of this calibration arm after the reference subtraction. If the arm isolates the detector, $z_c=0$. Solving $N^\mathsf{T}w=h$ gives the contrast

$$
w^\mathsf{T}y-z=\alpha\bigl(w^\mathsf{T}c-z_c\bigr).
$$

The augmented matrix gains one rank exactly when the parenthesis is nonzero. The four compact reads require at least one additional constraint to identify $\alpha$. This one read identifies the scalar $\alpha$ within the linear model. More detector terms or a free physical response in the calibration arm require further information.

At depth 0.65 and $\omega/\Omega=1/2$, the weights in compact-pulse time order followed by signed-pair time order are $(33.99034,-18.36581,-22.79275,8.16822)$. A detector-only explanation of the four classical central values predicts an off-pole relative shift of $-9206$ ppm. Across the independent box formed by the archived classical refinement spans it predicts $[-12986,-5450]$ ppm. For comparison, the same frequency at depth 0.95 gives $[-4623,-1595]$ ppm, and the span at 0.40 contains zero. At depth 0.65, if the reference-subtracted physical calibration response is zero and the sampled design is exact, equal absolute error below 64.6 ppm on each of the five relative reads preserves the sign across the sampled box. In general, charge $\eta_z+\sum_i |w_i|\eta_i$ for measurement errors and bound the transfer error $|(h^\mathsf{T}-w^\mathsf{T}N)\theta|$ separately. The 64.6 ppm is a design budget from sampled classical grids. A physical test needs calibrated transfer, the loaded interacting stress contour, and the same dressed detector in both arms. Exact lift and real forward checks ([archive reference 9](#research-archive-9)) · All frequencies and spans ([archive reference 10](#research-archive-10))

### A third pole-blind correction challenges the first calibration

Applying $X^2P(X)$ inside the compact Weyl integral adds an independent column after including the half-resonance read. A pure detector response in this five-term family matches all four original readings and gives zero at half resonance. Integrating that combined response in the native compact Weyl kernel confirms all four readings at every depth within $0.000730$ ppm on both quadrature orders 56 and 80. The fitted five-term response then predicts the following second-sideband shifts at two-thirds resonance.

| Depth | Central detector-only shift (ppm) | Sampled classical span (ppm) | Equal absolute error budget (ppm) |
| --- | ---: | ---: | ---: |
| 0.40 | −11,282 | [−24,716, 1,859] | 0 |
| 0.65 | −142,579 | [−202,046, −83,678] | 63.5 |
| 0.95 | +3,203 | [+2,137, +4,363] | 39.6 |

The budgets apply to the sampled five-term comparison with detector-only calibration arms and known transfer. The deeper control reverses the predicted sign and uses less than one twenty-fourth of the sum of absolute read weights at depth 0.65. A still more general detector response needs independent constraints from its physical implementation. Experiment source ([archive reference 11](#research-archive-11)) · Rank certificates, both sidebands and forward quadratures ([archive reference 12](#research-archive-12))

There is also an exact limit for calibration at any finite set of frequencies. Suppose the permitted finite readout terms include arbitrary polynomials in $X$. Form a nonzero real polynomial $Q$ containing the roots of $P$ and the additional calibration points, with enough multiplicity to preserve every measured derivative. At an original aperture, let $d\mu(x)$ be the signed frequency measure for the linear response. It is absolutely continuous, and the Gaussian time aperture gives $\int e^{b x}|d\mu(x)|<\infty$ for some $b>0$. If every term $Q(X)X^n W^{(1)}$ left that aperture unchanged, all the moments of $Q\,d\mu$ would vanish. Its Laplace transform is analytic around zero, so it would vanish identically and Fourier uniqueness would give $Q\,d\mu=0$. Absolute continuity and the finite root set of $Q$ would then give $d\mu=0$. The original compact aperture has a nonzero linear response. Thus some finite polynomial that preserves the entire calibration still changes the mixed read. Sufficiency of a finite frequency calibration requires a specified response class or an independent bound on the omitted response.

[Known separated contour on all twelve apertures](abjm-loaded-four-point-cuts.md#carry-the-dimension-six-families-through-the-loaded-contour)

Executable solve ([archive reference 13](#research-archive-13)) · Raw comparator and empty quantum result ([archive reference 3](#research-archive-3))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/ads4-compact-curvature-probe-experiment.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/compact-curvature-phase-and-material-closure.md#use-the-same-one-shot-solver-as-maxwell`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-mixed-one-shot.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/ads-tether-full-classical-summary.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/abjm-loaded-impurity-renormalization.md`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-detector-matching.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/abjm_loaded_detector_matching.py`
- <a id="research-archive-8"></a>Archive reference 8 · `obsidian/research/2026-11-30-physics-lattice-cheatsheet.md#two-direct-tests-of-mechanism-transfer`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/abjm_detector_contrast.py`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/abjm-detector-contrast.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/abjm_off_pole_holdout.py`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/abjm-off-pole-holdout/job-8ea3a3dbb31e/report.json`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_mixed_one_shot.py`
