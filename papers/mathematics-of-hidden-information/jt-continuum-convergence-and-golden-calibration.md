# JT continuum cutoffs and golden calibration

Two finite calculations can agree on Bob’s channel while missing the same sector. A short calibration can likewise reproduce training responses while missing a coherent frequency combination that matters later in the opening. The first problem admits a Galerkin and spectral-tail treatment. The second is a dynamical system identification problem. The golden ratio supplies a physical scale for the energy ladder and a companion calibration clock. Base 109 supplies exact addresses and modular tests for the records. [JT frequency reduction](jt-causal-receiver-convergence.md#resolve-the-omitted-support-in-frequency) · [Goal-oriented Galerkin error estimates](https://arxiv.org/abs/math/0305006) · [System identification from modal data](https://ntrs.nasa.gov/citations/19850022899)

## Continuum channel and energy cutoff

Use the canonical JT Hilbert space with two free weight-one fields. Its heat-dressed boundary insertions $F_i(\tau)=e^{-\tau H_i}O_i e^{-\tau H_i}$ are bounded for $\tau>0$. The lab gates multiply them by bounded spectral filters and clock phases. Opposite-boundary locality gives the bounded opening generator $F_L(\tau)F_R(\tau)$. Let $P_m$ be orthogonal projections increasing strongly to the identity. Exact compressions $P_mKP_m$ of each bounded self-adjoint stage generator $K$ are uniformly bounded and converge strongly to $K$. The exponential series gives strong convergence of the stage unitaries. Their product converges on the prepared code and reference. Partial trace and $\|\mathcal N_m-\mathcal N\|_\diamond\leq 2\|J_m-J\|_1$ for normalized qubit Choi states give convergence of the induced channels in diamond norm. Increasing particle and primary caps and nested cell projections in the joint spectral representation give a constructive family. The theorem assumes exact Galerkin matrix elements. The native quadrature and radial contractions need independent consistency and error estimates. [Bounded heat regularization and locality, §§4 and 6](https://arxiv.org/html/2611.15452v1#S4)

For an energy ceiling $C$ let $P_C$ retain both boundary energies up to $C$. This projection can still contain arbitrarily high internal primary degree and particle number. Write $M_t$ for a bound on the native weight-one field norm at heat time $t$. For $0<\eta<\tau$, the semigroup identity gives

$$
\|\mathbf1_{(C,\infty)}(H_i)F_i(\tau)\|\le M_\eta e^{-(\tau-\eta)C}.
$$

The extra outgoing heat contracts the high-energy vector, and the extra incoming heat is contractive. For the opening, the two orthogonal exit sectors $Q_L$ and $P_LQ_R$ and the opposite-energy conservation of each field give a combined bound $\sqrt2 M_\eta M_\tau e^{-(\tau-\eta)C}$. For a lab gate the spectral filters commute with its local cutoff. Its only exit is through the active boundary, with size at most $M_\eta e^{-(\tau-\eta)C}$ per unit angle. On a state inside $P_C$, Duhamel bounds each time step by its duration times $\|(1-P_C)KP_C\|$. Applying this to the two sender, one opening, and three detector steps gives the normalized state-error bound

$$
\epsilon_E(C)\leq e^{-(\tau-\eta)C}M_\eta
\left(\Theta+\sqrt2\,|g| A_{\rm open} M_\tau\right).
$$

Here $\Theta$ sums the absolute lab angles including the frozen Bob weights, and $|g|A_{\rm open}$ is the absolute integrated opening. The cold packet starts below the first energy filter. Choosing $\rho=\varphi^{-1}$ and $\Delta C=-2\log\rho/(\tau-\eta)$ gives an exact ratio $\rho^2$ for the **bound** at successive ceilings. At $\tau=.45$ and $\eta=.225$ one step is $4.27744$ energy units. The real heat semigroup selects the decaying branch. Its algebraic evaluations are 100 and 12 modulo 109. They verify the recurrence, while the operator inequality supplies the physical error estimate. [Heat norm and compatibility, equations (4.15)–(4.16)](https://arxiv.org/html/2611.15452v1#S4.SS3) · Analytic and archive audit ([archive reference 1](#research-archive-1)) · Audit code ([archive reference 2](#research-archive-2))

With the native field convention $O/2$, the published uniform norm estimate at the old ceiling $C=27$ exceeds the elementary state-norm bound. Even an optimized heat split needs ceilings of about **61.0** and **56.6** to fit the 16- and 24-node strong-opening state-error budgets, assuming other errors vanish. Those budgets, computed from the Choi blocks, are $4.21\times10^{-6}$ and $2.90\times10^{-5}$. State-error budgets and constants ([archive reference 1](#research-archive-1))

A separate native test freezes a 28-node quadrature with panel edges at the golden ceilings, a four-particle cap and primary degree six. All cuts use that one matrix and the same Bob calibration. The Duhamel audit includes every lab gate and the opening. Its larger regulator ends at $C=44.11$ and has partial-transpose minimum $-4.9935\times10^{-10}$. Native nested-cutoff implementation ([archive reference 3](#research-archive-3)) · Common-grid replay ([archive reference 4](#research-archive-4))

| Energy ceiling | State difference to the common reference | Integrated defect bound | Witness interval below zero |
| --- | ---: | ---: | --- |
| 18.445 | $6.92\times10^{-4}$ | $2.94\times10^{-3}$ | — |
| 27.000 | $2.07\times10^{-5}$ | $6.79\times10^{-5}$ | — |
| 35.555 | $3.79\times10^{-7}$ | $1.51\times10^{-6}$ | $[-5.793,-4.194]\times10^{-10}$ |

The largest cut settles the sign relative to the common finite matrix using the integrated defect and the detector-block interval. At $C=27$, direct Choi agreement reaches $1.16\times10^{-12}$ even though the defect interval crosses zero. This shows why a small change in the observed channel needs an independent residual bound. The reported numerical intervals evaluate the inequalities in double precision.

## Particle number and internal primary degree

Particle number supplies a selection rule. A lab insertion changes it by at most one, and the opening by at most two. From the matter vacuum every term with $a$ lab and $b$ opening insertions has support in particle number at most $a+2b$. Comparing continuum and particle-compressed unitary products cancels terms with $a+2b\leq N$. For lab activity $L=\Theta M_\tau$ and source activity $S=|g|A_{\rm open}M_\tau^2$, the remaining state error is bounded by $2\sum_{a+2b>N}L^a S^b/(a!b!)$. It tends to zero at fixed heat. The uniform constants are too large for the tested particle caps. A tighter a posteriori particle calculation uses the exact outward coupling along the computed path. The source defect is supported at most two shells above the cap. The primary and energy references still have to match when evaluating it.

Primary degree lacks this finite propagation rule. For the first support pair, $d=2k$ and the one-digit measurement reads $k\bmod109$. Moving the degree-zero mass to degree 654 leaves that record identical and changes the second digit. The move is a positive-spectrum control on the observer. On the 64-node archive the moved mass is $0.1290\%$ of the resolved norm. On a golden-spaced degree ladder the resolved tail ratios range from 0.889 to 0.079. They give no uniform geometric law for the remaining tail. Alias witness and observed ratios ([archive reference 1](#research-archive-1))

### A Parseval identity for the first emitted pair

The normalized Wilson recurrence in the native field introduces a squared angular multiplier $A_d=\binom{2d+2}{d+1}/[(d+1)(d+2)]$. The algebraic continuation of the squared matter coefficient to all $d$ is $2/A_d$. Their product is exactly 2. Physical identical support pairs use even $d$. Adding the auxiliary odd coefficients completes the orthonormal Wilson expansion. Let $G(r,x)=|\Gamma(1+i(r+x))\Gamma(1+i(r-x))|^2$, $E_x=x^2/(4\Phi_b)$, and $d\mu(x)=x\sinh(2\pi x)dx/\pi^2$. For outgoing labels $r,t$, the probability measure $d\nu_{r,t}=G(r,x)G(t,x)d\mu(x)/R_0(r,t)$ is the normalized Wilson weight for parameters $1\pm ir,1\pm it$. Up to the primary phase, the outgoing amplitude density for auxiliary degree $d$ is

$$
\frac{\sqrt2}{4}e^{-\tau(E_r+E_t)}\sqrt{R_0(r,t)}
\left\langle p_d,e^{-2\tau E_x}\psi(x)\right\rangle_{\nu_{r,t}},
$$

where $\psi$ is the incoming cold vacuum wave function and $p_d$ is the normalized Wilson polynomial. Parseval removes the primary sum. The total auxiliary squared norm is

$$
\frac18\int d\mu(x)\,|\psi(x)|^2 e^{-4\tau E_x}
\left[\int d\mu(r)\,e^{-2\tau E_r}G(r,x)\right]^2.
$$

Subtract the resolved auxiliary squares to upper-bound the missing even-pair squares. The outer integral beyond $r=R$ admits a separate bound. For $x\leq x_0=\sqrt{4\Phi_b\cdot0.58}$ and $R>x_0$, the density $G(r,x)d\mu(r)/dr$ on that tail is at most $2r^3/(1-e^{-2\pi(R-x_0)})^2$. Integrating the Gaussian times $2r^3$ gives the analytic tail used in the audit. The retained integrals still use numerical quadrature. [Wilson orthogonality and weight](https://dlmf.nist.gov/18.25.ii) · Native Parseval calculation ([archive reference 5](#research-archive-5))

On 64 and 80 energy nodes the auxiliary totals are **2519.8298869** and **2519.8298915**. The remaining auxiliary squared norm above degree 432 is **0.301173** and **0.301167**, about **0.024% of the resolved even-pair norm**. The 32-node Wilson sum exceeds its Parseval total by **57.05**, exposing a discretization failure that a one-digit output alone cannot detect. The identity applies to the first pair from the cold vacuum. Occupied-state re-scattering and the full opening orbit require their own primary defect estimates. Four energy resolutions and both digit reads ([archive reference 6](#research-archive-6))

### The first visible order of occupied-primary scattering

Write the normalized prepared state, including the qubit reference, as $\psi\in V$, where $V$ is the support vacuum. Split occupied support into $L$, the retained primaries, and $Q$, the selected high primaries. Let $H$ be the full opening Hamiltonian. Define $H_0$ by removing only the $Q\leftrightarrow L$ and $Q\leftrightarrow Q$ blocks, retaining every connection to $V$. This intervention preserves Hermiticity, the first emission $H\psi$, and its second-order return to $V$. Put $O=L+Q$ and $D=H-H_0=ODO$. Bob's fixed gate preserves support number. Write $\mathcal M$ for his gate followed by the environment trace, including the reference in its output.

If $u_j=(-iH)^j\psi/j!$, $v_j=(-iH_0)^j\psi/j!$ and $\delta_j=u_j-v_j$, then $\delta_0=\delta_1=0$ and $\delta_2=-DH\psi/2$ lies in $O$. The cross term of $\delta_2$ with the vacuum drops out of $\mathcal M$. The first possible Choi difference is cubic, with coefficient

$$
\mathcal M\bigl( |\delta_2\rangle\langle u_1|+|\delta_3\rangle\langle\psi|+\mathrm{h.c.}\bigr).
$$

The first term retains only the two-support component of $\delta_2$. The second retains only the vacuum component of $\delta_3$. The opening changes support number by at most two, so both surviving routes originate in re-scattering within the two-support sector. If the intervention is instead restricted to edges involving a high primary in the four-support sector, $\delta_2$ has four support quanta and $\delta_3$ has no vacuum component. The first possible Choi difference then moves to order four. These selection rules apply to the original complex amplitudes and the unconditioned local detector. Native matched comparison ([archive reference 7](#research-archive-7))

The golden root $r=11$ modulo 109 predicts how a modular read of the resulting series aliases the powers. For labels $3,4,5,6,7$, stride 27 merges 3 and 7, stride 54 reports just the odd and even sums, and stride 18 resolves all five. One step-18 read also repairs the four existing stride-27 reads at $0,27,54,81$. The resulting determinant is 36 modulo 109 for root 11 and 15 for root 99, so the repair lifts to every base-109 precision on either branch. Reversing the sign of the real drive and combining the two complete Choi differences reads their odd and even parts directly. A real golden-spaced ladder checks the leading powers on drives independent of the derivative calculation. [Golden-stride theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-stride-spectral-recovery-theorem)

This selection rule also gives a bound at fixed heat. Let $b=\|OHV\|=\|OH_0V\|$, $d=\|D\|$ and $T=|g|$ for opening drive $g$. Unitarity and the vacuum-to-occupied coupling give $\|Oe^{-isH_0}\psi\|\leq bs$ and $\|Ve^{-iuH}O\|\leq bu$. Duhamel then bounds the state difference by $dbT^2/2$ and its vacuum component by $db^2T^3/6$. After the support trace, the vacuum terms in the Choi difference cost at most twice the vacuum state error. The occupied terms cost at most $2bT$ times the state error. Consequently

$$
\big\|J_H(g)-J_{H_0}(g)\big\|_1\leq \tfrac43 db^2 T^3.
$$

For a state-dependent tail estimate, put $f(s)=\|D e^{-isH_0}\psi\|$ with the sign of the drive included in the generator. The two terms in the bound become $2b\int_0^T(T-s)f(s)\,ds$ and $2bT\int_0^T f(s)\,ds$. In the control orbit the high-sector amplitude is exactly $-i\int_0^s QHV\,v(u)\,du$, where $v$ here denotes the vacuum-sector trajectory. It feeds back through $-(QHV)^\dagger(QHV)\int_0^s v(u)\,du$ in the vacuum evolution and continues directly to Bob before the trace. For the retained occupied trajectory $l$, the remaining defect satisfies

$$
f(s)\leq\|QHL\,l(s)\|+\|H\|\int_0^s\|QHV\,v(u)\|\,du.
$$

The Wilson–Parseval test on the initial packet bounds only one input to the second map. A continuum witness bound needs control of the two maps along the evolution and of the detector's matrix entries. The bounded-field hypothesis at positive heat follows from the underlying JT boundary construction for these free fields. [Bounded JT boundary fields](https://arxiv.org/html/2611.15452v1#S4)

The occupied extension couples an incoming primary to a distinguishable particle and only then symmetrizes. Its angular coefficient cancels the corresponding lowest-weight factor at every relative degree. Wilson Parseval then bounds the omitted primary mass for an occupied creation, including coherent sums over incoming copies. The 112- and 144-node replays remove an apparent overcount on the original energy quadratures. An exact within-shell phase witness and an independent one-creation gain bound specify the data needed for the next trajectory-level estimate. Occupied Parseval bound and dimensional controls ([archive reference 8](#research-archive-8))

### Signed drive and strong-opening tests

Both arms use the native normal-ordered opening, the same prepared code and the frozen base-109 golden aperture. The intervention removes occupied interactions involving degree above four. It preserves the first state derivative exactly on every grid, the vacuum component of the second-order state coefficient within $7\times10^{-15}$ in normalized state norm, and the complete opening-off Choi state. The latter returns Bob's ground state. The independently contracted Choi matrices agree with the native read. The opening Lanczos defect bound is below $2\times10^{-13}$ on every arm at the strong drive.

With two-support re-scattering included in the intervention, the cubic Choi coefficient has half trace norm $2.012\times10^{-4}$ on both 16-node runs and $9.223\times10^{-4}$ on 24 nodes. The odd Choi difference formed from the signed runs at $|g|=0.01$ agrees with the cubic forecast within $0.61\%$ in half trace norm. Restricting the intervention to high primaries with at least four supports leaves the cubic coefficient at numerical residual scale and gives a quartic coefficient of $2.932\times10^{-4}$. Its even Choi difference agrees with the quartic forecast within $1.24\%$ at the same drive. The signed golden holdouts at $|g|=0.01\varphi$ and $0.01\varphi^2$ show increasing higher-order contributions. The leading-order forecast deteriorates further at $|g|=0.08$.

| Energy nodes, particle cap, primary cap | Suppressed occupied edges | Native minimum partial transpose | Control minimum partial transpose | Choi trace distance |
| --- | --- | ---: | ---: | ---: |
| 16, 4, 6 | Two supports and above | $-1.3404\times10^{-10}$ | $+2.0559\times10^{-11}$ | $9.7594\times10^{-6}$ |
| 16, 6, 6 | Two supports and above | $-7.3833\times10^{-11}$ | $+2.4114\times10^{-11}$ | $7.5653\times10^{-6}$ |
| 24, 4, 8 | Two supports and above | $-3.7460\times10^{-9}$ | $-4.6907\times10^{-14}$ | $3.9707\times10^{-5}$ |
| 24, 4, 8 | Four supports and above | $-3.7460\times10^{-9}$ | $-2.8723\times10^{-9}$ | $5.6969\times10^{-6}$ |

At drive $-0.70$ the two-support-inclusive intervention reverses the computed sign on both 16-node regulators and leaves a negative eigenvalue roughly 80,000 times smaller on the 24-node regulator. The four-support-only arm retains a substantial negative eigenvalue. The power law identifies where the effect first enters. The strong-drive comparison carries the entire series through Bob's gate. Two-grid replay ([archive reference 9](#research-archive-9)) · Six-particle holdout ([archive reference 10](#research-archive-10)) · Four-support control ([archive reference 11](#research-archive-11))

For the 24-node two-support difference at second order, the squared state coefficient above raw primary degree four is $79.7019$ in the simulation normalization. The base-109 phase read recovers it within $2.4\times10^{-12}$. A six-phase read assigns just $0.03910$ to residues above four, because degrees 6, 7 and 8 fall on residues 0, 1 and 2. These are predicted measurement aliases of the occupied-state degree $d$. The first-pair count uses $d/2$ as its label. The propagation in all arms keeps complex phases. The remaining continuum estimate must bound the two leakage maps on the evolving trajectory.

## Integrate both leakage paths against Bob's witness

Put the drive into the skew-Hermitian generator $K$ and use fractional pulse time $s\in[0,1]$. Let $u(s)=e^{sK}\psi$ be the full opening and $h(s)=e^{sK_0}\psi$ the hybrid that keeps every vacuum connection and removes occupied interactions involving the high-primary block $Q$. Denote the vacuum by $V$, the retained occupied block by $L$, and all occupied support by $O=L+Q$. The hybrid's high component is

$$
q(s)=Qh(s)=\int_0^s QKV\,Vh(a)\,da.
$$

Thus the forcing difference $r(s)=(K-K_0)h(s)$ consists exactly of the direct occupied scatter $QKL\,Lh(s)$ and the action $OKQ\,q(s)$ on the history fed by the vacuum. The latter includes occupied re-scattering of the emitted high packet. The terms remain complex until the final detector expectation.

Let $W$ be the partial transpose of a rank-one projector on the reference and Bob, and let $B$ be $W$ pulled back through Bob's complete gate. Its action includes the identity on Alice and the joint-energy environment. Define the backward state $z(s)=e^{-(1-s)K}B(u(1)+h(1))$. Duhamel and polarization give an exact witness correction for normalized prepared states,

$$
\operatorname{Tr}\!\left[W(J_{K}-J_{K_0})\right]
=\operatorname{Re}\int_0^1\langle z(s),QKL\,Lh(s)\rangle\,ds
+\operatorname{Re}\int_0^1\langle z(s),OKQ\,q(s)\rangle\,ds .
$$

The two integrals weight a physical leakage by the part of the backward witness that can see it. A sufficient continuum estimate can therefore use $\|Qz(s)\|$ or $\|Oz(s)\|$ with the respective source norms, or evaluate their signed overlaps with a certified remainder. The exact finite replay here constructs the backward state from both endpoint solutions. It measures the two routes and checks their closure against the direct witness difference. [Goal-oriented residual estimates](https://arxiv.org/abs/math/0305006) · Native implementation ([archive reference 12](#research-archive-12))

Forward and backward Lanczos modes give the signed integrals by integrating their complex exponential pairs. The separate source norms use positive Gauss nodes with a Taylor remainder. A base-109 phase read checks which raw degree labels carry the peak forcing. The measured 24-node direct-scatter peak has squared weight $14.668$ above degree four. The six-phase observer assigns $0.267$ to high residues, while the 109-phase observer recovers $14.668$. The same physical Bob gate and exact split-ring golden calibration apply to both opening arms.

| Energy nodes, particles, wide degree | Retained occupied degree | Direct occupied scatter | Vacuum-fed history | Total change in fixed witness |
| --- | ---: | ---: | ---: | ---: |
| 24, 4, 8 | 4 | $-1.150\times10^{-10}$ | $-6.772\times10^{-9}$ | $-6.887\times10^{-9}$ |
| 16, 6, 8 | 6 | $+1.319\times10^{-11}$ | $-1.432\times10^{-9}$ | $-1.419\times10^{-9}$ |
| 16, 4, 12 | 8 | $-4.785\times10^{-9}$ | $-2.910\times10^{-9}$ | $-7.696\times10^{-9}$ |
| 16, 4, 16 | 8 | $-2.287\times10^{-9}$ | $-2.977\times10^{-9}$ | $-5.264\times10^{-9}$ |

The signed sums agree with direct finite witness subtraction within $2.2\times10^{-20}$. The vacuum integral reconstructs the hybrid high amplitude at 17 checks with normalized state error at most $9.1\times10^{-14}$. Each witness is selected from the corresponding full reference except at degree 16, where the exact degree-12 witness is frozen in advance. Its full expectation changes from $-1.600\times10^{-9}$ to $-1.160\times10^{-9}$, and the route with the larger magnitude changes. The degree-12 and degree-16 hybrids have their own negative partial-transpose eigenvalues and give positive expectations for the witness in the table. The unweighted route RMS norms lie between 2.07 and 4.78 in normalized state units. For the first three grids, entrywise detector bounds allow normalized state errors of about $1.16\times10^{-5}$ to $2.90\times10^{-5}$ before losing the finite witness. Degree-eight and degree-twelve data ([archive reference 13](#research-archive-13)) · Six-particle holdout ([archive reference 14](#research-archive-14)) · Frozen-witness degree-16 holdout ([archive reference 15](#research-archive-15))

### Audit the tails of the two-support packets over the pulse

Use a 109-node positive time rule to factor the covariance of the actual hybrid trajectory. The factor keeps the complex amplitudes entering the source norms. For the two-support return the same factor is shared by both field orderings so their interference survives. Lift the density-weighted energy amplitudes from the native nodes to a finer quadrature and apply the untruncated Wilson–Parseval formula. The extended tail audit covers the scalar vacuum feed and the number-preserving pure two-support scatter. The finite adjoint calculation above also includes the other support and signal sectors.

For the scalar vacuum feed, 108 and 144 target energy nodes give squared auxiliary complements above degree 432 of $1.1912$ and $1.1914$ on the same 24-node core path. Refining the opening to 32 core nodes changes it to $0.4125$ at 144 target nodes. The analytic energy charge beyond spectral label 24 is smaller than the primary complement. The change under core refinement shows that testing the final quadrature alone cannot control the lifted trajectory. Scalar vacuum implementation ([archive reference 16](#research-archive-16)) · 24-node core ([archive reference 17](#research-archive-17)) · 32-node core ([archive reference 18](#research-archive-18))

For the occupied branch, annihilate one support quantum from the low-degree pair on the actual strong trajectory and apply the opposite-side creation. The two orders are evaluated coherently on the occupied pair. The Wilson shell norms reproduce the native same-grid actions to $9\times10^{-16}$ through degree eight. Above degree 432 the separate squared auxiliary complements at 144 fine nodes are $0.003796$ for each order. Symmetrization and the triangle inequality give a combined RMS tail estimate of $2\sqrt{2(0.003796)}=0.1743$ on this lifted packet. The square-root estimate uses numerical energy quadrature. A detector-weighted bound would need the signed or norm-controlled overlap with the continued adjoint, in addition to controlling trajectory interpolation and the remaining physical sectors. Occupied-pair implementation ([archive reference 19](#research-archive-19)) · Occupied Wilson runs ([archive reference 20](#research-archive-20))

The continuous lift preserves every value on the same 32-node native grid and enforces common boundary values across its spectral panels. On the 144-node read it changes the scalar vacuum complement above degree 432 from $0.4125$ to $0.1117$. Resolving even degrees 434 through 654 captures $0.02272$ in squared physical forcing on that lifted trajectory. The remaining auxiliary complement above degree 654 is $0.06606$. At the first base-109 digit, degrees 0, 218, 436 and 654 share one residue. The observed bin has mass $0.128359$, of which $0.119024$ is actual degree zero. Four high-digit phase tags separate all four contributions with condition number 1.040. The continuum witness remains open. The sensitivity to interpolation is visible at fixed native grid and the remaining adjoint-weighted physical tail has no quantitative enclosure at the sign scale. Continuous lift and third alias ([archive reference 21](#research-archive-21))

## Calibration as system identification

In transfer-function identification, a short record specifies a realization on the directions excited and read by the apparatus. The quantum version would use the Gram matrix $G_{ab}=\langle x_a,x_b\rangle$ of phase-referenced pulse histories, the mixed action record $A_{ab}=\langle x_a,Hx_b\rangle$, and Bob’s separately measured cross-history output blocks. On the range of $G$ these records give the projected generator $G^{-1/2}AG^{-1/2}$ and the detector quadratic form. The output blocks are required because equal source overlaps allow different embeddings into Bob’s observed and unobserved modes. The numerical pilot uses native generator actions, which directly supply the response subspace in this experiment. [System identification from input-output records](https://ntrs.nasa.gov/citations/19850022899)

A uniform clock has an exact alias. Rates $\omega$ and $\omega+2\pi k/\Delta$ give the same phase at each integer tick of $\Delta$. The companion clock $\rho\Delta$ separates them with chord $2|\sin(\pi k\rho)|$. The golden minimal polynomial yields $\|k\rho\|\geq 1/(\sqrt5 k+1/2)$ by evaluating the nonzero integer $m^2+mk-k^2$ at the nearest integer $m$ to $k\rho$. In the first 108 aliases the least separation is **0.03157** at $k=89$. The finite base-109 bridge has its own exact kernel. At precision $109^2$ the regular three-read solve is unique, a single gap 54 gives $109^2$ compatible solutions, and gap $54\cdot109$ gives $109^4$. The real companion clock supplies distinct phase observations. The modular bridge checks the digital record and detects when lifting digits leaves an unresolved fiber. Clock and split-ring controls ([archive reference 1](#research-archive-1)) · Existing golden solver ([archive reference 22](#research-archive-22))

The native test keeps the 109-node pulse covariance and replaces the 80-action frequency pilot with 27 or 44 Lanczos actions. The golden window runs from zero to $-0.70/\varphi=-0.43262$. The gate weights are frozen and the pilot precedes the Choi read. The $-0.52$ holdout uses an independent native rotation. The same 80-step projected propagation and defect audit are used after calibration.

| Grid and calibration | Omitted matter modes | Choi error at $-0.70$ | Witness interval |
| --- | ---: | ---: | --- |
| 16 nodes, 27 actions, golden window | 42 | $1.33\times10^{-12}$ | Below zero |
| 24 nodes, 27 actions, golden window | 36 | $2.90\times10^{-9}$ | Crosses zero |
| 24 nodes, 27 actions, golden window | 43 | $1.01\times10^{-10}$ | Below zero |
| 24 nodes, 44 actions, golden window | 43 | $1.01\times10^{-10}$ | Below zero |
| 24 nodes, 27 actions, full window | 36 | $3.48\times10^{-12}$ | Below zero |
| 24 nodes, 80 actions, full window | 36 | $3.44\times10^{-12}$ | Below zero |

At 36 modes the golden pilot forecasts the negative witness at the held-out $-0.52$ on both grids. At $-0.70$ the finer grid needs 43 of its pilot directions. The same-depth full-window control recovers the strong witness with 36. The extra 17 actions in the golden window change the result little once the observed trajectory span is limiting. The full-window test reduces calibration actions from 80 to 27. End-to-end speed and calibration using only Bob’s experimental records remain unmeasured. 16-node golden pilot ([archive reference 23](#research-archive-23)) · 24-node golden pilot ([archive reference 24](#research-archive-24)) · 44-action control ([archive reference 25](#research-archive-25)) · Same-depth full-window control ([archive reference 26](#research-archive-26)) · 80-action reference ([archive reference 27](#research-archive-27))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/jt-continuum-observer-audit.json`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_continuum_observers.py`
- <a id="research-archive-3"></a>Archive reference 3 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_nested_energy_audit.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/jt-nested-energy-cutoff/job-8eec51a37c49/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_primary_parseval.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/jt-primary-parseval/job-54d4f383e867/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_primary_rescattering.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/jt-primary-multiplicity-and-109-clocks.md#a-parseval-bound-for-an-occupied-insertion`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/jt-primary-rescattering/job-ea34a9c0a365/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/jt-primary-rescattering/job-617d348b2a0a/report.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/jt-primary-rescattering/job-3bad19d20339/report.json`
- <a id="research-archive-12"></a>Archive reference 12 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_trajectory_leakage.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/jt-trajectory-leakage/job-98371d38bae4/report.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/jt-trajectory-leakage/job-bdfb2f5737bc/report.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/jt-trajectory-leakage/job-e4f5c08ad13a/report.json`
- <a id="research-archive-16"></a>Archive reference 16 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_vacuum_trajectory_tail.py`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/jt-vacuum-trajectory-tail/job-dc7cf5590080/report.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/jt-vacuum-trajectory-tail/job-c4a58563e49f/report.json`
- <a id="research-archive-19"></a>Archive reference 19 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_pair_return_trajectory_tail.py`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/jt-pair-return-trajectory-tail/job-6a2ed0fac461/report.json`
- <a id="research-archive-21"></a>Archive reference 21 · `research/papers/mathematics-of-hidden-information/code/results/jt-vacuum-trajectory-tail/job-748ac47f8f32/report.json`
- <a id="research-archive-22"></a>Archive reference 22 · `prime-spf-exploration/2026-11-22/mills-mask/golden_bridge_solver.py`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-short-pilot/job-3231e102a4c8/report.json`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-short-pilot/job-13fc78864f89/report.json`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-short-pilot/job-52ed0d068f29/report.json`
- <a id="research-archive-26"></a>Archive reference 26 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-short-pilot/job-c975bb0fb9ae/report.json`
- <a id="research-archive-27"></a>Archive reference 27 · `research/papers/mathematics-of-hidden-information/code/results/jt-support-frequency-reduction/job-48d1c7ba22c4/report.json`
