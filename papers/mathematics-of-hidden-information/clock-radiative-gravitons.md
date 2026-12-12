---
title: "Radiative Gravitons in the Calibrated Quantum Clock"
subtitle: "An isotropic null, a tidal response spectrum, and a closed Ramsey read"
author: "Jake Holl with Codex"
type: research-paper
status: draft
date: 2026-11-28
tags: [hidden-information, quantum-clock, graviton, einstein-maxwell, continuum, ramsey]
---

# Radiative Gravitons in the Calibrated Quantum Clock

The original isotropic clock has zero direct coupling to the two propagating graviton polarizations at linear order. Add a trace-free differential quadrupole to the same internal coordinate, and a nonzero radiative response appears. Its spectrum fixes both the driven clock inertia and the visibility of a closed Ramsey pulse. We derive this contribution in a model with a quantum clock, the existing calibrated Maxwell sector, and a free linearized gravitational field. The joint Hamiltonian has a fixed-volume cutoff limit. For a radial Gaussian aperture and a Gaussian proper-time pulse we also obtain a closed infinite-volume visibility prediction. [Original clock](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md) · Conserved tidal source ([archive reference 1](#research-archive-1))

## 1. What the metric couples to

Use $\hbar=c=1$ and proper time $\tau$ on the reference inertial center in the heavy-support approximation. The clock coordinate $q$ has the same finite travel as in the Maxwell model. Keep the calibrated Maxwell interaction fixed and equip the support with an independently calibrated quadrupole slope $\eta Q^{ij}$, so that $I^{ij}(q)=\eta q Q^{ij}$. Take a smooth spatial aperture $w$ with unit integral. Its Fourier form factor is $\widehat w(\mathbf k)=e^{-a^2|\mathbf k|^2/2}$ for the periodized Gaussian of width $a$. The radiative interaction is defined by the tidal action

$$
S_{\rm tid}=-\frac{\eta}{2}\int d\tau\,q(\tau)Q^{ij}\int d^3x\,w(\mathbf x)R^{(1)}_{0i0j}(\tau,\mathbf x).
$$

Linearized curvature is invariant under a linearized coordinate gauge transformation about flat spacetime. Varying this action with respect to the metric yields the conserved source of the prior exchange calculation. For frequency $\omega$ and wavevector $\mathbf k$, its components are proportional to $\mathbf k^{\mathsf T}Q\mathbf k$, $\omega Q\mathbf k$, and $\omega^2Q$ with the common factors from $q$ and $w$. The derivatives act on the whole source. The propagating gravitons are the transverse-traceless modes. With $R^{(1)}_{0i0j}=-\ddot h^{\rm TT}_{ij}/2$, a trace-only $Q$ gives zero mode by mode. This applies to the original differential isotropic source independently of pulse, cutoff, and aperture. For the nonzero read below we choose a trace-free $Q$. Tidal vertex and Ward identity ([archive reference 1](#research-archive-1)) · [Quantized tidal detectors and derivative coupling](https://arxiv.org/abs/2010.08208)

For normalization, the free TT action is $(64\pi G)^{-1}\int[(\dot h^{\rm TT}_{ij})^2-(\nabla h^{\rm TT}_{ij})^2]\,d^4x$. Use polarization tensors $e^\lambda:e^{\lambda'}=2\delta_{\lambda\lambda'}$ and the normalized free-mode expansion with coefficient $\sqrt{16\pi G}/\sqrt{2\omega V}$ per annihilator. Here $V$ is the spatial box volume and $\omega=|\mathbf k|>0$. In real oscillator coordinates $X_j$ for the physical radiative modes, integration by parts in time gives a kinetic term $-\dot q\sum_j\ell_j\dot X_j$. In the equivalent traveling-wave basis the tidal amplitude $f_{\mathbf k\lambda}$ obeys

$$
|f_{\mathbf k\lambda}|^2
=\frac{\pi G\eta^2}{2V}\,\omega^3|\widehat w(\mathbf k)|^2|Q:e^\lambda(\hat{\mathbf k})|^2,\qquad
|f_j|^2=\frac{\omega_j^3}{2}|\ell_j|^2 .
$$

The second equation is in a real basis. The squared weights summed on any frequency shell agree between bases. In particular, $f$ and $\ell$ scale as $\sqrt G$ when the detector calibration is fixed. The two measured corrections below are of order $G\eta^2$.

## 2. A joint cutoff limit for the clock and the fields

At a radiative mode cutoff $K$, the laboratory kinetic form for the clock and the physical TT normal coordinates is

$$
\frac{M_0}{2}\dot q^2+\frac12\sum_j\dot X_j^2-\dot q\sum_{\omega_j\le K}\ell_j\dot X_j .
$$

The clock has a prescribed measured static potential $V_{\rm phys}(q)$ and $M_0>\|\ell\|^2$. The shift $X_j=Y_j+\ell_j q$ on the coupled modes diagonalizes the kinetic form. Write $M_K=M_0-\|\ell_K\|^2$ and $f_K$ for the cutoff vector. The joint Hamiltonian, with free spectators above each cutoff, is

$$
\begin{aligned}
H_{L,K}={}&-\frac{\partial_q^2}{2M_K}+V_{\rm phys}(q)+H_{{\rm M},L}(q)-e_{{\rm M},L}(q)\\
&+d\Gamma(\omega)+q\,[a^\dagger(f_K)+a(f_K)]
+q^2\|\omega^{-1/2}f_K\|^2 .
\end{aligned}
$$

Here $L$ is the Maxwell cutoff and $K$ is the graviton cutoff. The $q^2$ term comes from $\frac12\omega_j^2(Y_j+\ell_jq)^2$ with free vacuum normal ordering. It makes the energy of the radiative vacuum zero at every held $q$. The Maxwell term retains the full static energy calibration. The model includes reciprocal $q$–graviton evolution and preserves the Maxwell coupling of the reference clock. Its radiative term is the separately identified on-shell sector of linearized gravity with a heavy center. Bulk photon–graviton interactions, the additional conservative matching of the trace-free source to the Maxwell field, recoil, and nonlinear metric dynamics are separate contributions to a full Einstein–Maxwell detector.

**Cutoff theorem.** With the assumptions of the calibrated Maxwell theorem, the Gaussian $w$, and $M_0>\|\ell\|^2$, $H_{L,K}$ has a semibounded self-adjoint norm-resolvent limit at fixed box volume, along every path $L,K\to\infty$. Its fixed-time dynamics and fixed-input detector channels converge.

**Proof.** The product dressing is the Maxwell squeeze times the graviton Weyl displacement by $-q f_K/\omega$. In this frame the field energy is $d\Gamma(E_{{\rm M},L}(q)\oplus\omega)$ and $\partial_q$ becomes the sum of the ordinary derivative and the two dressing connections. The added connection is the linear creation-minus-annihilation generator with vector $-f_K/\omega$. Gaussian decay gives norm convergence of $f_K/\omega$ and convergence of $M_K$, with $M_K$ bounded below uniformly. The added generator is bounded relative to $(\mathsf N+1)^{1/2}$ by $\|f_K/\omega\|$ and converges in that relative norm. The Maxwell proof's lower-limit argument and smooth finite-mode recovery core therefore apply to the product dressing. Its fixed-volume compactness argument also applies. The free energy controls the complement of a finite joint energy band, and the connection bounds give a uniform clock derivative on every such band. Rellich compactness then gives collectively compact resolvents. Strong convergence with collective compactness gives norm-resolvent convergence. The product dressings and adjoints converge strongly, so returning to the original representation preserves the limit. The spectral theorem and finite-rank approximation of density matrices give the dynamics and channel statements. [Maxwell cutoff theorem and form proof](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md#4-the-joint-continuum-hamiltonian)

For every cutoff sum used below, the omitted lattice tail at fixed volume has a Gaussian bound. For $\omega>K$, split $e^{-a^2\omega^2}\le e^{-a^2 K^2/2}e^{-a^2\omega^2/2}$. The remaining frequency moment is a finite constant. This also bounds $\|\omega^{-1/2}(f-f_K)\|^2$ and $\|\ell-\ell_K\|^2$. The infinite-volume formulas below concern the readouts. Their infrared integrals converge even though the finite-volume spectral gap goes to zero.

## 3. Two reads of a single spectrum

Define $J_g(\omega)=\sum_j|f_j|^2\delta(\omega-\omega_j)$, the positive spectral measure of the linear tidal force. At fixed $q$ in the displaced $Y$ representation the ground state of each mode is a coherent state with amplitude $-qf_j/\omega_j$. Its squared overlap for a shift $\epsilon$ is $\exp(-\epsilon^2g_g)$, with

$$
g_g=\int_0^\infty\frac{J_g(\omega)}{\omega^2}\,d\omega,\qquad
\delta M_Y(z)=2\int_0^\infty\frac{J_g(\omega)}{\omega(\omega^2-z^2)}\,d\omega,
\qquad \operatorname{Im}\delta M_Y(\omega+i0)=\pi\frac{J_g(\omega)}{\omega^2}.
$$

The driven expression follows from the retarded oscillator force after subtracting its static response and dividing by $z^2$. The displacement contribution adds to the Maxwell pair contribution in this model. The squared distance of a product vacuum is the sum of the two local metrics, while the retarded force spectra add. Here the graviton coupling changes first moments and the Maxwell coupling changes the covariance. Both fit the same spectral identity. The imaginary-frequency integral of $\delta M_Y/\pi$ gives $g_g$.

For a drive in the physical $X$ coordinates the oscillator equations are $(\omega_j^2-z^2)X_j=-z^2\ell_j q$. Eliminating them gives the graviton correction to inverse clock susceptibility, $-z^2\delta M_{\rm dyn}(z)$, where

$$
\delta M_{\rm dyn}(z)=z^2\sum_j\frac{|\ell_j|^2}{\omega_j^2-z^2}
=\delta M_Y(z)-\delta M_Y(0).
$$

This equation fixes the constant-inertia convention. In the displaced coordinates $\delta M_Y(0)=\|\ell\|^2$ restores the difference between $M_K$ and $M_0$ at finite cutoff. The two driven formulas have the same positive-frequency absorptive part. At held $q$, the physical $X$ vacuum is centered. Thus the static overlap in the shifted $Y$ coordinates describes a particular conditional-field comparison. An operational interference measurement can instead be stated entirely in terms of a closed pulse in the physical tidal coordinate.

**Closed Ramsey identity.** Prepare the TT field in its vacuum and control the two branches so their difference is $\epsilon p(\tau)$. Take $p$ and its derivative to vanish at the endpoints, or tend rapidly to zero over the real proper-time line. Recombine at the same $q$. With $\widehat p(\omega)=\int e^{i\omega\tau}p(\tau)\,d\tau$, the radiative contribution to the normalized visibility is

$$
\boxed{-\ln\mathcal V_g
=\frac{\epsilon^2}{2}\int_0^\infty J_g(\omega)|\widehat p(\omega)|^2\,d\omega
=\frac{\epsilon^2}{2\pi}\int_0^\infty
\omega^2|\widehat p(\omega)|^2\operatorname{Im}\delta M_{\rm dyn}(\omega+i0)\,d\omega.}
$$

To prove this, the difference of the two outgoing oscillator displacements is
$i\epsilon\ell_j\widehat{p''}(\omega_j)/\sqrt{2\omega_j}$ up to a common free phase. Integration by parts gives $\widehat{p''}(\omega)=-\omega^2\widehat p(\omega)$. Taking the modulus of the coherent-state overlap gives the first integral. The spectral formula for the absorptive response gives the second. The closed protocol has common endpoint field coordinates, and a local real static or inertial calibration leaves the absorptive spectrum unchanged. In this model the conditioned Maxwell sector gives a separate factor for a prescribed branch history, which can be held fixed in the comparison with $\eta=0$. The joint Hamiltonian above supplies the reciprocal evolution when $q$ is allowed to move quantum mechanically.

## 4. Infinite-volume spectrum and pulse forecast

For the radial aperture, replace the lattice sum by $V\int d^3k/(2\pi)^3$. Let $P=I-\hat{\mathbf k}\hat{\mathbf k}^{\mathsf T}$. Summing the two TT polarizations gives $2\operatorname{Tr}[(PQP)^2]-(\operatorname{Tr}PQ)^2$. For trace-free $Q$, the second and fourth isotropic moments of $\hat{\mathbf k}$ give angular integral $16\pi\|Q\|_{\rm F}^2/5$. Consequently,

$$
J_g(\omega)=A\,\omega^5 e^{-a^2\omega^2},
\qquad A=\frac{G\eta^2\|Q\|_{\rm F}^2}{5\pi},
\qquad \operatorname{Im}\delta M_{\rm dyn}(\omega+i0)=\pi A\,\omega^3e^{-a^2\omega^2}.
$$

For the pulse $p(\tau)=e^{-\tau^2/(2T^2)}$, the Fourier power is $2\pi T^2e^{-T^2\omega^2}$. The Gaussian integrals then give

$$
\boxed{-\ln\mathcal V_g
=\frac{G\eta^2\|Q\|_{\rm F}^2\,\epsilon^2 T^2}{5(a^2+T^2)^3}},
\qquad
g_g=\frac{A}{2a^4},\qquad
\delta M_Y(0)=\frac{\sqrt{\pi}A}{2a^3}.
$$

At fixed aperture the slow-pulse result decays as $T^{-4}$. Doubling the quadrupole slope multiplies the leading inertia and the negative log visibility by four. For a radial cutoff $K$, the continuum tail of $g_g$ is exactly $g_g(1+a^2K^2)e^{-a^2K^2}$. The absorption integral with the pulse filter has omitted fraction $e^{-v}(1+v+v^2/2)$ with $v=(a^2+T^2)K^2$. These are readout bounds at a fixed physical aperture. The formulas exhibit the aperture powers explicitly as its width is changed.

The replay uses a unit-normalized $Q=\operatorname{diag}(1,-1,0)/\sqrt2$, $a=0.8$, $T=0.65$, and $\epsilon=0.3$ in $\hbar=c=1$ units. It reports coefficients at reference normalization $G\eta^2=1$. At cutoff 2 in the original box, direct evolution of the physical oscillator coordinates gives $-\ln\mathcal V_g=0.0052517639095377$. The spectral integral gives $0.0052517639095415$. A separate solve of the coupled driven clock–oscillator equations reproduces the inverse susceptibility to $8.9\times10^{-16}$ in these units. The trace-only calculation has total TT weight $3.4\times10^{-33}$ from roundoff. The doubled quadrupole gives the predicted factor of four. At six times the original box edge, the pulse read is $0.00634033984$, within $2.0\times10^{-9}$ of the radial continuum formula $0.00634033788$ at the reference normalization. Replay code ([archive reference 2](#research-archive-2)) · Cutoff, response, and pulse receipt ([archive reference 3](#research-archive-3))

At the same held setting $q=0.5$ as the Maxwell replay, a second check uses both sectors at cutoff 2 with radiative normalization $G\eta^2=10^{-4}$ to make their effects comparable in solver units. The sum of the two response integrals gives joint metric $7.5463512019\times10^{-6}$. The product of the independent Gaussian Maxwell overlaps and the graviton coherent overlap gives $7.5463512272\times10^{-6}$ at step $0.05$. This is the conditional comparison in the displaced coordinates of Section 3. The closed Ramsey read above uses physical oscillator evolution. Shared-setting replay ([archive reference 3](#research-archive-3))

The spectrum and pulse forecast follow from the tidal interaction and the physical aperture. The canonical clock theorem already linked a moving vacuum to response through pair transitions in the Maxwell sector. Here the added linear displacement creates a one-graviton transition and the closed pulse uses its outgoing radiation as the record of the two clock histories. It gives a concrete weak-gravity comparison with an exact isotropic control. Establishing which parts of a complete Einstein–Maxwell detector survive its conservative and mixed interactions is the next matching problem. [Maxwell canonical theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md#7-a-canonical-prediction-theorem) · Two-photon virtual exchange ([archive reference 4](#research-archive-4))

The follow-up evaluates the inclusive two-photon spectrum through the virtual graviton, puts support recoil into both readouts, and identifies the fourth-order inverse-response term required by the trace-free photon channel. [Recoil and photon–graviton matching](clock-recoil-and-photon-graviton-matching.md)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/clock-maxwell-graviton-exchange.md#1-the-two-quantum-vertices`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_radiative_gravitons.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-radiative-gravitons.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/clock-maxwell-graviton-exchange.md`
