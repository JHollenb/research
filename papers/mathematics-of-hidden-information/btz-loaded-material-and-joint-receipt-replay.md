# Loaded material calibration and the joint BTZ focusing and receipt read

The material inversion and the geometry-conditioned channel read now have separate executable results. The material test identifies a specified law from independently varied strain in the nonlinear classical model and distinguishes calibrated comparison laws. The quantum replay evaluates focusing, timing, erasure, and coherent opposite-order receipt on one evolved state of the archived joint model. The two experiments use the classical material solver and the regulated joint quantum solver, respectively. Neither supplies a physical measurement of an otherwise unspecified detector material. [Two-sided geometry and receipt criterion](btz-two-sided-portal-geometry-and-receipt.md)

## Calibrate the strain at fixed material coordinates

For the label action \(-2\pi\int r\sqrt{-h}P(c,X,Y)\), \(Y=h^{ab}X_{,a}X_{,b}\), the label alone contributes
\[
 T^{(X)}_{kk}=2P_Y(kX)^2,\qquad T^{(X)\varphi}{}_\varphi=-P .
\]
The calibrated null direction and label gradient fix the normalization for \(P_Y\). The angular pressure fixes the value of \(P\), including the function of \(c,X\) that would be free after integrating \(P_Y\) in \(Y\). Each relation is evaluated at the same material \(c,X\). The known clock, optical fields and conserved opening source contribute separately to the total stress.

### Invert the stress in the nonlinear material solver

The characteristic code changes the incoming label-gradient scale among \(0.9,1,1.1\), with the clock data, derivative interaction, supports, and gate held fixed. Each run locates the same \((c,X)=(1.51198,1.103365)\) by inverting the evolved clock and label fields. Their coordinate locations differ. Extract the total null flux from each null constraint using independently differentiated metric samples, and the total angular pressure from \(p_\varphi=(-R_h/2-1)/\kappa\). Subtract the other fields' stresses and solve both material identities. This reads the existing canonical material model from its output geometry rather than using its analytic constitutive coefficients in the inversion.

On the finer \(1440\times192\) grid the measured strains are \(0.16707,0.44532,0.85965\). The angular reads give \(P=0.08282,0.22195,0.42911\), with a common negative offset of about \(7.1\times10^{-4}\) compared with the prescribed \(Y/2\). The maximum error over both null estimates is \(0.00546\) for \(P_Y=0.5\). The three inferred strains differ while the material coordinates match to \(1.2\times10^{-11}\). This is a geometric check of the calibration with the explicit canonical label law used in the classical model. The smaller conformal and null residuals are amplified by \(1/\kappa\) during stress extraction.

### Test the material response hidden by the reference

At \(Y_0=1.3\), compare \(P_0=Y/2\) with \(P_1=Y/2+0.065(Y-Y_0)^4+0.04(Y-Y_0)^6\). Independent symmetric metric variations in a calibrated local tetrad generate the stress observations. The two laws agree in both reads at the reference. Vary the strain along a golden-spaced set of offsets \(0,\pm0.7,\pm0.7/\varphi,\pm0.7/\varphi^2\) to identify the coefficients within this declared quartic and sextic family. Refitting both null directions and the angular pressures separates the laws, recovering \(0.065\) and \(0.04\) within \(1.5\times10^{-11}\) across the crossed variation steps. Four other strain settings were withheld from the fit. At \(Y=1.84\), the change in one normalized null-frame stress is about \(0.377435\) in the model units. The largest held-out null-stress prediction error is \(2.1\times10^{-11}\). These finite variations are synthetic stress observations, with no estimated apparatus noise. The exact observer rank concerns the specified two-coefficient family. The actual material law needs observations across the strain range or an independently specified constitutive class. Calibration code ([archive reference 1](#research-archive-1)) · Crossed calibration and nonlinear geometry data ([archive reference 2](#research-archive-2))

## Read focusing, time bins, and erasure on one quantum state

Replay the archived preparation with 12 affine momenta, 128 time cells, support cap 24, and photon cap three. At the final state, resolve the sign of the original linearized focusing observable, measured relative to its support-vacuum reference. The two effects are its negative and nonnegative spectral projections. The focusing measurement acts on the support. The timing and rail measurements act on the optical port, so the effects commute. Resolve the Choi matrix in every geometry sign and reception bin. Compute the erasure block with the **subnormalized** reference state of that geometry flag. This preserves trace even when the reference marginal of a selected flag is below one.

Both signs retain entanglement between Bob and Alice's reference. In the common-forward arm the two signs have probabilities \(0.49999856\) and \(0.50000144\), conditional receipt \(0.5738683582\) and \(0.5738683490\), and conditional negativities \(0.2861526148\) and \(0.2861526102\), with erasure included in each conditioned instrument. Keeping the sign and timing flags, forward coherent information is \(0.1383974881\) bits per independently prepared use. The detector-link-off control gives zero receipt for both geometry signs and coherent information \(-1\) bit. Summing the new sign flags recovers the archived unfocused success matrices within \(8.1\times10^{-15}\) and the erasure blocks within \(3.1\times10^{-14}\).

For the coherent opposite-order test, the opposite-minus-swapped success coherence in the negative and nonnegative flags respectively is \(-1.7681720\times10^{-9}i\) and \(-1.7681812\times10^{-9}i\), up to roundoff in the real parts. Their sum agrees with the existing unconditional read. These are separate contractions of the two signs of the very same evolved support, reference, and detector state. The four mirrored ticks recover each signed contrast. The two-party 0 and 27 tick parity inverse also reconstructs each sign- and timing-resolved opposite-order Choi block from its computed analyzer expectations. These are numerical expectations of the native output instrument. Native replay job and full joint blocks ([archive reference 3](#research-archive-3)) · Geometry-conditioned channel and phase replay ([archive reference 4](#research-archive-4)) · Readout code ([archive reference 5](#research-archive-5))

The geometry sign measures the linearized quantum support contribution in the declared model. The experiment now puts that measured geometry record and entanglement in a single quantum instrument. The nonlinear classical material calibration is a different calculation. A causal-path certification for the original fully loaded apparatus requires its nonlinear geometry and actual material response in that same quantum preparation.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_loaded_strain_calibration.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/btz-loaded-strain-calibration.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/btz-joint-geometry-instrument/job-f992d23aba7d/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/btz-focusing-channel-read.json`
- <a id="research-archive-5"></a>Archive reference 5 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/btz_focusing_channel_read.py`
