# Match the retarded stress block of the rank-two ABJM radar probes

The dimension-two and dimension-three pseudoscalars admit a common boundary subtraction for the stress tensor and all its conformal descendants. Its coefficient is fixed by the stress Ward identity. The subtraction applies to a separated scalar-pair OPE in both same-branch and mixed bra–ket matrix elements, so the stress-family part of the mixed four- and five-point functions can be removed without computing those entire functions. On both original compact source preparations, a direct Lorentzian three-point integral and an independent modular-energy integral agree at finite boundary windows. The relational bulk detector still needs its own endpoint and contact matching. [Three-probe bulk calibration](ads4-abjm-null-radar-ricci.md#calibrate-a-varying-internal-sphere-radius) · [Normalized compact preparation and contour](abjm-radar-probe-dictionary.md#reuse-the-cubic-contour-theorem-for-the-retarded-read)

## Remove the common stress family

Normalize each pseudoscalar primary to unit two-point coefficient. Let \(u=(x_1-x_2)^2\) in the boundary metric \((-++)\) and use \(R_\Delta=i[O_\Delta(x_1),O_\Delta(x_2)]\) with \(x_1\) to the future in coordinate time. At separated points use the usual Wightman prescriptions \(u\pm i0\). In a local scalar-pair OPE the identity and stress terms have the form

\[
O_\Delta(x_1)O_\Delta(x_2)\ \supset\
u^{-\Delta}\left[\mathbf 1+\frac{3\Delta}{8\pi C_T}\mathcal B_T(x_1,x_2)\right].
\]

The stress block \(\mathcal B_T\) includes all conformal descendants. Its leading term is \(u^{1/2}x_{12}^{\mu}x_{12}^{\nu}T_{\mu\nu}\) with the positive dilation-flux convention of the probe dictionary. After stripping the vacuum factor, a conformal transformation of a bilocal with equal external dimensions cancels both external weights. Thus the descendant differential operator for a given exchanged primary and structure is common to the three species. The separated two-scalar–one-stress tensor structure is unique, and the Ward normalization is linear in \(\Delta\). The \(C_T\) in this expression is for the stress tensor coupled to the probe. For probes in the interacting factor, use its stress block and \(C_T\). [Probe Ward normalization](abjm-radar-probe-dictionary.md#separate-the-actual-inputs-to-the-matched-response) · [Equal-dimension OPE blocks and modular energy](https://arxiv.org/html/1604.03110#S6.SS5)

It follows that the vacuum-subtracted two-probe record

\[
2u(R_3-R_3^{\rm vac})-3(R_2-R_2^{\rm vac})
\]

has zero identity and stress-family terms. The three-probe companion \(u^2R_4-2uR_3+R_2\) removes both terms directly, since \(1-2+1=0\) and \(4-2\cdot3+2=0\). The polynomial in \(u\) is applied before the common endpoint smearing. The identities follow in each analytic ordering separately, so they also hold for the ordered difference in mixed bra–ket matrix elements when the same local OPE is valid. This argument applies to the separated OPE contributions. Diagonal finite contact terms and mappings to distinct relational endpoints require independent matching. A common moving endpoint window can be differentiated after the identity is applied at each setting, hence the subtraction also removes the differentiated stress term there. [Wightman prescriptions for Lorentzian OPE blocks](https://arxiv.org/html/1912.04105#S5.SS1) · [Existing moving-clock expansion](abjm-radar-probe-dictionary.md#separate-the-actual-inputs-to-the-matched-response)

On the separated vacuum-to-family cut the dimension-six singlet remains exactly null for the dimension-two and dimension-three pair. For the dimension-four companion, the singlet term is proportional to \(\delta(u)\), and multiplication by \(u^2\) removes it on that cut. The remaining mixed terms of the physical measurement lie outside these cancellations. With per-reading bounds \(\eta_\Delta\) for \(R_\Delta\), the three-probe subtraction adds at most \(|u|^2\eta_4+2|u|\eta_3+\eta_2\) before integrating the common endpoint weight. [Same-branch singlet theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#same-branch-retarded-singlet-theorem-for-abjm) · [Normalized dimension-four kernel](abjm-radar-mixed-protected.md#normalize-the-physical-pseudoscalar-vertex)

## Check both compact preparations at finite boundary resolution

For timelike endpoints with proper boundary diameter \(\ell=2r\), let \(H_{\rm ball}\) be the vacuum modular Hamiltonian of the associated ball in its rest frame. The stress block equals the modular-energy integral up to its known normalization and the Wightman phase. On a small disk with a constant \(T_{00}\), \(H_{\rm ball}=(\pi^2r^3/2)T_{00}\) and the leading modulus of the stress block is \(8r^3T_{00}\). Thus its modulus coefficient relative to \(H_{\rm ball}\) is \(16/\pi^2\). The phases of \(u^{1/2}\) are \(+i\ell\) and \(-i\ell\). With the stated \(i[O,O]\) convention and \(X_\Delta=(-1)^{\Delta+1}\ell^{2\Delta}R_\Delta\), the stress-family record is

\[
X_\Delta^{(T)}=\frac{12\,\Delta}{\pi^3 C_T}H_{\rm ball}.
\]

The independent integral uses the modular weight \(\pi(r^2-|\mathbf y|^2)/r\) on the tilted disk and the exact stress two-point function contracted with its timelike normal. The direct calculation instead integrates the separated \(OOT_{xy}\) vertex against the same normalized Euclidean pulses and their reflected bra sources. It uses the retarded factor \(2\sin[\pi(\Delta-1/2)]\) from \(u^{-(\Delta-1/2)}\). This calculation gives the first source coefficient of the boundary operator itself. It checks how to normalize the common stress-family subtraction to be used on the higher-order scalar responses. Original compact sources ([archive reference 1](#research-archive-1)) · Numerical implementations ([archive reference 2](#research-archive-2))

The diamonds are centered at boundary time zero. Rapidity \(2\log\varphi\) along the two shear diagonals gives opposite signs, and a diamond at rest gives the rotation null. The point radii include \(0.95,\ 0.95/\varphi,\ 0.95/\varphi^2\) and \(0.65\). A separate smooth boundary window has radius center \(0.65\) and halfwidth \(0.05\). The affine-in-\(\Delta\) rescaling is made inside this window so each species has the same normalized endpoint weight. The radii label boundary diamonds. The compact bulk radial depths require relational matching.

| Source | Positive diagonal \(X_\Delta/\Delta\) at radius \(0.95\) | Positive diagonal \(X_\Delta/\Delta\) on the finite-width window |
| --- | ---: | ---: |
| Compact pulse | \(4.8366894\times10^{-4}\) | \(3.0137032\times10^{-4}\) |
| Signed pair | \(3.6796369\times10^{-4}\) | \(2.5115233\times10^{-4}\) |

At the finest panel the direct Ward integral and ball forecast differ by at most \(4.73\times10^{-17}\) in the rescaled point readings and \(2.61\times10^{-18}\) in the window readings. This tests the relative normalization. From the middle to the fine quadrature, the readings themselves move by up to \(1.14\times10^{-8}\) and \(2.05\times10^{-8}\), respectively. The shared golden split-ring solver replays the actual quantized records on both roots through \(109^8\). A radix-109 solve on the dimension-two and dimension-three records predicts the withheld dimension-four record within one quantized unit of \(10^{-16}\). This tests the affine dimension dependence of the recorded stress block. Three quadrature panels and both solver branches ([archive reference 3](#research-archive-3)) · Fleet preflight ([archive reference 4](#research-archive-4))

For the compact finite-rank comparison, the new boundary observable gives a direct subtraction or an independent descendant check for one full family across source orderings. The remaining mixed scalar response outside the removed families, the finite-rank map from these boundary windows to the bulk endpoints, and the local metric and detector terms supply the other inputs to the curvature comparison.

## Apply the subtraction to the crossed Ward run

The separate crossed-channel calculation supplies two-packet projections \(Q_\Delta\) of the quadratic response, their time derivatives, and the mixed cubic metric-path projections \(M_\Delta\). It also supplies the complete separated single-insertion cubic metric-path term \(C_\Delta\) from \(j^3T_{xy}/6\) and its reflected bra partner. Use its common endpoints at separation \(t\) with equal spatial positions. For any column \(L\), the rescaled two-probe residual is \(\mathcal D_L=t^6L_3/3+t^4L_2/2\). For the quadratic timing term one must differentiate the weights as well as the retarded readings,

\[
\mathcal D'_Q
=\frac{t^6}{3}\left(Q'_3+\frac{6Q_3}{t}\right)
 +\frac{t^4}{2}\left(Q'_2+\frac{4Q_2}{t}\right).
\]

On the highest-order crossed panel the separated \(C_\Delta\) term cancels for both preparations at both settings. The absolute rescaled residual is below \(9.6\times10^{-22}\). The golden inverse and eight-digit base-109 solve return an affine intercept within one quantized unit of \(10^{-20}\) in \(X_\Delta\). On the same records the mixed projection \(\mathcal D_M\) survives.

| Source | Boundary position radius and time separation | \(\mathcal D'_Q\) | \(\mathcal D_M\) |
| --- | --- | ---: | ---: |
| Compact pulse | \(0.25,0.40\) | \(3.3050\times10^{-10}\) | \(-1.8234\times10^{-10}\) |
| Signed pair | \(0.25,0.40\) | \(2.7297\times10^{-10}\) | \(-2.6768\times10^{-10}\) |
| Compact pulse | \(0.35,0.60\) | \(1.6045\times10^{-9}\) | \(-1.4316\times10^{-9}\) |
| Signed pair | \(0.35,0.60\) | \(1.4327\times10^{-9}\) | \(-2.0902\times10^{-9}\) |

These two-packet numbers are partial between-probe projections. The exact Ward subtraction is an identity in the scalar-pair OPE channel. Completing the crossed projection can change its net residual. The clocked contribution from \(\mathcal D'_Q\) still multiplies the calibrated first-order arrival shift and uses the matched relational window. [Crossed Ward derivation and packet completeness](abjm-radar-probe-dictionary.md#evaluate-a-crossed-ward-contribution-on-the-original-sources) · Crossed raw responses ([archive reference 5](#research-archive-5))

## Carry the subtraction through the fixed-ket Euclidean regulator

The fixed-ket radial archive regulates each side of the crossed cut by \(e^{-gH}\). On the full ordered zero-spatial-separation matrix element this inserts \(e^{-2gH}\) between the two probes. Move one \(e^{-gH}\) to each outer edge of the pair. The ordered probe positions then differ by \(2g+it\), so the squared separation is \(u_+(g,t)=(2g+it)^2\). The reversed term has \(u_-=\overline{u_+}\). The stress OPE identity applies to those ordered analytic endpoints with weights evaluated separately on each ordering. On the common \(g\to0\) boundary these weights reduce to the real-timelike weights in the preceding calculation. [Fixed-ket source convention](abjm-radar-radial-ward.md#repeat-with-the-original-source-ket-fixed)

Let \(K_\Delta\) be the ordered overlap from the same source on the bra and ket, so the projected retarded response is \(-2\operatorname{Im}K_\Delta\). The normalized contrast and derivative are

\[
\mathcal D_g=-2\operatorname{Im}\sum_{\Delta=2,3}w_\Delta K_\Delta,
\qquad
\mathcal D'_g=-2\operatorname{Im}\sum_{\Delta=2,3}(w_\Delta K'_\Delta+w'_\Delta K_\Delta),
\qquad
w_\Delta=\frac{(-1)^\Delta}{\Delta}(2g+it)^{2\Delta}.
\]

As in the undamped read, the identity is removed by the resolved vacuum subtraction. A separated ordered stress template \(K_\Delta=\Delta u_+^{-\Delta}\mathcal B\) gives \(\sum_\Delta w_\Delta K_\Delta=0\) for any common complex \(\mathcal B\), and its time derivative is also zero. This is a clock calibration constraint as well as an amplitude constraint. In the unit stress template at \(t=0.40\), retaining the undamped real weights gives spurious residuals \(4.6773\times10^{-3}\) and \(2.1072\times10^{-2}\) at gaps \(0.85\) and \(0.60\). The complex weights cancel both to \(1.4\times10^{-16}\) absolute. The radial archive saves only the imaginary ordered overlaps and their imaginary derivatives. The complex weights also consume the real parts.

For a direct transfer check, reuse the original compact-source quadrature at each gap and keep the complex Ward overlaps through level eight at the common setting \((r,t)=(0.25,0.40)\). Their imaginary channels agree with the corresponding archived levels within \(2.5\times10^{-24}\) absolute. The table gives this one conformal-family contribution to the normalized boundary contrast.

| Gap | Source | \(\mathcal D_g\) | \(\mathcal D'_g\) | Part of \(\mathcal D'_g\) fixed by the saved imaginary channels |
| ---: | --- | ---: | ---: | ---: |
| \(0.85\) | Compact pulse | \(-1.2085\times10^{-9}\) | \(-2.9219\times10^{-9}\) | \(+4.2045\times10^{-9}\) |
| \(0.85\) | Signed pair | \(-6.3956\times10^{-10}\) | \(-1.5379\times10^{-9}\) | \(+2.4300\times10^{-9}\) |
| \(0.60\) | Compact pulse | \(-1.3372\times10^{-9}\) | \(-3.2363\times10^{-9}\) | \(+3.6866\times10^{-9}\) |
| \(0.60\) | Signed pair | \(-7.3848\times10^{-10}\) | \(-1.7774\times10^{-9}\) | \(+2.3725\times10^{-9}\) |

The real parts are large enough to reverse the sign indicated by the imaginary-channel contribution in all four rows. These signs describe finite projections. The complex weights propagate the omitted-family tail bounds \(E_\Delta\) and \(E'_\Delta\) for the unweighted complex overlap, in the convention that both bounds include the commutator factor two. The resulting bounds are \(\sum_\Delta |w_\Delta|E_\Delta\) for the contrast and \(\sum_\Delta(|w_\Delta|E'_\Delta+|w'_\Delta|E_\Delta)\) for its derivative. Using the fixed-ket Cayley centers and those bounds, the first-setting level forecast for the \(10^{-12}\) absolute tail budget moves to 40 and 45 for the compact and signed sources at gap \(0.85\), and to 52 and 59 at gap \(0.60\). This budget covers descendant truncation of the single crossed family. The clocked Ricci observable still requires the relational clock shift and the complementary interacting data. Complex overlaps and control ([archive reference 6](#research-archive-6)) · Replay ([archive reference 7](#research-archive-7)) · Cayley bound used for the forecast ([archive reference 8](#research-archive-8))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/finite-ball-relative-entropy.md#preparation-and-boundary-calculation`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_stress_block.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-stress-block/job-5cbb64d7501d/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-stress-block/job-5cbb64d7501d/preflight.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-crossed-ward.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-complex-subtraction.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_complex_subtraction.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/abjm-radar-golden-cayley.md#predict-a-cutoff-and-check-the-native-ward-response`
