# Removing the virtual primary cutoff in the JT opening

At the frozen aperture, heat \(0.45\), drive \(-0.70\), and tick eight, the signed support-vacuum virtual return has an exact radial representation with every intermediate primary included. The same identity reduces all number-preserving signed opening terms on the loaded finite-primary histories. It keeps the physical \(C=35\) external cutoff. The angular replay through degree 872 approaches the radial calculation, with a remaining difference of \(2.91\times10^{-9}\) in the tick-eight projection. [Frozen histories and original parity test](jt-loaded-parseval-and-clock-repair.md) · All-degree radial replay ([archive reference 1](#research-archive-1)) · Degree-872 holdout ([archive reference 2](#research-archive-2))

## The mixed product on the energy corner

Let \(P=P_LP_R\) project the two boundary energies to \([0,C]\), and let \(C_i\) create one weight-one support quantum with the native boundary heat on both sides. Write \(A_i=C_i^*\). The left operations preserve right energy and the right operations preserve left energy, even when the support occupation changes. In a pairing between states supported in \(P\), the intermediate projections from the two legs already force both labels to lie below \(C\). For any left field component \(X_L\) and any right component \(Y_R\),

$$
P X_L Y_R P=P X_L P Y_R P.
$$

A proof is to move \(P_R\) through \(X_L\) and \(P_L\) through \(Y_R\). The argument also applies to the opposite order. An intermediate cutoff at \(C'<C\) still removes terms. The earlier \(C'=24\) bound measured that different cutoff. [Opposite Hamiltonians and strong commutation](https://arxiv.org/html/2611.15452v1#S5) · [Earlier internal \(C=24\) bound](jt-loaded-parseval-and-clock-repair.md#certified-internal-energy-error-for-that-return)

**Finite signed opening reduction.** On the energy corner the half-sum of upward virtual returns has the exact form

$$
\tfrac12 P(A_L C_R+A_R C_L)P
=P D P+\tfrac12 P(C_R A_L+C_L A_R)P,
\qquad D=e^{-\tau(H_L+H_R)}e^{-\ell}e^{-\tau(H_L+H_R)}.
$$

The mixed Wick contraction is \(e^{-\ell}\) in the native normalization. The two bare orders give the same contraction. The exterior heat factors follow by opposite-boundary commutation. Adding the original downward virtual terms gives the full number-preserving block \(P[D+C_R A_L+C_L A_R]P\). The scalar insertion preserves primary weight, multiplicity, and species occupation. A creator raises weight by at least one, so it cannot decrease the degree after the particle-number increment is subtracted. An annihilator has the reversed inequality by adjunction. Thus a signed element between finite-primary histories uses only intermediate degrees at most the greatest external degree in the two-creation, two-annihilation and lower-then-raise terms. The upper virtual leg is accounted for exactly by the identity. This is an angular elimination theorem for the **signed form**. The norms of the unprojected forward and adjoint residuals still see high degrees at their external outputs. [Bounded mixed Wick identity](https://arxiv.org/html/2611.15452v1#S6.SS8) · [Native fused opening and normalization](jt-causal-receiver-convergence.md#build-the-receiver-in-joint-boundary-energies)

## The radial bound on the support-vacuum term

For the support-vacuum history the annihilator vanishes on the incident one-signal state. Only \(D\) remains. In the unitary radial variable \(p=2\sinh^2 u\), the operator between the transforms on the left energy axis is the hot right-energy kernel tensored with multiplication by \(m(u)=1/(2\cosh^2 u)\). Let \(K\) denote that right-energy kernel, including \(G_1/2\), the flat density on each side, and the right-energy heat. For \(x=s+t\), \(d=s-t\) and \(k=3/160\), the gamma quotient gives

$$
0\le K(s,t)\le\tfrac14(x^2+x/(2\pi))e^{-kx^2}\frac{d}{\sinh(\pi d)}.
$$

Use \(\sqrt{st}\le x/2\) and \(e^{-\tau(s^2+t^2)/12}\le e^{-kx^2}\). The integral of \(d/\sinh(\pi d)\) on the full line is \(1/2\). Separate maxima for the two powers of \(x\) give a Schur norm below \(2.514841\). The tail above \(U=17\) is bounded by \(\|K\|/(2\cosh^2 U)\) by radial unitarity, including the left heat factors with norm at most one. The exact elapsed squared norms of the frozen forward and adjoint tapes are \(0.40814341119\) and \(0.01778573608\). Their product under Cauchy–Schwarz and the normalized coherence factor \(|g|A/2\) give a radial-tail coherence charge below \(2.017\times10^{-16}\). [Radial transform and its normalization](https://arxiv.org/html/2611.15452v1#S7.SS4) · Arb certificate and tape digests ([archive reference 3](#research-archive-3))

## Golden quadrature in the finite radial interval

The flat normalized weight-one wave \(y_{r,s}\) solves \(y''=(V_s-4r^2)y\), with

$$
V_s(u)=\frac{3}{4\sinh^2u}+\frac{4s^2+1/4}{\cosh^2u}.
$$

The asymptotic standing wave has amplitude \(2/\sqrt\pi\) in flat \(dr\) normalization. The real scattering energy \(y'^2+(4r^2-V_s)y^2\) increases to \(16r^2/\pi\) because \(V_s'<0\). Beyond the turning point, \(|y'|\le 4r/\sqrt\pi\). Within one unit of the turning point the potential drops below \(2r^2\), since \(V_s(u+1)\le V_s(u)/2\). Before the turning point the regular solution and its derivative increase in magnitude. Consequently \(|y|\le 2(\sqrt2+2r)/\sqrt\pi\) and the same derivative bound holds throughout. The zero-label case follows by continuity.

On a radial panel of width \(w\), the ellipse with parameter \(\varphi^2\) reaches height \(w\sqrt5/4\) and extends left by \(w/4\). Continue the regular wave vertically using the first-order ODE for \((y,y'/L)\), where \(L^2\) bounds \(|V_s-4r^2|\) on the ellipse. The induced max norm gives a multiplier \(\exp(Lw\sqrt5/4)\) per wave. On the origin panel integrate the wave product using its analytic \(\sinh^3u\) factor and a geometric majorant of the two Frobenius series. The same exact Chebyshev alias moments used in the base-109 energy work then bound the radial quadrature error. For a uniform radial-entry error \(\epsilon\), the error between the two continuous left spectral labels has operator norm at most \(\sqrt{12C}\,\epsilon\), followed by the hot right-energy Schur norm. Exact 109 moment and Jordan calculation ([archive reference 4](#research-archive-4)) · Arb implementation ([archive reference 5](#research-archive-5))

| Clock | Bound on radial quadrature contribution to coherence |
| ---: | ---: |
| 54 | \(1.064\times10^{-5}\) |
| 81 | \(1.199\times10^{-10}\) |
| 108 | \(4.536\times10^{-18}\) |
| 109 | \(9.284\times10^{-17}\) |
| 110 | \(2.455\times10^{-18}\) |

These are absolute error charges for the 71-panel rules with exact node values and continuous energy integrals. The first-entry alias for the odd clock explains why 108 gives the smaller bound with the same number of distinct reads. Arb evaluated the radial hypergeometric kernel at three sets of fixed spectral labels, including a near-threshold control. The 108 and 109 enclosures overlap at every tested entry. Full spectral quadrature and interval evaluation of the full set of radial nodes are separate from these bounds. Quadrature values and independent entries ([archive reference 3](#research-archive-3))

## Native holdouts on the frozen histories

The native measurements below keep the same trial and adjoint histories. The radial runs change only the grid where the actions are evaluated. The three angular rows use the 110-node holdout with the recovered high-digit parity.

| Method | Energy nodes | Tick-eight projection |
| --- | ---: | ---: |
| Fused radial | 33 | \(1.7898722\times10^{-7}\) |
| Fused radial | 77 | \(1.7917852\times10^{-7}\) |
| Fused radial | 99 | \(1.7917838\times10^{-7}\) |
| Fused radial, extended radial window and tighter ODE tolerance | 110 | \(1.7917837\times10^{-7}\) |
| Wilson, through degree 109 | 110 | \(-9.1986132\times10^{-6}\) |
| Wilson, through degree 436 | 110 | \(1.4659711\times10^{-7}\) |
| Wilson, through degree 872 | 110 | \(1.8208589\times10^{-7}\) |

The exact target of the angular sum is the radial expression. On the held-out numerical grid, degree 872 moves the real projection \(3.55\times10^{-8}\) from degree 436, toward the radial value. The angular discrepancy drops elevenfold, while on the fused side the 99-to-110 energy replay moves by \(4.8\times10^{-15}\). Extending the nominal radial window from 13 to 17 with tighter solver tolerance moves the 110-node fused value by \(8.4\times10^{-18}\). The two parity banks recover the directed degree-872 sum within \(5.67\times10^{-18}\) in complex coherence. These replay differences test the transfer at fixed external histories. The continuum intervals for the outer spectral integrations and the full loaded residuals still enter the entanglement sign. Native radial replay ([archive reference 1](#research-archive-1)) · Degree 436 ([archive reference 6](#research-archive-6)) · Degree 872 ([archive reference 2](#research-archive-2)) · Fused replay executable ([archive reference 7](#research-archive-7))

## Smaller spectral domain for this return

Extract a fraction \(\theta\) of the right-axis heat from \(K\). It commutes with the radial transform fiber at fixed right energy. The exterior weight is \(S=e^{-\tau H_L-\theta\tau H_R}\), and the internal Schur norm uses \(k=(1-\theta)3/160\). Reflection gives the reversed orientation. If \(P_c\) projects both external boundary labels below \(c\), write the difference of the full and projected signed forms using \((I-P_c)F\) against \(Z\), followed by \(P_cF\) against \((I-P_c)Z\). The exact bound is

$$
\frac{|g|A}{4}\|K_{1-\theta}\|
\big(\|S(I-P_c)F\|_{L^2_t}\|SZ\|_{L^2_t}
+\|SP_c F\|_{L^2_t}\|S(I-P_c)Z\|_{L^2_t}\big).
$$

The weight \(m\) has norm \(1/2\), and the other half is the normalized coherence factor. On each flat spectral panel the heated squared norm reduces to Gaussian moments of polynomials of degree at most four. The primitive at degree zero is the error function. Integration by parts gives the remaining moments, including a boundary term at the clipped panel edge. Arb evaluates the matrix forms for the frozen tapes and integrates their taped time phases exactly. The dyadic split \(\theta=1/2\) is a control. The tests also extract \(\theta=1-\varphi^{-j}\) for \(j=2,\ldots,6\). The leading splits leave \(\varphi^{-3}\) or \(\varphi^{-4}\) in the Schur kernel. Their extracted fractions reduce to \((91,24)\) and \((29,75)\) under the two base-109 golden evaluations. The best bound in the tested set changes orientation with the cutoff. Heated Gaussian Gram enclosures and both orientations ([archive reference 3](#research-archive-3))

| External cutoff on this term | Upper bound on the change in coherence |
| ---: | ---: |
| 12 | \(1.939\times10^{-5}\) |
| 14 | \(2.488\times10^{-6}\) |
| 16 | \(2.593\times10^{-7}\) |
| 18 | \(4.803\times10^{-8}\) |
| 20 | \(1.410\times10^{-8}\) |
| 24 | \(1.387\times10^{-9}\) |

Using \(C=20\) for both external tapes of this radial term reduces the domain of all four spectral integrals. The upper charge is below \(1.410\times10^{-8}\) in complex coherence, about 8% of the nominal value of this term and below one thousandth of the finite receiver's sign margin. The energy cutoff used for the full physical receiver is still \(C=35\). The radial term can use the smaller domain and carry this charge alongside its integration error.

A matched native replay uses eight Gauss points on each panel, remapping only the last clipped panel in the tape lift. The C20 result differs from C35 by \(2.23\times10^{-18}\) in complex coherence. Even C14 differs by just \(3.47\times10^{-18}\) on this numerical read. This indicates substantial cancellation or suppression beyond the unsigned heat estimate. The table supplies the conservative continuum cutoff charges. Matched external-cutoff replay ([archive reference 8](#research-archive-8))

## Control the radial wave in exterior energy quadrature

At real radius \(u\), put \(p=\sinh^2 u\), \(a=1+i(s+r)\), \(b=1+i(s-r)\), and \(\eta=|\Im r|+|\Im s|\). The normalized wave consists of \(2p^{3/4}(1+p)^{1/4+i s}\,{}_2F_1(a,b;2;-p)\) times the flat spectral normalization

\[
N(r,s)=\frac{r}{\sqrt{\pi}}\left[
\frac{\operatorname{sinhc}(2\pi r)}
{\operatorname{sinhc}(\pi(s+r))\operatorname{sinhc}(\pi(s-r))}
\right]^{1/2}.
\]

Use the branch continued from positive real labels. Each \(\operatorname{sinhc}\) factor has positive real part on \(|\Im r|<1/4,\ \eta<1/2\), by its hyperbolic cosine integral. This fixes the separate square-root branches. Euler's integral for the hypergeometric function has prefactor \(1/[\Gamma(b)\Gamma(2-b)]=\operatorname{sinhc}(\pi(s-r))\). In modulus this cancels one inverse square root in \(N\). For \(p\ge1\), split the integral at \(1/(1+p)\) and \(1/2\). On the first interval integrate \(v^{-\eta}\). On the middle and last intervals use \((1+pv)^{-1+\eta}\le(pv)^{-1+\eta}\), so the middle integral is logarithmic and the last has an integrable endpoint. The absolute integral is at most

\[
2^\eta p^{-1+\eta}\left[\log(1+p)+\frac{2}{1-\eta}\right].
\]

For \(p\le1\), use \(2^{2\eta}/(1-\eta)\). Thus a single bound for the wave is

\[
|N(r,s)\operatorname{sinhc}(\pi(s-r))|\,
2^{5/4+\eta+|\Im s|} p_*^{\eta+|\Im s|}
\left[\log(1+p_*)+\frac{2}{1-\eta}\right],\qquad p_*=\max(1,p).
\]

This removes the large exponential in the absolute hypergeometric series near \(\tanh^2 u=1\), allowing quadrature in the exterior spectral labels with real radius fixed. It applies to the original \(C=35\) radial matrix element and to the repaired physical Alice and Bob packets. The proof retains the full complex spectral phase before taking the modulus. [Euler integral](https://dlmf.nist.gov/15.6.E1) · Arb wave and strip majorant ([archive reference 9](#research-archive-9)) · [Application to the direct mismatch transport](jt-signed-continuum-action.md#bound-the-direct-radial-transport-outside-the-integration-domain)

## Raise the radial weight at fixed boundary energies

The occupied scalar insertion at weight \(w\) uses the flat, regular radial wave \(y_w=y_{r,s}^{(w)}\). Set \(a=2w-\tfrac12\) and \(b=\tfrac12+2is\). Then
\[
L_{a,b}=-\partial_u^2+a(a-1)\operatorname{csch}^2u-b(b-1)\operatorname{sech}^2u,
\qquad L_{a,b}y_w=4r^2y_w.
\]
For \(A_{a,b}=\partial_u-a\coth u-b\tanh u\), its formal transpose satisfies \(A_{a,b}^{\mathsf T}A_{a,b}=L_{a,b}+(a+b)^2\) and \(A_{a,b}A_{a,b}^{\mathsf T}=L_{a+1,b+1}+(a+b)^2\). The potential is invariant under \(b\mapsto1-b\). Apply \(A_{a+1,-b}A_{a,b}\) to increase \(a\) by two at the same \(r,s\).

The regular coefficient after the first step is multiplied by \(-[4r^2+(a+b)^2]/(2a+1)\), as follows from the first two regular powers near the origin. The next factor uses \(a+1-b\), the conjugate of \(a+b\). With
\[
N_w=4\sqrt{(w^2+(r-s)^2)(w^2+(r+s)^2)},
\]
the product of the factors is \(N_w^2/[(2a+1)(2a+3)]\). Dividing by \(N_w\) matches the ratio of the exact regular spectral normalizations. In the resulting real recurrence, the coefficient of \(\operatorname{sech}^2u\) cancels after using the original differential equation. This yields
\[
N_w y_{w+1}=-(2a+1)\coth u\,y_w'
+\left[a(a+1)+4s^2+\tfrac14-4r^2+a(2a+1)\operatorname{csch}^2u\right]y_w.
\]
Differentiating this identity gives the corresponding step for the slope using only \(y_w,y_w'\). Interval implementation ([archive reference 10](#research-archive-10))

Arb gives overlapping wave and slope intervals in 160 pointwise controls through weight 28, including the exact diagonal \(r=s=673/109\). The direct regular and scattering formulas also agree on their shared radial slice. The radii use \(u=\rho^j v/109\). At the checked \(u\simeq2.95410\) and \(7.73393\), the Frobenius amplification bounds for a joint weight-one wave and slope error are below 41 and 25. At \(u\simeq0.43100\), the largest bound reaches \(3.51\times10^{34}\). A radial integrator can keep the direct regular expression near the origin and use the shared ladder where its error is controlled. The continuous radial and energy integration bounds still need to be run on the occupied histories. Pointwise intervals and amplification by radius ([archive reference 11](#research-archive-11))

## Bound the high-weight radial insertion in the opening

In the exact energy corner, at each occupied weight \(w\ge1\) let \(\mathcal F_{w,s}\) be the fixed-spectator unitary radial transform. Its positive differential operator has spectral value \(4r^2\) and potential \(V^w_s\) as above. Since \(\operatorname{csch}^2u\ge\operatorname{sech}^2u\), \(V^w_s(u)\ge(2w-1)^2\operatorname{sech}^2u\). With \(m=\operatorname{sech}^2u/2\), the positive kinetic form and the left heat imply
\[
\left\|m^{1/2}\mathcal F_{w,s} e^{-\tau r^2/12}\right\|
\le\min\left(\frac1{\sqrt2},\frac{\sqrt2}{(2w-1)\sqrt{be}}\right),
\qquad b=\tau/6 .
\]
Here \(\sup_{r\ge0} r e^{-\tau r^2/12}=1/\sqrt{be}\). The range of the heat multiplier is inside the form domain, and compressing to the corner preserves this bound. [Radial lab bound from the same positive form](jt-signed-continuum-action.md#bound-the-radial-lab-tail-at-high-primary-weight)

In the occupied scalar term the right heated kernel \(K\) is shared across the radial fibres. Applying the preceding left estimate on both sides and the uniform right Schur bound yields
\[
\|D_w\|\le\|K\|_{\rm Schur}\min\left(\tfrac12,\frac{2}{be(2w-1)^2}\right),
\qquad \|K\|_{\rm Schur}<2.514841 .
\]
Weight and multiplicity are preserved by \(D\). Deleting its occupied weights \(w\ge W\) thus changes the unit-time opening in operator norm by at most \(|g|A\) times the displayed bound at \(W\), by Duhamel between the two unitary openings. The angle bound gives \(|g|A\le109/(14.085)^2\). At \(W=109\) the global operator error is below \(2.878579\times10^{-4}\). After Bob's positive gain it costs less than \(1.048058\times10^{-8}\) on the incident direction and \(2.613755\times10^{-8}\) in the joint detector norm of the two frozen even launches. The latter uses the physical polarized source norm and the certified Alice preparation errors. The other terms in the normal-ordered opening still require their occupied action bounds. [Full right Schur estimate](#the-radial-bound-on-the-support-vacuum-term) · All-weight opening and detector charges ([archive reference 12](#research-archive-12))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-188edc850afc/report.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-82a7a9ea25c5/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/radial-enclosure.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md#the-109-dimension-map-for-the-parseval-quadrature`
- <a id="research-archive-5"></a>Archive reference 5 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_radial_return_enclosure.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-aba725e8841f/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_loaded_radial_return.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-566e3c93c322/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/jt_radial_energy_strip.py`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/jt_radial_weight_ladder.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-weight-ladder.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/jt-opening-radial-tail.json`
