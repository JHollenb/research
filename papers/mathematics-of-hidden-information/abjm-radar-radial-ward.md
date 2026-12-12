# Recover the crossed ABJM probe family by radial descendant level

The same inverse now resolves the crossed cubic term from the spatial-trace insertion on the exponential metric path. The follow-up includes the complex common-endpoint subtraction, complete-level replays on both original sources, and a phase protocol for the complementary channels. [Cubic Ward projection and inclusive norms](abjm-radar-cubic-ward.md)

The Ward identity fixes the full overlap with the scalar probe family on a regulated crossed cut. The original replay evaluated the projection onto two Euclidean packets. The radial expansion below gives the full single-family projection as a convergent series and sums complete spatial and radial descendant levels on both compact preparations. It supplies the contribution of that conformal family to the regulated quadratic retarded response and its endpoint-time derivative. [Crossed Ward recovery and two-packet calculation](abjm-radar-probe-dictionary.md#evaluate-a-crossed-ward-contribution-on-the-original-sources)

## Invert the crossed Ward overlaps

Fix a radial center at Euclidean time \(-b\). The regulated state on a crossed cut is \(e^{-gH}O_\Delta(it,\mathbf r)S|\Omega\rangle\) with \(g>0\), and the bra uses its adjoint. In the Euclidean Ward integral this translates the probe to \(x=(-g+it,\mathbf r)\) and the entire ket source history by \(-g\). The formation of the original state \(S|\Omega\rangle\) is fixed by its original relative source times. The two endpoints share the original spatial position and differ in \(t\). A separate control shifts only the probes, which also changes the source-to-probe gap. For a probe with unit vacuum two-point norm and dimension \(\Delta\), the conformal map from the lower Euclidean half-space to the unit ball is

\[
y(x)=e_0+\frac{2b(x-be_0)}{(x-be_0)^2}.
\]

Pair a ball ket with its spherical radial adjoint to get the coherent-state Gram kernel

\[
\langle z\mid w\rangle=(1-2\bar z\cdot w+\bar z^2 w^2)^{-\Delta}.
\]

At homogeneous degree \(n\) its angular part is \(C_n^{(\Delta)}(\hat z\cdot\hat w)\). In spherical harmonics orthonormal for normalized sphere measure, the Gram eigenvalues are

\[
k_{n\ell}=\frac12\int_{-1}^{1}C_n^{(\Delta)}(s)P_\ell(s)\,ds,
\qquad \ell=n,n-2,\ldots\ge0 .
\]

The factor \(1/(2\ell+1)\) relating the Legendre coefficient to \(k_{n\ell}\) follows from the addition theorem in this normalization. Let \(f_x(z)\) be the Ward overlap of the analytic bra coherent state with \(O_\Delta(x)S|\Omega\rangle\) for the compact shear history \(S|\Omega\rangle\). Expand \(f_x(\rho\hat z)=\sum_{n\ell m}\rho^n a_{n\ell m}(x)Y_{\ell m}(\hat z)\). Each coefficient is the overlap with an orthogonal descendant, weighted by \(\sqrt{k_{n\ell}}\). This gives the exact crossed read of the whole family,

\[
Q_\Delta=-2\,\operatorname{Im}\sum_{n,\ell,m}
\frac{\overline{a_{n\ell m}(x_1)}a_{n\ell m}(x_0)}{k_{n\ell}}.
\]

To get \(\partial_{t_1}Q_\Delta\), differentiate the later overlap before projecting. The same inverse applies to other overlaps when their separated Ward kernels are known, including a single stress with a different smearing. It does not supply the \(OOTT\) overlap of an ordered two-stress ket. [Radial quantization and descendant expansions](https://arxiv.org/abs/1303.1111) · [Ward source and metric-path terms](abjm-radar-probe-dictionary.md#evaluate-a-crossed-ward-contribution-on-the-original-sources)

## Bound the omitted descendants

Write \(D=1-2z_0+z^2\) for the ball coordinate denominator. The Euclidean point of the analytic bra is \(p(z)=be_0+2b(z-z^2e_0)/D\). The Ward expression in these coordinates contains two squared distances to \(p(z)\). Each takes the form

\[
(p(z)-s)^2=\frac{Q_s(z)}{D},\qquad
Q_s(z)=(be_0-s)^2(1-2z\cdot y(s)+z^2y(s)^2).
\]

The two distance exponents sum to \(\Delta\), so the factors of \(D\) cancel against the conformal factor of the coherent bra. The remaining inverse powers are those of \(Q_s\). Along \(z=\zeta\hat n\) with real unit \(\hat n\), the two factors of the quadratic are \(1-\zeta\lambda_\pm\) with \(\lambda_\pm\) eigenvalues of \((\hat n\cdot\sigma)(y(s)\cdot\sigma)\) in the Pauli matrices. Their moduli are at most the largest singular value of \(y(s)\cdot\sigma\), which is

\[
c(s)=\sqrt{|y(s)|^2+\sqrt{|y(s)|^4-|y(s)^2|^2}}.
\]

The code checks by rational comparisons that \(c(s)<0.58\) for both probe endpoints and both full compact source supports at the two fixed-ket regulators, using \(b=1.55\). For the probe-only control at \(g=0.85\) the smaller uniform bound is \(0.49\). For a real source point the maximum on each pulse support occurs at the largest Euclidean time magnitude and the largest source radius in that pulse. With \(\bar c\) the uniform bound and \(1<R<1/\bar c\), one has \(|Q_s|\ge |(be_0-s)^2|(1-R\bar c)^2\) on \(|\zeta|=R\). Thus the integrated Ward overlap and its endpoint-time derivative admit Cauchy bounds \(M_x(R)\) and \(M'_{x_1}(R)\), obtained by bounding the rational numerator and each denominator on that circle and using the absolute source integral. Explicit evaluated bounds and exact normalization ([archive reference 1](#research-archive-1))

For the two dimensions used here, \(k_{n\ell}\ge1/(2\ell+1)\). For \(\Delta=2\), factor the Gegenbauer generating kernel into the positive kernels of exponents \(1/2\) and \(3/2\). At the degree \(n-\ell\), the latter kernel's isotropic coefficient is 1 for even degree, since \(C_{n-\ell}^{(3/2)}=P'_{n-\ell+1}\). Multiplying by the degree-\(\ell\) Legendre component gives the stated lower bound. The remaining zonal positive coefficients add nonnegative weight. Multiplication by the positive exponent-one kernel preserves the bound for \(\Delta=3\). Cauchy's estimate and angular Parseval then give the omitted squared norm

\[
T_x(N)\le M_x(R)^2\sum_{n>N}(2n+1)R^{-2n}.
\]

The bound holds also for the differentiated vector with its own \(M'_{x_1}\). The resulting absolute errors in the cut and its derivative are bounded by \(2\sqrt{T_{x_0}T_{x_1}}\) and \(2\sqrt{T_{x_0}T'_{x_1}}\). This gives an exact convergent inverse for the fixed regulated projection. The bounds used in the current numerical panels are conservative and are kept separate from the observed refinement.

## Probe-only shift and refinement control

The first two runs use the compact pulse and signed pair profiles at the earlier crossed calculation's two boundary settings \((|\mathbf r|,t)=(0.25,0.40),(0.35,0.60)\). They shift only the probe, holding the Euclidean source times fixed in the Ward integral. This controls the implementation and tests the sensitivity to source-to-probe gap. The Cauchy Fourier transform recovers each homogeneous degree on real sphere directions. An independent spherical quadrature recovers all its harmonics. The exact Gegenbauer recurrence gives the positive Gram pivots. Summing the recovered coefficients also predicts the two original golden packet overlaps, which are computed independently from the Ward three-point function. The split golden solver replays the real level-zero and level-one coefficient records through \(109^8\), and the radix solve checks the exact rational level-one pivots \(4/3\) and \(2\). Baseline panels and golden replay ([archive reference 2](#research-archive-2)) · Preflight ([archive reference 3](#research-archive-3))

At \(g=0.85\), going from level 8 to level 14 and refining the source quadrature changes \(Q_\Delta\) by at most \(5.83\times10^{-13}\) across the eight rows. The largest absolute error in the held-out late golden packet overlap at level 14 is \(2.78\times10^{-15}\). The two-packet overlap forecast is a check of the projected wavefunction. The complete family has additional modes with a selection and normalization fixed by radial quantization.

The next CPU panel includes every descendant through level 18 and uses a denser compact-source quadrature. The changes from level 14 are at most \(2.34\times10^{-13}\) for \(Q_\Delta\) and \(2.86\times10^{-13}\) for its time derivative. The late packet overlap comparison is within \(3.43\times10^{-18}\). A separate finite-difference check of the differentiated Ward kernel at three analytic coherent-state points agrees within \(9.6\times10^{-12}\) relative to the largest derivative in each source panel. The table gives the first boundary setting at \(g=0.85\). Compute the two-packet entries directly from the Ward overlaps at the same regulator and the original packet Gram.

| Source | \(\Delta\) | Two-packet \(Q_\Delta\) | Level-18 \(Q_\Delta\) | Level-18 \(\partial_t Q_\Delta\) |
| --- | ---: | ---: | ---: | ---: |
| Compact pulse | 2 | \(-8.9339\times10^{-11}\) | \(1.7217\times10^{-9}\) | \(3.5580\times10^{-9}\) |
| Compact pulse | 3 | \(4.5700\times10^{-11}\) | \(1.5348\times10^{-9}\) | \(2.5268\times10^{-9}\) |
| Signed pair | 2 | \(-1.0927\times10^{-10}\) | \(9.1143\times10^{-10}\) | \(1.8944\times10^{-9}\) |
| Signed pair | 3 | \(3.2538\times10^{-11}\) | \(1.0435\times10^{-9}\) | \(1.7043\times10^{-9}\) |

At the same cutoff time and probe positions, the dimension-two level sum has the opposite sign to the two-packet projection for both original sources. Lowering the cut regulator to \(0.60\) increases the observed quadratic magnitude on each row and reverses the dimension-three derivative's sign at the second setting for both sources. This measures sensitivity to the regulator. The rigorous Cauchy tail bounds at level 18 range from about \(0.52\) to \(195\) on the quadratic cut, well above the \(10^{-9}\) values. They establish convergence of the analytic inverse and leave the limiting sign uncertified by this bound. Refinement, second regulator, and all raw rows ([archive reference 4](#research-archive-4)) · Refinement preflight ([archive reference 5](#research-archive-5))

## Repeat with the original source ket fixed

To test damping of the cut alone, translate every ket insertion by \(-g\), including each stress in the preparation, when evaluating the Ward overlap. Indeed Euclidean translation of the product gives \(e^{-gH}O_\Delta(it)S|\Omega\rangle=O_\Delta(-g+it)S(-g)|\Omega\rangle\). The same regulator acts on the bra. This is the convention used in the fixed-ket results below.

| Source at \((|\mathbf r|,t)=(0.25,0.40)\), \(g=0.85\) | \(\Delta\) | Two-packet \(Q_\Delta\) | Level-14 \(Q_\Delta\) | Level-14 \(\partial_tQ_\Delta\) |
| --- | ---: | ---: | ---: | ---: |
| Compact pulse | 2 | \(-7.8711\times10^{-13}\) | \(2.8347\times10^{-10}\) | \(5.9108\times10^{-10}\) |
| Compact pulse | 3 | \(3.0580\times10^{-12}\) | \(1.6700\times10^{-10}\) | \(2.8077\times10^{-10}\) |
| Signed pair | 2 | \(-1.0418\times10^{-12}\) | \(1.4809\times10^{-10}\) | \(3.0746\times10^{-10}\) |
| Signed pair | 3 | \(2.1946\times10^{-12}\) | \(9.6034\times10^{-11}\) | \(1.6065\times10^{-10}\) |

The same sign reversal relative to the dimension-two packet projection occurs with the prepared ket fixed. The largest late golden packet-overlap error in this panel is \(4.97\times10^{-16}\) absolute. Reducing \(g\) to \(0.60\) amplifies the quadratic estimates and again reverses the dimension-three derivative at the second setting for both sources. For example, the compact-pulse derivative becomes \(-3.6965\times10^{-10}\) there. The comparison changes both regulator and numerical resolution. It gives an observed dependence and leaves the physical cutoff removal open. At the stronger fixed-ket regulator the Cauchy bounds on the quadratic tail range from about 73 to \(2.31\times10^4\). A narrower tail bound or higher descendant resolution is needed to certify a sign. The normalized boundary coefficients depend on the stated regulator and endpoint prescription. Both fixed-ket panels and solver records ([archive reference 6](#research-archive-6)) · Fixed-ket preflight ([archive reference 7](#research-archive-7))

## Use the completed inverse in the curvature comparison

At a matched regulator let \(v_i=O_iS|\Omega\rangle\) and \(P_\Delta\) be this conformal-family projector, with \(N_i=\langle v_i,v_i\rangle\) and \(p_i=\langle v_i,P_\Delta v_i\rangle\). The complementary crossed response has absolute value at most \(2\sqrt{(N_1-p_1)(N_0-p_0)}\). Thus the full inclusive norms, or any sharper bounds on the unmeasured ports, suffice to bound this part of the omitted four-point cut. The archived positive radial level norms give the specific known projector contributions. Their numerical precision must be accounted for if used as lower bounds. The genuine cubic mixed cut also has overlaps with \(O_\Delta TT|\Omega\rangle\), which require mixed four-point data in the same smearing. Its complementary cross records, metric and detector contact terms, and the state-dependent map to the two relational bulk endpoints remain inputs to a finite-rank Ricci result. [Existing Gram bound for missing crossed records](abjm-finite-rank-cubic-theorem.md#certify-the-cross-records-needed-to-finish) · [Common-endpoint Ward subtraction and its scope](abjm-radar-stress-block.md)

## The first descendant normalization pole at 109

The Gegenbauer-to-Legendre connection coefficients give the closed form

\[
k_{n\ell}=
\frac{(\Delta)_{n-j}(\Delta-\tfrac12)_j}
     {j!(\tfrac32)_{n-j}},\qquad j=(n-\ell)/2 .
\]

Here \((a)_j\) is the rising factorial. This also gives the stronger real bound \(k_{n\ell}\ge1\) for dimensions two and three. The archived Cauchy bounds use the more conservative \(1/(2\ell+1)\). In base 109 the first nonintegral Gram pivot for either dimension occurs at \(n=\ell=54\), where \((3/2)_{54}\) first includes \(109/2\). Its valuation is \(-1\), and \(109k_{54,54}\) reduces to 55 and 14 for dimensions two and three. The exact recurrence agrees with the closed form through level 54, and an injected two-channel solve after multiplication by 109 recovers both records through \(109^4\) on the two golden branches. This determines the rescaling needed for an exact digit lift at that level. The real conformal-family norm remains positive. [Gegenbauer connection formula](https://dlmf.nist.gov/18.18.E16)

The dimensional continuation through level 110 gives the exact spinwise Gram extrema and all first-digit loss counts. Combining the 108- and 110-point phase clocks with the Hasse inverse repairs the higher angular bands. A real minimax Cayley recentering also tightens the fixed-ket Cauchy bound and predicts cutoffs on both original preparations at three regulator strengths. Clock repair, Cayley transfer and saved forecasts ([archive reference 8](#research-archive-8))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_radial_ward.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-7098b25fb8ea/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-7098b25fb8ea/preflight.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-3ae58c0086c7/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-3ae58c0086c7/preflight.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-d2d5ec69d22c/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-d2d5ec69d22c/preflight.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/abjm-radar-golden-cayley.md`
