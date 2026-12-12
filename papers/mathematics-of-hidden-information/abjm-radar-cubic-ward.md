# Crossed Ward projection of the cubic ABJM radar response

The exponential shear metric fixes a cubic term in the rank-two ABJM scalar radar response. It pairs the linear shear ket with one spatial-trace stress insertion at quadratic order in the source. The separated scalar–scalar–stress Ward identity supplies its overlap with each scalar descendant. The two original compact sources and both boundary settings now have complete-level projections at two positive cut gaps. Applying the ordered stress subtraction uses the real and imaginary parts of the overlaps. These give opposite signs to the result obtained from the imaginary parts alone in all four settings at gap \(0.85\). [Source path and two-packet calculation](abjm-radar-probe-dictionary.md#evaluate-a-crossed-ward-contribution-on-the-original-sources) · [Complex stress subtraction](abjm-radar-stress-block.md#carry-the-subtraction-through-the-fixed-ket-euclidean-regulator)

## Resolve the two metric-source insertions on the same cut

For the original signed profile \(j\), use the two one-stress states

\[
 S|\Omega\rangle=\int jT_{xy}|\Omega\rangle,\qquad
 E|\Omega\rangle=\frac14\int j^2(T_{xx}+T_{yy})|\Omega\rangle.
\]

The square applies to the full profile, including its interference terms. Set \(v_i^A=e^{-gH}O_\Delta(it_i,\mathbf r)A|\Omega\rangle\), with \(A=S,E\) and \((t_0,t_1)=(0,t)\). Moving the cut damping to the operator coordinates shifts both the probe and source times. This keeps the two prepared kets fixed when changing \(g\). Let \(P_\Delta\) project onto the conformal family of the probe. The ordered coefficient and its unweighted retarded read are

\[
K_\Delta=\langle v_1^S|P_\Delta v_0^E\rangle+
          \langle v_1^E|P_\Delta v_0^S\rangle,
\qquad M_\Delta=-2\operatorname{Im}K_\Delta.
\]

The implementation archives the first overlap and the complex conjugate of the second. In the coherent Ward wavefunction the shear numerator is \(V_xV_y\), and the trace numerator is \((V_x^2+V_y^2-2V_0^2)/3\) by tracelessness in three Euclidean dimensions. Each degree-and-spin projection of this second wavefunction uses the same Gram inverse as the shear leg. The ordered sum is the sum of the complex products of the two projected legs divided by their Gram pivots. The same calculation at two held-out radial packets gives a direct check against the separated Ward vertex. [Radial proof and pivot formula](abjm-radar-radial-ward.md) · Implementation ([archive reference 1](#research-archive-1))

At coincident spatial positions the separation of the ordered probe endpoints is \(2g+it\). The normalized common-endpoint contrast for this part of the cubic source response is

\[
 M_g=-2\operatorname{Im}\sum_{\Delta=2,3}w_\Delta K_\Delta,
 \qquad w_\Delta=\frac{(-1)^\Delta}{\Delta}(2g+it)^{2\Delta}.
\]

The weights cancel the separated stress template, including the metric-path single insertion at cubic order. The real part of each ordered overlap is the **sum** of the archived real parts. The imaginary part is their **difference** in the imaginary channel. The two channels contribute to \(M_g\) with coefficients \(-2\operatorname{Im}w_\Delta\) and \(-2\operatorname{Re}w_\Delta\), respectively. [Stress template and its cancellation](abjm-radar-stress-block.md#carry-the-subtraction-through-the-fixed-ket-euclidean-regulator)

## Fixed-source replay and bounds

| Source | Boundary \((r,t)\) | \(M_g\) at \(g=0.85\), level 12 | Imaginary-channel contribution | \(M_g\) at \(g=0.60\), level 10 |
| --- | --- | ---: | ---: | ---: |
| Compact pulse | \((0.25,0.40)\) | \(-4.2713\times10^{-10}\) | \(+3.7330\times10^{-10}\) | \(-1.1903\times10^{-10}\) |
| Signed pair | \((0.25,0.40)\) | \(-6.6141\times10^{-10}\) | \(+5.8527\times10^{-10}\) | \(-1.7312\times10^{-10}\) |
| Compact pulse | \((0.35,0.60)\) | \(-6.8890\times10^{-10}\) | \(+6.9372\times10^{-10}\) | \(-8.6711\times10^{-11}\) |
| Signed pair | \((0.35,0.60)\) | \(-1.0286\times10^{-9}\) | \(+1.0726\times10^{-9}\) | \(-8.2729\times10^{-11}\) |

At gap \(0.85\), the unweighted \(\Delta=3\) contribution is positive in all four level-12 projections and negative in all four two-packet projections. The unweighted complete-level results change by at most \(4.22\times10^{-13}\), or \(0.132\%\), from level and source quadrature order eight to twelve. The held-out trace overlaps agree within \(1.01\times10^{-12}\) absolute on the level-12 panel. That last check shares the source quadrature. The shared solver encodes both quadratures of the actual crossed overlaps on both golden branches through \(109^8\). Its maximum round-trip difference in \(M_\Delta\) is \(1.65\times10^{-20}\). This difference measures arithmetic recovery at the chosen quantization. CPU report and per-level complex overlaps ([archive reference 2](#research-archive-2)) · Strict preflight receipt ([archive reference 3](#research-archive-3))

Let \(B_i^A(N)\) bound the squared norm of the descendants above level \(N\) on leg \(v_i^A\). The golden Cayley center minimizes the upper bound on the pole radius for the common support. The Cauchy estimate divides the squared function tail by the smallest omitted Gram pivot. For the trace leg the Ward numerator needs a temporal component bound as well as the two spatial component bounds. A source integral ceiling is \(\int j^2/4\leq \sup|j|\sum_p|\mathrm{gain}_p|/4\). A single unit-mass bump of time half-width \(w\) and spatial radius \(R\) has peak at most \(2e^{4/3}/(\pi wR^2)\), by restricting the normalization integrals to the central half in time and inner half in squared radius. Cayley extrema and minimum Gram pivot ([archive reference 4](#research-archive-4))

The resulting omission bound on the complex weighted contrast is

\[
2\sum_{\Delta=2,3}|w_\Delta|
\left(\sqrt{B_1^S(N)B_0^E(N)}+\sqrt{B_1^E(N)B_0^S(N)}\right).
\]

The evaluated bound forecasts levels 38–47 for a \(10^{-12}\) absolute weighted tail at gap \(0.85\), and 48–62 at gap \(0.60\). At the executed cutoffs the analytic bound exceeds the measured response. The table reports finite-level signs. An enclosure for the full regulated contribution also needs controlled source quadrature and mode extraction errors. The variation with \(g\) measures the effect of changing the cut at these finite levels. Taking a physical boundary limit needs separate control.

## Two inclusive phase measurements recover the complementary cubic term

Set \(u_i^A=(I-P_\Delta)v_i^A\) and \(\theta_\Delta=w_\Delta/|w_\Delta|\). At a fixed regulator, define

\[
W_\pm^\Delta=\|u_1^S\pm i\theta_\Delta u_0^E\|^2+
              \|u_1^E\pm i\theta_\Delta u_0^S\|^2.
\]

The inclusive complementary contribution is exactly \(\tfrac12\sum_\Delta |w_\Delta|(W_+^\Delta-W_-^\Delta)\). Expanding either norm shows that its difference under phase reversal is \(-4\operatorname{Im}(\theta_\Delta\langle a|b\rangle)\). The projected norms can be removed from inclusive \(OOTT\) phase records by orthogonality. This gives a single signed phase difference per probe for the complement in the metric-path term. Absolute errors \(\eta_+^\Delta,\eta_-^\Delta\) in the residual norm records contribute at most \(\tfrac12\sum_\Delta |w_\Delta|(\eta_+^\Delta+\eta_-^\Delta)\). With only inclusive diagonal norms available, the same Cauchy bound applies with each \(B_i^A\) replaced by the residual squared norm \(\|v_i^A\|^2-\|P_\Delta v_i^A\|^2\) and any projection error added to the upper bound. [Residual Gram completion theorem](abjm-finite-rank-cubic-theorem.md)

On these radially symmetric sources, the rotation-paired endpoints implement the same phase reversal. A spatial quarter-turn sends \(T_{xy}\) to \(-T_{xy}\) and preserves \(T_{xx}+T_{yy}\). It commutes with both the cut regulator and the conformal-family projection. Therefore \(W_+^\Delta\) evaluated on the rotated endpoint pair equals \(W_-^\Delta\) on the original pair. This gives an exact comparison of the two ways to read the signed complement with rotation-matched windows.

The genuine two-stress ket at quadratic source order needs the ordered \(OOTT\) packet overlap even inside \(P_\Delta\). Its inclusive cubic interference with \(S|\Omega\rangle\) uses \(OOTTT\). The mixed phase records, endpoint dressing and receiver matching are physical inputs to the finite-rank Ricci comparison. The metric-path projection here supplies the part determined by the separated \(OOT\) Ward vertex.

The gap-\(0.85\) refinement now evaluates the complex metric-path response and the corresponding quadratic clock derivative through levels 40–52 on both sources and both settings. The analytic descendant bounds for these contributions meet the \(10^{-12}\) budget in every row. Refined response, source-order holdout and phase-alias bounds ([archive reference 5](#research-archive-5))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_cubic_ward.py`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-cubic-ward/job-38221979d0a3/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-cubic-ward/job-38221979d0a3/preflight.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/abjm-radar-golden-cayley.md`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/abjm-radar-refined-ward.md#results-on-both-original-sources`
