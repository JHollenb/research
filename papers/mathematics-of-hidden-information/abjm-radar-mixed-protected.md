# Mixed protected responses for the rank-two ABJM radar probes

The interacting rank-two localization calculation gives exact ordered four- and five-point functions for the protected bottom components of both radar probe multiplets with two and three stress-multiplet insertions. A separate Lorentzian result removes a full physical exchange from part of the radar calculation. In the channel that places both scalar probes on one side of the stress insertions, the dimension-six singlet already computed on the stress side contributes zero to the dimension-three probe's retarded commutator. For the dimension-four probe, the same exchange reduces to a distribution on the boundary light cone. [Probe dictionary and cubic timing formula](abjm-radar-probe-dictionary.md) · [Archived dimension-six stress vertex](abjm-finite-rank-cubic-theorem.md#the-protected-kernel-has-one-scalar-amplitude)

## The mixed correlators in the protected line theory

Use \(p_2=2(a^2+bc)\) for the polarized traceless rank-two matrix, as in the normalization calculation. The two probe multiplets \(S_4,S_6\) are represented by \(p_2^2,p_2^3\). Insert \(p_2\) for each bottom component of the stress multiplet \(S_2\). Let the line points appear in the order \(i=1,\ldots,n\), with \(y_i\in\mathbb R^2\) their polarization vectors and \(u_i\) formal source variables. Work in units \(\ell_0=4\pi r_{\rm sphere}=1\). Put \(w_{ij}=\epsilon_{ab}y_i^a y_j^b\) and \(\tau=\tanh x\), where \(x\) is the difference of the two localized Cartan variables in units of \(\pi\). Define \(H_{ij}=H_{ji}=-w_{ij}\) for \(i<j\), and

\[
M_{ij}=H_{ij}(1+\tau),\qquad
M_{ji}=H_{ij}(1-\tau)\qquad(i<j).
\]

The diagonals vanish. In the ordered Gaussian contractions \(4\langle a_i a_j\rangle=H_{ij}\) and \(2\langle b_i c_j\rangle=M_{ij}\), with the Cartan exponentials removed. Every insertion has the same numbers of \(b_i\) and \(c_i\), so all such exponentials cancel in each complete Wick contraction. The absolute line positions drop out after ordering has been specified. [Localized adjoint propagator and trace-sector separation](https://arxiv.org/html/1907.13222#S3.SS2)

The rank-two generating function for the Wick coefficients is

\[
Z(\mathbf u;\tau)
=\det(I-H\,\operatorname{diag}\mathbf u)^{-1/2}
 \det(I-M\,\operatorname{diag}\mathbf u)^{-1}.
\]

The first determinant follows from the real Gaussian square \(2a_i^2\). The other follows by applying the Gaussian quadratic-form identity to the \(b,c\) covariance with off-diagonal blocks \(M/2,M^{\mathsf T}/2\). Insertion powers \(k_i\) are given by \(\prod_i k_i!\) times the coefficient of \(\prod_i u_i^{k_i}\). Cartan reflection exchanges \(M,M^{\mathsf T}\), leaving the answer even in \(\tau\). The fixed-Cartan polynomial therefore has degree at most \(\lfloor\sum_i k_i/2\rfloor\) in \(z=1-\tau^2=\operatorname{sech}^2x\). Each power is integrated using the exact rank-two measure

\[
\mathbb E[z^j]=\frac{\binom{2j}{j}}{4^j(2j+1)}.
\]

The determinant expansion and a literal labelled Wick sum agree on an independent four-insertion control. The coefficient solver reconstructs each Cartan polynomial over the rationals and modulo 109, with a held-out Cartan evaluation on the rational solve. The two-point norm and highest-weight product checks also recover the previous \(B_k\). [Exact norm and measure](abjm-radar-probe-dictionary.md#normalize-the-rank-two-protected-products) · Implementation ([archive reference 1](#research-archive-1))

The ordered generic polarization panel uses \((1,0),(1,1),(1,2),(1,3)\), with \((0,1)\) appended in the five-point case. Connected values subtract all pair–pair or pair–triple partitions. A second panel aligns all \(S_2\) polarizations and takes the two external polarization vectors to be \((1,0),(1,1)\). Then the two or three source operators fuse into the \(S_4\) or \(S_6\) highest weight, respectively, and all disconnected partitions vanish. The fourth column below is the squared three-point coefficient in unit-normalized **line** conventions. It divides the squared fused amplitude by \(B_{p/2}^2 B_m\), with \(p\) the probe multiplet label and \(m\) the number of stress-multiplet insertions.

| Probe \(p\) | \(m\) | Connected generic line read | Fused squared coefficient | Connected residue mod 109 |
| ---: | ---: | ---: | ---: | ---: |
| 4 | 2 | \(33664/63\) | \(7680/49\) | 107 |
| 6 | 2 | \(341888/35\) | \(2890/3\) | 61 |
| 4 | 3 | \(-1007872/315\) | \(1620/7\) | 23 |
| 6 | 3 | \(-3231232/35\) | \(50540/9\) | 27 |

Reversing the order and carrying each polarization with its insertion preserves the four-point rows and reverses the signs of the five-point rows in the stated convention. The two-source rows fix the bottom-component couplings for \(S_4\) exchange in the two probe pairs. The separated pseudoscalar couplings require their superconformal descendant factors. The three-source fusion measures a complementary protected projection. In the physical stress-only cut, every \(T\) is an \(SO(8)\) singlet. A half-BPS multiplet of degree \(p>4\) has no \(SO(8)\) singlet. From its highest-weight state of charge \(p\), projection onto a singlet kills an \(R\)-symmetry generator on the left. The eight lowering supercharges can reduce the charge by at most four. Translations preserve the charge. In particular, the nonzero bottom \(S_6\) fusion is unavailable in the \(TTT\) singlet cut. [Existing singlet projection argument at \(p=4\)](abjm-finite-rank-cubic-theorem.md#isolate-the-unmeasured-families-at-rest) · Exact line rows and convergence checks ([archive reference 2](#research-archive-2))

## A Lorentzian null on the original stress channel

Write \(\chi\) for the dimension-six \(SO(8)\)-singlet scalar in \(S_4\). The earlier calculation fixed its separated two-stress vertex and evaluated the corresponding stress-only cut on both compact preparations. In that archive \(A_i^2/C_f^2=256/675\) normalizes the two-stress coupling in free stress units. For the radar read, its scalar side is the separated three-point function of two identical pseudoscalar conformal primaries of dimension \(\Delta\) with \(\chi\). Up to its scalar-side coefficient \(C_\Delta\), conformal invariance gives

\[
W_\Delta(x_1,x_2;y)
=C_\Delta (x_{12}^2)^{-(\Delta-3)}
(x_{1y}^2)^{-3}(x_{2y}^2)^{-3}.
\]

Here \(x_{ab}^2\) stands for the corresponding invariant separation with its Wightman prescription. Place \(\chi(y)\) on the same side of both probe insertions in the operator ordering, with a nonzero Euclidean regulator separating the two sides. Swapping the two probes reverses the prescription of \(x_{12}^2\) while preserving the limiting prescriptions of \(x_{1y}^2,x_{2y}^2\). At \(\Delta=3\) the relative factor is one. Thus

\[
\langle0|[O_3(x_1),O_3(x_2)]\,P_\chi=0,\qquad
P_\chi[O_3(x_1),O_3(x_2)]|0\rangle=0,
\]

on this separated regulated channel, where \(P_\chi\) projects onto the conformal family of \(\chi\). Smearing \(\chi\) and taking its translations generates the whole family, so the zero applies to every descendant as well. Inserting on the state side the two stresses on either branch of either original compact preparation therefore gives an exact zero for this whole exchange. It also gives zero with three stresses on either one branch when the intermediate state is projected onto \(P_\chi\). This result is independent of \(C_3\). [Normalized finite-rank stress vertex and archived compact reads](abjm-finite-rank-cubic-theorem.md#protected-scalar-projection-lemma)

For \(\Delta=4\), the relative factor is \(1/x_{12}^2\). For \(t_1>t_2\), multiplying the commutator by \(i\) gives the distribution \(2\pi\delta(x_{12}^2)\) times \(C_4(x_{1y}^2)^{-3}(x_{2y}^2)^{-3}\) on this channel. This converts its separated calculation to a light-cone surface integral. As a check, fix the probe center at the spatial origin, let their relative time be \(t>0\), and smear the two-dimensional relative spatial vector with a normalized Gaussian of width \(\sigma\). Put \(\chi\) at the origin with Euclidean time separation \(g>0\). On the light cone each probe's spatial distance to the center is \(t/2\). The two squared invariant distances to \(\chi\) multiply to \(g^2(g^2+t^2)\). The Gaussian read per unit \(C_4\) is

\[
\frac{\pi\,e^{-t^2/(2\sigma^2)}}{\sigma^2 g^6(g^2+t^2)^3}.
\]

At \(t=0.30,\sigma=0.40,g=0.24\) this is \(2.41189304\times10^7\) in the stated boundary units. Integrating \(2\varepsilon/[(|\mathbf r|^2-t^2)^2+\varepsilon^2]\) against the smooth factors gives relative errors \(1.95\times10^{-3},1.87\times10^{-4},1.86\times10^{-5}\) at \(\varepsilon=10^{-3},10^{-4},10^{-5}\). This is a direct check of the surface-integral reduction at a specified boundary smearing. The compact-bulk endpoint prescription and \(C_4\) still enter the physical coefficient.

## Add a second boundary read that removes this exchange

In the dimension-four channel write \(u=|\mathbf r|^2-t^2\). The \(\chi\) contribution is proportional to \(\delta(u)\), while the dimension-four vacuum two-point function gives \(2\pi(-1)^3\delta^{(3)}(u)/3!\) in unit primary normalization. Multiply the first boundary weight by \(u\) to make a second read. Then \(u\delta(u)=0\) and \(u\delta^{(3)}(u)=-3\delta''(u)\). The second weight therefore removes this singlet contribution and keeps a vacuum response.

For the Gaussian above take \(f(u)=e^{-a u}\), \(a=1/(2\sigma^2)\), after factoring out the common value of the angular and radial weight on the cone. Absorb the value of the remaining smooth singlet kernel at \(u=0\) into its unknown amplitude \(B\), and call the vacuum amplitude \(A\). The two readings, with weights \(f\) and \(u f\), obey

\[
\begin{pmatrix}R_f\\ R_{uf}\end{pmatrix}
=
\begin{pmatrix}-a^3/6&1\\ a^2/2&0\end{pmatrix}
\begin{pmatrix}A\\B\end{pmatrix}.
\]

At \(\sigma=2/5\) the determinant is \(13\bmod109\). The existing digit solver recovers the injected amplitudes \(17/19,-3/11\) through \(109^4\). This provides a companion calibration for the two-template boundary channel, with the known singlet removed exactly. A measurement that also varies other light-cone contact terms needs additional information to separate them from \(B\). The original curvature observable still needs its prescribed bulk endpoint weighting. Shared digit solver ([archive reference 3](#research-archive-3))

## Normalize the physical pseudoscalar vertex

The separated \(S_pS_pS_4\) supercorrelator has a unique structure. The ratio of a component coefficient to its bottom coefficient can therefore be computed in a free singleton realization with unit radial norms. Multiplying this ratio by the interacting bottom coefficient gives the separated vertex of the rank-two interacting factor. This transfer uses the three-point Ward identity. The four- and five-point line data constrain their physical counterparts in specific channels. [Three-point uniqueness, §3](https://arxiv.org/pdf/hep-th/0110174#page=11) · [Prior stress-side realization](abjm-finite-rank-cubic-theorem.md#protected-scalar-projection-lemma)

Use the eight-charge singlet \(\chi\) with four-slot norm \(51840\). For the level-two spin-zero probe apply \(Q_{0,0}Q_{0,1}\) to the \(p\)-slot highest weight. The active exterior label is the same on the two charges. This gives the ordered field \(:\phi^{p-2}\psi_0\psi_1:\) up to a constant. Its unit-state normalization follows from the squared Fock norm \((p-2)!\). The state is annihilated by the conformal lowering generators. Choose the unit line generated by \(P_{01}\), with \(\langle\phi(t)\bar\phi(0)\rangle=1/t\) for \(t>0\). The \(Q_{0,\alpha}\) Ward identity gives \(\langle\psi_\alpha(t)\bar\psi_\beta(0)\rangle=-\partial_{0,\alpha\beta}\langle\phi(t)\bar\phi(0)\rangle\). Only opposite spinor indices contract on this line. Its unit-separation contraction is \(-1\) in the ordered singleton basis. The full two-point Wick contraction reproduces \((p-2)!\) for the external norm.

Put \(\chi\) at infinity. The four-slot intermediate state comes from \(p-2\) Wick pairs across the two probes. The remaining fields at the first probe are translated with \(e^{P_{01}}\) before projection. For \(p=4\), zero, two, and four remaining fermions give the ordered overlaps \(24/35,48/7,48/7\), respectively. For general \(n=p-2\), with \(j\) crossed fermion contractions, the boson pair count is \(\binom{n}{j}^2(n-j)!\). The remaining fields and their projection are independent of \(p\). Dividing the sum by \(n!\) gives \(6(n+4)(n+5)/35\). Converting the four-slot norm to the Fock norm then yields

\[
|C^{\rm free}_p|^2=\frac{(p+2)^2(p+3)^2}{73500}.
\]

The unit-normalized free bottom coefficient squared is \(\tfrac32p^2(p-1)^2\) from the Wick counts \((p-2,2,2)\) between the three operators. The interacting squared bottom coefficients in the line table are \(7680/49\) and \(2890/3\). Taking the corresponding interacting-to-free ratios gives the normalized descendant results below. The independent Wick sum at \(p=8\) yields the predicted free value \(121/735\), and the same projection reproduces the previously known bottom-pair component \(1/18375\) in the \(S_2S_2\) channel. The shared solver checks the transfer through \(109^4\). Source ([archive reference 4](#research-archive-4)) · Exact result and holdout ([archive reference 5](#research-archive-5)) · Fleet preflight ([archive reference 6](#research-archive-6))

| Probe dimension | \(\lvert C_\Delta\rvert\) in the interacting factor | \(\lvert A_i C_\Delta\rvert/C_i\), including the two-stress vertex |
| ---: | ---: | ---: |
| \(3\) | \(8/(35\sqrt3)\) | \(32/525\) |
| \(4\) | \(68/(175\sqrt3)\) | \(272/2625\) |

Here \(C_i\) is the interacting stress two-point normalization and \(|A_i|/C_i=4/(5\sqrt3)\). The nonzero dimension-three vertex has zero discontinuity on the separated same-branch cut. For dimension four the coefficient multiplies the boundary-cone distribution. In the Gaussian boundary control at \(t=0.30,\sigma=0.40,g=0.24\), the normalized magnitude is \(5.4108847154\times10^6\) in the stated boundary units. Its time derivative divided by its amplitude is \(-t/\sigma^2-6t/(g^2+t^2)=-4615/328\). Thus even this single protected term has a nonzero clock-derivative contribution before the signed arm projection.

For the same-branch quadratic calculation, both normalized vertices are now available in magnitude. The signed projection needs the common component conventions and the regulated compact endpoint weights to integrate the surface kernel. For the cubic cut the probe vertex is reusable and the source side requires the \(\langle\chi|TTT|\Omega\rangle\) form factor. Mixed bra–ket placements and other families require their corresponding matrix elements. [Original stress legs and finite-resolution requirements](abjm-radar-probe-dictionary.md#reuse-the-cubic-contour-theorem-for-the-retarded-read)

## Connect the normalization to the golden radar determinant

The \(\sqrt3\) normalization shares a norm-109 prime with the three-spacing golden radar determinant. For \(q=\varphi^{-2}\) the determinant with columns \(1,u,u^2\) at \(u=1,q,q^2\) is \(D=18q-7\). Reducing powers with \(q^2-3q+1=0\) gives the exact factorization

\[
D^2-3=(23q-11)(14q-4).
\]

The factor \(23q-11\) has norm 109 and selects \(q=100\). There \(D=49\bmod109\), one root of \(x^2=3\). The golden solver gives \(D=3319\bmod109^2\) on that branch, while the lift of the square root starting at 49 is \(267\bmod109^2\). Their difference is \(28\cdot109\). On the other golden branch \(D=100\bmod109\). This is a first-digit relation between the arithmetic normalization and the sampling determinant. The physical amplitude uses the real normalization in the table. [The same prime in the four-reading determinant](ads4-golden-radar-fourier-completion.md#one-prime-connects-the-two-clocks)

## Subtract the protected singlet at a positive cut gap

The dimension-two probe in \(S_2\) supplies the third signed vertex. Its localized bottom coefficient squared is \(B_2/B_1^2=24/5\), where \(B_k\) is the norm of \(p_2^k\). In the same singleton realization the bottom coefficient squared is 6. The two-charge field has no scalar slots at this rank. Projecting its four uncontracted fermion slots onto \(\chi\) gives the signed overlap \(24/7\), the free vertex squared \(4/735\) in unit normalization, and the interacting vertex \(C_2=4/(35\sqrt3)\). The mixed magnitude in the stress normalization is \(|A_i C_2|/C_i=16/525\). At the common ordered polarization the three bottom amplitudes are \(32/15,4096/105,26112/35\). Their signs agree with the free bottom convention, and the signed component projections agree in sign. Fixing the phase of the common \(\chi\) state gives \((C_2,C_3,C_4)=4(5,10,17)/(175\sqrt3)\). [Protected norms](abjm-radar-probe-dictionary.md#normalize-the-rank-two-protected-products) · [Half-BPS three-point structures](https://arxiv.org/pdf/hep-th/0110174#page=11) · Signed component check ([archive reference 7](#research-archive-7))

Work at separated common probe endpoints with the same cut \(g>0\) for each scalar. Put \(X_\Delta=O_\Delta(it,\mathbf r)e^{-2gH}O_\Delta(0,\mathbf r)\) and \(u=(2g+it)^2\). Moving one \(e^{-gH}\) to each outside edge places the scalar pair at complex ordered separation \(u\). For the normalized ordered record \(u^\Delta X_\Delta\), the identity, stress family, and \(\chi\) family carry coefficient columns \((1,1,1)\), \((2,3,4)\), and \((5,10,17)\), with the common \(\chi\) factor absorbed into its block. The block and descendant coefficients after normalization are common because the two scalar dimensions in each pair are equal. The dilation Ward identity fixes the stress column. The normalized \(\chi\) three-point function is \(C_\Delta u^3(x_{1y}^2x_{0y}^2)^{-3}\), so projecting onto descendants keeps the same \(C_\Delta\) factor. These are local OPE statements in their common domain or with a shared separated analytic continuation. [Complex gap convention](abjm-radar-stress-block.md#carry-the-subtraction-through-the-fixed-ket-euclidean-regulator)

The real weights \((11,-14,5)\) annihilate both nontrivial columns. With \(Y=11u^2X_2-14u^3X_3+5u^4X_4\), the identity gives \(2e^{-2gH}\), so the Hermitian retarded read \(i(Y-Y^\dagger)\) annihilates it as well. Stress and \(\chi\) cancel on each ordering before taking the retarded difference. This covers every descendant and every state-side cut for which the common local expansion is valid, including same-branch and mixed placements on the two compact preparations. The original two-probe weights \((1/2,-1/3,0)\) retain \(-2/(105\sqrt3)\) times the normalized \(\chi\) kernel at positive gap. The zero-gap same-branch singlet null follows from a different, polynomial-discontinuity argument. A common endpoint smear can apply the three-probe weights pointwise before integration. Local coincidence and detector terms have separate matching conditions.

The three-column determinant is 2, a unit in base 109. The exact solver mixes the normalized records across adjacent and two-step golden spacings and recovers both injected template quadratures through \(109^8\) on the two branches. In 70-digit separated one-insertion checks at both archived gaps and boundary settings, the two-probe singlet response is nonzero and the three-probe identity, stress and singlet residuals have magnitude below \(1.3\times10^{-70}\). These are analytic template controls. For errors \(\eta_\Delta\) on the complex ordered normalized records, the retarded combination has absolute error at most \(2(11\eta_2+14\eta_3+5\eta_4)\). Replay and exact inputs ([archive reference 7](#research-archive-7)) · Implementation ([archive reference 8](#research-archive-8))

In the separated contour, the \(OO\langle TT\rangle\) and \(OO\langle TTT\rangle\) partitions lie in the identity column. The \(OOT\langle TT\rangle\) partitions lie in the stress column; the other pair partitions contain the vanishing \(\langle OT\rangle\). Both the two- and three-probe stress subtractions thus remove the lower-point products from the mixed four- and five-point reads. Their separated vacuum and one-stress responses vanish at all common endpoint times. Through cubic order the moving-clock correction for these reads reduces to \(a_1 F'_2\) in addition to \(F_3\), with \(F_2\) and \(F_3\) carrying the surviving connected data. The three-probe read also removes the direct \(\chi\) exchange from those data. It needs an independent bulk Ricci gain and the matched connected mixed correlators for the third probe. [Original clock expansion and normalized contour](abjm-radar-probe-dictionary.md#separate-the-actual-inputs-to-the-matched-response)

### Compare with the canonical bulk wavefront subtraction

The weights also equal $12(1/2,-1/3,0)+5(1,-2,1)$. These are the normalized two-probe stress subtraction and its earlier three-probe companion, evaluated with the same complex ordered endpoint weights. Thus the finite-gap singlet cancellation is an exact recombination of the earlier stress-subtracted reads once the signed singlet vertices are supplied. [Original stress subtractions](abjm-radar-stress-block.md#remove-the-common-stress-family)

On the three tested dimensions, the singlet column is \(\Delta^2+1\). The canonical mass column \(m^2L^2=\Delta(\Delta-3)\) is therefore the singlet column minus three times the stress column minus the identity column. The weights \((11,-14,5)\) give a mass moment \(-2\), but their sum is 2. Directly applying those weights to the three canonical bulk propagators would leave twice their common direct light-cone term. Cancelling that term by an additional zero-sum constraint together with the two boundary nulls gives only the zero vector, since the same three columns have determinant 2. For the canonical breathing-mode reference, the species-dependent weighted potential is \(-2e^{-9B}/L^2\) because the flux term is linear in \(-\Delta\). The common potential still appears with coefficient 2. The established zero-sum bulk difference uses a different calibration. These identities specify what a matched boundary-to-bulk transfer must account for. [Canonical direct term and breathing-mode model](ads4-abjm-null-radar-ricci.md#calibrate-a-varying-internal-sphere-radius)

## Use the symmetry of the two compact preparations

Both original shear preparations have a spatially radial source envelope. A quarter-turn sends \(T_{xy}\) to \(-T_{xy}\) and sends one marked diagonal to the other up to an arm reversal. In a rotation-covariant endpoint and clock prescription, write \(F_\pm(\epsilon,t)\) for any rotation-paired arms with the corresponding orientation labels. Then \(F_-(\epsilon,t)=F_+(-\epsilon,t)\) for the fixed-setting read, and the same relation holds for the arrival times. Each Taylor coefficient therefore transforms by \((-1)^j\) at source order \(j\). The fixed-setting quadratic difference vanishes, while the cubic timing contribution from that quadratic response is

\[
a_{1,+}F'_{2,+}-a_{1,-}F'_{2,-}=2a_{1,+}F'_{2,+}.
\]

This applies to each rotated pair before adding the arm reversals. It applies to the separated singlet block as well as the full response when the associated projection is covariant. A fixed-setting even-source measurement on one arm of each pair gives the required \(F_2\) coefficient from \([F_+(\epsilon,t)+F_+(-\epsilon,t)-2F_+(0,t)]/(2\epsilon^2)\) as \(\epsilon\to0\). The finite-amplitude bias is at most \(M_\epsilon\epsilon^2/24\) if the absolute fourth source derivative is bounded by \(M_\epsilon\). For already extracted \(F_2\) taps with absolute error at most \(\eta\), a centered time derivative at offsets \(\pm h\) has error at most \(M_t h^2/6+\eta/h\) if \(\lvert F_2'''(t)\rvert\le M_t\) on the interval. This reduces the number of independent arm records and gives a direct error budget for the timing term. The derivative and read-error bounds must come from the matched endpoint prescription. Original rotationally symmetric source envelopes ([archive reference 9](#research-archive-9)) · [Full clocked coefficient](abjm-radar-probe-dictionary.md#separate-the-actual-inputs-to-the-matched-response)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_mixed_protected.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-mixed-protected/job-4ccb7b2f2809/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/abjm_radix109_phase_solver.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_singlet_vertex.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-singlet-vertex/job-29cfef997ab7/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-singlet-vertex/job-29cfef997ab7/preflight.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-singlet-subtraction.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_singlet_subtraction.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/finite-ball-relative-entropy.md#preparation-and-boundary-calculation`
