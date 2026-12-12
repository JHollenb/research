---
title: "The Moving Tidal Vertex of the Quantum Clock"
subtitle: "A common first inverse-mass correction to graviton and two-photon spectra"
author: "Jake Holl with Codex"
type: research-paper
status: draft
date: 2026-11-28
tags: [hidden-information, quantum-clock, tidal, recoil, einstein-maxwell, ramsey, continuum]
---

# The Moving Tidal Vertex of the Quantum Clock

The recoil calculation shifts the drive frequency needed to emit a graviton or two photons. The moving support also sees a different tidal field and a different spatial Fourier profile. With a covariantly smeared nonrotating support and a symmetric quantization of its momentum, these corrections combine into the same first inverse-mass factor for both spectra. At drive frequency $\nu$, that factor is $1-3\nu/(2M)$ in $\hbar=c=1$ units. It applies to the absorptive inertia and to the spectrum entering the closed Ramsey pulse. We derive it from the moving rest frame, construct a specified finite-mass extension, and control the expansion in both readouts. [Kinematic recoil and the reference spectra](clock-recoil-and-photon-graviton-matching.md)

## 1. Match the moving interaction

Let $Q=bI+\eta S$ be the calibrated slope of the source moment, with $\operatorname{Tr}S=0$ and $\|S\|_{\rm F}=1$. Let $u$ be the unit future-directed velocity of the support and $e_i$ its orthonormal, rotation-free spatial axes, so $u\cdot e_i=0$. Use a radial profile $w(\mathbf y)$ of fixed radius in that rest frame. The local tidal force at clock center $X$ is

$$
F_u(X)=\frac12 Q^{ij}\int d^3y\,w(\mathbf y)
R^{(1)}_{\alpha\beta\gamma\delta}(X+e_\ell y^\ell)
u^\alpha e_i^\beta u^\gamma e_j^\delta .
$$

The interaction action is $-\int d\tau\,q(\tau) F_u(X(\tau))$. The control $q$ is calibrated at the support center. We use equal initial and final rest mass $M$ for the support, prepare its center at rest, and retain the two leading tree channels of the previous calculation. The shape and its axes are prescribed internal data of the nonrotating support. The reference time for the drive is the initial inertial frame. The conversion from this time to the instantaneously moving support's proper time starts at second order in velocity. [Covariant quadrupole action and rest-frame tidal tensor](https://arxiv.org/abs/1608.01907)

To first order in a laboratory velocity $\mathbf v$, $u=(1,\mathbf v)$ and $e_i=(v_i,\hat{\mathbf e}_i)$. The terms linear in $e_i^0$ vanish by Riemann antisymmetry. The field factor at a fixed spacetime point consequently expands as

$$
R_{u i u j}^{(1)}
=R_{0i0j}^{(1)}+v^\ell\bigl(R_{\ell i0j}^{(1)}+R_{0i\ell j}^{(1)}\bigr)+O(v^2).
$$

The shift $X+e_\ell y^\ell$ also matters. For a mode of four-momentum $p=(W,\mathbf k)$, the aperture samples spatial momentum $\mathbf k'=\mathbf k-W\mathbf v+O(v^2)$, because its spatial profile is defined on the support's simultaneity slice. The tidal frequency is $W'=W-\mathbf v\cdot\mathbf k+O(v^2)$. These are the Fourier components $(W',k'_i)=(-p\cdot u,p\cdot e_i)$.

At this order the velocity operator is $\mathbf P/M$. For a real tidal interaction take the Hermitian symmetric ordering of each position-dependent factor with momentum. Since $\{\mathbf P,e^{-i\mathbf k\cdot\mathbf X}\}/2$ inserts the mean of the two momentum eigenvalues, the velocity in a transition from $0$ to $-\mathbf k$ is $-\mathbf k/(2M)$. It follows that

$$
W'=W+\frac{k^2}{2M}+O(M^{-2}),\qquad
\mathbf k'=\mathbf k\left(1+\frac W{2M}\right)+O(M^{-2}).
$$

The drive supplies $\nu=W+\sqrt{M^2+k^2}-M$, so $W'=\nu+O(M^{-2})$ at fixed frequency and momentum. This is the cancellation that would be missed by shifting the energy denominator while keeping the initial rest-frame vertex.

In the two-photon channel the tensor entering the conserved exchange is now $V_i^\alpha=(p\cdot e_i)u^\alpha+W'e_i^\alpha$. Its contraction with $p$ vanishes exactly, and $V_i\cdot V_j=W'^2\delta_{ij}-k'_ik'_j$. The invariant virtual propagator cancellation in the inclusive photon sum therefore gives the same tensor polynomial with arguments $(W',k')$. For a real graviton, the boost is parallel to its momentum. The transverse axes stay fixed and the tidal factor per field amplitude changes from $k^2$ to $W'^2$. The trace source remains an exact direct radiative null because vacuum linearized Ricci vanishes. [Inclusive two-photon projector](clock-recoil-and-photon-graviton-matching.md#2-inclusive-two-photon-spectrum) · [Reference radiative normalization](clock-radiative-gravitons.md#1-what-the-metric-couples-to)

## 2. A common leading correction

**Proposition.** For the moving tidal interaction above, at fixed external frequency $\nu$ the two leading inclusive tree spectra obey

$$
\boxed{\displaystyle
J_{j,M}(\nu)=J_{j,\infty}(\nu)\left(1-\frac{3\nu}{2M}\right)+O(M^{-2}),
\qquad j=g,\ \gamma\gamma .}
$$

The remainder is uniform on compact frequency intervals at fixed aperture and detector slopes. In the two-photon channel this includes the trace and trace-free contributions separately for the radial aperture.

**Proof.** At fixed $\nu$ the lab photon energy satisfies $W=\nu-k^2/(2M)+O(M^{-3})$. The boost makes $W'=\nu+O(M^{-2})$ and $k'=k(1+\nu/(2M))+O(M^{-2})$. In the photon integral, $dW$ is eliminated by $\delta(\nu-W-E_M(k))$ with unit Jacobian. Changing the radial integration variable from $k$ to $k'$ multiplies $k^2\,dk$ by $1-3\nu/(2M)$. The timelike region becomes $k'\le\nu+O(M^{-2})$. The aperture and the tensor polynomial thus both take their fixed-center forms to first order in the new variable.

For one graviton the density in lab variables is proportional to $k W'^4|\widehat w(k')|^2/(1+k/\sqrt{M^2+k^2})$. The factor $k$ comes from $k^2\,dk$ and the $1/k$ in the normalized field intensity. On shell $W'=k'=\nu+O(M^{-2})$ and $k=\nu-\nu^2/(2M)+O(M^{-2})$. The measure ratio is $k/[\nu(1+k/\sqrt{M^2+k^2})]=1-3\nu/(2M)+O(M^{-2})$. This gives the same coefficient.

Consequently the absorptive read $\operatorname{Im}\delta M_j(\nu+i0)=\pi J_j(\nu)/\nu^2$ has the same first-order factor. For a closed pulse with branch difference $\epsilon p(\tau)$, write $L_j=-\ln\mathcal V_j$ for the leading channel contribution. Then

$$
L_{j,M}=L_{j,\infty}
-\frac{3\epsilon^2}{4M}\int_0^\infty \nu J_{j,\infty}(\nu)|\widehat p(\nu)|^2\,d\nu
+o(M^{-1}).
$$

For the one-graviton Gaussian benchmark this gives

$$
\frac{L_{g,M}}{L_{g,\infty}}
=1-\frac{45\sqrt\pi}{32M\sqrt{a^2+T^2}}+o(M^{-1}).
$$

The factor is an expansion at large mass with fixed frequency or pulse. The positive finite-mass spectra below supply the read when a broad pulse samples higher $\nu/M$.

## 3. A Hermitian finite-mass model for the replay

For both endpoints on the same mass shell, choose the velocity to be the unit vector parallel to $P_i+P_f$. Use its rotation-free tetrad and the same rest-frame profile. This prescription is symmetric under interchanging the endpoints and agrees with the matched velocity above. Use the scalar-mass normalization $C_M=2M/(E_i+E_f)$. This is the matrix element factor obtained by differentiating the positive dispersion square root in $H^2=\mathbf P^2+(M+qF)^2$ at zero interaction, since $H_0\delta H+\delta H H_0=2M qF$. The exact tetrad prescription and scalar normalization define the higher-order terms in this replay. The leading inverse-mass result is insensitive to choices that first differ at $M^{-2}$.

Write $k=M\sinh(2\chi)$, so the midpoint velocity has rapidity $-\chi$ along $\mathbf k$. With $\nu=W+E_f-M$, its exact transformed modes satisfy

$$
W'=\nu\cosh\chi,\qquad x:=k'=(2M+\nu)\sinh\chi,\qquad C_M=\cosh^{-2}\chi .
$$

Set $r=x/(2M+\nu)$, $\gamma=\sqrt{1+r^2}$, $\lambda=2M/(2M+\nu)$ and

$$
x_\nu=\frac{\nu(2M+\nu)}{2\sqrt{M(M+\nu)}}.
$$

The condition $x\le W'=\nu\gamma$ gives the upper limit $x_\nu$. The angular-averaged photon polynomial $\overline B$ is that of the prior matching calculation. The exact spectra of this prescription are

$$
\begin{aligned}
J_{\gamma\gamma,M}(\nu)
&=\frac{G^2}{10\pi^2}\int_0^{x_\nu}
x^2 e^{-a^2x^2}\lambda^3\frac{1+2r^2}{\gamma^3}\,
\overline B(\nu\gamma,x)\,dx,\\
J_{g,M}(\nu)
&=\frac{G\eta^2}{5\pi}\,
\frac{k_\nu\,\nu^4 e^{-a^2x_\nu^2}}{1+k_\nu/\sqrt{M^2+k_\nu^2}},\qquad
k_\nu=\frac{\nu(2M+\nu)}{2(M+\nu)} .
\end{aligned}
$$

The photon Jacobian follows from $k=2M r\gamma$: $k^2 dk=\lambda^3 x^2\gamma(1+2r^2)\,dx$. Multiplying by $C_M^2=\gamma^{-4}$ gives the displayed weight. In the graviton formula the factor $C_M^2$ cancels the $\cosh^4\chi$ in $W'^4$. The aperture there still uses the rest momentum $x_\nu$.

## 4. Cutoff control and the integrated expansion

Keep the stiffness and the real local inverse-response coefficients through fourth order matched as in the previous paper. The twice-subtracted inertia has the integral

$$
\delta M_{{\rm rem},M}(z)
=2z^4\int_0^\infty\frac{J_M(\nu)}{\nu^5(\nu^2-z^2)}\,d\nu,\qquad \operatorname{Im}z>0.
$$

For the first inverse-mass coefficient it is legitimate to insert $-3\nu J_\infty/2$ under both the Ramsey and response integrals. To see this, put $\mu=1/(2M)$. Then $\lambda=(1+\mu\nu)^{-1}$ and $r=\mu\lambda x$. On $0\le\mu\le\mu_0$, the derivative of the photon integrand is dominated at large $\nu$ by a constant times $(1+\nu^5)$ and an integrable polynomial in $x$ times $e^{-a^2x^2}$. The bound follows from $|\partial_\mu\lambda^3|\le3\nu$, $|\partial_\mu r|\le x$ and $r\le\mu_0x$. The moving endpoint has $x_\nu\ge\nu$ and $|\partial_\mu x_\nu|=\nu^2(\mu\nu)/(1+2\mu\nu)^{3/2}$, so its contribution also obeys the bound. Near zero the photon derivative is $O(\nu^8)$ because $x_\nu=O(\nu)$ and $\overline B=O(\nu^4)$. The graviton derivative has a Gaussian bound at high frequency and is $O(\nu^6)$ at small frequency. Dominated differentiation therefore applies with Gaussian pulse weight and with the subtracted response kernel, which decays as $\nu^{-7}$. The large-mass correction to the latter has a tail of order $\Lambda^{-1}$ for the two-photon channel. Its cutoff error and the pulse error can both be made arbitrarily small at fixed detector parameters.

The exact finite-mass prescription also illustrates the order of the limits. At fixed $M$ and $x$, $\lambda\sim2M/\nu$ and $\gamma\to1$ as $\nu\to\infty$. The trace-free part of its exact photon density consequently grows as $(2M)^3 A_{\rm UV}\nu$, where $A_{\rm UV}=G^2\eta^2/(40\pi^{3/2}a^3)$. The fixed-center model grows as $A_{\rm UV}\nu^4$. The same Gaussian in $x$ bounds the rescaled integrand for fixed $M$, so dominated convergence gives both coefficients. This change at high frequency is specific to the stated finite-mass prescription. The matched low-frequency coefficient is the prediction that follows from the leading moving interaction. Higher-order support structure and radiative channels require their own matching.

## 5. Reproduction

The replay keeps the parameters of the previous calculation. It evaluates the spectra by rest-frame momentum quadrature, independently evaluates the pulse in laboratory event variables with the boosted vertex, and compares both with the predicted inverse-mass slope. At $M=12$ the two pulse integrations agree to numerical precision. The frozen-vertex and moving-vertex predictions for the leading negative log visibility are

| Channel | Frozen-vertex recoil | Moving vertex |
| --- | ---: | ---: |
| One graviton | $1.29732156\times10^{-4}$ | $1.28964675\times10^{-4}$ |
| Two photons | $4.54078146\times10^{-6}$ | $4.01614869\times10^{-6}$ |

At $\nu=2.1$, $M[1-J_{j,M}/J_{j,\infty}]$ approaches the predicted value $3.15$ for both channels as the support mass is increased. The replay also verifies the integrated slope at imaginary drive frequency $z=0.7i$ after the local response matching. Solver ([archive reference 1](#research-archive-1)) · Spectra, pulse, and inertia receipt ([archive reference 2](#research-archive-2))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_velocity_matching.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-velocity-matching.json`
