# Pre-registered predictions: BTZ row-defect certificate

Written: Tue Dec  1 02:59:59 PST 2026 (before any certificate job ran; probe job-9c27e2f5b5fb only checked the Beast environment).

Model: archived frozen loaded BTZ path (compactness 0.02), Neumann meter (65 modes, half-length 0.008, speed 0.1),
collector at R = -0.0081, field lattice h = 25/6 to bandwidth 6400 (1536 nodes), 2048 uniform exponential-midpoint
steps, tau = 0.3/2048 = 1.4648e-4, coupling 1.3, switch halfwidth 0.15. Three active 4800-mixer ports
(archive indices 41, 49, 55) and the compact field witness (window 0.246/0.023, creation penalty 0.3).

Local prechecks already made (laptop, <1 s, small arrays; MEASURED): 86 Hermite knots in the switch window,
knot spacing 3.50e-3; x'' jumps at knots max 2.12e-6 against typical x'' = 0.176, so the relative jump of
G' at a knot is <= 1.7e-5; speed 0.1079..0.1594; sigma_max of the real kernel J = [Re C | Im C] is 76.7..77.3,
so ||G(t)|| = 1.3 * switch(t) * 77 and A_0 = int ||G|| dt = 1.3 * 0.15 * 1.2069 * 77 = 18.1 (e^{A_0} = 7e7 is
vacuous; a stepped-propagator norm with checkpoints is needed). Energy relative bound g*kappa = 0.71..0.76 < 1.

Grid conventions (user directive): 109^-k grid for magnitudes, ln 109 = 4.6913 as the log step, dense dimensions
12, 24, 36, 54, 81, 27, 108 for counts; 13 and 110 are void controls. Mixed read for signs.

## P1. Certified row defect d (time step, exact projected generator, uniform 2048 steps)
Derivation: local relative midpoint error (theta' tau)^2/24 with theta' = p s +- E_n on the rows' dominant
band p = 400..1000, E_n = 60..200 gives theta' tau = 0.015..0.03 and 1e-5..4e-5 per unit integrated coupling;
integrated coupling on the rows is O(1) (receipt 0.61). Remainders and stepped-propagator factors (1.3..2) add
up to a factor 3. Measured 2048->4096 score change 1.216e-5 bits is consistent with rows moving by
~1e-5..3e-5 if the score sensitivity is 1..3 bits per unit row change (well below K = 252).
Prediction: d in [109^-2.5, 109^-2] = [8.1e-6, 8.4e-5]; point value 109^-2.25 = 2.6e-5.
Sign (mixed read): the continuum signed score exceeds the 2048-step score (refinement moved it up by 1.2e-5).
Linear charge 252 d: in [2.0e-3, 2.1e-2] bits; point 6.6e-3 bits. Budget 0.1009 bits: closes.
Compact witness: same d, charge < 2.26e-3 needed... prediction: d < 2.26e-3 holds (margin >= 27x).
A2 target d < 5.43e-5: prediction 50/50; point value 2.6e-5 passes, upper end fails.

## P2. Time-step charge split: smooth cells vs knot cells
Derivation: knot term per knot cell <= tau^2/8 * ||Delta G' w|| with Delta G'/G <= 1.7e-5 (measured jump),
86 cells: 86 * (1.465e-4)^2/8 * 1.7e-5 * 100 = 4e-10.
Prediction: knot-cell charge < 109^-4 = 7.1e-9 in row norm; ratio knot/smooth < 109^-2.
Knot-aligned stepping: the 2048->4096 score change stays within a factor phi of the uniform 1.216e-5
(i.e. in [7.5e-6, 1.97e-5]); the knot alignment does NOT remove the dominant term. This contradicts
golden-bound-test R3 ("knot cells dominate", ASSERTED there).

## P3. Tail charge (hard band p > 6400 and meter n > 64)
Derivation: the forcing into omitted modes (1-P) G P w~ is driven by the rows' meter components at n >= 17
(sinc^6 suppression ~1e-5 for lower n at p = 6400). Those components are small because the smears have little
content at the resonant p ~ 150 n >= 2500. No rigorous infinite-dimensional propagator bound better than
e^{A_0^inf} (A_0^inf ~ 40) is available; the energy method has g kappa ~ 0.75 and loses a factor ~e^{2.6/(2c)}.
Prediction: integrated forcing norm int ||f|| dt in [109^-4, 109^-2] = [7.1e-9, 8.4e-5] relative to the row norm;
the Born (first-order, phase-cancelling) tail amplitude ||sum tau f_i|| is at least 109 times smaller than
int ||f|| dt. Field tail dominates meter tail by > 109. The tail charge remains UNCERTIFIED tonight
(asserted structural prediction); measured refinement evidence stays at 1.2e-10 bits (band) and roundoff (meter).

## P4. Image-sum alias of the even vacuum Gram
Derivation: eta_bound = 8 T^2/(pi^2 (L-T)^2) = 1.1615e-3 uses |K| <= 1/(L-T)^2 and ||F||_1^2 <= (8/pi) T^2 Q.
The explicit alternating sum has leading term (int F)^2 * sum_{m!=0} (-1)^m K(mL) = (int F)^2 * pi/(6 L^2)
(K = -1/(pi z^2)), and (int F)^2 << ||F||_1^2 for the trig-bump templates (orders >= 1: F^(0) = hw * bhat(k pi),
bhat decays super-polynomially; the dressed smear mixes orders 1..8 through the archived duals).
Prediction: eta_image / eta_bound in [109^-3, 109^-1] = [7.7e-7, 9.2e-3]; point 109^-2 = 8.4e-5, so
eta_image ~ 1e-7 and the replaced mesh charge < 0.063/109 = 5.8e-4 bits. Evaluation error of the image sum
< 109^-6 relative (smooth kernel, |z - z' + mL| >= L - T = 1.453, Gauss-Legendre on a band-limited F).
Sign (mixed read): the m = +-1 images dominate with the same sign, so Q_h - Q has the sign of
+pi/(6L^2) (int F)^2 > 0: the midpoint lattice OVERestimates the vacuum Gram.

## P5. Overlap constant c (1 - F <= Var(Q) <= c d^2)
Derivation: for vacuum, Var(Q) = ||X_sym||_F^2 / 4 for T = exp(X) (verified against (q^2+p^2)/2 -> 0 and
(q^2-p^2)/2 -> 1/2); rank(X) <= 4 on the two collector modes gives ||X_sym||_F^2 <= 4 d^2, so c_vac <= 1.
The one-photon Bell input adds at most the photon-number factor 3 (sech^3 law of A.3).
Prediction: c in [1, phi^4 = 6.85]; point phi^2 = 2.618. Structural: c_vac <= 1 exactly.

## P6. Stepped propagator norm
Prediction: sup_t ||Phi~(t_start, t)|| in [1, phi] = [1, 1.618] (collector squeezes within 2% of identity;
the whole phase space may squeeze more, but the counter-rotating phases p s + E_n >= 60 are never stationary).
Rigorous Gershgorin bound on Phi~^T Phi~ is looser than the float sigma_max by a factor in [1, phi^2].

## P7. Operator-level discrepancy exact vs stepped propagator
Prediction: sum_cells ||L_j^op|| (unweighted operator local errors) in [109^-3, 109^-1]; point 1e-2.

## Controls (void dimensions)
13 and 110 appear nowhere in the derivations; if any certified magnitude lands on 13^-k or 110^-k grid points
closer than to the 109 grid, record it as a control hit (expected: none, since the 109 grid is a reporting
convention and not a mechanism; this is a prediction that the void controls are indistinguishable).

## Scores (written after the runs; jobs job-7959ba086980, job-66b73b2f96c5, job-51a1f78982b5, job-0f21a327867b, job-484b6d8e4113, job-157a18196abc)

Hit rule: the measured or certified value lies in the registered range (or the stated inequality holds). Tightness = actual / registered point (or / nearest range end on a miss).

| Item | Registered | Result | Score |
| --- | --- | --- | --- |
| P1 certified d (2048) | [8.1e-6, 8.4e-5], point 2.6e-5 | 1.699e-4 (port 49) | MISS, 2.0x above the ceiling, 6.5x point |
| P1 measured leading error (2048) | same range | 6.5e-5 (port 49), 4.3e-5 (41, 55) | HIT, tightness 2.5 |
| P1 sign (continuum above 2048 score) | + | 4096 score 0.1715327 > 0.1715205 | HIT |
| P1 charge 252 d | [2.0e-3, 2.1e-2] bits | 0.0428 bits | MISS, 2.0x |
| P1 budget 0.1009 closes for the time step | yes | 0.0428 < 0.1009 (0.0581 left) | HIT |
| P1 witness d < 2.26e-3 | yes, margin >= 27x | 2.60e-4, margin 8.7x | HIT on the inequality, MISS on the margin |
| P1 A2 time target 5.43e-5 | 50/50 | 2048 fails (1.7e-4), 4096 passes (2.53e-5) | unscored (as registered) |
| P2 knot-cell charge | < 109^-4 = 7.1e-9 | 5.8e-9 | HIT, tightness 1.22 |
| P2 knot/smooth ratio | < 109^-2 | 5.3e-5 | HIT |
| P2 knot-aligned 2048->4096 change | [7.5e-6, 1.97e-5] | 1.21605e-5 (uniform 1.21582e-5) | HIT; R3 assertion refuted |
| P3 integrated forcing | [7.1e-9, 8.4e-5] | 1.1e-4 .. 1.4e-4 | MISS, 1.6x above the ceiling |
| P3 Born amplitude >= 109x below forcing | yes | active ports 190x .. 1800x; witness 43x | HIT (active), MISS (witness) |
| P3 field tail / meter tail > 109 | yes | 400 .. 500 | HIT |
| P3 tails stay uncertified | yes | yes (e^{A_0} = 7e7, energy method g kappa = 0.73) | HIT (structural) |
| P4 eta_image / eta_bound | [7.7e-7, 9.2e-3], point 8.4e-5 | 1.1e-5 (41, 55), 2.0e-4 (49), 1.0e-3 (witness p row) | HIT, point off 2.3x on port 49 |
| P4 evaluation error | < 109^-6 relative | ~1e-11 (truncation 5e-18) | HIT |
| P4 sign Q_h > Q | + | all aliases positive; self-test +4.06e-8 | HIT |
| P4 replaced mesh charge | < 5.8e-4 bits | 1.3e-5 bits (active) | HIT |
| P5 overlap constant c | [1, 6.85], point 2.618 | not computed from the Gram | unscored |
| P6 stepped propagator norm | [1, 1.618] | 2.68 (float), 2.685 (exact bound) | MISS, 1.66x |
| P6 Gershgorin looseness | [1, 2.618] | 1.002 (exact), 1.5 (weighted, 128-cell smoke) | HIT |
| P7 sum of operator local errors | [7.7e-7, 9.2e-3], point 1e-2 | 0.0484 (2048), 0.0120 (4096) | MISS, 5.3x above the ceiling |
| Controls 13 and 110 | indistinguishable | no certified magnitude sits on any 13^-k, 109^-k or 110^-k grid point | HIT (null, as registered) |

Tally: 15 hits, 7 misses, 2 unscored. Pattern: every structural prediction (knot term, signs, which tail dominates, what stays open, image-sum range) hit; every pure magnitude ceiling that depended on the propagator norm (P1 certified d, P6, P7) missed by 1.7x to 5x, because the full phase space squeezes by 2.68 where I assumed phi, and the discrepancy term inherits that squared.

## Follow-up block, written Tue Dec  1 06:12:54 PST 2026 (before the bracket-tail job)

Targets: (i) the bare-collector normalization tail above 6400 by k-fold integration by parts with interval L1 norms of the bump derivatives b^(k), b = exp(1 - 1/(1-z^2)); (ii) the compact witness normalization charge; (iii) the overlap constant c from the archived three-outcome probabilities; (iv) the hard-band and meter tails (structural).

- F1. Relative bracket tail at 6400 (matched ports, best k <= 14): in [109^-6, 109^-4] = [6.0e-13, 7.1e-9], point 109^-5 = 6.5e-11. Derivation: the true bump transform decays like e^{-sqrt(xi)} with xi = p w - 8 pi >= 122 (saddle at w* = e^{-i pi/4}/sqrt(2 xi)), i.e. 1e-5..1e-6 at the band edge against the k = 3 bound 1.7e-4; the square and the lattice sum lose another 1e-2. Interval L1 norms grow like (k!)^2 R^k, so the optimal k is about sqrt(xi)/2 ~ 5..7.
- F2. Choi-form normalization charge 80 (4/e + 1.37) eta_n < 109^-2 = 8.4e-5 (was 0.0158); signed-rate normalization charge < 109^-3 bits (was 0.0076).
- F3. Witness normalization charge < 109^-3 = 7.7e-7 bits (its budget is 0.442 bits); its bracket lower bound in [0.25, 0.40] like the matched ports.
- F4. Overlap constant: the three-outcome classical fidelity has 1 - F ~ sum delta_i^2 / (4 r_i) with r_other = p_0 - a_0 = 1.648e-4, so the route is weaker than the linear route unless the probability shifts are below r_other; break-even d (where K d equals r_other) ~ 109^-3 = 7.7e-7 (point 6.5e-7 = 1.648e-4/252). Prediction: the overlap route does NOT relax the tolerance at the certified d (negative result, PROVED arithmetic).
- F5. Hard-band and meter tails stay OPEN tonight: the energy method is blocked by the Doppler sweep (the x(t)-dependence of the Schrodinger-picture coupling carries a factor p s ~ 400 relative to kappa), and the Shale/Hilbert-Schmidt route carries int ||A|| ||D|| ~ 18 in the exponent. Prediction: no rigorous tail bound below 109^-2 relative is obtained; the A2 Choi route therefore stays open on the mesh charge (0.127 in Choi form without the image sum) even after F2.
- Control: 13 and 110 play no role; D_k values will not sit on the 109 grid more often than chance.

### Scores for the follow-up block (job-db4a366ac55e; overlap arithmetic on the laptop)

| Item | Registered | Result | Score |
| --- | --- | --- | --- |
| F1 relative bracket tail (matched, best k) | [6.0e-13, 7.1e-9], point 6.5e-11 | 3.57e-7 (k = 5; ratios D_{k+1}/D_k = 112, 250, 280, 500 for k = 4..7) | MISS, 50x above the ceiling; the k-fold route is limited by (D_{k+1}/D_k)^2/xi^2 ~ 1 at xi = 122 |
| F2 Choi-form normalization charge < 109^-2 = 8.42e-5 | yes | 8.35e-5 | HIT (tightness 0.99) |
| F2 signed-rate normalization charge < 109^-3 | yes | 3.9e-5 bits | MISS, 50x |
| F3 witness normalization charge < 7.7e-7 bits | yes | 2.5e-4 bits (budget 0.442: closes) | MISS on the size (320x), the closure holds |
| F3 witness bracket lower bound in [0.25, 0.40] | yes | 0.0432 | MISS |
| F4 overlap route does not relax the tolerance | negative result | worst-case classical F = 0 for every d >= 1e-5; needs d < ~1e-6 | HIT |
| F4 break-even d ~ 109^-3 (point 6.5e-7) | | 3.8e-6 | MISS, 5.9x |
| F5 tails stay OPEN, no rigorous tail bound below 109^-2 | yes | yes (energy: Doppler factor p s ~ 400; Shale: exponent ~18; e^{A_0} = 7e7) | HIT |
| F5 A2 stays open on the mesh charge after F2 | yes | time 0.0137 + normalization 8.4e-5 + mesh 0.135 (Choi form, write-up eta) = 0.149 > 0.0294 | HIT |
| Control 13/110 | no role | no D_k or tail lands on a 13 or 110 grid point | HIT (null) |

Follow-up tally: 5 hits, 5 misses. Combined with the first block: 20 hits, 12 misses, 2 unscored. The same pattern: structure hits, magnitudes miss, and every magnitude miss was in the optimistic direction.
