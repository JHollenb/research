# Spin mirrors and detector read counts from 109

The 109 clock predicts a turn in the maximal-spin exchange-odd ABJM Mellin tower. For even spins \(4\leq J\leq104\) the first nonintegral 109-adic Mellin moment has order

$$
n_{\rm first}(J)=49+|J-54|.
$$

The spin reflection is \(J\leftrightarrow108-J\). Conformal dimension is \(\Delta=J+2\), so the two corresponding dimensions sum to 112. Every distinct mirror pair in the stated range has a different divided residue at that first order. These are properties of the constant-force shape of the common maximal-spin kernel. The finite-rank OPE weights are independent physical inputs. [Previous ABJM calculation](abjm-spin6-and-long-spectrum.md#extend-the-gap-laws-to-spins-eight-and-ten) · Exact profile and direct holdouts ([archive reference 1](#research-archive-1))

## Which 109 dimensions govern the next tests

At 109 the two golden roots \(11,99\) have order 108. The split clock has a quarter-turn, a half-turn, and a return because \(108=4\cdot27\). Squaring the golden root gives \(q=r^{-2}\) of order 54. The length-109 algebra instead has one repeated root with a Taylor flag, and the length-110 norm-one clock lives in the quadratic extension. These three carriers have different read kernels. The order-110 trace at step 40 is \(81\), the same as \(100^2\) on one split golden branch. Equal residues of these traces leave their clock orders distinct. What's special about 109 ([archive reference 2](#research-archive-2)) · [109 paper and the first hidden golden digit](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-arithmetic-monograph.md#proposition-181-the-first-hidden-golden-digit) · Length 108, 109 and 110 ([archive reference 3](#research-archive-3))

| Number | What it selects here |
| --- | --- |
| 4 | Four apertures supply a contrast orthogonal to three detector templates. Four filtered moments fit two visible long atoms. |
| 12 | Conformal dimension 12 gives Mellin order 93. As a separate sampling stride, 12 gives squared-golden order 9. |
| 24 | Conformal dimension 24 forces Mellin order 81. The dimensional analysis also identifies a degree-24 completely split field. |
| 35 | The two 35-dimensional summands of \(\wedge^4\mathbf8_v\) exclude a singlet there. As a sampling stride, 35 is coprime to 108 and leaves the full golden period. |
| 54 | The spin at the turn of the Mellin profile and the full-phase half-turn. At this stride the squared-phase quadratic detector fit loses two digits. |
| 81 | A shared Mellin order of spins 22 and 86. As a stride it leaves two squared-phase values, costing one digit in the quadratic fit. |
| 108 | The split-clock period and the sum of mirrored spins. |
| 109 | The characteristic and the place where the leading harmonic and derivative factors first cancel. The 109-coordinate cyclic algebra uses jets. |
| 110 | The conjugate-pair norm-one clock. Its trace provides a separate arithmetic control. |

The dimension-35 field discussed in the dimensional survey has a different meaning from the \(SO(8)\) summands and from stride 35. The three appearances correspond to separate constructions. Dimensions 24 and 35 ([archive reference 4](#research-archive-4)) · [The long-family selection rule](abjm-spin6-and-long-spectrum.md#separate-the-first-long-families-by-radial-evolution)

## Prove the turn at spin 54

Use the harmonic with leading monomial \(t^{J-3}(X+iY)^3\). Write \(N=J-4\) for the relative derivative order. In the weight-three shear–force amplitude remove the general prefactor \(iE^{J-3}w/8\), project onto the exchange-odd part, then divide that polynomial by \(x-y\). Call the result \(Q_J(x,y,r^2)\). It is symmetric in \(x,y\), polynomial in \(r^2\), and homogeneous of weighted degree \(J+4\) with \(r^2\) of degree two. The factor \(r^2\) convention in the earlier spin-six formula gives \(\widetilde F_6=F_6/320\) in the present normalization.

For \(x=(1-d)/2,\ y=(1+d)/2\), the folded density is \(d\int_0^x r Q_J\,dr/\sqrt{(x^2-r^2)(y^2-r^2)}\). Set \(s=r^2=(1+d^2)/4-(d/2)\cosh\eta\). The density becomes

$$
\widetilde F_J(d)=\frac d2\int_0^{-\log d}
Q_J\!\left(\frac{1-d}{2},\frac{1+d}{2},\frac{1+d^2}{4}-\frac d2\cosh\eta\right)\,d\eta.
$$

The integrand is a symmetric Laurent polynomial in \(z=e^\eta\). Its zero Fourier coefficient gives the logarithm. Integrating each remaining pair \(z^\ell+z^{-\ell}\) gives \((d^{-\ell}-d^\ell)/\ell\). Both the regular and logarithmic polynomials in \(d\) are odd and have degree at most \(J+5\). Their coefficients have denominators prime to 109 for the stated spin range. The angular tensor factorials stop at \(J\), the collinear derivative coefficients have denominators from 5 through \(J\), and the radial Laurent denominators satisfy \(1\leq\ell\leq(J+4)/2\leq54\). Hence the possible Mellin denominator shifts are \(2,4,\ldots,J+6\). The first candidate is \(103-J\) when it is nonnegative.

For the highest logarithmic power, retain the leading terms at \(x/d=-1/2,\ y/d=1/2,\ r/d=1/2\). The two plus stress polarizations have the same null vector. The crossed stress terms vanish with their squared constituent masses. The harmonic on this null vector gives the factor \(H_J\) below, and the opposite constituent momenta give the derivative factor \(D_J\). With \(k=(J-4)/2\),

$$
H_J=\prod_{a=0}^{k-1}\frac{J+5+2a}{2(4+a)},\qquad
D_J=\prod_{a=0}^{J-5}\frac{J+5+a}{5+a}.
$$

The factors follow by summing the harmonic and derivative recurrences with the terminating binomial identity \({}_2F_1(-m,b;c;1)=(c-b)_m/(c)_m\). Azimuthal contraction gives a coefficient \(-2^{-J-9}H_JD_J\) of the double Mellin pole at \(n=-(J+6)\). For \(J\le54\), each product ends below 109, giving valuation \(-2\) for the corresponding moment at \(n=103-J\).

For \(56\le J\le104\), the numerators of both products contain 109. To find what the highest pole hides, expand the relative derivative in the total momentum \(U=p_1+p_2\) and relative momentum \(L=p_1-p_2\), understood as tensor slots symmetrized against the harmonic. The original collinear recurrence is the normalized Gegenbauer polynomial \(U^NC_N^{9/2}(L/U)/C_N^{9/2}(1)\). Its coefficient for \(L^{N-2j}U^{2j}\) is

$$
g_j=\frac{(-1)^j2^{N-2j}N!(9/2)_{N-j}}{j!(N-2j)!(9)_N}.
$$

The odd numerator sequence in \((9/2)_{N-j}\) ends at \(2J-1-2j\). Put \(h=J-54\). The coefficients with \(j<h\) are divisible by 109, while \(g_h\) is a unit. Dividing all momenta by \(d\) makes the normalized \(U\) purely temporal with component \(1/d\). The first surviving coefficient in this expansion is therefore at order \(2h\) in \(1/d\). At that order the other factors can be evaluated on the same null vector as before. If the harmonic coefficients are \(h_a\) in \(t^{J-3-2a}(X^2+Y^2)^a(X+iY)^3\), the double-pole coefficient at \(n=-(J+6-2h)\) reduces to

$$
-2^{-13}g_h
\frac{\sum_a h_a\binom{J-3-2a}{2h}}{\binom{J}{2h}}
\pmod{109}.
$$

To obtain this coefficient, replace \(2h\) null-vector slots by time slots using the polarized harmonic. The sum is the coefficient of the corresponding time displacement in the harmonic polynomial. The surviving \(U^{2h}\) term is already order \(2h\), so no radial Laurent correction contributes at that order modulo 109. The finite product and polarization checks give a unit at every even spin in the range, with independent expansions of the original derivative row at the turn, its immediate successor, and selected mirror spins. Thus the moment at \(n=103-J+2h=J-5\) has valuation \(-2\).

Earlier odd orders with \(n<J-5\) vanish exactly. Multiplication by the odd polynomial \((E_2-E_1)^n\) converts the folded read to the two-stress matrix element of a local normal-ordered generalized-free product. The constant force adds one derivative and the energy difference adds \(n\). The product has dimension \(7+n\), so it has zero projection onto a conformal family whose primary has dimension \(J+2>7+n\). Earlier even orders have no factors of 109 in their denominators. This proves the first-order formula across the reflected range. It uses the constant-force limit and the common maximal-spin kernel.

| Spin | Conformal dimension | First nonintegral order | \(109^2\widetilde M_n\bmod109\) |
| ---: | ---: | ---: | ---: |
| 10 | 12 | 93 | 39 |
| 12 | 14 | 91 | 97 |
| 22 | 24 | 81 | 60 |
| 52 | 54 | 51 | 51 |
| 54 | 56 | 49 | 92 |
| 56 | 58 | 51 | 14 |
| 86 | 88 | 81 | 102 |
| 98 | 100 | 93 | 53 |

The direct contractions at spins 12, 14, 22 and 24 reproduce the predicted pole and the first allowed odd Taylor coefficient. For example conformal dimension 24 starts at delay power 17. A factored full rational Mellin formula fitted from the earlier spins also matches the two fresh shapes at spins 14 and 24. That full formula remains a conjecture at unsampled spins. The first-pole reflection and its finite range follow from the argument above independently. Exact forecast code ([archive reference 5](#research-archive-5)) · Raw direct and modular checks ([archive reference 1](#research-archive-1))

## Recover the mirror spin with two Mellin reads

A direct modular calculation now reconstructs both pole coefficients at every shift \(s=2,4,\ldots,J+6\), for every even spin \(4\leq J\leq104\). It pairs the collinear derivative and polarized harmonic on the split clock, interpolates in the squared radial coordinate, then independently extracts the symmetric Laurent coefficients before integrating in rapidity. At 109 the Laurent terms at \(+54\) and \(-54\) coincide on the clock. Their coefficients are equal by reflection, so division by two recovers the coefficient of each. The direct calculation agrees with all 6,120 fitted simple and double pole coefficients over \(\mathbb F_{109}\) and \(\mathbb F_{113}\). The first visible shifts at spins \(54,56,58\) give orders \(49,51,53\) at 109 and \(53,51,53\) at 113. The turn follows the order of the split clock. Direct contraction ([archive reference 6](#research-archive-6)) · Two-prime pole data ([archive reference 7](#research-archive-7))

The fitted rational expression for \(k=(J-4)/2\geq1\) has a common quartic determined by \(u=k(2k+9)\). Its normalization comes from matching the highest double pole:

$$
\widetilde M_J(n)=
\frac{9}{(k+1)(k+2)(2k+3)}
\frac{(4n-u+4)\,[n^4+20n^3+(126-2u)n^2+(274-18u)n+167+u(u-55)/2]\,
\prod_{j=1}^{k-1}(n-(2j-1))^2}
{\prod_{j=1}^{k+5}(n+2j)^2}.
$$

For \(J=4\) the numerator over the five squared denominator factors is \(6(n^3+19n^2+107n+167)\). The rational identity for the entire tower remains conjectural beyond the exact rational contractions. The finite modular checks compare every coefficient at the stated primes. The formula explains the whole first-digit shape reflection. Under \(J'=p-1-J\), the relative derivative count \(N=J-4\) obeys \(N'\equiv -9-N\pmod p\), preserving \(u=N(N+9)/2\). The extra odd zeros of the higher kernel cancel its extra even denominator factors because \(n-(2j-1)\equiv n+(p-2j+1)\pmod p\). The direct pole vectors agree up to one overall scalar at 109 and 113. At 109 every one of the 25 mirror pairs therefore gives the same one-digit pole data when the amplitude is unknown and can be any unit. The fixed-normalization residues in the preceding table still distinguish the pair.

Lifting the original contraction through \(109^2\) matches all 3,060 simple and double coefficients and separates every pair after fitting one scalar. In particular the largest shift of every higher spin has a simple coefficient of valuation one, while its lower mirror has no pole at that shift. For spins 22 and 86 the higher-spin simple coefficient at shift 92 divided by 109 is 105 modulo 109. Lifted pole vectors and mirror residuals ([archive reference 8](#research-archive-8))

The same lift gives a two-moment discriminator. Write \(B_s,A_s\) for the double and simple coefficients and \(T(n)=p^2\widetilde M_J(n)\bmod p^2\). At \(n=p-s\) the other poles have unit denominators, giving \(T(n)=B_s+pA_s\). For a candidate pair \(J_{\rm lo},p-1-J_{\rm lo}\), set \(n_0=p-J_{\rm lo}-6\). Use the unit \(T(n_0)\) to divide out the amplitude and compare \(T(n_0+2)/T(n_0)\). The one-digit proportionality makes the first-digit ratio equal. At 109 the next digit distinguishes every mirror pair. For spins 22 and 86 the reads are at 81 and 83. After scaling the spin-22 shape to match the spin-86 shape at 81, the difference at 83 divided by 109 is 95 modulo 109. The same rule was fixed before running the holdout at \(113^2\). It separated all 24 mirror pairs in range, with all 3,060 simple and double coefficients matching the fitted shape at the second prime as well. 113 holdout and two-read records ([archive reference 9](#research-archive-9))

The two moments also recover a linear mixture when its support is a specified mirror pair. Put the two response vectors in columns \(L=(L_0,L_1)^\top\) and \(R=(R_0,R_1)^\top\), and take \(g=xL+yR\). The data show a determinant \(D=L_0R_1-L_1R_0\) of valuation one for every tested pair. Thus the matrix has local invariant factors \(1,p\). From two-digit data, solve \(Dy=L_0g_1-L_1g_0\bmod p^2\) by dividing both sides by \(p\), and recover \(x\bmod p\) through the first row. One-digit data lose the direction \((-R_0/L_0,1)\bmod p\). For spins 22 and 86 that direction is \((31,1)\), and the divided determinant is \(32\bmod109\). The shared scalar solver recovered both weights in all 784 injected mixtures, using 16 weight pairs for each of the 49 mirror pairs, including weights that vanish in the first digit. This is a two-column recovery result for the normalized constant-force kernels. The finite-rank ABJM long dimensions, shear–force weights, and native detector matching require independent physical data. Shared modular solver ([archive reference 10](#research-archive-10))

### Finite certificate for the two-read theorem

The [ABJM two-read Mellin mirror recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#abjm-two-read-mellin-mirror-recovery-theorem) uses a finite calculation over \(\mathbb Z/p^2\mathbb Z\). For each prime \(p\in\{109,113\}\) and each lower even spin \(J\) in the theorem, compute the direct simple and double coefficients for \(J\) and \(p-1-J\). Take \(s_0=J+6\), \(s_1=J+4\), and \(n_i=p-s_i\). The total span of possible shifts is 108, less than either prime. At \(n_i\) all denominators except the one of shift \(s_i\) are units, so multiplication by \(p^2\) kills those terms modulo \(p^2\). The two-row matrix therefore has entries \(B_{K,s_i}+pA_{K,s_i}\) for either spin \(K\).

The direct contraction starts with the collinear derivative recurrence and the polarized harmonic. Root-of-unity sums extract their tensor contraction, radial interpolation recovers the polynomial in \(r^2\), and a second clock sum extracts the Laurent coefficients that give the two types of poles. All these operations apply over \(\mathbb Z/p^2\mathbb Z\). The clock has unit order \(p-1\), distinct radial nodes modulo \(p\) give unit Vandermonde differences, and rapidity integration divides only by integers at most 54. The equal coefficients at opposite half-turn frequencies are recovered by dividing their sum by two. At the largest degree, the origin separates the constant interpolation coefficient from the coefficient of degree \(p-1\), which is aliased with it on nonzero clock points. The certificate computes the poles by this path alone and uses no fitted rational numerator or forecast input. Direct contraction ([archive reference 6](#research-archive-6)) · Executable theorem certificate ([archive reference 11](#research-archive-11))

For each row below the certificate verifies that both first reads are units and that the full pole vectors are proportional modulo \(p\), including zero padding at shifts absent from the lower spin. The listed value is \((\det V)/p\bmod p\), computed by taking the representative of \(\det V\) modulo \(p^2\) before dividing by \(p\). All 49 values are nonzero. A dash means there is no distinct partner in the stated spin range.

| Lower spin | At 109 | At 113 |
| ---: | ---: | ---: |
| 4 | 31 | — |
| 6 | 17 | — |
| 8 | 72 | 46 |
| 10 | 13 | 110 |
| 12 | 49 | 34 |
| 14 | 98 | 59 |
| 16 | 10 | 26 |
| 18 | 61 | 103 |
| 20 | 9 | 87 |
| 22 | 32 | 59 |
| 24 | 91 | 4 |
| 26 | 103 | 33 |
| 28 | 93 | 31 |
| 30 | 83 | 83 |
| 32 | 85 | 37 |
| 34 | 1 | 94 |
| 36 | 1 | 88 |
| 38 | 61 | 21 |
| 40 | 68 | 86 |
| 42 | 41 | 106 |
| 44 | 95 | 67 |
| 46 | 24 | 99 |
| 48 | 89 | 78 |
| 50 | 89 | 6 |
| 52 | 62 | 42 |
| 54 | — | 21 |

From the domains workspace, the certificate can be reproduced with the research environment.

```sh
PYTHONPATH=prime-spf-exploration/2026-11-25/observer-tower:prime-spf-exploration/2026-11-22/mills-mask \
  common/.venv/bin/python research/papers/mathematics-of-hidden-information/code/abjm_mellin_mirror_certificate.py
```

## Three detector coefficients need four readings for a holdout

Calibrating the coefficients of \(P(X),XP(X),X^2P(X)\) at off-pole frequencies uses the quadratic in \(X\) obtained after dividing by \(P(X)\). Adjacent golden nodes use \(X_j=X_0\varphi^{-2j}\). For stride \(s\), the split squared clock has order \(54/\gcd(54,s)\). Three nodes must be distinct for a one-digit quadratic solve. At strides 54 and 108 the three invariant-factor valuations are \((0,1,2)\). At stride 81 they are \((0,0,1)\). The other suggested strides retain three distinct nodes. Divided differences repair the singular cases with the stated extra digits. Five-digit inputs recover the three injected coefficients through three digits and predict the fourth read on both golden branches. These checks concern the normalized quadratic calibration. Real off-pole calibration still requires the normalized readout itself. Both golden branches and fourth reads ([archive reference 1](#research-archive-1))

The twelve original outputs already include a four-aperture contrast for this third-template test. For each source, select four depth–time rows on the 56-node aperture quadrature and freeze the weights. Both selections choose \((0.65,0),(0.65,0.6),(0.95,0),(0.95,0.6)\). At the 72-node quadrature the frozen compact-pulse weights \((-0.193534,1,-0.295524,0.111963)\) cancel the three templates to within \(3.3\times10^{-14}\) per unit coefficient and have worst-case read-error gain 1.601. The independently evaluated \(X^3P(X)\) term still shifts this contrast by \(2.470\times10^{-7}\) per unit coefficient. The four-read test removes the three declared finite detector terms in this effective response class and exposes the next one. It uses a common coefficient for each template across the static detector's two read times. [Earlier three-depth test](abjm-loaded-four-point-cuts.md#cancel-the-two-detector-terms-on-the-original-depths) · Four-aperture held-out grid replay ([archive reference 1](#research-archive-1))

## The next long-family reads

The \(35_s\oplus35_c\) decomposition of the four aligned charges is the representation-theory reason there is no extra spin-four long origin in the window. The tempting factor \(p^2+9p+15\) of one Ward minor, with \(p=\Delta-6\), has discriminant \(21=\sqrt5\bmod109\). Its roots modulo 109 are \(36\) and \(64\) since \(28^2=21\). The complete Ward matrix retains rank seven at both residues and at the other three roots of that minor. These are coordinate singularities of that minor. The calculation gives no interacting dimensions at those values. [Long Ward chart](abjm-spin6-and-long-spectrum.md#resolve-the-conserved-two-stress-structures-across-the-long-window) · Full rank checks ([archive reference 1](#research-archive-1))

The next useful dimension experiment uses adjacent real golden ticks. After the dimension-eight subtraction, write the positive scalar moments as \(h_n=\int x^n\,d\mu(x)\) with \(x=\varphi^{8-\Delta}\). Two visible atoms have \(x_1,x_2\) and positive filtered weights \(a_1,a_2\). Then

$$
h_0h_2-h_1^2=a_1a_2(x_1-x_2)^2,\qquad
h_{n+2}=(x_1+x_2)h_{n+1}-x_1x_2 h_n.
$$

Four filtered moments determine the two rates when that minor is positive. Hold out the fifth moment and use it in \(\int(x^2-(x_1+x_2)x+x_1x_2)^2\,d\mu\). An exact zero certifies these rates exhaust the visible support. A positive residual quantifies weight outside their neighborhoods if a lower distance bound is supplied. Five filtered moments take seven raw radial Gram reads if the filter is applied afterward. The two recovered dimensions follow from the logarithms of the rates. Testing the superprimary projection and its complement separately assigns the two origins. A rational two-atom control recovers \(6/5,7/5\) and has exactly zero held-out witness. Actual interacting rates and amplitudes require the projected radial records or equivalent bootstrap data. [Radial theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-radial-recovery-below-the-spin-six-semishort-dimension) · Two-atom control ([archive reference 1](#research-archive-1))

## Run the frozen detector holdout

At the original four apertures for each source, keep the weights chosen on the 56-node grid and evaluate all four templates through the original compact-source integral at orders 96 and 128. At order 128 the compact contrast on \(X^3P(X)\) is \(2.46952130\times10^{-7}\) per unit coefficient and the signed-pair contrast is \(3.60015829\times10^{-7}\). Both differ from their earlier forecasts by less than \(6.2\times10^{-8}\) relative. The largest absolute leakage from the first three templates on these two grids is \(3.35\times10^{-14}\) per unit coefficient.

The original signed source–load decoder consumes 32 inputs per aperture. A controlled forward response uses the archived fixed-filter baseline and injects the four computed templates at the selected apertures. It also includes two higher source and load powers which the existing decoder cancels. Changing the first three coefficients together shifts the compact and signed contrasts by \(3.31\times10^{-14}\) and \(3.89\times10^{-14}\) in magnitude. Injecting one unit of the fourth coefficient yields the two forecast contrasts. For per-read absolute error \(\eta\), one decoded contrast has worst-case error at most \(\eta\|w\|_1\|s\|_1\), where \(w\) is the frozen aperture stencil and \(s\) the archived mixed source–load stencil. The compact gain is \(1.112\times10^6\). A comparison of two independently rounded records with \(k\) base-109 digits has twice the single-record rounding error allowance. Seven digits are the first tested precision that certifies the injected fourth-term sign for both sources. At six digits the nominal signs are positive and the rounding bound still admits either sign.

A separate frequency control uses the archived complex pole and frequencies \(1.25\,\Omega\,\varphi^{-j}\), \(j=0,1,2,3\). Fitting the first three \(P(X)\)-weighted measurements to a quadratic and holding out the fourth gives residual \(-3.7376833\times10^{-4}\) when the injected cubic coefficient is \(0.07\). The difference equals \(0.07P(X_3)\prod_{j<3}(X_3-X_j)\). This recovers the coefficient in the declared effective response and tests the real clock off pole. The simulated calibration and computed template integrals leave the native detector coefficient and metric matching undetermined. Holdout code ([archive reference 12](#research-archive-12)) · Finer grids, source–load replay, and frequency control ([archive reference 13](#research-archive-13))

## Test what the fifth radial read adds

Use normalized raw scalar moments \(g_n=\varphi^{8n}G_n\), so the dimension-eight atom has rate one and the filtered moments are \(h_n=g_{n+2}-2g_{n+1}+g_n\). The archived generalized-free spin-six projections all lie at dimension eight and their norm fractions sum to one. This gives \(g_n=1\) and validates exact removal of the entire shell. In the long-window test, place the filtered mass of a two-rate record equally at \(c\pm a\). Compare it to a three-rate record with mass \(3/4\) at \(c\) and \(1/8\) at each of \(c\pm2a\). Set \(c=1.3\). All rates lie in \((1,\varphi)\) for the tested \(a\leq0.1\). Both records have exactly the same filtered moments \(h_0,\ldots,h_3\). They have a common center, variance \(a^2\), and zero centered third moment. The polynomial \(q(x)=(x-c)^2-a^2\) selected by those moments has

$$
\int q(x)^2\,d\mu_{\rm two}(x)=0,\qquad
\int q(x)^2\,d\mu_{\rm three}(x)=3a^4.
$$

The fifth filtered read separates the two spectra. In the seven raw reads the witness is the linear functional with coefficients of \((x-1)^2q(x)^2\). Its sharp error gain for uniform absolute error on the normalized raw reads is \(4(1+c-a)^2(1+c+a)^2\), since the polynomial has alternating coefficient signs. At \(a=1/109\) the exact witness is \(3/109^4\). A centered reference record with normalized raw error allowance below \(1.90\times10^{-10}\) gives a positive lower bound on that fixed-polynomial witness. To test support size without assuming exact recovered rates, form the \(3\times3\) Hankel matrix from the five noisy filtered moments. An observed smallest eigenvalue above \(12\eta\) certifies rank three when \(\eta\) bounds each normalized raw read. The factor 12 follows from the second difference's gain 4 and the row sums of the \(3\times3\) matrix.

The archive inspection found support-mode frequencies in the Gaussian stress bridge, radial levels inside given dimension-two and dimension-three crossed families, and a flat-space loaded stress cut at dimension eight. These records do not supply the interacting spin-six, primary-projected dilation moments. The available precision extremal extraction concerns spin zero. The earlier spin-two estimates stop near \(16/c_T=0.71\), below the isolated interacting rank-two value \(0.75\). The existing data support the dimension-eight shell test and the exact ambiguity control. The interacting long spectrum and loaded shear–force weights remain unsampled by this observer. Archived generalized-free projection ([archive reference 14](#research-archive-14)) · Positive radial test and archive audit ([archive reference 13](#research-archive-13)) · [Precision extremal analysis](https://arxiv.org/html/2412.14094#A2.SS2) · [Earlier long-spectrum plots](https://arxiv.org/html/1711.07343#S5)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/abjm-109-dimensional-forecast-v2.json`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#the-golden-clocks`
- <a id="research-archive-3"></a>Archive reference 3 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#the-cycles-of-lengths-108-109-and-110`
- <a id="research-archive-4"></a>Archive reference 4 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#the-degree-24-master-field`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/abjm_109_dimensional_forecast.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/abjm_high_spin_mellin_holdout.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/abjm-high-spin-mellin-full-holdout.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/abjm-high-spin-mellin-lift-holdout.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/abjm-high-spin-mellin-113-lift-holdout.json`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2026-11-22/mills-mask/golden_bridge_solver.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/abjm_mellin_mirror_certificate.py`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/abjm_forecast_holdout.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/abjm-forecast-holdout.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/abjm-leading-twist-stress-tower.json`
