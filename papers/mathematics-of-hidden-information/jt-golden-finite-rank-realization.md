# Finite-rank realization of the JT opening and Bob's readout

The finite JT missing-tail problem has two objects to recover. The omitted modes feed back into the opening and also reach Bob before the environment is traced. A passive finite realization can recover the feedback from source response data. Cross measurements of Bob's output supply the second object. The golden transform acts on the measurement coordinates of both objects, with an exact inverse wherever the chosen clock has full rank. [Full-pulse leakage calculation](jt-continuum-convergence-and-golden-calibration.md#integrate-both-leakage-paths-against-bobs-witness) · [Minimal realization from Markov parameters](https://ntrs.nasa.gov/citations/19670049337) · [Loewner realization](https://doi.org/10.1016/j.laa.2007.03.008)

## Eliminate the ordinary waveguide

For the Hermitian generator write $H=\begin{pmatrix}A&C^\dagger\\C&D\end{pmatrix}$ on the retained and omitted sectors. For a retained forcing $f$ and $z$ off the relevant spectra, the resolvent equations give

$$
p=[zI-A-\Sigma(z)]^{-1}f,\qquad
q=(zI-D)^{-1}Cp,\qquad
\Sigma(z)=C^\dagger(zI-D)^{-1}C.
$$

For unitary propagation from $q(0)=0$ the corresponding omitted amplitude is $q(t)=-i\int_0^t e^{-i(t-s)D}Cp(s)\,ds$. Taking $D=0$ recovers the vacuum-history integral tested in the earlier ablation. General $D$ keeps the occupied re-scattering. The finite self-energy and this outgoing amplitude use the same reduced generator. Bob's gate consumes both $p$ and $q$.

For distinct eigenvalues $\lambda$ of $D$, let $P_\lambda$ denote the spectral projections. The reachable subspace is

$$
\mathcal R=\operatorname{span}\{D^j Cw:j\geq0\}
=\bigoplus_\lambda\operatorname{ran}(P_\lambda C),\qquad
\Sigma(z)=\sum_\lambda\frac{C^\dagger P_\lambda C}{z-\lambda}.
$$

Polynomial interpolation of the spectral projectors gives the equality of the two subspaces. Each nonzero residue has rank $\operatorname{rank}(P_\lambda C)$. A Hermitian realization of $\Sigma$ needs at least that many states at that pole. Restriction to $\mathcal R$ attains the sum of the residue ranks, including repeated poles with multiport residue rank greater than one. Given the same preparation and no initial tail packet, the orthogonal complement is never reached. If an initial tail packet is available, append it as an additional source column before applying the rank statement.

The moment route constructs the block Hankel pair $G_{ij}=C^\dagger D^{i+j}C$ and $K_{ij}=C^\dagger D^{i+j+1}C$ from successive source reads. For the Krylov dictionary $X=(C,DC,\ldots,D^{m-1}C)$, these are $G=X^\dagger X$ and $K=X^\dagger DX$. Equality of the ranks at $m$ and $m+1$ in exact arithmetic implies $D\,\operatorname{ran}X\subseteq\operatorname{ran}X$. Indeed, the next block is then a combination of the previous blocks, and multiplication by $D$ maps each previous block into the extended span. Whiten the nonzero part of $G$ and solve the ordinary Hermitian problem there. [Moments, spectral measures, and Lanczos](https://web.stanford.edu/class/cme324/mmq2.pdf)

### The real spectral line at the singular chain lengths

Use the unit nearest-neighbor chain $H_n=3I-S-S^\top$ with Dirichlet endpoints. The chain with positive off-diagonal entries is equivalent under alternating signs on the sites. The real eigenvalues are $3-2\cos(\pi j/(n+1))$, $1\le j\le n$. Whenever $n+1=27m$, taking $j=mr$ for $1\le r\le26$ gives all 26 lines of the length-26 chain, at exactly the same energies. Their combined weight in the spectral measure at the first site is $1/m$, from summing $2\sin^2(\pi r/27)/(27m)$. For $n=26,53,80,107$ this gives $1,1/2,1/3,1/4$.

The lowest of those shared lines is $E_*=3-2\cos(\pi/27)=1.013523284516\ldots$. In the real subfield of the cyclotomic field of order 54, its degree-nine polynomial up to sign is $2T_9((3-X)/2)-1$. The relation follows from $9\pi/27=\pi/3$, and the field degree is $\varphi(54)/2=9$, where $\varphi(54)$ is Euler’s totient. Taking the constant term gives the exact norm

$$
N(E_*)=2T_9(3/2)-1=5777=53\cdot109.
$$

The map taking the primitive phase $e^{i\pi/27}$ to $11^2=12\bmod109$ sends the inverse phase to 100 and sends $E_*$ to $3-12-100=0\bmod109$. The eigenvector recurrence has boundary condition $12^{n+1}=100^{n+1}$, and the ratio $12/100$ has order 27. This ratio generates the same subgroup of $\mathbb F_{109}^{\times}$ as each of $3,5,7$. It gives the length-27 boundary rule for the chain and the length-27 Frobenius orbits for the three coefficient fields. The real line is present with first-site weight $0.000998338127/m$.

This is the same $5777$ as in the earlier matched quantum clock. The squared Fibonacci matrix $S$ has trace 3, determinant 1, and eigenvalues $\varphi^{\pm2}$. Thus $\operatorname{tr}S^9=2T_9(3/2)=5778$, and Cayley–Hamilton gives the integer identity $S^{18}-S^9+I=5777S^9$. At either prime factor, the eigenvalues of $S^9$ are primitive sixth roots. The eigenvalues of $S$ consequently have order 54, in the base field at 109 and in its quadratic extension at 53. The determinant recurrence $D_n=3D_{n-1}-D_{n-2}$, $D_0=1$, $D_1=3$, gives the same singular lengths at both primes. This identifies the common real spectral line with the arithmetic behind the parity turn at step 27. Earlier matched quantum clock ([archive reference 1](#research-archive-1))

## Recover the pencil from complex frequency reads

Use tangential source directions $b_i$ and samples $z_i$ in the upper half-plane. The response states $x_i=(z_iI-D)^{-1}Cb_i$ have the pencil

$$
\begin{aligned}
G_{ij}&=\langle x_i,x_j\rangle
=b_i^\dagger\frac{\Sigma(\bar z_i)-\Sigma(z_j)}{z_j-\bar z_i}b_j,\\
K_{ij}&=\langle x_i,Dx_j\rangle
=z_jG_{ij}-b_i^\dagger\Sigma(\bar z_i)b_j
=\bar z_iG_{ij}-b_i^\dagger\Sigma(z_j)b_j.
\end{aligned}
$$

The resolvent identity proves the first line and $Dx_j=z_jx_j-Cb_j$ proves the second. The direction $b_i$ appears on the left of the matrix-valued response, so unrelated scalar tangential reads generally leave cross terms undetermined. A rectangular family with every source direction available at sufficiently many distinct $z_i$ spans $\mathcal R$. For each source, the Cauchy matrix on the distinct reachable poles has full row rank once there are at least as many nodes as distinct poles. One may also append the prepared vector explicitly. Its cross terms in the pencil follow from the source response and the first source moment.

Let $G=U_r\Lambda_r U_r^\dagger$ on its positive support, $E=U_r\Lambda_r^{-1/2}$, and $Y=XE$. Then $Y^\dagger Y=I$, $H_r=E^\dagger K E$ and the port in the reduced space is $C_r=Y^\dagger C$. On an invariant span the self-energy is $C_r^\dagger(zI-H_r)^{-1}C_r$ and the outgoing state is obtained with the same $H_r$. On a projected span the unrepresented component is measured by a residual. For a shifted solve the spectral theorem gives $\|x_i-\hat x_i\|\leq\|Cb_i-(z_iI-D)\hat x_i\|/\operatorname{Im}z_i$. In a pulse solve, with initial representation error $\epsilon_0$, the corresponding Duhamel envelope is

$$
\epsilon(t)\leq\epsilon_0+
\int_0^{|t|}\|(HY-YH_r)e^{-i\,\operatorname{sgn}(t)sH_r}a_0\|\,ds.
$$

The pencil identity holds exactly for error-free port responses. For numerical rank selection one needs a lower bound on the retained Gram eigenvalues relative to the input and quadrature error. A small algebraic mode count alone supplies no continuum remainder.

### Recover the same pencil in time

For a single prepared source $\psi$ let $g(t)=\langle\psi,e^{-itH}\psi\rangle$. For a weighted time dictionary $x_j=w_j e^{-it_jH}\psi$ with real $w_j$, the ordinary pencil satisfies

$$
G_{ij}=w_iw_j\,g(t_j-t_i),\qquad K_{ij}=i w_iw_j\,g'(t_j-t_i).
$$

The multiport version replaces $g$ by $C^\dagger e^{-itH}C$. Measuring the matrix element of $H$ between the two histories is equivalent to measuring the derivative. A positive quadrature of these histories orders modes by their squared state contribution over the opening window. This is the covariance of a collection of complex amplitudes, including their relative phases.

A discrete clock without the energy action instead recovers a shift. A shift at spacing $\Delta$ identifies an energy only modulo $2\pi/\Delta$. In an aliased pair the index of the missing winding is an integer $k$. Adding a clock with spacing $67\Delta/109$ distinguishes that winding modulo 109 because 67 is a unit. A second clock at $7304\Delta/109^2$ separates the common low-digit classes to the next digit. This correction uses phase-referenced complex reads of the same modes and controls the discrete logarithm branch. The finite native test uses the energy action directly. Ranging proof and exact clock replays ([archive reference 2](#research-archive-2))

## Carry Bob's cross measurements through the same inverse

For a normalized reference-entangled preparation, let $V_i^a$ be the environment vector at output index $a=(\text{reference bit},\text{Bob bit})$ when the prepared dictionary vector is $x_i$. The original Bob gate and its trace define sixteen matrices

$$
R^{ab}_{ij}=\langle V_i^b,V_j^a\rangle,\qquad J_{ab}(c)=c^\dagger R^{ab}c.
$$

The matrices of any Hermitian output observable are Hermitian combinations of these blocks. Their diagonal entries come from the individual preparations. The sums and differences of coherent real and imaginary pair preparations recover the off-diagonal entries by polarization, with normalization included in each record. Measurements of the source pencil alone leave these Bob blocks unconstrained. In the exact rank-$r$ case, the sequence $a(t)=e^{-itH_r}a_0$ followed by $a^\dagger E^\dagger R^{ab}Ea$ gives the full channel on the selected prepared code. With approximate evolution and detector data, the purification error can instead be propagated into the two partial-transpose blocks.

Let $L_{ij}=\rho^{|t_i-t_j|}$ with $\rho=\varphi^{-1}$ be the golden reading on the ordered dictionary. Under the coordinate change $\widetilde X=XL^\dagger$ the records are

$$
(\widetilde G,\widetilde K,\widetilde R^{ab},\widetilde b)
=(LGL^\dagger,LKL^\dagger,LR^{ab}L^\dagger,Lb),\qquad b=X^\dagger\psi.
$$

The equation $iG\dot c=Kc$ with $Gc(0)=b$ becomes $i\widetilde G\dot{\widetilde c}=\widetilde K\widetilde c$ with $\widetilde c=L^{-\dagger}c$. Both give the same $J_{ab}$, and the scalar resolvent read $b^\dagger(zG-K)^{-1}b$ is invariant. Inverting the records uses $L^{-1}$ on the left and $L^{-\dagger}$ on the right. If $G$ is singular, perform the solve on the represented quotient $\mathbb C^m/\ker X$. The kernel is carried by the same coordinate change.

For gaps $g_i=t_{i+1}-t_i$, put $r_i=\rho^{g_i}$. The bidiagonal difference operator $F$ has $(Fy)_0=y_0$ and $(Fy)_{i+1}=y_{i+1}-r_i y_i$. Then $FLF^\dagger=\operatorname{diag}(1,1-r_0^2,\ldots)$ and $L^{-1}=F^\dagger\operatorname{diag}(1,1-r_0^2,\ldots)^{-1}F$. Unit gaps give endpoint diagonal $\varphi$, interior diagonal $\sqrt5$, and off-diagonal $-1$ for a dictionary with at least two vectors. The solver verifies the inverse on both roots modulo $109^2$ and evaluates the small exact coefficients over the reals. Golden bridge implementation ([archive reference 3](#research-archive-3))

The bridge itself is an ordinary Green function. On the infinite integer lattice with unit shift $S$, the inverse of $(\rho+\rho^{-1})I-S-S^\dagger$ has kernel $\rho^{|i-j|}/(\rho^{-1}-\rho)$. Applying the operator gives zero away from the diagonal by the second-order recurrence and gives one on the diagonal. For $\rho=\varphi^{-1}$ this is exactly the unit-gap golden kernel, with diagonal $\sqrt5$ and normalization one. For the diagonal-3 chain, the decaying factor is $\rho^2$ and the inverse is the gap-two golden kernel divided by $\sqrt5$. The real decay condition selects the branch. The local stencil above gives the inverse on its finite restriction, including the endpoint corrections.

## Predict and repair the missing phase rows

A phase bank mixes the dictionary using $v_j(\ell)=\exp(2\pi i\ell a_j/N)$. Its quadratic measurement of $M$ is $v(\ell)^\dagger Mv(\ell)$. The Fourier bin indexed by $a_j-a_i$ receives $M_{ij}$. Zero receives the diagonal sum, which can be augmented with the individual diagonals. Identical nonzero differences give an explicit invisible direction. For example the real cross at $(0,1)$ can be increased while the cross at $(1,2)$ is decreased by the same amount when their differences agree. A sufficiently small such perturbation of an effect with all eigenvalues strictly between zero and one gives two physical effects with the same coarse power reads.

For $N=109^2$, choose

$$
a_j=j+109(j^2\bmod109),\qquad 0\leq j<r\leq55.
$$

The low digit of an off-diagonal difference gives the unique signed difference $d=j-i\in[-54,54]$. After removing that signed difference the high digit gives $h=(a_j-a_i-d)/109\equiv j^2-i^2$. Since $d$ is nonzero modulo 109, it gives $i+j=h/d$, and division by two recovers $i,j$. Thus every ordered off-diagonal element has a unique cyclic address. With one digit the phase bank has rank $2r-1$ including the diagonal sum. Even after reading the individual diagonals it leaves $(r-1)(r-2)$ real directions hidden. With both digits it has rank $r(r-1)+1$. Adding the individual diagonals gives $r^2$ independent real components for a Hermitian matrix. The bound $r\le55$ guarantees the signed-digit inverse. An exact check of this particular address list finds no collision through 67 and the first at 68, where $a_{67}-a_6=a_0-a_{48}=-1683$. A two-coordinate additive bank over $\mathbb F_{109}^2$ extends the algebraic inverse to 109 modes by reading the difference and the difference of squares separately. Its phase group is distinct from the single cyclic $109^2$ clock. The native simulation uses the full cyclic Fourier record and individual diagonals, with a separate physical superposition checked against that record.

The golden sampling gap has a different arithmetic kernel. For two coordinates at times 0 and 54, both evaluations of $\rho$ give $\rho^{54}=-1$ modulo 109. The two original readings return a difference, and the common increment $(1,1)$ is invisible. A read at step 18 gives response 18 or 91 on that increment for the two split roots. It supplies a unit minor and repairs the missing direction at higher base-109 precision. The real golden matrix remains invertible at gap 54.

The two arithmetic checks apply directly to the proposed algorithm. The golden gap predicts when the source mix needs an extra measurement. The quadratic integer addresses predict the detector cross terms lost under a one-digit read and supply their inverse. The measured energy response, Gram rank, and Duhamel residual determine how many modes are needed for the physical pulse.

## Numerical checks

For the ordinary seven-site chain with diagonal 3 and unit nearest-neighbor coupling, the source is the first site. An initial source and six complex shifted responses recover all seven poles from the divided-difference pencil with maximum error $2.49\times10^{-14}$. A separate complex frequency gives an error $6.55\times10^{-17}$ before the golden transform and $1.83\times10^{-16}$ in golden coordinates. At chain length 26 the determinant vanishes modulo 109, while the real boundary inverse is $F_{52}/F_{54}\simeq0.38196601125$. The semi-infinite physical value satisfies the regular recurrence $g=(3-g)^{-1}$ with decaying solution $\rho^2$. Executed implementation ([archive reference 4](#research-archive-4))

The JT implementation uses a source-only Lanczos pilot to synthesize the complex resolvent snapshots from the native generator. The projected resolvent equation and the unprojected action determine its error. The native Bob gate is evaluated on the retained source dictionary once, independently of choosing the modes. Source and detector records are mixed with the exact golden stencil, the detector blocks are decoded through the two-digit phase bank, and the real and golden generalized solves are compared at pulse drives that did not enter basis selection. The simulation supplies the coherent source and Bob records. An apparatus that prepares the corresponding coherent mixtures would need its own calibration.

The initial selection orders modes by their contribution to the resolvent snapshots. At 16 nodes, primary degree six and a four-particle ceiling, 43 modes give strong-drive Choi trace-norm error $1.23\times10^{-15}$ and a finite partial-transpose interval $[-1.344,-1.337]\times10^{-10}$. At 24 nodes, primary degree eight and the same particle ceiling, 47 modes give Choi error $2.01\times10^{-15}$ and interval $[-3.750,-3.742]\times10^{-9}$. Both preserve the sign at $-0.41,-0.52,-0.70,-0.83$ with the error propagated into the detector blocks. On the 24-node run, the rank-36 strong-drive Choi error is $1.35\times10^{-5}$, although the ordinary and golden solves on that same rank agree within $6\times10^{-15}$. The coordinate inverse can be accurate long before the physical reduced span is adequate. At rank 47, the one-digit bank plus separate diagonals leaves 2,070 real dimensions hidden in a Hermitian read, while the second digit removes that kernel. 16-node reference ([archive reference 5](#research-archive-5)) · 24-node reference ([archive reference 6](#research-archive-6))

The divided-difference Gram matches the direct overlap of the projected snapshots to $2.7\times10^{-15}$ in Frobenius norm on those runs. The worst physical shifted-solve bounds are 2.02 and 2.70 for the original near-resonant shifts, even though the independent time-domain defect bound at the selected rank is below $2.9\times10^{-8}$ at strong opening. These numbers distinguish the accuracy of a particular port query from the accuracy of the assembled propagation. To use measured port samples, the individual query residuals also matter.

On the same 24-node pilot, selecting directions by the positive 109-node covariance over drives $[-0.70,0]$ reduces the useful rank from 47 to 18. The strong-drive Choi trace-norm error is $7.28\times10^{-14}$, with the detector interval entirely negative on all four nonzero drives. At the out-of-window drive $-0.83$ the Choi error is $7.39\times10^{-9}$ and its partial-transpose interval is still $[-6.134,-5.017]\times10^{-9}$. The first digit plus individual diagonals leaves 272 real directions hidden in a Hermitian record at rank 18. The two-digit inverse recovers the simulated detector blocks within $6.7\times10^{-16}$ entrywise. A physically evolved coherent mixture at an independent phase tick agrees with the synthesized power record within $4.0\times10^{-14}$. The data record keeps the basis-selection and measurement-phase tests distinct. Matched pulse-weighted rank ladder ([archive reference 7](#research-archive-7))

Increasing the original shift widths by powers of $\varphi$ where the residual is large, with a 64-step pilot, reduces the largest shifted-solve error bound to $9.93\times10^{-8}$. In that comparison the available rank-18 pulse subspace gives strong-drive Choi error $6.17\times10^{-5}$ with a sign interval that crosses zero. Widening a shift can improve the accuracy of its individual query and reduce its spectral selectivity. Both effects enter the rank decision. Golden-width residual ladder ([archive reference 8](#research-archive-8))

On that same 64-step pilot, the ordinary time pencil from the 109 positive quadrature nodes and the initial source restores the rank-18 result. Every sampled time-state error bound is at most $4.66\times10^{-8}$. The overlap and energy-action identities match direct array products to $4.6\times10^{-16}$ and $1.6\times10^{-15}$ in Frobenius norm, respectively. At the strong drive the Choi trace-norm error is $7.28\times10^{-14}$ and the finite witness interval is $[-3.7522,-3.7397]\times10^{-9}$. At $-0.83$, beyond the basis window, the interval is $[-6.1340,-5.0173]\times10^{-9}$. The golden and inverse coordinate results agree with the ordinary reduced read within $3.1\times10^{-15}$ across all five drives. Dropping the off-diagonal detector blocks in the ordinary basis changes the strong partial-transpose minimum from about $-3.75\times10^{-9}$ to $-5.21\times10^{-11}$. The time records avoid the measured loss under shift broadening and preserve the phase-sensitive detector effect. Bounded time-history replay ([archive reference 9](#research-archive-9))

## Do Bob’s frequencies land at desert centers?

The source energy and Bob’s beat frequencies are different observables. In the archived 80-step source pilots, the strongest bands on the 16- and 24-node grids are digits 50 and 51, with 51.80% and 42.68% of the input mass. The four centers $14,41,68,95$ from the order-27 cyclic codes have 0.290% and 0.102% of that mass. The source-band labels divide the minimum-to-maximum pilot energy interval into 109 equal bins. 16-node source bands ([archive reference 10](#research-archive-10)) · 24-node source bands ([archive reference 11](#research-archive-11))

For Bob, use the 64-step pilot, the bounded time basis, and the same calibrated receiver. In the reduced energy basis, with prepared coefficients $c_i$ and Bob's cross matrices $R_{ij}$, group equal positive gaps coherently as $C_\Delta=\sum_{E_i-E_j=\Delta}c_i^*c_jR_{ij}$. Then $J(t)=C_0+\sum_{\Delta>0}(e^{it\Delta}C_\Delta+e^{-it\Delta}C_\Delta^\dagger)$. The channel spectrum weights each line by $\|C_\Delta\|_F^2$. The witness spectrum uses $|\operatorname{tr}(WC_\Delta)|^2$, where $W$ is the partial transpose of the projector onto the minimum-eigenvalue eigenvector of $J(-0.70)^\Gamma$. This is a fixed linear measurement that agrees with the minimum at the nominal drive. The two spectra report positive-frequency power, with DC omitted. The modal sum reconstructs the nominal Choi matrices within $3.0\times10^{-16}$ in Frobenius norm, and the 24-node replay reproduces the prior strong-drive eigenvalue.

Reuse the full pilot width $B=E_{\max}-E_{\min}$ on each grid, with zero gap at the origin, and label a beat by $\lfloor109\Delta/B\rfloor$. The peak gap, its label, and its share of its positive-gap spectrum are:

| Energy nodes | Reduced rank | Pilot width $B$ | Choi peak $(\Delta,\text{digit},\text{share})$ | Fixed-witness peak $(\Delta,\text{digit},\text{share})$ |
| ---: | ---: | ---: | --- | --- |
| 16 | 17 | 46.086 | 1.6351, 3, 67.17% | 1.9584, 4, 34.55% |
| 24 | 18 | 50.366 | 1.1827, 2, 97.92% | 1.1827, 2, 48.47% |

None of the four peak labels is a center in the cyclic-code catalogue or a singular length in the golden chain. The four order-27 centers carry 1.01% and 1.78% of fixed-witness power. They contain 4 of 136 and 4 of 153 positive gaps on the two grids. The leading beats accumulate only 0.132–0.218 cycles over the calibrated $|t|=0.70$ opening, in the units of the model. The 24-node reduced rank, 18, itself appears among the binary desert centers. Here rank counts directions in a complex time-snapshot span, while the binary restriction applies to shift-invariant binary codes. These spectra describe the finite projected dynamics and their detector. Detector gap lines, weights, and calibration replay ([archive reference 12](#research-archive-12)) · Code-dimension catalogue ([archive reference 13](#research-archive-13))

The [linked-delay theorem and positive detector counterexample](quantum-information-and-geometry.md#jt-detector-and-the-lorentzian-gap-count) explain why matched Euclidean detector reads alone can miss these Lorentzian gap weights. For arbitrary scalar effects on a source with $g$ distinct positive gaps, $2g+1$ phase-referenced real-time expectations give exact recovery in the absence of measurement error. This is a measurement count for the unrestricted finite scalar problem.

For a response over the calibrated pulse window, recovering the individual gaps is unnecessary. The 108-phase clock gives 55 distinct Chebyshev times. On both finite grids the golden-decoded interpolant agrees with the direct reduced Choi channel to $7.89\times10^{-15}$ or better at 603 check times. At the edge of the window the full finite-generator difference remains up to $7.40\times10^{-9}$. The interpolation bound also applies directly to the heat-bounded continuum opening when its detector values are supplied. [Derivative and noise bounds](quantum-information-and-geometry.md#stable-recovery-on-the-108-phase-clock) · Native pulse clock replay ([archive reference 14](#research-archive-14))

## Continuum closure

For a continuum tail the same source response has the spectral-measure form $\Sigma(z)=\int(z-\lambda)^{-1}\,d\mu_C(\lambda)$. The finite-rank proof applies when that reachable spectral measure has finitely many poles with finite-rank residues. A finite rational approximation in the general case requires an enclosure of the unresolved spectral weight and of the detector cross terms it drives. The operational candidate is to recover the pencil from well-resolved time histories or resolvent reads, use a Gram rank with a controlled residual, and add an independent prepared source or detector cross whenever an explicit kernel survives. The golden inverse removes a known measurement mix after enough independent records have been supplied. The finite solution and the two-digit recovery leave the quantitative continuum tail in the JT model open.

The one-sided follow-up gives the finite continuum records needed explicitly. The residual norms use compressed second moments $Y^\dagger H^2Y$ and $Z^\dagger H^2Z$, and the signed weight uses the complex cross $Z^\dagger HY$ together with the known compression and overlap. Two adjoints from the reduced endpoint certify a fixed witness at rank 11 on the 24-node model. The physical energy tail enters quadratically after Bob's trace. The other physical cutoffs still require enclosures on the second moments and detector overlaps. One-sided certificate and energy-tail budget ([archive reference 15](#research-archive-15))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `obsidian/timestamps/2026/11/23/1750-why-53-and-109-share-a-quantum-clock.md#which-primes-share-the-clock`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/jt-primary-multiplicity-and-109-clocks.md#clock-matches-and-regulator-choices`
- <a id="research-archive-3"></a>Archive reference 3 · `prime-spf-exploration/2026-11-22/mills-mask/golden_bridge_solver.py`
- <a id="research-archive-4"></a>Archive reference 4 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_golden_finite_realization.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-5517bc4ee578/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-0416f67b3a1f/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-45e9bda15f76/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-1b68388b2790/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-ef392e87a883/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/jt-support-frequency-reduction/job-813cefbea9aa/report.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/jt-support-frequency-reduction/job-04fa59dc64a2/report.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-9f3c4a55e0b9/report.json`
- <a id="research-archive-13"></a>Archive reference 13 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#cyclic-codes-of-length-109`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-finite-realization/job-fe143810fd3d/report.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md`
