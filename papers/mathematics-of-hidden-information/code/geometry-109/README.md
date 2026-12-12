# Reproducing 109 and the Geometry of Hidden Information

## Four-copy RST replica and observer checks

Run these from this directory with Python, NumPy, SciPy, and mpmath.

```sh
python3 -B rst_mixed_read.py
python3 -B rst_physical_swaps.py
python3 -B rst_signed_boundary_channel.py
python3 -B rst_marked_topology.py
python3 -B rst_four_copy.py
python3 -B rst_four_copy_cap.py
python3 -B rst_auxiliary_connection.py
python3 -B rst_accessory_channel.py
python3 -B rst_annulus_selector.py
python3 -B rst_chiral_interface.py
python3 -B rst_wall_shock_seam.py --collar-transfer
python3 -B rst_coherent_history_control.py
python3 -B rst_causal_receiver.py
```

The physical swap replay gives absolute ordinary-channel traces in a declared modular-frequency detector, with the exact marked zeros and a channel control at the identical unmarked density. It checks the four-copy qubit permutation identity and the symplectic directions missed by the affine read. The other runs reproduce the marked contractions, frozen four-copy Neumann calculation, observer-to-tip branch mixture, and prescribed observer cap and complex minus junction. The archive leaves the microscopic cap and partial weights unspecified. Physical swaps ([archive reference 1](#research-archive-1)) · Replica contractions ([archive reference 2](#research-archive-2)) · Four-copy geometry ([archive reference 3](#research-archive-3)) · Cap and minus junction ([archive reference 4](#research-archive-4)) · Auxiliary connection ([archive reference 5](#research-archive-5)) · Matter channel ([archive reference 6](#research-archive-6))

The collar replay records the fixed-mass Schwarzian bound for the archived real endpoint jets. The history replay checks bounded signed Fock witnesses, calculates the one-quantum output filter, and verifies exact finite-block polynomials for the affine-vacuum partial transpose. Collar data ([archive reference 7](#research-archive-7)) · History data ([archive reference 8](#research-archive-8))

The causal receiver replay evaluates the two-moment cost at three aperture widths and checks the common-shift frequencies of the 109-phase energy filter using integer coefficients. Receiver and affine-filter data ([archive reference 9](#research-archive-9))

## Geometry, clock, and wave calculations

Run these from this directory with Python 3.10 or newer and NumPy, SciPy, and SymPy installed. The optional figure script also uses Matplotlib.

```sh
python3 replay.py > /tmp/geometry-109-schwarzschild.json
python3 experiments.py > /tmp/geometry-109-waves-and-heat.json
python3 predictions.py > /tmp/geometry-109-predictions.json
python3 dimension_fold.py > /tmp/geometry-109-dimensions-and-fold.json
python3 negative_geometry.py > /tmp/geometry-109-negative-geometry.json
python3 light_shells.py > /tmp/geometry-109-light-shells.json
python3 logarithmic_geometry.py > /tmp/geometry-109-logarithmic-geometry.json
python3 schwarzschild_photon.py > /tmp/schwarzschild-photon.json
python3 -B ../standing_wave_volume_gradiometer.py > /tmp/geometry-109-standing-wave-volume-gradiometer.json
python3 -B continuum_golden.py > /tmp/geometry-109-continuum-golden.json
python3 -B continuum_golden.py --fractional > /tmp/geometry-109-continuum-golden-fractional.json
python3 -B quantum_maxwell_focus.py > /tmp/geometry-109-quantum-maxwell-focus.json
python3 -B chronological_maxwell_focus.py > /tmp/geometry-109-chronological-maxwell-focus.json
python3 -B maxwell_clock_backreaction.py > /tmp/geometry-109-maxwell-clock-backreaction.json
python3 -B quantum_clock_continuum.py > /tmp/geometry-109-quantum-clock-continuum.json
python3 -B quantum_clock_geometry.py > /tmp/geometry-109-quantum-clock-geometry.json
python3 -B canonical_clock_predictions.py > /tmp/geometry-109-canonical-clock-predictions.json
python3 -B clock_graviton_exchange.py > /tmp/geometry-109-clock-graviton-exchange.json
python3 -B clock_radiative_gravitons.py > /tmp/geometry-109-clock-radiative-gravitons.json
python3 -B clock_recoil_exchange.py > /tmp/geometry-109-clock-recoil-exchange.json
python3 -B clock_velocity_matching.py > /tmp/geometry-109-clock-velocity-matching.json
python3 -B clock_next_order_matching.py > /tmp/geometry-109-clock-next-order-matching.json
python3 -B clock_logarithmic_matching.py > /tmp/geometry-109-clock-logarithmic-matching.json
python3 -B clock_quadrupolar_continuum.py > /tmp/geometry-109-clock-quadrupolar-continuum.json
python3 -B clock_hard_response_matching.py > /tmp/geometry-109-clock-hard-response-matching.json
python3 -B clock_material_phase_matching.py > /tmp/geometry-109-clock-material-phase-matching.json
python3 -B clock_covariant_quadrupole_exchange.py > /tmp/geometry-109-clock-covariant-quadrupole-exchange.json
python3 -B clock_resonance_finite_matching.py > /tmp/geometry-109-clock-resonance-finite-matching.json
python3 -B clock_tracefree_source_matching.py > /tmp/geometry-109-clock-tracefree-source-matching.json
python3 -B clock_inclusive_soft_matching.py > /tmp/geometry-109-clock-inclusive-soft-matching.json
python3 -B clock_total_detector_matching.py > /tmp/geometry-109-clock-total-detector-matching.json
python3 -B clock_coupling_family_replay.py > /tmp/geometry-109-clock-coupling-family-replay.json
python3 -B clock_power_mixed_difference.py > /tmp/geometry-109-clock-power-mixed-difference.json
python3 -B clock_source_control_closure.py > /tmp/geometry-109-clock-source-control-closure.json
python3 -B clock_production_microscopic_matching.py > /tmp/geometry-109-clock-production-microscopic-matching.json
python3 plot_prediction.py /tmp/geometry-109-predictions.json /tmp/geometry-109-revival.png
python3 plot_reversal.py /tmp/geometry-109-negative-geometry.json /tmp/geometry-109-reversal.png
python3 plot_light_shells.py /tmp/geometry-109-light-shells.json /tmp/geometry-109-light-shells.png
python3 plot_logarithmic_geometry.py /tmp/geometry-109-logarithmic-geometry.json /tmp/geometry-109-logarithmic-geometry.png
```

`receipts/` ([archive reference 10](#research-archive-10)) contains the original result files for the Schwarzschild replay, the wave and thermal experiments, the forecasts and quantum revival, and the quartic-character depth calculation. The replay uses the original golden bridge solver and the circular-orbit model from the workspace's Schwarzschild replay. The archived JSON files retain the original numerical results. Floating-point residuals can vary with the numerical libraries and platform.

The [essay](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md) presents the derivations, the comparison prime, and the scope of the predictions. The older notes cited there remain in the sibling Obsidian vault.

The [dimension and recovery follow-up](../../109-dimensions-and-quadratic-recovery.md) uses the archived Einstein radius coefficients ([archive reference 11](#research-archive-11)) and records its replay output ([archive reference 12](#research-archive-12)).

The [negative-symmetry follow-up](../../109-negative-symmetries-and-quantum-predictions.md) uses the archived Schwarzschild loop and records the comparison primes, quantum phase reads, and three-digit forecasts ([archive reference 13](#research-archive-13)).

The [light-shell follow-up](../../109-light-shells-and-dark-reads.md) records the Maxwell probe ranks, lensing shear, coherent combiner, and Schwarzschild ray results ([archive reference 14](#research-archive-14)).

The [logarithmic-geometry follow-up](../../ln109-and-logarithmic-geometry.md) records round-trip ray quadrature, exact loop Green functions, and eight-digit boost logarithms ([archive reference 15](#research-archive-15)).

The [single-photon detector calculation](../../schwarzschild-single-photon-detector.md) records the complex Schwarzschild scattering amplitudes, photon counts, and threshold controls ([archive reference 16](#research-archive-16)).

The [continuum-gradiometer paper](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md) gives the
first-order Einstein–Maxwell metric and the proper-volume read. Its
replay receipt ([archive reference 17](#research-archive-17)) includes the
symbolic field equation checks, the three-volume records, and the fixed-physics
grid and null controls.

Its [real-line limit](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#6-the-real-line-continuum-limit)
uses the native odd-ring lens and an analytic Gaussian propagator.
The continuum replay receipt ([archive reference 18](#research-archive-18)) records the carrier control,
grid comparisons, coherent superposition, and finite-versus-real-line return.

The fractional-tick replay ([archive reference 19](#research-archive-19)) checks the
continuous path through the native ticks, the convergence of two half ticks to
one full tick, and the predicted half-tick vacuum overlap.
[Construction and convergence proof](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#64-fractional-ticks-on-the-same-grid)

For a sample half tick from the centered vacuum at $\hbar=1$, use the Python API.

```python
from continuum_golden import Gaussian, GoldenGrid

grid = GoldenGrid(109**2)
vacuum = Gaussian().sampled(grid.position, grid.spacing)
after_half_tick = grid.evolve(vacuum, 0.5)
```

The [quantum Maxwell section](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#7-the-quantum-maxwell-stress-and-its-pointer)
gives the fixed-volume field and ideal qubit detector. Its
replay receipt ([archive reference 20](#research-archive-20)) records the vacuum and
coherent fluctuation sums, analytic cutoff-tail bounds, and finite-gain qubit
reads.

The [chronological gradiometer](../../chronological-maxwell-gradiometer.md)
derives the ordered vacuum phase and its calibration. The
chronological replay receipt ([archive reference 21](#research-archive-21))
includes the log-slope control, the coherent cutoff sweep, and the
time-dependent forward and reverse pointer integrations.

The [fixed-gain and backreaction calculation](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/maxwell-clock-finite-gain-and-backreaction.md)
has a replay receipt ([archive reference 22](#research-archive-22)) for the finite-gain
pointer, symbolic metric source, reciprocal support dynamics, and subtracted
retarded vacuum force.

The [quantum-clock continuum paper](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/quantum-clock-maxwell-continuum.md)
gives the coupled Hamiltonian and its cutoff proof. Its
replay receipt ([archive reference 23](#research-archive-23)) records the exact static
vacuum calibration, an independent Riccati check, and finite-truncation
quantum-clock and entanglement results.
The clock geometry replay ([archive reference 24](#research-archive-24)) records the
ground-state overlap check and the static and driven vacuum inertia sums.
The canonical prediction replay ([archive reference 25](#research-archive-25))
checks the golden-step overlap, the Maxwell tangent away from $q=0$, and the
spectral reconstruction of the metric from the clock's inertia.

The two-photon and tidal-clock paper ([archive reference 26](#research-archive-26))
derives the conserved tree exchange and compares harmonic and Poisson gauge.
Its replay receipt ([archive reference 27](#research-archive-27)) records the symbolic
Ward checks, the scalar, vector and tensor contributions, and the fixed-packet
cutoff bounds.

The [radiative-graviton paper](../../clock-radiative-gravitons.md) adds
propagating gravitons to the calibrated clock. Its
replay receipt ([archive reference 28](#research-archive-28)) records the trace
control, a coupled-oscillator response solve, direct pulse evolution, the
shared Maxwell and graviton overlap, and both cutoff and box-size sweeps.

The [mobile-support matching paper](../../clock-recoil-and-photon-graviton-matching.md)
compares the one-graviton and two-photon contributions to the two clock
readouts. Its replay receipt ([archive reference 29](#research-archive-29)) contains
the explicit polarization sum, recoil sweep, independent pulse quadrature,
retarded absorption check, and response cutoff sweep.

The [moving tidal vertex paper](../../clock-velocity-tidal-matching.md)
derives the shared first inverse-mass factor. The
replay receipt ([archive reference 30](#research-archive-30)) records the spectrum
and readout slopes, independent moving-frame pulse quadratures, and the
high-frequency diagnostic of the specified finite-mass vertex.

The [next-order continuum paper](../../clock-next-order-continuum-matching.md)
proves the minimal isotropic result and computes a separately matched
curvature-squared channel. Its replay ([archive reference 31](#research-archive-31))
records the direct and exchange Ricci cancellation, polarization controls,
independent pulse integrations, matching check and compactified base-109 grids.

The [logarithmic refinement paper](../../clock-logarithmic-refinement.md)
derives the fixed-center log coefficient and finite-mass saturation.
Its replay receipt ([archive reference 32](#research-archive-32)) checks integer
and real base-109 depths, grouped shells, the finite part, the shell inverse,
and the large-mass saturation formula.

The continuous quadrupolar paper ([archive reference 33](#research-archive-33))
derives the reference two-graviton spectrum and soft subtraction.
Its replay receipt ([archive reference 34](#research-archive-34)) checks the
exact tensor polynomial, the full pulse and dispersive integrals, the
conserved recoil soft integral, and the two-band matching inverse.

The hard-response paper ([archive reference 35](#research-archive-35))
gives the boosted pair finite part, mass-monopole tail readouts, and
duration-scan inverse. Its replay ([archive reference 36](#research-archive-36))
checks the finite-part conversion, ultraviolet powers, mismatch of soft
currents at finite mass, and reconstruction from independent duration data.

The passive material and phase-matching paper ([archive reference 37](#research-archive-37))
derives a dressed material spectrum and recovers the complex susceptibility
from delayed Ramsey pulse pairs. Its replay ([archive reference 38](#research-archive-38))
checks the driven response by spectral and resolvent calculations, evaluates
the two-excitation loss, and reconstructs the susceptibility and local phase
coefficients from synthetic time-domain data.

The [covariant quadrupole exchange paper](../../clock-covariant-quadrupole-exchange.md)
specifies a scalar-fed spin-two actuator and derives its hard, recoiling two-graviton
spectrum. Its replay ([archive reference 39](#research-archive-39)) compares two
phase-space calculations, checks the passive self-energy and width, and verifies
the two continuum reads of the matched local contact.

The finite matching paper ([archive reference 40](#research-archive-40))
has two replays. Finite resonance ([archive reference 41](#research-archive-41))
checks the diagonal and crossed finite-width limits, both Dalitz boundaries, and
the production-vertex cut. Trace-free source ([archive reference 42](#research-archive-42))
checks the hard tidal tensor, exact recoil and the elastic virtual dispersions.

The inclusive soft and total matching paper ([archive reference 43](#research-archive-43))
gives a lifetime-dependent soft kernel and the resonant Maxwell routes. Its
replay ([archive reference 44](#research-archive-44)) verifies the pole overlap,
spin correlations, real–virtual cutoff removal, the Maxwell widths and
production density, and the closed hard-contact spectrum.

The finite measurement paper ([archive reference 45](#research-archive-45))
documents normalized input, acquisition shapes and error budgets for both clock
readouts. The solver ([archive reference 46](#research-archive-46)) supports waveform export,
physical-record analysis, and a three-observation coupling-family estimate. The
receipt ([archive reference 47](#research-archive-47)) checks the same analysis on
two theoretical records against independent time-domain and spectral integrals.

The public-data benchmark ([archive reference 48](#research-archive-48)) pins five files
from four Zenodo records and exercises the same compact-pulse solver with a
finite-band spectrum reconstructed from measured thermal power. The first run
downloads about 180 MB. The cache supports later offline runs.
Benchmark code ([archive reference 49](#research-archive-49)) · Receipt ([archive reference 50](#research-archive-50))

~~~sh
python3 -B clock_public_data_benchmark.py --cache /tmp/clock-data > /tmp/clock-public-data.json
python3 -B clock_public_data_benchmark.py --cache /tmp/clock-data --offline > /tmp/clock-public-data-offline.json
~~~

The controlled-coupling replay ([archive reference 51](#research-archive-51))
integrates the finite-width pair before taking the weak-coupling limit for
Ramsey and driven response. Its receipt ([archive reference 52](#research-archive-52))
compares the two integration orders and records the selected trace-free terms,
soft and Maxwell contributions, and hard-contact differences.

The two-power replay ([archive reference 53](#research-archive-53)) applies mixed and divided
differences at coupling offsets \(g^2\) and \(g^e\) after integrating the selected
continuum sectors. Its receipt ([archive reference 54](#research-archive-54))
keeps both uncentered and centered reads, the scalar quadrature comparison,
and the fixed-coupling ambiguity control.

The fixed-coupling assembler ([archive reference 55](#research-archive-55)) uses a hard
contrast and three coherent Born-reference powers. Run it with
`--record path/to/source-control.json` for one calibrated weighted observable.
The research note ([archive reference 56](#research-archive-56)) gives the
record fields and the receipt ([archive reference 57](#research-archive-57))
contains example inputs for both models.

The microscopic matching replay ([archive reference 58](#research-archive-58))
uses mpmath for the analytic threshold jet in the crossed vertex. Its
receipt ([archive reference 59](#research-archive-59)) gives the
two-cut and tensor-contraction checks and the full-frequency reference reads.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-physical-swaps.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-marked-topology.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-four-copy.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-four-copy-cap.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-auxiliary-connection.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-accessory-channel.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-wall-collar-transfer.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-coherent-history-control.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-causal-receiver.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/einstein-selected-radii109.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/dimensions-and-quadratic-fold.json`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/negative-geometry.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/light-shells.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/logarithmic-geometry.json`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/schwarzschild-photon.json`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/standing-wave-volume-gradiometer.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/continuum-golden.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/continuum-golden-fractional.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/quantum-maxwell-focus.json`
- <a id="research-archive-21"></a>Archive reference 21 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/chronological-maxwell-focus.json`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/maxwell-clock-backreaction.json`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/quantum-clock-continuum.json`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/quantum-clock-geometry.json`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/canonical-clock-predictions.json`
- <a id="research-archive-26"></a>Archive reference 26 · `research/papers/mathematics-of-hidden-information/clock-maxwell-graviton-exchange.md`
- <a id="research-archive-27"></a>Archive reference 27 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-graviton-exchange.json`
- <a id="research-archive-28"></a>Archive reference 28 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-radiative-gravitons.json`
- <a id="research-archive-29"></a>Archive reference 29 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-recoil-exchange.json`
- <a id="research-archive-30"></a>Archive reference 30 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-velocity-matching.json`
- <a id="research-archive-31"></a>Archive reference 31 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-next-order-matching.json`
- <a id="research-archive-32"></a>Archive reference 32 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-logarithmic-matching.json`
- <a id="research-archive-33"></a>Archive reference 33 · `research/papers/mathematics-of-hidden-information/einstein-maxwell-clock-continuous-matching.md`
- <a id="research-archive-34"></a>Archive reference 34 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-quadrupolar-continuum.json`
- <a id="research-archive-35"></a>Archive reference 35 · `research/papers/mathematics-of-hidden-information/clock-hard-recoil-and-continuous-inverse.md`
- <a id="research-archive-36"></a>Archive reference 36 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-hard-response-matching.json`
- <a id="research-archive-37"></a>Archive reference 37 · `research/papers/mathematics-of-hidden-information/clock-material-mode-and-phase-matching.md`
- <a id="research-archive-38"></a>Archive reference 38 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-material-phase-matching.json`
- <a id="research-archive-39"></a>Archive reference 39 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-covariant-quadrupole-exchange.json`
- <a id="research-archive-40"></a>Archive reference 40 · `research/papers/mathematics-of-hidden-information/clock-resonance-and-tracefree-finite-matching.md`
- <a id="research-archive-41"></a>Archive reference 41 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-resonance-finite-matching.json`
- <a id="research-archive-42"></a>Archive reference 42 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-tracefree-source-matching.json`
- <a id="research-archive-43"></a>Archive reference 43 · `research/papers/mathematics-of-hidden-information/clock-inclusive-soft-and-total-matching.md`
- <a id="research-archive-44"></a>Archive reference 44 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-inclusive-soft-matching.json`
- <a id="research-archive-45"></a>Archive reference 45 · `research/papers/mathematics-of-hidden-information/clock-total-observable-acquisition.md`
- <a id="research-archive-46"></a>Archive reference 46 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_total_detector_matching.py`
- <a id="research-archive-47"></a>Archive reference 47 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-total-detector-matching.json`
- <a id="research-archive-48"></a>Archive reference 48 · `research/papers/mathematics-of-hidden-information/clock-public-data-benchmarks.md`
- <a id="research-archive-49"></a>Archive reference 49 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_public_data_benchmark.py`
- <a id="research-archive-50"></a>Archive reference 50 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-public-data-benchmark.json`
- <a id="research-archive-51"></a>Archive reference 51 · `research/papers/mathematics-of-hidden-information/clock-coupling-family-continuum.md`
- <a id="research-archive-52"></a>Archive reference 52 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-coupling-family-replay.json`
- <a id="research-archive-53"></a>Archive reference 53 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_power_mixed_difference.py`
- <a id="research-archive-54"></a>Archive reference 54 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-power-mixed-difference.json`
- <a id="research-archive-55"></a>Archive reference 55 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_source_control_closure.py`
- <a id="research-archive-56"></a>Archive reference 56 · `research/papers/mathematics-of-hidden-information/clock-fixed-coupling-source-controls.md`
- <a id="research-archive-57"></a>Archive reference 57 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-source-control-closure.json`
- <a id="research-archive-58"></a>Archive reference 58 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_production_microscopic_matching.py`
- <a id="research-archive-59"></a>Archive reference 59 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-production-microscopic-matching.json`
