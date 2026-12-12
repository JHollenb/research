---
title: "Calibrated Quantum Clocks and Next-Order Gravity Matching"
type: research-paper
status: draft
date: 2026-11-28
tags: [quantum-clock, quantum-metrology, einstein-maxwell, effective-field-theory, ramsey]
---

# Calibrated Quantum Clocks and Next-Order Gravity Matching

Jacob Hollenbeck

## Abstract

We formulate a spatially smeared quantum clock by matching its frozen potential and keeping the dependence of the field vacuum on the clock coordinate. In a fixed box at small finite Maxwell coupling, the joint Hamiltonians converge in norm resolvent as the field cutoff is removed. The same construction admits an independent free transverse-traceless graviton sector with a linear tidal coupling and positive dressed clock mass. At a held setting, one positive force spectral measure determines the vacuum metric, the retarded inertia after static subtraction, and the leading visibility loss of a closed Ramsey pulse. For a nonrotating moving support with a rest-frame aperture and symmetric momentum ordering, the inclusive one-graviton and two-photon tree spectra share the correction $1-3\nu/(2M)$. In the minimal isotropic Einstein–Maxwell model, a field redefinition reduces the linear-in-clock Ricci insertion to Maxwell stress and fixes the radiative spectrum through order $G^2$. An independent Weyl-squared clock coefficient contributes a two-graviton continuum at that order. A residual absorption measurement fixes its magnitude within the one-coefficient extension and predicts the additional Ramsey loss.

## 1. The apparatus and the matching conditions

Use $\hbar=c=1$. The clock coordinate $q$ lies in a finite interval $(-a_q,a_q)$ with Dirichlet endpoints. The field is transverse Maxwell on a fixed three-torus with no constant-flux mode. A smooth positive spatial window $w$ enters a conserved differential stress source and induces the lapse perturbation $\lambda q w$. Write $D$ for the positive free one-photon operator and $K$ for the interaction cutoff, with higher free modes kept as spectators on the same Fock space. At fixed $q$, let $e_K(q)$ be the ground energy of the quadratic field operator $H_{F,K}(q)$. The calibrated joint Hamiltonian is

$$
H_K=-\frac{\partial_q^2}{2M_{\rm eff}}+V_{\rm phys}(q)+H_{F,K}(q)-e_K(q).
$$

Here $V_{\rm phys}$ is bounded and fixed by the held-clock calibration. The Maxwell vacuum-energy shift has a logarithmic quadratic contribution and divergent higher terms at fixed nonzero $q$. Matching the full curve $e_K(q)$ therefore changes the continuum construction. The field vacuum still has a $q$-dependent orientation, which is retained in the kinetic energy. [Conserved source and Maxwell calibration](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md)

The later radiative calculation uses weak prescribed branch histories, a radial rest-frame aperture with $|\widehat w(\mathbf k)|^2=e^{-a^2|\mathbf k|^2}$, and flat-space Einstein–Maxwell perturbation theory. We count powers of $G$ at fixed detector coefficients and first order in the branch excursion at amplitude level. These conventions identify the observables and the domain of each result.

## 2. Joint Hamiltonian at finite aperture

**Theorem 1.** At fixed box, smooth aperture, finite clock travel, bounded $V_{\rm phys}$ and the Maxwell smallness conditions below, $H_K$ converges in norm resolvent to a semibounded self-adjoint Hamiltonian. Its evolution converges strongly at fixed times, and a fixed input state, with an optional untouched reference, gives a detector output converging in trace norm. The result extends to a separate free transverse-traceless graviton field with a Gaussian-smeared linear tidal interaction when its dressed clock mass is positive. The two field cutoffs can then be removed independently.

**Proof.** Put $f=\lambda q$. The number and pair blocks of the Maxwell quadratic are $A_K=D+fM^0_K$ and $B_K=fB^0_K$. The transverse polarization cancellation for nearly opposite momenta yields

$$
2rs(1+\widehat n_i\cdot\widehat n_j)=|\ell|^2-(r-s)^2,
\qquad \ell=n_i+n_j,\quad r=|n_i|,\quad s=|n_j|.
$$

With the smooth aperture this makes $DB^0$ bounded, and the free Sylvester inverse $X_0=(\mathscr L_D)^{-1}B^0$ is Hilbert–Schmidt because $\sum_i\omega_i^{-4}<\infty$. Here $\mathscr L_A X=AX+XA^{\mathsf T}$. One sufficient uniform regime is

$$
a_0=1-f_* w_{\max}>0,\qquad
2f_*\|M^0D^{-1}\|<1,\qquad
\frac{f_*\|B^0\|}{2a_0}<\frac14,\qquad f_*=\sup_q|\lambda q|.
$$

The small solution of $\mathscr L_{A_K}X_K+B_K+X_KB_KX_K=0$ then converges in Hilbert–Schmidt norm with its $q$-derivative. The implementable squeeze $U_K(q)$ diagonalizes the calibrated field energy, with dressed one-photon forms uniformly comparable to $D$. Its derivative gives the connection $\mathcal A_K=U_K^\dagger\partial_qU_K$ and the kinetic form $\|(\partial_q+\mathcal A_K)\psi\|^2/(2M_{\rm eff})$. The pair part of this connection shifts occupation by two and $\mathcal A_K(\mathsf N+1)^{-1}$ is uniformly bounded. Occupation localization and smooth clock functions give a common form core. The form lower bound and core approximation give strong resolvent convergence. Uniform energy control outside any free-energy band, finite rank of the field band, and compactness on the clock interval give collective compactness of the resolvents. This upgrades the convergence to norm resolvent. The dynamics and detector convergence follow by the spectral theorem and finite-rank approximation of the input density matrix. [Detailed form and compactness estimates](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md) · [Bosonic quadratic Hamiltonians](https://arxiv.org/abs/1608.03289)

In the linear radiative extension the laboratory kinetic form includes $-\dot q\sum_j\ell_j\dot X_j$ for graviton normal coordinates $X_j$. The shift $X_j=Y_j+\ell_jq$ gives clock mass $M_K=M_0-\|\ell_K\|^2$ and adds

$$
d\Gamma(\omega)+q[a^\dagger(f_K)+a(f_K)]+q^2\|\omega^{-1/2}f_K\|^2
$$

to the Maxwell field term, where $|f_j|^2=\omega_j^3|\ell_j|^2/2$. The Gaussian aperture makes $f_K/\omega$ converge in one-particle norm. The Weyl displacement by $-qf_K/\omega$ removes the shifted static energy and adds a connection bounded relative to $(\mathsf N+1)^{1/2}$. With $M_0-\|\ell\|^2>0$, the product dressed form keeps the same compactness argument and allows independent cutoffs. Perturbative interacting Einstein–Maxwell response below is a separate limit of specified observables. [Joint free-radiation form and its hypotheses](../mathematics-of-hidden-information/clock-radiative-gravitons.md#2-a-joint-cutoff-limit-for-the-clock-and-the-fields)

## 3. A common transition measure for three reads

At a held clock setting use a unique isolated vacuum $\Omega$ and a differentiable field Hamiltonian $H(q)$. Write $\Phi=\partial_qH$ and suppose $\Phi\Omega$ is defined at each finite cutoff. If $E_0$ is the vacuum energy, $P(d\nu)$ the spectral resolution of $H-E_0$, and $Q=1-|\Omega\rangle\langle\Omega|$, put

$$
J(d\nu)=\langle Q\Phi\Omega,P(d\nu)Q\Phi\Omega\rangle,\qquad \nu>0 .
$$

The vacuum metric uses a common identification of field coordinates. The response uses static-force subtraction and retarded boundary values. The two Ramsey histories use the same force and end at the common held coordinate. For small branch difference $\epsilon p(t)$ and Fourier transform $\widehat p(\nu)=\int e^{i\nu t}p(t)\,dt$, the three reads are

$$
\begin{aligned}
\mathsf g_{qq}&=\int_0^\infty\frac{J(d\nu)}{\nu^2},\\
\delta M(z)&=2\int_0^\infty\frac{J(d\nu)}{\nu(\nu^2-z^2)},\qquad
\operatorname{Im}\delta M(\nu+i0)\,d\nu=\frac{\pi}{\nu^2}J(d\nu),\\
-\ln\mathcal V&=\frac{\epsilon^2}{2}\int_0^\infty|\widehat p(\nu)|^2J(d\nu)+o(\epsilon^2).
\end{aligned}
$$

Differentiating $(H-E_0)\Omega=0$ gives $Q\partial_q\Omega=-(H-E_0)^{-1}Q\Phi\Omega$, yielding the first integral. The retarded commutator has denominators $\nu\pm z$. Subtracting its static value and dividing by $z^2$ gives the inertia kernel. The positive-frequency discontinuity follows from the Cauchy kernel, with a measure interpretation for spectral lines. At first order, the difference of outgoing amplitudes is the spectral vector $-i\epsilon\widehat p(H-E_0)Q\Phi\Omega$. The overlap modulus of two normalized branches loses half the squared norm of their transverse difference. Thus

$$
-\ln\mathcal V=\frac{\epsilon^2}{2\pi}
\int_0^\infty\nu^2|\widehat p(\nu)|^2\operatorname{Im}\delta M(\nu+i0)\,d\nu+o(\epsilon^2).
$$

Real local inverse-response terms leave this identity invariant. The integrals have distinct convergence conditions. If the metric moment is finite, $\mathsf g_{qq}=\pi^{-1}\int_0^\infty\delta M(i\xi)\,d\xi$ in the static-subtracted convention. A detector may have a finite pulse moment even when its instantaneous metric diverges. [Canonical spectral proof and numerical checks](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md#7-a-canonical-prediction-theorem) · [Radiative pulse derivation](../mathematics-of-hidden-information/clock-radiative-gravitons.md#3-two-reads-of-a-single-spectrum)

The free TT sector makes the identification of held states explicit. In the shifted $Y$ frame its vacuum has displacement $-qf_K/\omega$ and its spectral measure has weights $|f_j|^2$. In laboratory $X$ coordinates its held vacuum is centered and the driven inertia is $\delta M_Y(z)-\delta M_Y(0)$. The imaginary parts agree, and a closed pulse compares outgoing states at the same endpoint in either frame. For a radial Gaussian aperture and trace-free $S$ of unit Frobenius norm, the infinite-volume one-graviton readout density is $J_g(\nu)=G\eta^2\nu^5 e^{-a^2\nu^2}/(5\pi)$. The density is an infinite-volume readout of the linear theory, whereas Theorem 1 keeps the box fixed. [Physical coordinates and infinite-volume spectrum](../mathematics-of-hidden-information/clock-radiative-gravitons.md#4-infinite-volume-spectrum-and-pulse-forecast)

## 4. Moving support and the first inverse-mass coefficient

Take a nonrotating support initially at rest, with common rest mass $M$ across the detector transition and tidal tensor $Q_{\rm tide}=bI+\eta S$ with $S$ trace-free and $\|S\|_{\mathrm F}=1$. Fix the aperture in the support rest frame and quantize the translated tidal interaction with symmetric velocity ordering. The initial and final support momenta $0,-\mathbf k$ then give midpoint velocity $-\mathbf k/(2M)$. If $W$ is emitted field energy, the drive supplies $\nu=W+\sqrt{M^2+k^2}-M$. The rest-frame variables satisfy $W'=\nu+O(M^{-2})$ and $k'=k(1+\nu/(2M))+O(M^{-2})$ at fixed $\nu$.

For an inclusive two-photon state the energy delta function eliminates $W$ with unit Jacobian. The conserved stress projector cancels the squared virtual propagator denominator. The tensor polynomial, aperture and radial endpoint take their fixed-center forms in $k'$ to first order. The radial measure contributes $1-3\nu/(2M)$. For one graviton, the on-shell factor is $k/[\nu(1+k/\sqrt{M^2+k^2})]$ and has the same expansion. It follows that

$$
J_{j,M}(\nu)=\left(1-\frac{3\nu}{2M}\right)J_{j,\infty}(\nu)+O(M^{-2}),
\qquad j=g,\gamma\gamma ,
$$

uniformly on compact frequency intervals in this tree-level support model. The trace $bI$ has zero one-graviton amplitude. The matched two-photon amplitude includes the trace interaction once. Gaussian domination of the rest-frame radial integral and the spectral subtractions below justify inserting the first inverse-mass term into the smooth-pulse and matched-response integrals. [Moving-frame tensor, phase space, and integrated bound](../mathematics-of-hidden-information/clock-velocity-tidal-matching.md) · [Inclusive two-photon and recoil matching](../mathematics-of-hidden-information/clock-recoil-and-photon-graviton-matching.md)

## 5. Minimal isotropic Einstein–Maxwell matching

For a rigid neutral support, the minimal isotropic coupling is $-(b/2)\int\sqrt{-g}\,\mathcal Q R_{\mu\nu}u^\mu u^\nu$, where $u^2=-1$ and $\mathcal Q$ is the smeared history. At one insertion of $\mathcal Q$ put $B^{\mu\nu}=u^\mu u^\nu+g^{\mu\nu}/2$. In four dimensions $R_{\mu\nu}u^\mu u^\nu=G_{\mu\nu}B^{\mu\nu}$. The substitution $g^{\mu\nu}_{\rm old}=g^{\mu\nu}+8\pi G b\,\mathcal Q B^{\mu\nu}$ cancels the source insertion against the first variation of the Einstein action. The matter action gains $-4\pi G b\int\sqrt{-g}\,\mathcal Q B^{\mu\nu}T_{\mu\nu}$. The prescribed support self-contact is local and included in the calibration. The field redefinition is the identity outside the pulse.

At the stated order the Maxwell stress is traceless. The remaining force is $4\pi G b\int w T_{uu}$. Its tree two-photon transition has order $G$ in amplitude. The direct one-graviton and two-graviton amplitudes from the minimal Ricci term cancel or vanish at their leading orders, so a virtual one-graviton correction cannot interfere with a leading one. The entire nonlocal radiative spectrum at order $G^2$ in this minimal isotropic model is

$$
J_{\rm tr}(\nu)=\frac{G^2 b^2}{15\pi^2}\int_0^\nu k^6 e^{-a^2k^2}\,dk .
$$

The common measure fixes both the absorptive response and the pulse visibility. For a Gaussian history $p(t)=e^{-t^2/(2T^2)}$ the leading loss is

$$
-\ln\mathcal V_{\rm tr}
=\frac{G^2b^2\epsilon^2T^2}{5\pi}\int_0^1\frac{u^6\,du}{(T^2+a^2u^2)^4}.
$$

This calculation refers to the specified weak drive and rigid isotropic detector. A trace-free linear tidal coupling activates other real and virtual amplitudes at this order. [Field redefinition and trace projection](../mathematics-of-hidden-information/clock-next-order-continuum-matching.md) · [Field redefinitions beyond first order](https://arxiv.org/abs/1811.09413)

## 6. The independent Weyl-squared coefficient

Covariance also permits a Weyl-squared insertion with leading force

$$
F_C=\frac{c_C}{2}\int d^3x\, w(\mathbf x)
{:C^{(1)}_{\alpha\beta\gamma\delta}C^{(1)\alpha\beta\gamma\delta}:}.
$$

The insertion starts at quadratic order in the graviton and leaves the leading one-graviton and two-photon records fixed. At fixed total four-momentum, the polarization contraction gives $32\pi^2G^2c_C^2 s^4/(\omega_1\omega_2)$ with $s=(\omega_1+\omega_2)^2-|\mathbf k_1+\mathbf k_2|^2$. The identical-particle factor is $1/2$. Performing the two-body integral at fixed $s$ gives

$$
J_C(\nu)=\frac{2G^2c_C^2}{\pi^2}\int_0^\nu k^2e^{-a^2k^2}(\nu^2-k^2)^4\,dk .
$$

At this order the two spectra add because they populate orthogonal particle species. A nonzero change of $c_C^2$ changes the positive-frequency absorption with the leading calibration held fixed. Real local response coefficients leave that spectral difference intact. In the one-coefficient extension a single nonzero-frequency residual absorption determines $c_C^2$ and predicts the entire extra pulse loss. Its sign requires a phase-sensitive reference with a known interference amplitude.

The trace spectrum is $O(\nu^7)$ at zero and bounded at infinity. The Weyl-squared spectrum is $O(\nu^{11})$ at zero and bounded by $A_C\nu^8$ with $A_C=G^2c_C^2/(2\pi^{3/2}a^3)$. The corresponding Gaussian long-pulse powers are $T^{-6}$ and $T^{-10}$. After static calibration and matching real inverse-response coefficients through frequency degree eight, the Weyl-squared dispersive remainder is

$$
\delta M_{\rm rem,C}(z)=2z^8\int_0^\infty
\frac{J_C(\nu)}{\nu^9(\nu^2-z^2)}\,d\nu .
$$

Its fixed-$z$ upper-half-plane cutoff tail is $O(\Lambda^{-2})$. The Gaussian pulse tail is $O(\Lambda^7e^{-T^2\Lambda^2})$. For the trace-free two-photon tree term $J=O(\nu^4)$ at large frequency, matching through degree four of the inverse response suffices for a dispersive tail of $O(\Lambda^{-2})$. In both cases the first inverse-mass term in the specified midpoint model has one additional high-frequency power and a dispersive tail of $O(\Lambda^{-1})$. The renormalized response and pulse measure therefore have their own continuum limits, with no instantaneous vacuum-metric claim for the higher-derivative terms. [Weyl polarization sum, moving aperture, and subtractions](../mathematics-of-hidden-information/clock-next-order-continuum-matching.md) · [Trace-free cutoff estimates](../mathematics-of-hidden-information/clock-recoil-and-photon-graviton-matching.md)

### Recover the sign with a displaced pair quadrature

In the isotropic one-extra-coefficient model, choose a smooth pulse \(p(t)\) with nonzero two-graviton response and a normalized free TT mode \(f\). Use units \(\hbar=1\) and the signed drive convention \(H_{\rm drive}(t)=+\epsilon p(t)F\). With \(u=-i\int p(t)F^I_{C,1}(t)|0\rangle\,dt\) for the unit-coefficient force, the two-graviton amplitude at first order is \(\epsilon c_Cu\). In the minimal trace model the remaining order-\(G\) outgoing pair amplitude at this order is a two-photon state, orthogonal to the response read here.

Put \(z_f=\langle0|a(f)^2u\rangle\). A finite regulator admits an \(f\) with \(z_f\ne0\): \(u\ne0\) gives a nonzero symmetric pair form, and if its diagonal vanished identically, polarization would kill every entry. In the continuum free-field norm the same argument applies to a dense bank of modes. The positive-frequency formula for \(J_C\) fixes the norm of the pulse amplitude. In a chosen mode the theoretical amplitude and a phase calibration both enter the response.

For \(Q_\theta=(e^{-i\theta}a(f)+e^{i\theta}a^\dagger(f))/\sqrt2\), the difference \(Q_\theta^2-Q_{\theta+\pi/2}^2\) is \(e^{-2i\theta}a(f)^2+e^{2i\theta}a^\dagger(f)^2\). The differential pulse read is

$$
\left.\partial_\epsilon
\langle Q_\theta^2-Q_{\theta+\pi/2}^2\rangle\right|_{\epsilon=0}
=2c_C\operatorname{Re}(e^{-2i\theta}z_f).
$$

The two quadrature phases share the same aperture and mode. Choosing \(2\theta=\arg z_f\) gives the calibrated estimator \(c_C=\partial_\epsilon\langle Q_\theta^2-Q_{\theta+\pi/2}^2\rangle|_0/(2|z_f|)\). This is an exact linear-response inverse in the regulated model. A bounded alternative compresses the quadratic observable to the vacuum and two-occupation sectors of \(f\). Its derivative is the same because only the vacuum-to-pair term contributes. For a nonzero measured slope, the sign is certified once its uncertainty is smaller than its magnitude and the calibrated interference factor retains its sign. This phase read requires access to a coherent outgoing TT mode with a shared phase reference. The replay is an oscillator control of the read, and the physical mode access and coefficient still require a matched apparatus. [Quadratic shear and phase read](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#a2-the-real-metaplectic-kernel-and-phase-recovery) · Linear-response control ([archive reference 1](#research-archive-1))

## 7. Evidence and reproducibility

The saved calculations compare vacuum tangents, overlap and driven response on the same held-clock states. They also reproduce the two-photon and two-graviton pulse losses by independent pair integration, check the cancellation of the Ricci vertex against the induced metric, and recover a supplied $c_C$ magnitude from a synthetic absorption datum. These are checks of the matched model. There is no measured clock coefficient or interacting finite-box graviton Hamiltonian in this calculation. Canonical vacuum receipt ([archive reference 2](#research-archive-2)) · Moving vertex receipt ([archive reference 3](#research-archive-3)) · Next-order receipt ([archive reference 4](#research-archive-4))

The [numerical appendix](clock-numerical-appendix.md) gives the optional finite-to-continuous squeeze construction, the compactified quadrature, and replay commands. The [source clock theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/golden-map-quantum-clock-theorem.md) and [next-order proof](../mathematics-of-hidden-information/clock-next-order-continuum-matching.md) retain the full calculation lineage.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/golden_observer_transfer_check.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/canonical-clock-predictions.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-velocity-matching.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-next-order-matching.json`
