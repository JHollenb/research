---
title: "2026-11-27 19:48:12 109 and the Geometry of Hidden Information"
subtitle: "From a black-hole orbit and a blind wave to the golden quantum revival"
author: "Jake Holl with Codex"
type: blog
category: research
subtype: mathematical-physics
date: 2026-11-27
updated: 2026-12-08
created: "2026-11-27T19:48:12-08:00"
timestamp: "2026-11-27T19:48:12-08:00"
status: complete
claim_status: "Exact identities for specified orbit, Gaussian, symplectic, thermal and sampling models. Continuum results hold for the stated apertures, calibrations and observables. Elemental results combine exact shell and two-state identities with model calculations and spectroscopic controls. At 109, the arithmetic gluing gives an exact node-thickness recovery threshold and two distinct branch inputs with the same full curve parameter. The global estimates hold for the specified congruent lifts."
tags: [blog, research, mathematics, physics, hidden-information, base-109, golden-ratio-bridge, iwasawa-theory, relativity, electromagnetism, optics, thermodynamics, chaos, radio, quantum-mechanics, arithmetic-geometry]
related:
  - paper.md
  - ../hidden-information-109/paper.md
  - ../../../obsidian/blog/2026-12-08-151312-how-three-arithmetic-branches-meet-at-109.md
  - ../../../obsidian/blog/2026-12-08-152937-a-fixed-fiber-at-109-with-an-unbounded-discriminant.md
  - "[[timestamps/2026/11/23/1656-whats-special-about-109]]"
  - "[[timestamps/2026/11/25/155314-the-iwasawa-structure-a-formal-definition-and-what-it-gives-for-free]]"
  - "[[timestamps/2026/11/27/192213-the-109-clock-in-the-schwarzschild-orbit-equation]]"
  - "[[timestamps/2026/11/27/193201-the-black-hole-and-the-109-clock]]"
  - "[[timestamps/2026/11/27/193735-what-109-shows-in-waves-heat-and-chaos]]"
source_code:
  - code/geometry-109/replay.py
  - code/geometry-109/experiments.py
  - code/geometry-109/predictions.py
  - code/geometry-109/plot_prediction.py
  - code/geometry-109/golden_bridge_solver.py
  - code/geometry-109/golden_return_clock.py
  - ../hidden-information-109/code/arithmetic_resonance_star.py
source_artifacts:
  - code/geometry-109/receipts/schwarzschild.json
  - code/geometry-109/receipts/waves-and-heat.json
  - code/geometry-109/receipts/synthesis-predictions.json
  - figures/geometry-109/109-gaussian-shell-probes.png
  - figures/geometry-109/109-schwarzschild-clocks.png
  - figures/geometry-109/109-two-digit-quantum-revival.png
  - ../../../obsidian/artifacts/2026-12-08-151312-how-three-arithmetic-branches-meet-at-109.json
---

# 2026-11-27 19:48:12 109 and the Geometry of Hidden Information

An ideal camera has 109 probes that all report darkness. Add one probe at $(3/218,5/109)$ and it finds the maximum field magnitude anywhere on the tile. The coordinates of that new probe come from the same Gaussian integer that we found by counting the modes of a Schwarzschild orbit. Give a second optical system one extra digit of resolution and a different surprise appears. With light launched into one position mode, the old 54-step revival becomes a spread over 109 equally likely positions. The full revival moves to **5,886 steps**.

The first prediction follows from a norm, $J\bar J=109$. The second follows from a determinant, $\det C=1$. A third number, $\varphi^{-2}$, joins the golden matrix to a thermal photon distribution and predicts two quantum states with identical number counts and opposite quadrature correlations. These connections work because the equations tell us which symmetry survives a change of representation and which information a specific measurement folds away. [The original 109 work](../../../obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md) · [Source calculations](../../../obsidian/timestamps/2026/11/27/192213-the-109-clock-in-the-schwarzschild-orbit-equation.md) · [Wave and thermal replays](../../../obsidian/timestamps/2026/11/27/193735-what-109-shows-in-waves-heat-and-chaos.md)

There are three arithmetic settings to keep in view. Keeping the lowest $e$ digits gives the precision ring $\mathbb Z/109^e\mathbb Z$. Adjoining a nonsquare root gives the quadratic field $\mathbb F_{109^2}$, which has the same number of elements as the two-digit ring and different arithmetic. A quantum register indexed by the precision ring has **complex** amplitudes, with the residue arithmetic acting on its labels. These distinctions tell us which operation changes precision, which changes geometry and which changes the observable.

The continuum calculations ask which receiver records survive removal of numerical cutoffs at a specified physical resolution. The elemental calculations ask what a spectrum leaves ambiguous about an atom's configuration and which measurement can resolve it. In arithmetic geometry, three branches glued at one residue give a genus-two curve whose node can have arbitrarily large thickness while the curve stays fixed at any prescribed finite precision. [Continuum limits](#10-what-survives-the-continuum-limit) · [Elemental spectroscopy](#11-what-an-atomic-spectrum-leaves-hidden) · [Arithmetic gluing](#12-what-reduction-hides-at-a-node)

## 1. A black-hole orbit produces a Gaussian integer

Set $G=c=M=1$. For a timelike geodesic with proper time $\tau$, conserved energy $E$ and angular momentum $L$, the Schwarzschild radial equation is

$$
\dot r^{,2}+V_L(r)=E^2,\qquad V_L(r)=\left(1-\frac2r\right)\left(1+\frac{L^2}{r^2}\right).
$$

At a circular orbit $V'_L(r)=0$, so $L^2=r^2/(r-3)$. Hold $L$ fixed for a small radial displacement $u$. Then

$$
u''=K_\tau u,\qquad K_\tau=-\tfrac12V''_L(r)=\frac{6-r}{r^3(r-3)}.
$$

The orbit is unstable for $3<r<6$ and stable for $r>6$. Its marginal radius is $6$. Changing the independent variable to Schwarzschild coordinate time or the orbital angle multiplies the slope by the squared rate of conversion from that variable to proper time on the circular solution. Over $\mathbb R$ those factors are positive. In the prime field a rate of conversion can require a quadratic extension, so the same real orbit can give different modular square classes. [Schwarzschild geodesics](https://arxiv.org/abs/gr-qc/9712019)

| Clock | Radial slope $K$ | Representative of its square class |
| --- | --- | --- |
| Proper time $\tau$ | $(6-r)/(r^3(r-3))$ | $r(r-3)(6-r)$ |
| Schwarzschild time $t$ | $(6-r)/r^4$ | $6-r$ |
| Azimuth $\phi$ | $(6-r)/r$ | $r(6-r)$ |
| Newtonian circular-orbit control | $-1/r^3$ | $-r$ |

The first row has three distinct roots. Multiply its eigenvalue equation $s^2=K_\tau$ by the square $r^4(r-3)^2$ and put $x=3-r$. The curve that counts which modes split becomes

$$
\mathcal E\colon y^2=r(r-3)(6-r)=x^3-9x.
$$

For a prime $p>3$, write $\chi_2$ for the quadratic character and $a_p=p+1-\#\mathcal E(\mathbb F_p)$ for the Frobenius trace. Each $x$ contributes $1+\chi_2(x^3-9x)$ affine points and the projective curve adds one point at infinity. Thus

$$
a_p=-\sum_{x\in\mathbb F_p}\chi_2(x^3-9x).
$$

For $p\equiv1\pmod4$, let $\chi_4^2=\chi_2$ and form the quartic Jacobi sum $J=J(\chi_4,\chi_4)=\sum_u\chi_4(u)\chi_4(1-u)$. The count for $x^3-x$ becomes $2\operatorname{Re}J(\chi_4,\chi_2)$ on substituting $u=x^2$. Completing the square in $u(1-u)$ gives $J(\chi_4,\chi_2)=\chi_2(2)J$. Substituting $x=3z$ in $x^3-9x$ supplies the remaining factor $\chi_2(3)$. Consequently

$$
a_p=-2\chi_2(6)\operatorname{Re}J,\qquad J\bar J=p.
$$

This is where the old Fourier calculation enters. At 109 we used $\chi_4(11)=i$. The characters at depths 27 and 81 give the conjugate pair $3\pm10i$, and $\chi_2(6)=-1$. The same pair therefore supplies the roots of the Frobenius polynomial. [Original depth and phase calculation](code/geometry-109/receipts/quantum-depth-bridge.json) · [Frobenius traces of these curves](https://doi.org/10.33039/ami.2022.11.003)

$$
\boxed{J=3+10i,\qquad T^2-6T+109=(T-J)(T-\bar J),\qquad \#\mathcal E(\mathbb F_{109})=104.}
$$

The symmetry is visible at the first digit. Since $33^2\equiv-1$, evaluating $i$ at $33$ sends $(J,\bar J)$ to $(6,0)$. At $-33$ the branches exchange. Lift the first embedding to $\mathbb Z_{109}$ and call the unit root $\alpha$. The first three residues are $6$, $1968$ and $869281$. We recovered them independently from the ratios of higher Hasse coefficients $B_e/B_{e-1}$, where

$$
B_e=[x^{109^e-1}](x^3-9x)^{(109^e-1)/2}=(-9)^k\binom{2k}{k},\qquad k=\frac{109^e-1}{4}.
$$

At one digit this reduces to the original $-\binom{54}{27}$. Since 6 is primitive and $\alpha^{108}\equiv1+56\cdot109\pmod{109^2}$, the order of $\alpha$ is $108\cdot109^{e-1}$ at depth $e$. The point count over the quadratic **field** is a different forecast. Frobenius gives $109^2+1-(6^2-2\cdot109)=12064$, confirmed by direct counting. [Hasse–Witt unit-root methods](https://arxiv.org/abs/1801.01189) · [Six-digit Frobenius replay](code/geometry-109/receipts/schwarzschild.json)

## 2. The same conjugation predicts what a wave detector misses

Maxwell's curl equations in vacuum imply $\partial_t^2\mathbf E=c^2\Delta\mathbf E$. Fourier's heat equation is $\partial_t T=\kappa\Delta T$. On a square torus of side $L$, the harmonic labeled by $\mathbf k=(m,n)$ has

$$
-\Delta e^{2\pi i\mathbf k\cdot\mathbf x/L}=\lambda_{\mathbf k}e^{2\pi i\mathbf k\cdot\mathbf x/L},\qquad \lambda_{\mathbf k}=\frac{4\pi^2}{L^2}(m^2+n^2).
$$

On the shell $m^2+n^2=109$, Maxwell oscillates at frequency $c\sqrt{109}/L$ and heat decays on the time scale $L^2/(4\pi^2\kappa\,109)$. Both evolve all eight harmonics on the shell with the same time dependence. A spatial alias between them therefore survives repeated readings at the same positions. [Maxwell's 1865 field equations](https://doi.org/10.1098/rstl.1865.0008) · [Fourier's 1822 heat theory](https://digitalcollections.hkust.edu.hk/Detail/objects/b458351)

Use unit-square coordinates for the probe geometry. Let $\mathbf x_j=j(1,-33)/109$. This turns the wavevector into the bin $m-33n\pmod{109}$, exactly the Gaussian evaluation at $i=-33$. Rotating $J$ and $\bar J$ by the four Gaussian units gives

$$
\{J,iJ,-J,-iJ\}\longmapsto\{0,0,0,0\},\qquad \{\bar J,i\bar J,-\bar J,-i\bar J\}\longmapsto\{6,20,-6,-20\}.
$$

The missed field can be written down. Let $\mathbf k_1=(3,10)$, $\mathbf k_2=(-10,3)$ and $f(\mathbf x)=\cos(2\pi\mathbf k_1\cdot\mathbf x)-\cos(2\pi\mathbf k_2\cdot\mathbf x)$. Both $f$ and its gradient vanish at every original probe. Then $T=T_0+\epsilon e^{-\kappa\lambda t}f$ gives the ambient temperature and zero heat flux at every probe. In the region between the probes it produces entropy at the rate $\dot S=\int k|\nabla T|^2/T^2\,dV$ for positive $T$, with conductivity $k$ and periodic boundaries. The corresponding vacuum standing wave is

$$
\mathbf E=E_0 f\hat{\mathbf z}\cos(\Omega t),\qquad \mathbf B=-\frac{E_0}{\Omega}\nabla\times(f\hat{\mathbf z})\sin(\Omega t),\qquad \Omega=c\sqrt{\lambda}.
$$

These fields have zero electric and magnetic readings on the array and positive field energy away from it. The probe data give five of eight real coefficients. The gradient channels resolve two more because $\mathbf k_1$ and $\mathbf k_2$ are independent. The remaining kernel is the one-dimensional span of $f$. To read it, choose $\mathbf x_*=\mathbf k_1/(2\cdot109)$. Both dot products are fixed by the geometry,

$$
\mathbf k_1\cdot\mathbf x_*=\tfrac12,\qquad \mathbf k_2\cdot\mathbf x_*=0,\qquad f(\mathbf x_*)=-2.
$$

This gives maximal contrast with one extra scalar. It is also minimal for recovery within this eight-mode shell once the gradient has been read. [Exact rank and sampled-field checks](code/geometry-109/receipts/waves-and-heat.json)

![Left, the Gaussian wavevectors and the bins seen by the probe line. Right, a field vanishing at the 109 original probes, with the extra probe marked at the maximum absolute contrast.](figures/geometry-109/109-gaussian-shell-probes.png)

### A gravity calculation predicts an optical phase

Prepare two normalized coherent arms with the masks $u(a)=\chi_4(a)/\sqrt{p-1}$ and $v(a)=\overline{\chi_4(1-a)}/\sqrt{p-1}$. A balanced combiner reads

$$
P_\pm(\theta)=\tfrac14\|v\pm e^{i\theta}u\|^2,\qquad P_+(\theta)-P_-(\theta)=\frac{\operatorname{Re}(e^{i\theta}J)}{p-1}.
$$

Two settings reconstruct the entire number. The differences at 0 and $\pi/2$ are $a/(p-1)$ and $-b/(p-1)$ for $J=a+bi$. In a single-photon implementation the normalized powers become detection probabilities. In an ideal classical interferometer they are fractional powers. The same overlap is the observable in both. The forecast for the best setting is $\theta_*=-\arg J$, with maximum port difference $\sqrt p/(p-1)$. The difference should vanish a quarter cycle later.

We used the first prime $p\equiv1\pmod4$ after the earlier Schwarzschild census through 257, **269**, as a comparison. Its Jacobi sum is $-13-10i$. Before comparing the different outputs, that input fixes a point count of 244, a surviving Fourier bin of $-26\equiv243$, and a contrast of $0.0611985801$ at $\theta_*=2.4858970$ radians. Direct point enumeration, a Fourier receiver with no supplied target bin, and the simulated combiner all gave those values. At 269 the surviving signed bin is $-26$ and the trace is $+26$, just as the $\chi_2(6)$ factor requires. [Forecast and independent readouts](code/geometry-109/receipts/synthesis-predictions.json)

## 3. The golden matrix becomes a quantum operator

The Gaussian relation used conjugation and the norm. The golden relation starts from a different symmetry, preservation of oriented area in a canonical plane. Write $\varphi=(1+\sqrt5)/2$. The Fibonacci update has eigenvalues $\varphi$ and $-\varphi^{-1}$ and reverses area orientation. Its square preserves the symplectic form and has reciprocal positive gains,

$$
F=\begin{pmatrix}1&1\\1&0\end{pmatrix},\qquad C=F^2=\begin{pmatrix}2&1\\1&1\end{pmatrix}\!,\qquad C^{\mathsf T}\Omega C=\Omega,\quad \Omega=\begin{pmatrix}0&1\\-1&0\end{pmatrix}.
$$

There is a physical factorization. In normalized ray coordinates $(x,\vartheta)$, a diverging lens kicks $\vartheta\mapsto\vartheta+x$. Unit free propagation then sends $x\mapsto x+\vartheta$. Their product is exactly $C$,

$$
C=\underbrace{\begin{pmatrix}1&1\\0&1\end{pmatrix}}_{\text{propagate}}\;\underbrace{\begin{pmatrix}1&0\\1&1\end{pmatrix}}_{\text{lens}}.
$$

On a real torus this is the cat map. It stretches one direction by $\varphi^2$ on every step and folds the result into a periodic domain. On continuous quantum phase space choose the canonically normalized expanding and contracting axes. The observables satisfy $[\hat X,\hat P]=i\hbar$. For $s=2\ln\varphi$ define

$$
\hat D=\tfrac12(\hat X\hat P+\hat P\hat X),\qquad U_s=e^{-is\hat D/\hbar}.
$$

The commutators $[\hat D,\hat X]=-i\hbar\hat X$ and $[\hat D,\hat P]=i\hbar\hat P$ give

$$
U_s^\dagger\hat X U_s=e^s\hat X=\varphi^2\hat X,\qquad U_s^\dagger\hat P U_s=e^{-s}\hat P=\varphi^{-2}\hat P.
$$

The product of the gains is one, so the commutator survives. This is the bridge from a classical canonical map to a unitary operation on amplitudes. The lens also acts on a classical coherent beam, where the same linear kernel propagates the complex field. The quantum implementation gives that kernel the role of a unitary on state vectors. [Collins's diffraction kernel](https://opg.optica.org/josa/abstract.cfm?uri=josa-60-9-1168) · [Hannay and Berry on quantizing the torus map](https://michaelberryphysics.wordpress.com/wp-content/uploads/2013/07/berry095.pdf)

The continuous lift is a dilation in canonical eigencoordinates. The Mellin transform at $\operatorname{Re}s=1/2$ diagonalizes it on each half-axis. In the original position coordinate its kernel is a quadratic chirp. On normalized chirps with a fixed Gaussian envelope, position erases both the linear and quadratic phase coefficients. A prepared conjugate pair and a beam splitter encode the two coefficients as the intercept and slope of conditional momentum. Sheared interference or two rotated quadrature settings also recover the coefficients from calibrated distributions. The conjugate pair requires its own preparation and the ordinary finite copies below use a different read. [Real-line kernel and phase recovery](gaussian-and-golden-observer-geometry109.md#a2-the-real-metaplectic-kernel-and-phase-recovery)

The same integer matrix acts on $\mathbb Z[\varphi]$ by multiplication by $\varphi^2$. The theta profile of the two real embeddings repeats when the log scale ratio coordinate advances by $2\ln\varphi$, because the unsquared unit already reindexes the squared embeddings. Averaging over that angle and taking the radial Mellin transform gives the Dedekind zeta function with its two real gamma factors. The angle average keeps the ideal norms and loses the nonconstant angular modes. The modular period below comes from reducing the squared unit itself. [Golden theta integral and unit reduction](gaussian-and-golden-observer-geometry109.md#a3-the-golden-lattice-and-the-angular-average)

### What a second digit does to a revival

Let $N=109^e$ and $\omega=e^{2\pi i/N}$. Here the labels are in $\mathbb Z/N\mathbb Z$ and the amplitudes are complex. The position basis has $N$ states, and the Weyl displacement acts by

$$
D(q,m)|x\rangle=\omega^{m(x+q/2)}|x+q\rangle,
$$

with division by 2 in the residue ring. The finite lens is multiplication by $\omega^{x^2/2}$. If $\mathcal F$ uses the negative Fourier phase, a propagation-and-lens step is

$$
U=\mathcal F^\dagger\operatorname{diag}(\omega^{-k^2/2})\mathcal F\operatorname{diag}(\omega^{x^2/2}),\qquad U D(v)U^\dagger=D(Cv).
$$

The second equality follows by conjugating a displacement through each shear. It gives an exact prediction for every state. If $C^g=I$, then $U^g$ commutes with the clock and shift. Commuting with the clock makes it diagonal, and commuting with the shift makes every diagonal entry equal. Thus $U^g$ is a scalar phase. Conversely, a scalar $U^g$ fixes every displacement label, so $C^g=I$. If $C^g=-I$, the same argument after multiplying by parity gives $U^g$ equal to parity up to phase.

At 109 the two gains are 12 and 100. Write $\lambda$ for the lift of 12. Its residue order is 54 and $\lambda^{54}\equiv1+55\cdot109\pmod{109^2}$. For an odd prime, powering an element $1+p^j a$ by $p$ with $p\nmid a$ moves its first nonzero digit from $j$ to $j+1$. It follows that

$$
\operatorname{ord}_{109^e}(C)=54\cdot109^{e-1},\qquad C^{27\cdot109^{e-1}}=-I.
$$

| Digits | Periodic quantum dimension | Parity step | Full revival |
| ---: | ---: | ---: | ---: |
| 1 | 109 | 27 | 54 |
| 2 | 11,881 | 2,943 | 5,886 |
| 3 | 1,295,029 | 320,787 | 641,574 |

The finite quantum evolution was simulated at levels one and two. The two-digit replay propagated a position state and an independent complex state through all **5,886** steps. The parity and revival residuals on the two states, using a shared global phase at each checkpoint, were below $2.5\times10^{-13}$. The third row is an exact prediction of the operator model. [Quantum revival replay](code/geometry-109/receipts/synthesis-predictions.json)

The most revealing prediction concerns the *old* revival at step 54. The two-digit matrix is

$$
C^{54}\equiv I+13\cdot109\begin{pmatrix}1&2\\2&-1\end{pmatrix}\pmod{109^2}.
$$

Take the position state $|1\rangle$. Since $U^{54}$ commutes with $D(0,109)$, the low position digit remains 1. Yet conjugation sends the original clock $D(0,1)$ to a displacement whose position shift is $26\cdot109$. Its action cycles through all 109 lifts of 1. A state that is an eigenvector of this displacement must have equal modulus along that cycle. The entire position distribution at step 54 is therefore predictable,

$$
\Pr(X=x)=\begin{cases}1/109 & x\equiv1\pmod{109},\\0 & \text{otherwise}.\end{cases}
$$

The simulated weights agreed within $6.5\times10^{-17}$ per position. Folding to the low digit makes the output look like a perfect return. A higher-resolution position measurement sees a uniform spread, and the full state is still a coherent pure state. [Two-digit position distribution](code/geometry-109/receipts/synthesis-predictions.json)

![The high digit starts at zero, spreads uniformly at step 54 and refocuses at step 5,886. The middle panel uses a one-percent vertical scale.](figures/geometry-109/109-two-digit-quantum-revival.png)

### The same hidden clock returns at every depth

Write $p=109$ and $A=13\left(\begin{smallmatrix}1&2\\2&-1\end{smallmatrix}\right)$. On an $e$-digit grid with $e\ge2$, wait $t_e=54p^{e-2}$ steps. This is one full revival on the grid with one fewer digit. The binomial lift gives

$$
C^{jt_e}\equiv I+j p^{e-1}A\pmod{p^e}.
$$

The first $e-1$ position digits stay fixed. For a position eigenstate and any nonzero $j\bmod p$, the last digit spreads uniformly over all $p$ choices. Forward and backward at $t_e$ give identical position probabilities even at full resolution, while their squared overlap is $1/p$. An optimal coherent measurement tells the two apart on one copy with probability $(1+\sqrt{1-1/p})/2$, about **99.7701%** for equal priors. At three digits the forward and backward steps are $\pm5{,}886$. At four they are $\pm641{,}574$. The waiting time changes with depth and the top-digit measurement problem stays the same. [Return-time fidelity and its proof](gaussian-and-golden-observer-geometry109.md#33-an-overlap-law-for-any-two-principal-return-times)

### Two copies recover the hidden clock phase

The same construction gives a clock with 109 possible times $j$. Suppose the initial position is known, the tick is chosen uniformly, and each copy is prepared at that same unknown tick. Position measurements distinguish the initial sharp state from the common uniform distribution of the other 108 times, with some ambiguity when a spread state lands back at the starting address. Even with repeated position readings, the 108 nonzero times have the same distribution.

The coherent receiver uses the Fourier modes of the high digit. There the single-copy clock has a quadratic phase, so the 109 possible states span only 55 directions. On two copies the phases add. Every phase now occurs because over $\mathbb F_{109}$ a sum of two squares factors into two independent linear coordinates. This makes all 109 states linearly independent and gives an explicit optimal joint measurement.

| Copies at the same unknown tick | Best position-only read | Best coherent read |
| ---: | ---: | ---: |
| 1 | 1.8264% | 50.3807% |
| 2 | 1.8348% | **99.8430%** |

These percentages describe decoding the entire tick, including zero. The forward/backward comparison above has only two possible answers. The all-depth proof, the measurement, and the exact law for any even number of copies are in the companion paper. The finite propagator reproduced the predicted complex amplitudes up to global phase on the tested two- and three-digit registers, with vector error below $6\times10^{-16}$. [Clock spectrum and optimal receiver](gaussian-and-golden-observer-geometry109.md#34-optimal-recovery-of-the-top-digit-clock) · [Finite replay](code/geometry-109/golden_return_clock.py)

### The same position read on a semiprime

Start at position zero on a grid with odd modulus $N$. At tick $t$, the output is uniform on the multiples of $\gcd(N,(C^t)_{12})$. For $N=109\cdot653$ at tick 54, the upper-right entry is 3,706 modulo $N$. The receiver finds 653 equally likely positions, all multiples of 109. Any nonzero observation gives 109 by taking a gcd with $N$. For $N=109\cdot53$, the two prime clocks both return at 54 and the origin read gives no proper divisor. The first example turns a partial return into a factor readout. With the tick supplied, the same divisor is available by computing the matrix entry and taking its gcd directly. [CRT position law and the equal-clock control](gaussian-and-golden-observer-geometry109.md#35-a-composite-position-read-measures-a-crt-fiber)

For the quantum receiver work, the matched position records give a test of phase sensitivity. In JT the existing companion phase separates populations that alias at internal degrees zero and 218. A matched-population phase pair sent through the native source and Bob's detector would test whether their coherence reaches the collected state. The output trace distance would measure the phase distinction. A reference-entanglement test answers the separate question of unknown-state transmission. [JT receiver application](gaussian-and-golden-observer-geometry109.md#35-a-composite-position-read-measures-a-crt-fiber) · [Native JT phase audit](jt-causal-receiver-convergence.md#resolve-the-first-support-pair-in-base-109)

### A shared return can recover the factor sum

Working backward from $N$ gives two related reads. The half-ticks
$(N-1)/2$ and $(N+1)/2$ come directly from the modulus. Their smooth
multiples can expose a partial return when one local period divides
the other prime's shifted group size. A common first scalar tick $h$
gives a different read. If both primes split in the golden field,
$2h$ divides both $p-1$ and $q-1$, so $p+q$ is congruent to $N+1$
modulo $4h^2$. The sum must also be at least $2\sqrt N$. The first
congruent sum at or above that edge can be checked by solving the
quadratic with product $N$. [Reciprocal ticks from the modulus](../hidden-information-109/paper.md#48-reciprocal-ticks-from-n) · [Proof of the shared-tick lift](gaussian-and-golden-observer-geometry109.md#36-recovering-a-factor-sum-from-a-shared-return)

For $N=5{,}134{,}523{,}431$, both golden branches have the same first
scalar tick, 255, and the same sign. The backward lift gives the sum
149432 and recovers $53551\cdot 95881$. The Gaussian direction distinguishes
the factors at tick 940. The clock table reports a local period when
it is established, a divisibility bound otherwise, and a first
separating tick when the two local periods and signs determine one.
[Clock finder reproduction](../hidden-information-109/code/README.md)

## 4. What the three clocks classify

The order of a transfer matrix is a precise clock once the equation, independent variable and discretization are fixed. To compare physical systems, start with the linearized equation $u''=Ku$ and its first-order matrix $A=\left(\begin{smallmatrix}0&1\\K&0\end{smallmatrix}\right)$. The implicit midpoint step is the Cayley transform

$$
C_h(K)=(I-hA/2)^{-1}(I+hA/2)=\frac{(1+h^2K/4)I+hA}{1-h^2K/4}.
$$

It has determinant one when the denominator is invertible. Its rational canonical algebra is built from $A^2=K I$. Modulo a prime it gives three cases. If $K$ is a nonzero square, split coordinates give a multiplier and its inverse. If $K$ is nonsquare, the two eigenvalues are conjugate in the quadratic extension and their product is one. If $K=0$, the nontrivial step is a shear. At 109 those cases sit in three subgroup towers.

| Type | Group at level one | Group size at $e$ digits | Full-period orbit example at $h=1$ |
| --- | --- | ---: | --- |
| Split | $\mathbb F_{109}^{\times}$ | $108\cdot109^{e-1}$ | Schwarzschild azimuth at $8M$ |
| Additive | $(\mathbb F_{109},+)$ | $109^e$ | Schwarzschild azimuth at $6M$ |
| Nonsplit | Norm-one units of $\mathbb F_{109^2}$ | $110\cdot109^{e-1}$ | Schwarzschild azimuth at $4M$ |

The split tower has a fixed factor of order 108 and a principal-unit direction $1+109\mathbb Z_{109}\cong\mathbb Z_{109}$. This is the local Iwasawa direction. The Schwarzschild Frobenius multiplier in Section 1 generates both parts, while the squared golden transfer generates the index-two clock of order 54 at the first level. The nonsplit norm-one tower has its own principal-unit direction, and the additive clock counts shears. These are subgroup structures inside a common determinant-one matrix group. [Formal observer tower](../../../obsidian/timestamps/2026/11/25/155314-the-iwasawa-structure-a-formal-definition-and-what-it-gives-for-free.md) · [The three subgroups and the Poincaré cube](../../../obsidian/timestamps/2026/11/27/191443-the-poincare-cube-in-the-109-iwasawa-tower.md)

![Modular splitting can change with the choice of clock. The lower panel gives Schwarzschild Frobenius traces across primes.](figures/geometry-109/109-schwarzschild-clocks.png)

In the RST replica geometry, the four-mark reflection admits the exact coordinate $L\mapsto218-L$. Its fixed center is labeled 109, and signed chiral exchange preserves the local reflecting geometry in four real quadrants. The finite golden map gives four slope cycles of length 27. Label 110 is affine infinity, and label 108 lies on both collected outgoing copies of the frozen double. The native-clock companion map gives a regular sheet transition, with an affine fold that obstructs extending it over the entire real bank. [Wall derivation and affine replay](rst-reflecting-replica.md#center-the-reflecting-wall-at-109) · [Companion patch](rst-reflecting-replica.md#keep-the-companion-end-off-the-collected-radiation)

The order-four replica tip uses a separate rotation. The squared golden clock has half-turns but no order-four element at any base-109 depth. The complex rotations have the arithmetic labels given by the Hensel lifts of the Gaussian roots $33$ and $76$. These label the tip rotation, while the real-time boundary problem fixes its physical continuation. [Four-copy tip and wall constraints](rst-reflecting-replica.md#solve-the-local-four-copy-tip-and-test-the-observer-and-wall)

### A readout of an orbit can throw away its velocity

At radius $5M$, azimuth gives $K=1/5$. Set $h=2$. The Cayley step is $\left(\begin{smallmatrix}3/2&5/2\\1/2&3/2\end{smallmatrix}\right)$, with the golden gains $\varphi^{\pm2}$. Its exact continuous linear counterpart uses the separately calibrated azimuth interval $2\sqrt5\ln\varphi$. The nonlinear Schwarzschild replay checked the small-perturbation radius derivatives at one and two such intervals. With initial data $(u_0,v_0)$, the modular radius record at ticks 0 and $g$ has the form

$$
u_g=\frac{\lambda^g+\lambda^{-g}}2u_0+\underbrace{\frac{\lambda^g-\lambda^{-g}}{2\sqrt K}}_{b_g}v_0.
$$

The kernel in velocity is multiplication by $b_g$. For $27\nmid g$ it is zero. For $27\mid g$, the order calculation gives $v_{109}(b_g)=1+v_{109}(g)$, so there are $109^{\min(e,1+v_{109}(g))}$ compatible velocities for records that arise from the model. At two digits and gap 27, velocities 29 and 138 give the same pair of radius readings. At tick 28, $b_{28}$ is a unit and the solver recovers the velocity exactly. The size of the missing record follows from the same order law as the quantum revival. [Golden solver](code/geometry-109/golden_bridge_solver.py) · [Orbit replay](code/geometry-109/receipts/schwarzschild.json)

### Maxwell and Lorenz use different parts of the group

A normalized vacuum Fourier mode with wavevector $(3,4,0)$ has $K=-25$. At step one its midpoint multipliers are $(-21\pm20i)/29$. At 109 they reduce to 7 and 78, the gains of $C^{10}$. At two digits the Maxwell gain on the $i\equiv33$ branch is 3822 while $\lambda^{10}$ gives 11234. The matching golden exponent lifts from 10 to **4006 modulo 5,886**. The golden clock can encode this modular transfer, but it needs a new exponent digit at each precision. Its fixed tenth step describes only the first digit.

Lorenz's original system at the familiar parameters has

$$
\dot x=10(y-x),\qquad \dot y=x(28-z)-y,\qquad \dot z=xy-\tfrac83z.
$$

At the origin the $x,y$ eigenvalues are $(-11\pm\sqrt{1201})/2$ and the two other equilibria have $x=y=\pm6\sqrt2,\ z=27$. Since $1201\equiv2\pmod{109}$, the saddle modes and the two other equilibria both live in $\mathbb F_{109}(\sqrt2)$, and the relation between the discriminant and 2 lifts through the tower. Removing the half-trace of the origin block and taking a unit midpoint step gives exact order $110\cdot109^{e-1}$. The nonlinear original flow was also integrated without removing any trace. Its finite-time variational rates were approximately $(0.913,-0.008,-14.572)$, with the sum agreeing with the divergence $-41/3$. The positive real growth and the finite norm-one return answer different questions about the same equations. [Lorenz's original paper](https://cdanfort.w3.uvm.edu/research/lorenz-1963.pdf) · [Six-digit group and nonlinear checks](code/geometry-109/receipts/waves-and-heat.json)

The controls show why the qualifiers matter. Velocity Verlet and midpoint both give real growth at Schwarzschild radius $5M$, while their modular transfers fall in different subgroup types at 109. The Kerr azimuthal control at spin $a/M=1/2$ instead gives a quartic genus-one curve and trace $-1$ at 109. Changing the algorithm, the physical clock or the spacetime can change which arithmetic carries the dynamics. [Kerr and transfer controls](../../../obsidian/timestamps/2026/11/27/192213-the-109-clock-in-the-schwarzschild-orbit-equation.md#space-and-curvature-give-different-reads)

## 5. A thermal count can hide a quantum phase

Planck's spectral energy density is

$$
u_\nu(T)=\frac{8\pi h\nu^3}{c^3}\frac{1}{e^{h\nu/(k_BT)}-1}.
$$

For a single oscillator, leaving out the common zero-point energy, the energies are $nh\nu$. Put $q=e^{-h\nu/(k_BT)}$. The Gibbs law is $P(N=n)=(1-q)q^n$. Set $h\nu/(k_BT)=2\ln\varphi$, so $q=\varphi^{-2}$, the contracting gain of the golden matrix. The entropy follows directly from the geometric distribution,

$$
\frac{S}{k_B}=-\ln(1-q)-\frac{q}{1-q}\ln q=\sqrt5\ln\varphi.
$$

This golden relation comes from choosing a dimensionless temperature. The digit symmetry is more general. Write $N=D+pH$ with $0\le D<p$. Then

$$
P(D=d,H=j)=\underbrace{\frac{(1-q)q^d}{1-q^p}}_{P(D=d)}\underbrace{(1-q^p)(q^p)^j}_{P(H=j)}.
$$

Thus the low digit and high block are independent, and the high block is another Planck oscillator distribution with ratio $q^p$. At $p=109$ and the golden setting, the discarded probability $q^{109}$ is only $2.76\times10^{-46}$. In the hotter comparison with $q^{109}=1/2$, the discarded high block carries $\ln4$ nats. The same counting instrument can be nearly complete or miss appreciable entropy, depending on temperature. The rational digit normalizer $1-q^{109}$ is also a unit at each golden embedding in the 109-adic tower. Grouping instead by 54 makes $1-q^{54}$ divisible by 109, even while the real geometric sum converges. [Planck's original distribution](https://quantumid.science/wp-content/uploads/2025/07/Planck-1901-paper.pdf) · [Thermal digit and modular solver checks](code/geometry-109/receipts/waves-and-heat.json)

The quantum question is which states have those counts. Consider two phase choices of a two-mode squeezed vacuum,

$$
|\Psi_\pm\rangle=\sqrt{1-q}\sum_{n\ge0}(\pm\sqrt q)^n|n,n\rangle.
$$

Tracing out either arm gives the same Gibbs density matrix. Even joint photon counting gives the same probabilities at every digit. The number relabeling also factors each state into a low-digit pair and a high-block pair, as the amplitudes separate into powers of $d$ and $pH$. The phase does survive in adjacent-level coherences. For $X=(a+a^\dagger)/\sqrt2$, the two-mode quadrature reads

$$
\langle X_AX_B\rangle_\pm=\pm(1-q)\sum_{n\ge1}n q^{n-1/2}=\pm\frac{\sqrt q}{1-q}=\pm1.
$$

Here the final equality is the golden identity $1-\varphi^{-2}=\varphi^{-1}$. It predicts a signed expectation, which can be estimated over repeated preparations. The two states also give a separate prediction about the best possible **single-shot** measurement on both arms. Their overlap is

$$
\langle\Psi_+|\Psi_-\rangle=(1-q)\sum_{n\ge0}(-q)^n=\frac{1-q}{1+q}=\frac1{\sqrt5}.
$$

For equally likely inputs, project onto the positive and negative parts of $\rho_+-\rho_-$. Its two nonzero eigenvalues are $\pm\sqrt{1-|\langle\Psi_+|\Psi_-\rangle|^2}$. The resulting optimal discrimination probability is

$$
P_{\mathrm{opt}}=\tfrac12+\tfrac14\|\rho_+-\rho_-\|_1=\tfrac12+\frac1{\sqrt5}\approx0.9472135955.
$$

Counting alone gives $1/2$ under the same prior. A direct diagonalization on 32 levels agreed with the optimal probability to better than $10^{-13}$. The correlation and the discrimination bound quantify different uses of the same hidden phase. [Two-mode squeeze operator](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.31.3093) · [Phase discrimination check](code/geometry-109/receipts/synthesis-predictions.json)

In the Schwarzschild single-photon calculation, the wave equation supplies the full complex return. At the tested $\ell=8$ barrier setting, 47.864% of the incident probability returns to the exterior and the calibrated temporal mode collects 45.359%. The other 2.505 percentage points return outside that mode. In the matched RST evaporation model, a stress-matched diary in an omitted interval gives a constant channel on ordinary outgoing matter, while the island prescription assigns the diary to the radiation wedge. Translating that wedge assignment into a receiver requires a dynamical map to the measured radiation observables. [Schwarzschild detector](schwarzschild-single-photon-detector.md) · [RST diary and radiation](rst-diary-radiation.md)

## 6. The same inverse tells a radio receiver when to sample

A coherent radio receiver represents a tone by $A e^{2\pi i f t}$. Across a normalized interval with $p$ equally spaced readings, two integer frequencies $k$ and $k+p$ give the same samples. The frequencies $27$ and $136$ are the base-109 addresses $[27]$ and $[1,27]$. After demodulation, the instrument keeps their common low digit and adds their complex amplitudes. This is the ambiguity that the bandlimit rules out in Shannon's sampling theorem. [Shannon's sampling paper](https://www.math.unl.edu/~bdeng1/Teaching/math943/Topics/Genetics/Shannon1949.pdf)

Geometric sampling gives the same collision in logarithmic scale. The comb $x_n=x_0\varphi^{2gn}$ merges Mellin angular frequencies differing by $\pi/(g\ln\varphi)$. A shift of the comb in $\log x$ changes the relative phase within that class, just as an offset frame does for the two radio tones. [Mellin alias and shifted-comb inverse](gaussian-and-golden-observer-geometry109.md#a1-logarithmic-sampling-and-mellin-inversion)

Keep both tones and add a second phase-coherent frame shifted by $s/p^2$. Set $\eta=e^{2\pi i s/p}$. The two demodulated frames give

$$
\begin{pmatrix}y_0\\y_s\end{pmatrix}=\begin{pmatrix}1&1\\1&\eta\end{pmatrix}\begin{pmatrix}A\\B\end{pmatrix},\qquad B=\frac{y_s-y_0}{\eta-1},\quad A=y_0-B.
$$

This also predicts the best offset in the allowed grid. The two squared singular values are $2\pm|1+\eta|$, so the condition number is

$$
\kappa_2=\sqrt{\frac{1+|\cos(\pi s/p)|}{1-|\cos(\pi s/p)|}}.
$$

The best offset is nearest a half-cycle. At 109 the setting $s=54$ gives $\kappa_2=1.0145$, compared with 69.39 for $s=1$. The simulated receiver recovered both complex amplitudes to within $5\times10^{-15}$ at the better setting. The earlier golden 11/99 radio codes give 54 delay–Doppler nulls by a separate involution. Here the symmetry tells the receiver how to *undo* a null with a well-conditioned read. [The original golden codes](../../../obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md#golden-phases-in-radio) · [Radio inverse and prime controls](code/geometry-109/receipts/waves-and-heat.json)

## 7. Space and curvature have their own precision tests

There is another determinant in relativity. In dimensionless spacetime coordinates with $c=1$,

$$
t^2-x^2-y^2-z^2=\det\begin{pmatrix}t+z&x+iy\\x-iy&t-z\end{pmatrix}.
$$

At 109 both square roots of $-1$ are available, and this is a linear identification with all two-by-two matrices in each residue ring. Primitive null directions are projective rank-one matrices, with independently chosen column and row slopes. Since $|\mathbb P^1(\mathbb Z/109^e\mathbb Z)|=110\cdot109^{e-1}$, the light cone has

$$
110^2\cdot109^{2e-2}
$$

projective null directions at precision $e$. At one digit the count is 12,100. Over the reals the two spinor factors are related by conjugation and the null directions form a single celestial sphere. At the inert comparison prime 107 the finite quadric has $107^2+1$ directions. The same determinant produces different geometry according to how conjugation acts on the coefficient field. [Spinor determinant formulation](https://www.ks.uiuc.edu/Services/Class/PHYS480/qm_PDF/chp11.pdf) · [Independent chart counts](code/geometry-109/receipts/schwarzschild.json)

Gravity supplies a direct loop measurement. In the radial-time plane of Schwarzschild spacetime, an orthonormal frame has boost connection $r^{-2}dt$. On a rectangle with time extent $\Delta t$ between $r_a$ and $r_b$, its signed integral in the chosen orientation is

$$
\eta=\Delta t(r_a^{-2}-r_b^{-2}),\qquad \lim_{r_b\to r_a}\frac{\eta}{\Delta t(r_b-r_a)}=\frac{2}{r_a^3}.
$$

A flat Rindler loop can match the first leg's connection integral. The other side cancels it because the Rindler connection coefficient is constant. In the Schwarzschild example $r_a=5$, $\Delta t=1/2$, and $\Delta r=109/10000$. The rapidity lies in $109\mathbb Z_{109}$, so its 109-adic exponential is defined. The Schwarzschild and flat loop gains are both 1 at one digit, but at two digits they are 982 and 1. Choosing $\Delta r=109^2/10^6$ delays the first visible difference to the third digit. The predictor here is the valuation of the curvature integral itself. [Curvature and parallel transport](https://arxiv.org/abs/gr-qc/9712019) · [Loop calculation](../../../obsidian/timestamps/2026/11/27/192213-the-109-clock-in-the-schwarzschild-orbit-equation.md#space-and-curvature-give-different-reads)

## 8. How to use the symmetry to make a prediction

Start with the object the equations preserve. The Gaussian norm fixes the shell geometry and the size of a coherent overlap. The symplectic determinant fixes the reciprocal gains and preserves the Weyl commutator. The valuation fixes the first precision at which a loop differs from identity. Next write the actual observer as a map. In this essay the maps include restriction to a probe line, multiplication by one matrix entry, coarse position measurement, number probabilities and two frame averages. Each has an explicit way of losing information.

That gives two ways to make a forecast. Move within the same model, as when $C^{54}=I$ at one digit but $C^{54}=I+109N$ at two. The matrix $N$ predicts the support of a quantum position measurement before any optical propagation is run. Or carry an invariant between different observers, as when a Gaussian integer fixes a point count, an occupied Fourier bin and a detector phase at a new prime. In both cases the equality is useful because it fixes a number, an output distribution or a measurement setting before looking at that receiver's output.

109 is where these particular examples meet. The residue 6 generates the split unit group, the golden gain gives an order-54 subclock, the Lorenz reduction can generate the order-110 clock, and the Gaussian orientation makes the surviving Fourier bin equal the Schwarzschild trace. Prime 269 and the clock and integrator controls show exactly which parts depend on those alignments. A similar prediction about real spacetime selecting a prime would need a dimensionless observable and a derivation independent of the chosen radix and instrument. The equations here give us a more immediate power. Given a specific receiver, we can calculate what it will miss and design the additional measurement that brings it back.

The follow-up applies a shifted read to the Einstein radius fold and recovers the phase hidden at the old quantum revival. It also derives the Pell family behind the two-loop graviton angle. [109 Dimensions and Quadratic Recovery](109-dimensions-and-quadratic-recovery.md)

We can compute the sensitivity of a recovery measurement exactly. In dimension $109^e$, equal weighting uniquely attains the best condition number $109^{(e-1)/2}$ in the primitive cyclic Weyl measurement family, up to overall scale. The digit-tower controls give a separate limit on what the symmetry predicts. Nonstabilizer magic appeared at depth five across the tested primes, and the tested deeper and Fourier-aligned gates produced no teleportation window. A recovery test has to specify the state, read and dynamics in addition to the radix. [Cyclic Weyl tomography](quantum-information-and-geometry.md) · [Depth-five prime controls](obsidian://open?vault=obsidian&file=timestamps%2F2026%2F11%2F27%2F213205-depth-five-and-beyond-in-the-digit-tower-what-changes-what-symmetry-breaks-and-whether-109-is-singled-out.md) · [Teleportation control](obsidian://open?vault=obsidian&file=timestamps%2F2026%2F11%2F26%2F120802-depth-five-does-not-open-the-towers-teleportation-channel.md)

## 9. Apply the predictions to the portal measurements

| Observable | What the first reading merges | Additional read and physical check |
| --- | --- | --- |
| Signed JT virtual return | A one-digit phase bank adds the amplitudes at degrees $j$ and $j+109$, which have opposite reflection signs. | Two-digit companion frames separate the occupied high digits. Keep the four mirrored I/Q reads and contract with the physical sign before using the result in Bob's witness. The degree-436 replay recovers the signed sum on both meshes. The loaded continuum error budget controls the final witness. [JT replay](jt-loaded-parseval-and-clock-repair.md#replay-the-signed-return-using-only-two-digit-clock-ticks) |
| BTZ geometry | Calibration removes the electronic delay, and an entire conformal family can still share the same station echo times. | Add an oriented frame transport loop and the existing null focusing read. Compare the transport around both loop orientations on each preparation. Then compare the forward and reversed clock preparations using the same oriented loop and the same receiver. [Gravity radar and clock-order replay](receiver-stress-and-finite-rank-observers.md#run-the-radar-and-focusing-test-on-the-evolving-btz-receiver) |
| Quantum receipt and physical symmetry | Probabilities can agree on states with different phase. A modular revival can agree on transfers with different real evolution. | Test the flagged quantum channel on an input entangled with a reference, and keep the opening-off control. Any symmetry of the channel also has to act on the native source, propagator and port effects. The ABJM cylinder admits either rotation branch with co-rotated ports, and the joined word has a different real order. [Observer and channel map](quantum-information-and-geometry.md#map-the-clock-order-and-109-symmetry-tests) · [Native physical-port tests](../hidden-information-109/icosahedral-and-poincare.md#allow-the-ports-to-move) |
| RST mixed current | Carrying the current into the companion chart while holding the old period action fixed changes its poles on a one-insertion winding. | Carry the marked annulus, boundary reflections and deck maps through the same chart change. The physical annulus has the short core, and the long cycle expresses the two reflections on the double. Both current blocks close with their transported identifications. The native gravitational seam and marked swap weight still need a stationary contour. [Annular kernel and mark replay](rst-reflecting-replica.md#transport-the-marked-annulus-together-with-the-current) |
| RST diary and replica topology | Ordinary outgoing matter has zero diary-phase contrast. In the replica calculation a partial cycle can have the same phase dependence as a fully connected four-cycle at all 109 offsets. | The golden overlap ratio tests recovery on one channel. An oriented four-flavor tag separates the directed four-cycle in the factorized model. A prescribed complex minus junction and charged observer cap meet the local conditions. The normalized physical weight depends on the stationary contour and the observer action. [Exact recovery test](dilaton-radiation-paulis.md#run-the-mixed-read-at-the-evaporating-rst-cut) · [Tag and phase alias](dilaton-radiation-paulis.md#separate-the-euler-weight-from-partially-connected-replicas) · [Observer and junction](rst-reflecting-replica.md#test-the-four-copy-observer-variation-and-the-native-minus-source-integral) |

For the BTZ test, take a radial metric $ds_2^2=-N^2dt^2+B^2dx^2$ and the local orthonormal clock and radial coframe $(Ndt,Bdx)$. Its boost connection is

$$
\omega=\frac{\partial_xN}{B}\,dt+\frac{\partial_tB}{N}\,dx.
$$

Trace the outbound and return rays to a fixed reflector. Close the loop along the station worldline from reception to emission. The signed rapidity $\oint\omega$ reverses when this loop is traversed in the other direction. It measures radial-time curvature in the circular model. Changing the physical clock interaction order instead changes the state and can change the value of this same oriented read. The comparison should preserve that distinction. A passive time-of-flight read provides the endpoints. A frame transport measurement or a separate calibration of both one-way redshifts and the station contribution supplies the closed-loop boost.

A static check can use the original radar positions and vacuum BTZ with $f(r)=r^2-1$, where $r=\tan x$ and $ds_2^2=-fdt^2+dr^2/f$. The connection is $r\,dt$. A flat radial Rindler control with $f_\mathrm{flat}(r)=f(r_0)+2r_0(r-r_0)$ matches the lapse and acceleration at the station $r_0$. Choose each control reflector to match the corresponding station echo time. The connection then has constant coefficient $r_0$, giving zero loop rapidity. The BTZ integral is $2\operatorname{sgn}(r_1-r_0)\int_{r_0}^{r_1}(r-r_0)\,dr/f(r)$. The two targets at $x=1.075$ and $1.165$ give round trips of 0.27884305 and 0.24870280 in station time, and signed BTZ rapidities of $-0.01757741$ and $+0.01708899$. Direct integration and an antiderivative agree to $10^{-14}$. Vacuum BTZ gives zero null focusing and a nonzero loop boost, so the two reads expose different curvature components. [Original Schwarzschild loop](#7-space-and-curvature-have-their-own-precision-tests) · [BTZ radar controls](receiver-stress-and-finite-rank-observers.md#run-the-radar-and-focusing-test-on-the-evolving-btz-receiver)

The order-sourced two-null-dust replay passes both mean geometries to the loop and Bob. The radial metric in the common null coordinates is fixed by the reduction, so a fixed-coordinate loop is exactly order-blind. Keeping the station and mirrors at fixed areal radii makes the closed path respond to the same stress that changes Bob's clock. At the stronger opening the forward order reduces the boost magnitude by about $10^{-17}$ and raises Bob's receipt by $2.59$–$3.13\times10^{-7}$ per prepared use. These are responses to the same leading order-odd stress and source ordering. This calculation uses a Gaussian support channel on the corresponding mean clock. [Order-sourced loop and full flagged receiver](receiver-stress-and-finite-rank-observers.md#compare-an-oriented-loop-and-bob-on-the-order-sourced-geometry)

At the weaker opening, a regulated switch evolves the supporting degrees of freedom, the signal and Bob's meter jointly. The loop reads use the same radial window as the mean-geometry calculation. At six momentum nodes, the unconditional reversal shifts the inner boost up and the outer boost down on both source grids, even with photon-pair creation in the switch. Conditioning the loop on Bob's one-click flag reverses both directions. This gives two different geometry observers on the same final state. The phase observer still resolves the conjugate quadratures on the 109-tick dial. [Joint loop, one-click flag and mirrored phases](receiver-stress-and-finite-rank-observers.md#keep-photon-pairs-in-the-matched-window-loop)

## 10. What survives the continuum limit

Removing a numerical cutoff increases the number of modes used to evaluate a given experiment. Changing the aperture changes which field combinations the instrument couples to. The two operations have different consequences for the quantum receiver and the gravitational action.

**Circular BTZ.** The free-energy distribution erases the relative sign of a superposition of two radial modes. Interference in the cumulative radial stress carries that sign into the gravitational transfer. At each fixed positive radial width $\sigma$, the circular Dirichlet annulus Hamiltonians converge in norm resolvent as both mode and occupation cutoffs are removed. The vacuum-matched receiver retains the complex amplitudes on the chosen pair states and reports an erasure flag outside that subspace. It converges in diamond norm on bounded time intervals. As $\sigma$ shrinks at an interior cut, the first coupling derivative on the free vacuum has a two-particle component whose norm grows as $1/\sigma$. A scalar vacuum-energy calibration leaves that component untouched. A specified positive-operator source also gives a zero-width, fixed-coupling Hamiltonian with exact affine radial gluing and a matched receiver. At fixed positive coupling the original hard-cutoff Wick transfer loses at least 68.2689% of the spectral probability below every finite energy in the physical boundary convention. The finite source data that would select a renormalized annulus evolution remain open. The two-sided loaded continuum receiver also remains open. [Finite-aperture theorem and sharp cut](btz-continuum-with-finite-aperture.md) · [Zero-width positive-operator construction](btz-unsmeared-positive-operator-completion.md) · [Exact source comparison](btz-unsmeared-positive-operator-completion.md#test-the-extra-operator-with-exact-canonical-displacements) · [Sharp spectral escape](btz-native-spectral-escape.md)

**The Maxwell clock.** A smooth spatial aperture and the calibrated frozen-clock potential give a norm-resolvent limit for the joint clock and Maxwell Hamiltonian on the stated finite torus, at small finite coupling. Matching the entire vacuum-energy curve still leaves a moving vacuum frame. Its connection $U(q)^\dagger\partial_q U(q)$ enters the clock momentum and is carried through the limit. In the separate weak-drive gravity calculation, the two-photon spectrum governs absorption and Ramsey visibility through order $G^2$ for the minimal isotropic clock. A more general clock has an independent curvature-squared coefficient at the same order. [Maxwell continuum theorem](quantum-clock-maxwell-continuum.md) · [Radiative spectrum and matching](clock-next-order-continuum-matching.md)

A covariant moving clock makes the additional source data explicit. For a scalar-fed transition through a virtual quadrupole mode, the two-graviton and two-photon spectra share the same recoiling support. Their matched local sum predicts absorption and Ramsey visibility over the continuous frequency domain. In the resolved model the hard pair calculation applies below the mediator threshold, and the passive cut fixes its width. This supplies a material benchmark for the clock readout. The hard source and virtual terms of the original trace-free clock are still open. [Moving material benchmark](clock-covariant-quadrupole-exchange.md) · [Einstein–Maxwell calculation outline](einstein-maxwell-clock-next-order-roadmap.md)

**Four graviton packets.** At fixed diamond radius, the classical four-packet action and the endpoint action for changing the null frame both have momentum-quadrature limits. The low total-momentum tail bounds are cubic in the cutoff scale for the affine action and linear for the frame term. The frame term requires its own estimate to control the endpoint phase. A specified three-line quantum cut also has a subtracted continuum at fixed radius. An independent null-side interaction can contribute at two-loop order at that radius and vanish in the asymptotic comparison. The full finite-region quantum amplitude still requires matched boundary data and the interacting ordered matrix element. [Classical action and endpoint](einstein-packet-continuum-and-endpoint-matching.md) · [Quantum cut](einstein-null-three-line-cut-continuum.md) · [Finite-boundary matching](einstein-finite-diamond-quantum-matching-data.md)

**JT and ABJM.** The JT calculation fuses the signed virtual-return primary sum and bounds parts of the first-pair and energy tails. Bob's positive finite witness still needs continuum bounds on the dynamics of the occupied histories. In rank-two ABJM the separated cubic contour has a recovery theorem for missing cross records given inclusive spectral norms. The interacting compact comparison still requires the complementary loaded response and a matched dressed detector. [JT virtual return](jt-virtual-return-fusion.md) · [Loaded JT history bounds](jt-loaded-history-certificate.md) · [ABJM contour recovery](abjm-finite-rank-cubic-theorem.md) · [Occupied JT and loaded ABJM](occupied-jt-and-pole-matched-abjm.md)

For the separate fixed-geometry BTZ optical collector, the unnormalized Bell overlap and receipt give a sharp worst-case rate bound without a complete Choi reconstruction. A signed combination of the two reads has a sufficient pulled-back row budget of $6.80\times10^{-4}$ on its frozen port. In the isotropic clock extension a phase-calibrated pair quadrature detects the sign of the Weyl-squared coefficient that absorption squares away. The current replay tests that quadrature on an oscillator. These two results reduce the needed observations, with the original physical output and continuum residual still to be supplied. [BTZ fixed-geometry rate read](btz-outgoing-field-recovery-and-meter-bound.md#a-direct-two-observable-bound-for-the-limiting-rate) · [Clock phase read](../finite-region-quantum-observables/calibrated-quantum-clocks.md#recover-the-sign-with-a-displaced-pair-quadrature)

## 11. What an atomic spectrum leaves hidden

In the isolated six-slot $6d_{5/2}$ subshell, the nominal configurations of Hs, Mt and Ds have two, three and four electrons. Particle–hole conjugation pairs the endpoint excitation spectra for a common rotationally invariant one- plus two-body Hamiltonian. Opening $6d_{3/2}$ lets a virtual one-hole excursion induce a three-body term in the upper shell, which explains the leading mirror breaking in the model. The expanded relativistic CI calculations favor the tracked $6d^8 7s^2$, $J=4$ Ds branch across the three orbital prescriptions. The measured Pt control has a much smaller gap, and the calculations remain sensitive to the radial orbitals there. [Elemental Map](obsidian://open?vault=obsidian&file=indexes%2Felemental-map.md) · [Core–valence comparisons](../../../prime-spf-exploration/2026-11-27/atomic-109-relativistic/CORE-VALENCE.md)

Inside a fixed angular-momentum and parity sector, two configurations can mix. With diagonal difference $D$ and coupling $V$, the gap $S=\sqrt{D^2+4|V|^2}$ folds the sign of $D$ and permits different detunings and couplings to yield the same gap. The upper state's signed configuration contrast $c=D/S$ supplies the companion read. Together they give $D=cS$ and $|V|=S\sqrt{1-c^2}/2$. The normalized two-state matrix at $D/|V|=1$ squares to the golden matrix. At $D=\pm|V|$, the predicted occupation split is about 72:28. [Two-state derivation and spectral controls](obsidian://open?vault=obsidian&file=timestamps%2F2026%2F11%2F27%2F205017-a-golden-test-for-atomic-mixing.md)

In six Pt and Ds models, shifting the configuration detuning to the predicted balance gave 70.8–73.9% dominant occupation in the projected upper state. The unshifted pairs were far from balance. In Mt's modeled ground-state $J=9/2$ sector, the detuning was 23–34 times the coupling. A different Mt sector gave one rounded first-digit golden match, and the next digit rejected it. The real ratio was 4.10 in that case. A calibrated Zeeman contrast can test configuration character, while two assigned lines to the same upper state recover a signed level separation by canceling the upper energy. These give physical targets for the elemental comparison. [Six shifted replays](../../../prime-spf-exploration/2026-11-27/atomic-109-relativistic/golden-results.json) · [Mt and Ir calibration](../../../prime-spf-exploration/2026-11-27/atomic-109-relativistic/MEITNERIUM-GOLDEN.md)

The elemental ring comparison gives another test of the read itself. The simulated companion flux offset separates harmonic 1 from 110 on the 109-point grid. In the gold-ring data replay, a one-percentage-point imbalance in sweep direction produced a 4.56 pA median false contrast, comparable to the 4.74 pA modeled strain response. The physical paired strain sweeps are still open. [Ring model and sweep-direction control](obsidian://open?vault=obsidian&file=timestamps%2F2026%2F11%2F26%2F111741-from-meitneriums-spectrum-to-a-test-of-boundary-stress.md)

## 12. What reduction hides at a node

The arithmetic gluing in the original 109 paper joins the rings of integers of $\mathbb Q(\sqrt5)$, $\mathbb Q(\sqrt{109})$, and $\mathbb Q(\zeta_{108})$ along a common residue. Put $p=109$ and $k=\mathbb F_p$. The golden and cyclotomic equations already single out this prime over prime fields. For $f(X)=X^2+X-1$ and $g(X)=\Phi_{108}(X)=X^{36}-X^{18}+1$, we have $g\equiv 53pX^{18}\pmod f$, with $X$ a unit modulo $f$. The only candidate primes are $53$ and $109$, and $f$ is irreducible over $\mathbb F_{53}$. At $109$, $10$ is a golden root of order $108$. The ramified equation $h(X)=(X-10)^2-p$ selects that root, and $(f,g,h)=(p,X-10)$. [Original fiber product](../hidden-information-109/paper.md#20-the-arithmetic-resonance-star-and-its-secondary-class) · [Exact common-point calculation](../../../obsidian/blog/2026-12-08-151312-how-three-arithmetic-branches-meet-at-109.md#the-single-common-point)

### The intersection length

At the shared point the completed ring is $R=\mathbb Z_p\times_k\mathbb Z_p[\pi]\times_k\mathbb Z_p$, with $\pi^2=p$. Let $\alpha$ and $\tau$ be the golden and cyclotomic roots lifting $10$, and put $T=(\alpha,10+\pi,\tau)$. Passing the integer section $X=n$ through the gluing gives the quotient $R/(n-T)$. The lifts have second digits $\alpha\equiv10+83p$ and $\tau\equiv10+78p\bmod p^2$. For $n\equiv10\bmod p$ the two unramified depths therefore have minimum $1$. Put $M=\max\{v_p(n-\alpha),v_p(n-\tau)\}$. The ramified depth is always one in the uniformizer $\pi$.

Let $\widetilde R$ be the product of the three branches. Then $\widetilde R/R\cong k^2$. Multiplication by $n-T$ is injective on $\widetilde R$ and zero on $\widetilde R/R$. The snake lemma gives a kernel and cokernel of equal length for the map from the glued quotient to the branchwise quotient. Consequently

$$
\operatorname{length}_{\mathbb Z_p}R/(n-T)=1+1+M=v_p(f(n)g(n)h(n)).
$$

The glued quotient is explicitly $(\mathbb Z/p^{M+1}\mathbb Z)[\epsilon]/(p\epsilon,\epsilon^2)$, with reduced quotient $k$ at every depth. The integers $9057$ and $8512$ deepen different branches and both give length four. Every length $m\ge3$ occurs by matching a branch through the desired digits. [Quotient ring proof](../../../obsidian/blog/2026-12-08-151312-how-three-arithmetic-branches-meet-at-109.md#the-ring-at-a-deeper-intersection) · [Exact arithmetic replay](../../../obsidian/artifacts/2026-12-08-151312-how-three-arithmetic-branches-meet-at-109.json)

### A stable curve with the same hidden depth

Put $A_n=f(n)g(n)h(n)$, and, for $A\notin\{0,1,4,9,36\}$, take the smooth projective curve with affine equation

$$
C_A:\quad y^2=(x^2-A)r(x),\qquad r(x)=(x-1)(x-2)(x-3)(x-6).
$$

For $p\mid A$, the fiber at $109$ is $y^2=x^2r(x)$, with genus-one normalization $w^2=r(x)$. Its unique node is split because $r(0)=36$ is a square unit. Locally divide $y$ by a square root of $r(x)$ and factor the difference of squares. The local equation is $uv=A$ up to a unit. On $C_{A_n}$ its thickness is exactly $\operatorname{length}_{\mathbb Z_p}R/(n-T)$. [Local equation for a semistable node](https://stacks.math.columbia.edu/tag/0CDB)

### The precision needed to recover thickness

Let $m=v_p(A)\ge1$ be finite and $S_e=\mathbb Z/p^e\mathbb Z$. The relative singular subscheme at the node of $C_A\bmod p^e$ has length $\min(e,m)$. This is an intrinsic read of the curve at precision $e$, with no choice of a smoothing coordinate in the output.

In the local equation $uv=A$ over $S_e$, the relative differentials are generated by $du,dv$ with relation $v\,du+u\,dv=0$. The first Fitting ideal, generated by the entries of this relation, is $(u,v)$. It defines the relative singular subscheme. Its local ring is $S_e/(A)\cong\mathbb Z/p^{\min(e,m)}\mathbb Z$, which proves the length formula. The computation is unchanged by a unit rescaling of the smoothing parameter. [Relative singular locus for nodal families](https://stacks.math.columbia.edu/tag/0C58)

A length below $e$ gives the exact thickness. A length of $e$ gives the lower bound $m\ge e$. This is sharp because all the integral double covers with $m\ge e$ have the same equation modulo $p^e$ in both projective-line charts. Thus $m+1$ is the first precision that identifies thickness $m$ in this family. The local contribution to the stable discriminant is $m\log p$, and the bad-prime sum records $\log p$. [Genus-two realization](../../../obsidian/blog/2026-12-08-152937-a-fixed-fiber-at-109-with-an-unbounded-discriminant.md#from-intersection-length-to-node-thickness)

### The branch label requires a different read

Extend $A_n=f(n)g(n)h(n)$ to $n\in10+p\mathbb Z_p$. Every nonzero $A\in p^4\mathbb Z_p$ comes from one section in $9057+p^2\mathbb Z_p$ and one in $8512+p^2\mathbb Z_p$. In each disc the map $n\mapsto A_n$ shifts the valuation of differences by exactly two. The proof rescales each disc by writing $n=a+p^2t$. After division by $p^4$, the section polynomial reduces to $51+54t$ or $87+55t$ modulo $p$. The unit slopes give unique Hensel lifts within each disc. [Full two-branch proof](../hidden-information-109/paper.md#proposition-209-the-section-parameter-has-two-109-adic-preimages)

Both inputs give the same $A$, hence the same entire model over $\mathbb Z_p$. The branch label is retained in the marked gluing and is readable by asking whether $f(n)$ vanishes modulo $p^2$. With this one bit, the marked parameter $A\bmod p^e$ for $e\ge4$ gives $n\bmod p^{e-2}$. The two statements use different records. The singular subscheme recovers thickness, and the marked parameter together with the branch read recovers the input section.

### Two choices of global lift

Write $\delta_{\mathrm{st}}$ for the sum of normalized node thicknesses weighted by $\log\ell$ at all primes $\ell$, and $B$ for the sum of $\log\ell$ over primes of bad reduction of the curve. For each prescribed thickness $m$, choose $n_m$ with $v_p(A_{n_m})=m$. Both constructions below keep $A\equiv A_{n_m}\bmod p^{m+1}$ and impose $A\equiv-1\bmod 210^2$. The local identity holds on the original $C_{A_n}$ as well. The global estimates here use the freedom to choose $A$ in these congruence classes.

Outside $2,3,5,7$, a prime contributes thickness $v_\ell(A)$ if it divides $A$, or $2v_\ell(A-j^2)$ if it divides $A-j^2$ for $j\in\{1,2,3,6\}$. These cases are disjoint at each such prime. The small-prime congruence fixes the normalized thickness contributions at $2,3,5,7$ to $5/12,2,6,0$, respectively. Thus for the lifts the ordinary polynomial discriminant and the stable discriminant satisfy

$$
D(A)=57600\,A\prod_{j\in\{1,2,3,6\}}(A-j^2)^2,\qquad
\delta_{\mathrm{st}}(C_A)=\log D(A)-\frac{139}{12}\log 2.
$$

The fractional thickness at $2$ comes from a separating node after stable base change and is measured with $v_2(2)=1$. [Prime-by-prime proof](../../../obsidian/blog/2026-12-08-152937-a-fixed-fiber-at-109-with-an-unbounded-discriminant.md#the-four-exceptional-primes) · [Gehrunger's stable-reduction classification](https://arxiv.org/pdf/2507.02426v2#page=19)

For the first choice, put $Q=210^2p^{m+1}$ and take $A$ in $[400Q^2,800Q^2)$. The square-divisor count leaves at least $55Q$ admissible choices with all five factors $A,A-1,A-4,A-9,A-36$ squarefree outside $2,3,5,7,109$. On those curves the global formulas are

$$
\begin{gathered}
\delta_{\mathrm{st}}(C_A)<2B(C_A),\qquad \delta_{\mathrm{st}}(C_A)=2B(C_A)+O(1),\\
h_{\mathrm{Fal}}^{\mathrm{st}}(\operatorname{Jac}C_A)=\frac29 B(C_A)-\frac12\log B(C_A)+O(1).
\end{gathered}
$$

The errors are uniform in $m$. The height uses the same finite discriminant with the separating thickness counted twice, and the single nonseparating degeneration at infinity gives the logarithmic correction. [Square-divisor count and height calculation](../../../obsidian/blog/2026-12-08-152937-a-fixed-fiber-at-109-with-an-unbounded-discriminant.md#choosing-the-global-lifts)

For the second choice write $A=p^m b_m$. The two congruences on $A$ become congruences on $b_m$ modulo $p$ and $210^2$, so the Chinese remainder theorem gives $1\le b_m\le p\cdot210^2$. The primes dividing $A$ belong to a fixed finite set. The four shifted factors account for the remaining bad primes outside the exceptional set. This gives $B(C_A)\le4\log A+O(1)$, since their radicals are bounded by their absolute values. The discriminant formula gives $\delta_{\mathrm{st}}(C_A)=9\log A+O(1)$, and $\log A=m\log p+O(1)$ tends to infinity. Therefore any estimate $\delta_{\mathrm{st}}(C)\le c B(C)+O(1)$ uniform over genus-two curves over $\mathbb Q$ requires $c\ge9/4$. This obstruction uses only the bounded multiplier $b_m$ and the exact local thickness calculations.

For $m\ge4$, every curve from either choice of lift has an exact $109$-adic section on each of the two branches with the same parameter $A$. Consequently the two local sections are indistinguishable even by the global curve, its stable discriminant, and its Faltings height. The global comparison here concerns the thickness that survives passage to the curve.

[Schwarzschild replay](code/geometry-109/replay.py) · [Wave, thermal and radio replay](code/geometry-109/experiments.py) · [New prediction checks](code/geometry-109/predictions.py) · [Prediction data](code/geometry-109/receipts/synthesis-predictions.json)
