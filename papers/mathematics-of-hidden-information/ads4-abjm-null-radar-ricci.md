# A radar-timed Ricci read from two scalar wavefronts

An independently clocked wavefront measurement replaces the equal-spacelike-length assumption in the compact AdS₄ Ricci test. For two canonical Klein–Gordon probes on the same metric whose operators differ by a constant mass-squared shift, their retarded tail difference at a null wavefront recovers the van Vleck focusing factor exactly. Four local null directions and central-clock radar returns recover \(R_{\hat x\hat y}\). The physical Einstein null is insensitive to the previous flat-space unequal-length ambiguity. A common metric and a calibrated difference between the two probe operators are essential. The leading ABJM supergravity limit has an explicit candidate pair with dimensions \(3\) and \(4\). Their interacting finite-rank responses remain open. Original spacelike observer and compact apertures ([archive reference 1](#research-archive-1))

## Isolate the focusing factor at a null wavefront

Use signature \((-+++)\) and \(P_\mu=\Box-E(x)-\mu\) with the same smooth potential \(E\) and two constant shifts \(\mu\). Let \(G_\mu\) solve \(P_\mu G_\mu=-\delta_g\). Within a causally convex normal neighborhood, with \(y\) to the future of \(x\), write
\[
4\pi G_\mu(y,x)=U(y,x)\delta(\sigma)-V_\mu(y,x)\Theta(-\sigma),
\qquad U=\Delta^{1/2}.
\]
Here \(\sigma\) is half the signed squared geodesic interval. The direct term \(U\delta(\sigma)\) cancels in the difference between the two canonical propagators. The remaining jump is an ordinary inside limit of that difference across the light cone. For a linear free field the retarded response is determined by the commutator, which is state independent on a fixed background. [Hadamard transport](https://arxiv.org/abs/0906.0005) · [Mass derivatives of Green functions](https://arxiv.org/abs/1708.00444)

Subtract the characteristic equations for the tail \(V_\mu\) on the cone. With \(D=\sigma^a\nabla_a\),
\[
(2D+\Box\sigma-2)(V_{\mu_2}-V_{\mu_1})=(\mu_2-\mu_1)U.
\]
The direct term satisfies \(2DU+(\Box\sigma-4)U=0\). Consequently \(Z=(V_{\mu_2}-V_{\mu_1})/U\) along each ray satisfies \(2(a\partial_a+1)Z=\mu_2-\mu_1\), where \(a\) is an affine parameter from the source. Regularity at \(a=0\) selects \(Z=(\mu_2-\mu_1)/2\). The observable is therefore
\[
U=-\frac{8\pi}{\mu_2-\mu_1}
\lim_{\mathrm{inside}\ \to\ \mathrm{wavefront}}(G_{\mu_2}-G_{\mu_1}).
\]
Canonically normalized flat-space probes give \(U=1\) at every local null separation. Changing the affine length of a flat arm cannot create a focusing factor.

## Calibrate the scale with a central clock

At \(p\) take a freely falling clock with unit tangent \(u\) and two marked perpendicular spatial directions \(n_+=(e_x+e_y)/\sqrt2\) and \(n_-=(e_x-e_y)/\sqrt2\). For each of \(k=u\pm n_+\), \(u\pm n_-\), set \(x_k(a)=\exp_p(ak)\). The nonzero clock return \(\tau(a)\) is the second null intersection of \(x_k(a)\) with the central worldline. For the past arm use the corresponding send event. In Riemann normal coordinates at \(p\), the other world function has expansion \(-\tau^2/2+a\tau+O((|\tau|+|a|)^4)\). Substitute \(\tau=at\) and divide by \(a^2\). The nonzero root \(t=2+O(a^2)\) is smooth by the implicit function theorem. Thus the signed half-return \(s=\tau/2\) gives \(a(s)=s+O(s^3)\).

Average \(U(p,x_k(a(s)))\) with the value for \(a(-s)\), interchanging retarded source and receiver for the past read. The average is even in \(s\). Since \(U=1+a^2 R(k,k)/12+O(a^3)\), it gives \(1+s^2R(k,k)/12+O(s^4)\). Taking both spatial signs removes \(R(u,n)\). With \(A(k;s)\) the averaged read, define
\[
D(s)=\frac3{s^2}
  \big[A(u+n_+;s)+A(u-n_+;s)-A(u+n_-;s)-A(u-n_-;s)\big].
\]
The common \(R(u,u)\) cancels and \(D(s)=R_{\hat x\hat y}+c_2s^2+c_4s^4+O(s^6)\) for smooth local geometry and reversible clock calibration. This construction uses timed light returns. There is no subtraction of two \(s^{-2}\) vacuum singularities. The contrast still amplifies additive front errors as \(s^{-2}\). In a loaded experiment subtract the independently matched \(8\pi G T_{\hat x\hat y}\).

Put \(\rho=\varphi^{-1}\), \(q=\rho^2\), and take \(s,s\rho,s\rho^2\). The polynomial \((X-q)(X-q^2)/[(1-q)(1-q^2)]\) preserves the constant and removes \(c_2,c_4\). Its weights are \(q^2/(1+q),-1,1/[q(1+q)]\), with absolute sum 3. A separate three-spacing extrapolation just inside the front uses roots \(\rho,\rho^2\) to remove the linear and quadratic time-offset terms. The two determinants are units on the two golden branches modulo 109. The radial-clock stencil has determinant residues 49 and 100, and the time-offset stencil gives 75 and 16. The existing solver verifies both on the two lifts through \(109^4\). Exact modular replay and numerical implementation ([archive reference 2](#research-archive-2))

The next reading has a predictable base-109 alias and a one-tick repair. A four-spacing replay measures the gain in finite-spacing bias and the cost in wavefront precision. It also gives an exact first-digit match between the unit cylinder curvature and a Fibonacci Fourier amplitude. Four-reading forecast and tests ([archive reference 3](#research-archive-3))

## Independent clock and spectral controls

On the unit Einstein cylinder, boost the central geodesic by \(2\log\varphi\) in the \(n_+\) direction. The exact transverse Ricci component is \(5/4\). The closed sphere gives \(U=r/\sin r\) at the first wavefront, where \(r\) is the unwrapped spatial geodesic angle. The outgoing direction has dot product \(d\) with the boost direction. With \(h=\cosh(2\log\varphi)\), \(v=\sinh(2\log\varphi)\) and \(\tau=2s\), the second null condition gives
\[
\tan r=\frac{\cos(v\tau)-\cos(h\tau)}{\sin(h\tau)-d\sin(v\tau)} .
\]
Thus the known central clock specifies each arm's radius without supplying its affine length. At largest \(s=0.10\), the single-clock contrast misses \(5/4\) by \(2.684\times10^{-3}\). The golden estimate has error \(7.496\times10^{-8}\). At \(s=0.05\) it has error \(1.157\times10^{-9}\), about the expected factor of 64.

The retarded spectral replay independently sums the conformally coupled cylinder modes with an added \(\mu\). Their frequencies are \(\sqrt{n^2+\mu}\). The \(1/n\) difference of their amplitudes produces the wavefront step. Removing that term and the \(1/n^2\) term leaves a uniformly summable remainder. The code sums both removed terms analytically and bounds the discarded remainder by its \(1/n^3\) and \(1/n^4\) envelopes. With \(262{,}144\) modes the individual front estimates agree with \(r/\sin r\) within \(1.11\times10^{-9}\) across the two angle and mass controls. The normalized spacelike side stays within \(3.15\times10^{-13}\) of zero in those controls. Passing the mode sums through all four timed arms gives \(R_{\hat x\hat y}=1.24999992537\) at largest \(s=0.10\) and largest time offset \(0.001\). It differs from the corresponding analytic finite-spacing result by \(3.24\times10^{-10}\). The conservative analytic mode-tail budget after the full projection is \(4.98\times10^{-6}\), separate from the observed error and the offset extrapolation. [Cylinder spectrum and Green function](https://arxiv.org/html/1407.3907#S2) · CPU run ([archive reference 4](#research-archive-4)) · Preflight ([archive reference 5](#research-archive-5))

The first four-arm run used direct differences of high-frequency sinusoids. Its high-cutoff result became less accurate as roundoff entered the small remainder. The corrected calculation factors the frequency shifts and uses small-argument series for the residual. A separate 70-digit evaluation checks that residual across low and high modes. The original result is retained. Original four-arm report ([archive reference 6](#research-archive-6))

A Ricci-flat symmetric plane wave gives a second control. With transverse Jacobi equations of opposite signs and unit strength, its local \(\Delta^{1/2}\) is \(a_u/\sqrt{\sin a_u\sinh a_u}\), where \(a_u\) is the null-coordinate span. The curvature trace vanishes. In four affine-tagged directions with \(a_u/s=(3/2,1/2,1,1)\), finite Weyl focusing gives a raw \(5.208\times10^{-4}\) Ricci contrast at \(s=0.10\). The extrapolated value is \(1.655\times10^{-10}\). The flat null is exact, while a curved vacuum requires the finite-spacing control.

With independently bounded raw front errors \(\eta\) on all arms, the worst-case error of the three-spacing contrast is \(12\eta\sum_j|w_j|\rho^{-2j}/s^2\), or about \(188.5\eta/s^2\). For largest \(s=0.10\), the smaller compact target \(\epsilon^3\lambda\,(-2.79\times10^{-7})\) at \(\epsilon=0.08\) calls for a raw front error below about \(7.6\times10^{-15}|\lambda|\) if that error uses the whole gap budget. This is a bound for the worst-case independent errors of this particular estimator. Frozen compact reference ([archive reference 7](#research-archive-7))

## Identify two candidate probes in the ABJM bulk limit

The two-derivative \(k=1\) ABJM gravity limit uses a round \(S^7\) of radius \(2L\) with flux \(\bar F_4=(3/L)\mathrm{vol}_4\), where the external metric is any vacuum Einstein metric with \(R_{\mu\nu}=-3g_{\mu\nu}/L^2\). Consider internal three-form fluctuations \(\delta C_3=\chi(x)\omega(y)\) with \(*_7d\omega=\kappa\omega\) and \(d*_7\omega=0\). The linear metric source from \(\bar F_4\delta F_4\) vanishes. The background has four external indices and the perturbation at most one. The eleven-dimensional three-form equation gives
\[
(\Box_4-\kappa^2-3\kappa/L)\chi=0.
\]
The kinetic coefficient is fixed by the positive internal mode norm. The two curl eigenvalues per coexact round-sphere level are \(\kappa=\pm(b+3)/(2L)\), \(b=1,2,\ldots\). Select the negative branch at \(b=3,5\). This yields \(m^2 L^2=0,4\), or the standard boundary dimensions \(3,4\). For these pure internal three-form modes the two-derivative wave equations share the external wave operator and differ only by \(4/L^2\). This gives an explicit probe pair on the full leading Einstein branch, including the vacuum compact-source response in that branch. Sphere harmonics and boundary dimensions independently agree with the published pseudoscalar tower. [Sphere form spectrum](https://ir.library.osaka-u.ac.jp/repo/ouka/all/6956/) · [ABJM Kaluza–Klein spectrum](https://arxiv.org/abs/1005.5307)

Their protected multiplets have concrete composite representatives in the interacting rank-two theory. The protected trace quotient and ordered two-point normalization can be evaluated exactly. The finite-resolution propagation and the differential calibration of the two probes require their own matching. [Rank-two probe dictionary, normalization, and response audit](abjm-radar-probe-dictionary.md)

## The probe ambiguity that survives the clock repair

The full retarded record on finitely many clocked stations also admits an exact conformal ambiguity with simultaneous changes of the local probe potentials. In the shrinking-arm regime, timelike coincidence readings of the same two probes at the existing golden spacings supply the missing potential average through curvature order. Exact ambiguity, local recovery, and compact-source clock coefficient ([archive reference 8](#research-archive-8))

If the probe potentials differ by a variable function \(\delta E\) with a common principal part, the characteristic equation instead gives
\[
-8\pi(G_2-G_1)\big|_{\mathrm{inside}\to\mathrm{front}}
   =U\int_0^1\delta E(\gamma(t))\,dt .
\]
For example, in flat space take \(\delta E=\delta\mu(1+\beta xy)\) locally about \(p=0\). Along the two marked diagonals the normalized apparent focusing factors are \(1+\beta s^2/6\) and \(1-\beta s^2/6\). The radar estimator gives the false curvature \(2\beta\) exactly. The three-length stencil retains it. This is a distinct calibration kernel that has to be excluded in the actual probe dynamics.

One calibrated shared potential direction can be removed by a third response. If \(\delta E_i=\delta\mu_i+c_i F(x)\) relative to probe 0, two normalized jumps give \(U(\delta\mu_i+c_i\bar F)\). The determinant \(\delta\mu_1c_2-\delta\mu_2c_1\) separates \(U\) from \(U\bar F\) when it is nonzero. This is a conditional inverse with specified coefficients and a common wavefront. A species-dependent kinetic correction can change the wavefront itself and must be checked separately. A local metric-frame change accompanied by the corresponding probe-action change preserves the physical response. Metric-frame ambiguity in the compact comparison ([archive reference 9](#research-archive-9))

The original finite-rank dataset supplies a Weyl contour. This observer needs the two **retarded** scalar bilocals in the same compact preparations, including the wavefront identification and the physical calibration of the probe operators. At cubic source order they involve two scalar insertions and three stress insertions, with the normalized preparation, endpoint and local terms retained. The two-derivative mode calculation fixes the common-propagation reference. The required comparison at the order of the gravity correction needs the probe terms and the interacting five-point real-time response in that same prescription. [Rank-two Weyl contour and its separate contact effects](abjm-finite-rank-cubic-theorem.md) · Compact two-depth target ([archive reference 1](#research-archive-1))

The wavefront has to be tracked separately for each signed preparation. If its recorded arrival is \(t_\epsilon\), form the finite offsets \(t_\epsilon\pm h\) before fitting the cubic coefficient. Expanding a term \(A_\epsilon(t)\Theta(t-t_\epsilon)\) at fixed \(t\) introduces delta functions and their derivatives that encode motion of the front. Those terms are a different observable. A finite-resolution quantum read needs a defined timing estimator and a bound on how it affects the amplitude.

The reference spacing \(0.10L\) is a calibration choice. Its last golden spacing is \(0.0382L\). At \(k=1\) the leading flux relation gives \(\ell_{11}/L=2/(32\pi^2 N)^{1/6}\). Merely putting that last spacing above \(\ell_{11}\) in the leading estimate would require \(N>6.5\times10^7\). This is a scale diagnostic for the chosen spacing. The rank-two calculation needs a finite-resolution CFT observable instead of an assumed local wavefront limit. [Original large-rank radius relation](https://arxiv.org/abs/0806.1218)

## Calibrate a varying internal sphere radius

The three-probe inverse applies to the breathing mode in a two-derivative supergravity reduction with a round internal sphere, electric flux, and a common four-dimensional Einstein metric \(g_E\). Write \(ds_{11}^2=e^{-7B(x)}g_E+(2L)^2e^{2B(x)}d\Omega_7^2\), \(R=2Le^B\), and \(g_J=e^{-7B}g_E\). For \(F_4=f\,\mathrm{vol}(g_J)\) the background form equation fixes \(fR^7=(3/L)(2L)^7\). Add the negative-curl \(b=1\) pseudoscalar to the \(b=3,5\) pair. The three modes have \(k_i=L\kappa_i(0)=-2,-3,-4\), with the corresponding standard boundary dimensions \(2,3,4\). [Round-sphere Kaluza–Klein spectrum](https://arxiv.org/pdf/1005.5307#page=9) · [Breathing-mode reduction](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.108.086002)

For \(\delta C_3=\chi_i(x)\omega_i\), the internal Hodge weights of the kinetic and internal derivative terms are \(R^{7-2\cdot3}\) and \(R^{7-2\cdot4}\). The flux term in the linearized form equation contributes \(f\kappa_i\), with \(\kappa_i=k_i e^{-B}/L\). Thus the Jordan-frame equation is
\[
R^{-1}\nabla_J\!\cdot(R\nabla_J\chi_i)-\left[\kappa_i^2+f\kappa_i\right]\chi_i=0.
\]
The Einstein-frame kinetic weight is proportional to \(e^{-6B}\). Canonically normalizing with \(\psi_i=e^{-3B}\chi_i\), up to the constant internal norm, gives the common operator \(\Box_E\) and a potential \(-3\Box_E B+9(\nabla_EB)^2\) shared by all three probes. The remaining potential in units of \(L^{-2}\) is \(k_i^2e^{-9B}+3k_i e^{-15B}\). [Eleven-dimensional form equation](https://arxiv.org/abs/1507.02322)

Let \(\langle\cdot\rangle_\gamma\) be the average along the common null ray in normalized affine parameter and let \(Y_i=-8\pi L^2(G_i-G_0)|_{\text{inside}\to\text{front}}\) be the signed jump relative to the dimension-two probe. For \(U=\Delta_{g_E}^{1/2}\), the characteristic transport equation gives the exact expression and its small-\(B\) expansion,
\[
\begin{pmatrix}Y_1\\Y_2\end{pmatrix}
=\begin{pmatrix}5&-3\\12&-6\end{pmatrix}
 \begin{pmatrix} U\langle e^{-9B}\rangle_\gamma\\ U\langle e^{-15B}\rangle_\gamma\end{pmatrix}
=\begin{pmatrix}2&0\\6&-18\end{pmatrix}
 \begin{pmatrix}U\\U\langle B\rangle_\gamma\end{pmatrix}
+O(U\|B\|_\infty^2).
\]
The original dimension-three and dimension-four pair, \((Y_2-Y_1)/4\), shifts by \(-9U\langle B\rangle_\gamma/2\) to first order. The dimension-two and dimension-three pair gives \(\widehat U=Y_1/2\) with zero linear bias for any breathing profile. All three recover \(U\langle B\rangle_\gamma\) to first order as \((3Y_1-Y_2)/18\). With absolute jump errors \(\xi_1,\xi_2\), the two estimates have measurement-error bounds \(\xi_1/2\) and \((3\xi_1+\xi_2)/18\), before the golden spacing projection. The linear determinant is \(-36\equiv73\pmod{109}\). The shared digit solver recovered the injected \((U,U\langle B\rangle_\gamma)=(5/4,-17/31)\) through \(109^4\). [General inverse and error bound](ads4-golden-radar-fourier-completion.md#apply-the-bound-to-the-compact-comparison) · Shared solver ([archive reference 10](#research-archive-10))

The first residual is \(\widehat U/U-1=-135\langle B^2\rangle_\gamma/2+O(\|B\|_\infty^3)\). For the inhomogeneous profile \(B(t)=b(3+2\cos 2\pi t)/5\), the exact moment at exponent \(j\) is \(e^{-3jb/5}I_0(2jb/5)\). At \(b=0.01,0.005,0.0025\), respectively, the absolute relative errors of the original pair are \(2.75\times10^{-2},1.36\times10^{-2},6.79\times10^{-3}\). The new pair gives \(2.78\times10^{-3},7.19\times10^{-4},1.83\times10^{-4}\). If \(B=O(\epsilon^2)\) for a source amplitude \(\epsilon\), this calibration bias starts at order \(\epsilon^4\).

The pair also has a separate rank-two boundary cancellation. For the dimension-six protected singlet, the exchanged probe-order factor is \((x_{12}^2)^{3-\Delta}\), which is a polynomial for both dimensions two and three. Its two ordered boundary values agree. Thus both probes have zero separated same-branch response to this family, including descendants and the quadratic clock derivative with a regulated weight on that cut. The dimension-four vertex has a known magnitude and can contribute to a read that uses that probe. [Retarded singlet theorem](abjm-finite-rank-cubic-theorem.md#same-branch-retarded-singlet-theorem) · [Vertex and timing calculation](abjm-radar-mixed-protected.md#normalize-the-physical-pseudoscalar-vertex)

The full tower of these curl modes still sees only the two exponential moments. Write them as \(A=U\langle x^3\rangle_\gamma\) and \(C=U\langle x^5\rangle_\gamma\) for \(x=e^{-3B}>0\). Jensen's inequality gives the sharp lower bound \(U\ge A^{5/2}/C^{3/2}\), with equality for constant \(B\) along the ray. For any positive smooth profile shape of \(x\), its overall scale can be chosen to reproduce \(C/A\), and \(U\) can then be chosen to reproduce \(A\). Varying the shape changes the inferred \(U\) at fixed data in this two-moment inverse. Additional nonlinear information must constrain the profile for exact recovery. The perturbative calibration assumes the common canonical wave operator of the reduction. Its rank-two use requires an independently matched finite-resolution retarded response for the additional species and control of any other probe corrections.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/ads4-abjm-two-depth-ricci.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/golden_null_ricci.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/ads4-golden-radar-109-forecast.md`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/golden-null-ricci/job-7a51340eae83/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/golden-null-ricci/job-7a51340eae83/preflight.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/golden-null-ricci/job-53098cd3cf01/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/ads-abjm-two-depth-read.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/abjm-radar-relational-clock.md`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/ads4-abjm-two-depth-ricci.md#try-the-existing-finite-rank-abjm-record`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/abjm_radix109_phase_solver.py`
