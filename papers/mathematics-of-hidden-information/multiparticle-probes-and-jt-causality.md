---
title: Multiparticle Probes and Causal Quantum JT Receivers
type: experiment-results
status: exploratory-result
date: 2026-11-25
tags: [hidden-information, syk, jt-gravity, quantum-channel, causality]
---

# Multiparticle Probes and Causal Quantum JT Receivers

The cold SYK doublet is predicted by two ways of composing the fundamental spectrum. Exact finite-size SYK also has a fully connected six-point response with information beyond all measured two- and four-point functions. In a separate quantum JT calculation, correcting two regulator defects makes the weak source-off response small while a signed opening response persists. The complete finite-strength qubit receiver is entanglement-breaking on both tested regulators and still has a measurable source-off error. [Previous radial inversion, doublet and held-out receiver](radial-recovery-and-quantum-focusing.md) · [Original coupled JT channel](btz-local-detector-and-quantum-backreaction.md#evolve-a-quantum-geometry-and-test-the-boundary-algebra)

## The doublet is a collision of two distinct multiparticle sums

Take the three lowest same-side energies $E_0,E_1,E_2$ of the $q=8$, $\beta=2800$, $\mu=0.00125$ native saddle. For odd fermion count $r$, the occupation vectors $(r-1,0,1)$ and $(r-2,2,0)$ have the same total label $n_{\mathrm{tot}}=2$. Their energies and separation are

$$
E_a=(r-1)E_0+E_2,\qquad E_b=(r-2)E_0+2E_1,\qquad
E_b-E_a=2E_1-E_0-E_2.
$$

The two terms have multiplicities $r$ and $\binom{r}{2}$. For integrated fundamental band weights $w_0,w_1,w_2$, their predicted second-to-first weight ratio is $(r-1) w_1^2/(2w_0w_2)$. The prediction uses noncircular convolutions of the three measured same-side bands, with a common cross sign $(-1)^{(r-1)/2}$ from the native endpoint phase assignment at total label 2. The integer ledger can store $(r,n_{\mathrm{tot}})$ as $109r+n_{\mathrm{tot}}$. It exposes the label collision exactly, and the measured $E_j$ still determine the splitting. Changing the radix cannot change either physical observable.

| Fermions | Native lower and upper energies | Predicted upper/lower integrated component weight | Common cross sign | Same-side local waveform error | Cross local waveform error |
|---:|---|---:|---:|---:|---:|
| 3 | 0.26889539, 0.27119294 | 0.38754 | − | 0.00254% | 0.00405% |
| 5 | 0.29808298, 0.30038052 | 0.77509 | + | 0.00620% | 0.00648% |
| 7 | 0.32727059, 0.32956809 | 1.16263 | − | 0.01053% | 0.00890% |

The largest peak-location error is $4.14\times10^{-7}$. The native values come from the full retarded composite calculation on the saved 8,388,608-bin core, while the forecast only uses the three fundamental bands. This is a prediction of where the visible spectral weight moves as the probe order changes at the same saddle. In the leading Gaussian bath the composite record factors through the complete fundamental two-endpoint record. Any two candidate geometries with identical fundamental records therefore have identical composite records in this approximation. A finite or noisy fundamental record can still benefit from such a composite measurement if it has different measurement errors. Native waveforms and retained forecasts ([archive reference 1](#research-archive-1)) · Solver ([archive reference 2](#research-archive-2))

## The finite-SYK spectator resolves information beyond Wick pairs

Evolve the exact two-sided finite-$N$ $q=8$ system with matched disorder and an explicit bilinear link. Prepare an even left payload $\exp[-ia(i\Gamma_0\Gamma_1)_L]$ with $a=0,\pm0.22$. The right observer reads the two-time correlation of the Hermitian spectator $S_R=i\Gamma_2\Gamma_4\Gamma_6$ across 97 samples on $0\le t\le24$. Its Wick estimate is the Pfaffian of all measured two-point contractions of the six ordered insertions, including the same-time contractions. A second decomposition subtracts every signed pairing of a connected four-point function with a two-point function. The remainder is the fully connected six-point function. Odd terms vanish in the prepared definite-parity states.

At 12 Majoranas per side and $\mu=0.08$, the two disorder draws give unloaded right-only six-point cumulant norms **29.8–35.6%** of the total cubic-correlator norm. At $\mu=0.02$ they give **85.7–88.3%**. For the stronger link, the two signed preparations change the right-only six-point cumulant by **0.220–0.268** in the unnormalized time-sample $\ell^2$ norm. At 14 per side and $\mu=0.08$ in the one tested draw, the unloaded relative norm is **50.0%** and the signed changes are **0.428–0.431**. The lower-order four-point times pair term also changes. These terms can cancel, so their relative norms do not add as fractions of the total. The link-only quadratic control gives cumulants at numerical precision even with the payload. Switching the link off leaves a non-Gaussian right signal, while the right-only six-point cumulant is invariant under the left payload to within $6\times10^{-14}$ at both sizes. The mixed left–right cumulant still changes by about **0.011–0.013** in the degenerate 14-per-side preparation. That mixed observable requires access to both sides. This witnesses an independent finite-size observable and gives a candidate for a microscopic radial dictionary. The measured cumulants alone do not identify a metric, and the tested link and sizes do not establish scaling to the cold large-$N$ saddle. 12-per-side replay ([archive reference 3](#research-archive-3)) · 14-per-side replay ([archive reference 4](#research-archive-4)) · Solver ([archive reference 5](#research-archive-5))

There is also an exact observer-kernel example that requires no fitted pulse or spectral cutoff. Let $Q=i\Gamma_1\cdots\Gamma_6$ and $\rho_\pm=(I\pm\epsilon Q)/d$ for $0<\epsilon<1$. Majorana strings are trace-orthogonal, so every correlator of at most four linear Majorana insertions agrees between the two states at arbitrary times under a quadratic Hamiltonian. Under $H=(i/2)\sum_{j=1}^3\Gamma_j\Gamma_{j+3}$, the first three Majoranas rotate into the last three at $t=\pi/2$. The two-time product of the cubic spectator $S=i\Gamma_1\Gamma_2\Gamma_3$ is then $S(\pi/2)S(0)=-iQ$. The two-time spectator separates the states by magnitude $2\epsilon$. The native Majorana matrices reproduce zero lower-order residual and a difference of $-0.8i$ at $\epsilon=0.4$. This establishes strictly finer visibility for the explicit states and quadratic evolution. In interacting SYK, time evolution of a single Majorana can produce longer strings, so the demonstration does not characterize the global kernel of the full interacting lower-point record.

## Repair two boundary algebra defects in quantum JT

The canonical model evolves the length $\ell$, the support field, and the signal field with the two boundary Hamiltonians. With $k=-i\partial_\ell$, matter generators $H,B,P$, and $A=e^{-\ell/2}$, the convention is

$$
2\phi_b H_{L/R}=\tfrac12(k\pm P/2)^2+(H\mp B)A+2A^2 .
$$

The continuum uses two commuting boundary algebras when the opening drive is absent. The original shared hard energy cap couples the support and signal through the projection. Independent caps preserve the product structure and restore the equal-time support–signal commutator on the sender state to relative residual $2.36\times10^{-16}$, down from 0.4125 in the matched low-cutoff comparison. On a uniform length grid of spacing $h$, put $K=-\Delta_h$ and set the upper-neighbor coefficient of $ik$ to $2\tanh(h/4)/h^2$. Since $A_{j+1}/A_j=e^{-h/2}$, this enforces $[K,A]=\tfrac{i}{2}\{k,A\}$ exactly on that stencil. Both regulators keep the quantum length and fields in the Hamiltonian. The kinetic identity is only one of the boundary algebra identities. [Canonical JT with matter](https://arxiv.org/abs/2301.07257) · [Commuting boundary algebras](https://arxiv.org/abs/2303.04701) · Matched truncation controls ([archive reference 6](#research-archive-6)) · Hamiltonian ([archive reference 7](#research-archive-7))

The continuum source-off target follows directly from the boundary algebras. Alice's switched unitary commutes with every Bob observable evolved by Bob's boundary Hamiltonian and apparatus. It cancels out of the Heisenberg expression for Bob's read. The same identity holds for any joint read of Bob and an external reference on which Alice's unitary acts trivially. For an initially independent geometry, detector and input–reference pair, this makes the input-to-Bob map exactly a replacement channel even if the prepared geometry already correlates the two boundaries. This argument uses no factorization of the gravitational Hilbert space. The regulated Choi tests measure the failure of that identity directly.

For the weak receiver, propagate the joint system with the signed drive and insert the sine and cosine apertures independently on each side. Signal number is preserved by the background and the support pulse. A single signal insertion out of its vacuum enters only the one-particle sector, so targeting that sector gives the exact coefficient at first order in each apparatus coupling for those cutoffs. The ordered overlap of the four propagated insertion vectors gives the $2\times2$ matrix $C_{ij}=\langle[L_i,R_j]\rangle/i$. With the drive off its Frobenius norm goes from **0.37274** in the old small regulator to **0.000402** at 257 length points and doubled signal energy 144, a factor of about 928. The residual does not decay monotonically with every separate regulator change, and a direct $[H_L,H_R]$ check on the emitted state still shows a defect. Source-off crossed cutoffs ([archive reference 8](#research-archive-8)) · Additional meshes ([archive reference 9](#research-archive-9))

At 129 points with independent doubled energy caps $(8,100)$, the same aperture gives **0.001469** with the source off, **0.01030** at drive $+0.25$, and **0.05494** at $-0.25$. These are raw source-on responses. At fixed 129 length points and signal cap 72, raising the support cap from 6 to 8 drops the positive-drive response from 0.02237 to 0.00893 and the negative-drive response from 0.06974 to 0.05385. The larger negative-drive response survives the tested changes. The drive is a prescribed boundary interaction acting on an evolving support field. Further support convergence is needed to infer a continuum value. Source-on and source-off refinement ([archive reference 10](#research-archive-10)) · Weak receiver solver ([archive reference 11](#research-archive-11))

## Detuning lowers finite-aperture excitation noise

For the physical qubit apertures, let $\xi_R^c$ and $\xi_R^s$ be the cosine and sine vectors evolved to a common final time, with the finite switching integrals included. In second-order perturbation theory in apparatus coupling $\lambda$, the detector excitation is $\lambda^2 P_2+O(\lambda^4)$ with $P_2=\|\xi_R^c+i\xi_R^s\|^2$. The leading Choi distance to the corresponding replacement channel is $\lambda^2 D_2+O(\lambda^4)$. To obtain $D_2$, insert the phase vector $(1,i)$ into the physical commutator matrix, multiply by $i$, and call the two resulting Alice coefficients $f_c,f_s$. Then $D_2=(|f_c+i f_s|+|f_c-i f_s|)/2$. The exact-qubit solve on a small regulator at $\lambda=0.001$ agrees with both coefficients within **0.003%**. On the larger source-on mesh at gap 0.74, the negative drive gives $P_2=78.75$ and $D_2=0.07608$. Real phase optimization improves the signed commutator per RMS fluctuation by about **4.27×** over a cosine-only receiver there. That phase read is a linear observable on the measured quadratures.

The physical gap scan holds the source, sender, pulse envelopes, and detector window fixed. Gap 2.60 maximizes $D_2/\sqrt{P_2}$ among the three tried gaps on the first mesh. On the second mesh it lowers $P_2$ from **75.32 to 10.19**, retains **66.2%** of the leading Choi signal, and improves $D_2/\sqrt{P_2}$ by **1.80×** for drive $-0.25$. The matched source-off $D_2$ increases from **0.00173 to 0.00404**. The gain survives regulator refinement at these settings, with a larger numerical source-off fraction for the detuned read. Quadrature covariance and weak-channel coefficients ([archive reference 12](#research-archive-12)) · Independent gap scan on two meshes ([archive reference 13](#research-archive-13))

## The complete receiver still loses quantum information

At any finite regulator with $P_2>0$, this detector is entanglement-breaking at sufficiently weak common apparatus coupling. To see this, order the partial transpose of the normalized Choi state by Bob's ground and excited sectors. The ground block is $I/2+O(\lambda^2)$, the excited block is $\lambda^2 P_2 I/2+O(\lambda^4)$, and the off-diagonal block is $O(\lambda^2)$. The Schur complement of the ground block is positive for sufficiently small nonzero $\lambda$. The test therefore needs a detector that suppresses the leading noise or works at a finite coupling where higher-order terms can matter.

For comparison, a stationary ground state with an operator spectral measure $\mu$ gives $P_2=\int|\widehat\chi(\Omega+\omega)|^2\,d\mu(\omega)$ at detector gap $\Omega$ and switch $\chi$. If the spectral support contains an interval, a nonzero compact switch cannot make this coefficient exactly zero. Its Fourier transform is entire, and vanishing on that interval would force the entire transform to vanish. This stationary result limits exact noise cancellation by choosing the gap and switch alone. The time-dependent JT calculation measures $P_2$ from its ordered overlap directly.

The weak commutator measures the part of Bob's linear response that can depend on Alice's preparation. An ordered two-point expectation separately sets Bob's excitation from noise. A complete run at apparatus coupling 0.10, with two signal particles allowed, traces out the length, matter, and Alice to obtain the normalized reference–Bob Choi state. At 97 length points and species energy caps $(6,48)$, its source-off distance to the replacement channel is **0.01422** and Bob's basis-input trace distance is **0.02845**. The two signed drives change the complete Choi state from source-off by **0.00253** and **0.00186**, respectively. The entire Choi state stays positive under partial transpose on both saved regulators. The smallest partial-transpose eigenvalue on the finer mesh is **0.11087** across the three drive settings. For a two-qubit Choi state, positivity under partial transpose implies separability, so the tested full channels are entanglement-breaking. The regulator and finite-strength noise still prevent attributing those Choi changes to a causal quantum channel in the continuum. [Two-qubit separability criterion](https://arxiv.org/abs/quant-ph/9605038) · Full receiver at 73 length points ([archive reference 14](#research-archive-14)) · Full receiver at 97 length points ([archive reference 15](#research-archive-15)) · Choi replay solver ([archive reference 16](#research-archive-16))

At fixed 97-point geometry grid and energy caps $(6,48)$, raising the physical detector gap from 0.74 to 2.60 cuts the full detector's mean source-off excitation from **23.80% to 5.80%** and the source-off Choi distance to replacement from **0.01422 to 0.00661**. The negative drive changes the detuned Choi state by **0.00207**. The smallest partial-transpose eigenvalue at that opening is **0.02590**, and the detuned channel remains entanglement-breaking on this regulator. Complete detuned receiver at matched cutoff ([archive reference 17](#research-archive-17))

Raising the detuned signal-energy cap from 48 to 60 gives **6.52%** source-off excitation and source-off Choi distance **0.00924**. The negative-drive change from source-off is **0.00233**, with smallest partial-transpose eigenvalue **0.02868**. The source-off error increases with this cutoff change. The nonzero weak opening signature and the drop in full excitation thus survive separate checks, while full-channel causality and entanglement transfer remain unverified. Complete detuned receiver at higher signal cutoff ([archive reference 18](#research-archive-18))

Signal-number parity combined with both qubit parities is conserved. The Choi state in order $00,01,10,11$ has only diagonal and antidiagonal entries. Its partial transpose is negative exactly when at least one of the following ratios exceeds one:

$$
\frac{|J_{00,11}|}{\sqrt{J_{01,01}J_{10,10}}},\qquad
\frac{|J_{01,10}|}{\sqrt{J_{00,00}J_{11,11}}}.
$$

The denominators are positive in the recorded states. On the matched cutoff at drive $-0.25$, the larger ratio rises from **0.02367 to 0.03428** after detuning. It reaches **0.05017** at the higher detuned cutoff. At those populations the larger coherence is still about **20×** below the entanglement threshold. This gives a direct instrument target independent of whether a weak commutator increases.

These tests identify two distinct ways to refine the earlier radial and quantum receiver bridge. The SYK inverse needs a forward model for the connected observables with a shared metric inferred from one set of probes and tested on another. The JT calculation needs the complete source-off channel to converge to a replacement channel with the same finite apertures used for a source-on transmission claim. A quantum BTZ extension also needs the circular radius in the matter kinetic and angular terms. [Held-out radial geometry and receiver test](radial-recovery-and-quantum-focusing.md#let-the-reconstructed-geometry-predict-a-quantum-receiver) · [Circular BTZ matter coupling](btz-local-detector-and-quantum-backreaction.md#evolve-a-quantum-geometry-and-test-the-boundary-algebra)

The complete-channel follow-up checks the geometry mesh, length box, signal energy, and signal particle number separately. It also tests a frozen shaped aperture and a continuum-defined family of bounded boundary gates. [Full receiver convergence and reference entanglement](jt-causal-receiver-convergence.md)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-multiparticle-weights/job-07feada55f5f/report.json`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_multiparticle_weights.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-connected-cumulants/job-609be280d4ee/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-connected-cumulants/job-0aac16978402/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_connected_spectator.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-boundary-ward-base/job-1f8cdfcda040/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_joint_channel.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-boundary-ward-crossed/job-bc7a7e9c109b/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-boundary-ward-off/job-731782b9fcc9/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-boundary-ward-refined/job-7cecfb6a0188/report.json`
- <a id="research-archive-11"></a>Archive reference 11 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_boundary_causality.py`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-receiver-noise/job-5b1284b81911/report.json`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-receiver-gap/job-9798b5113162/report.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-factorized-channel-small/job-33466e55f890/report.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-factorized-channel-deep/job-5ebd49e17975/report.json`
- <a id="research-archive-16"></a>Archive reference 16 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_factorized_receiver.py`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-detuned-receiver/job-001c6ca2c711/report.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-channel-detuned-receiver/job-e7e830a144a0/report.json`
