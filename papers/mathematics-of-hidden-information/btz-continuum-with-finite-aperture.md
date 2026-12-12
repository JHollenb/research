# The circular BTZ quantum continuum with a finite radial aperture

On the massless circular BTZ Dirichlet annulus, a fixed positive physical aperture gives a finite-coupling continuum Hamiltonian on the whole bosonic Fock space. The modes and occupation cutoffs can both be removed in norm resolvent. The interacting vacuum, its matched coherent pair receiver, and the complete flagged channel have corresponding limits. The unsmeared prescription has a distinct short-distance problem. Even on the free vacuum, the coupling derivative of an interior radial transfer has a norm growing linearly with the hard mode cutoff. An exact radial Gaussian reduction exposes this term without cutting particle number. Prior annulus and sharp stress calculation ([archive reference 1](#research-archive-1)) · Original paired receiver ([archive reference 2](#research-archive-2)) · Quantum Map ([archive reference 3](#research-archive-3))

## Define the physical aperture and keep the free energy fixed

Use the archived massless annulus, with vacuum tortoise coordinate $s\in[y_i,y_o]$, $w(s)=\sinh^2s>0$, and the Dirichlet frequencies $\omega_n>0$. Write the real mode coefficients of the momentum and differentiated field as $p_n(s),d_n(s)$ in the native normalization. Fix a positive length $\sigma$ in this coordinate and multiply each coefficient by $g_n=e^{-\sigma^2\omega_n^2}$ before forming the squares. This is heat smoothing of the field in the free radial mode operator at a fixed physical width. Define $e_\sigma(s)$ as the same local quadratic expression, Wick referenced to the free vacuum. At $\kappa=0$ its integral is $H_{0,\sigma}=d\Gamma(\omega g^2)$. The matched Hamiltonian keeps the original free dispersion by adding $D_\sigma=H_0-H_{0,\sigma}=d\Gamma(\omega(1-g^2))$ only after the gravitational calculation. Thus the aperture changes the nonlinear interaction and the $\kappa=0$ Hamiltonian is exactly $H_0$. The particle cutoffs below are only for proving convergence. The aperture is a specified interaction choice held fixed when they are removed.

## Construct the radial transfer on all particle sectors

With $c(s)=\kappa w(s)/(2\pi)$, use the ordered imaginary-time transfer $\partial_yT_\sigma(y,s)=-c(y)e_\sigma(y)T_\sigma(y,s)$. At a fixed radius $e_\sigma$ is a sum of two self-adjoint field squares minus its finite free vacuum value $v_\sigma(s)=(\|p_\sigma(s)\|^2+\|d_\sigma(s)\|^2)/2$. On the compact annulus $\omega_n\asymp n$ and $|p_n|+|d_n|\le C\sqrt n$. The two filtered one-particle vectors are continuous in $\ell^2$ and have uniform Gaussian tails. Consequently every truncated transfer and its adjoint are bounded in norm by $\exp\int c(s)v_\sigma(s)\,ds$, uniformly in both cutoffs and in the radial endpoints.

Here is a common-domain proof of strong convergence. Set $L=\mathcal N+1$ for the Fock number operator. A Wick quadratic $e$ with these coefficients is bounded as a map from $D(L)$ to Fock space. Its pair terms change the particle number by two. For both $r=1,2$, the commutators $[L^r,e]L^{-r}$ are bounded uniformly in the cutoffs, by the field-vector norm and the difference of the weights $(n+1)^r$ at occupations two apart. The same bounds hold for a compression by a particle projection commuting with $L$. Along the bounded cutoffs one has

$$
\frac{d}{dy}\|L^r\psi(y)\|^2
\le 2c(y)\left(v_\sigma(y)+\|[L^r,e]L^{-r}\|\right)\|L^r\psi(y)\|^2.
$$

The estimate is obtained by commuting $L^r$ through $e$ and using $e\ge-v_\sigma$. It also applies with the radial ordering reversed for the adjoint. Duhamel's formula compares arbitrary cutoffs on the dense core $D(L^2)$. The difference of the mode cutoffs is bounded from $D(L)$ by a constant times the tails of $p_\sigma,d_\sigma$. The difference of the occupation cutoffs is $O(m^{-1})$ from $D(L^2)$ if $m$ is the smaller cutoff, since the number-changing terms connect only neighboring sectors two apart. These bounds make the transfers and their adjoints uniformly strongly Cauchy on the annulus. The bound on their ordinary norms extends the result to every Fock vector. Piecewise time-constant densities give the same limit by the same estimate and the uniform norm continuity of the filtered coefficient vectors.

The radial integration by parts then gives the bounded self-adjoint geometric correction at every fixed $\kappa>0$.

$$
\begin{aligned}
G_\sigma(s)&=T_\sigma(y_o,s)T_\sigma(y_o,s)^\dagger,\\
F_\sigma&=w(y_i)^{-1}G_\sigma(y_i)+\int_{y_i}^{y_o}(w^{-1})'(s)G_\sigma(s)\,ds,\\
H_{\mathrm{geom},\sigma}&=\frac{\pi}{\kappa}\big[w(y_o)^{-1}I-F_\sigma\big],\\
H_{\mathrm{matched},\sigma}&=D_\sigma+H_{\mathrm{geom},\sigma}.
\end{aligned}
$$

Both weights in $F_\sigma$ are positive. Strong limits of the two transfer factors and the uniform norm bound give the strong radial integral and uniform bounds for $H_{\mathrm{geom},\sigma}$. This uses the full noncommuting order. Unfiltered finite-mode identity and geometric weight ([archive reference 4](#research-archive-4))

## Obtain the vacuum and the entire flagged receiver

The one-particle energies of $D_\sigma$ are strictly positive and tend to infinity. Thus $D_\sigma$ has compact resolvent on Fock space. With a finite-mode geometric term, leave the other modes as free spectators. The resulting diagonal operator $D_{\sigma,N}=H_0-d\Gamma(\omega g^2\mathbf1_{n\le N})$ converges in norm resolvent to $D_\sigma$. Its difference is relatively bounded by $\sup_{n>N}g_n^2/(1-g_n^2)$ times $D_\sigma$. The geometric terms converge strongly and are uniformly bounded. Their products with the compact free resolvent converge in norm. Factoring the full resolvent at $z=iY$ with $Y$ larger than the uniform bound on the geometric term and using Neumann inversion proves norm-resolvent convergence of the full Hamiltonian. Adding the bounded term preserves compact resolvent.

The ground state is simple. In the real Gaussian representation of the free Fock space, the constant-step transfers preserve positivity by the heat and multiplication product formula for the two field squares. Their strong limits and $F_\sigma$ preserve positivity as well. The semigroup $e^{-tD_\sigma}$ improves positivity for $t>0$. Indeed its product Mehler kernel has one-coordinate correlations $r_n=e^{-t\omega_n(1-g_n^2)}$, with $\sum_n r_n^2<\infty$. The finite product kernels converge in $L^2$ since their squared norms are $\prod_n(1-r_n^2)^{-1}$. The sum of their logarithms has summable tail means and variances under the product Gaussian reference, so the limiting density is strictly positive almost everywhere. The bounded positive-preserving insertions of $\pi F_\sigma/\kappa$ in the imaginary-time Dyson expansion preserve the strictly positive free term. Compact resolvent and positivity improvement give a simple ground vector with positive free-vacuum overlap. Norm-resolvent convergence then gives convergence of the ground projection and of the vacuum-plane rotation used in the paired receiver.

Let $J$ insert the orthonormal pair rails $(1,4)$ and $(2,3)$, and let $U_\sigma$ carry the free vacuum to the interacting ground vector by the positive-overlap plane rotation. Define $M_\sigma(t)=J^\dagger U_\sigma^\dagger e^{-it(H_{\mathrm{matched},\sigma}-E_g)}U_\sigma J$. The same formula with $U_\sigma=I$ describes the fixed bare port. For either choice the continuum channel at every real time is

$$
\rho\longmapsto M_\sigma(t)\rho M_\sigma(t)^\dagger\ \oplus\
\operatorname{Tr}[(I-M_\sigma(t)^\dagger M_\sigma(t))\rho]\,|e\rangle\langle e|.
$$

Strong convergence of the unitaries is uniform on compact time intervals, and the input and success port are finite-dimensional. Thus the success matrices converge in norm and the channels converge even with an untouched reference. More explicitly the diamond distance is at most $4\|M_N-M\|$ by expanding the success map and its complementary erasure effect. The construction includes quantum evolution at any finite time without an occupation restriction. The apparatus here is the coherent pair port of the annulus, with states carried together when using the vacuum frame. Original readout and frame ([archive reference 5](#research-archive-5))

## Evaluate a transition by exact Gaussian radial reduction

At any finite mode regulator the full radial transfer is quadratic in the creation and annihilation operators, even with arbitrarily many quanta. In the Bargmann representation, the action of $T(y_o,s)^\dagger$ on an unnormalized coherent state with label $u$ is

$$
\exp\big(\ell+\tfrac12 z^T Zz+z^TBu+\tfrac12 u^TCu\big).
$$

Write $A=pp^T+dd^T$ and $K=dd^T-pp^T$ for the local number and pair matrices. At $s=y_o$, $(Z,B,C,\ell)=(0,I,0,0)$. In the reverse radial variable $x=y_o-s$, the coefficient equations follow from creation as multiplication by $z$ and annihilation as differentiation. They are

$$
\begin{aligned}
Z'&=-c(K+AZ+ZA+ZKZ),& B'&=-c(A+ZK)B,\\
C'&=-c B^T K B,&\ell'&=-\tfrac{c}{2}\operatorname{tr}(KZ).
\end{aligned}
$$

The vacuum Gram is $G_{00}=e^{2\ell}\det(I-Z^2)^{-1/2}$. The normalized coherent Gram has self-pairing $S=C+B^TZ(I-Z^2)^{-1}B$ and cross matrix $D=B^T(I-Z^2)^{-1}B$. Differentiating in the four rail labels gives $G_{14,23}/G_{00}=S_{14}S_{23}+D_{12}D_{43}+D_{13}D_{42}$. Only the first four columns of $B$ are needed for this read. The radial integral therefore includes the action of all occupation levels before the receiver is evaluated. [Gaussian operator representation](https://arxiv.org/abs/quant-ph/0308064) · Ray and ODE replay ([archive reference 6](#research-archive-6))

For $\kappa=0.0004$ and the example aperture $\sigma=0.04$ in the native tortoise units, the off-diagonal Hamiltonian entry on the bare rails is approximately $-9.3706134\times10^{-4}$. The corresponding receiver transition probability has the continuum short-time coefficient $\lim_{t\to0}P_{14\to23}(t)/t^2\simeq 8.78084\times10^{-7}$. It follows directly from differentiability on the prepared vector, which is in $D(D_\sigma)$. The 48-, 64- and 80-mode integrations differ by at most $1.3\times10^{-12}$ on this entry. Tightening the radial integration at 64 modes moves it by $5.9\times10^{-15}$. A separate four-mode calculation with the previous finite-occupation local matrix flow differs by $2.42\times10^{-9}$ on the same off-diagonal entry at 1,024 radial cells and occupation ceiling six. The number quoted is a numerical estimate of a well-defined continuum Hamiltonian matrix element. All-occupation results and sharp controls ([archive reference 7](#research-archive-7))

## Resolve the singularity of an interior sharp cut

Fix a lower endpoint $s$ strictly inside the annulus. At zero coupling the first derivative of the sharp transfer on the vacuum is $-(2\pi)^{-1}\int_s^{y_o} w(y)e(y)\,dy\,|\Omega\rangle$. It is a pure two-particle vector. The pair matrix of the integral is $W_{mn}(s)=\int_s^{y_o}w(d_m d_n-p_m p_n)\,dy$. With $L_y=y_o-y_i$, $k_n=\pi n/L_y$, Dirichlet asymptotics and the pair primitive give, uniformly when $m,n$ lie in compact positive fractions of the cutoff,

$$
W_{mn}(s)=-\frac{w(s)}{L_y}\frac{\sqrt{k_m k_n}}{k_m+k_n}
\sin\big((k_m+k_n)(s-y_i)\big)+o(1).
$$

To see the endpoint origin, the primitive of $d_m d_n-p_m p_n$ is

$$
\frac{\omega_m u_m u'_n+\omega_n u'_m u_n}{2\sqrt{\omega_m\omega_n}(\omega_m+\omega_n)}
-\frac{a u_m u_n}{2\sqrt{\omega_m\omega_n}}.
$$

It follows by the Dirichlet mode equation and vanishes at the outer wall. Integrating against $w'$ gains an inverse high frequency. At the interior lower endpoint it instead leaves the displayed order-one term. The primitive is uniformly bounded on the full index quadrant by the mode and derivative bounds. Removing thin strips near either index axis therefore costs a uniformly small fraction of the normalized sum. On the remaining rectangles, the oscillatory part of the squared sine vanishes under summation by parts because $0<(s-y_i)\pi/L_y<\pi$. The squared sine averages to $1/2$ even at rational interior positions. The multiplication of the pair matrix by two creation operators has squared norm $2\|W\|_{\rm HS}^2$. Therefore

$$
\lim_{N\to\infty}\frac{\|\partial_\kappa T_{0,N}(y_o,s)^\dagger\Omega\|^2}{N^2}
=\frac{w(s)^2}{16\pi^2 L_y^2}\left(\log 2-\frac12\right).
$$

Here $\partial_\kappa T_{0,N}$ denotes the derivative at $\kappa=0$. The continuum heat-aperture limit gives an independent exact coefficient. In the variables $x=\sigma k_m$, $z=\sigma k_n$, Gaussian weights bound the distant spectral tail and the same oscillatory average applies. The resulting dimensionless integral is $\int_{\mathbb R_+^2}xz(x+z)^{-2}e^{-2(x^2+z^2)}dx\,dz=(\pi-2)/16$, obtained by a polar integral. Hence

$$
\lim_{\sigma\downarrow0}\sigma^2\|\partial_\kappa T_{0,\sigma}(y_o,s)^\dagger\Omega\|^2
=\frac{w(s)^2(\pi-2)}{256\pi^4}.
$$

An independent evaluation of the exact primitive at the annulus midpoint gives ratios to the predicted coefficient of $1.00194$ at $N=512$ and $0.99826$ at $\sigma=0.006$. The disagreement shrinks along both resolutions. This is a divergence in an orthogonal pair component. Recalibrating a scalar vacuum phase leaves it intact. It rules out a sharp extrapolation with a cutoff-uniform differentiable vacuum transfer at zero coupling on the original Fock space. In the all-occupation point-stress runs from $N=8$ to $109$, the uncalibrated vacuum expectation moves from about $-0.000631$ to $-0.1866$. The fixed pair gap relative to the bare vacuum moves from $9.23282$ to $9.22884$ before finite-coupling renormalization. These finite observations leave the sharp finite-coupling limit unresolved. The all-mode theorem here holds at positive aperture on the circular annulus. The extension to the unsmeared constraint, both sides of the horizon, angular modes and the gravitationally loaded local detector requires further dynamics and renormalization. Numerical controls ([archive reference 7](#research-archive-7)) · Prior stationary quartet obstruction ([archive reference 8](#research-archive-8)) · Prior finite-coupling bath test ([archive reference 9](#research-archive-9))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/btz-native-vacuum-and-receiver-matching.md`
- <a id="research-archive-3"></a>Archive reference 3 · `obsidian/indexes/quantum-map.md#black-hole-channels-and-quantum-probes-of-geometry`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md#integrate-the-radial-constraint-at-finite-coupling`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/btz-native-vacuum-and-receiver-matching.md#carry-the-input-and-detector-in-the-same-frame`
- <a id="research-archive-6"></a>Archive reference 6 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_gaussian_radial_continuum.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/btz-gaussian-radial-continuum.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md#locate-the-quartet-tail-in-the-radial-integral`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/btz-quartet-finite-coupling-test.md`
