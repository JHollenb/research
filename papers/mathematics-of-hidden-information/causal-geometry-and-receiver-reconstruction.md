---
title: "Causal Geometry and Quantum Receiver Reconstruction"
type: experiment-results
status: exploratory-result
date: 2026-11-25
tags: [hidden-information, quantum-transmission, quantum-gravity, syk, base-109, base-6]
---

# Causal Geometry and Quantum Receiver Reconstruction

In the finite two-sided SYK model, the same exact dynamics supplies a quantum support-size observable, a disconnected causality control, and a finite-duration receiver. Keeping the relative phases between size sectors predicts the receiver at new pulse strengths and launch times. The size probabilities alone can agree even when entanglement recovery differs. Separately, independent spectator probes fail to infer a common Lorentzian AdS₂ geometry for these runs. The joint reconstruction establishes a quantum size coordinate and a finite-aperture channel in the finite model. Recovering a metric and a detector local in that metric remains open. Size and receiver replay ([archive reference 1](#research-archive-1)) · Independent geometry audit ([archive reference 2](#research-archive-2))

## An independent geometry test

We extended the existing exact two-sided quartic SYK solver. We used three coupling draws at 12 Majoranas per side and inverse temperature $\beta=4$. At $\beta=12$ we tested the same draw labels at 12 and 14 Majoranas per side and placed the thermofield-double epoch at the pulse center. The sender uses the same two-mode qubit as before. The pulse excludes its four Majoranas. Three even bilinear probes and three even quartic probes use Majoranas outside the encoded modes. Their matched two-sided Wightman functions come from payload-free preparations under the same pulse. An equal-time two-sided probe also measures the response to adding the payload in the joint microscopic state. Extended exact solver ([archive reference 3](#research-archive-3)) · Warm 12 ([archive reference 4](#research-archive-4)) · Cold 12 ([archive reference 5](#research-archive-5)) · Cold 14 ([archive reference 6](#research-archive-6))

For one classical AdS₂ shock the normalized spacelike bilocal of dimension $\Delta$ has form $C_\Delta=D^{-2\Delta}$, with

$$
D(t_L,t_R)=\cosh[\kappa(t_L+t_R-2\tau)]+b\,e^{\kappa(t_R-t_L)} .
$$

The no-link data calibrate the clock scale $\kappa$. A shift $b$ fitted to two bilinears must predict other endpoint pairs, the third bilinear and the quartic panel with candidate dimensions $\Delta=\frac12,1$. The proposed geometric arrival solves $D=0$. A general pair of classical AdS₂ boundary clocks also gives a rank-two cut. The left-right cosine in $2\cos((f_L-f_R)/2)/\sqrt{f'_L f'_R}$ is a sum of two products of endpoint functions. Every $3\times3$ minor therefore vanishes. For the fixed shock, use $x=e^{2\kappa(t_L-\tau)}$ and $y=e^{2\kappa(t_R-\tau)}$ to obtain $2\sqrt{xy}D=1+xy+2by$. The synthetic control recovers its shift and its null arrival at $4.31$. Its exact rational rank is two, with a nonzero minor of 74 modulo 109 and checks at 53 and 113. [AdS₂ shock, Eq. A.63](https://arxiv.org/pdf/1704.05333) · [Boundary clock correlators](https://arxiv.org/pdf/1804.00491) · Geometry positive control ([archive reference 4](#research-archive-4))

The independently held no-link bilinear has **0.821–0.985 relative RMS error** across the nine instances. The fitted shock roots supply no in-range receiver window in the exact data. We also replayed the shift on top of each probe's measured no-link background. At the colder 12-Majorana setting, the differential shift improves all 12 applicable probe comparisons for the pilot and nearby pulses. This trend leaves the common clock and other probe families unresolved. Differential and common-clock audit ([archive reference 2](#research-archive-2))

We also called the Maxwell solver's existing coefficient projector on the native SYK probe differences. Around an empirical no-link baseline $C_0$, the first-order shift template for power $p$ is $-pE C_0^{1+1/p}$. The projector removes gain, constant offset, and separate left and right clock drift. An injected coefficient of $0.007$ is recovered within $7.6\times10^{-14}$ in the linear control. A common coefficient fitted on two bilinears improves projected predictions for unseen probes and times in **27 of 60** warm panels, **52 of 60** cold 12-Majorana panels, and **60 of 60** cold 14-Majorana panels. The median held-out residual relative to the no-shift prediction is $1.001$, $0.758$, and $0.825$, respectively. The colder training panels retain only about 1.4–7.7% of the raw shift template norm after nuisance removal. The trend belongs to the colder preparations, which also use a different thermofield-double epoch from the warm preparations. The projection estimates a first-order difference relative to the measured baseline. Maxwell coefficient functional ([archive reference 7](#research-archive-7)) · Native replay source ([archive reference 8](#research-archive-8)) · Held-out projected predictions ([archive reference 9](#research-archive-9))

A broader geometry allows a positive probability law $\mu$ over shifts. Put $E=e^{\kappa(t_R-t_L)}$ and $z=D(t_L,t_R;b=0)/E$. The common spacelike model predicts

$$
E C_{1/2}(z)=\int\frac{d\mu(b)}{z+b},
\qquad
E^2 C_1(z)=\int\frac{d\mu(b)}{(z+b)^2}.
$$

The first is a Stieltjes transform and determines the shift law from ideal data on an open interval in its analytic domain. The second is its negative derivative. Positivity alone requires $C_1\ge C_{1/2}^2$ at each common endpoint. All 15 eligible warm pilot and nearby endpoints violate this even when using the smallest bilinear and largest quartic. The colder pulsed arms leave no sufficiently real positive endpoints shared by all six probes. The nonnegative spectral fits to the warm pulsed arms give held-out quartic relative RMS errors greater than one across the evaluated spacelike ranges. This tests the specified dimensions, normalizations, and shared inverse-power dictionary. Other operator assignments and a noncommuting quantum geometry remain open. Positive-spectrum fits, rank cuts and masks ([archive reference 2](#research-archive-2))

## The finite receiver passes the microscopic causal test

One nominal pilot defines a two-dimensional right parity subspace and a basis correction. The detector uses a coherent Hann-weighted average of capture amplitudes over a time interval of half-width $0.65$. For the selected isometry $W$, the success operator has the form $W^\dagger\int dt\,w(t)U_R(t)$ with a calibrated clock phase in the integrand. A nonnegative weight of integral one makes this a contraction and allows a complementary erasure outcome. The receiver has coherent access to the right subsystem. The window controls its temporal aperture.

The fixed receiver retains entanglement in **36 of 36** nearby finite-width pulse settings. Conditional Bell fidelity spans **0.571–0.707** and mean receipt **0.86–2.81%**. Choosing the center from the peak of two independent retarded spectator probes gives entanglement in **6 of the same 36**. With the pulse off, the right state's sender-basis trace distance is below $2.62\times10^{-15}$. The exact control follows from tensor-product local evolution with the link off, including for the entangled initial state. Three receiver sweeps ([archive reference 4](#research-archive-4)) · Cold 12 ([archive reference 5](#research-archive-5)) · Cold 14 ([archive reference 6](#research-archive-6))

## The quantum size coordinate and the phases that predict recovery

In an impulsive implementation of the same support coupling, the microscopic link is $V=2S/m-1$, with $S$ the number of occupied Majorana-size modes in the paired basis on the $m$ support Majoranas. The paired involutions commute. The pulse $e^{-igV}$ is diagonal in $S$, while the local Hamiltonians before and after it mix size sectors. Full size is related to bulk length in the appropriate double-scaled SYK dictionary. Here we recover the finite-model size and use its support contribution in the exact detector dynamics. [Bulk Hilbert space and length](https://arxiv.org/abs/2208.07032) · [Quantum size and gravitational algebra](https://arxiv.org/abs/2307.15725) · Finite-model sector solver ([archive reference 10](#research-archive-10))

A complex root-of-unity observation resolves the sector vectors. With $\Pi_s$ the projector onto size $s$ and $B$ phase samples, the inverse Fourier sum gives

$$
\frac{1}{B}\sum_{k=0}^{B-1}e^{-2\pi i ks/B}e^{2\pi i k S/B}|\Psi\rangle
=\sum_{r\equiv s\pmod B}\Pi_r|\Psi\rangle .
$$

At 12 Majoranas per side, support sizes range from zero to eight. Six samples fold sizes six through eight onto zero through two. Both $6^2=36$ and 109 resolve all sectors. The reconstructed probabilities agree within $2.3\times10^{-16}$. Radix and sector data ([archive reference 1](#research-archive-1))

Write the detector amplitude of $\Pi_s|\Psi\rangle$ as a matrix $A_s(t)$ with rows for the unchanged reference and the detector, and columns for the degrees of freedom traced out. The unnormalized detector success Choi operator is

$$
J_g(t)=\tfrac12\sum_{s,s'}e^{-ig(v_s-v_{s'})} A_s(t)A_{s'}(t)^\dagger,
\qquad v_s=2s/m-1 .
$$

The support-size probabilities agree immediately after every pulse, including the pulse-off control, through $1.7\times10^{-16}$. Off leaves the reference separable from the detector, and the opening arm gives an entangled detector output. Thus the size probabilities alone cannot determine this channel. The local dynamics convert phase differences into a different later full-size distribution. Dephasing the support size at the pulse erases the cross terms while retaining the same instantaneous size probabilities. The finite receiver's success state is then separable in all three draws. Native pulse, phase replay, and dephasing control ([archive reference 1](#research-archive-1))

The phase-sensitive panel predicts the unnormalized Choi at four new launch times and two new pulse strengths per draw. It chooses one of nine receiver centers before the native propagation. Prediction and native evolution agree to **$8.5\times10^{-18}$** in Choi Frobenius norm over all **24** arms. Every arm retains entanglement. The original fixed center also succeeds on all 24. Phase-based timing moves the aperture and improves unnormalized negativity in six cases. The preparation-specific sector amplitudes come from simulation before the tested pulse. An experimental version would need a phase-referenced calibration to obtain the same panel. Launch and timing replay ([archive reference 1](#research-archive-1))

For a finite source duration, we alternate size-phase evolution with exact local evolution in a symmetric split and compare to the native Hamiltonian with both terms present throughout the pulse. At 32 steps the success Choi error is at most $2.66\times10^{-7}$ across six nonzero-pulse checks. It drops by about fourfold on each doubling near the refined end. All six native finite-duration arms retain entanglement on receipt. The disconnected finite-width arm gives a replacement channel. Finite-duration refinement ([archive reference 1](#research-archive-1))

## Reproduction

The fleet runs used Beast CPU and one BLAS thread. From the experiment directory with NumPy and SciPy installed, choose unused output paths.

~~~sh
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python3 -B syk_geometry_channel.py /tmp/syk-geometry-warm-12.json --size 12
python3 -B syk_geometry_channel.py /tmp/syk-geometry-cold-12.json --size 12 --beta 12 --epoch 0
python3 -B syk_geometry_channel.py /tmp/syk-geometry-cold-14.json --size 14 --beta 12 --epoch 0
python3 -B syk_geometry_observer_audit.py /tmp/syk-geometry-audit.json /tmp/syk-geometry-warm-12.json /tmp/syk-geometry-cold-12.json /tmp/syk-geometry-cold-14.json
python3 -B ../../../research/papers/mathematics-of-hidden-information/code/syk_maxwell_projection_replay.py /tmp/syk-geometry-projection.json /tmp/syk-geometry-warm-12.json /tmp/syk-geometry-cold-12.json /tmp/syk-geometry-cold-14.json
python3 -B syk_size_and_aperture.py /tmp/syk-size-and-aperture.json --size 12
~~~

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-size-aperture-replay/job-7bf89278409a/report.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-observer-audit/job-0ce4a6fd49f2/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_geometry_channel.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-aperture-12/job-b38f54b0e950/report.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-aperture-cold-12/job-cd6d3580fa1b/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-aperture-cold-14/job-dfeabd846f65/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/portal_observer_audit.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/syk_maxwell_projection_replay.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/syk-geometry-maxwell-replay/job-063c3c781e27/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_size_and_aperture.py`
