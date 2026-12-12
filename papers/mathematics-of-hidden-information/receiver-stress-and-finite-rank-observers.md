# Gravitating receivers and finite-rank curvature observables

The portal solver now evolves a receiver's surface stress and its absorbed energy in the outgoing metric. A separate field calculation resolves the connected supporting stress on finite timelike tubes and propagates its dominant clock displacement through a fixed quantum receiver. For the compact ABJM preparations, exact stress-tensor Ward identities fix the leading connected fluctuations of the translation charges and of a bounded curvature read that retains the vacuum-to-excitation matrix elements. The full interacting shear variance probes additional matrix elements. We give a way to isolate them and show why the existing curvature calibration cannot determine them. Program write-up ([archive reference 1](#research-archive-1))

## Match the receiver stress to the evolving portal metric

We use the circular Einstein solution with a finite outgoing packet and a recomputed opening. On the right of the ingoing support, with AdS radius one, the affine solver writes $r=C(\beta)+D(\beta)\tan(\alpha-\beta)$ and $D'=-2C$, where primes denote $\beta$ derivatives. It follows that the incident mass is $M_-=r^2-(\nabla r)^2=C^2-D^2+DC'$. The native outgoing flux $F(z)$ gives $dM_-/dz=-4G_3D[1+(Az)^2]F(z)/A$, where $z=V/A$. This avoids obtaining the small mass drift by subtracting radii. Incident affine solution ([archive reference 2](#research-archive-2)) · Receiver evolution code ([archive reference 3](#research-archive-3))

A pressureless ring has total proper energy $E$, circumference $2\pi R$, and proper velocity $v=\dot R$. On each side the outgoing metric is $ds^2=-f_\pm du_\pm^2-2du_\pm dr+r^2d\phi^2$, with $f_\pm=r^2-M_\pm(u_\pm)$. In the exterior patch used here $f_\pm>0$. The time normalization and angular Israel equation give

$$
\beta_\pm=\sqrt{v^2+f_\pm(R)},\qquad
\dot u_\pm=\frac1{\beta_\pm+v},\qquad
4G_3 E=\beta_--\beta_+ .
$$

The switch $\eta(\tau)$ is a fixed smooth proper-time profile that absorbs a fraction of the incident proper flux and transmits the rest. With $J=-M_{-,u_-}\dot u_-^2$, stress balance and zero surface pressure yield

$$
M_{+,u_+}\dot u_+^2=-(1-\eta)J,\qquad
\dot E=\frac{\eta J}{8G_3},\qquad
\dot v=-R-\frac J2\left(1-\frac{\eta\beta_-}{\beta_--\beta_+}\right).
$$

We evolve $R,v,M_+,\tau,u_+$ and independently integrate the deposited proper energy. The surface density $E/(2\pi R)$ is a distributional source of the matched metric. The ring starts at rest at $R=2$ and $z=0.222$. The endpoint is a common incident ray $z=0.280$. The lapse and absorbed energy change the receiver trajectory even at fixed incident wave. Raw trajectories and controls ([archive reference 4](#research-archive-4)) · [Israel junction conditions](https://doi.org/10.1007/BF02710419)

| Opening $A$ | Initial $E$ | Final radius, transparent | Final radius, absorbing | Deposited proper energy |
| ---: | ---: | ---: | ---: | ---: |
| $0.003$ | 50 | 1.536796 | 1.588018 | 11.80784 |
| $10^{-4}$ | 50 | 1.763447 | 1.908133 | 24.29875 |

At $A=10^{-4}$ absorption also changes the elapsed proper time from 0.49129 to 0.64285. In the 24 runs the maximum radius change on halving the step cap was $9.34\times10^{-12}$. The maximum sampled zero-pressure residual was $8.89\times10^{-16}$, energy-balance residual $1.44\times10^{-7}$ in absolute proper energy units, and error in the independent check of the interior mass derivative $4.11\times10^{-11}$. The ingoing support ended before every sampled point and the smallest sampled $f_\pm$ was 1.0909. The matched solution covers the post-opening circular exterior. The switch is a constitutive absorption law for a classical stress-bearing receiver. The oscillator bank and its switching apparatus require a microscopic stress coupling to follow the same evolution. Strict preflight ([archive reference 5](#research-archive-5))

## Follow the connected supporting stress into the clock

For the free supporting scalar on unit BTZ, a quadratic source preserves Gaussian field statistics. For real test weights the derivative-square connected kernel is $2\operatorname{Re} W_{\partial}(x,x')^2$, with $W_{\partial}$ the coupled derivative Wightman function. The numerical calculation combines smooth time smearing and a continuous angular average on a timelike tube, then applies the causal first variation of the affine receiver clock. At $A=10^{-4}$ the RMS shift of $z=V/A$ was 0.08261, 0.09955 and 0.13026 at radii 1.20, 1.08 and 1.025. At radius 1.08 the uncoupled variance was 0.00989508 and the coupled variance was 0.00991037. Across the three nearby samples the correlations differed from one by less than $6\times10^{-11}$ in that arm. [Connected covariance and refinements](btz-local-detector-and-quantum-backreaction.md#stress-fluctuations-from-the-btz-supporting-field) · Covariance records ([archive reference 6](#research-archive-6))

The transfer uses the middle-clock displacement as a common Gaussian jitter in the many-species model. With the mean projected from the same finite-tube computation, the fixed bank retains about 55.99% one-particle receipt at $A=10^{-8}$ and $r=1.08$. The achievable rate spans 0.10239–0.10241 qubits per prepared use across the crossed source and detector refinements. The same arm retains 0.07453–0.07458 when the variance is multiplied by eleven. At $A=10^{-6}$ and $r=1.20$, the positive rate is smaller, 0.01086–0.02005, and the flagged coherent information is negative upon doubling the noise. An independent audit of the 32 crossed-refinement records recovered the rates from the stored timing-bin Choi matrices and the erasure block to $4.5\times10^{-16}$ bits. The three saved clock covariance matrices at $A=10^{-4}$ were symmetric and positive semidefinite to rounding precision. The $A=10^{-8}$ replay uses $10^{11}$ independent supporting species. The finite-tube estimate uses the fixed BTZ state, the circular source projection, and linear clock response. A coupled ring-and-field covariance requires the field state and cross-correlations of the evolving assembly. Crossed refinements and covariance sensitivity ([archive reference 7](#research-archive-7)) · Matched mean and noise transfer ([archive reference 8](#research-archive-8))

The base-109 arithmetic helps audit numerical cancellation. For the fine noise grid with $|m|\le64$, a literal 109-site ring would admit 40 spurious ordered mode pairs. The solver uses exact signed-mode pairing for the continuous aperture. Base-109 fixed-point storage and physical angular smearing are thus independently controlled. [Angular pairing and radix audit](btz-local-detector-and-quantum-backreaction.md#use-radix-arithmetic-to-audit-the-angular-average)

## Evolve the quantum receiver's outgoing stress and account for work

The same fixed three-oscillator receiver now propagates the outgoing field as well as the detector rows. We keep the archived projected mean clock, the compact one-particle emitter, and the finite-tube common label jitter for $A=10^{-8}$ and $r=1.08$. Each compact midpoint kick is a finite-rank symplectic shear. Its full forward map reproduces the independently pulled-back detector rows and covariance to $1.4\times10^{-15}$ absolute. This makes it possible to evaluate the outgoing derivative current on the original affine grid, subtract the two-rail affine vacuum, and integrate the outgoing null stress. Receiver stress replay ([archive reference 9](#research-archive-9)) · Implementation ([archive reference 10](#research-archive-10))

For two pulled-back current rows $X,Y$, put $w=\langle XY\rangle_0$ in one rail and $d_{xy}=2\operatorname{Re}(\langle0|X|1\rangle\langle1|Y|0\rangle)$. The symmetrized connected covariance of the two-rail derivative squares is $4\operatorname{Re}(w^2)+4\operatorname{Re}(w)d_{xy}-d_{xx}d_{yy}$. The final term comes from the one-particle state. Across the refinements, integrating the spatial profile independently recovered the output affine charge and its variance to $2.8\times10^{-11}$ and $5.5\times10^{-9}$ absolute, respectively. The energy-change covariance uses Heisenberg differences of charges. It includes the within-branch quantum covariance and the covariance of branch means over the shared source jitter.

Choose the fixed affine-to-reference energy conversion $v_0=0.16$, so the reference generator is $H_D+v_0P$, where $H_D$ is the proper-clock oscillator Hamiltonian in the replay and $P$ is the scaled affine momentum. If $x$ is the ray label and $s=\dot x$, the explicit derivative of the interaction after removal of the free phases gives the work

$$
g\int d\tau\sum_j\left[
\dot\chi_j\langle Q_jJ\rangle+
\chi_j(s-v_0)\langle Q_j\partial_xJ\rangle+
\chi_j\dot s\langle Q_j\partial_sJ\rangle\right].
$$

The current $J(x,s)$ includes the speed factor and the original sinc-to-the-sixth aperture. The finest grid gives a **34.2694** oscillator energy gain and a **29.9884** loss of field reference energy. Work from switching, relative sweep and aperture change contributes **1.6638**, **1.3297** and **1.2875** reference-energy units, respectively. Their sum matches the independently propagated gain of **4.2810**, with an all-branch residual below $5.2\times10^{-11}$ on this grid. Increasing the Gaussian jitter quadrature from 13 to 25 points changes the energy means by at most $1.5\times10^{-8}$ across the four grids. The two actual energy changes have correlation **−0.9090**. Even with vacuum input, the switch and motion produce 0.3425 oscillator and 0.5164 field reference-energy units. The separate work terms depend on the chosen reference speed. The outgoing affine charge and its stress covariance use the original affine scale. 13-point jitter control ([archive reference 11](#research-archive-11))

The outgoing flux can be reused in the circular focusing constraint. With $G_3=0.1A^2$, the calculated detector-induced change of the full affine slope jump is $+74.97A$ in mean and has RMS $80.80A$. This is the post-interaction first-order focusing sourced by the outgoing field change, with the affine scale held fixed. A mean energy-loss prescription would miss a fluctuation of comparable size and its correlation with detector energy. The continuing geometry during the finite-width interaction needs the stress of the material that carries and switches the coupling. [Affine normalization and constraint](btz-local-detector-and-quantum-backreaction.md#apply-the-maxwell-coefficient-recovery-test-and-compare-bases)

### A conserved point-aperture receiver

A covariant point limit can use a dynamical worldline, an oscillator $Q$, and a material clock coordinate $c$ with positive kinetic energy. Take the interaction as the line integral $g\int a\,d\phi(X)$ with $a=\chi(c)Q$, where $\phi$ has a local covariant field action. Since $a\,d\phi$ uses the pullback of a differential, it is independent of the metric at fixed fields and worldline. The proper-energy derivatives are $\dot E_Q=g\chi(c)\dot Q\dot\phi$ and $\dot E_c=gQ\dot\chi(c)\dot\phi$. At a common regulator, the field equation and the worldline equation take the form

$$
(\Box-m^2)\phi=g\int d\tau\,\dot a\,\delta_X,\qquad
\frac{D}{d\tau}(E u^\nu)=-g\dot a\,\nabla^\nu\phi .
$$

Here $E$ includes the rest, oscillator and clock energies. The divergences of the field and material stress cancel, including the normal recoil. In the circular assembly the same identity gives the surface energy balance, with the flux jump and circumferential pressure work. A rod with positions $x+s\xi$ instead measures the material derivative $(s+\dot s\,\xi)\phi'(x+s\xi)$. The original finite aperture uses $s\,\phi'(x+s\xi)$. The term proportional to $\dot s\,\xi$ and the material support stresses must be specified to reproduce that coupling in a covariant finite-width assembly. The point action therefore supplies a conserved limiting model for the clock and oscillator source. [Covariant stress of localized detector materials](https://arxiv.org/abs/2411.09732)

## Evaluate exact connected projections in compact interacting ABJM

Write the state before normalization as $\Omega+\epsilon\chi+\epsilon^2\zeta+O(\epsilon^3)$ with $\chi$ the same first-order Euclidean compact shear insertion used in the finite-depth curvature prediction. Vacuum-subtracted translation charges annihilate $\Omega$. For a charge $Q$ this gives

$$
[\epsilon^2]\langle Q\rangle=\langle\chi|Q|\chi\rangle,\qquad
[\epsilon^2]\operatorname{Var}(Q)=\|Q\chi\|^2.
$$

Because $Q\chi$ is generated by translating the shear insertion, these coefficients are stress two-point integrals at every rank. They use the exact $C_T$ of the theory or the isolated interacting factor. Spatial symmetry makes the two momentum variances equal and all cross-covariances of $H,P_x,P_y$ vanish. The table divides the coefficients by $C_T$ in the position-space stress two-point convention. For example, the isolated rank-two, level-one interacting factor has $c_T=64/3$ in the free-real-scalar-equals-one convention, giving $C_T=2/\pi^2$ here. Stress spectrum and compact envelopes ([archive reference 12](#research-archive-12)) · [ABJM localization normalization](https://arxiv.org/html/2412.14094#A2.T3)

| Compact preparation | $[\epsilon^2]\langle H\rangle/C_T$ | $[\epsilon^2]\operatorname{Var}(H)/C_T$ | $[\epsilon^2]\operatorname{Var}(P_x)/C_T$ |
| --- | ---: | ---: | ---: |
| Single pulse | $6.82660\times10^{-6}$ | $7.46837\times10^{-6}$ | $1.75456\times10^{-6}$ |
| Signed pair | $3.88735\times10^{-6}$ | $4.71720\times10^{-6}$ | $1.11574\times10^{-6}$ |

The largest coarse-to-fine charge coefficient change was $7.55\times10^{-5}$ relative. Analytic frequency-tail bounds above $\omega=18$ are below $2.23\times10^{-38}$ in the table's normalization. The mixed symmetrized $H,W$ covariance at order $\epsilon$ is minus one half of the derivative of the signed linear Weyl mean under a uniform shift of the source to earlier Euclidean time. Direct quadrature and the shift comparison differ by at most $1.14\times10^{-12}$ across the tested times and depths. Quadrature records and checks ([archive reference 13](#research-archive-13)) · Projection code ([archive reference 14](#research-archive-14))

For a more selective observer let $u=W\Omega$, $V=\lVert u\rVert^2$, $n=\lVert\chi\rVert^2$ and $b=\langle u|\chi\rangle$, with $W$ the declared stress-filter read and $\langle W\rangle_0=0$. The bounded global observable $W_v=|u\rangle\langle\Omega|+|\Omega\rangle\langle u|$ has outcomes $\pm\sqrt V$ and zero. Its linear response is the same as $W$ and its sourced variance coefficient is exact:

$$
[\epsilon^2]\operatorname{Var}(W_v)=|b|^2-4(\operatorname{Re}b)^2-Vn.
$$

At depth 0.40 and time zero these coefficients are $-2.73443\times10^{-8}$ and $-1.50911\times10^{-8}$ for the single pulse and signed pair, respectively. These are corrections to a positive vacuum variance. The outcome distributions capture 28.8% and 34.8% of the optimal linear sign discrimination, respectively. All terms use only the stress spectral measure. The read requires the global vacuum projection and has a defined finite-rank boundary realization. Finite-rank data at three depths and two times ([archive reference 13](#research-archive-13))

## Isolate the data that fix the finite-rank curvature read

Put $Q_\perp=1-|\Omega\rangle\langle\Omega|$ and $B=Q_\perp W Q_\perp$. At quadratic source order, the full stress read and the vacuum-projected read obey

$$
[\epsilon^2](\operatorname{Var}W-\operatorname{Var}W_v)
 =\|B\chi\|^2+2\operatorname{Re}\langle Bu|\zeta\rangle .
$$

The first term is nonnegative. The interference can have either sign. Multiplying the ket source by $e^{i\theta}$ and using its reflected conjugate for the bra rotates the interference by $e^{2i\theta}$ while leaving the first term invariant. Averaging the variance differences at $\theta=0$ and $\theta=\pi/2$ isolates $\|B\chi\|^2$. Their half-difference gives $2\operatorname{Re}\langle Bu|\zeta\rangle$. Both are projections of the remaining interacting response. The charge and vacuum projections above have eliminated them by construction. Exact ABJM integrated data constrain other functionals of the stress multiplet. The compact spin-two Lorentzian four-point integral with its source subtraction remains to be evaluated. Compact four-point prescription and free-factor result ([archive reference 15](#research-archive-15)) · [Exact integrated ABJM constraints](https://arxiv.org/html/2412.14094#S3)

The ambiguity can be exhibited in the same timelike normalizable mode, with the same linear Fourier filter. In its generalized-free limit take $W_\lambda=\sqrt V\,[a+a^\dagger+\lambda(a^{\dagger2}a+a^\dagger a^2)]$. The cubic modification annihilates the vacuum and leaves the vacuum vector and every vacuum-to-first-order response unchanged. For a real coherent displacement $\alpha$ the variance is $V[(1+3\lambda\alpha^2)^2+2\lambda^2\alpha^2]$. At $V=0.12$ and $\alpha=0.23$, the replay gives variances 0.104886 and 0.142974 for $\lambda=-1/2$ and $+1/2$. The independent matching datum $\langle2|W_\lambda|1\rangle=\sqrt{2V}(1+\lambda)$ distinguishes the two immediately. Timelike multiparticle control ([archive reference 13](#research-archive-13))

The excited-state ambiguity also exists for global readouts directly in an interacting theory. For example, choose a unit nonvacuum rotation-scalar stress excitation $s$ and set $S=|s\rangle\langle u|+|u\rangle\langle s|$. The family of these operators for both shear polarizations transforms like the corresponding tensor components. It satisfies $S\Omega=0$ and $S\chi=b\,s$ by rotational symmetry. Adding $\pm\lambda S$ to $W$ preserves its vacuum vector and linear calibration. The average quadratic variance coefficient of the two modifications exceeds that of $W$ by $\lambda^2|b|^2$. This establishes a finite-rank ambiguity for the available observer calibration. In a local effective detector, a finite coupling to the dressed tensor $L_*^4[(C_{abcd}C^{abcd})C_{nxny}]_{\rm ren}$ is a separate example of a response that first enters the classical mean at cubic order about pure AdS, with $n,x,y$ specified by the transported frame. Whether it appears and with what coefficient is a microscopic detector-matching question.

The present data fix the leading smeared curvature calibration, the exact finite-rank stress normalization, and selected fluctuations. To fix the renormalized bulk Weyl observable one needs an independently specified microscopic relational receiver and matching conditions on matrix elements between bulk excitations, with a scheme for coincident products. The phase-separated compact response is a concrete pair of measurements for the variance part of that matching. The gravitating shell, source-noise channel, and ABJM projections use distinct models and normalization choices. Their results can be compared at the level of what each observer preserves and what additional data each requires. [Perturbative interacting reconstruction](https://arxiv.org/abs/1102.2910) · Finite-depth curvature and dressing ([archive reference 12](#research-archive-12))

## Evaluate the phase split and an interacting excited-state block

The two phase preparations can be evaluated by Wick contraction in the decoupled rank-one matter sector. We checked the average phase excess against a separate sum over the two-particle scattering and four-particle creation sectors. The largest discrepancy across both profiles, six apertures and three grids was $2.35\times10^{-17}$ absolute. At depth $0.65$ and time zero, the largest grid yields positive projections of $3.9820\times10^{-7}$ and $2.6868\times10^{-7}$. The interference terms are $5.0547\times10^{-5}$ and $7.5089\times10^{-5}$. The real and imaginary ket phases reverse these much larger interference terms. The variation of the interference with the momentum cutoff and box remains appreciable. Phase-resolved Wick records ([archive reference 16](#research-archive-16))

For $U(2)_1\times U(2)_{-1}$ ABJM, the free and interacting factors are independent and have the same stress spectral shape. With the total-$C_T$ normalization, let $f=3/7$ be the free fraction. The projection of $B\chi$ onto states with both factors excited is $u_{\rm free}\otimes\chi_{\rm int}+\chi_{\rm free}\otimes u_{\rm int}$. Its exact squared norm is $2f(1-f)(Vn+|b|^2)$. The matching interference is $4f(1-f)\operatorname{Re}(b^2)$ in the real ket phase. In the full variance the extra mixed-factor terms cancel the mixed part of the vacuum projection, as required by additivity. In the phase-averaged excess the positive mixed-factor projection survives. At depth $0.65$ and time zero it is $2.49026\times10^{-7}$ for the single pulse and $1.27770\times10^{-7}$ for the signed pair. Exact mixed-sector formula evaluated on the compact spectra ([archive reference 16](#research-archive-16)) · [Exact finite-rank normalization](https://arxiv.org/html/2412.14094#A2.T3)

The isolated interacting factor also has a calculable projection. Use two rotation-scalar test packets $s_1,s_2$ made with Gaussian-spatial Euclidean $T_{00}$ insertions. The times and widths are $(1.30,0.62)$ and $(1.90,0.92)$. Their Gram matrix $G$ is fixed by the stress two-point function. The vector $L_j=\langle s_j|W|\chi\rangle$ is a separated stress three-point function. The three-dimensional supercurrent Ward identities fix the parity-even stress three-point structure up to its normalization, which is fixed by $C_T$. Thus the interacting matrix elements can be evaluated using the correctly normalized free supermultiplet three-point function. The ket and bra insertions have finite Euclidean separation from the real-time read, so this calculation uses only the separated three-point function. The exact stress-family projection is $L^\dagger G^{-1}L\leq\|B\chi\|^2$. With the interacting sector's own stress normalization, it is $3/4$ times the same projection evaluated in the free stress supermultiplet. [Supercurrent Ward identities](https://arxiv.org/abs/1507.00221) · Finite-box evaluation ([archive reference 17](#research-archive-17))

The momentum-space continuum integral removes a common rotation by exact spin averaging and samples the five remaining variables with scrambled Sobol quadrature. A separate pair-vertex integration reproduces the analytic two-point Gram to about 0.11% on its sampled settings. The finite-box Gram is still 25–35% low at $L=32$, so the continuum projection uses the analytic Gram and the direct continuum three-point integral. The table uses the isolated interacting normalization and the time-zero read. Quoted errors are scramble standard errors of the quadrature, with a separate resolution comparison in the records. The coarser continuum estimates differ from these by at most 2.2% across the time-zero entries. Coarse continuum quadrature ([archive reference 18](#research-archive-18)) · Refined continuum quadrature ([archive reference 19](#research-archive-19))

| Finite depth | Single pulse, protected norm | Signed pair, protected norm |
| ---: | ---: | ---: |
| 0.40 | $(9.539\pm0.023)\times10^{-10}$ | $(7.099\pm0.019)\times10^{-10}$ |
| 0.65 | $(1.970\pm0.008)\times10^{-8}$ | $(1.533\pm0.007)\times10^{-8}$ |
| 0.95 | $(2.113\pm0.025)\times10^{-7}$ | $(1.781\pm0.026)\times10^{-7}$ |

A parallel continuum calculation uses a different stress descendant, $P_xP_y\chi$, and a frequency-banded version of the depth-$0.40$ read. It also finds a nonzero protected projection. Combining the two projections would require their joint Gram matrix and a common choice of band. Independent descendant and reciprocal AdS receiver ([archive reference 20](#research-archive-20))

Together, the two- and three-point matrix elements fix the stress-filter operator compressed to the vacuum, the two energy-density packets, and the two compact shear packets. Rotation by a quarter-turn leaves the first three states even and the shear packets odd. The even–odd block consists of the vacuum overlaps and the $L$ matrix elements above. In an orthonormal basis the block is $G_{\rm even}^{-1/2}M G_{\rm odd}^{-1/2}$, with the two Gram matrices computed from the stress spectrum. At depth $0.65$ and time zero the isolated rank-two compression has eigenvalues approximately $0,\pm0.28675,\pm0.03067$. The remaining positive norm comes from excitations orthogonal to the two energy-density packets, including long-multiplet response. The full four-point interference also requires a consistent contact prescription for two source insertions on the same Euclidean branch. The nonlinear bulk observable still requires matching to an independently defined relational detector.

## Evolve a finite-width receiver during the interaction

The circular Einstein constraint can be evolved throughout a finite-width experiment if the switch is itself matter. We tested a classical exterior of a unit-mass BTZ black hole with three real scalar fields. The traveling signal is $\phi$, the massive receiver field is $\psi$, and a compact material pulse $c$ activates the receiver. The common covariant action has canonical kinetic terms and potential

$$
U(\phi,\psi,c)=\tfrac12[m_\psi\psi+g\,h(c)\phi]^2+\tfrac12 m_c^2 c^2 .
$$

The smooth bump $h$ switches on in a finite interval of $c$. The field equations transfer energy to $\psi$ and act back on $c$, and the tensor varied from the same action contains both material fields and their interaction energy. In this model the receiver is a smooth annular aperture. Its finite-width material dynamics differ from those of the one-quantum chiral oscillator bank. Finite-width evolution code ([archive reference 21](#research-archive-21)) · [Circular Einstein evolution precedent](https://doi.org/10.1103/PhysRevD.62.124012)

Put $r=\tan x$, $A=1-(M+1)\cos^2 x$ and use the circular metric $\sec^2x[-A e^{-2\delta}dt^2+A^{-1}dx^2+\sin^2x\,d\varphi^2]$. For the three-component field $\boldsymbol\varphi$, set $\Phi=\partial_x\boldsymbol\varphi$, $\Pi=e^\delta A^{-1}\partial_t\boldsymbol\varphi$, $D=\Phi^2+\Pi^2$ and $\kappa=8\pi G_3$. The radial equations at each time step are

$$
M_x=\kappa\tan x\,[A D+2U\sec^2 x],\qquad
\delta_x=-\kappa\sin x\cos x\,D.
$$

Their inner mass and outer time normalization are fixed in the empty collars, and all matter evolves with the resulting metric at each Runge–Kutta stage. An independent check uses the flux equation $M_t=2\kappa\tan x\,A^2e^{-\delta}\Phi\cdot\Pi$ at the same areal-radius station on each grid.

At the finest grid the receiver gains $3.18053\times10^{-3}$ in bare meter mass units over the entire domain, of which $5.75459\times10^{-4}$ is recorded by the fixed station weight. Turning off the mixing or leaving the material clock at zero gives zero receipt. With the initial geometry frozen, the station-weighted value is $5.74535\times10^{-4}$ and the elapsed proper time is 0.68174211. When the metric evolves those readings become $5.75459\times10^{-4}$ and 0.68211146. The metric comparison uses the same initial fields and metric. The last refinement changes the evolving station-weighted receipt by $1.53\times10^{-9}$. The evolving run's maximum exterior mass drift is $5.47\times10^{-11}$, and the independently integrated station flux differs from the mass change by $3.36\times10^{-8}$. These checks concern the declared finite exterior and time interval. The original BTZ quantum bank and opening field still require a joint dynamical state on their evolving metric. Four-resolution receiver and controls ([archive reference 22](#research-archive-22))

## Resolve a signed stress-family contribution in interacting ABJM

The workspace's full two-polarization stress-family replay gives positive phase averages of $2.037\times10^{-9}$ and $1.488\times10^{-9}$ for the rank-two interacting pulse and signed pair, using the banded depth-$0.40$ read. Its ordered interference replay on the same family gives $+2.359\times10^{-6}$ and $+3.939\times10^{-6}$ for the zero-exclusion, no-additional-contact prescription. A positive time exclusion 0.12 changes them to $9.351\times10^{-7}$ and $1.320\times10^{-6}$. This compares the complete projected family at each prescription. Rest-frame stress polarizations and source-order check ([archive reference 23](#research-archive-23)) · Full stress-family interference records ([archive reference 24](#research-archive-24))

We also evaluated a separate two-packet restriction with the unbanded original aperture. Let $u=W\Omega$, $B=Q_\perp WQ_\perp$, and let $P_s$ project onto the two energy-density packets described above. The signed contribution is

$$
2\operatorname{Re}\langle P_s Bu|P_s\zeta\rangle
=2\operatorname{Re}(L_u^\dagger G^{-1}L_\zeta).
$$

Here $L_u$ has components $\langle s_j|W^2|\Omega\rangle$, and $L_\zeta$ has components $\langle s_j|\zeta\rangle$ in the ordered flat-source prescription. Each overlap evaluates a separated stress three-point function. In the ordered integral, the smooth compact spatial transforms suppress the intermediate momentum when the Euclidean times approach one another. A separate finite source term proportional to $j(\tau,\mathbf x)^2T_{00}$ changes the second ket while preserving the two-point preparation and the linear response. Its effect on the full variance coefficient is $2\operatorname{Re}\langle Bu|\delta\zeta\rangle$ and is also fixed by the normalized stress three-point function. The sign convention in the table adds $+\int j^2 T_{00}(-ia,\mathbf x)\,d^3x$ to the second ket. Ordered continuum integral and contact control ([archive reference 25](#research-archive-25)) · [Separated stress Ward identity](https://arxiv.org/abs/1507.00221)

| Time-zero depth | Preparation | Signed interference on two packets | Full variance coefficient shift per unit added source |
| ---: | --- | ---: | ---: |
| 0.40 | Single pulse | $(2.07\pm0.78)\times10^{-6}$ | $(3.443\pm0.024)\times10^{-5}$ |
| 0.40 | Signed pair | $(3.81\pm1.62)\times10^{-6}$ | $(5.640\pm0.040)\times10^{-5}$ |
| 0.65 | Single pulse | $(4.22\pm0.29)\times10^{-5}$ | $(6.21\pm0.15)\times10^{-4}$ |
| 0.65 | Signed pair | $(6.22\pm0.75)\times10^{-5}$ | $(1.006\pm0.025)\times10^{-3}$ |

The uncertainties in the table are scramble standard errors. The deepest aperture has unresolved signs across the three grids. The two-packet and full-family numbers use different band limits and are separate cross-checks. Outside the stress family, the remaining phase-average norm contains additional conformal families and the signed interference contains their independent overlaps. For a time-reflection-preserving prescription the sine quadrature vanishes at the central time. Two phase measurements therefore suffice there to recover the full positive norm and real interference if those measurements can be made in the interacting theory. The base-109 solve tests the recovery rows and arithmetic once native phase data are supplied. Exact phase recovery and its rank ([archive reference 26](#research-archive-26))

## Calibrate nonlinear Weyl with an independent Jacobi read

In unit-radius Schwarzschild–AdS$_4$, use inverse areal radius $r$ and $f=1-\mu r^3$. A constant boost with spatial four-velocity components $u_x,u_y$ gives $T_{xy}=3\mu u_xu_y/(16\pi G_4)$. The exact proper-distance FG radius is $r=z/(1+\mu z^3/4)^{2/3}$. In the transported frame the tidal read has the dictionary

$$
C_{\hat n\hat x\hat n\hat y}
=-8\pi G_4 T_{xy}\frac{z^3}{(1+\mu z^3/4)^2}.
$$

We obtained a separate reading from radial geodesic deviation. The implementation first integrates the inward normal curve with its own proper-distance coordinate. It then takes the second proper-distance derivatives of the time and spatial Jacobi separations, $\sqrt f/r$ and $1/r$, divides by the corresponding lengths, and transports the boost frame. The difference gives the off-diagonal tidal read after the constant-curvature term cancels. The fit holds out an entire value of $\mu$ across all three finite-depth apertures. The maximum error on that mass is $4.01\times10^{-12}$ using the nonlinear dictionary, compared with $4.31\times10^{-2}$ using the linear transfer alone. The fit separates the known Einstein correction from an independent curvature-squared-times-shear detector term on these geometries. [Boosted black-brane solution](https://arxiv.org/abs/0809.4272) · Jacobi reconstruction and withheld mass ([archive reference 27](#research-archive-27))

The exact branes with $\mu=0.24$ and $1.30$ can carry the same boundary shear by holding $\mu u_xu_y=0.12$. At depth 0.95 their equal linear predictions are $-0.155139$, while their independent nonlinear Jacobi reads are $-0.140057$ and $-0.094238$. The shared positive depth aperture preserves monotonicity in $\mu$, so the measured curvature and shear together recover the hidden mass in this family. This tests nonlinear recovery in a classical stationary family with a common boundary frame.

### The original compact sources near the boundary

For source-free, flat-boundary pure Einstein AdS$_4$, let $S^a{}_b=(16\pi G_4/3\ell^2)T^a{}_b$ be the raised $z^3$ metric coefficient and $k=\ell K$ the mixed normal shape operator. With $k=-I+z^3L_3+z^5L_5+z^6L_6+\cdots$ one has $L_3=3S/2$. The radial Einstein equation gives $\operatorname{tr}L_6=-\operatorname{tr}(L_3^2)/4$. The tangential equation at $z^6$ gives $3L_6=I\,\operatorname{tr}L_6$. In the boundary-parallel orthonormal frame, the coefficient of $z^6$ in $\ell^2 C^a{}_{n b n}$ is therefore $-4L_6-L_3^2=-\tfrac94\operatorname{tf}(S^2)^a{}_b$. This term remains after subtraction of the linear transfer on the full boundary stress. The exact brane formula above reproduces it. [Fefferman–Graham reconstruction](https://arxiv.org/abs/hep-th/0002230)

At the central event of each original compact preparation, the $\pi$ rotation forces $S_{tx}=S_{ty}=0$. Tracelessness then gives $(S^2)_{xy}=S_{xy}S_{tt}$. A ket phase $\pi/4$ leaves the linear shear with a factor $1/\sqrt2$ and cancels the real same-branch quadratic energy term at time zero. The energy through that order is then the protected separated matrix element $\langle\chi|T_{00}|\chi\rangle$. The resulting coefficients of $\epsilon^3 z^6$ in the Einstein mean are $(-5.275\pm0.006)\times10^{-10}$ and $(-3.224\pm0.003)\times10^{-10}$ for the pulse and signed pair in unit AdS radius. These errors measure scramble uncertainty of the three-point integration, and the values apply to the central event. They provide a compact-state nonlinear coefficient without a same-branch contact input. Compact quarter-phase coefficient and two resolutions ([archive reference 28](#research-archive-28))

Stationary nonlinear calibration still leaves ambiguity in a finite-rank operator on nonstationary states. For a bounded Hermitian modification $K$ on a finite-energy sector with $K\Omega=0$, the double commutator $[H,[H,K]]$ also annihilates the vacuum and has zero mean in every stationary density matrix. Taking $K$ to mix an excited rotation-scalar packet and a shear packet gives a modification in the measured tensor channel. Its matrix elements at distinct energies are multiplied by the squared energy difference and can change compact nonstationary records. This is an ambiguity for global candidate readouts. The boosted branes fix the stationary Einstein transfer and the compact calculation fixes a local classical boundary coefficient. A matched finite-$N$ operator still requires a microscopic reference system and independent matrix elements outside those tests.

## Couple the original receiver to a finite-species quantum clock

The finite-tube source determines a stress operator as well as a variance. We reconstructed the thermofield annihilation rows through the original finite two-boundary switch and projected the centered tube stress through the same clock kernel. In each independent real angular sector, a weight vector $h_i$ at read time $i$ defines

$$
Z_i=a^\dagger P_i a^\dagger+aP_i^*a+a^\dagger N_i a,\qquad
P_i=(F^{\mathsf T}\operatorname{diag}(h_i)F)^*,\qquad
N_i=2F^\dagger\operatorname{diag}(h_i)F .
$$

The vacuum variance is $v_i=2\|P_i\|_F^2$. The fourth moment in one angular sector is $3v_i^2+16\operatorname{tr}[(P_i^\dagger P_i)^2]+2\|N_iP_i+P_iN_i^{\mathsf T}\|_F^2$. The last two terms add as fourth cumulants over the independent angular sectors. The vacuum zero-, two- and four-particle components of $Z_i^2\Omega$ give these terms directly. A separate oscillator Fock calculation tests both the fourth moment and the ordered overlap. Clock moment and receiver implementation ([archive reference 29](#research-archive-29)) · [Original finite-tube kernel](btz-local-detector-and-quantum-backreaction.md#stress-fluctuations-from-the-btz-supporting-field)

At the middle clock, put $X=\xi\sum_{\alpha=1}^K Z_{i,\alpha}$ with $\xi=4\pi G_3r/A$. The joint shift is $U=\exp(-i P_{\rm aff}X)$, where $P_{\rm aff}$ is the signal's scaled affine momentum. This keeps the supporting state through the interaction. Tracing it out gives exactly the mixture of translated inputs under the spectral law of $X$. The original three-oscillator bank, clock map, compact emitter and flagged measurement then act on that input. The reduction uses a single finite-tube clock operator as an eikonal displacement on the regulated mean geometry.

### Bound the finite-species correction in the actual receiver

Let $v,\mu_4$ be the middle-clock variance and fourth moment of one species. The standard deviation of $X$ is $\sigma=\xi\sqrt{K v}$. Normal approximation in Wasserstein distance and the momentum spread $\Delta p$ of the compact emitter give a trace-distance bound for the fixed receiver Choi state,

$$
d\ \leq\ 3\,\Delta p\,\sigma\,\frac{\sqrt{\mu_4}}{v\sqrt K}.
$$

The pure input orbit has trace-distance speed at most $\Delta p$ under affine translation, and the actual flagged instrument is contractive. A conditional-entropy continuity bound with a two-dimensional reference turns $d$ into a rate penalty. The same input bound controls the purity of the supporting state after the controlled shift, when its thermofield purification is retained. [Normal approximation](https://dornsife.usc.edu/larry-goldstein/wp-content/uploads/sites/221/2023/06/mzb.pdf) · [Conditional entropy continuity](https://arxiv.org/abs/1507.07775)

A second bound uses the receiver's own finite response rather than an entropy continuity estimate. For the full-rank Gaussian reference Choi state $\rho^\circ$, take $L=\log_2\rho^\circ-\mathbb I_R\otimes\log_2\rho_B^\circ$. Relative entropy data processing yields $I_c(\rho)\geq\operatorname{tr}(L\rho)$ for every normalized flagged Choi state. At the finite affine momentum grid the scalar response $h(s)=\operatorname{tr}(L\rho(s))$ is a finite Fourier polynomial. The frequency indices are momentum differences, since the input is one particle. Its terms can be averaged against the finite-species characteristic function with a uniform error. If $\phi(t)$ is the one-species characteristic function, then

$$
\begin{aligned}
|\phi(t)-e^{-v t^2/2}|&\leq |t|^3\sqrt{v\mu_4}/6 + t^4v^2/8 ,\\
|\phi(t)|^2&\leq 1-vt^2+(2\mu_4+6v^2)t^4/24 .
\end{aligned}
$$

The second inequality applies the cosine bound to the difference of two independent spectral draws. When raising the characteristic function to the $K$th power, the modulus bound damps the per-frequency Taylor error at frequencies that the receiver barely sees. The raw report retains the error sum weighted by the detector's Fourier coefficients.

The same witness also gives a distribution-free test. Fit a quadratic $a+bs/\sigma+c(s/\sigma)^2$ below $h(s)$ on the real line. Inside the numerical interval the Fourier second-derivative bound controls the interpolation margin. Outside it the minimum eigenvalue of $L$ bounds $h$ and the fitted quadratic decreases toward both tails. Thus $a+c$ is a rate lower bound for any centered one-clock law with the same variance, including correlated source species if their joint variance is held fixed. The finite-copy and variance-only tests use the same locked receiver. The two-copy spectral bound and the Fourier interpolation margins apply at the regulated grids.

| Opening and tube radius | Species count | Finite-species rate lower bound across source grids | Variance-only lower bound across source grids |
| --- | ---: | ---: | ---: |
| $A=10^{-8}$, $r=1.08$ | $10^{11}$ | 0.102388–0.102414 | 0.070726–0.070765 |
| $A=10^{-6}$, $r=1.20$ | 316,227,766 | 0.010835–0.020027 | −0.449827 to −0.437179 |

Rates are in qubits per independently prepared use with erasures included. The fourth-moment ratio $\sqrt{\mu_4}/v$ is 4.108 on the weak-opening fine grid and 4.812 on the stronger fine grid. The direct receiver witness bounds the absolute finite-species correction by $4.02\times10^{-7}$ and $2.66\times10^{-5}$ bits across the respective source refinements. For the stronger arm the more general entropy-continuity bound is too large to establish a positive sign. For the weak arm, the supporting state's purity after the joint shift lies within $3.64\times10^{-5}$ of the Gaussian estimate 0.73866 on the fine grid. With the thermofield purification included, this shows entanglement of the signal and source in the joint unitary model. The variance-only witness uses the covariance of the single clock read and guarantees a positive weak-opening rate even without a Gaussian shape or independent species. The negative variance-only bound in the other arm leaves that broader claim unresolved. Finite-species Choi, Fourier and source moment records ([archive reference 30](#research-archive-30)) · Initial continuity and interval witness calculation ([archive reference 31](#research-archive-31))

### Compare the two clock orderings

We also retained the complex clock Wightman matrix at nine times across the receiver's switch. Its imaginary part is the vacuum expectation of the unequal-time commutator divided by $2i$. A separate coherent timing experiment compares the two source kicks at the opposite ends of the switch window for the same affine carrier momentum. It evaluates $\langle e^{+itZ_j}e^{-itZ_i}\rangle^K$ and the reversed ordering, with $t=\xi p$. Classical random time labels would give identical answers in the two orders. The ordered exponential of each quadratic sector induces a Bogoliubov transformation. Its upper block gives the vacuum overlap with the normal-ordering phase removed. To retain precision, compute $e^Le^R-I$ as

$$
\int_0^1 e^{sL}(L+R)e^{sR}\,ds .
$$

Factoring the small generator difference before multiplication avoids subtracting two almost equal displacement matrices. Matrix-exponential and logarithm tail bounds control truncation of the regulated calculation. With scaled carrier momentum 419, reversing the order changes the phase by magnitudes $(8.12$–$8.32)\times10^{-9}$ radians in the weak arm and $(1.690$–$1.721)\times10^{-5}$ in the stronger arm across the two source grids. The largest analytic truncation bound on a phase difference is $1.40\times10^{-12}$ radians. Independent finite Fock checks validate the overlap formula in both orders. This detects noncommutativity of two source-derived clocks in a separate timing protocol. The full time-ordered receiver and support dynamics on the evolving metric remain open. Ordered and reversed quantum clock records ([archive reference 30](#research-archive-30))

## Carry the quantum clock through the full oscillator switch

The same regulated BTZ receiver now admits a finite-species bound with a different source operator at every native oscillator kick. The compact emitter, oscillator gaps, coupling, timing bank, and mean geometry retain their previous calibrations. Each kick includes both particle-preserving and counter-rotating terms. The clock now changes the phase of the current and the speed that determines the aperture. Time-ordered source and receiver implementation ([archive reference 32](#research-archive-32))

### Resolve the retarded clock between sample times

Write the nominal ray as $z'(s)=b(z(s))$ and the finite-tube source window, including its quadrature weight, as $W(U)$. All source nodes lie behind the retarded front throughout the two receiver windows. The native clock weight therefore obeys

$$
\partial_s h(s,U)=b_z(z(s))\,h(s,U)+W(U)[1+A z(s)U]^2.
$$

This fixes the whole clock path in the span of four source weights. At the middle time $s_*$ they can be taken as $h_*$, its derivative, $W\,AU$, and $W(AU)^2$. The integration evolves $h(s)-h_*$ directly. This preserves the small differences before taking any stress contractions. The source count and regulator stay finite, and all operator differences and derivatives use the same angular fields. A separate replay with piecewise-linear retarded weights audits the result. Native retarded clock kernel ([archive reference 33](#research-archive-33)) · Piecewise-linear control ([archive reference 34](#research-archive-34))

### Bound the ordered clock and aperture operations

Let $X_j$ be the collective source clock at the $j$th midpoint and let $P_c=P_{\rm aff}-c$ be total field momentum centered at the prepared carrier. Define $T_j=\exp(-iP_c X_j)$. For the source-dependent aperture we use the ordered kick $T_j^\dagger V_j(s_j+\dot X_j)T_j$, where $V_j(v)$ is the native bilinear kick at velocity $v$ and at the mean position. The translation shifts that position by $X_j$. The speed operator is resolved inside the conjugation, which specifies the ordering when the two operators fail to commute. The final $T_j^\dagger$ acts entirely on the field and source that are traced out of the detector record.

In the moving frame the intervening operators are $T_jT_{j-1}^\dagger$. Telescoping the ordered product bounds the change in the flagged Choi state by its initial-clock error, the sum of the jump errors on the frozen comparison states, and the aperture-speed error. This controls the full detector coupling used in each kick. The affine momentum powers in the bound come from the forward Bogoliubov map at each cut. For a normal-ordered quadratic, the number term on the $n$-particle sector is bounded by $n$ times its one-body norm. Its pair-creation block to sector $n+2$ is bounded by $\sqrt{(n+1)(n+2)}$ times its pair Hilbert–Schmidt norm. Iterating these sector bounds controls $(P_{\rm aff}-c)^r$ through $r=4$ on the prepared one-photon input, including the vacuum excitation produced by the bilinear switch. The forward detector rows also agree with the native pulled-back oscillator rows.

For finite $K$, consider one photon momentum $k$ in the input and one field momentum $p$ just before a clock jump. A Duhamel bound compares the two conditional shifts by applying the clock difference to the source after the two conditional Gaussian transformations. For one real angular sector the clock quadratic has a positive matrix $H$ because its retarded weight is nonnegative. Its symplectic map satisfies

$$
e^{tJH}-I=J\sqrt H\int_0^t e^{u\sqrt H J\sqrt H}\,du\,\sqrt H.
$$

The middle exponential is orthogonal, so the norm of the difference is at most $|t|\|H\|$. The difference quadratic $D$ on that source has mean $\operatorname{tr}[D(SS^{\mathsf T}-I)]/4$. Its linear coefficient is the vacuum commutator, which is retained with its angular cancellations. Bounds on the transformed covariance control the remaining powers of $t$. The norm of the collective difference is bounded by the sum of its one-copy deviation times $\sqrt K$ and its one-copy mean times $K$, with the original geometry scale. Integrating over $p$ uses the propagated optical moment bounds. The estimate allows all occupations in the regulated optical modes. Independent low-mode Fock checks give an exact ordered-jump norm no larger than 0.361 of the source bound and verify the affine momentum inequalities through fourth power.

The native velocity factor is $f_p(v)=v\,\operatorname{sinc}(\alpha p v)^6$. Let $\rho_6$ be the density of the sum of six independent uniform variables on $[-1,1]$. It is even and decreases away from zero. Integrating by parts writes $f'_p$ as the Fourier transform of $-y\rho_6'(y)$, a nonnegative density of mass one. Hence $|f'_p|\le1$ for all real velocities. This bound applies by functional calculus to the source derivative in every kick. A separate quantum-Gaussian comparison uses the same complex clock covariance. Its commutators are central, so the moving-frame displacement commutator contributes an exact extra phase proportional to $P_c^2$. The finite-species and quantum-Gaussian estimates use different source laws and are evaluated separately.

### Results across both source grids

| Opening and source | Finite-species lower bound at finest receiver grid | Quantum-Gaussian lower bound at finest receiver grid |
| --- | ---: | ---: |
| $A=10^{-8}$, medium grid | 0.10158 | 0.10240 |
| $A=10^{-8}$, fine grid | 0.09987 | 0.10238 |
| $A=10^{-6}$, medium grid | Inconclusive | 0.00347 |
| $A=10^{-6}$, fine grid | Inconclusive | 0.01261 |

Rates are in qubits per independently prepared use with erasures counted. The three receiver bands use 160, 264, and 384 positive affine momentum modes and 480, 960, and 1536 kicks. The weakest finite-species lower bound across all six weak-opening configurations is 0.09987. The largest bound on their trace distance to the finite-species frozen-clock reference is $2.335\times10^{-4}$. On the finest receiver grid the forward oscillator rows agree with the original backward reconstruction within $1.3\times10^{-15}$. The four-operator weight agrees with direct retarded quadrature within $2.3\times10^{-10}$ in maximum absolute quadrature-weight units. The original piecewise-linear replay also retains a positive finite-species weak-opening rate. Fine source refinement ([archive reference 35](#research-archive-35)) · Medium source refinement ([archive reference 36](#research-archive-36)) · Comparative piecewise-linear replay ([archive reference 34](#research-archive-34))

In the stronger opening, the finite-species propagation bound reaches the trivial trace-distance bound. The Gaussian comparison retains the source commutator and gives a valid positive rate in its own operator model. Establishing that rate at finite species count needs a tighter estimate of the quadratic source change after the conditional shifts. The ordered receiver studied here uses the finite-tube stress and linear optical response at the regulated mean metric. The nonlinear evolution of the metric sourced by the whole quantum assembly remains separate.

## Reverse two clock interactions through the frozen BTZ bank

Use the previously measured complex covariance \(C_{ab}=\langle X_aX_b\rangle\) at the early, middle and late clock windows on both saved source grids. Keep the projected mean ray map, compact sender, three oscillator centers and switch fixed. In this two-window pilot the source displacements act on the incident affine-momentum packet before Bob's switch. The central quantum-Gaussian model takes \([X_a,X_b]=2i\operatorname{Im}C_{ab}\). The two operations, at incident momentum \(p\), are

\[
U_F(p)=e^{-ipX_m}e^{-ipX_j}e^{ipX_i},\qquad
U_R(p)=e^{-ipX_m}e^{ipX_i}e^{-ipX_j}.
\]

Both have the same net displacement \(X_m+X_j-X_i\). Its variance is \(s^{\mathsf T}\operatorname{Re}C\,s\) for \(s=(-1,1,1)\) in early, middle, late order. The two Weyl products differ in the quadratic phase multiplying the same random translation. Writing \(\alpha_0=\operatorname{Im}(C_{mi}-C_{mj})\) and \(b=\operatorname{Im}C_{ij}\), the phase factors are \(e^{ip^2(\alpha_0-b)}\) and \(e^{ip^2(\alpha_0+b)}\). The classical control uses the same three-window mean and symmetrized covariance with commuting clock variables. The two classical orders give identical outputs. At the archived carrier \(p=419\), the Gaussian reversal phase agrees with the independently archived finite-species phase to \(9.1\times10^{-18}\) radians at the weak opening and \(1.3\times10^{-11}\) at the stronger opening across the two grids. This compares the source at one carrier. The bank computation below uses the central Gaussian model across the packet. Archived covariance and finite-species carrier phase ([archive reference 30](#research-archive-30)) · Reversal implementation ([archive reference 37](#research-archive-37))

Evaluate the incident current power on the archived ray before the detector couples. Use its centroid over the common finite clock window as the arrival read. Drive the original pulled-back oscillator rows with each phase-weighted packet. The Choi output retains each timing bin, detector vacuum noise and the erasure block. A separate centered chirp probe gives the local response to \(p^2\) at the common phase and predicts the reversal without fitting either output. The most resolved runs use 1,024 affine modes, 3,600 midpoint kicks and 81 jitter quadrature nodes.

| Opening | Earlier arrival centroid in forward order, model-time units | Forward minus reverse one-particle receipt | Relative qubit phase with coherent opposite orders |
| --- | ---: | ---: | ---: |
| \(A=10^{-8}\), radius 1.08 | \(2.26\)–\(2.32\times10^{-10}\) | \(+(1.85\)–\(1.90)\times10^{-10}\) | \(-(6.16\)–\(6.31)\times10^{-9}\) rad |
| \(A=10^{-6}\), radius 1.20 | \(4.07\)–\(4.22\times10^{-7}\) | \(+(2.54\)–\(3.00)\times10^{-7}\) | \(-(1.51\)–\(1.53)\times10^{-5}\) rad |

The ranges span the two source grids. The erasure change is the negative of the receipt change. At the stronger opening, the 384-to-1,024 mode replay changes the coherent phase by less than \(8\times10^{-9}\) radians and leaves its sign intact. The chirp forecast differs from the direct coherent phase by less than \(6\times10^{-13}\) radians on all twelve rows. Applying the same order to both symmetric logical rails leaves their relative output phase below \(3\times10^{-16}\) radians. Applying opposite orders to coherent rails adds a phase reference. Swapping those assignments reverses the phase, with a trace distance of \(7.89\)–\(8.04\times10^{-6}\) between the complete flagged channels at the stronger opening on the finest receiver grid. Twelve Choi panels and differential predictions ([archive reference 38](#research-archive-38))

The zero-offset quadrature reports the same value on both assignments, since their coherences are conjugates. A quarter-turn reads the missing imaginary component. Base-109 tick 27 retains 99.9896% of the ideal quadrature contrast. Two-setting controls at 107 and 113 perform comparably. Assigning zero to erasures and measuring the logical Bell quadrature gives a shot-noise-only estimate of roughly \(10^{11}\) independently prepared uses per order for a five-standard-deviation comparison at the stronger opening. This pilot reuses the archived mean ray and port timing. Independent radar and focusing data for the same loaded preparation, and the finite-species reversal through the full interacting switch, are the outstanding physical comparisons. Exact phase reads and Choi weights ([archive reference 38](#research-archive-38))

### Check ticks 27, 54, 81 and 109 with the chaos solver

Let \(c=\langle00|J|11\rangle\) be the timing-summed success coherence. The exchanged rail assignment gives \(c^*\), so their difference at a phase tick \(k\) is \(2\sin(2\pi k/109)\operatorname{Im}c\). The delay Jacobian from the existing chaos solver reproduces this read on all twelve archived Choi panels. The raw contrasts below use the strongest opening on the finer source grid and the 1,024-mode receiver.

| Tick | Signed fraction of ideal quadrature | Forward minus reverse read |
| ---: | ---: | ---: |
| 27 | \(+99.9896\%\) | \(-7.85633\times10^{-6}\) |
| 54 | \(+2.8818\%\) | \(-2.26427\times10^{-7}\) |
| 81 | \(-99.9066\%\) | \(+7.84981\times10^{-6}\) |
| 109 | \(0\%\) | \(0\) |

The 27-step rotation falls short of a quarter-turn by \(\pi/218\). Repeating that rotation twice approaches the half-turn, and repeating it three times approaches the opposite quadrature. Tick 109 duplicates tick zero on the original dial and gives a rank-one two-read system. The four requested ticks together have minimum gain 0.701996 at equal total shot budget, compared with 0.701993 for ticks zero and 27. On a different, \(109^2\)-period phase dial, tick 109 would recover 5.7612% of the ideal contrast by the same formula. All receiver quadratures and rank checks ([archive reference 39](#research-archive-39))

The phase-clock QR rates are below \(4\times10^{-17}\) per tick. The order-dependent momentum phase induces a canonical shear, and its repeated tangent map has exactly zero QR rates with at most linear singular stretching. The positive cat-map control gives a rate of \(+0.9565\) per step at step 109. For the actual switched receiver, compose eight chronological tangent blocks on each of the 160- and 384-mode optical grids. The reconstructed field rows agree with the native pullback within \(1.8\times10^{-15}\). The largest singular gain over one full switch is 1.0955 in the weak opening and 1.0529 in the stronger opening on the fine optical grid. The forward, reverse and classical gains agree within \(7\times10^{-16}\), as expected for the same switch preceded by orthogonal input phases. These are finite switch gains. Existing chaos solver ([archive reference 40](#research-archive-40)) · Native tangent implementation ([archive reference 41](#research-archive-41)) · Raw tangent spectra ([archive reference 39](#research-archive-39))

At carrier momentum 419, the normalized squared commutator of the two Weyl clock kicks reaches \(2.86\)–\(2.96\times10^{-10}\) at the stronger opening and is zero in the commuting control. The archived covariance determines that smooth window dependence through \(4\sin^2[p^2\operatorname{Im}C_{ij}]\). This is the order-sensitive phase measured by the quadrature. The tangent checks show no exponential instability attributable to changing the clock order in this model. Weyl commutators across the sampled source windows ([archive reference 39](#research-archive-39))

## Coherent radar with an independent loopback

For receiver and radar phase audits retain all four mirrored coordinates. The I/Q sign combinations \((+,+),(-,+),(-,-),(+,-)\) use ticks 14, 41, 68 and 95 on the 109 dial. Tick pairs \(14\leftrightarrow95\) and \(41\leftrightarrow68\) are exact conjugates. At a nominal phase tick \(k\), also check \(-k\bmod109\). Keep the four quadrature reads \(0,27,54,81\) when checking the clock axes, with 109 marking a full return. In the twelve archived BTZ panels the coherent reconstruction agrees with all four measured phase combinations within \(1.7\times10^{-16}\), including the sign flip of each conjugate contrast. The four-coordinate design recovers DC offset and complex amplitude together, with condition number 1.425. The oriented curvature radar separately keeps its four spatial directions \(u\pm n_+\) and \(u\pm n_-\) as labelled readings. Four-coordinate BTZ replay ([archive reference 42](#research-archive-42)) · [Four-arm curvature observer](ads4-abjm-null-radar-ricci.md#calibrate-the-scale-with-a-central-clock)

The bench radar model sends a stepped complex tone along a target path and a loopback on the same electronics. At frequency \(f\), the return has a common transfer \(G(f)\) times the target-path response. Decode both with the four phase coordinates, then divide the complex echo by the measured loopback. Two planted cases with round-trip and port delays \((27,13)\) and \((33,7)\) produce the same raw echo within \(2.6\times10^{-14}\). The loopback recovers the round-trip delays as 27 and 33. The decoder uses normalized delay samples. A calibrated propagation speed and physical time unit convert a round-trip delay to range. Radar implementation ([archive reference 43](#research-archive-43)) · [Coherent time-of-flight ranging](https://www.nist.gov/publications/rapid-and-precise-absolute-distance-measurements-long-range)

The coarse frame has 109 tones at \(f_k=k/109\). It folds echo delays 27 and 136 into the same bin. Shift the second frame by \(s/109^2\) at every tone. Undo the known low-digit phase and solve the two-frame inverse for both delay digits. With \(s=54\) or \(-54\) the condition number is 1.0145. The one-tick comparison has condition number 69.39. All three schedules found both planted delays in 64 of 64 seeded cases at 0.02 additive amplitude noise per phase sample. The median of the two echo amplitudes' maximum absolute error was 0.0496 at one tick, 0.00194 at \(+54\) and 0.00210 at \(-54\). These trials use the declared 218-sample window and two sparse echoes. The greater gain appears in the amplitude reconstruction. Raw delay cases and both companion signs ([archive reference 42](#research-archive-42))

The software ranging prototype and the four-arm curvature radar test different pieces of the receiver experiment. The bench model tests whether the timing reference separates propagation delay from port delay. The earlier endpoint replay shows that a live ordinary relay can reproduce a complete complex boundary return, so path attribution needs independent geometry or an independent route constraint. The native curvature solver reproduces the independently clocked four-arm cylinder reference and a Ricci-flat control. Ordinary relay controls ([archive reference 44](#research-archive-44)) · [Curvature radar benchmark](ads4-golden-radar-fourier-completion.md#recover-the-real-wavefront-spectrum)

## Run the radar and focusing test on the evolving BTZ receiver

The classical finite-width receiver supplies the matter fields and the metric throughout the same preparation. Send radial test rays from its station at \(x=1.120\) to passive, fixed-radius reflectors at \(x=1.075\) and \(1.165\). Read the return on the station's proper clock at four launch times. The center-to-mirror and mirror-to-center legs retain their respective radial signs and independent affine normalizations. For each calculated delay the phase simulator uses three stepped-tone frames with companion ticks \(0,+54,-54\), a common electronic loopback, and the four I/Q mirror ticks \(14,41,68,95\). It also records the earlier settings with their conjugates \(27/82,54/55,81/28,109/0\). The phase read uses ideal coherent tones and a fixed reflection amplitude. Gravity radar implementation ([archive reference 45](#research-archive-45))

For the focusing read, put \(v=Ae^{-\delta}\), \(N=\sec x\sqrt{A}e^{-\delta}\), and let \(u\) label each characteristic by the emitter's proper time. The outgoing or incoming radial characteristic has \(dx/dt=s v\) for \(s=\pm1\). Neighboring launch times estimate \(u_x\) at the far end. This gives \(dr/d\lambda=-r_x(v/N)^2u_x\) using \(k=-\nabla u\), with unit local frequency at launch. Independently integrate the matter prediction along the central ray. In circular symmetry the angular separation is proportional to \(r\), so the radial null focusing equation is

$$
\Delta\left(\frac{dr}{d\lambda}\right)
=-\int r R_{kk}\,d\lambda
=-\kappa\int r k^t v^2\sum_i(\Pi_i+s\Phi_i)^2\,dt .
$$

The central ray's affine weight follows from transporting its emission-time gradient. The endpoint slope is reconstructed independently from the neighboring rays. The scalar potential and cosmological term drop out of the null contraction. [Circular Einstein evolution](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.62.124012)

On the finest grid all eight round trips are shorter with the evolving metric than with the same initial metric held fixed. The differences span \(9.74\times10^{-5}\) to \(1.317\times10^{-3}\) in station proper time. The largest change moves by \(2.27\times10^{-7}\) between the last two grids. Switching off the signal–meter coupling gives zero meter receipt and retains most of the echo-time shift and focusing. The change from switching alone has both signs and reaches \(3.20\times10^{-5}\) in proper time. With the switch active the evolving station records \(5.75459\times10^{-4}\) in meter mass units on the same trajectory. Clock, switch and meter rows ([archive reference 46](#research-archive-46))

All 16 legs on the evolving fine grid lose affine radius slope, by magnitudes from \(4.14\times10^{-4}\) to \(1.277\times10^{-2}\). The geometry and stress calculations agree to 0.0045% relative RMS across the legs. The largest absolute discrepancy drops from \(1.47\times10^{-5}\) at 320 cells to \(2.48\times10^{-6}\) at 640 and \(8.96\times10^{-7}\) at 1280. The frozen metric with time-evolved stress gives a discrepancy of \(8.87\times10^{-3}\). Flat space and vacuum BTZ both have null focusing below \(1.5\times10^{-11}\) in the calculation. Vacuum BTZ has nonzero scalar curvature with \(R_{kk}=0\), so the null read here is sensitive to the matter projection. All ray legs and negative controls ([archive reference 46](#research-archive-46))

The decoded delay agrees with the station clock to floating-point precision, and independent replay of all named mirror settings agrees within \(4.5\times10^{-16}\) in normalized phase-read amplitude. A conformal factor \(\Omega=1+3(x-x_{\mathrm{station}})^2\) supplies an exact ambiguity for this timing observer. The radial characteristics survive the rescaling and \(\Omega=1\) at the station fixes its clock. Angular separations scale by \(\Omega\) and affine parametrization changes, so the largest affine-slope change between the two geometries is 0.213. The simulated delays of the twin match within \(1.71\times10^{-14}\), and its raw phasor reads match within \(8.32\times10^{-12}\). This control tests recovery from timing and fixed reflection amplitude. The evidence covers the classical material receiver and exterior test rays. A joint radar and focusing read through the finite-species quantum bank on an evolving metric remains open. Raw phase reads ([archive reference 47](#research-archive-47))

## Measure order-odd focusing on the same clock preparation as Bob

Use the exact finite-tube quadratic observables underlying the earlier three-clock phase replay. Prepare the same packet and supporting vacuum on both arms. At fixed signal momentum \(p\), apply the two endpoint orders with the same midpoint kick. The canonical generators in each species are \(B_i=JH_i\) for \(Z_i=R^{\mathsf T}H_iR/2-\operatorname{tr}(H_i)/4\). Set \(t=\xi p\), \(S_F=e^{tB_m}e^{tB_j}e^{-tB_i}\), \(S_R=e^{tB_m}e^{-tB_i}e^{tB_j}\). The support covariance difference is exactly \((S_F S_F^{\mathsf T}-S_R S_R^{\mathsf T})/2\) for each finite Gaussian sector. Its leading term is \(t^2([B_i,B_j]+[B_i,B_j]^{\mathsf T})/2\). A finite Fock reference verifies the sign and normalization. Compute the carrier response by forming the commutator from \(e^{tB_j}-I\) and \(e^{-tB_i}-I\) before multiplying. For the packet-average leading term, use its emitted \(\langle p^2\rangle\). Implementation ([archive reference 48](#research-archive-48))

The independent support stress reads use smooth windows in affine \(U\) over \([0.72,1.7]\), \([1.7,4]\) and \([4,10]\). Convert the integrated support stress contrast to circular affine focusing by \(-8\pi G_3 r\). The scalar part of the clock commutator produces a relative signal phase but drops out of the covariance, so a central-clock model predicts zero support focusing. Also, the exact controlled kicks commute with signal momentum. The integrated signal null energy before Bob is identical in both orders, although finite-window current, Bob's bin probabilities, and the erasure flag can change.

The frozen bank uses the recomputed three-window Wightman matrix with the same optical calibration as before. Its wave-packet channel uses the Gaussian limit of the support. The finite-species carrier overlap and the support covariance remain independent checks of parts of that replay. To estimate the separate metric contribution, use the leading packet-averaged stress difference as prepared initial data in the retarded circular two-stream model. Rescale the small difference, propagate two opposite signs through the mean clock map and an order-even Bob channel, and undo the scale in the central difference. This tests the response of the mean geometry to the prepared post-kick profile. The full simultaneous quantum evolution during the switch still requires a coupled support, metric, signal and detector model.

At the stronger opening \(A=10^{-6}\), forward order gives a more negative support affine slope than reverse order in the first window. The finite-species carrier values are \(-3.80\times10^{-18}\) and \(-1.81\times10^{-18}\) on the two source grids. They agree with the leading commutator term to 0.13% there. The packet-averaged leading values are \(-4.28\times10^{-18}\) and \(-2.03\times10^{-18}\). The two later windows are smaller and switch signs across grids, so the signed finding is localized to the first window in this replay. The weak opening also gives a negative first-window response, of order \(10^{-25}\), with substantial grid dependence. Finite-species support and signed windows ([archive reference 49](#research-archive-49))

On the same stronger preparations, the direct order effect raises Bob's receipt by \(2.54\times10^{-7}\) to \(3.06\times10^{-7}\) per prepared use, with the corresponding decrease in erasure. The coherent two-rail phase has magnitude \(1.51\times10^{-5}\) rad and reverses sign when the rails are exchanged. The four mirrored I/Q settings and the original ticks \(27,54,81,109\) with their conjugates give the expected signed contrasts. The matched commuting clock produces zero reversal. The prepared-stress geometry tangent raises receipt by \(4.85\times10^{-9}\) to \(7.74\times10^{-9}\), about 1.9–2.5% of the direct effect. Both changes have the same sign in this comparison. The first-order metric replay and the direct clock phase give these distinct contributions within the declared model. Flagged Choi states, phase mirrors and retarded clock response ([archive reference 49](#research-archive-49))

The recomputed Wightman matrices agree with their archived inputs to relative error below \(4.2\times10^{-11}\). The earlier floating-point replay subtracted \(I\) after evaluating the exponential and gave unstable carrier values in the weaker panels. Forming the small exponential differences directly stabilizes the leading-window sign across resolutions. Earlier subtraction and unchanged bank records ([archive reference 50](#research-archive-50))

## Compare an oriented loop and Bob on the order-sourced geometry

Keep the prepared stress difference from the same clock-order calculation. Use the two mean sources \(M_F=M_0+\Delta M/2\) and \(M_R=M_0-\Delta M/2\), with the common nominal source for the order-even part. The circular two-null-dust solution uses \(\alpha=\arctan U,\ \beta=\arctan V\). With \(u=-\cot\alpha/A\) and \(v=\tan\beta/A\), the radial metric and outward-oriented boost connection are

$$
ds_2^2=-\frac{4\,du\,dv}{(v-u)^2},\qquad
\omega=\frac{du+dv}{v-u},\qquad
d\omega=\frac{2\,du\wedge dv}{(v-u)^2}.
$$

The source changes the circular radius function and the clock map. The radial-time metric in this chart is identical in both orders, hence every fixed-coordinate loop is exactly order-blind. The relational radar instead places the station and the two mirrors at the same areal radii in both preparations. Each launch uses a common incoming affine label \(v\), fixed by the nominal right-clock calibration before the perturbation. For each path, trace the two null legs at constant \(u\) or \(v\), and close the loop along the station. Compute the signed rapidity from the connection integral and independently from the flux of \(d\omega\). The difference between the two orders measures a change in the area enclosed by the relational loop. As an isometry control, changing only the accumulated source moment \(M_0\) with the opposite stream absent translates both scaled null coordinates and leaves the loop rapidity invariant. [Original radial metric and source](btz-local-detector-and-quantum-backreaction.md#transport-the-finite-momentum-state-with-its-tails) · Implementation ([archive reference 51](#research-archive-51))

Use the same two sources to evolve the right boundary clock, anchored at the common pre-source value \(V=-3\). A variational equation propagates the small order difference before rounding it into the two Bob clock maps. Bob's causal switch, oscillator coupling and Gaussian source calibration are common across arms. Each receiver consumes its own order and its corresponding clock map. The output keeps timing bins, reference coherence and erasures. The coherent two-rail phase check uses the common-geometry reference with all four mirrored I/Q reads, since superposing these mean geometries would require a joint quantum geometry. This test conditions the geometry on the leading order-odd prepared stress. It leaves the simultaneous quantum stress and metric evolution during Bob's switch open.

On both source grids and all three launches at \(A=10^{-6}\), forward minus reverse increases the inner-loop boost by \(1.30\)–\(1.81\times10^{-17}\) and decreases the outer-loop boost by \(0.844\)–\(1.18\times10^{-17}\). Both changes reduce the boost magnitude. The round-trip proper time drops by \(5.48\times10^{-17}\) to \(1.57\times10^{-16}\). The contrast changes sign upon reversing the loop orientation. The connection and curvature integrations agree to below \(3\times10^{-42}\) in the 45-digit replay. These quadrature checks concern the specified radial metric, while the spread between source grids sets the visible sensitivity of the prediction. The weaker opening gives the same signs with boosts of order \(10^{-25}\). The static vacuum calculation reproduces the original inner and outer benchmarks. Loop vertices, timing and curvature integrals ([archive reference 52](#research-archive-52))

On the matching stronger preparations Bob's receipt rises by \(2.59\)–\(3.13\times10^{-7}\) per prepared use. The part attributable to the mean clock geometry is \(4.85\)–\(7.74\times10^{-9}\), or 1.9–2.5% of the receipt change on the common geometry. The full flagged Choi trace distance is \(9.73\)–\(9.92\times10^{-7}\). The commuting clock has zero flagged difference, and the common-geometry coherent test reproduces the four mirrored phase contrasts. The shared baseline ray agrees with the archived ray to \(1.1\times10^{-7}\) in the scaled affine label. The order difference is evaluated by the variational solve rather than subtracting two independent baseline integrations. Tightening the solver changes that differential label by at most \(3.2\times10^{-24}\) in the stronger runs. Native paired Choi records and clock checks ([archive reference 52](#research-archive-52))

## Keep the quantum support through every Bob kick

At weak opening \(A=10^{-8}\), use the same finite-tube fields, early and late clock operators and midpoint factor as the previous experiment. Build a finite collective support from the vectors \(X_i|\Omega\rangle\), where \(X_i=\xi\sum_\alpha Z_{i,\alpha}\) is a centered quadratic. The four continuous clock weights, an independent focusing window and the two linear loop weights give seven such vectors. Their Gram matrix fixes the vacuum covariance. Project the number-preserving term onto their one-pair span by the Wick contraction \(2\operatorname{tr}(B_i^\dagger N_j B_k)\) for symmetric pair tensors normalized to unit one-pair norm. Extend these matrices by the collective oscillator algebra at finite occupation. This extension preserves the retained vacuum two- and three-point data. Its higher collective moments and transverse occupations have their own approximation. The reported commutator prediction comes separately from the original quadratic generators before this projection. Joint state solver ([archive reference 53](#research-archive-53)) · Resolved support and counter-rotating solver ([archive reference 54](#research-archive-54))

Prepare both endpoint orders on the same support vacuum, with the middle interaction common to them. Let \(P_f\) be the signal affine momentum still in the field, and \(T_j=\exp[-i(P_f-419)X_j]\) at native kick \(j\). In the physical frame use the relative shift \(D_j=T_jT_*^\dagger\), where \(*\) denotes the midpoint. The applied kick is \(D_j^\dagger V_j(s_j+\dot X_j)D_j\). Bob's absorption changes \(P_f\) while the support remains in the joint state, so the next shift acts on the absorbed and surviving branches with different charges. The velocity and aperture also depend on the retained support operator. The one-photon model uses a spectral speed read inside the unitary. The smaller photon-Fock model keeps the meter operators, both optical rails, and the counter-rotating creation and annihilation terms, with the aperture expanded through first order in \(\dot X_j\). Tracing only after the final kick gives the bin-resolved Choi blocks and erasure. [Native ordered switch definition](#bound-the-ordered-clock-and-aperture-operations)

Focus and loop are read in the same final state as Bob. The focus is the finite-aperture support contribution to the linear affine constraint. The loop contracts the derivatives of the relational boost functional on the common mean radial geometry against the three operator-valued source moments for each mirror. With the full stress tube, both loop weights lie in the four-dimensional clock span, since the source aperture times every quadratic in $U$ lies in that span. Adding the independent focus window gives a resolved rank-five vacuum covariance for that comparison. The loop calculation measures the leading support contribution. The reciprocal switch calculation is a regulated chiral reduction. The full circular matter action, including gravitational stress of the switch material and the nonlinear metric constraint, still needs a joint quantum implementation. [Physical circular-coupling constraint](btz-local-detector-and-quantum-backreaction.md#evolve-a-quantum-geometry-and-test-the-boundary-algebra)

In the first pass, all six combinations of source grid, collective cutoff and optical mesh give a positive receipt reversal near \(2.1\times10^{-10}\) per prepared use. The opening is held fixed during the link-off test and Bob has exactly zero receipt in the one-quantum sector when the mixing is absent. The backward action on the focus differs from the link-off state; its size varies with the support refinement. The focusing contrast itself has opposite signs at retained pair ranks two and three. This fixes the signal direction in the finite receiver and identifies the support approximation as important for the geometric read. First-pass cutoffs, mirror phases and support recoil ([archive reference 55](#research-archive-55))

The five-direction replay matches the balanced vacuum Gram to \(1.4\times10^{-15}\) across its two source grids and gives a forward receipt change of \(2.10\)–\(2.15\times10^{-10}\). Enabling the joint switch increases the common receipt by about \(2.6\times10^{-10}\) relative to the frozen switch, with nearly the same increment in both clock orders. The first-aperture focusing contrast is negative on both grids. Its values, \(-2.16\times10^{-25}\) and \(-1.04\times10^{-25}\), agree in sign and approximate magnitude with the original quadratic commutator in that window. The detector-dependent focusing shift at fixed order has the opposite sign and is larger, ranging from \(3.36\times10^{-23}\) to \(1.47\times10^{-22}\) in the full-span comparison. Resolved source and joint clock results ([archive reference 56](#research-archive-56))

The independent two-rail photon check uses six sampled field momenta and three meter modes per rail. At photon cap three the switch admits about 0.415% three-photon population. The forward receipt difference remains positive at \(3.11\)–\(3.19\times10^{-10}\), around 6% below the cap-one values on that same optical grid. The complete bin-resolved Choi outputs and erasure are retained, and the signed I/Q reads flip on conjugation across all four mirrored settings. The photon cutoff and optical mesh still limit the quantitative comparison to the untruncated native detector. Raw photon cutoff and flagged Choi comparison ([archive reference 56](#research-archive-56))

The initial quantum loop read integrated through the entire stress tube. The mean-geometry loop used $U>0.5$. The recorded order-odd density gives a positive contribution to the first radius moment below that cutoff, larger in magnitude than the negative contribution above it. On the medium grid the two contributions are $+3.41\times10^{-15}$ and $-2.91\times10^{-15}$. Since the inner boost derivative with respect to that moment is approximately $-2.64\times10^{-10}$, the two window choices yield opposite signs. The geometry comparison uses the original radial source cutoff in the loop observable and retains the earlier all-tube result as a separate observer. Prior stress profile and radial cutoff ([archive reference 49](#research-archive-49))

Matching the source window adds one resolved pair direction. In the resulting six-direction replay with the original $U>0.5$ loop window, the forward-minus-reverse inner boost is \(+5.98\)–\(7.69\times10^{-25}\), and the outer boost is \(-3.89\) to \(-5.01\times10^{-25}\). Both signs agree with the order-sourced mean geometry and the native commutator at the same cutoff. Bob's receipt still rises by \(2.10\)–\(2.15\times10^{-10}\), and coupling Bob changes the support focusing by \(3.35\times10^{-23}\) to \(1.48\times10^{-22}\) at fixed order. This is a joint support and receiver evolution in the one-photon optical sector. The counter-rotating calculation keeps the receipt sign through the three-photon cap. The loop test with those optical terms and convergence at higher photon cutoffs remain open. Matched-window run and all mirror phases ([archive reference 57](#research-archive-57))

### Keep photon pairs in the matched-window loop

Use the same six support directions and the same $0.5<U\le500$ loop window with both optical rails and counter-rotating kicks. Each kick preserves photon parity on each rail, including its meters. The two logical inputs occupy the odd-even and even-odd sectors, related exactly by exchange of the rails. Propagate one sector and restore the second when constructing the Choi blocks. A pair can leave one meter excitation on the opposite rail and field excitations on both rails. Include that event in the one-click receipt flag. The earlier full-sector calculation already includes it in the Choi data. Its paired estimator requires a correction to count it. Parity-reduced photon calculation ([archive reference 54](#research-archive-54))

For each geometry operator $G$, also compute $\langle G\Pi_{\rm click}\rangle$ and divide by $\langle\Pi_{\rm click}\rangle$ for the conditional mean. Since the final flag acts on the meters and $G$ acts on the support, the reads commute. Evaluate small forward-minus-reverse differences by pairing the sum and difference of the two evolved state vectors. With Bob frozen, the original quadratic detector has an independent Gaussian solution. It retains the same prepared support superposition, resolves the one-click flag without a photon cap, and gives receipt differences of $(6.05,\,3.13,\,1.93,\,1.90)\times10^{-10}$ at 5, 6, 12, and 96 momentum nodes. The fixed band is $90\le p\le870$, and the time resolution increases in the finer Gaussian panels. Untruncated frozen reference ([archive reference 58](#research-archive-58))

At six momentum nodes and photon cap three, the three-photon population is 0.417% on both source grids. The receipt contrast is $+3.11$ to $+3.19\times10^{-10}$. Averaging over every detector outcome, the inner boost shifts by $+5.82$ to $+7.49\times10^{-25}$ and the outer boost by $-4.87$ to $-3.79\times10^{-25}$. Conditioning on the same one-click flag gives the opposite directions, with an inner shift of $-8.29$ to $-7.28\times10^{-23}$ and an outer shift of $+4.74$ to $+5.39\times10^{-23}$. Coupling Bob shifts the unconditional support focusing at either fixed order by $+5.08\times10^{-23}$ to $+2.19\times10^{-22}$. The receipt contrast itself is already present in the frozen-clock control. Six-mode joint Choi and loop data ([archive reference 59](#research-archive-59))

At 12 momentum nodes on source grid 42 and photon cap three, the receipt contrast is $+1.927\times10^{-10}$. The Gaussian reference at these same nodes gives $+1.925\times10^{-10}$ and its 96-node value is $+1.895\times10^{-10}$. The unconditional inner and outer shifts at 12 nodes are $+7.50\times10^{-25}$ and $-4.88\times10^{-25}$. After one click the respective means shift by $-6.67\times10^{-23}$ and $+4.34\times10^{-23}$. At fixed order, allowing the detector to feed back into the support increases the first-window focusing read. Its shift of the inner-loop mean has opposite signs on the two source grids. These sensitivities belong to the individual observers. The loop reads retain the leading support stress and the nonlinear metric and gravitational stress of the switch material still require their own implementation. Denser joint optical grid ([archive reference 60](#research-archive-60))

At five momentum nodes, raising the photon cap from three to five changes the receipt contrast from $+6.033\times10^{-10}$ to $+6.038\times10^{-10}$ and the unconditional inner shift from $+7.502\times10^{-25}$ to $+7.512\times10^{-25}$. The conditional inner shift moves from $-1.304\times10^{-22}$ to $-1.444\times10^{-22}$. The outer shifts keep their opposite directions. The five-photon population is $2.27\times10^{-5}$ per prepared input. The absolute receipt at cap five is 0.54524, near the 0.54546 of the frozen, uncapped comparison on the same grid. Sampling the affine modes changes the receipt contrast by more than increasing the photon cap from three to five on this grid. This comparison leaves the simultaneous high-momentum-resolution and high-photon-cutoff limit open. Paired photon-cutoff data ([archive reference 61](#research-archive-61))

The coarsest production grid uses four momentum nodes and 72 time steps. The receipt contrast changes sign across photon caps three and five, from $-1.40\times10^{-11}$ to $+2.33\times10^{-11}$. At both caps the unconditional loop directions agree with the denser grids. The conditional directions on this coarse grid reverse relative to the conditional directions at five, six and twelve nodes. The unconditioned loop trends are stable across these tests. The magnitude of the receipt contrast and the geometry among clicks require a resolved receiver. Four-node sensitivity replay ([archive reference 62](#research-archive-62))

The delay Jacobian reproduces the four mirrored reads at ticks 14, 41, 68 and 95 and the pairs $27/82$, $54/55$, $81/28$ and $109/0$. In units of the signed ideal quadrature, the reads at 27, 54, 81 and 109 have coefficients $0.999896$, $0.028818$, $-0.999066$ and zero. The tangent growth rates of this readout rotation are zero to numerical precision. The same solver gives a positive log rate of 0.9565 per step on the golden cat-map control. This tests the phase dial used to read the coherence. Delay and tangent solver ([archive reference 41](#research-archive-41))

## Evolve the circular boundary mass with the material switch

Use the nonrotating circular exterior, with unit AdS radius and the circle circumference fixed by the areal radius \(r=\tan x\). The compact receiver has two identical signal and meter rails \((\Phi_a,\Psi_a)\) and one material clock \(c\). Use the native finite-width receiver potential on each rail and count the clock potential once,

$$
V=\tfrac12 m_c^2c^2+
  \tfrac12\sum_{a=1}^2\left(m_D\Psi_a+g\,\chi(c)\Phi_a\right)^2.
$$

The gate \(\chi(c)\) is a function of a dynamical scalar. Varying the same potential drives the clock, signal and meter and supplies the interaction stress. With \(h\) the two-dimensional base metric, the bulk reduced action is

$$
S=\int\sqrt{-h}\left[\frac{r(R_h+2)}{8G_3}
  -2\pi r\left(\tfrac12\sum_I(\nabla\phi_I)^2+V\right)\right]d^2x .
$$

In particular \(R_h+2=\kappa[\sum_I(\nabla\phi_I)^2+2V]\) with \(\kappa=8\pi G_3\). This equation comes from varying the radius and keeps the angular matter stress. Both the scalar gradients and the switch potential can change the base curvature. Native circular evolution ([archive reference 21](#research-archive-21)) · [Circular Einstein scalar benchmark](https://arxiv.org/abs/gr-qc/0007008)

In polar areal gauge let \(\Pi_I=\dot\phi_I/(A L)\), \(A=1-(M+1)\cos^2x\), \(L=e^{-\delta}\), and \(D=\sum_I[(\partial_x\phi_I)^2+\Pi_I^2]\). The boundary time sets \(L=1\) in the outer vacuum. The radial constraint gives

$$
M'=\kappa r\left[A D+\frac{2V}{\cos^2x}\right],\qquad
(\log L)'=\kappa r\cos^2x\,D .
$$

Fix the inner mass at one. Then \(H=(M_{\mathrm{out}}-1)/(8G_3)=\pi(M_{\mathrm{out}}-1)/\kappa\) generates the classical matter evolution with canonical momentum density \(2\pi r\Pi_I\). Varying the radial mass equation gives
\(\delta H=\pi\int Lr(A\,\delta D+2\,\delta V/\cos^2x)\,dx\).
Thus the same mass that reads the gravitational energy weights the matter equations by the self-consistent lapse. We check this variation by finite differences against the projected native continuum equations, including the \(c\) derivative of the gate.

For the first quantum calculation, use one compact radial mode per field, finite oscillator occupations, and both logical rails. Project \(\chi(c)\) and \(\chi(c)^2\) as separate continuum position multipliers onto the clock basis. Quantize the mass constraint with the anticommutator ordering \(m'+\{s,m\}/2=b\), where \(m=M-1\), \(s=\kappa r\cos^2x\,D\) and \(b=\kappa r[(1-2\cos^2x)D+2V/\cos^2x]\). In a cell the step for each mass matrix element uses the average of the two eigenvalues of \(s\), so it integrates this finite operator equation without expanding in \(G_3\). The four source contributions propagate with the same damping operator. The outer mass generates unitary evolution on the same state that supplies the clock and the meter read. The frozen arm uses the Hamiltonian at zero feedback, with the same matter coupling and state. The link-off arm sets \(g=0\) and retains gravity. Finite boundary Hamiltonian and regulator ([archive reference 63](#research-archive-63))

The station mass now contains meter and interaction operators. In the reported regulator, it can fail to commute with the one-click projector \(P_{\rm click}\). We therefore define the mass after recording the click by \(\langle P_{\rm click} M P_{\rm click}\rangle/\langle P_{\rm click}\rangle\). This is a sequential read of the mass on the post-measurement state. The earlier loop read acted only on the support and commuted with the detector flag.

In the classical check, the 1024-cell boundary-mass increment agrees with the native radial constraint within \(2.35\times10^{-9}\), and the Hamiltonian flow agrees with the projected matter equations within \(2.29\times10^{-5}\) in maximum absolute canonical derivative. A separate evolution computes \(R_h\) directly from the lapse and radial metric using the orthonormal connection, and compares it with the radius-variation matter source. In the station aperture on the 5120-cell grid, the RMS discrepancy is 0.15–0.22% of the source RMS across three sampled times. The coarse results retain much larger curvature errors. Classical refinement and angular equation ([archive reference 64](#research-archive-64))

At \(\kappa=4\times10^{-4}\), the 192-cell quantum calculation gives Bob a receipt probability of 0.345964, compared with 0.346789 on frozen BTZ. The station accumulates \(1.244\times10^{-3}\) less proper time over the common boundary-time interval. Both shifts have the same direction on all six panels. Halving \(\kappa\) at the same radial and occupation cutoffs roughly halves the shifts. The conditional Bell fidelity in the finest radial panel is 0.8939. With the link off, the one-click probabilities are below \(7\times10^{-26}\) across the panels. The maximum norm error is \(5.8\times10^{-15}\), the boundary-energy drift stays below \(6.0\times10^{-13}\), and decomposing the source leaves the Choi blocks unchanged to \(4.4\times10^{-15}\) compared with the undivided run. Resolved quantum run ([archive reference 65](#research-archive-65)) · Undivided control ([archive reference 66](#research-archive-66))

The final station mass increment in the 192-cell run splits into signal, meter, clock and interaction contributions of \(0.0007333,\ 0.001322,\ 0.001483,\ 0.0002479\). These use the bare finite-mode stress and the common gravitational damping. The conditional station mass increment after a click is 0.003995, compared with 0.003786 over all outcomes. The state norm of the mass–click commutator is \(5.12\times10^{-4}\). The local matter-side read of \(R_h+2\) changes from \(-0.00414\) initially to \(-0.00178\) at the final time. The independent metric-side curvature check above is classical. One radial mode per field and top-level populations of about 5–6% limit the quantum comparisons. This exterior model uses the square-mixing material receiver and starts with the signal already in the right patch. Carrying over the original two-sided opening and reversed clock preparation requires a detector with the calibrated derivative response and a radial basis spanning the launch and receiver.

### Use material labels for the derivative receiver

A finite-width covariant derivative interaction is available at the action level. Give the switching material a dynamical radial label \(X\), and define \(f_a=\chi(c,X)\Psi_a\). On the circular base use

$$
S_{\mathrm{int}}=2\pi g\sum_a\int f_a\,d\Phi_a\wedge dX .
$$

Where \(X\) gives monotone material labels, the two-form integrates the signal derivative along each line of fixed \(X\) against the compact material weight. If the lines move, the derivative includes that motion. The two-form is metric independent, so the direct interaction stress vanishes at fixed fields. The matter equations exchange stress with the clock and label fields. For one rail the Euler sources per unit \(2\pi g\) are \(J_\Phi=-df\wedge dX\), \(J_X=df\wedge d\Phi+f_Xd\Phi\wedge dX\), \(J_c=f_cd\Phi\wedge dX\) and \(J_\Psi=f_\Psi d\Phi\wedge dX\). The two components of \(\sum J_I\,\partial_b\phi_I\) vanish by the two-dimensional alternating-product identity, which supplies the local stress balance.

In the polar areal Hamiltonian this term shifts \(P_{\Phi_a}\) by \(2\pi g f_a X'\) and \(P_X\) by \(-2\pi g\sum_a f_a\Phi'_a\). The same circular mass constraint can be used with the mechanical momenta obtained by undoing these shifts, together with stress from the material law for \(X\). This derivation supplies the coupling and the conservation identity. The quantum calculation above uses the square potential, and the derivative receiver still requires a material preparation and matching to the original aperture and multi-bin read.

## Reproduction

The receiver evolution and Ward quadrature ran on Beast CPU. With NumPy and SciPy available, the following commands replay the saved inputs from the workspace root into fresh directories.

~~~sh
code=research/papers/mathematics-of-hidden-information/code
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_circular_quantum_mass.py \
  /tmp/btz-circular-quantum-mass-replay.json
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/receiver_shell_feedback.py \
  "$code/results/btz-complete-affine-feedback/job-28907be1e4fa/report.json" \
  /tmp/btz-receiver-shell-replay
python3 "$code/abjm_ward_charge_projection.py" --out /tmp/abjm-ward-charge-replay
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/receiver_quantum_stress.py \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  /tmp/btz-receiver-quantum-stress-replay --jitter-order 25
python3 "$code/abjm_phase_response.py" --out /tmp/abjm-phase-response-replay
python3 "$code/abjm_stress_family_projection.py" --out /tmp/abjm-stress-box-replay
python3 "$code/abjm_stress_family_continuum.py" \
  --out /tmp/abjm-stress-continuum-replay --power 19 --repeats 16
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/finite_width_receiver_geometry.py \
  --out /tmp/circular-finite-width-replay
python3 "$code/abjm_compact_two_packet_interference.py" --out /tmp/abjm-two-packet-replay
python3 "$code/ads_boosted_weyl_calibration.py" --out /tmp/ads-brane-jacobi-replay
python3 "$code/ads_compact_nonlinear_coefficient.py" --out /tmp/ads-compact-nonlinear-replay
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_quantum_support_clock.py \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-source-noise-projected-medium/job-0a8c1713e55d/stress-and-clock.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  /tmp/btz-quantum-support-clock-replay
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_ordered_support_receiver.py \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  /tmp/btz-ordered-support-replay --clock-span
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_clock_order_bank.py \
  "$code/results/btz-quantum-support-clock/job-c3e760ca18dc/report.json" \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-source-noise-projected-medium/job-0a8c1713e55d/stress-and-clock.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  /tmp/btz-clock-order-bank-replay.json
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_clock_order_phase_chaos.py \
  "$code/results/btz-clock-order-bank/job-3496ad39ef7a/report.json" \
  "$code/results/btz-quantum-support-clock/job-c3e760ca18dc/report.json" \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-source-noise-projected-medium/job-0a8c1713e55d/stress-and-clock.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  /tmp/btz-clock-order-phase-chaos-replay.json
python3 prime-spf-exploration/2026-11-24/endpoint-reflectometry/four_mirror_radar.py \
  "$code/results/btz-clock-order-bank/job-3496ad39ef7a/report.json" \
  /tmp/four-mirror-radar-replay.json
PYTHONPATH=prime-spf-exploration/2026-11-24/endpoint-reflectometry \
  python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_gravity_radar.py \
  /tmp/btz-gravity-radar-replay
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_joint_order_focusing.py \
  "$code/results/btz-source-noise-projected-medium/job-0a8c1713e55d/stress-and-clock.json" \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-quantum-support-clock/job-c3e760ca18dc/report.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  /tmp/btz-joint-order-focusing-replay.json
python3 prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_order_holonomy.py \
  "$code/results/btz-source-noise-projected-medium/job-0a8c1713e55d/stress-and-clock.json" \
  "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
  "$code/results/btz-quantum-support-clock/job-c3e760ca18dc/report.json" \
  "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
  "$code/results/btz-joint-order-focusing/job-2c3ee10b5f0a/report.json" \
  /tmp/btz-order-holonomy-replay.json
for runner in btz_joint_quantum_switch btz_joint_photon_fock
do
  python3 "prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/$runner.py" \
    "$code/results/btz-source-noise-projected-medium/job-0a8c1713e55d/stress-and-clock.json" \
    "$code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json" \
    "$code/results/btz-quantum-support-clock/job-c3e760ca18dc/report.json" \
    "$code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json" \
    "/tmp/$runner-replay.json"
done
~~~

Pass `--matched-loop-only` to `btz_joint_photon_fock.py` with a fresh output path for the rank-six comparison at the original radial source cutoff.

With the same four input files and a fresh output, pass `--matched-photon --photon-modes 6 --photon-steps 128` for the two-grid comparison. The five-photon panel uses `--matched-photon --source-panel medium --photon-modes 5 --photon-steps 104 --photon-cutoffs 1 3 5`. For the coarser check, change those mode and step counts to 4 and 72. The denser optical panel uses `--matched-photon --source-panel medium --photon-modes 12 --photon-steps 128`. For the Gaussian frozen-clock reference, call `btz_frozen_photon_reference.py` with the medium source, clock and pilot arguments followed by a fresh output path.

The supporting-field note contains the input records and reproduction commands for the source covariance and receiver replay. [Source-noise reproduction](btz-local-detector-and-quantum-backreaction.md#reproduction) · Ward quadrature strict preflight ([archive reference 67](#research-archive-67))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/semiclassical-geometry-experiment-proposal.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/btz-complete-affine-feedback/job-28907be1e4fa/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/receiver_shell_feedback.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/btz-receiver-shell-feedback/job-059276e0789e/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/btz-receiver-shell-feedback/job-059276e0789e/preflight.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-matched-fine/job-33796b1a871b/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-cross-refinement/job-8cbf87073832/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-projected-fine/job-9edfeadcf677/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/btz-receiver-quantum-stress/job-816c786576e8/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/receiver_quantum_stress.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/btz-receiver-quantum-stress/job-983bcec65b49/report.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/finite-depth-weyl-recovery.md`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/abjm-ward-charge-projection/job-edc0b520f6c1/report.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/abjm_ward_charge_projection.py`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/abjm-sourced-variance-and-dressed-detector.md`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-phase-response/job-5dba85a047c7/report.json`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/abjm-interacting-stress-family/job-772154aa401b/report.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/abjm-interacting-stress-continuum/job-1f5934b394ba/report.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/results/abjm-interacting-stress-continuum/job-f489de7ff193/report.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/compact-curvature-stress-projection-and-receiver.md`
- <a id="research-archive-21"></a>Archive reference 21 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/finite_width_receiver_geometry.py`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/results/btz-finite-width-receiver-geometry/job-7ae26158d811/report.json`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/compact-curvature-phase-and-material-closure.md#resolve-both-polarizations-of-the-interacting-stress-family`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/results/abjm-timelike-stress-interference/job-8a649dbe2fc1/report.json`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/results/abjm-compact-two-packet-interference/job-5da2f329ce8b/report.json`
- <a id="research-archive-26"></a>Archive reference 26 · `research/papers/mathematics-of-hidden-information/compact-curvature-phase-and-material-closure.md#use-the-same-one-shot-solver-as-maxwell`
- <a id="research-archive-27"></a>Archive reference 27 · `research/papers/mathematics-of-hidden-information/code/results/ads-boosted-weyl-calibration/job-d0c50d280b74/report.json`
- <a id="research-archive-28"></a>Archive reference 28 · `research/papers/mathematics-of-hidden-information/code/results/ads-compact-near-boundary-nonlinear/job-eb083a7eaad2/report.json`
- <a id="research-archive-29"></a>Archive reference 29 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_quantum_support_clock.py`
- <a id="research-archive-30"></a>Archive reference 30 · `research/papers/mathematics-of-hidden-information/code/results/btz-quantum-support-clock/job-c3e760ca18dc/report.json`
- <a id="research-archive-31"></a>Archive reference 31 · `research/papers/mathematics-of-hidden-information/code/results/btz-quantum-support-clock/job-80d0e664a9bc/report.json`
- <a id="research-archive-32"></a>Archive reference 32 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_ordered_support_receiver.py`
- <a id="research-archive-33"></a>Archive reference 33 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_source_noise.py`
- <a id="research-archive-34"></a>Archive reference 34 · `research/papers/mathematics-of-hidden-information/code/results/btz-ordered-support-receiver/job-913d67a3c0ad/report.json`
- <a id="research-archive-35"></a>Archive reference 35 · `research/papers/mathematics-of-hidden-information/code/results/btz-ordered-support-receiver/job-0f2ce137f791/report.json`
- <a id="research-archive-36"></a>Archive reference 36 · `research/papers/mathematics-of-hidden-information/code/results/btz-ordered-support-receiver/job-84275592e002/report.json`
- <a id="research-archive-37"></a>Archive reference 37 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_clock_order_bank.py`
- <a id="research-archive-38"></a>Archive reference 38 · `research/papers/mathematics-of-hidden-information/code/results/btz-clock-order-bank/job-3496ad39ef7a/report.json`
- <a id="research-archive-39"></a>Archive reference 39 · `research/papers/mathematics-of-hidden-information/code/results/btz-clock-order-phase-chaos/job-8dfe28ff5403/report.json`
- <a id="research-archive-40"></a>Archive reference 40 · `prime-spf-exploration/2026-11-22/mills-mask/chaos_solver.py`
- <a id="research-archive-41"></a>Archive reference 41 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_clock_order_phase_chaos.py`
- <a id="research-archive-42"></a>Archive reference 42 · `research/papers/mathematics-of-hidden-information/code/results/four-mirror-radar/job-17fff63272fd/report.json`
- <a id="research-archive-43"></a>Archive reference 43 · `prime-spf-exploration/2026-11-24/endpoint-reflectometry/four_mirror_radar.py`
- <a id="research-archive-44"></a>Archive reference 44 · `prime-spf-exploration/2026-11-24/endpoint-reflectometry/results/summary.json`
- <a id="research-archive-45"></a>Archive reference 45 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_gravity_radar.py`
- <a id="research-archive-46"></a>Archive reference 46 · `research/papers/mathematics-of-hidden-information/code/results/btz-gravity-radar/job-5d21dbce4e03/report.json`
- <a id="research-archive-47"></a>Archive reference 47 · `research/papers/mathematics-of-hidden-information/code/results/btz-gravity-radar/job-5d21dbce4e03/phase_reads.npz`
- <a id="research-archive-48"></a>Archive reference 48 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_joint_order_focusing.py`
- <a id="research-archive-49"></a>Archive reference 49 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-order-focusing/job-2c3ee10b5f0a/report.json`
- <a id="research-archive-50"></a>Archive reference 50 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-order-focusing/job-896fcdcfdb31/report.json`
- <a id="research-archive-51"></a>Archive reference 51 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_order_holonomy.py`
- <a id="research-archive-52"></a>Archive reference 52 · `research/papers/mathematics-of-hidden-information/code/results/btz-order-holonomy/job-740eb09cd10c/report.json`
- <a id="research-archive-53"></a>Archive reference 53 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_joint_quantum_switch.py`
- <a id="research-archive-54"></a>Archive reference 54 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_joint_photon_fock.py`
- <a id="research-archive-55"></a>Archive reference 55 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-92da3a071dbe/report.json`
- <a id="research-archive-56"></a>Archive reference 56 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-05a686304c1a/report.json`
- <a id="research-archive-57"></a>Archive reference 57 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-0625f2f92400/report.json`
- <a id="research-archive-58"></a>Archive reference 58 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-0e2e03ed3d02/report.json`
- <a id="research-archive-59"></a>Archive reference 59 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-0256cbe750f6/report.json`
- <a id="research-archive-60"></a>Archive reference 60 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-ac87b799147a/report.json`
- <a id="research-archive-61"></a>Archive reference 61 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-ae5fa689456f/report.json`
- <a id="research-archive-62"></a>Archive reference 62 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-quantum-switch/job-77c3ef6ada8a/report.json`
- <a id="research-archive-63"></a>Archive reference 63 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_circular_quantum_mass.py`
- <a id="research-archive-64"></a>Archive reference 64 · `research/papers/mathematics-of-hidden-information/code/results/btz-circular-quantum-mass/job-ff21b14fccdd/report.json`
- <a id="research-archive-65"></a>Archive reference 65 · `research/papers/mathematics-of-hidden-information/code/results/btz-circular-quantum-mass/job-9cd44a639b9a/report.json`
- <a id="research-archive-66"></a>Archive reference 66 · `research/papers/mathematics-of-hidden-information/code/results/btz-circular-quantum-mass/job-1c04a813611a/report.json`
- <a id="research-archive-67"></a>Archive reference 67 · `research/papers/mathematics-of-hidden-information/code/results/abjm-ward-charge-projection/job-edc0b520f6c1/preflight.json`
