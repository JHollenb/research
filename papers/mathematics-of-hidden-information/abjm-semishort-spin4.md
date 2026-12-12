# The dimension-six spin-four semishort cut of rank-two ABJM

Three semishort exchanges in the isolated interacting factor have an $SO(8)$-singlet conformal primary with $(\Delta,s)=(6,4)$. The two-stress tensor kernel of this component is common to the three exchanges. An exact generalized-free calculation transfers the three published bottom OPE intervals into a single interval for the stress kernel. Both ordered compact contour branches can then use the same numerical integration. [Rank-two compact contour and protected scalar](abjm-finite-rank-cubic-theorem.md)

## Semishort spin-four transfer lemma

Use $\lambda^2_{\mathcal M}$ in the scalar bootstrap convention and let $C_f=3/(2\pi^2)$ be the stress normalization of the free factor. In the isolated interacting rank-two theory the three semishort contributions to the squared two-stress coupling of the unit spin-four conformal family, in units of $C_f^2$, sum to

$$
q_4=
\frac{245}{1188}\lambda^2_{(A,2)_1}
+\frac{8575}{164736}\lambda^2_{(A,+)_2}
+\frac{49}{13824}\lambda^2_{(A,2)_3}.
$$

For every separated contour and probe built from these same external stresses, the three contributions enter through $q_4$ times a common kernel. Extra stress-only reads of this one conformal family, including changes of aperture, golden delay and relative angle, therefore have rank one as measurements of the three weights. Resolving their multiplicities requires a supermultiplet-sensitive observable or independent OPE data. Other conformal primaries in these multiplets have their own kernels. [Superconformal contents, Tables 6–8 and Appendix C](https://arxiv.org/html/1406.4814#S4.SS1) · [Three-point uniqueness with two half-BPS insertions](https://arxiv.org/pdf/hep-th/0110174#page=11)

**Proof.** In the generalized-free stress multiplet, start with the highest spin-four local product of two spin-two stresses. Realize each stress multiplet in two singleton slots and give the two generalized-free factors a graded symmetric product. The factor of two in the squared coupling is the Wick multiplicity of two identical generalized-free multiplet factors. Lower to each candidate highest-weight superprimary with spin-aligned charges, and project onto the joint kernel of the lowering supercharges and the four simple $SO(8)$ raisers at that weight. The positive operator used in the projection is the sum of the squares of their actions. Exact Krylov orthogonalization removes its accessible range. Reverse the charge chain and take the $SO(8)$ singlet and the conformal-primary projection at $(6,4)$. For highest spin the translation and lowering operators $P=\sum b_+^{\dagger 2}$ and $K=P^\dagger$ give the exact orthogonal projector as a finite linear combination of $P^jK^j$. The five projected states in this generalized-free calculation are pairwise orthogonal. Their squared couplings are

| Supermultiplet in the generalized-free theory | Squared spin-four coupling in its stress units |
| --- | ---: |
| Long scalar of dimension 2 | $4/9$ |
| $(A,2)_1$ | $112/99$ |
| $(A,+)_2$ | $56/143$ |
| $(A,2)_3$ | $16/495$ |
| Long spin-four superprimary of dimension 6 | $2/6435$ |

They sum exactly to 2, the full generalized-free Wick norm of the highest spin product. The projected $(A,2)_1$ bottom also gives $16/105$ in the chosen scalar and derivative polarizations. The three semishort transfers follow by dividing the projected coefficients by the corresponding generalized-free scalar-bootstrap weights $1024/105$, $16384/1225$, and $131072/8085$, then multiplying by $(C_i/C_f)^2=16/9$. There is no corresponding transfer of the two displayed generalized-free long dimensions to the interacting theory. Exact projectors and closure ([archive reference 1](#research-archive-1)) · [Generalized-free OPE weights, Table 3](https://arxiv.org/html/1711.07343#S2)

In the generalized-free three-point function only the two double-stress constituents can contract with the two external stresses. After sending the exchanged state to infinity, the separated function is independent of the external positions. Its polarization polynomial is $(z_1\cdot v)^2(z_2\cdot v)^2$, where $v$ is the null spin-four polarization. A conformal inversion maps it to the product of two stress two-point tensors projected onto the rank-four symmetric traceless tensor. Superconformal three-point uniqueness transfers the shape as well as the coefficient to each semishort multiplet. This supplies the rank-one measurement statement by linearity and orthogonality of the middle families. $\square$

In base 109 the three transfer weights give the row $(57,55,72)$ and the transfer kernel contains $(55,-57,0)$. The rational observer has the corresponding kernel vector $(8575/164736,-245/1188,0)$. In the physical spectrum a sufficiently small shift in that direction between positive weights preserves the complete dimension-six spin-four stress record. The existing angular observer separates helicities inside the representation. It cannot distinguish identical spin-four kernels belonging to different supermultiplets. Exact row and forward witness ([archive reference 1](#research-archive-1))

## Evaluate the shared contour

The bootstrap inputs are $[5.854,5.887]$ for $(A,2)_1$, $[15.91101,15.93224]$ for $(A,+)_2$ and $[12.04,13.50]$ for $(A,2)_3$. For the first and last rows these are outward-rounded reads from the published vector graphics. The last uses the generic bounds at $16/c_T=0.75$ for the isolated interacting factor. The middle row comes from the published rank-two table. Their sum after transfer gives $q_4\in[2.07816,2.09125]$ at the precision of those numerical inputs. [Lowest semishort island, Figure 1](https://arxiv.org/pdf/2412.14094#page=5) · [Rank-two spin-two bounds, Table 8](https://arxiv.org/html/1907.13222#S4.SS4) · [Spin-three bounds, Figure 2](https://arxiv.org/pdf/1412.0334#page=36)

At fixed future-timelike middle momentum, the cut is the contraction of two stress spectra on each side through the nine helicities of the spin-four family. For the central rest basis, the degree-four covariant polynomials are

$$
(x+i y)^m\sum_{k=0}^{\lfloor(4-m)/2\rfloor} c_k (x^2+y^2)^k t^{4-m-2k},
\qquad c_0=1,\qquad
\frac{c_k}{c_{k-1}}=\frac{(6-m-2k)(5-m-2k)}{4k(m+k)}
$$

for $m\geq0$ with the negative helicities given by conjugation. The Lorentz trace vanishes by the recurrence. Each timelike norming density is proportional to $(E^2-|\mathbf k|^2)^{9/2}$. The ratios at $|m|=0,1,2,3,4$ in units of $\pi/9!$ are $1/144,1/576,1/324,1/36,16/9$. To derive them directly, Wick rotate the time indices in the Euclidean inversion tensor, fix the Euclidean time to one, and integrate the spatial radius. The numerator after the inversion contractions is a polynomial of degree at most four in $r^2$. Integrating its monomials uses $\int_0^\infty u^j(1+u)^{-10}du=j!(8-j)!/9!$. The two-stress convolution reproduces all nine normalizations within $7.7\times10^{-8}$ relative. For the rest-energy holdouts at $E=5,8$, the $0^\circ$ and $30^\circ$ Gram reads predict the independently evaluated $45^\circ$ and $90^\circ$ reads on the same quadrature within $2.4\times10^{-16}$ relative. At exactly zero spatial momentum only helicities $0,\pm4$ survive the two centered shear insertions. Rest and full finite-momentum numerical runs ([archive reference 2](#research-archive-2)) · Independent position normalization ([archive reference 3](#research-archive-3))

The full positive-gap calculation covers the two original compact preparations and all five depth–time apertures at both gaps. The contour replays via the nine-root base-109 solver on all three grids. For the compact pulse at time zero and gap $0.12$ the values are

| Depth | Three semishort spin-four terms in $B_3$ | Calculated connected $B_3$ after inclusion |
| ---: | ---: | ---: |
| 0.40 | $(-7.126\pm0.184)\times10^{-6}$ | $-9.661\times10^{-6}$ |
| 0.65 | $(-2.371\pm0.060)\times10^{-5}$ | $-3.211\times10^{-5}$ |
| 0.95 | $(-4.481\pm0.107)\times10^{-5}$ | $-6.064\times10^{-5}$ |

The table converts the spin-four and protected scalar archives from the free detector normalization to the total-rank read by $3/7$ before adding the baseline. The errors in the spin-four column are scramble standard errors at the midpoint of the bootstrap interval. At depth 0.40 the OPE bounds contribute a separate spread of about $\pm2.24\times10^{-8}$, while moving from the middle to the finest grid changes the common family by about 11.2%. Some signed-pair rows have substantially greater grid and sampling sensitivity. Other separated sectors and detector matching enter the complete curvature prediction. Corrected twenty-row sum ([archive reference 4](#research-archive-4)) · Archived free-detector spin-four values ([archive reference 1](#research-archive-1))

## Subtract the common logarithm

For the linear flat-stress source, retain the same $L_W[j]$ defined by the protected scalar subtraction. The semishort spin-four component in the archived free-detector normalization adds

$$
B_{3,4}(\delta)=\frac{567}{128} q_4 L_W[j]\log(1/\delta)+O(1).
$$

The hard-energy contour expansion is the same two-gap expansion as for the protected scalar. At leading order the three hard stresses have the rest transverse traceless shear. The two spatial shear contractions with the central harmonic tensors are $1/8$ for $m=0$ and $-1$ for $m=\pm4$. The other helicities vanish. Relative to the scalar denominator, the resulting spectral partition is $4(2/(16/9)+(1/64)/(1/144))/5=27/10$. Combining with the scalar coefficient $28/45$ and its squared stress coupling $256/675$ gives $567/128$ per unit $q_4$ and $5145/5632$ per unit $\lambda_{(A,2)_1}^2$. The latter has residue 66. The four-gap golden stencil for the logarithm lifts through $109^4$ in both branches. The local logarithm can be subtracted with one source overlap for all three projections. The finite source prescription and dressed receiver require their own matching. Gap calculation and exact lifted stencil ([archive reference 3](#research-archive-3)) · [Scalar subtraction and remaining local matching](abjm-finite-rank-cubic-theorem.md#subtract-the-protected-logarithm-before-receiver-matching)

With the total-rank detector the logarithmic coefficient is $(243/128)q_4L_W[j]$. [Matched normalization and metric path](abjm-matched-metric-path.md#put-the-calculated-spectral-cuts-in-one-normalization)

## Transfer the spin-four family to the loaded rest window

Use the same centered loaded ordering, two compact sources, three depth apertures and two middle delays as the rest-window subtraction. On each side of the cut replace the second shear by the regulated $y$-force, whose stripped vertex is $i,w(|\mathbf p|)(E T_{0y}+p_y T_{00}/2)$ in the covariant time-index convention. The common transfer coefficient $q_4$ applies because the force is a linear stress insertion. Retain both stress polarizations and the same factor $r(E)r(E_1)$ on each pair. The boosted force, shear, and their interference agree with the independently normalized lab-frame polarization calculation within $4.0\times10^{-13}$ relative across four boosts. The calibrated angular inverse at ticks 0 and 9 agrees with direct projection onto weights one and three, and predicts the independently evaluated $45^\circ$ and $90^\circ$ reads within $4.5\times10^{-16}$ relative on the sampled grids. Loaded rest-window settings ([archive reference 5](#research-archive-5)) · Implementation ([archive reference 6](#research-archive-6)) · Raw loaded run ([archive reference 7](#research-archive-7))

At $\mathbf k=0$, Euclidean delay $s=0.15$ and depth $0.95$, the compact pulse's cross entries at the midpoint of the $q_4$ interval are $+1.9643\times10^{-8}$ in weight one and $-2.2025\times10^{-7}$ in weight three. The latter is 18.3% of the magnitude of the exact disconnected density on the same settings. The signed-pair entries are $+1.7588\times10^{-8}$ and $-1.9270\times10^{-7}$. The two grids move the compact weight-three entry by 0.057%. Varying $q_4$ over the published input interval gives $[-2.2094,-2.1956]\times10^{-7}$ on the finer quadrature. At disk radius $0.04$ the entry is $-2.2023\times10^{-7}$. The calculation is for one fixed ordering with the load coupling factored out. [Applied OPE intervals](#evaluate-the-shared-contour) · Raw loaded run ([archive reference 7](#research-archive-7))

The exact contribution is a common positive Gram $q_4 K_m$ at real Euclidean delay, one for each absolute angular weight. If $q_{4,-}$ is the lower input OPE bound, the interacting inclusive Gram after removing the stress and protected scalar families obeys $G_i-G_T-G_{(B,+)}\succeq q_{4,-}K_m$. This is a bound on quadratic forms. The sign of an individual off-diagonal entry of the full inclusive Gram requires further input. At rest $G_T$ and $G_{(B,+)}$ vanish on these two loaded weights. On the finer quadrature the weight-three trace of $q_{4,-}K_3$ is $3.986\times10^{-4}$ in the five specified port units. [Positive-Gram subtraction and completion](abjm-finite-rank-cubic-theorem.md#certify-the-cross-records-needed-to-finish)

### Exact exchange rule for the loaded weight-three amplitude

At zero middle spatial momentum set $x=E_1/E$, $y=E_2/E$ and $r=|\mathbf p_1|/E=|\mathbf p_2|/E$. Here $x+y=1$ and $0<r<\min(x,y)$. Use $p=xy$, $u=x^2+y^2$ and $s=r^2$ in this paragraph. The $m=+3$ traceless harmonic is $t(X+iY)^3$. Contract it with the two rest stress polarizations and then with $T_{xy}$ on the first leg and the force on the second. The azimuthal average, before the common spectral and radial integration measure, is

$$
\frac{iE\,w(Er)\,r^2(x-y)}{128}\,P(p,u,s),\qquad
P=3s^3+(20p-4u)s^2+(8p^2-24pu)s+32p^3 .
$$

To obtain the polynomial, the first external shear pair gives the angular functions $a\sin2\alpha,b\sqrt{x^2-r^2}\cos2\alpha$ with $a=(2x^2-r^2)/2$, $b=x$. The second external force gives $c\sin\alpha,d\sqrt{y^2-r^2}\cos\alpha$ with $c=r(y^2-r^2/2)$, $d=-ry$, after removing $iEw$ and the common stress normalization. The azimuth projects the four products onto $(-1,i,i,1)/4$. Multiplying by the harmonic's four rest contractions and factoring gives the displayed expression. The independent trigonometric and symbolic calculation agrees with the spectral code within $4.5\times10^{-16}$ on four energies. Exact factorization and fibre replay ([archive reference 8](#research-archive-8))

The radial measure and $P$ are symmetric under $x\leftrightarrow y$. Thus the weight-three amplitude sees the difference $g(Ex,Er)-g(Ey,Er)$, where $g$ is the first-port smear including its inner energy filter. A net filter that depends only on spatial momentum has exactly zero overlap with this semishort mode at rest. In contrast, the compact pulse has strictly decreasing $g$ in the first energy for $0<E\le1$. Its spatial transform there is positive because its support has radius at most $0.55$ and $Er\le1/2$. In this band the force window is positive and the energy filters equal one. Since $s\le p$ and $u\le s+p^2/s$, the angular polynomial obeys

$$
P\ge 8p^3+4p^2s-4ps^2-s^3\ge3p^3>0 .
$$

The half-domain integral of the product of the two odd factors therefore has one strict sign throughout this band. In particular the compact source has a nonzero semishort weight-three component at rest. This gives a positive lower contribution to the inclusive diagonal from an explicit interacting conformal family. The remaining families still contribute to the inclusive cross records. [Rank-one semishort weight transfer](#semishort-spin-four-transfer-lemma) · Rest angular observer ([archive reference 9](#research-archive-9))

## Recover the exchange-odd energy gaps

The angular inverse separates weight three from weight one. There is a second inversion inside the weight-three form factor. At fixed total energy $E$ hold the mean Euclidean delay $a$ fixed and move the delays on the two constituent legs by $+\tau,-\tau$. Calibrate all common factors to be symmetric under constituent exchange. The opposite exchange contributes the negative of the original kernel, so after removing a common phase, the declared sign and $2e^{-aE}$, the read is $D(\tau)=\int\sinh(\tau\Delta)d\nu(\Delta)$ with $\Delta=E_2-E_1>0$. To obtain a signed cross read, vary one pair at a time and hold the other at a fixed reference with nonzero overlap. If both pairs reverse together, the intensity cannot reveal the sign. The equal-delay null holds for the specified symmetric net filter. The original energy-dependent compact pulse breaks that symmetry. [Exchange-odd delay recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#exchange-odd-delay-recovery-theorem)

For real-time differences, $109-1=108=4\cdot27$ supplies 53 positive signed-gap directions below the half-turn. Even ticks measure the 26 differences between weights at $b$ and $54-b$ and have no sensitivity to gap 27. Odd ticks measure the 26 sums and gap 27. Both together give the condition-one sine inverse. The unnormalized cyclic transform squares to the identity modulo 109. On the actual algebraic golden dilation, the determinant of the 53-even-tick matrix has valuation 27. Each missing direction costs one digit. The shared solver recovers all 53 injected coefficients modulo $109^4$ from even-delay records modulo $109^5$ and checks three readings beyond the fitted schedule on both golden branches. Gap 54 is permanently blind on the cyclic observer. Its algebraic divided pivots are $54$ and $55$. Golden orders, half-turn and lift ([archive reference 10](#research-archive-10)) · Exact clock replay ([archive reference 11](#research-archive-11))

For the numerical test, evaluate the proven weight-three kernel on the half domain and integrate over the transverse radial variable at fixed $E=1,5,8$. Use the exchange of the original smears to recover the five original port amplitudes first. These agree with the independently evaluated angular form factor within $1.6\times10^{-11}$ relative across the two quadratures. Then bin the resulting reduced measure at $\Delta_b=bE/54$. The 53-slot inverse recovers the retained binned mass to $3.2\times10^{-15}$ relative. Adding equal positive increments to bins 9 and 45 leaves the even reads within $1.2\times10^{-16}$ of the original recorded mass and changes the odd reads by up to 2% of that mass. This is a positive-measure control for the arithmetic kernel. Numerical implementation ([archive reference 12](#research-archive-12)) · Both quadratures and all heldouts ([archive reference 11](#research-archive-11))

The same geometry provides a control with angular weight one. Its harmonic is $t^3(X+iY)+\tfrac34t(X+iY)(X^2+Y^2)$. The four angular factors at weight one are $(1,i,-i,1)/4$ in the same polarization order used in the weight-three derivation. Contracting the harmonic and adding the two energy assignments gives, before the radial measure,

$$
-\frac{iE\,w(Er)r^2(x+y)}{128}\left[-7s^3+(7u+11p)s^2-(6pu+14p^2)s+8p^3\right].
$$

On $s=r^2\le p/4$ the bracket decreases with $u$. Substituting $u\le s+p^2/s$ gives the positive lower bound $p(5s-2p)(s-p)$. A nonnegative symmetric filter with positive support confined to that patch therefore gives a nonzero weight-one amplitude on the low-energy band and an exact weight-three null. In the ungated numerical control the original force geometry retains weight one at equal delays while weight three falls below $5.4\times10^{-15}$ of it. Reversing the relative delay reverses the restored weight-three amplitude within $9.5\times10^{-15}$ relative. The independent weight-one polynomial agrees with the angular integration within $7.4\times10^{-9}$ across the two quadratures. Same-geometry null and swap controls ([archive reference 11](#research-archive-11))

The physical projections have continuous gaps. On the finer quadrature the two edge bins at 0 and 54 account for 0.264–0.290% of the total mass, and the four frozen unbinned sine forecasts differ by at most 1.61% relative over the tested energies. For a kept bin, $|\sin(t\Delta)-\sin(t\Delta_b)|\le |t|\,|\Delta-\Delta_b|$. The absolute forecast bound is this displacement integrated against the variation of the retained measure plus the omitted total variation. Each held-out discrepancy falls inside that bound on the tested kernel quadrature. The known-slot result concerns the binned read. A continuum ABJM measurement also needs the corresponding support and tail data. The replay evaluates the calculated semishort family, with the complementary interacting spectrum and detector matching still separate. Absolute binning bounds and raw data ([archive reference 11](#research-archive-11))

## Derive the continuous weight-three spectrum

Keep the middle momentum at rest and let $d=(E_2-E_1)/E$, $x=(1-d)/2$ and $y=(1+d)/2$. Fold onto $0<d<1$ before taking the matrix of port overlaps. The radial measure is $r\,dr/(2\pi)$ and $|dx|=dd/2$. Inserting the odd exchange polynomial gives the continuous density in the [spectrum theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#continuous-spectrum-of-the-exchange-odd-abjm-block). For numerical integration set $t=\sqrt{x^2-r^2}$ and then $t=\sqrt d\sinh z$. The square-root threshold disappears and the residual radial integral is over $0\le z\le-\tfrac12\log d$. This evaluates either the unweighted delay density or the original port density by retaining its factor $g_i(Ex,Er)-g_i(Ey,Er)$. The density with respect to the energy difference itself is the reported one divided by $E$.

### Positivity throughout the regulated band

For the chosen support depth $L=0.4$ the oscillator frequency obeys $\Omega L=\pi/2$. The regulated amplitude can reach only $0\le Er\le E/2<5$, below the momentum taper at 12. Multiplying the denominator in the force window by $\Omega-\sqrt{\Omega^2-k^2}$ gives

$$
w(k)=\frac{\Omega^2}{k^2}\cos\!\left(L\sqrt{\Omega^2-k^2}\right),\qquad w(0)=\frac{\pi}{4}.
$$

For $k<\Omega$ the cosine lies between zero and one away from $k=0$. For $k>\Omega$ it is a positive hyperbolic cosine. With the removable value at zero this proves strict positivity on the whole integration interval. It also gives an analytic series across the light cone. If $C(z)=\cos(L\sqrt{\Omega^2-z})=\sum_j c_j z^j$, then $c_0=0$, $c_1=L/(2\Omega)$ and

$$
4\Omega^2(n+2)(n+1)c_{n+2}=(4n+2)(n+1)c_{n+1}-L^2 c_n .
$$

Substituting this series into the radial density reduces every term to the radial moments in the spectrum theorem. On $|z|\le25$, summing through degree 16 in $w$ leaves an absolute Cauchy tail below $4.40\times10^{-10}$ using the radius-100 circle and the bound $|C(z)|\le\cosh(L\sqrt{\Omega^2+100})$. Multiplying this error by the positive unweighted constant-force density bounds the error in the corresponding gap density. For a weighted port, insert the absolute filter difference in the same radial bound. The numerical force-series replay agrees with the implementation to $4.5\times10^{-16}$ absolute at the sampled momenta. Force recurrence and exact moment replay ([archive reference 13](#research-archive-13))

For a circular source of radius $R$, the normalized spatial transform is at least $1-k^2R^2/8$. This follows from the angular-average bound $J_0(z)\ge 1-z^2/4$ and the fact that the decreasing radial weight in the squared radius has mean at most $1/2$ of its interval. For the compact pulse this is positive throughout $k\le5$. Its Euclidean time factor decreases strictly with $\omega$. The signed pair uses time profiles with centers $3.15,3.90$, half-widths $0.35,0.45$ and amplitudes $1,-0.65$. At a shared coordinate of the symmetric time bump, the later pulse lags by $0.65$ to $0.85$ and the earlier time is at least $2.80$. Thus the ratio of the two unsigned time-derivative magnitudes is at most $(1+0.85/2.80)e^{-0.65\omega}$. The earlier spatial transform has radius $0.46$ and is at least $0.8942$ for $k\le2$ and $0.33875$ for $2<k\le5$. These dominate the later derivative even after its factor $0.65$ is included, using $\omega\ge k$ in the second range. A negative later spatial transform makes its contribution to the derivative negative directly. The signed net transform therefore decreases strictly to zero as $\omega$ increases at fixed $k$. The energy regulator preserves this strict ordering on the open band. Both first-leg differences are positive on the open half domain, and the positive radial polynomial then gives strictly positive densities. Original pulse parameters ([archive reference 14](#research-archive-14)) · [Exchange polynomial and sign proof](#exact-exchange-rule-for-the-loaded-weight-three-amplitude)

### Endpoints and the first base-109 digit

For the unweighted density after removing $CEr_H(E)$, the two endpoints have leading coefficients $7w(E/2)/512$ on $d\log(1/d)$ and $2w(0)/15$ on $(1-d)^6$. At the lower endpoint the nearly equal constituent thresholds give the logarithm through $J_0=-\tfrac12\log d$. The two original source weights add a power of $d$ through their energy difference. At the upper endpoint set $r=xv$ with $x=(1-d)/2$. The leading radial polynomial is $x^3(32-24v^2)$ and $\int_0^1 v^3(32-24v^2)/\sqrt{1-v^2}\,dv=128/15$. Together with $x^6=(1-d)^6/64$ this gives the upper coefficient. In particular no nonzero finite support polynomial can annihilate either positive source measure. The known-slot recovery theorem applies to a controlled approximation of them.

As $E\downarrow0$, remove the common factor $Cw(0)$ and write $M_1=64/245025$. The two source amplitudes after removing the common phase are $E^2 M_1$ times $16/5$ and $123/200$ at leading order. These coefficients are the first Euclidean time moments of the two preparations. Each Weyl aperture gives instead $-E^3 M_1 A(T_W^2 Z_3+Z_5)/(2C_{T,\mathrm{tot}})$, where $Z_j$ is its average of $z^j$ and $T_W$ is its time width. The common shape is $dF_0(d)$. After restoring the central $E^9$ factor, the source–source, source–aperture and aperture–aperture Gram entries start at powers 13, 14 and 15. These statements use the time-zero depth smears. The exact source moments sum to $109(7/200)$ and have residues $25,-25$ at the first digit. Their squared leading diagonal coefficients agree there, with divided difference equal to 29 modulo 109. [Continuum theorem and rational moments](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#continuous-spectrum-of-the-exchange-odd-abjm-block) · Five-port infrared check ([archive reference 13](#research-archive-13))

### Spectral checks on the original ports

At $E=1,5,8,9.5$, integrating the unbinned spectra for the five original ports agrees with the independent angular cut within $5.4\times10^{-9}$ relative. Across the tested middle energies the compact-source peak moves from gap fraction 0.287 to 0.660. The last half-bin of the unweighted spectrum at slot 54 carries approximately $10^{-13}$ of its mass. The lower half-bin carries 0.28–0.32%. For the compact source the first edge fraction is smaller, at most $6.6\times10^{-5}$ in these panels. The deepest aperture has a signed band at $E=9.5$, with numerical zero crossings near 0.157 and 0.305. This shows why an amplitude-level spectral calculation must keep the detector signs. Full unbinned profiles and checks ([archive reference 13](#research-archive-13)) · Spectrum plot ([archive reference 15](#research-archive-15))

These spectra come from the dimension-six spin-four family. The stress family, the protected scalar and the calculated dimension-six spin-two block have no weight three at exact rest. The dimension-eight spin-six semishort form factor has now been calculated on the same ports. In a scale-invariant rest calculation, the stress-pair Gram always carries the same overall $E^9$ after stripping force and external filters. A three-point function with a dimension-$\Delta$ middle primary scales as $E^\Delta$ after removing the momentum-conserving delta function. Integrating the constituent momentum adds three powers. Dividing the square by the primary's two-point density $E^{2\Delta-3}$ removes $\Delta$ from the overall power. Radial cylinder evolution supplies a dimension-sensitive long-family observer, with projected interacting reads still required. [Known spin-two cut](abjm-matched-metric-path.md#resolve-the-dimension-six-semishort-spin-two-cut) · [Spin-six spectrum and long-family observer](abjm-spin6-and-long-spectrum.md)

## Match the unloaded weight-four background and semishort record

Use the original two-shear ports with the momentum-independent angular axes. At positive middle energy \(E\) and zero spatial momentum, the vacuum is absent and both the stress family and isolated protected scalar drop out of \(|m|=4\). The dimension-six spin-four family contributes \(q_4 K_{6,4}\) in the notation above. Compute the isolated interacting Wick background \(D_i\) on the same five ports, with the same \(C_{T,i}\) and Weyl aperture normalization. For each Wick pair use the symmetrized port weight \([f_i(p_1,p_2)+f_i(p_2,p_1)]/\sqrt2\). The two stress contractions supply their two-point densities once each. The inclusive interacting and connected matrices satisfy

$$
G_i^{(4)}\succeq q_{4,-}K_{6,4},\qquad
C_i^{(4)}=G_i^{(4)}-D_i^{(4)}\succeq q_{4,-}K_{6,4}-D_i^{(4)}.
$$

There is a separate exact normalization control. The Wick Gram is the generalized-free two-stress Gram. Its spin-four primary at dimension six is the highest-spin product, whose squared weight is two in its own stress units. Orthogonal projection onto this primary implies \(2(C_{T,i}/C_{T,f})^2K_{6,4}\preceq D_i^{(4)}\) for any smears on the same cut. Consequently the generalized eigenvalue for the known lower contribution relative to the Wick background is at most \(q_{4,-}/[2(C_{T,i}/C_{T,f})^2]\), about \(0.58448147\) using the published bootstrap interval. This also checks the normalization since applying the free stress normalization twice to the Wick term changes this ratio by \(C_{T,f}^2\). [Generalized-free normalization](#semishort-spin-four-transfer-lemma) · [Published OPE inputs](#evaluate-the-shared-contour)

The angular map uses \(C(0),C(\pi/6)\), predicts the \(45^\circ\) and \(90^\circ\) records, and agrees with direct harmonic projection. The same observer lifts through \(109^4\) on both roots. The six rest energies are \(0.25,0.5,1,2,5,8\). On the finest grid the optimized lower-to-Wick ratio is 58.44–58.45% across the numerically retained directions, with the low-energy excess over the exact bound below \(3\times10^{-8}\) in absolute ratio. The two archived semishort matrices are reproduced within \(2.32\times10^{-7}\) relative. At depth \(0.95\), the compact source's known semishort cross entry is \(+[9.707,9.768]\times10^{-12}\) at \(E=5\) and \(-[3.239,3.260]\times10^{-16}\) at \(E=8\), in the archived port units. Those intervals vary the OPE weight on the finest grid. Angular checks and grid differences are recorded separately. These signs describe the known family. The off-diagonal sign of the inclusive interacting remainder requires its own cross record. Matched implementation ([archive reference 16](#research-archive-16)) · Three grids and lifted angle reads ([archive reference 17](#research-archive-17))

The first numerical pass normalized the Wick background by an extra \(C_{T,f}^{-2}\). The generalized-free projection check detected the mismatch. The corrected run uses the physical stress normalization for both matrices and keeps the archived free-normalized detector gain on every aperture port. Multiplying an aperture port by \(3/7\) converts it to total-rank detector units. For the compact-to-depth-0.95 cross entry this gives \(+[4.160,4.186]\times10^{-12}\) at \(E=5\) and \(-[1.388,1.397]\times10^{-16}\) at \(E=8\). The generalized eigenvalue is invariant under this port rescaling. First normalization record ([archive reference 18](#research-archive-18)) · [Detector normalization audit](abjm-matched-metric-path.md#put-the-calculated-spectral-cuts-in-one-normalization)

The \(|m|=4\) rest record is also insensitive to variations of the bare metric path whose second source derivative is a single stress insertion. Such an insertion lies in the stress family and is killed by the rest projection. Pure metric contacts supported at complete coincidence vanish when the two pairs are separated. This leaves a clean inclusive measurement of other intermediate operators. Local terms in the final dressed receiver remain distinct from this separated measurement. [Finite receiver contact calculation](abjm-finite-rank-golden-contour-inverse.md#calibrate-a-marked-receiver-contact-on-the-original-sources)

## Recover the weight-four rest read from finite momentum apertures

At fixed positive middle energy \(E\), set \(r=|\mathbf k|/E\). Apply the centered two-shear angular observer to the common-direction average of the timelike spectral Gram. Call the weight-four matrix on the ring \(M(r^2)\). The normalized circular aperture of radius \(R\) reads

$$
D(R)=R^{-2}\int_0^{R^2}M(u)\,du .
$$

The helicity selection rule has a controlled approach to rest. For a smooth boosted amplitude, its Taylor monomials in \(k_x\pm i k_y\) must supply \(4-m\) units of angular weight to connect the pair weight \(+4\) to the central rest helicity \(m\). A scalar needs four powers of momentum in amplitude and hence eight in the Gram. Both a conserved stress and a spin-two semishort family need at least two in amplitude and four in the Gram. The spin-four family can have finite weight at rest. The same reasoning applies to weight \(-4\) by reflection. These orders apply near timelike rest under the stated smoothness assumption.

**Finite-aperture recovery.** Suppose \(M(u)\) is three times differentiable in matrix norm on \(0\le u\le R^2\), with \(\|M^{(3)}\|\le L\). Let \(t=\varphi^{-2}\) and use three disk reads at \(R,R/\varphi,R/\varphi^2\). Then

$$
\widehat M(0)=w_0D(R)+w_1D(R/\varphi)+w_2D(R/\varphi^2),
\qquad
(w_0,w_1,w_2)=
\left(1-\frac2{\sqrt5},-1,1+\frac2{\sqrt5}\right).
$$

The shift polynomial \((S-t)(S-t^2)/[(1-t)(1-t^2)]\) preserves the constant and cancels the \(R^2\) and \(R^4\) aperture corrections. Taylor's theorem bounds the remainder in each disk by \(L R^6/24\) at its own radius. If each disk read has error at most \(\eta\) in norm, the error obeys

$$
\|\widehat M(0)-M(0)\|
\le \frac{L R^6}{24}\sum_{i=0}^{2}|w_i|\varphi^{-6i}+3\eta .
$$

The coefficient of \(\eta\) is the sum of the absolute weights. The same bound estimates the worst possible negative eigenvalue caused by extrapolation when the rest Gram is positive. The filter cancels the leading spin-two contamination even without its normalization. For a scalar with \(O(R^8)\) disk leakage, all three reads and their combination retain that order.

**Base-109 corollary.** The scale rates \(1,t,t^2\) are \((1,100,81)\) and \((1,12,35)\) on the two roots. The corresponding extrapolation weights reduce to \((58,108,53)\) and \((53,108,58)\). Sampling every 27 steps reduces the rates to \((1,-1,1)\) on both roots, which hides the rest term in the same record as the quartic aperture term. On the algebraic lift the stride-27 determinant has valuation one. A second digit suffices for the original one-digit distinction. The solver recovered independent injected coefficients from adjacent reads and predicted a fifth-tick read on both branches through \(109^4\). Four stride-27 digits recovered the rest coefficient at three-digit precision. These modular statements concern polynomial coefficients of the sampling design. The physical error bound is in ordinary matrix norm.

**Run on the original ports.** The two compact preparations and three apertures were used at energies 5 and 8. The two numerical grids used the protected scalar and dimension-six spin-two and spin-four kernels, with total-rank aperture gains. At the smallest two tested rings, doubling \(r\) multiplies the spin-two diagonal trace by 15.86–16.10 and the scalar trace by 251.82–255.32. The exact small-radius factors are 16 and 256. The widest disk at \(R=0.32\) shifts the spin-four matrix by 14.31% at \(E=5\) and 44.33% at \(E=8\) in Frobenius norm. Using the first golden triplet gives 0.0180% and 0.0994% error against direct rest on the same grid. The second triplet gives 0.00103% and 0.00524%. The widest-disk spin-two leakage is \(9.84\times10^{-5}\) and \(6.12\times10^{-5}\) of the respective spin-four rest norm. The first golden triplet reduces it to \(1.55\times10^{-6}\) and \(2.93\times10^{-6}\). The two grids move the spin-four disk matrices by at most \(2.00\times10^{-6}\) of their direct rest norm. The smallest-radius extrapolation errors are same-grid diagnostics below that grid comparison. The held-out rotations depend on the same quadrature and agree at floating-point precision. Finite-aperture code ([archive reference 19](#research-archive-19)) · Two grids, angular reads, and modular lifts ([archive reference 20](#research-archive-20))

The numerical replay resolves these three known families. The conserved stress leakage has the same analytic fourth-power onset. A bound for extrapolating the full interacting aperture requires regularity data for its inclusive Gram. Local receiver matching continues to require its own finite response. [Matched local terms](abjm-finite-rank-golden-contour-inverse.md#calibrate-a-marked-receiver-contact-on-the-original-sources)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/abjm-semishort-spin4-combination.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/abjm-semishort-spin4-contour/job-2dba7ae8da94/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-semishort-spin4-gap.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/abjm-matched-metric-path-certificate.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#calculate-the-rest-window-subtractions-on-the-original-ports`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/abjm_rest_pair_spin4.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/abjm-rest-pair-spin4/job-6f30657cbfde/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/abjm-rest-spin4-exchange.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#resolve-angular-modes-with-the-109-clock`
- <a id="research-archive-10"></a>Archive reference 10 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#the-golden-clocks`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/abjm-odd-gap-clock.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/abjm_odd_gap_clock.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/abjm-continuous-odd-spectrum.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/finite_depth_weyl.py`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/abjm-continuous-odd-spectrum.png`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/abjm_unloaded_weight4.py`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/abjm-unloaded-weight4/job-9e1c1e019103/report.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/abjm-unloaded-weight4/job-4a212c6b1079/report.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/abjm_weight4_finite_aperture.py`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/abjm-weight4-finite-aperture/job-e91dd7606a0c/report.json`
