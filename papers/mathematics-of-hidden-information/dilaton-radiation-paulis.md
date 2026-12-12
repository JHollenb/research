# Radiation Pauli operators in quantum dilaton gravity

The finite-box Verlinde–Verlinde scattering matrix gives explicit radiation representatives of both diary quadratures. The code uses two descendants with the same total energy and the same flavor label. Their outgoing states coherently mix one- and three-particle sectors. At $\mu=2$ the full outgoing matter decodes the reference qubit exactly. Restriction to the physical right zero-mode branch gives exact recovery on receipt with probability $3.48733\times10^{-6}$. The RST diary in the missing affine interval gives zero Pauli operators on ordinary outgoing matter. A pair of reference-swap observables gives a test of whether an extended gravitational radiation channel closes that gap. [Native finite-box scattering, Eqs. 5.24 and 5.33–5.35](https://arxiv.org/pdf/hep-th/9304128#page=34) · [Continuum RST diary](rst-diary-radiation.md)

## Construct the operators in physical outgoing modes

Use the weight-one primary of a fixed scalar flavor $i$ and its level-two Virasoro descendants in the $N=24$ finite-box quantization. The two states both have total weight 3 and the same $SO(24)$ vector index. In the physical dressed outgoing oscillator notation of the source, they are

$$
|e\rangle=\frac{1}{2\sqrt{13}}\sum_{j=1}^{24}(B^j_{-1})^2B^i_{-1}|\Omega\rangle,
\qquad |f\rangle=\frac{1}{\sqrt{3}}B^i_{-3}|\Omega\rangle.
$$

The norm of the numerator in $e$ is $\sqrt{6+23\cdot2}=\sqrt{52}$, since the $j=i$ term is the three-quanta state of one species and the other terms are orthogonal two-plus-one states. The outgoing cross operator is the bounded rank-one observable

$$
E=|e\rangle\langle f|
=\frac{1}{2\sqrt{39}}\left[\sum_j(B^j_{-1})^2\right]B^i_{-1}|\Omega\rangle\langle\Omega| B_3^i.
$$

Thus the outgoing matter subspace has the occupation read $Z_m=|e\rangle\langle e|-|f\rangle\langle f|$ and the coherent reads $X_m=E+E^\dagger$ and $Y_m=-i(E-E^\dagger)$. These act on the dressed out modes from the scattering construction. They access both the one- and three-particle amplitudes at the same total energy.

Write $U(\mu)$ for the matter factor in Eq. 5.34. Its entries are $\lambda,\nu,\nu,-\bar\lambda\,\nu/\bar\nu$ in row order. The equation is symmetric in the matter indices, so its action on incoming coefficient columns has the same matrix. The native quantum scattering block is

$$
V_\mu|\psi\rangle=|\zeta_\mu\rangle\otimes U(\mu)|\psi\rangle,\qquad
|\zeta_\mu\rangle=\sum_{b=\pm}S^b_+(3/\mu)|b\rangle .
$$

The branch state $|\zeta_\mu\rangle$ is independent of the diary because both rails have weight 3. On the outgoing matter subspace the diary operators are

$$
X_{\rm out}=U X U^\dagger,\qquad Y_{\rm out}=U Y U^\dagger,\qquad
Z_{\rm out}=U Z U^\dagger.
$$

Each is a real linear combination of $X_m,Y_m,Z_m$. At $\mu=2$, in that order, the coefficient rows for $X_{\rm out}$ and $Y_{\rm out}$ are $(0.998847,0.045459,0.015429)$ and $(-0.045459,0.792376,0.608336)$. The native probability for a single weight-three quantum to scatter into the three-quanta rail is $|\nu|^2=0.103235$ on receipt. The Pauli products and compression through $V_\mu$ follow from $U^\dagger U=I$. The exact decoder applies $U^\dagger$ to the matter subspace and discards the independent zero mode. Number populations alone give a rank-one linear read on the traceless diary operators. Complete dephasing between $e$ and $f$ preserves those populations for every input and reduces optimal conditional Bell fidelity to $1/2$. [Physical dressed out oscillators, source §3.2](https://arxiv.org/pdf/hep-th/9304128#page=11) · [Descendant scattering, source §5.4](https://arxiv.org/pdf/hep-th/9304128#page=34)

The species encoding used for the RST diary also has a finite-box counterpart on the two equal-weight primary rails $B^1_{-1}|\Omega\rangle$ and $B^2_{-1}|\Omega\rangle$. Equation 5.31 acts identically on the matter coefficients for these two flavors. With $F=B^1_{-1}|\Omega\rangle\langle\Omega|B^2_1$, the exact outgoing observables on these primary rails are $F+F^\dagger$ and $-i(F-F^\dagger)$. The descendant pair above tests a different encoding, with the entire flavor label held fixed and with nontrivial scattering between the two matter rails. [Primary scattering, Eq. 5.31](https://arxiv.org/pdf/hep-th/9304128#page=33)

## Keep the right-branch probability

The right exterior projection of this quantization is $S^-_+$, with the incoming state on the $+$ branch. From Eq. 5.24 and $|\Gamma(1/2+is)|^2=\pi/\cosh(\pi s)$, its squared norm is

$$
\eta_\mu=\frac{1}{1+\exp[2\pi(\mu/2+2/\mu)]}.
$$

The maximum of $\eta_\mu$ on this fixed weight-three code occurs at $\mu=2$. Completing the projected read with an erasure flag gives the channel $\eta_\mu U\rho U^\dagger \oplus (1-\eta_\mu)\operatorname{Tr}(\rho)|\mathrm{erase}\rangle\langle\mathrm{erase}|$. Thus $X_{\rm out}$ and $Y_{\rm out}$ give the exact right-branch Pauli reads on receipt and have zero extension on erasure. The best unconditional Bell fidelity is $\eta_\mu+(1-\eta_\mu)/4=0.2500026155$ at $\mu=2$. The physical right projection and the complete matter read describe different access to the native S matrix. The source proves finite-box unitarity on the full zero-mode space and specifies a separate right projection for the exterior interpretation. The finite-box weight-three calculation does not take the infinite-volume limit at fixed scattering frequency, which would require following growing mode labels. [Zero-mode amplitudes and projection, source §5.3](https://arxiv.org/pdf/hep-th/9304128#page=31) · [Scope of the projection, source §6](https://arxiv.org/pdf/hep-th/9304128#page=36)

## Recover the same operators from a radiation channel

For a regulated radiation channel $\mathcal N$, use three equal-energy diary preparations
$$
\rho_j=\frac{I+\cos\theta_jX+\sin\theta_jY}{2},\qquad
\theta_j=2\pi j/3,\qquad R_j=\mathcal N(\rho_j).
$$
The three output density operators specify the required signed responses:
$$
G=\frac23\sum_jR_j=\mathcal N(I),\qquad
B_X=\frac43\sum_j\cos\theta_jR_j=\mathcal N(X),\qquad
B_Y=\frac43\sum_j\sin\theta_jR_j=\mathcal N(Y).
$$
The adjoint of the Petz decoder at input $I/2$ gives $\widehat X=G^{-1/2}B_XG^{-1/2}$ and $\widehat Y=G^{-1/2}B_YG^{-1/2}$ on the support of $G$. These are bounded contractions because $-G\le B_X,B_Y\le G$. This inverse needs coherent output operators at a fixed cut. For the known RST outgoing algebra, all three $R_j$ are identical, so the two reconstructed operators vanish exactly, including at the post-island candidate cut $u=17.48768$. For the quantum dilaton-gravity S matrix the three-phase read recovers the direct operators and preserves all reference correlations on the full matter output. [Petz reconstruction on radiation, §3](https://arxiv.org/html/1911.11977v2#S3) · [RST cut and orbital support](rst-diary-radiation.md#island-entry-of-the-same-diary)

Changing the relative incoming rail phase by $\pi$ replaces $U$ by $UZ$. This leaves the two basis-state outputs and the spectra on every input with a reference unchanged. Indeed the old and new channels differ by an output conjugation by $UZU^\dagger$. The signed $X$ and $Y$ matrices both reverse. The mixed spectra can certify recoverability while leaving these two signs undetermined for the radiation apparatus.

## Two replica observables test exact recovery

For any channel with a Stinespring environment $E$, apply it to half a normalized Bell pair with untouched reference $A$. Let $J_{AR}$ be the output, $\bar\rho_R=\mathcal N(I/2)$, and $\bar\rho_E$ the complementary output on $I/2$. The entire $ARE$ state is pure. Consequently the two purities measured by swapping $R$ or $AR$ on two identical copies obey
$$
\delta_2
=\operatorname{Tr}(\bar\rho_R^2)-\tfrac12\operatorname{Tr}(J_{AR}^2)
=\left\|J_{AE}-\tfrac12 I_A\otimes\bar\rho_E\right\|_2^2.
$$
Equality follows by expanding the squared Hilbert–Schmidt norm and using the equality of complementary purities for a pure state. The exact zero condition is decoupling and hence exact recovery. Equivalently, the ratio $\operatorname{Tr}J_{AR}^2/\operatorname{Tr}\bar\rho_R^2$ is $2$ for an exactly recoverable diary and $1/2$ for a replacement channel. These are identities for a specified type-I regulation with a quantum reference. Approximate use requires control of the complementary tail. For a spectral projection of $\bar\rho_E$ of rank $r$ and discarded probability $t$, compression to $A$ times that projection and the gentle-measurement inequality give a trace-distance bound $\frac12\sqrt{2r\delta_2}+\sqrt t+t/2$. A matched control with 10% coherent receipt and a maximally mixed failed output of dimension $109^2$ has purity ratio $1.97982$ and optimal Bell fidelity $0.325$.

In a replica calculation with a factorized spectator, leaving the diary off the sewing gives factors $1$ and $1/2$ in the $R$ and $AR$ swaps. Including the entire diary in the sewing gives factors $1/2$ and $1$. For an ansatz with only two common nonnegative weights $W_d,W_i$, this produces $P_R=W_d+W_i/2$, $P_{AR}=W_d/2+W_i$, and $\delta_2=3W_d/4$. Actual gravitational weights and allowed geometries require a global calculation with the specified asymptotic observables. The RST replica result derives the local extremality equation near $n=1$ for the eternal geometry. The corresponding global two-copy saddle and its signed diary insertions for the evaporating geometry are missing inputs. The two swaps specify a concrete target for that saddle. Constructing a particular radiation operator in an asymptotic basis also requires the signed matrices $B_X,B_Y$. Recent work on the related CGHS model gives a commutativity obstruction for reconstructing noncommuting infalling operators in the one-sided radiation algebra. [Local RST replica result, Appendix A](https://arxiv.org/html/2004.13857#A1) · [Algebraic complementarity](https://arxiv.org/html/1510.06672#S4) · [CGHS asymptotic algebra](https://doi.org/10.1103/v9p8-v97c)

## Bound decoding fidelity with positive integer replicas

Take the complete regulated radiation channel, with flags retained, and put $R=\mathcal N(I/2)$ and $B_P=\mathcal N(P)$ for a diary Pauli $P$. The normalized Pauli transfer of the Petz decoder with prior $I/2$ is

$$
t_P=\frac14\operatorname{Tr}(B_PR^{-1/2}B_PR^{-1/2}),\qquad
F_{\rm Petz}=\frac{1+t_X+t_Y+t_Z}{4}.
$$

Inverses act on the support of $R$. The expression is nonnegative, and $t_P\le d_P=\|B_P\|_1/2$ since $-2R\le B_P\le2R$. For the reverse bound use the sign of $B_P$ in the trace norm and apply Hilbert–Schmidt Cauchy–Schwarz to $R^{1/4}\operatorname{sgn}(B_P)R^{1/4}$ and $R^{-1/4}B_PR^{-1/4}$. Their squared norms are at most 1 and exactly $4t_P$, respectively, so $d_P^2\le t_P$. The overlap of the decoded Choi state with $(I\otimes Z)|\Phi\rangle$ is $(1-t_X-t_Y+t_Z)/4\ge0$. Thus two calibrated quadratures already give

$$
F_{\rm Petz}\ge \max\left(\frac{1+t_X+t_Y}{4},\frac{t_X+t_Y}{2}\right)
\ge\max\left(\frac{1+d_X^2+d_Y^2}{4},\frac{d_X^2+d_Y^2}{2}\right).
$$

These bounds include erasures and do not depend on the radiation Hilbert-space dimension. [Near-optimal transpose recovery](https://arxiv.org/abs/quant-ph/0004088) · [Complementary-basis tests of entanglement recovery](https://arxiv.org/abs/2609.38168)

### Two and four copies

In the eigenbasis of $R$, with eigenvalues $\lambda_i$, the marked moments

$$
m_{P,k}=\operatorname{Tr}(B_PR^kB_PR^k)=\sum_{ij}|(B_P)_{ij}|^2(\lambda_i\lambda_j)^k
$$

measure a positive distribution of $z=\lambda_i\lambda_j$ supported in $(0,\|R\|_\infty^2]$ when $m_{P,0}>0$. With normalized Bell outputs, $m_{P,k}/4$ is measured by a cycle of $2k+2$ radiation copies, with $P^T$ inserted on each of two references separated by $k$ unmarked copies each way. The partial reference trace inserts $B_P/2$ at a marked copy and $R$ elsewhere. The ordinary marked two-copy swap is the $k=0$ case. For $k=1$ one unmarked copy sits between each pair of marks.

The decoder reads the $z^{-1/2}$ moment of this same distribution divided by 4. Convexity gives the dimension-free bound

$$
t_P\ge \ell_P=\frac{m_{P,0}}{4}\sqrt{\frac{m_{P,0}}{m_{P,1}}},\qquad F_{\rm Petz}\ge\frac{1+\ell_X+\ell_Y+\ell_Z}{4}.
$$

Set $\ell_P=0$ when $m_{P,0}=0$. A nonzero $m_{P,0}$ requires $m_{P,1}>0$ and $m_{P,0}^3\le16m_{P,1}$ since $t_P\le1$. These are consistency checks on the regulated replica values. Equality in the convexity bound holds when the products $\lambda_i\lambda_j$ are constant on the support of the mark. An ideal coherent branch with a single value of this product can saturate the bound even if the erasure output has an unrelated spectrum. [Gravitational replicas for the Petz map](https://arxiv.org/html/1911.11977v2#S3.SS4)

For a longer sequence, let $\Lambda\ge\|R\|_\infty$ and expand $z^{-1/2}=\Lambda^{-1}\sum_{n\ge0}\binom{2n}{n}4^{-n}(1-z/\Lambda^2)^n$. On the positive moment distribution the partial sums give increasing lower bounds converging to $t_P$. Each term uses only the integer marked moments through $k=n$, by the binomial theorem. The two- and four-copy convexity bound adapts to small eigenvalues more quickly in the rare-receipt replay. The integer bounds apply to consistently normalized moments of the same channel. A path integral computing ensemble moments would need a separate statement of which channel or average the bound concerns.

### A sharp six-copy bound with a spectral cap

Use \(m_k=m_{P,k}\) for one fixed Pauli mark, and let \(b\ge\|R\|_\infty^2\) be an upper bound on the spectral products in its positive marked measure. Six copies provide \(m_2\), with the two reference marks separated by two unmarked copies in each direction. The unmarked six-cycle gives \(\operatorname{Tr}R^6\), so \(b=(\operatorname{Tr}R^6)^{1/3}\) is an available cap from the same replica depth. The cap \(b=1\) needs no additional measurement.

For \(m_0>0\), let \(\mu=m_1/m_0\) and \(\nu=m_2/m_0\). If the variance is zero the marked measure is concentrated at \(\mu\) and \(t_P=m_0/(4\sqrt\mu)\). Otherwise \(0<\mu<b\), and set

$$
x=\frac{b\mu-\nu}{b-\mu},\qquad q=\frac{\mu-x}{b-x}.
$$

The two-point probability measure \((1-q)\delta_x+q\delta_b\) matches the normalized first two moments. Indeed \(x=\mu-(\nu-\mu^2)/(b-\mu)>0\) since the marked measure has positive products \(z\) and \(\mu<b\); the integral of \(z(b-z)\) is strictly positive. Then \(x<\mu<b\) and \(0<q<1\). The second moment follows from the vanishing integral of \((z-x)(z-b)\) in the two-point rule.

For \(f(z)=z^{-1/2}\), take the quadratic polynomial \(H\) interpolating \(f,f'\) at \(x\) and \(f\) at \(b\). Hermite's remainder has the sign of \(f'''(\xi)(z-x)^2(z-b)\), which is nonnegative on the physical support. Integrating the polynomial and using the matched moments gives

$$
t_P\ \ge\ \frac{m_0}{4}\left(\frac{1-q}{\sqrt x}+\frac{q}{\sqrt b}\right).
$$

The two-point rule attains the bound in the class of positive measures on \((0,b]\) with the three specified moments. The four-copy Jensen bound is weaker or equal by convexity on the two-point rule. A noisy replay can freeze an interior interpolation node and the conservative cap, then use the linear certificate \((H_0m_0+H_1m_1+H_2m_2)/4\) with errors weighted by \(|H_k|/4\). This is right-endpoint Gauss–Radau quadrature for the marked measure. [Moment quadrature background](https://web.stanford.edu/class/cme324/mmq2.pdf)

On the archived finite-box channels, each nonzero mark is already supported at one spectral product, so the new and old bounds coincide. Ordinary RST gives \(F_{\rm Petz}=1/4\). As a nondegenerate control, the qubit amplitude-damping channel at damping probability \(0.7\) gives a four-copy lower bound \(0.47847473\), while the six-copy lower bound with the unmarked cap is \(0.50415421\), above the separable Bell threshold. The exact Petz fidelity is \(0.50415966\). The proof gives a stronger decoder test once the native normalized moments are available. Code ([archive reference 1](#research-archive-1)) · Moment and fidelity replay ([archive reference 2](#research-archive-2))

### Two copies with a spectral tail bound

Put $H=R^{-1/2}B_PR^{-1/2}/2$ on the support of $R$, so $H$ is a Hermitian contraction. Define the two-copy defect $\Delta_P=\operatorname{Tr}R^2-m_{P,0}/4$ and the small-eigenvalue mass $\tau(a)=\sum_{\lambda_i<a}\lambda_i$. Then

$$
1-t_P\le\Delta_P/a+\tau(a)\qquad(a>0).
$$

In the eigenbasis of $R$, $1-t_P$ is the sum of $\sum_i\lambda_i(1-\sum_j|H_{ij}|^2)$ and $\tfrac12\sum_{ij}(\sqrt{\lambda_i}-\sqrt{\lambda_j})^2|H_{ij}|^2$. The defect $\Delta_P$ has the same expression with $\lambda_i$ replaced by $\lambda_i^2$. For $\lambda_i\ge a$ the first term is bounded by its squared-weight version divided by $a$. For pairs with at least one eigenvalue $\ge a$, divide the squared difference by $(\sqrt{\lambda_i}+\sqrt{\lambda_j})^2\ge a$. The remaining terms sum to at most $\tau(a)$ by using the contraction row bounds. Exact $\Delta_P=0$ thus suffices for $t_P=1$ even without a spectral gap. For estimates away from equality, either this tail bound or the four-copy moment gives a quantitative calibration. The inequality held for all 1,536 tested channel, Pauli and spectral-threshold combinations.

For an exact qubit carried alongside an independent maximally mixed spectator of dimension $D=109^e$, $m_{P,0}=2/D$ and $m_{P,1}=1/(2D^3)$. At $e=2$ the four-copy moment is only $2.98134\times10^{-13}$ even though $t_P=1$. Dividing each moment by $\operatorname{Tr} R^{2k+2}$ gives 4 at each depth and cancels the spectator factor. This illustrates the absolute precision needed for unnormalized moments and a calibration when spectator factorization itself has been established.

### Test the bounds on the native channels

| Complete output at $\mu=2$ where applicable | Two- and four-copy lower bound | Direct Petz replay |
| --- | ---: | ---: |
| Full finite-box matter | 1 | 1 |
| Right branch with its erasure flag | 0.250002615498 | 0.250002615498 |
| Dephased finite-box matter | 0.5 | 0.5 |
| Ordinary RST replacement | 0.25 | 0.25 |
| 10% coherent receipt and a $109^2$-dimensional mixed failure | 0.325 | 0.325 |

For the last row $m_{P,0}=2(0.1)^2$ and $m_{P,1}=(0.1)^4/2$ for each Pauli. The marked modes therefore retain the erasure probability even with an unmarked purity ratio of 1.97982. A replay on 64 additional complex Stinespring channels gave a strict convexity bound on every row and increasing lower bounds through order 64. The ordinary RST matter channel gives zero for every marked moment. A connected contribution at the same physical radiation cut must be derived before these inequalities can test microscopic RST recovery. Native scattering and controls ([archive reference 3](#research-archive-3)) · [RST diary and cut](rst-diary-radiation.md#island-entry-of-the-same-diary)

### Check whether the copies share an unobserved label

If a gravitational computation averages normalized moments for channels $\mathcal N_\alpha$ with a common hidden label $\alpha$ on all replicas, the averaged moments still supply a lower bound on the average fidelity of the individual Petz decoders. Use the sum of the positive spectral measures before applying convexity, which gives $\mathbb E_\alpha t_P(\alpha)\ge (\mathbb E_\alpha m_{P,0})^{3/2}/[4\sqrt{\mathbb E_\alpha m_{P,1}}]$. An observer without the label instead receives the channel $\bar{\mathcal N}=\mathbb E_\alpha\mathcal N_\alpha$. By multilinearity of the marked cycles, its moments are those of independent draws on all copies. Already at two copies the discrepancy is

$$
\mathbb E_\alpha\operatorname{Tr}(B_P(\alpha)^2)-\operatorname{Tr}\big[(\mathbb E_\alpha B_P(\alpha))^2\big]
=\mathbb E_\alpha\|B_P(\alpha)-\mathbb E_\beta B_P(\beta)\|_2^2.
$$

Apply 109 equally spaced phases to the diary's second rail and withhold the phase label. Each unitary member has the ideal marked moments and a perfect decoder with its label. The average keeps the populations, cancels the signed transverse contrasts and has optimal Bell fidelity $1/2$. The uniform four-Pauli ensemble similarly has perfect individual channels and a replacement average with fidelity $1/4$. We checked both mixed-copy moments directly. Thus a connected replica moment is sufficient for the lower bound on a specified channel only when the preparation and normalization identify that channel. In particular, shared hidden phases can produce nonzero marked swaps even if the ordinary one-copy signed response vanishes. A native signed phase calibration or independent-copy moments distinguish these cases. [Replica averaging and factorization](https://arxiv.org/html/1911.11977v2#S2.SS3)

## Test species-population recovery on the base-109 golden bank

For the two identical spectator species, $U_\theta=e^{-i\theta Y}$ mixes the rails and rotates the $XZ$ Bloch plane through $2\theta$. Suppose the full radiation channel $\mathcal N$ is covariant under this action with an action on its actual output algebra, including its flags. Then $d_Z=d_X$ under continuous rotations. The Petz transfers satisfy $t_Z=t_X$, and the two-quadrature bound gives

$$
F_{\rm Petz}\ge\max\left(\frac{1+2d_Z^2}{4},d_Z^2\right).
$$

One perfect species-population contrast, $d_Z=1$, therefore suffices for exact coherent recovery. The exact statement already holds for covariance under any rotation carrying $Z$ to a nonparallel Pauli direction. A perfect output statistic for $Z$ intertwines $Z$ under a Stinespring dilation, so the complementary observables commute with $Z$. Covariance and the second perfect statistic give commutation with the second Pauli, hence the complement is scalar on the diary. The symmetry of the complete microscopic radiation channel is part of the hypothesis. The known chiral RST currents still give $d_Z=0$.

The golden matrix from the base-109 map supplies a finite set of phase addresses for testing this symmetry. With $p=109$, take the golden eigenvalue obtained by squaring the lift of the root $11$ of $x^2-x-1=0$ modulo $p$. Its 54th power is $1+55p$ modulo $p^2$. The principal phases therefore have addresses $55j\bmod p$ for $j=0,\ldots,p-1$. Set $\theta_j=\pi(55j\bmod p)/p$. The bank spans every Bloch direction $2\pi j/p$ in the plane and includes address 27 at golden tick $54\cdot54=2916$. That address and zero give a two-row contrast matrix with condition number $1.01451582$. The address construction prepares physical rail rotations. The complete outputs supply the signed read. [Golden phase construction](109-dimensions-and-quadratic-recovery.md) · Phase-bank replay ([archive reference 4](#research-archive-4))

The bank also gives a covariance-independent control. For any entanglement-breaking channel, the mean trace-distance contrast over the $p$ directions is at most $1/[p\sin(\pi/(2p))]=0.636641808032176$. A qubit POVM can be written as effects $w_\alpha(I+\mathbf r_\alpha\cdot\boldsymbol\sigma)$ with $\sum_\alpha w_\alpha=1$, $|\mathbf r_\alpha|\le1$. Preparing the output from its classical outcome cannot increase trace distance. Thus each directional contrast is at most $\sum_\alpha w_\alpha|\mathbf r_\alpha\cdot\mathbf n_j|$. For odd $p$, the maximum sum of absolute projections onto the $p$ unit directions is $\csc(\pi/(2p))$, obtained by summing the equispaced unit vectors with the signs of their projections. The equally spaced planar POVM that stores its outcome in orthogonal records attains the bound. The full finite-box channel has mean 1, the flagged right branch gives $3.48733019\times10^{-6}$, and ordinary RST gives zero. Dephased finite-box matter has $d_Z=0.79352941$ yet mean $0.50526725$. That control shows why one needs covariance or the full phase bank to use the classical threshold.

The symmetry also reduces the marked replicas. For $M_k=\operatorname{Tr}[(J_{AR}(I_A\otimes R^k))^2]$, set $U_k=\operatorname{Tr}R^{2k+2}$. The Pauli expansion of the normalized Choi state gives $M_k=U_k/2+\sum_P m_{P,k}/8$. Covariance makes the real symmetric $XZ$ moment block scalar, so $m_{X,k}=m_{Z,k}$, and then

$$
m_{Y,k}=8M_k-4U_k-2m_{Z,k}.
$$

Already the cyclic order-109 rotations suffice for this quadratic identity. Thus at $k=0,1$ a single species-marked cycle per depth, together with the mixed reference swaps and unmarked cycles, determines the three transfers' lower bounds. At $k=0$, exact equality $m_{Z,0}/4=U_0$ alone implies exact Petz recovery under covariance by the two-copy defect bound and Bell positivity. These tests specify what to measure on microscopic RST. A signed population response or the normalized marked swap on that physical output is still missing.

## Run the mixed read at the evaporating RST cut

Keep the original $M=P=8$, incoming support $K=[15.8,16.2]$, and retarded cut $u=17.48768207103949$. On each identical spectator species use the compact canonical pair $(f,zf)$ with $z$ the centered support coordinate, $f\propto e^{-1/(1-z^2)}$ for $|z|<1$, and $\int f^2dz=1$. The physical pullback of outgoing current smearings ends at $v=-3.46573590597738$. Its symplectic projection on the diary is identically zero by disjoint support. For the same packet at $K-20$, both canonicals transport to $u\in[-2.16005133,-1.15540090]$. Direct integration in $u$ reproduces their unit symplectic product within $9\times10^{-15}$. This isolates packet visibility from phase preparation. [Matched ray map and diary](rst-diary-radiation.md#the-reflected-ray-map) · Mixed-read replay ([archive reference 5](#research-archive-5))

Use the 109 golden addresses in each of the $XZ$ and $XY$ planes. For a two-rail one-occupation density matrix $\rho$ the expectation of the displacement $D(\alpha)$ is $e^{-\|\alpha\|^2/2}(1-\alpha^\dagger\rho\alpha)$. Any other accessible Weyl components multiply it by their common complementary characteristic function under the localized swap preparation. Choose $\alpha=\sqrt2\,|P+\rangle$ for access to a pure pair of diary canonicals. The measured signed harmonic is then $-e^{-1}$ for $P=X,Y,Z$, and the reconstructed trace-distance contrasts are one. The ordinary outgoing diary gives zero in both planes because its projected displacement is zero for every outgoing smearing. The escaping packet and the enlarged island algebra at the same cut yield the three nonzero harmonics. They decode the reference with Bell fidelity one. Ordinary outgoing RST yields $1/4$. [Same-diary island entry](rst-diary-radiation.md#island-entry-of-the-same-diary) · Signed Weyl replay ([archive reference 6](#research-archive-6))

The two-copy version makes the quadratic mixed difference directly. If $R_j$ is the radiation state for address $j$, define $K(j,k)=\operatorname{Tr}(R_jR_k)$ from a swap of independently prepared inputs. Then

$$
K(j,k)-K(j,0)-K(0,k)+K(0,0)=\operatorname{Tr}[(R_j-R_0)(R_k-R_0)].
$$

For a fixed factorized sewing with untouched background, divide $K$ by its background swap. With the diary traced out the kernel is constant. With the diary sewn the kernel is $(1+\cos(\theta_j-\theta_k))/2$, including its constant diagonal. The mixed difference divided by 109 has exactly two nonzero eigenvalues $3/4,1/4$. Indeed it is the Gram matrix of the rows $(\cos\theta_j-1,\sin\theta_j)$ with prefactor $1/(2\cdot109)$. Independent phase preparations and the four-cell difference remove the phase-blind diagonal. [Pauli and cross-copy identities](#two-replica-observables-test-exact-recovery) · Mixed swap replay ([archive reference 5](#research-archive-5))

Only two relative offsets per replica depth are needed to get a decoder bound, even without covariance. With the $XZ$ preparations, let $R$ be the uniformly averaged output and define

$$
A_k(s)=\frac1{109}\sum_j\operatorname{Tr}[R_jR^kR_{j+s}R^k],\qquad k=0,1.
$$

The jump $s=1$ among the golden addresses means 54 ticks of the original map, which adds 55 mod 109. Its rotation is as close to a half-turn as the odd register allows. Put $\gamma=1+\cos(\pi/109)$ and $\Delta_k=A_k(0)-A_k(1)$. Character orthogonality gives $\Delta_k=\gamma(m_{X,k}+m_{Z,k})/8$. Equivalently $\Delta_k$ is the mean square of $R_j-R_{j+1}$ in the quadratic form $\operatorname{Tr}(B R^k B R^k)$, divided by two. Pooling the two positive Pauli spectral measures in the integer-replica bound gives

$$
q=\frac{\Delta_0^{3/2}}{\gamma\sqrt{\Delta_1}}\le\frac{t_X+t_Z}{2},\qquad
F_{\rm Petz}\ge\max\left(q,\frac{1+2q}{4}\right),
$$

with $q=0$ if $\Delta_0=0$. Thus four relative-offset averages suffice and the two-copy kernel can be measured without the full $109\times109$ array. The null replacement and exact receipt controls give $q=0$ and $q=1$. The finite-box right branch gives $q=3.48733019\times10^{-6}$ with erasures included. The dephased finite-box control, which breaks the assumed flavor covariance, remains below the Bell threshold with the averaged test. Apply the bound to normalized moments of the same physical channel with independent preparation labels. [Integer-moment bound](#two-and-four-copies) · One-step swap replay ([archive reference 5](#research-archive-5))

There is an exact two-copy criterion. Writing $s=(m_{X,0}+m_{Z,0})/8$, the aligned overlap is $A_0(0)=\operatorname{Tr}R^2+s$ and the one-step overlap is $A_0(1)=\operatorname{Tr}R^2-s\cos(\pi/109)$. Each Pauli moment satisfies $m_{P,0}/4\le\operatorname{Tr}R^2$, so the ratio obeys

$$
\sin^2(\pi/218)\le\frac{A_0(1)}{A_0(0)}\le1.
$$

The lower endpoint occurs exactly when both Pauli defects vanish. By the two-copy defect identity this implies exact coherent recovery and gives an explicit Petz decoder. Exact recovery also implies both defects vanish, so the criterion is an equivalence. At the upper endpoint the two tested signed responses vanish. The exact test uses two relative-offset averages with a common normalization. In the factorized two-topology model, $A_0(0)=W_d^{(2)}+W_i^{(2)}$ and $A_0(1)=W_d^{(2)}+\sin^2(\pi/218)W_i^{(2)}$, so the same two numbers isolate the two weights. A numerical value close to the lower endpoint still needs the four-copy or spectral-tail bound to quantify fidelity. [Two-copy defect and spectral tail](#two-copies-with-a-spectral-tail-bound)

The two-weight interpretation requires the topology model. For any fixed qubit channel the phase average gives $A_0(j)=p+s\cos\theta_j$, with $p=\operatorname{Tr}R^2$ and $s$ as above. Equivalently, it is a constant $p-s$ plus $2s$ times $(1+\cos\theta_j)/2$. A depolarizing qubit channel with Pauli contraction $\lambda\in[0,1]$ has $p=1/2$ and $s=\lambda^2/2$, and realizes the entire allowed ratio interval using ordinary quantum noise. The endpoint still certifies recovery, while inferring the contributions of the RST disk and annulus requires an independent calculation of the geometry and topology sum. [Topology normalization in RST](rst-reflecting-replica.md#integrate-the-affine-exterior-with-the-neumann-ward-source)

This also evaluates the insertions on the two fixed local sewings. If the diary lies wholly on the identity part of the seam, every traceless reference mark vanishes. If it lies wholly on the permuted part, the cyclic permutation restricts to the ordinary diary swap or cycle. Normalizing each marked reference insertion to $P^T$ on a Bell pair then gives $\operatorname{Tr}[(P/2)^2]=1/2$ on two copies and $\operatorname{Tr}[(P/2)(I/2)(P/2)(I/2)]=1/8$ on four copies, relative to that sewing's background. For normalized background contributions $W_i^{(2)},W_i^{(4)}$ of the fully included sewing, the two input moments for the Petz bound are therefore $m_{P,0}=2W_i^{(2)}$ and $m_{P,1}=W_i^{(4)}/2$ in this two-topology factorization. If these weights are positive moments of one physical radiation channel, $t_P\ge (W_i^{(2)})^{3/2}/\sqrt{W_i^{(4)}}$. The punctured RST construction provides a bulk geometry for testing such a sewing. It still needs a matched observer boundary, physical wall and shock to determine the weights and identify the channel. [Punctured sewing and its exterior conditions](rst-reflecting-replica.md#close-the-punctured-periods-with-the-original-neumann-source)

## Separate the Euler weight from partially connected replicas

Take the Euclidean disk normalization used for the RST topology comparison. An orientable surface with $n$ external boundaries, $c$ components and total genus $G$ has $\chi=2c-2G-n$. Dividing by $n$ single-copy disks shifts the exponent in $e^{s_0\chi}$ to $-2(n-c+G)s_0$. This uses one external circle per copy and a disk-only single-copy denominator. The corresponding identity applies to a real-time contribution if the action and contour implement this Euler weighting. Write $z=e^{-2s_0}$. The fully connected genus-zero two- and four-copy contributions scale as $z$ and $z^3$. Their ratio in the Petz bound, $(m_{P,0})^{3/2}/(4\sqrt{m_{P,1}})$, therefore cancels $z$ exactly when those connected contributions give the physical marked moments. The same cancellation holds for the pooled golden differences $\Delta_0,\Delta_1$. If the positive unnormalized background amplitudes are $e^{-I_2}$ and $e^{-I_4}$ and the single copy is $e^{-I_1}$, the logarithm of the connected ratio is $(I_4-3I_2+2I_1)/2$. This fixes the combination to evaluate with the same regulator, source and cut at all depths. It is insensitive to any affine function of $n$ added to the $I_n$. [RST disk and annulus convention](rst-reflecting-replica.md#integrate-the-affine-exterior-with-the-neumann-ward-source) · [Euler weighting in JT](https://arxiv.org/html/1903.11115) · [Normalized real-time replicas](https://arxiv.org/html/2012.00828#S3.SS1)

Partially connected diary contractions survive the ordinary four-copy insertion. On a fixed factorized diary, its value for a permutation is the product of traces around the permutation's cycles. The two Pauli marks at positions 1 and 3 survive exactly when they occupy the same cycle. For example $(13)(2)(4)$ gives $\operatorname{Tr}[(P/2)^2]\operatorname{Tr}[I/2]^2=1/2$, while $(123)(4)$ gives $1/4$. For the corresponding golden read, place $\rho_j$ and $\rho_{j+s}$ at 1 and 3, and independent maximally mixed diaries at 2 and 4. The two partial cycles and the full four-cycle all give multiples of $\operatorname{Tr}(\rho_j\rho_{j+s})$. The full 109-offset scan consequently measures one coefficient for these contributions combined. These are possible diary contractions, before testing which RST geometries generate them. For the simple planar model with one gravitational component per cycle, the partial terms have Euler factors $z$ and $z^2$, while the full four-cycle has $z^3$. Even restricting to the noncrossing permutations relative to $(1234)$ leaves one, two and one surviving terms at those three grades. If the planar expansion has $m_{P,0}=z C_2$ and $m_{P,1}=z D_1+z^2 D_2+z^3 D_3$, the resulting bound is $C_2^{3/2}/[4\sqrt{D_3+D_2/z+D_1/z^2}]$. The labels $C_2,D_1,D_2,D_3$ include the matter trace factors. To use the connected-only ratio for the original channel, the other contributions must be excluded or controlled. [Noncrossing permutation comparison](https://arxiv.org/html/1911.11977v2#A5) · Exhaustive finite contractions ([archive reference 7](#research-archive-7))

An auxiliary spectator tag can distinguish the cycles in the factorized model. Use four equal-energy flavor rails with the same localized packet, keep a maximally entangled tag reference, and insert the transposes of $E_{12},E_{23},E_{34},E_{41}$ on the four reference copies, where $E_{ij}=|i\rangle\langle j|$. In this convention the output insertions are $E_{ij}/4$. A nonzero trace requires the column of each matrix to match the row of its successor. Only the directed full cycle $(1234)$ survives, with a factor $4^{-4}$. On two copies use $E_{12},E_{21}$, with factor $4^{-2}$. Each complex matrix unit can be reconstructed from two Hermitian marks. This gives a control for the connected coefficients if the tag is transported in the same factorized sector with its common stress held fixed. Multiplying by the ordinary diary marks keeps their known cycle factors. The tag measures a different reference observable. Inferring the original decoder still requires the full independently prepared channel moments, including any surviving partially connected histories and the physical normalization. Finite reference-insertion replay ([archive reference 8](#research-archive-8))

### What the two-rail marks can distinguish at four copies

The original diary already gives an oriented test if the gravitational expansion is proved noncrossing relative to $(1234)$. Insert $X^T,Y^T,X^T,Y^T$ on all four references. In the factorized diary model, any proper noncrossing contraction has a singleton with zero trace or two adjacent pairs with $\operatorname{Tr}(XY)=0$. The oriented full cycle alone gives $\operatorname{Tr}(XYXY)/16=-1/8$. The crossing contraction $(13)(24)$ gives $+1/4$, so the planar hypothesis is essential. The alternating read can isolate a connected coefficient under that hypothesis. Conversion to decoder fidelity still uses independently prepared normalized same-channel moments. Four-copy permutation replay ([archive reference 9](#research-archive-9))

The limitation without planarity is exact for arbitrary marks on the two rails. Let $A_\lambda$ be the uniform average of permutation operators of cycle type $\lambda$ on $(\mathbb C^2)^{\otimes4}$. The antisymmetrizer on any three slots vanishes. Multiplying it by the exchange of slots 3 and 4, and averaging the resulting identity over simultaneous relabelings, gives

$$
2A_{(4)}+A_{(2,1,1)}=A_{(2,2)}+2A_{(3,1)} .
$$

Dividing by three gives two nonnegative normalized mixtures, with full-four-cycle probabilities $2/3$ and zero. They give identical values for every linear test on the original four diary slots, including all base-109 phases and coherent marks. The equality follows from the qubit representation before any choice of phase. It is a limitation of the factorized topology read. Actual RST weights require a curve of admissible configurations or a tag that couples to more of the sewing. The separately prepared four-flavor tag above distinguishes the fully oriented cycle in that enlarged measurement. Exact integer permutation check ([archive reference 9](#research-archive-9))

## Reproduce the operator test

Run the following from the workspace root with NumPy, SciPy and mpmath installed.

~~~sh
python3 -B research/papers/mathematics-of-hidden-information/code/geometry-109/dilaton_radiation_paulis.py
python3 -B research/papers/mathematics-of-hidden-information/code/geometry-109/rst_golden_sewing.py
python3 -B research/papers/mathematics-of-hidden-information/code/geometry-109/rst_mixed_read.py
python3 -B research/papers/mathematics-of-hidden-information/code/geometry-109/rst_marked_topology.py
~~~

The replay compares the signed Pauli transfer, reference Choi state, and independent complementary norm on the full outgoing matter subspace, the right flagged read, and its equal-population dephasing control. The RST replacement row represents the exact local-algebra result using a fixed output state. Solver ([archive reference 3](#research-archive-3)) · Numerical results ([archive reference 10](#research-archive-10))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/rst_six_copy_bound.py`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/artifacts/rst-six-copy-bound-2026-11-30.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/dilaton_radiation_paulis.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-golden-sewing.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-mixed-read.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/geometry-109/rst_mixed_read.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-marked-topology.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/geometry-109/rst_marked_topology.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-physical-swaps.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/dilaton-radiation-paulis.json`
