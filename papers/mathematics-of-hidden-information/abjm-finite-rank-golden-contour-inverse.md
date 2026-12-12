# Finite-rank ABJM cubic contour and the golden moment inverse

The follow-up evaluates both branches with the free and interacting stress-family contributions on the same positive gaps. It gives the separate normalization correction for the minimum-gap ket and tests sharp cross-record bounds on the base-109 phase bank. [Matched rank-two calculation and recovery theorem](abjm-finite-rank-cubic-theorem.md)

The cubic response of the original compact shear contains a finite-rank contribution from the complete interacting stress conformal family, which can be computed with separated stress three-point Ward data. The remaining contour can be written as a matrix-valued moment problem in ordinary real arithmetic. A golden Laplace schedule gives an alternative to the complex companion phase for resolving a second base-109 digit. It recovers the archived five-port spectral bank using four real Euclidean delays per first-digit label. An explicit positive spectral pair identifies what remains ambiguous when the support within a label is larger. Moment and digit inverse ([archive reference 1](#research-archive-1))

## The finite-rank target and its four quadratures

Use the original two compact Euclidean shear sources in the interacting factor of \(U(2)_1\times U(2)_{-1}\), with \(C_{T,i}=2/\pi^2\) in the position-space convention. Keep the existing Weyl stress filter with total rank-two normalization. Write the ket before normalization as

$$
|\Psi\rangle=|\Omega\rangle+\epsilon u|\chi\rangle
 +\epsilon^2u^2|\zeta\rangle+\epsilon^3u^3|\omega\rangle+\cdots,
\qquad u=e^{i\theta}.
$$

The \(j\)-insertion states are the original Euclidean time-ordered source integrals. For a vacuum-subtracted Hermitian read \(W\), use \(w=\langle\Omega|W|\chi\rangle\), \(d=\langle\Omega|\zeta\rangle\), \(n=\langle\chi|\chi\rangle\) and \(\langle\Omega|\chi\rangle=0\). Dividing the numerator by the norm gives the exact cubic read

$$
[\epsilon^3]\langle W\rangle
 =2\operatorname{Re}(u\,B_1+u^3 B_3),\qquad
\begin{aligned}
B_1&=\langle\chi|W|\zeta\rangle-nw-d\bar w,\\
B_3&=\langle\Omega|W|\omega\rangle-dw .
\end{aligned}
$$

This is the normalized connected-contour formula. For the full renormalized curvature operator, the metric-dependent detector vertices and any local terms in the source preparation also enter. Their coefficients are part of matching the receiver. The free and interacting factors add at the level of connected stress correlators, and the isolated interacting \((B,2)\) contribution is zero. The protected \((B,+)\) coefficient is \(64/5\), with the mixed-mass derivative independently fixed by localization. These values constrain the contour and leave the unprotected spinning contributions to be supplied. Finite-rank factor and exact mass derivatives ([archive reference 2](#research-archive-2)) · [Leading curvature and receiver normalization](receiver-stress-and-finite-rank-observers.md#isolate-the-data-that-fix-the-finite-rank-curvature-read)

Time reversal sends a real Euclidean source with phase \(\theta\) to one with phase \(-\theta\). For the time-even stress and curvature component, it sends \(W(t)\) to \(W(-t)\). Thus \(B_j(-t)=\overline{B_j(t)}\), and the two sine quadratures are exactly zero at time center zero in a symmetric aperture. They require a nonzero-time read. At general time the nine-root clock resolves all four quadratures. Ticks \(0,3,6\) lose the \(\sin(3\theta)\) amplitude, and adding tick 1 restores it. On the time-zero slice ticks 0 and 3 already give linearly independent cosines. This prediction follows from the symmetry of the preparation and read. Exact phase observer ([archive reference 3](#research-archive-3))

## Evaluate the separated interacting stress cut

Insert the projector onto the complete stress conformal family at the cut after two ket source insertions. Choose Euclidean source times \(a>b>c>0\) for the same-branch term and a separate bra time \(d>0\) for the mixed term. If \(E_0,E,E_2\) are the three intervening energies, the respective propagators are

$$
\exp[-(a-b)E_0-(b-c)E-cE_2],\qquad
\exp[-(a-b)E_0-bE-dE_2].
$$

The left pair \(SS\) and right pair \(WS\) or \(SW\) share one central momentum. At that momentum the two stress polarizations have Gram matrix \((\pi C_T/48)q^3I\). Contract the two separated \(TTT\) amplitudes against its inverse. The \(\mathcal N=8\) Ward identity fixes their shape and normalization. The result, in the total-stress Weyl read, has the interacting/free calibration factor \(4/7\) relative to the free calculation with its own \(C_T\). To average the four laboratory shear vertices over the common direction, contract their spin-two components in all three pairings and divide the sum by eight.

This gives a definite projected contribution to \(\langle\chi|W|\zeta\rangle\) and \(\langle\Omega|W|\omega\rangle\). Evaluate it with fixed positive separation between adjacent same-branch source insertions, keeping the \(\delta=0.12\) and \(0.24\) records distinct. The normalized disconnected terms do not belong to this middle stress-family cut. A full contour must include them, other conformal families, and local preparation and detector terms. [Original Ward tensor and regulated cut](abjm-loaded-four-point-cuts.md#separate-the-exact-four-point-pieces) · Compact cubic cut implementation ([archive reference 4](#research-archive-4))

The first three grids and an independent importance-sampled refinement use the same stress projector. The refinement draws Euclidean times directly on the ordered simplexes and changes variables in all three energy integrations. The table gives the real, mixed-branch coefficient at \(t=0\), minimum gap \(0.12\), in units \(10^{-9}\). The displayed uncertainty is the fine-grid standard error across six independent scrambles.

| Preparation | Depth | Middle grid | Fine grid |
| --- | ---: | ---: | ---: |
| Compact pulse | 0.40 | \(-0.949\) | \(-1.108\pm0.167\) |
| Compact pulse | 0.95 | \(-14.013\) | \(-16.357\pm4.467\) |
| Signed pair | 0.40 | \(+0.592\) | \(+1.210\pm2.560\) |
| Signed pair | 0.95 | \(+41.016\) | \(+25.971\pm63.657\) |

The compact mixed term stays negative in all three importance panels at the listed depths. The signed-pair errors overlap zero. The same-branch term is substantially noisier and can change sign under refinement. At time center zero the largest imaginary part on the finest grid is \(2.53\times10^{-20}\), consistent with the time reversal prediction. The phase decoder reproduces the generated nine-tick read to \(2.65\times10^{-19}\) absolute on that grid. This last comparison tests the arithmetic on the computed cut. The integration error is set by the scrambles, cutoff and separation comparisons. Initial three-grid run ([archive reference 5](#research-archive-5)) · Importance-sampled run and all aperture rows ([archive reference 6](#research-archive-6))

An independent calculation splits the middle invariant velocity \(q/E\) into four strata with common boundaries \(0,0.03,0.10,0.30,1\). For the compact pulse the summed mixed-branch estimates at \(0.40\) and \(0.95\) are \((-2.33\pm0.49)\times10^{-9}\) and \((-39.7\pm9.8)\times10^{-9}\). These agree in sign with the importance run and differ by more than a factor of two in central magnitude. The largest same-branch errors in this diagnostic persist for \(q/E>0.10\). Cutting out near-null velocities would leave much of the observed integration difficulty. Independent velocity strata and raw scrambles ([archive reference 7](#research-archive-7))

The independent pair calculation implements the ordinary Gram factorization as an integration method. At each middle energy and invariant velocity, average the two three-point fibres independently before taking their product. The two sides retain their separate Euclidean weights and the common laboratory spin angle. Four inner scrambles and three outer quadratures give compact mixed estimates of \((-1.065\pm0.317)\times10^{-9}\) and \((-17.31\pm5.42)\times10^{-9}\) at the same two depths and gap 0.12. These agree with the importance-sampled results within the reported standard errors. The signed-pair means remain small compared with the uncertainties. The factorized run concerns the mixed branch. For the same branch an extra integral on the late ket time must keep the factor \(b-c\) in the common middle propagator. Separately averaged fibre implementation ([archive reference 8](#research-archive-8)) · Three-grid factorized cut ([archive reference 9](#research-archive-9))

### Keep the late insertion in the same-branch inverse

Fix the late time \(c\), the middle energy \(E\), and its momentum. The left pair now averages \(a>b\ge c+\delta\) with weight \(e^{-(a-b)E_0-(b-c)E}\). Independently average the right source and Weyl-read pair with weight \(e^{-cE_2}\). The Gram product uses those two separately computed fibres. Integrating it over \(c\) after the contraction retains the ordered kernel. This is a direct way to apply the measured pair transfer to the same branch. If \(L(c)\) is the left fibre, then \(L(c)-e^{-Eh}L(c+h)\) isolates the strip \(c+\delta\le b<c+h+\delta\) exactly. Choosing \(Eh=\log\varphi\) makes its inverse the one-sided golden difference. The experiment uses the variable switching surfaces directly so that the physical \(c\) integral is common to all energies.

For the compact pulse at time zero the separately averaged same-branch \(B_3\) is negative at all three depths, on all three new grids and at both separations. At \(\delta=0.12\) the finest values at depths 0.40 and 0.95 are \((-3.419\pm0.453)\times10^{-7}\) and \((-2.189\pm0.298)\times10^{-6}\); at \(\delta=0.24\) they are \((-1.476\pm0.167)\times10^{-9}\) and \((-9.443\pm0.983)\times10^{-9}\). The displayed errors are scramble standard errors. Changing the two finest cutoffs and quadratures shifts the central amplitudes by up to 76% relative to the middle grid. The original unfactored estimates were noisier and included inconclusive or opposite central signs. At \(\delta=0.24\) the signed pair is positive at the three depths in the factorized panels, while its \(\delta=0.12\) estimates remain unresolved. The large gap dependence and the cutoff movement preclude a renormalized coincident-contour value from these estimates. Same-branch implementation ([archive reference 10](#research-archive-10)) · All phases, cutoffs, and aperture rows ([archive reference 11](#research-archive-11))

### Close the regulated free factor in the ordinary domain

The rank-one free factor has a Gaussian state under the declared quadratic stress source. Leave the mode regulator fixed and write the Gaussian graph as \(Z=\epsilon uZ_1+\epsilon^2u^2Z_2+\epsilon^3u^3Z_3+\cdots\). With the Euclidean drift \(\mathcal D Z=-\{H_0,Z\}\) in the pair indices, the source parts of the three equations are \(B\), \(AZ_1+Z_1R\), and \(AZ_2+Z_2R+Z_1D Z_1\). The dual pair block is \(D=B^*\) for the scalar graph and \(-B^\dagger\) for the occupied-subspace fermion graph. These are the differentiated equations of the finite-source Gaussian solver. In the scalar normalized anomalous covariance the cubic term is \(u^3Z_3+u Z_1 Z_1^\dagger Z_1\). The fermion upper-to-hole covariance gives the opposite sign for the second term. The number-preserving covariance supplies the \(u\) cross product of \(Z_2\) with \(Z_1^\dagger\). These terms give both cubic quadratures with every regulated free excitation sector included.

Apply the golden transform to the stress operators by preparing three weighted aperture operators \(\widetilde W_i=\sum_j\varphi^{-|i-j|}W_j\). Evolve the state in ordinary variables and read those operators. The bidiagonal inverse recovers the unmixed cubic coefficients within \(8.69\times10^{-19}\) absolute across all three grids. At held-out phase \(0.37\) on the small grid, direct finite-strength Gaussian propagation agrees with the cubic prediction with relative error \(8.00\times10^{-4}\) at strength 0.4. Halving the strength from 0.8 reduces the absolute residual by a factor 30.6, consistent with a fifth-order remainder. The modular gap-54 read still has the exact common-amplitude kernel. Adding the step-27 operator yields full rank and recovers the three injected amplitudes modulo \(109^4\) on both branches.

The largest box and cutoff in this run give \(B_1=-2.116\times10^{-9}\) and \(B_3=-2.252\times10^{-6}\) for the compact pulse at \(z=0.40,t=0\), using the free factor's \(3/7\) share of the total stress normalization. Values change appreciably across the mode regulators. This is the entire cubic response in the specified regulated free sector. The interacting stress projection uses positive Euclidean separations, so its coefficients refer to a different integration domain. Gaussian and golden calculations ([archive reference 12](#research-archive-12)) · Three regulated graphs and held-out phase ([archive reference 13](#research-archive-13))

## The regular-domain inverse is a matrix moment problem

For fixed outer Euclidean delays and external smears set \(v_i=A_i|\Omega\rangle\), and let \(P_E\) be the spectral projection of the middle Hamiltonian. The positive matrix-valued measure is \(\mu_{ij}(I)=\langle v_i,P_E(I)v_j\rangle\) for each energy interval \(I\). Apply positivity to this full Gram before any disconnected subtractions. The full three-energy kernel is obtained by retaining the two outer energy projectors too. It carries exactly the variables in the two ordered exponentials. Archived interacting spectral bank and three-cut extension ([archive reference 14](#research-archive-14))

With step \(h>0\), the Euclidean readings \(L(nh)=\int e^{-nhE}\,d\mu(E)\) are ordinary moments of \(x=e^{-hE}\in[0,1]\). On a finite band \(0\le E\le E_\ast\), choose \(h=\log\varphi/E_\ast\) to get \(x\in[\varphi^{-1},1]\). The same change of variables in each energy slot turns the three-cut inverse into a multivariate Hausdorff moment problem. All moments determine a finite measure, since polynomials are dense on the compact cube and the statement applies entry by entry. A target with a known continuous weight can also be evaluated from moments directly, without reconstructing the density. [Original Hausdorff moment problem](https://geodesic.mathdoc.fr/item/MZ_1921__9_167613/)

For a complex delay \(s\) let \(\nu=s/h\), \(y=1-x\) and \(D_n=\int y^n\,d\mu\). The ordinary inverse for the propagated read is

$$
L(s)=\sum_{n\ge0}(-1)^n\binom{\nu}{n}D_n,\qquad
D_n=\sum_{j=0}^n(-1)^j\binom nj L(jh).
$$

If the truncated scalar polynomial has uniform error \(\eta\) on the band, the absolute error on entry \(ij\) is at most \(\eta\sqrt{\mu_{ii}([0,E_\ast])\mu_{jj}([0,E_\ast])}\). This is Cauchy–Schwarz for the positive spectral Gram. The replay applies a geometric bound on the first omitted binomial term. Directly forming \(D_n\) by integrating its weight on the archived bank predicted held-out cross propagators at relative errors below \(6\times10^{-12}\) with degree 64. Forming the same high differences by subtracting float64 Euclidean delay samples is ill-conditioned. At degree 24 the last-moment relative error was already 29. The stable result uses the recorded spectral weights to evaluate the moment in its own basis. Regular-domain replay and error rows ([archive reference 1](#research-archive-1))

## Replace the complex companion phase with a real golden delay

The [golden-delay recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-delay-recovery-theorem-for-positive-matrix-spectra) gives the exact measurement count, the condition for lifting the inverse through both golden branches, and an explicit error bound in the original delay readings.

The archived interacting bank has four energy slots for each first-digit label. Write \(E_{r+109b}=E_r+b\Delta\), \(0\le b<4\). At each Euclidean delay, decode the first digit by the length-109 Fourier phase. Choose the delay interval \(h_\Delta=\log\varphi/\Delta\). Removing the known factor \(e^{-nh_\Delta E_r}\) gives, at each bucket,

$$
Y_{r,n}=\sum_{b=0}^3(\varphi^{-b})^n\,\mu_{r+109b},\qquad n=0,1,2,3.
$$

This is an ordinary four-by-four Vandermonde inverse. Over the exact golden ring, both residue embeddings at 11 and 99 have distinct nodes and unit determinant. The existing base-109 digit solver recovers four test amplitudes modulo \(109^4\) on both branches. On the archived 436-bin interacting bank, fold the actual six occupation settings per port pair at these four real delays. Invert the real bucket system, then use the golden polarizations to recover the complex Gram. This gives a relative full-matrix error \(1.39\times10^{-14}\) and worst error \(2.31\times10^{-11}\) on 24 held-out complex propagators. The real Vandermonde condition number is 363. The archived complex companion has condition number 1.04. Both resolve the same four slots, with different sensitivity to measurement noise.

Searching integer golden ticks from 0 to 18 under equal absolute read errors and requiring tick 0 gives the schedule \(0,1,2,5\). It lowers the worst-bucket error amplification from 510 to 318, including the factor removed before inversion. Its condition number is 171. It remains invertible in both base-109 branches and brings the worst held-out numerical error to \(1.51\times10^{-11}\). For a three-cut binned kernel with four slots on each axis, the inverse is a tensor product of three such systems. Sixty-four joint delays per triple residue suffice on that fixed grid. This identifies the necessary joint measurements when only the middle energy was previously resolved. Real and modular inverses ([archive reference 1](#research-archive-1)) · Native phase bank ([archive reference 15](#research-archive-15))

The [linked-delay theorem](quantum-information-and-geometry.md#spectral-recovery-with-linked-delays-in-abjm-and-jt) describes a single-clock alternative on that same hypothetical three-cut grid. Equal strides retain ten sums and leave 54 coefficient directions hidden per triple bucket. Strides $(1,4,16)$ distinguish all 64 tuples in both golden branches through every base-109 precision. The count concerns exact data on known slots.

Orthogonal real-time phases give a stable alternative on known slots. The four-phase middle-cut replay recovers the archived 436-bin Gram with $1.65\times10^{-15}$ relative error after golden port mixing and unmixing. The 108-phase extension for the three cuts has orthonormal columns and is verified with synthetic data on both golden lifts. For the separated continuum contour, heat damping and the ordered-product error bound give an explicit certificate once the joint reads and insertion bounds are supplied. [Stable clock, native archive replay, and continuum bound](quantum-information-and-geometry.md#stable-recovery-on-the-108-phase-clock)

The existing golden-ratio transform \(K_{ij}=\varphi^{-|t_i-t_j|}\) can also mix the ports, giving \(K\mu K^{\mathsf T}\). The inverse recovers \(\mu\) in each mode for which the gap pivots are units and the full transformed Gram is observed. The one-digit gap 54 has the common-amplitude kernel \((1,1)\). This is an additional observer kernel, independent of the number of energy slots in a folded label. [Golden transform and inverse](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#the-golden-ratio-transform-and-its-inverse)

### Keep all three stress-family energies

The interacting middle-cut code already integrates over the energy $E_0$ of the incoming state and the energy $E_2$ of its conjugate partner. For the joint calculation, keep the two outer amplitudes separately until the middle-polarization contraction. For each quadrature sample with outer energy $E$, deposit its amplitude on the two adjacent nodes of a 36-node grid on $[0,10]$, with linear weights that sum to one. The exact energy stays in a separate direct integral used for the holdouts. The central energy quadrature and oscillator factor are the same as in the one-cut bank. Contracting the two labelled amplitudes gives the joint source-to-depth tensor $M(E,E_2,E_0)$. Summing it over both outer axes gives the original middle-only read. The unconditioned amplitudes match the earlier fibre construction within $6.74\times10^{-16}$ relative at the checked energies.

The three-axis phase inverse has condition number one in normalized Fourier coordinates. The 36-phase axes divide the 108-phase golden clock. At precision $109^e$, take the primitive order-108 root $u=g_e^{109^{e-1}}$ for either split golden root $g_e$, and use $u^3$ on each outer axis. The 36th-root differences and the Fourier normalization are units. The middle axis retains the ordinary complex base-109 bin grid. The stored tensor has two source ports and three depth filters. It applies to the centered, regulated ordering and its interacting stress-family projector.

On the 218-cell panel, the three nonzero outer-delay checks agree with direct integrations using the continuous outer energies to 0.102%, 0.292%, and 0.597%. Replacing both outer delays by zero on the same middle bank gives respective errors of 121%, 141%, and 446%. The largest individual scramble displacement from its panel mean ranges from 14.2% to 20.8% on those three comparisons. The small same-sample interpolation differences therefore measure the accuracy of the energy representation. Independent quadrature remains a larger error for the physical contour. Joint-cut implementation ([archive reference 16](#research-archive-16)) · Two-grid report ([archive reference 17](#research-archive-17)) · Three-axis tensor ([archive reference 18](#research-archive-18))

The refined panel uses the original 436 middle cells, 16 velocity nodes, and four 1,024-point inner scrambles. Its $436\times36\times36\times3\times2$ tensor recovers the original middle-cut source-to-depth matrices to $1.26\times10^{-15}$ relative when summed over the two outer axes using the matched quadrature. The three-axis inverse with golden mixing on the two port sets agrees within $4.28\times10^{-15}$ relative. The three nonzero outer-delay errors are 0.106%, 0.313%, and 0.603%, compared with 116%, 136%, and 467% with the outer delays set to zero. The direct predictions shift by 9.5%, 11.9%, and 16.7% between the 218- and 436-cell panels. The largest scramble deviation in the refined panel is 12.3%. The exact solver also resolves a 36-coefficient outer-axis control on each branch modulo $109^4$. Refined report ([archive reference 19](#research-archive-19)) · Refined three-cut data ([archive reference 20](#research-archive-20))

### Which renormalized contact terms the contour can fix

For a metric functional $W[g]$, a path $g(\epsilon)$ with derivatives $h_j=g^{(j)}(0)$ gives

$$
\frac{d^4 W}{d\epsilon^4}\Big|_0 = W^{(4)}[h_1^4]+6W^{(3)}[h_1,h_1,h_2]+3W^{(2)}[h_2,h_2]
+4W^{(2)}[h_1,h_3]+W^{(1)}[h_4].
$$

The terms containing $h_2,h_3,h_4$ represent variations in how the same linear source couples at higher order. They enter a metric-differentiated stress read. They can be constrained by imposing the pure-diffeomorphism null, which makes the entire left side vanish for a pullback of the flat metric. For example, set $A_{xy}=A_{yx}=1$ with other entries zero. The sources $g=I+2\epsilon j A$ and $g=\exp(2\epsilon j A)$ agree at linear order. In the convention $W^{(1)}[h]=\tfrac12\int T^{ab}h_{ab}$, the latter introduces the second-order source term $\epsilon^2\int j^2(T_{xx}+T_{yy})$. At a traceless flat reference this is $-\epsilon^2\int j^2 T_{\tau\tau}$ in Euclidean components. This term is fixed once the metric path is fixed. [Stress tensor Ward identities](https://arxiv.org/abs/hep-th/9307010) · [Renormalized stress and current correlators](https://arxiv.org/abs/1711.09105)

A different freedom remains if the detector matching prescription admits a fixed length $\ell$. Two examples at the same derivative order are

$$
\Delta W=\ell^5\int d^3x\,\sqrt g\,[\lambda_1(R_{ab}R^{ab})^2+\lambda_2 R^4].
$$

Both terms start at fourth order about flat space. Their four variations have support only at complete coincidence. They leave every separated three-cut reading, lower metric derivative and pure-diffeomorphism null invariant. A diffeomorphism Ward test therefore cannot fix $\lambda_1$ or $\lambda_2$. These are scale-dependent response terms in the matching problem. In a strictly scale-invariant parity-even pure-metric prescription with no length parameter, a local analytic scalar density in three dimensions would need three derivatives. Contracting curvature tensors and derivatives with the metric gives even derivative order, so this class permits no such free parity-even local term. The gravitational Chern–Simons contact belongs to the separate parity-odd case. [Three-dimensional gravitational contact terms](https://arxiv.org/abs/1206.5218)

For $g=I+2(aj+bw)A$, the coefficient of $a^3b$ gives the cubic contact response to a probe $w$. The first invariant contributes $4\ell^5\lambda_1\int (R^{(1)}[j]:R^{(1)}[j])(R^{(1)}[j]:R^{(1)}[w])$. The second contributes $4\ell^5\lambda_2\int (R^{(1)}[j])^3 R^{(1)}[w]$, with scalar curvature in the latter expression. Both are zero for disjoint supports. They can be isolated in the declared two-term space by stretching the same normalized compact source in time. With $w=j$ and stretch $a_t>0$, the scalar-curvature fourth power scales as $a_t^{-3}$. The Ricci-norm fourth power is a nonnegative combination of $a_t^{-3},a_t^{-5},a_t^{-7},a_t^{-9},a_t^{-11}$, with some weight at orders faster than $a_t^{-3}$ for the compact pulse. This follows by writing its angularly averaged square using the positive terms from $j_{\tau\tau}^2$, $\lvert\nabla j_\tau\rvert^2$ and $j_{xy}^2$. Thus multiplying both read rows by $a_t^3$ leaves the second column constant and makes the first strictly decreasing. Any two distinct stretches distinguish the two coefficients after subtracting the separated and metric-path contributions in the chosen scheme.

For the original compact pulse at unit length, the responses per unit coefficient are $1.34665\times10^{11}$ and $2.51810\times10^{10}$ in the stated metric convention. A signed-pair probe overlapping that pulse gives $-1.24478\times10^{10}$ and $+1.45408\times10^8$. Shifting the probe outside the source support gives zero in both columns. The first compact-pulse response moves by 0.100% from quadrature order 44 to 64. In normalized units the unit and doubled stretches give condition number 2.81. The golden inverse and one-shot solver recover the synthetic two-coefficient control on both branches modulo $109^4$ and predict a third stretch. These are response coefficients for a finite metric basis. The microscopic detector and an overlapping renormalization read are still required to measure the physical coefficients. Contact experiment ([archive reference 21](#research-archive-21)) · Quadrature, exact zero, and solver records ([archive reference 22](#research-archive-22))

### Calibrate the four algebraic curvature invariants

In three dimensions the Riemann tensor is fixed by the Ricci tensor. A parity-even quartic scalar formed from four curvature tensors with no curvature derivatives is a degree-four symmetric polynomial in the three Ricci eigenvalues. The power sums of orders one, two, and three generate those polynomials. The degree-four basis is $(\operatorname{tr}\mathrm{Ric}^2)^2$, $R^4$, $R^2\operatorname{tr}\mathrm{Ric}^2$, and $R\operatorname{tr}\mathrm{Ric}^3$. The best tested normalized four-row matrix drawn from compact shear pulses and time stretches has condition number about $1.64\times10^4$. The small two-term condition number therefore does not describe the full four-invariant fit.

For independent calibration, use periodic diagonal perturbations. On the unit-frequency three-torus, a cosine mode along axis $i$ with transverse metric amplitudes $2a,2b$ has a linearized Ricci diagonal with entries $a,b$ transverse to $i$ and $a+b$ along $i$. Let $r_i$ denote this three-vector. For any quartic invariant $Q$, eight times the average of $Q(\sum_i r_i\cos x^i)$ is $3\sum_iQ(r_i)+\sum_{i<j}[Q(r_i+r_j)+Q(r_i-r_j)-2Q(r_i)-2Q(r_j)]$. This uses $\langle\cos^2 x\rangle=1/2$, $\langle\cos^4x\rangle=3/8$, and the independent angle average. The resulting four calibration rows, in the basis above, are

$$
\begin{pmatrix}12&0&0&0\\108&768&288&120\\12&48&24&12\\268&768&416&264\end{pmatrix}.
$$

The determinant is $2{,}654{,}208\equiv58\pmod{109}$, a unit at every higher precision. Row and column normalization gives condition number 60.76. The golden stencil and existing solver recover all four injected coefficients through $109^4$ on each branch and reproduce the fifth periodic probe. The periodic calibration is an independent metric-source control. The compact detector still needs a definition that fixes its actual local coefficients, including any further terms with derivatives or with independent detector fields. Exact periodic calibration and compact controls ([archive reference 22](#research-archive-22))

### Calibrate a marked receiver contact on the original sources

Choose the archived exponential preparation \(\gamma_{ij}=[e^{\epsilon j A}]_{ij}\) where \(A_{xy}=A_{yx}=1\), and keep \(\gamma_{\tau\tau}=1,\gamma_{\tau i}=0\). With \(W^{(1)}[h]=\tfrac12\int T^{ab}h_{ab}\), the source derivatives add \(\epsilon^2j^2(T_{xx}+T_{yy})/4\) and \(\epsilon^3j^3T_{xy}/6\) to the linear insertion. The archived lower-point integration kept the linear aperture fixed. At \(\delta=0.12\), depth \(0.40\), and \(t=0\), its finest-grid \(\Delta B_3\) is \(-1.31324\times10^{-4}\) for the compact pulse and \(-2.89215\times10^{-4}\) for the signed pair. At the same compact aperture its three gap-\(0.12\) estimates lie between \(-1.33142\times10^{-4}\) and \(-1.30123\times10^{-4}\). The gap-zero three-point terms have larger cutoff sensitivity. Metric-path code ([archive reference 23](#research-archive-23)) · Both sources, gaps, and apertures ([archive reference 24](#research-archive-24))

For a separate detector calculation, take the clock on the centered line with the marked transverse axes. Its proper time is \(\tau\) and the transported spatial frame is \(e^{-\epsilon j A/2}\) at the line. This follows from \(\Gamma^i_{\tau j}=(\epsilon/2)j' A^i{}_j\). Using the sign convention \(R_{\tau i\tau j}=-\gamma''_{ij}/2+(\gamma'\gamma^{-1}\gamma')_{ij}/4\), the exact off-diagonal tidal curvature in that frame is \(\mathcal E=R_{\hat\tau\hat x\hat\tau\hat y}=-\epsilon j''/2\). This fixes a response column for the finite covariant receiver term

$$
S_{\rm det}^{(3)}=-\lambda\,\ell^{9/2}\int d\tau\, Q(\tau)\mathcal E(\tau)^3.
$$

Here \(Q\) is the canonically normalized reference oscillator coordinate, with a fixed choice of tidal sign given by the marked axes. For the Gaussian receiver the term changes its third harmonic at time \(t\) by

$$
\lambda \ell^{9/2}e^{-i\Omega t}\int_0^\infty ds\,
\frac{e^{-\Omega s}}{2\Omega}
\left[-\frac{j''(s,\mathbf 0)}{2}\right]^3.
$$

The accompanying leading local metric vertex is the variation \(-3\lambda\ell^{9/2}\int Q\,(\mathcal E^{(1)}[h])^2\mathcal E^{(1)}[\delta h]\,d\tau\), where \(\mathcal E^{(1)}\) is the linearized tidal tensor on the clock. This term and its first two source derivatives vanish on flat space. Changing \(\lambda\) preserves the flat pole calibration, separated correlators of the bare stress, and the pure-diffeomorphism null. Its effect on the cubic read is therefore a test of the receiver prescription. The term is allowed for a receiver with the given marked frame and length scale. Fixing \(\lambda\) for the microscopic ABJM receiver requires an independently matched response.

In units \(\ell=1\), the time-zero unit-coefficient responses are \(-5.12258\) for the compact pulse and \(-18.18943\) for the signed pair. The last two clock quadratures move those numbers by at most \(3.74\times10^{-7}\) relative. The direct tensor calculation with the exponential metric agrees with the transported-frame formula to floating-point accuracy. For a receiver with independently calibrated linear gains on both columns, the two original profiles distinguish this detector term from a finite \(j^3T_{xy}\) source term. The column-normalized real response matrix has condition number 13.20 at depth \(0.40\) and time zero. Golden mixing and the existing digit solver recover both injected coefficients through \(109^4\) on each branch of the quantized calibration. This checks the inverse on the two declared response shapes. Clock implementation ([archive reference 25](#research-archive-25)) · Clock quadrature and real and modular calibration ([archive reference 26](#research-archive-26))

### Does the saved peak sit at a base-109 desert center?

The center set from the cyclic codes over $\mathbb F_3,\mathbb F_5,\mathbb F_7$ is $\{14,41,68,95\}$. Each nonconstant block has dimension 27. For example, the available dimensions 28 and 54 bound the missing dimensions 29 through 53, whose midpoint is 41. Compare these integers with the low digit of the archive's native labels, $r=n\bmod109$, for $E_n=(n+\tfrac12)10/436$. This comparison concerns labels in that phase bank. Length-109 cyclic-code dimensions ([archive reference 27](#research-archive-27))

The decoded Gram trace and the Frobenius norm of the $2\times3$ source-to-depth block both peak at $n=368$, $r=41$, $E=8.45183486$. The source-to-depth block peaks there in all four saved scrambles and in the cross-scramble estimate. Three scrambles put the trace peak there, and the fourth and the cross-scramble trace peak one bin below at $r=40$. The decoded trace is above half its maximum over bin centers from 7.534 to 8.933. Folding the four high digits puts digit 42 narrowly ahead of 41 in trace weight, 1.48865% to 1.48848%. The four desert centers together have 3.7131% of the total trace, compared with 3.6697% for uniform weight per label. Saved five-port bank ([archive reference 15](#research-archive-15))

As a control, sum adjacent Gram matrices from the same saved spectrum into 218 bins. Both peak measures now pick coarse bin 184, low digit 75, at $E=8.46330275$, with a trace half-maximum band from 7.546 to 8.922. The coarse trace gives the four centers 3.4272% of the total weight. The broad peak in physical energy persists across these two resolutions. Its exact desert label depends on the bin width.

## The missing input has an exact positive ambiguity

Take five energies whose labels all have the same first digit \(17\). In the ordinary inverse their reduced nodes are \(x_b=\varphi^{-b}\), \(b=0,\ldots,4\). Define the barycentric differences

$$
w_b=\frac1{\prod_{j\ne b}(x_b-x_j)}.
$$

This divided difference annihilates powers \(0,1,2,3\) and gives 1 on power \(4\). Separate the positive and negative weights and multiply both measures by the same rank-one Gram \(vv^\dagger\). They are positive measures, have identical coarse base-109 reads and four Euclidean moment matrices, and differ on the next Euclidean read. At fractional delay \(2.5h_\Delta\) the difference after removing the common bucket factor and normalizing total weight to one is \(-4.2194\times10^{-4}\) per unit Gram. The exact lifted witnesses give fourth-moment difference 1 before normalization in both golden branches. This establishes an ambiguity for positive spectral data with the stated coarse observations. Physical ABJM crossing and the microscopic receiver impose additional constraints on the admissible measure. Exact positive witness ([archive reference 1](#research-archive-1))

### Certify four-slot closure with one positive read

In a fixed bucket let \(x=e^{-h_\Delta(E-E_r)}\) and \(q(x)=\prod_{b=0}^3(x-\varphi^{-b})\). The additional read on pair state \(v_i\) is the positive norm

$$
Q_{ii}=\int q(x)^2\,d\mu_{ii}(x)=\|q(e^{-h_\Delta(H-E_r)})v_i\|^2.
$$

Here the state is restricted to the selected first-digit bucket. This read is the norm of a single coherent combination of five Euclidean evolutions. If its value is zero on each selected port, positivity places the entire measured Gram on the four roots. The four-delay inverse then determines every entry of that Gram, including the cross terms. For \(Q_{ii}\) small, a cubic interpolation polynomial \(p\) for a physical transfer \(g\) gives an error bound on entry \(ij\),

$$
\left|\int(g-p)\,d\mu_{ij}\right|
\le \sup_x\left|\frac{g(x)-p(x)}{q(x)}\right|
\min\left(\sqrt{Q_{ii}M_{0,jj}},\sqrt{M_{0,ii}Q_{jj}}\right).
$$

The proof applies Cauchy–Schwarz in the ordinary spectral space. For the two previously indistinguishable positive alternatives, this extra read is \(2.666\times10^{-5}\) versus zero per unit weight. The polynomial vanishes at the four prescribed roots on both modular branches and has fifth-slot residues 34 and 7. The archived four-slot bucket gives zero; introducing a fifth positive matrix gives readout error \(0.01079\), inside the computed bound \(0.08409\). This is a quantitative closure test on a specified spectral bucket. A nonzero residual directs the next phase or Euclidean measurement toward weight outside the four-slot inverse. Positive support certificate and fifth-slot replay ([archive reference 28](#research-archive-28))

Finite gauge rank still permits infinitely many stress-channel excitations. The four-slot inverse closes a specified finite discretization. A full finite-rank derivation needs the separated non-stress spectral measures and the local matching data. With inclusive norms of two pair states one can bound a missing cross amplitude by the product of the residual norms after subtracting the measured stress-family block. That interval is sharp at the level of a positive Gram. The published finite-rank localization constraints give independent integrated data, and the precision bootstrap adds bounds on selected semishort OPE coefficients. The remaining input for the compact read is their spin-two descendant contour or a native measurement of the complementary Gram, followed by the dressed receiver matching. [Finite-rank localization and bootstrap](https://arxiv.org/html/2412.14094) · [Required finite-rank receiver data](receiver-stress-and-finite-rank-observers.md#isolate-the-data-that-fix-the-finite-rank-curvature-read)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/abjm-finite-rank-golden-moments.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/ads4-mixed-weyl-and-protected-abjm.md#subtract-the-free-factor-in-the-protected-abjm-channel`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/ads-golden-cubic-dynamics.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_stress_contour.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-stress-contour/job-6432a68b7f4e/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-stress-contour/job-ceb888ccc49c/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-stress-strata/job-ef3ed1e4097b/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_pair_inverse.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-pair-inverse/job-a0f2d4e08639/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_same_branch.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-same-branch/job-578cd3513a15/report.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/abjm_free_cubic_golden.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/abjm-free-cubic-golden/job-5ccee73fde64/report.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#earlier-phase-cycled-work-and-the-interacting-continuation`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/abjm-interacting-pair-matrix109/job-8c2f72ee62e7/report.npz`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/abjm_joint_contour_clock.py`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/abjm-joint-contour-clock/job-15e0914867a4/report.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/abjm-joint-contour-clock/job-15e0914867a4/contour.npz`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/results/abjm-joint-contour-clock/job-85f7124d467f/report.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/abjm-joint-contour-clock/job-85f7124d467f/contour.npz`
- <a id="research-archive-21"></a>Archive reference 21 · `research/papers/mathematics-of-hidden-information/code/abjm_metric_contact_clock.py`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/results/abjm-metric-contact-clock.json`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/code/abjm_metric_path_cubic.py`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/results/abjm-metric-path-cubic/job-7f4e4545720a/report.json`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/abjm_receiver_cubic_contact.py`
- <a id="research-archive-26"></a>Archive reference 26 · `research/papers/mathematics-of-hidden-information/code/results/abjm-receiver-cubic-contact.json`
- <a id="research-archive-27"></a>Archive reference 27 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#cyclic-codes-of-length-109`
- <a id="research-archive-28"></a>Archive reference 28 · `research/papers/mathematics-of-hidden-information/code/results/abjm-golden-spectral-completion.json`
