---
title: "ln 109 and Logarithmic Geometry"
author: "Jake Holl with Codex"
type: research-note
date: 2026-11-27
tags: [base-109, logarithms, schwarzschild, photon-sphere, p-adic-geometry, btz, quantum-information]
claim_status: "Exact logarithmic identities, rational tree Green functions, and principal-unit boost coordinates. Ray travel times and angles were checked by numerical quadrature."
---

# ln 109 and Logarithmic Geometry

Near a Schwarzschild photon orbit, dividing the impact-parameter offset by 109 adds nearly **4.69135 radians** to the ray’s turn and **$24.37696\,GM/c^3$** to its round-trip travel time. A separate arithmetic black-hole model gives one winding weight of $1/109^e$ for a loop of $e$ edges at scaling dimension one. Our quantum reversal experiment gives the same power for a squared overlap when $e$ digits can spread. The logarithm converts the power into additive distance, delay, or information. Each equation tells us which of those quantities we are actually measuring. [Light-shell study](109-light-shells-and-dark-reads.md) · Replay ([archive reference 1](#research-archive-1))

## What the ordinary logarithm measures

The natural logarithm measures a *ratio*. Its derivative is $1/x$, so an increment near $x$ is weighted by its size relative to $x$:

$$\ln x=\int_1^x\frac{dt}{t},\qquad \ln(ab)=\ln a+\ln b.$$

For $p=109$ this gives

$$\ln p=4.691347882229\ldots,\qquad \ln(p^2)=9.382695764458\ldots,\qquad \ln(p^e)=e\ln p.$$

Thus multiplying by 109 always moves the same distance on a log scale. The ordinary base-109 logarithm divides by that step, so $\ln(109^e)/\ln109=e$. Using $109^2$ as one radix step groups two moves. Dividing by 109 moves the same distance in the opposite direction. In our lattice geometry, $J=3+10i$ has Euclidean modulus $\sqrt{109}$. Consequently every multiplication by $J$ adds $\tfrac12\ln109$ to the log of the length and $\ln109$ to the log of the squared length. The frequency of a mode on the shell $m^2+n^2=109^k$ scales as $109^{k/2}$, so the same half-step appears in its log frequency. [Gaussian shell and Maxwell dispersion](109-light-shells-and-dark-reads.md)

The original fibonomial fractal uses the same principle with two ratios. Each subdivision scales lengths by $1/109$ and keeps 5,995 copies. Its dimension is $\ln(5995)/\ln109\approx1.85420$. Group two subdivisions and both logarithms double, so the dimension stays the same. The fibonomial stencil ([archive reference 2](#research-archive-2))

## Photon sphere and horizon give different logarithms

The photon sphere is an unstable circular orbit. If a small displacement grows like $x(t)\simeq x(0)e^{\lambda_t t}$, shrinking $x(0)$ by a factor of $p$ increases the time to reach the same size by $\ln p/\lambda_t$. In the ray scattering problem the offset is $\epsilon=b/b_c-1$. The radial turning displacement is proportional to $\sqrt\epsilon$. Inward and outward passages each contribute a half-log, yielding the strong-deflection law

$$\Phi=-\frac{\Omega_c}{\lambda_t}\ln\epsilon+O(1),\qquad
T=-\frac{1}{\lambda_t}\ln\epsilon+O(1).$$

Here $\Omega_c$ and $\lambda_t$ refer to the same Schwarzschild Killing time, normalized at infinity. In Schwarzschild they are both $1/(3\sqrt3M)$ in geometric units. Taking $\epsilon=p^{-e}$ predicts the two successive-depth differences

$$\Delta\Phi_e\longrightarrow\ln p,\qquad
\Delta T_e\longrightarrow3\sqrt3\,M\ln p.$$

The replay integrated the total azimuth and elapsed Killing time between the inward and outward crossings of the same $r=30M$ sphere. At $p=109$, the increment from depth five to six was $4.6913478818$ radians and $24.3769586619 M$. Changing the matching sphere to $10M$ changed the finite travel times, and the normalized increment approached the same limit. Base 10, 107, and 113 gave their own $\ln p$. Running with radix $109^2$ produced the same rays as selecting depths 2, 4, and 6 of the 109 run. [Strong-deflection law](https://arxiv.org/abs/gr-qc/0208075) · [Photon-orbit instability](https://doi.org/10.1103/PhysRevD.79.064016) · New ray traces ([archive reference 1](#research-archive-1))

The geometric coefficient can change. In the charged Reissner–Nordström control with $Q/M=0.9$, the 109-refinement angle increment approaches $5.6392093$ radians, rather than $4.6913479$. Multiplying by $\lambda_t/\Omega_c$ recovers $\ln109$. This isolates the number set by the refinement from the number set by the orbit. The real golden phase-space step has rapidity $2\ln\varphi$, so one real 109-fold unstable growth interval corresponds to $4.8745143$ calibrated golden steps. Finite revival periods come from the separate arithmetic of the modular transfer.

![Schwarzschild angle and normalized travel time accumulate with the same logarithmic step. In the charged control the raw angle changes while the instability-normalized result approaches the same logarithm.](figures/geometry-109/109-logarithmic-geometry.png)

There is a second, **exact** logarithm at the horizon. In Schwarzschild, set $x=r/(2M)-1$. The tortoise coordinate is $r_*=r+2M\ln x$. The samples $x=p^{-e}$ satisfy

$$r_*(e+1)-r_*(e)=-2M\ln p+2M\bigl(p^{-(e+1)}-p^{-e}\bigr).$$

In the outgoing Kruskal coordinate $U=-\exp[-u/(4M)]$, with $u=t-r_*$, changing $|U|$ by $p^{-1}$ adds exactly $4M\ln p$ to retarded time. This exponential involves the horizon surface gravity $1/(4M)$. The photon-sphere delay instead uses the unstable orbit at $3M$. The two logs encode different parts of the geometry. [Kruskal’s extension](https://doi.org/10.1103/PhysRev.119.1743)

## An actual $p$-adic black-hole model uses $e\ln p$ as a loop scale

The arithmetic version of AdS/CFT uses a Bruhat–Tits tree of degree $p+1$. At $p=109$, a vertex has 110 neighbors and an outward step has 109 choices. In the $p$-adic BTZ analogue, a multiplicative identification generates a quotient. A Tate parameter $q_T=p^e$ translates its axis by $e$ graph edges. Its dimensionless log scale is

$$-\ln|q_T|_p=e\ln p.$$

A scalar with scaling dimension $\Delta$ has a covering-tree weight $a^d$ over $d$ edges, where $a=p^{-\Delta}$. A single winding uses $e$ edges, and its weight is $p^{-\Delta e}=\exp(-\Delta e\ln p)$. To check that this actually governs an observable of the quotient, eliminate the branches off the loop using their decaying solution. The loop operator has diagonal $a+a^{-1}$ and one unit coupling to each neighbor. Independently, summing the covering-tree images gives the axis Green function

$$G_e(d)=\frac{1}{a^{-1}-a}\frac{a^d+a^{e-d}}{1-a^e},\qquad 0\le d<e.$$

I solved the loop operator over the rationals. It agreed exactly with the image sum for $\Delta=1,2$ and loops of one through six edges, at four primes. At $p=109,\Delta=1$, the one-winding weights at lengths one, two, and three are $1/109,\ 1/11881,\ 1/1295029$. The logarithms add an equal amount per edge. This is a black-hole **analogue** where 109 specifies the tree. It is a different construction from the real Schwarzschild ray calculation. [Scalar propagation on the tree](https://arxiv.org/abs/1605.01061) · [Arithmetic BTZ quotient](https://arxiv.org/abs/1605.07639) · [Tate-curve bulk at finite temperature](https://arxiv.org/abs/2408.04199)

## The logarithm that reads the signed curvature boost

There are two further quantities to distinguish. The real number $\ln|109^e|_{109}=-e\ln109$ is the logarithm of a $109$-adic **absolute value**. It mirrors $+e\ln109$ from the ordinary absolute value. The genuine $109$-adic logarithm takes a principal unit $1+u$, with $u\in109\mathbb Z_{109}$, and gives a $109$-adic number:

$$\log_{109}(1+u)=u-\frac{u^2}{2}+\frac{u^3}{3}-\cdots.$$

Its standard extension to $\mathbb Q_{109}^\times$ sets $\log_{109}(109)=0$. It measures the principal-unit motion in a multiplier. For the Schwarzschild curvature loop with signed rapidity $\eta$, the $109$-adic boost gain $g=\exp_{109}\eta$ has $\log_{109}g=\eta$. If $\lambda=\varphi^2$ is the lifted golden gain, the logarithm solves the old clock-address problem directly:

$$k=\frac{\log_{109}g}{\log_{109}(\lambda^{54})},\qquad \log_{109}(g^{-1})=-\log_{109}g.$$

Both logarithms are divisible by 109. Dividing them by 109 gives $9$ and $55$ at the first visible digit for the original curvature loop. This yields $k=9/55\equiv18\pmod{109}$ and the opposite address on reversing the loop. The log method independently reproduced the earlier clock counts through six digits and extended them through eight. [Convergent $p$-adic logarithms](https://kconrad.math.uconn.edu/blurbs/gradnumthy/infseriespadic.pdf) · [The original signed boost](109-negative-symmetries-and-quantum-predictions.md#the-orientation-of-curvature-as-a-golden-clock-address) · Eight-digit replay ([archive reference 1](#research-archive-1))

## The same scale in quantum overlap and graviton scattering

For the two opposite golden returns of a position state, the earlier result gives a uniform position distribution on $109^{e-s}$ sites and a squared state overlap $F=109^{-(e-s)}$. The measured-position entropy and the negative log of fidelity coincide:

$$H(X)=-\sum_x P(x)\ln P(x)=(e-s)\ln109=-\ln F.$$

Each extra unresolved position digit adds $4.69135$ nats, or about $6.76818$ bits, to this particular measurement entropy. The state within either arm is pure. The entropy describes the position record or the dephased state in that basis. The archived two- and three-digit quantum amplitudes give this equality numerically as well. Golden reversal and fidelity ([archive reference 3](#research-archive-3)) · Quantum log comparison ([archive reference 1](#research-archive-1))

The flat-space two-loop all-plus graviton remainder has a different logarithm. At fixed angle, scaling $s,t,u$ by $109^e$ shifts the stripped remainder divided by $stu$ by $e\ln109/4$. Each dimensional logarithm acquires the same shift, and the finite local curvature-cubed coupling cancels in the difference. The direct amplitude evaluator gave shifts $1.17283697,\ 2.34567394,\ 3.51851091$ at the first three depths. It agreed at three angles and also gave the expected shifts for factors in bases 10 and 107. This log measures energy rescaling. The photon-sphere log measures closeness to a capture boundary. Amplitude and scale identity ([archive reference 4](#research-archive-4)) · [Published two-loop amplitude](https://arxiv.org/abs/2002.12374v2)

Across these examples, $109$, $109^2$, and $109^e$ set multiplicative scales. The natural logarithm counts how many equal scale changes we made. The useful next number in each equation is its coefficient: the photon-orbit instability, the horizon surface gravity, the field’s scaling dimension, or the slope of a scattering amplitude.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/logarithmic-geometry.json`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md#the-27-row-fibonomial-stencil`
- <a id="research-archive-3"></a>Archive reference 3 · `obsidian/timestamps/2026/11/27/202544-where-the-sign-lives-in-the-109-tower.md`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/four-graviton-matching-and-null-cone-limit.md#all-three-flat-space-helicities`
