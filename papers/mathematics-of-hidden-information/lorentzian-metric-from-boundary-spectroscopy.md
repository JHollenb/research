---
title: "Lorentzian Metric from Boundary Spectroscopy"
type: experiment-results
status: exploratory-result
date: 2026-11-25
tags: [hidden-information, lorentzian-geometry, quantum-gravity, quantum-transmission, syk, base-109]
---

# Lorentzian Metric from Boundary Spectroscopy

The stationary large-$N$ Maldacena–Qi saddle supplies an approximately common AdS₂ clock. Same-side spectral measurements determine the clock. Opposite-side phases, the finite-aperture arrival and the quantum receiver test it independently of the fit. A second calculation reconstructs a hidden conformal factor exactly in a finite Lorentzian strip using two masses. This identifies which observations certify the clock, the local metric scale, and the channel. Saddle and spectral clock ([archive reference 1](#research-archive-1)) · Finite-aperture quantum receiver ([archive reference 2](#research-archive-2)) · Two-mass inverse ([archive reference 3](#research-archive-3))

## Fix the clock on the same side

The earlier finite, pulsed SYK runs give a causal quantum channel and fail the shared classical clock test. Here we change the specimen to the stationary, disorder-matched quartic large-$N$ saddle at $J=1$. We solve its real-time Schwinger–Dyson equations in the $G_+$ channel with a causal self-energy and the paired spectral densities $A_+(\omega)$ and $A_+(-\omega)$. The solver iterates the full frequency grid. It uses no throat dimensions, travel times, opposite-side phase targets, or detector outputs. The finest run uses 262,144 frequencies on $[-14,14)$, inverse temperature $\beta=2200$, and broadening $0.0002670$. Each reported row converges below a relative fixed-point residual of $5\times10^{-9}$. The approximate spectral sum rule and the frequency cutoff are retained in the output. [Maldacena–Qi effective saddle](https://arxiv.org/abs/1804.00491) · [Real-time equations and conformal towers, Eqs. 4–5](https://arxiv.org/abs/2003.03914) · Solver ([archive reference 4](#research-archive-4))

Keep only the first three resolved positive same-side poles for the weak-link clock fit. Fit $\omega_n=\epsilon(n+1/4)$ with the quartic-model fermion dimension fixed. Within static JT with $R=-2/\ell_{\rm AdS}^2$ and a reflection-symmetric throat, the recovered clock selects

$$
ds^2=\ell_{\rm AdS}^2\,\sec^2x\,(-\epsilon^2dt^2+dx^2),\qquad
-\pi/2<x<\pi/2,\qquad t_{\rm cross}=\pi/\epsilon.
$$

In the measured boundary time $t$ and optical coordinate $z=x/\epsilon$, the constant-curvature equation for $g=e^{2A(z)}(-dt^2+dz^2)$ is $A''=e^{2A}/\ell_{\rm AdS}^2$. The symmetric solution centered at $z=0$ gives $e^A=\ell_{\rm AdS}\epsilon\sec(\epsilon z)$. The pole fit recovers $\epsilon$. The curvature radius is physical theory input in this step. At coupling $\mu=0.00125$, the same-side fit gives $\epsilon=0.0612258$ and one-way null time **51.3116**. The ratio for the lowest training pole, $\omega_0/\epsilon$, moves from 0.2716 at $\mu=0.005$ to 0.2587 at $\mu=0.00125$, toward the conformal value 0.25. The maximum relative energy error on the next five poles at the weakest coupling is **4.49%**. 64k grid ([archive reference 5](#research-archive-5)) · 128k grid ([archive reference 6](#research-archive-6)) · 256k grid and weak-link continuation ([archive reference 1](#research-archive-1))

## Predict the signed opposite-side signal

A round trip puts every mode of the conformal tower back in phase up to a common factor. A one-way trip gives the alternating signs $(-1)^n$ after removing the same common phase. This is the complementary phase observation from the golden-clock work in a Lorentzian setting. At the weakest coupling, all eight independently measured opposite-side bands alternate as predicted. Their signed cross weights, relative to the same-side weights, run from magnitudes 0.9975 at the first band to 0.8827 at the eighth. A six-point modular observation aliases labels in the series of bands and leaves parity visible. The 36-point and 109-point phase grids in the arithmetic control resolve the labels. Signed spectra and modular control ([archive reference 1](#research-archive-1))

For matched Hann apertures of half-width $0.32\,t_{\rm cross}$, the pure conformal tower predicts the weakest-link complex cross response with **6.03% relative RMS error** in the declared arrival window. Using the measured same-side line shapes and weights with the metric's opposite-side parity reduces the error to **0.62%**. The ideal tower puts the smeared retarded peak at $1.135\,t_{\rm cross}$ and the native response peaks at $1.150\,t_{\rm cross}$. The early signed response, measured in a window where both apertures fit before the ideal null time, falls to 1.91% of the arrival maximum in this run. Thermal tails, finite broadening and direct boundary coupling are present in the native calculation. The link-off saddle has a maximum signed cross spectral density of about $2.0\times10^{-14}$. Opposite-side forecasts and early windows ([archive reference 1](#research-archive-1)) · [Finite-coupling corrections to the conformal light cone](https://arxiv.org/abs/1804.00491)

## A finite quantum receiver follows the clock

At leading order in $1/N$, distinct fixed-flavor probes are described by the saddle two-point functions. Realize the positive two-by-two spectral density as a passive Gaussian reservoir. One sender memory and one receiver memory on each of two independent fermion rails couple through compact Hann switching windows. The sender encodes one fermion in either rail. The receiver reports the single-fermion sector and flags the other outcomes. The same-side clock fixes the memory gap and the sweep of receive windows. The measured opposite-side spectrum drives the held-out calculation. A forecast uses the same-side spectral weights and the geometric parity. Another forecast uses the ideal geometric tower and one total same-side spectral normalization. All runs keep the reservoir noise in the completed instrument. Quantum detector source ([archive reference 7](#research-archive-7))

For identical rails, let $\eta$ denote transmissivity and $n$ receiver occupation due to the bath with the input empty. The correct and incorrect branch probabilities are $s=(\eta+n)(1-n)$ and $f=(1-\eta-n)n$. Logical off-diagonal entries transfer with coefficient $\eta$. The success Choi operator has a negative reference partial transpose when $\eta>f$. The memory evolution preserves one-particle norm. The disconnected control has zero transmission to numerical precision including with a nonzero false receipt background. The flagged channel counts false receipts and all erasures. In the finest run, 42 of 150 native receiver settings retain entanglement on receipt. Five settings have positive maximally mixed coherent information. At $\mu=0.04$, the strongest tested receiver uses the center $1.16\,t_{\rm cross}$ and has **80.26% mean receipt**, **0.9793 conditional Bell fidelity**, and **0.462 qubits per prepared use** as an achievable lower bound for independent resets of the specified Gaussian instrument. With the center fixed at $t_{\rm cross}$ the same aperture and coupling give a lower bound of $0.0169$. 128k detector check ([archive reference 8](#research-archive-8)) · 256k detector and full Choi data ([archive reference 2](#research-archive-2))

The forecast using the geometric parity and measured same-side spectrum selects the same best tested center at $\mu=0.04$ and predicts a rate of 0.384 there. The ideal tower places the receiver optimum earlier and its predicted rate at that tested native optimum is negative. Widening the measured energy band to 1.95 preserves the positive results at $\mu=0.04$ and $\mu=0.015$. At the latter it changes the best rate from 0.141 to 0.128. At the weakest link the geometric response fits better and entanglement is still present conditionally, while the achievable rate bound stays negative. The metric tests and the communication-rate tests therefore have separate operating regimes. The channel is a leading large-$N$ Gaussian probe calculation with a resolved energy band. Backreaction on the saddle and the finite-$N$ quantum metric remain separate. Extended-band Choi data ([archive reference 9](#research-archive-9))

## A second mass resolves the conformal ambiguity

Null arrival determines optical length. For a static strip $ds^2=F(z)(-dt^2+dz^2)$, the massive scalar equation also sees the conformal factor through $K_m=-\partial_z^2+V(z)+m^2F(z)$. Here $V$ is an unknown mass-independent potential. One mass sees only $V+m^2F$. In a finite regular strip discretization, the boundary moments $\langle e_1,K_m^j e_1\rangle$ determine the Jacobi coefficients using the Stieltjes recurrence. For an $M$-site irreducible Jacobi matrix, the first $2M$ moments suffice. Two masses recover the factor by subtracting the two measured potentials and dividing by $m_2^2-m_1^2$. This applies the same nuisance separation used in the Maxwell and Einstein coefficient solvers. Boundary spectral inversion for specified continuum wormhole families has a related two-mass formulation. [Two-mass continuum inverse](https://arxiv.org/abs/2207.02225) · Finite moment inverse source ([archive reference 10](#research-archive-10))

The 12-, 24-, and 36-site exact arithmetic runs reconstruct both the positive factor and the common potential at every interior site using only two left boundary moment sequences. All three cases reproduce the Jacobi coefficients modulo 109, with independent checks at 53 and 113. A held-out third mass predicts the full right finite-aperture retarded response to machine equality in that stencil. A second geometry has identical data for the first mass and changes the third-mass trace by **2.47% RMS** at 36 sites. This gives a concrete observer that certifies the conformal factor in the stated inverse class. Applying it to the microscopic geometry will require operators with independently calibrated masses and a verified common radial generator. Exact recovery, radix controls, and third-mass trace ([archive reference 3](#research-archive-3))

The follow-up adds physical spectator calibrations and tests the finite-data kernel of the two-mass inverse. Two smooth negatively curved metrics can agree on a finite two-mass pole record and have different detector responses. Adding the same-side spectral weights improves the held-out waveform forecasts. Two separately hybridized probes support the clock in selected settings once their boundary kinetic terms are included, with a remaining regulator and probe-calibration dependence. [Microscopic mass probes and conformal ambiguity](mass-probes-and-lorentzian-conformal-recovery.md)

## Reproduction

The runs used Beast CPU with one BLAS thread. The following commands run the finest saddle, its detector, the wider-band check, and the exact inverse from the experiment directory. Use fresh output paths.

~~~sh
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python3 -B syk_lorentzian_metric.py /tmp/syk-lorentzian-saddle.json --grid 262144 --beta 2200 --damping 2.5 --max-steps 3200 --couplings .12 .04 .025 .015 .009 .005 .0025 .00125 0
python3 -B syk_lorentzian_detector.py /tmp/syk-lorentzian-detector.json /tmp/syk-lorentzian-saddle.json --steps 460 --bin-steps 8 --couplings .04 .015 .005 .0025 .00125
python3 -B syk_lorentzian_detector.py /tmp/syk-lorentzian-extended.json /tmp/syk-lorentzian-saddle.json --steps 460 --bin-steps 8 --cutoff-multiple 64 --couplings .04 .015 .005 .0025 .00125
python3 -B lorentzian_conformal_inverse.py /tmp/lorentzian-conformal-inverse.json
~~~

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-saddle-256k/job-2eb1aafc0c72/report.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-detector-256k/job-e6421c7470d0/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/lorentzian-conformal-inverse/job-2091513015a9/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_lorentzian_metric.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-saddle-64k/job-794301ab0a1d/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-saddle-128k/job-96c06fdb50c1/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/syk_lorentzian_detector.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-detector-128k/job-0fdb5b011cfb/report.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/syk-lorentzian-detector-extended-band/job-93c8e90aef86/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/lorentzian_conformal_inverse.py`
