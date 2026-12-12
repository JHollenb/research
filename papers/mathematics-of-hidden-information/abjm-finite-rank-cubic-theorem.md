# Rank-two ABJM on a matched cubic contour

At \(U(2)_1\times U(2)_{-1}\) we now have a calculation on the same positive Euclidean time gaps for the complete connected free factor, both branches of the interacting stress-family projection, and the normalization correction of an assigned minimum-gap ket. The calculation uses both original compact sources and five depth–time apertures. A new recovery theorem gives the exact effect of missing cross records when inclusive spectral norms are available. [Separated cubic contour recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#separated-cubic-contour-recovery-theorem) · Matched calculation and spectral certificate ([archive reference 1](#research-archive-1))

## Match the physical preparation

The original free Gaussian calculation evolves the linear flat-metric stress source through all time separations on a regulated torus. The interacting contour jobs keep adjacent ket insertions at least \(\delta\) apart. To add the computed sectors, evaluate the complete connected free Wick result with the same gap and the same total rank-two \(C_T\) normalization. Pointwise connected correlators of the decoupled free and interacting factors add. The free read is weighted by \(3/7\) compared with the single-factor calibration. The stress-family projection in the interacting sector is weighted by \(4/7\) after the Ward Gram is accounted for. The finite separation \(\delta\) defines the contour functional used below. Earlier free Gaussian test ([archive reference 2](#research-archive-2)) · [Separated interacting \(TTT\) cut](abjm-finite-rank-golden-contour-inverse.md#evaluate-the-separated-interacting-stress-cut)

There are three undirected connected scalar Wick cycles and six directed fermion cycles, with multiplicities eight and four for the free multiplet. For each loop edge, the Euclidean propagation weight is \(\exp(-\ell E)\), where \(\ell\) is the sum of the time intervals crossed by that edge. Sampling with its truncated exponential leaves a smooth loop integral; the fourth angular moment averages the four external shear vertices. A finite four-momentum check against a direct occupation-state sum verifies the connected signs and factors. The scalar result is \(2.362216338085097\) and the fermion result is \(-0.223310139154325\) in the check's units, with agreement within \(10^{-15}\). Matched free loop code ([archive reference 3](#research-archive-3)) · Three continuum quadrature panels ([archive reference 4](#research-archive-4))

The newest interacting same-branch run separately averages the two three-point histories at fixed middle momentum and late ket time. At depth \(0.40\) for the compact pulse its \(B_3\) at \(\delta=0.12\) is \((-3.42\pm0.45)\times10^{-7}\) on the fine panel. The preceding panel gives \((-1.95\pm0.35)\times10^{-7}\); the energy cap and quadrature change together. Both signs agree. The signed-pair values at gap \(0.12\) remain sensitive to the integration. For \(B_1\) the separately averaged mixed histories provide four time-zero rows per gap, and the joint importance runs supply the other apertures. Same-branch cut ([archive reference 5](#research-archive-5)) · Mixed branch ([archive reference 6](#research-archive-6))

## Minimum-gap normalization lemma

There are two independently definable observables. The **pointwise connected separated contour** subtracts disconnected four-point pairings before applying the gap restriction. In the **normalized minimum-gap ket**, each ordered ket coefficient is integrated over its gap-restricted simplex and the resulting vector is normalized. Products of lower-order ket coefficients then integrate over additional time regions.

Let \(S_a\) include the spatial profiles and temporal source coefficients at Euclidean time \(-a\), and use the total rank-two stress two-point functions

$$
G(a,b)=\langle S_b S_a\rangle,\quad
G_+(a,d)=\langle S_d^{\rm bra} S_a\rangle,\quad
w(a)=\langle W S_a\rangle.
$$

For the mixed branch, the disconnected pairing joining the two ket points cancels against \(d\bar w\) in the norm expansion, where \(d\) denotes the vacuum part of the second ket coefficient. The other two pairings give the difference

$$
\Delta B_1=-\int_{0<a-b<\delta} da\,db\,dd'\,
  \{G_+(a,d')w(b)+G_+(b,d')w(a)\}.
$$

For the same branch, pairing two ket points at \(a>b+\delta\) leaves one integration time \(c\) in the product \(dw\). Sorting all three times places this product in exactly one of the three pairings in the four-point simplex if \(c\) lies at least \(\delta\) from either point. Hence the difference is

$$
\Delta B_3=-\int_{a-b\ge\delta}da\,db\,
 G(a,b)\int_{\{|c-a|<\delta\}\cup\{|c-b|<\delta\}} w(c)\,dc .
$$

The union prevents double counting when the two intervals overlap. This proves the border identities. They also show why disconnected contributions involving the two decoupled factors must be evaluated with the total \(C_T\) for the normalized assigned ket. The two-point spectrum and the fixed linear smear specify these corrections at finite rank. Coincident-point counterterms and the physical detector scheme are additional inputs when taking a vanishing-gap limit. Rank-two two-point calculation ([archive reference 7](#research-archive-7)) · Numerical refinement panels ([archive reference 8](#research-archive-8))

## Remove the identity normalization at a shrinking gap

The large disconnected third harmonic comes from cutting away the time intervals in which the unused source can approach an identity-contracted pair. Its full short-gap expansion through the finite term follows from the exact rank-two stress two-point function. Write $F(\delta)=\Delta B_3(\delta)$ for this contribution alone. For both compact sources and any of the fixed detector apertures,

$$
F(\delta)=A_{-2}\delta^{-2}+A_0+A_1\delta+O(\delta^2).
$$

The mixed branch has $\Delta B_1=O(\delta)$ because its cross-ket pair time is bounded away from zero. [Previously matched positive-gap calculation](#minimum-gap-normalization-lemma)

Let $u=a-b>0$ and $s=(a+b)/2$, and let $J_s(\mathbf x)$ be the compact radial shear source including its temporal envelope. In the standard flat Euclidean $C_T$ convention, angular averaging the $xy,xy$ tensor structure gives the exact kernel

$$
\overline{\langle T_{xy}(u,\mathbf r)T_{xy}(0)\rangle}
=\frac{C_T u^4}{2(u^2+r^2)^5}.
$$

The unaveraged tensor factor is $\tfrac12-r^2/(u^2+r^2)+4x^2y^2/(u^2+r^2)^2$. Radial convolution makes the angular average sufficient. The zeroth radial moment is $\pi C_T/(8u^4)$ and the second-to-zeroth ratio is $u^2/3$. Set $\kappa=\pi C_T/8$ with the total rank-two normalization. Expanding about the midpoint gives

$$
\begin{aligned}
G(s+u/2,s-u/2)&=u^{-4}C_0(s)+u^{-2}C_2(s)+O(1),\\
C_0(s)&=\kappa\int d^2x\,J_s^2,\\
C_2(s)&=\kappa\int d^2x\left[
\tfrac14(J_s\ddot J_s-\dot J_s^2)+\tfrac1{12}J_s\nabla_{\mathbf x}^2J_s
\right].
\end{aligned}
$$

The temporal expansion is even by exchange symmetry. The radial expansion has a bounded fourth-order remainder because the fourth radial moment of the scaled kernel is finite. The same expansion applies to the signed pair, keeping products of the full source $J_s$. [Conformal stress two-point convention](https://arxiv.org/abs/hep-th/9307010)

With $u=\delta x$, the two windows in $y=(c-s)/\delta$ have centers at $\pm x/2$ and radius one. The union has length $L(x)=2+x$ on $1\le x\le2$ and $4$ above $2$. Its second moment $M_2(x)$ is $\tfrac23(1+x/2)^3$ on $1\le x\le2$ and $x^2+\tfrac43$ above $2$. Inserting the three moments $\int_1^\infty x^{-4}L(x)\,dx=\tfrac98$, $\int_1^\infty x^{-2}L(x)\,dx=3+\log2$, and $\int_1^\infty x^{-4}M_2(x)\,dx=\tfrac{11}8+\tfrac1{12}\log2$ yields

$$
A_{-2}=-\frac98\int ds\,C_0(s)w(s),\qquad
A_0=-(3+\log2)\int ds\,C_2(s)w(s)
-\left(\frac{11}{16}+\frac{\log2}{24}\right)\int ds\,C_0(s)w''(s).
$$

For the remainder, add the two windows and subtract their intersection, which is supported only on $\delta\le u\le2\delta$. The intersection contributes its two displayed local orders with $O(\delta^2)$ error. For the sum, put $K(u)=\int ds\,G(s+u/2,s-u/2)[w(s+u/2)+w(s-u/2)]$. Its first two coefficients are $k_4=2\int C_0w$ and $k_2=2\int C_2w+\tfrac14\int C_0 w''$. After subtracting $k_4/u^4+k_2/u^2$ from $K$, the integrand is bounded at zero and integrable at infinity. Its integral multiplied by $-2$ is $A_1$. The next term in each single-window integral is $\delta^3w''/3$. Integrated against the leading $u^{-4}$ kernel, it supplies a finite contribution. Its other terms and the fourth-order Taylor error are $O(\delta^2)$. This controls the order of convergence of the golden inverse without assuming that the higher-order remainder is a finite sum of powers.

### Golden gap inverse and the 54-step alias

On $\delta_n=\delta_0\varphi^{-n}$ the three leading powers have scale eigenvalues $(a,1,b)=(\varphi^2,1,\varphi^{-1})$. The roots are tied by $a-b=2$, $a+b=2\varphi$ and $ab=\varphi$. If $S$ advances the gap index, the projector onto the constant is

$$
\frac{(S-a)(S-b)}{(1-a)(1-b)}F_n
=-\varphi^2 F_n+2\varphi^2 F_{n+1}-\varphi F_{n+2}
=A_0+O(\delta_n^2).
$$

Reducing the two golden embeddings modulo 109 gives $(12,1,10)$ and $(100,1,98)$. The corresponding weights are $(97,24,98)$ and $(9,91,10)$. The existing split-root solver verifies the exact projection onto $(0,1,0)$ on both embeddings through $109^3$. Changing the stride to 54 gives $(1,1,-1)$ in both embeddings. At one digit the shift of weight from the pole to the constant is in the observer kernel. The stride-54 Vandermonde determinant has valuation one on each embedding, so a second digit permits recovery at one-digit precision. Reinstating adjacent reads gives an inverse at the original precision. The rational pole coefficient $9/8$ also reduces to 42, equal to the reciprocal cubic trace on the root 11. On the root 99 that trace is $-42$. The branch-sensitive coincidence and the branch-independent stencil are distinct arithmetic facts.

### Replay on the two original compact preparations

The radial convolution was integrated directly in position space. The read $w$ uses the original Gaussian aperture and compact depth smear. The 20 raw positive-gap values at $\delta=0.12,0.24$ agree with the archived spectral integration to within $2.23\times10^{-5}$ relative or 1.71 of its reported scramble standard errors. The finer gaps reach $0.00255435$. Across the ten complex source and aperture rows, subtracting the analytic pole at that gap leaves a 1.15–1.23% discrepancy from $A_0$. Using the last three raw reads and the golden projector brings it to 0.0119–0.0191%. The last two quadrature panels shift the analytic $A_0$ by at most $5.13\times10^{-8}$ relative. The final pair of golden estimates gives effective convergence powers of 2.14–2.21 across the rows. These are numerical convergence diagnostics for the fixed linear aperture. Position-space integration and lift ([archive reference 9](#research-archive-9)) · Three panels, both sources, and complex reads ([archive reference 10](#research-archive-10)) · Preflight ([archive reference 11](#research-archive-11))

| Source at depth 0.40 and time zero | Raw $\Delta B_3(0.12)$ | $A_{-2}$ | $A_0$ |
| --- | ---: | ---: | ---: |
| Compact pulse | $+1.9279763\times10^{-3}$ | $+4.6937532\times10^{-5}$ | $-2.4655212\times10^{-3}$ |
| Signed pair | $+2.8584654\times10^{-3}$ | $+7.1677262\times10^{-5}$ | $-4.0028935\times10^{-3}$ |

The finite value is for the stated hard-gap normalization after minimal pole subtraction. A pointwise connected prescription removes the entire identity difference, including $A_0$. In a normalized metric-source generating functional a common scalar vacuum factor cancels between numerator and denominator. The nonlinear metric-source path and detector variation must still be specified in that construction. For example, two source paths with the same linear and quadratic variations can differ by a local cubic shear source. Contracting that cubic source with $W$ changes the measured cubic coefficient while leaving the separated four-point data fixed. The existing covariant oscillator functional identifies where these local variations enter. Metric variations of the coupled preparation ([archive reference 12](#research-archive-12))

## Results for the calculated part

At time zero, the real coefficients below are for the compact pulse and gap \(0.12\). The connected columns give the baseline of the complete free factor plus the interacting stress family. The protected scalar extension is given below. The normalization columns depend on the stated assigned-ket prescription.

| Depth | Connected \(B_1\) | Connected \(B_3\) | \(\Delta B_1\) | \(\Delta B_3\) |
| ---: | ---: | ---: | ---: | ---: |
| 0.40 | \(-7.35\times10^{-9}\) | \(-9.29\times10^{-7}\) | \(+4.85\times10^{-11}\) | \(+1.928\times10^{-3}\) |
| 0.95 | \(-8.69\times10^{-8}\) | \(-5.32\times10^{-6}\) | \(+2.90\times10^{-10}\) | \(+1.161\times10^{-2}\) |

The same-branch normalization correction exceeds the magnitude of the computed connected term by more than 2,000 times in both rows. The largest relative middle-to-fine shift in the two-point correction is \(5.35\times10^{-5}\) across all twenty rows. The interacting same-branch quadrature has a much larger resolution dependence. The archived report keeps all components and their uncertainties. The nine-root phase solver reproduces the assembled curves through their four quadratures. These are coordinate and numerical checks of the stated partial observable. All twenty matched rows ([archive reference 1](#research-archive-1))

## Certify the cross records needed to finish

The recovery theorem applies before disconnected subtraction, at a common middle energy and fixed outer histories. Let \(u\) be an incoming pair history and \(v\) a candidate read history. A set of observed reference histories spans a space \(P\). The sharp disk allowed by their Gram and the two inclusive norms has center \(\langle u,Pv\rangle\) and radius \(\|(1-P)u\|\|(1-P)v\|\). Each known orthogonal conformal-family block can also be subtracted before this calculation. Positive Gram completions can attain the disk endpoints; an actual ABJM correlator must additionally satisfy its crossing, spectrum and Ward constraints. The golden delay inverse supplies these Gram data when the clock resolves the recorded energy slots. [Theorem, sharpness, and golden implementation](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#separated-cubic-contour-recovery-theorem)

For a holdout on the existing positive 436-bin interacting stress bank, hide the source-to-depth-0.95 complex entry and remove that pair's occupation settings before the companion-digit phase inverse. With only the inclusive norms, the propagated disk radii range from 1.55 to 2.91 times the magnitude of the native answer across eight source and delay tests. Adding the 0.40 and 0.65 references reduces the range to **0.227–0.448**, and six of eight disks fix the sign of the real part. All eight native values lie within their disks. Using the phase-decoded records changes a propagated disk radius by at most \(3.60\times10^{-12}\) relative. These widths characterize the archived stress-family bank. Quantifying the actual missing compact contour requires the complementary inclusive norms and cross records on its own preparation. Holdout rows and code ([archive reference 1](#research-archive-1)) · Archived bank ([archive reference 13](#research-archive-13))

### Isolate the unmeasured families at rest

There is an exact angular read that excludes both the known stress family and the isolated protected $(B,+)_{[0040]}$ family. The centered two-shear histories have $m=0,\pm4$ under spatial rotations. At positive middle energy and zero spatial momentum, the conserved traceless stress family has $m=\pm2$. The appropriate $R$-singlet part of $(B,+)_{[0040]}$ is a scalar of dimension six and has $m=0$ at rest. Thus the $|m|=4$ Gram tests other interacting families after the free factor and the known disconnected products have been accounted for. The interacting $(B,2)$ coefficient vanishes. Centered angular recovery and stress null ([archive reference 14](#research-archive-14)) · Rank-two protected normalization ([archive reference 15](#research-archive-15))

The singlet statement follows from the half-BPS representation. Apply triality so the superprimary is rank-four symmetric traceless in the vector and the supercharges are spinors of $SO(8)_R$. Normalize an $SO(2)_R$ charge so the highest-weight primary has charge $4$ and the supercharges carry charges $\pm\tfrac12$. The eight positive-charge supercharges kill that component by shortening. Modulo conformal translations, move the $R$ generators to the left and these supercharges to the right. An $R$-singlet projection kills an $R$ generator on the left. It also kills each negative-charge-supercharge monomial whose charge remains nonzero. Charge zero first occurs with all eight of the negative-charge supercharges. Their top exterior power is one-dimensional and a spatial spin singlet. The resulting singlet conformal primary has $\Delta=2+8/2=6$, in agreement with the scalar OPE representation table. Translation descendants of the scalar at fixed spatial momentum zero carry no additional spatial angular weight. This argument locates the allowed protected component independently of the value of its two-stress matrix element. [Superconformal multiplets, Table 4](https://arxiv.org/pdf/1406.4814#page=20)

For reflection-symmetric ports use the read $C(0)$ and tick 9 of the original 108-tick angular clock. At tick 9 the physical multiplier of $M_4$ is $\cos(4\pi/6)=-\tfrac12$. Under either cyclic base-109 lift the two weight-four phases are inverse primitive cube roots and sum to $-1$. The exact inverse is $M_4=\tfrac23[C(0)-C(\pi/6)]$. Tick 27 gives multiplier one and leaves the $M_4$ direction unresolved. Under the same smoothness assumption as the rest-momentum Ward expansion, the isolated scalar contributes an amplitude of order at least $|\mathbf k|^4$ in a weight-four port and a diagonal Gram of order at least $|\mathbf k|^8$. The positive-energy stress-family Ward block is $O(|\mathbf k|^4)$ in that diagonal Gram and is already calculable. Angular settings and cyclic-lift replay ([archive reference 14](#research-archive-14))

### The protected kernel has one scalar amplitude

The dimension-six result simplifies the separated stress vertex. Take the unit-normalized protected singlet $O_6$ to infinity and use complex null polarizations $z,\zeta$ for the two stresses. As $\Delta_{O_6}=2\Delta_T$, the three-point function at infinity is homogeneous of degree zero in the remaining separation. Its parity-even part is a sum of $\gamma^2,\gamma\alpha\beta,\alpha^2\beta^2$ with coefficients $A,B,C$, where $n=x/|x|$, $\gamma=z\cdot\zeta$, $\alpha=z\cdot n$, and $\beta=\zeta\cdot n$. Stress conservation at $x$ acts by $\partial_x\cdot D_z$ with the spin-two trace projection $D_z=\tfrac32\partial_z-\tfrac12 z\partial_z^2$. The divergence of the $A$ term vanishes. In the basis $(\gamma\beta,\alpha\beta^2)/|x|$, the other columns are $(5/2,-1)$ and $(-2,8)$. Their determinant is 18, so $B=C=0$. The surviving structure also obeys conservation at the second stress.

Inverting about the scalar insertion at $y$ gives the complete parity-even separated kernel

$$
\langle T(x_1,z)T(x_2,\zeta)O_6(y)\rangle
= A\,\frac{\big[z\cdot I(x_1-y)I(x_2-y)\zeta\big]^2}
{|x_1-y|^6\,|x_2-y|^6},
\qquad I(v)=1-2vv^{\mathsf T}/v^2.
$$

Both factors in the transfer are the unit-normalized stress two-point tensor. At fixed timelike middle momentum and fixed outer data, the protected scalar contribution to the pair Gram is an outer product of the smeared form factors, divided by the scalar spectral density and weighted by $A^2$. If several copies of this protected scalar are present, their form factors have the same shape and their weights add. Integrating over middle momenta can increase the matrix rank. The earlier $64/45$ transfer factor applies to the projected free protected block. Protected transfer normalization ([archive reference 15](#research-archive-15))

## Protected scalar projection lemma

Let $C_f=3/(2\pi^2)$ denote the free stress two-point normalization used by the compact aperture. For a unit-normalized dimension-six scalar in the free $[0040]$ multiplet, the squared three-point coefficient is $A_f^2/C_f^2=4/15$. The isolated interacting rank-two block has total squared coefficient $A_i^2/C_f^2=256/675$, or $A_i^2/C_i^2=16/75$ in its own stress units. In both branches of the separated contour the complete contribution of this multiplet is obtained from the convolution of two stress two-point tensors on each side of the scalar cut. Exact projection and base-109 residues ([archive reference 16](#research-archive-16))

**Proof.** Use two commuting spinor raising variables $b^\dagger_\alpha$ and four exterior generators $c_i^\dagger$ on a singleton. Even exterior degree labels the bosons and odd degree labels the fermions. On ordered singleton slots the active supersymmetries are $Q_{i\alpha}=\sum_s b^\dagger_{s\alpha}c^\dagger_{si}$ with the graded sign from preceding slots. From the half-BPS bottom on four slots, apply all eight active charges and take the $SO(8)$ singlet. On two slots, apply the four same-spin charges and take the singlet to produce a highest-polarization stress. The singlet projector is the orthogonal projection onto the common kernel of four simple raising generators in the weight-zero subspace. Both resulting states are killed by each lowering operator $\sum_s b_{s\alpha}b_{s\beta}$. The four-slot singlet is killed by both spatial-spin raising and lowering operators. With oscillator norms $m!n!$, the singlet scalars and highest-polarization stresses have squared slot norms $51840$ and $48$. Contracting the scalar against the product of the two opposite stress polarizations gives $2304$. The graded Fock norms of the product and factors give the combinatorial ratio $4!/(2!)^2=6$, so the unit overlap squared is $6(2304)^2/(51840\cdot48^2)=4/15$. As an independent check the same projection against two bottom scalars gives $1/18375$. This equals the published scalar coefficient $16\cdot256/18375$ after converting its radial-block leading term from $r^6$ to $(x/4)^6$. Exact oscillator calculation ([archive reference 17](#research-archive-17)) · [Character, block coefficient and radial convention](https://arxiv.org/html/1406.4814#A1)

The two half-BPS external operators and the exchanged supermultiplet have their separated three-point structure fixed by the bottom coefficient. In the free realization the intermediate primary is a normal-ordered quartic, so neither of the two external stresses contracts with the other in this three-point function. Sending the scalar to infinity leaves a smooth degree-zero function of the separation, hence the constant polarization contraction used above. Superconformal symmetry then transfers its full coefficient to the interacting theory by $64/45$. Inserting the scalar spectral resolution at future-timelike momentum $p=(E,\mathbf k)$ uses $\rho_6(p)=(22\pi/11!)(E^2-|\mathbf k|^2)^{9/2}$ under $dE\,d^2k/(2\pi)^2$. The inversion formula for the three-point function gives a convolution of two future-timelike stress spectra with sum $p$. This determines the cut, including the scalar family's conformal descendants. $\square$ [Three-point uniqueness for half-BPS external fields](https://arxiv.org/pdf/hep-th/0110174#page=11) · Rank-two protected normalization ([archive reference 15](#research-archive-15))

### Evaluate the protected cut on the original smears

Both branches were integrated on the original two preparations at all five depth–time apertures and the same gaps $0.12$ and $0.24$. The independently contracted Lorentzian spectral tensor agrees with the sampled integrand within $2.8\times10^{-12}$ relative on four boost slices. The unweighted two-stress trace reproduces $5 C_f^2\rho_6$ within $6.1\times10^{-8}$ relative on the finest deterministic panel. The two independent sampling proposals give comparable same-branch results and the mixed low-energy proposal resolves the previously undersampled first harmonic. All twenty refined rows replay through the base-109 nine-root phase solve. Native spectral contraction ([archive reference 18](#research-archive-18)) · First sampling run ([archive reference 19](#research-archive-19)) · Refined protected run ([archive reference 20](#research-archive-20))

| Compact pulse at time zero and gap $0.12$ | Protected $B_1$ | Protected $B_3$ | Calculated connected $B_3$ including this block |
| --- | ---: | ---: | ---: |
| Depth 0.40 | $(-2.104\pm0.019)\times10^{-12}$ | $(-1.606\pm0.027)\times10^{-6}$ | $-2.535\times10^{-6}$ |
| Depth 0.95 | $(-1.277\pm0.009)\times10^{-11}$ | $(-1.052\pm0.016)\times10^{-5}$ | $-1.584\times10^{-5}$ |

The errors in the protected columns are scramble standard errors. The table converts the protected archive from its free-factor read to the same total-rank read as the baseline by $3/7$. From the middle to fine panel the protected $B_3$ shifts by 6.3% and 5.9% relative to the middle panel at these depths. The signed pair at gap $0.12$ remains more sensitive to the cap and quadrature. The connected sum includes the complete free factor, the interacting stress family, and the interacting protected scalar family. The two-point normalization correction remains separate. Baseline for the connected sum ([archive reference 1](#research-archive-1)) · [Exact normalization conversion](abjm-matched-metric-path.md#put-the-calculated-spectral-cuts-in-one-normalization)

### Subtract the protected logarithm before receiver matching

Define $L_W[j]=\int dc\,d^2x\,j(c,\mathbf x)^3\langle W_f T_{xy}(-ic,\mathbf x)\rangle_f$ with the free-factor normalization in the stress two-point function and the detector. This equals the corresponding total-rank two-point overlap. For the protected projection of the ordered linear-source ket, the archived free-normalized third harmonic has the small-gap expansion

$$
B_{3,(B,+)}(\delta)=\frac{28}{45}L_W[j]\log(1/\delta)+O(1).
$$

The mixed branch has a finite separated limit because both hard central constituents propagate to the bra source or the detector, with their Euclidean or Gaussian suppression. In the same branch set $s=a-b$, $t=b-c$. At large middle energy $E$, the two left stress energies have fractions $x,1-x$. Their contracted stress spectral densities at bounded spatial momentum contribute $(C_f\pi/24)^2 E^6 x^3(1-x)^3/2$. The high-energy leg on the right contributes another $(C_f\pi/24)E^3$ times the external shear contraction. The other right leg retains its full low-energy spectrum. The scalar denominator cancels $E^9$, the relative energy contributes $E,dx$, and the two ordered times contribute $e^{-(1+x)\delta E}/(x E^2)$. The compact momentum convolutions then give $j^3$. The resulting coefficient uses $\int_0^1 x^2(1-x)^3dx=1/60$, giving

$$
\frac{256}{675 C_f^2}\frac{(C_f\pi/24)^3}{120(22\pi/11!)}=\frac{28}{45}.
$$

Smooth compact spatial Fourier transforms suppress hard spatial momenta. At fixed soft momenta the endpoints of the internal energy integral have the integrable transverse-projector threshold $1/\sqrt{E_i^2-|\mathbf k_i|^2}$ and are suppressed by the small energy fractions. Splitting the hard expansion at fractions $E^{-1/10}$ from the endpoints and spatial momenta $E^{1/10}$ leaves an integrable high-energy remainder. Taylor terms from the smears at $c+s+t$ and $c+t$ gain at least one inverse power of $E$ after time integration. This permits an ordinary convergent integral for the subtracted coefficient. If $I_0(E)$ is the exact zero-gap radial integrand and $D=28L_W[j]/45$, then

$$
\lim_{\delta\downarrow0}
\left(B_{3,(B,+)}(\delta)-D\log\frac1{\mu\delta}\right)
=\int_0^\infty
\left[I_0(E)-\frac{D}{E}\mathbf 1_{E>\mu}\right]dE
-D\left(\gamma_{\mathrm E}+112\log2-\frac{4637}{60}\right).
$$

The constant comes from integrating the matched hard-gap cutoff $e^{-(1+x)\delta E}/E$ against the normalized weight $60x^2(1-x)^3$. This defines a reference subtraction for this family. A finite cubic change to the metric-source path can shift the answer along $L_W[j]$. The cut neither specifies that finite change nor fixes the separate renormalization of the dressed curvature operator. Source-path dependence ([archive reference 12](#research-archive-12))

With the total-rank detector, multiply the archived protected four-point contour and its logarithmic slope by $3/7$. The coefficient on $L_W[j]$ then becomes $4/15$. [Conversion and specified metric path](abjm-matched-metric-path.md)

On the real gaps $\delta_n=\delta_0\varphi^{-n}$, let $S$ advance $n$, $a=\varphi^2$ and $b=\varphi^{-1}$. The stencil $(S-a)(S-b)(S-1)/[(1-a)(1-b)\log\varphi]$ kills the identity pole, the finite term and the linear-in-gap term while recovering the logarithmic slope in the limit. Both golden roots lift the dimensionless slope projector through $109^4$, with response $(0,0,1,0)$ on $(a^n,1,n,b^n)$. The coefficient $28/45$ has residue 20. The deterministic aperture calculation gives logarithmic coefficients $-3.78534\times10^{-4}$ for the compact pulse and $-8.34734\times10^{-4}$ for the signed pair at depth 0.40 and time zero. The last two panels differ by at most $6.6\times10^{-10}$ relative across the ten complex aperture records. Local spectrum and golden stencil ([archive reference 21](#research-archive-21))

The three semishort exchanges contributing a dimension-six spin-four conformal family now have a common stress kernel with explicit finite-rank weights from published bootstrap intervals. This block can be subtracted alongside the stress and scalar Grams before applying the residual recovery theorem. Inclusive weight-four data still contain other conformal families. The compact contour requires the remaining separated two-stress matrix elements and a choice of local metric and probe variations. [Semishort transfer lemma and compact numerical values](abjm-semishort-spin4.md) · [Finite-rank localization and bootstrap](https://arxiv.org/html/2412.14094)

## Same-branch retarded singlet theorem

Let $\chi$ be the dimension-six $SO(8)$-singlet scalar in the interacting rank-two $S_4$ multiplet. Let $P_\chi$ project onto its conformal family. For a scalar primary $O_\Delta$ paired with the identical primary in the singlet channel, put both probe insertions on the same side of the stress string in the Wightman ordering. The scalar-pair end is the vacuum and a positive Euclidean gap separates that pair from the other side of the cut. Then

$$
\langle0|[O_3(x_1),O_3(x_2)]P_\chi=0,\qquad
P_\chi[O_3(x_1),O_3(x_2)]|0\rangle=0.
$$

For $O_4$ and $t_1>t_2$, the corresponding matrix element of $i[O_4(x_1),O_4(x_2)]$ against $\chi(y)$ is $2\pi C_4\,\delta(x_{12}^2)(x_{1y}^2)^{-3}(x_{2y}^2)^{-3}$. The separated mixed kernel is a boundary light-cone distribution.

**Proof.** Conformal invariance fixes the three-point function to $C_\Delta (x_{12}^2)^{-(\Delta-3)}(x_{1y}^2)^{-3}(x_{2y}^2)^{-3}$, with the ordered boundary values of each factor. Exchanging the probe order reverses the prescription of $x_{12}^2$ and keeps both prescriptions relative to $y$. At $\Delta=3$ the relative factor is one. At $\Delta=4$ the two boundary values of $1/x_{12}^2$ differ by the light-cone delta. Translations and smearing of the $\chi$ insertion test the entire conformal family, so the dimension-three cancellation also holds for its descendants. $\square$

**Application to the compact preparations.** The same-branch separated $\chi$ contribution to the dimension-three retarded read vanishes on both original compact sources, with either two or three stress insertions on the state side of the cut. The dimension-four contribution takes the corresponding surface integral with its own scalar descendant coefficient and endpoint weight. Mixed bra–ket cuts and local metric or detector terms retain their own matching conditions. [Lorentzian derivation and Gaussian surface-integral replay](abjm-radar-mixed-protected.md#a-lorentzian-null-on-the-original-stress-channel)

### Protected mixed line data and a companion read

The rank-two protected line calculation evaluates $S_pS_pS_2^m$ for $p=4,6$ and $m=2,3$. Fusing the two aligned $S_2$ insertions fixes the squared unit-normalized line coefficients for $S_4$ exchange to $7680/49$ and $2890/3$ for the two probe multiplets. The three-source fusion gives $S_6$ line data. The $SO(8)$-singlet stress cut excludes this multiplet because its highest-weight charge is six and the eight active lowering supercharges reduce it by at most four. The connected line values reduce to $(107,23,61,27)$ in the recorded panel order. The physical $O_4O_4\chi$ amplitude uses the superconformal descendant factor in addition to the protected line coefficient. [Mixed line construction](abjm-radar-mixed-protected.md#the-mixed-correlators-in-the-protected-line-theory) · Exact replay ([archive reference 22](#research-archive-22))

For a boundary weight $f(u)$ with $u=x_{12}^2$, use $u f(u)$ as a companion weight. Multiplication by $u$ kills the $\chi$ term $\delta(u)$ and sends the dimension-four vacuum response $\delta^{(3)}(u)$ to $-3\delta''(u)$. In the two-template Gaussian control, the two weights separate the vacuum and $\chi$ amplitudes. At width $2/5$, the determinant is $13\bmod109$ and the injected amplitudes were recovered through $109^4$. [Companion read and calibration conditions](abjm-radar-mixed-protected.md#add-a-second-boundary-read-that-removes-this-exchange)

The normalized separated coefficients are now known in magnitude. The dimension-four probe has $|C_4|=68/(175\sqrt3)$ and the combined magnitude with the two-stress vertex is $272C_i/2625$, where $C_i$ normalizes the interacting stress two-point function. For rotation-covariant endpoint weights on the original radial shear sources, opposite diagonals share the fixed-setting quadratic coefficient. Its clock derivative enters the cubic difference as $2a_{1,+}F'_{2,+}$ per paired arm. The signed regulated projection and the cubic source form factor $\langle\chi|TTT|\Omega\rangle$ are still required for the dimension-four channel. [Vertex normalization](abjm-radar-mixed-protected.md#normalize-the-physical-pseudoscalar-vertex) · [Rotation and timing](abjm-radar-mixed-protected.md#use-the-symmetry-of-the-two-compact-preparations)

### Dimension-two corollary

With the same positive Euclidean gap and singlet projection, $O_2$ replaces the relative factor by $x_{12}^2$. Its boundary value is independent of the probe order. The theorem therefore annihilates the dimension-six family for both $O_2$ and $O_3$. Their difference removes this protected block before endpoint smearing on the separated same-branch cuts, including in the moving-clock derivative. This is the pair independently selected by the linearized radius calibration in the two-derivative bulk model. The mixed bra–ket cuts and local terms lie outside this corollary. [Bulk calibration and its assumptions](ads4-abjm-null-radar-ricci.md#calibrate-a-varying-internal-sphere-radius)

On the cut between probe insertions, $SO(8)$ instead requires the nontrivial irrep of the probe, since the stress histories on both sides are singlets. In this cut the single-probe conformal family is accessible to the separated $OOT$ Ward identity. Its exact packet projection gives nonzero quadratic time derivatives and an explicit portion of the cubic metric-path correction on both compact sources. The direct single-insertion cubic source correction is fixed by the same identity without a packet projection. [Crossed calculation and its residual](abjm-radar-probe-dictionary.md#evaluate-a-crossed-ward-contribution-on-the-original-sources)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/abjm-finite-rank-cubic-certificate.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/abjm-free-cubic-golden/job-5ccee73fde64/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_free_separated.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-free-separated/job-68c9182fb712/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-same-branch/job-578cd3513a15/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-pair-inverse/job-a0f2d4e08639/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_gap_pairs.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-gap-pairs/job-75fde8b51d45/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/abjm_cubic_identity_gap.py`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/abjm-cubic-identity-gap/job-58a364d0f177/report.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/abjm-cubic-identity-gap/job-58a364d0f177/preflight.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/abjm-loaded-impurity-renormalization.md`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/abjm-interacting-pair-matrix109/job-8c2f72ee62e7/report.npz`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#resolve-angular-modes-with-the-109-clock`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/ads4-mixed-weyl-and-protected-abjm.md#subtract-the-free-factor-in-the-protected-abjm-channel`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/results/abjm-protected-bplus-projector.json`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/abjm_protected_bplus_projector.py`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_bplus.py`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-bplus/job-0c61fb3ab6ee/report.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-cubic-bplus/job-9fe54d7e6930/report.json`
- <a id="research-archive-21"></a>Archive reference 21 · `research/papers/mathematics-of-hidden-information/code/results/abjm-bplus-gap-log.json`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-mixed-protected/job-4ccb7b2f2809/report.json`
