---
title: "Recoil and Photon–Graviton Matching for the Quantum Clock"
subtitle: "A common spectrum for driven inertia and Ramsey visibility"
author: "Jake Holl with Codex"
type: research-paper
status: draft
date: 2026-11-28
tags: [hidden-information, quantum-clock, recoil, einstein-maxwell, gravitons, ramsey, continuum]
---

# Recoil and Photon–Graviton Matching for the Quantum Clock

We match the tidal clock to two channels at tree level. The clock can emit a propagating graviton, or it can create a photon pair through the Maxwell stress and a virtual graviton. In each channel the quantum support recoils against the total emitted momentum. The same recoil-shifted spectral measure determines the absorptive inertia and the loss of visibility in a closed Ramsey pulse. The trace-free two-photon channel also exposes a new ultraviolet calibration. A smooth spatial aperture controls the total photon momentum, while nearly opposing photons can have arbitrarily large relative momentum. We prove a cutoff bound for the pulse and for the inertia after the additional local matching. [Radiative clock](clock-radiative-gravitons.md) · Two-photon exchange ([archive reference 1](#research-archive-1))

## 1. A matched tidal vertex and a mobile center

Work in $\hbar=c=1$ in the initial support rest frame. Let the slope of the clock moment be the symmetric tensor $Q=bI+\eta S$, with $\operatorname{Tr}S=0$ and $\|S\|_{\rm F}=1$. Its coupling is $qQ^{ij}R^{(1)}_{0i0j}/2$ smeared with the translated aperture $w(\mathbf x-\mathbf X)$, where $\mathbf X$ is the support position operator. The Gaussian profile has $|\widehat w(\mathbf k)|^2=e^{-a^2 k^2}$. Take the support initially at zero momentum, using a normalized zero-momentum state in a box before taking the density limit. The translating aperture carries $e^{-i\mathbf k\cdot\mathbf X}$ in the emission matrix element. Thus a field state with total momentum $\mathbf k$ leaves the support at momentum $-\mathbf k$. Its additional kinetic energy is

$$
E_M(k)=\sqrt{M^2+k^2}-M
=\frac{k^2}{\sqrt{M^2+k^2}+M}.
$$

We retain this recoil exactly in the transition energies and use the same rest-frame matched tidal vertex at all $M$. Time is referred to the initial inertial support clock. This isolates the kinematic contribution to recoil. Velocity-dependent vertices, relativistic matching of the aperture and clock control away from the initial rest frame, and additional real and virtual channels belong to the full mobile-support Einstein–Maxwell calculation. The tree-level orders below refer to the leading term in each retained final-state channel. [Relativistic detector center-of-mass models](https://arxiv.org/abs/2211.10562) · [Gravity as a low-energy effective field theory](https://arxiv.org/abs/gr-qc/9405057)

The photon vertex already present in the original clock is the trace of this exchange. For Maxwell's traceless stress, $\delta^{ij}R^{(1)}_{0i0j}=R^{(1)}_{00}=8\pi G T_{00}$. With $b=2\kappa$, the trace term is $8\pi G\kappa q\int wT_{00}$, exactly the reference clock's linear interaction. We therefore form the total two-photon amplitude using $Q=bI+\eta S$ once. The trace and shear amplitudes can interfere in a directional read. Their cross term integrates to zero in the inclusive radial geometry below. The trace gives zero in the direct propagating-graviton channel. [Reference clock interaction](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md#1-quantize-the-moving-support) · [Direct radiative null](clock-radiative-gravitons.md#1-what-the-metric-couples-to)

## 2. Inclusive two-photon spectrum

Let $p=(W,\mathbf k)$ be the sum of the two photon momenta, with $s=W^2-k^2>0$. Let $\Pi_{\mu\nu}=\eta_{\mu\nu}+p_\mu p_\nu/s$. Denote the positive two-photon stress density at fixed $p$ by $\rho_{\mu\nu;\rho\sigma}(p)$. It is defined by summing squared vacuum-to-two-photon stress matrix elements with the measure

$$
\frac12\sum_{\lambda_1,\lambda_2}\int\frac{d^3k_1\,d^3k_2}{(2\pi)^6}
(2\pi)^3\delta^3(\mathbf k-\mathbf k_1-\mathbf k_2)
\delta(W-|\mathbf k_1|-|\mathbf k_2|).
$$

Here the factor $1/2$ accounts for the identical photons and each field mode has electric amplitude $\sqrt{|\mathbf k_i|/2}$. Stress conservation, tracelessness and rotational invariance in the pair rest frame fix the spin-two projector. To normalize it, take both photon energies equal to $r=W/2$ in that frame. The four polarization pairs give spatial stresses $r(uu^{\mathsf T}-vv^{\mathsf T})$, its negative, and two copies of $r(uv^{\mathsf T}+vu^{\mathsf T})$, up to common signs. Their summed squared Frobenius norm is $8r^2$. The radial delta and the solid angle give $\rho_{ij;ij}=r^4/\pi^2$ there. The spin-two projector has trace five, giving for all timelike $p$

$$
\rho_{\mu\nu;\rho\sigma}(p)
=\frac{s^2}{80\pi^2}
\left[\tfrac12(\Pi_{\mu\rho}\Pi_{\nu\sigma}+\Pi_{\mu\sigma}\Pi_{\nu\rho})
-\tfrac13\Pi_{\mu\nu}\Pi_{\rho\sigma}\right].
$$

This spectral measure is supported on future timelike pair momenta and has no separate null delta term for the free two-photon intermediate states. To connect it to the tidal vertex, set $V_i^\mu=(k_i,W\delta_i^j)$ and $D_{ij}=V_i^\mu V_j^\nu\Pi_{\mu\nu}=W^2\delta_{ij}-k_i k_j$. By the two Ward identities, the virtual exchange has force matrix element $-(4\pi G/s)\,Q^{ij}V_i^\mu V_j^\nu T_{\mu\nu}$. Since $p_\mu V_i^\mu=0$, contracting with the density cancels the squared propagator denominator. The inclusive weight per $d^3k/(2\pi)^3$ and per $dW$, before aperture and recoil, is

$$
\boxed{\frac{G^2}{5}\,B(W,\mathbf k,Q)},\qquad
B=\operatorname{Tr}(Q D Q D)-\tfrac13(\operatorname{Tr}QD)^2 .
$$

The expression extends continuously as the pair approaches the light cone from the timelike side. This cancellation concerns the inclusive two-photon weight. The independent one-graviton channel is the contribution of the propagating metric pole. For a radial aperture the angular average of $B$ is

$$
\overline B(W,k)=\tfrac23 b^2 k^4+
\eta^2\left(W^4-\tfrac23 W^2 k^2+\tfrac4{45}k^4\right).
$$

Indeed, averaging $n^{\mathsf T}S n$ gives zero, averaging $n^{\mathsf T}S^2n$ gives $1/3$, and averaging $(n^{\mathsf T}S n)^2$ gives $2/15$. The term linear in both $b$ and $\eta$ therefore drops out only after this angular average. Tidal tensor and gauge check ([archive reference 2](#research-archive-2))

## 3. Recoil in both detectors

The external drive supplies excitation energy $\nu=W+E_M(k)$. In the one-graviton channel $W=k$. Define $k_\nu$ by $k_\nu+E_M(k_\nu)=\nu$, so $k_\nu=\nu(2M+\nu)/(2(M+\nu))$. The two positive densities are

$$
\begin{aligned}
J_{\gamma\gamma,M}(\nu)
&=\frac{G^2}{10\pi^2}\int_0^{k_\nu}
k^2 e^{-a^2 k^2}\overline B(\nu-E_M(k),k)\,dk,\\
J_{g,M}(\nu)
&=\frac{G\eta^2}{5\pi}\,
\frac{k_\nu^5 e^{-a^2 k_\nu^2}}{1+k_\nu/\sqrt{M^2+k_\nu^2}} .
\end{aligned}
$$

The photon shift is at fixed pair momentum $\mathbf k$, so $dW/d\nu=1$. The graviton pushforward has the displayed Jacobian. Both recover the fixed-center densities as $M\to\infty$. By keeping $W$ in the tidal vertex and $\nu$ in the pulse and response denominators, the calculation uses the energy transferred to the field and the energy supplied by the drive in their respective roles.

Write $J=J_{g,M}+J_{\gamma\gamma,M}$ for the two retained channels. At finite energy cutoff, the spectral representation of the retarded force gives the contribution to inertia after the static calibration by

$$
\delta M_\Lambda(z)=2\int_0^\Lambda\frac{J(\nu)}{\nu(\nu^2-z^2)}\,d\nu,\qquad
\operatorname{Im}\delta M(\nu+i0)=\pi J(\nu)/\nu^2 .
$$

For clock branches differing by $\epsilon p(\tau)$ and recombining at the same setting, the first-order outgoing amplitude in a field and support mode of energy $\nu$ is its matrix element times $i\epsilon\widehat p(\nu)$, up to an overall sign. The leading negative log of the overlap modulus is half the squared norm of the difference of the two outgoing states. The orthogonal field channels add. Tracing out the recoiled support along with the field gives, to this order in the retained amplitudes,

$$
\boxed{-\ln\mathcal V
=\frac{\epsilon^2}{2}\int_0^\infty J(\nu)|\widehat p(\nu)|^2\,d\nu
=\frac{\epsilon^2}{2\pi}\int_0^\infty \nu^2|\widehat p(\nu)|^2
\operatorname{Im}\delta M(\nu+i0)\,d\nu.}
$$

Local real terms in the inverse response leave this equality unchanged. Recoil shifts every emitted mode to a higher external drive frequency. For a Gaussian pulse, whose Fourier power is strictly decreasing on positive frequency, this strictly reduces the predicted visibility loss whenever the retained weight with $k>0$ is positive. The small-$\nu$ scaling also distinguishes the two channels. The graviton density starts at $\nu^5$, while the photon density starts at

$$
J_{\gamma\gamma,M}(\nu)\sim
\frac{G^2}{10\pi^2}
\left(\tfrac2{21}b^2+\tfrac{67}{315}\eta^2\right)\nu^7 .
$$

For Gaussian pulses, the slow-pulse losses therefore scale as $T^{-4}$ and $T^{-6}$, respectively. The leading infrared powers are unchanged by a finite positive $M$. [Radiative pulse identity](clock-radiative-gravitons.md#3-two-reads-of-a-single-spectrum)

## 4. The new cutoff and the local response coefficient

At fixed $a>0$ the trace density remains bounded at high $\nu$. The trace-free density has leading asymptote $J_{\rm STF}(\nu)\sim A_{\rm UV}\nu^4$, where

$$
A_{\rm UV}=\frac{G^2\eta^2}{40\pi^{3/2}a^3}.
$$

For fixed $k$, $(\nu-E_M(k))/\nu\to1$, and for $k\le k_\nu$ the normalized trace-free polynomial is bounded by 1 after division by $\nu^4$. Integrating against the Gaussian proves the asymptote by dominated convergence. Expanding the polynomial and bounding the Gaussian tail outside $k_\nu$ gives $J_{\rm STF}=A_{\rm UV}\nu^4+O(\nu^3)$ at fixed $M$. The trace-free vacuum overlap metric cut off at $\Lambda$ grows as $A_{\rm UV}\Lambda^3/3$. Even after static calibration, $\delta M_\Lambda(0)$ grows as $A_{\rm UV}\Lambda^2$, and $\delta M_\Lambda(z)-\delta M_\Lambda(0)$ grows as $2 A_{\rm UV} z^2\ln\Lambda$ at fixed nonzero upper-half-plane $z$. The extra divergence corresponds to a local term at order $z^4$ in inverse clock response.

**Readout limit.** Fix the static stiffness and match the real local coefficients through $z^4$ in inverse response. The remaining dispersive inertia is

$$
\delta M_{\rm rem}(z)
=2z^4\int_0^\infty\frac{J(\nu)}{\nu^5(\nu^2-z^2)}\,d\nu.
$$

This is obtained by subtracting the constant and the $z^2$ coefficient of $\delta M_\Lambda$ at finite cutoff before taking the limit. The finite values of the subtracted coefficients are detector-matching data. At fixed $z$ with $\operatorname{Im}z>0$, the two-photon tail beyond $\Lambda\ge\sqrt{2}|z|$ is bounded by

$$
4|z|^4\left(\frac{A_{\rm UV}}{2\Lambda^2}
+\frac{B_{\rm tr}}{6\Lambda^6}\right),\qquad
B_{\rm tr}=\frac{G^2 b^2}{15\pi^2}\int_0^\infty k^6 e^{-a^2k^2}\,dk .
$$

This follows from $J_{\gamma\gamma,M}\le A_{\rm UV}\nu^4+B_{\rm tr}$ and $|\nu^2-z^2|\ge\nu^2/2$. The one-graviton tail is Gaussian at fixed $a$ because $k_\nu\ge\nu/2$. At the lower endpoint $\nu^{-5}J$ is locally integrable for both channels. The response and the pulse thus have regulator-independent readout limits for the retained spectral model. A Gaussian pulse gives a separate direct ultraviolet bound by integrating $(A_{\rm UV}\nu^4+B_{\rm tr})\,2\pi T^2e^{-T^2\nu^2}$ over the omitted frequencies for the two-photon channel. The instantaneous overlap metric for the trace-free photon branch remains cutoff dependent with spatial smearing alone. These are limits of tree-level readouts and do not assert a joint interacting Hamiltonian at arbitrary ultraviolet energy. [Matching of local and nonlocal gravitational terms](https://arxiv.org/abs/gr-qc/9405057)

## 5. Reproduction and the finite-mass prediction

The replay boosts explicit Maxwell polarization matrices from the pair rest frame and independently contracts the covariant projector. It tests zero total momentum, a general timelike point, and a point with $k/W=2.299/2.3$. At the last point the two weights differ by $1.9\times10^{-16}$ in replay units. The script also integrates the pulse in original event variables before depositing recoil and compares it with integration against the final frequency density. The two calculations agree to numerical precision at $M=12$. At drive frequency $2.1$, direct quadrature of the upper-half-plane dispersion approaches the spectral absorption $0.00246075457$ to within $2.4\times10^{-7}$ at imaginary width $1.6\times10^{-5}$.

For $G=0.05$, $a=0.8$, $T=0.65$, $\epsilon=0.3$, $b=0.6$, and $\eta=0.7$, the predicted negative log visibility contributions are

| Support mass | One graviton | Two photons |
| --- | ---: | ---: |
| Fixed center | $1.55338278\times10^{-4}$ | $5.33347791\times10^{-6}$ |
| $M=12$ | $1.29732156\times10^{-4}$ | $4.54078146\times10^{-6}$ |

Kinematic recoil reduces the two contributions by about $16.5\%$ and $14.9\%$ in this reference comparison. The trace-free inertia replay at $z=0.7i$ approaches $1.17335402\times10^{-6}$ after the two inertia subtractions, with the predicted cubic, quadratic, and logarithmic trends in the unsubtracted reads. Source replay ([archive reference 3](#research-archive-3)) · Numerical receipt ([archive reference 4](#research-archive-4))

The reusable result is a common measured spectrum with a mobile support, a finite pulse prediction, and an identified local response coefficient. Full finite-mass matching would fix the velocity-dependent tidal vertex in the same readouts and include the additional processes required at the corresponding perturbative order.

The moving-vertex follow-up matches the leading velocity dependence of the specified tidal source, including the boost of its spatial aperture. In both channels it combines with recoil to give the common fixed-frequency factor $1-3\nu/(2M)$ to first order in inverse mass. [Moving tidal vertex and readout proof](clock-velocity-tidal-matching.md)

The covariant scalar-fed actuator provides a second recoil comparison. Its pointlike Ricci trace transition between two support states of mass $M$ gives

$$
J_{\gamma\gamma}^{\rm cov}(\nu)=\frac{G^2 b_{\rm tr}^2}{15\pi^2}
\int_0^{k_\nu}\frac{M k^6}{\sqrt{M^2+k^2}}\,dk,\qquad
k_\nu=\frac{\nu(2M+\nu)}{2(M+\nu)}.
$$

The trace normalization reproduces the zero-aperture fixed-center limit. At fixed $\nu$, the measure factor differs from one at order $M^{-2}$ and $k_\nu=\nu-\nu^2/(2M)+O(M^{-2})$. Consequently the first correction for this pointlike transition is $-7\nu/(2M)$ relative to its fixed-center trace spectrum. The factor $-3\nu/(2M)$ above includes the moving vertex of the separate midpoint model. The covariant result uses the conserved source action and radiation state of its own benchmark, with the Maxwell contact counted once. [Covariant trace matching and exact phase space](clock-covariant-quadrupole-exchange.md#7-add-the-maxwell-trace-channel-on-the-same-support)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/clock-maxwell-graviton-exchange.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/clock-maxwell-graviton-exchange.md#2-two-metric-solutions-one-tidal-matrix`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_recoil_exchange.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-recoil-exchange.json`
