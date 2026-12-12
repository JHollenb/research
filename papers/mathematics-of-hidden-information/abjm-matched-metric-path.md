# Match the rank-two compact ABJM metric preparation

The positive-gap ABJM boundary stress contour now uses the same total-rank aperture for every calculated term. For a specified determinant-one Euclidean shear preparation, its cubic source-path correction reduces to two- and three-point stress data. This correction was evaluated on both original compact sources without a model for the missing four-point families. Exact matching report ([archive reference 1](#research-archive-1))

## Put the calculated spectral cuts in one normalization

The total-rank aperture uses $-A/C_{T,\mathrm{tot}}$. The protected scalar and semishort spin-four archives used $-A/C_{T,f}$. Each four-point term has one read leg, so its physical OPE coefficients and source vertices are unchanged when converting the read. The multiplier is $C_{T,f}/C_{T,\mathrm{tot}}=3/7$ and has residue 16 modulo 109. The existing free connected contribution already included $3/7$. The interacting stress-family contribution already included $4/7=(4/3)(3/7)$. Applying the multiplier only to the two additional projections corrects the earlier mixed-normalization sums. All raw evidence is retained. Free-factor contour ([archive reference 2](#research-archive-2)) · Stress-family contour ([archive reference 3](#research-archive-3)) · [Protected scalar and spin-four archives](abjm-semishort-spin4.md)

For the compact pulse at time zero and gap $0.12$,

| Aperture depth | Protected scalar $B_3$ | Semishort spin-four $B_3$ | Linear-path connected $B_3$ through spin four |
| ---: | ---: | ---: | ---: |
| 0.40 | $-1.6065\times10^{-6}$ | $-7.1260\times10^{-6}$ | $-9.6611\times10^{-6}$ |
| 0.95 | $-1.0517\times10^{-5}$ | $-4.4806\times10^{-5}$ | $-6.0645\times10^{-5}$ |

The errors and the cutoff movements of the two components scale in the same way. The normalization correction of the minimum-gap ket already used the total stress spectrum and total-rank aperture. All twenty corrected rows ([archive reference 1](#research-archive-1))

For the logarithmic slopes, write $L[j]=\int dc\,d^2x\,j(c,\mathbf x)^3\langle W_{\mathrm{tot}}T_{xy,\mathrm{tot}}(-ic,\mathbf x)\rangle$. This total-rank linear overlap equals the free-normalized linear overlap because the factor in the stress two-point function cancels the detector denominator. After matching the read leg of the four-point contour, the protected coefficients of $L[j]\log(1/\delta)$ are $4/15$ for the scalar family and $(243/128)q_4$ for the three spin-four projections, with $q_4$ in $[2.07816,2.09125]$. The golden four-gap stencil applies to the normalized slopes. [Protected gap analysis](abjm-finite-rank-cubic-theorem.md#subtract-the-protected-logarithm-before-receiver-matching) · [Semishort gap analysis](abjm-semishort-spin4.md#subtract-the-common-logarithm)

## Cubic shear metric path lemma

Keep the same linear source and fixed total-rank boundary stress read. Choose the Euclidean spatial metric $g_{\rm sp}=\exp(\epsilon u j A)$, with $A_{xy}=A_{yx}=1$ and zero diagonal, and keep $g_{\tau\tau}=1$, $g_{\tau i}=0$. Here $u=e^{i\theta}$ on the ket, with the reflected conjugate source on the bra. The determinant is one. With the convention $\delta W=\tfrac12\int T^{ab}\delta g_{ab}$, define

$$
S_a=\int d^2x\,j(a,\mathbf x)T_{xy}(-ia,\mathbf x),\qquad
E_a=\frac14\int d^2x\,j(a,\mathbf x)^2(T_{xx}+T_{yy})(-ia,\mathbf x),\qquad
C_a=\frac16\int d^2x\,j(a,\mathbf x)^3T_{xy}(-ia,\mathbf x).
$$

The positive-gap ket prescription orders distinct insertions on the same branch with $a-b\geq\delta$. Relative to the linear path, its cubic mean of the fixed stress read has shifts

$$
\begin{aligned}
\Delta B_1 &= \int da\,dd\,\langle\Omega|S_d^{\rm bra}W E_a|\Omega\rangle,\\
\Delta B_3 &= \int_{a-b\geq\delta}da\,db\,
\langle\Omega|W(S_bE_a+E_b S_a)|\Omega\rangle
+\int da\,\langle\Omega|W C_a|\Omega\rangle.
\end{aligned}
$$

The total coefficient is $2\operatorname{Re}(u\Delta B_1+u^3\Delta B_3)$. Expanding the exponential gives $A^2=I$ on the two spatial axes and $A^3=A$, fixing $S,E,C$. In the state expansion it replaces the second ket coefficient by $\zeta+\int E_a|\Omega\rangle$. Since the flat vacuum stress one-point function vanishes, this replacement adds no $\epsilon^2$ normalization term. The third ket gains the two ordered terms and the local $C$ insertion. Applying the normalized cubic contour theorem yields the displayed shifts. The derivation evaluates the path-dependent terms with separated lower-point Wightman functions continued to the ordered contour. Local variations of the detector or of the renormalized metric functional are separate matching terms. [Cubic recovery theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#separated-cubic-contour-recovery-theorem) · [Chain rule and finite local metric terms](abjm-finite-rank-golden-contour-inverse.md#which-renormalized-contact-terms-the-contour-can-fix)

At a flat reference the spatial trace is the Lorentzian energy density. The exact rank-two separated stress three-point function has the free $mathcal N=8$ tensor shape with coefficient proportional to the total $C_T$. That coefficient cancels the denominator of the linear read for these terms. Both source orderings were evaluated by connected scalar and fermion stress triangles with the determinant-one source coefficients. The exact energy-charge control gives the single-particle Hamiltonian on the diagonal and a zero vacuum pair term at zero spatial momentum. The local $C$ term also agrees with the independent two-point normalization through $L[j]/6$. Native path implementation ([archive reference 4](#research-archive-4)) · [Total-rank separated stress normalization](abjm-finite-rank-golden-contour-inverse.md#evaluate-the-separated-interacting-stress-cut)

## Size of the exponential path correction

The compact pulse at depth 0.40, time zero, and gap 0.12 gives $\Delta B_1=-1.719\times10^{-8}$ and $\Delta B_3=-1.31324\times10^{-4}$. The two ordered three-point pieces of $B_3$ are $-1.313\times10^{-5}$ and $-1.680\times10^{-5}$, and the local two-point piece is $-1.01393\times10^{-4}$. Adding the calculated separated terms, including the spin-two cut below, gives $B_3=-1.47275\times10^{-4}$ for the resolved part of the exponential preparation. At depth 0.95 the corresponding result is $-8.88368\times10^{-4}$. The positive minimum-gap normalization of the assigned ket, when used, adds its separately tabulated identity term. Matched assembly and exact radix conversion ([archive reference 1](#research-archive-1))

The positive-gap path shift at depth 0.40 changes by $1.82\times10^{-6}$ on the last refinement. At zero gap its estimated shift is $-1.954\times10^{-4}$ and moves by $1.15\times10^{-5}$ between the last two panels. The zero-gap lower-point check does not evaluate the renormalized four-point contribution. The separated same-branch lower-point terms have a finite zero-gap limit for these smooth spatial profiles. In each massless triangle, the two lines attached to the vacuum read are suppressed in their total energy by the Euclidean and detector windows. A large remaining line then forces large spatial momentum at the source vertices, where the compact smooth smears decay faster than any power. All orders, cutoffs, both sources, and all apertures ([archive reference 5](#research-archive-5))

## Eliminate an apparent scalar channel from the semishort remainder

For a semishort supermultiplet with a nonzero bottom three-point coefficient in the supersymmetric generalized-free reference, the separated two-stress matrix element transfers component by component through the unique superconformal three-point structure. Two generalized-free stress insertions generate conformal primaries at dimension six and above in their nonvacuum product. At dimension six the primary is a local symmetric product of two spin-two operators, so the allowed spins are $0,2,4$. These selection rules transfer to the corresponding fixed-dimension components of the interacting semishort multiplets. They do not constrain long operators whose dimensions change away from the reference. [Three-point uniqueness](https://arxiv.org/pdf/hep-th/0110174#page=11) · [Generalized-free semishort data](https://arxiv.org/html/1711.07343#S2)

Even the dimension-six singlet scalar of $(A,+)_2$ has an exact two-stress null. In the four-singleton generalized-free realization, project the local product of opposite stress polarizations to spin zero. To reach the spin-two highest-weight superprimary of dimension four, a lowering chain must remove all four down-spinor powers with four supercharges that each add one distinct $SO(8)$ spinor occupation. This chain is unique up to ordering. Terms differing by conformal lowering have zero overlap against a superprimary. The resulting candidate is nonzero with squared norm $387072/25$. Its projection onto the joint kernel of the lowering supercharges and the four simple $SO(8)$ raisers is exactly zero. The positive penalty has a three-dimensional accessible range, with the same rank modulo 109. Thus the allowed singlet scalar has zero overlap with the two stresses. Reintroducing its nonzero rank-two bottom OPE coefficient does not open this channel. Exact scalar null and modular Gram ([archive reference 6](#research-archive-6)) · [Allowed singlet scalar in the scalar-primary OPE](https://arxiv.org/html/1406.4814#S4.SS1)

## Resolve the dimension-six semishort spin-two cut

The spin-two projection of the dimension-six local double stress carries generalized-free fractions $28/143$ in $(A,2)_1$ and $56/99$ in $(A,+)_0$. The two other semishort candidates $(A,+)_2$ and $(A,2)_3$ give exact zero. This uses the same superprimary projection as for spin four, now starting in the spin-two component of the symmetrized product. The $SO(8)$ highest-weight constraints leave six mixed-spin lowering assignments for the $(A,+)_2$ null and one for $(A,2)_3$. They all land in the positive-penalty range and have zero projection onto the superprimary. For each nonzero component, reverse a successful lowering sequence, project to the $SO(8)$ singlet, and take the conformal primary. On the highest spin-two subspace at dimension six, the penalty $\sum_{\alpha,\beta}P_{\alpha\beta}K_{\alpha\beta}$ is twice the difference of quadratic conformal Casimirs. Its proper-descendant eigenvalues are obtained from lower integer dimensions and $s\leq\Delta-2$ in the four-singleton sector. A polynomial that is one at zero and kills those eigenvalues projects exactly to the primary. The two normalized overlap fractions have orthogonal primary vectors. Exact projector and lifted transfer ([archive reference 7](#research-archive-7))

The common spin-two shell is generated in the generalized-free reference by contracting one index across two stresses and projecting the other two to the symmetric trace-free part. For the contour convention in the archived run, the total-rank weight is

$$
q_2=\frac{35}{1144}\lambda^2_{(A,2)_1}+\frac4{33}\lambda^2_{(A,+)_0}.
$$

The coefficients include the generalized-free Wick factor of two, the physical $C_i^2/C_f^2$, and the one total-detector factor $C_f/C_{T,\mathrm{tot}}$. Outward-rounded reads from the published rank-two bootstrap island give $q_2\in[1.3343966,1.3354911]$. The modulus lift recovers both rational transfer coefficients through $109^4$. [Rank-two bootstrap island](https://arxiv.org/pdf/2412.14094#page=5)

The three distinct helicity densities in units of $\pi/9!$ are $1/20,1/24,1/3$ for $|m|=0,1,2$. To check these values, write the local composite as $H^{ij}:T_{ik}T^k{}_j:$, where $H$ is symmetric and traceless. The trace of the squared linear map $T\mapsto(HT+TH)_{\rm ST}/2$ is $(7/12)\operatorname{tr}(H^2)$ in the five-dimensional Euclidean spin-two representation. Applying the inversion tensors and integrating at fixed unit Euclidean time gives the density. Its direct two-stress spectral convolution agrees within $7.6\times10^{-8}$ relative. The leading log uses only helicity zero because the square of the two-dimensional shear matrix is isotropic. Its coefficient is $(105/64)q_2 L[j]$ in the total-rank convention above. Shared spin-two spectral calculation ([archive reference 8](#research-archive-8))

The numerical contour at depth 0.40, time zero, and gap 0.12 gives $B_3=(-6.290\pm0.145)\times10^{-6}$ for the compact pulse. The last quadrature and cutoff change moves this part by about 10%. After adding it, the calculated linear-path connected sum is $-1.59515\times10^{-5}$ and the sum for the exponential path is $-1.47275\times10^{-4}$. The signed-pair cubic term shows greater variation across scrambles and cutoffs. Two compact sources, phase solver, and contour refinement ([archive reference 9](#research-archive-9))

Together with the spin-four block and the scalar null, this determines the shape and bootstrap-weighted contribution of the semishort conformal primaries with dimension at most six that couple to the two-stress read. Higher-dimension semishort components and the long families still require their matrix elements or inclusive records. A microscopic dressed bulk receiver needs independent finite matching. The periodic metric calibration gives an invertible set of four local probes in the stated algebraic basis, and the separated contour provides no values for those detector coefficients. [Finite-contact calibration](abjm-finite-rank-golden-contour-inverse.md#calibrate-the-four-algebraic-curvature-invariants) · [Finite-rank receiver ambiguity and matching](receiver-stress-and-finite-rank-observers.md#isolate-the-data-that-fix-the-finite-rank-curvature-read)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/abjm-matched-metric-path-certificate.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_free_separated.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/abjm_compact_cubic_stress_contour.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/abjm_metric_path_cubic.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-metric-path-cubic/job-7f4e4545720a/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-semishort-scalar-null.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/abjm-semishort-spin2-projector.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/abjm_semishort_spin2_contour.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/abjm-semishort-spin2-contour/job-b1ccd22ba902/report.json`
