---
title: "109 Dimensions and Quadratic Recovery"
author: "Jake Holl with Codex"
type: research-note
date: 2026-11-27
tags: [base-109, hidden-information, iwasawa-theory, chaos, graviton-scattering, quadratic-recovery]
claim_status: "Exact dimension and recovery identities. The shifted Einstein test uses archived bulk coefficients through radius order 20. Quantum checks are simulations within the finite Weyl model."
---

# 109 Dimensions and Quadratic Recovery

There is a precise link between the square in the chaos calculation and the square in the Einstein calculation. Near the Chebyshev critical point and the origin of the Einstein bulk radius read, a perturbation at valuation $e$ first becomes visible at valuation $2e$. A shifted measurement turns that quadratic response into a signed read. In both archived Einstein helicities, an offset of $109$ lets us start recovering an input of scale $109^3$ at the **fifth digit**, two digits earlier than the unshifted read. At a separate two-loop graviton angle, 109 is the first prime that combines an exact square residual with both Gaussian and cubic splitting. [Earlier synthesis](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md) · Replay and results ([archive reference 1](#research-archive-1))

## What each dimension counts

The original catalogue moves between the rank of a real lattice, the degree of a number field, the dimension of a representation, the length of a cycle, and the rank of an observer. The same integer can play several roles. The most economical way to compare the cycles is to factor $X^n-1$ over $\mathbb F_{109}$. When $109\nmid n$, Frobenius groups the exponents of the roots by $j\mapsto109j\bmod n$. The block size is the orbit length. The field degree and the decomposition in this table refer to that specific cyclic experiment. Dimension catalogue ([archive reference 2](#research-archive-2)) · [Arithmetic paper](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-arithmetic-monograph.md)

| Label | Exact cyclic structure over $\mathbb F_{109}$ | Other role in the catalogue |
| ---: | --- | --- |
| 12 | Twelve scalar blocks | Rank of Coxeter–Todd and the two rank-12 real components of the icosian Leech realization. |
| 24 | Twelve scalar blocks and six quadratic blocks | Rank of the Leech lattice, degree of the master splitting field, and the size of the Hurwitz DC unit shell. These 24s count different things. |
| 36 | Thirty-six scalar blocks at length 36. One scalar and one irreducible **36-dimensional** block at length 37. | Degree $\varphi(108)=36$ of the conductor-108 field, and the binary cyclotomic block size because $\operatorname{ord}_{109}(2)=36$. |
| 54 | Fifty-four scalar blocks at length 54 | Order of the squared golden gain, and length of the real conductor-109 jet $\mathbb F_{109}[t]/(t^{54})$. |
| 81 | Twenty-seven scalar and eighteen cubic blocks at length 81 | The conjugate of Fourier character 27 is $108-27=81$. The different real conductor-243 field has degree 81 and nine residue factors of degree nine. |
| 108 | All 108 scalar blocks | The split unit group has order $108=2^2 3^3$. |
| 109 | A single repeated root of multiplicity 109 | The additive shear and the 109-layer jet, since $X^{109}-1=(X-1)^{109}$. A finite quantum register has 109 complex amplitudes at this level. |
| 110 | Two scalar and 54 quadratic blocks | The norm-one group of $\mathbb F_{109^2}$ has order 110. The projective line also has 110 slopes. |
| $e$ | Precision depth in $\mathbb Z/109^e\mathbb Z$ | An extra digit extends an existing clock. It gives another register factor in the digit tensor product. |

The number $109^2=11{,}881$ already occurs in several different constructions. It counts two-digit labels, elements of the quadratic field, and the dimension of the operator space on a single 109-level quantum system. The first has carries, the second has a Frobenius conjugation, and the third has two Weyl displacement labels. A two-digit quantum register instead has $109^2$ complex state amplitudes. For comparison, the projective light-cone count at one digit in $3+1$ dimensions is $(109+1)^2=12{,}100$, because it uses two independent lines in $\mathbb P^1$. These equalities specify which structure the count can carry. [The split light cone](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md#7-space-and-curvature-have-their-own-precision-tests)

In characteristic 109 the jet decomposes under multiplication by $t^2$ into two chains of lengths 55 and 54. The even monomials have degrees $0,2,\ldots,108$ and the odd ones have degrees $1,3,\ldots,107$. The Einstein bulk read occupies the even chain because it is a function of $R^2$. The same parity count arises for any odd jet length $p$. At $p=109$ its lower member is also the order of the specific squared golden gain. The symbol $e$ in $109^e$ is the integer depth. Euler's number appears in real growth such as $\varphi^{2n}=\exp(2n\ln\varphi)$ and in making complex phases from arithmetic labels. The 109-adic exponential series converges on $109\mathbb Z_{109}$ and diverges at 1, so it gives no direct 109-adic analogue of the ordinary real constant $\exp(1)$. [Einstein radius chains](einstein-tree-and-two-cap-matching.md#use-the-109-dimensions-to-choose-radii) · [Conrad on the $p$-adic exponential](https://kconrad.math.uconn.edu/blurbs/gradnumthy/infseriespadic.pdf)

### Position support and coherent dimension

At depth $e\ge2$, the rescaled golden return $54\cdot109^{e-2}$ confines the position distribution to a fiber of 109 addresses. The full clock orbit from one known input spans 55 coherent directions, since its quadratic eigenphase has one singleton and 54 doublets. Two copies at the same tick span 109 directions after adding their phases. For an odd composite modulus $N$, the support of a single return from the origin has size $N/\gcd(N,(C^t)_{12})$. That count measures a CRT fiber and can expose a proper divisor. The coherent orbit dimension counts the independent directions available to the phase receiver. [Coherent phase count](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#34-optimal-recovery-of-the-top-digit-clock) · [Composite support count](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#35-a-composite-position-read-measures-a-crt-fiber)

### Two ways a dimension can be missing

Some missing dimensions are invariant-subspace restrictions. A binary cyclic code of length 109 has one scalar block and three degree-36 blocks. Its possible dimensions are $36j+\epsilon$, with $0\le j\le3$ and $\epsilon\in\{0,1\}$. Over $\mathbb F_{109}$ every dimension appears as an ideal of the repeated-root ring. Even over the *same* $\mathbb F_{109}$, changing a length-36 cycle to length 37 replaces the split part by one simple 36-dimensional module. Cycle and code catalogue ([archive reference 3](#research-archive-3))

An observer can also miss a dimension. Take five readings of the coefficients of $1,z,\ldots,z^4$ at $z_j=q^{dj}$ with $z=R^2$ and $q=\varphi^{-2}$. At one digit the order is $L=54/\gcd(54,d)$ and the rank is $\min(5,L)$. Since 4 does not divide the order 54, the available ranks are 1, 2, 3, and 5. The prior Einstein work gives the exact Smith pivot valuations. I replayed them independently by elimination and checked two ways to get the missing fourth combination. [Native dimension derivation](einstein-tree-and-two-cap-matching.md#the-jordan-filtration-predicts-lost-digits) · Independent elimination ([archive reference 4](#research-archive-4))

| Golden ticks or stride | Pivot valuations | Coefficient combinations visible at depths 1, 2, 3, 4, 5 |
| --- | --- | --- |
| 12 or 24 | $(0,0,0,0,0)$ | 5, 5, 5, 5, 5 |
| 36 | $(0,0,0,1,1)$ | 3, 5, 5, 5, 5 |
| 54 or 108 | $(0,1,2,3,4)$ | 1, 2, 3, **4**, 5 |
| 81 | $(0,0,1,1,2)$ | 2, **4**, 5, 5, 5 |
| 109 or 110 | $(0,0,0,0,0)$ | 5, 5, 5, 5, 5 |
| Nonuniform ticks $0,1,2,3,54$ | $(0,0,0,0,1)$ | **4**, 5, 5, 5, 5 |

A pivot of valuation $v$ returns $E-v$ digits of its coefficient combination at input precision $E>v$. The fourth combination at stride 54 therefore has one usable digit at depth four. The nonuniform row deliberately puts two of the nodes in one first-digit phase class. It restores rank four at the first digit and all five at the second. These results describe tick schedules. Using 24 or 109 as a literal radius is a different calculation.

### What made the four-dimensional eigenspace infinite

The norm-109 unit ladder of the original post is infinite because two embedding scales compensate. For $k_m=\delta\varphi^m$ the two squared planar magnitudes are $(17-6\sqrt5)\varphi^{2m}$ and $(17+6\sqrt5)\varphi^{-2m}$. Their product is 109 for every integer $m$. This gives one infinite eigenspace of a **product of two planar Laplacians**. The usual Euclidean Laplacian uses their sum. Its squared norms satisfy

$$
Q_{m+2}=3Q_{m+1}-Q_m,\qquad Q_0=34,\quad Q_1=21,\quad Q_{-1}=81.
$$

The two planar factors exchange which one grows when $m$ changes sign. A Euclidean band $\|k_m\|\le\Lambda$ admits only $2\ln\Lambda/\ln\varphi+O(1)$ indices. The six unit phases multiply that count by six, and one DC read leaves a kernel of one fewer dimension on the resulting finite set. For example the exact recurrence gives 18 modes at $\Lambda=8$, 78 at $\Lambda=64$, and 174 at $\Lambda=4096$. This puts a bandwidth scale on the original infinite alias. Original product-Laplacian ladder ([archive reference 5](#research-archive-5)) · Exact bands ([archive reference 1](#research-archive-1))

## What the square does, and how to undo the fold

The normalized Chebyshev map $D_2(x)=x^2-2$ doubles an angle because $D_2(2\cos\theta)=2\cos(2\theta)$. That yields real chaotic dynamics, with Lyapunov exponent $\ln 2$ for the usual invariant measure. Its $p$-adic behavior at zero is governed by a different calculation,

$$
D_2(p^e u)-D_2(0)=p^{2e}u^2.
$$

At output precision $p^k$, the fiber above $D_2(0)$ has $p^{\lfloor k/2\rfloor}$ elements. Finer unshifted reads still identify $u$ and $-u$. After the first step the reference orbit follows $-2,2,2,\ldots$. The factorization $D_2(x)-D_2(y)=(x-y)(x+y)$ shows that the difference valuation stays at $2e$ along that orbit for odd $p$ and unit $u$. The factors $x+y$ near the subsequent reference values are units. The replay checked twelve iterations at 101, 107, 109, 113, and 269. Thus the first step pushes a difference deeper. Waiting on the same unshifted map gives the original sign no route to the output. Our previous Chebyshev and mirror experiments ([archive reference 6](#research-archive-6))

The volume-normalized Einstein bulk read is even near $R=0$, with $F(R)=C_0+C_2R^2+\cdots$. Its leading coefficients at the right angle are $C_2\equiv79$ for $++++$ and $84$ for $--++$. Those are a nonsquare and a square, respectively. Both are units. The first normalized unshifted digit therefore detects the unsigned radius through different residue classes in the two helicities. [Native radius expansion and its quadratic normal form](einstein-tree-and-two-cap-matching.md#the-quadratic-radius-fold-and-the-chebyshev-critical-point)

To detect orientation, choose a calibrated offset $h=p^s b$ with $b$ a unit. With $R=p^e u$, add one shifted read after calibrating $F(h)$ and $F(0)$. Subtract the corresponding baselines,

$$
\begin{aligned}
B_h(R)&=F(R+h)-F(R)-F(h)+F(0),\\
p^{-(e+s)}B_h(p^e u)&\equiv 2C_2 b u\pmod{p^{2\min(e,s)}}.
\end{aligned}
$$

The quadratic term contributes $2C_2Rh$. Higher even powers start deeper because every surviving monomial contains both $R$ and $h$. For the archived polynomial, the normalized map is $2C_2 b u+p^{2\min(e,s)}E(u)$ with $E$ integral. Its difference on two inputs is their difference times a unit, so it preserves the distance between inputs and can be inverted one digit at a time. The same congruence controls the small-radius analytic read under the published coefficient bounds in the earlier Einstein note.

The replay set $s=1$ and used the archived $R^{20}$ polynomials for both helicities. The solver recovered four digits of each input, including two positive representatives with opposite residues and identical unshifted reads. The full recovered values use the higher terms. The leading linear relation alone gives the first two normalized digits in this schedule.

| Depth of $R$ | First changed raw digit without offset | First changed raw digit in the shifted difference |
| ---: | ---: | ---: |
| 1 | 3 | 3 |
| 2 | 5 | 4 |
| 3 | 7 | **5** |
| 5 | 11 | **7** |

This specifies which kind of correction works. Higher precision opens the quadratic response at $p^{2e}$. The calibrated offset supplies the missing odd cross term at $p^{e+s}$. The test here uses the prior finite-diamond harmonic bulk calculation. The framed relative scattering observable has its own boundary terms. Archived native inputs ([archive reference 7](#research-archive-7)) · Recovered values ([archive reference 1](#research-archive-1))

## Why 109 is a particularly clean gravity address

In the published two-loop Einstein amplitude, the normalized imaginary part of the all-plus hard remainder in the stated conventions gives $H(x)=1-6x(1-x)$, where $x=-t/s$. The earlier note found $H(45)=109^2$. That exact integer identity lies in a Pell family. Ask for an integer representative $a$ and positive integer $b$ with $H(a)=b^2$. With $y=2a-1$ this is

$$3y^2-2b^2=1.$$

Multiplying $3y+b\sqrt6$ by $5+2\sqrt6$ advances the positive solutions, so $(y,b)$ maps to $(5y+4b,6y+5b)$. For $b>1$ the inverse sends $(y,b)$ to $(5y-4b,5b-6y)$, with smaller positive $b$. This follows from $y/b=\sqrt{2/3+1/(3b^2)}$ and the absence of solutions at $b=2,3$. The descent reaches $(1,1)$ and gives the whole sequence up to the crossing $a\mapsto1-a$.

| Integer address $a$ | $b=\sqrt{H(a)}$ | Arithmetic |
| ---: | ---: | --- |
| 1 | 1 | Starting solution |
| 5 | 11 | Prime, $11\equiv-1\pmod{12}$ |
| 45 | **109** | First prime here with $b\equiv1\pmod{12}$ |
| 441 | 1079 | Composite |
| 4361 | 10681 | Composite |

The recurrence $b_{n+2}=10b_{n+1}-b_n$ gives alternating residues $1,-1$ modulo 12 and the repeating pattern $1,1,-1,-1$ modulo 5. Thus the prime Pell choices split the golden polynomial, and 109 is the **first** that also has both the Gaussian quarter-turn and the nontrivial cubic roots of unity in the base field. This is a joint property of the graviton angular polynomial at integer addresses and the arithmetic of the observer prime. The physical scattering ratio remains in $[0,1]$. Its zero angles are $x=(1\pm1/\sqrt3)/2$. [Published two-loop amplitude](https://arxiv.org/abs/2002.12374v2) · Original angular reduction ([archive reference 8](#research-archive-8))

There is a further golden coincidence with an exact derivation. Since $H'(45)=534\equiv-11\pmod{109}$, the next correction digit is

$$
x=45+109^2t,\qquad t\equiv-H'(45)^{-1}\equiv11^{-1}\equiv10\pmod{109}.
$$

The $109^2$ residual suppresses the second digit, and the third digit is the reciprocal of the golden root 11 from the original catalogue. At one more digit, $t\equiv-534^{-1}\equiv10+54\cdot109\pmod{109^2}$. Both crossing-related roots were checked through six digits. Pell enumeration and root lift ([archive reference 1](#research-archive-1))

## The two-digit quantum case and black-hole chaos

The squared golden cat map at 109 gives a concrete recovery example with a coherent state. After 54 steps the position register at precision $109^2$ preserves its low digit and spreads its high digit. For example, the two inputs $|1\rangle$ and $|110\rangle$ give identical output position probabilities. They remain eigenstates of the **transported clock**, whose Weyl label is $(2834,10465)\bmod109^2$. Their measured eigenphases differ by $2\pi/109$. Reading that operator recovers the input label. Applying the inverse evolution also recovered both states with residual below $7\times10^{-15}$ at 109. The same test held at 101, 107, and 113, with their own return periods. If the whole positional phase is dephased at the 54-step mark, all 109 inputs on the same coarse fiber have the same density matrix at the output. Their labels then cannot be recovered by operations on that record alone. [Quantum revival proof](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md#what-a-second-digit-does-to-a-revival) · Transported clock and inverse checks ([archive reference 1](#research-archive-1))

The finite Lorentz model connects 109 to a null-rotation clock, with split and nonsplit clocks of orders 108 and 110. The finite BTZ construction shows the horizon-locus trichotomy at multiple primes, and its Weil-sector entropies fail to track the horizon loci. These exact models relate the clock to symmetry and light. Classical test-body orbital instability, scrambling in a thermal quantum state, and a modular measurement collision are separate observables. The ideal Kerr geodesic equations are separable, while the holographic black-hole scrambling calculation tracks the evolution of correlations after a physical perturbation. Its thermal Lyapunov scale is set by $2\pi k_BT/\hbar$. The current evidence for a special role at 109 is the coincidence of arithmetic structures in the selected gravity reads, including the Pell and golden lift above. Finite BTZ controls ([archive reference 9](#research-archive-9)) · [Carter's geodesic integrals](https://doi.org/10.1103/PhysRev.174.1559) · [Black holes and the butterfly effect](https://arxiv.org/abs/1306.0622) · [Thermal chaos bound](https://arxiv.org/abs/1503.01409)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/dimensions-and-quadratic-fold.json`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md`
- <a id="research-archive-3"></a>Archive reference 3 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#cyclic-codes-of-length-109`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/dimension_fold.py`
- <a id="research-archive-5"></a>Archive reference 5 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md#the-expanding-four-dimensional-radix-and-the-unit-ladder`
- <a id="research-archive-6"></a>Archive reference 6 · `obsidian/timestamps/2026/11/26/231204-what-108-and-110-mirror-around-109.md#the-finite-light-cone-and-the-two-clocks`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/einstein-selected-radii109.json`
- <a id="research-archive-8"></a>Archive reference 8 · `obsidian/timestamps/2026/11/27/142727-what-109-picks-out-in-two-loop-graviton-scattering.md#what-the-golden-angles-and-109-pick-out`
- <a id="research-archive-9"></a>Archive reference 9 · `prime-spf-exploration/2026-11-26/finite-btz/FINITE-BTZ-FINDINGS.md`
