---
title: Radial Recovery and Quantum Focusing
type: experiment-results
status: exploratory-result
date: 2026-11-25
tags: [hidden-information, lorentzian-geometry, btz, syk, spectral-inverse, quantum-backreaction]
---

# Radial Recovery and Quantum Focusing

One clock fixes the optical flight time. Radial reflection, angular response, and the ordering of quantum stress measurements supply additional information. This experiment reconstructs a smooth conformal strip and the two radial metric functions on an exact BTZ exterior patch. It tests the same radial dictionary against the cold SYK data, and uses the reconstructed strip to predict a quantum receiver downstream of a local gravitational scattering interaction. Zero-width clock ([archive reference 1](#research-archive-1)) · [Prior BTZ constraint and receiver](btz-local-detector-and-quantum-backreaction.md)

## The reflection prefix recovers the optical region it reaches

In optical gauge $ds^2=F(x)(-dt^2+dx^2)$, a scalar of mass squared $m^2$ sees $Q_m(x)=V(x)+m^2 F(x)$, with unknown common potential $V$. Launch a calibrated impulse at $x=0$ and measure the normal derivative there. For $t<2L$, the regular reflected response comes from the characteristic kernel $v(x,t)$ in $u=\delta(t-x)+v(x,t)\mathbf{1}_{t\ge x}$. A known free impulse term is removed. In variables $a=(t+x)/2$, $b=(t-x)/2$, the equations are

$$
v_{ab}=-Q(a-b)v,\qquad v(a,0)=-\tfrac12\int_0^a Q(s)\,ds,\qquad v(a,a)=0.
$$

Integrating first along $b$ gives the reflection response $\mathcal R(2a)=v_a(a,a)=-Q(a)/2-\int_0^a Q(a-b)v(a,b)\,db$. The integral for each new $a$ uses the already propagated characteristic triangle. The inverse corrects the local potential and then advances that triangle. With continuous bounded potentials the difference equation bounds $|Q_1(a)-Q_2(a)|$ by a constant times its own integral up to $a$ for identical responses. Grönwall yields uniqueness on the measured optical interval. Finite propagation gives the converse. An alteration beyond $T/2$ is invisible to the left reflection prefix $t<T$. Two masses separate $F$ and $V$ there by a linear difference. A known causal box aperture is injective on that prefix in exact arithmetic through $w y'(t)=\mathcal R(t)-\mathcal R(t-w)$, with zero history. Differentiation makes finite-noise recovery sensitive to the aperture. The numerical inverse regularizes the deconvolution using the imposed RMS noise, then applies the nonlinear characteristic recurrence. [Boundary control in one dimension](https://link.springer.com/chapter/10.1007/978-3-662-67872-5_19) · Implementation ([archive reference 2](#research-archive-2))

The hidden-profile control changes $F$ by as much as **0.620** only beyond $0.62L$ and compensates $V$ to keep the first mass's operator identical. Its two-mass reflection prefix differs by exactly zero on the native mesh. The later second-mass record and the independent held-out third-mass waveform distinguish it. The latter differs by **4.74%**. With the full first round-trip regular record and 384 inverse cells, noiseless relative errors are **0.089%** for $F$ and **0.018%** for the held-out waveform. At 0.1% RMS read noise the four widest-aperture runs have **0.076–0.536%** profile error, **0.010–0.114%** waveform error, and about **20%** interior pointwise curvature error. The numerical target uses a finer characteristic mesh and the right receiver is evaluated by a spatial eigenmode solver. Prefix twin, mesh checks and noise rows ([archive reference 3](#research-archive-3))

## Angular probes recover the BTZ radius as well as the conformal factor

For a circular geometry $ds^2=F(x)(-dt^2+dx^2)+r(x)^2d\theta^2$, write the radial scalar variable as $\sqrt r\,\phi$. A mode with angular number $j$ has

$$
Q_{m,j}=\frac{(\sqrt r)''}{\sqrt r}+m^2F+j^2F/r^2.
$$

The mass contrast measures $F$. An angular contrast at the first mass measures $F/r^2$ and determines the positive circular radius. The local inverse never assumes the BTZ radial law. The native control is the nonrotating BTZ exterior on a regular optical interval, with the AdS boundary and horizon outside the two measured faces. Its independent invariants are constant $r^2-F=r_h^2$ and scalar curvature $R_3=-6$ in units of AdS radius one. A fourth probe uses a held-out mass and angular number. On the finest noiseless run the relative errors are **0.00083%** for $F$, **0.00072%** for $r$, and **0.00026%** for that waveform. At 0.1% read noise, the worst metric profile errors are **0.190%** and **0.204%**, and the worst held-out waveform error is **0.00832%** across the three draws. BTZ radial inverse and invariants ([archive reference 4](#research-archive-4)) · Implementation ([archive reference 5](#research-archive-5))

The response confirms both radial functions on a regular exterior interval. The derivatives determining pointwise curvature are a separate observable. Smooth compact weighting moves those derivatives onto a known aperture. With $W$ supported inside the surveyed interval, the two curvature integrals are $-\int(\log F)W''/\int FW$ and $-2\int rW''/\int FrW$. Their weights differ. In BTZ the two components are constant, with values $-2$ and $-4$. A central aperture supported on $[0.1L,0.9L]$ has errors below **0.78%** and **0.49%**, respectively, in all three $0.1\%$ read-noise draws on the finest mesh. Pointwise curvature errors in those draws range from **11% to 135%**. The widest central read also tests the inward optical gauge identity $r'=-F$ by integrating against $W$, with relative residual below **0.29%**. Finite curvature apertures and gauge check ([archive reference 6](#research-archive-6))

## A real SYK doublet challenges the single-field radial dictionary

For a single real second-order scalar radial operator on a regular interval with Dirichlet endpoints, each eigenfunction has a nonzero derivative at both faces. The signs of the products of the two derivatives alternate with mode order by the Sturm oscillation theorem. Calibrating a common endpoint phase can reverse every sign together. The relative alternation across consecutive lines remains a test of the radial dictionary.

At $q=8$ and $\beta=2800$, the three-fermion bath receives separate contributions at $2E_0+E_2$ and $E_0+2E_1$. A band-label read assigns both the same label 2 in any radix. Their predicted locations in the eight-million-bin native state are **0.26889527** and **0.27119296**. The composed spectrum calculated from the saved retarded core gives **0.26889539** and **0.27119294**. Their signed cross weights relative to the same-side weights are **−0.999947** and **−0.999883**. Across the central subinterval between them, the positive-helicity density is at most **$1.25\times10^{-5}$** of the largest same-side peak. Both lines persist at the three tested widths. This disagrees with the simple dictionary that assigns each of those consecutive resolved peaks to a separate mode of one scalar tower. An opposite-sign line below numerical resolution is possible. The composite bath shares the fundamental spectrum, and a multichannel or frequency-dependent bulk description remains open. Predicted sums and native signed spectra ([archive reference 7](#research-archive-7)) · Implementation ([archive reference 8](#research-archive-8))

The follow-up predicts the higher composite waveforms and the switch in dominant line through seven fermions from the same three fundamental bands. Finite-size native SYK adds an independent fully connected six-point measurement beyond that Gaussian mechanism. [Multiparticle weights and connected probes](multiparticle-probes-and-jt-causality.md)

## A finite-window focusing read is a quantum operator

In the linearized circular affine constraint, the integrated slope change is $\Delta r_V=-4G_3P$ in the chiral outgoing approximation, with $P=\int_0^\infty p\,a_p^\dagger a_p\,dp$ the averaged null energy in the adopted normalization. At finite aperture the stress also contains two-creation and two-annihilation terms. The operators $T(h)=a^\dagger A_h a+(a^\dagger B_h a^\dagger+\mathrm{h.c.})/2$ have kernels $A_h\propto\sqrt{pp'}\widehat h(p-p')$ and $B_h\propto\sqrt{pp'}\widehat h(p+p')$. The second kernel contributes vacuum fluctuations and a stimulated one-particle term. The continuum commutator divided by $i$ is the stress read $T(hk'-h'k)$ plus the vacuum term $\int h'k''/(24\pi)$ in this convention. Both terms vanish for disjoint support. [Affine constraint normalization](btz-local-detector-and-quantum-backreaction.md#apply-the-maxwell-coefficient-recovery-test-and-compare-bases)

The input gamma packets have equal mean affine momentum and normalized variances **0.125** and **0.250**. Two overlapping finite stress windows give commutators divided by $i$ of **0.359173** and **0.415122** on those payloads, compared with **0.0036302** in vacuum. The independent continuum chiral algebra gives **0.359172** and **0.415122**. The disjoint-window commutator is below $10^{-10}$ on the fine momentum grid and vanishes exactly in the continuum formula. The signed ordered correlation distinguishes the finite-window read from a pair of classical stress samples with the same symmetrized covariance. This is a linearized operator constraint on the matter Hilbert space. Independent propagating gravitational degrees of freedom are outside the calculated model. Cutoff, density and stress-algebra controls ([archive reference 9](#research-archive-9))

In a separate local null collision, use the leading gravitational phase $U=\exp(-i\kappa P\otimes Q)$ for the payload and a counterpropagating clock packet. Both momenta are positive. The partner's coordinate read shifts conditionally on $P$ and the payload sees its reciprocal phase. No input-dependent mean geometry is supplied. At dimensionless strength $\kappa=0.5$, the two equal-mean, different-variance packets give a clock-state trace distance **0.01075**. At $\kappa=1.25$ it is **0.04748**. The matched-envelope species control has exactly zero logical separation. A finite receiver with no timing side information gives **71.85%** receipt in the latter different-variance arm. Mean retiming gives **86.01%**. Reading the clock momentum and shifting the receiver time restores the **90.15%** pre-collision receipt in the ideal continuum instrument. A six-bin read gives **89.70%**, and 109 bins give **90.13%**. This comparison uses finer recorded timing with more bins. The diagonal collision reduces to a mixture when the clock is traced out, while its joint state and ordered stress observables contain more information. [Leading eikonal phase](https://arxiv.org/abs/1704.05333) · Quantum state and receiver data ([archive reference 9](#research-archive-9))

## Let the reconstructed geometry predict a quantum receiver

The held-out third mass first scatters through the reconstructed strip with a common specified matching collar at both leads. Reflection stays as an erasure arm. The transmitted one-particle state alone meets the counterpropagating clock in the local eikonal patch, so the affine momentum entering the focusing constraint is set by the same scattering calculation that supplies the finite right receiver. In this cascaded model the recovered geometry predicts the success Choi operator across all tested couplings and timing policies to **0.0133%** with noiseless training records and **0.0316%** in the retained 0.1%-noise replay. The one-mass twin gives **2.15–3.99%** errors. The fixed aperture in this combined run benefits from the shock phase, with native receipt rising from **68.49%** at zero shock to **75.80%** at the strongest tested setting. Removing that phase returns the zero-shock receipt. This matters when choosing a receiver schedule. The finite receiver can profit from a physical phase shift or compensate it, depending on the earlier propagation. Causal cascade, reflected erasures, and mesh replays ([archive reference 10](#research-archive-10)) · Implementation ([archive reference 11](#research-archive-11))

The cascade has a prescribed static segment, a leading local null interaction and a defined receiving aperture. A global quantum metric that changes during passage, the supporting field's quantum response to that change, and a microscopic radial dictionary that resolves the SYK doublet remain open.

## Reproduction

The runs used Beast CPU. From the finite-energy experiment directory, use fresh output paths. The radial-collision replay consumes the prior radial reflection record, and the SYK check consumes the raw checkpoint from the zero-width study.

~~~sh
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
records=../../../research/papers/mathematics-of-hidden-information/code/results
python3 -B continuum_radial_response.py /tmp/continuum-radial.json
python3 -B btz_radial_tomography.py /tmp/btz-radial.json
python3 -B quantum_affine_constraint.py /tmp/quantum-affine.json
python3 -B radial_affine_channel.py /tmp/radial-affine-channel.json /tmp/continuum-radial.json
python3 -B syk_radial_parity_doublet.py /tmp/syk-parity-doublet.json "$records/syk-lorentzian-zero-width-retarded/job-461b1e4ca8b4/saddle.npz"
~~~

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/zero-width-lorentzian-clock.md`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/continuum_radial_response.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/lorentzian-continuum-radial-response/job-d4e242a19df9/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/btz-radial-tomography/job-362d8a5a7e45/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_radial_tomography.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/btz-radial-tomography/job-6603b44abc80/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-radial-parity-doublet/job-8f45bea5cdfd/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_radial_parity_doublet.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/btz-quantum-affine-constraint-operator/job-bbb957c8d88c/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/lorentzian-radial-affine-channel/job-94a24698bd60/report.json`
- <a id="research-archive-11"></a>Archive reference 11 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/radial_affine_channel.py`
