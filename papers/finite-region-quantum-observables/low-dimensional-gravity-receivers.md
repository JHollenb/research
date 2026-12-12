---
title: "Continuum Receivers, Regulator Defects, and Capacity Bounds in Low-Dimensional Gravity"
type: research-paper
status: draft
date: 2026-11-28
tags: [btz, jt-gravity, rst, quantum-channels, antidegradability, black-hole-information]
---

# Continuum Receivers, Regulator Defects, and Capacity Bounds in Low-Dimensional Gravity

Jacob Hollenbeck

## Abstract

We study three operational receiver questions in models of three- and two-dimensional gravity. For a circular BTZ Dirichlet annulus at fixed positive physical radial aperture, the finite-coupling Hamiltonian converges in norm resolvent and a matched coherent pair receiver converges in diamond norm on compact time intervals. The zero-coupling derivative of a sharp interior radial transfer has a two-particle norm diverging as the reciprocal aperture. In free-matter JT, bounded local boundary gates give an exact source-off replacement channel. Hard matter truncation violates the boost algebra and finite receivers can exhibit source-off entanglement at a zero-margin detector. A general qubit-channel bound gives antidegradability when the mean output excitation is at most one quarter. Finally, a stress-matched RST diary in an omitted affine interval commutes with the ordinary outgoing matter algebra. We derive a channel-distance requirement for perfect recovery and a separate time bound for smooth local reflection under the fixed energy budget.

## 1. Receiver convention

A receiver includes its physical preparation, coupling, readout and every flagged outcome. For a qubit input the normalized Choi state is $J_{AB}=(\mathrm{id}_A\otimes\mathcal N)(|\Phi\rangle\langle\Phi|)$, where $|\Phi\rangle$ is a normalized Bell state and $A$ is an untouched reference. We use the diamond norm without a factor of $1/2$. We distinguish the positivity margin of a witness, the operational distance between channels and the unassisted capacity for repeated independent uses. The aperture stays fixed when removing numerical cutoffs unless the limiting experiment specifies otherwise.

## 2. Circular BTZ at a fixed radial aperture

Consider the massless circular sector on a Dirichlet annulus in the vacuum tortoise coordinate $y\in[y_i,y_o]$. Let $w(y)=\sinh^2 y>0$ on the chosen compact annulus and $\omega_n$ be the free frequencies. A physical radial width $\sigma>0$ replaces each differentiated and momentum mode coefficient by its product with $g_n=e^{-\sigma^2\omega_n^2}$ before forming the Wick quadratic $e_\sigma(y)$. With free dispersion restored, the Hamiltonian is

$$
\begin{aligned}
c(y)&=\frac{\kappa w(y)}{2\pi},\qquad
\partial_y T_\sigma(y,s)=-c(y)e_\sigma(y)T_\sigma(y,s),\quad T_\sigma(s,s)=I,\\
G_\sigma(s)&=T_\sigma(y_o,s)T_\sigma(y_o,s)^\dagger,\\
F_\sigma&=w(y_i)^{-1}G_\sigma(y_i)+\int_{y_i}^{y_o}(w^{-1})'(s)G_\sigma(s)\,ds,\\
H_\sigma&=d\Gamma\big(\omega(1-g^2)\big)
+\frac{\pi}{\kappa}\big[w(y_o)^{-1}I-F_\sigma\big].
\end{aligned}
$$

The integral expression follows by radial integration by parts with the noncommuting transfer kept in its original order. The free correction compensates the smoothing of the stress integral at zero coupling. At nonzero coupling the heat window defines part of the interaction.

**Theorem 1.** For fixed $\sigma>0$ and finite $\kappa>0$ in this circular annulus, simultaneous removal of the mode and occupation cutoffs gives norm-resolvent convergence to a semibounded Hamiltonian with compact resolvent and a simple vacuum. The matched flagged pair receiver converges in diamond norm uniformly on compact time intervals.

**Proof.** The filtered coefficient vectors vary continuously in $\ell^2$ with uniform Gaussian tails. The Wick stress has a scalar lower bound $e_\sigma(y)\ge-v_\sigma(y)$, so each transfer and adjoint has norm at most $\exp\int c v_\sigma$. For $L=\mathsf N+1$, the pair terms change occupation by two. For $r=1,2$, the commutators $[L^r,e_\sigma]L^{-r}$ are uniformly bounded over the cutoffs, controlling the transfer on $D(L^r)$. Duhamel comparison on $D(L^2)$ controls the error by the mode-vector tails and $O(m^{-1})$ for smaller particle ceiling $m$. This yields strong convergence of the transfer and adjoint uniformly in the radial endpoints. The radial integral then gives uniformly bounded geometric terms converging strongly.

The diagonal part of $H_\sigma$ has positive one-particle energies tending to infinity. Its resolvent is compact. With free spectators, the changes of the diagonal parts have relative norm bounded by $\sup_{n>N}g_n^2/(1-g_n^2)$. Multiplying the bounded geometric difference by the compact diagonal resolvent gives norm convergence. Resolvent factorization at a sufficiently large imaginary spectral parameter yields norm-resolvent convergence of the full operators. The real Gaussian transfer is positivity preserving. The compact free semigroup has a strictly positive product Mehler kernel and the positive-preserving geometric insertions preserve that term in the Dyson expansion. Positivity improvement gives a simple ground state with nonzero positive free-vacuum overlap. Norm-resolvent convergence gives the vacuum projection and the corresponding vacuum-plane rotation.

Let $V$ isometrically insert the two pair rails, $U_\sigma$ carry the free vacuum to the true vacuum by the matched plane rotation, and $E_g$ be the true vacuum energy. Put $M_\sigma(t)=V^\dagger U_\sigma^\dagger e^{-it(H_\sigma-E_g)}U_\sigma V$. The channel is

$$
\rho\mapsto M_\sigma\rho M_\sigma^\dagger
\;\oplus\;\operatorname{Tr}[(I-M_\sigma^\dagger M_\sigma)\rho]\,|e\rangle\langle e|.
$$

Convergence of the dynamics on the finite port is uniform on compact time intervals and gives operator norm convergence of the success matrix. Expanding the two channel components bounds diamond distance by $4\|M_{\sigma,N,m}-M_\sigma\|$. This construction concerns the annulus pair port. A two-sided loaded local receiver requires additional dynamics. [Radial proof and receiver](../mathematics-of-hidden-information/btz-continuum-with-finite-aperture.md) · Matched vacuum and pair preparation ([archive reference 1](#research-archive-1))

### The sharp interior derivative

For an interior point $s$, the free-vacuum first derivative at $\kappa=0$ of $T_\sigma(y_o,s)^\dagger$ is a pure pair vector. Its pair matrix before filtering has leading large-mode form, with $L_y=y_o-y_i$ and $k_n=\pi n/L_y$,

$$
W_{mn}(s)=-\frac{w(s)}{L_y}\frac{\sqrt{k_mk_n}}{k_m+k_n}
\sin[(k_m+k_n)(s-y_i)]+o(1).
$$

Integrating the radial mode identity leaves an endpoint term. The outer Dirichlet wall kills its boundary contribution, while the interior endpoint retains the displayed term. The bulk remainder has an extra inverse-frequency factor. In sums over large comparable modes the squared oscillation averages to $1/2$. The two-boson norm gives the factor $2$ times the squared Hilbert–Schmidt norm of the pair coefficient. Rescaling by $(x,z)=(\sigma k_m,\sigma k_n)$ uses the integral $\int xz(x+z)^{-2}e^{-2(x^2+z^2)}dx\,dz=(\pi-2)/16$ on the positive quadrant. This gives

$$
\lim_{\sigma\downarrow0}\sigma^2
\left\|\left.\partial_\kappa T_{\kappa,\sigma}(y_o,s)^\dagger\Omega\right|_{0}\right\|^2
=\frac{w(s)^2(\pi-2)}{256\pi^4}.
$$

At hard mode ceiling $N$, the corresponding norm grows linearly in $N$. The divergent vector is orthogonal to the vacuum, so any scalar vacuum-energy adjustment leaves this first-order divergence intact. The result concerns differentiability on the free vacuum at zero coupling. A sharp finite-coupling construction remains open. [Endpoint and hard-cutoff estimates](../mathematics-of-hidden-information/btz-continuum-with-finite-aperture.md#resolve-the-singularity-of-an-interior-sharp-cut) · Numerical endpoint tests ([archive reference 2](#research-archive-2))

### A signed rate read on the fixed-geometry optical collector

For a separate BTZ optical collector on a prescribed loaded geometry, let \(p\) be receipt and \(a\) the successful Bell overlap before conditioning on receipt. Their sharp worst-case coherent information is \(2p-1-p[h_2(a/p)+(1-a/p)\log_2 3]\). A signed linear lower bound lets the rate proof use the propagated optical rows directly. The frozen collector has a sufficient row budget \(d<6.80\times10^{-4}\) for the positive-rate claim with fixed preparation and no other errors. The rate certificate awaits a bound on the continuous row residual. This collector and its cutoff estimate use a specified compact readout and prescribed geometry. [Proof and numerical threshold](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/btz-outgoing-field-recovery-and-meter-bound.md#a-direct-two-observable-bound-for-the-limiting-rate)

## 3. JT locality, cutoff defects, and capacity

### A continuum source-off target

In the free-matter JT protocol take bounded heat-smoothed boundary operators $B_i(\tau)=e^{-\tau H_i}O_i e^{-\tau H_i}$ with the stated $\Delta=1$ signal and $\tau>0$. Opposite-boundary operators commute in the continuum theory, including their free translates. Finite products of local laboratory gates are then unitary. With the interboundary opening absent, Alice's operation commutes with Bob's observable algebra and Bob's output is a replacement channel. A bounded support gate can be defined separately using an independent $\Delta=1$ support field. For $U_g=e^{-ig S_LS_R}$ the exact first-order identity is

$$
\left.\partial_g[L,U_g^\dagger R U_g]\right|_0=i[L,S_L][S_R,R].
$$

It follows from opposite-boundary commutation. The complete source-on Choi state also includes detector excitation and higher-order effects. The archived continuous $\Delta=1/2$ opening is another protocol whose approximate loaded evolution needs its own estimates. [Boundary heat regularization and domain](https://arxiv.org/html/2611.15452v1#S4) · [Receiver definitions](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md#define-the-receiver-by-bounded-local-boundary-gates)

An energy-selective Bob uses a raising operator $F_{\mathrm{low}}(H_R)O_RF_{\mathrm{high}}(H_R)$ with disjoint low and high bands and starts in his ground state. The prepared right boundary lies in the low band. Alice and free evolution preserve this band with the source off. Bob's raising operator annihilates the state, giving exact ground-state replacement. At finite regulator, check the high-band weight before Alice, after Alice, and at detection, and compare the full source-off Choi matrix to replacement.

### A finite regulator can give false entanglement

Suppose $[J_-,J_+]=2H$ and $\Pi$ is a hard energy compression whose range is invariant under $J_-$. Inserting $I=\Pi+(I-\Pi)$ and compressing gives

$$
[\widehat J_-,\widehat J_+]-2\widehat H
=-\Pi J_-(1-\Pi)J_+\Pi .
$$

The missing raising transitions give a negative semidefinite upper-shell defect, since $J_+^\dagger=J_-$. A positive-energy finite-dimensional compression cannot obey the exact algebra, by the trace of a finite commutator. The generator identity locates one fault in the regulator. It supplies no complete budget for the leakage of a particular apparatus.

Ground-state replacement has zero eigenvalues under partial transpose. An arbitrarily small amplitude-damping transmission of receipt probability $r$ produces eigenvalue $-r/2$ in the normalized Choi partial transpose. Thus a cold detector can resolve tiny artificial transfer with no positive margin. In the 39-point cap-18 energy-selective replay, the source-off right high-band weight rises from $2.10\times10^{-17}$ before Alice to $1.37\times10^{-4}$ after Alice and $2.07\times10^{-4}$ at detection. The detector excitation is $4.36\times10^{-6}$ and the source-off partial-transpose minimum is $-2.68\times10^{-6}$, despite a trace-preserving error below $4\times10^{-11}$. A length refinement can lower the band weight while increasing the magnitude of the false negativity. Finite comparisons therefore need both the causal control and a bound on the relevant Choi entries for a continuum witness. [Causal failure and algebra proof](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md#energy-selection-exposes-a-false-entanglement-signal) · Source-off data ([archive reference 3](#research-archive-3))

### Antidegradability from mean detector excitation

**Theorem 2.** A trace-preserving qubit-to-qubit channel with normalized Choi state $J$ is antidegradable if $p=\langle1|J_B|1\rangle\le1/4$ in a fixed output basis. Its unassisted quantum capacity for independent uses is zero.

**Proof.** Write Bob's diagonal blocks on the reference as $A,D$ and the off-diagonal block as $C$. Trace preservation gives $A=I/2-D$ and $p=\operatorname{Tr}D$. Positivity gives $C=A^{1/2}VD^{1/2}$ for a contraction $V$, so $\|C\|_{\mathrm F}^2\le p/2$. Since $\operatorname{Tr}D^2\le p^2$,

$$
\operatorname{Tr}J^2=\operatorname{Tr}(A^2+D^2)+2\|C\|_{\mathrm F}^2\le\tfrac12+2p^2,\qquad
\operatorname{Tr}J_B^2\ge(1-p)^2+p^2 .
$$

The purity gap is at least $1/2-2p$. The two-qubit symmetric-extension criterion is $\operatorname{Tr}J_B^2\ge\operatorname{Tr}J^2-4\sqrt{\det J}$. Our sufficient inequality yields the extension and therefore antidegradability. [Two-qubit symmetric extension](https://arxiv.org/abs/1310.3530) · [Antidegradable qubit channels](https://arxiv.org/abs/1712.03399)

The threshold is sharp as a universal bound from $p$ alone. For amplitude damping with excited-state survival $r$, the maximally mixed input gives $p=r/2$ and the environment excitation is $(1-r)/2$. Its coherent information is $h_2(r/2)-h_2((1-r)/2)>0$ whenever $r>1/2$, by monotonicity of the binary entropy on $[0,1/2]$. Thus channels with positive unassisted quantum capacity have $p$ arbitrarily close to $1/4$ from above.

Some refined finite replays of the loaded three-pulse apparatus have a negative partial transpose and a positive purity gap close to $1/2$. These quantities describe different channel properties. For example, on the corrected eight-particle, 40-node replay the selected three-pulse Choi minimum is $-1.02\times10^{-9}$. The loaded continuum claim requires independent bounds on occupied support and primary histories. A continuum estimate of $p\le1/4$ would give the capacity conclusion without resolving the much smaller entanglement margin. For an odd principal partial-transpose block with upper diagonal bounds $p_1^+,p_2^+$ and a fixed quadrature lower bound $L$ on its coherence, $L^2>p_1^+p_2^+$ suffices for a continuum entanglement certificate. Corrected occupied receiver data ([archive reference 4](#research-archive-4)) · [Loaded history and cutoff bounds](../mathematics-of-hidden-information/jt-loaded-history-certificate.md)

## 4. An evaporating RST diary

Use dimensionless RST coordinates $u=-\ln[-(x^-+P)]$, $v=\ln x^+$ at $\lambda_{\rm RST}=1$. For a single collapse with total moments $P=\int T^f_{++}(x)dx$, $M=\int xT^f_{++}(x)dx$, the matched geometry has $\Omega=-x^+(x^-+P)+M-\tfrac14\ln(-x^+x^-)$. At the joint conditions $\Omega=1/4$ and $\partial_+\Omega=0$ the evaporation time is $u_E=\ln[(e^{4M}-1)/P]$. Early rays reflect on the old timelike boundary and late rays on the shifted post-endpoint boundary. The affine incoming read is

$$
p(u)=
\begin{cases}
-\ln[4(P+e^{-u})],&u<u_E,\\
u-\ln 4,&u>u_E .
\end{cases}
$$

Its image omits $G=(v_-,v_+)$ with $v_-=\ln[(1-e^{-4M})/(4P)]$ and $v_+-v_-=4M$. The omitted interval is finite in the incoming affine coordinate even when the Kruskal shift is small. [RST geometry and endpoint](https://arxiv.org/abs/hep-th/9206070) · [Ray derivation](../mathematics-of-hidden-information/rst-diary-radiation.md#the-reflected-ray-map)

### A stress-matched diary in the outgoing commutant

Encode a diary into the one-occupation rails $|10\rangle,|01\rangle$ of two identical chiral spectator oscillators smeared with compact support $K\subset G$. Species exchange makes the diagonal total-stress compressions equal. Species parity removes the off-diagonal compression. The code has a common stress record in the fixed-shock, leading large-$N$ comparison. A local swap writes the diary into these rails. The pulled-back ordinary outgoing matter smearings have support outside $G$, so by locality their algebra commutes with the local write. This extends to products, the von Neumann closure and mixed early–late correlators. The scalar prescribed endpoint stress is common to the code.

The reference and the ordinary outgoing field are therefore in a product state with reference marginal $I/2$. Any radiation-only qubit decoder on this algebra has Bell fidelity $1/4$. The rail flip $|10\rangle\langle01|+|01\rangle\langle10|$ is an explicit observable in the outgoing commutant that retains the missing coherence. For a packet in either escaping interval, the inverse ray map carries both canonical smearings to the outgoing field and gives a coherent decoder.

For two channels defined on a common physical radiation output, the change in decoded Bell probability under a common decoder is at most $\|\mathcal N_1-\mathcal N_0\|_\diamond/2$. A channel permitting fidelity one for this diary must therefore differ from the local replacement channel by at least $3/2$ on the common output. Under the island prescription the enlarged wedge contains the diary after its support enters. In the specified $M=P=8$ shock and $K=[15.8,16.2]$ the entry is complete at $u=16.48768$. Applying the reference-dependent island entropy prescription to the spectator comparison gives the corresponding mutual-information change. An actual decoder on the gravitational radiation algebra needs a representation of the off-diagonal diary operators there. The common-output norm bound applies once both channels are assigned to one output. [Island saddle and reference comparison](../mathematics-of-hidden-information/rst-diary-radiation.md#island-entry-of-the-same-diary) · [RST island prescription](https://arxiv.org/abs/2004.13857)

### Smooth reflection under the same energy budget

Consider a smooth strictly increasing extension of the pre-endpoint ray history, eventually affine, with emitted energy at most the RST ADM energy. Write $g=\ln p'$. The conformal free-field flux is $N(g'^2-2g'')/(48\pi)$. The integrated square before $u_E$ is $4M-1+e^{-4M}$ and the available tail integral in the same units is $a=1-e^{-4M}$. At the endpoint $g(u_E)=-4M$. Cauchy–Schwarz gives $g(u_E+t)\le-4M+\sqrt{at}$, so

$$
p(u_E+t)-v_-\le\frac{2e^{-4M}}{a}\big[(\sqrt{at}-1)e^{\sqrt{at}}+1\big].
$$

At $M=8$ the last edge of the stated diary needs at least $954.0849$ additional retarded-time units. Traversing all of $G$ needs at least $983.4170$, and restoring unit ray slope requires at least $1024$. These are lower bounds for the stated smooth local reflection class, independent of the common-output channel-distance test. The sharp matched history instead omits the gap and carries the prescribed scalar endpoint pulse. [Conformal flux law](https://arxiv.org/abs/1404.0602) · [Endpoint energy and exact replay](../mathematics-of-hidden-information/rst-diary-radiation.md#energy-bound-on-a-smooth-reflection-through-the-missing-interval)

## 5. Scope and reproducibility

The BTZ proof fixes the aperture before removing regulators and uses a finite pair port on the circular annulus. The JT algebra and capacity results give exact tests on the appropriate channels while full occupied continuum error bounds remain open. The RST result addresses the specified semiclassical outgoing matter algebra, with a separate conditional comparison to the gravitational radiation prescription. These are statements about the declared outputs and physical couplings.

The BTZ radial data ([archive reference 2](#research-archive-2)), [JT causal and occupied replays](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md), and [RST endpoint solver and receipts](../mathematics-of-hidden-information/rst-diary-radiation.md#reproduce-the-continuum-checks) record the cutoffs, preparation and numeric checks.

## Appendix A. Loaded JT bounds and numerical aperture design

This appendix records the proof obligations for a continuum extension of the loaded finite JT witness. It also records the finite-clock numerical basis used in the archived pulse design. The locality, antidegradability and affine-gap statements in the main text are independent of that basis.

### Regulated receiver and convergence history

The bounded JT receiver gives a continuum observer with a precise source-off kernel. Each heat-regularized gate belongs to its own boundary algebra. Their commutation implies that every Bob measurement is independent of the input qubit when the opening is off, including joint measurements with its reference. Turning on a product of bounded support operators supplies a calculable first-order commutator of the two boundary responses. The regulated full channel then measures how much of that response survives detector excitation and truncation. [Continuum-defined JT receiver and cutoff audit](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md)

Disjoint local energy bands refine that check. When Bob starts in the ground state and the prepared right boundary lies below the detector's input band, the source-off detector cannot excite in the continuum protocol. The original length-grid solver spuriously populated that band and produced a negative source-off partial transpose. The joint-energy solver preserves the opposite boundary energy under each local gate, so Bob stays in the ground state with the opening off. The opening-on test exposed a separate ambiguity in the sum over virtual support excitations. Evaluating the support-vacuum return directly restores agreement between the two weak support orders and yields a separable complete qubit channel at the tested weak openings. The sender-dependent response remains visible. [Energy-band control and complete quantum channel](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md#evaluate-the-support-vacuum-return-directly)

At the nominal strong opening, the matched particle refinement changes the sign of the smallest partial-transpose eigenvalue between four and five particles. The six-particle channel still carries sender dependence and is separable. This example identifies two independent numerical failure modes for a recovery claim. The source-off test rejects a spurious observer response, and the occupied-particle refinement tests whether the source-on response preserves reference entanglement. [Matched nominal-drive Choi states](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md#raise-the-particle-ceiling-at-the-nominal-opening)

Changing the observer can change that result. The golden inverse demixes three clocked apertures and a base-109 phase bank recovers their complex response and noise cross terms. An aperture fitted at four particles and evaluated as an actual finite-strength receiver preserves reference entanglement at the nominal opening in the six- and eight-particle calculations. At primary degree six the native receiver stays separable, while at degree eight both receivers preserve entanglement. The recovered qubit channel admits a symmetric output extension, so its unassisted quantum capacity is zero for independent uses. [Golden aperture, frozen replays, and capacity test](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md#calibrate-bobs-aperture-through-the-golden-bridge)

Evaluating the support contraction in all occupied sectors revises the native result. The normal-ordered opening with the same frozen golden aperture yields negative partial transpose at the strong opening on both primary cutoffs and on the joint energy and particle refinement. Native and flat apertures also give negative partial transpose in the corrected strong runs. The occupied product restores exact compression across particle and primary cutoffs at fixed quadrature, exposing a sizable omitted degree-eight pair-creation transition. The continuum claim remains unresolved. [Occupied-sector correction and primary residual](../mathematics-of-hidden-information/jt-causal-receiver-convergence.md#evaluate-the-contraction-in-occupied-support-sectors)

The single-signal reduction exhibits a different observer kernel. The target coherence raises total signal-plus-qubit excitation by one, while a counter-rotating insertion changes it by two. The first-order response is therefore invisible for every support occupation. Iterated Duhamel controls the full coherence error by $6.519\times10^{-8}$. The retained read is a bilinear echo of two support histories, with one complex overlap per support shell. In a one-digit base-109 clock the first 54 signed pairs and a constant fill the 109 available directions. The quadratic lift restores the 55th pair, and the real golden inverse reconstructs the resolved shell records. This gives a sufficient scalar inequality for the full channel's continuum sign once the remaining opening and lab actions are enclosed. Single-signal coherence theorem and waveguide tail ([archive reference 5](#research-archive-5))

The signed residual refinement retains mixed forward and adjoint actions. For a 24-by-24 cross block the low digit has rank 94, and the quadratic lift recovers all 1152 signed real directions. The golden inverse reconstructs the native time contraction, which predicts the finer JT receiver. The physical launch uses two scalar Gram moments per cold spectator, and the vacuum opening compression uses a full 33-mode Galerkin matrix enclosed by tensor base-109 quadrature. The occupied physical actions still enter the continuum inequality. [Signed residual and continuum blocks](../mathematics-of-hidden-information/jt-signed-continuum-action.md)

Relative errors in the common occupied Wilson kernel act as Schur multipliers on all primary channels at once. On width-$1/8$ energy panels, the Cauchy radius $\varphi^2/8$ gives a remainder proportional to $\varphi^{-2m}$ and an order-54 continuum coherence charge below $1.302\times10^{-9}$ for the separated representation. The rational diagonal inverse reaches its first nonunit base-109 denominator at order 108. Pair creation into a degree-ten dual uses only eleven intermediate primary channels even though the full number-preserving return still sums over virtual channels. Occupied Wilson representation and pair selection ([archive reference 6](#research-archive-6))

The weighted heat moment bound closes the \(C=35\) energy-exit budget and puts the entire opening generator below 109. The exact square-rate recurrence folds degrees 54 and 55 at residue 41, the center of an order-27 dimension desert. A different use of the same index symmetry exploits conjugation of the propagator. Real-even and imaginary-odd coefficients invert the 109 cosine fold through degree 109. A two-branch factorial bound controls support excursions beyond 81 pairs. The physical energy and primary forms of the loaded histories still decide the sign. Weighted norm, support and parity theorem ([archive reference 7](#research-archive-7))

#### A one-sided error target for the continuum JT receiver

At $C=35$ and the frozen phase tick eight, the sufficient lower bound
on the exact rotating surrogate is $1.9203538841\times10^{-5}$, including
the already bounded surrogate charges. The 44-node degree-ten and 55-node
degree-eight finite channels give phase projections $3.7739653389\times
10^{-5}$ and $3.5239060055\times10^{-5}$ with the same archived receiver.
These leave hypothetical one-sided margins of $1.85361\times10^{-5}$ and
$1.60355\times10^{-5}$ if a continuum estimate is centered on the
respective finite output.

The paired forward and adjoint identity gives a sufficient continuum test.
Let $R_f$ bound the launch mismatch plus the integrated forward defect,
$\eta_z$ enclose the physical adjoint uniformly along the trial history,
and $\eta_{\rm forms}$ cover the signed form and endpoint evaluation errors
outside that adjoint error. For the computed phase projection $\widehat p_8$,

$$
\widehat p_8-\eta_{\rm forms}-\tfrac12 R_f\eta_z
>1.9203538841\times10^{-5}
$$

certifies a negative partial transpose of the normalized reference–Bob
channel for the specified heat-regularized protocol. The charged forms and
residuals must include the occupied physical field actions and omitted primary
outputs. This is a condition on the receiver overlap, and the finite replay
supplies a scale for the necessary error bound.
[Physical error target and matched data](../mathematics-of-hidden-information/jt-signed-continuum-action.md#error-target-for-the-continuum-sign)

The crossed finite holdout uses 55 nodes, degree ten, support cap four,
and the interval-enclosed switch integral rounded to binary64. The
forward receiver and independent Bob pullback agree within
$2.79\times10^{-16}$ in complex coherence. The tick-eight projection is
$3.7452135324\times10^{-5}$. At 55 nodes with the same switch integral,
raising the degree from eight to ten raises the projection by
$2.21308\times10^{-6}$. The crossed holdout lies $1.82486\times10^{-5}$
above the sufficient continuum threshold. A one-sided continuum enclosure
of the loaded actions must still fit that margin if centered there.
Crossed holdout and forward–backward comparison ([archive reference 8](#research-archive-8))

For an endpoint diagnostic, hold degree ten, support cap four, and the
switch integral fixed. Pull Bob's receiver backward on both the 44-node
and 55-node grids, and lift the coarse terminal vector into the fine
space by isometric Gauss-panel interpolation. The difference in the
adjoint terminal state is $1.41654\times10^{-2}$, roughly 199 times the
illustrative adjoint budget $7.12\times10^{-5}$. The support-vacuum sector
accounts for 99.5% of its squared norm. The small change in the signed
finite observable thus coexists with substantial change in the field
that represents its adjoint. An enclosure using the lifted coarse
adjoint and a uniform state error already exceeds the proposed budget
at the terminal time in this finite comparison. The signed terminal
pairing or a better resolved physical terminal state is needed for the
continuum calculation. Adjoint endpoint refinement ([archive reference 9](#research-archive-9))

### Signed coherence and the partial-transpose bound

For JT the signed perturbation of the output has the same support-function
form. With a fixed forward vector $f$ and orthogonal support sectors,
terminal errors $\|\delta_j\|\le d_j$ charge exactly
$\frac12\sum_j d_j\|f_j\|$ in the worst allowed phase quadrature. Cauchy–Schwarz
gives that bound, and errors parallel to the projected $f_j$ with a common
chosen phase attain it. Measured signed overlaps or tighter sector-specific
enclosures shrink this error model. The finite grid difference supplies a
diagnostic for the sector that needs this information.

The entanglement step is another extremum. In the odd principal
partial-transpose block write the diagonal as $p,q$ and the off-diagonal
as $c$. Suppose $p\le p^+$, $q\le q^+$, and a fixed quadrature gives
$\operatorname{Re}(e^{-i\theta}c)\ge L\ge 0$. By the Rayleigh minimum,
phase conjugation, and monotonicity of the smaller eigenvalue in $|c|$,

$$
\lambda_{\min}(J^{T_B})
\le \frac{p^++q^+-\sqrt{(p^+-q^+)^2+4L^2}}2 .
$$

This is negative exactly when $L^2>p^+q^+$. The spectral bound supplies
the certification end of the calculation. The continuum enclosure
supplies $L$. [Partial transpose criterion](https://arxiv.org/abs/quant-ph/9604005)

### Three-mode vacuum enclosure

In the rotating JT support-vacuum sector, the opposite-boundary energy
is conserved in Bob's lab. On each fixed label, the three reverse gates
close on the excited port and three clocked one-signal modes. Their Gram
matrix is Toeplitz with one real mass and two complex off-diagonal
values. A rank-one exponential update gives the exact receiver on this
sector and reproduces the native vacuum pullback within
$1.468\times10^{-15}$ in norm. The positive $109$-point inner rule on
golden ellipses gives a uniform Gram approximation. A separate
tensor interval calculation gives the tick-eight signed overlap on the
two frozen trial functions in $[2.6203099848,2.6222834338]\times10^{-5}$,
with the outer spectral quadrature included. Hence the signed
correction from the exact loaded vacuum histories and the remaining
occupied sectors must be bounded below by about $-6.9996\times10^{-6}$
to cross the full JT threshold. This bounds the physical receiver
term on its declared trial functions and leaves the loaded-state
remainder as the next quantity to enclose.
[Three-mode proof and tensor bound](../mathematics-of-hidden-information/jt-signed-continuum-action.md#enclose-the-signed-support-vacuum-endpoint)

### Bilinear error budget for the physical test

The JT enclosure gives a signed term with a known budget for the rest
of the calculation. For the support-vacuum component, write
$\mathcal B(f,v)=\tfrac12\operatorname{Re}[e^{-2\pi i8/109}
\langle f,B^\dagger v\rangle]$, where $f,v$ are the one-signal and
vacuum histories at Bob's lab and $B$ is the rotating absorption block.
Let $f_0,v_0$ be the frozen trial functions, and write their errors as
$(e_f,e_v)=(f-f_0,v-v_0)$. If $L_f,L_v$ are lower bounds on the two
linear corrections $\mathcal B(e_f,v_0)$ and $\mathcal B(f_0,e_v)$,
and $\|e_f\|\le\epsilon_f$, $\|e_v\|\le\epsilon_v$, then

$$
p_8^{\rm sur}\ge
L_{00}+L_f+L_v-\tfrac12\|B\|\epsilon_f\epsilon_v+L_{\rm occ}.
$$

Here $L_{00}$ is the certified frozen vacuum overlap and $L_{\rm occ}$
bounds the sum of signed occupied-sector overlaps in the same surrogate.
The inequality follows by expanding the pairing and applying
Cauchy–Schwarz to its bilinear error. The two linear corrections can
use their measured signs, while the remaining product uses norm
enclosures. For the archived trial, the sum of all charges after
$L_{00}$ must exceed $-6.9995610\times10^{-6}$ using the unrounded
inputs. This assigns a quantitative target to the loaded histories
and preserves the existing threshold for the full continuum channel.
[JT signed endpoint and error ledger](../mathematics-of-hidden-information/jt-signed-continuum-action.md#enclose-the-signed-support-vacuum-endpoint)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/btz-native-vacuum-and-receiver-matching.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/btz-gaussian-radial-continuum.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/jt-complete-channel-energy-gate/job-2c262311778e/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-occupied-return/job-ad2fc38f38ec/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/jt-rotating-coherence-theorem.md`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/jt-occupied-wilson-energy-atlas.md`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/jt-golden-cutoff-and-parity-clock.md`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-coherence-audit/job-541c84d0e6da/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/jt-adjoint-endpoint-holdout/job-5ab4e6b88ed4/report.json`
