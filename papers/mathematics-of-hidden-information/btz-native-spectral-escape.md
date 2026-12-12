# Spectral escape in the original sharp circular BTZ constraint

The original ordered Wick constraint on the circular Dirichlet annulus has no self-adjoint strong-resolvent limit in its physical boundary energy convention. At every fixed \(\kappa>0\), hard cutoff removal sends at least \(68.2689\%\) of the spectral probability of every fixed normalized preparation below every fixed energy threshold. This includes the original two-pair port and any preparations converging to it in norm. The result is a bound on spectral projections. It resolves the literal sharp-cutoff dynamics in this convention and rules out a common hard and heat limit of that prescription. An interacting completion requires a changed source, transfer, or physical representation. Original affine mass law ([archive reference 1](#research-archive-1)) · Earlier energy-expectation obstruction ([archive reference 2](#research-archive-2))

## Fix the physical cap and test bounded-energy states

Let \(N\) be the hard Dirichlet mode cutoff, \(a<y<b<0\), \(w=\sinh^2y\), \(c=\kappa w/(2\pi)\), and \(C_\kappa=\pi/(\kappa w(b))\). First work in the active Fock space on modes \(1,\ldots,N\). The positive deficit of the original mass is
\[
D_N=C_\kappa I-H_N
=\frac{\pi}{\kappa}\int_{[a,b]} T_N(b,s)T_N(b,s)^*\,d\nu(s),\qquad
d\nu=w(a)^{-1}\delta_a+(w^{-1})'(s)\,ds .
\]
If the first harmonic contact is carried as a running source, its measure is at least \(d\nu\), and the same cap convention sets the scalar part. The proof uses only a positive lower bound on the density of this measure near \(b\). When the free dispersion of omitted modes is restored, those hard-cutoff modes are free spectators. Fixed finite-mode inputs have the spectator vacuum for all sufficiently large \(N\), so their spectral probabilities are given by the active operator.

Denote by \(p_N(y)\) and \(d_N(y)\) the momentum and derivative coefficient vectors. With \(Q_{p_N}=i(a^*(p_N)-a(p_N))\) and \(Q_{d_N}=a^*(d_N)+a(d_N)\), define the positive-square generator and its contractive transfer by
\[
K_N(y)=\frac{c(y)}2\left(Q_{p_N(y)}^2+Q_{d_N(y)}^2\right),\qquad
T_N^+(b,s).
\]
Wick subtraction is scalar at each cut. Consequently the exact Wick Gram is
\[
T_N(b,s)T_N(b,s)^*
=e^{\Xi_N(b-s)} T_N^+(b,s)T_N^+(b,s)^*,\qquad
\Xi_N(t)=\int_{b-t}^b c(y)\big(\|p_N(y)\|^2+\|d_N(y)\|^2\big)\,dy .
\]
For any unit vector \(\psi\) with \(\langle\psi,D_N\psi\rangle\le R_N\), and any interval \(I_N\subset(0,b-a)\) next to the outer wall, positivity implies there is a \(t\in I_N\) with
\[
\|T_N^+(b,b-t)^*\psi\|
\le
\left(\frac{R_N}{c_0 |I_N|e^{\inf_{I_N}\Xi_N}}\right)^{1/2}.
\]
Here \(c_0>0\) is a fixed lower bound for the radial source density including \(\pi/\kappa\). The interval and all estimates below are uniform over such \(\psi\).

## Resolve a shrinking collar beside the Dirichlet wall

At the outer wall, \(p_N(b)=0\). Put
\[
f_N=d_N(b)/\|d_N(b)\|,\qquad X_N=a^*(f_N)+a(f_N),\qquad
k_N=c(b)\|d_N(b)\|^2,\qquad A_N=k_N X_N^2/2 .
\]
Then \(K_N(b)=A_N\). The vacuum law of \(X_N\) is standard normal. The Dirichlet mode asymptotics give \(k_N\asymp N^2\) and \(f_N\rightharpoonup0\) in one-particle space. In particular fixed canonical modes have vanishing overlap with the wall quadrature.

For \(x=b-y\) small the exact Dirichlet equations give
\[
\|p_N(b-x)\|\le C N^2x,\qquad
\|d_N(b-x)-d_N(b)\|\le C(Nx+N^3 x^2).
\]
Indeed \(d_n'=-a_0 d_n-\omega_n p_n\), with \(a_0=(\log\sqrt r)'\); at the wall its derivative is parallel to the derivative vector itself. The estimate for \(p_N\) follows by integrating each standing wave from the wall and using \(|u_n'|\le C\omega_n\). Weight variation in \(c\) contributes the same first-order bound. With \(t=O(\log N/N^2)\), it follows that
\[
\Xi_N(t)=k_N t+O\!\left(\frac{(\log N)^3}{N^2}\right).
\]
In the single oscillator \(X_N\) representation, factor out the orthogonal Fock space. On smooth vector-valued functions supported in \(|X_N|\le r\), with a fixed occupation ceiling in the orthogonal space, the remainder \(V_N(x)=K_N(b-x)-A_N\) is a differential operator of order at most two in \(X_N\). It raises the orthogonal occupation by at most two. For a fixed Sobolev index \(j\), its norm from \(H^{j+2}\) to \(H^j\) on these functions is bounded by
\[
C_j b_N(x), \qquad b_N(x)=N^2x+N^4x^2 .
\]
For this bound, expand the difference of the derivative squares as a sum of products with one factor \(d_N(b-x)-d_N(b)\). The momentum square is bounded by \(\|p_N(b-x)\|^2\). In the orthogonal Fock factors the norm of any creation or annihilation is bounded by its one-particle coefficient norm times the square root of the occupation ceiling plus one. Compact \(X_N\) support bounds multiplication and its derivatives. The constants depend on the ceiling and \(r,j\), and are uniform in \(N\). In particular \(\int_0^t b_N(x)dx=O(N^{-2}(\log N)^3)\) on this collar.

## Use bounded-energy vectors to rule out the wall-localized component

Take a fixed finite-mode, finite-occupation vector \(v\), and a real \(\chi\in C_c^\infty((-r,r))\) with \(0\le\chi\le1\) and \(r<1\). The vector \(u_N=\chi(X_N)v\) has uniformly bounded Sobolev norms in the wall coordinate and bounded orthogonal occupation. Rotation of the one-particle axes preserves total particle number on \(v\), and multiplication by \(\chi\) only changes the occupation in the wall oscillator.

The operator \(T_N^+\) nearly inverts a finite backward expansion on these vectors. Define
\[
z_0(t)=e^{tA_N}u_N,\qquad
z_{j+1}(t)=\int_0^t e^{(t-x)A_N}V_N(x)z_j(x)\,dx,\qquad
z(t)=\sum_{j=0}^{m-1}z_j(t).
\]
Each finite term stays supported in \(|X_N|\le r\), so the positive exponential of \(A_N\) is bounded on its support. The derivative with respect to the initial cut is \(\partial_t T_N^+(b,b-t)=-T_N^+(b,b-t)K_N(b-t)\). Differentiating the product gives
\[
T_N^+(b,b-t)z(t)-u_N
=-\int_0^t T_N^+(b,b-x)V_N(x)z_{m-1}(x)\,dx .
\]
The identity can also be obtained on a finite occupation compression and passed to the limit at each fixed \(N\). All \(z_j\) are smooth, compact in the wall variable and have finite orthogonal occupation, so they are in the number graph domain on which the quadratic generator acts. Uniform graph bounds at fixed radial cutoff justify the contraction limit and the variation identity. [All-occupation transfer bounds](btz-continuum-with-finite-aperture.md#construct-the-radial-transfer-on-all-particle-sectors)

The finite expansion bounds follow directly by iterating its integrals. Each remainder costs \(b_N(x)\) and at most two Sobolev derivatives. Differentiating the exponentials costs powers of \(1+k_Nt\), and the exponential factors multiply to at most \(e^{k_Ntr^2/2}\). For fixed \(m\), on \(t=O(\log N/N^2)\),
\[
\begin{aligned}
\|z(t)\|&\le C e^{k_Ntr^2/2}(\log N)^{C_m},\\
\|T_N^+(b,b-t)z(t)-u_N\|
 &\le C e^{k_Ntr^2/2}N^{-2m}(\log N)^{C_m}.
\end{aligned}
\]
The \(m\)-th power in the second line includes the final integrated remainder. Its factor \(N^{-2m}\) comes from the integrated \(b_N\) bound. This argument uses a finite approximate inverse on the selected wall component.

Choose the time interval \(I_N=[M,M(1+\epsilon)]\log N/k_N\). Suppose \(R_N\le C(1+N)^p\) with \(p\ge0\), including a fixed energy bound. One can choose \(M>0\) and then \(\epsilon>0\) so that
\[
\frac{M(1+\epsilon)r^2}{2}<\frac{M-p-2}{2}.
\]
Then choose \(m\) with \(2m>M(1+\epsilon)r^2/2\). With the \(t\) supplied by the positive deficit integral, the transfer error goes to zero and
\[
|\langle u_N,\psi\rangle|
\le o(1)+\|z(t)\|\,\|T_N^+(b,b-t)^*\psi\|=o(1).
\]
Indeed the second norm decays as \(N^{-(M-p-2)/2}\) up to logarithmic factors, from \(\Xi_N(t)\ge M\log N+o(1)\) and \(|I_N|\asymp \log N/N^2\). The result is uniform over unit vectors whose deficit expectation is at most \(R_N\). It applies in particular to all unit vectors in a fixed finite spectral window. Along \(N=109^j\) the collar size is \(O(j109^{-2j})\), and the argument still uses the continuous cut and its exact source weight.

## Bound loss from the physical resolvent

Let \(P_N(R)=\mathbf1_{[C_\kappa-R,C_\kappa]}(H_N)\), so any active unit vector in its range has deficit expectation at most \(R\). The uniform estimate above gives \(P_N(R)\chi(X_N)v\to0\) in norm. Since \(f_N\rightharpoonup0\), the spectral law of \(X_N\) on each fixed finite-mode \(v\) tends to the standard normal law times \(\|v\|^2\). To see this, split \(f_N\) at the highest mode used by \(v\). The low part tends to zero in norm and the vacuum in the orthogonal high modes contributes the Gaussian Weyl factor. Thus
\[
\limsup_{N\to\infty}\|P_N(R)v\|^2
\le \lim_{N\to\infty}\|(1-\chi(X_N))v\|^2
=\mathbb E[(1-\chi(Z))^2]\,\|v\|^2,\qquad Z\sim N(0,1).
\]
Approximate the indicator of \((-r,r)\) by such \(\chi\), then take \(r\uparrow1\). Density and the contraction bound on the spectral projectors extend the result to every fixed \(v\), including limits in norm of cutoff-dependent input vectors. For unit \(v\) this proves
\[
\limsup_{N\to\infty}\langle v,P_N(R)v\rangle
\le 1-p_*,\qquad
p_*=\mathbb P(|Z|<1)=\operatorname{erf}(1/\sqrt2)=0.6826894921\ldots .
\]
In the active sector the spectrum lies below \(C_\kappa\), hence \(p_*\) is a lower bound on the probability escaping to negative infinite energy. For the full Hamiltonian with hard free spectators, every finite-mode test has the same result in its spectator vacuum, which again extends by density. The same argument excludes finite-energy tightness after a scalar calibration bounded by any fixed power of \(N\). For such a shift, a fixed energy window gives the polynomial bound on \(\langle D_N\rangle\) used in the proof.

Freezing the positive generator at the wall gives a scalar control that attains the Gaussian fraction. With unit radial weight on \(0<t<(\log N)^2/k_N\), its deficit is multiplication by
\[
\int_0^{(\log N)^2/k_N} e^{k_Nt(1-X_N^2)}\,dt.
\]
At fixed wall coordinate \(x\), this tends to infinity for \(|x|<1\) and to zero for \(|x|>1\). Gaussian integration then gives escape probability \(p_*\) in that control. The inequality above applies to the actual ordered transfer with its varying coefficients and all the other positive radial source terms.

For the matched norm-convergent pair insertions \(J_N\), let \(R_N(z)=J_N^*(H_N-z)^{-1}J_N\). Quadratic-form testing on the two-dimensional port gives
\[
\limsup_{N\to\infty} \eta\,\operatorname{Im}R_N(C_\kappa+i\eta)
\ \preceq\ (1-p_*) I_2,\qquad \eta>0 .
\]
One first bounds the integrand by one on a fixed window and by \(\eta^2/(\eta^2+R^2)\) outside it, then sends \(R\) to infinity. A self-adjoint strong-resolvent limit would have full spectral probability in this test as \(\eta\to\infty\). A limiting compressed resolvent of a self-adjoint evolution with the same isometric port would also have full mass. This rules out both in the fixed boundary energy convention.

The theorem concerns the original ordered Wick transfer, its exact physical cap and the original norm-matched preparations. The source-only harmonic correction is covered. A cutoff-dependent energy origin with superpolynomial growth or an inequivalent preparation frame requires a different analysis. The previously proved zero-aperture positive-operator model changes the transfer and has its own full-mass matched receiver. The construction that would select a physical replacement from the original Einstein–matter data still needs an independent finite response. [Positive-operator completion](btz-unsmeared-positive-operator-completion.md) · Full spectral mass test ([archive reference 3](#research-archive-3))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md#integrate-the-radial-constraint-at-finite-coupling`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/btz-sharp-finite-coupling-determinant.md#carry-the-divergence-through-the-full-boundary-mass`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/btz-dynamic-bath-receiver.md#detect-spectral-weight-lost-to-infinite-bath-energy`
