# Loaded JT histories and the signal-number bound

The follow-up uses the archived strong drive $g=-0.70$, the frozen three-weight aperture, and the earlier degree-12 witness. It bounds the initial cold packet's first physical Alice action, removes most of the uncertainty from the signal particle cutoff, and replays both adjoints across Alice, the opening, and Bob. The subsequent single-signal theorem uses the same calibration and bounds the full coherence error by $6.519\times10^{-8}$. The loaded support dynamics and its energy and primary resolution still need continuum enclosures. Golden contour and energy-corner theorem ([archive reference 1](#research-archive-1)) · Single-signal theorem ([archive reference 2](#research-archive-2))

## The initial Alice action by separated energy moments

Write $s$ for the vacuum spectral label, $t$ for the active outgoing spectral label, $b=\tau/(2\Phi_b)=0.075$, and $E(s)=s^2/(4\Phi_b)$. The prepared normalized flat wavefunction $u(s)$ vanishes above $s_0=\sqrt{12\cdot0.58}$. Set $f_L=I_{4,4}(1-E/0.58)$ below the low edge and zero above it. Set $f_H=I_{4,4}((E-0.72)/0.88)$ on the high ramp, zero below and one above. Only Alice's excited input component emits from the cold seed. The squared norm of the first generator action per unit gate angle is therefore

$$
\frac18\int_0^{s_0}ds\,|u(s)|^2 f_L(E_s)^2e^{-bs^2}
\int_{t_0}^{R}dt\, f_H(E_t)^2e^{-bt^2}G_1(t,s)\frac{d\mu(t)}{dt},
$$

where $t_0=\sqrt{12\cdot0.72}$ and $R=\sqrt{720}$ at the exact energy corner $C=60$. The factor $1/8$ includes the $1/4$ from the insertion normalization and $1/2$ from the reference–Alice seed. The gate clock phases preserve this norm.

For $t>s$, set $a=e^{-2\pi t}$. The gamma identity gives

$$
G_1(t,s)\frac{d\mu(t)}{dt}=\frac{2t(t^2-s^2)(1-a^2)}{1-2a\cosh(2\pi s)+a^2}.
$$

Use the ordinary Chebyshev generating function to split the denominator into moments. Its degree-$n$ term is $a^n U_n(\cosh 2\pi s)$, or

$$
e^{-2\pi n(t-s_0)}e^{2\pi n(s-s_0)}\sum_{j=0}^n e^{-4\pi js}.
$$

The gap gives a uniform ratio $q=e^{-2\pi(t_0-s_0)}<0.150690$. The discarded series beyond degree $m$ is bounded by $q^{m+1}[(m+2)-(m+1)q]/(1-q)^2$. For each retained $n$, the factor $t^2-s^2$ gives the difference of two products of one-dimensional positive moments. This is the same Cauchy denominator in the ordinary domain, separated before applying the golden ellipse and even 108-clock quadrature. Degree 36 costs less than $2.014\times10^{-24}$ in squared action from the discarded series. [Chebyshev generating function](https://dlmf.nist.gov/18.12.E10) · [Gamma identity](https://dlmf.nist.gov/5.4.E3)

With the certified Gaussian–Bessel input, the physical norm per unit angle is enclosed at **$3.3169471286770444$** with radius below $5.34\times10^{-17}$. The 24-, 32-, 48-, and 64-node native values are 3.30121, 3.31553, 3.28172, and 3.30391 on the tested common panels. The action norm approaches the continuum nonmonotonically. Even the best of these four meshes differs by about $1.42\times10^{-3}$ in this scalar. Action enclosure ([archive reference 3](#research-archive-3)) · Executable separated rule ([archive reference 4](#research-archive-4))

The same run encloses the best flat Legendre projection of the exact cold seed. It integrates each projection coefficient with the 108 rule on smaller panels and uses the orthogonal identity $\|(1-P)u\|^2=1-\|Pu\|^2$. A single cold panel with three polynomial modes has best $L^2$ error $0.41009$. At 16 total cold modes one full panel gives $7.400\times10^{-5}$, while four panels with four modes each give $0.004871$. A single panel reaches $8.984\times10^{-11}$ at 28 modes and $3.439\times10^{-12}$ at 32 modes. These are errors of the best orthogonal approximation. A source basis can also carry the certified analytic cold mode directly. The large cold defect in the six-stage replay persists even after the original Gaussian–Bessel integral itself is enclosed. Projection bounds by panel and order ([archive reference 3](#research-archive-3))

The complex first-action vector admits a separated representation with a uniform norm error. In the physical kernel set $v=(s/t)^2\le29/36$. Expand $\sqrt{1-v}$ around $29/72$ using the binomial series, whose centered ratio is $29/43$. The unsplit $\varphi^2$ ellipse in this ratio coordinate reaches $v=145/144$ and crosses the square-root branch point. The centered series stays within its radius of convergence. Use the Legendre generating function for the inverse square root of the Cauchy denominator. Its coefficients are bounded by the same positive geometric tail as before, since the coefficients of each factor $(1-z)^{-1/2}$ are at most one. Both gate phases separate as incoming and outgoing phase factors and are retained. At orders 108 and 36, the state error per unit angle is at most $2.504\times10^{-16}$ including the seed error. The order-81 square root already gives $8.906\times10^{-12}$. The rank bounds are 4,033 and 3,034 respectively before any compression of dependent factors. [Legendre generating function](https://dlmf.nist.gov/18.12.E11) · Phase-preserving action bounds ([archive reference 3](#research-archive-3))

## Separated moments for occupied actions

On a pair of spectral intervals with outgoing label $t$ strictly above the incoming label $s$, the normalized weight-$w$ Wilson kernel at fixed spectator $r$ can be written as

$$
K_d(r;t,s)=B_w(r,t)A_w(r,s)G_1(t,s)p_d(s^2;r,t),
$$

with $p_d$ the polynomial of degree $d$ in $s^2$ from the three-term recurrence and all the other gamma, heat, and flat-measure factors in $B_w$ or $A_w$. The same separation of $G_1$ used for Alice applies to this amplitude directly. The factor $(t^2-s^2)p_d(s^2;r,t)$ has degree $d+1$ in $s^2$. Each term of the Cauchy series therefore needs at most $d+2$ input moments at fixed spectator. Through degree $m$ the rank is at most $(d+2)(m+1)$, independent of the number of energy nodes. Exchanging the roles of $s,t$ in $G_1$ gives the opposite ordered case. The diagonal tiles use the existing golden contour for the resolved Wilson kernel. Normalized Wilson recurrence ([archive reference 5](#research-archive-5)) · Diagonal tile enclosure ([archive reference 6](#research-archive-6))

For interval gap $\Delta$, use $q=e^{-2\pi\Delta}$. At $\Delta=(\log\varphi)/\pi$ the decay factor is $\varphi^{-2}$, with residues 100 and 12 on the two base-109 branches. Since the exact inverse Cauchy denominator is at least one on the separated real tile, its positive omitted series is also a relative entrywise kernel bound $\delta$. This gives the fixed-spectator operator bound $\|K_d-\widetilde K_d\|\le\delta\|\widetilde K_d\|_{\rm HS}/(1-\delta)$. A uniform enclosure in the spectator then bounds application to any loaded forward or adjoint column. The bound follows by comparing the positive kernel factors pointwise and using the Hilbert–Schmidt norm for the difference.

At degree eight with a gap of two, four Cauchy moments give rank at most 40 and a relative kernel error bound of $7.396\times10^{-22}$. On a 48-by-48 point check, the relative Frobenius difference from direct Arb recurrence is below $1.209\times10^{-24}$. The tighter gap 0.3 at degree twelve needs 25 moments for a uniform error bound of $1.057\times10^{-19}$. These tests verify the separated synthesis on three occupied kernel blocks. The full loaded operator still needs the union of these separated blocks and the diagonal contours evaluated on the actual histories. Occupied block checks ([archive reference 7](#research-archive-7)) · Executable factorization ([archive reference 8](#research-archive-8))

## Theorem for removing the signal-number ceiling

For a fixed incoming signal count $n$, the occupied Wilson–Parseval bound gives a creation gain of $\sqrt{n+1}$ times the square root of the filtered scalar kernel. For a creation from the low band to the high band, the gain per Bose factor is bounded by $k_L=6.666980$. For creation from high to low, use $x\ge t_0$ for the incoming label and $0\le t\le s_0$ for the outgoing label. Rewriting the same denominator gives

$$
G_1(t,x)\frac{d\mu(t)}{dt}
\le \frac{2t x^2 e^{-2\pi(x-t)}}{(1-e^{-2\pi t_0})(1-e^{-2\pi(t_0-s_0)})}.
$$

The factors are now separated. On the high ramp, bound the increasing beta filter at the right of each cell and the decreasing $x^2e^{-b x^2-2\pi x}$ at the left. Above the high ramp the maximum is at its lower edge. Integrate the low-band side with a positive rectangular upper bound. The result is $k_H<0.001184001$, uniformly in the other boundary label and the support sector. Both bounds include the heat factors. The resulting upward signal transition at count $n$ has norm at most $k_L\sqrt{n+1}$ or $k_H\sqrt{n+1}$ according to its port. Occupied Wilson bound ([archive reference 9](#research-archive-9))

Let $q_n(u)$ bound the norm at signal number at least $n$ after cumulative absolute lab angle $u$. Duhamel on the tail space, using its own unitary and the single edge crossing its lower boundary, gives

$$
q_n(u)\le q_n(0)+k_n\sqrt n\int_0^u q_{n-1}(v)\,dv.
$$

Alice's excited branch starts with norm $1/\sqrt2$. The first upward step comes from the low-energy excited port and subsequent steps alternate port. The ground branch is dark. Thus Alice's vacuum-to-tail bound after total angle $A$ is $k_L^{\lceil n/2\rceil}k_H^{\lfloor n/2\rfloor} A^n/\sqrt{2n!}$. The support opening preserves signal number and Bob's qubit. At Bob's input the parity of signal number labels the two invariant parity branches for Bob's lab. The recurrence starts from Alice's parity-matched bounds, then uses Bob's ground-high and excited-low ports to update the upward gain. Integrating the last interface on each truncated lab history gives a cutoff error. Bob's two parity errors add in squared norm. The two lab errors add in state norm after propagating through the same signal-preserving opening.

| Signal cap | Total state error bound | Unit-norm witness shift bound |
| ---: | ---: | ---: |
| 4 | $3.380\times10^{-8}$ | $6.759\times10^{-8}$ |
| 5 | $8.138\times10^{-12}$ | $1.628\times10^{-11}$ |
| 6 | $3.572\times10^{-12}$ | $7.143\times10^{-12}$ |
| 7 | $7.294\times10^{-16}$ | $1.459\times10^{-15}$ |

The bound applies with arbitrary signal-preserving support evolution and leaves support particle number entirely unrestricted. At $C=60$ the physical energy projection costs at most $8.642\times10^{-11}$ for a rank-one partial-transpose witness using the uniform coefficient 2. Adding the signal cap-five term gives total allowance $1.027\times10^{-10}$. An upper bound below $-1.027\times10^{-10}$ on the exact energy-corner, signal-cap-five evolution with unrestricted support would therefore certify the full witness. In that signal cap the weak creation block and its adjoint have operator norm at most $\sqrt5 k_H$. Expanding each lab in this block in the interaction picture of the number-conserving rotation gives fourth-order remainder at most $(A\sqrt5 k_H)^4/24$ on Alice and the corresponding expression for Bob. The frozen angles give $6.410\times10^{-15}$ and $2.032\times10^{-17}$ respectively after three weak-block terms beyond the zeroth term. This permits computing the weak part perturbatively on top of the strong rotation. Signal bound and angles ([archive reference 10](#research-archive-10)) · Physical energy term ([archive reference 11](#research-archive-11)) · Executable parity recurrence ([archive reference 12](#research-archive-12))

## A phase-independent entanglement test with bounded dark-port noise

For reference input zero, Alice's cold ground port is dark and the support opening preserves the signal vacuum. Bob starts in his ground port. Split his lab into the strong creation from low to high and its adjoint, plus the weak high-to-low creation and its adjoint. The strong part preserves $N_{\rm sig}+n_B$ and annihilates the ground–vacuum input. The weak part supplies the first input-zero excitation.

Bounding the exact high-to-low spectral density by positive cells and a monotone tail for incoming label above 5.5 tightens its gain to $k_H<0.000941450$. The norm of the total first-order weak output in the absence of the strong rotations is bounded by the same Parseval integral with the three-gate phase factor

$$
\left|\sum_{j=0}^2\theta_j e^{it_j(E_{\rm out}-E_{\rm in})}\right|^2,
$$

where $\theta_j$ includes the frozen complex aperture weight and the gap phase. This gives amplitude at most $3.531\times10^{-5}$. A common clock phase drops out. The code bounds the remaining two relative phases at the energy-gap midpoint with a derivative bound on each cell. The support label and occupation stay arbitrary in the underlying Parseval inequality.

An exact first weak insertion lands in $N_{\rm sig}+n_B=2$. A return to the excited port under the subsequent strong evolution takes at least two strong actions. On that sector the strong generator per unit angle has norm at most $\sqrt2 k_L$. The strong return thus costs amplitude at most $k_H (\sqrt2 k_L)^2 B^3/6$ at total angle $B$. Two weak insertions cost at most $\sqrt3 k_H^2 B^2/2$ in the exact iterated Duhamel remainder. The latter uses the weak source gain from vacuum and the weak gain on the sector reached by one insertion. Adding these amplitude bounds and squaring gives the normalized Choi input-zero excitation

$$
p=J_{01,01} \quad\le\quad 7.136\times10^{-10}.
$$

This bound holds for the full heat-regularized continuum protocol, including the unbounded energy and support sectors. Trace preservation gives $q=J_{10,10}\le1/2$. The odd partial-transpose block has determinant $pq-|J_{00,11}|^2$. It is negative whenever a continuum lower bound gives **$|J_{00,11}|>1.889\times10^{-5}$**. This reduces the remaining sign task to a lower bound on one complex reference–Bob coherence, with real and imaginary parts available to the two adjoint calculations. Dark-port enclosure ([archive reference 13](#research-archive-13)) · Executable phase and tail bound ([archive reference 14](#research-archive-14))

## Two adjoints across every stage

For a stitched approximate forward history $\phi$ with correct handoffs define $r=K\phi-\dot\phi$, $e_0=\psi(0)-\phi(0)$ and $f(t)=\|r(t)\|$. For an approximate backward history $\tilde z_b$ started at the exact trial terminal value $b$, put $a_b=\|K\tilde z_b-\dot{\tilde z}_b\|$. Unitarity and Duhamel give a signed predictor of $\operatorname{Re}\langle b,\psi(T)-\phi(T)\rangle$ and its error

$$
c_b=\operatorname{Re}\langle \tilde z_b(0),e_0\rangle+\operatorname{Re}\int\langle\tilde z_b(t),r(t)\rangle\,dt,
\qquad
E_b\le\|e_0\|\int a_b+\int f(t)\int_t^T a_b(v)\,dv\,dt.
$$

Use $b=W\phi(T)$ for the signed witness and $b=\phi(T)$ for the squared state error. The integrals telescope across the six ordered lab and opening segments. Inside each segment the Volterra cell inequality controls the two residual histories. Across segments the estimate uses the earlier forward norm times the later adjoint norm. This includes the cold seed mismatch and all five lab rotations in the same numerical calculation as the opening. Prior one-stage estimate ([archive reference 15](#research-archive-15))

The experiment embeds each coarse flat polynomial exactly into a finer common-panel Gauss space in the mathematical model. The computed isometry agrees to floating-point precision. Unresolved matters are charged by orthogonal occupation projections. Both adjoints use the larger finite action, and the larger forward endpoint is evaluated after the interval. At $C=60$ the replay changes 24 to 32 energy nodes and degree six to eight at four particles.

| Quantity | Result |
| --- | ---: |
| Difference of the normalized native cold seeds after embedding | $0.37472$ |
| Integrated residual bound for the first Alice gate | $0.26235$ |
| Integrated residual bound for the opening | $2.70075$ |
| Opening RMS on retained matter and omitted primaries | $1.78966,\ 2.03914$ |
| Opening signed correction round trip through both base-109 digits | $4.14\times10^{-25}$ absolute error |
| Squared terminal state discrepancy allowed by the overlap adjoint | $0.97235$ |
| Larger finite frozen degree-12 witness | $+1.0360\times10^{-9}$ |
| Larger finite minimum partial transpose | $-1.0229\times10^{-9}$ |

The two-adjoint interval is $[-5.533\times10^{-5},\ 0.97236]$. The larger finite solution has a different minimizing direction from the frozen degree-12 witness. Its negative minimum is evidence on that regulator. This run uses numerical energy and radial actions. To certify the continuum, the loaded support propagation still needs uniform energy and primary enclosures, including support particle number. Six-stage run ([archive reference 16](#research-archive-16)) · Executable loaded-history replay ([archive reference 17](#research-archive-17))

## Separate energy and primary refinement at the same ceiling

Hold the aperture, strong drive, $C=60$, and four-total-particle cap fixed. Use two pre-existing frozen witnesses, one from the old degree-eight calculation and one from the old degree-twelve calculation. Change only primary degree at 32 nodes, and separately refine the cold panel at degree eight. The following values are in units of $10^{-9}$. The minimizing block of the partial transpose is indices $(1,2)$ in all three holdouts. Frozen degree-eight witness ([archive reference 18](#research-archive-18)) · Frozen degree-twelve witness ([archive reference 19](#research-archive-19))

| Energy nodes | Primary degree | Minimum partial transpose | Frozen degree-eight witness | Frozen degree-twelve witness |
| ---: | ---: | ---: | ---: | ---: |
| 32 | 10 | $-1.5894$ | $-1.1291$ | $+0.3678$ |
| 32 | 12 | $-2.4912$ | $-1.2504$ | $-1.6476$ |
| 44, split cold panel | 8 | $-2.8187$ | $-2.6907$ | $+0.7720$ |

The exact source-off replacement target is reproduced to $1.23\times10^{-15}$ in Choi trace norm across the three finite replays. The frozen degree-eight witness stays negative on all three, while the older degree-twelve witness changes sign. This makes the degree-eight witness a common test for the next physical enclosures. The strong continuum claim still depends on a joint error radius for energy, occupied primary actions and support occupation over the entire loaded protocol. Crossed refinement and Choi matrices ([archive reference 20](#research-archive-20)) · Executable holdout ([archive reference 21](#research-archive-21))

The three coherence magnitudes range from $2.834\times10^{-5}$ to $3.762\times10^{-5}$ and their phases from $14.96^\circ$ to $57.98^\circ$. The input-zero excited diagonal stays between $1.237\times10^{-11}$ and $2.058\times10^{-11}$. The diagonal contribution to the frozen degree-twelve witness stays between $1.631\times10^{-9}$ and $1.639\times10^{-9}$. Its signed cross term varies from $-3.287\times10^{-9}$ to $-0.859\times10^{-9}$ and drives the sign change. Maximizing the smallest real projection of the three coherences over the 109 possible phase references chooses tick eight. Its minimum training projection is $2.834\times10^{-5}$ and the runner-up falls short by $4.408\times10^{-8}$ after allowing the finite state-solver errors. The tick was frozen before inspecting the reduced-mesh support holdout. A continuum lower bound on this one real projection above the dark-port threshold would also suffice for the sign. Frozen phase reference ([archive reference 22](#research-archive-22))

## Held-out support occupation at the frozen phase

Separate the signal and support occupation ceilings in the native solver. Fix signal cap three, primary degree eight, the cold panel subdivision, and $C=60$. At 22 energy nodes the matched run changes only the support cap. The 33-node comparison reached the support-four result and exceeded its execution timeout while computing support six. Its completed support-four result remains a separate energy-resolution point.

| Energy nodes | Support cap | Support population at that cap | Minimum partial transpose | Frozen tick-eight coherence projection |
| ---: | ---: | ---: | ---: | ---: |
| 33 | 4 | $17.044\%$ | $-2.346\times10^{-9}$ | $3.4034\times10^{-5}$ |
| 22 | 4 | $16.516\%$ | $-3.576\times10^{-9}$ | $4.2297\times10^{-5}$ |
| 22 | 6 | $4.407\%$ | $-3.529\times10^{-9}$ | $4.2053\times10^{-5}$ |

On the matched mesh the new six-support sector carries $4.407\%$ of the opened state and the frozen coherence projection drops by $0.58\%$. The minimum partial-transpose magnitude drops by $1.32\%$. Both tick-eight projections exceed the continuum dark-port threshold on their finite action. The size of the newly occupied sector and the smaller change in the receiver result measure different aspects of the support truncation. This comparison uses one coarse energy mesh and a signal cap below the separate rigorous cap-five bound. The continuum conclusion needs a lower bound on the selected coherence with the remaining support, energy and primary errors enclosed. Matched support holdout ([archive reference 23](#research-archive-23)) · Completed 33-node arm ([archive reference 24](#research-archive-24))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/jt-golden-continuum-certificate.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/jt-rotating-coherence-theorem.md`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/alice-tangent.json`
- <a id="research-archive-4"></a>Archive reference 4 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_loaded_alice_tangent.py`
- <a id="research-archive-5"></a>Archive reference 5 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_joint_energy_channel.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/jt-golden-continuum-certificate.md#certified-wilson-and-opening-tiles`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/occupied-moment-blocks.json`
- <a id="research-archive-8"></a>Archive reference 8 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_occupied_moment_blocks.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/jt-primary-multiplicity-and-109-clocks.md#a-parseval-bound-for-an-occupied-insertion`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/signal-number-bound.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md#a-quadratic-continuum-energy-tail-term`
- <a id="research-archive-12"></a>Archive reference 12 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_signal_number_bound.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/dark-port-noise.json`
- <a id="research-archive-14"></a>Archive reference 14 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_dark_port_noise_bound.py`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md#a-witness-bound-from-the-reduced-state-alone`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/job-6f2c965f3ac0/report.json`
- <a id="research-archive-17"></a>Archive reference 17 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_loaded_history_audit.py`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/degree-eight-witness.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/degree-twelve-witness.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/jt-receiver-corner-holdout/job-1a897316a340/report.json`
- <a id="research-archive-21"></a>Archive reference 21 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_receiver_corner_holdout.py`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/coherence-phase-reference.json`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/code/results/jt-receiver-corner-holdout/job-86860781788b/report.json`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/results/jt-receiver-corner-holdout/job-34b0b6b744a0/report.json`
