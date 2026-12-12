---
title: "Covariant Quadrupole Exchange in a Recoiling Quantum Clock"
subtitle: "An exact hard two-graviton amplitude and its continuous readouts"
author: "Jake Holl with Codex and Astra"
type: research-paper
status: draft
date: 2026-11-28
tags: [hidden-information, einstein-maxwell, quantum-clock, recoil, gravitons, continuum, base-109]
---

# Covariant Quadrupole Exchange in a Recoiling Quantum Clock

A specified neutral actuator can give a hard two-graviton channel even when its one-graviton transition is absent. We construct a model in which energy enters from a scalar reservoir and the support transitions through a virtual spin-two material excitation. We compute both graviton orderings with exact recoil, match the local limit with an explicit error bound, and integrate that limit in closed form over the continuous pair spectrum. Adding the Ricci trace transition gives the Maxwell two-photon channel on the same support. The matched sum determines the smooth Ramsey loss and the subtracted driven inertia. The passive graviton cut also gives the mediator width and its finite nonlocal self-energy. The hard amplitude and virtual one-graviton interference of the original minimal trace-free source require further calculation. [Calculation outline](einstein-maxwell-clock-next-order-roadmap.md)

## 1. An energy-conserving source and its measured channel

Use $\hbar=c=1$, signature $(+---)$ and $\kappa_g^2=32\pi G$. Take an Einstein–Maxwell vacuum, two orthogonal neutral scalar support states $\phi_i,\phi_f$ with the same matched mass $M>0$, and a neutral massive symmetric spin-two material field $X_{\mu\nu}$ of mass $\mu>M$. The material fields may carry a common global support number and no electromagnetic charge. Use the free Fierz–Pauli propagator about Minkowski and treat the covariant interactions perturbatively, below the material effective theory's validity scale. This construction makes no assumption on propagating a massive spin-two field on a general curved background. At the order computed here no interaction with an external metric on the $X$ line is needed. Worldline dynamical quadrupoles motivate the electric tidal coupling. [Dynamical quadrupoles](https://arxiv.org/abs/1608.01907) · [Massive spin-two curvature consistency](https://arxiv.org/abs/hep-th/0006144)

Define the local tidal tensors and interaction by

$$
\mathcal T^{(a)}_{\mu\nu}=\frac{1}{M^2}R_{\mu\alpha\nu\beta}\nabla^\alpha\nabla^\beta\phi_a,
\qquad
\mathcal L_{\rm source}
=\lambda_i Q X^{\dagger\mu\nu}\mathcal T^{(i)}_{\mu\nu}
+\lambda_f X^{\dagger\mu\nu}\mathcal T^{(f)}_{\mu\nu}+\mathrm{h.c.}
$$

Here $Q$ is a neutral calibrated scalar reservoir field and $\lambda_i,\lambda_f$ are real. The support, reservoir and metric all vary in the action. A reservoir quantum at rest with rest energy $\nu$ transfers four-momentum $(\nu,\mathbf 0)$ to the resting support. In that realization the final state contains one $\phi_f$ and two gravitons, and the support carries the negative of their total spatial momentum. Diffeomorphism invariance gives on-shell conservation of the total stress tensor with the reservoir included. A fixed input $\nu$ can be prepared with a scalar of mass $\nu$. The continuum spectral measurement below treats $Q$ alternatively as a switched calibrated weak drive $q(t)$ at zero spatial momentum, per unit switching amplitude. Equivalently a continuum of reservoir modes can supply the independently calibrated energies. The calculation compares both descriptions after dividing out the reservoir preparation and normalizing in the initial support proper time. At nonzero spatial injection the simplification used below would have to be revisited.

We select the connected one-target transition into $\phi_f+gg$. This specifies the final-state trace for the calculation and excludes spectator vacuum processes from the response. At $q=0$ the initial support has no off-diagonal mixing. At one insertion of $q$ the leading $i\to f+gg$ diagrams are the two orders of the $X$ exchange, with one curvature at each vertex. The direct $i\to f+g$ and $i\to f+\gamma\gamma$ amplitudes are absent at the orders needed for the $G^2$ rate in this model. The two-photon channel of the original trace read belongs to a different specified coupling. Thus within this selected transition the whole order-$G^2$ radiative spectrum below the resolved $X+g$ threshold is the squared hard tree. The branch phase still admits the real local calibration computed with a common subtraction prescription below.

## 2. Hard tree and the Ward identities

Put $A=M+\nu$, $P=(A,\mathbf 0)$ and $p_i=(M,\mathbf 0)$. Let $p_f$ be the final support momentum and $k_1,k_2$ the outgoing null momenta. Use Dalitz invariants

$$
x=(P-k_1)^2,\qquad y=(P-k_2)^2,\qquad s=(k_1+k_2)^2=A^2+M^2-x-y.
$$

In graph $x$ the intermediate momentum is $l=P-k_1=p_f+k_2$. A linear on-shell tide $T_{\mu\nu}=R^{(1)}_{\mu\alpha\nu\beta}(k)e^\alpha_v e^\beta_v$, with $e_v=p_i/M$ or $p_f/M$ as appropriate, is symmetric, trace-free, and transverse to both $k$ and $e_v$. The last property follows from antisymmetry of curvature in each index pair. Transversality to $k$ and zero trace follow from the free on-shell graviton conditions. Under replacement of the graviton polarization by $k_\mu\xi_\nu+k_\nu\xi_\mu$, the linear curvature vanishes. Thus each graph separately obeys both external Ward identities. At the injected vertex $p_i/M=P/A$ and at the passive vertex $p_f=l-k_2$, so both currents are also transverse to $l$. This kills the longitudinal and trace terms in the numerator of the free massive spin-two propagator, leaving the identity on these currents. This use of the propagator is valid off its pole.

In the rest frame of the timelike intermediate momentum of squared mass $z=x$ or $y$, the cosine between the two graviton directions is

$$
H_z=(A^2-z)(z-M^2),\qquad D_z=H_z-2zs,\qquad \cos\theta_z=D_z/H_z.
$$

Use canonical polarization tensors of squared norm one. The matrix of electric polarization contractions is diagonal in the linear polarization bases with a common normal to the scattering plane. Its entries are $(1+\cos^2\theta_z)/2$ and $\cos\theta_z$. The two intermediate rest frames are reached by in-plane boosts. The perpendicular axis is common, and the in-plane transverse axis is transported modulo a null gauge shift. The polarization labels thus agree between the graphs before summing amplitudes. At each vertex the energy factor contributes half the square of the graviton energy measured by its adjacent support velocity. Their product is $H_z^2/(64 A^2 M^2)$. It follows that the polarization sum, with $g=\kappa_g^2\lambda_i\lambda_f$, is

$$
\mathcal W=\frac{|g|^2}{(128 A^2 M^2)^2}
\left[\left(\sum_{z=x,y}\frac{H_z^2+D_z^2}{z-\mu^2}\right)^2
+\left(\sum_{z=x,y}\frac{2H_zD_z}{z-\mu^2}\right)^2\right].
$$

This numerator is regular at the kinematic endpoints. The two graviton orderings interfere. In the sum and difference of the two diagonal polarization amplitudes, each graph is proportional to $(H_z\pm D_z)^2/(z-\mu^2)$. Below the threshold $A<\mu$ both denominators are negative and these contributions cannot cancel within either combination. A single soft leg gives $O(\omega_{\rm soft}^2)$ at fixed $A<\mu$. There is no soft logarithm for this process, since the lower-order one-graviton transition is absent.

## 3. Conserved recoil and the local matching bound

For fixed $A$ the identical two-graviton Dalitz measure gives the auxiliary rate $\Gamma(A)=\int\mathcal W\,dx\,dy/(512\pi^3 A^3)$ on

$$
M^2<x<A^2,\qquad A^2M^2/x<y<A^2+M^2-x.
$$

The switch from a decay at rest to a stationary force spectrum replaces the initial flux $1/(2A)$ by $1/(2M)$ and the energy delta factor $2\pi\delta(E-A)$ by $\delta(E-A)$. The incoming velocity in the matrix element is the same in both cases because the transfer is at zero spatial momentum. Hence

$$
J_{\rm res}(\nu)=\frac{A\Gamma(A)}{2\pi M}
=\frac{1}{1024\pi^4 M A^2}\int_{M^2}^{A^2}dx\int_{A^2M^2/x}^{A^2+M^2-x}dy\,\mathcal W.
$$

This integral holds for the whole subthreshold continuum $0<\nu<\mu-M$. The rate has a finite limit from below. Indeed $|D_z|\le H_z$ and $H_z^2/(\mu^2-z)\le (A^2-z)(z-M^2)^2$ when $A\le\mu$. The Dalitz integral then has an endpoint-integrable bound uniform up to that threshold. Above it the $X+g$ intermediate state can go on shell and the mediator width has to enter consistently. A useful independent form integrates the first graviton energy $\omega_1$ from $0$ to $(A^2-M^2)/(2A)$ and their relative cosine $m$ from $-1$ to $1$. The recoil constraint fixes

$$
\omega_2=\frac{A^2-M^2-2A\omega_1}{2[A-\omega_1(1-m)]},\qquad
dJ=\frac{\omega_1\omega_2\,\mathcal W\,d\omega_1\,dm}{256\pi^4 M[A-\omega_1(1-m)]}.
$$

For the matched local model replace both denominators by $-(\mu^2-M^2)^{-1}$ as propagator factors. Write $g_\ell=g/(\mu^2-M^2)$ and retain the same tensor numerator. Equivalently choose the covariant contact vertex $Q\mathcal T_f^\dagger:\mathcal T_i+\mathrm{h.c.}$ with the resulting signed coefficient. Integrating out $X$ fixes this coefficient at threshold. The pole-free local model makes sense as a specified spectral channel on the full half-line. It approximates the resolved source in its matched frequency regime. The common sign of the terms in the sum and difference amplitudes gives the exact rate bound

$$
1\ \le\ \frac{J_{\rm res}(\nu)}{J_\ell(\nu)}\ \le\
\left(\frac{\mu^2-M^2}{\mu^2-A^2}\right)^2,\qquad 0<\nu<\mu-M.
$$

The same bound with the upper endpoint of a frequency band holds after integrating against any nonnegative filter supported in that band. The small parameter for the threshold-matched contact is $(A^2-M^2)/(\mu^2-M^2)$.

## 4. Closed continuum spectrum and the two readouts

For the local contact put $r=M^2/A^2$ and use the rescaled Dalitz coordinates $X=x/A^2$, $Y=y/A^2$. Define $h(X)=(1-X)(X-r)$ and $d(X,Y)=h(X)-2X(1+r-X-Y)$. Denote by $\sum_{X,Y}$ the sum over the two orders $(X,Y)$ and $(Y,X)$. The rescaled numerator is $[\sum_{X,Y}(h^2+d^2)]^2+4[\sum_{X,Y}hd]^2$. Integrating a monomial $X^iY^j$ over $Y$ produces $X^i[(1+r-X)^{j+1}-(r/X)^{j+1}]/(j+1)$. Integrating the resulting powers of $X$ from $r$ to $1$ gives

$$
\begin{aligned}
J_\ell(\nu)&=\frac{|g_\ell|^2 A^{14}}{2^{24}\pi^4 M^5}I(r),\\
I(r)&=\frac{2(1-r^2)}{4725}\left(19r^8-215r^7+1414r^6+42805r^5+273574r^4
+42805r^3+1414r^2-215r+19\right)\\
&\quad+\frac{16}{15}r^3(5r^4+65r^3+147r^2+65r+5)\ln r.
\end{aligned}
$$

The positive phase-space integral is preferable near $r=1$, where the polynomial and logarithm nearly cancel. The threshold and large-energy coefficients are

$$
J_\ell(\nu)\sim\frac{|g_\ell|^2}{1774080\pi^4 M^2}\,\nu^{11}\quad(\nu\downarrow0),\qquad
J_\ell(\nu)\sim C_{14}\nu^{14}\quad(\nu\to\infty),\quad
C_{14}=\frac{19|g_\ell|^2}{39636172800\pi^4 M^5}.
$$

The first follows also by dropping recoil in the threshold phase space, where the polarization weight is proportional to $1+6m^2+m^4$ and the energy-sharing integral is $\mathrm B(6,6)$. The second follows from $I(0)=38/4725$. These are the powers of this specified local spectral model. The high-frequency coefficient here does not extrapolate the finite-mass mediator beyond its on-shell threshold.

For branch difference $\epsilon p(t)$ the leading weak-drive loss of Ramsey visibility is

$$
[-\ln\mathcal V]^{(2)}=\frac{\epsilon^2}{2}\int_0^\infty |\widehat p(\nu)|^2 J_\ell(\nu)\,d\nu.
$$

With a Gaussian $p(t)=e^{-t^2/(2T^2)}$ the integral is absolutely convergent and its cutoff tail is $O(\Lambda^{13}e^{-T^2\Lambda^2})$. At long durations the leading threshold law gives $T^{-10}$. The same integral with a smooth band-limited pulse below $\mu-M$ uses the resolved spectrum directly. This predicts the contribution of the selected final-state sector.

The absorptive inertia is $\operatorname{Im}\delta M(\nu+i0)=\pi J_\ell(\nu)/\nu^2$. After calibrating the static force response, subtract the inertia at the nonzero imaginary reference $i\xi_0$ to seven orders in $z^2$. This yields the retarded remainder for $\operatorname{Im}z>0$,

$$
\delta M(z)=P_6(z^2+\xi_0^2)+2(z^2+\xi_0^2)^7\int_0^\infty
\frac{J_\ell(\nu)}{\nu(\nu^2+\xi_0^2)^7(\nu^2-z^2)}\,d\nu.
$$

Here $P_6$ is the real calibrated local polynomial. Choosing its coefficients to vanish defines the subtraction convention used for the numerical remainder. For a physical detector they can be fitted from phase data in the same convention. The nonzero reference avoids the infrared divergence produced by making all seven inertia subtractions at zero. The remainder is finite and has an $O(\Lambda^{-2})$ ultraviolet tail at fixed $z$. The two-graviton cut thus determines the nonlocal retarded force response in this model. It is distinct from the finite virtual one-graviton emission amplitude of the minimal anisotropic source. Phase matching for the calibration ([archive reference 1](#research-archive-1))

The marginal moment in the last local inertia coefficient is $2\int^{\Lambda}J_\ell(\nu)\,d\nu/[\nu(\nu^2+\xi_0^2)^7]$. At $\Lambda(s)=M109^s$ its shift from $s$ to $s+\Delta s$ approaches $2C_{14}\Delta s\ln109$ at large $s$. This follows from the exact real dilation measure $d\nu=(\ln109)\nu\,ds$. The same calculation works for any positive scale ratio greater than one and corresponds to the golden squeeze in its canonical dilation coordinate. The convergent remainder is a limit on the full real scale axis. [Golden dilation and logarithmic refinement](clock-logarithmic-refinement.md#1-the-real-scale-flow)

## 5. The passive mediator cut and finite virtual self-energy

The passive vertex alone gives the discontinuity of the transverse spin-two inverse propagator. Let $b=M^2$, take a timelike material current with invariant $t>b$ and work in its rest frame. The final $\phi_f$ and graviton have momentum magnitude $(t-b)/(2\sqrt t)$. In this frame the linear tidal amplitude between a unit-normalized spin-two state $e_X$ and a unit graviton polarization $e_g$ is

$$
\mathcal A_{X\to f g}=\frac{\kappa_g\lambda_f(t-b)^2}{8M^2}\,e_X:e_g
$$

up to a common phase. The spin-two trace gives unit norm for each of the two graviton polarizations. Averaging over five initial spin-two states therefore contributes $2/5$. The two-body phase measure gives

$$
\Gamma(\sqrt t)=\frac{\kappa_g^2\lambda_f^2(t-b)^5}{2560\pi M^4 t^{3/2}},\qquad
\rho(t)=\sqrt t\,\Gamma(\sqrt t)=K\frac{(t-b)^5}{t},\qquad
K=\frac{\kappa_g^2\lambda_f^2}{2560\pi M^4}.
$$

In the convention $D_X(z)=z-\mu^2+\Pi(z)$ the upper-rim absorptive part of $\Pi$ is $+\rho$. When only this passive cut is tracked, five subtractions in the invariant $z$ at $b$ give the exact nonlocal part

$$
\begin{aligned}
\Pi_{\rm sub}(z)&=\frac{(z-b)^5}{\pi}\int_b^\infty\frac{\rho(t)\,dt}{(t-b)^5(t-z)}\\
&=-\frac{K(z-b)^5}{\pi z}\ln(1-z/b).
\end{aligned}
$$

The logarithm is analytic off $[b,\infty)$ and is approached from $\operatorname{Im}z>0$. The value at $z=0$ is its continuous limit. The dispersive integral has an $O(L^{-1})$ tail at fixed $z$ when its invariant cutoff is $L$. A real polynomial of degree four specifies the local matching. For example, adding real constant and linear terms can place the real pole and slope at their matched values near $\mu^2$. The imaginary part then supplies the passive width needed for a pole approximation. A treatment above threshold must combine that dressing with the other diagrams and cuts using a common final-state prescription. The sequential contribution from an unstable $X$ must occur once in the inclusive state sum. The result here evaluates the passive virtual correction generated by $\lambda_f$. Other corrections to the mediator and to the emitting vertices depend on the higher-order source model. The original minimal clock's virtual one-graviton form factor is a different graph and remains open.

## 6. The leading on-shell channel above the material threshold

Above $A=\mu$ the same source can produce $X+g$ at order $G$ in the spectrum. With a stable spin-two state of hypothetical mass $\sqrt t$ the outgoing graviton energy is $w=(A^2-t)/(2A)$. The production current is already transverse to the spin-two momentum. The two normalized graviton tensors each project with norm one on the five matter polarizations. Thus the summed production amplitude squared is $\kappa_g^2\lambda_i^2w^4/2$. The two-body phase space and the stationary force normalization of Section 3 give

$$
J_{Xg}(\nu;t)=\frac{\kappa_g^2\lambda_i^2}{32\pi^2MA}
\left(\frac{A^2-t}{2A}\right)^5\mathbf 1_{A^2>t}.
$$

When $X$ is allowed to decay, this contribution is present in the physical $fgg$ final state through the pole. In the approximation that dresses only the intermediate line by the passive cut, let $\Pi_R$ be the subtracted response above with its real part matched to zero at $\mu^2$. The sum of the two diagonal squared amplitudes integrated over the final state is

$$
J_{\rm pole,diag}(\nu)=\int_{M^2}^{A^2}\frac{dt}{\pi}
\frac{\rho(t)}{|t-\mu^2+\Pi_R(t+i0)|^2}J_{Xg}(\nu;t).
$$

To see this, factor the three-body phase space into the two two-body phase spaces and $dt/(2\pi)$. In the material rest frame the integrated passive spin tensor is $2\rho(t)$ times the identity on the five spin states, by rotations and the width calculation. The two identical diagonal contributions cancel the final-state factor $1/2!$. The interference still belongs to the same final state and uses the two different denominators. For a fixed $A>\mu$ and weak passive coupling, the inverse propagator has a simple pole near $\mu^2$ with width in the invariant proportional to $\lambda_f^2$. The normalized invariant density tends to $\delta(t-\mu^2)$ on the production interval. The integrated crossed interference tends to zero in this limit. Its absolute bound on the compact Dalitz region is $O(\lambda_f^2[1+|\ln \lambda_f^2|]^2)$ because the two possible poles are in the two independent invariants $x,y$. Therefore the leading narrow-width spectrum is exactly $J_{Xg}(\nu;\mu^2)$. In an inclusive calculation using the unstable final-state cut the same sequential contribution must be counted once. Computing the full finite order-$G^2$ correction above threshold requires the other source and vertex diagrams in addition to this passive line dressing.

## 7. Add the Maxwell trace channel on the same support

To give this actuator both radiative sectors, add the minimal Ricci trace insertion $b_{\rm tr} Q\phi_f^\dagger R_{\mu\nu}\nabla^\mu\nabla^\nu\phi_i/M+\mathrm{h.c.}$. In the rest frame and with the one-target normalization it is $-(b_{\rm tr}/2)R_{uu}$ times $2M Q\phi_f^\dagger\phi_i$. At one insertion the metric redefinition of the minimal isotropic clock removes the Ricci operator and couples the same source to the matter stress tensor. In particular the Maxwell stress is traceless, so the two-photon vertex has magnitude coefficient $c_\gamma=8\pi G M b_{\rm tr}$ multiplying $T_{uu}^{\rm EM}$. The other induced matter contacts affect the local sector or lie outside the selected one-support two-radiation cut at this order. The pure gravity terms from the trace insertion cancel at order $G$ in the two-graviton amplitude. The exchange term in Section 2 adds the specified nonminimal gravitational channel. [Ricci field redefinition and Maxwell contact](clock-next-order-continuum-matching.md#2-the-complete-minimal-isotropic-radiative-coefficient)

In the initial rest frame the summed two-photon matrix element squared is $2c_\gamma^2\omega_1^2\omega_2^2(1+m)^2$, with $m$ the relative lab cosine. At fixed total pair spatial momentum magnitude $k$, write $z$ for the cosine of the relative pair direction in its own rest frame with respect to the boost. Then $\omega_1\omega_2(1+m)=k^2(1-z^2)/2$. Integrating over $d\Phi_2=dz/(16\pi)$ gives $c_\gamma^2 k^4/(30\pi)$. The recoiling support has energy $E_k=\sqrt{M^2+k^2}$ and the pair is timelike for $0<k<(A^2-M^2)/(2A)$. The remaining radial measure and the same force normalization yield

$$
\boxed{J_{\gamma\gamma}(\nu)=\frac{c_\gamma^2}{960\pi^4 M}
\int_0^{(A^2-M^2)/(2A)}\frac{k^6}{\sqrt{M^2+k^2}}\,dk.}
$$

This integral is elementary. Put $k=M\sinh t$ and integrate $M^6\sinh^6t$ up to $\ln(A/M)$. At threshold $J_{\gamma\gamma}\sim c_\gamma^2\nu^7/(6720\pi^4 M^2)$, reproducing the no-aperture fixed-center trace coefficient under the stated matching. It is $O(\nu^6)$ at high energy in this point contact model. The two-photon and two-graviton final states are orthogonal and their spectra add. Below the resolved material threshold the specified connected radiative sector therefore has $J^{(2)}=J_{\gamma\gamma}+J_{\rm res}$. The resolved Ramsey loss follows for all smooth drives with Fourier support strictly below threshold. In the matched local channel model $J^{(2)}=J_{\gamma\gamma}+J_\ell$ for every $\nu>0$ and both readout formulas in Section 4 apply to this sum with the same local matching convention. The photon term gives $T^{-6}$ at long Gaussian pulse duration. The graviton exchange gives $T^{-10}$, so the matched photon term dominates that limit when both couplings are nonzero. The high-frequency $\nu^{14}$ term and its logarithmic moment still come from the gravitational contact.

## 8. Solver replay and status

The replay compares the invariant expression with a direct contraction of the linearized Riemann tensors in the initial rest frame, integrated in energy and angle instead of Dalitz coordinates. It checks the pure-gauge and transverse contractions, the exact local polynomial and logarithm, the bound on the matched local rate, and the two continuum readouts against compactified base-109 and radix-113 grids. The declared replay has $M=1.2$, $\mu=3$ and $g=0.09$. The two hard graviton phase-space calculations agree within $3\times10^{-12}$ relative in the checked cases. For $\kappa_g\lambda_f=0.3$ the width is $0.00493597442$, independently from the two-body tensor integral and the logarithm's discontinuity. A complex-frequency dispersion check agrees within $2\times10^{-16}$ relative. The simulation also resolves the narrowing resonance above threshold and compares its area with the direct stable production calculation. With $c_\gamma=0.07$ the two-photon radial integral is checked independently against the energy-angle phase space. Both contributions are propagated into the same pulse and driven readouts. These are model calculations. Physical phase data for a corresponding apparatus remain open. Solver ([archive reference 2](#research-archive-2)) · Receipt ([archive reference 3](#research-archive-3))

This solves a covariant material transition, its hard real amplitude with exact recoil, and its matched local continuum readouts, with the source, matching convention and final-state trace specified. Completing the original trace-free clock requires the matching for the channels that share its direct one-graviton parent, including the hard source interference and the finite nonlinear virtual interference. The resolved material model above its threshold also has additional final states. [Research roadmap](einstein-maxwell-clock-next-order-roadmap.md)

The finite matching follow-up subtracts the leading pole from both dressed exchange orders and evaluates the diagonal finite part and crossed term through the entire formal frequency domain. It also computes the $\phi_f$-exchange contribution to the $Xg$ production cut and its threshold logarithm. Independent production and elastic matching, other decay and virtual cuts, and their common inclusive combination still enter the full finite result. Finite passive resonance coefficient ([archive reference 4](#research-archive-4)) · Virtual production cut ([archive reference 5](#research-archive-5))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/clock-material-mode-and-phase-matching.md#3-both-ramsey-quadratures-recover-the-causal-response`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_covariant_quadrupole_exchange.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-covariant-quadrupole-exchange.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/clock-resonance-and-tracefree-finite-matching.md#2-crossed-finite-term-and-both-phase-space-boundaries`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/clock-resonance-and-tracefree-finite-matching.md#3-a-virtual-production-vertex-cut`
