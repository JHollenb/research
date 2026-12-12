# Geometric energy saturation in a sharp circular BTZ continuum

A finite-coupling completion of the known sharp circular BTZ form can preserve the geometric upper bound on boundary energy, have an isolated interacting vacuum, and carry the original receiver through removal of every mode and occupation cutoff. It reproduces the entire renormalized first derivative and transfers between the original pair states. The construction below uses the geometric boundary saturation and a positive weight in total free energy for the interior form. Two choices of its interior normalization satisfy these conditions and produce distinct receiver values. Matching the original ordered radial constraint at finite coupling would require additional input. Sharp first-order gravity ([archive reference 1](#research-archive-1)) · Scalar calibration obstruction ([archive reference 2](#research-archive-2))

## Use the exact boundary scale and keep the interior phase

Let \(H_0=d\Gamma(\omega)\) be the free Hamiltonian on the massless Dirichlet annulus with tortoise coordinate \(y\in[a,b]\) and \(w(y)=\sinh^2 y\). Use the archive's free-vacuum reference and harmonic subtraction. The sharp first-order form splits as
\[
V=-\frac{w(b)}{2\pi}H_0^2+V_{\rm int},\qquad
V_{\rm int}=\frac1{2\pi}\int_a^b w'(y)[E(y)^2]_{\rm ren}\,dy .
\]
The cumulative energy \(E(y)\) records the relative phase between radial modes. The diagonal boundary term cannot connect the two original distinct pair states. The interior form gives \(\beta=\langle14|V_{\rm int}|23\rangle\simeq-2.7595366713\) in the native units, with no adjustment of a receiver coefficient. Geometry and the cumulative energy ([archive reference 3](#research-archive-3)) · Independent sharp receiver integral ([archive reference 4](#research-archive-4))

The exact regulated geometric Hamiltonian is \(C_\kappa I-(\pi/\kappa)F_\sigma\), where \(C_\kappa=\pi/(\kappa w(b))\) and \(F_\sigma\) is the positive radial integral of \(TT^\dagger\), including its positive inner-wall weight. Thus \(C_\kappa\) is an upper bound for that geometric part in the original energy origin. The finite-width free-dispersion correction is a separate operator. To impose the same cap in a sharp completion, define
\[
r_\kappa=C_\kappa^{-1}=\kappa w(b)/\pi,\qquad
f_\kappa(x)=\frac{1-e^{-r_\kappa x}}{r_\kappa}.
\]
This gives the exact exponential saturation for a constant radial weight and commuting density. For the varying-weight sharp operator it is a choice of completion. Its linear correction in \(\kappa\) is precisely the known boundary term. [Exact positive Gram formula](btz-continuum-with-finite-aperture.md#construct-the-radial-transfer-on-all-particle-sectors)

## Construct the bounded sharp Hamiltonian

On the number basis with free energies \(E_m,E_n\), define the matrix
\[
(W_\tau)_{mn}=e^{-\tau(E_m+E_n)}(V_{\rm int})_{mn} .
\]
This defines the energy sandwich without assuming that \(V_{\rm int}\Omega\) is a Fock vector. To bound it uniformly under cutoff removal, one may use the polynomial form bound for the sharp interior interaction. In particular its number-basis entries are bounded by \(C(1+E_m+E_n)^p\) for a finite \(p\), uniformly in the vacuum- and harmonic-subtracted mode regulators. The uniform bound follows from \(|P_{ij}|+|D_{ij}|\le C\sqrt{ij}\) for the cumulative mode blocks. For the single contractions, split the virtual sum at \(n>C_0(1+i+j)\), use the Wronskian and the integrated gradient overlap, and subtract the explicit \(1/n\) term. The integrated remainder is \(O((1+i+j)^q n^{-2})\). The low part is polynomial in the external labels by the same cumulative-block estimate. These bounds and convergence of each fixed entry persist with real mode multipliers \(0\le g_n\le1\) converging to one, if the harmonic sum carries the matching \(g_n^2\) factors. Uniform form bound for hard and smooth regulators ([archive reference 5](#research-archive-5))

Since \(\omega_j\ge c j\), the Fock partition sum satisfies
\[
\log Z(\tau)=\sum_{\ell,j\ge1}\ell^{-1}e^{-\tau\ell\omega_j}
\le\frac{\pi^2}{6c\tau}.
\]
Absorbing the polynomial with half of the exponential gives \(\|W_\tau\|_{\rm HS}\le C'\tau^{-p} Z(\tau)\) for \(0<\tau\le1\). The same summable majorant applied to the squared matrix entries gives Hilbert–Schmidt convergence at each fixed \(\tau\) under the matched mode regulators and arbitrary exhausting occupation projections of the corrected form. The occupation projection is applied after computing the Wick contractions.

Use the archive's dimensionless coupling, and for \(\kappa>0\) and \(d\ge4\) set
\[
\tau_\kappa=\frac1{\omega_1\sqrt{1+\ln(1+1/\kappa)}},\qquad
\alpha_d(\kappa)=\frac{\kappa}{1+d\kappa\|W_{\tau_\kappa}\|_{\rm HS}/\omega_1},
\qquad K_\kappa=\alpha_d W_{\tau_\kappa},\qquad
H_\kappa^{(d)}=f_\kappa(H_0+K_\kappa).
\]
At zero coupling use \(H_0\). This weight is strictly positive at every finite free energy and retains all modes and all occupations. The precursor \(A_\kappa=H_0+K_\kappa\) is self-adjoint on \(D(H_0)\), with compact resolvent. Since \(\|K_\kappa\|\le\omega_1/d\), its simple ground eigenvalue lies below the rest of its spectrum by at least \(\omega_1-2\omega_1/d\) by the min–max principle. The strictly increasing \(f_\kappa\) preserves that ground vector and its isolation. The spectrum of \(H_\kappa^{(d)}\) lies in \([f_\kappa(-\omega_1/d),C_\kappa]\). Its high spectral values accumulate at the geometric cap.

At positive fixed coupling the weighted perturbations converge in norm. Extend the precursors by \(H_0\) on spectator modes. Duhamel's formula for \(e^{-r_\kappa A_\kappa}\), using the uniform lower bound, gives norm convergence of the saturated Hamiltonians. This implies compact-time norm convergence of their real-time propagators. Ground projections and the common positive-overlap plane rotations converge by the precursor gap. The port spectral measures retain total weight \(I\) because the uniform upper and lower bounds put all their support in a fixed compact interval at each \(\kappa\). Applying the original flagged-channel formula gives convergence in diamond norm on compact time intervals. [Original flagged port and norm bound](btz-continuum-with-finite-aperture.md#obtain-the-vacuum-and-the-entire-flagged-receiver)

## Recover the sharp coupling derivative in the moving vacuum

The partition bound gives \(\ln(1+\|W_{\tau_\kappa}\|_{\rm HS})=O(\sqrt{\ln(1/\kappa)}+\ln\ln(1/\kappa))\) as \(\kappa\downarrow0\). Thus \(\alpha_d/\kappa\to1\) and \(\|K_\kappa\|^2=o(\kappa)\). For fixed occupation states the heat Duhamel formula gives
\[
\langle m|[H_\kappa^{(d)}-f_\kappa(H_0)]|n\rangle
=\langle m|K_\kappa|n\rangle
\int_0^1 e^{-r_\kappa[(1-u)E_m+uE_n]}\,du
+O(r_\kappa\|K_\kappa\|^2e^{r_\kappa\|K_\kappa\|}).
\]
At fixed energies the integral tends to one, the weighted matrix tends to the sharp \(V_{\rm int}\), and \(f_\kappa(E)=E-\kappa w(b)E^2/(2\pi)+O_E(\kappa^2)\). This proves the complete known sharp derivative \(V\) on the common core.

The stable vacuum itself is continuous in norm and has a singular coupling derivative. Take the phase of the ground vector \(g_\kappa\) with positive overlap with \(\Omega\) and write \(Q=I-|\Omega\rangle\langle\Omega|\). Its precursor equation yields
\[
Qg_\kappa=-\langle\Omega|g_\kappa\rangle\,
[Q(A_\kappa-a_g)Q]^{-1}QK_\kappa\Omega
\]
on the complement, where \(a_g\) is the precursor ground eigenvalue. The inverse differs from the free inverse by \(O(\|K_\kappa\|)\), and \(g_\kappa-\Omega=O(\|K_\kappa\|)\). Dividing by \(\kappa\), the error of replacing the inverse by the free inverse tends to zero in norm because \(\|K_\kappa\|^2=o(\kappa)\). Each fixed excited component therefore tends to \(-\langle n|V|\Omega\rangle/E_n\). The squared sum of these fixed limits is infinite by the high quartet shells, so \(\|Qg_\kappa\|/\kappa\to\infty\). Sharp quartet lower bound ([archive reference 6](#research-archive-6))

Let \(J\) insert \(|14\rangle,|23\rangle\), let \(U_\kappa\Omega=g_\kappa\) be the plane rotation, and write \(E_g=f_\kappa(a_g)\). The matched success matrix is \(J^\dagger U_\kappa^\dagger e^{-it(H_\kappa^{(d)}-E_g)}U_\kappa J\). On the two nonvacuum states the rotation changes the vacuum component by \(O(\|K_\kappa\|)\) and all other components by \(O(\|K_\kappa\|^2)\). The free evolution \(e^{-it f_\kappa(H_0)}\) gives zero linear cross-term with the vacuum, and the interacting evolution differs from it by \(O_T(\|K_\kappa\|)\) on compact intervals. Also \(E_g=O(\|K_\kappa\|^2)\) since the vacuum diagonal of \(V_{\rm int}\) is zero. Hence transport and vacuum calibration change the port's off-diagonal amplitude by \(o(\kappa)\). Real-time Duhamel expansion and the free-energy split give the exact right derivative
\[
\left.\partial_\kappa M_{\kappa;23,14}(t)\right|_{0^+}
=\beta\,\frac{e^{-itE_{14}}-e^{-itE_{23}}}{E_{14}-E_{23}},
\]
with the continuous equal-energy convention. The error after the first-order term is \(o(\kappa)\) uniformly on compact time intervals. In particular this proves nonzero transfer at sufficiently small positive coupling for every time where that derivative is nonzero. The proof uses the matched vacuum and retains the phase even though the vacuum has no vector derivative.

## Identify a finite-coupling ambiguity with the same geometry

For fixed small \(\kappa>0\) put \(\Phi(a)=\langle14|f_\kappa(H_0+aW_{\tau_\kappa})|23\rangle\). The heat Duhamel derivative gives \(\Phi'(a)\) equal to \((W_{\tau_\kappa})_{14,23}\) times the positive exponential integral above, with error \(O(r_\kappa |a|\|W_{\tau_\kappa}\|^2 e^{r_\kappa |a|\|W_{\tau_\kappa}\|})\). The error tends to zero uniformly over \(0\le a\le\kappa\), and the leading term tends to \(\beta\ne0\). Thus \(\Phi\) is strictly monotone from zero for sufficiently small \(\kappa\). The choices \(d=4\) and \(d=8\) give different \(\alpha_d\) and hence different bare short-time transfer probabilities. They both match every first-order coefficient, the geometric cap, the original mode and port labels, number parity, time reversal, and the full port spectral weight. A selection between these completions requires finite-coupling information from the renormalized ordered radial constraint. Native all-orders equation ([archive reference 7](#research-archive-7))

### Replay the matched receiver at nonzero coupling

Use the original coupling \(0.0004\), Dirichlet modes and pair labels. Construct the interior interaction on every occupation below each of four free-energy windows using the native Wronskians and subtracted contraction matrices. The unweighted rail coefficient on the largest panel agrees with the independent sharp integral within \(1.4\times10^{-8}\). Form the bounded Hamiltonian by saturating the precursor eigenvalues, carry both ports through the same vacuum rotation, and evolve to \(t=1\). The geometric energy cap is approximately \(1.81469425\times10^7\) in these units. These are finite numerical replays of the specified continuum completion. Replay program ([archive reference 8](#research-archive-8)) · Complete records ([archive reference 9](#research-archive-9))

| Free-energy window | Occupations | \(d=4\) transfer probability | \(d=8\) transfer probability |
| ---: | ---: | ---: | ---: |
| 15 | 55 | \(2.726656\times10^{-9}\) | \(2.698860\times10^{-9}\) |
| 22 | 227 | \(2.723722\times10^{-9}\) | \(2.693082\times10^{-9}\) |
| 28 | 617 | \(2.723413\times10^{-9}\) | \(2.692476\times10^{-9}\) |
| 32 | 1178 | \(2.723377\times10^{-9}\) | \(2.692405\times10^{-9}\) |

On the finest \(d=4\) panel the complex amplitude is \(8.80775\times10^{-6}-5.14373\times10^{-5}i\), the ground gap is approximately \(2.04586459\), and the erasure probability on \(|14\rangle\) is about \(9.08253\times10^{-8}\). Moving from the last-but-one panel to the last changes each transfer probability by less than \(7.1\times10^{-14}\). These probabilities depend on the finite energy weighting and its matching to the physical clock.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/btz-sharp-receiver-quartic-calibration.md`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md#separate-the-boundary-charge-from-the-cumulative-energy`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/btz-sharp-finite-coupling-determinant.md#carry-forward-the-archived-receiver`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/btz-sharp-energy-completion.md#bound-the-native-sharp-form-on-the-whole-mode-space`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md#test-whether-the-form-can-dress-the-free-vacuum`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/btz-volterra-continuum-renormalization.md#integrate-the-radial-constraint-at-finite-coupling`
- <a id="research-archive-8"></a>Archive reference 8 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_sharp_geometric_saturation.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/btz-sharp-geometric-saturation.json`
