# Separated four-point contributions in the repaired ABJM load

The repaired rank-two ABJM detector now has numerical results on the two original compact preparations for the connected free factor, exact pair terms, the interacting stress and known dimension-six conformal families, and the dimension-eight spin-six semishorts. These conformal projections use all six loaded orderings and replace the corresponding Wick projections in the pair baseline. A three-depth contrast cancels two effective detector terms on the original apertures. An independent third term still shifts the contrast. The complementary interacting contour, the metric variations of the detector and the matched relational Weyl operator remain required. [Repaired load and its spectrum](abjm-stable-pole-and-lapse.md) · [Original source-and-load solve](abjm-original-compact-one-shot.md)

## The part of the full observable calculated here

Work at \(U(2)_1\times U(2)_{-1}\). Keep the repaired oscillator, its stress vertex, the smooth energy filter \(r\), the original two Euclidean compact sources and the original twelve read configurations. Use the boundary stress filter of the original leading Weyl calibration with its symmetric spacelike continuation. The oscillator carries the normalized stress-mode vertex \(gQ\,r(H)\mathcal Q^W_y r(H)\). A scalar component of the original source couples to the signed \(T_{xy}\) stress. This calculation varies the prepared state and its time propagation at fixed bare vertices. In a full metric variation the vertices and the energy regulator also vary, and the read becomes a renormalized relational operator.

The free and interacting factors have respectively \(3/7\) and \(4/7\) of the total \(C_T\). Connected conformal four-point functions are additive between these factors. On a connected contraction that stays within one factor, \(r(H)\) sees the energy of that factor. Products of two-point functions can contain excitations in both factors at the same time. At a filtered vertex those products instead carry \(r(E_1+E_2)\) on an overlapping interval. This is why simply adding both factors' variances or replacing every pair by an independently filtered Gaussian bath misses a term. [Exact finite-rank normalization and factorization](https://arxiv.org/html/2412.14094) · Original free-factor stress observables ([archive reference 1](#research-archive-1))

## Carry all six contour placements

Let \(S\) be the compact source insertion at time \(-a\) and \(W\) the later stress insert. At order \(g^2\), the two identical bath vertices \(O\) give six placements of ordered \(O,O\) relative to \(S,W\). On each placement insert the positive CFT energies \(E_j\) across the three cuts of the ordered four-point function. The oscillator propagator adds \(\Omega\) to each cut between the two \(O\)'s and gives an overall \(1/(2\Omega)\). A bath vertex carries one \(r(E_j)\) on either side. A cut lying outside the source–read interval gives a denominator \(1/K_j\), with \(K_j=E_j+\Omega\) between bath vertices and \(K_j=E_j\) elsewhere.

For the cuts between \(S,W\), the sum of the Euclidean interval lengths is \(a\). The ordered convolution of one, two, or three exponentials is the corresponding signed divided difference of \(\exp(-aK)\). For example, two intervals give \((e^{-aK_1}-e^{-aK_2})/(K_2-K_1)\). Continue to \(a+it\) and average over the original Euclidean source envelope. Apply the detector's Gaussian time aperture and frequency-dependent radial filter at the energies of the complete divided difference, including the oscillator in the cuts that carry it. Filtering solely at the energy transfer of the bare central stress vertex would give a different loaded observable. The independent two-point check, using the same source and read transform, reproduces the twelve archived empty-AdS coefficients within \(1.27\times10^{-9}\) absolute. Original bare means ([archive reference 2](#research-archive-2))

The translated load contributes the Fourier transform of the original transverse anchor profile evaluated at the pair of signed external momenta summed together. The connected run uses that transform. A separate centered-anchor control shows why fixing the load at the origin would change the numerical comparison. The original Gaussian transverse window and the depth bumps are applied to the read itself. Distributed-anchor connected calculation ([archive reference 3](#research-archive-3)) · Centered control ([archive reference 4](#research-archive-4))

## Separate the exact four-point pieces

For a free scalar, the connected Wightman contraction of four quadratic operators has three undirected four-cycles. For a Dirac field it has six directed cycles. Each directed cycle carries the sign \((-1)^{m+1}\) where \(m\) counts filled negative-energy edges. An independent finite Fock-space check verifies the signs and normalization of the directed cycle sum after subtracting the three products of two-point functions.

At the middle cut of each interacting ordering insert the orthogonal projector onto the stress-tensor conformal family. At timelike total momentum, its rest-frame Gram matrix on the two stress polarizations is
\[
G_\sigma(\omega,k)=\frac{\pi C_T}{48}(\omega^2-k^2)^{3/2}.
\]
The numerator contains two separated stress three-point functions, one on each side. The exact supersymmetric three-point normalization makes the result proportional to the selected factor's \(C_T\). Using the free multiplet to represent each known three-point structure therefore gives the **interacting stress-family projection**, with the overall ratio \(C_{T,\mathrm{int}}/C_{T,\mathrm{free}}=4/3\). It leaves every other interacting intermediate family unevaluated. The independent free spectral Gram check agrees with the analytic two-polarization Gram to \(6.1\times10^{-16}\) relative. [Superconformal normalization](https://arxiv.org/abs/1605.08208) · Interacting cut and Gram check ([archive reference 5](#research-archive-5))

For the pair terms, let \(f_\mathrm{tot}\) be the product of filter factors using the total energy on each cut. Let \(f_\mathrm{pair}\) be the product for the independent pairs. The two cross pairings with independently filtered \(S,O\) and \(W,O\) define the ordinary quadratic bath term. The additional terms are proportional to \(f_\mathrm{tot}-f_\mathrm{pair}\). In the \(S,W\) times \(O,O\) pairing this difference also performs the vacuum normalization subtraction. It is identically zero when the intervals are disjoint, removing the unrelated infinite vacuum-time integral. This calculation uses the exact total finite-rank two-point function and both stress polarizations. Pairings and total-energy correction ([archive reference 6](#research-archive-6))

The connected and paired jobs both finished their planned resolution checks at bridge-energy cutoff 22. Each timed out in the final, redundant calculation at cutoff 30. A connected high-energy loop line can only run directly between \(S,W\). Above 22 every cut between the external insertions contains that line. No bath vertex can lie in the interval because its adjacent cut would violate \(r(E\ge10)=0\). Therefore the remaining transfer is a single exponential. Its source and time aperture bound is \(\exp(-2.8E-0.0882E^2)\). A scalar vertex bound \((e_1+e_2)^2/\sqrt{e_1e_2}\) for the shear and \(2(e_1+e_2)^3\exp(14s)/\sqrt{e_1e_2}\) for \(O\) also bounds the fermion. The phase-space measure cancels the inverse energy of each line. The exterior time denominators integrate over the three capped energies with bound
\[
\max(10^3/\Omega^2,200\log2/\Omega).
\]
With the maximum radial factor \(z_{\max}^3 \exp(z_{\max}^2/(2\sigma_x^2))\) and the original total source gain at most \(1.65\), the tail of the physical connected mean is below \(2.1\times10^{-26}\). For the paired term only the separate \(S,W\) timelike line can exceed the cap. All its intermediate energies are larger than its momentum, so the first and second radial derivatives are bounded by \(K z^2\) and \(z^2+K^2z^4/3\) after removing \(z^3\). The analogous bound is below \(7.4\times10^{-30}\). The principal numerical uncertainty is the spread in the many-dimensional integrals at fixed cutoff.

## Golden bridge on the computed spacelike term

Use a smooth selector \(\exp[-(0.25/\alpha)^4]\) on the spacelike spectral part, \(\alpha=\sqrt{k^2-\omega^2}>0\), so that the selected terms have no discontinuous split at the light cone. On the loaded stress filter track the decaying and growing pieces of \(\cosh(\alpha z)\) separately. The remainder retains the timelike term and the unselected spacelike term.

For each selected mode divide out the \(z^3\) reference factor before applying the depth shift \(L=2\log\varphi/\alpha\). This gives the two multipliers \(\varphi^{-2},\varphi^2\), and leaves the original aperture weight in the zero-step reading. The original aperture integral and two shifted spectral readouts then satisfy \(R_2=3R_1-R_0\). The calibrated mode-dependent shifts are a test of the radial continuation, not an additional common physical depth for the whole momentum superposition.

The existing golden ring gives the two eigenvalues 100 and 12 in base 109 and lifts both to seven digits. The shared eliminator finds the two branch coefficients and predicts the third independently quantized reading. The real solve also agrees with direct accumulation of the two branches. The original 32-reading source-and-load receiver separately recovers the calculated \(g^2\epsilon\) coefficient in the corresponding known sector. The interacting unknown remains absent from the native input. [Original one-shot weights](abjm-original-compact-one-shot.md) · Existing golden bridge and radial transfer ([archive reference 7](#research-archive-7))

## What the original apertures measure in these sectors

The table gives the change per unit positive compact source at benchmark load \(0.003\), in units of \(10^{-6}\). Each entry uses the same leading, fixed boundary Weyl filter. It is a contribution to the signed mean. The table does not include a nonlinear metric or a material clock covariance.

| Source, depth, time | Free connected | Interacting stress family | Independently filtered cross pairs | Extra total-energy overlap |
| --- | ---: | ---: | ---: | ---: |
| Compact pulse, 0.40, 0 | −1.87 | −0.76 | −0.73 | +62.96 |
| Signed pair, 0.40, 0 | −1.73 | −0.76 | −1.04 | +52.40 |
| Compact pulse, 0.65, 0 | −13.87 | −2.72 | −9.03 | +233.82 |
| Signed pair, 0.65, 0 | −12.09 | −3.07 | −12.88 | +191.87 |
| Compact pulse, 0.95, 0 | −179.44 | −16.36 | −155.99 | +585.70 |
| Signed pair, 0.95, 0 | −149.74 | −24.10 | −220.41 | +469.44 |
| Compact pulse, 0.95, 0.60 | −106.45 | +6.15 | +69.98 | +408.80 |
| Signed pair, 0.95, 0.60 | −81.19 | −1.45 | +117.45 | +314.14 |

The \(2^{18}\)-point interacting refinement gives scramble standard errors of \(0.11\) and \(0.09\) in these units at depth 0.40 and time zero, and \(15.41\) and \(10.28\) at depth 0.95. The latter two values also move between the final grids, so their magnitudes are provisional. The deepest late-time interacting rows have unresolved signs. The free connected estimates at depth 0.95 and time zero have scramble standard errors \(22.70\) and \(17.24\). The paired and overlap terms have much smaller sampling variation. Refined interacting rows and all twelve apertures ([archive reference 8](#research-archive-8))

At depth 0.95 and time zero for the compact pulse, the free connected term consists of \(-6.90,-0.45,-172.09\) in the same units when grouped into remainder, decaying spacelike, and growing spacelike pieces. The growing piece therefore supplies most of the calculated free connected signal in that boundary prescription. The independently filtered cross pairs also have a growing component. The separate \(S,W\) pair in the total-energy overlap is timelike and dominates that correction. The golden holdout and real split agree with direct accumulation to floating-point precision. The modular holdout is within two quantized input units on the saved runs. These results diagnose the chosen symmetric spacelike continuation. The physical exterior curvature of a localized source must obey the retarded radial condition with its own material source. Its other terms could change the observed total. Free Wick components ([archive reference 3](#research-archive-3)) · Exact pair components ([archive reference 6](#research-archive-6))

## Apply the golden stencil to sourced Weyl itself

For the original odd spacelike mode set \(R=C_{\hat z\hat x\hat z\hat y}/z^3\), \(Y=Z'/z\), and \(j=pJ^t-\omega J^x\), with the notation of the conserved-current equation. The linear Weyl tensor including its trace subtraction gives
\[
R=\frac{\omega}{2\alpha^2}Y'
 +\frac{8\pi G_4\omega}{\alpha^2}zj
 -\frac{8\pi iG_4p}{\alpha^2}J^z-4\pi G_4zJ^x .
\]
The radial equation gives \(Y''-\alpha^2Y=-16\pi G_4(2j+zj')\). Differentiating once, the \(zj''\) terms cancel between the propagated term and the local trace term. Put \(\Delta_\varphi f=f(z-L)-3f(z)+f(z+L)\) and \(K_z(r)=\sinh(\alpha[L-|r-z|])/\alpha\) for \(|r-z|<L\) and zero outside. The direct golden residual of the physical Weyl read is therefore
\[
\Delta_\varphi R
=-\frac{8\pi G_4\omega}{\alpha^2}
  \int K_z(r)\,[j'(r)+\alpha^2rj(r)]\,dr
-\frac{8\pi iG_4p}{\alpha^2}\Delta_\varphi J^z
-4\pi G_4\Delta_\varphi(zJ^x).
\]
This also holds for smooth apertures applied to all three reads, with weak derivatives for distributional stresses. The term with \(j'\) can be put on the window by integration by parts. A nonzero residual through matter is a material-source moment. It is not evidence for an extra homogeneous gravitational mode. Outside all three source windows the exact golden recurrence returns.

In the conserved two-shell geometry with radial current, the source formula agrees with the independently integrated Weyl tensor at five stencil centers to \(3.4\times10^{-14}\) absolute. At center \(0.34\) the residual is \(-0.4033582\), including a local \(zJ^x\) contribution of \(-0.4744586\). At center \(0.49\), the radial-current term alone is \(+0.0183656\). A read using the propagated scalar combination alone misses both local channels. The same calculation uses the golden ring and the base-109 solve to predict the quantized third read after adding the source terms. Sourced Weyl stencil calculation ([archive reference 9](#research-archive-9)) · Direct tensor comparison and base-109 output ([archive reference 10](#research-archive-10))

At mixed order in the metric and load, this stencil applies to the linear Weyl response of the mixed metric perturbation, with the full effective conserved current from the mixed Einstein equation. The explicit quadratic Weyl and transported-frame contributions must then be added using the same regulator. Neither a boundary stress spectrum nor the static lapse marginal fixes those bulk source and frame operators. The remaining CFT input is the interacting four-point contribution from outside the stress conformal family with this same contour and regulator. Mixed Einstein source and transported golden read ([archive reference 11](#research-archive-11))

The next calculation evaluates the local quadratic Weyl term in the classical boundary-normal frame on all twelve apertures. It also removes the interacting \((B,2)\) exchange exactly and fixes the \((B,+)\) block normalization relative to the free reference. The stress-component projection of \((B,+)\) and the other interacting exchanges still enter the loaded boundary read. Mixed Weyl derivation and protected ABJM values ([archive reference 12](#research-archive-12))

## Carry the dimension-six families through the loaded contour

For each of the six placements of \(S,O,O,W\), project the middle cut onto the scalar, spin-two or spin-four family at dimension six. Each projection has two timelike constituent stress momenta on each side of the cut. Use the signed laboratory shear and force insertions on those four legs and let \(V_{L,m},V_{R,m}\) be the contractions with the corresponding spin tensor in the middle rest frame. After resolving the helicities, the central spectral numerator is \(\sum_m V_{L,m}\overline{V_{R,m}}/\rho_m\), with \(\rho_m\) the unit-family density. The middle mass dependence after including both pair contractions and the inverse norm is \((E^2-|\mathbf k|^2)^{9/2}\). The original translated anchor, cut-energy filters, oscillator denominators and time-dependent radial transfer act on this full expression. The lab-frame shear and force contractions agree with the reused independent polarization formulas within \(7.6\times10^{-15}\) relative on the tested boosts. [Protected scalar cut](abjm-finite-rank-cubic-theorem.md#protected-scalar-projection-lemma) · [Spin-two cut](abjm-matched-metric-path.md#resolve-the-dimension-six-semishort-spin-two-cut) · [Spin-four cut](abjm-semishort-spin4.md)

The pair baseline contains the interacting Wick function \(D_i\). Since each evaluated dimension-six projection belongs to the full interacting function \(G_i\), its contribution to the connected correction is \(\Pi(G_i-D_i)\). Write \(\Pi G_i=q_s K_s\) for the known projection and \(\Pi D_i=q_s^{\rm Wick}K_s\) in the same unit kernel. The Wick coefficient in free stress units is \(2(C_i/C_f)^2\) times the ratio of the chosen norming density to the unweighted two-stress convolution. The factor of two comes from exchanging the two identical stress fields. The convolution is five times the unit scalar density and equals the norming density for spins two and four. Thus \(q_{0}^{\rm Wick}=32/45\) and \(q_{2}^{\rm Wick}=q_{4}^{\rm Wick}=32/9\). For spin two, remove the factor \(3/7\) included in the archived unloaded transfer weight before applying the loaded external-vertex normalizations. Scalar density check ([archive reference 13](#research-archive-13)) · Vector of helicity densities ([archive reference 14](#research-archive-14)) · [Independent spin-four Wick bound](abjm-semishort-spin4.md#match-the-unloaded-weight-four-background-and-semishort-record)

The results below are per unit source at load \(0.003\), in units of \(10^{-6}\). Each dimension-six column reports \((q_s-q_s^{\rm Wick})K_s\). The sum adds these columns to the free, stress-family and pair terms above. The benchmark functional still uses the fixed linear boundary Weyl filter.

| Source, depth, time | Protected scalar excess | Spin-two excess | Spin-four excess | Sum of computed terms |
| --- | ---: | ---: | ---: | ---: |
| Compact pulse, 0.40, 0 | +0.023 | +0.050 | +0.421 | +60.10 |
| Signed pair, 0.40, 0 | +0.021 | +0.040 | +0.335 | +49.27 |
| Compact pulse, 0.65, 0 | +0.062 | +0.197 | +1.856 | +210.31 |
| Signed pair, 0.65, 0 | +0.063 | +0.157 | +1.464 | +165.51 |
| Compact pulse, 0.95, 0 | +0.206 | +0.492 | +7.027 | +241.64 |
| Signed pair, 0.95, 0 | +0.225 | +0.389 | +5.472 | +81.28 |
| Compact pulse, 0.95, 0.60 | +0.068 | +0.348 | +5.180 | +384.08 |
| Signed pair, 0.95, 0.60 | +0.096 | +0.264 | +3.910 | +353.22 |

At depth 0.95 and time zero the compact source gives a net dimension-six correction of \(+7.73\) in these units, with scramble standard error \(0.47\) at the midpoint of the published OPE intervals. Increasing the sample from \(2^{16}\) to \(2^{18}\) moves it by \(0.23\). The scalar column alone has an unresolved sign at this aperture. The older free and stress-family terms have significantly larger sampling errors. The original base-109 mixed stencil recovers each new projected coefficient, and the independent third golden radial reading agrees within two quantized input units across all three projections. All twelve aperture sums and Wick replacements ([archive reference 15](#research-archive-15)) · Six orderings, scrambles and radix holdouts ([archive reference 16](#research-archive-16))

The remaining interacting term is the complementary connected contour, with the same Wick subtraction on its own spectral subspace. Independent metric and detector matching is required even given that entire term. Finite marked-clock readout terms can preserve the original pole and change the mixed coefficient on these same preparations. [Detector non-identifiability and matching test](abjm-original-compact-one-shot.md#the-pole-calibration-leaves-a-finite-detector-ambiguity)

## Carry spin six through all six loaded orderings

Replace the central pair vertex by the Lorentz-traceless rank-six harmonics contracted with the two stresses and the relative derivative tensor \(p_1p_1-\frac{12}{5}p_1p_2+p_2p_2\). The one-Wick density scales as \(E^{13}\) at rest, so the extra \(E^2\) on each derivative vertex cancels the two square-root norm factors relative to the undifferentiated contour. The outer spectral measure remains \((E\,\mathrm{ratio})^9\) in the boosted integration. All 13 one-Wick helicity norms converge on three quadratures. The \(|m|=3\) value reproduces the earlier rest normalization to floating-point precision. Both legs in each pair can carry the original regulated force or shear. This gives six placements and twelve source–depth–time outputs. [Spin-six normalization and rest control](abjm-spin6-and-long-spectrum.md#resolve-the-continuous-spin-six-gap) · Six-ordering implementation ([archive reference 17](#research-archive-17))

In the one-Wick contour convention, the interacting coefficient is \(2q_6\) and the isolated interacting Wick coefficient is \(32/9\). Thus the connected addition to the existing boundary sum is \((2q_6-32/9)K_{6,\mathrm{one\ Wick}}\). The conversion from the rest result is important because the old pair baseline already includes the interacting Wick term. The cut and the Wick replacement use the same kernel at each placement. [Earlier Wick normalization](#carry-the-dimension-six-families-through-the-loaded-contour) · [Exact \(q_6\) transfer](abjm-spin6-and-long-spectrum.md#transfer-the-three-spin-six-semishorts)

At load \(0.003\), the time-zero compact source has the following shifts per unit source. The last column is the previous fixed-filter sum plus this shift.

| Depth | Spin-six connected shift | Fixed-filter partial sum |
| --- | ---: | ---: |
| 0.40 | \((7.35\pm0.63)\times10^{-8}\) | \(6.01691\times10^{-5}\) |
| 0.65 | \((2.47\pm0.27)\times10^{-7}\) | \(2.10557\times10^{-4}\) |
| 0.95 | \((3.26\pm1.31)\times10^{-7}\) | \(2.41965\times10^{-4}\) |

These are means and scramble standard errors on the \(2^{18}\) panel at the midpoint of the numerical OPE intervals. At the deepest aperture the central estimate moved from \(9.01\times10^{-7}\) at \(2^{16}\) to \(3.26\times10^{-7}\) at \(2^{18}\). The table records the fine-grid trend with that grid dependence still visible. On the coarser matched cutoff replay, raising the bridge cutoff from 22 to 30 leaves the outputs unchanged to displayed precision. The golden mixed solver reproduces the third radial read within two quantized input units on the fine panel. The raw archives retain every placement and scramble. Coarse cutoff replay ([archive reference 18](#research-archive-18)) · Refined mrun contour ([archive reference 19](#research-archive-19)) · Twelve updated fixed-filter rows ([archive reference 20](#research-archive-20))

## Cancel the two detector terms on the original depths

At each source and time, let \(T\in\mathbb R^{3\times2}\) have columns equal to the original detector templates \(P(X)\) and \(XP(X)\), evaluated on depths \(0.40,0.65,0.95\). Here \(X=(\omega/\Omega)^2\) and \(P(X)\) vanishes with the declared multiplicities at the static, real resonance and complex pole points. Take the cross product of the two columns and scale its largest-magnitude component to one. This gives a weight \(w\) satisfying \(w^\top T=0\) on each triple. If the depth reads have the form \(r=f+T\kappa+e\), then \(w^\top r=w^\top f+w^\top e\) for every value of the two effective detector coefficients \(\kappa\). For worst-case absolute read error \(\eta\), the propagated error is at most \(\eta\|w\|_1\). Independent equal-variance errors have gain \(\|w\|_2\).

For the compact source at time zero the weights are \((-0.8515341,1,-0.3672496)\), with independent-noise gain 1.364 and worst-case gain 2.219. The coefficients annihilate the archived decimal template values as exact rationals. Using the previous aperture quadrature gives leakage below \(4.5\times10^{-14}\) per unit template across the four source–time triples. The ordinary golden inverse reproduces the direct weighted read on all four. The base-109 solver lifts each constraint through four digits and reproduces an injected contrast on both golden branches. The known fixed-filter compact time-zero combination is \(0.02348661\) per unit source and load after the spin-six correction. It is a projection of the calculated pieces of the response. Detector-null solver ([archive reference 21](#research-archive-21)) · Four contrasts and archived templates ([archive reference 20](#research-archive-20))

The next pole-invisible direction \(X^2P(X)\) is a separate control on the same apertures. Its compact time-zero contrast is \(6.19528\times10^{-7}\) per unit coefficient from the original vacuum transfer. Two aperture quadratures differ by \(1.45\times10^{-13}\) absolute on that contrast. Thus the three-depth statistic cancels the declared two-term ambiguity and retains sensitivity to other finite readout terms. The covariant defect metric variations and the finite matching of the dressed detector remain independent inputs for the nonlinear curvature coefficient. Metric variations of the regulated defect ([archive reference 22](#research-archive-22)) · Third-template control ([archive reference 20](#research-archive-20))

Four of the original depth–time apertures also support a contrast that cancels all three computed templates. Frozen weights chosen on one grid predict the cancellation on an independent quadrature. An \(X^3P(X)\) control produces a nonzero holdout, so the four-aperture read has a precisely stated three-term scope. [Four-aperture calculation and base-109 stride choice](abjm-109-dimensional-forecast.md#three-detector-coefficients-need-four-readings-for-a-holdout)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/abjm-sourced-variance-and-dressed-detector.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/finite-depth-weyl/job-f05e59d6c6ed/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-connected-distributed-anchor/job-b3b5e18e897c/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-connected-wick/job-efe7d1fbf968/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-interacting-stress-cut/job-c5c607908ab0/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-pair-overlap/job-868f7c42d4cb/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/ads4-abjm-golden-bridge-audit.md`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/abjm-interacting-cut-refinement/job-58bf1d3493e0/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/ads_golden_weyl_source_stencil.py`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/ads-golden-weyl-source-stencil.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/ads4-odd-source-and-golden-read.md`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/ads4-mixed-weyl-and-protected-abjm.md`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_bplus.py`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/abjm_semishort_spin2_contour.py`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-known-sum.json`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-protected-contour/job-f28c0773cc0a/report.json`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/abjm_loaded_spin_six.py`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-spin-six.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-spin-six-fine.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/abjm-loaded-detector-null.json`
- <a id="research-archive-21"></a>Archive reference 21 · `research/papers/mathematics-of-hidden-information/code/abjm_loaded_detector_null.py`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/abjm-loaded-impurity-renormalization.md#the-conserved-load-on-the-boundary`
