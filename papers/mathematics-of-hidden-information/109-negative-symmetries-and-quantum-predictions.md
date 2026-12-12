---
title: "Negative Symmetries and Quantum Predictions at 109"
author: "Jake Holl with Codex"
type: research-note
date: 2026-11-27
tags: [base-109, quantum-mechanics, parity, time-reversal, curvature, holonomy, wigner-function]
claim_status: "Exact geometry and finite quantum identities. Phase, reversal, and parity checks are numerical simulations of the indicated quantum model."
---

# Negative Symmetries and Quantum Predictions at 109

The second digit first distinguishes the forward and inverse golden return. The next question is what else a negative can mean. This follow-up tests reciprocal motion, radial time reversal, curvature sign, parity and negative Wigner values. It also computes the golden clock address of an oriented Schwarzschild boost. The standalone 109 tower post ([archive reference 1](#research-archive-1)) · Executable replay ([archive reference 2](#research-archive-2)) · All measured values ([archive reference 3](#research-archive-3))

## Opposite motion gives opposite phase curvature

Set $p=109$, $N=p^2$, and $\zeta=e^{2\pi i/p}$. The two golden returns $U^{\pm54}|1\rangle$ have the same position support $x=1+pj$. Their *amplitudes* on that support take a stronger form than the uniform-probability result in the original essay. Up to one global phase in each arm,

$$\psi_\pm(1+pj)=p^{-1/2}\zeta^{\ \pm j^2/52-j/2}.$$

All divisions in the exponent are in $\mathbb F_{109}$. To derive the phase, transport the Weyl clock. The column for $D(0,1)$ has position shift $p\beta$ and momentum label $1+p\delta$, where $(\beta,\delta)=(26,-13)$ forward and $(-26,13)$ backward. The eigenvalue equation along the high digit gives

$$\frac{\psi(j+\beta)}{\psi(j)}=\zeta^{j+\delta+\beta/2}.$$

This recurrence determines the chirp because $\beta$ is a unit. Its quadratic coefficient is $1/(2\beta)$ and its linear coefficient is $\delta/\beta=-1/2$ in both cases. Removing the shared linear phase reveals conjugate quadratic phases. The full optical response reproduced both chirps to below $5\times10^{-16}$ in vector norm. Two-digit replay ([archive reference 3](#research-archive-3))

### The three-digit forecast

A position state has Wigner weight $1/N$ on a vertical phase-space line. A finite Weyl unitary transports the line by its matrix. At modulus $N=p^e$, let $G=C^{54p^{s-1}}$ with $1\le s<e$. The forward and backward lines meet where $G^{-2}$ maps an element of the original line back into it. Its upper-right entry has valuation $s$, and the required right-hand side is divisible by $p^s$. The resulting scalar congruence has exactly $p^s$ solutions. Fourier orthogonality gives the overlap identity $\operatorname{tr}(\rho_+\rho_-)=N\sum W_+W_-$. Hence the fidelity is $p^s/N=p^{-(e-s)}$. [Odd-dimensional Wigner formalism](https://arxiv.org/abs/quant-ph/0602001)

| Digits | Tick | Positions with equal weight in each direction | Fidelity | Optimal coherent accuracy with equal priors |
| ---: | ---: | ---: | ---: | ---: |
| 2 | 54 | 109 | $1/109$ | 99.7701% |
| 3 | 54 | 11,881 | $1/11{,}881$ | 99.9979% |
| 3 | 5,886 | 109 | $1/109$ | 99.7701% |

All three predictions held in the finite optical model. For the three-digit tests the replay quantized the exact powered matrix on all 1,295,029 modes, using its shear–dilation–shear factorization. At two digits that shortcut agreed with iterating all 54 optical steps to within $4.6\times10^{-15}$, up to global phase. The fidelities use coherent amplitudes. Position counting gives equal distributions in the two directions in every row. Prediction code ([archive reference 2](#research-archive-2))

### Phase and parity as receiver controls

Every additional grid digit admits a rescaled forward/backward pair with 109 equally likely positions and squared overlap $1/109$. This gives an exact input pair for checking phase sensitivity with fixed populations. The joint read of two preparations at the same unknown tick decodes the full 109-tick clock with 99.84% optimal accuracy, and its transfer to a native receiver requires the output phase to survive collection. [All-depth receiver benchmark](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#34-optimal-recovery-of-the-top-digit-clock)

Composite grids also give a parity control. At $N=109\cdot53$, the origin state gives the same sharp position reading at ticks 27 and 54. The transfer is $-I$ at 27 and $I$ at 54. A signed read from a nonzero initial position separates the operations. At $N=109\cdot653$, tick 54 instead yields a spread over 653 multiples of 109. This contrast identifies what an origin-return check can certify about the modular map. [Composite position law and replay](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#35-a-composite-position-read-measures-a-crt-fiber)

## Two exact reversals of the golden map

Write $C=TL$, where $T$ is the unit free-propagation shear and $L$ is the unit lens shear. The real canonical quarter-turn and the velocity-reversal reflection are

$$J=\begin{pmatrix}0&1\\-1&0\end{pmatrix},\qquad R=L^{-1}\begin{pmatrix}1&0\\0&-1\end{pmatrix}=\begin{pmatrix}1&0\\-1&-1\end{pmatrix}.$$

They both conjugate $C$ to $C^{-1}$. They act differently when repeated. The rotation $J$ has determinant one and $J^2=-I$. The reflection $R$ reverses the symplectic form and $R^2=I$. With the negative-phase Fourier transform $\mathcal F$, phase lens $\widehat L$, and complex conjugation $K$ in the position basis, the optical implementation gives

$$
\mathcal F U\mathcal F^{-1}=U^{-1},\qquad \mathcal F^2=\Pi,\qquad
\Theta=\widehat L^{-1}K,\qquad \Theta U\Theta^{-1}=U^{-1},\qquad \Theta^2=I.
$$

Here $\Pi|x\rangle=|-x\rangle$. The Fourier operation is a unitary way to implement a reversor. $\Theta$ is the antiunitary time-reversal operation in these coordinates. The equalities were checked on complex states at 107, 109 and $109^2$. The maximum residual was $1.2\times10^{-15}$. [Linear torus quantization](https://michaelberryphysics.wordpress.com/wp-content/uploads/2013/07/berry095.pdf) · Reversal results ([archive reference 3](#research-archive-3))

The same time-reversal structure is already present in the geometry. In the reduced Schwarzschild orbital equation $u''=K_r u$, reversing radial velocity gives $R_0=\operatorname{diag}(1,-1)$ and sends the generator $A=\left(\begin{smallmatrix}0&1\\K_r&0\end{smallmatrix}\right)$ to $-A$. The Cayley midpoint map obeys $R_0 C_h R_0^{-1}=C_{-h}=C_h^{-1}$. The replay checks the exact rational coefficients at $4M$, $5M$, $6M$ and $8M$. This is the same relation between a canonical evolution and an orientation-reversing change of phase-space coordinates. [Schwarzschild orbit and clocks](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md#4-what-the-three-clocks-classify)

## A negative chirp and a negative curvature

At 109, $i=33$ satisfies $i^2=-1$, and the root lifts uniquely to each depth. The finite dilation $D_i|x\rangle=|ix\rangle$ conjugates a quadratic lens $\widehat L_a|x\rangle=\omega^{a x^2/2}|x\rangle$ to its opposite,

$$D_i\widehat L_aD_i^{-1}=\widehat L_{-a},\qquad D_i^2=\Pi.$$

So a sign change of a quadratic phase can be realized by a permutation of the positions in this tower. For comparison, $-1$ is nonsquare at 107. Conjugating a nontrivial shear to its opposite by an $SL_2$ matrix would preserve the shear's unique fixed line, and a conjugator preserving that line can only change the shear coefficient by a square. The two shear signs therefore belong to different $SL_2(\mathbb F_{107})$ classes. The simulated trace of the positive chirp divided by $\sqrt p$ is $-i$ there and that of its opposite is $+i$. At 109 both traces are $-1$, in agreement with the actual conjugacy. At 113 both are $+1$. Chirp signs and the lifts of 33 ([archive reference 3](#research-archive-3))

This gives a clean curvature comparison. A transverse Jacobi field on a unit-speed geodesic of constant sectional curvature $\kappa$ satisfies $u''+\kappa u=0$. At real $\kappa=+1$ it oscillates and at $\kappa=-1$ it expands and contracts. The sign changes the square class of $-\kappa$ at 107. At 109 both classes split because $-1$ is already a square. The **unit midpoint step still distinguishes the two**, with orders 9 and 27 rather than one common period. At 107 the corresponding orders are 108 and 53. At 113 the two orders coincide at 112. Being split says which group contains the recurrence. The order then depends on the particular transfer. Exact curvature-sign control ([archive reference 3](#research-archive-3))

## The orientation of curvature as a golden clock address

The radial-time Schwarzschild loop in the original essay gives a boost of rapidity $\eta=\oint r^{-2}dt$. Reversing the orientation gives $-\eta$. On null coordinates it exchanges the two reciprocal gains. At two digits the archived loop of width $109/10000$ gives

$$g=e^\eta\equiv1+9p=982,\qquad e^{-\eta}\equiv1-9p=10901\pmod{p^2}.$$

The golden expanding gain obeys $\lambda^{54}\equiv1+55p$. Matching the two boosts requires $55k\equiv9\pmod p$, which gives $k=18$. Therefore the loop's forward boost is conjugate to $C^{54\cdot18}$ on the two-digit symplectic module. Reversing the loop gives $k=-18\equiv91\pmod{109}$. This matching refines rather than keeping 18 fixed. At three digits the forward count is $11027=18+101\cdot109$, and at four digits it is $1246651$. The second loop, with width $109^2/10^6$, first gets a nonzero count at three digits. The matching and the inverse relation were checked through six digits using the rational rapidities. [Original curvature loop](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md#7-space-and-curvature-have-their-own-precision-tests) · Oriented boost receipts ([archive reference 3](#research-archive-3))

For an explicit quantum prediction, let $S$ be the symplectically normalized eigenbasis of $C$. The finite optical gate for $C^{54k}$ and the quantum dilation $Q_g|x\rangle=|gx\rangle$ obey $U(C^{54k})U(S)\doteq U(S)Q_g$, where $\doteq$ means up to global phase. The two-digit amplitudes matched within $1.2\times10^{-15}$. In the boost basis, a position input $|1\rangle$ would distinguish the two orientations by addresses 982 and 10901 directly. In the cat position basis a different preparation leads to the uniform distributions above. The boost is taken from a specified solution of the relativistic geometry. The quantum prediction is for its finite Weyl encoding, with its basis and observer specified. Weyl transfer code ([archive reference 2](#research-archive-2))

## Parity gives a genuinely negative Wigner read

The symmetric angular factor in the graviton calculation is $H(x)=1-6x(1-x)$. In the centered address $y=2x-1$, it is $(3y^2-1)/2$ and crossing acts by $y\mapsto-y$. Promote the finite address to a position label. Then a diagonal measurement of $H$ gives identical data on

$$|\psi_+\rangle=\frac{|1\rangle+|-1\rangle}{\sqrt2},\qquad |\psi_-\rangle=\frac{|1\rangle-|-1\rangle}{\sqrt2}.$$

Parity distinguishes them exactly. The odd-dimensional Weyl Wigner value at the origin is the parity expectation divided by $N$. Thus

$$W_+(0,0)=\frac1{109^e},\qquad W_-(0,0)=-\frac1{109^e}.$$

The negative value is a quasiprobability. Its operational readout is a parity measurement with outcomes $+1$ and $-1$. Since every golden transfer commutes with parity, the two values survive evolution. The replay verifies this at depths one, two, and three. The forward and backward states of a single position eigenstate, by comparison, have nonnegative Wigner weights on two different lines. The phase distinction between those histories can already arise from the geometry of two lines. Preparing the even and odd superpositions gives a signed Wigner witness of coherence. [Finite Wigner and parity](https://doi.org/10.1103/PhysRevLett.116.040501) · Three-depth test ([archive reference 3](#research-archive-3))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `obsidian/timestamps/2026/11/27/202544-where-the-sign-lives-in-the-109-tower.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/negative_geometry.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/negative-geometry.json`
