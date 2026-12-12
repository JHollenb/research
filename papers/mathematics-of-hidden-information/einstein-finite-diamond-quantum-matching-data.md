# What fixes the finite-diamond four-graviton amplitude

The classical moving-diamond data and the full asymptotic two-loop packet benchmark leave an independent finite-boundary direction in Einstein EFT. A covariant interaction supported on the null sides gives an explicit example. Its first four-packet contribution has the same coupling order as the two-loop benchmark. It is gauge invariant, survives on the original $--++$ packets at finite radius, and vanishes in the radius limit. A separate state-compression criterion identifies exactly what the incoming Gaussian state would have to determine in the native relative algebra. Classical and EFT packet results ([archive reference 1](#research-archive-1)) · Quantum Map ([archive reference 2](#research-archive-2))

## A finite null-side interaction at two-loop order

Use the same area and angular chart as the classical boundary calculation. Let $v=\rho/\rho_S$ along a generator, with $\rho^2$ the local area density and $\rho_S^2$ its value at the common corner. Define $u=Rv$ and normalize the null tangent $\ell$ by $\ell[u]=1$. Let $E_{AB}=C(e_A,\ell,e_B,\ell)$ in an orthonormal screen, where $C$ is the Weyl tensor. Choose a real nonnegative $w$ supported in $2/3<v<1$ on the two null sides. If cap or corner positions vary perturbatively, a bump with support away from the ends still sits inside the null sides. In $8\pi G_N$ units for the classical geometric results no change of source normalization is implied. Area clock and matched coordinates ([archive reference 3](#research-archive-3))

In a finite-region EFT whose boundary normalization permits finite local terms, consider

$$
\Delta I=\frac{\hbar^2\lambda\,\kappa^2}{64(4\pi)^4}
\sum_{\mathcal N_s}\int du\,dA\,u^3 w(v)\,[E_{AB}E^{AB}]^2.
$$

The area clock fixes the scale of $\ell$. The integrand is a scalar of the attached boundary geometry and is invariant under changes of coordinates and screen frame. Its support can be placed strictly inside the sides, away from the two caps and the joint. Its variation against local side data is an interaction on that support. In particular it is a different contribution from a generating function evaluated only on the cuts.

In four dimensions $E$ has dimension $L^{-2}$ and $u^3(E_{AB}E^{AB})^2$ has dimension $L^{-5}$. The measure $du\,dA$ and $\kappa^2$ supply $L^5$. Around flat space each $E$ starts at first order in $g-\eta$. Thus at four external legs and fixed $\hbar=1$ this insertion has prefactor $i\lambda\kappa^6/[64(4\pi)^4]$, the four-dimensional coupling factor of the two-loop benchmark times $\lambda$. The term contributes no classical dynamics and has no source derivatives below degree four at the flat background. Corrections to the clock, region, nonlinear state transport and screen fields multiply at least degree five in this insertion. Its four-leg response therefore uses the already matched free states. The coefficient $\lambda$ labels a finite boundary interaction. Whether a specific microscopic prescription generates or excludes this term is a separate claim.

## Matrix element on the original packets

For a plane wave of canonical metric polarization $h$ and covector $p$, let $V_A=(p\cdot\ell)e_A-(p\cdot e_A)\ell$. Then $E_{AB}^{(1)}=\tfrac12 h(V_A,V_B)$ times the plane phase. Since $p(V_A)=0$, either pure-gauge replacement $h=p\otimes\xi+\xi\otimes p$ gives zero identically. A definite-helicity wave gives a rank-one chiral screen tensor, proportional to $m_A m_B$ or $\overline m_A\overline m_B$. The bilinear contraction of two tensors with the same chirality is zero because $m_A m^A=0$. The four-leg insertion is

$$
8\big[(E_1:E_2)(E_3:E_4)+(E_1:E_3)(E_2:E_4)+(E_1:E_4)(E_2:E_3)\big].
$$

Every pairing for $++++$ and $-+++$ contains a same-chirality contraction, so both elements vanish exactly. The forward and backward sides each give the exact $--++$ angular integral $\pi/420$ on the four central plane modes. This follows by contracting with the screen projector $\delta_{ij}-n_i n_j$ and integrating the resulting polynomial using the even sphere moments. The sum of the four plane momenta is zero for this fixture. Packet and exact center calculation ([archive reference 4](#research-archive-4))

The two-sphere calculation uses $w(v)=\exp[1-1/(1-z^2)]$ for $z=6v-5$, with zero outside $|z|<1$. The following values give the shift per unit $\lambda$ in the hard matrix element after the common two-loop factor is removed. Both numerical plans use the original compact packets, with their helicity sections and translation phases.

| Radius | $--++$ shift per unit $\lambda$ |
| --- | ---: |
| $1.7$ | $3.5780\times10^{-14}+7.13\times10^{-17}i$ |
| $3.4$ | $2.2811\times10^{-12}+4.55\times10^{-15}i$ |
| $24$ | $2.1916\times10^{-7}+4.33\times10^{-10}i$ |
| $54$ | $9.6565\times10^{-6}+2.15\times10^{-8}i$ |
| $109$ | $5.2705\times10^{-6}+1.23\times10^{-8}i$ |

These are means of the two scrambles. At $R=109$ their real parts range from $5.2595\times10^{-6}$ to $5.2815\times10^{-6}$. The imaginary part there is more sensitive to refinement. The $--++$ response is outside the bulk $c_\star$ direction because the Einstein EFT $R^3$ response vanishes in that channel. All complex values and controls ([archive reference 5](#research-archive-5)) · Bulk matching direction ([archive reference 6](#research-archive-6))

### Strict nonzero response on the full packets

The same family admits an exact nonzero check that does not rely on numerical cancellation over the sphere. Use the future cone side and localize the nonnegative angular weight near $n=+\hat z$, defined in the existing angular frame. At the pole use the transverse $x,y$ screen and $\ell=(-1,0,0,1)$. In the original spinor section the $xx$ component of the linear tidal tensor before multiplying the propagation and translation phases is $E^2\alpha^4=(E+k_z)^2/4>0$ for either helicity, where $\alpha=\sqrt{(E+k_z)/(2E)}$. This follows by projecting the polarization vector on the screen in the two null slots. Its nonzero chiral matrix is a real positive multiple of $\bigl(\begin{smallmatrix}1&\pm i\\ \pm i&-1\end{smallmatrix}\bigr)$. Contracting opposite chiralities gives four times the product of their $xx$ components.

At the pole in the $--++$ contact, the two surviving pairings have the same strictly positive prefactor. The center phases cancel, and across the four support balls the residual phase obeys

$$
|\Delta\Phi|
\le \sum_{j=1}^4 w_j\bigl(R+R/3+|\boldsymbol d_j|\bigr)<1
\qquad (R=1.7),
$$

where $w_j$ is a momentum support radius and $\boldsymbol d_j$ is its translation. The inequality follows from the exact decimal support data, the Lipschitz bound $|E(k)-E(c)|\le|k-c|$, and $|t|\le R/3$. Every momentum tuple then contributes a positive real part at the pole when multiplied by its positive envelope. Compactness of the momentum supports and radial interval gives an open angular patch on which the real part stays positive. A nonnegative test function supported there produces a strictly nonzero matrix element on the original profiles. Packet support and translation data ([archive reference 7](#research-archive-7))

### The asymptotic comparison leaves this coefficient free

On the two sides between caps and corner, $|\boldsymbol x|\ge2R/3$ and $|t|\le R/3$ on the flat reference. The gradient of the momentum phase of each free wave has norm at least $R/3$. Integration by parts on the smooth compact momentum support therefore gives uniform decay faster than any inverse power of $R$ for the linear wave and its derivatives on both sides. The translation phases can be included in the smooth momentum amplitude. The side measure and the factor $u^3$ grow polynomially, so the entire contact also decays faster than any inverse power. Thus every fixed $\lambda$ leaves the same asymptotic Einstein packet benchmark and changes a finite-diamond element in this EFT family. The conclusion concerns determination from the existing matching data when the boundary EFT normalization is left open.

## When the incoming state fixes the native matrix element

Let $\mathcal B$ be the incoming subalgebra in the native observable algebra $\mathcal A$. Let $\phi$ be its specified pure Gaussian state and let $p$ be the support of its normal extension in $\mathcal B^{**}$, viewed in $\mathcal A^{**}$. This is a minimal projection in $\mathcal B^{**}$. Every state of $\mathcal A$ extending $\phi$ has expectation one on $p$, so its normal extension acts on $X$ through $pXp$. Conversely any normal state of $p\mathcal A^{**}p$ gives an extension by compression, because $pbp=\phi(b)p$ for each $b\in\mathcal B$. Since normal states separate elements of that corner, the precise criterion is

$$
\omega(X)\text{ is fixed by }\phi
\quad\Longleftrightarrow\quad
pXp=\lambda_X p .
$$

This applies to finite combinations of bounded relative-source insertions defining a connected packet read before differentiating the sources. It also applies when restricting the candidate extensions to pure states. The state extensions form a weak-star compact face because $\phi$ is pure. If the real or imaginary part of a read varies over the face, its extrema are attained at pure extensions. At the native target $X$, the relevant compressed hard product must be determined or its state chosen. The incoming purity, the existence of some extension, and the free endpoint data do not themselves evaluate that product. [Full-algebra state choice and GNS packet overlaps, Eq. 4.16](https://arxiv.org/html/2611.34924v1#S4.SS2) · Target and phase transport ([archive reference 8](#research-archive-8))

## A quartic canonical lift from the cap covector

In a finite regularization with nondegenerate free reduced form, write the cap potential on a common coordinate neighborhood as $\theta=\theta_0+\alpha_2+\alpha_3+O(z^4)$, with $\theta_0=p\,dq$. The degree counts coefficients of a one-form. This assumes the flat potential and its exact linear discrepancy have been aligned first. Interpolate $\theta_s=\theta_0+s(\theta-\theta_0)$ and let the flow $\Phi_s$ be generated by $\iota_{X_s}d\theta_s=-(\theta-\theta_0)$. The path remains nondegenerate near the vacuum. Cartan's formula gives

$$
\frac{d}{ds}\Phi_s^*\theta_s
=d\!\left[\Phi_s^*(\theta_s(X_s))\right].
$$

Consequently $\Phi_1^*\theta=\theta_0+d\chi$ with $\chi=\int_0^1\Phi_s^*(\theta_s(X_s))\,ds$. This construction corrects the symplectic form before taking the primitive, so the individual nonzero curls in the archived corner terms need not vanish for the algorithm to apply to the full cap potential.

With $\omega_0=d\theta_0$, solve the three linear contractions

$$
\iota_{X_2}\omega_0=-\alpha_2,\qquad
\iota_{X_{30}}\omega_0=-\alpha_3,\qquad
\iota_{X_{31}}\omega_0=-\iota_{X_2}d\alpha_2 .
$$

The cubic transport map is $z+X_2+X_{30}+(X_{31}+D X_2[X_2])/2$. Its degree-three and degree-four endpoint functions are

$$
\chi_3=\theta_0(X_2),\qquad
\chi_4=\theta_0(X_{30})+\tfrac12\bigl[\theta_0(X_{31})+X_2[\chi_3]\bigr].
$$

The quadratic potential term drops out because $\alpha_2(X_2)=-\omega_0(X_2,X_2)=0$. These formulas can be run on both caps once the entire $\alpha_2,\alpha_3$ for the constrained chart are supplied. This is a classical symplectic construction. Its quantum implementation also requires the phase-space representation and the ordered cap kernel. Existing local boundary jets ([archive reference 9](#research-archive-9)) · [Cap phase and reduced potential, Eq. 3.53](https://arxiv.org/html/2611.34924v1#S3.SS4)

The two-loop boundary contact gives a concrete normalization test. The full native matrix still requires the nonlinear fixed-canonical cap maps and a calculation of the interacting compressed product in a specified renormalized representation.

## Continuous radius and external packets

The finite-radius contact $B(R)=\Delta H(R)/\lambda$ has a continuum on both sides of the numerical calculation. Momentum refinements approximate the original continuous packets at fixed $R$. Radius samples approximate a continuous function of $R$. The two approximation errors can be bounded independently.

Let $K_i$ be a momentum support ball of radius $w_i$ with center of energy $1/2$. Its invariant measure is $\Pi(K_i)=(4\pi/3)w_i^3/(2\pi)^3$. The angular average of $1/(2E)$ on each shell around the center is one by the spherical mean value property, since the ball excludes zero momentum. For a unit transverse polarization vector $\varepsilon$ write $h=\varepsilon\otimes\varepsilon$. With $\eta=p(\ell)$, the two screen components of $V_A\cdot\varepsilon$ form the vector $\eta\varepsilon_\perp-p_\perp(\varepsilon\cdot n)$. Transversality and $p_0^2=|\boldsymbol p|^2$ give its squared norm as $\eta^2$. Thus the Frobenius norm of the tidal tensor for a packet $f_i$ is bounded by

$$
\sup\|E_i\|_{\rm F}\le M_i\|f_i\|_{L^2(d\Pi)},\qquad
M_i=2(1/2+w_i)^2\sqrt{\Pi(K_i)} .
$$

The three contractions in the contact have combined magnitude bounded by $24\prod_i\|E_i\|_{\rm F}$. On the reference sides $du\,dA\,u^3=R^6v^5\,dv\,d\Omega$. The bump is at most one, so integrating on both sides gives the constant

$$
C=24\,\frac{8\pi}{6}\big[1-(2/3)^6\big]\prod_i M_i
<6.194\times10^{-11}.
$$

For normalized packets $f_i,g_i$, a telescoping replacement of the four factors now yields

$$
\frac{|B(R;f)-B(R;g)|}{R^6}
\le C\sum_{i=1}^4\|f_i-g_i\|_{L^2(d\Pi)} .
$$

The same estimate holds when each norm is at most one. This proves independence from the external momentum regulator for orthogonal projections converging strongly to the identity on the four support spaces. For a weighted cell average $P_h f_i$ on cells of diameter at most $h$, the smooth original profile obeys $\|P_h f_i-f_i\|_2\le h\sqrt{\Pi(K_i)}\,\sup|\nabla f_i|$. The bound follows by comparing the value at a point with each value entering its cell average. A nested mesh of diameter $109^{-j}$ therefore gives a bound proportional to $109^{-j}$ for the normalized contact. The same estimate works at every real radius after removing the displayed $R^6$.

Both time and space coordinates on a reference side are linear in $R$. Write $F(R)=B(R)/R^6$ and let $P=\sum_i p_i$ be the signed total momentum after crossing. The center value of $P$ is zero. The phase multiplying $R$ on side $s=\pm1$ is

$$
\varphi_s=s(v-1)P_0+v\,\boldsymbol P\cdot n .
$$

The original support widths imply $|P_0|,|\boldsymbol P|\le\sum_i w_i=0.204$. Since $0\le v\le1$, $|\varphi_s|\le0.204$. The packet translation phase is independent of $R$. It follows that $F$ is the Fourier transform of a finite complex measure supported on $[-0.204,0.204]$, with total variation at most $C$. In particular $F$ extends analytically to complex radius and obeys $|F^{(m)}(R)|\le C(0.204)^m$ at real $R$.

For eight Chebyshev nodes on $[108,110]$, the monic node polynomial has supremum $2^{-7}$. The degree-seven interpolation error for $F$ is at most $C(0.204)^8/(2^7\,8!)$, by the divided-difference formula. Restoring $R^6$ bounds the error for $B$ everywhere on $[108,110]$ by $6.38\times10^{-11}$ per unit boundary coupling when the eight nodal values are exact. Numerical nodal errors enter separately through the linear interpolation weights. A holdout evaluated with the same momentum quadrature tests the radius interpolation. Changing the momentum quadrature tests numerical stability of the underlying integral.

Each of the two saved quadratures used $1{,}024$ nodes per packet and evaluated five additional radii. Within the same quadrature, the direct and interpolated complex values differ by at most $6.8\times10^{-21}$ across those holdouts. The two quadratures' direct evaluations differ by up to $2.43\times10^{-8}$. Thus the observed spread is dominated by numerical integration at each radius. That spread measures the difference between the two panels. Interpolation and holdouts ([archive reference 10](#research-archive-10)) · Replay ([archive reference 4](#research-archive-4))

The order of limits matters even for the external quadrature. A one-node rule that places each packet's weight at its central momentum has zero total phase and gives a contact proportional to $R^6$, by the nonzero exact center angular integral. The continuum packets instead give rapid large-radius decay. For cell-averaged profiles the estimate above gives a conservative simultaneous-limit condition $R^6 h(R)\to0$ for the unnormalized contact. Taking the packet limit at fixed radius before increasing $R$ gives the same asymptotic result without choosing a joint scaling.

## The interacting cutoff limit at fixed radius

Let $M_{R,N}$ be the complex connected four-packet coefficient at a mode cutoff $N$, using a common physical state convention and cap transport, a declared boundary coupling, and the same renormalization conditions. A sufficient and necessary convergence test for this one coefficient is that the complex numbers form a Cauchy sequence at fixed $R$. Independence from the regulator also requires agreement between the limiting values from different cutoff families in the same prescription. Along $N_j=109^j$, an estimate $|M_{R,N_{j+1}}-M_{R,N_j}|\le A_R 109^{-j\alpha}$ with $\alpha>0$ gives the explicit tail $A_R109^{-j\alpha}/(1-109^{-\alpha})$. A uniform bound on the values alone supplies no such tail.

If the object to be constructed is the full finite-radius evolution, the compatible finite spaces can be embedded in one Hilbert space and their union completed. Uniformly bounded cutoff evolutions and their adjoints that are strongly Cauchy on a dense set extend to a unitary limit when each extended cutoff evolution is unitary. The scalar Cauchy test is sufficient for the specified matrix element. A two-loop coefficient can be estimated directly rather than by differentiating an uncontrolled limit of bounded unitary operators.

The exhibited boundary interaction supplies an exact example of the distinction. At a finite radius where its coefficient $B(R)\ne0$, alternate a bounded boundary coupling along the cutoff sequence. The term $\lambda_N B(R)$ then stays bounded but has no cutoff limit. For every such bounded sequence the term tends to zero uniformly in $N$ as $R\to\infty$. Consequently agreement at infinity can be blind to a failure of convergence at finite radius. A common finite-radius condition must fix this coupling for the demonstrated direction. The remaining interacting input is the cutoff-tail estimate for the renormalized, phase-matched hard coefficient, including the bulk and boundary dynamics. [Previously proved classical quadrature limit](einstein-packet-continuum-and-endpoint-matching.md#continuum-limit-of-the-geometric-action) · Previously proved pair regulator limit ([archive reference 11](#research-archive-11))

The follow-up removes the cutoff explicitly for a two-loop three-line tidal cut on the reference null cone. Its divergence at equal angles and separated affine times is an additional test of a sharp-boundary prescription. [Fixed-radius loop computation](einstein-null-three-line-cut-continuum.md)

Resolving the total normal momentum gives an exact spectrum for that cut and fixes its finite coefficient under a common normalized collar prescription. The base-109 and golden extrapolations preserve constants, including $\lambda B(R)$. The demonstrated finite-boundary direction consequently survives cutoff removal and remains invisible to the asymptotic match. Normal-momentum recovery and comparison ([archive reference 12](#research-archive-12))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/einstein-continuum-action-and-eft-packet-matrix.md`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/indexes/quantum-map.md#four-graviton-scattering-and-ultraviolet-matching`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/einstein-global-corner-and-endpoint-phase.md`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/einstein_null_boundary_contact.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/einstein-null-boundary-contact.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/einstein-continuum-action-and-eft-packet-matrix.md#matching-the-finite-curvature-cubed-coupling`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/einstein-flat-space-packet-benchmark.md`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/einstein-continuum-action-and-eft-packet-matrix.md#the-independently-matched-finite-diamond-matrix`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/einstein-finite-diamond-tree-and-prior-work.md#endpoint-data-recovered-from-our-existing-calculations`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/einstein-null-boundary-radius-continuum.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/four-graviton-matching-and-null-cone-limit.md#regulator-removal-for-the-null-cone-overlap`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/einstein-null-normal-read-and-cut-matching.md#compare-with-the-physical-cut-and-the-finite-diamond-target`
