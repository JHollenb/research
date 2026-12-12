---
title: "A Chronological Maxwell Gradiometer and Its Vacuum Clock"
subtitle: "The logarithmic contact phase and a signed continuum response"
author: "Jake Holl with Codex"
type: research-paper
status: draft
date: 2026-11-27
tags: [hidden-information, einstein-maxwell, gradiometry, quantum-detectors, time-ordering, continuum]
---

# A Chronological Maxwell Gradiometer and Its Vacuum Clock

*A companion to [The Golden Bridge, Base 109, and a Continuum Gradiometer](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md).*

## Abstract

We replace the completed-stress pointer with chronological evolution. A differential isotropic mass moment couples a clock to the electric tidal trace. In the leading Einstein–Maxwell test-detector calibration this selects local energy density. The corresponding conditional lapse gives an explicit time-dependent field Hamiltonian. At second order in the coupling, time ordering adds a vacuum clock phase that diverges logarithmically as the Maxwell mode cutoff is removed. We derive its coefficient and verify the scaling with a single-harmonic aperture. A matched vacuum phase calibration removes the common scalar term and gives a joint field-pointer expansion through second order on the finite-particle finite-mode core. The dephasing still contains the convergent vacuum fluctuations. The two referenced standing waves have different residual chronological phases. Their difference, in the specified dimensionless units, is approximately $-0.00376146$ at second order. Reversing the time order reverses this coefficient.

## 1. From a tidal clock to chronological evolution

Use Fermi coordinates about a freely falling clock, with central proper time $\tau$ and signature $(-+++)$. The time-time metric component begins as $g_{00}=-(1+R_{\hat0 i\hat0 j}X^iX^j+\cdots)$. Expanding the proper-time action of a small nonrelativistic probe gives the tidal energy

$$
H_{\rm tid}(\tau)=\tfrac{c^2}{2}R_{\hat0 i\hat0 j}I^{ij}(\tau),\qquad
I^{ij}=\int X^iX^j\,dm .
$$

Consider a clock with two internal branches whose differential mass moment is isotropic, $\Delta I^{ij}=\Delta I\,\delta^{ij}/3$. For example, two tagged spherical internal configurations can have the same mass and different mean-square radii. In the projected clock model the common rest and support phase is calibrated, and the differential tidal energy is $c^2\Delta I R_{\hat0\hat0}/6$. Small subprobes allow this coupling to be averaged with the aperture $w$ from the continuum gradiometer. Take the normalized differential moment profile to be $w(x)\chi(\tau)$, with $\chi$ the clock weight from its three-volume response and added Gaussian average. This prescribes the two branches' internal motion and clock weighting. [Fermi normal coordinates](https://doi.org/10.1063/1.1724316) · [Proper-volume calibration](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#4-a-finite-proper-volume-detector)

At leading gravitational order the Maxwell source is trace-free, so $R_{\hat0\hat0}=(8\pi G/c^4)T_{\hat0\hat0}$. The resulting differential energy is proportional to $\chi(\tau)\int w(x)T_{\hat0\hat0}(\tau,x)d^3x$. Use the same density, time and aperture units as in [the quantum Maxwell calculation](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#7-the-quantum-maxwell-stress-and-its-pointer). Absorb the calibrated moment and $4\pi G/(3\hbar c^2)$ into the dimensionless Ramsey gain $g$ after converting the density and time units. For retained modes $\omega\le K$ the active clock branch then has interaction-picture propagator

$$
S_K(g)=\mathcal T\exp\!\left[-ig\int\chi(t)\mathsf T_{w,K}(t)\,dt\right],
\qquad
\mathsf T_{w,K}(t)=\int w(x):T_{00,K}(x,t):\,d^3x. \tag{1}
$$

There is an equivalent prescribed-lapse realization of this effective field Hamiltonian. With a flat spatial metric and zero shift, the classical Maxwell Hamiltonian is the energy density integrated against the lapse. Choosing the lapse perturbation proportional to $g\chi(t)w(x)$ gives (1) in the free-field interaction picture after vacuum normal ordering. This branch acts back on the retained Maxwell modes, so its output is a propagator on the joint field and pointer. The lapse and probe moment are prescribed. The gravitational derivation is at leading tidal order, and the calculation below is second order in that stipulated coupling. It does not supply the other second-order terms that would follow from solving the detector support, the clock and the metric together.

## 2. What the ordered clock measures

Let $\chi_\alpha^{\rm ord}(g)=\langle\alpha|S_K(g)|\alpha\rangle$ be the qubit coherence factor, with phase convention $\langle X\rangle+i\langle Y\rangle=\chi_\alpha^{\rm ord}$. At fixed $K$, the logarithm expanded about zero coupling is

$$
\log \chi_\alpha^{\rm ord}(g)
=-ig\mu_\alpha
-g^2\int_{t>s}\chi(t)\chi(s)\,C_{\alpha,K}(t,s)\,dt\,ds+O_K(g^3), \tag{2}
$$

where $C_{\alpha,K}(t,s)$ is the connected expectation of $\mathsf T_{w,K}(t)\mathsf T_{w,K}(s)$. Its real part is symmetric under exchanging $t,s$. The real coefficient in (2) is therefore $-\operatorname{Var}_\alpha(\mathsf T_K)/2$, with $\mathsf T_K=\int\chi\,\mathsf T_{w,K}$. This is the same convergent fluctuation as in the completed-observable pointer. Time ordering supplies the imaginary coefficient.

Using the mode conventions of the companion, let $M^0,B^0$ be the spatially smeared blocks with the time filter removed. In the interaction picture $M_{ij}(t)=M^0_{ij}e^{i(\omega_i-\omega_j)t}$ and $B_{ij}(t)=B^0_{ij}e^{i(\omega_i+\omega_j)t}$. On displacing the coherent state, the vacuum two-particle sector gives $C_{0,K}=\frac12\sum |B^0_{ij}|^2e^{-i(\omega_i+\omega_j)(t-s)}$. The additional one-particle sector gives $d(t)^\dagger d(s)$, with $d(t)=M(t)\alpha+B(t)\bar\alpha$.

For the centered, even clock weight put

$$
R_j(u)=\int\chi(v+u/2)\chi(v-u/2)\cos(jv)\,dv,\qquad
D_j(\Omega)=\int_0^\infty R_j(u)\sin(\Omega u)\,du .
$$

Every occupied pump mode has frequency one. Thus $d_i(t)=b_i e^{i(\omega_i-1)t}+c_i e^{i(\omega_i+1)t}$, with $b=M^0\alpha$, $c=B^0\bar\alpha$. The scalar multiplying $ig^2$ in (2) splits into

$$
\begin{aligned}
\Phi_{0,K}&=\tfrac12\sum |B^0_{ij}|^2 D_0(\omega_i+\omega_j),\\
\Phi_{\alpha,K}&=\sum_i\left[
|b_i|^2 D_0(\omega_i-1)+|c_i|^2D_0(\omega_i+1)
+2\operatorname{Re}(\bar b_i c_i)D_2(\omega_i)\right].
\end{aligned} \tag{3}
$$

The $D_2$ term retains interference between the sum and difference frequency contributions. Reversing the order interchanges the two arguments of $C_{\alpha,K}$ and conjugates it, so both $\Phi$ coefficients change sign while the damping and mean stay fixed through second order. Photon-number parity still commutes with the complete quadratic evolution. The unreferenced opposite coherent preparations therefore remain indistinguishable to this pointer at every retained cutoff and strength.

## 3. The vacuum logarithm and its subtraction

The positive-delay kernel has $D_0(\Omega)=R_0(0)/\Omega+O(\Omega^{-3})$ by integration by parts. This inverse-frequency tail comes from the boundary at coincident times. In the completed observable the vacuum variance instead uses the squared full Fourier transform $|\widehat\chi(\Omega)|^2$, which decays rapidly.

**Proposition.** On the spatial torus of volume $V=(2\pi)^3$ and for the smooth spatial aperture,

$$
\Phi_{0,K}=C_w\ln K+C_0+O(K^{-1}),\qquad
C_w=\frac{\pi R_0(0)}{15V^2}\sum_{\ell\in\mathbb Z^3}
|\ell|^4|\widehat w(\ell)|^2. \tag{4}
$$

*Proof.* Sum both polarizations as in the companion. A pair with $n+m=\ell$, $r=|n|$ and $s=|m|$ contributes

$$
\frac{rs(1+\hat n\cdot\hat m)^2}{4V^2}
|\widehat w(\ell)|^2D_0(r+s).
$$

At large $r$ and fixed $\ell$, let $\ell_\perp$ be the component of $\ell$ perpendicular to $\hat n$. Expanding $1+\hat n\cdot\hat m$ gives $|\ell_\perp|^2/(2r^2)+O_\ell(r^{-3})$. The summand has leading term $R_0(0)|\ell_\perp|^4|\widehat w(\ell)|^2/(32V^2r^3)$. Its angular integral is $32\pi|\ell|^4/15$ before multiplication by the other factors. Summing $r^{-3}$ over a three-dimensional lattice gives the logarithm. The cell-to-integral error and the local expansion error have tails of order $K^{-1}$, since their summands are controlled by $r^{-4}$. The second cutoff $s\le K$ changes only a shell of width at most $|\ell|$ at the upper edge and contributes another $O_\ell(K^{-1})$. The constants are polynomial in $|\ell|$ and are summable against the spatial Gaussian. This gives (4).

By Parseval the coefficient is proportional to $\int\chi(t)^2dt\int|\Delta w|^2d^3x$. A uniform aperture has no such term. In that case the only spatial pair sector has $m=-n$, where the Maxwell polarization factor vanishes exactly. The contact phase in (4) is independent of the prepared coherent wave. Vacuum normal ordering of a single stress insertion leaves this chronological contact term. This is a specific instance of the local terms that occur in renormalizing time-ordered products. [Time-ordered products in curved spacetime](https://arxiv.org/abs/gr-qc/0111108)

Calibrate the relative clock phase against the matched vacuum branch. At a finite cutoff, an equivalent counterphase through second order is $e^{-ig^2\Phi_{0,K}}$ on the active qubit branch. This is a unitary phase correction and leaves the pointer visibility unchanged. The resulting output has the finite continuum coefficients

$$
\log \chi_\alpha^{\rm cal}(g)
=-ig\mu_\alpha-\tfrac12g^2\operatorname{Var}_\alpha(\mathsf T)
+ig^2\Phi_\alpha+\text{terms of order three and higher}. \tag{5}
$$

Equation (5) is a coefficient-wise cutoff limit. For the coherent contribution, $|D_0|,|D_2|\le1/2$ because $\chi$ is nonnegative and normalized. Each pump mode has unit frequency, so the omitted term at $\omega_n>K$ is bounded in absolute value by

$$
\frac{8\bar n}{V^2}\sum_{\omega_n>K}\omega_n e^{-\beta^2(\omega_n-1)^2},
$$

where $\bar n=16$ in the two standing-wave preparations. This bound uses two polarizations and the two amplitudes of magnitude $\sqrt{\bar n/2}$. The shell envelope used in the companion gives an explicit tail. The clock correction removes the vacuum phase and preserves both the vacuum and coherent parts of the stress variance.

### 3.1 The joint gate through second order

The same subtraction works on the field operator, not just its expectation on a coherent input. At finite $K$ the second Magnus coefficient is

$$
\mathcal M_{2,K}=-\tfrac12\int_{t>s}\chi(t)\chi(s)
[\mathsf T_{w,K}(t),\mathsf T_{w,K}(s)]\,dt\,ds .
$$

The commutator of two quadratic polynomials is quadratic plus a scalar. The scalar is precisely $i\Phi_{0,K}$. The remaining one-body coefficients are convolutions of spatial Gaussians in momentum differences, multiplied by polynomial frequency weights. Every fixed incoming column has a summable tail. In the pair block, translating both times by their common average contributes $e^{i(\omega_i+\omega_j)v}$. Its integrated kernel carries the Gaussian $e^{-\sigma^2(\omega_i+\omega_j)^2/4}$ from the clock. To see this, write $\chi=h_\delta*G_\sigma$ and perform the Gaussian $v$ integral before the positive-delay integral. This factor bounds the latter by the integral of $G_{\sqrt2\sigma}$ against the two normalized $h_\delta$ weights. It absorbs the polynomial weights of the pair block and gives a summable squared norm. The normal-ordered commutator coefficients thus act convergently on finite-mode finite-particle vectors.

The remaining coefficient of the joint gate is $-\mathsf T_K^2/2$. The first action of $\mathsf T_K$ on such a vector converges in the free-energy graph norms, since its outgoing coefficients have either Gaussian column tails or a smeared pair tail. The energy bounds in [the completed-stress result](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#73-a-quantum-detector-channel-with-a-cutoff-limit) then give convergence of the second action. It follows that the zero, first, and second coefficients of the vacuum-calibrated joint field–pointer gate have a strong limit on this core. The finite-time numerical runs below check the perturbative prediction. A uniform bound on every higher-order term would be needed to conclude a fixed-nonzero-gain chronological continuum unitary.

## 4. Matched replays and ordering controls

The chronological replay ([archive reference 1](#research-archive-1)) keeps the geometry, clock switch and amplitudes from the previous pointer calculation. It checks the time integrals on two grids, sums the vacuum pair phase, projects the two coherent preparations without choosing a transverse polarization basis in the large-cutoff arm, and runs the actual time-dependent quadratic gate at finite gain. All results are in the receipt ([archive reference 2](#research-archive-2)).

For the working smoothed-cube aperture, (4) gives $C_w=0.0282145945$. The direct bare vacuum coefficients at cutoffs 4, 8, and 12 are $0.00321640$, $0.01509195$, and $0.02707121$. To isolate the asymptote inexpensively, take a positive aperture with only the nonzero Fourier coefficients $\widehat w(\pm2\hat x)=1/4$ in addition to its normalized constant term. The log slope in this control is $3.22235428\times10^{-6}$. The measured octave slopes are $3.27488629\times10^{-6}$ from 16 to 32, $3.24793722\times10^{-6}$ from 32 to 64, and $3.23378525\times10^{-6}$ from 64 to 128. The last is within $0.36\%$ of (4).

For the working aperture, after the vacuum clock correction the two coherent coefficients approach

$$
\Phi_+\simeq0.00285671,\qquad \Phi_-\simeq0.00661818,\qquad
\Phi_+-\Phi_-\simeq-0.00376146 .
$$

The analytic omitted phase at $K=56$ is below $6.60\times10^{-16}$ per preparation, independently of clock quadrature and interpolation error. The two clock grids changed the coherent coefficients by at most $3.59\times10^{-12}$ over the cutoff sweep. The same coefficients from explicitly polarized modes and projected transverse vectors agree at overlapping cutoffs. The completed-stress gate has a real second coefficient in its log pointer, so this phase diagnoses the chronological interaction.

The direct chronological integration uses the Bargmann evolution from the companion with $M(t),B(t),d(t),\mu(t)$ and the switching weight. At $K=2$ and gains $0.2,0.1,0.05$, the maximum deviations of the complex log pointer from its second-order expression are $5.18\times10^{-7}$, $6.49\times10^{-8}$, and $8.12\times10^{-9}$. In that same $K=2$ detector at gain $0.05$, the calibrated phase contrast after removing its first-order mean, divided by $g^2$, is $-0.00150185$ in chronological order and $+0.00150194$ in reversed order. The expected coefficients are $\mp0.00150190$. At $K=3$ the direct gate on 244 polarized modes gives $-0.00336676$ for that normalized contrast at $g=0.05$, compared with its second-order prediction $-0.00337347$. These finite-gain checks test the chronological dynamics. The continuum coefficient follows from the vacuum subtraction and the independent coherent tail bound.

The result fixes a particular effective detector and a physical clock calibration. The [fixed-gain and backreaction follow-up](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/maxwell-clock-finite-gain-and-backreaction.md) proves continuum scattering at nonzero gain for the prescribed lapse, obtains the linearized metric of the conserved clock source, and evolves the clock and Maxwell covariance together at finite cutoff.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/chronological_maxwell_focus.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/chronological-maxwell-focus.json`
