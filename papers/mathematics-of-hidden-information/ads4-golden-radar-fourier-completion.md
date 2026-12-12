# The golden prime behind 81 and the Fourier repair of the radar read

The four-reading radar determinant, a golden power, and an 11-gon trace agree at the same prime ideal above 109. This sharpens the earlier comparison of cylinder curvature with the Fibonacci amplitude \(83\). A separate transfer to the real cylinder uses the symmetry of its Fourier modes to sum the omitted spectrum. It recovers the fourth-reading advantage at \(s=0.05\), where the earlier finite-mode read lost it. Earlier forecast and failure case ([archive reference 1](#research-archive-1))

## One prime connects the two clocks

Let \(q=\varphi^{-2}\), so \(q^2-3q+1=0\) and \(\sqrt5=3-2q\). Write \(D_{\rm V}(q)\) for the determinant with nodes \(1,q,q^2,q^3\), and \(P_{11}(X)=X^5+X^4-4X^3-3X^2+3X+1\) for the 11-gon trace polynomial. In the golden integer ring put \(g=23q-11\). Polynomial reduction gives the following exact identities.

\[
\begin{aligned}
q^4-\sqrt5 &=g,\\
P_{11}(q^2)&=g(145q-56),\\
D_{\rm V}(q)-q^2&=g(1050q-401).
\end{aligned}
\]

The norms of the left sides are \(-109,\ 109\cdot199,\ -109\cdot151\). The shared factor is specifically the prime ideal \((g)\) of norm 109. It selects \(\varphi=11,\ q=100\), where \(D_{\rm V}=q^2=81\) and \(81^2=21=\sqrt5\). On the other branch \(q=12\), \(g\equiv47\) is a unit. Lifting the selected branch to \(109^2\) gives \(D_{\rm V}=6294\) and \(q^2=8474\). Their difference has valuation one. Golden root solver ([archive reference 2](#research-archive-2)) · Exact replay ([archive reference 3](#research-archive-3))

In the split group of order 108, the element \(81=q^2\) has order 27. In the norm-one group of order 110, the same scalar is the trace \(z+z^{-1}\) of the order-eleven element \(z=(3+2\sqrt2)^{40}\). Doubling traces sends \(41\) to \(44\) to \(81\). The adjacent trace gives \(44^2=81+2=83\). The inverse square gives the other Fibonacci amplitude, \(81^{-2}=26\). The unit cylinder's golden-boost value \(5/4\) is \(83\) in that same field. The Paley graph parameter \(\lambda=(p-5)/4\) reduces to \(-5/4\) at every \(p\equiv1\bmod4\). At \(p=109\) this identifies \(\lambda=26\) with the other Fibonacci amplitude. Golden clocks, trace orbit, and Paley parameters ([archive reference 4](#research-archive-4))

The dimension catalogue gives a way to track what the same integer is counting. Inside the 108-cycle, the primitive orders of the 54 odd Fourier bins are \(4,12,36,108\), with populations \(2,4,12,36\). The degree-24 master field instead has \(3\cdot2\cdot2\cdot2\) scalar factors at 109, indexed by cubic, golden, Eisenstein and Gaussian roots. The completely split degree-81 field comes from the degree-nine real 27-gon field and two cubic adjunctions. At cycle lengths 108, 109, and 110, the characteristic-109 algebras give 108 scalar bins, a single 109-layer Taylor jet, and 54 conjugate planes plus two scalars, respectively. In particular the value \(81\) in the determinant equality is a field element, while \(81\) in the degree count measures the number of independent scalar factors. Dimensional and Fourier catalogue ([archive reference 4](#research-archive-4))

## Recover the real wavefront spectrum

On the unit cylinder \(\mathbb R\times S^3\), let \(\gamma\) be the spatial separation, \(\mu\) the mass-squared shift of the conformally coupled operator, and \(t>0\). The exact radial \(S^3\) kernel is obtained by applying \(-\partial_\gamma/(2\pi\sin\gamma)\) to the Klein–Gordon kernel on the circle, with the same \(\mu\). Differentiating the circle harmonics gives the original cylinder spectrum with \(\omega_n=\sqrt{n^2+\mu}\). The periodized line kernel has image \(J_0(\sqrt{\mu(t^2-x^2)})\Theta(t-|x|)/2\) at each \(x=\gamma+2\pi j\). Before the second arrival at \(2\pi-\gamma\), the direct delta fronts cancel in the mass difference. With \(u=t^2-\gamma^2>0\) the result is

\[
G_{\mu_2}-G_{\mu_1}
=-\frac{\gamma}{4\pi\sin\gamma}
\left[
\frac{\sqrt{\mu_2}J_1(\sqrt{\mu_2u})}{\sqrt u}
-\frac{\sqrt{\mu_1}J_1(\sqrt{\mu_1u})}{\sqrt u}
\right].
\]

It vanishes on the spacelike side. The normalized response is the product of the front amplitude \(\gamma/\sin\gamma\) with a known mass-dependent Bessel factor that tends to 1 as \(u\to0^+\). A single inside/outside offset thus recovers the amplitude when the front location and the nonzero Bessel factor are calibrated on this background. [Cylinder spectral normalization](https://arxiv.org/html/1407.3907#S2) · [Retarded massive kernel](https://pmc.ncbi.nlm.nih.gov/articles/PMC5255936/)

The numerical replay also recovered the response directly from the spectrum. For \(z=1/n\) its complex mode factor is

\[
F_\mu(z,t)=\frac{\exp\!\bigl(it\mu z/(1+\sqrt{1+\mu z^2})\bigr)}
{\sqrt{1+\mu z^2}}.
\]

The imaginary part of \(e^{int}F_\mu\) gives \(n\sin(t\omega_n)/\omega_n\). Expanding the difference of the two factors through \(z^{16}\) and retaining the phases \(t+\gamma\) and \(t-\gamma\) allows each removed power \(n^{-k}\) to be summed over the whole Fourier spectrum. For each \(k\) the complex sum with \(\sin(n\gamma)\) is

\[
\frac{\operatorname{Li}_k(e^{i(t+\gamma)})-\operatorname{Li}_k(e^{i(t-\gamma)})}{2i}.
\]

The two phase contributions retain their relative sign. The residual is summed directly through a cap \(N\). On the circle \(|z|=1/4\), for the tested \(0\le\mu\le7\), \(F_\mu\) is analytic with bound \(C_\mu=e^{|t|\mu/4}/\sqrt{1-\mu/16}\). A Taylor remainder bound and the integral of \(n^{-17}\) give a bound on the remaining spectral error,

\[
\frac{(C_{\mu_1}+C_{\mu_2})4^{17}}
{2\pi^2\sin\gamma\;16N^{16}(1-4/(N+1))}.
\]

This controls omitted modes after the analytic sum. The replay used 58-digit arithmetic and propagated the bound through the same signed arm reads and absolute extrapolation weights. The bound covers analytic truncation. Numerical agreement with the independent time-domain Bessel formula checks the implementation without interval arithmetic. Fourier completion and time-domain comparison ([archive reference 5](#research-archive-5))

| Control | Three radar readings, absolute error | Four radar readings, absolute error | Four-reading spectral bound |
| --- | ---: | ---: | ---: |
| \(s=0.05,\ h=0.001\), old \(262{,}144\) modes, 3 time offsets | \(8.64\times10^{-10}\) | \(1.36\times10^{-8}\) | \(5.62\times10^{-5}\) |
| Same \(s,h\) and offsets, 108 direct modes plus analytic sum | \(1.16\times10^{-9}\) | \(1.93\times10^{-12}\) | \(7.71\times10^{-16}\) |
| \(s=0.05,\ h=0.00025\), 4 time offsets | \(1.16\times10^{-9}\) | \(1.72\times10^{-13}\) | \(1.25\times10^{-15}\) |
| Held-out \(s=0.0375,\ (\mu_1,\mu_2)=(2,7)\), 4 time offsets | \(2.06\times10^{-10}\) | \(1.81\times10^{-14}\) | \(2.65\times10^{-15}\) |

The completed 108-, 109-, and 110-mode caps agree at the precision relevant for this experiment. The analytic completion, the calibrated offsets, and the use of higher-precision arithmetic are changes from the old replay. With the same offsets as the first comparison, the exact time-domain formula also predicts the \(1.93\times10^{-12}\) error. A held-out golden boost \(\eta=\log\varphi\) and the mass pair \((2,7)\) give a four-spacing error of \(1.36\times10^{-14}\) for target \(1/4\). The one-offset Bessel calibration agrees with the ideal-clock result in every case, within \(2.45\times10^{-24}\) in the observed arithmetic. All six cases and propagated bounds ([archive reference 3](#research-archive-3)) · Fleet preflight ([archive reference 6](#research-archive-6))

## Predict what changes with spacetime dimension

Keep the unit cylinder, the same oriented tetrad, and rapidity \(2\log\varphi\). In spacetime dimension \(D\), the spatial Ricci eigenvalue is \(D-2\), so the mixed spatial reading in the boosted frame is \(A_D=5(D-2)/8\). The condition \(A_D^2\equiv1/5\bmod109\) selects \(D\equiv4\) and \(D\equiv0\bmod109\), giving amplitudes \(83\) and \(26\). This is a prediction in a specified family of reference geometries.

There is also a dimension-dependent wavefront prediction. For even \(D=2m+2\) the local retarded kernel is obtained by applying the radial operator \(\mathcal L=-\partial_\gamma/(2\pi\sin\gamma)\) exactly \(m\) times to the circle kernel. In \(x=\cos\gamma\) coordinates it follows from

\[
\partial_x\bigl(\Delta_{S^d}-(d-1)^2/4\bigr)
=\bigl(\Delta_{S^{d+2}}-(d+1)^2/4\bigr)\partial_x .
\]

The normalization of \(\mathcal L\) follows by differentiating the zonal spectral projectors. The shifted Laplacian is the spatial operator for conformal coupling on each unit cylinder. This is the retarded version of the two-dimension radial recurrence. [Spherical radial recurrence](https://www.sciencedirect.com/science/article/pii/S0022247X21008696)

Near the first arrival the \(J_0\) series has coefficient \((-1)^k\mu^k/[4^k(k!)^2]\) at \(u^k\). Calibrate a combination \(\sum_i c_i G_{\mu_i}\) with \(\sum_i c_i\mu_i^k=0\) for \(0\le k<m\) and \(\sum_i c_i\mu_i^m=1\). The input to \(\mathcal L^m\) then starts at \(u^m\Theta(u)\). Its first \(m\) derivatives produce no delta front. The discontinuity is

\[
\frac{(-1)^m}{2\,m!\,(4\pi)^m}
\left(\frac{\gamma}{\sin\gamma}\right)^m .
\]

The moment constraints are triangular in the coefficients of the delta derivatives, so cancelling all of them requires all \(m\) vanishing moments. Among linear combinations of distinct calibrated scalar species, \(m+1\) is the minimum with a nonzero jump by Vandermonde rank. One choice uses \(\mu_i=i\) and \(c_i=(-1)^{m-i}\binom mi/m!\). Before dividing by \(m!\), the surviving mass moment is exactly \(m!\). The listed moment vectors were checked over the integers and reduced modulo 109.

| Spacetime \(D\) | \(A_D\bmod109\) | Minimum species for this even-dimensional jump | Surviving unnormalized mass moment mod 109 |
| ---: | ---: | ---: | ---: |
| 4 | 83 | 2 | 1 |
| 12 | 88 | 6 | 11 |
| 24 | 41 | 12 | 19 |
| 36 | 103 | 18 | 84 |
| 54 | 87 | 27 | 81 |
| 81 | 63 |  |  |
| 108 | 39 | 54 | 43 |
| 109 | 26 |  |  |
| 110 | 13 | 55 | 33 |

The curvature formula applies to all rows. The jump construction uses even spacetime dimension. In dimension 54 with unit mass steps the mass moment is \(26!\equiv81\bmod109\). The Gaussian factorization \(109=(-3)^2+10^2\) explains its square. Gauss's congruence gives \(\binom{54}{27}\equiv-6\), and \(54!\equiv33\) is the Gaussian quarter-turn. Hence \((27!)^2\equiv33/(-6)=49\) and \((26!)^2\equiv49/27^2=21\), the selected square root of 5. The product itself chooses \(26!\equiv81\). This comparison uses the stated unit mass increments. [Gauss's binomial congruence and its lifts](https://www.impan.pl/shop/en/publication/transaction/download/product/83968)

The numerical retarded repair was tested in \(D=4\). The higher-dimensional predictions follow from the cylinder kernel and distinct calibrated masses. The original interacting finite-rank ABJM experiment still needs the matched propagator calibration and bilocals. [Original matched response requirements](ads4-abjm-null-radar-ricci.md#the-probe-ambiguity-that-survives-the-clock-repair)

## Run the shared one-shot coefficient solver

The coefficient recovery applies the existing Golden-stride spectral recovery theorem with exponent labels \(0,-2,-4,-6,-8\). Stride 18 groups labels modulo six, merging the constant with \(s^6\) and \(s^2\) with \(s^8\). The resulting rank is three. Ticks 1 and 2 give the two additional independent readings required for this five-term model. The Golden finite-aperture recovery theorem is the three-reading version of the same annihilating-polynomial argument on the real grid. [Golden-stride spectral recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-stride-spectral-recovery-theorem) · [Golden finite-aperture recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-finite-aperture-recovery-theorem)

Use the Maxwell-style design with response columns \(1,s^2,s^4,s^6,s^8\). Five golden spacings supply the fit, and three separately evaluated off-grid spacings test it. The data come from the retarded mode sum with 216 direct modes, the analytic Fourier completion, and the calibrated inside/outside Bessel factor. A separate symbolic Taylor calculation on the radar return gives

\[
D(s)=\frac54+\frac{53}{192}s^2-\frac{24299}{32256}s^4
-\frac{6829219}{5160960}s^6-\frac{525381797}{371589120}s^8+O(s^{10}).
\]

Injecting a \(+0.05s^8\) change in the oriented read through one calibrated arm shifts the recovered eighth-order coefficient by \(+0.05\) on every panel. The four-column read folds part of that signal into \(s^6\). At largest spacing \(s=0.06\), that false sixth-order shift is \(2.85\times10^{-4}\). Adding the \(s^8\) column improves the maximum held-out error on that panel from \(3.54\times10^{-12}\) to \(5.45\times10^{-15}\). At the smallest tested largest spacing \(s=0.03\), the direct fitted \(c_8=-1.41554210\) approaches the exact Taylor coefficient \(-1.41387831\). The remaining difference agrees in scale with finite-spacing leakage from orders ten and higher. The absolute coefficient-weight sum is \(3.36\times10^{15}\) there, mapping errors in the curvature contrasts to errors in \(c_8\). This is a high-precision model replay with a finite-spacing bias and a sensitivity cost. Shared Maxwell procedure ([archive reference 7](#research-archive-7)) · Source ([archive reference 8](#research-archive-8)) · Verified replay ([archive reference 9](#research-archive-9))

The existing base-109 elimination and digit-lift routines recover the five symbolic coefficients on both golden branches through \(109^4\) from ticks \(0,18,36,1,2\). The original stride-18 four-column design has rank three in the first digit. The five repaired readings give the low digits \((83,86,108,53,106)\) and predict the withheld tick-seven read on each branch. This modular check encodes the declared polynomial coefficients. The real-mode fit above separately tests how well the polynomial describes the retarded readings.

The same eliminator recovers the normalized mass weights for dimension 54 at rank 27. With 26 species the target moments are inconsistent, and the unnormalized surviving moment with all 27 species is \(81\bmod109\). The unit-step design reaches rank 109 at dimension 218. At dimension 220 the required 110th species repeats a mass label in the first digit, and the desired order-109 row equals the first-moment row since \(\mu^{109}=\mu\) over \(\mathbb F_{109}\). The shortest unit-step design still gives a real jump at dimension 220, but its unnormalized factor \(109!\) loses exactly one digit in a base-109 solve. The scalar congruence has 109 admissible coefficients modulo \(109^4\). Finite-field solver ([archive reference 10](#research-archive-10)) · Rank and digit results ([archive reference 9](#research-archive-9))

The first run indexed the mpmath solution column with a negative index and incorrectly reported zero injection shifts. The verified replay uses explicit indices and checks the injected coefficient directly. Original run ([archive reference 11](#research-archive-11)) · Verified preflight ([archive reference 12](#research-archive-12))

## Bound Ricci recovery from finite radar readings

The ordinary problem is endpoint numerical differentiation with bounded observation errors. Let \(s\) be the radar length, \(u=s^2\), \(C(u)=3(A_0+A_1-A_2-A_3)\) the raw calibrated four-arm contrast, and \(f(u)=C(u)/u\). Where the matched wavefront calibration applies and the even radar expansion is regular, \(C(0)=0\) and the target is \(C'(0)=f(0)=R_{\hat x\hat y}\). Interpolating \(f\) at positive nodes is equivalent to differentiating the interpolant of \(C\) with its known zero enforced. The factor \(1/u\) acts on the measurement errors as well as the signal. [Ordinary numerical differentiation and weighted error](https://arxiv.org/abs/1611.05001) · [Matched radar contrast](ads4-abjm-null-radar-ricci.md)

**Sharp endpoint recovery bound.** Suppose \(0<u_i\le U\) are \(p\) distinct nodes, \(f\in C^p([0,U])\) and \(\sup|f^{(p)}|\le L_p\). The raw records are \(y_i=C(u_i)+e_i\) with each \(|e_i|\le12\eta\), as follows from absolute errors up to \(\eta\) on each normalized front amplitude. Define \(w_i=\prod_{j\ne i}u_j/(u_j-u_i)\). The estimator \(\widehat R=\sum_i w_i y_i/u_i\) has the smallest worst-case absolute error of any estimator from those records in this class,

\[
E_p=\frac{L_p}{p!}\prod_i u_i+12\eta\sum_i\frac{|w_i|}{u_i}.
\]

The interpolation remainder at zero bounds the first term. Taking absolute values of the noise weights bounds the second. For equality, interpolate the nodal values \(12\eta\,\operatorname{sgn}(w_i)/u_i\) with a polynomial of degree at most \(p-1\), then add \((-1)^p L_p\prod_i(u-u_i)/p!\). The resulting function and its negative obey the derivative bound. Opposite allowed errors give both functions the same all-zero record, while their targets are \(+E_p\) and \(-E_p\). This proves the lower bound even for nonlinear estimators. The extremizers belong to the stated regularity class. The proof does not require those polynomials to be physical solutions. With individual certified bounds \(b_i\) on the raw contrast errors, the same proof replaces \(12\eta\sum_i|w_i|/u_i\) by \(\sum_i b_i|w_i|/u_i\). For zero-mean random errors with raw contrast covariance \(\Sigma\), the separate propagation formula is \(\operatorname{Var}(\widehat R)=v^\mathsf{T}\Sigma v\), \(v_i=w_i/u_i\).

**Golden bridge and base-109 inverse.** Put \(u_i=Uq^{j_i}\) with \(q=\varphi^{-2}\). The weights depend on the tick differences. For fixed ticks the error has form \(AU^p+B/U\) when \(L_p\) is uniform on the allowed interval. Its unconstrained minimum is at \(U=(B/(pA))^{1/(p+1)}\) for \(A,B>0\), so the physical resolution and available radius bound where that optimum can be used. The exact truncated polynomial uses design columns \(1,u,\ldots,u^{p-1}\). The roots \(\varphi=11,99\) give \(q=100,12\), each of order 54 in \(\mathbb F_{109}\). At a common scale that is a unit at 109, the Vandermonde determinant is a unit on both branches precisely when the ticks are distinct modulo 54. A gap of 54 loses a sample address in the first digit. The existing golden bridge mix and inverse, followed by the base-109 coefficient lift, recovered the symbolic coefficients through \(109^4\) and predicted tick 13 on both branches for every selected schedule. The real observer has the separate weighted error bound above. [Golden-stride theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-stride-spectral-recovery-theorem) · Solver and replay ([archive reference 13](#research-archive-13))

If a fixed schedule has exactly one colliding pair at gap 54 and every other pair is distinct modulo 54, the determinant has valuation exactly one. On the two algebraic lifts \(r\), \((r^{54}+1)/109\) has residues \(27,82\). Since \(q^{54}=r^{-108}\), the first nonzero difference \((q^{54}-1)/109\) has residues \(54,55\). All other differences are units. The matrix has one nonunit invariant factor, of valuation one. Adding one exact digit to the polynomial records then recovers the coefficients to the original precision. [Lifted roots and one-digit repair](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#exchange-odd-delay-recovery-theorem)

### Derivative and error bounds on the unit cylinder

At rapidity \(2\log\varphi\), the axial front angles are \(\varphi^{\pm2}s\). The transverse angle has tangent

\[
x(s)=\frac{\cos(\sqrt5s)-\cos(3s)}{\sin(3s)-(\sqrt5/3)\sin(\sqrt5s)}.
\]

After division by \(s\), the denominator has constant \(4/3\). On \(|s|=0.3\), the contribution of its \(s^2\) term has magnitude at most \(0.28\), and the higher terms are bounded above by \((\sinh(0.9)-0.9-0.9^3/6)/0.3<0.0168\). The same estimates hold inside the disk. The numerator is \(2\sin(\varphi^2s)\sin(\varphi^{-2}s)\). This gives \(|x(s)|<0.70\) on the boundary and throughout the disk. The transverse focus \(\sqrt{1+x^2}\arctan(x)/x\) is even and analytic there with magnitude below \(1.52\). The two axial factors \(\gamma/\sin\gamma\) each have magnitude below \(1.13\) by the power series of \(\sin\gamma/\gamma\). The four-arm contrast has a zero of order two in \(s\), so \(f(u)\) is analytic for \(|u|\le0.09\) and has magnitude below 200 on that circle.

The replay obtains the first 18 Taylor coefficients of \(f\) exactly as rationals. For \(\sum_{n\ge0}a_nu^n=f(u)\), Cauchy's bound gives \(|a_n|\le200/(0.09)^n\). On \(0\le u\le0.01\), the absolute derivative sum from \(n=18\) onward is bounded by its first Cauchy term divided by \(1-(0.01/0.09)\,19/(19-p)\). Adding the derivative sum of the exact 18 terms gives \(L_3<8.286\) and \(L_4<35.352\).

The CPU replay searched all three- and four-tick subsets of \(0,\ldots,8\) at radii \(s_j=0.10\,\varphi^{-j}\). It then evaluated the actual retarded cylinder spectrum at the selected and consecutive ticks using 108 direct modes plus analytic completion. The inside/outside time offset was 0.00025 and the Bessel factor used the calibrated mass shifts \((0,4)\). The table compares the best schedule across three or four readings with the consecutive four-reading schedule. The modeled noise enters the worst-case calculation. The spectrum replay contains only finite-spacing error and spectral truncation here.

| Allowed error per normalized arm \(\eta\) | Best ticks | Worst-case error | Consecutive four-tick bound | Observed error from \(5/4\) |
| --- | --- | ---: | ---: | ---: |
| \(10^{-12}\) | \(0,1,2,3\) | \(5.342\times10^{-8}\) | \(5.342\times10^{-8}\) | \(4.448\times10^{-11}\) |
| \(10^{-14}\) | \(0,1,2,3\) | \(5.795\times10^{-10}\) | \(5.795\times10^{-10}\) | \(4.448\times10^{-11}\) |
| \(10^{-16}\) | \(1,2,3,4\) | \(1.495\times10^{-11}\) | \(5.108\times10^{-11}\) | \(9.393\times10^{-13}\) |
| \(10^{-18}\) | \(2,3,4,5\) | \(3.866\times10^{-13}\) | \(4.580\times10^{-11}\) | \(1.993\times10^{-14}\) |

For the two shifted four-tick schedules the propagated spectral remainders are \(4.32\times10^{-17}\) and \(1.83\times10^{-16}\), respectively. The numerical replay used 60-digit arithmetic. The analytic estimates cover truncation and finite spacing on the reference cylinder. All schedules, both lifts, and spectral replays ([archive reference 14](#research-archive-14)) · Fleet preflight ([archive reference 15](#research-archive-15))

### Apply the bound to the compact comparison

The smaller two-depth compact benchmark has magnitude about \(1.43\times10^{-10}|\lambda|\) at source amplitude \(0.08\) in the frozen normalization. Borrowing the cylinder derivative bound as an instrument-budget example at \(|\lambda|=1\), consecutive four ticks \(0,1,2,3\) would require per-arm errors below \(1.82\times10^{-15}\) if radar error alone spent the entire benchmark. Its minimum radius is \(0.0236L\). The shifted choices above require \(0.0146L\) or \(0.00902L\). These are reference budgets. The rank-two experiment needs an actual finite-resolution ABJM response, its own regularity or window-error bound, and the metric and detector subtraction in the same normalization. Compact benchmark ([archive reference 16](#research-archive-16)) · [Resolution diagnostic](ads4-abjm-null-radar-ricci.md#the-probe-ambiguity-that-survives-the-clock-repair)

There is a separate calibration inverse. For three species with a common canonical wave operator, assume the two probe differences relative to species zero are \(a_i+b_i F\) for a single shared variable potential \(F\) and known coefficients \(a_i,b_i\). Writing \(y_i=-8\pi(G_i-G_0)\) for the signed jump gives \(y_i=a_i U+b_i B\), where \(U=\Delta^{1/2}\) and \(B=U\int_0^1 F(\gamma(t))dt\). With \(\delta=a_1b_2-a_2b_1\ne0\), the inverse is \(\widehat U=(b_2y_1-b_1y_2)/\delta\). Absolute jump errors \(\xi_1,\xi_2\) give a bound \((|b_2|\xi_1+|b_1|\xi_2)/|\delta|\) for each resulting arm. This is the gain to carry into the endpoint formula. If \(b_i\) is proportional to \(a_i\) for every available species, the wavefront measures only their combined column. A residual front error proportional to \(s^2\) can then shift \(C'(0)\) exactly, as in the flat variable-potential example. Another spacing or another precision digit leaves this ambiguity intact. The interacting retarded scalar bilocals and a calibrated independent probe or operator prescription are the physical inputs needed to resolve it. [Variable-potential control and the required interacting response](ads4-abjm-null-radar-ricci.md#the-probe-ambiguity-that-survives-the-clock-repair)

In the two-derivative round-sphere model the dimension-two, dimension-three, and dimension-four pseudoscalars give an explicit instance with determinant \(-36\) in dimensionless jump units. The first two alone cancel the linear radius nuisance, so \(\xi_1/2\) enters the endpoint bound for that pair before adding the quadratic calibration residual. [Derivation and exact two-moment limit](ads4-abjm-null-radar-ricci.md#calibrate-a-varying-internal-sphere-radius)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/ads4-golden-radar-109-forecast.md`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2026-11-22/mills-mask/golden_bridge_solver.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-fourier-completion/job-9d9b4c5286f4/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/golden_radar_fourier_completion.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-fourier-completion/job-9d9b4c5286f4/preflight.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/compact-curvature-phase-and-material-closure.md#use-the-same-one-shot-solver-as-maxwell`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/golden_radar_one_shot.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-one-shot/job-56d086a4e22e/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2026-11-25/observer-tower/grad109_core.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-one-shot/job-20540185d3db/report.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-one-shot/job-56d086a4e22e/preflight.json`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/golden_radar_minimax.py`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-minimax/job-58502e492e81/report.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/golden-radar-minimax/job-58502e492e81/preflight.json`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/ads4-abjm-two-depth-ricci.md`
