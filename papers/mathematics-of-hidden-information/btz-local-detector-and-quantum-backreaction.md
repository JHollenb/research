---
title: "Local Quantum Detection and Payload Backreaction in BTZ"
type: experiment-results
status: exploratory-result
date: 2026-11-25
tags: [hidden-information, quantum-transmission, semiclassical-gravity, btz, wormholes]
---

# Local Quantum Detection and Payload Backreaction in BTZ

The first BTZ qubit replay recovered a spectator directly from two selected modes on a late null cut. The follow-up gives the receiver a local field interaction and gives the transmitted quantum a mean stress that sources the geometry. The local probe exchanges amplitude with the spectator only in a finite annulus and its own outgoing field carries the measurement. The payload calculation uses vacuum-subtracted one-particle stress, checks its phase dependence, and reconstructs a mean geometry shared by a qubit encoded in degenerate species. [Earlier qubit result](quantum-information-and-geometry.md#the-btz-quantum-transmission-test)

## A continuum coupling for the receiver

Take two real circular scalar fields of the same mass. The first is the signal $\Phi$ and the second is an independent probe $\Psi$. The apparatus adds the local interaction

$$
S_{\rm int}=-\lambda\int \sqrt{-g}\,\chi(v,r)\Phi\Psi\,d^3x.
$$

The smooth switch $\chi$ has support in $1.55<r<1.97$ and $7.0<v<8.11$ for the original saved metric, where $v$ is the ingoing clock label. The two normal fields $(\Phi\pm\Psi)/\sqrt2$ obey ordinary Klein–Gordon equations with squared masses $m^2\pm\lambda\chi$. Evolving both includes the reciprocal action of the probe on the signal. After the coupling switches off, the receiver reads the one-particle sector of two probe modes. We use the conserved Klein–Gordon flux and an independent adjoint evolution to compute the channel, including the creation terms that can produce false receipts. The interaction is defined in the continuum. The calculations compare three numerical meshes with an explicit finite incoming vacuum on each. [Local measurement model](https://arxiv.org/abs/1810.06512) · Probe solver ([archive reference 1](#research-archive-1))

| Mixing strength $\lambda$ in AdS units | Mean one-particle receipt | Vacuum false receipt | Conditional Bell fidelity |
| ---: | ---: | ---: | ---: |
| 0 | $5.58\times10^{-8}$ | $5.58\times10^{-8}$ | 0.2500 |
| 40 | 0.2894% | $6.60\times10^{-7}$ | 0.9245 |
| 120 | 2.5976% | 0.0246% | 0.9196 |
| 240 | 13.1749% | 4.9703% | 0.7000 |
| 360 | 18.1344% | 15.5910% | 0.4095 |

On the finest mesh, $\lambda=120$ gives a Bell overlap of 0.02389 when failed receipts are counted as erasures. The dephasing control gives conditional fidelity 0.49756 and the probe-off case has zero signal transfer. With those same $\lambda=120$ channel data, an extra heralded filter derived from the measured transfer attenuates the stronger rail. It gives 0.99536 conditional fidelity at 1.2321% receipt. Stronger coupling raises receipt and eventually makes vacuum excitations a major part of the record. This tradeoff is absent from the ideal full-packet receiver. Nine coupling strengths and all meshes ([archive reference 2](#research-archive-2))

## The one quantum changes the geometry

Prepare smooth packets with support in positive frequency, centered near 95 and 170 in a left null clock $w=\log V$. Normalize their two-dimensional span with the continuum Klein–Gordon form. For a one-particle superposition with reduced radial wavefunction $u$, the vacuum-subtracted null stress is $2|\partial_k(u/\sqrt{2\pi r})|^2$ at the launch cut. This follows from the two creation-annihilation contributions to the normal-ordered quadratic field. In circular Einstein gravity, the corresponding first-order focusing on an affine null ray is $\delta r''=-8\pi G_3 r\,\delta\langle T_{kk}\rangle$. The circular, high-frequency outgoing projection has flux $2|\partial_w u|^2$. Inserting that projected flux as a mean stress into the exact transparent two-stream solution gives the geometry and its arrival map for each preparation. Payload code ([archive reference 3](#research-archive-3)) · Two-stream equations ([archive reference 4](#research-archive-4))

The lower and upper carrier basis packets have mean energies **99.11** and **174.34** in the left clock, with rms widths **22.38** and **22.11**. The integrated absolute interference term in the projected flux for the equal real superposition is **58.55%** of the sum of the two basis flux integrals. The frequency qubit can therefore imprint logical phase or populations on the outgoing stress. Solving Einstein's equations separately for each mean stress yields state-dependent geometries. A quantum channel for that encoding requires the metric and inaccessible matter to be treated jointly with the logical input.

With the original opening held fixed, the projected mean packets reach the right boundary across the whole scanned range $10^{-9}\le G_3/\ell\le10^{-4}$. The source-off control does not give complete receipt by the cutoff. At $G_3/\ell=10^{-6}$ the basis states change the affine expansion slope $dr/d\lambda_{\rm aff}$ at launch by $-2.77\times10^{-4}$ and $-4.88\times10^{-4}$. The corresponding projected horizon momenta give $G_3\langle p_V\rangle/r_h\simeq0.84$ and $1.47$. The mean-stream model accommodates these inputs. The horizon momentum diagnostic explains why a small exterior mass jump alone gives a poor estimate of the error from holding the opening fixed. Stress, energy moments, and arrival sweeps ([archive reference 5](#research-archive-5)) · [Perturbative momentum condition](https://arxiv.org/html/1907.13140#S3.SS2)

## Feed the payload into the stress that opens the route

In another preparation we start from a two-sided BTZ thermal state with the early outgoing mean packet and use the original rectangular boundary switch. We evolve an independent supporting field through each packet's induced left mass history and calculate the new leading null stress. This arm uses the packet itself as the load. The earlier saved smooth opening used a heavy ring and has a different reference stress. The comparison here holds the switch fixed and uses a frozen unloaded source control at each load. Feedback code ([archive reference 6](#research-archive-6))

| $G_3/\ell$ | Integrated opening stress before taper | First outgoing boundary label with feedback | First label with unloaded opening |
| ---: | ---: | ---: | ---: |
| 0 | −0.0132720 | 4.37991 | 4.37991 |
| $10^{-7}$ | −0.0116697 | 4.50112 | 4.37991 |
| $10^{-6}$ | −0.00510104 | 5.30151 | 4.37991 |
| $10^{-5}$ | −0.000441049 | 7.95650 | 4.37991 |

At $G_3/\ell=10^{-6}$ the packet reduces the magnitude of the opening stress by **61.6%**. All sampled packet layers still arrive in the mean two-stream model. The table uses the right incoming coordinate at each boundary intersection. The report keeps the clock lapse inferred from the induced boundary metric as a separate observable. Each comparison uses the same null stress projection and late taper. Two mesh and angular-cutoff replays ([archive reference 7](#research-archive-7))

## Match the gravitational load across logical states

Use two degenerate signal species with identical spatial wavefunctions. Store the qubit in which species carries the excitation. The total one-particle stress compressed to the two logical states is a scalar multiple of the identity at each point. Each species contributes the same diagonal expectation, and the off-diagonal elements vanish because the stress is the sum of the two species' stress tensors. Every state of the qubit then sources the same mean geometry. A pair of identical compact probe couplings can collect the two species coherently and supplies a detector for this encoding. Loaded detector solver ([archive reference 8](#research-archive-8))

We built that detector on two of the mean geometries with recalculated opening stress. The logical packet is supplied on the first incoming characteristic of the reconstructed patch. The signal and probe fields evolve there with a smooth interaction in the same annulus as above. The switch time follows the ray calibration for each loaded geometry. The detector measures only the probe fields after the interaction. On the finer $301\times721$ mesh the highest tested coupling gave the following results. Two meshes and full coupling sweeps ([archive reference 9](#research-archive-9))

| $G_3/\ell$ | Mean payload mass jump | Mean probe receipt | Vacuum false receipt | Conditional Bell fidelity | Fidelity after dephasing |
| ---: | ---: | ---: | ---: | ---: | ---: |
| $10^{-7}$ | $7.929\times10^{-5}$ | 0.1820% | 0.000237% | 0.999023 | 0.499674 |
| $10^{-6}$ | $7.929\times10^{-4}$ | 0.9761% | 0.001424% | 0.998917 | 0.499639 |

At the larger load, the Bell overlap counting erasures is **0.009751**. Turning off the detector coupling yields the same one-particle rate as the incoming vacuum and conditional Bell fidelity 0.25. The two meshes agree on conditional fidelity to $1.2\times10^{-5}$ at the largest coupling. These are reference-entanglement results for a local detector on the common loaded mean geometry. The initial condition, quantum state of the homogeneous field on the incoming edges, and coherent collection of the probe modes specify the calculated quantum channel. Loaded Choi blocks and controls ([archive reference 9](#research-archive-9))

## Limits of the loaded quantum channel

For the one-species opening normalization in these runs, $A=2G_3 g/\pi=0.02$ in AdS units. Holding $A$ fixed while reducing $G_3$ increases $g$. The projected carrier momenta are about $8.38\times10^5$ and $1.47\times10^6$ in the old Kruskal coordinate. The product $g(G_3\langle p_V\rangle/r_h)$ is approximately $2.63\times10^4$ for the lower carrier at $r_h=\ell=1$, so making both factors perturbatively small is unavailable under this normalization. This is a scaling obstruction for this preparation and approximation. A larger horizon or many weakly coupled supporting species would define a different regime. Normalization and full tensor scope ([archive reference 10](#research-archive-10)) · [Semiclassical transmission regimes](https://arxiv.org/abs/1907.13140)

The local probe replaces direct access to the signal modes with a smooth compact field interaction and a retained probe state. A physical continuum realization still has to specify the incoming Hadamard state, readout of the probe, and apparatus stress. The loaded calculation includes the quantum payload's mean stress and the response of the supporting field to that mean. It leaves fluctuations of the metric and opening field, the detector's gravitational stress, and genuinely quantum recoil outside the approximation. The energy rms in the payload gives one reason to retain those degrees of freedom in a stronger test. The degenerate-species construction removes logical-state dependence of the mean stress and provides a code for evaluating their remaining effects.

## Audit with a fixed receiver and a weaker opening

The earlier receivers selected modes on a late null cut, with geometry-specific timing in the loaded experiment. The earlier one-species opening also held its strength fixed as gravity varied. We tested both restrictions independently. One experiment fixes the receiver across packet and geometry variations. The other varies the coupling, launch boost, and number of supporting species together, with an independent analytic check on the source. The channel and mean-stream experiments use different geometries and matter models.

The angular correction also changes the original loaded benchmark. Rerunning its two finest settings gives $-0.0122061$ for the integrated unloaded stress and $-0.00499636$ at $G_3/\ell=10^{-6}$. The suppression is **59.1%**, updating the historical $61.6\%$ estimate above. With the corrected mean geometry and the original geometry-matched receiver, the $\lambda=2400$ arm gives **1.0183%** receipt, **0.998874** conditional Bell fidelity, and **0.010171** Bell overlap including erasures. This rerun retains the original detector's geometry-specific timing. Corrected source and detector replay ([archive reference 11](#research-archive-11))

### Fix the receiver before varying the signal

The receiver samples the circular probe field in the radial band $1.988<r<2.012$ through a compact time window centered at station proper time $14.8251$ with half-width $0.2971$. The clock starts at the first metric slice. The nominal geometry predicts the station time and carriers. For each coupling and quadrature convention, one nominal packet supplies the decoder rotation on each mesh. Later rows reuse that rotation across earlier and later launches, narrower and wider packets, carrier drifts, chirps, and a joint variation. They also reuse it at $97\%$, $100\%$, and $103\%$ of the saved metric perturbation and with two finite prescriptions for positive frequency on the incoming edges. The local mixing is applied in the original annulus with the ingoing coordinate switch at $6.94<v<8.11$. Turning mixing off and measuring the spectator directly through the same smearing are separate controls. The aperture uses at least six radial nodes on the finer mesh. The angular zero mode represents coherent collection around the ring. A point receiver would also sample other angular modes, with their associated vacuum noise. Fixed-clock solver ([archive reference 12](#research-archive-12))

Symplectic normalization fixes the commutators and still leaves a choice of which combinations of the field quadratures define particles. With symmetric normalization of each pair, the finer $401\times1201$ run gives the following results. Each tested strength has 54 packet, opening, and vacuum combinations. One-particle receipt includes false receipts. Bell overlap with erasures assigns every failed receipt an orthogonal output flag.

| Mixing $\lambda$ | Nominal receipt | Nominal vacuum false receipt | Nominal conditional Bell fidelity | Nominal Bell overlap with erasures | Conditional Bell fidelity across all cases |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 40 | 0.1268% | 0.00230% | 0.8891 | 0.001127 | 0.1498–0.8913 |
| 120 | 2.3695% | 1.3142% | 0.5449 | 0.012911 | 0.2175–0.5580 |

At $\lambda=40$ all 54 rows retain reference entanglement on both meshes. On the finer mesh the negativity with the failure flag retained ranges from $1.87\times10^{-5}$ to $5.14\times10^{-4}$. This measure is insensitive to the rotation of the recovered qubit and keeps low receipt in the score. With the probe off, negativity is zero and receipt equals the vacuum false-click rate. The nominal direct spectator read has $39.53\%$ receipt with Bell fidelity $0.9977$ on successful receipts. Direct signal access makes a substantial difference on this geometry. The stronger mixer raises receipt and false clicks, and its weakest fine-mesh entanglement is close to zero. All 480 rows with Choi blocks and controls ([archive reference 13](#research-archive-13))

The row-by-row result lets the evaluator know which preparation and background were used. To hide that label, average the unnormalized success Choi matrices of the 48 non-nominal rows with equal weights and put $I_2/2-\operatorname{tr}_{\rm out}J_{\rm success}$ in the orthogonal failure block. For symmetric normalization at $\lambda=40$, the resulting fine-mesh channel has $0.07155\%$ mean receipt, conditional Bell fidelity $0.5908$, and negativity $6.55\times10^{-5}$ including erasures. The coarse-mesh negativity is $4.63\times10^{-5}$. At $\lambda=120$ the pooled negativity is zero on the coarse mesh and $2.74\times10^{-5}$ on the fine mesh. The equal mixture defines one uncertainty model for the tested rows. Unnormalized success blocks ([archive reference 13](#research-archive-13))

A targeted mixture provides a counterexample to uniform robustness. At $\lambda=40$ with symmetric normalization, hold the higher-carrier preparation and coordinate vacuum fixed. Hide whether the opening is $97\%$ or $103\%$ of nominal. A sensitivity search found that weights $0.475$ and $0.525$ make the success Choi block positive under partial transpose on both meshes, with smallest eigenvalues $1.83\times10^{-5}$ and $4.12\times10^{-7}$. The success block is two-qubit and therefore separable in these finite models. The classical failure block is also separable. Each opening by itself preserves entanglement for the same preparation. The selected weights give a counterexample within the simulated channels. The narrow fine-mesh margin leaves its continuum status open. Source Choi blocks ([archive reference 13](#research-archive-13))

With the second normalization convention, which puts the entire commutator correction on the momentum quadrature, the nominal $\lambda=40$ receipt is $9.60\times10^{-8}$ with conditional fidelity $0.8041$. This convention squeezes the readout relative to the symmetric one. Under either convention, the two normalized oscillator pairs are recomputed from the field commutators on each geometry, and the sender projects and orthogonalizes the classical templates anew in each chosen incoming vacuum. The calculation keeps the spacetime smearing fixed and reports a decoder that never fits the held-out packets. A detector with a fixed proper-time Hamiltonian and initial oscillator state would specify physical quadratures across geometries. A continuum test would also require a prepared Hadamard state and a physical code preparation across the vacuum variants. Initial fixed-clock run ([archive reference 14](#research-archive-14))

### Lower the opening together with the backreaction scale

Hold the packet shape in the left clock and set the last launched layer at $V=0.28A$. Its projected horizon momentum then scales as $p_V\propto A^{-1}$. For $K$ identical supporting species the leading mean opening normalization is $A=2G_3Kg/\pi$. Write $G_3\propto A^q$ and $KG_3\propto A^\alpha$, with the AdS radius and horizon radius fixed to one. Then $g\propto A^{1-\alpha}$ and $G_3p_V\propto A^{q-1}$. The lower estimate for the species cutoff length, times an individual center-of-mass energy, scales as $A^{\alpha-1/2}$ for fixed opposing Kruskal momentum. The independent-species prefactor $G_3\sqrt K/A$ scales as $A^{(q+\alpha)/2-1}$. These powers admit a formal window with $1/2<\alpha<1$ and $q>2-\alpha$. This schedule changes gravity and field content together. Keeping $G_3$ and finite $K$ fixed would make the early launch more strongly gravitating as $A$ decreases. The numerical schedule uses $q=2$ and $\alpha=3/4$. The balanced alternative with $\alpha=1/2$ keeps the center-of-mass proxy near $25.65$ across the sweep. [Species and probe bounds](https://arxiv.org/html/1907.13140#S3)

If the opposing momentum grows as $A^{-\beta}$, the proxy scales as $A^{\alpha-(1+\beta)/2}$ and decreases only for $\beta<2\alpha-1$. The estimate $\ell_{\rm UV}\gtrsim KG_3$ is a lower bound on the cutoff length. A small product formed with that lower bound leaves open whether the physical cutoff satisfies the collision constraint. If equally weighted species have the same smeared variance and mean pair correlation $\rho$, their relative RMS stress is multiplied by $\sqrt{1+(K-1)\rho}$ compared with the independent case. A fixed positive correlation would defeat the noise reduction for this scaling if the individual variances remain of constant order. The code scales the mean of a single supporting field. The opposing momentum, connected stress covariance, and repeated interactions remain unresolved. [Assumptions behind the probe and fluctuation estimates](https://arxiv.org/html/1907.13140#S3)

The simulated momentum integrates the profile over the launch interval. The literal unwindowed packet has a finite Killing energy and an infinite affine-momentum moment. To see this, use $w=\log V$ and center the launch profile at $w_0$. Its real, compactly supported Killing-frequency coefficients make $|u'(w)|^2$ even about $w_0$. Finiteness of $\int e^{-w}|u'(w)|^2\,dw$ would imply bilateral exponential decay in weighted $L^2$. The Fourier transform of $u'$ would then extend analytically into a strip. Its compact real-frequency support would force it to vanish identically. The mean-stream replay uses a tapered flux and omits these tails. Packet preparation and taper ([archive reference 3](#research-archive-3))

An explicitly affine-positive packet gives a finite-momentum alternative. In the chiral null model take normalized one-particle amplitude $f_A(p)\propto\sqrt A\,(Ap)^{3/2}\exp(-Ap/k_0+ipA x_0)$ for $p>0$. Its $n$th momentum moment scales as $A^{-n}$ and its mean is $2k_0/A$. The null-energy density is proportional to $[(A/k_0)^2+(V-Ax_0)^2]^{-3}$. For $k_0=209.49$ and $x_0=0.23$, about $1.77\times10^{-5}$ of the integrated affine energy lies outside $0.20A<V<0.28A$. This is a candidate preparation on the complete affine null line. It has tails on both sides and requires a boundary preparation and a transport calculation that include them.

The original uniform angular FFT failed an independent check at small $A$. A continued thermal covariance develops a peak of angular width of order $\sqrt{V}$ on the early characteristic. The FFT repeatedly sampled its center while missing the surrounding shape. At $A=10^{-8}$ its relative error in the integrated unloaded source was about $181$. Integrating Fourier harmonics on the angular cover with nodes concentrated near the peak reduced the same error to $7.11\times10^{-5}$ on the finest mesh. With a smooth switch of the same support and peak amplitude and with the launch rule unchanged, the relative error is $7.36\times10^{-5}$. The table records the latter switch. The last column is the loaded-minus-unloaded difference on a matched mesh divided by the analytic unloaded integral, shown as the magnitude of the suppression.

| Peak opening parameter $A$ | $G_3p_V$ | Species cutoff times individual collision-energy proxy | Relative unloaded source error | Matched source suppression |
| ---: | ---: | ---: | ---: | ---: |
| $3\times10^{-3}$ | 0.1257 | 4.790 | $1.13\times10^{-5}$ | 16.17% |
| $10^{-4}$ | 0.004190 | 2.047 | $2.28\times10^{-5}$ | 0.624% |
| $10^{-6}$ | $4.19\times10^{-5}$ | 0.6473 | $4.46\times10^{-5}$ | 0.00627% |
| $10^{-8}$ | $4.19\times10^{-7}$ | 0.2047 | $7.36\times10^{-5}$ | 0.0000702% |

Both switch profiles give receipt of the full projected mean packet at all four amplitudes on three meshes. Every source-off arm fails to give complete receipt within the simulated window. The matched differences remain small across mesh refinements. At the weakest opening the difference is below the error of either absolute source calculation, so its numerical magnitude relies on correlated discretization error and remains exploratory. Adding the measured difference to the analytic unloaded source is a sensitivity check alongside the direct transported-source calculation. At $A=10^{-8}$ the model calls for $10^{11}$ supporting species and $g=0.01571$. The improved scaling gives a way to reduce the estimates simultaneously. A controlled quantum result requires a prepared continuum state, a detector with a physical readout, and a joint channel that includes opening fluctuations, the payload's backreaction, and the inaccessible degrees of freedom. Original zero-load failure ([archive reference 15](#research-archive-15)) · Matched subtraction with original quadrature ([archive reference 16](#research-archive-16)) · Adaptive quadrature with a rectangular switch ([archive reference 17](#research-archive-17)) · Smooth-switch rerun ([archive reference 18](#research-archive-18))

## Full affine payload and physical oscillator follow-up

### Transport the finite-momentum state with its tails

Prepare an affine-positive chiral mode with dimensionless momentum $k=Ap_V$. Its normalized amplitude is proportional to $k^{7/2}\exp(-4k/419+0.24ik)$. Its full $\langle p_V\rangle$ is $419/A$ and its full second moment is $197506.125/A^2$. The original interval $0.20A<V<0.28A$ omits $5.18\times10^{-7}$ of the affine energy. The full pulse has a negative-$V$ tail with energy fraction $3.20\times10^{-14}$. A compact chiral current source supported in $0.10A<V<0.38A$ creates a normalized one-particle Kraus state with squared overlap $0.99999999977$ with the analytic packet. This is a first-order, heralded preparation on the chiral affine line. It leaves its unconditional preparation probability and implementation at the actual left AdS boundary open. Affine packet and emitter ([archive reference 19](#research-archive-19)) · Three continuum quadrature refinements ([archive reference 20](#research-archive-20))

The outgoing mean stress enters the circular Einstein equations on both signs of $V$. Use $\alpha=\arctan U$ and $\beta=\arctan V$. In the two-null-dust model the radial metric is $-4\,d\alpha\,d\beta/\cos^2(\alpha-\beta)$ and $r=N/\cos(\alpha-\beta)$. The vacuum numerator is $\cos(\alpha+\beta)$. The contribution from the outgoing flux in compact coordinate $\beta$ is

$$
\delta N=-4G_3\int^{\beta}\sin(\beta-b)\cos(\alpha-b)\,{\cal F}_\beta(b)\,db.
$$

The incoming source has the interchanged kernel. These kernels solve the two null constraints and the mixed radial evolution equation. They reduce to three weighted flux moments on each side and extend across $U=\infty$ in the original coordinates. Positive numerator at the two boundary cuts and through the source interval gives an open radial branch. With the opening source off, the left and right boundary numerators have opposite signs for every fixed $V$. Conformal Green functions and field-equation checks ([archive reference 21](#research-archive-21))

The leading source feedback transports the supporting covariance through the outgoing pulse's left mass history, adds the loaded-minus-unloaded source correction to the analytic stationary opening, and solves for the new radius. The mass history runs over a wide launch interval $0.10A<V<0.53A$ and uses the thermal state at the first cut. The geometry itself retains all the analytic tails. With $G_3=0.1A^2$, the strongest tested opening $A=0.003$ loses **16.17%** of the integrated source magnitude under this load. The upper receiving edge shifts from $V/A\simeq0.39587$ to $0.33179$. On the refined replay, the total affine energy outside the verified receiving interval is under $1.8\times10^{-10}$ at all four amplitudes. This is energy weighting on the launch surface. A right observer's energy includes redshift, and the near-zero part of the pulse already has support on the right side. The positivity bound applies to the interpolated source, on the interval delimited by the two roots and endpoint margins in the report. The weakest source correction still relies on matched subtraction and the chosen mass history. The replay accumulates the two source contributions independently to preserve this small correction. Stationary source baseline ([archive reference 22](#research-archive-22)) · Continuous interval and corrected accumulation ([archive reference 23](#research-archive-23))

### Use the same oscillator across opening fluctuations

At a physical receiver in the reduced chiral model, couple an oscillator's fixed canonical coordinate to the derivative field through a smooth proper-clock switch and compact radial smearing. The detector starts in its oscillator ground state. Both annihilation and creation terms enter the bilinear Hamiltonian. The read is an actual oscillator occupation measurement in the model. The two species have identical detector Hamiltonians. The finite frequency calculations compare three cutoffs and clock refinements, with the oscillator commutator checked directly after evolving the detector and field. [Local measurement framework](https://arxiv.org/abs/1810.06512) · Oscillator implementation ([archive reference 19](#research-archive-19))

The reduced quantum opener has a coordinate $X$ and a conjugate momentum. A joint eikonal translation acts as $\exp[-i k(0.4+\sigma X)]$ on a packet of scaled momentum $k$. Tracing out a standard-normal $X$ averages the full detector output over the shifted packets. The unitary also transfers momentum $-\sigma k$ to the opener. For $\sigma=0.012$ its mean recoil is $-5.028$ in conjugate momentum units and its purity after tracing out the payload is $0.2821$. This explicitly models reciprocal quantum recoil in one degree of freedom. The Gaussian opener and its coupling are specified inputs. In particular, the variance does not come from the BTZ supporting-field stress correlations. The eikonal model and the circular mean Einstein solution are separate calculations for the same packet. [Eikonal scattering in traversable-bridge models](https://arxiv.org/abs/1704.05333) · Quantum recoil and detector data ([archive reference 20](#research-archive-20))

A receiver chosen on one nominal pilot gives **74.79%** receipt and **0.99986** conditional Bell fidelity at the nominal fixed opening. Its unconditioned flagged coherent information is **0.4941 bits per prepared use**, a positive rate lower bound for this memoryless channel. Failure events remain in the output. With an opening standard deviation of $0.012$, receipt falls to $39.94\%$ and the flagged channel has zero unassisted capacity by the erasure comparison. With zero imposed translation, receipt matches the vacuum baseline $0.05543\%$ to the numerical precision of the run. The prepared source is present in this control. It still receives no opening in the model. Nominal-pilot search and held-out openings ([archive reference 24](#research-archive-24)) · [Coherent-information coding theorem](https://arxiv.org/abs/quant-ph/0304127)

Three physical oscillators per rail can cover more than one arrival time. All three operate on the same field, and the calculation keeps their joint vacuum covariance. On exactly one stored excitation, the detector returns the species qubit and the occupied timing bin. Other outcomes produce one erasure flag. With fixed spacing $0.10$ in proper-clock units, the bank receives **58.47%** at Gaussian opening standard deviation $0.012$, with **0.1519 qubits per prepared use** as an achievable lower bound. At spacing $0.16$, the bimodal opening at $0.38$ or $0.42$ gives **58.79%** receipt and a lower bound of **0.1634 qubits per prepared use**. Each bank uses the same preselected oscillator coupling, frequency, and switch profile. The rates count false receipts and all erasures and assume independent prepared uses, including a reset of the opener. The wider Gaussian opening at standard deviation $0.025$ gives zero unassisted capacity for the flagged receiver at all three spacings. The unfiltered multimode output remains unevaluated. Timing-bank Choi blocks ([archive reference 25](#research-archive-25))

The survey's opening-bit test and the bank's timing bin label different things. For the older fixed-clock receiver, supplying the actual opening branch and fitting its decoder to the saved Choi block gives $0.8733$ conditional Bell fidelity. Forgetting that branch makes the tested mixture separable, and even the labelled receiver has a success probability below $0.072\%$. In the newer bank, tracing out the timing-bin label after capture changes the Gaussian-arm achievable rate from $0.151903$ to $0.151745$ qubits per prepared use. In the bimodal arm the corresponding rates are $0.163415$ and $0.162027$. Both retain positive coherent information without the timing record. The multi-oscillator apparatus increases capture before any label is read. Branch-conditioned survey replay ([archive reference 26](#research-archive-26)) · Success blocks by timing bin ([archive reference 25](#research-archive-25))

### Derive the receiver clock from the loaded geometry

Taking the conformal boundary limit gives $dt_R=2d\beta/N_R$. Write $z=V/A$ and $B_R=(1+V^2)N_R/(2A)$. The boundary trajectory satisfies $dz/dt_R=B_R$. Integrate from $V=-3$, before the source has reached the right boundary clock, where $t_R=-\log(-V)$ in the unperturbed chart. Run the existing oscillator with this path and its derivative in the chiral current coupling. Its switch is frozen in $s=t_R+\log A$, a schedule known before each amplitude is run. The same preselected nominal hardware receives every stationary and recomputed geometry. The eikonal translation is absent in this replay. The mean metric determines the map. Clock maps on two geometry refinements ([archive reference 27](#research-archive-27))

The bank with spacing $0.10$ gives the following results on the finer grid. Its positive rates apply to the chiral channel on the computed mean geometry. The input is the prepared one-particle code, and the rate includes the receiver's erasures.

| $A$ | Receipt with stationary source | Receipt with recomputed source | Coherent information with recomputed source |
| ---: | ---: | ---: | ---: |
| $3\times10^{-3}$ | 63.63% | 0.4839% | −1.0000 |
| $10^{-4}$ | 62.12% | 67.30% | 0.3344 |
| $10^{-6}$ | 62.06% | 62.11% | 0.2284 |
| $10^{-8}$ | 62.06% | 62.06% | 0.2274 |

The strongest load moves the packet outside the declared clock window even though the circular geometry has a receiving branch. The entire clock map spans launch labels only up to $V/A=0.22831$ in that arm, short of the peak at $0.24$. The three receivers' one-particle probabilities are within $3.0\times10^{-8}$ of their vacuum false-receipt probabilities. Thus a causal passage test and an instrument's capture test can give different outcomes for the same geometry and pulse. This replay uses the calculated mean radial timing and a continuum chiral receiver. It leaves angular channels, the joint quantum fluctuations of the supporting stress, the microscopic left boundary emitter, and the detector's contribution to gravity outside the model. All 72 clock-driven Choi records ([archive reference 28](#research-archive-28))

### Apply the Maxwell coefficient-recovery test and compare bases

The Maxwell and relativity recovery work fits a physical response only after projecting out nuisance responses. Here the affine Einstein constraint is $r_{VV}=-4G_3 F_V$ when $F_V=2\pi r\langle T_{VV}\rangle$ in the chosen affine gauge. The integral $\int F_V\,dV=419/A$ gives a slope jump $-167.6A$ for the adopted $G_3$ schedule. An independent triangular cell integral reproduces the signed second-difference stencil. On 432 cells its maximum discrepancy from independently integrating the radius equation is $1.18\times10^{-11}$ in radius-defect units $4G_3$. A synthetic no-excess run shifted in arrival and broadened by 4% gives a **−10.25%** false load estimate with a single nominal template. Linear projection against shift and width reduces it to **+0.341%**. The nonlinear fit with both nuisances in the forward model recovers the nine injected coefficients with maximum absolute fractional error below $6\times10^{-13}$. The nonlinear injections and fit use the same model on noiseless data. Original Maxwell and Einstein coefficient audits ([archive reference 29](#research-archive-29)) · Affine constraint and injection data ([archive reference 30](#research-archive-30))

The radix replay constructs high-precision synthetic absolute radii, removes the affine baseline with an exact integer second difference, and estimates the added load. Each storage scale is a power of the base with a leading multiplier to bring the bit depths into range. At $A=10^{-8}$ and approximately 67 bits of fractional resolution, a true 1% increase is read as **0.99611%** in binary, **1.00831%** in decimal, and **1.00310%** in base 109. At approximately 96 bits all three reach the same forward-solver error floor. Base 109 stores the same resolution in fewer radix digits. The precision and difference stencil account for the recovery. The experiment supplies a check on numerical cancellation under different encodings. 135-row matched-precision comparison ([archive reference 30](#research-archive-30))

## Stress fluctuations from the BTZ supporting field

### Compute the connected covariance before choosing a noise model

We used the same free alternate-quantization scalar and smooth two-boundary switch as the mean-source calculation, on a fixed stationary BTZ background of unit mass. At a finite timelike tube $r>1$, write $x=\operatorname{arctanh}(1/r)$ and $v=\log U$. The Schwarzschild radial modes solve $y''+[\omega^2-(m^2+1/4)\operatorname{sech}^2x]y=0$ with $y'(0)=0$. Their normalization follows from the thermal boundary spectrum. The two sides share the thermofield-double state. The positive and negative frequency amplitudes differ by $e^{-\pi\omega}$, and the left-right contraction has the sum of the two clock times in its phase. We evolve both the field covariance and the retarded response. The independent Euclidean image sum checks the absolute normalization of the field modes. Stationary boundary spectrum and return solver ([archive reference 31](#research-archive-31)) · Tube covariance replay ([archive reference 32](#research-archive-32))

Let $F_m(v)$ be the complex row of annihilation coefficients of the coupled field derivative $\partial_U\Phi$ in angular mode $m$. For the $i$th real clock weight, write $B_{i,m}=F_m^{\mathsf T}\operatorname{diag}(w_i)F_m$. Wick contraction gives the symmetrized connected covariance $2\operatorname{Re}\sum_m\operatorname{tr}(B_{i,m}B_{j,m}^\dagger)$, summing both angular signs. The clock weights include the finite temporal aperture and the first variation of the right boundary clock from the loaded circular solution. If $b(z)=dz/ds$ and its source is perturbed by $\delta b$, then at the fixed receiver clock the ray label changes by

$$
\delta z(s_*)=b(z_*)\int_{z_0}^{z_*}\frac{\delta b(z)}{b(z)^2}\,dz.
$$

Substituting the retarded circular Green response gives the weight of each source insertion $U$. The replay verifies it by perturbing the source and rerunning the native boundary-clock equation. We use the same projection as the mean geometry and replace the exactly null stress by the angularly averaged derivative square measured on a timelike tube. Differences between radii and apertures therefore measure instrument dependence. The proper duration at fixed log-clock support shrinks as $r$ approaches one. A sharply null restriction of stress noise requires a separate distributional analysis. [Horizon smearing and noise-kernel analysis](https://arxiv.org/abs/0708.3046)

Keeping the continuum retarded kernel while truncating the state spectrum gave a coupled mean that grew with the frequency cutoff. Matching the commutator and the covariance using the same spectral factors removes that growth across the tested refinements. At $r=1.08$, the maximum Euclidean image error on the fine grid is $5.7\times10^{-5}$. The critical real-time variance check is comparison across bandwidths and clock meshes, since the Euclidean check alone does not test the null derivative. The coupled variance is close to the uncoupled variance at the small couplings. The latter is a physical noise contribution in this model. Removing the uncoupled mean by normal ordering leaves its connected fluctuations in the result. Independent-retarded diagnostic ([archive reference 33](#research-archive-33)) · Matched medium grid ([archive reference 34](#research-archive-34)) · Matched fine grid ([archive reference 35](#research-archive-35))

For the selected source perturbation on the fine grid, the linear clock kernel agrees with the independent nonlinear clock replay to $3.7\times10^{-9}$ relative. At $r=1.08$ the fine-grid integrated first-order source weights from the matched and independently causal kernels differ by $5.7\times10^{-7}$ in units of $A$. The finite-band retarded response still leaks before the continuum light front in a local one-mode test. The projected mean clips the pre-switch part, which addresses neither in-switch leakage nor the full continuum limit of the finite-coupling response. Clock kernel check ([archive reference 36](#research-archive-36)) · Causal first-order comparison ([archive reference 37](#research-archive-37))

For the original loaded mean geometry, the source-derived jitter at the middle clock is as follows. The units are the scaled launch label $z=V/A$ at fixed clock, and the gravity and independent species count follow the schedule above. A clock-time jitter at fixed label would divide the small displacement by $dz/ds$.

| $A$ | RMS jitter at $r=1.20$ | RMS jitter at $r=1.08$ | RMS jitter at $r=1.025$ |
| ---: | ---: | ---: | ---: |
| $3\times10^{-3}$ | 0.29742 | 0.35755 | 0.46675 |
| $10^{-4}$ | 0.08261 | 0.09955 | 0.13026 |
| $10^{-6}$ | 0.01468 | 0.01769 | 0.02316 |
| $10^{-8}$ | 0.002610 | 0.003146 | 0.004118 |

At $A=10^{-4}$ and $r=1.08$, shortening the observation aperture to the source region gives **1.73 times** the whole-aperture variance with the stated unsqueezed clock weights. Across the three nearby oscillator times the computed correlations at this amplitude differ from one by less than $6\times10^{-11}$. The weights share almost the same past source history, so a common displacement is a useful first reduction. The stress of one Gaussian field is quadratic and has a non-Gaussian distribution. The receiver replay uses a Gaussian approximation for the sum of many independent species and its linear clock response. The stronger-noise rows probe this approximation beyond its small-displacement regime. Full connected covariances and aperture controls ([archive reference 35](#research-archive-35))

### Use radix arithmetic to audit the angular average

The golden loop supplies an exact check of the noise normalization. With the same chirality in the mean and variance, its narrow-aperture ratio is **10.8619**. The previous 5.43 used a doubled mean. On the BTZ calculation, a fixed-point replay of the signed variance change in bases 2, 6, 10, and 109 gives roundoff well below the mesh variation at comparable precision. At about 40 bits, the arithmetic uses five full base-109 digits or fifteen full base-6 digits, plus one leading multiplier. [Golden loop normalization](electrovac-detector-and-finite-source-variance.md#exact-finite-twist-variance-in-the-109-channel-model) · Radix replay ([archive reference 35](#research-archive-35))

There is an exact sampling use for the integer labels. Averaging over $L$ equally spaced angles pairs modes satisfying $m+m'\equiv0\pmod L$, while the continuous ring requires $m+m'=0$. At the fine cutoff $|m|\le64$, a 109-site ring admits 40 additional ordered pairs. A base-6 grid with $6^2=36$ sites admits 342. A 129-site ring is exact for the retained band, and the $6^3=216$ grid is also alias-free. A 109-site grid is exact up through $|m|=54$. The source solver pairs the signed harmonics directly and avoids these aliases. Integer mode-pair census and full clock weights ([archive reference 32](#research-archive-32))

### Run the fixed receiver with the derived noise

We first add the calculated noise to the previous loaded mean clock, with every receiver setting frozen. At $A=10^{-4}$ and $r=1.08$, the $0.10$ bank's earlier **67.30%** receipt drops to **13.29%**, below the erasure bound for positive unassisted capacity. At $A=10^{-8}$, all three radii leave positive coherent information on that earlier mean. This isolates the effect of fluctuations with the mean held fixed.

We then use the mean from the same coupled finite-tube calculation and apply the corresponding clock and noise to the same receiver. The new mean can move the packet well outside the frozen clock window. At $A=10^{-4}$ the projected mean alone already puts the fixed $0.10$ bank near its vacuum baseline at all three radii. At $A=10^{-8}$ and $r=1.08$, the bank retains **55.99% receipt** and **0.1024 qubits per prepared use** as an achievable rate lower bound including erasures. Discarding the timing bin leaves **0.1013**. The other two radii give no positive rate at that amplitude with the tested fixed settings and their respective means. At $A=10^{-6}$ and $r=1.20$, the $0.16$ bank gives a second, smaller positive result of **0.0201 qubits per prepared use**. It is specific to that aperture, mean, and clock. The $10^{-8}$ result uses $10^{11}$ independent supporting species. Matched mean and covariance ([archive reference 36](#research-archive-36)) · Receiver with derived noise and zero-noise controls ([archive reference 38](#research-archive-38))

Crossing two independent source refinements with both detector refinements gives **0.10239–0.10241** qubits per prepared use at $A=10^{-8}$, $r=1.08$, and **0.01086–0.02005** at $A=10^{-6}$, $r=1.20$. Doubling the variance closes the flagged channel at the latter setting. In the weaker case an elevenfold increase still leaves an achievable rate of about **0.0746**. These sensitivity tests rescale the covariance and reuse each calculated mean clock. Crossed-refinement and variance sensitivity records ([archive reference 39](#research-archive-39))

At fixed $A$ and per-species coupling $g$, increasing $K$ while reducing $G_3$ so that $KG_3$ stays fixed reduces independent-species rms as $\sqrt{G_3}$. Correlations replace $K$ independent contributions by the variance factor $K[1+(K-1)\rho]$ for equal variances and mean pair correlation $\rho$. The tested elevenfold increase corresponds to $\rho\simeq10^{-10}$ in the $10^{11}$-species case. This is a sensitivity to correlation under the assumed field count. The calculation uses fixed-background quantum fields, finite-tube stress projected onto the circular source, and a linear stochastic clock approximation. The fully coupled quantum dynamics, null limit, and emitter on the physical boundary remain open.

## Sharply null stress and quantum geometry

### The sharp-null variance diverges

Keep the along-generator window fixed and squeeze the opposite-null smearing to standard deviation $\epsilon$. Near the old BTZ horizon, write $u=U$ and $v=2V$, so that the local line element is $-2du\,dv+dy^2$. For the direct BTZ image, the Wightman invariant satisfies

$$
(Z-1)(1+UV)(1+U'V')=(1-UV)(1-U'V')(\cosh\Delta\phi-1)-2(U-U')(V-V').
$$

On a compact horizon segment, set $V=\epsilon v/2$ and $\Delta\phi=\sqrt\epsilon\,y$. The direct Hadamard singularity then has the leading local form $Z-1=\epsilon[y^2/2-(u-u')(v-v')]+O(\epsilon^2)$. The leading free-field two-point function scales as $\epsilon^{-1/2}$. The two along-generator derivatives preserve that power. Squaring the resulting Wightman function for the connected Wick covariance gives $\epsilon^{-1}$. Integrating over the relative angle supplies one factor of $\sqrt\epsilon$. The smooth alternate-boundary image term and separated windings lack this local singularity. This isolates the leading Hadamard contribution to the sharply null limit. [BTZ image construction and boundary conditions](https://doi.org/10.1103/PhysRevD.99.104023) · [Horizon smearing and stress noise](https://arxiv.org/abs/0708.3046)

An independent spectral calculation fixes the coefficient. For a circle of length $L=2\pi$, average the normal-ordered stress $T_{uu}$ around the circle. Let the two Gaussian clock weights have unit integral, longitudinal standard deviation one, and opposite-null standard deviation $\epsilon$. Wick pairs have transverse momenta $k_m$ and $-k_m$, with $k_m=2\pi m/L$. Put their total positive light-front momentum at $P$ and split it in fractions $x$ and $1-x$. Then

$$
\operatorname{Var}_\epsilon=
\frac{1}{8\pi^2L^2}\sum_m\int_0^\infty\!dP\,P^3e^{-P^2}\int_0^1\!dx\,x(1-x)
\exp\left[-\left(\frac{\epsilon(k_m^2+\mu^2)}{2P x(1-x)}\right)^2\right].
$$

The contributing angular band grows as $\epsilon^{-1/2}$. Replacing the sum by its Riemann limit gives $\sqrt\epsilon\operatorname{Var}_\epsilon\to3.4306694\times10^{-5}$ for these normalized windows. At $\epsilon=2\times10^{-5}$ the finest replay gives $3.4306891\times10^{-5}$ for a massless scalar and $3.4306249\times10^{-5}$ for the massive control. The **total variance diverges as $\epsilon^{-1/2}$ and the rms as $\epsilon^{-1/4}$**. Holding $|m|\le64$ fixed produces a finite limit of $0.00344873$ and misses the growing band. A change of radix can preserve arithmetic or remove angular aliasing. The number of resolved modes must still grow with sharpness. Three quadratures and both mass controls ([archive reference 40](#research-archive-40))

The coefficient is the leading Hadamard term, so a difference of two Hadamard-state variances may cancel it. The total variance remains the relevant quantity for a readout of the full stress. The result holds with a fixed, finite window along the generator. Integrating over the entire affine line introduces a different limit that projects the Wick pair-creation term onto zero total positive momentum. For $K$ independent species, the leading variance of the linear gravitational source scales as $G_3^2K/\sqrt\epsilon$, with an extra $A^{-2}$ for the scaled launch label. Thus taking the sharp-null limit at fixed physical parameters differs from taking a joint weak-gravity and aperture limit. Spectral implementation and units ([archive reference 41](#research-archive-41))

An uncertain clock position and a detector with a finite measurement aperture have different second moments. In the product of a clock state and the translation-invariant field vacuum, let $E_Q(dq)$ be the spectral measure of the clock position. The relational read is $\int E_Q(dq)\otimes\hat T[g_\epsilon(v-q)]$. Tracing the clock after this read averages the second moments at each position. They are identical by translation symmetry, so the divergence survives. A detector that couples to the average of the stress over actual positions measures $\int\hat T[g_\epsilon(v-q)]\,\mu(dq)$ before taking a second moment. For Gaussian $\mu$ of standard deviation $0.06$, this gives the finite effective aperture $\sqrt{\epsilon^2+0.06^2}$. At $\epsilon=2\times10^{-5}$ the two variances are $0.00767125$ and $0.000140049$, respectively. The order of these operations matters even when their mean readings agree. The product-state calculation leaves the correlated matter–geometry case open. Two clock protocols ([archive reference 42](#research-archive-42))

### Evolve a quantum geometry and test the boundary algebra

In fixed-topology two-sided Jackiw–Teitelboim gravity, quantize the renormalized length $\ell$ and its conjugate $k$. Use two minimally coupled free AdS₂ fields, one for the compact two-boundary opening interaction and one for the signal. Using the matter charges $H,B,P$, the continuum Hamiltonians are

$$
2\phi_b H_{R/L}=\tfrac12(k\mp P/2)^2+(H\pm B)e^{-\ell/2}+2e^{-\ell}.
$$

The sender and detector are independent qubits coupled to the dressed signal fields. The opening acts only on the separate support field. The geometry, both fields, and both devices evolve unitarily on the same regulated Hilbert space. The opening term and the sender and receiver interactions depend on $\ell$, and the matter charges contribute to the dynamics of $\ell$. The external devices' internal level gaps are laboratory Hamiltonians. Their rest stresses do not enter the JT constraints. The initial length is a normalizable wavepacket. The model uses the fixed-topology Hamiltonian for JT with minimally coupled matter. [Canonical Hamiltonians and dressing](https://arxiv.org/html/2303.04701#S4) · Joint evolution ([archive reference 43](#research-archive-43))

The fine joint run preserves the trace of the detector channel within $9\times10^{-10}$. It gives an input-dependent final length and a length change when the source is reversed or removed. There is a more demanding independent control. With the source off, the exact left and right boundary algebras commute. Bob's detector must then implement a replacement channel independent of Alice's input. The fine run still has sender-basis trace distance $0.06994$ and coherence transfer norm $0.12139$ with the source off. The signal cutoff retains substantial population on its top shell. Its frozen-geometry comparison also changes when a pulse restricted to the separate support field changes. These controls leave the channel unresolved in the JT continuum. 73-point grid ([archive reference 44](#research-archive-44)) · 97-point grid ([archive reference 45](#research-archive-45)) · 129-point grid ([archive reference 46](#research-archive-46))

The frozen vacuum offers a way to localize the numerical failure. The opposite-boundary $\Delta=1$ two-point function in the switching windows is proportional to $[4\cos^2(\Delta t/2)]^{-1}$ and has no imaginary part there. The windows have global AdS time separation in $[0.3433,0.9130]$, below the first light crossing at $\pi$. Summing the finite mode series gives smeared commutator magnitudes $1.16$, $1.15$, and $3.66$ at the three cutoffs of the joint run, in the stated unit-integral aperture convention. At cutoffs 120 and 500 the same field test gives $0.001414$ and $1.45\times10^{-8}$. The cutoff breaks a cancellation needed before the detector channel can be interpreted. This test uses just the field aperture and omits the laboratory qubit phases. Independent spacelike commutator control ([archive reference 47](#research-archive-47))

There is a separate cutoff obstruction in the gravitational Hamiltonians. Their exact commutation uses the matter ladder algebra $[J_-,J_+]=2H$. On any finite-dimensional positive-energy matter space with $H\ne0$, the trace of the left-hand side is zero and the trace of the right-hand side is positive. The whole identity therefore cannot be restored by rearranging finite matter matrices on this Hilbert space. A regulator that compresses the generators can still converge on a physical family of states whose weight in the defective high-energy sector vanishes. The fine JT calculation retains 24.8–30.3% of the source-off matter weight in its top shell for the two inputs. Its normalized left-right Hamiltonian commutator on the final state is 0.02160. This gives two independently recorded defects to track in a higher-energy or boundary-algebra regulator. Fine mesh state and commutator diagnostics ([archive reference 46](#research-archive-46))

The reduction from the physical BTZ system makes a second distinction explicit. Circular reduction of the Einstein action gives $\int\sqrt{-g}\,r(R+2)/(8G_3)$ in unit AdS radius. The reduced three-dimensional scalar action still has the factor $r$ in its kinetic term and an angular contribution proportional to $m^2/r$. Varying the radius therefore gives a matter term in the equation for the two-dimensional curvature. The JT run uses minimally coupled AdS₂ matter independent of the dilaton and has a different radius equation. A joint quantum BTZ calculation needs to preserve the boundary constraints with the actual radial matter coupling and a finite-aperture detector. Circular Einstein equation and prescribed null constraints ([archive reference 21](#research-archive-21)) · [Canonical JT with matter](https://arxiv.org/abs/2301.07257)

### Recover entanglement with a larger right-side observer

The exact finite two-sided quartic SYK model supplies an independent microscopic control. Both sides start in a thermofield double at $\beta=4$. Local even-parity swaps encode Alice's qubit and read Bob's detector. The inter-side pulse acts only on Majoranas outside the two fermion modes used for the logical qubit. With the pulse off, the whole right state is unchanged by Alice's input to a trace-distance precision of $4.1\times10^{-15}$ at 12 Majoranas per side. With the two local Hamiltonians disabled and the pulse still restricted to support, the message also stays out of the right output. The direct all-mode swap is a separate positive control and reaches unit Bell fidelity after its known fermionic phase correction. The pulse and side Hamiltonians here are microscopic observables. No geometric length is inferred from them. [Microscopic model](https://arxiv.org/abs/1804.00491) · [Traversable-channel construction](https://arxiv.org/abs/1704.05333) · Exact dynamics and controls ([archive reference 48](#research-archive-48))

At 12 Majoranas per side the complete right subsystem shares entanglement with Alice's reference in **29 of 36** support-only pulse settings across three disorder draws. The largest negativity is $0.02951$. The fixed local detector's one-particle success state is separable in all 36. The corresponding full-right counts at 8 and 10 Majoranas per side are 21 and 28 of 36. These sizes and draws provide an exploratory comparison. The coherent information for the maximally mixed logical input remains below zero in the tested 12-Majorana support-only settings. 8 Majoranas ([archive reference 49](#research-archive-49)) · 10 Majoranas ([archive reference 50](#research-archive-50)) · 12 Majoranas ([archive reference 48](#research-archive-48))

For each disorder draw we selected one pilot, then froze a right-only rank-two filter and a qubit basis correction. A negative eigenvector of the pilot's reference partial transpose lies in one right parity sector. Its right Schmidt span defines the filter. This uses the complete right subsystem and can be implemented as a parity-preserving projection with an erasure flag. With the filter and correction frozen, all **24** nearby settings across the three draws retain entanglement on receipt. Conditional Bell fidelity is **0.6159–0.7040**, with mean-input receipt **2.21–2.67%**. The disconnected and sign-reversed controls have zero negativity under that same filter. The largest success-effect eigenvalue for the 24 settings is $0.02874$. Every input therefore succeeds with probability below $1/2$. The filtered channel factors through an erasure channel of that maximum receipt followed by a trace-nonincreasing filter rescaled to a valid instrument. This gives zero unassisted quantum capacity for independent uses of the specified flagged readout. The unfiltered right system remains a separate channel. Frozen filter, successful blocks, and controls ([archive reference 51](#research-archive-51)) · [Quantum erasure channel](https://arxiv.org/abs/quant-ph/9701015)

The subsequent receiver calculation propagates the outgoing field through the same oscillator kicks, evaluates its mean and connected affine flux, and checks the energy transferred by the switch and aperture. It also derives a conserved point coupling with a material clock. [Outgoing quantum stress and first-order focusing](receiver-stress-and-finite-rank-observers.md#evolve-the-quantum-receivers-outgoing-stress-and-account-for-work)

## Follow-up on radial recovery and ordered stress

Mass and angular contrasts recover the conformal factor and circular radius on a regular BTZ exterior patch. In the linearized affine constraint, finite stress windows include pair terms and show an ordered commutator even when the payload preparations have equal integrated mean momentum. A separate causal cascade uses the recovered regular strip to predict a held-out receiver after a local eikonal collision. [Radial inverse, quantum stress, and held-out receiver](radial-recovery-and-quantum-focusing.md)

The later JT replay separates the matter cutoffs, matches a kinetic commutator identity on the length grid, and brings the weak source-off residual down to **0.000402**. The signed weak response persists. The complete finite-strength Choi states are separable at the tested settings and retain a source-off error. [Refined JT algebra, weak response, and full detector channels](multiparticle-probes-and-jt-causality.md#repair-two-boundary-algebra-defects-in-quantum-jt)

## Reproduction

The four fleet jobs ran on Beast CPU. From `prime-spf-exploration/2027-03-18` with NumPy and SciPy installed, choose fresh output names and run the following commands. The loaded detector uses the feedback report as its geometry input and records its SHA-256 digest.

```sh
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python3 -B btz-boundary-passage/local_probe.py btz-boundary-passage/smooth-metric-refined /tmp/btz-local-probe.json --strengths 0 10 20 40 60 90 120 240 360
python3 -B btz-finite-energy-receipt/quantum_payload.py btz-boundary-passage/smooth-metric-refined /tmp/btz-quantum-payload.json
python3 -B btz-finite-energy-receipt/quantum_payload_feedback.py /tmp/btz-quantum-feedback.json
python3 -B btz-boundary-passage/loaded_species_probe.py /tmp/btz-quantum-feedback.json /tmp/btz-loaded-mesh.npz --write-mesh
python3 -B btz-boundary-passage/loaded_species_probe.py /tmp/btz-loaded-mesh.npz /tmp/btz-loaded-species-probe.json
```

The audit uses the same dependencies and runs on Beast CPU. Choose unused paths for the output files.

```sh
python3 -B btz-boundary-passage/fixed_receiver_audit.py btz-boundary-passage/smooth-metric-refined /tmp/btz-fixed-clock.json
python3 -B btz-finite-energy-receipt/weak_opening_sweep.py /tmp/btz-weak-uniform-angles.json --uniform-angles
python3 -B btz-finite-energy-receipt/weak_opening_sweep.py /tmp/btz-weak-adaptive-angles.json
python3 -B btz-finite-energy-receipt/weak_opening_sweep.py /tmp/btz-weak-smooth-switch.json --smooth-switch
python3 -B btz-finite-energy-receipt/quantum_payload_feedback.py /tmp/btz-quantum-feedback-adaptive.json --adaptive-angular
python3 -B btz-boundary-passage/loaded_species_probe.py /tmp/btz-quantum-feedback-adaptive.json /tmp/btz-loaded-adaptive.npz --write-mesh
python3 -B btz-boundary-passage/loaded_species_probe.py /tmp/btz-loaded-adaptive.npz /tmp/btz-loaded-probe-adaptive.json
```

The finite-affine follow-up adds the following replays with the same numerical dependencies.

```sh
python3 -B btz-finite-energy-receipt/affine_detector.py /tmp/btz-affine-detector.json
python3 -B btz-finite-energy-receipt/affine_detector.py /tmp/btz-affine-oscillator-design.json --receiver-design
python3 -B btz-finite-energy-receipt/affine_transport.py /tmp/btz-complete-affine.json
python3 -B btz-finite-energy-receipt/affine_constraint.py /tmp/btz-affine-radix.json
python3 -B btz-finite-energy-receipt/affine_transport.py /tmp/btz-boundary-clock-maps.json --clock-map
python3 -B btz-finite-energy-receipt/affine_detector.py /tmp/btz-clock-driven-receiver.json --mean-clock-map /tmp/btz-boundary-clock-maps.json /tmp/btz-affine-oscillator-design.json
```

For the finite-tube covariance and receiver replay, retain the original pilot and the archived mean clock or reproduce them with the commands above.

```sh
python3 -B btz-finite-energy-receipt/btz_source_noise.py /tmp/btz-tube-stress-clock.json --level fine --projected-geometry
python3 -B btz-finite-energy-receipt/affine_detector.py /tmp/btz-source-noise-receiver.json --source-noise /tmp/btz-boundary-clock-maps.json /tmp/btz-affine-oscillator-design.json /tmp/btz-tube-stress-clock.json
```

Run the sharply null sums and the exact finite SYK controls using the same dependencies. The JT arguments `coarse`, `medium`, and `fine` select the three stored mesh and matter cutoffs.

```sh
python3 -B btz-finite-energy-receipt/null_stress_limit.py /tmp/btz-sharp-null-stress.json
python3 -B btz-finite-energy-receipt/jt_joint_channel.py /tmp/jt-joint-fine.json --level fine
python3 -B btz-finite-energy-receipt/syk_joint_channel.py /tmp/syk-right.json --size 12
python3 -B btz-finite-energy-receipt/syk_joint_channel.py /tmp/syk-right-filter.json --size 12 --right-filter
```

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `prime-spf-exploration/2027-03-18/btz-boundary-passage/local_probe.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/btz-compact-local-probe/job-b92459124bff/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/quantum_payload.py`
- <a id="research-archive-4"></a>Archive reference 4 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/README.md#remove-the-zero-width-idealization`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/btz-one-quantum-backreaction/job-9425adce2e94/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/quantum_payload_feedback.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/btz-quantum-payload-source-feedback/job-4b04830352a6/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `prime-spf-exploration/2027-03-18/btz-boundary-passage/loaded_species_probe.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/btz-loaded-species-local-probe/job-d625b1025044/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2027-03-18/btz-tensor-backreaction/README.md#follow-the-causal-boundary-to-the-station`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/btz-loaded-channel-angular-recheck/job-269d51a4d0be/report.json`
- <a id="research-archive-12"></a>Archive reference 12 · `prime-spf-exploration/2027-03-18/btz-boundary-passage/fixed_receiver_audit.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/btz-fixed-clock-normalization-control/job-5a7ea9466c73/report.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/btz-fixed-proper-clock-audit/job-c24745474c1f/report.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/btz-weak-opening-parameter-audit/job-35180e99aba9/report.json`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/results/btz-weak-opening-differential-audit/job-9c0c3e06c6a1/report.json`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/btz-weak-opening-adaptive-angular-audit/job-8ee9717bc3a2/report.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/btz-weak-opening-smooth-switch-audit/job-5b3f4f45b61a/report.json`
- <a id="research-archive-19"></a>Archive reference 19 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/affine_detector.py`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/btz-chiral-affine-detector/job-bf06cc7feddc/report.json`
- <a id="research-archive-21"></a>Archive reference 21 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/affine_transport.py`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/results/btz-complete-affine-transport/job-d177a8f0b24c/report.json`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/code/results/btz-complete-affine-feedback/job-28907be1e4fa/report.json`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/results/btz-affine-oscillator-design/job-5def8201dd70/report.json`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/results/btz-affine-oscillator-bank/job-95c737301e2f/report.json`
- <a id="research-archive-26"></a>Archive reference 26 · `obsidian/research/2026-11-25-portal-survey.md#btz-quantum-transmission-and-receiver-labels`
- <a id="research-archive-27"></a>Archive reference 27 · `research/papers/mathematics-of-hidden-information/code/results/btz-affine-mean-boundary-clock-receiver/job-dd1c13de4c19/boundary-clock-maps.json`
- <a id="research-archive-28"></a>Archive reference 28 · `research/papers/mathematics-of-hidden-information/code/results/btz-affine-mean-boundary-clock-receiver/job-dd1c13de4c19/report.json`
- <a id="research-archive-29"></a>Archive reference 29 · `obsidian/timestamps/2026/11/25/121213-what-the-gravity-recovery-solvers-miss.md#what-the-physics-coefficient-solve-measures`
- <a id="research-archive-30"></a>Archive reference 30 · `research/papers/mathematics-of-hidden-information/code/results/btz-affine-constraint-radix/job-f1928f481b36/report.json`
- <a id="research-archive-31"></a>Archive reference 31 · `prime-spf-exploration/2027-03-18/btz-boundary-feedback/README.md`
- <a id="research-archive-32"></a>Archive reference 32 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_source_noise.py`
- <a id="research-archive-33"></a>Archive reference 33 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-fine/job-f0230809f030/report.json`
- <a id="research-archive-34"></a>Archive reference 34 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-matched-medium/job-645d00d1e2d2/report.json`
- <a id="research-archive-35"></a>Archive reference 35 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-matched-fine/job-33796b1a871b/report.json`
- <a id="research-archive-36"></a>Archive reference 36 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-projected-fine/job-9edfeadcf677/stress-and-clock.json`
- <a id="research-archive-37"></a>Archive reference 37 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-causal-linear/job-2e79b9034e26/report.json`
- <a id="research-archive-38"></a>Archive reference 38 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-projected-fine/job-9edfeadcf677/report.json`
- <a id="research-archive-39"></a>Archive reference 39 · `research/papers/mathematics-of-hidden-information/code/results/btz-source-noise-cross-refinement/job-8cbf87073832/report.json`
- <a id="research-archive-40"></a>Archive reference 40 · `research/papers/mathematics-of-hidden-information/code/results/btz-sharp-null-stress-limit/job-e43ca37c74ee/report.json`
- <a id="research-archive-41"></a>Archive reference 41 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/null_stress_limit.py`
- <a id="research-archive-42"></a>Archive reference 42 · `research/papers/mathematics-of-hidden-information/code/results/btz-sharp-null-quantum-clock/job-2f002cdddfa1/report.json`
- <a id="research-archive-43"></a>Archive reference 43 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_joint_channel.py`
- <a id="research-archive-44"></a>Archive reference 44 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-coarse/job-dfe625e3f9fe/report.json`
- <a id="research-archive-45"></a>Archive reference 45 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-medium/job-97811a780863/report.json`
- <a id="research-archive-46"></a>Archive reference 46 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-fine/job-92b8d303e76e/report.json`
- <a id="research-archive-47"></a>Archive reference 47 · `research/papers/mathematics-of-hidden-information/code/results/jt-opposite-boundary-ward-check/job-059f8fc50e10/report.json`
- <a id="research-archive-48"></a>Archive reference 48 · `research/papers/mathematics-of-hidden-information/code/results/syk-full-right-channel-12/job-2517942b1d76/report.json`
- <a id="research-archive-49"></a>Archive reference 49 · `research/papers/mathematics-of-hidden-information/code/results/syk-full-right-channel-8/job-48a8be7a453d/report.json`
- <a id="research-archive-50"></a>Archive reference 50 · `research/papers/mathematics-of-hidden-information/code/results/syk-full-right-channel-10/job-41d7cd872d74/report.json`
- <a id="research-archive-51"></a>Archive reference 51 · `research/papers/mathematics-of-hidden-information/code/results/syk-joint-channel-right-filter/job-92d45fc5348e/report.json`
