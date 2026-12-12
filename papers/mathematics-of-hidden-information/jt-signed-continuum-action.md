# Signed opening residual for the physical JT receiver

The C48 vacuum and Alice witness calculations below now link to the corrected odd-clock endpoint map. The original numerical records remain available as archived controls. [Endpoint correction and matched replay](jt-loaded-parseval-and-clock-repair.md#odd-clock-endpoint-correction)

At fixed drive \(g=-0.70\), heat \(0.45\), exact energy corner \(C=48\), and phase tick eight, the sufficient rotating coherence is \(2.0330\times10^{-5}\). The native residual solver now predicts the jointly refined coherence, with a direct check of its sign and size. The continuum construction encloses the full Alice preparation, bounds the Bob time truncation, and supplies the 33-mode physical vacuum contraction. The occupied opening actions and physical Bob field actions remain in the sign budget. Single-signal theorem and threshold ([archive reference 1](#research-archive-1))

## Signed residual transfer

Let \(u_0^*,u_1^*\) be the two exact opening endpoints for a specified target, \(B_*\) its Bob absorption block, \(v=B_*^\dagger u_0^*\), and \(f(t)\) the lifted trial signal history. Write \(a_*\) for the target Alice emission, \(K_1\) for the target one-signal opening generator, and \(z(t)=e^{(t-1)K_1}v\). If \(r=K_1 f-\dot f\), the signal history enters the coherence through

$$
2c_*=\langle f(1),v\rangle+
      \langle a_*-f(0),z(0)\rangle+
      \int_0^1\langle r(t),z(t)\rangle\,dt .
$$

The first term uses the target vacuum and Bob endpoint. Replacing Bob before the vacuum gives two separate endpoint contributions from the trial to this term. The signed representation is the linear dual-weighted residual identity applied to the opened one-signal history. If a numerical adjoint \(\widetilde z\) is used, its terminal error and integrated evolution residual bound \(\sup_t\|z(t)-\widetilde z(t)\|\). Multiplying that bound by \(\|a_*-f(0)\|+\int\|r(t)\|dt\), and dividing by two, bounds the pairing error. Errors in the trial endpoint read are charged separately. [Goal-oriented error representation](https://www.cambridge.org/core/journals/acta-numerica/article/abs/an-optimal-control-approach-to-a-posteriori-error-estimation-in-finite-element-methods/5C67A03F528C6FA69F37A97DF5C3BE19)

For \(f(t)=\sum_j a_j F_j e^{-itE_j}\) and \(\widetilde z(t)=\sum_i b_i Z_i e^{-i(t-1)D_i}\), the remaining read is the complex cross matrix \(L_{ij}=\langle Z_i,(K_1+iE_j)F_j\rangle\). Each time integral uses \(e^{-i(D_i+E_j)/2}\operatorname{sinc}((D_i-E_j)/2)\), with \(\operatorname{sinc}(x)=\sin x/x\), applied to \(\langle\widetilde z,r\rangle\) before complex conjugation. The native golden solver recovers the matrix before the time contraction. A 24-by-24 cross tile has 1152 signed real directions before folding. Its contiguous address gaps run from 1 through 47, so the low digit has rank 94. The quadratic lift restores rank 1152, and the exact golden inverse is checked on both roots modulo \(109^2\). Native signed residual executable ([archive reference 2](#research-archive-2))

## Anchor the physical opening residual to the frozen C35 detector

The full frozen Bob calculation now gives a lower endpoint of \(3.3651070050\times10^{-5}\). It leaves \(1.4447531210\times10^{-5}\) for all changes from the exact opening histories. Both forward and both adjoint histories have been archived in the same exact polar primary frame. Arb bounds the one-signal and vacuum forward tape distances from the detector endpoints at \(2.429\times10^{-15}\) and \(8.649\times10^{-15}\), respectively. The backward tapes use the native pullback or absorption as their terminal data. Their terminal differences from the exact physical Bob actions must still enter the residual estimate. Detector proof and ledger ([archive reference 3](#research-archive-3)) · Four history manifests ([archive reference 4](#research-archive-4)) · Archive executable ([archive reference 5](#research-archive-5))

Let \(f_i\) be the two frozen forward endpoints, let \(e_i=u_i-f_i\), and use \(c=\langle B u_1,u_0\rangle/2\). The exact correction to the detector pairing is

\[
2(c-c_f)=\langle e_1,B^*f_0\rangle
  +\overline{\langle e_0,Bf_1\rangle}+\langle B e_1,e_0\rangle.
\]

Each linear term has its own backwards history and signed Duhamel integral. For the branch with no signal, the difference between the exact cold vacuum and the frozen Ritz launch has norm \(0.02792050475085\). Against its archived adjoint at launch, the real part of the complex pairing is \(-4.50697058349\times10^{-9}\) and the imaginary part is \(-3.16789536878\times10^{-10}\). Its contribution after the factor of one half has magnitude below \(2.26\times10^{-9}\) at every phase. The charge for using the approximate adjoint is still \(\|\eta-f_0(0)\|\|z_0(0)-\widetilde z_0(0)\|/2\). The signed interval uses the cold length-transform enclosure, exact time phases on the saved modes, and an analytic error below \(2.92\times10^{-19}\) in the integral for the squared launch error. Cold launch and signed dual interval ([archive reference 6](#research-archive-6)) · Executable ([archive reference 7](#research-archive-7))

For the signal branch, integrate Alice's exact two-pulse emission by closing its rank-two Gram at each cold spectator. The enclosure of the signed launch pairing before the phase rotation and factor of one half has real part near \(9.03980582\times10^{-7}\) and imaginary part near \(2.145834104\times10^{-6}\). The physical error of the approximate adjoint still multiplies the corresponding signal launch discrepancy. Signal launch and signed dual interval ([archive reference 8](#research-archive-8)) · Executable ([archive reference 9](#research-archive-9))

The physical signal launch discrepancy has norm \(0.3094914039019\). Reading only the original three Gauss nodes per panel gives \(0.0018208780\). An independent 18-point holdout on the same panels gives \(0.3094914039013\) and puts roughly 61% of the squared discrepancy on outgoing labels \([6.5,9]\). On that holdout the best orthogonal projection onto the degree-two panel basis still has error \(0.2668342\), while degree ten gives \(0.0111714\). This identifies a limit of the frozen launch basis that is invisible on its collocation nodes. At tick eight the two signed launch terms, using the saved approximate adjoints, are about \(+8.8220170\times10^{-7}\) and \(-1.9476057\times10^{-9}\). Adding them leaves a provisional \(1.5327785\times10^{-5}\) for subsequent charges, including the physical adjoint errors. Were all other charges zero, the signal adjoint error at launch would still have to be below \(9.906\times10^{-5}\) in the unsigned product bound. Independent holdout and projection controls ([archive reference 10](#research-archive-10)) · Holdout executable ([archive reference 11](#research-archive-11))

The physical endpoint comparison expands the squared difference as the two norm squares minus twice the real cross pairing with the exact rank-three Bob profiles. On support vacuum the terminal mismatch is in \([0.0351766299330689,0.0351766299330891]\) for the signal adjoint and \([4.5355440,4.5355442]\times10^{-6}\) for the vacuum adjoint. The signal terminal value alone sets the uniform error of the saved signal adjoint at more than 355 times the admissible launch error in the unsigned product bound. This rules out certification by that uniform product on these tapes. It leaves a physically enriched signal adjoint or a signed propagation of its terminal discrepancy as routes to the final bound. Physical terminal difference and intervals ([archive reference 12](#research-archive-12)) · Endpoint comparison executable ([archive reference 13](#research-archive-13))

### Integrate the dark port on the frozen vacuum

On input zero, the full opening sends the physical cold vacuum to \(u_0\) with no signal quantum. Let \(f_0(1)\) be the frozen vacuum endpoint in the certified primary frame and let \(\epsilon_0=\|u_0-f_0(1)\|\). The first weak Bob insertion has squared norm bounded by the phased right-label kernel envelope \(\bar K_\theta\). Its positive square root defines a seminorm, so

\[
\|\bar K_\theta^{1/2}u_0\|
 \le \|\bar K_\theta^{1/2}f_0(1)\|+
       \|\bar K_\theta^{1/2}\|\epsilon_0 .
\]

Keep the uniform strong-return and second-weak amplitude charges \(2.465878\times10^{-6}\) and \(2.417777\times10^{-9}\), respectively. The normalized Choi population \(p=J_{01,01}\) is at most half the square of the sum of these amplitudes and the bound on the first weak term. The same right-label Parseval bound applies at every occupied support number. [Dark-port inequality and phased kernel source](jt-loaded-history-certificate.md#a-phase-independent-entanglement-test-with-bounded-dark-port-noise) · Kernel cell bounds ([archive reference 14](#research-archive-14))

For each right-label panel, the archived endpoint is a vector of quadratic cardinal functions after resolving the other boundary label and the primary. Squaring its norm gives a degree-four density. A three-point Gauss rule integrates it exactly on the intersections with the 768 phased kernel cells and the heat tail. The resulting weighted squared mass is at most \(1.033790\times10^{-10}\). The support-zero, support-two and support-four contributions are bounded by \(1.126\times10^{-14}\), \(5.412\times10^{-11}\) and \(4.925\times10^{-11}\). The physical dark-port coherence threshold therefore satisfies

\[
\sqrt{p/2}\le 6.317920\times10^{-6}+1.765429\times10^{-5}\epsilon_0 .
\]

At \(\epsilon_0=0\), the implied bound on \(p\) is \(7.983221\times10^{-11}\). Adding a conservative \(3.145\times10^{-7}\) for the existing rotating, energy and surrogate charges yields the sufficient surrogate threshold \(6.633\times10^{-6}+1.766\times10^{-5}\epsilon_0\). At zero vacuum history error the frozen detector lower bound allows \(2.7018\times10^{-5}\) for the loaded-history corrections. The physical vacuum endpoint error and the signed opening corrections still enter the witness. Exact frozen expectation and affine threshold ([archive reference 15](#research-archive-15)) · Arb integration ([archive reference 16](#research-archive-16)) · Existing scalar charges ([archive reference 1](#research-archive-1))

### Measure the vacuum refinement where Bob can see it

At fixed 55-node energy quadrature, changing the primary degree from ten to twelve moves the native vacuum endpoint by \(0.9620247\). Changing both energy and degree in the comparison against 77 nodes gives \(0.9620316\). With degree twelve held fixed, the 55-to-77-node vacuum gap is \(0.0046134\). The \(0.0174\) norm change measured earlier on a fixed-degree energy refinement therefore gives no upper bound on the primary error or on \(\epsilon_0\). Primary-only comparison ([archive reference 17](#research-archive-17)) · Crossed comparison ([archive reference 18](#research-archive-18))

Bob's dark-port operator \(\bar K_\theta\) multiplies in the right label and preserves support number and primary degree. Consequently its square-root seminorm sums orthogonally over those sectors. At the native degree-twelve endpoints the sampled weighted masses are \(1.33888\times10^{-10}\) and \(1.32514\times10^{-10}\) on 55 and 77 nodes. Their sampled weighted difference has square \(3.87784\times10^{-15}\). Degrees above ten carry \(0.20693\) of the 77-node vacuum norm square and \(4.75693\times10^{-11}\) of the weighted mass, about 36 percent of the weighted total. The dark-port calculation can therefore target the actual weighted form and its positive primary tail. These are native diagnostics for that choice of observable. The continuum upper bound still requires the evolution and primary tail. Stored endpoint data ([archive reference 19](#research-archive-19)) · Native reader ([archive reference 20](#research-archive-20))

### Replace the physical Bob terminal on support vacuum

Write \(s\) for Bob's left spectator and \(x\) for the right outgoing label. On the frozen \(C=35\) apertures, \(s\le\sqrt{6.96}\) and \(x\ge\sqrt{8.64}\). Extract the cold heat and taper and all the clock phases from the kernel. The remaining common profile is

\[
J(s,x)=h(x)\sqrt{\frac{x(1-e^{-4\pi x})(x^2-s^2)e^{-d x^2}}
 {2(1-e^{-2\pi(x-s)})(1-e^{-2\pi(x+s)})}},\qquad d=0.075.
\]

For fixed real \(x\), the square root continues on the cold Bernstein ellipse of radius \(\varphi^2\) on each of the four original cold panels. Both exponential denominators and \(x^2-s^2\) are zero-free throughout the ellipse because its real reach stays strictly within \((-x,x)\). If the rectangle containing the ellipse has real and imaginary bounds \(R\) and \(Y\), the denominator product has modulus at least \((1-e^{-2\pi(\sqrt{8.64}-R)})^2\). The numerator is bounded using the maxima of \(x^3e^{-d x^2}\) and \(xe^{-d x^2}\) and the bound \(|s|^2\le R^2+Y^2\). This gives an explicit uniform majorant \(M\) for \(J\). The complete error of its interpolation at \(n\) Chebyshev roots is at most \(4M\varphi^{-2n}/(1-\varphi^{-2})\), from the geometric Chebyshev tail and the alias of a high mode to a bounded lower mode or zero.

Use the exact rank-three receiver Gram for each cold coefficient. A coefficient changes only in its own gate, so its absolute value is at most \(|w_j|+3|w_j|^2\) by unitarity and the profile norm bound \(\|v_j\|<6\). The total is below \(0.059615\). Multiplying the kernel interpolation error by this coefficient sum, the norm of the cold vacuum and the square root of the hot interval length gives a support-vacuum terminal replacement error below **\(5.958\times10^{-10}\)**. The 24 roots on each panel give at most 288 separated terms, including the three exact hot clock phases. This is a replacement for the physical endpoint in that sector. It does not yet transport the replacement through the opening. Executable physical profile ([archive reference 21](#research-archive-21)) · Uniform norm bound and point replays ([archive reference 22](#research-archive-22))

### Propagate the two endpoint discrepancies as a signed pair

Let \(a\) be the physical Alice launch and \(b=B^*f_0(1)\) the physical Bob terminal. Set \(\delta a=a-f_1(0)\) and \(\delta b=b-\widetilde z_1(1)\). Alice's exact launch has a hot left and cold right label in support vacuum. Bob's physical terminal has a hot right label in every support sector because the right detector preserves the left energy. For \(P_A\) projecting onto Alice's full launch aperture, \(P_A b=0\). The exact cardinal coordinates of the archived endpoints give

\[
|\langle\delta a,\delta b\rangle|
\le \|\delta a\|\|P_A\widetilde z_1(1)\|
 \|(1-P_A)f_1(0)\|\,\|\delta b\|
<4.763\times10^{-17}.
\]

Consequently the launch–terminal error pairing needs the opening to become visible. Its transported value is the unpropagated term above plus \(\langle\delta a,(e^{K_1^*}-I)\delta b\rangle\). A different, independently enclosed term pairs the support-vacuum part of \(\delta b\) with the archived forward trajectory at fixed times. On that trajectory the normalized tick-eight discrepancy is near \(-8.74254\times10^{-8}\) at time \(1/2\) and \(+9.30389\times10^{-7}\) at time \(1\). This last value concerns the frozen forward endpoint, which already enters the physical detector ledger. It must be included only once. Aperture checks and continuum signed trajectory intervals ([archive reference 23](#research-archive-23)) · Arb quadrature executable ([archive reference 24](#research-archive-24))

For the two support-vacuum parts of the errors, let \(P\) be the support-vacuum projector, \(Q=I-P\), \(U(t)=e^{tK_1}\), \(U_P(t)=e^{tPK_1P}\) on \(P\), and \(L=QK_1P\). Two Duhamel substitutions give the exact return

\[
P U(t)P-U_P(t)
 =-\int_{\substack{r,u\ge0\\r+u\le t}}
 U_P(t-r-u)L^*Q U(u)Q L U_P(r)\,du\,dr .
\]

In the first substitution propagate the \(P\) row with \(U_P\), so the source is \(PK_1 Q U(s)P\). In the second substitution propagate from the input \(P\) column with \(U_P\), so the \(Q\) row is forced by \(L U_P(r)\). Skew-adjointness gives \(PK_1Q=-L^*\). This identity leaves an exact radial direct term on \(P\) and a signed pairing between the two pair-creation boundaries through \(Q U(u)Q\). On the finite 55-node opening, the transported overlap of the support-vacuum parts of the two errors contributes \(-1.6073063551\times10^{-8}\) at tick eight, with agreement between forward and independently propagated backward reads. The reported continuum bound is for the unpropagated term. The signed radial propagation and the return integral still need continuum bounds. 55-node physical-direction replay ([archive reference 25](#research-archive-25)) · Replay executable ([archive reference 26](#research-archive-26)) · [Fused physical radial term](jt-virtual-return-fusion.md#the-radial-bound-on-the-support-vacuum-term)

An independent 44-node split on the same endpoint directions gives \(-2.18209137\times10^{-8}\) at tick eight for the full sampled transfer. The vacuum-compressed evolution contributes \(-1.05568987\times10^{-11}\) and the occupied return contributes \(-2.18103568\times10^{-8}\). The independent backward read agrees with the forward read within \(2.7\times10^{-21}\), and the first derivative at the opening origin is \(-1.21535437\times10^{-11}\). The occupied return accounts for nearly all of this finite endpoint correction. Both parts still need their continuum enclosures. 44-node split replay ([archive reference 27](#research-archive-27)) The 66-node forward holdout gives \(-1.66965028\times10^{-8}\) for the full sampled transfer, within \(6.24\times10^{-10}\) of the independent 55-node result. These finite refinements reproduce the size and sign of the transfer. The return still needs a continuum enclosure. 66-node holdout ([archive reference 28](#research-archive-28))

### Bound distant energy and support excursions in the occupied return

Let \(E_T\) retain both spectral labels through \(T\). The energy and support projections commute. On either side of the exact opening \(K=-igA X_LX_R\), extract the outgoing heat \(\tau-\eta\). Opposite-boundary commutation and the disjoint choices of the first outside label give the exit norm
\[
\ell_T\le \sqrt2\,|g|A\,[D_{12}(\eta/6)+D_{12}(\tau/6)]\,2D_{12}(\tau/6)
e^{-(\tau-\eta)T^2/12},\qquad \tau=0.45 .
\]
The bound also applies with the opening compressed to any support cutoff. For endpoint directions \(a,b\) and outside norms \(a_T,b_T\), the normalized transfer has energy charge at most
\[
\frac{\ell_T^2}{4}\|a\|\|b\|
+\frac{\ell_T}{2}\left(a_T\|b\|+\|a\|b_T+a_Tb_T\right).
\]
Indeed, the interior-to-interior difference between the full and compressed propagators has two Duhamel insertions and bound \(\ell_T^2/2\) at time one. Each interior-to-exterior or exterior-to-interior block has one insertion. The exterior-to-exterior block after subtracting the identity is bounded by integrating its derivative. For the occupied return, add the same estimate for the support-vacuum-only evolution with its sharper exit norm. Asymmetric heat moments ([archive reference 29](#research-archive-29)) · Certified endpoint tails ([archive reference 30](#research-archive-30))

For the support cutoff, let \(P_j\) be the layer with \(j\) support pairs and \(P_{\le p}=\sum_{j=0}^pP_j\). The upward part \(J\) of \(K\) changes the layer by one and has norm at most \(\gamma=27.234617\). Start \(a\) in layer zero and terminate against \(b=\sum_{j\le p}b_j\), with \(b_j=P_j b\). Duhamel pairs the forward trajectory in layer \(p+1\) with the truncated backward trajectory in layer \(p\). The triangular estimate for a gap \(d\) is \(q_d(t)=(\gamma t)^d/d!\). Integrating \(q_{p+1}(t)q_{p-j}(1-t)\) gives
\[
\left|\left\langle b,(U(1)-U_{\le p}(1))a\right\rangle\right|
\le \|a\|\sum_{j\le p}\|b_j\|\frac{\gamma^{2p+2-j}}{(2p+2-j)!}.
\]
An exponential weight gives a second bound on each layer gap. On any finite support truncation let \(N=\sum_j jP_j\) and conjugate by \(e^{\theta N}\). The diagonal part of \(K\) stays skew-adjoint. The Hermitian part of the conjugated generator is \(\sinh\theta(J+J^\dagger)\), with norm bounded above by \(2\gamma\sinh\theta\). Therefore a hop up \(d\) layers in time \(t\) has norm at most \(e^{-\theta d+2\gamma t\sinh\theta}\) for every nonnegative \(\theta\). Boundedness of \(K\) gives strong convergence from finite support truncations, so the estimate passes to the full generator. The same estimate applies to backward evolution. For \(d>2\gamma t\) the choice \(\theta=\operatorname{arcosh}(d/(2\gamma t))\) minimizes the exponential. At each end of a time cell, take the smallest of this bound, the triangular estimate and one. They are nondecreasing in elapsed time. Evaluating the forward bound at the right endpoint and the backward bound at the left endpoint therefore bounds their product over that cell. The positive 109-cell sum and the exact beta integral give independent upper bounds for the same cutoff error. [Sparse propagation estimates](https://etna.ricam.oeaw.ac.at/vol.28.2007-2008/pp16-39.dir/pp16-39.pdf) · Interval implementation ([archive reference 31](#research-archive-31))

For the two support-vacuum endpoint mismatches, cutting the full occupied return to \(T=18\) costs at most \(5.876\times10^{-7}\), and keeping 38 support pairs costs \(4.424\times10^{-8}\). The combined charge is below \(6.319\times10^{-7}\). The larger energy rectangle \(T=20\) brings that combined charge below \(4.977\times10^{-8}\) while using the same endpoint tail bounds at 18. These bounds apply to the stated return, measured between its two physical mismatch directions. Occupied-return cutoff ledger ([archive reference 32](#research-archive-32))

The same signed transfer bounds the vacuum endpoint distance through
\[
\epsilon_0^2 = 1+\|f_0(1)\|^2-2\operatorname{Re}\langle f_0(1),U_0(1)\eta\rangle .
\]
Here \(\eta\) starts in support vacuum, and the frozen \(f_0(1)\) has support pairs \(0,1,2\). Apply the layer-specific bound above to its three components. The squared-distance support charge at 40 pairs is below \(2.254\times10^{-6}\). The energy charge at \(T=20\) is below \(9.962\times10^{-7}\), using the exact frozen outside norm and the cold seed's supported energy. These charges reduce the vacuum error question to one real overlap on a finite energy and support corner. The retained overlap still requires a continuum evaluation. Frozen shell norms and vacuum charges ([archive reference 32](#research-archive-32))

For the signed vacuum endpoint correction in \(c-c_f\), use \(b=Bf_1(1)\) in the same cutoff proof. The physical Bob block preserves support and the left spectral label, and its last absorption outputs in the cold right band. Thus its outside norm is bounded by its operator norm times the archived signal norm outside the left cutoff. Applying the physical per-shell bounds for \(Bf_1(1)\) gives a normalized energy charge below \(5.104\times10^{-9}\) at \(T=20\) and a support charge below \(1.307\times10^{-7}\) at 36 pairs. The retained signed overlap can be evaluated on this smaller corner without requiring a small global vacuum-state error. Bob norm bounds ([archive reference 33](#research-archive-33)) · Signed vacuum endpoint cutoff ([archive reference 32](#research-archive-32))

### Read the occupied return through its boundary currents

For a smaller support cutoff \(P=P_{\le p}\), let \(L=(I-P)KP\) and \(U_P=e^{tPKP}\). If \(a,b\in\operatorname{ran}P\), write \(j_a(s)=\|L U_P(s)a\|\) and \(j_b(t)=\|L U_P(-t)b\|\). The two Duhamel substitutions for \(PUP-U_P\) give
\[
\tfrac12\big|\langle b,(U(1)-U_P(1))a\rangle\big|
 \le \tfrac12\iint_{s+t\le1} j_a(s)j_b(t)\,ds\,dt
 \le \frac1\pi\,\|j_a\|_{L^2(0,1)}\|j_b\|_{L^2(0,1)} .
\]
The first inequality uses the unitary bound on the middle propagator. For the second, reflect one time variable and apply Cauchy–Schwarz with the integration operator \(Vg(x)=\int_0^x g(t)\,dt\). Its squared norm is the largest eigenvalue of the kernel \(\min(x,y)\). Differentiating twice gives the mixed boundary conditions \(f(0)=0,\ f'(1)=0\), and the largest eigenvalue is \(4/\pi^2\). The two current norms can be evaluated from positive time Grams on the retained histories. For a finite sum of time modes, the exact integral multiplies the Gram entry at frequency difference \(\Delta\) by \(e^{-i\Delta/2}\operatorname{sinc}(\Delta/2)\). The leakage action is needed only at the adjacent support shell. Sampled current executable ([archive reference 34](#research-archive-34))

On 20 noncollocated energy nodes, the degree-four native Volterra budgets are \(1.0430\times10^{-7}\) at retained support four and \(5.9388\times10^{-9}\) at retained support six. Raising the support-six primary degree to eight moves the second budget to \(2.6432\times10^{-8}\). The positive time Grams agree with an independent time quadrature. A 30-node, degree-six run shares the archived three-node panel collocation and gives a much smaller current. The earlier exact launch enclosure shows that this collocation hides most of the launch mismatch. The 30-node value is a control for this loss of sensitivity. The continuum certificate requires both current norms in a primary basis and quadrature that resolve the physical packets. Support four ([archive reference 35](#research-archive-35)) · Support six ([archive reference 36](#research-archive-36)) · Degree-eight control ([archive reference 37](#research-archive-37)) · Collocation control ([archive reference 38](#research-archive-38))

The 40-node degree-six holdouts reproduce sizable mismatch norms \(0.33150\) and \(0.038417\). The sampled Volterra budgets are \(7.7705\times10^{-9}\) at support four and \(3.5447\times10^{-10}\) at support six. The degree-eight result gives a useful primary-resolution control at fixed 20 nodes. The positive continuum Gram still has to account for omitted primary degree and continuous spectral action. Support-four holdout ([archive reference 39](#research-archive-39)) · Support-six holdout ([archive reference 40](#research-archive-40))

#### Factor the interface Gram into single-boundary returns

On the exact energy corner, decompose each support field into its creation \(C_i\) and annihilation \(A_i=C_i^\dagger\). The number-changing components of opposite-boundary commutation give \([C_L,C_R]=[A_L,A_R]=0\) and \([A_R,C_L]=[A_L,C_R]\). The exact mixed Wick contraction identifies the common mixed commutator as the positive heat-sandwiched radial insertion \(D\). On the top retained layer the outward block is \(L=-igA\,C_L C_R\). Define the single-boundary positive returns \(M_i=A_i C_i\). Reordering its squared norm gives the exact identity
\[
\frac{\|Lv\|^2}{|gA|^2}
 =\operatorname{Re}\langle M_Lv,M_Rv\rangle
   +\operatorname{Re}\langle C_Lv,D C_Rv\rangle ,
 \qquad v\in\operatorname{ran}P_p .
\]
Indeed, the product of the four fields is \(A_L A_R C_L C_R=A_L(C_L A_R+D)C_R\). Each \(M_i\) leaves its spectator label fixed. The other term uses the known radial multiplication through \(D\), which preserves each primary copy. This replaces a composed outward pair-creation norm by two signed Gram terms. It applies even when the outward pair can occupy primary degrees absent in the retained \(v\). [Mixed Wick contraction and angular selection](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

For any top-layer trajectory \(v(t)\), two applications of Cauchy–Schwarz give an alternative positive budget
\[
\int_0^1\|Lv(t)\|^2 dt
 \le |gA|^2\left(
       \|M_L v\|_{L^2_t}\|M_R v\|_{L^2_t}
       +\|D^{1/2}C_L v\|_{L^2_t}\|D^{1/2}C_R v\|_{L^2_t}
       \right).
\]
A two-mode oscillator control reproduces the finite Gram identity within \(8.9\times10^{-16}\) on its two-particle layer. The physical JT Gram terms need their own continuum bounds. Single-field Parseval and tail strategy ([archive reference 41](#research-archive-41))

#### Contract the full mismatch transfer on the cold square

Apply only the energy corner to the two heat-regularized support fields. The resulting \(X_L,X_R\) are bounded self-adjoint operators that commute. Take \(M=14.085\), \(x=X_L/M\), \(y=X_R/M\), and \(\lambda=|g|A M^2\). The exact opening at negative drive is \(U(1)=e^{i\lambda xy}\) by joint functional calculus. Expand the scalar function in a tensor Chebyshev polynomial \(P_N(x,y)=\sum_{m,n\le N}c_{mn}T_m(x)T_n(y)\).

On the Bernstein ellipse with parameter \(\rho\), let \(a_\rho=(\rho+\rho^{-1})/2\) and \(b_\rho=(\rho-\rho^{-1})/2\). For two points on the equal ellipses, \(|\operatorname{Im}(zw)|\le a_\rho b_\rho\) since the imaginary part is \(a_\rho b_\rho\sin(\theta+\phi)\). The two Laurent contour estimates give coefficient bounds \(4e^{\lambda a_\rho b_\rho}\rho^{-m-n}\). At the \(N+1\) cosine roots, a Chebyshev mode above \(N\) either folds to one signed mode of degree at most \(N\) or vanishes. Each omitted term in the tensor expansion therefore changes the interpolant by at most twice its absolute coefficient. Summing both tails gives the uniform error
\[
\|U(1)-P_N(x,y)\|\le
\frac{16e^{\lambda a_\rho b_\rho}\rho^{-N-1}}{(1-\rho^{-1})^2}.
\]
At \(N=182\) and \(\rho=1.76\), the analytic charge is below \(6.690\times10^{-11}\). Reflection in either variable takes the function to its complex conjugate. The real coefficients are even in both degrees, and the imaginary coefficients are odd in both. The interval program checks this parity and measures the coefficient rounding separately. Exact field norm bound ([archive reference 42](#research-archive-42)) · Tensor polynomial implementation ([archive reference 43](#research-archive-43))

Project the endpoint mismatch \(a\) onto Alice's aperture and \(b\) onto Bob's aperture. The change of the normalized full unitary pairing is below \(1.447\times10^{-18}\) by the two recorded aperture leakage norms and \(\|U\|=1\). Let \(\Pi_{\rm cold}\) project both spectral labels below \(\sqrt{6.96}\). The polynomial then gives the joint return as
\[
\langle b,P_N(x,y)a\rangle
 =\sum_{m,n\le N}c_{mn}
 \left\langle \Pi_{\rm cold}T_n(y)b,\Pi_{\rm cold}T_m(x)a\right\rangle .
\]
The left recurrence acting on Alice preserves her cold right spectator. The right recurrence acting on Bob preserves his cold left spectator. Hence the overlap itself is supported on the cold square. This handles the vacuum and occupied contributions to the endpoint-error transfer in one sum. For the vacuum endpoint paired against \(Bf_1(1)\), move the left polynomial to Bob's terminal and the right polynomial to the cold seed. The same cold-square overlap follows because Bob's output is right-cold and the seed is left-cold. The unitarity argument applies to the uncompressed support algebra on the exact retained energy corner. Endpoint aperture norms ([archive reference 44](#research-archive-44)) · [Energy-corner commutation](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

The one-sided action errors have a simple recurrence bound. For \(T_n(x)\) on the exact contraction, a residual \(r_k\) at the \(k\)-th polynomial step contributes \(U_{n-k}(x)r_k\), where \(U_j\) is the second-kind Chebyshev polynomial. Since \(\|U_j(x)\|\le j+1\), the total error is bounded by \(\sum_{k=1}^n(n-k+1)\|r_k\|\), plus the input preparation error. A two-factor commuting matrix control reproduces the cold-square complex overlap to \(3.2\times10^{-16}\). The physical proof now needs these residual bounds for the one-sided Wilson actions on the frozen endpoint packets.

The interval compiler gives a coefficient rounding charge below \(3.790\times10^{-15}\). The total operator error is below \(6.690\times10^{-11}\). Its contribution to the normalized endpoint pairing is below \(3.642\times10^{-13}\). The coefficient absolute sum is below \(93.853\), which gives a direct budget for action errors. If the error in every left and right action used in the read is at most \(\varepsilon_L\) and \(\varepsilon_R\), respectively, the added normalized charge is at most
\[
\frac{93.853}{2}
\big(\|b\|\varepsilon_L+\|a\|\varepsilon_R+\varepsilon_L\varepsilon_R\big).
\]
The stored coefficient row sums give a finer error allocation across degrees. Interval polynomial certificate ([archive reference 45](#research-archive-45))

On 20 energy nodes at primary degree four, the cold-square and hot-square orderings give \(+2.199\times10^{-7}\) and \(+7.275\times10^{-7}\) at tick eight. The normal-ordered sampled opening gives \(-1.499\times10^{-7}\). In the exact continuum the two separated contractions agree by commutation. Their separation here measures the finite commutation defect. The numerical control motivates bounding the physical one-sided actions and retaining their full complex overlaps. Native one-sided comparisons ([archive reference 46](#research-archive-46))

#### Reduce the full rotating witness to one-sided actions

Use the direct sum of the vacuum and one-signal branches of the exact energy corner. Write \(X_j=X_{L,j}/M\), \(Y_j=X_{R,j}/M\) for \(j=0,1\), with \(M=14.085\) and \(\lambda=|g|A_{\rm switch}M^2\). Let \(B:\mathcal H_1\to\mathcal H_0\) be the rotating Bob absorption. It intertwines \(X_1\) with \(X_0\), including their spectral projections. At a scalar left-field value \(s\), set
\[
W_s=e^{-i\lambda sY_0} B e^{i\lambda sY_1}.
\]
The exact dressed Bob block \(U_0^\dagger B U_1\) is the decomposable operator \(W_s\) on the common left spectral resolution. This follows by multiplying the right exponentials on each left spectral fibre. In particular, a uniform operator error for interpolating \(W_s\) on \([-1,1]\) bounds the error of the dressed physical block.

The complex continuation satisfies \(\|W_z\|\le\|B\|e^{2\lambda|\operatorname{Im}z|}\). For the \(N+1\) cosine roots \(s_j\) with cardinal polynomials \(\ell_j\), summing the Chebyshev tail and its folded aliases gives
\[
\left\|U_0^\dagger B U_1-\sum_jW_{s_j}\ell_j(X_1)\right\|
\le \frac{4\|B\|e^{\lambda(\rho-\rho^{-1})}\rho^{-N-1}}{1-\rho^{-1}} .
\]
At degree \(270\) and \(\rho=2\), the normalized coherence interpolation error is below \(3.686\times10^{-11}\) for the exact input \(\eta\) and the Alice block \(a=A_{01}\eta\). Dressed Bob interpolation certificate ([archive reference 47](#research-archive-47))

For each root, define two cold-square states
\[
v_j=\Pi_{\rm cold}\ell_j(X_1)a,\qquad
w_j=\Pi_{\rm cold}e^{i\lambda s_jY_0}\eta .
\]
The right evolution preserves the left energy, and Bob's output is right-cold. Alice's launch is right-cold and the left polynomial preserves that spectator label. Therefore the normalized scalar to test is
\[
\frac12\sum_j\left\langle w_j, B e^{i\lambda s_jY_1} v_j\right\rangle ,
\]
with complex conjugation for the convention \(c=\langle B u_1,u_0\rangle/2\). Each term uses only one-sided physical actions and the original Bob block. A finite commuting control with two distinct right-field matrices verifies the projected formula to \(5.9\times10^{-17}\). The continuum sign still requires these one-sided Wilson and Bob actions, their combined signed enclosure, and the existing comparison to the uniform dark port.

#### Use one vacuum-sector field for the entire opening calculation

The Alice emission block \(A=A_{01}:\mathcal H_0\to\mathcal H_1\) also intertwines the opposite support field, \(Y_1 A=A Y_0\). Each Alice gate uses the signal field on the left and functions of the left Hamiltonian. Its free conjugation reduces to left conjugation because the right Hamiltonian commutes with its generator. Taking the rotating signal-number components preserves commutation with the opposite support field since that field preserves signal number. The energy-corner compression preserves the intertwinement because it is the product of the commuting left and right energy projections. Chronological composition preserves it as well. [Boundary gates and exact locality](jt-causal-receiver-convergence.md#define-the-receiver-by-bounded-local-boundary-gates) · [Product on the energy corner](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

Put \(R_j=e^{i\lambda s_jY_0}\). Commuting the right evolution through the left cardinal and then through \(A\), and moving the left cardinal through \(B\) to the bra, gives the exact interpolation contraction
\[
\frac12\sum_j \left\langle R_j\,\ell_j(X_0)\eta,\,BA\,R_j\eta\right\rangle .
\]
The only opening operator acting in this sum is a support field on the signal-vacuum sector. Alice and Bob still use their full chronological rotating transitions between signal sectors.

In the real primary frame, let \(\mathcal R\) exchange the energy labels and multiply primary degree \(d\) by \((-1)^d\). The right creation coefficient has phase \((-i)^{d'-d}\) multiplying a real angular coefficient and a real Wilson kernel. Exchanging the labels and multiplying by the two degree signs gives exactly the left coefficient. Adjunction gives the same relation for annihilation. On the vacuum diagonal \(\mathcal R\eta=\eta\), including the complex phase of the Gaussian length packet. Thus the linear unitary reflection gives \(X_0=\mathcal R Y_0\mathcal R\) and \(\ell_j(X_0)\eta=\mathcal R\ell_j(Y_0)\eta\). [Reflected Wilson phases](jt-loaded-parseval-and-clock-repair.md#the-signed-virtual-return-and-its-hidden-parity) · Gaussian seed normalization ([archive reference 48](#research-archive-48))

Write \(\Pi_{L,h}\) and \(\Pi_{R,h}\) for the left and right high apertures and \(\Pi_{R,c}\) for the right cold aperture. Alice emits only into the left high band and Bob preserves that label. Bob absorbs only from the right high band and outputs into the right cold band. Right evolution preserves the left label. Define
\[
r_j=\Pi_{R,c}R_j\Pi_{L,h}\mathcal R\ell_j(Y_0)\eta,\qquad
b_j=BA\Pi_{R,h}R_j\eta .
\]
The interpolation scalar is \(\sum_j\langle r_j,b_j\rangle/2\). Support parity \(J=(-1)^{N_s}\) anticommutes with \(Y_0\), commutes with the energy projections, reflection, and both lab blocks, and fixes \(\eta\). The roots \(s\) and \(-s\) have \(\ell_{-s}(y)=\ell_s(-y)\), so \(r_{-s}=Jr_s\), \(b_{-s}=Jb_s\), and their complex pairings are equal. The root at zero has \(b_j=0\) because \(R_j=I\) and the initial right label is cold. For the degree-270 interpolation the full result is therefore the sum over **135 positive roots**, with the original normalized interpolation error below \(3.686\times10^{-11}\). A finite model with distinct but intertwined signal-sector fields has nonzero coherence and reproduces the direct unitary contraction to \(5.4\times10^{-15}\). Reflection and parity control ([archive reference 49](#research-archive-49))

The cardinal vectors can be assembled from one recurrence \(T_k(Y_0)\eta\). At \(N+1\) cosine roots discrete orthogonality gives
\[
\sum_j|\ell_j(y)|^2=\frac{1+2\sum_{k=1}^N T_k(y)^2}{N+1}<2
\quad (y\in[-1,1]).
\]
Because \(\eta\) is parity-even, exactly paired roots have the same cardinal-state norm. Thus \(\sum_{s_j>0}\|r_j\|^2\le\|\eta\|^2=1\). For approximate histories with aggregate square-sum norm errors \(E_r,E_b\), the charge on the signed sum is at most
\[
\|\widehat r\|_{\ell^2} E_b+\|\widehat b\|_{\ell^2} E_r+E_rE_b .
\]
This bounds the joint history error through the square-sum norms of the individual histories. The physical right-field actions, occupied lab transition forms and their signed contraction are the remaining inputs on this route.

#### Collapse the rotating labs to scalar Grams and one mixed radial kernel

Work on one physical side. Write the skew generator of lab pulse \(i\) as
\[
\begin{pmatrix}0&-D_i^\dagger\\D_i&0\end{pmatrix}
\]
between the zero-signal excited lab port and the one-signal ground lab port. With an active label \(x\), let \(l_i(x)=\ell(x)e^{-it_i x^2/12}\) be the cold taper and clock, and \(h_i(y)=-i\bar\alpha_i h(y)e^{it_i y^2/12}\) the hot taper, clock and pulse angle. The angle \(\alpha_i\) includes the original carrier. Thus \(D_i=h_i C_{\rm sig}l_i\), with the physical heat in the signal creation. The two source pulses give \(A\). The three reversed pulses with negated angles give \(B^\dagger\).

On the zero-signal branch every occupied primary belongs solely to support matter. The added signal is a distinct species. Its tensor-product coupling with one support irrep is isometric before choosing an overall primary basis. It preserves the incoming support irrep and multiplicity, since both the bare signal and the boundary Hamiltonians preserve that decomposition. Summing the entire virtual signal degree using Wilson orthogonality at each outgoing label therefore gives the exact scalar multiplication operator \(D_i^\dagger D_j=g_{ij}(H)\), where
\[
g_{ij}(x)=\frac{\overline{l_i(x)}\,l_j(x)e^{-b x^2}}4
\int_0^R\overline{h_i(y)}h_j(y)
\,e^{-b y^2}G_1(y,x)\mu'(y)\,dy,\qquad b=0.075.
\]
The projector onto the energy corner restricts \(x,y\) and leaves the virtual primary sum complete. The formula holds in each support sector and on the diagonal support vacuum, where it is the known finite-rank lab Gram. [Wilson completeness](https://dlmf.nist.gov/18.25) · Physical occupied insertion ([archive reference 50](#research-archive-50)) · Exact Gaussian Gram and launch factors ([archive reference 51](#research-archive-51))

For a chronological train write its zero-signal component as \(V\) and its signal component as \(\sum_j D_j F_j\), starting with \(V=1\) and an empty sum. At pulse \(i\), set \(d_i=\sqrt{g_{ii}}\), \(s_i=\operatorname{sinc}(d_i)\), and \(h_i^\circ=\operatorname{sinc}^2(d_i/2)/2\). The block exponential gives the scalar recursion
\[
w_i=\sum_{j<i}g_{ij}F_j,\qquad
F_i=s_i V-h_i^\circ w_i,\qquad
V\leftarrow \cos(d_i)V-s_i w_i.
\]
The same recursion holds on arbitrary incoming support histories because all these factors multiply only the local energy. Integrating the scalar high band with the original two-piece taper gives uniform inner quadrature radii below \(1.053\times10^{-37}\) before pulse weights. Scalar lab compiler and analytic high-energy quadrature ([archive reference 52](#research-archive-52))

Let \(f_{L,i}=l_{L,i}F_{L,i}\) and \(f_{R,j}=l_{R,j}F_{R,j}\), with the right train taken backward. On zero signal,
\[
BA=\sum_{i=1}^2\sum_{j=1}^3
f_{R,j}^\dagger\,h_{L,i}\,\mathcal D\,h_{R,j}^\dagger\,f_{L,i},
\qquad
\mathcal D=e^{-\tau(H_L+H_R)}e^{-\ell}e^{-\tau(H_L+H_R)} .
\]
To see this, commute each hot aperture and clock through the opposite-side signal field. The surviving mixed signal term is \(C_R^\dagger C_L\) on zero signal. Its normal-ordered lower term vanishes on that branch, so the entire virtual signal-primary sum equals the mixed Wick radial insertion \(\mathcal D\). Same-side Gram and radial kernels preserve the remaining support primary weight. A finite control reconstructs the two ordered lab emissions from their precreation pieces with norm errors below \(3.53\times10^{-18}\) and \(6.61\times10^{-24}\). This gives a full-witness route using one support field, scalar lab functions and a radial signal contraction. [Mixed Wick relation and heat sandwich](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner) · Chronological factorization control ([archive reference 53](#research-archive-53))

In the reflected contraction, inserting support parity between the two scalar-dressed lab legs sends the coherence at drive \(g\) to the coherence at \(-g\) up to the same interpolation radius. Indeed \((-1)^{N_s}\) conjugates \(R_j\) to \(R_j^\dagger\), conjugates \(\ell_j(X_0)\) to \(\ell_{-j}(X_0)\), and fixes the seed. Relabel the two roots and use the opposite-field intertwinement. The even and odd intermediate-support sums are therefore the drive-even and drive-odd parts of the scalar read. These intermediate sectors are different from the endpoint sectors of the ordinary opening.

On 33 nodes at primary degree eight and support cap four, the reflected calculation using sampled angular lab transitions reads \(-6.9762\times10^{-7}\) at tick eight. Holding the node count fixed and increasing degree to twelve gives \(-1.4341\times10^{-6}\). Holding degree eight and raising the nodes to 55 gives \(-3.5694\times10^{-7}\). The redone 33-node degree-eight calculation uses the same sampled support histories with the physical scalar lab factors and radial signal contraction. Its tick-eight read is \(+1.0397\times10^{-11}\). These controls change the basis for the original positive forecast. The continuum propagation and radial exterior-label quadratures still need their own enclosures. 33-node degree-eight replay ([archive reference 54](#research-archive-54)) · Primary holdout ([archive reference 55](#research-archive-55)) · Energy holdout ([archive reference 56](#research-archive-56)) · Scalar and radial replay ([archive reference 57](#research-archive-57))

#### Bound the radial lab tail at high primary weight

In support primary weight \(w\ge 1\), the flat regular radial problem has positive potential
\[
V^w_s(u)=\frac{(2w-1)^2-\frac14}{\sinh^2u}+\frac{4s^2+\frac14}{\cosh^2u}.
\]
Write \(a_w=(2w-1)^2-\frac14\). The multiplier \(m=1/(2\cosh^2u)\) is bounded in quadratic form by \(V^w_s/(2a_w)\). With eigenvalue \(4r^2\) this gives, for any exterior spectral multiplier \(f\) and normalized radial transform \(\mathcal F_s\),
\[
\|m^{1/2}\mathcal F_s f\|\le \sqrt{2/a_w}\,\sup_r r|f(r)|.
\]
The left-leg heat and taper allow the separate cold and hot bounds \(L_c=c\,e^{-bc^2/2}\) and \(L_h=1/\sqrt{be}\). Across both left legs use \(\min(1/2,2L_cL_h/a_w)\). At each local lab label the gate evolution is unitary, so \(|F_i|\le1+k_L|\alpha_i|/2\), where \(k_L\le6.666980\). This follows from \(|V|\le1\), \(|s_i|\le1\), \(|h_i^\circ|\le1/2\), and \(\|D_i^\dagger S\|\le\|D_i\|\) for the prior signal component \(S\).

On the right side keep both original tapers in the heated scalar kernel \(K\). Its Hilbert–Schmidt norm is below \(0.006696\) by two-axis interval quadrature. The sum of the pulse factors \(|\alpha_i|(1+k_L|\alpha_i|/2)\) is below \(0.329809\) for Alice and \(0.060003\) for reversed Bob. Thus the lab product on the entire sector \(w\ge W\) has norm at most the product of these three constants and the left radial bound at \(W\). In the reflected sum \(\sum_{j>0}\|r_j\|^2\le1\) and \(\sum_{j>0}\|\Pi_{R,h}R_j\eta\|^2\le135\), so multiply by \(\sqrt{135}\). The high-weight charge is below \(1.443\times10^{-5}\) for \(w\ge16\), \(2.911\times10^{-6}\) for \(w\ge35\), or \(2.943\times10^{-7}\) for \(w\ge109\). The interpolation radius is separate. For weights one through eight the sampled complete lab blocks have singular norms below \(2.13\times10^{-9}\) on 16 energy nodes. A continuum bound on the low-weight crossed-aperture blocks would give a uniform coherence test, independent of support-history convergence. All-weight tail certificate ([archive reference 58](#research-archive-58)) · Low-weight finite norm control ([archive reference 59](#research-archive-59))

The laboratory product is block diagonal in \(w\), so combine the low- and high-weight operator bounds by their maximum. There is no support-vacuum contribution to \(BA\) because its incoming aperture is left-cold and right-hot and the vacuum spectrum lies on the diagonal. With the bound for \(w\ge16\), the unresolved operator check for the original uniform \(C=35\) test is \(\|BA_w\|<1.6527\times10^{-6}\) for each \(1\le w\le15\). Together these inequalities would put the full rotating magnitude below \(1.920304\times10^{-5}\), including interpolation. On 33 energy nodes all 15 sampled singular norms are below \(2.255\times10^{-9}\). The continuous radial block enclosures are still required. A test of the actual Choi determinant also requires bounds on the physical dark population and the input-one diagonal. All fifteen low-weight controls ([archive reference 60](#research-archive-60)) · Exact uniform C35 criterion ([archive reference 1](#research-archive-1))

#### Separate the crossed apertures with positive radial bin masses

The Gaussian seed's first action sharpens the root-history norm independently of the subsequent propagation. Put \(N=270\) and let \(d\sigma_\eta\) be the spectral measure of \(X_0\) on the seed. The squared cardinal sum is \(1+\sum_{k=1}^N T_{2k}(x)/(N+1)\). On \(|x|\le a<1\) the geometric progression gives \(\left|\sum_{k=1}^N T_{2k}(x)\right|\le (1-a^2)^{-1/2}\). Off that interval its bound is \(N\), and the spectral mass there is at most \(\langle X_0^2\rangle_\eta/a^2\). Pairing positive and negative roots and using the first-action upper bound gives
\[
\sum_{j>0}\|r_j\|^2\le
\tfrac12\left(1+\frac{1}{(N+1)\sqrt{1-a^2}}
+\frac{N\langle X_0^2\rangle_\eta}{(N+1)a^2}\right)<0.601511
\quad(a=0.98).
\]
Thus the operator norm transfer factor is below \(9.01132\). For the exact rotating \(C=35\) threshold the sufficient uniform upper check is now \(\|BA_w\|<2.1309\times10^{-6}\) for \(1\le w\le15\). The already certified tail for \(w\ge16\) costs below \(1.119\times10^{-5}\) with this tighter factor. Seed moment certificate ([archive reference 61](#research-archive-61)) · All-weight tail ([archive reference 58](#research-archive-58))

For a flat regular radial wave \(y=y^w_{r,s}(u)\), define \(z=\partial_{s^2}y\). Its Wronskian satisfies
\[
(y z'-y'z)'=4\operatorname{sech}^2u\,y^2 .
\]
The regular origin gives zero Wronskian. The positive radial mass on any bin \([U,V]\) is therefore \([y z'-y'z]_U^V/8\) for \(m=\operatorname{sech}^2u/2\). At infinity, \(y(u)\) has amplitude \(2/\sqrt\pi\) and phase \(\delta_w(r,s)\) in the cosine with frequency \(2r\). The limiting Wronskian gives the total \(-r\partial_{s^2}\delta_w/\pi\). The two hypergeometric connection coefficients then give, with \(\psi=\Gamma'/\Gamma\),
\[
I_w(s,r)=\int_0^\infty m(u)y(u)^2\,du
 =\frac{r}{2\pi s}\Re\!\left(\psi(w+i(s+r))-\psi(w+i(s-r))\right)
 =\frac{2r^2}{\pi}\sum_{k=w}^{\infty}
 \frac{k}{(k^2+(s+r)^2)(k^2+(s-r)^2)} .
\]
The last expression extends to \(s=0\). It proves monotonicity in integer weight \(w\), and the remaining sum after \(k=K\) is bounded by \(r^2/(\pi K^2)\). [Hypergeometric connection](https://dlmf.nist.gov/15.8) · [Digamma series](https://dlmf.nist.gov/5.7) · Positive interval implementation ([archive reference 62](#research-archive-62))

For the mixed \(\int m\,y^w_{r',t}y^w_{r,s}\,du\), one positive majorant sums the products of square roots of the corresponding bin masses. This retains the radial separation between the two aperture directions. With all bins merged, the exact monotone \(I_w\) majorizes all \(w\ge4\) by \(I_4\). On the 33-node diagnostic the merged positive Hilbert–Schmidt majorant is \(2.951\times10^{-6}\) at weight one and \(1.596\times10^{-6}\) at weight four. Splitting into six bins lowers the weight-one sampled majorant to \(1.351\times10^{-6}\). Evaluating all positive scalar forms over the continuous exterior labels is the remaining norm certificate. Binned and merged norm controls ([archive reference 63](#research-archive-63)) · Exact bin mass intervals ([archive reference 64](#research-archive-64))

The merged radial bound at weight four now covers the continuous exterior integrals. On each interval box, the scalar lab factors use the exact Gaussian Grams, and the two radial masses use positive partial sums with a \(k^{-3}\) remainder. The four-axis Hilbert–Schmidt integral factors into the entrywise sum of two products of positive matrices. With 212 cold intervals, 656 hot intervals and 96 series terms, every block \(w\ge4\) has norm below \(1.950\times10^{-6}\). This contributes at most \(1.757\times10^{-5}\) to the uniform reflected upper test. The separate run with merged weight three gives \(2.488\times10^{-6}\), above the operator target. Only weights one, two and three still need norm enclosures for this test. At these three weights the frozen positive bin weights give sampled separable majorants \(1.448\times10^{-6}\), \(1.207\times10^{-6}\), and \(9.521\times10^{-7}\). These choices reduce the exact remaining integrals to products of positive weighted bin masses. The interval evaluation of those products across both exterior label axes is still open. All weights at least four ([archive reference 65](#research-archive-65)) · Weight-three control ([archive reference 66](#research-archive-66)) · Frozen bin weight controls ([archive reference 67](#research-archive-67)) · Positive cell implementation ([archive reference 68](#research-archive-68))

#### Exclude the original uniform coherence threshold

Write \(y_o=y^w_{r',t}\) and \(y_i=y^w_{r,s}\) for the outgoing and incoming regular radial waves in the crossed apertures. Put \(A=r'^2-r^2>0\), \(B=s^2-t^2>0\), \(q_u=\operatorname{sech}^2u\), \(m=q_u/2\), and \(W=y_o y_i'-y_o' y_i\). The common centrifugal term cancels, so
\[
W'=4(A+Bq_u)y_o y_i .
\]
Multiplying by \(m/[4(A+Bq_u)]\) and integrating by parts gives no endpoint term. Its derivative in modulus is bounded by \(m/(2A)\), since it is \(A q_u|\tanh u|/[4(A+Bq_u)^2]\). For either radial wave,
\[
\int m(y')^2=\int\left(4r^2m-mV_s^w+\tfrac12m''\right)y^2
\le(4r^2+2)I_w .
\]
Here \(V_s^w\ge0\), \(m''\le4m\), and the regular endpoint powers make the boundary terms vanish. The resulting crossed-aperture gain is
\[
\left|\int m y_o y_i\right|
\le
\min\!\left(1,\frac{\sqrt{4r'^2+2}+\sqrt{4r^2+2}}{2(r'^2-r^2)}\right)
\sqrt{I_w(t,r')I_w(s,r)} .
\]
The positive diagonal series decreases with \(w\), while the new gain is weight independent. Thus the four-label positive computation at \(w=1\) bounds all primary sectors at once. [Radial series and scalar lab factors](#separate-the-crossed-apertures-with-positive-radial-bin-masses)

On the 212-by-656 exterior cells at the original \(C=35\), including the full hot region on both sides, the all-weight laboratory product has norm below \(1.287962\times10^{-6}\). With the certified root-history factor and interpolation radius this gives
\[
|c_R^{C35}|<1.160627\times10^{-5}.
\]
The configured sufficient threshold is \(1.920304\times10^{-5}\). The exact rotating continuum therefore falls below that sufficient threshold for every phase reference. In particular, the exact opening-history corrections to the frozen tick-eight detector must lower its value by more than \(2.20448\times10^{-5}\). This follows from the earlier \(3.3651070050\times10^{-5}\) frozen detector lower endpoint and explains why tightening its original \(1.44476\times10^{-5}\) residual allowance cannot close that proof. Adding the established unrestricted energy and counter-rotating charges gives \(|J_{00,11}|<1.1921\times10^{-5}\). Deciding the physical odd-block determinant still requires the actual physical populations. Signed norm certificate ([archive reference 69](#research-archive-69)) · Frozen detector ledger ([archive reference 70](#research-archive-70)) · C35 energy correction ([archive reference 29](#research-archive-29)) · Full rotating remainder ([archive reference 71](#research-archive-71))

An independent positive-bin check at weights one through three uses six radial intervals, with reciprocal weights on the two wave masses. It integrates the four exterior labels with tensor Gauss quadrature. In each variable the analytic continuation of the weighted positive integrand bounds the quadrature error on an ellipse of parameter two. The positive one-variable rules allow these four errors to be added by telescoping. Both hot tails beyond label seven are included as an operator charge below \(1.383\times10^{-7}\). The respective product norms are below \(1.5462\times10^{-6}\), \(1.3237\times10^{-6}\) and \(1.1083\times10^{-6}\). Each independently passes the original \(2.1309\times10^{-6}\) operator target. Quadrature and analytic envelopes ([archive reference 72](#research-archive-72)) · Weight one ([archive reference 73](#research-archive-73)) · Weight two ([archive reference 74](#research-archive-74)) · Weight three ([archive reference 75](#research-archive-75))

The signed reduction can be iterated without a singular centrifugal bound. Write the initial radial kernel as \(f=m\), set \(\Delta=4(A+Bq_u)\), \(S_Q=V^w_t+V^w_s-4(r'^2+r^2)\), and let \(F=(f/\Delta)'/\Delta\). The identity \(P'''=S_Q'P+2S_QP'-\Delta W\) for \(P=y_oy_i\) gives
\[
\int f P=\int\left(2F'S_Q+F S_Q'-F'''\right)P .
\]
In the variable \(q_u\) write \(F=\tanh u\,O(q_u)\). The potentially singular contribution of \(2a_wq_u/(1-q_u)\) combines to the regular expression \(-4a_wq_u(O+2q_u O')\), where this last prime differentiates in \(q_u\). Each repeated step is rational with denominator a power of \(A+Bq_u\) and a factor \(q_u\) in its numerator. The regular- and infinity-endpoint arguments apply at every step. At the fixed labels \((r,r',t,s)=(1.74,4,1.74,4)\), weight one gives gain caps \(0.2321,0.0540,0.0159\) after one, two and three such steps. These are radial-domain bounds at fixed exterior labels. Finite-width energy cells need a separate stable enclosure of the rational expressions to turn those gains into a sharper global coherence bound. Rational recursion and fixed-label tests ([archive reference 76](#research-archive-76)) · Gain data ([archive reference 77](#research-archive-77))

#### Tighten the counter-rotating allowance using the lab ports

Put \(L=6.666980\), \(H=0.000941450\), and let \(A,B\) be the absolute Alice and Bob angle sums. In Alice's rotating input-one history, the norm in her emitted, ground-port branch after angle \(u\) is at most \(f(u)=\min(1,Lu)\). That branch alone can take the first upward weak insertion. Write \(I_1=\int_0^A f(u)\,du\) and \(I_2=\int_0^A(A-u)f(u)\,du\). The normalized Choi pairing selects the Alice-ground Bob-excited component. In the terms of second order paired with the rotating vacuum, the second weak insertion must lower the excitation charge back to one. The norm of this lowering block is at most \(\sqrt2 H\) by adjunction. Excitation charge and rotating expansion ([archive reference 71](#research-archive-71))

Before Choi normalization the two Alice kicks cost at most \(0.375\cdot 2H^2 I_2\) in the coherence because they still need the rotating Bob absorption. The two Bob kicks cost at most \(H^2B^2\). In the mixed term, keep only Alice's ground port after her weak kick and the rest of her rotating train. Before the lowering Bob kick he must absorb from the three-signal state into his excited two-signal port, costing at most \(\sqrt3 L v\) at Bob angle \(v\). After the lowering he must absorb again from the ground one-signal port, costing at most \(L(B-v)\). Thus the mixed term costs at most \(2\sqrt3 H^2L^2 I_1B^3/6\). The remainder after these two weak actions costs at most \(\sqrt{48}H^3(A+B)^3/6\) in signal-branch norm. Its weak norms are bounded in the successive excitation sectors reached from charge one.

The rotating signal's excited Bob port has norm at most \(0.375\), so the vacuum second-order residual \(r_0=\sqrt3 H^2B^2/2\) contributes at most \(0.375r_0\) when paired against it. In the remaining two-state error pairing, the Choi read raises Bob from ground to excited. The first weak vacuum kick already excites Bob. Its ground component after the remaining rotating evolution therefore needs another strong step, and has norm at most \(\sqrt2 HL B^2/2\). The total signal-branch state error is at most \(\sqrt2 H(I_1+B)\). The two-state error pairing is bounded by the product of this state error and \(\sqrt2 HL B^2/2+r_0\).

Halving the sum of these charges gives the unrestricted physical bound \(|c-c_R|<8.862\times10^{-9}\) in modulus. Combining it with the earlier \(C=35\) rotating and energy bounds gives \(|c|<1.1864\times10^{-5}\). The rougher all-port bound was \(6.519\times10^{-8}\) for the counter-rotating term. Separated port charges ([archive reference 78](#research-archive-78)) · Executable ([archive reference 79](#research-archive-79))

#### Integrate the signed crossed radial kernel at fixed exterior labels

The signed kernel can also be enclosed directly. For \(z=\tanh^2 u\), Pfaff's identity puts the compact part of \(m y_o y_i\,du\) in the form
\[
N_oN_i z^{2w-1}(1-z)^{i(r'+r)}
\,{}_2F_1(w+i(t+r'),w+i(r'-t);2w;z)
\,{}_2F_1(w+i(s+r),w+i(r-s);2w;z)\,dz,
\]
where \(N_o,N_i\) are the same flat spectral normalizations as in the positive mass. The integer power at \(z=0\) makes this product analytic there. After \(u=1.2\) the two gamma-normalized travelling branches give an analytic sum in \(1/\sinh^2 u\). Keep both branches on the complex quadrature domains. The remaining integral after \(u=11\) is bounded by the geometric mean of the exact Wronskian mass tails. [Pfaff and connection identities](https://dlmf.nist.gov/15.8) · Interval implementation ([archive reference 80](#research-archive-80))

At exterior labels \((r,r',t,s)=(1.74,4,1.74,4)\), the direct weight-one overlap has magnitude below \(2.557\times10^{-4}\) of the positive diagonal majorant. At \((1,4.5,1.4,4.2)\) the fraction is below \(1.248\times10^{-5}\). Nearer the aperture edges, \((2.4,3.2,2.4,3.2)\) gives a larger fraction, below \(0.05802\) at weight one and \(0.355\) at weight eight. The four separate equal-label checks reproduce the exact diagonal mass. The fixed-label enclosures verify substantial radial cancellation in the interior. The laboratory norm still needs the signed integral over exterior-label cells. Signed sample intervals and diagonal checks ([archive reference 81](#research-archive-81))

#### Reduce the signed continuum lab norm to two radial Gram matrices

Write \(a,x\) for the outgoing and incoming left energy labels and \(t,s\) for the corresponding right labels. The occupied right spectral insertion is \(K(t,s)=G_1(t,s)\sqrt{\mu'(t)\mu'(s)}/2\). On the physical crossed aperture \(s>t\), let \(f=2\pi\) and \(D_*=(1-e^{-f\sqrt{8.64}})(1-e^{-f(\sqrt{8.64}-\sqrt{6.96})})\). The gamma product gives
\[
|K(t,s)|^2=
\frac{ts(s^2-t^2)^2 e^{-f(s-t)}(1-e^{-2ft})(1-e^{-2fs})}
     {(1-e^{-f(s+t)})^2(1-e^{-f(s-t)})^2}
\le \frac{2\pi^2}{D_*^2}\mu'(t)s^5e^{-fs}.
\]
Preserve the spectral tapers and heat exactly. If \(l,h\) denote their squared combined weights on cold and hot labels, set \(W_o(t,a)=\mu'(t)l(t)h(a)\) and \(W_i(s,x)=s^5 e^{-fs}h(s)l(x)\). With \(\psi_{r,s}=\sqrt m\,y^w_{r,s}\) in \(L^2(du)\), define the positive operators
\[
G_o=\int W_o(t,a)\,|\psi_{a,t}\rangle\langle\psi_{a,t}|\,dt\,da,\qquad
G_i=\int W_i(s,x)\,|\psi_{x,s}\rangle\langle\psi_{x,s}|\,ds\,dx.
\]
Then the squared lab norm is at most \((0.329809\cdot0.060003)^2(2\pi^2/D_*^2)\operatorname{tr}(G_oG_i)\). The trace keeps the complete signed radial overlap before squaring. The two Gram matrices need a bank of waves sampled on two-dimensional energy grids, with no four-label array of radial integrals. Native two-Gram replay ([archive reference 82](#research-archive-82)) · Separable replay code ([archive reference 83](#research-archive-83))

The finite C48 replay in weights \(1,2,3,4,8,12\) gives signed upper-form values \(5.23\times10^{-9}\) to \(8.66\times10^{-9}\). Replacing the overlap by the product of the individual wave masses gives \(1.73\times10^{-6}\) to \(1.48\times10^{-5}\) on the same nodes. For a continuum certificate, telescope the four exterior Gauss errors one axis at a time using the positive rules and the wave-mass analytic envelope. A scalar radial Gauss radius bounds the error entrywise before taking the exterior norm. The two omitted hot exterior tails use the right spectral kernel's Hilbert–Schmidt norm and the high-left heat factor. The omitted radial multiplier has norm at most \(1/(2\cosh^2 U)\). These charges apply to any primary weight. The validated tensor contraction is implemented in reproducible energy shards. Interval contraction and tail calculation ([archive reference 84](#research-archive-84))

The full weight-one certificate used 552 and 2,457 exterior nodes on the outgoing wave, 517 and 270 on the incoming wave, and 547 radial points. All nine Gram shards are sealed and checked for exact coverage before merging. The signed tensor-node norm is below \(6.886\times10^{-9}\). The exterior quadrature radius is below \(1.571\times10^{-16}\) in squared norm, the uniform radial quadrature charge is below \(8.456\times10^{-11}\) in norm, and the full omitted spectral and radial tails are below \(8.254\times10^{-9}\) in norm. Combining these gives the exact continuum bound
\[
\|BA_{w=1}\|<2.776\times10^{-8}.
\]
Summing the exterior radius at the squared-norm stage gives the sharper \(\|BA_{w=1}\|<2.260\times10^{-8}\), a factor greater than 56 below the all-weight signed Wronskian envelope. The remaining primary weights need corresponding enclosures or a sharper uniform tail. Certified weight-one Gram and raw shard hashes ([archive reference 85](#research-archive-85))

For the \(C=48\) corner, which costs less than \(3.956\times10^{-12}\) in rotating coherence, the original one-Wronskian majorant also gives a decreasing fallback at high primary weights. For example, every \(w\ge16\) has lab norm below \(1.307\times10^{-7}\), every \(w\ge24\) below \(5.947\times10^{-8}\), and every \(w\ge32\) below \(3.365\times10^{-8}\). These bounds keep the entire C48 exterior domain. The \(C=35\) bound on the Gaussian seed's first action changes by less than \(2\times10^{-13}\) in squared norm if the integration is extended to all hot labels. Indeed \(G_1(y,s)\mu'(y)\le2 y^3/D_*\) for \(y\ge\sqrt{420}\) and the omitted Gaussian integral is elementary. The reflected transfer factor \(9.01132\) therefore also holds on the larger corner. C48 high-weight norm intervals ([archive reference 86](#research-archive-86)) · Energy error by cutoff ([archive reference 29](#research-archive-29))

#### Replace radial quadrature by exact Wilson–Jacobi coefficients

Put \(v=\operatorname{sech}^2 u\). After multiplying by the square root of the radial integration measure and transferring the factor \((1-v)^{w-1/4}\), the normalized radial wave is represented in \(L^2((1-v)^{2w-1}dv)\) by
\[
g_{r,s}(v)=N_{r,s}\,v^{ir}{}_2F_1(w+i(r+s),w+i(r-s);2w;1-v).
\]
The factor \(N_{r,s}\) is the same flat wave normalization as in the direct radial integral. The mixed radial overlap is the scalar product of the two \(g\)'s. For nonnegative integer \(j\), termwise beta integration and Gauss summation give the exact real moment
\[
\int_0^1 (1-v)^{2w-1}v^j g_{r,s}(v)\,dv =
N_{r,s}\frac{\Gamma(2w)\Gamma(1+j+ir)\Gamma(1+j-ir)}
{\Gamma(w+1+j+is)\Gamma(w+1+j-is)} .
\]
The Gauss series after beta integration has real excess \(1+j\). [Gauss summation](https://dlmf.nist.gov/15.4.E20)

Expand in \(p_n(v)=\sqrt{2(n+w)}P_n^{(0,2w-1)}(1-2v)\), orthonormal for this measure. The finite Jacobi polynomial expansion of \(p_n\) and the moment ratio give its coefficient as the \(j=0\) moment times \(\sqrt{2(n+w)}\) times
\[
{}_4F_3(-n,n+2w,1+ir,1-ir;1,w+1+is,w+1-is;1).
\]
This is the normalized Wilson polynomial at \(r^2\) with parameters \(1,0,w+is,w-is\). Its three-term recurrence is regular at the zero parameter. The calculation uses the recurrence at fixed \(s,r\) with interval arithmetic. [Wilson recurrence](https://arxiv.org/pdf/math/0306424#page=3) · Moment and recurrence implementation ([archive reference 87](#research-archive-87))

The same Jacobi basis applies to both exterior waves in a weight block. At every exterior quadrature node, subtract the certified sum of head squares from the exact Wronskian mass to enclose the orthogonal complement. If \(T_o,T_i\) are the respective weighted sums of these positive traces, the omitted radial part contributes at most \((0.329809\cdot0.060003)\sqrt{2\pi^2 T_oT_i}/D_*\) to the discrete lab norm. The four exterior analytic radii still cover the exact full radial product. This removes the radial integration grid and its cutoff from the certificate. At degree 256, eight fixed-label checks across weights 1, 2, 8 and 24 reproduce the independently integrated radial overlap inside the exact head plus complement interval. Fixed-label checks ([archive reference 88](#research-archive-88)) · Exterior Gram implementation ([archive reference 84](#research-archive-84))

Weight two now has a complete signed radial quadrature certificate below \(2.425\times10^{-8}\), with both exterior hot tails and the radial tail included. Weight three uses 257 exact Wilson–Jacobi coefficients. Its signed discrete head norm is below \(8.653\times10^{-9}\), its radial projection charge below \(1.914\times10^{-9}\), its squared exterior quadrature allowance below \(4.410\times10^{-18}\) and its hot-tail charge below \(6.367\times10^{-10}\). The resulting full norm is below \(1.141\times10^{-8}\). Together with weight one, the first three primary blocks are all below \(2.425\times10^{-8}\). Weight-two sealed shards ([archive reference 89](#research-archive-89)) · Weight-three sealed shards ([archive reference 90](#research-archive-90))

With the three low weights certified separately, the fine \(C=48\) Wronskian calculation can start at weight four. It gives the simultaneous bound \(\|BA_w\|<6.78415\times10^{-7}\) for every \(w\ge4\). The weight-zero block vanishes by the crossed apertures, and the maximum over weights now comes from the bound for \(w\ge4\). Including the reflected interpolation, unrestricted energy and resolved counter-rotating charges gives \(|c|<6.1224\times10^{-6}\) for the full frozen channel. Certified high-weight envelope from weight four ([archive reference 91](#research-archive-91)) · [Physical coherence allowances](#tighten-the-counter-rotating-allowance-using-the-lab-ports)

The 193-coefficient Wilson–Jacobi calculation gives full bounds below \(1.009\times10^{-8}\), \(8.206\times10^{-9}\) and \(8.952\times10^{-9}\) at weights four, five and six. With those weights resolved, the \(C=48\) monotone Wronskian bound starts at weight seven and gives \(\|BA_w\|<3.322543\times10^{-7}\) there. Taking the maximum over all primary weights and including the reflected interpolation, physical energy exit and port-resolved counter-rotating allowances gives
\[
|c|<3.0030\times10^{-6}.
\]
Together with \(q>0.4999999575\), this makes \(p>1.804\times10^{-11}\) sufficient for a positive odd determinant. The physical dark probability still requires a lower bound. Weight four ([archive reference 92](#research-archive-92)) · Weight five ([archive reference 93](#research-archive-93)) · Weight six ([archive reference 94](#research-archive-94)) · Weights seven and higher ([archive reference 95](#research-archive-95))

Weights seven through ten also pass the 193-coefficient signed Gram enclosure, with respective norm bounds \(1.003\times10^{-8}\), \(1.059\times10^{-8}\), \(1.065\times10^{-8}\), and \(1.041\times10^{-8}\). The finer \(C=48\) Wronskian envelope now starts at weight eleven and gives \(\|BA_w\|<1.568924\times10^{-7}\) for all \(w\ge11\). With transfer factor \(9.01132\), interpolation cost \(3.686\times10^{-11}\), physical energy cost \(3.956\times10^{-12}\), and resolved weak-port cost \(8.862\times10^{-9}\), the full physical result is
\[
|c|<1.4228\times10^{-6},\qquad
p>4.049\times10^{-12}\ \Longrightarrow\ pq-|c|^2>0 .
\]
The sufficient population on \(3.70\le s\le3.85\) drops to \(M_B>0.01208\) from the effective weak gain below, including the adverse hot-tail term. This is a sufficient threshold on the exact physical population. Weight seven ([archive reference 96](#research-archive-96)) · Weight eight ([archive reference 97](#research-archive-97)) · Weight nine ([archive reference 98](#research-archive-98)) · Weight ten ([archive reference 99](#research-archive-99)) · Weights eleven and higher ([archive reference 100](#research-archive-100)) · [Coefficient and tail in the dark-port proof](#charge-the-dark-port-lab-remainder-to-the-same-vacuum)

The next four exact Wilson–Jacobi certificates give \(\|BA_w\|\) below \(9.997,\ 9.623,\ 9.247,\ 8.770\) times \(10^{-9}\) at weights eleven through fourteen. The \(C=48\) simultaneous exterior bound is \(8.865881\times10^{-8}\) for weights fifteen and above. Taking the all-weight maximum and the same physical error charges gives
\[
|c|<8.079\times10^{-7},\qquad
p>1.306\times10^{-12}\ \Longrightarrow\ pq-|c|^2>0.
\]
With the effective weak gain, a physical population \(M_{[3.70,3.85]}>0.003893\) now suffices for this positive determinant. The separate envelope for weights nineteen and above is \(5.637111\times10^{-8}\). Resolving weights fifteen through eighteen is still required to use that envelope as the all-weight remainder. Weight eleven ([archive reference 101](#research-archive-101)) · Weight twelve ([archive reference 102](#research-archive-102)) · Weight thirteen ([archive reference 103](#research-archive-103)) · Weight fourteen ([archive reference 104](#research-archive-104)) · Weights fifteen and higher ([archive reference 105](#research-archive-105)) · Weights nineteen and higher ([archive reference 106](#research-archive-106))

#### Weight the Bessel bank by the Gaussian field moments

Put \(T=BA\), \(U=e^{i\lambda X_0Y_0}\), and \(\eta\) equal to the original normalized Gaussian. Write \(b_0(y)=J_0(\lambda y)\) and \(b_n(y)=2i^nJ_n(\lambda y)\) for \(n\ge1\). The two exact opposite-side intertwinements and the Jacobi–Anger series give
\[
B S_1 A=\sum_{n\ge0} T_n(X_0)\,T\,b_n(Y_0).
\]
The ellipse coefficient bound ensures absolute operator convergence. This formula separates the two opening coordinates with no interpolation remainder. The normalized rotating coherence is \(\tfrac12\langle U\eta,BS_1A\eta\rangle\) up to conjugation. Since \(U\) commutes with \(X_0\), its \(X_0\) spectral distribution on \(U\eta\) is exactly the incoming one. [Opposite-field intertwinements](#use-one-vacuum-sector-field-for-the-entire-opening-calculation) · [Jacobi–Anger expansion](https://dlmf.nist.gov/10.12)

For the weight \(v_n=1+n^2/\sigma^2\), Cauchy–Schwarz bounds the rotating coherence in modulus by
\[
\frac{\|T\|}{2}
\left(\sum_{n\ge0} v_n^{-1}\|T_n(X_0)\eta\|^2\right)^{1/2}
\left(\sum_{n\ge0} v_n\|b_n(Y_0)\eta\|^2\right)^{1/2}.
\]
Parseval on \(e^{iz\cos\theta}\) and on its derivative gives \(\sum |b_n(y)|^2\le2\) and \(\sum n^2|b_n(y)|^2=\lambda^2 y^2\). For the other bank, the Fourier expansion of the periodic Green function of \(-\partial_\theta^2+\sigma^2\) gives
\[
\sum_{n\ge0}\frac{\cos^2(n\theta)}{1+n^2/\sigma^2}
=\frac12+\frac{\pi\sigma}{4}\left(\coth(\pi\sigma)
+\frac{\cosh(\sigma(\pi-2\theta))}{\sinh(\pi\sigma)}\right),\qquad 0\le\theta\le\pi .
\]
At \(x=\cos\theta\), the numerator of the last term is \(\cosh(2\sigma\arcsin x)\). Its even power coefficients are nonnegative, so every power above \(x^4\) can be bounded by \(x^4\). This reduces the entire output bank to the second and fourth moments of \(X_0\).

The fourth moment has an independent positive bound. With \(a_s(t)\) the physical first-action amplitude on fibre \(s\), let \(k(s)=\int |a_s(t)|^2dt\). The second vacuum column is \(k(s)\Omega_s\). For the support-two column, sum over the entire auxiliary Wilson degree and use its Parseval identity. Bose symmetrization retains only the even degrees and supplies the factor two in squared norm. Consequently
\[
\|Y_0^2\eta\|^2\le
\int|\eta(s)|^2\left(k(s)^2+2\int |a_s(t)|^2k(t)\,dt\right)ds
\]
in flat seed normalization. For \(b=0.075\), log-concavity of \(u/\sinh(\pi u)\), with its continuous positive value at zero, gives \(G_1(t,s)\le G_1(t,0)\). The latter density obeys \(G_1(t,0)\mu'(t)=2t^3\coth(\pi t)\). Integrating the heat and bounding the positive Bose tail by its unheated integral gives
\[
k(s)\le k_* e^{-bs^2},\qquad
k_*=\frac{1/(4b^2)+1/240}{M^2}.
\]
Indeed \(\int_0^\infty t^3/(e^{2\pi t}-1)\,dt=1/240\). Applying the same bound after doubling the \(t\) heat gives \(k_{**}=[1/(16b^2)+1/240]/M^2\). Thus the fourth moment is bounded by \(k_*(\langle Y_0^2\rangle_\eta+2k_{**})<0.064948753\). Reflection gives the same bound for \(X_0\). The argument is uniform in the exact \(C=48\) energy corner. [Exact Gaussian first and second actions](#certify-the-first-full-right-field-action-and-the-second-vacuum-return) · [Wilson product and even projection](#reduce-the-whole-support-two-action-to-a-gaussian-wilson-polynomial)

Using \(\sigma=33\), \(\lambda<109\), and \(\langle Y_0^2\rangle_\eta<0.177829\), the coherence transfer factor is below \(5.261253\). Using the maximum over \(x\) for the output bank gives \(14.360050\) for the corresponding received-state norm. The exact signed norm upper bounds at weights fifteen through eighteen are \(8.300,\ 7.979,\ 7.703,\ 7.470\) times \(10^{-9}\). The weight-nineteen-and-higher envelope dominates these weights and the earlier resolved ones. Including the \(C=48\) energy and weak lab charges now yields
\[
|c|<3.055\times10^{-7},\qquad
p>1.867\times10^{-13}\ \Longrightarrow\ pq-|c|^2>0.
\]
A physical population \(M_{[3.70,3.85]}>0.000557\) suffices through the effective dark kernel. The unrestricted rotating received-state norm is below \(2.927\times10^{-6}\), which also gives \(q>0.49999995799\) with the existing port-resolved allowance. Weight fifteen ([archive reference 107](#research-archive-107)) · Weight sixteen ([archive reference 108](#research-archive-108)) · Weight seventeen ([archive reference 109](#research-archive-109)) · Weight eighteen ([archive reference 110](#research-archive-110)) · Interval transfer ledger ([archive reference 111](#research-archive-111)) · Executable ([archive reference 112](#research-archive-112))

The four subsequent signed intervals bound the lab norms at weights nineteen through twenty-two by \(6.970,\ 6.771,\ 6.421,\ 6.245\) times \(10^{-9}\). The simultaneous envelope for \(w\ge23\) is \(3.882098\times10^{-8}\). This dominates the individually certified weights at this stage. The Bessel transfer and the same physical corrections give
\[
|c|<2.1312\times10^{-7},\qquad
p>9.085\times10^{-14}\ \Longrightarrow\ pq-|c|^2>0.
\]
Using the effective dark kernel, \(M_{[3.70,3.85]}>0.000271\) suffices for this positive determinant. Weight nineteen ([archive reference 113](#research-archive-113)) · Weight twenty ([archive reference 114](#research-archive-114)) · Weight twenty-one ([archive reference 115](#research-archive-115)) · Weight twenty-two ([archive reference 116](#research-archive-116)) · Exterior weights ([archive reference 117](#research-archive-117)) · Physical transfer and thresholds ([archive reference 118](#research-archive-118))

The signed Gram bounds at weights 23, 24, 25 and 26 are respectively below \(6.091,\ 5.959,\ 5.847,\ 5.754\) times \(10^{-9}\). The simultaneous envelope for \(w\ge27\) is \(2.829677\times10^{-8}\). It bounds the full lab product after taking the maximum with the resolved weights. On the original frozen calibration the transfer, including the energy and weak lab corrections, gives
\[
|c|<1.57743\times10^{-7},\qquad
p>4.9766\times10^{-14}\ \Longrightarrow\ pq-|c|^2>0 .
\]
The sufficient physical hot-band probability is now \(M_{[3.70,3.85]}>0.00014838\). Weight 23 ([archive reference 119](#research-archive-119)) · Weight 24 ([archive reference 120](#research-archive-120)) · Weight 25 ([archive reference 121](#research-archive-121)) · Weight 26 ([archive reference 122](#research-archive-122)) · Exterior weights ([archive reference 123](#research-archive-123)) · Physical transfer ([archive reference 124](#research-archive-124))

Weights 27 through 30 give signed bounds below \(5.678,\ 5.416,\ 5.345,\ 5.284\) times \(10^{-9}\), respectively. Above them the simultaneous envelope is \(2.151398\times10^{-8}\). The largest certified charge over every primary weight now comes from weight two, with \(\|BA\|<2.425\times10^{-8}\). The physical result on the original calibration is
\[
|c|<1.364514\times10^{-7},\qquad
p>3.7238\times10^{-14}\ \Longrightarrow\ pq-|c|^2>0 .
\]
Using the effective dark gain and its adverse tail, it suffices to show \(M_{[3.70,3.85]}>0.000111028\). Weight 27 ([archive reference 125](#research-archive-125)) · Weight 28 ([archive reference 126](#research-archive-126)) · Weight 29 ([archive reference 127](#research-archive-127)) · Weight 30 ([archive reference 128](#research-archive-128)) · Exterior weights ([archive reference 129](#research-archive-129)) · All-weight physical transfer ([archive reference 130](#research-archive-130))

#### Enclose the physical diagonal required by the Choi determinant

Write \(q=J_{10,10}\) and \(p=J_{01,01}\). In the rotating input-one branch Bob's excited component has norm at most \(\|B_{10}\|\le0.375\), since the source emission is a contraction. The first weak-step bound on the full state adds at most \(\sqrt2\,k_H(A_{\rm lab}+B_{\rm lab})\), where \(k_H<0.000941450\) and the angle sums fix the original calibration. Thus \(q>0.4295412\) in the unrestricted physical channel. Full-state rotating error ([archive reference 71](#research-archive-71)) · Diagonal and dark-port bounds ([archive reference 131](#research-archive-131))

For Bob's first weak insertion, the zero-signal branch opens onto a state \(u_0\) with arbitrary support occupation. The complete Wilson sum for creation of the distinct signal particle gives the exact positive multiplier \(\|C_{\rm weak}u_0\|^2=\langle u_0,K_\theta(H_R)u_0\rangle\) with the high-to-low taper and the coherent three-pulse phase. Positive cells give \(K_\theta(x)>7.7447\times10^{-10}\) throughout the spectral-label band \(3.70\le x\le3.85\). If \(M\) denotes the actual opened-vacuum probability in that band, the physical lab remainder is at most \(2.468297\times10^{-6}\) in amplitude, so
\[
p\ \ge\ \tfrac12\left(\sqrt{7.7447\times10^{-10} M}-2.468297\times10^{-6}\right)_+^2 .
\]
This reduces the missing diagonal lower bound to a positive functional of the physical support-vacuum evolution. With a future bound \(|c|\le 2\times10^{-6}\), a band population \(M\ge0.05943\) would suffice for the odd-block determinant to be nonnegative. The stronger state-dependent estimate below lowers the sufficient band population. The odd determinant still needs a physical band-population certificate. [Positive weak kernel and lab remainder](jt-loaded-history-certificate.md#a-phase-independent-entanglement-test-with-bounded-dark-port-noise) · Physical energy-band interval data ([archive reference 131](#research-archive-131))

The 55- and 77-node degree-twelve vacuum trials give respective interpolated probabilities \(0.0790164\) and \(0.0790100\) on \(3.55\le x\le4.00\). Their three adjacent sub-bands are integrated on clipped energy panels. Combining the native masses with the separate certified pointwise gains gives a trial-only comparison scale of \(2.066\times10^{-6}\) for \(\sqrt{pq}\) after the lab remainder. This agreement tests energy refinement on saved histories. It leaves the continuum endpoint error and the signed coherence enclosure as physical requirements. Saved-history band control ([archive reference 132](#research-archive-132))

#### Charge the dark-port lab remainder to the same vacuum

Let \(U=\langle u_0,K_0(H_R)u_0\rangle\) be the unphased, unit-angle weak probability and \(D=\langle u_0,K_\theta(H_R)u_0\rangle\) the coherent first-step probability. The absolute size of the first weak kick at any point of Bob's train is \(\sqrt U\) per unit angle, by the all-primary Parseval multiplier. The strong part annihilates the original support-vacuum input in Bob's ground port. After the first weak kick a return to Bob's excited port takes two strong actions. The subsequent strong norm in that sector is at most \(\sqrt 2\,k_L\). Duhamel gives a strong-return amplitude charge \(k_L^2 B^3\sqrt U/3\) at total absolute angle \(B\). The second weak remainder contributes \(\sqrt3 k_H B^2\sqrt U/2\) by the same calculation with a first weak kick of norm \(\sqrt U\). The normalized physical diagonal therefore obeys
\[
\sqrt{2p}\ge(\sqrt D-r_B\sqrt U)_+,\qquad
r_B=k_L^2B^3/3+\sqrt3 k_HB^2/2<0.002621806.
\]
For \(0<\mu<1\), Cauchy–Schwarz gives
\[
p\ge \tfrac{1-\mu}{2}\left(\int (K_\theta-r_B^2 K_0/\mu)\,dM\right)_+ ,
\]
where \(M\) is the right spectral probability measure of the physical opened vacuum. The exact three-pulse phase is bounded uniformly below through incoming label \(7.6\). Its squared modulus there exceeds \(2.6746\times10^{-4}\), while \(r_B^2/\mu<8.593\times10^{-5}\) for \(\mu=0.08\). At higher labels the unphased probability bound is \(2.100\times10^{-17}\). Thus after multiplying by \(1-\mu\), the negative contribution from the entire remaining tail is less than \(1.660\times10^{-21}\). Positive phase and hot-tail intervals ([archive reference 133](#research-archive-133)) · Executable ([archive reference 134](#research-archive-134))

The effective gain including \(1-\mu\) exceeds \(6.7079\times10^{-10}\) on \([3.70,3.85]\). A physical probability above \(0.027766\) there suffices for a nonnegative odd determinant given \(|c|\le2\times10^{-6}\). Given \(|c|\le3.14\times10^{-7}\), the required probability falls below \(6.844\times10^{-4}\). Combining the three separate sub-band coefficients raises the two saved trials' comparison scale for \(\sqrt{pq}\) to \(2.98\times10^{-6}\). These trials still require a bound on the physical opened vacuum. Band thresholds ([archive reference 133](#research-archive-133)) · Trial population data ([archive reference 132](#research-archive-132))

#### Lower-bound the physical hot-band mass with a narrow spectral window

On an exact energy corner, write \(U_{\rm op}=e^{i\lambda XY}\) with \(X,Y\) the commuting normalized left and right fields. The Bob band projection \(P\) commutes with \(X\) because Bob's right energy commutes with the left algebra. For any real \(a\) and real \(h\) with \(\|h\|_\infty\le1\),
\[
\|P U_{\rm op}\eta\|\ge
\left(\|P h(X)e^{i\lambda aY}\eta\|
-\lambda\|(X-a)h(X)Y\eta\|\right)_+ .
\]
Indeed \(P h(X) U_{\rm op}\eta=h(X)P U_{\rm op}\eta\). Subtract the frozen one-sided read, factor \(e^{i\lambda aY}\), and use the joint spectral inequality \(|e^{i\lambda(x-a)y}-1|\le\lambda |(x-a)y|\). Both readouts now use separate one-sided actions. This avoids evaluating the entire joint opening or resolving phase interference between all left-field values. [Commutation and reflected one-sided fields](#use-one-vacuum-sector-field-for-the-entire-opening-calculation)

Use \(h_a(x)=\delta^4/((x-a)^2+\delta^2)^2\). By symmetry the windows at \(a\) and \(-a\) give equal readout and variation norms. Support parity flips \(X,Y\), fixes the seed and commutes with \(P\). For \(a>0\),
\[
h_a(x)^2+h_{-a}(x)^2\le1+\left(\frac{\delta^2}{a^2+\delta^2}\right)^4.
\]
Consequently the sum of the two squared lower amplitudes, divided by this scalar, is a lower bound on the corner's band probability. For the unrestricted probability the quadratic energy-exit bound costs at most \(2\Lambda_C^2\) for the unit-norm band projection. Quadratic energy-error proof ([archive reference 135](#research-archive-135))

The window is four contractive resolvent factors at \(a\pm i\delta\), each scaled by \(\delta\). A trial solution for one scaled resolvent has norm error at most the residual in the scaled equation because \(\|\delta(X-a\pm i\delta)^{-1}\|\le1\). Thus a future physical enclosure needs the signed one-sided response at \(\lambda a\), a finite list of scaled resolvent residuals and the direct \(Y\eta\) field action. At \(a=0.10\), \(\delta=0.005\), the one-window squared positive margin is \(2.743\times10^{-4}\) on 30 energy nodes and \(3.918\times10^{-5}\) on the 45-node energy holdout, both at primary degree two. The separate degree-four holdout on 45 nodes gives \(5.407\times10^{-4}\). The finite margins remain positive and vary significantly. The proof of a physical population lower bound needs the exact one-sided response and scaled-resolvent residuals on the frozen window. Native window grid and holdouts ([archive reference 136](#research-archive-136)) · One-sided window reader ([archive reference 137](#research-archive-137))

The variation can also be retained to first order. Put \(V_a=e^{i\lambda aY}\) and \(D_a=X-a\). Then the same joint spectral calculation gives
\[
\|P h_a(X) U_{\rm op}\eta\|\ge
\left(
\|P h_a(X) V_a[\eta+i\lambda D_aY\eta]\|
-\tfrac12\lambda^2\|h_a(X)D_a^2 Y^2\eta\|
\right)_+.
\]
All factors behind \(P\) are still one-sided. The extra seed \(Y^2\eta\) already has a controlled Gaussian Wilson approximation. The linear term can reuse the same \(V_a\) with input \(Y\eta\). For the four centers \(\{\pm0.05,\pm0.10\}\) and \(\delta=0.01\), the sum of squared windows is at most \(1+3(\delta^2/(\delta^2+0.025^2))^4<1.00109\) by assigning each \(x\) to its nearest center. Divide the summed squared amplitudes by this same constant to lower-bound the band probability.

The resulting finite positive comparison scales for the band probability are \(0.00149,\ 0.00484,\ 0.00189\) across the three 45-node histories with primary degrees two, four and six. The last history also raises the support cap from two to four. These scales include the first-order variation budget and the overlap of the four windows. The relevant continuum computation remains the one-sided exponentials and scaled resolvent residuals. First-order readouts and variation budgets ([archive reference 138](#research-archive-138)) · [Gaussian Wilson seed actions](#reduce-the-whole-support-two-action-to-a-gaussian-wilson-polynomial)

#### Move the dark-band window error onto a physical trial vector

For any normalized physical trial \(\vartheta\) in Bob's band let \(D_a=X-a\) and \(V_a=e^{i\lambda aY}\). Apply the joint spectral Taylor identity to the exact first-order expansion and move the two left-field factors onto the trial. This gives the scalar certificate
\[
\begin{split}
\|P U_{\rm op}\eta\| \ \ge\
\bigl(&|\langle\vartheta,V_a\eta\rangle+
i\lambda\langle D_a\vartheta,V_aY\eta\rangle|\\
&-\tfrac12\lambda^2\|D_a^2\vartheta\|\,
\|Y^2\eta\|\bigr)_+ .
\end{split}
\]
The proof uses \([X,Y]=0\) and the norm bound on \(e^{itu}\) for real \(u\) in the exact integral remainder. It does not require \(\vartheta\) to have been obtained by an exact spectral filter. In particular a rational filter can construct a finite trial, and the continuum proof only needs two applications of \(X-a\) on that trial plus two matrix elements at one frozen right-field angle. Finite dual reader ([archive reference 137](#research-archive-137))

At \(a=0.025\), the finite squared dual margin remains between \(5.71\times10^{-4}\) and \(2.06\times10^{-3}\) on the four tested frames with window width \(0.0025\). A same-grid enlargement of the 45-node degree-two trial keeps its coefficients and raises the target to degree six and support cap four. Across the three tested widths, its first residual rises from \(0.00246\)–\(0.00411\) to \(0.0672\)–\(0.0792\). The second residual on the enlarged field is \(0.00639\)–\(0.00848\). The lost margin is therefore accounted for by primary and occupation leakage in the dual field actions.

For a fixed trial subspace, the finite response can be regularized against the larger-space residual. Writing \(R=D_a^2|_{\rm trial}\) and \(\zeta\) for the first-order response projected into that subspace, the tested vectors are proportional to \((R^\dagger R+\mu I)^{-1}\zeta\). The enlarged residual can be formed through the fourth power of the left-fibre spectrum. The smallest selected second residual near \(a=0.025\) is about \(0.00105\), which still exceeds the available Taylor allowance. This tests the proposed low-primary trial construction. The continuum population remains open. Frozen and enlarged trial data ([archive reference 139](#research-archive-139)) · Residual-penalized search ([archive reference 140](#research-archive-140))

#### Trace the dark population one boundary fibre at a time

At an exact energy corner let \(e=\boldsymbol1_{H_R\le C}\), and identify the two-sided corner with \(L^2(eM_Re,\tau)\). Right-boundary observables act by left multiplication. For a self-adjoint right boundary element \(y\), its reflected left field acts by right multiplication by \(y\). Take \(y\) to be the physical normalized support field, with \(\|y\|\le1\). The prepared vacuum is the \(L^2\) vector of \(f=f(H_R)\), where \(f(s)\) is its flat-measure wavefunction divided by \(\sqrt{\mu'(s)}\). It is bounded by the Gaussian length and Bessel integrals and \(\|f\|_2=1\). Write \(\Phi_\lambda(F)=e^{i\lambda L_y R_y}F\) and \(z=\Phi_\lambda(f)\). The map is well defined on the algebra as the norm-convergent exponential of the bounded map \(F\mapsto yFy\), and agrees with the physical opening on \(L^2\). Also \(z^*=\Phi_{-\lambda}(f^*)\) term by term. [JT Hilbert algebra and reflection](https://arxiv.org/html/2611.15452v1#S8.SS3) · Normalized Gaussian seed ([archive reference 141](#research-archive-141))

For a band \(B\) in the spectral label let \(P_B=\boldsymbol1_B(\sqrt{12H_R})\). The vacuum component of the fibre at spectator \(H_L=s^2/12\) is the unit vector \(\Omega_s\) and \(y_s\) is the corresponding right field. Traciality and the vacuum-vector representation of the trace give
\[
\begin{split}
M_B
&=\|P_B z\|_2^2
=\tau(P_Bzz^*P_B)
=\|z^*P_B\|_2^2\\
&=\int_B\|\Phi_{-\lambda}^{y_s}(f(H_R)^*)\Omega_s\|_{\mathcal H_s}^2\,d\mu(s),
\qquad d\mu(s)=\frac{s\sinh(2\pi s)}{\pi^2}\,ds .
\end{split}
\]
For the last identity, the \(L^2\) vector of \(P_B\) is the vacuum wavefunction \(\boldsymbol1_B(s)\). Every right-algebra factor in \(z^*\) acts fibrewise at fixed \(H_L\). This calculation on \(3.55\le s\le4.00\) therefore needs only the right field on the hot spectator fibres. For physical band probabilities the quadratic energy-exit error is at most \(2\Lambda_C^2\). [Vacuum decomposition of the trace, Eq. 8.9](https://arxiv.org/html/2611.15452v1#S8.SS4) · Physical energy-exit charge ([archive reference 135](#research-archive-135))

The opening admits a one-axis expansion
\[
S_N=\sum_{n=0}^N T_n(y) f^* b_n(y),\qquad
b_0(v)=J_0(\lambda v),\quad b_n(v)=2(-i)^n J_n(\lambda v)\ \ (n\ge1),
\]
with the Chebyshev normalization \(T_n(\cos u)=\cos(nu)\). The Laurent contour on the Bernstein ellipse gives \(\|b_n(y)\|\le2e^{\lambda(\rho-\rho^{-1})/2}\rho^{-n}\) for \(n\ge1\), since the second variable is real in \([-1,1]\). Left and right multiplication are contractions in \(L^2\) when their operator norms are at most one. For \(R_N=2e^{\lambda(\rho-\rho^{-1})/2}\rho^{-N-1}/(1-\rho^{-1})\), this yields
\[
\big|\sqrt{M_B}-\|S_NP_B\|_2\big|\le R_N .
\]
The charge uses \(\|f\|_2=1\) and has no factor of the trace volume of the band. At \(\lambda<109\) and \(\rho=5/2\), \(R_{150}<1.378\times10^{-10}\) and \(R_{160}<1.444\times10^{-14}\). A scalar lower read can use \(2\operatorname{Re}\langle\vartheta,S_NP_B\rangle-\|\vartheta\|_2^2\le\|S_NP_B\|_2^2\) for any physical trial \(\vartheta\). The remaining error is the field-action error in the signed scalar. For example, if \(\widehat w_n\) approximates \(T_n(y_s)w_0\), with recurrence defects \(d_{j+1}=2y_s\widehat w_j-\widehat w_{j-1}-\widehat w_{j+1}\), its \(n\)-th error is bounded by
\[
\|w_0-\widehat w_0\|+n\|y_s\widehat w_0-\widehat w_1\|
+\sum_{j=1}^{n-1}(n-j)\|d_{j+1}\|.
\]
This follows by solving the inhomogeneous Chebyshev recurrence and using \(\|U_m(y_s)\|\le m+1\). [Bessel generating functions](https://dlmf.nist.gov/10.12)

A finite commuting matrix control agrees with the direct two-sided calculation to \(5.83\times10^{-16}\). The native 24-node weight truncation gives \(M_{[3.55,4.00]}\simeq0.1052\). Its higher-resolution holdouts give \(45.47,\ 242.60,\ 54.48\) and reproduce the opening-off null below \(4\times10^{-23}\). The holdouts exceed the exact probability ceiling of one. The projected fibre exponential therefore fails as a population instrument at these sizes, and the small-frame value supplies no physical lower bound. The recurrence above requires residuals against the exact field, including the omitted primary and occupation actions. Hot-fibre diagnostic and controls ([archive reference 142](#research-archive-142)) · Fibre reader ([archive reference 143](#research-archive-143))

The trace also gives an exact cold-fibre formula for the four physical Choi quantities. For Alice's unitary blocks \(A_{\alpha i}\), set \(a_{\alpha i}=JA_{\alpha i}^{*}J\) in the right algebra, and let \(b_{\beta0}\) be Bob's output blocks. Then
\[
Z_{i\beta,\alpha}=b_{\beta0}\Phi_\lambda(fa_{\alpha i}),\qquad
J_{i\beta,j\gamma}=\tfrac12\sum_\alpha\tau(Z_{j\gamma,\alpha}^{*}Z_{i\beta,\alpha}).
\]
Whenever \(\beta=1\) or \(\gamma=1\), \(b_{10}\) has range in the exact cold aperture, so the trace equals
\[
\tfrac12\sum_\alpha\int_{\rm cold}
\langle Z_{i\beta,\alpha}^{*}\Omega_s,Z_{j\gamma,\alpha}^{*}\Omega_s\rangle\,d\mu(s),
\qquad
Z_{i\beta,\alpha}^{*}
=\Phi_{-\lambda}(a_{\alpha i}^{*}f^{*})b_{\beta0}^{*},
\]
using the inner product linear in the second slot. This covers \(p,r,c,d\); trace preservation supplies the ground diagonals. Alice's adjoint right element \(a_{\alpha i}^*=JA_{\alpha i}J\) uses the same pulse order with \((t,\theta)\mapsto(-t,-\bar\theta)\). Bob's adjoint uses reversed order and \((t,\theta)\mapsto(t,-\theta)\). The small projected cold calculation gives \(p\simeq2.293\times10^{-5}\), exceeding the rigorous unrestricted upper bound \(7.136\times10^{-10}\). Its PPT determinants consequently have no physical sign authority. Cold Choi control ([archive reference 144](#research-archive-144)) · Physical dark-port upper bound ([archive reference 145](#research-archive-145)) · Cold-fibre reader ([archive reference 146](#research-archive-146))

#### Certify a hot vacuum return from one field history

The vacuum component of the preceding trace can be tested by itself. At hot spectator \(s\), put \(F=f(H_R)^*\) in the fibre and
\[
v(s)=\langle\Omega_s,\Phi_{-\lambda}^{y_s}(F)\Omega_s\rangle,\qquad
M_B^{\rm vac}=\int_B|v(s)|^2d\mu(s).
\]
The vacuum compression of the right algebra is a multiplier, so \(v(s)\) is the vacuum coefficient of \(z^*\) in trace normalization. Adjunction conjugates this coefficient to that of the opened state \(z\). Hence \(M_B^{\rm vac}\le M_B\). Only the two paths that start at \(\Omega_s\) and end in the cold aperture are needed in the scalar moment
\[
\langle y_s^m\Omega_s,Fy_s^n\Omega_s\rangle
=\langle P_{\rm cold}y_s^m\Omega_s,F P_{\rm cold}y_s^n\Omega_s\rangle.
\]
For example, the diagonal moment \(m=n=1\) is
\[
\frac{1}{4M^2}\int_0^{\sqrt{6.96}}
G_1(s,t)\,e^{-0.075(s^2+t^2)}\overline{f(t)}\,d\mu(t),\qquad M=14.085 .
\]
An independent interval calculation integrates this complex amplitude before squaring. The squared vacuum norm of the first opening word is in \([1.09278216,1.09278239]\times10^{-10}\), \([4.63934879,4.63935096]\times10^{-11}\) and \([1.92855205,1.92855422]\times10^{-11}\) in the three adjacent hot bands. These bounds include the exact normalized Gaussian seed and analytic quadrature errors. The 24-node finite read is about four times too high on this specific word. At 60 nodes the relative error is still about \(13\%\). All three independent 240-node values lie inside the interval results. The first Taylor term alone contributes less than \(0.001272\) to the weighted amplitude defined below. The full opening requires higher field words. Exact first-word intervals and native controls ([archive reference 147](#research-archive-147)) · Analytic quadrature ([archive reference 148](#research-archive-148))

The finite test also compares \(P_B Y^kX^k\eta\) and \(P_B X^kY^k\eta\) with the one-fibre Gram. The first word agrees in both orderings across the tested frames. On the 60-node degree-twelve frame, the second-word norms in the two orders are \(0.003597\) and \(0.001191\); the one-fibre norm agrees with the right-first read to floating-point precision. The exact energy-corner words are equal. For an orthogonal compression \(P\), \(Q=I-P\), the algebraic defect is \([PXP,PYP]=PYQXP-PXQYP\) when \([X,Y]=0\). This identifies the omitted intermediate paths that a projected commutation argument would need to bound. The two tested orderings also share energy quadrature error. Ordered word data ([archive reference 149](#research-archive-149)) · Executable ordering test ([archive reference 150](#research-archive-150))

To use the vacuum lower bound directly, take \(g=(4.7400,6.7079,4.2651)\times10^{-10}\) from the effective kernel in the three bands and set \(g_*=6.7079\times10^{-10}\). Write \(G(s)=g_j/g_*\) in band \(j\) and zero elsewhere. The corner observable is the positive weighted population \(W^2=\int G(s)|v(s)|^2d\mu(s)\). The vacuum projection commutes with the energy corner and its norm is one. Applying the quadratic energy charge to the weighted population gives
\[
p\ \ge\ \tfrac12 g_*(W^2-2\Lambda_C^2)-1.660\times10^{-21}.
\]
At \(C=35\) and the latest coherence bound, \(W>0.010561\) suffices for a strictly positive odd determinant. The 48- and 60-node finite vacuum-only reads give \(W=0.05304,\ 0.05784,\ 0.05632\). These values remain finite under the tested refinements, while the full projected fibre norms exceed the probability ceiling. Their physical errors remain to be bounded. Effective gain and tail ([archive reference 133](#research-archive-133)) · Vacuum-band diagnostics ([archive reference 149](#research-archive-149))

A cyclic subspace computes this one scalar without diagonalizing the full field. Let \(V_s\) be an isometry with \(V_s e_0=\Omega_s\) and let \(T_s\) be a self-adjoint contraction on its domain. Define the physical field-action defect \(D_s=y_sV_s-V_sT_s\). The exact and lifted Chebyshev vectors \(w_n=T_n(y_s)\Omega_s\) and \(\widehat w_n=V_sT_n(T_s)e_0\) satisfy
\[
E_n(s):=\|w_n-\widehat w_n\|
\le n\|D_se_0\|+2\sum_{j=1}^{n-1}(n-j)\|D_sT_j(T_s)e_0\|.
\]
This recurrence follows by subtracting the two Chebyshev recurrences and using the exact second-kind propagator bound. With tensor Chebyshev coefficients \(c_{mn}\) of \(e^{-i\lambda xy}\), the scalar error for a finite polynomial through degree \(N\) in each variable is bounded by
\[
\|F\|\sum_{n=0}^N\left(\sum_{m=0}^N(|c_{mn}|+|c_{nm}|)\right)E_n(s).
\]
The proof inserts one vector difference at a time and uses the unit bounds on both exact and lifted Chebyshev vectors. A tighter pointwise version weights the vector differences by \(|F|^{1/2}\), which vanishes outside the cold aperture. The exact coefficient square sum is at most four by Parseval on the two cosine angles, so the bound need not use the exponential ellipse majorant on the retained coefficients.

At \(N=220\), the two-axis tail is bounded by \(32e^{(15/16)\lambda}2^{-221}\) on both pairs of contractions. The physical tail costs its \(L^2\) norm times \(\|f\|_2=1\). The finite-fibre tail costs at most its uniform bound times \(\|f\|_\infty\sqrt{\mu(B)}\), using \(\|f\|_\infty<45\) from the Gaussian length norm, Bessel time cutoff and enclosure of the normalizer. The sum is less than \(5.030\times10^{-15}\) on these hot bands. Thus the finite scalar read can be certified by weighting the physical \(D_s\) residuals as above and subtracting them from the measured \(W\). The cyclic solver agrees with direct eigendecomposition on the same small projected field to \(3.329\times10^{-19}\) in the vacuum amplitude. Its reported residual against the finite field does not charge omitted primary, occupation or spectral actions. Vacuum-only cyclic solver ([archive reference 143](#research-archive-143)) · Gaussian preparation enclosure ([archive reference 141](#research-archive-141)) · [Matrix exponential defect method](https://arxiv.org/abs/1809.03369)

The finite cyclic contraction scales to higher degree by applying each Wilson block once to its angular source and target banks. The block action agrees with the dense matrix on a normalized control to \(1.039\times10^{-17}\), and the vacuum amplitude agrees to \(2.977\times10^{-19}\) on the matched small frame. At primary degree twelve and support cap four, shifting from 96 to 144 energy nodes moves \(W\) from \(0.05130\) to \(0.05201\). At 144 nodes, raising the support cap from four to six reduces \(W\) to \(0.03452\), and raising primary degree from twelve to twenty at cap four reduces it to \(0.02732\). The fixed-aperture vacuum-only return remains sensitive to the omitted primary and occupation actions. The cap-six replay uses Wilson block actions in place of a 4360 MiB dense field matrix. Cyclic holdouts ([archive reference 151](#research-archive-151)) · Matrix-free field application ([archive reference 143](#research-archive-143))

The first column of the physical field defect is accessible independently. On each original energy panel use the degree-\(k-1\) cardinal lift of the \(k\) Gauss values of
\[
a_s(t)=\frac{e^{-0.0375(s^2+t^2)}}{2M}\sqrt{G_1(s,t)\mu'(t)}.
\]
The lift of the Gauss-weighted sample vector is an isometry into flat \(L^2(dt)\), since Gauss quadrature exactly integrates the product of two such polynomials. For exact nodal field values this gives \(D_se_0=a_s-I_ka_s\), wholly in the first support sector. Analytic subpanel integration of the real square of this difference gives norm intervals with upper endpoints \(3.729,\ 3.155,\ 7.881\) times \(10^{-9}\) at \(s=3.625,3.775,3.925\) for the 144-node lift. These are pointwise residual certificates, with no omitted primary tail in this column. Including the exact analytic \(a_s\) as the first occupied cyclic vector would remove this particular residual. The remaining field columns and the hot-spectator integral require their own enclosures. Exact first-column residuals ([archive reference 152](#research-archive-152)) · Cardinal-lift verification ([archive reference 153](#research-archive-153))

The first two field columns can be anchored uniformly over the hot spectator interval. Use \(q_0=\Omega_s\) and \(q_1=y_sq_0/\beta_1(s)\) with \(\beta_1=\|y_sq_0\|>0.08261\), enclosed by a positive kernel integral. In the exact two-action column the vacuum component is \(\beta_1^2\Omega_s\). Take the next vector from the Gaussian Wilson polynomial for the support-two component. For the physical compression \(T_s=V_s^* y_sV_s\), this makes \(D_se_0=0\) and bounds \(D_se_1\) by the polynomial error divided by \(\beta_1\). Degree 44 gives \(9.009\times10^{-10}\) and degree 60 gives \(3.508\times10^{-12}\), uniformly over all three hot bands. This charges the complete primary complement of that column. The seed multiplier also obeys \(\|f\|_\infty<0.803245\). Using \(\cosh t\ge1+t^2/2\) in \(K_0(a)=\int_0^\infty e^{-a\cosh t}dt\) bounds the absolute length transform by a positive Gaussian integral with \(a=4e^{-\ell/2}\). Its finite cells and Gaussian tails give the stated bound after division by the enclosed normalization. Anchored field columns and seed supremum ([archive reference 154](#research-archive-154)) · Executable ([archive reference 155](#research-archive-155))

For the nonvacuum projection, the one-axis Bessel coefficients can be assembled in the same cyclic basis. Given \(v_n=F b_n(y_s)\Omega_s\), use the backward recurrence \(z_n=v_n+2y_sz_{n+1}-z_{n+2}\) for \(1\le n\le N\), with zero terminal values. Its output is \(v_0+y_sz_1-z_2\). If approximate recurrence vectors have physical defects \(r_n\), substitute \(v_n+r_n\) into the exact recurrence to see that the output error from these defects is \(\sum_n T_n(y_s)r_n\). Each coefficient propagates with norm at most one. An enclosure also needs the physical errors in the source bank \(v_n\), the polynomial tail and the spectator quadrature. [Clenshaw summation](https://www.ams.org/journals/mcom/1955-09-051/S0025-5718-1955-0071856-0/) · Vector opening solver ([archive reference 156](#research-archive-156))

The finite vector recurrence reproduces the dense Schur result on the matched small frame to \(2.246\times10^{-22}\) in fibre population. On the 96- and 144-node holdouts the weighted support-two populations alone are \(157.4,\ 354.1,\ 109.2\), above the exact all-sector ceiling of one. This locates the gross failure in the projected field read even at two support quanta. The corresponding vacuum projections are below one, with the degree-twenty read giving weighted amplitude \(0.02732\), above the current sufficient \(0.010561\). Remaining errors in the higher field actions can still erase that finite margin. Occupation-resolved holdouts ([archive reference 157](#research-archive-157))

The matched 144-node refinement gives \(W=0.0275841\) at primary degree twenty and support cap six, and \(W=0.0248954\) at degree twenty-four and cap four. In the larger-occupation test the degree-twenty amplitude stays near the earlier cap-four value. Both finite amplitudes exceed the current sufficient \(0.010561\). If the smaller value is validated as a trial in the physical fibre norm, an aggregate weighted amplitude error below \(0.01433\) would preserve the odd margin. This allowance includes the higher field-action and spectator quadrature errors. Joint refinement data ([archive reference 158](#research-archive-158))

#### Enclose the entire third hot-vacuum field action

Fix \(s\) in the three hot bands and let \(R=\sqrt{420}\). Use the degree-60 Gaussian polynomial \(P\) on \([0,36]\) for the two-support part \(v_2\) of \(y_s^2\Omega_s\). The uniform error of this surrogate \(\widehat v_2\) is below \(2.898\times10^{-13}\). Write its flat-measure incoming coefficient as \(e^{-bx^2/2}h_\alpha(s,x)\) in occupied primary \(\alpha\) of weight \(w\). After the square-root links are divided out, \(h_\alpha\) is a polynomial in \(x^2\) times \(\sqrt{G_w(s,x)\mu'(x)}\) and a prefactor independent of \(x\). This form extends analytically through \(x=R\). [Second-action normalization and Wilson links](#reduce-the-whole-support-two-action-to-a-gaussian-wilson-polynomial)

For the third creation, replace \(e^{-b x^2}\boldsymbol 1_{x\le R}\) by a Gaussian polynomial \(Q(x^2)\). On each incoming primary, the outgoing auxiliary vector is the Jacobi polynomial \(Q(J)p_\alpha(s,J)e_0\) with the same \(w\)-to-\(w+1\) gamma factor and the physical symmetrization, where \(p_\alpha\) is the divided source polynomial. Its degree in \(x^2\) is at most \(60-d_\alpha\), since the diagonal and squared link are respectively linear and quadratic in \(x^2\). The full support-three primary degree is therefore at most \(60+\deg Q\). Before symmetrization, Parseval gives the exact norm of the difference between the cutoff multiplier and the polynomial in these auxiliary channels, summed over the incoming copies. Writing \(g_R(x)=\frac1{4M^2}\int_0^R G_1(t,x)e^{-bt^2}\,d\mu(t)\), the squared physical creation error is at most
\[
3\int_0^\infty g_R(x)\left(\sum_\alpha |h_\alpha(s,x)|^2\right)
\left|\boldsymbol1_{x\le R} e^{-bx^2}-Q(x^2)\right|^2\,dx.
\]
The factor three bounds symmetrization of the three equal support particles. Auxiliary Wilson normalization and Bose projection ([archive reference 50](#research-archive-50))

On \(x\le R\), use \(g_R(x)\le k_*\) and strip the outgoing heat from the exact second column before adding the surrogate error. Parseval with \(G_1(t,x)\mu'(t)\le2t^3\coth(\pi t)\) then gives
\[
\|\boldsymbol1_{x\le R}e^{b x^2/2}v_2\|^2
\le \frac{e^{-b s^2}k_{**}}{2M^2}
\left(\frac{R^4}{2}+\frac1{60}\right).
\]
Including the degree-60 surrogate costs at most \(e^{bR^2/2}\|\widehat v_2-v_2\|\). The resulting unheated surrogate norm is below \(2.2000\) on the hot bands. This retains the physical Gaussian aperture in the compact region. [Positive vacuum gain constants](#weight-the-bessel-bank-by-the-gaussian-field-moments)

For \(x>R\), apply the first auxiliary Parseval sum to the analytic continuation of \(\widehat v_2\). The \(G_2\) factors cancel. The inequalities \(g(z)=\pi z/\sinh(\pi z)\le (1+2\pi|z|)e^{-\pi|z|}\), \(G_1(x,u)=g(x+u)g(x-u)\), and \(\mu'(u)G_1(s,u)\le 2(1+u)^3\) give
\[
g_R(x)\sum_\alpha|h_\alpha(s,x)|^2
\le
C x^5\int_0^\infty (1+u)^5 |P(u^2)|^2 e^{-2\pi\max(x,u)}\,du
\]
with
\[
C=\frac{e^{-b(3.55)^2}(1+2\pi)^4 R^2
\,e^{2\pi R-bR^2}(1+1/R)^4}{128\pi^4 M^6}.
\]
Here \(2\pi t-bt^2\) is increasing across the output cutoff \(t\le R\), giving the factor \(R^2e^{2\pi R-bR^2}/(4\pi^2)\) for the heated output measure. Splitting a fixed exponential between \(x\) and \(u\) loses too much of the decay. For \(u>36\), integrate the small variable first in the two cases \(u\ge x\) and \(x\ge u\). The remaining variable \(z=\max(x,u)\) keeps the full \(e^{-2\pi z}\), with a factor at most \(\big[(1+1/36)^6+(1+1/36)^5\big]z^{11}/6\) from the inner ranges. For \(z\) outside both polynomial windows, bound their unsigned Chebyshev envelopes by splitting an exponential of the **same** variable between the two polynomials. The one-polynomial supremum uses the stationary point of \(4n\operatorname{arcosh}(z/L)-a z\) on the relevant half-line. The reserved exponential-tail moment is then an exact finite sum of factorials. Polynomial exterior certificate ([archive reference 159](#research-archive-159))

The degree-561 Gaussian polynomial on \([0,330]\) gives third creation error below \(5.209\times10^{-16}\). The support-one return comes from applying the exact scalar annihilation integral to \(\widehat v_2\) and adding \(k(s)a_s\) from the vacuum block. On the full corner \(\|y_s\|\le1\), so the second-column approximation costs at most \(2.898\times10^{-13}\) in the entire third action. The combined error is below \(2.904\times10^{-13}\) uniformly over the hot \(s\) bands, with at most degree 621 in the support-three output. At \(s=3.775,t=1.7\), the degree-zero compiled auxiliary coefficient agrees with direct cutoff quadrature to \(4.969\times10^{-20}\). The separate annihilation integral is also enclosed at this fibre. Using primary degree 390 instead gives error below \(2.133\times10^{-12}\). Positive cells in the degree-zero output give \(\|\widehat v_2\|>0.00176075\) uniformly on the hot spectator bands. Include \(\widehat v_2/\|\widehat v_2\|\) as the second occupied cyclic column and include the analytic approximation to its image in the trial span. For \(T_s=V_s^*y_sV_s\), the norm of \(D_se_2\) is at most the third **creation** error divided by \(\|\widehat v_2\|\), since the annihilation of this surrogate is exact. This gives \(\|D_se_2\|<2.959\times10^{-13}\). These bounds cover the omitted primary and incoming-energy contributions for all of \(y_s^3\Omega_s\). Higher field powers and the final weighted population still need their own certificate. Third-action intervals ([archive reference 160](#research-archive-160)) · Exact scalar annihilation return ([archive reference 161](#research-archive-161))

#### Bound the vacuum return by a state-weighted trace residual

At fixed hot spectator \(s\), set \(y=y_s\), \(F=f(H_R)^*\), and \(\rho_0=|\Omega_s\rangle\langle\Omega_s|\). The vacuum scalar is
\[
v(s)=\operatorname{Tr}\!\left(F\,e^{-i\lambda L_yR_y}\rho_0\right).
\]
This follows by cyclicity of the usual trace on the fibre, using each \(y^n F y^n\) term of the exponential. It is valid for bounded \(F\) on the continuous fibre because the evolved rank-one operator stays trace class. The trace here is only on one fibre. The exterior JT trace measure \(d\mu(s)\) still enters \(W\).

For every trace-class \(R\) and \(t\in\mathbb R\) the physical contraction \(\|y\|\le1\) gives
\[
\big\|e^{-it L_yR_y}R\big\|_1
\le \sqrt{4+\sqrt 2\pi |t|}\,\|R\|_1 .
\]
To see this, separate the multiplier \(e^{-itxy}\) in the same Chebyshev–Bessel series as in the coherence transfer. For the positive weights \(w_n=1+n^2/\sigma^2\), factor \(R=U|R|^{1/2}|R|^{1/2}\), with \(U\) its polar partial isometry. Apply the Hilbert–Schmidt product inequality to each \(T_n(y)R b_{n,t}(y)\) term, followed by Cauchy–Schwarz over \(n\). The first factor is bounded using \(\sum_n w_n^{-1}|T_n(x)|^2\le 1+\pi\sigma/2\) by comparison with the integral. The second uses \(\sum_n w_n|b_{n,t}(x)|^2\le2+t^2/\sigma^2\) by Fourier Parseval. Take \(\sigma=|t|/\sqrt2\) when \(t\ne0\); at zero use the identity. The Bessel expansion converges absolutely by the same ellipse bound. [Bessel transfer estimates](#weight-the-bessel-bank-by-the-gaussian-field-moments)

Take an isometry \(V\) with \(Ve_0=\Omega_s\), set \(T=V^\ast yV\), \(D=yV-VT\), and \(G=D^\ast D\). Write \(\widehat\rho(t)=e^{-it L_TR_T}|e_0\rangle\langle e_0|\) and \(\widehat v(s)=\operatorname{Tr}\left(V^\ast F V\widehat\rho(\lambda)\right)\). Differentiating the embedded finite evolution gives the physical defect
\[
\begin{split}
R_s(t)&=yV\widehat\rho(t)V^\ast y - VT\widehat\rho(t)TV^\ast\\
&=D\widehat\rho(t)TV^\ast+VT\widehat\rho(t)D^\ast+D\widehat\rho(t)D^\ast .
\end{split}
\]
Variation of constants in trace norm and \(D^\ast V=0\) give the bound
\[
\begin{split}
|v(s)-\widehat v(s)|
&\le \|F\|\int_0^\lambda \sqrt{4+\sqrt2\pi(\lambda-t)}\,\mathcal E_s(t)\,dt,\\
\mathcal E_s(t)&=\|G^{1/2}\widehat\rho(t)T\|_1+\|T\widehat\rho(t)G^{1/2}\|_1
+\|G^{1/2}\widehat\rho(t)G^{1/2}\|_1 .
\end{split}
\]
The equality of the corresponding block norms follows from polar decomposition of \(D\) and the isometry \(V\). The matrix \(G=V^\ast y^2V-T^2\) consists of physical field-action Grams, so this proof can use the signed finite compression and its physical residual together. It avoids charging every retained Chebyshev vector at its largest column error. Integrate the right-hand side as an \(L^2(G_{\rm band}\,d\mu)\) error, where \(G_{\rm band}\) is the effective three-band mask previously denoted \(G(s)\). Subtract this error from \(\widehat W=\|\widehat v\|_{L^2(G_{\rm band}\,d\mu)}\). The smaller finite comparison, \(\widehat W\approx0.0248954\), would clear the physical odd block with total amplitude error below \(0.01433\). The error must include any discrepancy between the numerical \(\widehat v\) and the physical trial data \(T,V^\ast F V\) used in the inequality.

For an exact Lanczos prefix of dimension \(k\) beginning at \(\Omega_s\), the first \(k-1\) actions close in the prefix and \(G=\beta_k^2 |e_{k-1}\rangle\langle e_{k-1}|\). The three trace norms then use only the last row and column of \(\widehat\rho(t)\). The unknown next gain can be bounded by \(\beta_k\le1\) from \(\|y\|\le1\), so no separate enclosure of the next Lanczos vector enters. This exact-prefix route requires physical moments for the retained vectors and for \(V^\ast F V\). The 36-node control at \(s=3.775\) has a scalar residual estimate of \(1.333\times10^{-6}\) at depth 16 and \(2.954\times10^{-14}\) at depth 24 under its finite Lanczos assumptions. On the matched 144-node degree-24 cap-four and degree-20 cap-six fields, the hot node is \(s=3.76560749\). Their depth-32 residual estimates are each below \(2.112\times10^{-9}\) using the contraction majorant. At depth 48 the moduli of the scalar reads are about \(6.704\times10^{-7}\) and \(6.609\times10^{-7}\), while their complex phases differ. These controls test the cyclic depth at fixed finite fields. The continuum field-action Grams, the spectator integral and the time quadrature error still need enclosures. Finite prefix control ([archive reference 162](#research-archive-162)) · Executable ([archive reference 163](#research-archive-163))

#### Integrate the cyclic time defect by exact polynomial moments

Variation of constants also works for an exact frozen real symmetric trial matrix \(T\) and any isometry \(V\) with \(Ve_0=\Omega_s\). Define \(D=y_sV-VT\), allowing \(V^\dagger D\ne0\). The three-term defect identity follows by expansion, so both compression and lift errors enter through the physical column defects \(d_i=\|De_i\|\).

Put \(L=109\), \(w(t)=(4+\sqrt2\pi(L-t))^{1/2}\), and use three nonnegative time weights:
\[
a_i=\int_0^L w(t)\|e_i^{\mathsf T}\widehat\rho(t)T\|_2\,dt,\qquad
b_i=\int_0^L w(t)\|e_i^{\mathsf T}\widehat\rho(t)\|_2\,dt,\qquad
c_i=\int_0^L w(t)|\widehat\rho(t)_{ii}|\,dt .
\]
They give
\[
|v(s)-\widehat v(s)|
 \le \|F\|\left(2\sum_i a_i d_i+
       \left(\sum_i d_i^2\right)^{1/2}\sum_i b_i d_i\right),
\qquad
\widehat v(s)=\operatorname{Tr}(V^\dagger F V\widehat\rho(\lambda)).
\]
The left and right cross terms have the same row weights since \(T^{\mathsf T}=T\) and \(\widehat\rho^{\mathsf T}=\widehat\rho\). Splitting \(D\widehat\rho T\) by the columns of \(D\) bounds its trace norm by \(\sum_i d_i\|e_i^{\mathsf T}\widehat\rho T\|_2\). The corner uses \(\|D\widehat\rho D^\dagger\|_1\le\|D\widehat\rho\|_2\|D\|_2\), with the Schatten 2 norm in this inequality. A single residual column \(i\) gives a corner cost of \(c_i d_i^2\). Since \(0<\lambda<L\), the interval and Schur weight with cap \(L\) bound the physical time integral from above.

For \(u_j=T^j e_0\) and \(x=t/L\), use
\[
P_N(x)=\sum_{j=0}^N\frac{(-iL)^j}{j!}x^j u_j u_j^{\mathsf T}.
\]
The generator \(L_TR_T\) is self-adjoint on Hilbert–Schmidt operators. The unitary Taylor remainder therefore bounds \(\|\widehat\rho(t)-P_N(t/L)\|_2\) by \((L\|T\|^2)^{N+1}/(N+1)!\) uniformly. Apply Cauchy–Schwarz in \(t\) to each weighted row integral of the polynomial. All cross terms use the exact moment
\[
\int_0^L w(t)^2(t/L)^k\,dt
 =L\left(\frac4{k+1}+\frac{\sqrt2\pi L}{(k+1)(k+2)}\right).
\]
Compute these finite Gram sums with ball arithmetic before taking the positive square root, and add the uniform Hilbert–Schmidt tail to each row. This supplies the time enclosures without an eigensolver or time quadrature.

On the 144-node degree-24 cap-four tape at \(s=3.76560749436164\), the exact decimal tridiagonal has norm below \(0.488279\) by its maximum absolute row sum. Degree 192 gives a Hilbert–Schmidt tail below \(1.634\times10^{-86}\). The first three linear weights are below \(195.232,\ 180.682,\ 77.841\), and the last at depth 32 is below \(3.917\times10^{-8}\). For a single residual in the last row with the tape's next gain bounded by \(0.145844\), these weights and \(\|F\|<0.803245\) give a scalar charge below \(9.18\times10^{-9}\). This comparison is conditional on the other rows closing in the physical fibre. Frozen tape and interval weights ([archive reference 164](#research-archive-164)) · Time-moment executable ([archive reference 165](#research-archive-165)) · [Variation-of-constants method](https://arxiv.org/abs/1809.03369)

#### Charge observable leakage by its off-diagonal block

For a physical finite-rank projection \(P\) containing \(\Omega_s\), put \(Q=I-P\), \(Y_d=Py_sP+Qy_sQ\), and \(E=y_s-Y_d\). Let \(\rho_d(t)=e^{-it L_{Y_d}R_{Y_d}}\rho_0\), which stays in the \(P,P\) block. The exact generator defect applied to it splits as
\[
r_1(t)=E\rho_d(t)Y_d+Y_d\rho_d(t)E,\qquad
r_2(t)=E\rho_d(t)E .
\]
The first term has only off-diagonal blocks and the second lies in the \(Q,Q\) block. Write \(F_{\mathrm{off}}=PFQ+QFP\) and \(c(u)=(4+\sqrt2\pi u)^{1/2}\). For the exact physical compression, Duhamel's formula yields
\[
\begin{aligned}
|v-\operatorname{Tr}(F\rho_d(\lambda))|
\le{}&
 \|F_{\mathrm{off}}\|_2\int_0^\lambda\|r_1(t)\|_2\,dt\\
&+\|F\|\int_0^\lambda c(\lambda-t)\|r_2(t)\|_1\,dt\\
&+2\|F\|\|E\|\int_0^\lambda
 (\lambda-t)\bigl(4+\tfrac{\pi}{\sqrt2}(\lambda-t)\bigr)
 \|r_1(t)\|_1\,dt.
\end{aligned}
\]
Indeed propagation of \(r_1\) by \(Y_d\) preserves its off-diagonal blocks and is unitary in Hilbert–Schmidt norm. Pairing it with \(F\) then sees only \(F_{\mathrm{off}}\). For the difference between exact and block-diagonal propagation, a second Duhamel step costs \(\|L_{y_s}R_{y_s}-L_{Y_d}R_{Y_d}\|_{1\to1}\le2\|E\|\). The trace-norm propagator weights obey \(c(u-t)c(t)\le4+\pi u/\sqrt2\), so their convolution gives the third term. The quadratic generator contribution uses the direct bound with \(c(\lambda-t)\). Thus the term linear in the off-block field defect uses the measured cold-observable cross block. The two terms with the full observable norm contain at least two field crossings. [Prior trace multiplier estimate](#bound-the-vacuum-return-by-a-state-weighted-trace-residual)

If the trial uses a frozen \(T\) in place of the exact \(V^\dagger y_sV\), their finite evolutions can be compared inside the \(P,P\) block. The added scalar charge is at most
\[
2\lambda\,\|PFP\|_2\,\|T-V^\dagger y_sV\|.
\]
Here both compressed fields are contractions, the two finite propagators are unitary in Hilbert–Schmidt norm, and the initial rank-one operator has that norm one. This treats a fitted within-block link discrepancy using the compressed observable size. The all-row defect and the cross-block estimates can be applied independently.

#### Obtain a tridiagonal compression with a rank-two field correction

Let \(q_1=y_s\Omega_s/\beta_1\), \(v_2=P_{N=2}y_s^2\Omega_s\), and \(e=P_{>h}v_2/\beta_1\). Positive cells of the first-action integral on the active labels \([2.8,11]\) give \(\beta_1>0.15148484,\ 0.13931773,\ 0.12769669\) on the three consecutive hot bands. Divide the degree-60 second-action error \(2.898\times10^{-13}\) by these first-link bounds. This gives \(\|e\|<2.26945\times10^{-12}\) for \(h=60\) uniformly in the three bands. The tail \(e\) has support two and is orthogonal to \(q_1\). Remove only the self-adjoint rank-two coupling
\[
E=|e\rangle\langle q_1|+|q_1\rangle\langle e|,\qquad \widetilde y_s=y_s-E .
\]
Its operator and Hilbert–Schmidt norms are \(\|e\|\) and \(\sqrt2\|e\|\). The first two new field actions are exact:
\[
\widetilde y_s\Omega_s=\beta_1q_1,\qquad
\widetilde y_s q_1=\beta_1\Omega_s+\frac{\|P_{\le h}v_2\|}{\beta_1}q_2,\qquad
q_2=\frac{P_{\le h}v_2}{\|P_{\le h}v_2\|}.
\]
Continuing the physical Lanczos construction for \(\widetilde y_s\) therefore gives an exactly tridiagonal compression. Only its final column couples to the exterior of the cyclic subspace. This replaces intermediate full-field defect matrices by the physical scalar links and the compressed cold observable. The final coupling can always be bounded by \(1+\|e\|\). Its time weight and the actual cyclic links still enter the witness.

Write \(\widetilde\rho(t)=e^{-itL_{\widetilde y_s}R_{\widetilde y_s}}\rho_0\). Its Hilbert–Schmidt norm stays one. The two generator differences are \(E\widetilde\rho(t)y_s\) and \(\widetilde y_s\widetilde\rho(t)E\). The Schatten product inequality bounds their combined trace norm by \(\sqrt2\|e\|(2+\|e\|)\) since \(\|y_s\|\le1\). Propagate the difference with the exact physical Schur map, which has trace-norm bound \(c(u)\). This proves
\[
|v(s)-\widetilde v(s)|
\le \|F\|\sqrt2\|e\|(2+\|e\|)
 \int_0^\lambda c(u)\,du < 8.342\times10^{-9}.
\]
The formula uses the Hilbert–Schmidt norm of the finite-rank correction before propagating the trace error. It also applies at the fixed degree-24 spectator with the individually certified tail, giving a local error below \(2.888\times10^{-8}\).

The hot trace weight satisfies \(\int G(s)\,d\mu(s)<1.767764\times10^9\), by integrating \(s\sinh(2\pi s)/\pi^2\) on the three bands. The resulting \(L^2(G\,d\mu)\) vacuum amplitude charge is below \(0.000350705\). Thus a certified \(\widetilde W>0.010911705\) for the rank-corrected field suffices for the original physical odd determinant. The thresholds still require the actual cyclic links, cold observable, final tail and spectator integral. Uniform second-action bound ([archive reference 154](#research-archive-154)) · Rank-two correction charges ([archive reference 166](#research-archive-166))

#### Anchor the first two physical columns on the frozen hot fibre

At the same exact decimal spectator, integrate the positive first-action kernel to enclose \(\beta_1=\|y_s\Omega_s\|\). For \(\beta_2\), integrate the squared norm of the degree-60 Wilson surrogate for \(v_2=P_{N=2}y_s^2\Omega_s\), whose discrepancy from \(v_2\) has norm below \(2.898\times10^{-13}\). In the full norm and the part above degree 24 the squared Wilson links cancel their square roots. The resulting factors are polynomials in the outgoing label squared times \(G_2(s,t)\mu'(t)e^{-b(s^2+t^2)}\). The ratio \(G_2/G_1=[1+(s+t)^2][1+(s-t)^2]/6\) reduces the complex Gauss envelope to the first-action density bound. The physical links enclose
\[
\beta_1\in[0.16554869255384408,\,0.16554869255384413],\qquad
\beta_2=\|v_2\|/\beta_1\in[0.07546976125661937,\,0.07546976126012050].
\]
Their absolute differences from the frozen links are below \(3.720\times10^{-16}\) and \(1.287\times10^{-11}\). The norm of the omitted degree-\(>24\) part of \(v_2/\beta_1\) lies in \([4.353,7.855]\times10^{-12}\).

Choose \(q_0=\Omega_s\), \(q_1=y_s\Omega_s/\beta_1\), and \(q_2=P_{\le24}v_2/\|P_{\le24}v_2\|\). These three vectors are orthogonal by occupation. Write \(e_{24}=\|P_{>24}v_2\|/\beta_1\) and use \(\widehat\beta_j\) for the frozen links. The first two column defects satisfy
\[
d_0=|\beta_1-\widehat\beta_1|,\qquad
d_1^2=d_0^2+\left|\sqrt{\beta_2^2-e_{24}^2}-\widehat\beta_2\right|^2+e_{24}^2 .
\]
Thus \(d_1<1.5070\times10^{-11}\), and the first two columns cost less than \(4.375\times10^{-9}\) together in the linear time-defect term at this spectator. The rest of the isometry, the compressed observable, the quadratic term and the dependence on \(s\) remain to be enclosed. Link and primary-tail intervals ([archive reference 167](#research-archive-167)) · Executable ([archive reference 168](#research-archive-168))

In a native holdout the first 32 cyclic vectors were held in the degree-24 cap-four frame while the field was applied to degree 30 and cap five at the same 144 nodes. The finite row-one primary leakage is \(1.984\times10^{-8}\), compared with the physical upper bound of \(7.855\times10^{-12}\) for the exact first occupied anchor on the same fibre. The native row-four action reveals \(0.01904\) in support five. At row six it reveals \(0.03736\) in support five and \(0.002270\) in the added primary degrees. These finite action measurements guide the error audit. The single last-row time charge does not bound the intermediate defects. Same-grid held-out actions ([archive reference 169](#research-archive-169))

The exact cold observable on these three anchors can also be read directly at \(s=3.76560749436164\). The hot vacuum lies outside the cold spectral aperture and \(F\) preserves support number. Hence the compression is diagonal, with \(F_{00}=0\) and \(F_{11},F_{22}\) given by the two normalized cold energy density integrals of \(\overline f\). For the second vector integrate the degree-24 Wilson head and then charge its physical wave error locally. With the analytic surrogate \(u\) and \(\varepsilon=\|u-P_{\le24}v_2\|\), the numerator error is at most \(\|F\|\varepsilon(2\|P_{\rm cold}u\|+\varepsilon)\). The exact Gaussian multiplier and the prepared multiplier differ by less than \(9.269\times10^{-16}\) uniformly. The normalization error enters separately through the physical link intervals.

This gives \(F_{11}\simeq(-1.073088-0.1453713 i)\times10^{-8}\) and \(F_{22}\simeq(-3.342259-0.4802854 i)\times10^{-8}\). For the first-three-vector projection, the measured compression satisfies \(\|PFP\|_2<3.5461\times10^{-8}\). Integrating \(|f|^2\) against the same two cold densities bounds either single cross block by \(4.3775\times10^{-5}\) in Hilbert–Schmidt norm. Normality of the multiplication operator gives equal cross-block norms. These quantities enter the observable-weighted defect bound above. They also bound the entire contribution of \(PFP\) by \(3.5461\times10^{-8}\) even under exact evolution of the rank-one vacuum operator on the fibre. Across the full bands, divide the squared first-word vacuum norms by the corresponding bandwise lower bounds on \(\beta_1^4\). Their weighted sum gives \(\|F_{11}\|_{L^2(G\,d\mu)}<0.000562054\), also an upper bound on its contribution since \(|\rho_{11}|\le1\). The rest of the observable, including cross terms with later vectors, is needed for a sign certificate. Cold observable intervals ([archive reference 170](#research-archive-170)) · Signed integral ([archive reference 171](#research-archive-171))

#### Enclose the cold observable on the fourth occupied anchor

Keep \(s=3.76560749436164\) and put \(a_s=y_s\Omega_s\), \(\gamma=\|P_{\le24}v_2\|\), and \(z_1=P_{N=1}(I-|q_1\rangle\langle q_1|)y_sP_{\le24}v_2\). The one-support part of \(q_3\) is \(z_1/(\gamma\beta_3)\). The scalar return below gives the analytic surrogate \(\widehat z_1(t)=a_s(t)(r_s(t)-m_s)\), where \(m_s=\langle a_s,r_sa_s\rangle/\beta_1^2\). Projection and the physical field are contractions, so \(\|z_1-\widehat z_1\|<2.898\times10^{-13}\). The signed integrals for the two numerators are
\[
\langle a_s,F\widehat z_1\rangle=\int_0^c |a_s(t)|^2(r_s(t)-m_s)\,\overline{f(t)}\,dt,\qquad
\langle \widehat z_1,F\widehat z_1\rangle=\int_0^c |a_s(t)|^2(r_s(t)-m_s)^2\,\overline{f(t)}\,dt,
\qquad c=\sqrt{6.96} .
\]
The prepared cold multiplier includes the phase \(e^{+i7.4t^2/12}\) from conjugation. The wave error in the first numerator is at most \(\|F^*a_s\|\|z_1-\widehat z_1\|\). In the second numerator it is at most \(\|F\|\|z_1-\widehat z_1\|(2\|P_{[0,c]}\widehat z_1\|+\|z_1-\widehat z_1\|)\). The Gaussian seed approximation is charged after cold projection in both cases. Divide by \(\beta_1\gamma\beta_3\) and \((\gamma\beta_3)^2\), respectively. The first calculation gives \(\Re F_{13}\in[-1.832,-1.741]\times10^{-7}\) and \(\Im F_{13}\in[-2.609,-2.480]\times10^{-8}\). The second gives \(\Re F_{33}^{(1)}\in[-3.223,-2.909]\times10^{-6}\) and \(\Im F_{33}^{(1)}\in[-4.592,-4.146]\times10^{-7}\). Within the first four vectors, the only possibly nonzero off-diagonal entries are \(F_{13}=F_{31}\), since the one-support waves can be chosen real in the same gauge. Signed one-support integrals ([archive reference 172](#research-archive-172)) · Executable ([archive reference 173](#research-archive-173))

For the three-support part of \(F_{33}\), apply the positive Parseval formula below with output aperture \([0,c]\). The full unsymmetrized cold mass lies in \([4.000142040920677,4.000142040920792]\times10^{-11}\). Its low-degree head captures \(3.941252686613761\times10^{-11}\) to the shown precision. The degree-zero physical creation integral against \(\overline f\) gives \((-6.0088372-0.8477844i)\times10^{-14}\) to the shown precision. The degree-one physical primary space is zero. Since the energy multiplier preserves the primary decomposition, the omitted quadratic contribution is bounded by \(3\|F\|(U_{\rm cold}-U_{\le1,\rm cold})\), with the unsymmetrized difference below \(5.889\times10^{-13}\). Add the physical wave and multiplier errors, add the one-support numerator, and divide by \((\gamma\beta_3)^2\). This encloses the complete \(F_{33}\) in \(\Re F_{33}\in[-3.874,-2.369]\times10^{-6}\) and \(\Im F_{33}\in[-1.088,0.162]\times10^{-6}\). These are the entries of the physical four-vector compression at a single spectator. The full witness uses later entries and an integral over the hot bands. Cold Parseval mass ([archive reference 174](#research-archive-174)) · Full cold \(F_{33}\) enclosure ([archive reference 175](#research-archive-175)) · Executable ([archive reference 176](#research-archive-176))

The signed cold head through degree four lowers the auxiliary complement below \(5.001\times10^{-16}\). With the sharper third-link enclosure, the full entry has \(\Re F_{33}\in[-3.08256,-3.07120]\times10^{-6}\) and \(\Im F_{33}\in[-4.39681,-4.37135]\times10^{-7}\). The three-support tail, action approximation and cold seed error all enter these intervals. Degree-four signed cold enclosure ([archive reference 177](#research-archive-177))

#### Propagate the exact four-vector compression at the fixed hot label

Let \(T\) be the tridiagonal physical compression of the rank-corrected field on \(q_0,\ldots,q_3\) and put \(u_n=T^ne_0\). Its finite trace is
\[
v_4(s)=\sum_{n=0}^\infty \frac{(-i\lambda)^n}{n!}\left(F_{11}u_{n,1}^2+F_{22}u_{n,2}^2+2F_{13}u_{n,1}u_{n,3}+F_{33}u_{n,3}^2\right).
\]
Evaluate the four signed time coefficients separately before multiplying by the observable intervals. For a midpoint compression \(T_*\) on a link subinterval, set \(B\ge\max(\|T\|,\|T_*\|)\) and \(\delta\ge\|T-T_*\|\) by row sums. The generator difference has Hilbert–Schmidt operator norm at most \(2B\delta\), by adding and subtracting \(L_TR_{T_*}\). Unitarity gives a scalar error at most \(2\lambda B\delta\|PFP\|_2\). The remaining degree-80 Taylor tail is at most \(\|PFP\|_2(\lambda B^2)^{81}/81!\). Using 64 subintervals for \(\beta_3\) and the degree-four input enclosures, the exact four-vector trace has **\(|v_4(3.76560749436164)|\in[3.6810,3.7115]\times10^{-7}\)**. The compression discards paths through \(q_4\) and later vectors. A bound on their signed effect and the hot-band integral are required for the physical witness. Interval trace and input calibration ([archive reference 178](#research-archive-178)) · Degree-one control ([archive reference 179](#research-archive-179)) · Executable ([archive reference 180](#research-archive-180))

Updating only the third normalization to the degree-twelve enclosure below yields \(\Re v_4\in[4.4793,4.4852]\times10^{-8}\), \(\Im v_4\in[-3.6765,-3.6759]\times10^{-7}\), and \(|v_4|\in[3.7031,3.7038]\times10^{-7}\). The cold observable still uses the already bounded degree-four approximation and its full cold tail. Renormalized four-vector trace ([archive reference 181](#research-archive-181))

The next boundary link has an occupation-resolved formula. Put \(z=\gamma\beta_3q_3=z_1+z_3\), with \(z_j=P_{N=j}z\), and write \(C_j=P_{N=j+1}y_sP_{N=j}\). The rank-two correction vanishes on \(q_3\). The vacuum component of \(y_sq_3\) vanishes because \(q_3\perp q_1\). Thus
\[
(\gamma\beta_3)^2\beta_4^2=\|C_3z_3\|^2+\big\|(I-|q_2\rangle\langle q_2|)(C_1z_1+C_2^*z_3)\big\|^2.
\]
Only the second term needs interference between the two occupation paths. The same signed two-support sum gives the next off-diagonal observable by
\[
\beta_4 F_{24}=\frac{\langle q_2,F(C_1z_1+C_2^*z_3)\rangle}{\gamma\beta_3}-\beta_3F_{22}.
\]
The norm of the uncompiled tail in \(z_3\) bounds its error after one more field application by contractivity. These formulas specify the next two quantities for the boundary and observable certificates.

The all-band degree-zero norm bound \(1.017679269353517\times10^{-5}\) for four successive creations applies to \(C_3z_3\), since the degree-24 projection of \(v_2\) leaves its degree-zero component intact. At this spectator the enclosed \(\gamma\beta_3\) therefore gives \(\beta_4>0.0065651\). Four-creation norm lower bound ([archive reference 182](#research-archive-182)) · Third-link normalization ([archive reference 183](#research-archive-183))

To assemble the four-support norm, keep the coherent three-support angular coordinates \(z_{d,a}=P_{3+d}(p_a\,\phi_{d-a})\), where \(\phi_j\) denotes insertion of the oscillator mode \(j\). For a four-support output degree \(b\), use the projected vectors \(P_{4+b}(z_{d,a}\phi_{b-d})\) and their Gram in the original source coordinates. The Wilson block and its angular scalar at the fourth insertion depend on \(d,b\), so they act on all copies of a fixed incoming degree with the same energy kernel. The common degree phase is \((-i)^b\). This construction retains the interference among different incoming copies without choosing a new orthonormal basis. The degree-zero Gram is \([24]\), the degree-one Gram vanishes, and the eight degree-four sources span a rank-two Gram. Its first row includes both \(-12/7\) and \(144/35\). The integer-kernel Gram equals the explicit projector for every tested degree from zero through twelve. The fourth-action energy coefficients and the signed two-support term still need integration. Exact four-support Gram data ([archive reference 184](#research-archive-184)) · Executable ([archive reference 185](#research-archive-185))

#### Iterate the common heated kernel directly in the physical aperture

Use heat \(b=0.075\) and the exact cutoff \(R=\sqrt{420}\). In occupation \(n\) and primary degree \(d\), factor a flat-energy amplitude as
\[
(2M)^{n-2} e^{-b(s^2+t^2)/2}\sqrt{\mu'(t)/G_{n+d}(s,t)}\, f_{n,d}(t).
\]
The wave \(f_{n,d}\) takes values in the angular primary space with the common phase \((-i)^d\) suppressed. The first wave is \(f_{1,0}(t)=G_1(s,t)\). One creation from weight \(w=n+d\) to weight \(v=w+j+1\) acts by
\[
f_{n+1,d+j}(t)\mathrel{+}=
\frac{\sqrt{\omega(w,j)}}{\kappa_{w,j}} P_v\,\mathrm{ins}_j
 \int_0^R\frac{G_1(t,x)e^{-b x^2}}{4M^2}\,H_j^{(w)}(s,t;x^2) f_{n,d}(x)\,d\mu(x).
\]
Here \(H_j=L_jP_j^{\mathrm{Wilson}}\), and \(L_j^2G_{w+1}=\kappa_{w,j}^2G_v\). The incoming \(G_w^{1/2}\) in the Wilson block cancels the inverse root in the wave. Combining the remaining \(G_{w+1}^{-1/2}\) with \(1/L_j\) gives \(1/(\kappa_{w,j}\sqrt{G_v})\). Expand \(H_j\) as a polynomial in \(x^2\) with coefficients at the outgoing \(t\). Then every required moment uses the same scalar kernel matrix. Form each outgoing squared norm with its exact coherent angular Gram. The kernel iterates entirely within the physical aperture and uses the full Gaussian at each intermediate energy. [Wilson orthogonality](https://dlmf.nist.gov/18.25) · Coherent creation integration ([archive reference 186](#research-archive-186))

For the quadrature use \(\xi(t)=(1+t)^2e^{-2\pi t}\) at real \(t\ge0\). From \(|G_1(t,z)|\le G_1(t,\Re z)\sec^2(\pi|\Im z|)\) and \(G_1(t,x)\le (1+2\pi)^2(1+t)^2(1+x)^2 e^{-2\pi\max(t,x)}\), the holomorphic waves have bounds \(A\xi(|\Re z|)\sec^2(\pi|\Im z|)\). Propagate \(A\) at each creation using the finite Wilson-polynomial suprema and the Gaussian moment \(\int_0^\infty x(1+x)^4e^{-b x^2}\,dx\). Scale the kernel entries by \(\xi(x)/\xi(t)\) and bound the Gauss errors on the scaled waves. In the final squared norm the exponential factors from \(\mu'\), the reciprocal gamma kernel and the two wave envelopes combine to \(\exp(2\pi(s-|\Re z|)_+)\). This keeps the norm quadrature useful on the entire active energy interval. For the squared analytic norm use the bilinear extension of the real gauge and its Gram, with no complex conjugation on the ellipse. [Gauss quadrature](https://dlmf.nist.gov/3.5.v) · Degree-zero interval calculation ([archive reference 187](#research-archive-187))

The exact degree-zero four-support path has squared norm in \([1.975605946334285,1.975605946334286]\times10^{-9}\) at \(s=3.76560749436164\). A second implementation of the common kernel reproduces the degree-zero masses through occupation four. The fifth degree-zero path has norm above \(2.8280105\times10^{-6}\) before cyclic normalization. Exact degree-zero masses ([archive reference 188](#research-archive-188)) · Independent recurrence control ([archive reference 189](#research-archive-189))

The coherent calculation through degree four encloses \(\|P_{\le4}C_3z_3\|^2\) in \([2.903705416065011,2.903705416174094]\times10^{-9}\). Since creation only increases primary degree, none of the omitted input degrees feeds this projection. Using the degree-twelve normalization gives **\(\beta_4>0.0348086\)** at the same spectator. The exact three-support squared mass through degree four lies in \([6.606106606899031,6.606106606899034]\times10^{-7}\), in agreement with the Wilson-polynomial surrogate within its wave error. The two-support mass through degree four is \(0.000156092152385669\) to the shown precision. Relative to the exact degree-24 anchor, this leaves a two-support norm below \(7.677\times10^{-5}\) beyond degree four. Coherent degree-four masses ([archive reference 190](#research-archive-190)) · Third-link normalization ([archive reference 191](#research-archive-191))

The corresponding annihilation formula uses the same Wilson moment with the adjoint angular map and reversed gamma ratio. In the same wave convention,
\[
f_{n,d}(t)\mathrel{+}=
\frac{\sqrt{\omega(w,j)}}{\kappa_{w,j}}\,G_w(s,t)\,\mathrm{ins}_j^*P_v
\int_0^R G_1(t,x)e^{-b x^2}H_j^{(w)}(s,x;t^2)
\frac{f_{n+1,d+j}(x)}{G_v(s,x)}\,d\mu(x).
\]
The appearance of the unscaled integration weight follows from changing the prefactor from \((2M)^{n-1}\) to \((2M)^{n-2}\) at annihilation. For the return from three to two supports the angular map contracts the existing three-support Gram against the normalized two-support primary. At the cold label \(t=1.9\), the retained degree-zero three-support wave gives a flat two-support coefficient in \([2.524417021997904,2.524417022007675]\times10^{-6}\). Independent 192- and 384-node reads agree with that interval. The full odd witness needs the continuum two-support return and the creation from the one-support wave, summed before projection onto \(q_2^\perp\) or the signed cold pairing. Selected annihilation control ([archive reference 192](#research-archive-192)) · [Fourth-link and observable formulas](#propagate-the-exact-four-vector-compression-at-the-fixed-hot-label)

#### Add both two-support paths before reading the fourth link and cold pairing

Let \(u=P_{\le24}v_2=\gamma q_2\), \(u_h=P_{\le h}u\), \(z_{1,h}=(I-|q_1\rangle\langle q_1|)C_1^*u_h\), and \(z_{3,h}=P_{\le h}C_2u\). Creation only increases degree, so the last wave is also \(P_{\le h}C_2 u_h\). The scalar removed from the multiple of \(y_s\Omega_s\) in the one-support return is \(\|u_h\|^2/\beta_1^2\), by adjunction. Neither support path changes the vacuum, once this component is removed. Form
\[
r_h=P_{\le h}(C_1z_{1,h}+C_2^*z_{3,h})-\beta_3^2 u_h,\qquad
r_2=C_1 z_1+C_2^*z_3-\beta_3^2u.
\]
The last terms subtract the component along the exact \(q_2\), using \(\langle q_2,y_s z\rangle=\gamma\beta_3^2\). The signed cold numerator at cutoff \(h\) is \(\langle u_h,F r_h\rangle\). The complete normalization is \(\langle u,F r_2\rangle=\gamma^2\beta_3\beta_4F_{24}\). The same \(r_2\) supplies the two-support term of \((\gamma\beta_3\beta_4)^2\).

In the code the reversed Wilson polynomial \(H_j^{(w)}(s,x;t^2)\) is expanded in \(x^2\). For each incoming weight \(v=w+j+1\), apply the heated kernel to its moment columns after division by \(G_v(s,x)\). Then multiply by \(G_w(s,t)\), the angular adjoint, and the unscaled factor \(4M^2\). This uses the same kernel matrix as creation. On each complex ellipse with height \(\eta<1/2\), the gamma reciprocal costs the factor \(\prod_{l<v}(2l)(2l+1)/(l^2-\eta^2)^2\). In a raw adjoint integral, the remaining exponential after applying the Gaussian, the \(\mu'\) density and the wave envelope is at most \(e^{2\pi s}\). Divide the raw quadrature error by the outgoing \(\xi(t)\) before using the scaled kernel, then multiply it by \(G_w(s,t)\) with the numerical moment. This keeps the nonunitary coordinate scaling inside the error ledger. Fourth-action enclosure ([archive reference 193](#research-archive-193))

Write \(k(t)=e^{-b t^2}\int_0^R G_1(t,x)e^{-b x^2}d\mu(x)/(4M^2)\) and \(k_*=[1/(4b^2)+1/240]/M^2\), so \(k(t)\le k_*\). The auxiliary first-creation Parseval norm is \(U_1=\int k(t)|z_{1,h}(t)|^2dt\). Its even-degree head appears with squared Bose factor two in the physical norm. Its odd auxiliary head is measured before projection and subtracted from \(U_1\). Hence the omitted first creation is bounded in norm by
\[
L_h=\sqrt{2(U_1-U_{1,\mathrm{odd}\le h})-\|P_{\le h}C_1z_{1,h}\|^2}.
\]
The annihilation of \(z_{3,h}\) has no high target degrees. If \(\delta_2=\|u-u_h\|\) and \(\delta_3=\|z_3-z_{3,h}\|\), the two-support head error is at most \(e_h=2k_*\delta_2+\sqrt{3k_*}\delta_3\). In the full norm also charge \(\beta_3^2\delta_2\) for the omitted orthogonalization. In occupation four, Bose symmetrization bounds \(\|C_3z_3\|\) by \(2\sqrt{\int k(t)\|z_{3,h}(t)\|^2dt}+2\sqrt{k_*}\delta_3\). Use the exact four-support mass through degree four for the other endpoint. This encloses the full link without discarding the high-degree return. Physical four-support lower mass ([archive reference 190](#research-archive-190))

For the signed numerator, only the error inside the cold aperture couples to \(F^*u_h\). Replacing the outgoing integral up to \(R\) by the integral up to \(c=\sqrt{6.96}\) gives \(\|P_{[0,c]}C_1\|^2\le 2k_c\), with
\[
k_c=\frac{[1-(1+bc^2)e^{-bc^2}]/(4b^2)+1/240}{M^2}.
\]
Thus the low-degree numerator error uses \(\|F^*u\|[2\sqrt{k_c k_*}\delta_2+\sqrt{3k_*}\delta_3]\). The high-degree numerator error uses \(\|F^*P_{>h}u\|[L_h+e_h+\beta_3^2\delta_2]\), since \(F\) preserves primary degree. The independently integrated receiver norms are below \(4.9082\times10^{-7}\) overall and \(1.7766\times10^{-11}\) above degree four. Receiver-weighted tail ([archive reference 194](#research-archive-194)) · Cold-and-hot interval join ([archive reference 195](#research-archive-195))

The degree-zero Arb control gives a coherent residual norm near \(1.1724\times10^{-4}\) and signed cold numerator near \((-5.11954-0.73049i)\times10^{-13}\). A separate Gauss–Legendre control forms the flat-energy Wilson blocks and uses their matrix adjoints; the adjoint identity \(\langle u_h,r_h\rangle=\|z_{1,h}\|^2+\|z_{3,h}\|^2-\beta_3^2\|u_h\|^2\) holds to below \(8\times10^{-22}\) on its tested frames. At degree 12 the finite read gives \(\|r_h\|\simeq2.0048\times10^{-4}\) and the numerator \((-1.2844-0.1818i)\times10^{-12}\). The physical tail charge must still be included before assigning its sign. Arb degree-zero control ([archive reference 196](#research-archive-196)) · Independent discretized controls ([archive reference 197](#research-archive-197))

The degree-six interval calculation encloses the full physical fourth link in **\([0.1245881141,0.1515875461]\)** at \(s=3.76560749436164\). The coherent retained two-support squared norm is in \([3.99590008,3.99590121]\times10^{-8}\). Its signed cold numerator before the external source charges lies near \((-1.25593905-0.17790173i)\times10^{-12}\). The charge from the omitted cold output primary degrees is below \(2.951\times10^{-17}\). The charge from the omitted input wave returning into low degrees is below \(5.554\times10^{-12}\), so the full degree-six interval for \(F_{24}\) still contains zero. The degree-zero fifth path and the upper fourth link imply **\(\beta_5>0.0120511\)** at the same spectator. Degree-six field enclosure ([archive reference 198](#research-archive-198)) · Physical cold and link join ([archive reference 199](#research-archive-199))

At degree ten the retained two-support squared norm lies in \([4.01867583,4.01867697]\times10^{-8}\). The omitted input wave contributes at most \(5.165\times10^{-13}\) to the signed pairing, and the omitted cold output primary degrees contribute less than \(1.129\times10^{-18}\). The complete real numerator is in \([-1.79918,-0.76633]\times10^{-12}\). Degree-ten field enclosure ([archive reference 200](#research-archive-200))

For the four-support path, compile the unsigned auxiliary bank through the same degree before applying the bosonic projector. Incoming copies within one degree share their three-support Gram in the auxiliary bank. Distinct incoming degrees are orthogonal there. Parseval gives the all-degree auxiliary norm by applying \(k(t)\) to the incoming three-support wave. Subtract the auxiliary head and multiply by four in squared norm. The physical source tail above degree ten only feeds the high output degrees, and contributes at most \(2\sqrt{k_*}\delta_3\) in norm. For the cold read replace \(k\) by its cold-aperture version and \(k_*\) by \(k_c\). The resulting physical four-support norm remainder is below \(2.509\times10^{-6}\) on the full aperture and \(3.661\times10^{-7}\) in the cold aperture. Hence the signed cold tail costs at most \(\|F\|\) times the squared cold remainder because \(F\) preserves primary degree. Four-support head, complement and signed cold data ([archive reference 201](#research-archive-201)) · Executable ([archive reference 202](#research-archive-202))

Combining both occupations and the full primary charges gives **\(\beta_4\in[0.1334706457,0.1349125635]\)**, **\(\beta_5>0.0135406\)**, and **\(\Re F_{24}\in[-6.9695,-2.9368]\times10^{-7}\)** at the calibrated hot label. The imaginary interval is \([-2.7038,1.2972]\times10^{-7}\). Physical fourth pairing and cyclic links ([archive reference 203](#research-archive-203))

#### Use the sign of the full cold multiplier to bound the fourth diagonal

Remove the nonnegative heat and beta taper and the positive normalization from \(F\). If \(A(t)\) is the exact Gaussian length and Bessel transform, the remaining multiplier is \(\overline{A(t)}e^{i7.4t^2/12}\). Evaluate the prepared transform over 550 real interval cells and add the full uniform transform error \(7.719\times10^{-22}\) to both components. This encloses its negative real part above \(2.7295\times10^{-4}\) and the magnitude of its imaginary part below \(0.749079\) times its negative real part on the full cold aperture. The taper vanishes at the endpoint, and the cold multiplier is zero off its aperture. Thus \(D=-\operatorname{Re}F\) is positive semidefinite on the physical fibre. Full-aperture interval data ([archive reference 204](#research-archive-204)) · Executable ([archive reference 205](#research-archive-205))

The real reduced-phase gauge makes \(\langle q_2,Dq_4\rangle=-\Re F_{24}\). Cauchy–Schwarz in the positive form gives \(|\Re F_{24}|^2\le(-\Re F_{22})(-\Re F_{44})\). With the enclosed \(F_{22}\) and fourth pairing, **\(\Re F_{44}\le-2.5805\times10^{-6}\)** at the same hot label. This bound includes both occupations and the physical primary tail. The magnitude of the fourth diagonal and the later observed cyclic entries still require intervals for a full vacuum-return sign. Second diagonal ([archive reference 170](#research-archive-170)) · Fourth diagonal sign and magnitude floor ([archive reference 204](#research-archive-204))

Including the positive heat and using the upper bound of one for the beta taper gives **\(\|F\|<0.590136\)** and \(\|D\|<0.498141\) across the full spectral aperture. The norm factor in the uniform rank-two hot-band correction can therefore be scaled from \(0.803245\) to \(0.590136\). The resulting weighted amplitude charge is below \(0.000257660\), so \(\widetilde W>0.010818660\) suffices for a positive physical odd determinant. The improved norm controls an error term in that test. Full-aperture operator norm ([archive reference 204](#research-archive-204)) · Uniform rank-two charge ([archive reference 166](#research-archive-166))

#### Integrate the fourth cold diagonal in its detector weight

Let \(D=-\operatorname{Re}F\) and \(\nu=0.749079\), so \(|\operatorname{Im}F|\le\nu D\). Use the full positive receiver multiplier in the auxiliary first-creation norm. Put
\[
k_D(t)=\frac{e^{-bt^2}}{4M^2}\int_0^c D(x)G_1(t,x)e^{-bx^2}\,d\mu(x),\qquad
U_{1,D}=\int k_D(t)|z_{1,h}(t)|^2\,dt.
\]
The log-concavity majorant for \(G_1\) bounds \(\sup_t k_D(t)\) by the same scalar integral with \(t=0\). The calibrated bound is \(3.978267\times10^{-4}\), before the Bose factor. Subtract the weighted even and odd auxiliary head from \(U_{1,D}\) as in the unweighted norm proof. For \(h=12\), this leaves \(\|D^{1/2}P_{>12}C_1z_{1,12}\|<5.135\times10^{-9}\). The heat kernel is integrated against the analytic prepared multiplier on cold Gauss cells; its exact uniform seed charge is added in the continuum norm. Weighted two-support data ([archive reference 206](#research-archive-206)) · Executable ([archive reference 193](#research-archive-193))

Write \(\delta_2=\|u-u_h\|\), \(\delta_3=\|z_3-z_{3,h}\|\) and \(k_{D,*}=\sup k_D\). The error in the retained part of the fourth residual satisfies
\[
\varepsilon_L=\|D^{1/2}(P_{\le h}r_2-r_h)\|
\le 2\sqrt{k_* k_{D,*}}\,\delta_2+\sqrt{3k_*\|D\|}\,\delta_3 .
\]
The first term uses \(\|D^{1/2}C_1\|^2\le2 k_{D,*}\). The second uses \(\|C_2D^{1/2}\|^2\le3k_*\|D\|\). The high-degree error \(\varepsilon_H=\|D^{1/2}P_{>h}r_2\|\) adds the measured weighted first-creation tail and \(\beta_3^2\sqrt{\|D\|}\delta_2\) to this bound. With the degree-18 third link, the omitted three-support wave above degree twelve has norm below \(3.374\times10^{-7}\). This gives \(\varepsilon_L<1.970\times10^{-7}\) and \(\varepsilon_H<2.031\times10^{-7}\). Sharper physical third link ([archive reference 207](#research-archive-207)) · Fourth-diagonal error ledger ([archive reference 208](#research-archive-208))

For the retained signed moment \(Q_h=\langle r_h,F r_h\rangle\) write \(a=\sqrt{-\Re Q_h}\). The full two-support negative real mass lies between \((a-\varepsilon_L)_+^2\) and \((a+\varepsilon_L)^2+\varepsilon_H^2\). For the imaginary part the change is bounded by \(\nu(2a\varepsilon_L+\varepsilon_L^2+\varepsilon_H^2)\). Here the primary projection commutes with \(F\), so the high block contributes only a quadratic term. The four-support component is enclosed with its degree-twelve angular Gram, the cold Parseval tail, and the same sign and phase sector. Combining the two occupations and the positive-form bound gives **\(\Re F_{44}\in[-1.48459\times10^{-5},-5.76219\times10^{-6}]\)** and **\(\Im F_{44}\in[-6.43669,4.38877]\times10^{-6}\)**. The same calculation encloses \(\beta_4\) in \([0.1337843714,0.1345865639]\), proves \(\beta_5>0.0135734\), and makes both real and imaginary parts of \(F_{24}\) strictly negative, with \(\Re F_{24}\in[-5.51288,-4.38849]\times10^{-7}\) and \(\Im F_{24}\in[-1.25150\times10^{-7},-1.52521\times10^{-8}]\). Full fourth diagonal ([archive reference 208](#research-archive-208)) · Four-support complement ([archive reference 209](#research-archive-209)) · Fourth-link and signed-pair data ([archive reference 210](#research-archive-210))

#### Certify the signed return of the exact five-vector compression

The fifth vector \(q_4\) has occupations two and four. The only new terms in the observable are \(F_{24}=F_{42}\) and \(F_{44}\), by occupation and the hot aperture of the vacuum. For \(u_n=T^ne_0\) add \(2F_{24}u_{n,2}u_{n,4}+F_{44}u_{n,4}^2\) to the signed trace formula for the larger tridiagonal matrix. The last coefficient is real by parity and lies in \([-0.003493,-0.002308]\). Subdivide the enclosure for \(\beta_4\) into 128 intervals. The degree-80 unitary Taylor remainder and the midpoint field difference cost less than \(2.913\times10^{-9}\) in trace amplitude. The resulting five-vector trace satisfies
\[
\Re v_5\in[-2.30657,-1.49081]\times10^{-7},\qquad
\Im v_5\in[2.17907,3.00677]\times10^{-7},\qquad
|v_5|\in[2.64737,3.76223]\times10^{-7}.
\]
In particular \(\operatorname{Im}(v_5-v_4)>5.8549\times10^{-7}\) at the same hot label. Projecting the observable back to \(q_0,\ldots,q_3\) while preserving the five-vector field gives an imaginary part in \([2.74480,2.84887]\times10^{-7}\). The fifth link changes the phase seen by the original four-vector observable even with the two new observable entries removed. The five-vector identity does not bound propagation into the exterior, and the two Choi determinants still require the previously stated continuum tests. Five-vector interval trace ([archive reference 211](#research-archive-211)) · Taylor executable ([archive reference 212](#research-archive-212))

The exact next vector can use the two waves already computed. Put \(A=\gamma\beta_3\), \(r_4=C_3z_3\) and \(r_2+r_4=A\beta_4q_4\). The unnormalized fifth wave \(A\beta_4\beta_5q_5\) has components
\[
\begin{split}
R_{5,1}&=C_1^*r_2-\beta_4^2z_1-\langle e,r_2\rangle q_1,\\
R_{5,3}&=C_2r_2+C_3^*r_4-\beta_4^2z_3,\\
R_{5,5}&=C_4r_4.
\end{split}
\]
Only the one-support component receives the rank-two correction. The norm of its correction is below \(1.7\times10^{-15}\) before normalization, using the physical second-anchor tail and the full two-support residual bound. One may evaluate the next mixed entry \(F_{15}\) by moving \(C_1^*\) onto the cold detector vector \(F^*q_1\). This requires its signed pairing against the physical two-support residual, together with the explicitly enclosed subtraction \(\beta_4^2 A F_{13}\). The three-component norm and the new cold readouts remain to be integrated. Physical second-anchor tail ([archive reference 167](#research-archive-167)) · Two-support residual enclosure ([archive reference 206](#research-archive-206))

#### Move the one-support annihilation onto the cold detector

With \(a_1=\beta_1q_1\) and \(w=C_1F^*a_1\), the exact entry obeys
\[
A\beta_4\beta_5 F_{15}
=\beta_1^{-1}\langle w,r_2\rangle-\beta_4^2 A F_{13}-\langle e,r_2\rangle F_{11} .
\]
Apply the creation kernel to the real and imaginary parts of the prepared cold input, using the split at \(c\) on the spectral grid. The signed overlap of the resulting degree-\(h\) wave with \(r_h\) is an ordinary full-aperture two-support inner product. Independently integrate \(k(t)|F_{\rm prep}(t)a_1(t)|^2\) on the cold aperture for its unsigned auxiliary Parseval mass. Subtract the measured even and odd auxiliary head before applying the Bose factor to the omitted degrees. The error in the retained pairing is bounded by \(\|P_{\le h}w_{\rm prep}\|\|P_{\le h}r_2-r_h\|\). The external degree contribution is bounded by \(\|P_{>h}w_{\rm prep}\|\|P_{>h}r_2\|\), and the prepared multiplier error costs at most \(\sqrt{2k_*}\beta_1\|F-F_{\rm prep}\|\|r_2\|\). This charges the high output degrees in the detector direction and leaves the magnitude of \(\beta_5\) out of the signed normalized product. Directed cold-field executable ([archive reference 193](#research-archive-193)) · Physical pairing and rank correction ([archive reference 213](#research-archive-213))

At \(s=3.76560749436164\) the degree-twelve retained detector norm is below \(7.141\times10^{-7}\), and its omitted norm is below \(1.653\times10^{-6}\). The retained physical-source error costs less than \(2.271\times10^{-13}\) in the unnormalized pairing, with the complement below \(3.023\times10^{-12}\) and the multiplier error below \(2.063\times10^{-20}\). With the exact normalization and rank-two term these intervals give
\[
\Re(\beta_5 F_{15})\in[-2.90693,-1.00534]\times10^{-7},\qquad
\Im(\beta_5 F_{15})\in[-1.22651,0.66782]\times10^{-7}.
\]
Since \(\beta_5>0\), the real part of \(F_{15}\) is strictly negative. Contractivity before the rank correction gives \(\beta_5^2\le(1+\|e\|)^2-\beta_4^2\). The positive form \(D=-\operatorname{Re}F\) then satisfies \(|\langle q_1,Dq_5\rangle|^2\le(-\Re F_{11})(-\Re F_{55})\). The one-support sector alone therefore certifies **\(\Re F_{55}<-9.59065\times10^{-7}\)**, since the other occupations also give nonpositive real contributions. A tighter fifth link, the \(F_{35}\) entry, and the magnitude of the full fifth diagonal are needed for the six-vector evolution. Full-aperture detector and Parseval complement ([archive reference 214](#research-archive-214)) · Physical \(F_{15}\) and diagonal bounds ([archive reference 215](#research-archive-215))

#### Certify the imaginary fifth mixed entry with its own detector lift

Use the real primary gauge for \(a_1\), \(C_1\) and \(r_2\), and set \(E=\Im F\). With the inner product linear in the second slot, \(\Im\langle C_1F^*a_1,r_2\rangle=\langle C_1Ea_1,r_2\rangle\). Integrate the prepared real lift \(w_E=C_1E_{\rm prep}a_1\) on the degree-twelve head and reuse the signed centre from the full complex read. If \(M\) is its total auxiliary Parseval mass, \(M_{\rm odd}\) its odd auxiliary head mass and \(N_{\rm even}\) its Bose-weighted even head mass, the squared omitted norm is bounded above by \(2(M-M_{\rm odd})-N_{\rm even}\). The estimate follows by dropping the nonnegative omitted odd mass. The quadrature extends the imaginary multiplier analytically as \((F_{\rm prep}(z)-\overline{F_{\rm prep}(\bar z)})/(2i)\) on the cold integration panels.

At \(s=3.76560749436164\) the retained and omitted lift norms are below \(7.68770\times10^{-8}\) and \(4.05771\times10^{-7}\). They agree with the independent 320- and 480-node controls within the slack of the upper bounds. The physical source charges to the imaginary pairing are below \(2.44454\times10^{-14}\) and \(7.42122\times10^{-13}\), on top of the original multiplier error. Substituting in the exact mixed-entry identity gives
\[
\Im(\beta_5 F_{15})\in[-5.029020,-0.554991]\times 10^{-8}.
\]
Both quadratures of \(F_{15}\) are now strictly negative at this label. The complex return still depends on the other fifth-column detector entries and the exterior propagation, and the hot-band population still requires integration. Imaginary lift and independent controls ([archive reference 216](#research-archive-216)) · Signed physical entry ([archive reference 217](#research-archive-217)) · Interval executable ([archive reference 218](#research-archive-218))

#### Form the coherent return from four support quanta

Fix a primary degree \(d\) in occupation three and let \(z_a\) denote its angular source vectors. For a creation increment \(j\) form \(P_{4+d+j}\operatorname{ins}_j z_a\). If \(u_b\) are the retained four-particle sources of degree \(d+j\), the angular pairing for the reverse channel is the matrix \(X_{ab}=\langle P_{4+d+j}\operatorname{ins}_j z_a,u_b\rangle\). Choose a metric-independent subset \(B\) of the \(z_a\) and solve \(G_{BB}H=X_{B,:}\), where \(G_{ab}=\langle z_a,z_b\rangle\). Then \(G_{:,B}H=X\) verifies the adjoint against every original three-particle source. The calculation uses rational entries throughout. At degree eight, applying oscillator annihilation directly to the four-particle monomials and projecting to the lower primary gives the same vectors on 524 channels. The radial part uses the transpose of the same heated Wilson kernel in flat energy coordinates. Rational metric-adjoint construction ([archive reference 185](#research-archive-185)) · [Wilson class recurrence and orthogonality](https://dlmf.nist.gov/18.26)

Use \(P_h\) for the primary-degree head and let \(r_{2,h}\) and \(z_{1,h}\) be the trial vectors obtained by restricting the preceding actions to it. Creation cannot lower degree, so \(z_{3,h}=P_hz_3\) and \(r_{4,h}=P_hr_4\) are exact projections. Define
\[
J_1=C_1^*r_{2,h}-\beta_4^2z_{1,h},\qquad
J_3=P_h(C_2r_{2,h}+C_3^*r_{4,h})-\beta_4^2z_{3,h} .
\]
For \(e_L=\|P_hr_2-r_{2,h}\|\), \(e_H=\|(1-P_h)r_2\|\), \(e_4=\|(1-P_h)r_4\|\), and \(e_2=\|(1-P_h)P_{\le24}v_2\|\), the two errors are bounded by
\[
\begin{aligned}
\|R_{5,1}-J_1\|&\le\sqrt{2k_*}\sqrt{e_L^2+e_H^2}+\beta_4^2\sqrt{2k_*}e_2+\|e\|e_H,\\
\|P_hR_{5,3}-J_3\|&\le\sqrt{3k_*}e_L+\sqrt{4k_*}e_4.
\end{aligned}
\]
The norm of \(R_{5,5}\) is bounded below by its positive degree-zero creation path and above by \(\|r_4\|\) by physical contractivity. For the full three-particle norm bound \(C_2r_{2,h}\) with the integrated positive gain \(3\langle r_{2,h},kr_{2,h}\rangle\) in squared norm, then use the physical bounds on \(C_3^*r_4\), \(z_3\) and the two-particle error. For \(F_{35}\), the cold multiplier preserves degree, so the only unobserved three-particle pairing is between the two omitted tails. The separate cold Parseval bound controls \((1-P_h)z_3\) on the aperture. For \(F_{55}\) the omitted cold pieces enter quadratically, and \(-\Re F_{55}\) is bounded below again by the signed \(F_{15}\) after updating \(\beta_5\). Retained action integrator ([archive reference 193](#research-archive-193)) · Full field and cold error join ([archive reference 219](#research-archive-219)) · Cold third-wave Parseval data ([archive reference 177](#research-archive-177))

The real compression of \(D=-\operatorname{Re}F\) on \((q_1,q_3,\beta_5 q_5)\) is positive. Write \(d_{ij}\) for its entries with those indices. Eliminating \(d_{11}>0\) gives
\[
\left|d_{35}-\frac{d_{13}d_{15}}{d_{11}}\right|
\le \sqrt{\left(d_{33}-\frac{d_{13}^2}{d_{11}}\right)\left(d_{55}-\frac{d_{15}^2}{d_{11}}\right)}.
\]
This gives a second enclosure of \(-\Re(\beta_5 F_{35})\) from the signed \(F_{15}\). The imaginary part obeys \(|\Im(\beta_5F_{35})|\le\nu\sqrt{d_{33}d_{55}}\), by writing \(\operatorname{Im}F=D^{1/2}BD^{1/2}\) with \(\|B\|\le\nu\) on the cold aperture. Intersect these bounds with the signed integral and its physical error. The Schur lower endpoint would be strictly positive with \(d_{55}<2.51496\times10^{-5}\). In the unnormalized action it suffices to show \(\|D^{1/2}(A\beta_4\beta_5q_5)\|<1.03862\times10^{-6}\) at the same label. Cold multiplier control ([archive reference 204](#research-archive-204))

At \(s=3.76560749436164\) the degree-eight action gives the exact physical **\(\beta_5\in[0.12289286,0.61404912]\)** after adding all omitted degrees and the five-support sector. The earlier interval was \([0.01357346,0.99099488]\) to the shown precision. The new upper link and the signed \(F_{15}\) give **\(\Re F_{55}<-2.49732\times10^{-6}\)**. The Schur and direct bounds together give \(\Re(\beta_5F_{35})\in[-7.21607,6.56552]\times10^{-5}\). The independent flat-energy Gauss control agrees with both retained squared norms and both cold pairings. The two-support norm above degree eight is at most \(1.27900\times10^{-5}\); its contribution to the one-support return dominates the signed-pairing error from the retained primary degrees. The physical sixth-vector phase still requires tighter cold tail estimates. Degree-eight integral and independent control ([archive reference 220](#research-archive-220)) · All-degree fifth-link and cold entries ([archive reference 221](#research-archive-221))

#### Subtract the measured cold direction from the fifth pairing

Write \(a_1=\beta_1q_1\), \(\theta=0.156\), \(u=z_1-\theta a_1\) and \(u_h=z_{1,h}-\theta a_1\). This scalar is close to the coefficient of \(a_1\) in the projection of \(z_1\) for the positive form \(D\). For any real \(\theta\), the one-support contribution satisfies
\[
\begin{aligned}
\langle z_1,D R_{5,1}\rangle={}&-\theta\beta_1 A\beta_4\,\Re(\beta_5 F_{15})
 +\langle C_1 D u_h,r_2\rangle-\beta_4^2\langle u,D z_1\rangle\\
 &+\langle z_1-z_{1,h},D C_1^*r_2\rangle-\langle e,r_2\rangle\langle u,Dq_1\rangle .
\end{aligned}
\]
Thus the component already measured by \(F_{15}\) is recovered with its sign. The omitted primary degrees in the newly evaluated pairing cost \(\|P_{>h} C_1D u_h\|\|P_{>h}r_2\|\). Compute the first norm by subtracting the retained auxiliary even and odd masses from the full positive Wilson Parseval integral before applying the Bose factor. On the cold aperture the real multiplier has the holomorphic extension \(-[F(z)+\overline{F(\bar z)}]/2\) for the prepared Gaussian transform, so the same symmetric ellipse bounds apply to its quadrature. The exact multiplier error enters as a separate norm. The last annihilation error uses \(\|D^{1/2}(z_1-z_{1,h})\|\le\sqrt{2k_*\|D\|}e_2\) and a cold enclosure of \(C_1^*r_2\) obtained from the signed diagonal of \(J_1\). Directed detector integration ([archive reference 193](#research-archive-193)) · Physical error join ([archive reference 222](#research-archive-222))

For the three-support piece the retained integral is \(\langle P_h z_3,D J_3\rangle\). Its source error costs at most \(\|D^{1/2}z_3\|(\sqrt{3 k_{D,*}}e_L+\sqrt{4 k_*\|D\|}e_4)\). Because \(D\) preserves degree, the exterior pairing couples only the two omitted tails and costs at most
\[
\|D^{1/2}P_{>h}z_3\|\left(\sqrt{3k_{D,*}}\|r_2\|+\sqrt{4 k_*\|D\|}e_4+\beta_4^2\|D^{1/2}P_{>h}z_3\|\right).
\]
The independent cold degree-eight computation puts the unsymmetrized complement below \(6.986\times10^{-20}\) in squared norm. The same three-support form and the known one-support form tighten the exact diagonal \(F_{33}\). The five-support piece is orthogonal to \(z_1+z_3\), and enters the diagonal via the bound \(\|D^{1/2}C_4r_4\|^2\le5 k_{D,*}\|r_4\|^2\). Cold degree-eight Parseval integral ([archive reference 223](#research-archive-223))

At \(s=3.76560749436164\) the degree-twelve residual detector costs less than \(1.35537\times10^{-13}\) from omitted two-support degrees and less than \(5.87768\times10^{-14}\) from the second anchor. The one-support contribution to the positive form is at least \(3.96843\times10^{-13}\). The signed three-support integral, including both its exterior and retained source errors, is at least \(-2.80992\times10^{-13}\). With the full physical normalization,
\[
\boxed{\Re(\beta_5 F_{35})\in[-6.69964\times10^{-6},-3.59190\times10^{-7}].}
\]
In particular \(\Re F_{35}<0\). Independent 320- and 480-node flat-energy calculations both lie inside the retained pairing and one-support diagonal intervals. The degree-eight diagonal also gives \(\Re F_{33}\in[-3.079975,-3.079891]\times10^{-6}\). Degree-twelve directed integral and controls ([archive reference 224](#research-archive-224)) · Full signed pairing ([archive reference 225](#research-archive-225))

Squaring and summing the orthogonal cold one-, three-, and five-support bounds gives \(\|D^{1/2}R_5\|<8.57711\times10^{-6}\), hence \(-\Re F_{55}<0.116335\) and \(|\Im(\beta_5F_{35})|<5.44437\times10^{-5}\). For the six-vector projection \(P\), the multiplication identity \(F^*F\le(1+\nu^2)\|D\|D\) gives \(\|QFP\|_2^2\le(1+\nu^2)\|D\|\operatorname{Tr}(PDP)\). Normality of \(F\) gives the same bound for \(PFQ\). The single cross-block norm is below \(0.300804\), compared with \(0.622412\) from the global \(D\) bound on the last diagonal. This tightens the detector factor in the first exterior Duhamel term at this label. The remaining field excursions and the hot-band integration are open. Full cold norm and cross-block bound ([archive reference 225](#research-archive-225)) · [Exterior variation-of-constants estimate](#charge-observable-leakage-by-its-off-diagonal-block)

#### Integrate the creation gain against the actual incoming wave

Let \(B\) be either the full-aperture identity or the nonnegative cold multiplier \(D\). For the unsymmetrized insertion \(U_n\) on a wave of occupation \(n\), all auxiliary Wilson degrees sum to \(\|B^{1/2}U_n f\|^2=\langle f,k_B f\rangle\), where
\[
k_B(x)=\frac{e^{-b x^2}}{4M^2}\int_0^{\sqrt{420}}G_1(t,x)e^{-bt^2}B(t)\,d\mu(t).
\]
The Bose projection commutes with the total primary degree and the output energy and has norm at most one. The physical creation is therefore bounded by \(\sqrt{n+1}\) times the corresponding auxiliary norm, also after a degree projection. For \(C_2r_2\), form the auxiliary creation of \(r_{2,12}\) through degree eight, including channels killed by the Bose projection. Subtract that exact head from the full \(k_B\)-weighted integral before taking a square root. The physical charge above degree eight is at most
\[
\sqrt{3\bigl(\langle r_{2,12},k_B r_{2,12}\rangle-\|B^{1/2}P_{\le8}^{\rm aux}U_2 r_{2,12}\|^2\bigr)}+\sqrt{3k_{B,*}}\,\|r_2-r_{2,12}\|.
\]
For the five-support action use \(\sqrt{5\langle r_{4,12},k_B r_{4,12}\rangle}+\sqrt{5k_{B,*}}\|r_4-r_{4,12}\|\), with \(r_{4,12}=P_{\le12}r_4\). For \(B=D\) the analytic quadrature uses the prepared Gaussian multiplier and charges its uniform error in the full and retained terms. This calculation uses the energy distribution of each incoming wave in the actual receiver. Occupied insertion identity ([archive reference 50](#research-archive-50)) · [Wilson orthogonality](https://dlmf.nist.gov/18.25) · Auxiliary and physical gain integrals ([archive reference 193](#research-archive-193))

In the three-support norm separate \(C_3^*P_{>8}r_4\) before applying the triangle inequality. The remaining term has an enclosed head \(J_3\) with the retained two-support source error, and an orthogonal exterior bounded by the gain subtraction and the high part of \(\beta_4^2z_3\). Sum those squares first and then add \(\sqrt{4k_*\|B\|}\|P_{>8}r_4\|\) for the omitted annihilation. This charges that one wave once across both degree ranges. Combining the three occupation norms with \(B=I\) bounds \(\beta_5\). Using \(B=D\) tightens the full \(F_{55}\) diagonal and the linear exterior detector factor. Full fifth-action error join ([archive reference 222](#research-archive-222))

There is also a separate bound for excursions that leave the six-vector span and return before the detector acts. On Hilbert–Schmidt operators set \(\Pi R=PRP\) and \(K=L_YR_Y\), where \(Y=\widetilde y_s\) and \(T=PYP\). Put \(g(t)=(1-\Pi)K\widehat\rho(t)\) for the defect of the embedded compressed evolution. If \(\gamma=\|(1-\Pi)K\Pi\|\), a second Duhamel application to the projected propagator gives \(\|\Pi e^{-iuK}(1-\Pi)\|\le u\gamma\) by Hilbert–Schmidt unitarity. Thus the contribution of the compressed read \(PFP\) to the full error is at most
\[
\|PFP\|_2\,\gamma\int_0^\lambda (\lambda-t)\|g(t)\|_2\,dt,
\qquad \gamma\le (2\beta_6^2\|T\|^2+\beta_6^4)^{1/2}.
\]
The bound on \(\gamma\) follows by adding the squared norms on \(QP,PQ,QQ\), since the exact prefix couples to the exterior through its last row. The positive form gives \(\|PFP\|_2\le\sqrt{1+\nu^2}\operatorname{Tr}(PDP)\). This part of the exterior error uses the small measured compressed detector norm and Hilbert–Schmidt unitarity. The part read entirely in \(Q\) still needs a trace-class bound. [Exterior defect identity](#charge-observable-leakage-by-its-off-diagonal-block)

At \(s=3.76560749436164\), the degree-twelve input and degree-eight auxiliary head put the cold norm of the unobserved \(C_2r_2\) below \(6.51233\times10^{-8}\). The entire cold \(C_4r_4\) norm is below \(4.28680\times10^{-8}\). The three-support norm bound is now dominated by the omitted four-support annihilation, while the one-support norm bound is dominated by the omitted two-support annihilation. The full calculation gives
\[
\beta_5\in[0.12289286,0.22135436],\qquad
-\Re F_{55}\in[1.92227\times10^{-5},0.00522971],\qquad
\|D^{1/2}R_5\|<1.83618\times10^{-6}.
\]
The bound on \(\|QFP\|_2\) for six vectors falls from \(0.300804\) to \(0.06388187\), and \(\|PFP\|_2<0.00655670\). In the five-vector exterior estimate this same \(\beta_5\) replaces \(0.61404912\), reducing the boundary factor by more than \(2.77\) in the linear term and \(7.69\) in the quadratic terms at fixed compressed evolution. The 320- and 480-node independent flat-energy integrations agree with the six raw gains to within \(6.47\times10^{-14}\) relative distance from their certified intervals. These are single-label bounds. The field excursion and spectator integral required by the odd determinant remain open. Measured gains and independent controls ([archive reference 226](#research-archive-226)) · Joined physical and detector bounds ([archive reference 227](#research-archive-227))

#### Limit the exterior corner by the rank of the propagated defect

Use the normalized field \(Y\), with \(\|Y\|\le1\). The rank-corrected physical field can be divided by \(1+\|e\|\) and the opening multiplied by \((1+\|e\|)^2\), which still gives a time below 109. Let \(P\) be an exact cyclic prefix of dimension \(k\), set \(Q=1-P\), and put \(\beta=\|QYP\|\). For the exterior operator projection \(\mathcal Q R=QRQ\), the Hilbert–Schmidt interface norm of \(K=L_YR_Y\) satisfies \(\|\mathcal Q K(1-\mathcal Q)\|\le(2\beta^2+\beta^4)^{1/2}=\Gamma_Q\). The two off-diagonal input blocks cost at most \(\beta\) each and the compressed input block costs \(\beta^2\). One Duhamel insertion therefore gives \(\|\mathcal Q e^{-iuK}(1-\mathcal Q)\|\le\min(1,u\Gamma_Q)\).

The off-diagonal defect \(r_1(t)\) consists of two transposed rank-one blocks with equal singular value, so \(\|r_1\|_2=\|r_1\|_1/\sqrt2\). The corner defect \(r_2(t)\) is rank one. In the one-axis Chebyshev–Bessel truncation through \(N\), either input has left range inside the first \(k+N+1\) cyclic coordinates. After applying \(\mathcal Q\) the rank is at most \(N+1\). Write \(\varepsilon_N(u)\) for the trace-norm Schur multiplier tail of that truncation. The finite-rank inequality and Hilbert–Schmidt unitarity give
\[
\frac{\|Qe^{-iuK}r_i Q\|_1}{\|r_i\|_1}
\le \sqrt{N+1}\,a_i(u)+(1+\sqrt{N+1})\varepsilon_N(u),
\quad a_1(u)=\frac{\min(1,u\Gamma_Q)}{\sqrt2},\quad a_2(u)=1.
\]
For the first defect the projection has removed the entire input at time zero. For both defects the bound includes the rank cost of transferring from the exact Hilbert–Schmidt read to the polynomial and the final trace-norm tail. Use the minimum with the full trace estimate and with \(e^u\), the elementary trace bound from the power series. Applying the ellipse bound to \(\varepsilon_N\) on 1744 time cells proves that the exterior-corner charge from \(r_1\) is below \(0.544535\,c(u)\|r_1\|_1\) for any exact prefix and below \(0.487036\,c(u)\|r_1\|_1\) at the calibrated five-vector cut. The charge from \(r_2\) is below \(0.750069\,c(u)\|r_2\|_1\). These factors can multiply the state-weighted time integrals without revising the physical detector form. Exterior rank and time certificate ([archive reference 228](#research-archive-228)) · Interval implementation ([archive reference 229](#research-archive-229)) · [Chebyshev–Bessel expansion](https://dlmf.nist.gov/10.12)

With last row \(b=k-1\), the contribution read by \(QFQ\) is therefore at most \(\|QFQ\|(2\beta\eta_1 a_b+\beta^2\eta_2 c_b)\), where \(a_b,c_b\) are the existing weighted time integrals and \(\eta_1,\eta_2\) are the two rank factors. The general factors are uniform in the hot spectator label for the normalized field. The compressed and off-diagonal detector terms still use their own projection bounds. [State-weighted row integrals](#integrate-the-cyclic-time-defect-by-exact-polynomial-moments)

#### Test what the measured six-vector entries determine

Fix the first four cyclic links inside their intervals and choose \(\beta_5=0.17\). In the real primary gauge write \(v_6=\sum_{i\le j}a_{ij}F_{ij}\), with the off-diagonal multiplicities included in \(a_{ij}\). Fix all entries except \(F_{55}\) as in the accompanying interval calculation. The degree-80 unitary series encloses \(a_{55}\) with imaginary part above \(0.02789385\) and exact zero real part by parity. The exact quotient \(F_{55}=-\sum_{(i,j)\ne(5,5)}a_{ij}F_{ij}/a_{55}\) then gives \(v_6=0\). Its value lies near \(-7.75277\times10^{-5}+6.47446\times10^{-6}i\) inside the measured diagonal range. The two real forms \(D\pm\operatorname{Im}F/0.749\) have strictly positive leading minors on the five occupied coordinates, including after shifting the last imaginary entry by either sign of \(10^{-7}\). Those two shifts give opposite real parts of \(v_6\) with magnitude above \(2.78938\times10^{-9}\).

The entry intervals and the positive form permit zero and both signs even at a single admissible set of field links. The physical return still requires a phase-sensitive detector bound or an additional relation between the entries, followed by the exterior propagation bound. Exact algebraic zero and cone check ([archive reference 230](#research-archive-230)) · Taylor verification ([archive reference 231](#research-archive-231))

The same ambiguity is compatible with the two measured detector norm bounds. Put \(E=\operatorname{Im}F\), \(a=0.01\), and form the positive operators \(A_\pm=(D\pm E/0.749)/(2a)\) and \(A_0=1-D/a\). The isometry with components \(A_+^{1/2},A_-^{1/2},A_0^{1/2}\) compresses the three scalar multiplier values \(-a+i0.749a,-a-i0.749a,0\) to \(F\). This abstract dilation gives a compressed norm below \(8.025\times10^{-5}\) and a single cross-block norm below \(0.001174\), both within the observed upper bounds. The physical cold multiplier supplies further information beyond this abstract positive form. Dilation norm checks ([archive reference 230](#research-archive-230))

#### Resolve the higher incoming degrees in the three-particle return

The one-particle return uses the degree-twelve two-particle source. For the three-particle return use output degree at most eight and retain the input four-particle degrees through twelve in the metric adjoint. This includes the annihilation paths from degrees nine through twelve into the eight-degree read. If \(J_3^{(12,8)}\) is this trial, its low-degree physical error is at most \(\sqrt{3k_*}\|P_{\le12}r_2-r_{2,12}\|+\sqrt{4k_*}\|P_{>12}r_4\|\), since \(C_2\) cannot lower degree. The one-particle return similarly charges the omitted part of \(r_2\) at degree twelve.

For the full three-particle norm, separate \(C_3^*P_{>12}r_4\) before splitting the read into its low and high degrees. The high-degree part of \(C_3^*P_{\le12}r_4\) can use only input degrees nine through twelve. Its norm is bounded by \(\sqrt{4k_*}\) times the square-root difference of the two integrated physical four-particle head masses. Add this to the source-weighted \(C_2r_2\) exterior and the high part of \(\beta_4^2z_3\). Sum the low and high bounds in quadrature and add the removed \(C_3^*P_{>12}r_4\) once. The detector norm uses the same split with \(D^{1/2}\), retaining the smaller of the two independent full detector bounds before dividing by the improved cyclic normalization. Physical error join ([archive reference 232](#research-archive-232)) · Truncated-output implementation ([archive reference 193](#research-archive-193))

The first full attempt, `job-086f1989c663`, reached its 875-second time limit and yielded no interval for the mixed return. The degree-two source and degree-zero read agree with the independent flat-energy calculation on both hot norms and all four cold pairings. The revised adjoint computes each angular pairing once per node and reuses Wilson coefficients across the degenerate primary coordinates. The heated kernel also reuses its node weights and normalization. The revised expressions overlap the original interval outputs on the mixed-degree control. Retry `job-95d32de81c6b` uses the same input and output degrees with two Arb workers. Shared heat kernel ([archive reference 187](#research-archive-187)) · Metric-adjoint integration ([archive reference 193](#research-archive-193))

The retry completed in 787.9 seconds. The two independent flat-energy controls place both hot squared norms and all four complex cold pairings within \(7.51\times10^{-14}\) relative distance of the corresponding intervals. After charging the full exterior degrees and occupations,
\[
\beta_5\in[0.16090438,0.18538250],\qquad
-\Re F_{55}\in[2.74065\times10^{-5},0.00303604].
\]
The single cross-block detector norm is below \(0.04873361\), and the compressed detector norm is below \(0.00381582\), both in the Hilbert–Schmidt norm. The exact algebraic zero still satisfies these tighter physical entry intervals and the signed \(F_{15}\) phase. Its two allowed last-diagonal phase perturbations give opposite signs of the real return. Mixed-degree interval and independent controls ([archive reference 233](#research-archive-233)) · All-degree norm join ([archive reference 234](#research-archive-234)) · Rechecked algebraic zero ([archive reference 235](#research-archive-235))

#### Separate the known real return from two detector phases

Write \(T\) for the physical six-vector compression and \(u_n=T^ne_0\). Each \(u_n\) has index parity \(n\bmod2\). The coefficient of \(F_{ij}\) in the return is the sum of \((-i\lambda)^n u_{n,i}u_{n,j}/n!\), doubled for \(i\ne j\). Consequently the coefficients on even indices are real and those on odd indices are imaginary. With \(E=\Im F\) this gives
\[
\Re v_6=v_{\rm known}+\kappa_{35} E_{35}+\kappa_{55} E_{55}.
\]
Here \(v_{\rm known}\) uses the measured real even block and the measured imaginary odd entries through \(E_{15}\).

For the enclosure subdivide the fifth link into 256 intervals. At each midpoint differentiate the degree-80 Taylor coefficients in the fourth and fifth links, using
\(\dot u_{n+1}=T\dot u_n+\dot T u_n\). Let \(M\) bound the physical and midpoint field norms, \(\delta\) bound the fourth- and fifth-link changes in field norm and \(\epsilon\) bound the first three link changes in the same norm. For \(K=L_TR_T\), the quadratic generator change costs at most \(\lambda\delta^2\). The second Duhamel remainder is bounded by \(\tfrac12\lambda^2(2M\delta+\delta^2)^2\) by Hilbert–Schmidt unitarity. The first three links add at most \(2\lambda M\epsilon\). The Taylor derivative tail is bounded by the differentiated absolute series \(2\lambda M\sum_{n\ge80}(\lambda M^2)^n/n!\). Charge the combined state remainder once against the Hilbert–Schmidt norm of the known observable.

At \(s=3.76560749436164\) the known contribution lies in \([1.28730\times10^{-7},1.03524\times10^{-6}]\). The phase weights are \(\kappa_{35}\in[0.12694749,0.14154855]\) and \(\kappa_{55}\in[-0.03892723,-0.02140497]\). A physical lower bound of \(-1.28\times10^{-7}\) on their joint phase contribution would therefore give a strictly positive six-vector real return at this label. It is enough to measure the one quadratic form
\[
\kappa_{55}\big\langle q_5+\xi q_3,E(q_5+\xi q_3)\big\rangle
-\kappa_{55}\xi^2 E_{33},\qquad \xi=\kappa_{35}/(2\kappa_{55}).
\]
The measured \(E_{33}\) can be reused, and the two real fifth-column entries drop out of this sign test. The physical exterior and hot-band integral are still needed for the original odd determinant. Coefficient intervals ([archive reference 236](#research-archive-236)) · Interval executable ([archive reference 237](#research-archive-237))

#### Measure the phase of the retained fifth action

Use the signed imaginary integrals on the one-particle return from degree-twelve sources and on the degree-eight three-particle read in the preceding phase test. Set \(z=Aq_3=z_1+z_3\), \(N=A\beta_4\beta_5\), \(R_5=Nq_5\), \(z_h=z_{1,12}+P_{\le8}z_3\) and \(J=J_1^{(12)}+J_3^{(12,8)}\). The retained substitutions are \(\langle z_h,EJ\rangle/(AN)\) and \(\langle J,EJ\rangle/N^2\) for \(E_{35}\) and \(E_{55}\). Charge the prepared multiplier error by the measured cold norms. With the measured known contribution these substitutions give a real return in \([1.30481\times10^{-7},1.27349\times10^{-6}]\) at the calibrated hot label. Signed retained phase data ([archive reference 238](#research-archive-238)) · Mixed-degree cold integrals ([archive reference 233](#research-archive-233))

Put \(\|v\|_E=\||E|^{1/2}v\|\), \(r=\|R_5-J\|_E\) and \(\sigma=\|z-z_h\|_E\). The errors in the two normalized imaginary entries are bounded by
\[
\frac{\|z_h\|_E r+\sigma(\|J\|_E+r)}{AN},\qquad
\frac{2\|J\|_E r+r^2}{N^2}.
\]
These follow by expanding the two pairings and applying Cauchy–Schwarz for \(|E|\). The current positive-form receipts give \(\|J\|_E<3.69263\times10^{-7}\), \(\|z_h\|_E<2.38950\times10^{-6}\), and \(\sigma<3.80989\times10^{-8}\). Thus \(r\le2.5\times10^{-9}\) would bound the combined phase error by \(1.21117\times10^{-7}\) and certify a positive real six-vector return at this label. The present physical error bounds do not reach that radius. A direct enclosure of the signed joint phase can use the preceding quadratic form without first proving this sufficient unsigned estimate. Source and detector norm inputs ([archive reference 227](#research-archive-227)) · Fifth-action error bounds ([archive reference 234](#research-archive-234))

There is a weaker sufficient test of the physical correction that charges one signed detector direction. Let \(e_R=R_5-J\), \(a=\kappa_{35}/(AN)>0\), \(b=\kappa_{55}/N^2<0\), and \(E_+=\max(E,0)\) pointwise. Write \(P\) for the physical joint phase term and \(\widehat P\) for its retained substitution. Expanding before applying a norm bound gives
\[
P-\widehat P\ \ge\
-|b|\left(2|\langle E(J+\tfrac{a}{2b}z_h),e_R\rangle|+
\|E_+^{1/2}e_R\|^2\right)-a\sigma(\|J\|_E+r).
\]
Only the one- and three-support parts of \(e_R\) enter the linear pairing. The five-support part enters through the positive part of the cold phase. For example, \(r\le10^{-7}\), a directed pairing below \(5\times10^{-16}\) in modulus, and \(\|E_+^{1/2}e_R\|\le3\times10^{-8}\) would bound the total loss below \(1.157\times10^{-7}\). The linear pairing uses the same adjoint-overlap structure as the directed \(E_{15}\) calculation. [Imaginary detector lift](#certify-the-imaginary-fifth-mixed-entry-with-its-own-detector-lift)

#### Enclose the coherent return of the omitted one-support source

The physical second anchor is \(u=P_{\le24}v_2\), with \(v_2=C_1a_1\) and \(a_1=\beta_1q_1\). Creation only raises degree. The source difference in occupation one is therefore
\[
z_1-z_{1,12}=(1-|q_1\rangle\langle q_1|)C_1^*P_{(12,24]}v_2 .
\]
Use the degree-60 Gaussian surrogate \(\widehat v_2\). In the adjoint integral sum just the even Wilson degrees \(14,\ldots,24\) before squaring the returned scalar. The same compact-energy contour bounds apply to this restricted polynomial. For \(h=C_1^*P_{(12,24]}\widehat v_2\) the interval calculation gives \(\|h\|^2\in[9.09087058,9.09098101]\times10^{-20}\) and \(\langle a_1,h\rangle\in[1.31167707599,1.31167707637]\times10^{-15}\). The squared norm after projecting off \(q_1\) is \(\|h\|^2-|\langle a_1,h\rangle|^2/\beta_1^2\). The surrogate contributes at most \(2.898\times10^{-13}\) in norm by contractivity. This gives
\[
\|z_1-z_{1,12}\|<3.01803\times10^{-10}.
\]
Independent 320- and 480-node flat-energy calculations fall inside both interval moments. Omitted source interval and controls ([archive reference 239](#research-archive-239)) · Restricted Wilson integral ([archive reference 240](#research-archive-240))

The separate block \(P_{(18,24]}v_2\) contains the three even degrees \(20,22,24\). The same calculation gives \(\|z_1-z_{1,18}\|<1.08353\times10^{-12}\), including the Gaussian surrogate discrepancy. Both flat-energy controls are contained in the degree-eighteen intervals. This is the source-loss bound for a refined one-support fifth action. Degree-eighteen interval and controls ([archive reference 241](#research-archive-241))

The two occupations are orthogonal and \(E\) does not mix them. Using \(|E|\le\nu D\) and the existing three-support detector-weighted tail gives
\[
\sigma=\|z-z_h\|_E\le
\left(\nu\|D\|\|z_1-z_{1,12}\|^2+
\nu\|D^{1/2}P_{>8}z_3\|^2\right)^{1/2}
<3.36030\times10^{-10}.
\]
This reduces the source contribution to the directed phase loss below \(4.33\times10^{-10}\) whenever \(r\le10^{-7}\). The retained two-support residual also admits the error bound
\[
\|P_{\le12}r_2-r_{2,12}\|
\le\sqrt{2k_*}\|z_1-z_{1,12}\|+\sqrt{3k_*}\|P_{>12}z_3\|,
\]
since \(P_{\le12}u\) is exactly retained. The remaining errors concern the fifth action itself. Three-support detector tail ([archive reference 227](#research-archive-227)) · [Directed phase inequality](#measure-the-phase-of-the-retained-fifth-action)

#### Bound the five-support contribution to the positive phase

For the creation gain \(k_B(x)\) use the same full-energy Wilson–Parseval formula with \(B=E_+\), \(B=|E|\) and \(B=D\). On each incoming and outgoing label cell the two gamma legs are \(h(x+t)h(x-t)\), where \(h(u)=\pi u/\sinh(\pi u)\) is even and decreases on \(u\ge0\). Bound both legs by the nearest and farthest endpoints, then sum the upper cold masses for \(E_+\) and \(|E|\) and the lower cold masses for \(D\). The incoming Gaussian and the common cold cell width cancel in the ratios. The physical seed allowance enters in each cold multiplier cell.

On the entire incoming aperture \(0\le x\le\sqrt{420}\) the ratios \(k_{E_+}/k_D\) and \(k_{|E|}/k_D\) are below \(0.187318\) and \(0.367259\) respectively. The previously enclosed five-support action used an auxiliary \(k_D\) integral with Bose factor five, so these bounds transfer to the complete \(R_{5,5}=C_4r_4\):
\[
\|E_+^{1/2}R_{5,5}\|<1.85533\times10^{-8},\qquad
\||E|^{1/2}R_{5,5}\|<2.59788\times10^{-8}.
\]
The adverse five-support quadratic contribution to the real return is less than \(1.207\times10^{-8}\) at the tested label. It has no linear term in the joint phase test. Full ratio enclosures ([archive reference 242](#research-archive-242)) · Interval executable ([archive reference 243](#research-archive-243))

With the tightened source error and the measured five-support bound, it suffices at this label to prove \(r\le10^{-7}\), a directed pairing below \(5\times10^{-16}\), and a combined \(\|E_+^{1/2}e_R\|\) bound of \(4.75\times10^{-8}\) on the one- and three-support sectors. The squared five-support bound is added separately. This would bound the total loss by \(1.267\times10^{-7}\), below the retained lower endpoint \(1.30481\times10^{-7}\). The physical exterior and band integral would still be required for the odd determinant. [Source error budget](#enclose-the-coherent-return-of-the-omitted-one-support-source) · Retained phase data ([archive reference 238](#research-archive-238))

On the independent 320- and 480-node meshes, increasing the incoming primary head from twelve to eighteen changes the first and third support pieces together by \(1.92394\times10^{-9}\) and \(1.92435\times10^{-9}\) in the \(|E|\) norm, using a degree-eighteen three-support output instead of degree eight. The first support piece dominates the change. The linear signed pairing with these finite differences lies in \([-1.204\times10^{-16},-6.102\times10^{-17}]\) on both grids for shifts in \([-0.083,-0.034]\), which cover \(a/(2b)\). The physical remainder after the refined action and its pairing with the shifted detector still need bounds. Matched refinement data ([archive reference 244](#research-archive-244)) · Replay executable ([archive reference 245](#research-archive-245))

For the band step the exact weighted trace volume is \(1.7677635113\times10^9\) to the shown precision. It follows by integrating \(s\sinh(2\pi s)/\pi^2\) on each cell band with its calibrated weight. A uniform lower bound \(2.574\times10^{-7}\) for the modulus of the full rank-corrected return across all three bands would suffice for the odd determinant after the existing rank-two charge. If certifying only the highest band \([3.85,4.00]\), the corresponding uniform bound is \(3.400\times10^{-7}\). A varying lower bound may instead be squared and integrated against the same positive weight. [Band weights and vacuum projection](#certify-a-hot-vacuum-return-from-one-field-history) · [Physical threshold](#use-the-sign-of-the-full-cold-multiplier-to-bound-the-fourth-diagonal)

#### Tighten the fourth and fifth links with the degree-eighteen quartic tail

At the same fixed hot label, the independent third-action certificate gives a norm bound on \(P_{>18}z_3\). Creation does not lower degree, so the degree-eighteen quartic calculation measures the exact head \(P_{\le18}C_3z_3\). Subtract the measured auxiliary head from the full Parseval trace and add the third-action tail. This gives \(\|P_{>18}r_4\|<7.41825\times10^{-8}\) over the full active aperture and \(\|\mathbf1_{\rm cold}P_{>18}r_4\|<7.27308\times10^{-9}\). The two independent flat-energy integrations lie inside the quartic head mass and signed cold intervals. Degree-eighteen quartic interval ([archive reference 246](#research-archive-246)) · Analytic third-action tail ([archive reference 207](#research-archive-207))

For the older degree-twelve trial, recover its missing quartic mass by adding the squared degree-eighteen tail and the difference \(\|P_{\le18}r_4\|^2-\|P_{\le12}r_4\|^2\). Orthogonality gives \(\|P_{>12}r_4\|<2.64669\times10^{-7}\). The fourth-link upper calculation also adds the retained and omitted two-support masses in squares, using the coherent one-support source loss in the retained error. These two changes give
\[
\beta_4\in[0.13401006,0.13436157],\qquad
\beta_5\in[0.16323975,0.18242953].
\]
In the old degree-eight three-support read, the physical retained-action error falls below \(4.77441\times10^{-7}\) in the full energy norm. The bound on the single cross-block detector norm falls below \(0.04521983\). The five-support recalculation also uses the previously integrated \(k_D\) gain on the degree-twelve \(r_4\) head. Adding the new tail changes \(\|D^{1/2}R_{5,5}\|\) to at most \(1.47970\times10^{-8}\). The \(E_+\) gain comparison then puts its adverse quadratic contribution below \(1.302\times10^{-9}\) for the new phase coefficients. The algebraic zero described above still lies within the tighter entry intervals. Fourth-link and action error join ([archive reference 247](#research-archive-247)) · Fifth-link enclosure ([archive reference 248](#research-archive-248)) · Measured degree-twelve source gain ([archive reference 226](#research-archive-226))

The tighter links raise the lower endpoint of the retained real phase calculation to \(1.79757\times10^{-7}\). With the measured source and five-support bounds, the same sufficient directed test can allow \(6.70\times10^{-8}\) in the \(E_+\) weighted error of the one- and three-support sectors, provided \(r\le10^{-7}\) and the signed linear-pairing magnitude is below \(5\times10^{-16}\). The total loss would then be below \(1.760\times10^{-7}\). This fixes the precision needed at this one label. The physical phase, exterior propagation and hot-band integration are still open. Updated phase interval and coefficients ([archive reference 249](#research-archive-249))

#### Enclose the degree-eighteen one-support fifth action

At the calibrated spectator \(s=3.76560749436164\), use incoming degree eighteen for the one-support return \(J_1=C_1^*r_{2,18}-\beta_4^2z_{1,18}\). The degree-eighteen quadrature encloses its full squared norm in \([6.74562,6.86143]\times10^{-10}\) and the imaginary part of \(\langle z_{1,18},FJ_1\rangle\) in \([-1.51595,-1.51245]\times10^{-13}\). All four one-support moments contain both independent flat-energy controls. The exact three-support gap above degree eighteen is below \(2.46608\times10^{-8}\). The resulting retained and omitted two-support errors are below \(2.02188\times10^{-8}\) and \(2.29320\times10^{-7}\). The first annihilator, the source difference, and the rank-two projection give \(\|R_{5,1}-J_1\|<1.54103\times10^{-7}\), down from \(1.23816\times10^{-6}\). Interval execution and controls ([archive reference 250](#research-archive-250)) · Physical source-error join ([archive reference 251](#research-archive-251))

Join this one-support action to the earlier three-support action, which reads degrees through eight from incoming degree twelve. The occupations are orthogonal, so the enclosures from different incoming degrees add in squared norm. Reusing the exact degree-eighteen quartic tail and the five-support gain gives
\[
\beta_4\in[0.13417151,0.13419682],\qquad
\beta_5\in[0.16731735,0.17850044].
\]
The resulting bound on either single exterior detector block in Hilbert–Schmidt norm is \(0.03238678\). The real return of this retained detector calculation has lower endpoint \(2.43852\times10^{-7}\). The algebraic zero still satisfies the tighter link intervals, real fifth-column bounds, and detector cone. Varying its last imaginary diagonal within that cone produces real returns of both signs with modulus above \(2.78938\times10^{-9}\). The physical correction still includes the missing primary degrees and occupations. Mixed-degree coupling and detector bounds ([archive reference 252](#research-archive-252)) · Retained signed phase ([archive reference 253](#research-archive-253)) · Algebraic zero with the tighter intervals ([archive reference 254](#research-archive-254))

For the directed phase inequality, the new data give \(\sigma<2.80942\times10^{-10}\), \(\|J\|_E<3.72787\times10^{-7}\), and \(\|E_+^{1/2}R_{5,5}\|<6.40415\times10^{-9}\). It now suffices at this spectator to bound \(r\le1.50\times10^{-7}\), the shifted linear pairing in modulus by \(5\times10^{-16}\), and the combined \(E_+\)-weighted error in occupations one and three by \(8.60\times10^{-8}\). Substituting these bounds in the directed inequality gives a loss below \(2.35280\times10^{-7}\), leaving a margin above \(8.57\times10^{-9}\) for the physical compression under those three conditions. The full field excursions and the hot-band integration are additional steps for the odd Choi determinant. [Directed inequality](#measure-the-phase-of-the-retained-fifth-action) · Signed phase coefficients ([archive reference 253](#research-archive-253))

There is an exact way to bound the one-support share of the linear pairing. With \(g=E(J_1+\tfrac{a}{2b}z_{1,18})\), move the annihilator from the residual onto the detector:
\[
\left|\langle g,C_1^*(r_2-r_{2,18})\rangle\right|
\le \|P_{\le18}C_1g\|\,\varepsilon_L
+ \|P_{>18}C_1g\|\,\varepsilon_H .
\]
The other two terms in the one-support residual use the source difference \(z_1-z_{1,18}\) and the rank-two correction. In independent flat-energy replays the degree-eighteen lift has retained norm below \(2.364\times10^{-9}\) at both endpoints of the tested shift interval. The Parseval estimate for its omitted norm reaches \(1.370\times10^{-8}\). At the measured two-support tail size the omitted term still dominates this bound. A signed read of that overlap would retain information lost by taking the norms separately. The same replays put the retained-source three-support output above degree eight near \(2.14\times10^{-11}\) in the \(|E|\) norm and \(9.13\times10^{-12}\) in the \(E_+\) norm. These are finite quadrature diagnostics for the missing phase error. Flat-energy controls ([archive reference 255](#research-archive-255)) · Replay executable ([archive reference 245](#research-archive-245))

#### Enclose the cold three-support action with degree-eighteen sources

The separate three-support interval keeps degree eighteen in the incoming two- and four-support waves and evaluates the outgoing degrees through eight on the cold aperture. The imaginary cold cross moment is in \([-2.74266,-2.74139]\times10^{-15}\), and the imaginary diagonal is in \([-8.78610,-8.77775]\times10^{-16}\). The signed and unsigned moments contain both independent flat-energy controls. Using both degree-eighteen sources raises the retained phase lower bound to \(2.43980\times10^{-7}\). Three-support interval and controls ([archive reference 256](#research-archive-256)) · Joint retained phase ([archive reference 257](#research-archive-257))

On the read degrees the error from the forward term is \(P_{\le8}C_2(P_{\le18}r_2-r_{2,18})\), since creation cannot lower degree. The reverse term is \(P_{\le8}C_3^*P_{>18}r_4\). The \(-\beta_4^2z_3\) term is exact on these degrees. For any nonnegative multiplier \(W\) on the cold aperture, the two errors give
\[
\|W^{1/2}P_{\le8}(R_{5,3}-J_3)\|
\le \sqrt{3k_{W,*}}\,\varepsilon_L
 +\sqrt{4k_*\|W\|}\,\|P_{>18}r_4\|.
\]
The first term uses the measured energy-corner gain ratios, and the second uses the unweighted adjoint bound. The resulting errors are below \(4.33220\times10^{-8}\) for \(W=|E|\) and \(4.32010\times10^{-8}\) for \(W=E_+\). These bounds apply only to the output degrees through eight. The physical output above eight and the signed overlap with the retained detector still enter the full phase correction. Phase gain ratios ([archive reference 242](#research-archive-242)) · Quartic complement ([archive reference 246](#research-archive-246)) · Two-support retained error ([archive reference 251](#research-archive-251))

#### Return the omitted first creation coherently

Let \(h=18\), \(P_h=P_{\le h}\), and similarly let \(u_h=P_hu\) and \(z_{3,h}=P_hz_3\). Adjoint creation cannot raise degree, so \(P_h C_2^*z_{3,h}=C_2^*z_{3,h}\). The two-support difference can therefore be written before using a triangle inequality:
\[
r_2-r_{2,h}=C_1(z_1-z_{1,h})+
(1-P_h)C_1z_{1,h}+C_2^*(z_3-z_{3,h})-\beta_3^2(u-u_h).
\]
In \(C_1^*(r_2-r_{2,h})\), the term with the largest unweighted source radius thus has the form \(C_1^*(1-P_h)C_1z_{1,h}\). For an intermediate degree \(L>h\) sum its even Wilson coordinates in \((h,L]\) before taking the returned one-support norm. If \(V_L\) denotes this finite returned wave, then
\[
\|C_1^*(1-P_h)C_1z_{1,h}\|
\le \|V_L\|+\sqrt{2k_*}\,\|(1-P_L)C_1z_{1,h}\|.
\]
The second term uses the full auxiliary Parseval gain minus the auxiliary odd mass through \(L\) and the physical even head through \(L\). For two supports the physical even squared mass is twice its auxiliary mass, and the physical odd mass vanishes. On two flat-energy meshes, \(L=30\) gives \(\|V_L\|\simeq2.148\times10^{-9}\) and the Parseval estimate for the remaining creation norm is about \(1.17\times10^{-9}\). The interval evaluation encloses these by \(\|V_{30}\|^2<4.94903\times10^{-17}\) and \(\|(1-P_{30})C_1z_{1,18}\|<4.15161\times10^{-9}\). Its full coherent return is below \(9.81403\times10^{-9}\). The join includes the third-source tail, the anchor difference and the rank-two correction. It gives
\[
\|R_{5,1}-J_1\|<2.42231\times10^{-8},\qquad
\||E|^{1/2}(R_{5,1}-J_1)\|<1.47969\times10^{-8}.
\]
These bounds narrow the physical fifth link to \([0.16778224,0.17805660]\) and raise the retained phase lower endpoint to \(2.49616\times10^{-7}\). The shifted pairings and the remaining three-support action still enter the physical compression sign. Coherent interval and controls ([archive reference 258](#research-archive-258)) · Physical one-support error ([archive reference 259](#research-archive-259)) · Updated fifth link ([archive reference 260](#research-archive-260)) · Updated retained phase ([archive reference 261](#research-archive-261))

The interval kernel can precompute the squared labels and their hyperbolic cosines. Off the diagonal,
\[
G_1(t,x)=\frac{2\pi^2(t^2-x^2)}{\cosh(2\pi t)-\cosh(2\pi x)}.
\]
The original product of the two gamma legs handles the diagonal and any pair whose denominator interval contains zero. Both constructions overlap entrywise on a 601-node test, including overlapping labels at zero. In the local test, constructing that kernel took \(0.101\) seconds with the divided difference and \(0.404\) seconds with the gamma legs. The degree-zero to degree-two coherent-return smoke has the same output intervals in both implementations and contains both independent quadrature values. Shared interval kernel ([archive reference 187](#research-archive-187))

#### Bound the linear phase error on the retained detector directions

Keep the same degree \(h\) for the incoming two- and four-support waves and the outgoing three-support trial. For occupation \(i=1,3\) set \(g_i(\theta)=E(J_i+\theta z_{i,h})\) and \(\theta=a/(2b)\). The norm of this affine function is convex, so the larger norm at two enclosing shifts bounds it throughout the interval. The squared norm uses the analytic continuation of the prepared imaginary multiplier squared. On the real cold labels the multiplier preparation error adds at most \(\|E-E_{\rm prep}\|\,\|J_i+\theta z_{i,h}\|_{\rm cold}\). The degree-two controls check both endpoints against independent flat-energy quadrature. On the degree-eighteen replays, the endpoint norm maxima are about \(2.23\times10^{-8}\) and \(4.71\times10^{-9}\) at shifts \(-0.068,-0.034\). Interval direction read ([archive reference 193](#research-archive-193))

The degree-eighteen one-support interval bounds the two endpoint norms by \(1.77767\times10^{-8}\) and \(2.23032\times10^{-8}\), containing both flat-energy controls. With the coherent return this gives a one-support linear pairing below \(5.403\times10^{-16}\) in modulus. The combined full three-support direction and auxiliary-gain run reached its time limit before printing an interval. The degree-eight three-support receipt supplies the data for the projected nonzero proof below. One-support phase intervals ([archive reference 262](#research-archive-262))

Since the detector preserves primary degree, the third direction couples only to the retained part of the error. If \(U_i\) bounds \(\|g_i(\theta)\|\), the full linear term obeys
\[
|\langle E(J+\theta z_h),e_R\rangle|
\le U_1\|R_{5,1}-J_1\|
+U_3\bigl(\sqrt{3k_*}\,\varepsilon_L+\sqrt{4k_*}\,\|P_{>h}r_4\|\bigr).
\]
For the quadratic phase error, expand the three-support difference as
\[
R_{5,3}-J_3
= C_2(r_2-r_{2,h})+C_3^*P_{>h}r_4
  -\beta_4^2P_{>h}z_3+P_{>h}C_2r_{2,h}.
\]
The first term uses the full \(W\)-weighted creation gain for \(W=|E|\) or \(E_+\). The last term uses the \(D\)-weighted auxiliary complement on the matched degree \(h\), transferred by \(W\le\nu D\). The two intermediate terms use the quartic norm tail and the known source detector tail. With the coherent one-support return and five-support gain, the orthogonality of the three occupations supplies both residual norms in the signed phase inequality. The join reports the physical compression sign at this spectator when these measurements suffice. Matched physical phase join ([archive reference 263](#research-archive-263))

#### Reuse the coherent source error in the fourth detector diagonal

Apply the positive \(D\) form to the degree-eighteen two-support residual. The retained error is
\[
\|D^{1/2}(P_{\le18}r_2-r_{2,18})\|
\le\sqrt{2k_{D,*}}\|z_1-z_{1,18}\|
+\sqrt{3k_*\|D\|}\|P_{>18}z_3\|
<1.42698\times10^{-8}.
\]
The omitted degrees also charge the first-creation \(D\) tail and \(\beta_3^2D^{1/2}(u-u_{18})\), giving a full omitted norm below \(1.55522\times10^{-8}\). The real diagonal adds the orthogonal retained and omitted masses under \(-D\). The imaginary error uses \(|E|\le\nu D\) on the same retained expansion and omitted quadratic form. After adding the complete four-support contribution and dividing by \((\gamma\beta_3\beta_4)^2\), the physical diagonal obeys
\[
\Re F_{44}\in[-7.97315,-7.20803]\times10^{-6},\qquad
\Im F_{44}\in[-1.31037,-0.72724]\times10^{-6}.
\]
The known real part of the six-vector contraction has lower endpoint \(2.67563\times10^{-7}\), and including the retained fifth-action phase raises the lower endpoint to \(3.57273\times10^{-7}\). The physical fifth-action correction remains a separate term. Fourth diagonal enclosure ([archive reference 264](#research-archive-264)) · Recomputed retained phase ([archive reference 265](#research-archive-265))

#### Certify a nonzero physical six-vector return at the calibrated label

Take \(\rho=0.749079\) and read \(S=\Re v_6-\rho\Im v_6\). The even coefficient positions use \(\Re F-\rho\Im F\), and the odd positions use \(\Im F+\rho\Re F\). This follows because the corresponding field coefficients are respectively real and imaginary. With \(D=-\Re F\), \(E=\Im F\), and the measured \(|E|\le\nu D\) where \(\nu<\rho\), the odd positions therefore use the nonpositive form \(-W\) with \(W=\rho D-E\ge0\). The regularized cold multiplier on 2048 cells gives \(\|W\|<0.12589742\). Cold sector enclosure ([archive reference 204](#research-archive-204)) · Projected coefficients ([archive reference 266](#research-archive-266))

Use the degree-eighteen one-support trial and the degree-eight three-support output from degree-eighteen sources. In the two remaining odd entries, the cross coefficient \(a\) is positive and the diagonal coefficient \(b\) is negative as in the real projection. Put \(\theta=a/(2b)\) and \(e_R=R_5-J\). The physical-minus-retained correction from these two entries is
\[
\begin{aligned}
-2b\langle W(J+\theta z_h),e_R\rangle
-b\langle e_R,We_R\rangle
-a\langle z-z_h,WR_5\rangle .
\end{aligned}
\]
The middle term is nonnegative. The linear term in occupation three sees only degrees through eight. Bound the two detector directions by \(\|W u\|^2\le\|W\|\langle u,Wu\rangle\) with \(u=J_i+\theta z_{i,h}\), and evaluate the positive quadratic at the two ends of the interval for \(\theta\). The one-support source norm uses the exact one-support numerator and its source error. The full physical three-support source form bounds the retained one by positivity and invariance of primary degree. The resulting direction norms are below \(1.02486\times10^{-7}\) and \(2.44191\times10^{-8}\). The complete one-support error and the retained three-support error then bound the linear pairing by \(4.60218\times10^{-15}\). For the last term, apply Cauchy–Schwarz for \(W\) and use \(W\le(\rho+\nu)D\) with the full fifth-action \(D\) norm. Coherent physical error ([archive reference 259](#research-archive-259)) · Full fifth-action detector norm ([archive reference 260](#research-archive-260)) · Projected phase join ([archive reference 267](#research-archive-267))

The retained lower bound is \(3.78253\times10^{-7}\), with a total physical correction below \(2.54018\times10^{-7}\). At \(s=3.76560749436164\) this gives
\[
\Re v_6-0.749079\Im v_6>1.24235\times10^{-7},\qquad
|v_6|>9.94327\times10^{-8}.
\]
The same six-dimensional span gives a certificate for the original compressed field. Let \(T_0=Py_sP\) and \(T=P\widetilde y_sP\); put \(\eta=\|e\|\) for the rank-two correction. Then \(\|T_0-T\|\le\eta\), \(\|T_0\|\le1\) and \(\|T\|\le1+\eta\). The difference in the two-sided Hilbert–Schmidt generators has norm at most \((2+\eta)\eta\). A unitary Duhamel bound charges the detector by at most \(\lambda(2+\eta)\eta\|PFP\|_2\). Its interval is below \(2.712\times10^{-12}\), so the original compressed return on this span still has modulus above \(9.9429\times10^{-8}\). The full field exterior and a quantitative integral over the original hot bands remain open for the odd Choi determinant. Physical projected interval ([archive reference 268](#research-archive-268)) · Original-field compression interval ([archive reference 269](#research-archive-269))

#### Bound the coupling out of the six-vector span

The uniform positive degree-zero chain gives a six-support component of \(\widetilde y_s^6\Omega_s\) with norm above \(2.41757\times10^{-8}\). Every earlier cyclic vector has at most five supports, so this component equals the same projection of \((\beta_1\cdots\beta_6)q_6\). At the fixed label, \(\beta_1\cdots\beta_5=\gamma\beta_3\beta_4\beta_5<3.69904\times10^{-5}\) by the refined links. Consequently the coupling to the exterior satisfies \(\|Q\widetilde y_sP\|=\beta_6>6.53568\times10^{-4}\). Positive degree-zero paths ([archive reference 182](#research-archive-182)) · First two links ([archive reference 167](#research-archive-167)) · Refined occupied links ([archive reference 260](#research-archive-260))

At the measured link midpoints the exact time-moment calculation gives a last-row linear weight below \(19.07346\). With the current detector cross-block bound, the corresponding unsigned estimate has an allowance of \(1.19795\beta_6\) for the linear crossing alone. Even at the lower endpoint for \(\beta_6\), this allowance is about \(7.83\times10^{-4}\) on the midpoint trial. This comparison locates the next constraint in the signed exterior evolution or in a longer certified cyclic span. [Time-moment bound](#integrate-the-cyclic-time-defect-by-exact-polynomial-moments) · Full detector norm ([archive reference 260](#research-archive-260))

#### Read the hot-band magnitude through a fixed complex trial

Let \(\chi(s)\) be the degree-eleven interpolation of the recorded complex vacuum amplitudes at the twelve nodes in each original hot band from the 144-node, degree-twenty, cap-four run. The three interpolations use the recorded decimal values as exact inputs and vanish outside the hot bands. Enclose the continuum norm using Gauss quadrature for their squared real and imaginary polynomials against \(G(s)d\mu(s)\). On each Bernstein ellipse with parameter two the scaled interpolation coordinate has modulus at most \(5/4\), so the absolute coefficient sum with powers of \(5/4\) bounds the squared-modulus polynomial's analytic continuation. The resulting norm is \(\|\chi\|_G=0.02731553930444596\) to the displayed precision. Frozen trial and holdouts ([archive reference 270](#research-archive-270)) · Norm executable ([archive reference 271](#research-archive-271))

For the original field, Cauchy–Schwarz gives the sufficient single read
\[
W\ge\frac{|I|}{\|\chi\|_G},\qquad
I=\int G(s)\overline{\chi(s)}v(s)\,d\mu(s)
=\left\langle (G\chi)(\sqrt{12H_R}),\Phi_{-\lambda}(f^*)\right\rangle_2 .
\]
The last identity uses the vacuum-sector diagonal of the standard trace representation. An interval \(|I|>2.88480\times10^{-4}\) would suffice for the physical odd determinant at the original energy corner. With the degree-sixty rank correction on the field, the same test on the corrected fibre amplitude has the sufficient threshold \(2.95518\times10^{-4}\). This uses the existing uniform correction already charged in the weighted amplitude estimate. [Physical vacuum population threshold](#certify-a-hot-vacuum-return-from-one-field-history) · [Refined rank-two charge](#use-the-sign-of-the-full-cold-multiplier-to-bound-the-fourth-diagonal)

Across the original five native frames and the two joint refinements, the modulus of the normalized pairing is in \([0.0242478,0.0570981]\) to the shown precision. The complex phases vary across the frames. The degree-twenty-four refinement is the smallest response, about \(6.62342\times10^{-4}\) before normalizing. A physical enclosure at that trial value would have about \(3.66\times10^{-4}\) of numerator error available under the corrected threshold. The exact unweighted trace norm of \(G\chi\) is below \(0.024349862\). Thus the scalar pairing error from a continuum state trial with \(L^2\) radius \(0.015\) would be below \(3.653\times10^{-4}\). Verifying such a trial or directly integrating the signed propagation error remains open. Original finite controls ([archive reference 151](#research-archive-151)) · Joint refinements ([archive reference 158](#research-archive-158)) · Complex pairing data ([archive reference 270](#research-archive-270))

The constant Taylor term vanishes by the disjoint apertures. The first term of \(I\) uses \(-i\lambda y f^*y\). Insert the degree-eleven trial into the signed hot quadrature for the exact one-particle return, using its coefficient bound on the outer ellipse and \(\|G\chi\|_2\) for the seed error. The term is enclosed around \(-3.03914367419\times10^{-5}+7.86694195682\times10^{-6}i\), with modulus below \(3.139312351\times10^{-5}\). Independent 96- and 160-node quadratures lie inside both intervals. The sufficient full pairing threshold leaves the higher field words to be read jointly. Signed first-word interval and controls ([archive reference 272](#research-archive-272))

In the second term the vacuum part of \(y_s^2\Omega_s\) stays at the hot label and gives zero against the cold multiplier. For the two-support part, square the degree-sixty Gaussian Wilson surrogate, including every even outgoing degree, and integrate its contraction with \(f^*\) and the frozen trial. The surrogate has a uniform physical action error below \(2.898\times10^{-13}\). The cold norm of the physical second action is bounded by \(\sqrt{2k_{\rm cold,*}k_*e^{-b(3.55)^2}}<0.061527997\), which enters the source error for this quadratic read. Nested Arb quadrature gives
\[
\Re I_2\in[7.74187,8.13237]\times10^{-6},\qquad
\Im I_2\in[2.76858,2.80764]\times10^{-5}.
\]
Both independent virtual-energy Wilson integrations are contained. Adding the first interval gives \(|I_1+I_2|<4.25\times10^{-5}\). For this hot-band comparison to reach its sufficient threshold, the contribution from orders three and higher must exceed \(2.4598\times10^{-4}\) in modulus. Uniform Gaussian action error ([archive reference 154](#research-archive-154)) · Quadratic interval and controls ([archive reference 273](#research-archive-273))

For the full complex read, use the one-axis Chebyshev expansion of the opening with \(N=132\) and ellipse parameter two. Since \(\lambda<109\), the scalar omitted part is at most
\[
4\|G\chi\|_2\,e^{81.75}2^{-133}<2.852\times10^{-6}.
\]
The retained terms can be traced directly as \(\tau(\overline{G\chi}\,T_n(y)f^*b_n(y))\), using the hot and cold spectral apertures on the two adjacent factors. The remaining computation needs certified actions of those polynomial and Bessel factors on the physical field. [One-axis remainder proof](#trace-the-dark-population-one-boundary-fibre-at-a-time)

#### Use the full hot-band population of the saved two-sided trials

Embed both saved degree-twelve vacuum endpoints in their continuous Legendre cardinal bases. The complex vacuum pairing is then a piecewise integral of the frozen test polynomial, the conjugated vacuum cardinal polynomial and \(\sqrt{d\mu/ds}\). The analytic root on the hot panels gives an interval quadrature. The 55- and 77-node states give moduli \(6.35989\times10^{-5}\) and \(6.20821\times10^{-5}\). The previous one-fibre controls gave a larger modulus for the same test. The amplitude of this vacuum-only comparison is sensitive to the projected field representation. Saved two-sided pairings ([archive reference 274](#research-archive-274)) · One-fibre comparisons ([archive reference 270](#research-archive-270))

The full outgoing band projector retains all support occupations. Use the exact cardinal Gram of the right energy label and orthogonality in the left energy and primary coordinates. Each clipped panel requires only enough Gauss nodes to integrate a polynomial of degree \(2(p-1)\), where \(p\) is the panel's node count. The interval middle-band trial masses for the same two states are \(0.0263485855040863\) and \(0.0263380141556429\) to the precision shown. The three band intervals agree with the earlier floating-point checks at the level of \(2\times10^{-15}\). Exact band masses ([archive reference 274](#research-archive-274)) · Earlier saved-history control ([archive reference 132](#research-archive-132))

For \(B=[3.70,3.85]\), let \(\psi_C\) be the exact opened state at the original energy corner \(C=35\) and \(\widehat\psi\) the saved 77-node trial. The complete band condition follows from
\[
M_B\ge\left(\|P_B\widehat\psi\|-\|P_B(\psi_C-\widehat\psi)\|\right)_+^2-2\Lambda_{35}^2 .
\]
Using \(\Lambda_{35}^2<2.487\times10^{-7}\), a projected state error of at most \(0.1517\) would give \(M_B>0.00011164\), above the sufficient physical threshold \(0.000111028\). For a scalar certificate, put \(\zeta=P_B\widehat\psi\). Cauchy–Schwarz shows that a signed read with \(\operatorname{Re}\langle\zeta,\psi_C\rangle>0.001714\) is sufficient. Both conditions still require continuum propagation of the physical state. Energy-exit constant ([archive reference 29](#research-archive-29)) · [Current odd determinant threshold](#weight-the-bessel-bank-by-the-gaussian-field-moments)

#### Prepare the exact terminal for the full band comparison

Split the 77-node energy panels at \(3.70\) and \(3.85\), keeping seven Gauss nodes per panel. Evaluating each old normalized cardinal at the 91 new nodes and multiplying by the square root of its new quadrature weight gives a lift \(L\). Since the product of two old cardinals is polynomial on every new panel, Gauss exactness proves \(L^{\mathsf T}L=I\). In occupied sectors lift the left and right energy legs separately. The seven right rows of \(L\) in the band apply \(P_B\) exactly to the continuum trial. The saved split-panel terminal has squared norm in \([0.026338014155642915,0.026338014155642922]\), and the binary64 archive differs from it by less than \(7.70\times10^{-18}\) in \(L^2\). Terminal and content address ([archive reference 275](#research-archive-275)) · Interval lift executable ([archive reference 276](#research-archive-276))

Let \(K_C\) be the time-one skew-adjoint opening generator at the energy corner and \(U_C(t)=e^{tK_C}\). For a backward trial \(\xi(t)\) ending near \(\zeta\), put \(r_\xi(t)=\dot\xi(t)-K_C\xi(t)\). Differentiating the inner product with the exact forward state gives
\[
\langle\zeta,\psi_C\rangle
=\langle\xi(0),\eta\rangle
+\langle\zeta-\xi(1),\psi_C\rangle
+\int_0^1\langle r_\xi(t),U_C(t)\eta\rangle\,dt .
\]
The exact Gaussian seed supplies the launch pairing in the same cold spectral cardinals. The terminal error is the preparation charge plus the solver's endpoint difference. A signed interval for the residual pairing can then be used directly at the \(0.001714\) threshold. [Existing signed Duhamel method](#integrate-the-cyclic-time-defect-by-exact-polynomial-moments)

For a true Galerkin projection \(P\) containing the rounded terminal, the propagation error in this scalar has a second-order bound. Write \(f(t)=e^{tPK_CP}P\eta\) and \(\xi(t)=e^{(t-1)PK_CP}\zeta\), with the exact lifted terminal in \(P\). With \(Q=I-P\), both forcing terms lie in \(Q\), and the exact backward identity reduces to
\[
\langle\zeta,\psi_C\rangle-\langle\xi(0),\eta\rangle
=-\int_0^1\langle QK_C\xi(t),U_C(t)Q\eta\rangle\,dt
-\int_0^1\!\int_0^t
\langle QK_C\xi(t),U_C(t-s)QK_C f(s)\rangle\,ds\,dt .
\]
In particular, if \(A=\|QK_C\xi\|_{L^2_t}\) and \(F=\|QK_C f\|_{L^2_t}\), the scalar charge is at most \(A\|Q\eta\|+(2/\pi)AF\). The constant is the exact norm of the Volterra integration operator on the unit interval. When the histories come from a quadrature generator, also integrate the signed within-span defect and include it in the forward and backward residual norms. The quadratic bound allows a physical residual certificate to keep the two launch directions and use their overlap. Volterra bound and continuum residual records ([archive reference 277](#research-archive-277))

The original cold length Gaussian can be projected directly into the exact vacuum cardinals. On each cold subpanel, bound the analytic seed and the cardinal polynomial on the parameter-two ellipse, including the free clock phase. The Gauss rule encloses the vacuum coefficients with a combined quadrature radius below \(4.71\times10^{-23}\). The separate full-Bessel and length-transform error is below \(5.40\times10^{-18}\) in \(L^2\). Because the exact seed is normalized and the cardinals are orthonormal, subtracting the squared coefficient norm from one gives
\[
\|Q\eta\|\in[0.00006545950871646867,0.0000654595088813536].
\]
On this mesh the retained exact coefficients differ from normalized point samples by at most \(1.273537\times10^{-5}\). In a signed test the projected seed can be included directly, leaving only the orthogonal remainder in the launch charge. Gaussian projection and coefficients ([archive reference 278](#research-archive-278)) · Gaussian projection executable ([archive reference 279](#research-archive-279))

#### Use positivity outside the energy corner in the band lower bound

Write \(P_C\) for the physical projection retaining each boundary energy through \(C\), and \(\psi\) for the uncompressed opened state. The seed lies in \(P_C\) for every \(C\ge0.58\). The exit-and-return estimate gives \(\|P_C\psi-\psi_C\|\le\Lambda_C^2/2\). Since the right-band projection commutes with \(P_C\), the exterior state contributes a nonnegative population. For \(\zeta_C=P_C\zeta\) this gives
\[
M_B=\|P_B\psi\|^2
\ge
\left[\frac{\operatorname{Re}\langle\zeta_C,\psi_C\rangle}{\|\zeta_C\|}
-\frac{\Lambda_C^2}{2}\right]_+^{\!2}.
\]
Here the first step keeps the interior band norm and the second reads it against the unit vector \(\zeta_C/\|\zeta_C\|\). This permits smaller two-boundary energy corners whenever the resulting amplitude allowance clears the same physical population threshold. The even-block comparison uses a different, signed observable. Exit-and-return estimate ([archive reference 135](#research-archive-135)) · Calibrated exit bounds ([archive reference 29](#research-archive-29))

Exact cardinal restrictions of the same archived trial give the following sufficient scalar targets. The projections charge the physical cutoff on both energy labels. At \(C\le24\) the exit bound uses the fifth golden heat split \(\eta=.45\varphi^{-5}\). Starting from \(\Lambda_{24}^2<0.002458\), multiply by \(e^{2(.45-\eta)(24-C)}\). The restriction also reproduces the original terminal hash at \(C=35\).

| Energy corner \(C\) | Upper bound on \(\|\zeta-\zeta_C\|\) | Sufficient lower bound on \(\operatorname{Re}\langle\zeta_C,\psi_C\rangle\) |
| ---: | ---: | ---: |
| 20 | \(4.319\times10^{-6}\) | \(0.00698631\) |
| 21 | \(2.679\times10^{-6}\) | \(0.00403656\) |
| 24 | \(6.326\times10^{-7}\) | \(0.00190951\) |
| 35 | zero | \(0.00171007\) |

The \(C=24\) basis has 84 energy nodes. Its sufficient read is about \(2.0\times10^{-4}\) higher than the \(C=35\) target while removing the largest exterior labels from the propagation. These targets depend on a physical opening overlap at the chosen corner. Exact restrictions, thresholds and content addresses ([archive reference 280](#research-archive-280))

#### Enclose the launch of the backward band trial

Propagate the rounded \(C=35\) band terminal backward in the finite split-panel solver and interpret the resulting 38 time modes as exact binary coefficients in the physical cardinals. Evaluate their vacuum coefficients at time zero using interval complex exponentials. Pair them with the enclosed Gaussian projection. The nonvacuum coordinates pair to zero, and the exact Gaussian transformation error is charged by Cauchy–Schwarz. This gives
\[
\operatorname{Re}\langle\xi(0),\eta\rangle
\in[0.02633768557388886,0.026337685573888867] .
\]
The finite quadrature-generator residual is about \(1.53\times10^{-14}\). An independent interval reconstruction checks all 339,612 active coordinates of the tape at \(t=1\). Orthogonality of the cardinals makes their squared errors add. Including the rounded archive's preparation charge gives \(\|\zeta-\xi(1)\|<9.341\times10^{-17}\). The continuum proof still needs the signed residual of these same modes under \(K_C\). A downward physical propagation correction of at most \(0.02462760\) would clear the sharper \(C=35\) threshold. Exact signed launch and backward tape receipt ([archive reference 281](#research-archive-281)) · Interval terminal reconstruction ([archive reference 282](#research-archive-282)) · Native tape executable ([archive reference 283](#research-archive-283)) · Exact Gaussian pairing ([archive reference 279](#research-archive-279))

The independent forward tape gives the same native complex overlap within \(1.8\times10^{-15}\). Its exact retained launch differs from \(P\eta\) by less than \(7.672\times10^{-16}\), with the separate orthogonal launch norm below \(6.5460\times10^{-5}\). In the same energy quadrature, opening the degree-13 and degree-14 primaries and the support-six sector gives sampled outward \(L^2_t\) currents \(2.58454\) forward and \(0.109081\) backward. The corresponding unsigned Volterra expression is about \(0.1795\), already larger than the allowed correction. These measurements locate the large primary current on the forward history and motivate evaluating its signed return. Forward orbit ([archive reference 284](#research-archive-284)) · Exact forward launch reconstruction ([archive reference 285](#research-archive-285)) · Sampled outward currents ([archive reference 286](#research-archive-286))

For the signed within-span term, write the archived modes as \(F_j\) and \(Z_i\). The generator pairing has the exact factorization
\[
\langle Z_i,K_C F_j\rangle
=-igA\langle X_L Z_i,X_R F_j\rangle .
\]
The signed time integral multiplies it by \(\bar b_i a_j e^{-i(D_i+E_j)/2}\operatorname{sinc}((D_i-E_j)/2)\). Thus two single-field actions suffice for each cross entry. In a common auxiliary finite basis, the omitted cross pairing is bounded by the geometric mean of the two omitted squared norms. On the vacuum-to-vacuum block the separate exact 109-clock quadrature in the panel cardinals gives the signed correction to the exact collocated coefficients in \([-1.87895,-1.87372]\times10^{-13}\) for the real part. This certifies the continuum Galerkin correction on that block only. The occupied blocks and propagation into their omitted sectors remain to be enclosed. Physical vacuum block and signed correction ([archive reference 287](#research-archive-287)) · Interval executable ([archive reference 288](#research-archive-288))

#### Use the full three-band detector gain

On \([3.55,4.00]\) the effective gain is at least \(4.2651162990\times10^{-10}\). With the previous \(q,c\) bounds and adverse contribution below \(1.660\times10^{-21}\), a physical population above \(0.000174617\) over this union proves the odd determinant positive. This follows from \(2p\ge(g_B M_B-1.660\times10^{-21})_+\). The \(C=24\) projection of the wider terminal has exact squared norm \(0.0790100301074102\) to the shown precision. Its sufficient signed threshold is \(0.00405982\), and a projected continuum state error at most \(0.2666\) would also suffice. For the 84-node finite backward history, the real pairing with the exact Gaussian is enclosed in \([0.07900981501337333,0.07900981501337337]\). The exact terminal mismatch has norm below \(1.781\times10^{-16}\), leaving roughly \(0.07495\) for the signed physical propagation correction. Physical gain ([archive reference 133](#research-archive-133)) · Wider terminal, bounds and exact launch ([archive reference 289](#research-archive-289)) · Exact terminal mismatch ([archive reference 290](#research-archive-290))

#### Use the reciprocal of Bob's full band gain

Let \(u\) be the exact opened vacuum at the original calibration, and \(u_C\) its exact two-boundary energy compression. In the positive-gain region choose disjoint right energy bands \(B_j\) with physical effective gains bounded below by \(g_j>0\). The same Bob estimate gives \(2p\ge\sum_j g_j\|\boldsymbol1_{B_j}u\|^2-\epsilon_{\rm hot}\). This uses the sign of the lab remainder on the full stated aperture and charges its adverse tail once. Write \(G=\sum_j g_j\boldsymbol1_{B_j}\), and let \(\zeta\) be any physical trial supported on these bands and inside the corner. Since \(G\) commutes with the energy projection, a signed read \(L=\operatorname{Re}\langle\zeta,u_C\rangle\) gives
\[
 \sum_j g_j\|\boldsymbol1_{B_j}u\|^2
 \ \ge\
 \frac{[L-\tfrac12\Lambda_C^2\|\zeta\|]_+^2}
      {\langle\zeta,G^{-1}\zeta\rangle}.
\]
The denominator uses the inverse only on the selected bands. To prove the bound, first retain the positive part of the population inside the corner. Apply Cauchy–Schwarz to \(G^{-1/2}\zeta\) and \(G^{1/2}P_Cu\), and use \(\|P_Cu-u_C\|\le\Lambda_C^2/2\) on the signed overlap. A lower overlap exceeding \(\|\zeta\|_{G^{-1}}\sqrt{2\bar c^2/\underline q+\epsilon_{\rm hot}}+\tfrac12\Lambda_C^2\|\zeta\|\) suffices for the odd determinant to be strictly positive. [Detector gain and relative remainder](#charge-the-dark-port-lab-remainder-to-the-same-vacuum) · [Positive corner transfer](#use-positivity-outside-the-energy-corner-in-the-band-lower-bound)

The optimal linear test against a frozen reference packet \(f\) has a closed form. Project \(f\), restricted to the measured bands, onto the ellipsoid \(\langle v,Gv\rangle\le a\) with \(a=2\bar c^2/\underline q+\epsilon_{\rm hot}\). If \(f\) lies outside it, the nearest point is \(v=(I+tG)^{-1}f\), where \(t>0\) solves \(\langle v,Gv\rangle=a\). Indeed \(f-v=tGv\), and the hyperplane normal to \(Gv\) supports the ellipsoid at \(v\). The residual \(\zeta=f-v\) is therefore the unit-normal direction after division by its norm. It maximizes the normalized signed margin \((\operatorname{Re}\langle\zeta,f\rangle-\sqrt{a}\|\zeta\|_{G^{-1}})/\|\zeta\|\). A rounded choice of \(t\) is sufficient because the tested inequality holds for every frozen \(\zeta\). One contiguous band with unit weight gives a companion trial for a smaller energy basis.

The reciprocal norm is also a real heat integral. For any fixed gain unit \(g_*>0\), put \(\widehat G=G/g_*\). On the selected support,
\[
 \langle\zeta,\widehat G^{-1}\zeta\rangle
 =\int_0^\infty\langle\zeta,e^{-r\widehat G}\zeta\rangle\,dr
 =\sum_{j\in\mathbb Z}\frac{\rho^j}{109}
  \int_1^\rho\langle\zeta,e^{-(\rho^j/109)s\widehat G}\zeta\rangle\,ds,
 \qquad \rho=\varphi^2 .
\]
The first equality is the radial Gamma integral at exponent one. The second uses the logarithmic coordinate and unfolding from the Golden Bridge appendix on this positive detector measure. In the step-gain implementation the contribution of each shell is the evaluated difference of two exponentials divided by its real gain. The omitted low- and high-heat pieces can be bounded separately by positive integrals. The signed quantum overlap is linear in the complex trial. Its real part is the polarization of \(\|u_C+\zeta\|^2\) and \(\|u_C-\zeta\|^2\), so the heat integral only supplies its noise-weighted norm and the interference read supplies its phase. The real dilation ratios are tagged on the two compatible roots of \(z^2-3z+1=0\) modulo \(109^e\). The real integrands use the real \(\rho\), and residues address the shells. [Golden logarithmic and radial integral, Appendix A](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover) · [Signed polarization](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/observer-methods-supplement.md#67-quantum-instruments-and-the-golden-fourier-qubit) · Exact cardinal and heat calculation ([archive reference 291](#research-archive-291))

The interval replay certifies the lower gain on 65 label cells from \(3.00\) to \(6.25\), using the original three Bob pulses and both physical taper edges. It then integrates the stored 77-node state exactly against each clipped band in the continuous energy cardinals. At \(C=24\) the old three-band mass interval is reproduced to all displayed digits. The gain-weighted trial and a unit-weight companion on \([3.15,5.00]\) give the following budgets. A normalized allowance is the scalar margin divided by the terminal norm.

| Trial at \(C=24\) | Frozen scalar read | Sufficient physical corner read | Scalar allowance | Normalized allowance |
| --- | ---: | ---: | ---: | ---: |
| Original \([3.55,4.00]\) band and its minimum gain | 0.07901003 | 0.00405982 | 0.0749502 | 0.266644 |
| Companion \([3.15,5.00]\) band and the cellwise gain | 0.29517050 | 0.03532336 | 0.2598471 | 0.478279 |
| Optimized gain-weighted trial | 0.27681494 | 0.02679496 | 0.2500199 | 0.499405 |

The original three-band control uses the largest of the two previously reported adverse-tail conventions. On both golden roots the 84 heat endpoints have only 54 distinct addresses in the first digit and all 84 through two digits. The omitted low-heat integral for the weighted trial is below \(2.064\times10^{-18}\), and the full heat and direct inverse norms enclose the same value \(6.17303864686164\) to the shown precision in the gain unit \(6.7079\times10^{-10}\). At \(C=20\), the wider companion and optimized trial retain normalized allowances above \(0.44699\) and \(0.46812\), including the larger energy-exit charge. These are budgets against a fixed trial. The physical propagated overlaps must still be bounded before using them for a partial-transpose sign. Certified gains, exact trial masses and both golden branches ([archive reference 292](#research-archive-292))

On the 84-node \(C=24\) companion mesh, the finite forward and backward reads agree in complex norm to \(1.04\times10^{-14}\). The backward trial's overlap with the exact cold Gaussian has real interval \([0.2951702497210102,0.2951702497210103]\). The full cardinal reconstruction charges less than \(3.074\times10^{-16}\) for its terminal error. The available downward propagation allowance before the terminal charge is \(0.2598468962\). The base-109 contour calculation encloses the signed real vacuum-to-vacuum correction on these two tapes in \([-1.21524,-1.21196]\times10^{-12}\). The continuum calculation still needs the occupied within-span terms and the actual omitted-primary and support return. Companion tapes, exact launch and vacuum correction ([archive reference 293](#research-archive-293))

The outward part of the adjoint defect admits a capped return bound. Let \(P\) contain both lifted trial histories, \(Q=I-P\), \(r_f=K_C f-\dot f\), and \(r_\xi=\dot\xi-K_C\xi\). For the normalized physical forward state \(u(t)\),
\[
\|Q u(t)\|\le\min\left(1,\|\eta-f(0)\|+\int_0^t\|r_f(s)\|\,ds\right).
\]
This follows by projecting the unitary variation of constants about \(f\). On time cell \(i\) of length \(h_i\), put \(A_i=\|Q r_\xi\|_{L^2(i)}\), \(F_i=\|r_f\|_{L^2(i)}\), and \(b_i=\|\eta-f(0)\|+\sum_{j<i}\sqrt{h_j}F_j\). The outward error in the scalar backward read is then at most
\[
\sum_i A_i\left[\int_0^{h_i}\min(1,b_i+\sqrt{s}F_i)^2\,ds\right]^{1/2}.
\]
The scalar integral is elementary on either side of the crossing \((1-b_i)_+^2/F_i^2\). The separate within-span term consists of its signed pairing with \(f\) and an error using \(P r_\xi\) against \(P u-f\). The two finite companion tapes give outward \(L^2\) currents \(2.59892\) forward and \(1.04268\) backward when opening primaries through degree fourteen and support through six at fixed energy quadrature. Their sampled global Volterra and capped estimates are \(1.7252\) and \(0.9494\), respectively, above the \(0.25985\) budget. The wider band retains more signal in the overlap while driving a larger missing-sector current on its adjoint. These comparisons are finite diagnostics. The physical sign needs a signed return enclosure or a terminal selected using both its gain and its adjoint current. [Earlier Volterra comparison](#prepare-the-exact-terminal-for-the-full-band-comparison) · Matched halo, cells and example charges ([archive reference 293](#research-archive-293))

#### Integrate the signed return from the enlarged opening

On the same energy mesh, let \(P\le B\) denote two nested matter projections and \(Q=B-P\) their difference. The normal-ordered generator satisfies \(P K_B P=K_P\). The scalar radial term acts separately on each primary. In an annihilate–create term the intermediate degree and occupation are at most those of the incoming state. With two creations they are at most those of the outgoing state, and with two annihilations they are at most those of the incoming state. Thus every intermediate needed for a retained matrix element lies within the smaller matter cutoffs. The matter parity restriction applies to the external evolving state, with the odd intermediates retained inside the generator.

Use the same launch \(\eta_P\) and terminal \(\zeta_P\) in both calculations. Let \(\xi_P(t)=e^{(t-1)K_P}\zeta_P\) and \(u_B(t)=e^{tK_B}\eta_P\). Differentiating \(\langle\xi_P(t),u_B(t)\rangle\) and using skew-adjointness gives the signed return identity
\[
 \langle\zeta_P,u_B(1)\rangle-\langle\zeta_P,e^{K_P}\eta_P\rangle
 =\int_0^1\langle -QK_B\xi_P(t),Qu_B(t)\rangle\,dt .
\]
Only the outward adjoint amplitude and the actual forward amplitude on the same added coordinates enter. There is a separate phase-sensitive contribution on each additional primary and occupation sector.

For a backward mode with energy \(E_i\) and a forward mode with energy \(\omega_j\), the integrated time factor on \([a,b]\) is
\[
 (b-a)e^{-iE_i+i(E_i-\omega_j)(a+b)/2}
 \operatorname{sinc}\!\left((b-a)(E_i-\omega_j)/2\right).
\]
Using \(t=\rho^j s/109\) on successive time shells is the finite-interval form of the logarithmic unfolding in the Golden Bridge appendix. Each shell integrates the complex character on its real interval. The integral on the initial interval up to the first positive shell edge uses the same factor with \(a=0\). The two roots \(12,100\pmod{109}\) assign 54 distinct first-digit addresses to the 69 shell starts, and their lifts \(9059,2825\pmod{109^2}\) resolve all 69. This identifies the stored shells while preserving the continuous time phases. [Golden logarithmic integral, Appendix A](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover) · Finite return executable ([archive reference 294](#research-archive-294))

On the matched 84-node \(C=24\) atlas, raising primary degree \(12\) to \(14\) and support cap \(4\) to \(6\) gives the complex return \(-0.1707332423-0.0301911048i\). The new primaries within the old occupation cap contribute \(-0.1393554347-0.0282962668i\), and the new support occupations contribute \(-0.0313778076-0.0018948380i\). The shell sum agrees with the independently propagated change in the terminal overlap within \(5.40\times10^{-14}\) in complex norm. The enlarged orbit's real overlap with the frozen terminal is \(0.1244370074\), leaving \(0.08911365\) above the sufficient physical corner threshold \(0.03532336\) before charging the remaining continuum corrections. Its band mass on \([3.15,5.00]\) is \(0.29448831\), including \(0.09965775\) on the added matter coordinates. The raw artifact retains both quadratures of every golden shell and the two exact residue addresses. Matched finite returns, band mass, and raw hashes ([archive reference 295](#research-archive-295))

The continuum comparison can use the enlarged forward trial \(u_B\) directly. Let \(L_C,L_B\) use the same terminal \(\xi_P(1)\), and extend the finite sampled generator \(K_B\) by zero outside its frame in the physical energy corner. Subtract the two endpoint identities to get
\[
\begin{aligned}
L_C-L_B={}&\langle \xi_P(0),\eta_C-\eta_B\rangle\\
 &+\int_0^1\langle (K_B-K_C)\xi_P(t),u_B(t)\rangle\,dt\\
 &+\int_0^1\langle \dot\xi_P(t)-K_C\xi_P(t),u_C(t)-u_B(t)\rangle\,dt .
\end{aligned}
\]
The first integral is a signed within-frame generator correction. Normal ordering confines all nonscalar intermediate matter states in this integral to the enlarged cutoff. The scalar term retains its all-weight radial formula. The occupied energy atlas and the radial integral therefore apply to the signed quadrature separately from the physical history error in the second integral. The projected Gaussian's orthogonal launch component has zero pairing at \(t=0\), and the terminal mismatch to the exact detector test is charged separately. This identity keeps the resolved finite return in the new trial center. Gaussian origin and physical vacuum correction ([archive reference 293](#research-archive-293)) · Occupied energy atlas ([archive reference 296](#research-archive-296)) · [Exact radial contraction](jt-virtual-return-fusion.md#the-radial-bound-on-the-support-vacuum-term)

#### Form a common terminal from the two odd band endpoints

Let \(v_P\) and \(v_B\) be the rounded original and enlarged forward endpoints, projected onto the same band \([3.15,5.00]\) in the matching continuous cardinals. Their squared norms are \(0.29517004\) and \(0.29448831\). The overlap of the two directions has real part \(0.12443778\), reconstructed by polarization as \(2\|(v_P+v_B)/2\|^2-(\|v_P\|^2+\|v_B\|^2)/2\). The matter refinement barely changes the total band mass and moves a substantial part of it into new directions.

Freeze each of these band terminals and their midpoint \(\zeta=(v_P+v_B)/2\). The exact squared density in each gain cell is the polynomial form of its right-cardinal Gram. The inverse gain is then the same real Golden Bridge heat integral as in the original detector proof, including both low- and high-heat tails. The resulting sufficient corner targets include the physical energy exit. [Reciprocal gain derivation](#use-the-reciprocal-of-bobs-full-band-gain) · Exact cardinal integration ([archive reference 297](#research-archive-297))

| Terminal | Read on original orbit | Read on enlarged orbit | Upper sufficient physical corner threshold | Lower margin across both finite reads |
| --- | ---: | ---: | ---: | ---: |
| \(v_P\) | 0.29517004 | 0.12443778 | 0.03532344 | 0.08911434 |
| \(v_B\) | 0.12443778 | 0.29448831 | 0.03510005 | 0.08933773 |
| \((v_P+v_B)/2\) | 0.20980391 | 0.20946305 | 0.02979950 | 0.17966355 |

The midpoint doubles the smaller margin across the two controls. The enlarged endpoint's own terminal gives a larger margin on that orbit. Both are ready for signed physical propagation tests on the original preparation. The finite reads use the rounded numerical endpoints as exact trial coefficients. The continuum generator and history corrections still enter their respective sign budgets. Exact masses, both crossed reads and heat tails ([archive reference 298](#research-archive-298))

The midpoint now has a matched 41-mode adjoint on the degree-fourteen cap-six energy atlas. In the exact cardinals its initial pairing with the physical cold Gaussian has real part in \([0.2094630472156758,0.2094630472156759]\). The adjoint's terminal mismatch, including midpoint rounding, is below \(1.520\times10^{-15}\). The continuum vacuum-to-vacuum correction against the enlarged forward history has real part in \([-5.41409,-5.39345]\times10^{-13}\). The allowance for all remaining downward corrections is above \(0.179663553179\). This puts the remaining proof on the physical occupied generator and the return beyond this energy and matter discretization. Matched adjoint ([archive reference 299](#research-archive-299)) · Exact Gaussian, terminal, and vacuum intervals ([archive reference 300](#research-archive-300)) · Midpoint preparation ([archive reference 301](#research-archive-301))

#### Resolve what the exterior Gram leaves undetermined

Write \(K_C=-iH\) on the exact energy corner. For exact nested Galerkin histories with launch in \(P\), let the outward modes \(R_i,S_j\) include their complex adjoint and forward coefficients, with the sign convention \(-QK_C\) in both tapes. Their time frequencies are \(D_i,E_j\), with the adjoint phases referred to time one. The double Duhamel identity writes the downward real correction as
\[
 {\cal D}
 =\operatorname{Re}\sum_{i,j}\int
 \Phi_{ij}(\omega)\langle R_i,d{\cal E}_H(\omega)S_j\rangle,\qquad
 \Phi_{ij}(\omega)=e^{-iD_i}\int_0^1 e^{i(D_i-\omega)u}
 \int_0^{1-u}e^{i(D_i-E_j)s}\,ds\,du .
\]
The lag \(u=t-s\) admits the same golden shell partition \(u=\rho^j v/109\). If \(J(q)=e^{iq/2}\operatorname{sinc}(q/2)\) and \(D_i\ne E_j\), the unsplit phase is
\[
 \Phi_{ij}(\omega)=e^{-iD_i}
 \frac{e^{i(D_i-E_j)}J(E_j-\omega)-J(D_i-\omega)}{i(D_i-E_j)}.
\]
The limit at equal frequencies is the elementary \((1-u)\)-weighted character. Thus the spectrum of the return propagator affects the signed correction even when all outward modes and their time phases are known.

For the finite degree-fourteen cap-six exterior tapes, put \(V=[R,S]\), \(G=V^\dagger V\), and form the Hermitian \(B(\omega)\) with lower-left block \(\Phi(\omega)^{\mathsf T}/2\) and its adjoint as the upper-right block. Assigning all residual directions the frequency \(a=54(34)/109\) gives \(\operatorname{Tr}(G B(a))\). Assigning a single direction \(V c\) the frequency \(b=-54(27)/109\) instead adds
\[
 \frac{(G c)^\dagger[B(b)-B(a)](G c)}{c^\dagger Gc}.
\]
Both spectral assignments have the same full complex Gram and obey the norm ceiling 109. Direct enclosure of the rounded columns and the triangle phases gives a scalar assignment in \([0.2363992,0.2364073]\) and a rank-one alternative in \([0.4040050,0.4040936]\). The available allowance on this original trial is \(0.2598469\). The enlarged propagation actually gives a downward return of \(0.17073324\). These interval examples show why the full modal Gram and its clocks alone do not certify the signed correction. The abstract spectral assignments omit the retained-generator coupling conditions. Clock scan and interval witness ([archive reference 302](#research-archive-302)) · Interval executable ([archive reference 303](#research-archive-303))

#### Incorporate the retained coupling through a positive resolvent

For \(z=a+i\eta\), \(\eta>0\), let \(R_Q(z)=Q(H-z)^{-1}Q\) as an operator on the exterior, and write \(A=PHP\), \(C=PHQ\). Eliminating the retained state gives
\[
 R_Q(z)^{-1}=QHQ-z-C^\dagger(A-z)^{-1}C,\qquad
 W=I+C^\dagger\big((A-a)^2+\eta^2\big)^{-1}C .
\]
Taking imaginary parts gives \(\operatorname{Im}R_Q=\eta R_Q^\dagger W R_Q\). Cauchy–Schwarz in the \(W\)-weighted norm gives \(|\langle v,R_Qv\rangle|^2\le\langle v,W^{-1}v\rangle\operatorname{Im}\langle v,R_Qv\rangle/\eta\). In particular, \(\eta\operatorname{Im}R_Q\preceq W^{-1}\). For a retained vector \(\psi\) let \(w=C^\dagger\psi\) and \(\alpha=\|(A-a)\psi\|^2+\eta^2\|\psi\|^2\). Applying Cauchy–Schwarz after the retained resolvent gives \(W\succeq I+|w\rangle\langle w|/\alpha\). Inverting that rank-one lower bound yields
\[
 \eta\operatorname{Im}\langle v,R_Qv\rangle
 \le 1-\frac{|\langle w,v\rangle|^2}{\alpha+\|w\|^2}
 \qquad (\|v\|=1).
\]
This tests the spectral peak of a direction using its coupling back into the main state. An atom at \(a\) would attain one. On the archived adverse direction at \(a=-54(27)/109\), a single forward mode couples with magnitude at least \(2.42548\). If the physical column matches that archive, the bound at \(\eta=1/109\) is below \(0.99960760\) even using the full norm ceiling 109 for \(A\). A column error below \(1.21274\) still gives a strict deficit using the same ceiling. The continuum task is to enclose the corresponding physical coupling and the signed spectral integral. Direction and interval budget ([archive reference 302](#research-archive-302))

An independent application of the retained finite generator to that same forward mode gives \(\|(A-a)\psi\|=0.66484894\). It measures an eigenvector residual of \(2.6190\times10^{-5}\) in the finite matrix. The matched shifted action and exterior column give a normalized resolvent cap of approximately \(0.650874\), below the value one of the adverse atom. If both physical actions lie within one in norm of their respective archived values, the same inequality gives a cap of \(0.92816\) with the values shown rounded outward for that calculation. This specifies a stable two-action test; the physical action errors are still needed. Independent retained action and sensitivity ([archive reference 302](#research-archive-302))

The positive real Poisson read provides a direct way to recover the triangular return,
\[
 {\cal P}_\eta(a)=\tfrac1\pi\operatorname{Im}(H-a-i\eta)^{-1}
 =\tfrac{\eta}{\pi}\int_0^\infty e^{-r((H-a)^2+\eta^2)}\,dr,\qquad
 e^{-iuH}=\int_{\mathbb R}e^{-iau+\eta u}{\cal P}_\eta(a)\,da\quad(u\ge0).
\]
The last identity follows by Fourier transformation of the scalar Lorentzian on each spectral value. The weak integral is justified by positivity, its unit mass and bounded lag. The heat integral is the radial integral at exponent one and unfolds exactly on \(r=\rho^k v/109\) as in Appendix A. The low-heat tail below \(r_-\) costs at most \(\eta r_-/\pi\), and the upper tail above \(r_+\) costs at most \(e^{-\eta^2r_+}/(\pi\eta)\). Each mixed quantum direction \(\langle R_i,{\cal P}_\eta(a)S_j\rangle\) is obtained by polarizing the four real positive reads on \(R_i\pm S_j\) and \(R_i\pm iS_j\). Substituting this read in the triangle replaces \(\Phi_{ij}(\omega)\) by \(\Phi_{ij}(a+i\eta)\). Thus the phase of the signed correction survives a positive real calibration. Along the exterior this representation also obeys the retained-coupling bound above. [Golden radial and logarithmic integrals](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover) · Related positive resolvent clock ([archive reference 304](#research-archive-304)) · Signed native spectral transfer ([archive reference 305](#research-archive-305))

For a real frequency step \(h\), Poisson summation on each Lorentzian gives the alias period \(T=2\pi/h\). Multiplying the sampled sum \(h\sum_k e^{-ikhu}{\cal P}_\eta(kh)\) by \(e^{\eta u}\) gives the physical propagator from the zeroth alias. The other aliases are \(e^{\eta u-\eta|u+mT|}e^{-i(u+mT)H}\), \(m\ne0\). For \(0\le u\le1<T\) their summed operator norm is at most \((1+e^{2\eta})e^{-\eta T}/(1-e^{-\eta T})\). If \(\|H\|\le M\) and the last frequency is \(Nh>M\), the two discarded frequency tails cost at most \(2\eta e^\eta/[\pi(Nh-M)]\) by summing the scalar decay bound against the positive spectral measure.

At \(h=54/109\), \(\eta=81/109\), and \(N=4\cdot109\), the 873 exact shifted reads approximate the propagator with uniform operator error below \(0.009734\) for \(M=109\). The separate heat-integral truncation to \(r\in[\rho^{-64}/109,\rho^{12}/109]\) costs less than \(3.86\times10^{-30}\) per shifted read. The equivalent signed scalar error from the frequency grid is at most \(0.009734(2/\pi)\|R\|_{L^2}\|S\|_{L^2}\) by the triangular integration norm. This bounds real-frequency aliasing and truncation on the physical generator once its mixed resolvent reads are enclosed. Interval grid constants and scalar controls ([archive reference 302](#research-archive-302)) · Grid executable ([archive reference 306](#research-archive-306))

The heat interval contains 76 shells. Their starts use 54 distinct addresses on either root mod 109 and 76 distinct addresses on either lift mod \(109^2\). The real heat exponents retain the exact positive dilation \(\rho\) on every shell. Address counts ([archive reference 302](#research-archive-302))

There is a corresponding error identity for approximating each shifted read. Put \(M_z=R_Q(z)^{-1}\). For trial solutions \(\widehat x,\widehat y\) with \(r_x=s-M_z\widehat x\) and \(r_y=r-M_z^\dagger\widehat y\),
\[
 \langle r,R_Q(z)s\rangle
 =\langle r,\widehat x\rangle+\langle\widehat y,r_x\rangle
  +\langle r_y,R_Q(z)r_x\rangle .
\]
Since \(W^{-1/2}M_z W^{-1/2}\) has imaginary part \(-\eta I\), its inverse has norm at most \(1/\eta\). The last term therefore costs at most \(\|W^{-1/2}r_y\|\|W^{-1/2}r_x\|/\eta\). The first two terms retain the sign. For several verified retained directions collected as columns of \(\Psi\), use \(Y=C^\dagger\Psi\) and \(T=\Psi^\dagger[(A-a)^2+\eta^2]\Psi\). The same positive Gram argument gives \(W^{-1}\preceq I-Y(T+Y^\dagger Y)^{-1}Y^\dagger\) for independent columns. This finite inverse bounds each weighted residual norm using the available retained actions. The half-power \(W^{-1/2}\) has the radial Gamma integral with exponent \(1/2\), which uses the same golden heat shells. Half-power calibration from real resolvent effects ([archive reference 304](#research-archive-304))

#### Read the retained coupling from four single-field actions

Fix the retained forward mode \(\psi\) and the adverse normalized exterior direction \(v=Vc/\|Vc\|\). They use the same exact energy cardinals. The exterior direction lies entirely in added primary or support coordinates. The scalar radial term preserves these coordinates and pair annihilation lowers both degree and occupation. Both matrix elements with \(v\) therefore vanish. If \(A_i=C_i^\dagger\) is the annihilator with the physical energy projection on both sides, the remaining terms in \(H=iK_C\) give the exact identity
\[
 \langle v,H\psi\rangle=gA\left[
 \langle A_Lv,(A_R+C_R/2)\psi\rangle+
 \langle A_Rv,(A_L+C_L/2)\psi\rangle\right].
\]
The overlap with \(A_Lv\) or \(A_Rv\) projects both factors onto the odd matter within the enlarged cutoffs. This leaves the full continuous energies on those coordinates. Each pair \(\langle u,w\rangle\) can be read from four real squared norms \(\|u+w\|^2,\|u-w\|^2,\|u+iw\|^2,\|u-iw\|^2\). If the four lifted field actions in this projection have errors at most \(e\) each and the sum of their trial norms is \(S\), the error in the complex coupling is at most \(|gA|(S e+2e^2)\). This follows by expanding the two pairs and applying Cauchy–Schwarz to both linear terms and the product error in each. [Normal ordering and virtual return](jt-virtual-return-fusion.md) · Frozen direction and coupling budget ([archive reference 302](#research-archive-302))

Keeping both vectors fixed in the exact cardinals, the 84-, 108-, and 132-node coupling reads have modulus about \(2.4256\). The maximum difference between them is below \(3.70\times10^{-8}\) in complex norm. The last two differ by below \(2.21\times10^{-9}\). On 132 nodes the two field pairs reproduce the native scalar to \(3.2\times10^{-14}\) in complex norm. The recorded norms give an equal field error radius of about \(0.1646\) for total scalar error one. Enclosing the four projected field actions in the continuous energy measure would give the physical resolvent-peak test. Energy holdouts and polarization reads ([archive reference 307](#research-archive-307))

#### Restrict the coupling by the heat on its active boundary

Use \(P_LP_R\) to cut both vectors at real spectral label \(\ell\) and put \(Q_i=I-P_i\). The energy cut on the spectator commutes with each single-field action. Consequently the pairing of the two clipped vectors automatically uses only intermediate labels in their common box. This is the same opposite-boundary identity that inserts the energy corner between physical fields. The global generator norm gives the elementary error \(109(\|(I-P_LP_R)v\|\|\psi\|+\|v\|\|(I-P_LP_R)\psi\|)\). A smaller bound follows by expanding each pair before taking norms. [Energy-corner product identity](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

Write \(b_h=.075\) for the heat in the squared one-field kernel and \(s_0^2=44.448612\). For creation from or into an active label above \(\ell\), the squared gains per occupation are bounded respectively by
\[
 s_{\rm in}^2=s_0^2 e^{-b_h\ell^2},\qquad
 s_{\rm out}^2=\frac{\coth(\pi\ell)(1+b_h\ell^2)e^{-b_h\ell^2}}{4b_h^2}.
\]
The product \(G_1(t,x)\) decreases from its maximum at \(x=0\) for fixed \(t\), by the log-concavity in the occupied Parseval proof. This gives the input inequality after retaining its heat. For the output inequality evaluate the tail at \(x=0\), bound \(\coth(\pi t)\) by \(\coth(\pi\ell)\), and integrate \(t^3 e^{-b_ht^2}/2\). Adjunction interchanges the two gains for annihilation. All-primary occupied Parseval and gain ([archive reference 308](#research-archive-308))

For the term \(\langle A_i v,B_j\psi\rangle\), \(B_j=A_j+C_j/2\) and \(j\ne i\), split the omitted part of \(v\) as \(Q_i v+P_i Q_jv\). The first part uses \(\sqrt6 s_{\rm out}\) on the annihilator. The second part projects \(B_j\psi\) onto its high active output, costing \(2s_{\rm in}+\sqrt5 s_{\rm out}/2\). For the omitted part of \(\psi\), use \(Q_j\psi+P_jQ_i\psi\). The first uses the high-input gain \(2s_{\rm out}+\sqrt5 s_{\rm in}/2\) on \(B_j\), and the second uses \(\sqrt6 s_{\rm in}\) on the high output of \(A_i\). The unrestricted partners use \(\sqrt6 s_0\) for \(A_i\) and \((2+\sqrt5/2)s_0\) for \(B_j\). These occupation factors use the actual caps six on \(v\) and four on \(\psi\). Sum both pair errors with the exact drive and switch area. The slice masses use exact positive Gauss quadrature of the stored polynomial cardinals on each clipped panel and a norm bound on the binary64 evaluation. Clipped-box interval executable ([archive reference 309](#research-archive-309))

At label \(1308/109=12\), the conditioned physical clipping error is below \(0.146544\). The generator-only estimate gives \(2.84752\) on the same vectors. The exterior-direction preparation contributes less than \(7.121\times10^{-8}\) to the scalar. At labels 11 and 13 the heat estimates are \(0.738468\) and \(0.024649\). The finite split 126-node replay at label 12 gives \(1.00145129+2.20828805i\), against \(1.00190934+2.20901588i\) on the wider 132-node replay. The archived finite scattering and pair pathways are retained separately in each odd intermediate occupation. The physical clipping bound is uniform on these exact directions. The continuous quadrature of the clipped scalar still enters separately. Exact cut losses, preparation budget and finite replay ([archive reference 310](#research-archive-310))

#### Cancel the shared Wilson weight in the crossed energy moments

For a creation from primary weight \(w\) to \(w'=w+1+j\), absorb the product of Wilson links \(L_j\) into the outgoing gamma weight using \(L_j^2G_{w+1}=\kappa_{w,j}^2G_{w'}\). With \(H_{w,j}=L_jP_j\), the energy kernel becomes
\[
 \frac{c_{\rm ang}}{\kappa_{w,j}}V(t,x)
 \frac{\sqrt{G_w(r,x)}}{\sqrt{G_{w'}(r,t)}}
 H_{w,j}(r^2,t^2,x^2),\qquad
 V(t,x)=\frac12 G_1(t,x)\sqrt{\mu'(t)\mu'(x)}e^{-.0375(t^2+x^2)}.
\]
Here \(c_{\rm ang}\) includes the original angular coefficient and its phase. The divided recurrence gives \(H_{w,j}\) as a polynomial of total degree at most \(j\) in the three squared labels with rational coefficients. Squaring the first \(j\) links gives \(\kappa_{w,j}^2\) by multiplying their constant factors and the ratio \(\Gamma(2w')/\Gamma(2w+2)\). [Divided Wilson recurrence](#use-scalar-gaussian-moments-for-the-next-occupied-return) · Exact rational compiler ([archive reference 311](#research-archive-311))

For two creations from \((r,x)\) to \((y,t)\), with right field first, the shared \(\sqrt{G_{\rm mid}(r,t)}\) cancels exactly. The two crossed kernels are \(V(y,r)\) and \(V(t,x)\), and the remaining energy weights are \(\sqrt{G_{\rm in}(r,x)}\) and \(1/\sqrt{G_{\rm out}(y,t)}\). Each weight belongs entirely to one packet. For annihilation followed by creation the numerator on the shared energy is \(G_{\rm mid}(r,t)\), and the two packet weights are inverse square roots. Since the intermediate weight is an integer, \(G_{\rm mid}(r,t)/G_1(r,t)\) is an explicit polynomial in \(r^2,t^2\). In the vacuum creation term the diagonal source fixes one shared label. The two crossing factors are then \(G_1(t,r)\) and \(G_1(y,r)\), with a single-packet weight on the output. Its physical phase follows from the even Bose coefficient.

The atlas separates each crossing \(G_1\) on the real energy tiles. After this substitution, every polynomial monomial pairs a weighted moment on the source with a weighted moment on the detector. This reduces the four distinct energy integrations of an occupied product to two sets of two-variable moments. Multiplying the extra shared \(G_1\) approximation into the scattering or vacuum term acts as a bounded relative multiplier at the intermediate energy. Using the full single-field atlas error for the other factors gives total scalar kernel replacement below \(0.002486\) per product of unit packet norms at order 24, or \(2.425\times10^{-8}\) at order 36. Four crossed products and four vacuum products reproduce the direct Arb recurrence at exact base-109 label addresses. For the full retained mode, the physical scalar comparison on the clipped box combines this atlas error with the heat tail and direction preparation. The signed exterior return also needs physical mixed resolvent data. Arb controls and separation budget ([archive reference 312](#research-archive-312)) · Occupied atlas ([archive reference 296](#research-archive-296))

#### Integrate the full vacuum-to-pair entry of the adverse direction

In the selected retained and exterior vectors, the retained vacuum component couples to precisely one exterior pair primary at degree fourteen. The original exterior excludes all pair degrees through twelve, and Bose symmetry excludes odd degree. In the normalized two-particle lowest-weight series the two central amplitudes give the largest bosonic coefficient at the unordered modes \((6,8)\). To see the orientation, the unsymmetrized coefficients satisfy \(|c_{r+1}/c_r|^2=(14-r)(15-r)/[(r+1)(r+2)]\) and have alternating signs. The coefficient at \(r=7\) lacks the \(\sqrt2\) off-diagonal Bose factor and is smaller in the symmetric basis than the one at \(r=6\). The positive pivot \((6,8)\) fixes \(c_0>0\). Combining the phase \((-i)^{14}\) with the angular multiplier gives the signed coefficient \(-\sqrt2\). Both opposite-boundary creation orders give the same integrated field on this even sector. Occupied angular normalization ([archive reference 50](#research-archive-50)) · [Physical pair kernel](#enclose-the-vacuum-to-pair-action-on-the-forward-tape)

For the integral, use the divided kernel from the previous section and the exact cardinal polynomials. Each original panel is cut into pieces of width at most \(0.4\). Complexify one label at a time on a Bernstein ellipse of radius \(\rho=\varphi^2\), so that \(|\Im s|<0.224\) and \(|\Re s|<12.2\). In the vacuum kernel, combine the exponential bounds for the measures, the two \(G_1\) factors, and the inverse outgoing gamma factor before taking their maxima. For the absolute real labels \(r,t,x\), the combined exponent is \(\pi[r+t+x-2\max(r,x)-2\max(t,x)+\max(r,t)]\le0\). The remaining factors are bounded by the exact coefficient sum of \(H_{1,14}\), the gamma recursion, and \(\cos(0.224\pi)\) in each inverse sinh factor. For \(m\) positive Gauss nodes on a panel, polynomials through degree \(2m-7\) in the kernel integrate exactly against a degree-six trial coordinate. The Chebyshev tail starts at degree \(2m-6\). Sum the errors in three axes, using \((8\cdot12^2)^{1/2}\|\psi_0\|\|v_{14}\|\) for the sampled and continuous \(L^1\) factors.

The 48-node panel rule uses 1680 output and 1152 incident labels. Arb encloses the relative rounding of the elementary spectral samples below \(10^{-14}\). The Wilson recurrence uses diagonal errors below \(10^{-10}\) in absolute value and link errors below \(10^{-12}\) in relative value. These bounds follow from the rational recurrence on \(r,t\le12,\ x\le8\) and rounding the interval nodes. Its arithmetic error propagates along the two preceding polynomial values before the weighted sum. The signed integration on the clipped output has real interval \([0.18661440,0.18712558]\) and imaginary interval \([0.32922043,0.32973162]\) rounded outward. The analytic quadrature charge is below \(0.000255516\) and the arithmetic charge is below \(6.798\times10^{-8}\). The omitted source above label 8 contributes below \(4.635\times10^{-9}\).

For the original \(C=24\) corner, each omitted output axis uses \(s_{\rm out}\) from the heat proof and \(s_0\) on the other creator. The charge for both output axes and the source clipping at label 12 is below \(0.0027820\). With the original exterior direction's preparation error the **full physical vacuum contribution has imaginary part in \([0.32643838,0.33251367]\)**. The remaining occupied pathways enter the action of the full retained mode. Continuum interval, tail and per-term budget ([archive reference 313](#research-archive-313)) · Interval quadrature executable ([archive reference 314](#research-archive-314))

#### Rule out the exact exterior atom with the vacuum test

The projected retained launch \(\psi_0=P_{\mathrm{vac}}\psi\) is a valid test on its own. The certified vacuum-to-pair integral is exactly \(\langle v,H\psi_0\rangle\). The exterior direction has no vacuum and the opening applied to a vacuum has support only in zero and two quanta. The certified real and imaginary intervals give \(|\langle v,H\psi_0\rangle|>0.37459237\) and \(\|\psi_0\|<0.21115639\), so \(\|(H-a)v\|>1.77400\).

In the retained-coupling inequality, \(\alpha+\|C^\dagger\psi_0\|^2=\|(H-a)\psi_0\|^2+\eta^2\|\psi_0\|^2\), by orthogonality of the two compressions. Write \(h_0=|gA|s_0^2\). The vacuum block of \(H\) is in \([-h_0,0]\), since its radial kernel is positive and \(g<0\). Its norm bound follows by applying one creation and one annihilation, each with gain \(s_0\) on vacuum and the one-support sector. The pair block has norm at most \(\sqrt2 h_0\), from its two successive creations. For \(a=-1458/109\) and \(\eta=1/109\), one has \(h_0<2|a|\). The vacuum shift costs at most \(|a|\|\psi_0\|\) and its output is orthogonal to the pair block. Their squared sum gives a denominator below \(61.105201\) on the unnormalized \(\psi_0\). This proves
\[
 \eta\,\operatorname{Im}\langle v,R_Q(a+i\eta)v\rangle
 <0.997704 .
\]
It excludes the exact atom used in the original adverse example. Physical resolvent data ([archive reference 315](#research-archive-315)) · Outward calculation ([archive reference 316](#research-archive-316)) · [Radial contraction](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

The archived Gram and the vacuum contact still leave a spectral model with a large downward return. Attach a retained unit vector at \(d=-1/109\) to \(v\), with the normalized off-diagonal contact \(c=\langle v,H\psi_0\rangle/\|\psi_0\|\), and leave the perpendicular exterior spectrum at \(54(34)/109\). The resulting \(2\times2\) block has real eigenvalues \(\lambda_\pm=(a+d\pm\sqrt{(a-d)^2+4|c|^2})/2\). The weights for \(v\) at the two frequencies are \((1\pm(a-d)/\sqrt{(a-d)^2+4|c|^2})/2\). Substituting these in the original ordered-return integral preserves the complete exterior Gram. Each entry's derivative with respect to its frequency is bounded by \(\int_0^1 u(1-u)\,du=1/6\), from the exact time triangle. This gives interval charges around exact center-frequency evaluations of the Golden Bridge phases. For the whole vacuum-coupling rectangle, the normalized peak at the original frequency is below \(0.001547\), while the abstract downward return is in \([0.39838418,0.40343221]\), above the original allowance \(0.25984690\). Actual frequency-resolved data are needed for the physical signed-return bound. Vacuum-compatible spectral model and exact Gram data ([archive reference 317](#research-archive-317)) · Interval executable ([archive reference 318](#research-archive-318))

#### Fold the one-support scattering across the two boundaries

Boundary exchange on a primary of degree \(d\) swaps the two energy axes and multiplies by \((-1)^d\). This changes the phase \((-i)^j\) of a right creation at increment \(j\) into the conjugated left phase. The opening, its occupation projections, and the symmetric energy box commute with this exchange. In the coupling between the two support-two packets, the cross terms between the two exchange eigenvalues vanish. The incident negative-exchange component has norm below \(1.960\times10^{-7}\). Pairing it with the exterior negative-exchange component has cost below \(8.211\times10^{-6}\) by the generator bound. The positive-exchange pairing is twice the contracted product of the right field and its swapped counterpart.

The exterior pair has degree fourteen and the retained pair has the seven even degrees through twelve. Their common intermediate is the weight-one support state. In an annihilation kernel at fixed spectator and incoming active labels, the Wilson recurrence is a polynomial in the squared outgoing active label. Expanding it in Chebyshev coefficients gives matrix multiplication against the same positive \(G_1(t,x)\) on every polynomial coefficient. The three coefficient ranges on labels \([0,4]\), \([4,8]\), and \([8,12]\) control rounding in that contraction. The angular sign is fixed by the positive largest coefficient of each symmetric lowest-weight pair. The exact factors \(G_1\), \(G_2\), and the heated measures are enclosed in Arb. Each complexified active coordinate uses the same \(\varphi^2\) ellipse as the vacuum integral. In the single-field kernel the combined real exponential is \(\pi[t+x-2\max(t,x)-\max(r,t)+\max(r,x)]\le0\). A coefficient bound on the two Wilson polynomials then controls the product on the ellipse and the four-axis Gauss truncation.

The 78-node rule on each of the 35 panels gives the clipped imaginary interval \([0.71694580,0.72308090]\). Its truncation charge is below \(0.00304872\) and its arithmetic charge is below \(1.062\times10^{-5}\). The full \(C=24\) value also charges the two active-energy tails and the exterior preparation. The box error is below \(0.027334\), and the resulting imaginary interval is \([0.68961248,0.75041422]\) rounded outward. Together with the vacuum result, certifying error at most \(0.5\) on each of the three remaining clipped terms around their archived centers gives a physical imaginary part above \(0.5559\) for the full retained coupling. Physical scattering intervals and energy charges ([archive reference 319](#research-archive-319)) · Folded Wilson contraction ([archive reference 320](#research-archive-320))

#### Integrate the three-support and five-support ground primaries

The finite angular split assigns about \(94\%\) of the imaginary three-support scattering to the degree-zero intermediate. For this intermediate, the initial angular vector of a creation is the unique ground primary with all support mode labels zero. Each higher input frame in the reverse annihilation is enclosed by applying the exact lowest-weight projection and polar normalization to its archived binary64 columns \(F\). If \(\epsilon=\|F^\dagger F-I\|_F\) and \(\delta\) bounds the distance from \(F\) to its lowest-weight projection, the frame adjustment costs at most \(\delta+(\epsilon+\delta^2)/(1+\sqrt{1-\epsilon-\delta^2})\). The lowering gap gives \(\delta\) directly. The creation coefficient is then a single row of that exact frame with the Wilson angular scale. Contracting over copies in that row gives one energy packet per incoming degree. The maximum coefficient and packet error after this contraction is below \(6.420\times10^{-13}\) on the three-support calculation and \(1.253\times10^{-13}\) on the five-support calculation. Finite angular split ([archive reference 321](#research-archive-321)) · Exact primary-frame construction ([archive reference 322](#research-archive-322))

Use the exchange projection with the phase \((-1)^d\) on every incoming degree. The folded annihilation into a fixed ground primary has one common weight \(w\) in its gamma factors and Jacobi recurrence. In the other leg of a pair term, only the degree-zero source can create into that ground primary, since adding a particle raises degree by a nonnegative amount. Its creation needs the zeroth Wilson coefficient. The analytic ellipse bound for that coefficient follows by interchanging the active labels in the single-field majorant. The higher weights in the other leg leave the same exponential cancellation and give just the additional finite gamma factors. The field errors, frame errors, and omitted exchange sector are charged before summing the two products. Ground-primary solver ([archive reference 323](#research-archive-323)) · Real Wilson moment contraction ([archive reference 320](#research-archive-320))

| Clipped intermediate term | Gauss order per panel | Physical imaginary interval |
| --- | ---: | ---: |
| Three-support degree-zero scattering | 84 | \([0.65398489,0.65446109]\) |
| Three-support degree-zero pair creation | 84 | \([0.01731558,0.01731759]\) |
| Five-support degree-zero pair creation | 78 | \([0.03059554,0.03059568]\) |

Scattering through five support quanta vanishes because the primal history has no six-support component. Adding the complete clipped vacuum term and one-support scattering gives a certified imaginary subtotal above \(1.74806227\). The remaining scalar consists of degree-two and higher intermediates in support three and support five. The matched 84-node finite split gives imaginary centers about \(0.2606123\) and \(0.1960511\) for these groups. After the physical clipping and preparation charges, their combined allowable adverse imaginary part is \(1.60151866\). After also charging the order-24 Wilson atlas it is \(1.59903266\). In particular, bounding each group's adverse imaginary part by \(0.75\) would give a physical full-mode coupling above \(0.09903\) in the imaginary direction. The frequency-resolved sign of the physical return remains a separate requirement. Certified ground intervals and remaining scalar budget ([archive reference 324](#research-archive-324))

#### Bound the higher-degree occupied coupling on the physical energy box

The two single-field contractions preserve the spectator label. A right annihilation into intermediate support \(n\) and degree \(d\) uses the contracted input packet of degree \(d+j\), where \(j\ge0\). Its energy kernel has Wilson degree \(j\) and primary weight \(w=n+d\). For a right creation into the same intermediate, start from a retained primary of weight \(u\) and use the adjoint of that same kernel with \(w=u\). The real Wilson recurrence from the one-support proof applies in the outgoing energy square for annihilation and in the incoming energy square for creation. The boundary exchange multiplies the intermediate by \((-1)^d\) and swaps its two energy labels. The opposite-exchange contribution is bounded separately with the single-field norm.

To preserve every angular copy, take the lowest-weight projection and polar normalization of the whole degree-\(d\) frame before selecting any row or column. If the respective frame errors are \(\epsilon_F,\epsilon_G\) and \(B_j\) is the exact bare creation matrix, the error in the projected \(G^\dagger B_jF\) is at most \(\|B_j\|(\epsilon_G+\|G\|\epsilon_F)\). Here \(\|B_j\|\le\sqrt{(j+1)(n+1)}\). The exact entries of \(B_j\) are the occupation factors \(\sqrt{(j+1)(m_j+1)}\), with \(m_j\) the multiplicity of oscillator \(j\) in the incoming row. The Wilson angular normalization is the square root of a rational product. Each outgoing gauge is thereby tied to the exact physical primary frame. Frame certificate ([archive reference 322](#research-archive-322)) · All-copy occupied integrator ([archive reference 325](#research-archive-325))

For the four-energy enclosure, preserve the common gamma ratio before taking a maximum on the \(\varphi^2\) ellipse. In the annihilation kernel, write \(r,t,x\) for the absolute real spectator, outgoing and incoming labels. Put \(Q_k(r,y)=(k^2+(r+y)^2)(k^2+(r-y)^2)\). After cancelling the base gamma exponentials the exponent is
\[
\pi\big[t+x-2\max(t,x)-\max(r,t)+\max(r,x)\big].
\]
Combine it with \(\prod_{k<w}\sqrt{Q_k(r,t)/Q_k(r,x)}\). If \(t\ge x\), the exponent is at most \(-\pi(t-x)\), and the logarithmic growth of the ratio is at most \((t-x)H_{w-1}\) because \(\frac12\log(k^2+y^2)\) is \(1/(2k)\)-Lipschitz. If \(x\ge t\) and \(r\le(x+t)/2\), both ratios are at most one. Above that midpoint only the difference factor can grow. The growth is at most \((x-t)H_{w-1}/2\) and the exponent is at most \(-\pi(x-t)/2\). Thus the combined real factor is bounded by \(\exp(12.2(H_{w-1}-\pi)_+)\). On one complexified axis of height \(\delta=0.224\), each shifted root changes by at most the relative factor \(1\pm\delta/k\), so the common-ratio inflation is bounded by \(\prod_{k<w}[(k+\delta)/(k-\delta)]^2\). The remaining inverse roots with \(k=w,\ldots,w+j\) use the lower bound \((k-\delta)^2\). Exchanging \(t,x\) gives the creation bound.

Each of the four integration labels appears in one trial cardinal of degree six. The other field uses the swapped spectator, so the product still has degree at most six in each label. On each axis an \(m\)-node Gauss panel therefore integrates the kernel modes through degree \(2m-7\) exactly against the trial. Telescope the four positive integration rules and use the \(L^1\) bound \(12^2\|f\|_2\|g\|_2\) for the two trial packets. This gives the truncation factor \(16\cdot12^2\,\rho^{6-2m}/(1-\rho^{-1})\) on the product of the two single-field envelopes. The arithmetic enclosure checks the positive gamma and heated measure samples, the angular frames, and the three Chebyshev coefficient slabs separately. Shared Wilson recurrence ([archive reference 320](#research-archive-320)) · Degree and copy intervals ([archive reference 326](#research-archive-326))

There is a one-field upper bound on any remaining five-support group. Let \(A_L,A_R\) denote the two annihilators and \(C_L,C_R\) the creators, and let \(\Pi_I\) project onto the selected five-support degrees. This group contributes only pair creation. The incident state supplies its four-support packet \(p_4\) and the exterior supplies its six-support packet \(v_6\). Cauchy–Schwarz bounds the pair contribution by
\[
\frac{|gA|}{2}\bigl(\|\Pi_I A_L v_6\|\,\|C_Rp_4\|
                 +\|\Pi_I A_R v_6\|\,\|C_Lp_4\|\bigr).
\]
Apply this bound separately to the two exchange eigenvalues. The crossed signs cancel because the full pair term commutes with exchange. Integrate the positive squared annihilation norm in each copy for the positive exchange packet. For the negative exchange packet the field bound is \(\sqrt6 L\|v_{6,-}\|\). The creator bound in either exchange sector is \(\sqrt5 L\|p_{4,\pm}\|\) with \(L^2<44.448612\). In the squared annihilation norm the two trial cardinals share the spectator, so their product has degree twelve on that axis. The Gaussian charge uses \(\rho^{12-2m}\) and the same \(16\cdot12^2/(1-\rho^{-1})\) factor. Only incoming degrees at least \(\min I\) contribute. For degrees 11 through 14 the negative-exchange product costs below \(1.271\times10^{-7}\), even though the negative-exchange exterior annihilation bound is \(0.521\). One-field Cauchy solver ([archive reference 327](#research-archive-327)) · Positive squared norms and separate exchange bounds ([archive reference 328](#research-archive-328))

The annihilation degree is at most fourteen for the frozen exterior packet. The degree-one primary space is empty, since the lowering sends the one degree-one state onto the degree-zero state. The one-support intermediate has only its ground primary. Together with the ground results above this leaves 26 higher-degree groups. Direct intervals for 24 of these groups give a clipped subtotal with imaginary part above \(2.18540516\). On the remaining five-support degrees twelve and fourteen the one-field bound gives total modulus below \(0.52425716\). The combined energy-box and direction preparation errors are below \(0.14654361\). Thus for the **full physical \(C=24\) retained-to-exterior coupling**, including the last two angular groups,
\[
 \operatorname{Re}\langle v,H\psi\rangle\in[0.32093177,1.67973791],
 \qquad
 \operatorname{Im}\langle v,H\psi\rangle\in[1.51460440,2.87341054].
\]
Charging the order-24 atlas as well leaves the imaginary lower bound above \(1.51211840\). The earlier two-frequency example couples the exterior only to the normalized vacuum component of \(\psi\). Its full scalar is therefore exactly its vacuum scalar, whose imaginary part is below \(0.33251367\). The new interval excludes that particular model. The signed physical time return still requires action information beyond these two scalar contacts. Full physical interval with all charges ([archive reference 326](#research-archive-326)) · Earlier vacuum-contact model ([archive reference 317](#research-archive-317))

Both scalar intervals and the original exterior Gram admit another abstract example. Set the two orthogonal retained directions to \(\psi_0/\|\psi_0\|\) and \((\psi-\psi_0)/\|\psi-\psi_0\|\), with the common retained energy \(-1/109\). For chosen contacts \(\gamma_0\) and \(\gamma\) in the two physical rectangles take the off-diagonal entries \(\gamma_0/\|\psi_0\|\) and \((\gamma-\gamma_0)/\|\psi-\psi_0\|\). The resulting self-adjoint three-state block on these directions and \(v\) has the same spectral measure on \(v\) as a two-state block with coupling equal to the Euclidean norm of the two entries. The perpendicular exterior still has the original background frequency. One choice of contacts gives an interval \([0.39463007,0.39471649]\) on the downward return of the original exterior histories, against their historical allowance \(0.25984690\). This comparison uses the scalar intervals and Gram as its constraints. Three-state model and exact chosen contacts ([archive reference 329](#research-archive-329)) · Interval executable ([archive reference 318](#research-archive-318))

#### Recover a common shifted generator from one mixed entry

Let \(F,Z\) be two exact orthonormal Lanczos Ritz frames of the same self-adjoint \(H\), with compressed diagonal frequencies \(E,D\). Use launch and terminal vectors \(\eta=F a\) and \(\zeta=Z b\), and let \(G=Z^\dagger F\). The mixed read obtained by multiplying separately compressed forward and adjoint resolvent vectors has factors \(\eta_{\rm P}/[(D_i-\bar z)(E_j-z)]\), where \(\eta_{\rm P}=\operatorname{Im}z>0\), and the weights are \(b_i^*G_{ij}a_j\). Dividing the difference of the two first resolvent reads by \(2i\) gives the same factors multiplied by \(1-i(D_i-E_j)/(2\eta_{\rm P})\). This follows from the scalar difference of the two inverse denominators. In a shared spectral representation the frequencies agree on each contributing pair and the extra term vanishes. Here the real-frequency sum of the extra term has modulus in \([0.0060142811,0.0060142947]\). On the 873-shift grid the product of the two separate resolvents gives a real midpoint read near \(0.2035662733\), and the direct finite time endpoint is near \(0.2094630472\). All four positive polarization profiles are retained, with 109 distinct frequency addresses mod 109 and all 873 mod \(109^2\). Shifted reads, exact rounded-input intervals and phase reconstruction ([archive reference 330](#research-archive-330))

In exact Lanczos arithmetic \(HF-FE\) annihilates the complement of the last Krylov direction \(\ell_F\) in Ritz coordinates. Similarly \(HZ-ZD\) annihilates the complement of \(\ell_Z\). Write \(P_F=\ell_F\ell_F^\dagger\), \(P_Z=\ell_Z\ell_Z^\dagger\), and \(M=Z^\dagger H F\). Then
\[
 M=(I-P_Z)D G+P_Z G E(I-P_F)+p\,\ell_Z\ell_F^\dagger,\qquad
 p=\ell_Z^\dagger M\ell_F .
\]
The first term is forced by the adjoint Lanczos recurrence, and the second is forced by the forward recurrence. One physical action on \(F\ell_F\) supplies the remaining entry. An action on \(Z\ell_Z\) supplies its conjugate as an independent check. The last direction itself can be recovered from the archived frequencies and launch weights. With \(q_E(x)=\prod_j(x-E_j)\), take \(\overline{\ell_{F,j}}\,a_j\propto1/q'_E(E_j)\). These weights annihilate every polynomial through degree \(\dim(F)-2\) by comparing the highest coefficient in the Lagrange formula. Use the same calculation on the adjoint archive. Common shifted-generator executable ([archive reference 331](#research-archive-331))

For \(J=[Z,F]\) the covariance in its coordinates has diagonal blocks \(D,E\) and off-diagonal block \(M\). The Gram matrix \(J^\dagger J\) gives its orthonormal basis: if \(V\Lambda V^\dagger\) is the positive part, use \(U=JV\Lambda^{-1/2}\). Compress the covariance by \(V\Lambda^{-1/2}\) on both sides and take both positive resolvent reads on this one Hermitian generator. For exact compression with inputs in \(\operatorname{ran}U\), set \(T=U^\dagger H U\), \(Q_U=I-UU^\dagger\), and \(B=Q_U H U\). A lifted shifted solve for \(s\) has physical residual \(-B(T-z)^{-1}U^\dagger s\). Its squared norm is a positive read of \(B^\dagger B\) in the shifted trial. The two-sided shifted error identity above has vanishing linear term because this residual is orthogonal to the trial span. For a numerical compression or a physical input with a component outside the trial span, retain the linear term and enclose the two residuals on the actual generator. This identifies the Gram of the missing actions that enters the common resolvent proof.

On the matched finite receiver the two native evaluations of \(p\) agree within \(2.90\times10^{-15}\). The numerical defect on the intersection of the two complementary recurrences is \(8.53\times10^{-12}\). The 73-direction shared compression gives \(0.2094630472156935-0.0150957209359259i\) at unit time, and its positive grid differs by \(2.775\times10^{-5}\) in complex norm. The rank-72 and rank-71 controls retain the real endpoint through nine digits. At the selected Gram eigenvalue threshold \(10^{-10}\), the signed linear residual correction from the two native Lanczos tails has modulus about \(4.91\times10^{-8}\). The summed quadratic shift charge from their residual norms is about \(0.07942\). These are finite diagnostics using the rounded recurrences. The occupied and omitted-matter actions are still needed to enclose the physical residuals. Common covariance, cutoff controls and residual sums ([archive reference 332](#research-archive-332))

#### Reduce the odd sign to finite-time residual moments

The shared shifted trial also has a real time-domain covariance. Let \(T=\operatorname{diag}(\lambda_i)\) denote the rounded reference frequencies, \(p,q\) the rounded launch and terminal coefficients, and \(U\) their lift into the exact physical cardinals. Define \(G=U^\dagger U\), \(D=HU-UT\) for the physical corner generator \(H\), and \(C=U^\dagger D\). The lift audit gives \(\|G-I\|<8.215\times10^{-6}\), \(\|U\|<1.000004108\), \(\|T\|<21.465792\), and \(\|D\|<130.466328\) using the physical cap \(\|H\|\le109\). The exact cold Gaussian is within \(6.5460\times10^{-5}\) of \(Up\), including its orthogonal cardinal remainder. The midpoint terminal is within \(2.522\times10^{-8}\) of \(Uq\). Exact cardinal lift and error budget ([archive reference 333](#research-archive-333)) · Lift verification ([archive reference 334](#research-archive-334))

For comparison, the shifted family at \(a_k=54k/109\), \(\beta=81/109\), has covariance
\[
\Sigma_{h,N,\sigma}(p)=h\sum_{k=-4\cdot109}^{4\cdot109}x_kx_k^\dagger,\qquad
x_k=(T-a_k-i\sigma\beta)^{-1}p.
\]
Over the whole real axis the corresponding integral is \(2\pi\int_0^\infty e^{-2\beta t}e^{-i\sigma Tt}pp^\dagger e^{i\sigma Tt}\,dt\). Fourier Plancherel gives the equality and the entries \(2\pi p_i\overline p_j/(2\beta+i\sigma(\lambda_i-\lambda_j))\). The real integral unfolds on the Golden Bridge shells \(t=\rho^\ell v/109\), with \(\rho=\varphi^2\). The finite-grid audit selects axes from that whole-line covariance and bounds the exact discrete tails separately. At rank 64 the discarded weighted coefficient norms still reach \(0.01443\). The global physical defect bound charges up to \(1.883\) for a discarded family at that rank. [Golden logarithmic unfolding](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover) · 873-shift covariance checks ([archive reference 335](#research-archive-335)) · [Time and frequency Gramian identity](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/interpolatory-input-and-output-projections-for-flow-control/2FD5F2819204412423F37B9858EC5BF4)

Use the actual duration one to localize the covariance. Two Duhamel insertions give the exact identity for the rounded lift
\[
\begin{aligned}
 U^\dagger e^{-iH}U-G e^{-iT}
   ={}&-i\int_0^1 e^{-i(1-t)T}C e^{-itT}\,dt\\
      &-\int_{a,c\ge0,\ a+c\le1}e^{-iaT}
              D^\dagger e^{-i(1-a-c)H}D e^{-icT}\,da\,dc.
\end{aligned}
\]
The first integral follows by substituting the backward Duhamel formula for \(U^\dagger e^{-i(1-t)H}\) into the forward residual. The generator in the middle of the second integral is the full physical \(H\). Its unitarity and Cauchy–Schwarz on the triangle bound the mixed quadratic term by \(\sqrt{Q_pQ_q}\), where
\[
 Q_p=\int_0^1(1-t)\|D e^{-itT}p\|^2\,dt,\qquad
 Q_q=\int_0^1(1-t)\|D e^{itT}q\|^2\,dt.
\]
The weight \(1-t\) is the length of the remaining side of the triangle. The signed first term is \(L=-i\operatorname{tr}(CS)\) with \(S=\int_0^1 e^{-itT}p q^\dagger e^{-i(1-t)T}\,dt\). It retains the full complex phase.

Each positive moment is the trace of \(D^\dagger D\) against a positive coefficient covariance. Its launch entries are \(p_i\overline p_j K(\lambda_i-\lambda_j)\), where
\[
 K(d)=\int_0^1(1-t)e^{-idt}\,dt=\frac{1-e^{-id}-id}{d^2},\qquad K(0)=\tfrac12.
\]
The terminal uses the reversed phase. The unweighted covariance uses \(J(d)=(1-e^{-id})/(id)\) with \(J(0)=1\), and \(S_{ij}=p_i\overline q_j e^{-i\lambda_j}J(\lambda_i-\lambda_j)\). These are the same real Golden Bridge integrals on the shells up to \(t=1\), with the last shell ended at \(1\). The omitted part below \(\rho^{-24}/109\) has operator norm below \(8.535\times10^{-13}\) for either positive covariance. The numerical certificate evaluates the closed forms on the whole interval. Positive and signed covariance executable ([archive reference 336](#research-archive-336)) · Intervals and basis custody ([archive reference 337](#research-archive-337))

Let \(W\) be the frozen first 24 axes of the combined unweighted covariance and \(P=WW^\dagger\). This formula uses the exact stored rounded \(W\). Use \(P\) on both arguments of \(L\) to form \(L_{24}\), and on the coefficient inputs of \(Q_p,Q_q\) to form \(Q_{p,24},Q_{q,24}\). The certified unweighted covariance of \(I-P\) and the global defect bound give \(|L-L_{24}|<0.003157\). The weighted covariances give \(\sqrt{Q_p}\le\sqrt{Q_{p,24}}+0.002574\) and \(\sqrt{Q_q}\le\sqrt{Q_{q,24}}+0.001027\). For example, the linear tail follows from \(\|U\|\|D\|(\|q\|\|(I-P)e^{-itT}p\|_{L^2}+\|P\|\|p\|\|(I-P)e^{itT}q\|_{L^2})\). The retained moments use only the columns of \(UW,DW\) and their two Grams \((UW)^\dagger DW\) and \((DW)^\dagger DW\).

The physical preparation and Gram charges together are below \(3.376\times10^{-5}\). After them the trial read \(0.2094630472\) leaves \(0.17962978\) above the exact endpoint threshold \(0.02979950\). The remaining sufficient test is
\[
 -\operatorname{Re}L_{24}+0.003157+
   \big(\sqrt{Q_{p,24}}+0.002574\big)
   \big(\sqrt{Q_{q,24}}+0.001027\big)<0.17962978 .
\]
One admissible set of physical intervals is \(\operatorname{Re}L_{24}\ge-0.010\) and both retained residual norms at most \(0.400\). The archived finite actions give a signed real correction \(1.69\times10^{-13}\) and a quadratic upper-bound expression \(2.32\times10^{-15}\) to the shown precision. The physical \(DW\) requires the continuous energy and outward matter actions. Matched finite diagnostics and physical projection-tail intervals ([archive reference 337](#research-archive-337))

On the matched 84-node tapes, the native replay from degree fourteen to sixteen at fixed support cap six measures the newly added primary actions. Four Gauss samples give triangle-weighted norms about \(1.70683\) for the forward tape and \(0.517937\) for the adjoint, with a product of \(0.88403\). This finite product already exceeds the available \(0.17962978\) in the norm-only route. The time and continuous energy integrals still need enclosures. The added-primary control puts the emphasis on preserving the phase of the outward return or absorbing it into a larger trial. The joint degree-sixteen cap-eight jobs reached their time limits before supplying a time cell. Native primary controls and job outcomes ([archive reference 338](#research-archive-338))

#### Read the signed primary return and refreeze the odd terminal

On the native grid, a Wilson energy block \(W_{w,j}\) is shared by all primary links with starting weight \(w\) and degree increment \(j\). Group the angular coefficients \(c_{\beta\alpha}\) for that block. At each spectator the field action is
\[
\sum_\alpha c_{\beta\alpha}W_{w,j}f_\alpha
=W_{w,j}\sum_\alpha c_{\beta\alpha}f_\alpha .
\]
This permits mixing the angular copies on either side of the shared energy action. The original and grouped opening actions on the same smoke packet differ by \(2.30\times10^{-16}\), and the added-row actions differ by \(1.22\times10^{-16}\). The grouped 84-node degree-sixteen replay took about 266 seconds. Grouped native field ([archive reference 339](#research-archive-339)) · Native timing and smoke data ([archive reference 340](#research-archive-340))

For a retained adjoint tape with modes \(Z_i\), frequencies \(D_i\), and coefficients \(b_i\), and an enlarged forward tape with modes \(F_j\), frequencies \(E_j\), and coefficients \(a_j\), the time matrix is
\[
 M_{ij}=\overline b_i a_j e^{-iD_i}\int_0^1e^{it(D_i-E_j)}\,dt .
\]
The signed outward correction is the entrywise pairing of \(M\) with \(\langle -QKZ_i,QF_j\rangle\). A decomposition \(M=U\Sigma V^\dagger+M_{\rm tail}\) allows one outward action on \(Z\overline U_{:\ell}\) per retained singular direction. The corresponding forward test is \(QF\overline V_{:\ell}\). The discarded part costs at most
\[
\min(\dim D,\dim E)^{1/2}\|M_{\rm tail}\|_F
\,\|Z\|_F\,\|F\|_F\,\|QKP\|.
\]
The exact rounded-tape coefficient matrix and the Frobenius remainder are computed in Arb. A Schur estimate on the shared native field blocks bounds \(\|QKP\|\) for this finite calculation. The Golden Bridge intervals \(t=\rho^j v/109\) retain both components of the return on each shell. Both branches resolve 54 addresses modulo 109 and all 69 modulo \(109^2\). A measured launch difference enters through the original adjoint at time zero. Signed phase contraction ([archive reference 341](#research-archive-341)) · [Shell integral](#integrate-the-signed-return-from-the-enlarged-opening)

With the old midpoint and fixed support cap six, the degree-fourteen to degree-sixteen correction is \(-0.129305190112+0.001292150061i\). Fifteen outward directions reduce the \(41\)-by-\(40\) time matrix, whose omitted contribution is bounded by \(1.723\times10^{-7}\). The signed return agrees with the independent endpoint change to \(3.31\times10^{-14}\) in the native replay. The old midpoint's real read moves from \(0.20946305\) to \(0.08015786\), then reaches \(-0.02932386\) at degree eighteen. At degree sixteen raising the support cap to eight gives \(0.07859201\). Degree-sixteen signed data ([archive reference 340](#research-archive-340)) · Additional matched forward tapes ([archive reference 342](#research-archive-342))

Keeping those same two time tapes fixed, lift the exact piecewise-polynomial cardinals from 84 to 108 energy nodes before applying the outward field. The complex read changes by \(6.117\times10^{-9}\) in magnitude. The one-label lift is an exact isometry because both Gauss rules integrate the squared degree-six polynomials. Its stored binary64 matrix differs from the exact lift by less than \(2.740\times10^{-16}\) in Frobenius norm. This is a comparison of energy samplers on the selected matter change. Fixed-history energy lift ([archive reference 343](#research-archive-343))

Refreeze the midpoint of the degree-fourteen and degree-sixteen band endpoints. The exact real cross read of these two rounded endpoints is \(0.184559658758912\) to the shown precision. The Golden reciprocal-gain integral gives a sufficient physical threshold below \(0.031803923\). The four finite overlaps at cutoffs \((14,6),(16,6),(18,6),(16,8)\) are \(0.23952399,0.24979780,0.12620189,0.24568830\). The smallest finite margin exceeds \(0.09439796\). Averaging all four band endpoints gives margin above \(0.14340874\). The recorded optimized combination has worst normalized finite margin above \(0.34774925\), with most of its weight on the endpoints at degree fourteen and eighteen. Exact midpoint threshold ([archive reference 344](#research-archive-344)) · Four-way exact energy-cardinal Gram and gain data ([archive reference 342](#research-archive-342))

The matched degree-sixteen adjoint on the new midpoint has exact cold-Gaussian real overlap in \([0.24979779712500122,0.24979779712500128]\), and its terminal mismatch in the exact cardinals is below \(1.418\times10^{-15}\). Increasing the degree to eighteen gives a signed correction \(-0.123595907386+0.009156621276i\). At the same degree sixteen, the added support-eight sector gives \(-0.004109492385+0.001093736785i\). The two independent finite endpoint differences agree with these integrals to within \(1.35\times10^{-13}\). This localizes the larger signed change to the primary expansion over these controls. A sign for the physical continuum still requires the corresponding continuous energy and remaining matter comparison. Exact new adjoint endpoints and signed extensions ([archive reference 345](#research-archive-345))

The midpoint of the degree-fourteen and degree-eighteen endpoints has a sufficient physical threshold below \(0.026668740\) and a worst finite margin above \(0.13825835\) on the same four tapes. Its prepared degree-eighteen terminal has exact-cardinal rounding error below \(9.812\times10^{-16}\). The four-tape Gram calculation chooses a terminal and verifies its finite performance. The physical sign still requires control of the signed continuum correction for that terminal. Bracketing terminal, exact gain and held-out margins ([archive reference 346](#research-archive-346))

Running the matched degree-eighteen adjoint gives the exact cold-Gaussian real overlap in \([0.17560071217218223,0.17560071217218230]\) and terminal mismatch below \(1.467\times10^{-15}\). Subtracting the sufficient threshold and terminal error leaves a downward allowance above \(0.14893197\). The certified order-24 Wilson atlas costs less than \(0.012782237\) on this terminal, so the remaining signed continuum correction may cost up to \(0.13614973\) after that substitution. Matched adjoint and new budget ([archive reference 347](#research-archive-347)) · [Continuum kernel substitution](#carry-the-occupied-energy-atlas-into-both-endpoint-budgets)

#### Compress the degree-eighteen time defect in two bases

Use the distinct rounded Ritz representations \(f(t)=F e^{-itE}a\) and \(z(t)=Z e^{-i(t-1)D}b\) on the matched degree-eighteen forward and adjoint tapes. Work with the self-adjoint atlas generator \(H\) after charging its physical substitution above. Set \(r_f=Hf-i\partial_t f\), \(r_z=Hz-i\partial_t z\), and \(L=-i\int_0^1\langle r_z(t),f(t)\rangle dt\). Differentiating \(\langle z(t),e^{-itH}\eta\rangle\) and inserting forward Duhamel for the second argument gives the signed linear term \(L\) and a triangular remainder. Cauchy–Schwarz bounds that remainder by
\[
\left(\int_0^1(1-t)\|r_f(t)\|^2dt\right)^{1/2}
\left(\int_0^1t\|r_z(t)\|^2dt\right)^{1/2}.
\]
Using the exact Gaussian pairing \(\langle z(0),\eta\rangle\) as the center, the forward origin correction costs at most \(2\|Z\|\|b\|\,\|\eta-f(0)\|\). The exact-cardinal Gram defects of the two tapes are below \(7.5290\times10^{-8}\) and \(8.0799\times10^{-8}\). The forward origin error is below \(6.5459510\times10^{-5}\), including the Gaussian cardinal complement. Charging it leaves \(0.13609571\) of sufficient downward allowance. Two-tape mode and launch enclosures ([archive reference 348](#research-archive-348))

The coefficient covariances use the finite Golden Bridge integrals \(J(E_j-E_k)\) and \(K(E_j-E_k)\) from the time-defect proof. For the adjoint, use \(\tau=1-t\) and replace \(E\) by \(-D\), so the weight is again \(1-\tau\). Keep the first fourteen covariance axes of each history as rounded vectors and enclose their complements in Arb. The omitted directions cost less than \(0.00075234\) on \(L\) and less than \(0.00048959,0.00032997\) on the forward and adjoint residual norm integrals. Sixteen axes reduce the signed tail below \(1.579\times10^{-5}\). With fourteen axes, physical intervals with \(\operatorname{Re}L_{14}\ge-0.006\) and both retained residual norms at most \(0.35\) would suffice. The physical actions of these directions decide this new test. [Golden time covariances](#reduce-the-odd-sign-to-finite-time-residual-moments) · Coefficient axes, tail intervals and data custody ([archive reference 348](#research-archive-348))

#### Enclose the degree-eighteen vacuum and ground-pair time form

On the two matched degree-eighteen tapes, the subspace of two supports at primary degree zero has the unique identical-pair coefficient \(\sqrt2\). In flat spectral normalization the vacuum-to-pair kernel before this coefficient and the drive is
\[
\frac{\sqrt{\mu'(r)\mu'(s)\mu'(x)}}{4\sqrt{G_2(r,s)}}
e^{-.0375(r^2+s^2)-.075x^2} G_1(r,x)G_1(s,x).
\]
The reverse term is its adjoint. The exact Golden time integral joins the mode coefficients of both histories. A rounded rank-fourteen factorization with Arb remainder charges less than \(5.269\times10^{-8}\) on the two spatial contractions. For each factor, the two \(G_1\) factors give a common Gram contraction on the input label. In the box \(r,s\le12,\ x\le8\), a 45-node Gauss rule per subpanel integrates the single-axis complex analytic extension with the same \(\varphi^2\) ellipse as the earlier pair calculation. This costs less than \(5.39\times10^{-22}\) in the integral. [Kernel and analytic bound](#bound-the-higher-degree-occupied-coupling-on-the-physical-energy-box) · Ground-pair executable ([archive reference 349](#research-archive-349))

The discarded vacuum-input region forces a high active input on each creation, since the vacuum lies on equal left and right labels. The two input heat factors give an operator gain below \(0.284082\) on \(x>8\), including the drive and identical-pair factor. On a high pair-output label only the creator on that side changes the energy. The corresponding output-boundary gain is \(\sqrt{(1+.075\cdot12^2)e^{-.075\cdot12^2}/(4(.075)^2\tanh(12\pi))}\) before the opposite field. Combining the two possible output labels in squared norm gives operator gain below \(0.757359\). With these gains the direct energy tails and arithmetic cost less than \(0.000447710\). The full physical signed ground-pair integral has real part in \([0.00189826,0.00279380]\) and imaginary part in \([-0.00777876,-0.00688323]\). Its finite 84-node center is \(0.00234604-0.00733105i\). This certifies one complex block of the frozen-history form. The diagonal phase term and the other matter blocks still enter the full residual. Heated boundary estimates ([archive reference 309](#research-archive-309)) · Physical interval and independent finite control ([archive reference 350](#research-archive-350))

At positive even primary degree \(j\), apply the real normalized Wilson polynomial in \(u=x^2/64\) before the common \(G_1\) contraction. Each coefficient at fixed \(r,s\) pairs with the corresponding scalar \(u^k\) moment. The recurrence encloses the sample rounding, and the exact heated edge gains apply after projection onto any even pair primary. At degree two the full physical real interval is \([-0.00417187,-0.00256240]\). At degree four it is \([-0.00962669,-0.00808521]\). The independent 84-node centers lie inside the respective physical complex intervals. Degree-two and degree-four time forms ([archive reference 351](#research-archive-351))

#### Subtract the complete degree-eighteen vacuum form

The opening connects the zero-signal vacuum only to the vacuum and the identical support pair. Each frozen tape ends at primary degree eighteen, so the linear vacuum-to-pair and reverse sum has the ten even degrees from zero to eighteen. Degrees zero and fourteen give positive real contributions. The other eight give negative real contributions. Adding the signed pair intervals and the physical vacuum diagonal gives a real interval of \([-0.18305934,-0.17125632]\) for the vacuum-involving linear generator form. The imaginary part lies in \([-0.02596363,-0.01416061]\). All ten physical intervals and the vacuum diagonal ([archive reference 352](#research-archive-352))

Evaluate the same kernels independently at the exact 84 Gauss nodes of the archive, with their physical quadrature weights. The heated Wilson recurrence bounds each sampled kernel and its rounding. The full Golden time coefficient matrix then contracts the direct and reverse products with both tapes. The exact collocated real interval, including the vacuum diagonal, is \([-0.17718179,-0.17713916]\). Each independent native pair center lies inside both its physical interval and its exact collocation interval. Enclosing the diagonal difference before addition gives a total physical-minus-collocated vacuum correction of
\[
\operatorname{Re}\delta L_{\rm vac}\in[-0.00592017,0.00592547],\qquad
\operatorname{Im}\delta L_{\rm vac}\in[-0.00592096,0.00592468].
\]
Exact collocation executable ([archive reference 353](#research-archive-353)) · Matched vacuum comparison ([archive reference 352](#research-archive-352))

The order-24 atlas may now be applied only on the occupied-to-occupied block. With \(Q\) the occupied projection, use \(H_*=H_{\rm phys}+Q(H_{\rm atlas}-H_{\rm phys})Q\). It is self-adjoint and \(\|H_*-H_{\rm phys}\|\le\|H_{\rm atlas}-H_{\rm phys}\|\), so the original atlas charge and global time-tail estimate still apply. The recorded full-precision lower endpoint for the vacuum correction leaves more than \(0.13017555\) for the occupied signed correction, the sampled generator-to-trial derivative mismatch, and the quadratic residual. The last residual still includes output degrees above eighteen. Matched time allowance ([archive reference 348](#research-archive-348)) · [Atlas transfer bound](#carry-the-occupied-energy-atlas-into-both-endpoint-budgets)

#### Integrate the matched odd trial derivative directly

Write the signed term as \(L=L_{\rm vac}+L_{\rm occ}+L_{\partial}\), with \(L_{\rm occ}=\int_0^1\langle z(t),-iQH_*Qf(t)\rangle\,dt\) and \(L_{\partial}=\int_0^1\langle\partial_t z(t),f(t)\rangle\,dt\). The exact Golden time matrix \(M_{ij}\) already carries the phases of both histories. Differentiating the adjoint multiplies its row by \(iD_i\) after conjugation. Thus \(L_{\partial}=\sum_{ij}iD_i M_{ij}(Z^\dagger F)_{ij}\). The two tapes have the same exact cardinal basis, so the large overlap matrix can be formed in row blocks. Bound each block's dot rounding in Frobenius norm and contract the resulting error with the exact derivative time matrix. Matched derivative executable ([archive reference 354](#research-archive-354))

The real derivative lies in \([0.94940579685,0.94940579840]\). With the complete vacuum form this bounds \(\operatorname{Re}(L_{\rm vac}+L_{\partial})\) below by \(0.76634646137\). Call the product of the two time-weighted residual norms \(R_{\rm quad}\). The odd determinant follows if \(R_{\rm quad}-\operatorname{Re}L_{\rm occ}<0.90244217\). Keeping fourteen Golden time axes in each history still suffices if \(R_{\rm quad}-\operatorname{Re}L_{\rm occ,14}<0.90168984\), using the existing time-tail charge. This route requires the physical occupied signed form and the two weighted residual bounds. It integrates the trial derivative without an estimate of the collocated propagation defect. Derivative interval and remaining sufficient targets ([archive reference 355](#research-archive-355)) · Time compression bound ([archive reference 348](#research-archive-348))

#### Fold the occupied time form across boundary exchange

Write \(C_R,A_R=C_R^*\) for right support creation and annihilation and \(\mathcal R\) for boundary exchange with the degree phase. After projecting both frozen occupied histories to exchange even, \(A_Lf=\mathcal R A_Rf\) and \(C_Lf=\mathcal R C_Rf\). The occupied generator pairing is \(-igA\) times
\[
\langle z,D f\rangle+2\langle A_R z,\mathcal R A_R f\rangle
+\langle A_R z,\mathcal R C_R f\rangle+\langle C_R z,\mathcal R A_R f\rangle,
\]
where \(D\) is the physical scalar insertion. In each mixed term one leg annihilates from a stored primary. The intermediate support is one, three or five and its degree is at most eighteen. The scalar insertion contains the full virtual return. This is an exact angular reduction of the occupied signed form. [Normal-order identity](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner) · Matched contraction ([archive reference 356](#research-archive-356))

On the 84-node grid the four terms give total \(-0.7722453181+0.1949776168i\). The three real scattering contributions are about \(-0.41642502,-0.18285923,-0.03144937\). The radial scalar has real part near \(-2.90714\times10^{-5}\). Lifting the same exact cardinal histories to 108 nodes changes the complex total by about \(4.456\times10^{-9}\). The signed linear term is stable across these energy samples. The continuous spatial integration and the high matter return still enter the physical proof. Both energy controls with all occupied terms ([archive reference 357](#research-archive-357))

#### Track the fixed odd terminal through the next primary degrees

In the same \(C=24\) energy corner, restrict both tapes to positive boundary exchange. This removes an adjoint terminal component of norm about \(0.23032\) while the archived forward initial component removed has norm below \(1.76\times10^{-16}\). With fourteen weighted Golden time directions per history, the finite degree-nineteen and degree-twenty outward actions have product \(0.58421733\). This partial native product exceeds the available \(0.13017555\) after the vacuum contribution is charged. Weighted outward currents ([archive reference 358](#research-archive-358))

Retain the original Gaussian launch and fixed terminal while enlarging the native primary cutoff. The signed real read is \(0.17560071\) at degree eighteen, \(0.07628841\) at twenty, \(-0.00791346\) at twenty-two, and \(-0.06104621\) at twenty-four. The compressed Golden time integral gives the degrees eighteen-to-twenty and eighteen-to-twenty-two changes \(-0.09931230+0.00353096i\) and \(-0.18351418+0.00378693i\), respectively. Each reproduces the independent native endpoint difference within \(4.24\times10^{-13}\). At degree twenty-two the support-two degrees twenty and twenty-two account for a real change of about \(-0.09084722\). Every displayed outgoing sector has a negative real contribution. Lifting the same degree-eighteen and degree-twenty-two histories from 84 to 108 energy nodes changes their complex correction by about \(5.759\times10^{-9}\). The 69 Golden time shell starts use 54 first-digit addresses on each root and resolve all 69 with two digits. Matched higher endpoints ([archive reference 359](#research-archive-359)) · Signed return per outgoing sector ([archive reference 360](#research-archive-360))

#### Read two odd hot-band directions through one positive metric

Use the two original hot-band terminal columns \(T=[\zeta_{18},\zeta_{22}]\), each restricted to \([3.15,5.00]\), from the two named forward tapes. Let \(\widehat G\) be Bob's positive lower gain in the unit \(6.7079\times10^{-10}\), let \(D=T^*\widehat G^{-1}T\), and write \(b=T^*u_C\) for the two physical complex overlaps. The orthogonal projector onto the range of \(\widehat G^{-1/2}T\) gives
\[
\|\widehat G^{1/2}u_C\|^2\ge b^*D^{-1}b.
\]
On the full opening, retain the positive population inside \(C=24\). The energy-exit correction on \(\|D^{-1/2}b\|\) costs at most \((\Lambda_C^2/2)\sup\widehat G^{1/2}\). Thus an exact corner amplitude above \(0.011964712\) suffices in this projection. If \(\widetilde b\) is a frozen overlap vector, certifying \(\|D^{-1/2}(b-\widetilde b)\|\) below its recorded margin gives the physical sign. [Single-direction gain inequality](#use-the-reciprocal-of-bobs-full-band-gain) · Rank-two data and corner threshold ([archive reference 361](#research-archive-361))

Each metric entry is the real integral of the corresponding complex polarization of \(T^*e^{-r\widehat G}T\). The exact step-gain cell integrals on \(r=\rho^j v/109\) agree with the direct inverse metric entry by entry. Both roots use 54 first-digit addresses for the 84 retained endpoints and separate all 84 through two digits. At degree twenty-two, the exact projected amplitude of the frozen endpoint exceeds \(0.08590807\), leaving more than \(0.07394336\) of detector-coordinate allowance. On held-out degrees fourteen, sixteen and twenty the amplitudes exceed \(0.04274818,0.07394177,0.08040139\). This resolves the finite sign change of the old direction through a positive two-coordinate read. The true continuum overlap vector still needs its evolution enclosure. Archived detector coordinates ([archive reference 361](#research-archive-361)) · [Golden integral derivation](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover)

Use the same stored directions and metric on the separate packed degree-twenty-four forward orbit. The exact detector amplitude of its frozen endpoint exceeds \(0.07650853\), leaving over \(0.06454382\) of detector-coordinate allowance. The normalized phase \(c=D^{-1}\widetilde b_{22}/\|D^{-1/2}\widetilde b_{22}\|\) may be frozen using degree twenty-two. Rounding \(c\) and enclosing \(c^*Dc\) gives a sufficient real overlap below \(0.011964712\). Its real overlap on the independent degree-twenty-four endpoint exceeds \(0.07112408\). Independent degree-twenty-four detector read ([archive reference 362](#research-archive-362))

The same frozen detector at degree twenty-six gives amplitude above \(0.06282436\). The fixed degree-twenty-two phase there has real overlap above \(0.04698526\), so the two allowable losses from this endpoint exceed \(0.05085964\) for the joint metric and \(0.03502054\) for the fixed phase. The real decrement from degree twenty-four to twenty-six is larger than the decrement from twenty-two to twenty-four. These cutoff changes give no decreasing geometric tail bound. Degree-twenty-six holdout and both detector reads ([archive reference 362](#research-archive-362))

The matched degree-twenty-two adjoint for that same rounded phase has exact Gaussian launch read in \([0.08590807596383075,0.08590807596383081]\). Packing one coordinate per exchange pair leaves the exact physical scalar test unchanged. The terminal projection, preparation and saved-coordinate rounding cost less than \(5.242\times10^{-14}\). After charging the physical threshold and this error, more than \(0.07394336486\) is available for downward physical propagation correction. Native adjoint and interval Gaussian center ([archive reference 363](#research-archive-363))

The signed degree-twenty-two to degree-twenty-four return of the new phase is \(-0.01478398733-0.00192476974i\) on the matched native atlas. It agrees with the independent endpoint difference within \(2.80\times10^{-14}\). The separate partial outward norm product through degree twenty-four is \(0.20915003\), so the sign and phase of the physical return are still required. Matched phase return and weighted outward controls ([archive reference 364](#research-archive-364))

Holding the same phase through degree twenty-six gives total change from degree twenty-two of \(-0.03892281495-0.00370402926i\), with endpoint disagreement below \(1.80\times10^{-13}\). A separate phase chosen to maximize the lowest read over degrees eighteen, twenty, twenty-two and twenty-four has a training minimum in \([0.05698245107,0.05698245277]\). This is the distance from zero to the convex hull of the inverse-metric detector coordinates. The fitted phase gives a degree-twenty-six read near \(0.02975935\). The original degree-twenty-two phase retains the larger held-out margin. Signed degree-twenty-six return ([archive reference 364](#research-archive-364)) · Convex phase comparison ([archive reference 365](#research-archive-365))

For the two physical adjoints, let \(E_z\) be the Gram with entries \(\int_0^1 t\langle r_{z_i}(t),r_{z_j}(t)\rangle dt\). Let \(F=\int_0^1(1-s)\|r_f(s)\|^2ds\). If \(r\) is the vector of two triangular Duhamel errors, this Gram gives the bound
\[
\|D^{-1/2}r\|\le\sqrt{F\,\|D^{-1/2}E_z D^{-1/2}\|}.
\]
To prove it, pair \(D^{-1/2}r\) against a unit vector \(v\), apply the triangular bound to the single adjoint with coefficients \(D^{-1/2}v\), and take the supremum. With a frozen phase \(c\), the directional charge is \(\sqrt{F c^*E_z c}\). The signed first correction can likewise be paired against \(c\) before bounding the error. Since \(\operatorname{Re}c^*b\le\sqrt{c^*Dc}\|D^{-1/2}b\|\), one enclosed physical directional correction suffices when its signed margin clears the threshold. The fixed phase and the joint metric yield explicit targets on the matched hot-band receiver. [Golden time residual identity](#reduce-the-odd-sign-to-finite-time-residual-moments)

#### Enclose the vacuum-to-pair action on the forward tape

For an archived time slice with vacuum wavefunction \(f_0(x)\) in the flat energy measure, apply the physical right creator first. Its one-support wavefunction at left label \(x\) and right label \(r\) is \(f_0(x)V_x(r)\), where
\[
 V_x(r)=\tfrac12e^{-.0375(x^2+r^2)}\sqrt{G_1(r,x)\mu'(r)} .
\]
The left creator preserves \(r\) and uses the Wilson kernel \(W_{1,j}(r,s,x)\) of outgoing left label \(s\). With the real primary gauge fixed by its creation coefficient, the even-degree outgoing component of the opening is
\[
 -igA\sqrt2 \int_0^{\sqrt{420}}
 f_0(x)V_x(r)W_{1,j}(r,s,x)\,dx .
\]
The factor \(\sqrt2\) follows by multiplying the identical-pair creation coefficient by the angular Wilson factor. Odd degrees vanish by Bose symmetry. The exact order follows from commutation of the opposite-boundary creations.

Integrate each physical cardinal with the analytic gamma and heat majorant in the input variable. Across three times and three fixed exterior label pairs, all even degrees through fourteen have input-collocation discrepancies below \(1.071\times10^{-8}\). The unretained degree-fourteen amplitude can be large on these same physical slices. At time zero and labels \((r,s)=(3.775,3.8)\) its imaginary magnitude exceeds \(1.39415\) in flat energy coordinates. This isolates a real omitted-primary action at the fixed labels. The physical pair contribution to the full integrated signed residual still requires the exterior energy integrals and the occupied input terms. Pointwise continuum intervals and controls ([archive reference 366](#research-archive-366)) · Validated kernel calculation ([archive reference 367](#research-archive-367))

At \(C=24\), hold the original adjoint and the enlarged forward orbit fixed and lift their exact cardinal polynomials into finer energy quadratures. The full signed vacuum–pair form, including both creation and annihilation, is \(-0.087012756874-0.073043184749i\) at the original 84 nodes. Doubling the nodes on every panel changes it by \(1.73\times10^{-10}\) in modulus. The independently overintegrated 120- and 168-node values agree within \(4.2\times10^{-14}\). All angular matrix elements between the stored vacuum and pair modes are included. The separately certified physical vacuum-to-vacuum correction has real interval \([-1.15938,-1.15653]\times10^{-12}\) on those same histories. The vacuum–pair quadrature comparison measures the numerical scale of the correction. An interval bound for its full three energy legs and enclosures of the occupied-to-occupied terms remain open. Physical vacuum interval and matched energy holdouts ([archive reference 368](#research-archive-368)) · Vacuum–pair replay ([archive reference 369](#research-archive-369))

#### Contract the third action in an exact bosonic primary Gram

At fixed occupation \(N\) and total degree \(d\), let \(h=N+d\). The highest-weight projector on this space is
\[
P_h=\sum_{k=0}^d
\frac{(-1)^k}{k!\,(2h-2)^{\underline{k}}} L_+^k L_-^k .
\]
On a descendant at depth \(j\) its \(k\)-th ladder product has eigenvalue \(j^{\underline{k}}(2h-j-1)^{\underline{k}}\). The finite Chu–Vandermonde sum gives \((1-j)_j/(-(2h-2))_j\), which is one at \(j=0\) and zero for \(1\le j\le d\). In the unnormalized oscillator monomials \(\prod_m(\sqrt{m+1}\,a_m^\dagger)^{n_m}\Omega\), each ladder action moving a mode \(m\) has coefficient \(n_m(m+1)\) and the squared norm is \(\prod_m n_m!(m+1)^{n_m}\). This makes the projector and its Gram entries rational. [Chu–Vandermonde identity](https://dlmf.nist.gov/15.4.E24)

For each even incoming two-particle degree \(a\le d\), project the monomial with modes \(0,a\) by \(P_{2+a}\). Denote the result \(p_a\) and insert the mode \(d-a\) before applying the three-particle projector \(P_{3+d}\), giving a vector \(z_a\). The fixed-label third-action norm is the quadratic form of \(\langle z_a,z_b\rangle\) on the corresponding Wilson energy integrals. Each integral includes the physical angular factor \(\sqrt{\omega(2+a,d-a)}\), the reciprocal norm \(1/\|p_a\|\) and the same heat factors as the original field. The phases from the two creations combine to \((-i)^d\). The identity \(\omega(1,a)\|p_a\|^2=2\) recovers the second-action Bose factor exactly. Independent finite angular coordinates give normalized Gram entries within \(2.0\times10^{-15}\) at degrees 0, 6 and 26.

The Gram can also be computed by integer nullspace elimination. Let \(K\) contain a basis of the kernel of total \(L_-\) on the occupation monomials, let \(D\) be their diagonal squared-norm matrix, and let the columns of \(V\) contain the inserted sources before the final projection. The orthogonal projector onto the primaries in this metric is \(K(K^{\mathsf T}DK)^{-1}K^{\mathsf T}D\). Thus the projected Gram is
\[
(K^{\mathsf T}DV)^{\mathsf T}(K^{\mathsf T}DK)^{-1}(K^{\mathsf T}DV).
\]
If the kernel is zero, the Gram vanishes. The nullspace and the metric make this a rational computation. It agrees entry by entry with the explicit projector in every three-support degree through 40 and in the tested four-support degrees \(0,2,6,10,14\). In one local run the three-support angular stage took \(0.258\) seconds through degree 40, compared with \(15.66\) seconds for repeated ladder projection. The energy integrations have a separate cost. Exact agreement and timings ([archive reference 370](#research-archive-370))

At \(s=3.76560749436164,\ t=4.8\) the degree-zero squared norm of the third creation on the analytic second-action surrogate is enclosed around \(9.726278\times10^{-8}\). At degree 26, fourteen source terms land in a rank-five Gram. The corresponding squared norm lies in \([2.65967492612,2.65967492614]\times10^{-27}\). Dropping the coherent cross terms gives about \(1.625\times10^{-27}\) at the same point. The pointwise calculation uses the surrogate with its separate uniform \(L^2\) error. The full third-column Gram still needs its outgoing-energy integrals and the remaining degrees. Enclosed third-action coordinates ([archive reference 371](#research-archive-371)) · Rational projector and energy integrals ([archive reference 372](#research-archive-372))

#### Integrate the third creation in a common Wilson energy weight

Let \(p_a(s,u)\) be the divided degree-\(a\) two-support amplitude polynomial and \(w=2+a\). Use the degree-330 multiplier \(Q(u)\) on the window \(0\le x\le220\) from the uniform Gaussian approximation above. At fixed spectator \(s\), the \(j\)-th outgoing auxiliary coefficient is the divided \(j\)-th component of \((Qp_a)(J_{s,t}^{(w)})e_0\). The diagonal in the divided recurrence is affine in \(t^2\), the lower link has magnitude one, and the upper link is a quadratic polynomial in \(t^2\). Horner's rule therefore gives the whole coefficient as a polynomial in \(t^2\). After \(k\) steps of a degree-\(m\) polynomial, indices above \(\min(k,m-k+h)\) cannot reach the retained head \(j\le h\) in the remaining steps. Pruning those indices preserves every coefficient in that head.

Write \(L_j^{(w)}\) for the product of the first \(j\) positive Wilson links. From the gamma recurrence,
\[
\big(L_j^{(w)}(s,t)\big)^2\,G_{w+1}(s,t)
  = \kappa_{w,j}^2 G_{w+1+j}(s,t),
\]
where \(\kappa_{w,j}^2\) is a product of positive rational constants. At common total degree \(d=a+j\), every incoming channel thus shares the same \(G_{3+d}(s,t)\). Its remaining signed polynomial vector is contracted with the rational bosonic Gram. For the unsymmetrized head the same auxiliary polynomials are squared separately. The ratio \(G_{3+d}/G_1\) is itself a polynomial in \(t^2\), so the head sums use one common analytic energy density over \(0\le t\le\sqrt{420}\). [Wilson recurrence and weight](https://dlmf.nist.gov/18.25) · Integrated polynomial compiler ([archive reference 373](#research-archive-373))

The degree-zero physical squared norm of this third-creation surrogate, integrated over the entire active output interval at \(s=3.76560749436164\), lies in \([5.406266544252185,5.406266544252187]\times10^{-7}\). It receives only the degree-zero incoming term. The physical \(L^2\) error of the two successive approximations is below \(2.133\times10^{-12}\) by the preceding Wilson bounds. Using the exact second-link normalization at the same spectator gives a lower bound \(0.0588504\) on the third link. This lower bound uses one positive component of the third action. Integrated mass ([archive reference 374](#research-archive-374)) · Second-link normalization ([archive reference 167](#research-archive-167))

A complementary norm charge covers every outgoing primary. For each incoming copy, the all-degree unsymmetrized square is the scalar moment \(\langle e_0,(Qp_a)(J_{s,t}^{(w)})^2e_0\rangle\) times its \(G_{w+1}\) energy density. Subtract the integrated unsymmetrized head from the sum of these moments. The positive difference gives a squared-norm bound on the omitted part after multiplication by three, the squared Bose symmetrization bound. This needs only scalar Jacobi moments for the all-degree term. It avoids constructing a three-particle primary basis beyond the retained head.

One can sum all the unsymmetrized degrees before doing the outgoing-label integration. For each incoming normalized copy let \(h_a(s,x)\) be the analytic second-action wave with the factor \(e^{-b x^2/2}\) removed, and put \(g_R(x)=\int_0^R G_1(t,x)e^{-b t^2}d\mu(t)/(4M^2)\). Wilson Parseval gives exactly
\[
U_{\rm total}(s)=\int_0^\infty \sum_a|h_a(s,x)|^2 |Q(x^2)|^2 g_R(x)\,dx .
\]
The sum over \(a\) has the common \(G_1(s,x)\mu'(x)e^{-bs^2}\) density times a polynomial in \(x^2\). The gamma recurrence absorbs the entire Wilson link ratio. Integrate \(x\le R\) with the real scalar kernel \(g_R\). On a complex ellipse for \(x\), log-concavity of the real gamma kernel and the \(\sinhc\) strip estimate give \(|g_R(x)|\le k_*\sec^2(\pi|\operatorname{Im}x|)\). For an ellipse of the \(t\) integral at real \(x\), the same bounds replace the incoming label by zero in the majorant. The omitted input region \(x>R\) is part of the already bounded unsymmetrized creation error, since the physical cutoff multiplier vanishes there. It adds at most \((1.843\times10^{-12})^2/3\) in squared norm for the degree-330 multiplier. This gives an independent all-degree norm using two scalar energy integrals. Positive Parseval integrator ([archive reference 375](#research-archive-375)) · Compact prototype ([archive reference 376](#research-archive-376))

The one-support return uses the same divided source polynomials. If \(r_s(t)\) is the integral of \(\sum_{a\le24,\ a\ {\rm even}} H_a(s,x,t)p_a(s,x^2)\) against \(G_1(t,x)e^{-bx^2}d\mu(x)/(2M^2)\), the return wave is \(r_s(t)a_s(t)\). Here \(H_a\) is the Wilson polynomial with its link product restored and \(a_s\) is the first field vector. Integrate both \(|a_s|^2r_s(t)\) and \(|a_s|^2r_s(t)^2\) to isolate the part orthogonal to the first occupied anchor. For the independent degree-zero incoming control those integrals are \(1.457825981800246\times10^{-4}\) and \(1.867418433578228\times10^{-6}\) to the shown precision. Return integration ([archive reference 240](#research-archive-240)) · Degree-zero return control ([archive reference 377](#research-archive-377))

Retaining all incoming degrees through 24 at the fixed hot spectator gives the parallel pairing \(1.560980445545549\times10^{-4}\) and the squared return norm \(2.6233648417126694\times10^{-6}\) to the shown precision. Subtracting the squared parallel projection, with the exact first-link interval, gives an orthogonal one-support mass above \(1.73427957198157\times10^{-6}\). Its sum with the degree-zero three-support mass is a lower bound on the orthogonal third-action squared norm of the surrogate. Apply the norm error \(2.133\times10^{-12}\) after taking a square root and divide by the upper bound on \(\|P_{\le24}v_2\|\). This certifies **\(\beta_3>0.1207210\)** at the fixed spectator. The full return integrates both active labels, and its parallel pairing checks the adjunction relation \(\langle a_s,y_sP_{\le24}v_2\rangle=\|P_{\le24}v_2\|^2\) within the surrogate charge. Full one-support return receipt ([archive reference 378](#research-archive-378)) · Physical third-link lower bound ([archive reference 379](#research-archive-379))

The all-degree integral encloses \(U_{\rm total}\) in \([3.8093622792328925,3.8093622792328936]\times10^{-7}\). There is one three-occupation monomial at degree one, with modes \((0,0,1)\). Total lowering takes it to twice the degree-zero monomial, so the degree-one primary Gram vanishes. The auxiliary unsymmetrized degree-one mass \(1.2049030005137493\times10^{-7}\) can therefore be subtracted before charging the physical complement. With the orthogonal one-support return \(A\), coherent creation head mass \(H\), and unsymmetrized head mass \(U_{\le d}\), the full orthogonal action on the surrogate satisfies
\[
A+H\ \le\ \|z_{\mathrm{sur}}|^2\ \le\ A+H+3(U_{\rm total}-U_{\le d}).
\]
For \(d=1\) the residual unsymmetrized mass is at most \(8.024\times10^{-8}\). Taking square roots, charging the physical wave error, and normalizing gives \(\beta_3\in[0.12072105376921148,0.12694732688541632]\). This is an enclosure of the full physical link at the fixed spectator, including the outgoing primary tail. All-degree Parseval data ([archive reference 380](#research-archive-380)) · Degree-one exclusion ([archive reference 381](#research-archive-381)) · Link enclosure ([archive reference 382](#research-archive-382))

Integrating the coherent head through degree four increases \(H\) to \(6.606106606899049\times10^{-7}\) to the shown precision. The remaining unsymmetrized mass is below \(2.6650\times10^{-9}\). Joining the independently integrated return and Parseval total gives the sharper full-link enclosure **\(\beta_3\in[0.12386370727927622,0.12407028233852806]\)**. This adds all omitted high degrees through the same positive bound. The degree-four job finished in 88.29 seconds after the degree-40 attempt exceeded its 840-second limit. Degree-four coherent and auxiliary norms ([archive reference 383](#research-archive-383)) · Third link with the entire complement ([archive reference 183](#research-archive-183))

Through degree twelve the auxiliary complement is below \(1.745\times10^{-13}\) in squared norm and the physical three-support complement is below \(7.2340\times10^{-7}\) in norm after adding the wave error. Joining the independent one-support return tightens the full link to **\(\beta_3\in[0.12390533160173994,0.12390534547696935]\)**. This reduces the frozen third-column linear time charge to \(1.364\times10^{-6}\). In the next physical action the discarded three-support tail feeds the two-support return with operator norm at most \(\sqrt{3k_*}\). Thus its error in the unnormalized two-support wave is below \(5.932\times10^{-7}\), before using any additional localization. Degree-twelve coherent and auxiliary norms ([archive reference 384](#research-archive-384)) · Third-link and time-charge enclosure ([archive reference 191](#research-archive-191)) · Occupied Parseval bound ([archive reference 50](#research-archive-50))

Through degree eighteen the auxiliary squared complement is below \(2.027\times10^{-16}\), making the full three-support tail above that degree smaller than \(2.4661\times10^{-8}\) in norm after charging the wave approximation. The exact third link lies in \([0.1239053343310316,0.12390533469394473]\), and its mismatch with the frozen link costs less than \(3.050\times10^{-8}\) in the linear time-defect term at the frozen hot spectator. The same physical link tightens the incoming tail above degree twelve by subtraction of the explicitly integrated lower-degree mass and one-support norm. Degree-eighteen coherent and auxiliary norms ([archive reference 385](#research-archive-385)) · Full third-link and time-charge certificate ([archive reference 207](#research-archive-207))

#### Normalize the third occupied anchor across the hot bands

The exact three-support degree-zero channel is positive. Writing \(\mu'(t)\,dt=d\mu(t)\) and \(R=\sqrt{420}\), its flat wave on \(y_sP_{\le24}v_2\) is
\[
\frac{\sqrt6}{8 M^3} e^{-b(s^2+t^2)/2}
\sqrt{\frac{\mu'(t)}{G_3(s,t)}}
\int_0^R\!\!\int_0^R
 G_1(s,u)G_1(x,u)G_1(t,x)\,e^{-b(u^2+x^2)}\,d\mu(u)d\mu(x).
\]
The two successive degree-zero insertions supply Bose factors \(\sqrt2\) and \(\sqrt3\). The \(G_2(s,x)\) factors of the two field kernels cancel. Higher incident primary degrees cannot contribute because creation can only increase degree.

Restrict \(u,x\) to \([2.8,11]\) and \(t\) to \([3.6,7.8]\). For each spectator cell, positive interval products bound every path from below. In the final square use an upper bound on \(G_3(s,t)\) from the product gamma recurrence. At intermediate width \(0.03\) the uniform norm lower bound for this component is \(2.26441\times10^{-4}\) over \(3.55\le s\le4\). The exact degree-\(\le24\) second occupied norm obeys \(\|P_{\le24}v_2\|^2\le2\int |a_s(x)|^2k(x)\,dx\) by occupied Parseval and Bose symmetrization. The analytic estimate gives \((2k_*k_{**}e^{-b(3.55)^2})^{1/2}<0.098775\) in norm. Integrating the full positive norm kernel by upper cells of width \(0.10\) gives \(0.03960005\) uniformly. Pair the denominator upper with the numerator lower on each spectator cell. The third link after removing the projection onto the first occupied vector exceeds **\(0.0090227\)** throughout the three bands. Its normalized physical cyclic vector exists on the full integration domain. This lower bound leaves the error in the later columns and the physical vacuum population to be certified. Positive norm bounds ([archive reference 386](#research-archive-386)) · Interval kernel products ([archive reference 387](#research-archive-387))

The same positive channel also certifies nondegeneracy at later depths. With \(x_0=s\), \(x_n=t\), the degree-zero highest-occupation wave after \(n\) creations is
\[
\frac{\sqrt{n!}}{(2M)^n}e^{-b(s^2+t^2)/2}
\sqrt{\frac{\mu'(t)}{G_n(s,t)}}
\int_{[0,R]^{n-1}}
  \prod_{j=1}^{n}G_1(x_j,x_{j-1})
  \prod_{j=1}^{n-1}e^{-b x_j^2}\,d\mu(x_j).
\]
The \(G_w\) factors at every intermediate label cancel by the same consecutive Wilson normalizations, and the Bose factors multiply to \(\sqrt{n!}\). Project the degree-capped second anchor and the later orthogonal vectors as above. Each earlier vector has smaller largest support occupation, so subtraction in orthogonalization leaves this highest-occupation branch. The degree-zero branch is also unchanged by the rank-two correction. In the uncorrected field, all later normalization factors are at most one by contractivity, and the raw degree-zero norm divided by the second-anchor norm is a valid lower bound for each orthogonal link. For the corrected field the same argument divides that bound by at most \((1+\|e\|)^{n-3}\).

Use the same intermediate and outgoing windows as in the third-link bound. They give one nonnegative integral matrix that can be iterated without resolving higher primary coefficients. The bounds for links \(4,8,16,32\) respectively exceed \(4.0550\times10^{-4}\), \(2.6920\times10^{-9}\), \(1.6624\times10^{-19}\), and \(2.5761\times10^{-41}\) in the uncorrected field. The corrected links remain strictly positive throughout the same bands. This ensures the entire physical 32-coordinate construction exists, with their exact sizes still to be enclosed. Positive occupation paths ([archive reference 182](#research-archive-182)) · Interval recurrence ([archive reference 387](#research-archive-387))

#### Tighten the physical input-one diagonal from the same lab norm

The entire rotating received signal also follows from the lab product \(T=BA\). The two opposite-side intertwinements allow one to interpolate \(W(x)=T e^{i\lambda x Y_0}\) at the 271 cosine roots \(x_j\) and put the cardinal polynomials on the left:
\[
B S_1 A\eta=\sum_j \ell_j(X_0)T e^{i\lambda x_jY_0}\eta+\epsilon .
\]
At Bernstein parameter two, \(\|W(z)\|\le\|T\|\exp(3\lambda/4)\), so the polynomial and alias tails give \(\|\epsilon\|\le8\|T\|\exp(3\lambda/4)2^{-271}\). The cardinal row operator has squared norm below two by the same discrete identity as in the coherence proof. Its zero-root input vanishes by Bob's hot aperture. Summing the other 270 terms by Cauchy–Schwarz gives \(\|B S_1 A\eta\|\le\sqrt{540}\|T\|+\|\epsilon\|\) at the corner. [Cardinal row and zero-root identities](#use-one-vacuum-sector-field-for-the-entire-opening-calculation)

On \(C=48\), the all-weight signed radial calculation gives \(\|T\|<1.287961\times10^{-6}\). Thus the entire rotating received norm is below \(2.992952\times10^{-5}\) at the corner. Its squared norm is a unit-norm commuting population read, so the physical energy correction is at most \(2\Lambda_{48}^2\) in squared norm. The unrestricted rotating received norm is below \(3.006141\times10^{-5}\). The same lab norm and the reflected transfer factor give the unrestricted physical coherence upper bound \(|c|<1.16152\times10^{-5}\), including the aperture, interpolation and counter-rotating charges. Full C48 signed interval computation ([archive reference 388](#research-archive-388)) · Quadratic energy correction ([archive reference 29](#research-archive-29))

The physical input-one correction preserves total charge parity. In charge one, the received amplitude differs from the rotating value by at most the two-weak bound \(1.074\times10^{-7}\). The total norm in the other charge sectors is at most \(2.898139\times10^{-4}\) by the port-resolved first Duhamel estimate. The two contributions to Bob's excited probability add in squares. This gives \(q>0.4999999575\). Using the effective dark gain, \(|c|\le2\times10^{-6}\) would now require only \(M>0.023853\) on \([3.70,3.85]\) for a strictly positive odd determinant. [Port-resolved state bound](#tighten-the-counter-rotating-allowance-using-the-lab-ports) · [Effective dark-port gain](#charge-the-dark-port-lab-remainder-to-the-same-vacuum)

#### Reduce the other partial-transpose block to a received population

Exact excitation parity leaves two Choi coherences, \(c=J_{00,11}\) and \(d=J_{01,10}\). The odd block tests \(pq-|c|^2\). For the even block, Choi positivity before partial transpose gives \(|d|^2\le pq\). Trace preservation gives \(J_{00,00}=\tfrac12-p\) and \(J_{11,11}=\tfrac12-q\). It follows that
\[
J_{00,00}J_{11,11}-|d|^2\ \ge\ \tfrac12(J_{11,11}-p).
\]
In particular a physical received input-one population at least \(p\) clears the even block. [Exact parity blocks](jt-causal-receiver-convergence.md#bound-the-two-partial-transpose-blocks)

On input one project the exact endpoint to Alice's ground port, Bob's excited port and total excitation charge one. The rotating norm there is \(\|B_{10}S_1 A_{01}\eta\|\). One weak insertion changes total excitation by two, so it vanishes in this projection. The remainder within this port costs less than \(1.074\times10^{-7}\) in amplitude by the full two-kick norm estimate. Hence \(\|B_{10}S_1 A_{01}\eta\|>3.789\times10^{-5}\) suffices to give \(J_{11,11}>p\) using the previously certified \(p\le7.136\times10^{-10}\). This provides an independent population certificate for the even block if the odd determinant is nonnegative. Using the universal upper bound on \(p\), this rotating-only test would require a received amplitude above its certified all-weight upper bound. The even block therefore needs a state-dependent comparison of the physical populations or a direct enclosure of \(d\). Full two-kick charge ([archive reference 71](#research-archive-71)) · Physical upper bound on \(p\) ([archive reference 145](#research-archive-145))

#### Use Alice's retained port to sharpen the even-block test

Let \(\psi_i\) be the normalized final state on sender input \(i\), and index its branches by Alice and Bob's ports. Alice stays in port zero on input zero because its vacuum is supported in the cold aperture. Consequently
\[
|d|^2
=\tfrac14|\langle\psi_{1,A0,B0},\psi_{0,A0,B1}\rangle|^2
\le \tfrac p2\,m_A,\qquad
m_A=\|\psi_{1,A0}\|^2 .
\]
The opening and Bob's train preserve Alice's total port probability, so \(m_A\) can be enclosed immediately after her two pulses. On the rotating branch, at fixed right spectator \(s\) write \(m(s)\) for the norm squared of either clocked emission direction and \(h(s)=\langle v_2(s),v_1(s)\rangle\) for their signed overlap. With the original pulse angle \(a\), \(z=a\sqrt m\), and \(u=\cos z-\tfrac12 a^2\operatorname{sinc}^2(z/2)h\), the conditional emission probability is
\[
a^2\operatorname{sinc}^2(z)\bigl[m(1+|u|^2)+2\Re(u\bar h)\bigr].
\]
Integrate the interval upper enclosure of this positive function against the squared Gaussian seed on 1024 cold-label cells. The normalized corner probability is below \(0.497646674\). The integral includes the uniform \(m,h\) quadrature errors. The exact seed and the unrestricted rotating energy charge add less than \(8.0\times10^{-12}\). In the full lab a first weak insertion goes from charge one to charge three, so its norm bound \(3.149414\times10^{-4}\) adds in quadrature. The change within charge one is bounded by the two-insertion amplitude \(7.014\times10^{-8}\). This gives \(m_A<0.497647\), with the stricter value in the receipt. [Physical two-pulse preparation](#physical-alice-preparation) · Weak insertion and parity error ([archive reference 71](#research-archive-71)) · Alice probability interval ([archive reference 389](#research-archive-389)) · Executable ([archive reference 390](#research-archive-390))

Since \(p\le7.136\times10^{-10}\), the interval from the receipt gives \(m_A/(1-2p)<0.497647\). Therefore
\[
r\ge 0.497647\,p\quad\Longrightarrow\quad
(\tfrac12-p)r-|d|^2\ge0 .
\]
The bound cuts the sufficient input-one population by more than half and depends only on a measured population ratio. The unrestricted \(r/p\) comparison still requires a physical receiver read. Physical dark upper bound ([archive reference 145](#research-archive-145))

The refined 4096-cell integral bounds the rotating corner probability by \(0.451385820202\), and the unrestricted physical emission probability by \(0.451386013641\). Substituting this into the same determinant inequality gives
\[
r\ge0.451387p\quad\Longrightarrow\quad
(\tfrac12-p)r-|d|^2\ge0 .
\]
This sufficient ratio applies to the physical receiver with no signal, support or energy truncation. 4096-cell interval receipt ([archive reference 391](#research-archive-391))

#### Isolate the first weak term in the even coherence

Let \(u=S_0\eta\), \(v=S_1 A\eta\), and let \(C_\theta\) create one signal on the occupied support vacuum through Bob's weak hot-to-cold aperture with the exact three phases. In \(d=\tfrac12\langle\psi_1,D^\dagger\psi_0\rangle\), \(D^\dagger\) annihilates the rotating input-zero state. In the leading term its Bob-excited weak output has one signal and a cold right label. Bob's strong rotating train leaves the cold one-signal ground port unchanged, since rotating absorption enters from the hot aperture. Restricting the pairing to Alice's ground port therefore gives
\[
d_{\rm lead}=\tfrac12\langle v,C_\theta u\rangle,\qquad
|d-d_{\rm lead}|\le\tfrac12\bigl(r_B\sqrt U+(2.898139\times10^{-4})\sqrt{2p}\bigr).
\]
The first error uses the previously bounded strong return and iterated weak kick on the input-zero state. The second uses the input-one state difference and the actual excited-port norm of \(\psi_0\). The unrestricted error is below \(1.2397\times10^{-6}\) from the global weak gain. A tighter state-dependent form follows from \(D\ge\alpha^2 U_{x\le7.6}\), \(\alpha^2=2.6746\times10^{-4}\). The dark-port inequality gives \(\sqrt U\le(\sqrt{2p}+\alpha\sqrt{2.100\times10^{-17}})/(\alpha-r_B)\). Substitution yields
\[
|d-d_{\rm lead}|<0.095606\sqrt{2p}+7.155\times10^{-12}.
\]
Phase and tail enclosure ([archive reference 133](#research-archive-133)) · [Input-one state error](#tighten-the-counter-rotating-allowance-using-the-lab-ports)

The mixed Wick reduction for \(C_\theta^\dagger A\) uses the same distinct-signal radial insertion and opposite-boundary intertwinements as \(BA\). Its two exterior directions are both cold to hot. The radial Wronskian then has the factor \(4[(a^2-x^2)-(s^2-t^2)\operatorname{sech}^2 u]\), allowing a stationary difference. The signed crossed-aperture bound for \(c\) therefore cannot be substituted into this even-coherence calculation. The first calibrated 16-node replay gives \(|d|\approx9.61\times10^{-10}\), \(J_{11,11}\approx4.47\times10^{-11}\), and even determinant \(2.23\times10^{-11}\). The direct first weak pairing agrees in modulus difference to within \(5\times10^{-14}\) on that finite model. Native leading and full port read ([archive reference 392](#research-archive-392)) · Executable ([archive reference 393](#research-archive-393))

The leading pairing also has a one-opening Bessel contraction using the same Gaussian weights as the odd estimate. With \(K=A^\dagger C_\theta\) and the previous \(b_n\),
\[
2d_{\rm lead}
=\sum_{n\ge0}\langle b_n(Y_0)\eta,\,
K T_n(X_0) S_0\eta\rangle .
\]
Indeed \(Y_1A=AY_0\), so moving the adjoint Bessel factor from \(S_1^\dagger\) through \(A^\dagger\) makes it act on the original seed. The other factor satisfies \(T_n(X_1)C_\theta=C_\theta T_n(X_0)\) by opposite-boundary locality. Since \(S_0\) commutes with \(T_n(X_0)\), the earlier Gaussian second- and fourth-moment bounds give \(|d_{\rm lead}|\le5.261253\|K\|\). The norm must use the signed same-direction radial product, with the original three Bob weak phases in \(C_\theta\). [Gaussian Bessel weights](#weight-the-bessel-bank-by-the-gaussian-field-moments) · [Same-direction insertion](#separate-the-absorbed-pair-into-three-signed-integrals)

#### Resolve the even-block population through Alice's retained port

Work in the physical full energies. In the input-one history let \(V_A\eta\) be the retained Alice-excited, signal-vacuum state under her rotating pulses, and let \(W_A\eta\) be the Alice-excited two-signal component of her first weak insertion transported by the rotating train. The retention \(V_A\) is the scalar lab multiplier given by the chronological Gram recursion. Set \(u_A=S_0 V_A\eta\), and let \(D_A=\|C_\theta u_A\|^2\) and \(U_A\) be its corresponding phased and unphased weak gains. They use the same \(K_\theta,K_0\) and the same support opening as for input zero, with the cold seed replaced by \(V_A\eta\). [Scalar retention recursion](#collapse-the-rotating-labs-to-scalar-grams-and-one-mixed-radial-kernel) · [Weak-gain multipliers](#charge-the-dark-port-lab-remainder-to-the-same-vacuum)

Project input one's final state onto Alice excited, Bob excited, and exactly one signal. Its total excitation charge is three. The zero- and two-weak terms vanish in this projection because they stay at charge one modulo four. The third-order Duhamel radius is below \(2.416\times10^{-11}\). The first-order contributions are Bob's weak kick on \(u_A\) and the rotating absorption \(B_{2\to1} S_2 W_A\eta\) of the Alice-created pair. Bob's remaining strong pulses can return the first contribution to the excited port only after two more strong actions. They cost at most \(L^2B^3\sqrt{U_A}/3\). Taking this one positive population gives
\[
\sqrt{2r}\ \ge\
\left(\sqrt{D_A}-L^2B^3\sqrt{U_A}/3
-\|B_{2\to1} S_2 W_A\eta\|-2.416\times10^{-11}\right)_+ .
\]
The input-zero bound in the same notation is \(\sqrt{2p}\le\sqrt{D_0}+r_B\sqrt{U_0}\). Hence a direct even certificate can compare the two weak-gain histories and charge the absorbed pair. Both histories can share the same support field and differ only in the cold seed multiplier. Three-weak norm radius ([archive reference 78](#research-archive-78)) · [Physical even-population comparison](#use-alices-retained-port-to-sharpen-the-even-block-test)

The native 16- and 24-node reads place the retained Bob kick at \(2.6284\times10^{-6}\) and \(3.0446\times10^{-6}\) in amplitude, with their absorbed Alice-pair terms at \(7.06\times10^{-10}\) and \(1.96\times10^{-9}\). The retained port alone gives ratios to the finite \(p\) near \(0.751\) and \(0.556\). The continuum pair term and the two weak-gain histories still require enclosures. Their rotating received amplitudes also exceed the rigorous unrestricted upper bound, so their total receiver populations are unusable for a sign certificate. The complementary absolute route through the positive radial masses gives only \(\|C_\theta^*A\|<1.727\times10^{-5}\) at \(C=48\), including the nonzero support-vacuum block. Resolving signed cancellation or using the retained-port comparison is necessary for a useful even bound. Native retained-port comparison ([archive reference 394](#research-archive-394)) · Positive radial bound ([archive reference 395](#research-archive-395)) · Executable ([archive reference 396](#research-archive-396))

#### Separate the absorbed pair into three signed integrals

Use cumulative absolute pulse angle for both trains. Let \(U_i=U_A^R(u,0)\) and \(U_f=U_A^R(A,u)\) be the chronologically ordered Alice rotating factors about her one weak insertion \(V_A^{\rm weak}(u)\). Here \(A\) and \(B\) denote the total absolute angles of Alice and Bob. In Bob's first transition from ground to excited, the rotating generator acts by \(K_b(v)=-i\ell_R C_R^- h_R\) with its original clock and carrier. Include these phases in \(K_b\) and use unit modulus phase in the angular integration. Let \(P_i\) project onto incoming Alice-excited, signal-vacuum vectors and \(P_f\) onto the output with Alice and Bob excited and one signal. Duhamel from Bob's ground port followed by the projection of Alice's first weak term gives
\[
T=B_{2\to1}W_A=\int_0^B\!\!\int_0^A P_f U_B^R(B,v)K_b(v)\,U_f V_A^{\rm weak}(u) U_i P_i\,du\,dv .
\]
The Alice port and signal selectors can be placed at the ends of this identity. \(K_b\) acts trivially on Alice and its annihilation changes the two-signal component to the single-signal component. The contribution from Alice's ground port is killed by \(P_f\). Since \(K_b(v)P_i=0\), the product under this integral has the exact decomposition
\[
[K_b,U_f]V_A^{\rm weak}U_i+
 U_f[K_b,V_A^{\rm weak}]U_i+
 U_f V_A^{\rm weak}[K_b,U_i].
\]
The annihilation–annihilation commutator vanishes. The surviving mixed commutator of the two signal fields is the radial heat insertion \([C_R^-,C_L^+]=\mathcal D\) on the compact-energy core and extends to the bounded heated operators. The local energy tapers and clock factors commute with the opposite boundary's operators. The two outer commutators use the crossed radial restriction \(h_L\ell_R\mathcal D\ell_Lh_R\), and the middle uses the same-direction restriction \(\ell_L\ell_R\mathcal D h_Lh_R\). The original rotating factors remain on both sides of that middle insertion. Its source is Alice-ground with one signal and has already passed through the cold-left aperture while retaining the incoming hot-right label. The diagonal support vacuum has no such incoming labels, so this action contains at least one support quantum as well as one signal. It uses radial weights \(w\ge2\). [Mixed Wick insertion and its normalization](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

The bound on the crossed restriction is \(\Gamma_\times<2.063847\times10^{-4}\). Use the radial Wronskian on the crossed left apertures, positive diagonal masses on both legs, and a \(C=120\) energy corner for the two numerical commutator bounds. Factoring half the heat from either exterior boundary gives an error below \(1.8770\times10^{-11}\) per radial restriction. The same-direction bound from the positive cell masses at \(w\ge2\) is \(8.865092\times10^{-4}\). These bounds include the taper masses and use the original heat. Radial masses and energy envelope ([archive reference 397](#research-archive-397)) · Interval calculation ([archive reference 398](#research-archive-398))

For a rotating segment of length \(t\), the exact commutator Duhamel identity gives a bound \(t\Gamma_\times\) on the applicable lab ports. Let \(L=6.666980\) and \(H=0.000941450\) be the strong and weak single-signal gains. The source norm for the weak step after the first rotation is bounded by \(\sqrt2 H\min(1,Lu)\); if Bob's commutator has already acted, the source has zero signals and the weak gain is bounded by \(H\). Thus the last and first terms have respective pre-opening norm bounds
\[
B\Gamma_\times H A^2/2,\qquad
B\Gamma_\times\sqrt2 H \int_0^A(A-u)\min(1,Lu)\,du .
\]
The integral equals \(A^2/2-A/(2L)+1/(6L^2)\) because \(A>1/L\). For the middle term use its single commutator and source norm \(\min(1,Lu)\). Its pre-opening bound is the same-direction radial norm times \(B(A-1/(2L))\).

The exact opening is restored on the sum by the opposite-side intertwinements of \(W_A\) and \(B_{2\to1}\). Define the linear map
\[
\mathcal L(T)=\sum_{n\ge0}T_n(X_1)T b_n(Y_0).
\]
Then \(B_{2\to1} S_2 W_A\eta=\mathcal L(T)\eta\). The operator-norm sum converges absolutely and its norm on \(\eta\) is at most \(14.360050\|T\|\), by the same Bessel bank estimate with the uniform output polynomial bound. The Gaussian field moment bound carries over from the exact \(C=48\) field with an additional input-moment tail below \(2\times10^{-13}\). Linearity permits bounding each summand of the split \(T\) by this map, even when a single summand lacks either intertwinement. The first and last integrals together cost less than \(7.480\times10^{-9}\) after opening. If \(T_\downarrow\) denotes the middle integral, the even-population bound becomes
\[
\sqrt{2r}\ \ge\
\left(\sqrt{D_A}-L^2B^3\sqrt{U_A}/3
-\|\mathcal L(T_\downarrow)\eta\|
-7.480\times10^{-9}-2.416\times10^{-11}\right)_+ .
\]
The positive bound on the middle term alone is \(1.15424\times10^{-4}\). The 39- and 65-node radial controls give \(4.410\times10^{-5}\) and \(4.541\times10^{-5}\) for the weight-two same-direction norm. Their corresponding crossed norms are \(1.599\times10^{-7}\) and \(1.216\times10^{-7}\). The positive interval bound applies in the continuum. A signed read on the actual Gaussian is needed at the smaller amplitude scale in the native comparison. Matched radial norms ([archive reference 399](#research-archive-399)) [Bessel transfer](#weight-the-bessel-bank-by-the-gaussian-field-moments) · Physical commutator charges ([archive reference 397](#research-archive-397))

#### Compare the retained and incident cold packets through one covariance

For Alice's two equal-angle steps write the conditional scalar survivor as \(V_A(s)=\cos^2(a\sqrt{m(s)})-[a\operatorname{sinc}(a\sqrt{m(s)})]^2 h(s)\), using the signed cross Gram corresponding to the chronological order. On the physical cold seed the 1024-cell calculation gives
\[
V_A\eta=\alpha_0\eta+\delta,\qquad
\alpha_0=0.735235+0.125056i,\qquad
0.0521343<\|\delta\|<0.0853556 .
\]
The enclosure uses the unrestricted inner Gram, including its outgoing Gaussian heat tail above \(C=48\) and the normalized seed error. If \(Q=C_\theta S_0\), then for \(D_0=\|Q\eta\|^2\) and the inner product linear in the second slot,
\[
D_A=|\alpha_0|^2D_0+
2\Re[\overline{\alpha_0}\langle Q\eta,Q\delta\rangle]+\|Q\delta\|^2 .
\]
The absolute bound on \(\|Q\delta\|\) from the weak gain is \(3.014\times10^{-6}\). This is on the scale of the entire retained weak kick in the finite control. A signed estimate of the mixed covariance can exploit the common opening on the two packets. Unrestricted scalar moments ([archive reference 400](#research-archive-400)) · Interval calculation ([archive reference 401](#research-archive-401))

#### Test the even determinant along the common Bob output

Assume \(D_0>0\) and identify the environmental coordinates of the two one-signal Bob outputs with their Alice ports fixed. The unit test vector in Alice's retained port is \(e^{i\varphi} Q\eta/\sqrt{D_0}\), where \(\varphi=\arg\alpha_0\). After the opposite-side opening of the absorbed pair let \(T_\circ\eta=B_{2\to1}S_2W_A\eta\), and put
\[
\mathcal C_{\rm even}=\Re\!\left[e^{-i\varphi}
\langle Q\eta,Q\delta+T_\circ\eta\rangle\right],\qquad
e_A=\frac{L^2B^3}{3}\sqrt{U_A}+2.416\times10^{-11},\qquad
e_0=r_B\sqrt{U_0}.
\]
The retained physical output equals \(\alpha_0Q\eta+Q\delta+T_\circ\eta+R_A\) with \(\|R_A\|\le e_A\). Taking its real projection on this unit vector gives
\[
\sqrt{2r}\ge
\left(|\alpha_0|\sqrt{D_0}+\frac{\mathcal C_{\rm even}}{\sqrt{D_0}}-e_A\right)_+ .
\]
The input-zero upper bound is \(\sqrt{2p}\le\sqrt{D_0}+e_0\). For \(\gamma_{\rm even}=0.451387\), a sufficient condition for \(r\ge\gamma_{\rm even}p\) and the even determinant is therefore
\[
\mathcal C_{\rm even}\ \ge\
-(|\alpha_0|-\sqrt{\gamma_{\rm even}})D_0+
\sqrt{D_0}\bigl(e_A+\sqrt{\gamma_{\rm even}}e_0\bigr).
\]
The two outer commutator contributions can also be removed from \(\mathcal C_{\rm even}\) and covered by adding \(7.480\times10^{-9}\) to \(e_A\). The remaining signed scalar is the common-output projection of \(Q\delta+\mathcal L(T_\downarrow)\eta\). Components orthogonal to the common Bob output can only increase the retained probability. This gives an alternative to separately enclosing the retained phased gain and the whole absorbed-pair norm. [Population threshold](#use-alices-retained-port-to-sharpen-the-even-block-test) · [Signed middle integral](#separate-the-absorbed-pair-into-three-signed-integrals)

The diagnostic signed-overlap margins after the displayed allowances are \(+6.0992\times10^{-13}\) on the 16-node replay and \(-4.2371\times10^{-13}\) on the 24-node replay. In both cases the absolute signed pair projection is below \(1.4\times10^{-16}\). On the second replay the margin is dominated by the allowances for Bob's rotating response. These finite replays do not bound the continuum gains or overlaps. Matched finite diagnostics ([archive reference 402](#research-archive-402)) · Replay executable ([archive reference 393](#research-archive-393))

#### Keep Bob's rotating response inside the common operator

Let \(P_1\) select Bob excited with one signal and write \(H_B^{\rm weak}(v)\) for his weak interaction-picture generator, including its sign and phase in absolute pulse-angle coordinates. Use the common linear map
\[
Q_B=P_1\int_0^B U_B^R(B,v)H_B^{\rm weak}(v)S_0\,dv .
\]
The rotating train before the insertion fixes every Bob-ground zero-signal vector. On input zero Alice stays in her ground port, the rotating-only Bob excited amplitude vanishes, and \(Q_B\eta\) is the complete first weak Bob excited amplitude. One weak insertion changes the charge to two, so its excited output has precisely one signal. The global two-insertion remainder bound on this incoming state then gives
\[
\sqrt{2p}\le\|Q_B\eta\|+e_B^{(2)},\qquad
e_B^{(2)}=\tfrac12\sqrt3\,k_H B^2\sqrt{U_0}.
\]
On input one the projection onto Alice excited, Bob excited and one signal has charge three. Its first weak Alice term is \(T_\circ\eta\) and its first weak Bob term is \(Q_B V_A\eta\). The zero- and two-insertion terms vanish on the selected charge, and the full propagator remainder on that port is bounded by \(e_3=2.416\times10^{-11}\). Thus for \(D_B=\|Q_B\eta\|^2>0\) the same real projection as above proves the sufficient condition
\[
\Re\!\left[e^{-i\varphi}\langle Q_B\eta,Q_B\delta+T_\circ\eta\rangle\right]
\ \ge\
-(|\alpha_0|-\sqrt{\gamma_{\rm even}})D_B+
\sqrt{D_B}\bigl(e_3+\sqrt{\gamma_{\rm even}}e_B^{(2)}\bigr).
\]
The coefficient \( |\alpha_0|-\sqrt{\gamma_{\rm even}} \) exceeds \(0.07394\). This identity keeps the entire rotating response to the first weak insertion inside \(Q_B\) on both inputs. The physical data needed are the shared gain \(D_B\), the unphased gain \(U_0\), and the single signed joint overlap with the rotating response retained. [Two-insertion bound](#charge-the-dark-port-lab-remainder-to-the-same-vacuum) · [Charge-three remainder](#resolve-the-even-block-population-through-alices-retained-port)

On the matched 16- and 24-node controls the entire finite Bob train on each zero-signal packet stands in for \(Q_B\), with the one-signal projection discarding the second weak term. The resulting overlap margins, in the order of the two controls, are \(+1.6184\times10^{-12}\) and \(+1.2245\times10^{-12}\). This measures the scale of the reduced test. Certifying the sign requires the continuum overlap and gain under the original calibration. Dressed common-output comparisons ([archive reference 402](#research-archive-402)) · Replay executable ([archive reference 393](#research-archive-393))

#### Reduce the dressed even overlap to the cold boundary fibres

A locality condition is needed before cycling a lab block through the faithful trace at a finite energy corner. In its standard Hilbert space, the algebra acts by left multiplication and the identity vector is the diagonal vacuum of the corner. An element \(b\in eM_Re\) satisfies \(\|b\,e\|_2^2=\tau(b^*b)\), so an element that kills this vector vanishes. Bob's rotating raising block \(\ell_R C_R^-h_R\) kills the vacuum by signal number. Its adjoint \(h_R C_R^+\ell_R\) has nonzero vacuum response, since the heated one-signal kernel is positive on the cold-to-hot aperture. The rotating block therefore lies outside the algebra used by the trace. A fibre formula that cycles the rotating-only and first weak coefficients separately needs another representation. The full physical lab blocks supply the cold fibre formula below. [Finite-corner theorem, Eq. 9.1](https://arxiv.org/html/2611.15452v1#S9.SS1) · [Vacuum emission kernel](#certify-the-first-full-right-field-action-and-the-second-vacuum-return)

The signed weak comparison remains a two-sided calculation. Let \(x=Q_B\eta\) and \(y=Q_B\delta+T_\circ\eta\), and put \(m=|\alpha_0|-\sqrt{\gamma_{\rm even}}>0\). The scalar needed before the weak remainders is \(G=m\|x\|^2+\operatorname{Re}[e^{-i\varphi}\langle x,y\rangle]\). For trials \(\widehat x,\widehat y\) with Hilbert-space errors \(e_x,e_y\), expansion gives
\[
G\ \ge\ \widehat G
-e_x\|2m\widehat x+e^{-i\varphi}\widehat y\|
-e_y\|\widehat x\|-e_xe_y.
\]
The omitted diagonal term is \(m\|x-\widehat x\|^2\ge0\). In the weak remainder term, use \(\sqrt{D_B}\le\|\widehat x\|+e_x\). [Existing two-sided comparison](#keep-bobs-rotating-response-inside-the-common-operator)

#### Eliminate the separate unphased gain from the even certificate

The global weak-kick bound gives \(\sqrt{U_0}\le k_H<0.000941450\). The measured upper angle sum is \(B<0.056123653\), so the input-zero two-insertion remainder is below \(2.417783\times10^{-9}\). Together with the input-one remainder this bounds \(\zeta=e_3+\sqrt{\gamma_{\rm even}}\,e_B^{(2)}\) by \(1.64856\times10^{-9}\). For any \(D_B\ge0\), completing a scalar square gives \(\zeta\sqrt{D_B}\le \epsilon D_B+\zeta^2/(4\epsilon)\). With \(\epsilon=0.0003\), a sufficient test for the full physical even determinant is the single quadratic form
\[
\mathcal C_{\rm even}^{\,B}+0.07364\,D_B\ \ge\ 2.265\times10^{-15},
\quad
\mathcal C_{\rm even}^{\,B}=
\Re\!\left[e^{-i\varphi}\langle Q_B\eta,Q_B\delta+T_\circ\eta\rangle\right].
\]
Here \(0.07364\le m-\epsilon\), and the strictly positive threshold also guarantees \(D_B>0\). This comparison uses the two-sided weak lab histories. The finite 16- and 24-node replays give \(1.61609\times10^{-12}\) and \(1.22033\times10^{-12}\) for this scalar. The continuum form still needs the physical opening and energy-exit bounds, while the unphased gain is covered by the uniform lab estimate. Original pulse-angle and weak remainder intervals ([archive reference 78](#research-archive-78)) · Dressed finite replays ([archive reference 402](#research-archive-402))

#### Compare the full local even outputs on cold fibres

Let \(x=\psi_{0,A0,B1}\) and \(y=\psi_{1,A1,B1}\) be the two full physical outputs in the indicated qubit ports, with the field coordinates identified. Alice stays in ground on input zero, so \(\|x\|^2=2p\), and \(\|y\|^2\le2r\). Set \(g=\sqrt{0.451387}\) and \(\varphi=\arg(0.735235+0.125056i)\). The single sufficient comparison is
\[
G_{\rm full}=\operatorname{Re}\left[e^{-i\varphi}\langle x,y\rangle\right]
-g\|x\|^2\ge0 .
\]
When \(x\ne0\), Cauchy–Schwarz gives \(\|y\|\ge g\|x\|\) and hence \(r\ge0.451387p\). For \(x=0\), this population inequality already holds. The calibrated Alice emission bound then gives the even partial-transpose determinant inequality. [Physical population threshold](#use-alices-retained-port-to-sharpen-the-even-block-test)

At an exact finite energy corner, take \(b=b_{10}\) from Bob's full ground-to-excited train and \(a=JA_{11}^*J\) from Alice's full retained train. The corner vectors are \(x_C=b\Phi_\lambda(f)\) and \(y_C=b\Phi_\lambda(fa)\). Both ranges lie in the cold right aperture. On each cold fibre let
\[
X_s=\Phi_{-\lambda}^{y_s}(f^*)b^*\Omega_s,\qquad
Y_s=\Phi_{-\lambda}^{y_s}(a^*f^*)b^*\Omega_s .
\]
Then cyclicity gives the exact corner observable
\[
G_C=\int_{\rm cold}
\left(\operatorname{Re}[e^{-i\varphi}\langle Y_s,X_s\rangle]-g\|X_s\|^2\right)
\,d\mu(s).
\]
The same right lab vector \(b^*\Omega_s\) appears in both histories. Alice's full retained block enters only in the second input to the opening. This use of the trace preserves both lab unitaries. [Cold trace and lab phases](#trace-the-dark-population-one-boundary-fibre-at-a-time)

On the two-dimensional reference and lab port span \((A0,B1,0),(A1,B1,1)\), the observable producing \(G_{\rm full}\) in the normalized reference state has matrix
\[
W=\begin{pmatrix}-2g&e^{-i\varphi}\\e^{i\varphi}&0\end{pmatrix}
\]
and vanishes on the other ports. It commutes with the energy projector and has norm \(g+\sqrt{1+g^2}\). The quadratic energy-exit lemma for \(-W\) therefore gives
\[
G_{\rm full}\ge G_C-2\bigl(g+\sqrt{1+g^2}\bigr)\Lambda_C^2 .
\]
This charges the energy exit on the signed comparison itself. Quadratic energy exit ([archive reference 135](#research-archive-135))

For paired trials \(\widehat x,\widehat y\) in the corner and vector errors \(e_x,e_y\), expand the same comparison to obtain
\[
G_C\ge \widehat G
-e_x\|e^{-i\varphi}\widehat y-2g\widehat x\|
-e_y\|\widehat x\|-e_xe_y-ge_x^2 .
\]
The 16- and 24-node full lab replays give \(\widehat G=1.61886\times10^{-12}\) and \(4.94564\times10^{-13}\). On the smaller margin the two coefficient norms in this error bound are \(1.49939\times10^{-6}\) and \(2.52325\times10^{-6}\) after rounding up. For a physical trial with these latter values, \(e_x,e_y\le10^{-7}\) would leave more than \(7.55\times10^{-14}\) for the corner-to-full energy error. This would allow an integrated exit bound \(\Lambda_C\le1.4183\times10^{-7}\). Enclosing the corner integral or constructing a trial with an error budget of this scale remains open. Full-output replays ([archive reference 403](#research-archive-403)) · Replay executable ([archive reference 393](#research-archive-393))

On a partition \(E_j\) of the cold right spectrum, the sufficient scalar may replace the single phase by fixed phases \(h_j\), \(|h_j|\le1\). Indeed \(\sum_j|\langle E_j x,E_j y\rangle|\le\|x\|\|y\|\). The operators \(E_j\) commute with the physical energy projection and the modulus bound on each \(h_j\) leaves the observable norm bound unchanged. The finite 16-, 24- and 32-node controls give regionally aligned comparisons about \(1.65025\times10^{-12}\), \(4.94568\times10^{-13}\), and \(2.19188\times10^{-12}\). Regional phase alignment changes the three comparisons by at most two percent on these controls. The physical comparison still requires the continuum output vectors. Regional phase measurements ([archive reference 404](#research-archive-404))

#### Use the weak receiver port in the even energy-exit estimate

The full Alice-retained input \(v=\psi_{1,A1}^{\rm Alice}\) is in the cold energy aperture on both boundaries. Alice's left gate preserves the right label. For the left label, the excited output of each generator has the cold taper, and the corresponding initial input is cold. Integrating the excited row of the full equation preserves this support. Write \(v=v_0+v_+\) by signal-occupation zero or positive. The rotating Alice gate on the input-one seed has only signal occupation zero in its retained port. The full-versus-rotating Duhamel bound on the input-one history gives \(\|v_+\|\le\sqrt2 k_H A_{\rm lab}<0.000315\). For the input-zero history the incident vector remains the cold vacuum seed \(\eta\). [Lab aperture and finite history](#physical-alice-preparation) · Counter-rotating Duhamel bound ([archive reference 71](#research-archive-71))

In the full Bob ground-to-excited block \(b\), the outgoing right label is cold and the left label is conserved. Applied to a zero-signal input, Duhamel from the identity bounds this block by \(\mu=B_{\rm lab}k_H\), since the first action from Bob ground on a no-signal state can only be weak creation. On general inputs its norm is at most one. Thus the corresponding bounds for the opened \(\eta\) and \(v\) use \(m_x=\mu\) and \(m_y=\mu+0.000315\). Opening preserves signal number. If the input to \(b\) has right energy above \(C\), the first-action Duhamel bound instead gives
\[
\|b\boldsymbol1_{H_R>C}\|\le \lambda_B,qquad
\lambda_B=B_{\rm lab}\big[D_{12}(\eta_h/6)+D_{12}(.45/6)\big]e^{-(.45-\eta_h)C}.
\]
The weighted heat estimate applies to the incoming energy by adjunction. The same constant bounds Bob's integrated corner exit, and replacing \(B_{\rm lab}\) by \(A_{\rm lab}\) bounds Alice's integrated exit \(\lambda_A\). Heated-field norm and golden split ([archive reference 29](#research-archive-29)) · Lab angles and weak gain ([archive reference 78](#research-archive-78))

Let \(\lambda\) bound the integrated opening exit for the two-boundary energy corner and \(P_L=\boldsymbol1_{H_L\le C}\). To compare \(P_L x,P_L y\) with the fully corner-compressed lab outputs \(x_C,y_C\), partition each exact opened state before Bob into the two-boundary corner, its right-high left-retained block and its left-high block. The first block differs from the corner opening by \(\lambda^2/2\); applying Bob uses the bounds \(m_x,m_y\). The second has norm at most \(\lambda\) and feeds Bob's final cold port with norm gain at most \(\lambda_B\). The third never crosses \(P_L\) during Bob's lab. Comparing the retained lab blocks with their corner compressions adds \(\lambda_B^2/2\) and, for \(y\), \(\lambda_A^2/2\). In particular
\[
\begin{aligned}
\|P_L x-x_C\|&\le m_x\lambda^2/2+\lambda_B\lambda+\lambda_B^2/2 ,\\
\|P_L y-y_C\|&\le m_y\lambda^2/2+\lambda_B\lambda+(\lambda_A^2+\lambda_B^2)/2 .
\end{aligned}
\]
For the remaining left-high outputs, \(\|(1-P_L)x\|\le m_x\lambda\) and \(\|(1-P_L)y\|\le m_y\lambda\). They are orthogonal to the left-retained part in the signed comparison, so their total adverse contribution is at most \(\lambda^2(gm_x^2+m_xm_y)\). Quadratic corner exit lemma ([archive reference 135](#research-archive-135))

At \(C=35\), \(\eta_h=.45\varphi^{-6}\) and \(\lambda^2<2.487\times10^{-7}\) give respective interior vector errors below \(1.25428\times10^{-9}\) and \(1.34877\times10^{-9}\). The adverse left-high contribution is below \(5.30014\times10^{-15}\). If the exact corner outputs are each within \(10^{-7}\) of the archived 24-node trial, adding these charges to the two vector radii leaves a positive signed margin above \(6.4565\times10^{-14}\). This establishes the energy budget at \(C=35\). The required distances from the physical corner outputs to the trial remain open. Energy-exit bounds and conditional margin ([archive reference 405](#research-archive-405)) · Outward arithmetic ([archive reference 406](#research-archive-406))

#### Enclose the two even output trials in physical energy cardinals

The 24- and 32-node degree-four trials use the normal-ordered opening with the enclosed physical switch area. Their fixed-phase values, considered as exact Hilbert-space comparisons of the archived cardinals, are \(5.8334364362\times10^{-13}\) and \(1.9874784449\times10^{-12}\) to the shown precision. The energy-exit proof then allows equal corner vector radii of \(1.2605\times10^{-7}\) and \(2.9057\times10^{-7}\), respectively. On every panel the product of the two bases is polynomial, so Gauss exactness gives the orthogonal embedding of the coarser vector into the finer atlas. In this exact comparison the incident and retained gaps are \(3.31935\times10^{-6}\) and \(2.66309\times10^{-6}\). At these mesh sizes the energy refinement gap exceeds the required convergence scale. Archived degree-four vectors and replays ([archive reference 407](#research-archive-407)) · Exact vector intervals ([archive reference 408](#research-archive-408))

#### Propagate the even comparison as one Alice difference

Keep the phase \(\varphi_A=\arg(0.735235+0.125056i)\) and \(g=\sqrt{0.451387}\) of the full local comparison. Let \(v\) be the full input-one retained state after Alice. The exact same opening and Bob map \(\mathcal B=bS\) acts on both the vacuum input \(\eta\) and the retained input \(v\). This includes the signal sectors in \(v\) and their physical Bob actions. Set
\[
\Delta v=e^{-i\varphi_A}v-g\eta,\qquad
x=\mathcal B\eta,\qquad z=\mathcal B\Delta v.
\]
The sufficient even-block comparison is \(G_{\rm full}=\operatorname{Re}\langle x,z\rangle\). Propagating \(\Delta v\) directly retains cancellations between the cold branches before the opening. Its zero-signal input norm is at most \(|0.735235+0.125056i|-g+0.085355597+7.014\times10^{-8}\). The last two terms enclose the centered rotating packet and the full retained charge-one correction, respectively. Its positive-signal norm is below \(0.000315\). The two components are orthogonal. [Retained multiplier](#compare-the-retained-and-incident-cold-packets-through-one-covariance) · [Full-model lab charge](#use-alices-retained-port-to-sharpen-the-even-block-test)

Use the same \(C=35\) exits \(\lambda,\lambda_A,\lambda_B\) as in the earlier energy estimate. Write \(s_\Delta\) for the total input difference norm bound, \(m_x=B_{\rm lab}k_H\), and \(m_\Delta=m_x\|(\Delta v)_0\|_{\rm up}+0.000315\). The interior difference-vector charge and the adverse exterior contribution are at most
\[
\delta_z=m_\Delta\lambda^2/2+s_\Delta(\lambda_B\lambda+\lambda_B^2/2)+\lambda_A^2/2,\qquad
\delta_{\rm out}=m_x m_\Delta\lambda^2.
\]
Opening preserves signal number. The left-high output is orthogonal to the left-retained part. The Alice error enters once since the vacuum part of the source is prepared directly. This gives the following bound using physical trial errors \(e_x,e_z\) in the corner and the previous incident energy charge \(\delta_x\):
\[
G_{\rm full}\ge \operatorname{Re}\langle\widehat x,\widehat z\rangle
-(e_x+\delta_x)\|\widehat z\|-(e_z+\delta_z)\|\widehat x\|
-(e_x+\delta_x)(e_z+\delta_z)-\delta_{\rm out}.
\]
The difference error must be certified on the shared transfer. Separate output enclosures alone give \(e_z\le e_y+g e_x\). This form allows a direct difference estimate to take advantage of the smaller common source and any cancellation in the actual propagated errors. [Energy-exit proof](#use-the-weak-receiver-port-in-the-even-energy-exit-estimate) · Directed comparison replay ([archive reference 409](#research-archive-409))

The physical input difference has norm below \(0.159298\). At \(C=35\), the corresponding interior and exterior bounds are \(\delta_z<2.943\times10^{-10}\) and \(\delta_{\rm out}<4.250\times10^{-15}\). The previously archived 44- and 55-node cold-split tapes have \(G_C\) values \(1.3255314\times10^{-12}\) and \(1.3469948\times10^{-12}\) as exact trial comparisons. The exact continuous-cardinal mesh gaps are \(9.85750\times10^{-8}\) for the incident output, \(7.75455\times10^{-8}\) for the separately retained output, and \(1.44478\times10^{-8}\) for the shared difference. On the 55-node trial it suffices to certify both corner errors \(e_x,e_z<2.97898\times10^{-7}\). The two meshes both use primary degree four and support cap two. These intervals quantify energy refinement of the trial and the benefit of transporting the difference, while primary and occupation errors still enter the continuum certificate. Cold-split endpoint archives ([archive reference 410](#research-archive-410)) · Exact gaps and energy budget ([archive reference 411](#research-archive-411))

#### Charge the even incident error quadratically

Use the physical outputs on the left-retained side of \(C=35\), with \(z=e^{-i\varphi_A}y-gx\). For a trial \(\widehat x\) with norm \(a>0\), choose the unit test \(w=\widehat x/a\). The identity
\[
 \|x-\widehat x\|^2=(\|x\|-a)^2+2a\bigl(\|x\|-\operatorname{Re}\langle w,x\rangle\bigr)
\]
charges the incident error quadratically. If \(R_x=e_x+\delta_x\) and \(R_z=e_z+\delta_z\) include the interior energy charges, projection onto \(w\) gives
\[
 \|y\|-g\|x\|\ge m,\qquad
 m=\frac{\operatorname{Re}\langle\widehat x,\widehat z\rangle}{a}
   -R_z-\frac{gR_x^2}{2a} .
\]
For \(m>0\), the left-retained squared-norm difference is at least \(m^2+2g(a-R_x)_+ m\). The left-high part contributes \(2g\operatorname{Re}\langle x_{\rm out},z_{\rm out}\rangle+\|z_{\rm out}\|^2\ge-2g\delta_{\rm out}\). Thus the physical population inequality and strict even determinant follow if the left-retained lower bound exceeds \(2g\delta_{\rm out}\). This makes the tolerance for incident error greater when the signed difference has its own tighter enclosure. [Full physical population test](#compare-the-full-local-even-outputs-on-cold-fibres) · [Shared difference and energy charges](#propagate-the-even-comparison-as-one-alice-difference) · Interval budget and holdout executable ([archive reference 412](#research-archive-412))

The same proof accepts a direct physical lower bound on \(\operatorname{Re}\langle w,z\rangle\) in place of the trial read less \(R_z\). Bob's exact adjoint can pull \(w\) back to the opening on the common Alice difference. The projection identity then needs a single signed scalar on that difference and an incident radius. The pair of errors covers the full signal-preserving opening and its original lab pulses. [Signed residual transfer](#signed-residual-transfer)

The original \(55\)-node trial now permits equal corner errors below \(3.46265\times10^{-7}\), or an incident error below \(1.99362\times10^{-6}\) if the corner difference is exact. The two independent matter refinements and their joint control keep the energy atlas and lab calibration fixed. The intervals use the exact rounded output arrays and their matching primary coordinates.

| Primary degree | Support cap | Signed comparison | Incident gap from the original trial | Shared difference gap | Sufficient equal corner radius |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 2 | \(1.34699\times10^{-12}\) | — | — | \(3.46265\times10^{-7}\) |
| 6 | 2 | \(3.35011\times10^{-12}\) | \(7.20291\times10^{-6}\) | \(8.40717\times10^{-7}\) | \(5.64832\times10^{-7}\) |
| 4 | 4 | \(2.13901\times10^{-12}\) | \(3.11559\times10^{-6}\) | \(3.65887\times10^{-7}\) | \(4.41700\times10^{-7}\) |
| 6 | 4 | \(3.94250\times10^{-12}\) | \(7.81081\times10^{-6}\) | \(8.99630\times10^{-7}\) | \(6.03593\times10^{-7}\) |

For the primary refinement the scalar change is \(+2.00311\times10^{-12}\). The new coordinates supply \(+1.39012\times10^{-12}\), and on the old coordinates the joint error term more than offsets both negative linear terms. For the occupation refinement the new coordinates supply \(+8.65981\times10^{-13}\), with \(-7.39614\times10^{-14}\) on the old coordinates. Raising both cutoffs gives \(+2.60383\times10^{-12}\) on the new coordinates and only \(-8.32894\times10^{-15}\) net change on the old coordinates. The finite comparisons are positive throughout these controls, and the incident gaps exceed their one-sided budgets on the original trial. A continuum sign still needs a bound on the remaining matter and energy errors or a direct signed receiver enclosure. Native tapes, exact gaps, signed decomposition, and budgets ([archive reference 413](#research-archive-413))

The degree-four and degree-six cap-two trials also give an obstruction to freezing one output direction across the matter refinement. For any unit vector \(w\), the smaller of their two directed margins \(\operatorname{Re}\langle w,e^{-i\varphi_A}y_i\rangle-g\|x_i\|\) is at most their mean, and that mean is bounded above by
\[
 \tfrac12\left(
  \sqrt{2\|y_0\|^2+2\|y_1\|^2-\|y_0-y_1\|^2}
  -g(\|x_0\|+\|x_1\|)\right).
\]
The bound is below \(-7.01749\times10^{-7}\) on the two archived trials. Thus a single fixed-phase direction cannot pass both. The comparison with the evolving incident output passes on each and retains the new primary contribution. Directed margin interval ([archive reference 413](#research-archive-413))

#### Bound the even receiver error from the real resolvent grid

The exact corner opening preserves signal number. On a zero-signal input Bob's ground-to-excited block has norm at most \(\mu=(0.056123653)(0.000941450)\) by the weak first-action proof. Its norm on the other inputs is at most one. Use the 873-shift real resolvent grid for the zero-signal opening with operator error \(\varepsilon_0<0.009734\). On positive-signal inputs choose step \(18/109\), width \(27/109\), and \(N=24\cdot109\). The same alias and frequency-tail proof at upper frequency 432 and norm ceiling 109 gives \(\varepsilon_+<0.00083861\). [Physical weak receiver bound](#use-the-weak-receiver-port-in-the-even-energy-exit-estimate) · [The propagator grid proof](#incorporate-the-retained-coupling-through-a-positive-resolvent)

For the \(C=35\) Alice difference, use \(\|(\Delta v)_0\|<0.15930\) after including Alice's corner charge and \(\|(\Delta v)_+\|<0.000315\) by the weak-action bound on the compressed lab. Bob's outputs of the two input sectors may overlap. Adding their errors gives the corner incident grid charge \(\mu\varepsilon_0<5.143\times10^{-7}\) and the signed difference grid charge \(0.15930\mu\varepsilon_0+0.000315\varepsilon_+<3.461\times10^{-7}\). Applying the quadratic incident bound to the joint degree-six cap-four trial leaves a further \(2.46\times10^{-7}\) of equal error radius for the two receiver vectors. The remaining comparison is the distance from the actual shifted-read outputs to that trial, including their numerical or physical enclosure errors. Outward grid budget and joint-trial comparison ([archive reference 302](#research-archive-302)) · Exact joint trial values ([archive reference 413](#research-archive-413))

#### Use the endpoint phase to tighten the receiver grid

At the actual opening time \(u=1\), the discarded frequency terms have phases \(e^{-ikh}\). A partial sum of these phases has modulus at most \(1/|\sin(h/2)|\). On each tail beyond \(\pm Nh\), the scalar Lorentzian at every \(\omega\in[-109,109]\) decreases to zero. Summation by parts therefore bounds a tail by its first coefficient times \(1/|\sin(h/2)|\). With the heat and step weights, both tails together cost at most
\[
 \frac{2\eta e^\eta h}
 {\pi\,|\sin(h/2)|\,\big(((N+1)h-109)^2+\eta^2\big)}.
\]
The spectral theorem gives the same operator bound. Adding the previous alias bound gives an endpoint error below \(0.000611383\) on the 873-shift grid and \(0.000217033\) on the 5233-shift grid. This bound uses the phase at time one. The earlier uniform bound remains applicable over the whole return triangle. For the odd midpoint, the normalized cold launch and \(\|\zeta\|<0.457858\) imply that a lower bound of \(0.030080\) on the real **physical** grid read suffices for the odd sign. This includes the finite-grid error and the threshold \(0.0297994941\) for the exact physical overlap. Endpoint interval constants ([archive reference 302](#research-archive-302)) · Exact midpoint norm and threshold ([archive reference 298](#research-archive-298))

The positive-signal receiver estimate improves by using the signal count. Write \(L=6.666980\), \(H_{\rm w}=0.000941450\) for the uniform strong and weak single-signal gains, and \(A,B\) for the absolute Alice and Bob angle sums. Starting with Bob in the ground port and two signal quanta, the rotating excited norm \(r\) has \(r(0)=0\) and satisfies \(r'\le\sqrt{2}L\sqrt{1-r^2}\) in cumulative angle. The block from ground to excited has norm bounded by \(\sqrt{2}L\) on this charge sector, and unitarity supplies the complementary norm. Integrating up to \(\sqrt2 LB<\pi/2\) gives \(r(B)\le\sin(\sqrt2 LB)\). The first weak insertion adds at most \(\sqrt3 H_{\rm w}B\) by Duhamel with the full unitary after that insertion. Thus the two-signal Bob gain is at most \(0.504904\).

Alice starts at charge one. A rotating interval preserves charge, and its first possible weak insertion can raise it only to three. The retained even Alice port then has zero or two signal quanta. Four or more signals there require at least two weak insertions. The two-insertion remainder bounds their norm by \((\sqrt2 H_{\rm w})(2H_{\rm w})A^2/2\), using unitarity after the second action. The weighted angle bound \(A<0.329809\) thus gives a norm below \(1.364\times10^{-7}\) in these higher sectors. Opening preserves the signal count. Combining the two-signal gain, the higher-signal norm, and the endpoint frequency bounds gives grid charges below \(3.231\times10^{-8}\) for the incident vector and \(3.970\times10^{-8}\) for the signed difference. The joint trial permits a further \(5.6\times10^{-7}\) on each output for the comparison of the physical shifted reads to the reference trial. The interval computation includes the physical energy charges. Charge grading and weak Duhamel ([archive reference 71](#research-archive-71)) · Outward energy and receiver interval budget ([archive reference 302](#research-archive-302))

On the matched 55-node degree-six cap-four receiver the direct shared-source replay gives \(3.9425001\times10^{-12}\) for the even comparison. The two resolvent grids through the full Bob train give \(3.9435957\times10^{-12}\). The gridded incident and difference vectors differ from the archived direct outputs by \(3.117\times10^{-9}\) and \(3.304\times10^{-10}\) in norm. These checks use the same calibrated pulses, energy mesh, and matter cutoffs for both methods. The physical shifted-read enclosures must still include the change from this trial to the continuum. Matched finite replay and output arrays ([archive reference 414](#research-archive-414))

#### Charge Bob's high-energy input by its signal number

Let \(R=\sqrt{12C}\) and \(c=\sqrt{6.96}\) be the high input boundary and the cold output boundary. Bob's rotating train fixes a ground-port zero-signal vector. Its first possible weak creation must land in the cold aperture. For input label \(x\ge R\), the heated occupied Parseval integral over \(0\le t\le c\) obeys
\[
 K_{\le c}(x)
 \le \frac{x^2 c^2 e^{-.075x^2-2\pi(x-c)}}{4(1-e^{-2\pi(R-c)})^2}.
\]
In fact the two inverse sinh factors in \(G_1(t,x)\) are at most \(4\pi^2(x^2-t^2)e^{-2\pi x}/(1-e^{-2\pi(R-c)})^2\). The density obeys \(\mu'(t)\le t e^{2\pi t}/(2\pi^2)\). Integrate the product with its \(1/4\) field normalization and retain the input heat. The right side decreases for \(x\ge R>c\). With the original absolute angle sum \(B\), the high-to-excited zero-signal block has norm at most \(h_0=B\sqrt{K_{\le c}^{\,\rm up}(R)}\), by Duhamel using the exact full unitary after the first weak action. Occupied Parseval ([archive reference 50](#research-archive-50)) · [Weak-port charge](#use-the-weak-receiver-port-in-the-even-energy-exit-estimate)

For zero-signal input inside the corner, the first weak step lands inside the corner as well. The difference between full and compressed Bob evolution after that step, projected back to the corner, is bounded by half the squared remaining exit \(\lambda_B^2(1-u/B)^2/2\) at cumulative angle \(u\). Integrating the weak gain yields a zero-signal Bob compression error of at most \(\mu\lambda_B^2/6\), with \(\mu=B k_H\). Positive-signal inputs use the previous bounds \(\lambda_B\) for the high input and \(\lambda_B^2/2\) for the in-corner error. Two-crossing estimate ([archive reference 135](#research-archive-135))

With \(u_0=0.15930\), \(u_+=0.000315\), \(u_{>2}=1.364\times10^{-7}\), and \(m_z=\mu u_0+0.504904u_++u_{>2}\), the physical energy charges for the incident vector and the signed difference now take the form
\[
\begin{aligned}
\delta_x&=\mu\lambda^2/2+h_0\lambda+\mu\lambda_B^2/6,\\
\delta_z&=m_z\lambda^2/2+(u_0h_0+u_+\lambda_B)\lambda
 +(u_0\mu/6+u_+/2)\lambda_B^2+\lambda_A^2/2,\\
\delta_{\rm out}&=\mu m_z\lambda^2 .
\end{aligned}
\]
Here the \(\lambda\) terms charge the exact opening exit, the \(\lambda_B^2\) terms come from the retained Bob evolution, and the last term of \(\delta_z\) includes the one retained Alice comparison. The left-high sector is orthogonal to the incident trial side, so it enters through the product \(\delta_{\rm out}\). The fixed golden heat split scales all three integrated exits by \(\exp((.45-\eta_h)(35-C))\) from their \(C=35\) upper bounds. These charges apply to any smaller matched trial with \(R>c\). [Quadratic receiver test](#charge-the-even-incident-error-quadratically) · Outward corner executable ([archive reference 406](#research-archive-406))

At \(C=28\) the high-to-cold zero-signal gain is below \(1.781\times10^{-27}\). The interior energy errors are below \(2.519\times10^{-9}\) and \(2.935\times10^{-8}\) on incident and difference, and \(\delta_{\rm out}<8.443\times10^{-13}\). The matched finite 55-node degree-six cap-four control has exact rounded direct comparison in \([3.9425001301,3.9425001350]\times10^{-12}\). Its two grid output changes are about \(3.1163\times10^{-9}\) and \(3.3043\times10^{-10}\) in norm. Combining the physical energy charges with the already certified phase-sensitive grid error leaves a further \(4.03728\times10^{-7}\) per output to compare the physical shifted reads with this trial. This supplies a smaller physical energy domain for the same full receiver test. The infinite-matter output enclosures still decide the even sign. Smaller-corner trial, pulse replay and interval budget ([archive reference 415](#research-archive-415))

#### Set the even signed target at unit time

Use the \(C=28\) trial with \(\widehat x\), \(a=\|\widehat x\|\), and \(w=\widehat x/a\). For the physical unit-time corner let \(e_x\) bound the incident output comparison with \(\widehat x\), and let \(d_C=\operatorname{Re}\langle w,z_C\rangle\) be the signed corner read on the shared Alice difference. The physical left-retained error on \(x\) is at most \(R_x=e_x+\delta_x\). The energy comparison charges at most \(\delta_z\) to \(d_C\). The projection identity gives the physical left-retained norm gap at least \(m=d_C-\delta_z-gR_x^2/(2a)\). With \(A=g(a-R_x)_+\), the squared gap is at least \(m^2+2Am\), and the left-high part costs at most \(2g\delta_{\rm out}\). Thus one sufficient physical signed read is
\[
 d_C>\delta_z+\frac{gR_x^2}{2a}
 +\frac{2g\delta_{\rm out}}{\sqrt{A^2+2g\delta_{\rm out}}+A}.
\]
The archived rounded \(C=28\) projection exceeds \(6.24085986\times10^{-7}\). The physical energy charges are already available. At \(e_x\le 10^{-6}\), a corner read above \(2.382561\times10^{-7}\) suffices, allowing an adverse change of \(3.85829\times10^{-7}\) in the projected difference. At \(e_x\le 2\times10^{-6}\), the sufficient read is \(4.320607\times10^{-7}\). If both direct unit-time outputs are enclosed in norm with equal radii, \(4.42937\times10^{-7}\) on each suffices. These are targets for direct physical unit-time comparison, using the energy errors and the actual unitaries in the corner. Matched \(C=28\) trial and energy charges ([archive reference 415](#research-archive-415)) · Outward-rounded signed targets ([archive reference 416](#research-archive-416))

#### Polarize the even gain in two positive receiver reads

The fixed degree-six output direction has signed read about \(6.24086\times10^{-7}\) on its own tape and \(1.97948\times10^{-7}\) when reused at degree eight. The incident output changes by \(8.36308\times10^{-6}\), while the native comparison with the incident output at degree eight is \(4.40182\times10^{-12}\) and remains positive. The matched adjoint read on the degree-six tape assigns \(6.24311\times10^{-7}\) to zero-signal input and \(-2.25033\times10^{-10}\) to two-signal input. This branch split retains the same three Bob pulses. Degree-six adjoint read ([archive reference 417](#research-archive-417)) · Degree-eight direction holdout ([archive reference 418](#research-archive-418))

Use the adaptive covariance \(G_C=\operatorname{Re}\langle x_C,z_C\rangle\) on the physical energy corner. Let \(\alpha\) be the original phase alignment, \(V_A\) the rotating no-signal retained Alice map, and \(W_A\) her complete first-weak two-signal retained map. Write \(B_0^{(1)}\) for Bob's first-weak zero-to-one signal block including all the rotating response after the insertion, and \(B_2^R\) for his rotating two-to-one signal block. Define the one-signal outputs
\[
\begin{aligned}
X&=B_0^{(1)}S_0\eta,\\
Z&=B_0^{(1)}S_0(\alpha V_A\eta-g\eta)
       +B_2^R S_2\alpha W_A\eta .
\end{aligned}
\]
Both pulse trains preserve total excitation charge in the rotating terms. A weak term changes charge by two. The charge-one incident Alice component therefore has a two-insertion error and the charge-three component starts at one weak insertion with a three-insertion remainder. Their bounds are \(\sqrt2 (A k_H)^2\) and \(\sqrt{48}(A k_H)^3/6\). For Bob starting with zero signals the one-signal excited output has three-insertion error \(\sqrt{15}(B k_H)^3/6\), and the higher-signal output has norm bounded by \(\sqrt3(B k_H)^2/2\). For Bob starting with two signals the one-signal error from retaining the rotating block is below \(\sqrt{15}(B k_H)^2/2\). This counts the maximum field factor on each charge before the final unitary remainder.

For inputs of at least four signals the overlap with the one-signal excited output is bounded by reversing Bob from charge two. The rotating reverse train stays at charge two, and its first weak difference has norm below \(\sqrt3 Bk_H\). Multiplying by the physical Alice input bound \(1.364\times10^{-7}\) gives a one-signal amplitude cost below \(1.249\times10^{-11}\). With the two Alice preparation charges and the two low-charge Bob errors this gives \(\|P_1 z_C-Z\|<3.886\times10^{-11}\). The higher-signal output norms are below \(2.418\times10^{-9}\) and \(1.657\times10^{-7}\) for incident and difference. Keeping the higher-signal covariance as a product gives \(|G_C-\operatorname{Re}\langle X,Z\rangle|<2.470\times10^{-15}\) using the uniform gain bounds. Fixed-direction weak budget ([archive reference 419](#research-archive-419)) · Adaptive covariance budget ([archive reference 420](#research-archive-420))

Take \(t=109/12\) and use the two positive real reads \(P_\pm=\|X\pm tZ\|^2\). They are squared norms on the two stated coherent inputs, with their preparation norms included. The difference gives \(4t\operatorname{Re}\langle X,Z\rangle\) and their sum gives \(2(\|X\|^2+t^2\|Z\|^2)\). The physical energy contribution to \(G_{\rm full}\) is bounded by
\[
\delta_z\|x_C\|+\delta_x\|z_C\|+\delta_x\delta_z+\delta_{\rm out}.
\]
The positive sum bounds both norms after adding the weak and higher-signal charges above. At \(C=28\), physical intervals with \(P_++P_-\le2.0\times10^{-10}\) and \(P_+-P_->4.148644\times10^{-11}\) suffice for the even sign. With sum at most \(3.0\times10^{-10}\) the sufficient difference is \(4.390858\times10^{-11}\). There is also a uniform sufficient difference of \(1.024416\times10^{-10}\) based on the field gains alone. These tests use the same read pair for the signed covariance and energy comparison. Physical positive-read thresholds ([archive reference 420](#research-archive-420))

The two coherent preparations propagated independently through the full native Bob train give differences \(1.43244\times10^{-10}\) and \(1.59933\times10^{-10}\) on the \(C=28\) degree-six and degree-eight cutoffs. Both finite sums are below \(2.0\times10^{-10}\). The inferred covariance agrees with each separate finite signed overlap to within \(1.4\times10^{-19}\), including rotation roundoff. The continuum positive reads of the reduced operators are the remaining even calculation. Degree-six positive replay ([archive reference 421](#research-archive-421)) · Degree-eight positive replay ([archive reference 422](#research-archive-422))

At degree ten the original fixed-direction real read is \(-4.69929\times10^{-8}\), with the zero-signal term accounting for the change of sign. The adaptive finite covariance is \(4.72849\times10^{-12}\). The independent positive replay gives difference \(1.71802\times10^{-10}\) and sum \(2.11313\times10^{-10}\). It agrees with the direct covariance within \(1.6\times10^{-19}\), including interval endpoints, and repeated with an identical output hash. The finite sum falls in the \(3.0\times10^{-10}\) physical criterion. Direct degree-ten read and branch split ([archive reference 423](#research-archive-423)) · Independent degree-ten probabilities ([archive reference 424](#research-archive-424))

#### Replace Bob's dressed zero-signal read by its bare weak gain

Let \(f_\pm=S_0[\eta\pm (109/12)(\alpha V_A\eta-g\eta)]\) and \(U_\pm=\langle f_\pm,K_0(H_R)f_\pm\rangle\). Denote by \(P^\circ_\pm\) the squared norms with the bare operator \(C_\theta\) on \(f_\pm\) and the same signed rotating two-signal output as in \(P_\pm\). A strong pulse annihilates a ground zero-signal Bob input. After one weak insertion the rotating evolution stays in charge two, starts with Bob excited, and takes two strong actions to return to that port. With \(\sqrt 2 k_L\) for the strong norm and \(\sqrt{U_\pm}\) for the first weak norm per unit angle, the chronological integral gives
\[
\|B_0^{(1)} f_\pm-C_\theta f_\pm\|\le\frac{2 k_L^2 B^3}{6}\sqrt{U_\pm}
<0.002619238\sqrt{U_\pm}.
\]
The square roots of the actual and bare probabilities therefore differ by at most \((k_L^2 B^3/3)\sqrt{U_\pm}\). The two unphased reads use the same physical positive right-energy multiplier as the odd dark-port calculation. [Unphased Parseval gain and rotating bound](#charge-the-dark-port-lab-remainder-to-the-same-vacuum)

At \(C=28\), it suffices to enclose \(P^\circ_+\) in \([1.3,2.0]\times10^{-10}\), \(P^\circ_-\le2.0\times10^{-11}\), \(\sqrt{U_+}\le4.0\times10^{-4}\), and \(\sqrt{U_-}\le1.2\times10^{-4}\). These four bounds imply \(P_+-P_->8.42964\times10^{-11}\) and \(P_++P_-<2.53642\times10^{-10}\), which clear the physical criterion. In degree six and eight the finite controls satisfy the bare probability intervals. Charging the largest measured per-pulse weak norms in those controls gives lower differences \(1.21089\times10^{-10}\) and \(1.34438\times10^{-10}\) with upper sums below \(2.15\times10^{-10}\). The physical \(U_\pm\) and bare probabilities still need continuum evaluation on the prepared opening histories. Sufficient intervals and finite controls ([archive reference 425](#research-archive-425)) · Arithmetic ([archive reference 426](#research-archive-426)) · Bare detector replay ([archive reference 427](#research-archive-427))

#### Integrate the unphased gains on exact even trial cardinals

Keep the two bare probability targets and relax the weak-gain targets to \(\sqrt{U_+}\le8.0\times10^{-4}\) and \(\sqrt{U_-}\le3.0\times10^{-4}\). The same proof gives \(P_+-P_->5.89628\times10^{-11}\) and \(P_++P_-<2.91303\times10^{-10}\), still sufficient for the physical even sign. Relaxed criterion and full trial allowances ([archive reference 428](#research-archive-428))

For each frozen zero-signal trial use the common degree-four energy cardinals and form the two coherent combinations at exact scale \(109/12\). The previously certified cellwise unphased majorant \(K_0\le \overline K_0\) yields a positive Gram on each energy panel. Integrating the products of two cardinals on its intersections with the 768 finite kernel cells uses five-point exact polynomial quadrature. Above \(5.5\) use the analytic gamma tail. The left-energy cardinals and all retained matter coordinates are orthonormal, so the trace of this Gram against the right-label density gives a physical upper bound on the frozen wave. At degree eight the square-root bounds are \(0.000507432793\) and \(0.000136567764\). At degree six they are \(0.000470033751\) and \(0.000114621723\). These all-primary bounds concern the exact cardinal embeddings of the rounded trial endpoints. Kernel table ([archive reference 14](#research-archive-14)) · Exact cardinal integration ([archive reference 429](#research-archive-429))

Write \(\widetilde f_\pm\) for either trial pair, \(b_\pm\) for these upper bounds, and \(k=\|\overline K_0\|_\infty^{1/2}<0.000941450\). Then \(\sqrt{U_\pm}\le b_\pm+k\|f_\pm-\widetilde f_\pm\|\). For the degree-eight trial the relaxed gain targets permit full-history norm errors of \(0.31076\) and \(0.17359\) respectively. A pure matter tail costs quadratically. If \(P\) projects onto the trial's retained matter sectors and contains \(\widetilde f_\pm\), then \(P\) commutes with \(\overline K_0(H_R)\) and
\[
U_\pm\le(b_\pm+k\|P f_\pm-\widetilde f_\pm\|)^2+k^2\|(I-P)f_\pm\|^2.
\]
For exact retained histories the corresponding allowed matter-tail norms are \(0.65693\) and \(0.28372\). The phased bare probabilities and the physical history errors remain to be enclosed. Arb trial and orthogonal-tail budgets ([archive reference 428](#research-archive-428))

The degree-ten unphased bounds on the frozen trial are \(0.000509222016\) and \(0.000164186536\). At the relaxed caps they permit full zero-signal input errors \(0.30886\) and \(0.14426\). For the phased read use the frozen degree-ten bare outputs themselves. If their respective physical errors in \(L^2\) are each at most \(1.85\times10^{-6}\) and the relaxed unphased caps hold, the dressed sum is below \(3.66510\times10^{-10}\) and the dressed difference exceeds \(4.77966\times10^{-11}\). The original physical energy calculation applied at sum cap \(4.0\times10^{-10}\) gives a sufficient difference of \(4.595054\times10^{-11}\). This is a sufficient target on the errors of both bare output trials. Degree-ten bare reads, unphased bounds and physical error criterion ([archive reference 424](#research-archive-424))

#### Evaluate Bob's full phased weak gain on the frozen even inputs

On a zero-signal input the first signal is distinguishable from all the supports. The complete Wilson transform and the occupied normalization then give the equality \(C_\theta^\dagger C_\theta=K_\theta(H_R)\) on this sector. Polarizing the input preserves the common history before the scalar read. Thus the continuum zero-signal probabilities of the frozen trial cardinals are
\[
D_\pm^\mathrm{trial}=\langle\widetilde f_\pm,K_\theta(H_R)\widetilde f_\pm\rangle .
\]
For \(x\) in the hot aperture and \(y\) in the cold aperture, enclose the positive gamma, taper and heat factors separately. Center the three-pulse phase at the middle clock. Its modulus has Lipschitz bound \(\Delta t(|a_-|+|a_+|)\) in the gap \(.74+(y^2-x^2)/12\). This gives both bounds on each cold integration cell for every fixed hot label in its cell. Above hot label \(6.5\) use the exact positive gamma tail and the absolute pulse sum. Occupied Parseval normalization ([archive reference 50](#research-archive-50)) · Physical kernel executable ([archive reference 430](#research-archive-430))

Split each hot band \([a,b]\) by \(x=a+(b-a)\rho^j v\), \(1\le v\le\rho=\varphi^2\) and \(j=-8,\ldots,-1\), with \(109\) positive subdivisions per shell and the short first interval kept separately. This is the finite real change of variables of the Golden Bridge integral. The two modular root addresses are tracked separately from the real measure. On each intersection with a trial panel integrate the exact cardinal Gram against the constant lower and upper kernel bounds. The outgoing integral uses \(4\cdot109\) positive boxes. [Golden integral derivation](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover) · Exact trial intervals and kernel custody ([archive reference 431](#research-archive-431))

At degrees six, eight and ten the all-primary frozen contrasts exceed \(2.57063\times10^{-10}\), \(2.94274\times10^{-10}\) and \(2.86365\times10^{-10}\). At degree ten the plus interval is \([3.27400,3.95200]\times10^{-10}\) and the minus interval is \([3.39934,4.10356]\times10^{-11}\), rounded outward. The physical zero-signal plus amplitude on that same trial exceeds the total bare native plus amplitude by more than \(4.2527\times10^{-6}\). The original native detector lost material on the frozen input, so the physical comparison below uses the all-primary detector intervals. Independent native probabilities ([archive reference 424](#research-archive-424)) · Physical detector intervals ([archive reference 431](#research-archive-431))

For the physical \(C=28\) histories set
\[
d_\pm=\|K_\theta(H_R)^{1/2}(f_\pm-\widetilde f_\pm)\|,\qquad
q=\|B_2^R S_2\alpha W_A\eta\|.
\]
The dressing norm and the actual two-signal term together charge at most \(d_\pm+(109/12)q+\kappa\sqrt{U_\pm}\) to each square root, where \(\kappa=k_L^2 B^3/3\). If both \(d_\pm+(109/12)q\le3.0\times10^{-6}\), \(\sqrt{U_+}\le8.0\times10^{-4}\), and \(\sqrt{U_-}\le3.0\times10^{-4}\), the certified degree-ten intervals give a dressed difference above \(6.50995\times10^{-11}\) and sum below \(7.27622\times10^{-10}\). At sum cap \(8.0\times10^{-10}\) the sufficient difference including all energy and weak remainders is \(5.226373\times10^{-11}\). This leaves a condition on two detector-weighted histories and the rotating pair response. With exact zero-signal histories the condition permits \(q\le3.30275\times10^{-7}\). Physical joint criterion ([archive reference 431](#research-archive-431))

The first rotation on the ground two-signal port applies the strong annihilator at its assigned clock. On any input \(g\) in this port, Duhamel against the identity gives
\[
\|B_2^R g\|\le\sum_j |a_j|\|A_j g\|,
\qquad A_j=\ell(H_R)e^{it_j H_R} C^- e^{-it_j H_R}h(H_R),
\]
where the carrier \(e^{.74it_j}\) has unit modulus. Subsequent rotating evolution acts unitarily and the final projection is a contraction. On the frozen degree-ten wave, lifting its exact energy cardinals from 55 to 121 nodes gives a coherent first absorption near \(1.05666\times10^{-8}\). The largest single-pulse un-angle norm is near \(2.65568\times10^{-7}\). These finite controls fix which continuum integral to enclose. Independent energy lifts and pulse controls ([archive reference 432](#research-archive-432))

#### Enclose the rotating pair response on the frozen input

The first strong annihilator lowers primary degree, so its action on the frozen degree-ten two-signal wave has exactly 131 occupied output coordinates on the retained support sectors. Certify the angular transitions using the lowest-weight projection and polar frame for the complete degree groups. For each spectator and active label, the single-field Wilson recurrence acts before the two independent energy phases. The energy calculation clips both incoming labels at 11 and uses the exact positive Gauss quadrature for the square of each pulse action. The four axes are the common spectator, the outgoing cold label, and two independent incoming hot labels. The Wilson bounds on the \(\varphi^2\) ellipse apply on each axis. The two degree-four source cardinals give degree at most eight on each axis. Their piecewise polynomial energy mass is exact in the mixed positive rules. On a single complex axis the taper polynomial changes by at most \(0.21\cdot140(1/4+0.21+0.21^2)^3\) from its real value. The pulse factor grows by less than 3.5. Together these bounds cost a factor below 18 per Wilson kernel. [Analytic Wilson envelope](#bound-the-higher-degree-occupied-coupling-on-the-physical-energy-box) · Exact frame, phase and cubature calculation ([archive reference 433](#research-archive-433))

Three disjoint coordinate subsets exhaust the output. At order 81 the analytic squared-norm quadrature charge is below \(6.337\times10^{-16}\). Exact cardinal integration bounds the omitted incoming wave norm by \(1.695\times10^{-8}\). Using \(\sqrt 2 k_L\) on that complement gives full single-pulse norm upper bounds \(4.26561,3.86257,3.53472\), in units of \(10^{-7}\). Applying chronological Duhamel with the physical pulse weights gives \(\|B_2^R\widetilde g\|<2.23211\times10^{-8}\) on this frozen wave. For the exact opening wave \(g\), the same bound needs the additional error \(e_g=\sum_j|a_j|\|A_j(g-\widetilde g)\|\). All output packets and full physical frozen bound ([archive reference 434](#research-archive-434))

#### Compare the two physical phased probabilities directly

Through incoming label \(654/109\), the calibrated carrier obeys \(K_\theta\ge0.000624003K_0\). Above that label, \(K_0<1.554648\times10^{-12}\). The initial polarized zero-signal packet norm is below \(2.447\) by the scalar Alice retention interval, and the opening is unitary. With the unphased trial gains \(b_\pm\), these two regions give
\[
\sqrt{U_\pm}\le\left[(b_\pm+d_\pm/\sqrt m)^2+\tau\|f_\pm\|^2\right]^{1/2},
\qquad m=0.000624003,\quad\tau=1.554648\times10^{-12}.
\]
This supplies the dressing norms from the same phased errors. Including the proved frozen pair charge, the full even determinant follows from \(d_\pm+(109/12)e_g\le3.24725\times10^{-6}\) on each branch. Local phase lower bound and conditional history criterion ([archive reference 435](#research-archive-435))

There is also a sufficient test using the actual zero-signal probabilities \(D_\pm=\langle f_\pm,K_\theta f_\pm\rangle\). Write \(S=D_++D_-\), \(\Delta=D_+-D_-\), \(c=\kappa/\sqrt m\), and \(\epsilon=(109/12)q+\kappa\sqrt{\tau}\max_\pm\|f_\pm\|\). Then the two dressed amplitudes satisfy
\[
\sqrt{P_+}\ge((1-c)\sqrt{D_+}-\epsilon)_+,\qquad
\sqrt{P_-}\le(1+c)\sqrt{D_-}+\epsilon.
\]
On the positive branch the squared difference is at least
\[
(1+c^2)\Delta-2cS-2\epsilon\sqrt{2(1+c^2)S},
\]
and the sum is at most \(((1+c)\sqrt S+\sqrt2\epsilon)^2\). For \(S\le5.0\times10^{-10}\), \(\Delta\ge2.3\times10^{-10}\), and \(q\le1.2\times10^{-7}\), these imply a dressed difference above \(5.78517\times10^{-11}\) and sum below \(6.89486\times10^{-10}\). They suffice for the physical even determinant. The pair condition allows \(e_g\le9.76789\times10^{-8}\) with the certified frozen response. Direct scalar criterion ([archive reference 435](#research-archive-435))

Each of the three frozen scalar controls satisfies the sum and contrast bounds. On the nested degree-eight and degree-ten waves the physical phased plus output distance exceeds \(2.10167\times10^{-5}\), and the minus output distance exceeds \(6.23104\times10^{-6}\). The plus-output norm balls of radius \(3.24725\times10^{-6}\) are disjoint. The scalar criterion permits those changes of detector direction. The physical \(S,\Delta,e_g\) still need enclosures on the exact opening. Exact phased distances between the nested trials ([archive reference 436](#research-archive-436)) · Frozen probability intervals ([archive reference 431](#research-archive-431))

#### Prepare the two scalar phased adjoint inputs

For each frozen \(\widetilde f_\pm\), form \(v_\pm=K_\theta(H_R)\widetilde f_\pm\). For \(e_\pm=f_\pm-\widetilde f_\pm\),
\[
D_\pm=D_\pm^\mathrm{trial}+2\operatorname{Re}\langle v_\pm,e_\pm\rangle+
\|K_\theta^{1/2}e_\pm\|^2 .
\]
The last term is nonnegative in the lower bound for the plus probability. The mixed term admits an adjoint time evolution with endpoint \(v_\pm\). [Signed residual identity](#signed-residual-transfer)

Take the midpoint \(\widetilde K\) and radius \(\delta K\) of the certified kernel cells. On each energy panel integrate the mixed moment \(P_{\rm fine}\widetilde K P_{\rm old}\) on the intersecting cells. The squared projection loss is the difference of \(\|\widetilde K\widetilde f_\pm\|^2\) and \(\|P_{\rm fine}\widetilde K\widetilde f_\pm\|^2\). The cell spread contributes at most \(\|\delta K\widetilde f_\pm\|\). Both norm calculations use exact positive polynomial quadrature and include rounding of the terminal coefficients. With degree-four left cardinals and degree-eight right cardinals the upper physical terminal errors are \(3.37460\times10^{-11}\) and \(1.12287\times10^{-11}\). The original degree-four right cardinals give \(1.11845\times10^{-10}\) and \(3.73160\times10^{-11}\). The finer terminal supplies both signed adjoint inputs. Exact terminal construction ([archive reference 437](#research-archive-437)) · Enclosures and stored terminal data ([archive reference 438](#research-archive-438))

The native degree-ten backward replays lift the left cardinal coordinates to the same 99-node energy atlas with physical rounding errors below \(3.068\times10^{-22}\) and \(9.882\times10^{-23}\). Their real endpoint overlaps on the original lifted launch are \(3.60108\times10^{-10}\) and \(3.73899\times10^{-11}\). Their complex differences from the old energy trial reads are below \(2.064\times10^{-14}\) and \(2.759\times10^{-15}\). The tapes provide the two time-dependent test directions for a signed comparison with the continuum opening. Native replay and adjoint tape hashes ([archive reference 439](#research-archive-439))

#### Transfer the midpoint multiplier to the full physical scalar test

The same fine shell cells give a pointwise two-sided operator comparison on the full zero-signal space,
\[
|\widetilde K-K_\theta|\le .06\widetilde K+9.945\times10^{-13}I .
\]
This follows by taking the maximum of \(\delta K-.06\widetilde K\) over the cells and adding the high-label tail cell. Unitarity and the polarized source identity bound \(\|f_+\|^2+\|f_-\|^2<6.187303\). Consequently physical midpoint sum at most \(4.65\times10^{-10}\) and midpoint contrast at least \(2.65\times10^{-10}\) imply the full detector sum and contrast conditions. The two certified coarse-projector matrix elements give exact frozen midpoint sum \(3.97499034354531\times10^{-10}\) and contrast \(3.22717626654095\times10^{-10}\) to the shown rounding. The sufficient upward sum correction is \(6.75009\times10^{-11}\) and the sufficient downward contrast correction is \(5.77176\times10^{-11}\). Full multiplier comparison and exact frozen reads ([archive reference 440](#research-archive-440))

In the signed midpoint comparison use \(L_\pm=\langle\widetilde K\widetilde f_\pm,e_\pm\rangle\) and \(R_\pm=\|\widetilde K^{1/2}e_\pm\|^2\). The two corrections that spend these allowances are \(2\operatorname{Re}(L_++L_-)+R_++R_-\) and \(-2\operatorname{Re}(L_+-L_-)+R_--R_+\). They keep the phase and the sign of the quadratic contribution to the contrast. The degree-eight right-cardinal terminals for these midpoint linear terms have physical projection and preparation errors below \(6.598\times10^{-12}\) and \(2.485\times10^{-12}\). The cell spread is already charged through the operator comparison. The physical signed corrections and the filtered two-signal history error remain open. Prepared midpoint terminals ([archive reference 438](#research-archive-438)) · Two adjoint histories ([archive reference 439](#research-archive-439))

#### Project the two even adjoints by boundary exchange

On the signal-vacuum space the linear unitary \(\mathcal R\) swaps the energy labels and applies \((-1)^d\) on primary degree \(d\). The opening is the symmetric product of the two support fields in the common \(C=28\) energy corner. Since \(\mathcal R\) exchanges these fields, it commutes with their symmetrized product. The two polarized zero-signal inputs have support occupation zero because Alice acts only on signals. They lie on the vacuum diagonal and hence in \(P_+=(I+\mathcal R)/2\). Their exact zero-signal histories stay in this subspace. For any exact history \(f\), \(\langle v,f\rangle=\langle P_+v,f\rangle\). Also the right-label scalar read equals the read of \((\widetilde K(H_L)+\widetilde K(H_R))/2\) on \(f\). [Exchange symmetry of the physical fields](#use-one-vacuum-sector-field-for-the-entire-opening-calculation)

Projecting each stored mode gives exchange-even adjoint replays on the 99-node cardinal atlas. The maximum norm errors from forming the projections over unit time are below \(2.954\times10^{-24}\) and \(9.506\times10^{-25}\). The discarded terminal components have norms below \(3.423\times10^{-10}\) and \(1.141\times10^{-10}\). They annihilate the exact histories by symmetry. When subtracting a frozen endpoint in the linear term, use its independently integrated frozen scalar or apply the same projection on that endpoint. The quadratic terms of the signed correction still need physical bounds. Projected adjoint tapes and rounding intervals ([archive reference 441](#research-archive-441))

#### Hold the even detector fixed at larger matter cutoffs

Use one orthonormal energy coordinate for each exchange pair and keep diagonal energy coordinates only at even degree. On a distinct pair the retained basis vector is \((|r,t\rangle+(-1)^d|t,r\rangle)/\sqrt2\). The exact physical evolution stays in this sector. The larger native controls use the original Alice vacuum launches and the same all-primary phased multiplier on the exact frozen output cardinals. Exchange-coordinate implementation ([archive reference 442](#research-archive-442)) · Larger frozen detector reads ([archive reference 443](#research-archive-443))

| Primary degree and support cap | Upper phased sum | Lower phased contrast |
| --- | ---: | ---: |
| 12 and 4 | \(4.79859\times10^{-10}\) | \(2.95086\times10^{-10}\) |
| 14 and 6 | \(4.89753\times10^{-10}\) | \(3.05231\times10^{-10}\) |
| 16 and 6 | \(5.39357\times10^{-10}\) | \(3.31886\times10^{-10}\) |
| 18 and 6 | \(5.25154\times10^{-10}\) | \(3.13693\times10^{-10}\) |

The higher sums and contrasts can be traded against the rotating response in the sufficient physical test. With the notation above, keep \(c=\kappa/\sqrt m\) and \(\epsilon=109q/12+\kappa\sqrt\tau\max_\pm\|f_\pm\|\). At a physical sum cap \(S_*\), the admissible contrast is bounded below by the larger of the positive-branch threshold \((\epsilon/(1-c))^2\) and
\[
\frac{L_*+2c S_*+2\epsilon\sqrt{2(1+c^2)S_*}}{1+c^2},
\]
where \(L_*\) is the sufficient dressed difference at the chosen dressed sum cap. The positive multiplier comparison transfers the same rule to the midpoint probabilities. In particular, physical sum at most \(5.4\times10^{-10}\), contrast at least \(2.85\times10^{-10}\) and rotating pair norm at most \(1.9\times10^{-7}\) suffice. The frozen zero-signal bounds through degree eighteen fit the two scalar conditions from degree ten onward. The degree-eighteen control also clears the tighter conditions on the frozen launches in the next section. With the frozen pair certificate this would allow a physical filtered pair-history error below \(1.67678\times10^{-7}\) if the two physical scalar conditions hold. Two midpoint caps and the conditional tradeoff ([archive reference 444](#research-archive-444)) · Degree-eighteen endpoint intervals ([archive reference 443](#research-archive-443))

Evolving the same rounded two-signal Alice launch through degree twelve and support four gives first rotating absorption near \(1.17521\times10^{-8}\) on 55 energy nodes and \(1.17511\times10^{-8}\) on its exact 99-node cardinal lift. The largest unweighted pulse norm is about \(2.975\times10^{-7}\). These readings extend the pair propagation control while the physical filtered history error remains open. Larger pair and three-pulse control ([archive reference 445](#research-archive-445))

#### Charge the physical Alice launch before the even opening

The rotating source on the vacuum diagonal is the normalized cold Gaussian multiplied by the two-pulse retention \(V_A(s)\) and by the exact free phase. Form the two polarized launch combinations at scale \(109/12\). At \(C=28\), use the positive 109-clock outgoing rules for both scalar Grams in \(V_A\). Compare this complex launch with the original degree-four energy cardinals in squared Hilbert norm. The real incoming integral uses 48-node Gauss rules on subpanels of width below \(0.18\) with Bernstein parameter \(\varphi^2\). The prior normalized Gaussian envelope controls the free seed. The two scalar Grams admit a common analytic bound by taking the modulus of each positive outgoing term before the sum. The cosine and sinc combinations have entire power series in the scalar mass. These bounds give squared norm quadrature charges below \(4.816\times10^{-16}\). The full two-weak-insertion terms are charged separately using the signal grading. [Gaussian and Alice retention](#compare-the-retained-and-incident-cold-packets-through-one-covariance) · Source executable ([archive reference 446](#research-archive-446))

The total physical launch errors are below \(0.00537450\) and \(0.00361275\). Exact opening unitarity and Bob's all-primary detector gain turn these into amplitude charges below \(1.95680\times10^{-7}\) and \(1.31536\times10^{-7}\). If the frozen launches evolved under the exact corner opening give a phased sum at most \(5.28\times10^{-10}\), the squared-norm identity charges less than \(1.08913\times10^{-11}\) to either the sum or the contrast. A contrast above \(2.96\times10^{-10}\) on those same histories then puts both true scalars inside the sufficient physical region. The exact evolution on the frozen launches and the filtered pair error remain open. Exact launch budget and scalar transfer ([archive reference 447](#research-archive-447))

On the same archived degree-eighteen endpoints, double the number of incoming and outgoing subdivisions in the Golden Bridge detector. The refined sum is at most \(5.011266\times10^{-10}\) and the contrast is at least \(3.349860\times10^{-10}\). Let \(E\) be the joint detector-weighted Hilbert norm of the two changes from these archived endpoints to the exact opening of their original frozen launches. Add the joint physical preparation charge \(e_A<2.357797\times10^{-7}\). Both changes in probability, in magnitude, are bounded by \(2\sqrt{S_{18}}(E+e_A)+(E+e_A)^2\). This follows from the norm-one matrices \(I\) and \(\operatorname{diag}(1,-1)\) acting on the two labeled detector outputs. At the outward endpoints, \(E<6.16265\times10^{-7}\) suffices for the two physical zero-signal scalar conditions. The filtered pair-history error tolerance remains \(1.67678\times10^{-7}\). Degree-eighteen refined intervals and joint opening tolerance ([archive reference 443](#research-archive-443))

#### Use the common C28 detector for the odd sign

For the two exact zero-signal histories at \(C=28\), write their detector outputs as \(x+y\) and \(x-y\), where \(x=C_\theta U_{28}\eta\) is the incident output and \(y\) is the scaled retained difference. Polarization gives \(S=2(\|x\|^2+\|y\|^2)\) and \(\Delta=4\operatorname{Re}\langle x,y\rangle\). In particular,
\[
\|x\|\ge \tfrac12\sqrt{S_*-\sqrt{S_*^2-\Delta_*^2}}
\]
whenever the physical reads obey \(S\le S_*\) and \(|\Delta|\ge\Delta_*\). This lower bound uses the same positive detector as the even proof, including its exact outgoing Parseval integral.

The normalized incident source gives \(\sqrt{U_0}\le\|x\|/\sqrt m+\sqrt\tau\) by the phased-to-unphased comparison. With the full Bob relative remainder \(r_B\) and the incident energy charge \(d_E\), the physical dark diagonal obeys
\[
\sqrt{2p}\ge\left[(1-r_B/\sqrt m)\|x\|-r_B\sqrt\tau-d_E\right]_+.
\]
The existing unrestricted coherence and bright diagonal require \(p>3.72380\times10^{-14}\). The interval arithmetic gives a sufficient incident amplitude of \(3.11371\times10^{-7}\). When the exact even zero-signal reads satisfy \(S\le5.4\times10^{-10}\) and \(\Delta\ge2.85\times10^{-10}\), this yields \(p>8.12122\times10^{-12}\) and a physical odd determinant above \(4.04199\times10^{-12}\). The filtered rotating pair enters the even comparison. [Relative Bob estimate](#charge-the-dark-port-lab-remainder-to-the-same-vacuum) · Unrestricted coherence and dark target ([archive reference 130](#research-archive-130)) · Joint scalar interval proof ([archive reference 448](#research-archive-448))

There is also a contrast-only test. Decompose \(y=(109/12)[(|\alpha_0|-\sqrt{0.451387})x+C_\theta U_{28}\delta_A]\) using the centered Alice packet. Its norm bound includes the full Alice zero-signal correction and the corner return. Cauchy–Schwarz bounds \(|\Delta|\) above by \(4(109/12)\|x\|[(|\alpha_0|-\sqrt{0.451387})\|x\|+\|C_\theta\|\|\delta_A\|]\). The right side is increasing in \(\|x\|\). An exact physical \(|\Delta|>3.54184\times10^{-11}\) therefore suffices for the odd sign. With \(S\le5.4\times10^{-10}\), the two-probability comparison lowers that contrast threshold to \(2.04617\times10^{-11}\). The incident midpoint probability alone suffices above \(1.16104\times10^{-12}\), using the pointwise multiplier interval. These are physical sufficient targets on the same opening. Centered Alice source ([archive reference 400](#research-archive-400)) · Midpoint operator comparison ([archive reference 440](#research-archive-440)) · All three sufficient targets ([archive reference 448](#research-archive-448))

#### Reduce the odd sign to one incident adjoint

Take the incident test \(h=(\widetilde f_++\widetilde f_-)/2\) from the original degree-ten cardinals and let \(v=\widetilde K h\). Write \(u=U_{28}\eta\), \(b=\langle v,u\rangle\), and \(d=\langle h,\widetilde K h\rangle\). The positive multiplication form gives \(\langle u,\widetilde K u\rangle\ge |b|^2/d\). Exact cardinal integration puts \(d\) in \([1.1148327306936692,1.1148327306936699]\times10^{-10}\). The preceding midpoint probability test would therefore suffice at \(|b|>1.13770\times10^{-11}\). Exact incident test and source data ([archive reference 449](#research-archive-449))

The actual lower envelope of the detector improves this threshold on the same test. Let \(k_\ell\) be the nonnegative physical lower gain on the Golden Bridge cells and zero off their union. For \(\sigma>0\), weighted Cauchy–Schwarz and \(\|u\|=1\) give
\[
|b|^2\le\Gamma_\sigma(\langle u,K_\theta u\rangle+\sigma),
\qquad
\Gamma_\sigma=\langle v,(k_\ell+\sigma I)^{-1}v\rangle .
\]
This uses the real detector cells directly. Integrate their weights \(k_{\rm mid}^2/(k_\ell+\sigma)\) against the exact degree-eight right-label density of \(h\), including the midpoint's high-energy tail cell. With \(\sigma=3\times10^{-19}\), \(\Gamma_\sigma<1.169973\times10^{-10}\). With the outward incident-amplitude requirement above, **\(|b|>3.367954\times10^{-12}\) suffices for the unrestricted odd determinant**. Golden cells and reciprocal calculation ([archive reference 450](#research-archive-450)) · Certified reciprocal integral ([archive reference 449](#research-archive-449))

Average the two archived exchange-even adjoints on the 99-node atlas. Their averaged endpoint is within \(4.540932\times10^{-12}\) of \(P_+v\) in physical norm. Pair the averaged launch with the same exact cold Gaussian. The real part is enclosed in \([1.1148337410254144,1.1148337410254147]\times10^{-10}\). If \(\widetilde z\) is this averaged adjoint and \(A\) the skew-adjoint opening generator, the physical pairing equals the backward launch read plus \(\langle P_+v-\widetilde z(1),u\rangle\) and the integral \(\int_0^1\langle\dot{\widetilde z}(t)-A\widetilde z(t),U_{28}(t)\eta\rangle\,dt\). A downward real propagation correction below \(1.0357448\times10^{-10}\) would suffice after the terminal charge. The physical integral still needs an enclosure. Exchange-projected histories ([archive reference 441](#research-archive-441)) · Exact Gaussian read and allowance ([archive reference 449](#research-archive-449))

On the four independent degree-twelve through degree-eighteen frozen histories, this same incident pairing is approximately \((4.72395-1.66680i)\), \((-2.67326-2.03363i)\), \((-4.44354-1.08992i)\) and \((-3.21912-0.03001i)\), in units of \(10^{-11}\). Their magnitudes all clear the reciprocal threshold, while their real signs change. These controls favor enclosing the complex read directly or changing the trial adjoint phase on a closer physical history. Matched larger frozen endpoint reads ([archive reference 449](#research-archive-449))

The reciprocal estimate also applies by support sector since \(K_\theta\) is a scalar right-energy multiplier. If \(v_j=P_jv\) projects onto support occupation \(j\), define \(b_j=\langle v_j,u\rangle\) and \(\Gamma_{\sigma,j}=\langle v_j,(k_\ell+\sigma I)^{-1}v_j\rangle\). Summing the separate Cauchy inequalities gives \(\langle u,K_\theta u\rangle\ge\sum_j |b_j|^2/\Gamma_{\sigma,j}-\sigma\), where only nonzero detector sectors are included. A single support-two modulus above \(2.333862\times10^{-12}\) or a support-four modulus above \(2.428121\times10^{-12}\) suffices. Both sectors exceed their own targets at every larger frozen cutoff. At degree eighteen the factors are above \(5.80\) and \(8.11\), respectively. The vacuum-only reads remain below their target on the same controls. This locates usable detector directions in the occupied histories. Per-sector reciprocal and complex overlap intervals ([archive reference 449](#research-archive-449))

Divide the two occupied overlap coordinates by the square roots of their outward reciprocal bounds. A norm above \(3.113711\times10^{-7}\) in those two exact coordinates suffices. The frozen degree-eighteen projected norm is above \(3.105908\times10^{-6}\). A joint change in these two scaled complex coordinates below \(2.794537\times10^{-6}\) therefore proves the odd sign using only their norm. For an arbitrary difference state \(e\), the change of the two coordinates is bounded by \(\|(k_\ell+\sigma)^{1/2} e\|\) by the same orthogonal-sector inequality. In particular, the certified deletion of the occupied scalar radial tail from weight 109 costs less than \(1.04806\times10^{-8}\) here. Projected norm and phase-free tolerance ([archive reference 449](#research-archive-449)) · [Uniform radial opening bound](jt-virtual-return-fusion.md#bound-the-high-weight-radial-insertion-in-the-opening)

#### Test a short boundary evolution by a positive Golden Bridge integral

On the exact \(C=28\) corner, write \(U_{28}=e^{i\lambda XY}\) with the commuting normalized left and right fields. Let \(P_B\) be the right spectral projection onto \([3.70,3.85]\). It commutes with \(X\). At \(a=6/109\) and \(d=1/(2\cdot109)\), define
\[
D_a=X-a,quad h_a=(I+D_a^2/d^2)^{-2},\qquad
v_a=P_B e^{i\lambda aY}\sum_{k=0}^3\frac{(i\lambda)^k}{k!}D_a^kY^k\eta .
\]
The one-boundary angle \(\lambda a\) is below six. For the exact joint spectral remainder, \(|e^{iz}-\sum_{k=0}^3(iz)^k/k!|\le|z|^4/24\) for real \(z\). Also \(\|h_aD_a^4\|\le d^4\). The norm gap between \(h_aP_B U_{28}\eta\) and \(h_av_a\) is therefore at most \((\lambda d)^4\|Y^4\eta\|/24\). Contractivity and the full Gaussian fourth-moment estimate give \(\|Y^4\eta\|\le\|Y^2\eta\|<0.254851\), so the remainder is below \(6.636731\times10^{-4}\). The moment proof used upper bounds on positive energy integrals, which hold at the smaller corner. [Commuting physical fields](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner) · [Gaussian moment bound](#weight-the-bessel-bank-by-the-gaussian-field-moments)

Support parity flips \(X,Y\) and fixes \(\eta,P_B,U_{28}\). The filtered norms at \(a,-a\) are equal in the physical opened state, and \(h_a^2+h_{-a}^2\le1+[d^2/(a^2+d^2)]^4\). Together with the positive detector gain on \(P_B\), this makes **\(\|h_av_a\|>0.008575184\) sufficient for the odd determinant**. All-primary gain on the hot band ([archive reference 131](#research-archive-131)) · Threshold arithmetic ([archive reference 451](#research-archive-451))

With \(B=D_a^2/d^2\), the remaining squared norm is one positive integral,
\[
\|h_av_a\|^2=\frac16\int_0^\infty t^3e^{-t}\langle v_a,e^{-tB}v_a\rangle\,dt .
\]
The real Golden Bridge integral unfolds it on \(t=\varphi^{2j}s/109\), \(1\le s\le\varphi^2\). Positive integrands permit a lower read by summing only bounded cells. There is also a moment lower read. Apply positive Gauss quadrature to the spectral measure of \(B\) on \(v_a\) for the function \((1+b)^{-4}\). The Hermite interpolant at the Gauss nodes lies below the function because the even remainder derivative is positive, so moments through degree \(2m-1\) give a lower quadrature bound at \(m\) nodes. A single test vector \(w\) in the band gives \(\|h_av_a\|\ge |\langle w,v_a\rangle|/\|(I+B)^2w\|\) by Cauchy–Schwarz. This uses four left-field applications on the test and the short right evolution. The physical numerator and denominator, or the positive moment read, still need enclosures. [Logarithmic change of variables](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#a1-logarithmic-sampling-and-mellin-inversion) · [Golden-ratio integral and unfolding in Appendix A.3](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#a3-the-golden-lattice-and-the-angular-average)

#### Combine nearby boundary windows by a positive center integral

For the same real width \(d\), \(\int_{\mathbb R}h_a(x)^2\,da=5\pi d/16\) for each spectral value \(x\). The change \(a=x+dz\) gives the elementary beta integral. Functional calculus and support parity therefore give the exact real read
\[
\|P_B U_{28}\eta\|^2=\frac{32}{5\pi d}\int_0^\infty\|h_aP_B U_{28}\eta\|^2\,da .
\]
For any sampled center \(a_j\), \(|\partial_a\log h_a(x)|\le 2/d\) pointwise. On a symmetric cell of width \(d/2\) the integral of the squared physical norm is at least \((d/2)(1-e^{-1})\) times its squared center lower bound. Consequently a positive real center integral above \(2.818787\times10^{-7}\) suffices even when each individual window is small. Real integral and center-cell constants ([archive reference 451](#research-archive-451))

The same centers have a tighter discrete bound. Choose \(a_j=(2j+1)/(8\cdot109)\) for \(j=0,\ldots,47\) and their negatives. Their spacing is \(d/2\), and the maximum short right angle is below twelve. The sum of these squared windows is at most the maximum of the full periodization of \(f(z)=(1+z^2)^{-4}\) on the half-step lattice. With the Fourier phase \(e^{-i\omega z}\), differentiating the transform of \((c^2+z^2)^{-1}\) in \(c\) gives
\[
\widehat f(\omega)=\frac\pi{48}e^{-|\omega|}(|\omega|^3+6|\omega|^2+15|\omega|+15).
\]
Poisson summation gives the lattice maximum \(2(\widehat f(0)+2\sum_{k\ge1}\widehat f(4\pi k))<1.966359\). The coefficients are positive and align at a lattice point. If \(L_j\) is a physical lower bound on \(\|h_{a_j}v_{a_j}\|\) and \(e_*=6.636731\times10^{-4}\), the mirrored bank gives
\[
\|P_B U_{28}\eta\|^2\ge
\frac{2}{1.966359}\sum_{j=0}^{47}(L_j-e_*)_+^2 .
\]
A summed squared lower amplitude above \(1.230784\times10^{-4}\) thus suffices for the odd determinant. The Gaussian remainder is uniform across the bank. Each row can use the positive integral, physical moments, or the one-vector quotient above. [Appendix A.1 Poisson read](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#a1-logarithmic-sampling-and-mellin-inversion) · Certified window bank and tail ([archive reference 451](#research-archive-451))

All 48 center rows can share one right-field polynomial chain. Approximate each \(e^{i\lambda a_j Y}\) by its degree-27 Chebyshev series. For the ellipse with parameter four and \(|\lambda a_j|<12\), the uniform tail is bounded by \(2e^{22.5}4^{-28}/(1-1/4)<2.187333\times10^{-7}\). The four inputs \(Y^k\eta\) use only the common chain through degree 30 by multiplication in the Chebyshev recurrence. In the filtered cubic, the relevant operator factors are \(h_aD_a^k\). Their suprema divided by \(d^k\) for \(k=0,1,2,3\) are \(1,3\sqrt3/16,1/4,3\sqrt3/16\). Thus the entire additional short-phase polynomial charge per center is below \(2.625665\times10^{-7}\). The common right-action chain and the left rational filter still require physical enclosures. One-boundary polynomial and windowed error allowances ([archive reference 451](#research-archive-451))

The first twelve centers have \(|\lambda a_j|<3\) and inherit the same Poisson cap because the omitted squared windows are positive. With a linear Taylor expression the uniform variation remainder is \((\lambda d)^2\|Y^2\eta\|/8<0.007964078\). With a quadratic expression it is \((\lambda d)^3(3\sqrt3/16)\|Y^3\eta\|/6<0.00172428\), using the same Gaussian norm bound by contractivity. A degree-14 short-phase Chebyshev approximation on the ellipse of parameter four takes the linear right chain through degree 15 and the quadratic chain through degree 16. Short-bank thresholds and polynomial degree ([archive reference 451](#research-archive-451))

Let \(T=(X-a)/d\) and \(R_\pm=(T\mp iI)^{-1}\). The bounded real filter \(T^k(I+T^2)^{-2}\) for \(0\le k\le3\) is the sum of its two conjugate partial fractions. At the \(+i\) pole the two coefficients of \(R_+\) and \(R_+^2\) are \((1-k)i^{k-1}/4\) and \(-i^k/4\). For each sign combine the four right inputs with these coefficients before solving. After combination the term has the form \(R_\pm(c_\pm+R_\pm d_\pm)\), requiring two scaled shifted solves for each sign. The residual of a trial solution of \((T\mp iI)w=g\) bounds its physical norm error since \(\|R_\pm\|\le1\). These identities apply on the single hot spectator interval selected by \(P_B\). [Window and truncated right evolution](#test-a-short-boundary-evolution-by-a-positive-golden-bridge-integral)

The order-36 Wilson energy atlas changes either normalized field by less than \(6.923\times10^{-11}\) after the vacuum action is included exactly. On the first twelve linear rows the resolvent identity costs at most \(2\|X-\widetilde X\|/d\) from the left filters. Unitary Duhamel and the first field power cost at most \((3+4(3\sqrt3/32))\|Y-\widetilde Y\|\) from the right. The full continuous kernel substitution therefore costs less than \(3.1\times10^{-8}\) per linear row. In the quadratic term the added costs are at most \((3/16)\|X-\widetilde X\|/d\) on the left and \((5+6.923\times10^{-11})\|Y-\widetilde Y\|/32\) on the right. The combined quadratic rate is below \(3.4\times10^{-8}\) per row. The shifted residuals against that represented field and the actions in the common right chain still need their physical energy-moment and matter enclosures. All-primary Wilson representation bound ([archive reference 452](#research-archive-452))

The full 48-center native sum is between \(0.0110461\) and \(0.0151766\) across degrees two through eight, including the independent 60-node energy controls at degrees four and six. The finite favorable range spans about 90 to 123 times the physical sufficient threshold. On the 45-node degree-eight holdout, the 12-center linear sum is \(1.24022\times10^{-4}\), close to \(1.230784\times10^{-4}\). The quadratic sum is \(6.88482\times10^{-4}\), with a native amplitude margin of \(0.0151449\) in the joint 12-coordinate norm. This follows because taking positive parts after subtracting the Taylor remainder is one-Lipschitz in that norm. To certify this margin, integrate the trial responses and bound their joint difference from the exact physical window amplitudes. The quadratic bank uses the shared degree-16 right chain and the same four scaled left solves per center. All tested window amplitudes and held-out margins ([archive reference 453](#research-archive-453)) · Batched native window reader ([archive reference 454](#research-archive-454))

An independent comparison at a single center keeps the window and the centered powers together on the left. At degrees two, four and six it reads \(0.00130846,0.00367436,0.0110021\). Moving the centered powers across the right evolution gives \(1.07010,4.28088,14.58691\) on those same finite fields. The two orders coincide for the commuting physical fields and have a large discrepancy under primary compression. Three unchanged lifts of two variational test vectors to larger cutoffs also give quotients below \(3.287\times10^{-6}\). These controls identify the field-order and action-residual errors the continuum proof needs to bound. Independent order audit and enlarged quotients ([archive reference 453](#research-archive-453))

#### Carry the occupied energy atlas into both endpoint budgets

The existing Wilson atlas applies to the physical fields for both \(C=24\) and \(C=35\). Their active energies lie inside the certified \(C=48\) atlas, and energy compression preserves the single-field operator error. Form the approximate symmetrized opening from the compressed atlas fields and their exact adjoints. Each exact full field has norm at most \(M\), and its approximation has operator error at most \(\delta_X\). Expanding the two products bounds the generator change by \(|gA|(2M\delta_X+\delta_X^2)\) at either smaller corner. The approximate opening is unitary and preserves signal number. Uniform occupied Wilson atlas and its proof ([archive reference 455](#research-archive-455))

Unit-time Duhamel charges the generator change once. On the odd midpoint, order 24 in each scalar factor has operator generator error below \(0.030978\). Multiplying by \(\|\zeta\|\) gives a complex endpoint error below \(0.014184\). For the even receiver, order 36 gives generator error below \(3.023\times10^{-7}\). The zero-signal and two-signal Bob gains transfer that error to less than \(1.598\times10^{-11}\) on the incident output and \(5.068\times10^{-11}\) on the signed difference. The \(5.6\times10^{-7}\) equal comparison radius is sufficient after these kernel charges and the endpoint grid charges. On the frozen degree-fourteen tapes, each occupied active input panel uses moments of the scalar energy envelope through degree 82 at order 24 or degree 106 at order 36, including the degree-six cardinal. The other coordinate remains continuous. This bounds the kernel substitution and specifies the moment orders for the projected field calculations. The continuum moment and omitted-matter enclosures remain open. Atlas data and coefficient bank ([archive reference 452](#research-archive-452)) · Outward transfer and receiver budget ([archive reference 302](#research-archive-302))

#### Certify the first full right-field action and the second vacuum return

On the support-vacuum diagonal, the Gaussian seed has the common boundary label \(s\). The first right action preserves that label on the left and creates a support quantum with right label \(y\). Its flat-measure wavefunction is
\[
(Y_0\eta)(s,y)=\frac{\eta(s)}{2M}
e^{-(\tau/12)(s^2+y^2)}
\left(G_1(y,s)\frac{d\mu(y)}{dy}\right)^{1/2}.
\]
Let \(k(s)\) be the integral of the squared kernel over \(0\le y\le\sqrt{420}\), including \(1/(4M^2)\). The annihilating return is its adjoint, so \(P_{\rm vac}Y_0^2\eta=k(s)\eta(s)\) and \(P_{\rm vac}T_2(Y_0)\eta=(2k(s)-1)\eta(s)\). The first-action projections split \(k(s)\) at the original cold and hot boundaries \(\sqrt{6.96}\) and \(\sqrt{8.64}\).

The interval calculation integrates both spectral coordinates with separate analytic radii. For the active-label quadrature the incoming cold label is real and arbitrary in its full aperture. For the cold-label quadrature each band gain and its square continue analytically with the active label kept real. The exact normalized seed differs in \(L^2\) by less than \(5.397\times10^{-18}\) from the prepared packet, costing at most \(1.080\times10^{-17}\) in each squared norm by contractivity. The squared norm of the first action lies in \([0.1778280196435099,0.1778280196435100]\), with \(0.1593734105940483\) to the displayed precision in the hot band. The second Chebyshev vacuum component has squared norm in \([0.4167362204756615,0.4167362204756627]\). This certifies the first action's three aperture masses and the vacuum block of the second action over the full \(C=35\) energy domain. The support-two output of the second action still requires the occupied Wilson kernels. Gaussian preparation certificate ([archive reference 141](#research-archive-141)) · Full-domain action intervals ([archive reference 61](#research-archive-61)) · Executable ([archive reference 456](#research-archive-456))

#### Reduce the whole support-two action to a Gaussian Wilson polynomial

Write \(b=0.075\), \(R=\sqrt{420}\), \(c=\sqrt{6.96}\), and \(\mu'(x)=d\mu(x)/dx\). At spectator label \(s\) and outgoing active label \(t\) the normalized Wilson measure for coupling two weight-one quanta is
\[
d\nu_{s,t}(x)=
\frac{G_1(s,x)G_1(t,x)\mu'(x)}{G_2(s,t)}\,dx .
\]
The Wilson gamma-product normalization gives \(R_1(s,t)=G_2(s,t)\). Denote the real orthonormal polynomials in this measure by \(P_j(x^2)\), with \(P_0=1\), and their Jacobi operator by \(J_{s,t}\). Multiplying the occupied creation kernel by the first right-field wavefunction cancels both incoming gamma factors against \(d\nu_{s,t}\). Before Bose symmetrization the normalized output on degree \(j\) is
\[
D(s,t)\,\big[q(J_{s,t})e_0\big]_j,\qquad
D(s,t)=\frac{\eta(s)}{4M^2}e^{-b(s^2+t^2)/2}
\sqrt{G_2(s,t)\mu'(t)},\qquad
q(u)=e^{-bu}{\boldsymbol 1}_{0\le u\le R^2}.
\]
Here \(J_{s,t}\) represents multiplication by \(x^2\), so \([q(J)e_0]_j=\int P_j(x^2)q(x^2)d\nu\). Identical support quanta keep the even degrees and multiply them by \(\sqrt2\), with the degree phase in the real primary gauge. The support-two component of \(T_2(Y_0)\eta\) supplies an additional factor of two. The input energy cutoff is included in \(q\), and the final label \(t\) retains the original range \(0\le t\le R\). [Wilson orthogonality and normalization](https://dlmf.nist.gov/18.25) · Physical symmetrization and Parseval ([archive reference 50](#research-archive-50))

Approximate the entire Gaussian on \(x\le L=36\) using degree \(D_*=60\) in \(z=2x^2/L^2-1\). The zeroth coefficient is \(e^{-a}I_0(a)\) and the \(n\)-th is \(2(-1)^n e^{-a}I_n(a)\) for \(a=bL^2/2\). The shifted-circle contour with \(\xi=\operatorname{asinh}((D_*+1)/a)\) bounds the uniform discarded series by
\[
\frac{2\exp(a(\cosh\xi-1)-(D_*+1)\xi)}{1-e^{-\xi}}.
\]
Replacing the cutoff Gaussian by the full one inside this window costs at most \(e^{-bR^2}\) in supremum norm. The weight-two factor in \(D\) increases the corresponding \(L^2\) charge by at most \((1+(R+c)^2)/\sqrt{24 M^2}\). This follows from the gamma recursion for \(G_2/G_1\) and the norm bound on the first right creation.

For \(x\ge L\) the exact target is zero. The two source gamma factors and the flat measure satisfy
\[
G_1(s,x)G_1(t,x)\mu'(x)
\le \frac{8\pi^2 x^5 e^{-2\pi x}}
{(1-e^{-2\pi(L-R)})^4}.
\]
The \(G_2\) in the normalized Wilson measure cancels the one in the output weight. On \(x=L\cosh u\), the \(n\)-th polynomial grows at most as \(e^{2nu}\). For a fixed \(0<\delta<2\pi\), the exponent \(4nu-(2\pi-\delta)L\cosh u\) attains its maximum at \(\operatorname{asinh}(4n/((2\pi-\delta)L))\). Integrate the reserved \(x^5e^{-\delta x}\) exactly and sum the weighted term norms. This bounds the full exterior polynomial cost before the physical projection. [Modified Bessel generating function](https://dlmf.nist.gov/10.35) · Heat-field bound ([archive reference 42](#research-archive-42))

The interval bounds are \(1.825\times10^{-13}\) for the weighted interior and \(1.289\times10^{-14}\) for the weighted exterior. The domains are disjoint, so their squared errors add. After the physical symmetrization and Chebyshev factor the **full-domain \(L^2\) error is below \(5.174\times10^{-13}\)**. The approximate support-two wavefunction is the explicit finite vector \(D(s,t)p(J_{s,t})e_0\) with the physical even projection, phase and normalization. A tridiagonal degree-60 polynomial acting on \(e_0\) reaches degree 60 exactly. This certifies the entire second occupied action, including its infinite primary complement, without discretizing either output label. At three fixed cold and hot outputs the nine independently enclosed direct Wilson integrals differ by less than \(2.148\times10^{-18}\) from the polynomial values before Bose symmetrization and multiplication by the seed. Global error and direct controls ([archive reference 457](#research-archive-457)) · Polynomial compiler ([archive reference 458](#research-archive-458))

#### Keep the Bose parity operator in the incoming-energy pair return

At fixed outer labels \(r,t\), write \(U F=(\langle p_n,F\rangle_\nu)_{n\ge0}\) for the auxiliary Wilson transform, with \(\nu=\nu_{r,t}\) and \(p_n(x)=P_n(x^2)\). The transform is unitary. To see completeness, extend \(F\,d\nu/dx\) evenly to the real line. Cauchy–Schwarz and the Wilson tail give a Fourier transform analytic on \(|\operatorname{Im} z|<\pi\). Orthogonality to the polynomials in \(x^2\) makes all of its derivatives vanish at zero. Fourier uniqueness then gives \(F=0\). [Wilson measure and norms](https://dlmf.nist.gov/18.25) · [Polynomial normalization used above](#reduce-the-whole-support-two-action-to-a-gaussian-wilson-polynomial)

The physical identical-support pair retains the even degrees with squared coefficient two. After taking the product with the adjoint, the primary phases cancel. With the scalar vertex multipliers included in the input profiles \(F,G\), the pair return is exactly
\[
2\sum_{n\ \mathrm{even}}\overline{(UF)_n}(UG)_n
 =\langle F,G\rangle_\nu+\langle F,\Pi G\rangle_\nu,
\qquad
\Pi=U^{-1}\operatorname{diag}\big((-1)^n\big)U .
\]
In base 109 the sign depends on the sum of all radix digits, since \(109^j\) is odd. The all-primary Parseval term supplies the diagonal and the Bose term supplies a parity operator in the incoming label. Physical primary symmetrization ([archive reference 50](#research-archive-50)) · Proposed middle-label conversion ([archive reference 459](#research-archive-459))

The Wilson difference equation gives \(\mathcal L p_n=n(n+3)p_n\). On the polynomial core,
\[
\mathcal L F(x)=A(x)[F(x-i)-F(x)]+A(-x)[F(x+i)-F(x)],\qquad
A(x)=\frac{\prod_{j=1}^4(a_j+ix)}{2ix(2ix+1)} .
\]
Here \(a_j\) are the four weight-one parameters below. The spectral closure sets \(N=\sqrt{\mathcal L+9/4}-3/2\) and gives \(\Pi=\cos(\pi N)\). Thus the exact return can use functional calculus on the incoming-label Wilson difference operator. For fields in the domain of \(N^{1/2}\), Abel damping replaces \(\Pi\) by \(e^{-\varepsilon N}\Pi\) at a bilinear cost at most \(\varepsilon\|N^{1/2}F\|\|N^{1/2}G\|\). This follows by bounding \(1-e^{-\varepsilon n}\le\varepsilon n\) coefficientwise. The bare energy cut acts outside this functional calculus. [Wilson recurrence and difference equation, Eqs. 1.1.4–1.1.5](https://arxiv.org/pdf/math/9602214#page=26)

The noncommutation also holds inside the physical \(C=24\) energy corner. Set \(M F=x^2F\), \(R=\sqrt{288}\), \(P_R={\boldsymbol 1}_{x\le R}\), \(P_e=(I+\Pi)/2\). The Wilson recurrence gives \(Mp_0=d_0p_0-b_0p_1\) and \(Mp_1=-b_0p_0+d_1p_1-b_1p_2\), with \(b_0,b_1>0\). The magnitude of \(\langle p_1,[M,P_e]p_0\rangle\) is \(b_0\). Replacing both test vectors by their \(P_R\) parts changes this read by at most
\[
\|M p_{1,H}\|+\|Mp_1\|\|p_{0,H}\|
+\|p_{1,H}\|\|Mp_0\|+\|M p_{0,H}\|,
\qquad p_{j,H}=(I-P_R)p_j .
\]
This uses the contraction of \(P_e\) and \(\|p_j\|=1\). For the stated base-109 cells \(R>\max(r,t)\). The gamma modulus identity implies that the unnormalized Wilson weight on \(x\ge R\) is at most \(16\pi^3 x^5 e^{-2\pi x}/(1-e^{-2\pi(R-\max(r,t))})^4\). Normalize by \(2\pi\prod_{i<j}\Gamma(a_i+a_j)/\Gamma(4)\) for \((a_1,a_2,a_3,a_4)=(1+ir,1+it,1-it,1-ir)\) and bound \(|p_1(x)|\le(|d_0|+x^2)/b_0\). The remaining moments of \(x^k e^{-2\pi x}\) follow by integration by parts. Arb bounds the absolute compression change by \(1.393\times10^{-11}\) on the rectangle \((r,t)\in([411,413]/109)\times([474,476]/109)\) and by \(3.632\times10^{-9}\) at \((673,673)/109\). The magnitude of the compressed commutator read for \(2P_RP_eP_R\) exceeds \(7.7656\) and \(11.1888\), respectively, before scalar vertex weights. The heat multipliers commute with \(M\) and are invertible on the compact fibre, so they preserve noncommutation there. This fixes the first-pair operator that any incoming-label propagation must implement. Support-four recoupling and the signed history error remain open. [Gamma modulus identity](https://dlmf.nist.gov/5.4.E3) · Interval bounds ([archive reference 460](#research-archive-460)) · Executable ([archive reference 461](#research-archive-461))

#### Bound the alternating first-pair tail on the incoming-energy apertures

Use the normalized Wilson basis at fixed outer labels \(r,t\). Let \(J=D+B\) be multiplication by the incoming \(x^2\) in this basis, with diagonal \(D\), off-diagonal \(B\) and link magnitudes \(b_n\). Let \(P=\operatorname{diag}((-1)^n)\), the degree parity read by the sum of the base-109 digits. The two diagonal forms of the recurrence give
\[
L_n=2D_{nn}=(n+1)(n+2)+r^2+t^2,qquad
b_n\le \tfrac14((n+2)^2+r^2+t^2)\le L_{n+1}/4 .
\]
For the link bound, the normalization factor is below \(1/4\) and the square root of \([\,(n+2)^2+(r+t)^2\,][\,(n+2)^2+(r-t)^2\,]\) is bounded by their arithmetic mean. Wilson link conventions and commutator check ([archive reference 461](#research-archive-461))

For any positive integer \(N\), put \(q_n=\max(0,\min(1,(n-N)/N))\) and let \(W\) be the diagonal operator with \(w_n=q_n/L_n\). Since \(BP=-PB\), the anticommutator is
\[
J P W+P W J=P\,\operatorname{diag}(q_n)+P[W,B] .
\]
The identity holds on the polynomial core. Polynomials are also dense in the graph measure \((1+x^4)d\nu\) by the exponential-tail Fourier argument for Wilson completeness. The products \(JPW\) and \(PWJ\) extend boundedly by their tridiagonal row bounds, so the identity applies to the two compactly supported spectral packets in the pairing.

On the ramp, \(q_n/L_n\) increases up to \(2N\), and it decreases beyond that degree. Hence \(\|W\|=L_{2N}^{-1}\). For the off-diagonal difference, write
\[
w_{n+1}-w_n=\frac{q_{n+1}-q_n}{L_{n+1}}-\frac{2(n+2)q_n}{L_n L_{n+1}} .
\]
Both displayed fractions are nonnegative. After multiplication by \(b_n\), the first is at most \(1/(4N)\) and the second is at most \(q_n/[2(n+1)]\le1/(4N+2)\). Thus \(\|[W,B]\|\le1/(2N)\) by the two links in each row. If \(F,G\) have incoming apertures \(x\le R_F,R_G\), applying the identity in their pairing yields
\[
\left|\sum_n(-1)^n q_n\overline{(UF)_n}(UG)_n\right|
\le\left(\frac{R_F^2+R_G^2}{(2N+1)(2N+2)+r^2+t^2}+\frac1{2N}\right)\|F\|_\nu\|G\|_\nu .
\]
At \(C=28\) this upper norm bound is \(0.018535\) for \(N=109\), \(0.002028\) for \(N=436\), and \(4.32741\times10^{-5}\) for \(N=109^2\), uniformly in the outer labels. One cold and one full-corner incoming leg reduce the \(N=109\) error to \(0.011706\). The physical first-pair return can therefore use the exact identity term and the finite parity form with weights \((-1)^n(1-q_n)\). The tapered parity form has operator norm at most one, so adding the identity preserves positivity on a common aperture. These uniform interval charges cover the first pair with arbitrary square-integrable incoming profiles on the declared apertures. The higher-support crossed operators and the propagated incident read still need their own enclosures. Base-109 cutoff bounds and link checks ([archive reference 462](#research-archive-462))

#### Reduce four-support symmetrization to one crossed pair operator

On the ordered tensor of four weight-one support factors, let \(H\) be the subgroup that preserves the unordered pairing \(12|34\). Its eight elements come from the two within-pair swaps and exchange of the two pairs. Write \(P_H\) for its average, \(T_{ij}\) for permutation of factors \(i,j\), and \(P_4\) for the full Bose symmetrizer. The coset representatives \(1,(23),(24)\) give
\[
P_4=\tfrac13(I+T_{23}+T_{24})P_H .
\]
Since the image of \(P_4\) is \(H\)-invariant and \(T_{24}=T_{34}T_{23}T_{34}\), compression gives the exact identity
\[
P_4=\tfrac13(P_H+2R_4),\qquad R_4=P_HT_{23}P_H .
\]
The pair symmetrizer uses the even Wilson projector in each pair transform, followed by the pair-exchange projection. On the \(H\)-invariant subspace, the one remaining crossed operator satisfies \(R_4^2=(I+R_4)/2\). Its eigenvalue \(1\) retains the fully symmetric part, and eigenvalue \(-1/2\) is killed by \(P_4\). For a proposed continuum kernel \(\widetilde R_4\) in this basis, its operator error contributes \(2\|R_4-\widetilde R_4\|/3\) to the full symmetrizer error.

An exact rational check on the ordered product weights through degree eighteen agrees with the full symmetrizer on every pairing orbit. Lowering commutes with permutations and is onto the previous weight space in either invariant sector. Indeed, its adjoint is raising, whose squared norm exceeds the squared lowering norm by \(2\langle K_0\rangle>0\) on the positive discrete series. Differences of adjacent weight dimensions therefore count the lowest-weight multiplicities. The multiplicities at eigenvalues \(1,-1/2\) are \(3,3\) at degree six and \(12,18\) at degree eighteen. These identities hold on the full ordered tensor before restriction of internal energies. The actual crossed radial kernel and its energy approximation are the remaining four-support calculation. Exact orbit and multiplicity data ([archive reference 463](#research-archive-463)) · Rational orbit check ([archive reference 464](#research-archive-464))

The reduction extends to the support-six and support-eight sectors used in the odd controls. At support count \(2m\), let \(H_m\) preserve the default \(m\) pairs. Any new pairing forms alternating cycles with the default pairing. A shared pair counts as a cycle of length one in units of pairs. The cycle partition \(\lambda\) classifies the double cosets of \(H_m\). Relabeling the default pairs and choosing their endpoint orientations sends any pairing to any other with the same cycles. For multiplicities \(m_j\) of cycles with \(j\) pairs, there are
\[
N_\lambda=\frac{2^{m-\ell(\lambda)}m!}{\prod_j j^{m_j}m_j!}
\]
pairings in that class. Partition the \(m\) named default pairs into the cycle groups, then choose the cyclic order and orientation within each group. A group of \(j\) contributes \(2^{j-1}(j-1)!\) choices, counting each reversed traversal once. Sandwiching the symmetrizer by \(P_{H_m}\) therefore uses one compressed permutation per class with weight \(N_\lambda/(2m-1)!!\). At six particles the class counts are \(1,6,8\) out of 15, and at eight they are \(1,12,12,32,48\) out of 105. The exact matching enumeration checks these weights. This gives two crossed kernels at six supports and four at eight, besides the identity in each invariant sector. Matching counts and class weights ([archive reference 463](#research-archive-463))

#### Use scalar Gaussian moments for the next occupied return

Let \(d_j\) and \(l_j>0\) be the diagonal and link entries in the real Wilson recurrence \((d_j-x^2)P_j=l_jP_{j+1}+l_{j-1}P_{j-1}\). Define \(L_j=\prod_{k<j}l_k\), \(H_j=L_jP_j\), and \(\widetilde p_j=[p(J)e_0]_j/L_j\). The matrix acting on the divided coefficients has the same diagonal, lower link \(-1\), and upper link \(-l_j^2\). Every coefficient is a polynomial in \(s^2,t^2\), since \(d_j\) is affine and
\[
l_j^2=\kappa_{w,j}^2\left[\big((w+1+j)^2+s^2+t^2\big)^2-4s^2t^2\right]
\]
for an explicit rational \(\kappa_{w,j}^2\). The polynomials \(H_j\) use \(H_{j+1}=(d_j-x^2)H_j-l_{j-1}^2H_{j-1}\), starting with \(H_0=1\). The annihilation integrand contains \(P_j[p(J)e_0]_j=H_j\widetilde p_j\), so all the square-root links cancel. Wilson recurrence implementation ([archive reference 161](#research-archive-161))

The first right-field wavefunction times the following scalar factor is a support-one approximation for \(T_3(Y_0)\eta\) at every \(s,x\) in the corner:
\[
4k(s)-3+
\frac{2}{M^2}\int_0^R e^{-bt^2}G_1(t,x)\mu'(t)
\sum_{\substack{0\le j\le D_*\\j\ {\rm even}}}
H_j(s,t,x)\widetilde p_j(s,t)\,dt .
\]
The first term comes from the support-vacuum block of \(T_2\) and the subtraction of \(Y_0\eta\). For the integral, annihilation cancels the \(G_2^{1/2}\) in the second action and leaves a single Gaussian moment kernel. Applying \(2Y_0\) to the approximate second action amplifies its global \(L^2\) error by at most two. Thus the support-one approximation has full-domain \(L^2\) error below \(1.035\times10^{-12}\). The interval \([-2.343700758151054,-2.343700758151053]\) at \(s=1.74,\ x=4.5\) is a pointwise read of the approximation. Its error against the exact physical action is the separate global norm bound. The support-three creation component of \(T_3\) requires an additional action. Signed scalar integral and algebraic control ([archive reference 465](#research-archive-465))

The cancellation extends to a weight-\(w\) input proportional to
\[
e^{-bx^2/2}\sqrt{G_w(s,x)\mu'(x)}\,P(s^2,x^2)
\]
on the energy corner, with a spectator amplitude and a finite primary copy label. In the auxiliary creation measure the normalization is \(R_w=\Gamma(2w)G_{w+1}\). Creation is therefore the Wilson transform of \(q(x^2)P(s^2,x^2)\). For polynomial approximants the result on degree \(j\) is again a polynomial times \(e^{-bt^2/2}\sqrt{G_{w+1+j}(s,t)\mu'(t)}\). Indeed \(L_j\sqrt{G_{w+1}}\) is a constant multiple of \(\sqrt{G_{w+1+j}}\) by the gamma recursion. This relation also cancels \(L_j\) in the general adjoint. Annihilation reduces to scalar integrals of \(e^{-bt^2}G_1(t,x)\mu'(t)t^{2k}\) multiplying known polynomials in \(s^2,x^2\). Those scalar integrals are even and analytic in \(x\) on every closed substrip of \(|\operatorname{Im}x|<1\). Finite angular coefficients restore the chosen physical primary frame. [JT boundary field algebra](https://arxiv.org/html/2611.15452v1#S6.SS8) · Occupied coupling and symmetrization ([archive reference 50](#research-archive-50))

There is an error-controlled construction for higher creation steps even when the intermediate Gaussian has a sharp cutoff. For each finite \(w\), the normalized Wilson weights for \(s,t\in[0,R]\) are bounded by a common constant times \((1+x)^{4w+1}e^{-2\pi x}\). On the compact part this follows by continuity and positivity of the normalization. The tail follows from the gamma recursion. Polynomials in \(x^2\) are dense in the corresponding weighted \(L^2\) space. For a vector orthogonal to all even powers, extend its weighted density evenly to the real line. Its Fourier transform is analytic for \(|\operatorname{Im}z|<\pi\) by Cauchy–Schwarz. Every derivative at zero vanishes, so Fourier uniqueness gives the zero vector. Fit each finite energy monomial times \(q\) in this reference measure by a polynomial using its positive Gram. The reference Gram entries are factorial moments and the cutoff target entries are bounded scalar integrals. This gives a common, computable error across the Wilson fibres by orthogonality. The calculation above uses a sharper explicit Gaussian error for the first step. Higher creation steps need their own error allocation before forming the complete signed witness.

#### Enclose the first signal-sector action and its exact primary complement

The original cold-square formula also has a physical pointwise check. At cold spectator label \(1.74\) and outgoing active label \(1.5\), apply \(X_1\) to the exact two-pulse Alice packet by integrating the hot occupied Wilson kernel over all the active labels through \(\sqrt{420}\). The first nine complex amplitudes are enclosed in the physical primary frame. On each hot panel a separate analytic Gauss bound uses a rectangle enclosing the parameter-two Bernstein ellipse. [Exact Alice packet](#physical-alice-preparation) · Executable ([archive reference 466](#research-archive-466))

For this transition the signal and support quanta are distinguishable. At fixed output labels the auxiliary Wilson strengths therefore give the physical squared mass after summing degrees. If \(a_s(x)\) is the flat Alice input slice, normalized Wilson orthogonality gives the total
\[
\frac{1}{4 M^2}\int |a_s(x)|^2 e^{-0.075(x^2+y^2)}G_1(y,x)\,\frac{d\mu(y)}{dy}\,dx .
\]
The Wilson measure cancels the extra incoming gamma factor. The pointwise mass lies in \([6.084541445099470,6.084541445099472]\times10^{-11}\). Subtracting the resolved positive masses leaves about \(16.85\%\) above degree eight, \(0.08625\%\) above 108 and at most \(0.01266\%\) above 216. The last absolute upper bound is \(7.702\times10^{-15}\) in pointwise squared mass. Construct the energy endpoints after loading the polar frame so its lower working precision does not widen the high-degree recurrence. The fixed-label result checks the physical angular tail on this Alice fibre. Integrating over the exterior energy labels is a separate part of the history certificate. Parseval identity ([archive reference 50](#research-archive-50)) · Enclosed amplitudes and degree complements ([archive reference 467](#research-archive-467))

### Bound the direct radial transport outside the integration domain

On support vacuum the scalar radial term gives \(\|A\|<0.690500\) for \(A=PK_1P\). This follows from the right energy Schur bound, the radial multiplier norm \(1/2\), and \(|g|\) times the enclosed opening duration. Reflection puts the full exterior heat on either axis. If \(E_T\) projects onto both spectral labels below \(T\), splitting its complement into the disjoint large-left and remaining large-right parts gives

\[
\|(1-E_T)A\|\le\sqrt2(0.690500)e^{-0.45T^2/12}.
\]

Write this bound as \(\ell_T\), and let \(a_T,b_T\) bound the norms of the two support-vacuum discrepancies outside \(E_T\). The physical high parts are bounded by the high-output field gain times the sum of the Alice or Bob gate angles. The frozen high parts are exact sums of squared cardinal coefficients because the selected cutoffs are recorded panel boundaries. Use the same two Duhamel substitutions for the \(E_T\)-to-\(E_T\) propagator, one insertion for the off-diagonal blocks, and integrate the derivative of the exterior-to-exterior block after removing the identity. For the normalized difference pairing this gives the tail

\[
\frac{\ell_T^2}{4}\|\delta a\|\|\delta b\|
+\frac{\ell_T}{2}
\left(a_T\|\delta b\|+\|\delta a\|b_T+a_Tb_T\right).
\]

The certified cost is below \(9.387\times10^{-7}\) at \(T=13\), and below \(1.506\times10^{-11}\) at \(T=18\). Truncating the radial multiplier at \(u=17\) adds less than \(2.577\times10^{-17}\) in the normalized pairing by unitarity and Duhamel. The unitary integral Taylor remainder bounds the cost of replacing the remaining exact direct propagator by a degree-six polynomial by \(8.084\times10^{-8}\). The direct signed contribution consequently reduces to six powers of the truncated physical radial generator, together with the identity cancellation already proved. The enclosed cutoffs and time remainder do not charge the return through occupied support. Continuum tail and time certificate ([archive reference 30](#research-archive-30)) · Executable ([archive reference 468](#research-archive-468))

Skew-adjointness gives \(\langle A^k a,b\rangle=(-1)^j\langle A^{k-j}a,A^j b\rangle\). With \(j=\lfloor k/2\rfloor\), two chains of three actions suffice for the six moments. A two-node mechanics check agrees between two allocations of the powers within \(1.37\times10^{-24}\) and between the six-term result and the sampled full evolution within \(1.61\times10^{-16}\). These are finite implementation checks on the compact radial calculation. The six physical energy moments still need their own enclosures. Compact two-chain executable ([archive reference 469](#research-archive-469))

The first moment has a signed density in the two right labels and the radial coordinate. Each factor is a single left-energy integral against the physical regular wave. As a control, integrate both left axes up to 13 at right labels \(1.74\) and \(4.1\) and radius \(0.75\). The phase-rotated normalized real density lies in \([-1.755238,-1.755203]\times10^{-9}\). This encloses both left integrals. The two right labels and radius still have to be integrated before this can contribute a signed first-moment interval. Continuum density receipt ([archive reference 470](#research-archive-470)) · [Exterior spectral analyticity](jt-virtual-return-fusion.md#control-the-radial-wave-in-exterior-energy-quadrature)

The 54-node compact replay gives a signed tick-eight direct contribution of \(-7.9958556\times10^{-12}\). The two arrangements of the moments agree within \(9.44\times10^{-26}\) and the six-power approximation differs from its finite full evolution by \(2.32\times10^{-18}\). Separate Arb calculations enclose the Alice and Bob endpoint fibres at radii \(0.75\) and \(2.5\) using their respective fixed right labels \(1.74\) and \(4.1\). These close four hot or cold energy integrals at fixed coordinates. 54-node replay ([archive reference 471](#research-archive-471)) · Alice intervals ([archive reference 472](#research-archive-472)) · Bob intervals ([archive reference 473](#research-archive-473))

### Bound all direct radial powers with two positive forms

Let \(a=PE_{13}\delta a\) and \(b=PE_{13}\delta b\), with \(P\) selecting support vacuum. Remove the part of each archived packet outside its own physical aperture. Orthogonality of the exact panel cardinals bounds those discarded norms by \(3.030\times10^{-17}\) for Alice and \(5.900\times10^{-18}\) for Bob. Since \(\|e^A-I\|\le\|A\|\), this removal costs at most \(9.983\times10^{-19}\) in coherence. The earlier spectral tail above 13 costs \(9.387\times10^{-7}\). Exact endpoint and tail charges ([archive reference 44](#research-archive-44))

For the compressed physical generator write \(A=iH\), where \(H=|g|A_{\rm switch}E_{13}PDP E_{13}\) is positive. The two exterior heat factors in \(D\) are adjoints of each other and \(e^{-\ell}\) is positive. Define \(e_a=\langle a,Ha\rangle\) and \(e_b=\langle b,Hb\rangle\). The spectral multiplier \((e^{ix}-1)/x\), continued at zero, has modulus at most one for real \(x\). Factor \(e^{iH}-I\) through \(H^{1/2}\) on both sides. The all-orders error obeys

\[
\tfrac12\big|\langle(e^{iH}-I)a,b\rangle\big|\le\tfrac12\sqrt{e_a e_b}.
\]

If the signed first-order term is enclosed separately, the multiplier \((e^{ix}-1-ix)/x^2\) has modulus at most \(1/2\). Factoring through \(H\) then gives

\[
\tfrac12\big|\langle(e^{iH}-I-iH)a,b\rangle\big|
 \le\tfrac14\|Ha\|\|Hb\|
 \le\tfrac{\|H\|}{4}\sqrt{e_a e_b}.
\]

Both bounds hold at every witness phase.

Reflect Bob's spectral coordinates so that each diagonal uses a cold spectator \(s\) and hot active label \(r\). Let \(c=\sqrt{6.96}\), \(r_0=\sqrt{8.64}\), and \(m(u)=1/(2\cosh^2u)\). For either endpoint \(x\), define its heated radial fibre by

\[
F_x(s,u)=\int_{r_0}^{13}Y_{r,s}(u)e^{-0.0375r^2}x(s,r)\,dr .
\]

The remaining spectator kernel is \(K(s,t)=\sqrt{\mu'(s)\mu'(t)}\,G_1(s,t)e^{-0.0375(s^2+t^2)}/2\). It is symmetric and pointwise nonnegative. Set \(W(s)=\int_0^cK(s,t)\,dt\). The inequality \(2|\overline{F_x(s,u)}F_x(t,u)|\le |F_x(s,u)|^2+|F_x(t,u)|^2\) bounds the diagonal by

\[
e_x\le |g|A_{\rm switch}\int_0^c W(s)\left(\int_0^5m(u)|F_x(s,u)|^2\,du\right)ds
 + |g|A_{\rm switch}\sup_{[0,c]}W\,m(5)e^{-0.075r_0^2}\|x\|^2 .
\]

The second term follows from radial unitarity and the active heat bound on the aperture. Arb cell bounds give \(W\) upper bounds \(0.2940,0.9827,1.5411,1.5126\) on the four cold panels. The radius tails in Alice and Bob's positive forms are below \(3.850\times10^{-6}\) and \(4.974\times10^{-8}\), respectively. These radius charges enter the positive forms before taking the geometric mean. Row integral and radial tail executable ([archive reference 474](#research-archive-474)) · Continuum charges and finite diagonal controls ([archive reference 44](#research-archive-44))

The radial quadrature uses the analytic hot-energy ellipse for each fibre value, followed by the radial ODE ellipse for the product \(m F_x F_x^\#\), where \(F_x^\#(z)=\overline{F_x(\bar z)}\). An independent inverse-\(\sinh^2u\) chart evaluates the same regular wave above \(u=1.2\). For \(p=\sinh^2u\) and

\[
C_a=\frac{\Gamma(-2ir)}{\Gamma(1+i(s-r))\Gamma(1-i(s+r))},
\]

the connection formula gives two terms that become conjugates after multiplication by the common radial phase. The gamma modulus identity gives \(N|C_a|=1/(2\sqrt\pi)\) for the flat normalization \(N\). The wave is then

\[
Y_{r,s}(u)=\frac{2}{\sqrt\pi}(1+1/p)^{1/4}
\operatorname{Re}\!\left[
\frac{C_a}{|C_a|}p^{-ir}(1+1/p)^{is}
\,{}_2F_1(1+i(s+r),\,i(s+r);\,1+2ir;\,-1/p)\right].
\]

The two wave charts overlap at all 60 tested points spanning \(u=1.2\) through \(17\). At cold label \(s=1.74\), integration over \(u\in[0.82,1.07]\) gives Alice's radial mass in \([3.5553264825,3.5553266586]\times10^{-6}\) and Bob's in \([3.4456336122,3.4456336198]\times10^{-8}\), with the full hot integration on \([r_0,13]\). Over the entire radius interval \([0,5]\), the respective intervals are \([3.1636112185,3.1636113931]\times10^{-5}\) and \([2.3249492086,2.3249492153]\times10^{-7}\). [Connection and Euler transformations](https://dlmf.nist.gov/15.8#E2) · Ball quadrature executable ([archive reference 475](#research-archive-475)) · Slab certificate ([archive reference 476](#research-archive-476)) · Full fixed-label receipt ([archive reference 477](#research-archive-477))

The four-node native control estimates the exact-kernel diagonals at \(7.1590\times10^{-5}\) and \(7.5827\times10^{-7}\). With the \(W\) bound, the finite compact estimates are \(2.2136\times10^{-4}\) and \(3.3066\times10^{-6}\). These give a charge near \(1.47\times10^{-5}\) with the certified apertures and tails. The signed first moment or a tighter kernel estimate could reduce this charge. Refining to 64 intervals per cold panel tightens the four certified row bounds to \(0.2396,0.7852,1.2234,1.2227\). The certified radius tails drop to \(3.057\times10^{-6}\) and \(3.949\times10^{-8}\). Combining these values with the same four-node compact diagnostic gives \(1.190\times10^{-5}\) for the direct transport, below the original margin of \(1.445\times10^{-5}\) on this finite control. Refined rows and diagnostic ([archive reference 478](#research-archive-478)) Finite diagonal controls ([archive reference 44](#research-archive-44))

The cold quadrature has analytic error bounds on 23 cells across the original aperture. For the outer ellipse the cold seed extends by its original length and Bessel integral. Bound the cosine in the integrand by \(\exp(t/2)\), where \(t\) is the Bessel time. With the substitution \(y=e^{t-\ell/2}\) and a Gaussian moment in \(\ell\), the unnormalized transform is bounded in modulus by \(2\pi\sigma e^{\ell_0/4+\sigma^2/32}\), where \(\sigma=0.58\) and \(\ell_0=1.65\). A Bernstein ellipse of parameter four fits inside the cold-strip dispersion gap. Integrating the beta taper's derivative away from its real band and using two Gaussian polynomial maxima for the hot kernel bounds the exact gate moments on this ellipse. At a cold-cell quadrature error budget of \(10^{-10}\), this lowers the orders from 139–148 to 68–69 when integrating the full radius range. The first complete three-coordinate cell integrates \(s\in[1.7,109/60]\), \(r\in[r_0,13]\) and \(u\in[0.82,1.07]\). The two unweighted positive masses lie in \([4.47722,4.47818]\times10^{-7}\) and \([5.91564,5.91613]\times10^{-9}\) with orders \(66,48,24\) in \(s,r,u\). The full compact sums and the occupied return still need numerical enclosures. Three-coordinate cell data ([archive reference 479](#research-archive-479)) Cold-cell executable ([archive reference 480](#research-archive-480)) · [Occupied return identity](#replace-the-physical-bob-terminal-on-support-vacuum)

The compact grid now has all 23 radial slabs on cold cells 13–17, and the first two already recorded middle slabs on cell 20. The combined coverage is 117 of 529 cells. Each enclosed cell includes the full hot integral and its analytic quadrature error. The coverage check will combine the compact bounds with the exterior charges when the grid is complete. Current compact coverage ([archive reference 481](#research-archive-481)) · Cell 15 detail ([archive reference 482](#research-archive-482))

At the cold-energy edges, unitarity of the radial transform supplies a bound through all radii without evaluating a wave. For each fixed \(s\),
\[
\int_0^5m(u)|F_x(s,u)|^2\,du
\le \tfrac12\int_{\sqrt{8.64}}^{13} e^{-0.075r^2}|x(s,r)|^2\,dr .
\]
The right side uses the same exact hot profiles and the same analytic cold extension, with the radial wave removed. Its nonnegative value bounds the compact radial mass. At the two highest cold cells, the unweighted Alice bounds are \(3.071\times10^{-8}\) and \(2.003\times10^{-8}\), and Bob's are \(1.060\times10^{-10}\) and \(1.509\times10^{-10}\). This approach also gives a conservative fallback for the central cold cells. Highest cold cells ([archive reference 483](#research-archive-483)) · Final cold cell ([archive reference 484](#research-archive-484))

Combining the direct radial integrals and the Parseval fallback gives a first certified bound on all 529 compact cells. The assembler uses separate outward row bounds on each cold subcell. With the radial and spectral charges included, the direct term is at most \(3.39454\times10^{-5}\) in modulus. This exceeds the full current witness budget. The central cells 6–10 account for most of the excess in the Parseval energies and are being evaluated with the sharper radial integrals. First full-domain certificate and cell manifest ([archive reference 485](#research-archive-485))

The heat tail can also enter the positive form directly. After the aperture projection, only the active hot label can lie above 13. With \(a_>\) and \(b_>\) the two active tails, radial unitarity and the cold Schur bound give
\[
\|H^{1/2}x_>\|\le
\left(\frac{|g|A_{\rm switch}\sup W}{2}\right)^{1/2}
e^{-0.0375(13)^2}\,\|x_>\|,
\qquad x\in\{a,b\}.
\]
The two right-hand sides are bounded by \(1.321\times10^{-5}\) and \(1.986\times10^{-6}\), respectively. Apply the triangle inequality to \(H^{1/2}x\) before the geometric-mean transport bound. With the first complete compact energies, this gives \(3.30484\times10^{-5}\) for the full direct term, including the aperture charge. Direct positive-tail certificate ([archive reference 486](#research-archive-486))

The five central Parseval estimates have now been replaced by full radial enclosures. The compact energies are below \(9.508\times10^{-5}\) and \(1.526\times10^{-6}\). With the radius, active heat and aperture charges included, the full direct term is below \(6.215\times10^{-6}\) in modulus. This certifies the direct support-vacuum contribution for the physical C35 endpoint mismatch. Under the original uniform threshold it leaves \(8.2326\times10^{-6}\) for the occupied return and the remaining signed opening corrections. Full direct certificate and selected cells ([archive reference 487](#research-archive-487))

Let \(E_a,E_b\) bound the two positive energies, including their radial tails, and let \(R_{\rm other}\) bound the remaining loaded-history corrections. A sufficient check using the state-dependent dark port is

\[
R_{\rm other}+\tfrac12\sqrt{E_a E_b}+9.387\times10^{-7}
   < 2.7018\times10^{-5}-1.766\times10^{-5}\epsilon_0 .
\]

The \(9.387\times10^{-7}\) bounds the combined spectral and aperture charges at \(T=13\). The same check can use the signed first-order bound plus \(\|H\|\sqrt{E_aE_b}/4\) in place of the positive all-orders term. [Dark-port threshold](#integrate-the-dark-port-on-the-frozen-vacuum)

### Resolve the support-two signed opening contribution

For the one-signal opening term into support two, move the last creation onto the adjoint. In the intermediate \((1,1)\) occupation the attached degree-eight histories give exactly nine primary channels. Integrate the right creation and left annihilation against their actual Gaussian cardinals, then contract the exact sinc time matrix above. Evaluate the other order with the axes exchanged and the angular factors conjugated. At the intermediate labels \((3.2,4.1)\), the real density from right creation followed by left creation has an even-degree part near \(1.6778320802\times10^{-5}\) and an odd-degree part near \(-1.6006375509\times10^{-5}\). The two terms nearly cancel. The component intervals are narrower than \(3.29\times10^{-16}\). Sharing the validated Gauss nodes between the Wilson degrees and cardinals recovers all 36 real intervals from the independent adaptive calculation. Physical pair-creation fibre and cross-check ([archive reference 488](#research-archive-488)) · Shared Wilson quadrature ([archive reference 489](#research-archive-489))

The two intermediate labels for this pair term can be cut at \(18\) for an absolute charge below \(6.038\times10^{-11}\). For the right-then-left order, the region with large left label pairs the high-input restriction of left creation with the left spectator tail of the forward history. The region with large right label pairs the high-output restriction of right creation with the right spectator tail of the adjoint history. Cauchy–Schwarz in the spectral labels and time gives the bounds after Parseval. The time norms use the saved Ritz frequencies and exact panel projection. Swap the axes for the other order and add the two bounds. The more aggressive cutoff at \(13\) costs at most \(3.360\times10^{-6}\) for this pair term. The physical enclosure inside the smaller square and the norms of the higher-support residuals remain to be calculated. Spectral-tail certificate ([archive reference 490](#research-archive-490)) · Positive time norm executable ([archive reference 491](#research-archive-491))

## Native joint refinement and support return

The joint refinement raises energy nodes from 22 to 33 and primary degree from eight to ten with support cap four fixed. The full target one-signal solve runs after the signed prediction. Both use \(C=48\) and the archived aperture.

| Term | Tick-eight contribution |
| --- | ---: |
| Trial | \(4.2296974\times10^{-5}\) |
| Bob endpoint | \(-5.5988304\times10^{-6}\) |
| Vacuum history | \(-5.6771129\times10^{-6}\) |
| Alice endpoint | \(-6.9591247\times10^{-6}\) |
| One-signal opening | \(+1.1558747\times10^{-5}\) |
| Signed prediction | \(3.5620653\times10^{-5}\) |

The complex prediction matches direct propagation within \(9.54\times10^{-18}\). Golden restoration changes the complex time contraction by \(3.10\times10^{-17}\). The lifted forward history has integrated target defect \(0.2930\), and the target adjoint has integrated native time defect \(4.67\times10^{-15}\). The signed correction stays precise within the target regulator despite the large forward defect. The support-two term dominates the positive opening correction in the joint refinement. The first run integrated the adjoint norm with the forward clock origin. Repeating it with the terminal origin leaves the signed correction unchanged. Joint refinement with terminal clock ([archive reference 492](#research-archive-492)) · Initial raw run ([archive reference 493](#research-archive-493)) · Small direct control ([archive reference 494](#research-archive-494))

Holding energy nodes and degree fixed while increasing support cap from four to eight gives a different error structure. The vacuum endpoint contributes \(-2.351\times10^{-7}\) at tick eight and the one-signal opening contributes \(-4.273\times10^{-9}\). The one-signal correction enters through shell six. Shell eight has zero forward residual because one action raises support count by at most two. Shell eight can still affect the dual propagated through the larger opening. The signed prediction \(4.2057637230\times10^{-5}\) reproduces the archived support-eight native value within \(1.50\times10^{-16}\) in the real projection. Support interface test with terminal clock ([archive reference 495](#research-archive-495)) · Initial raw run ([archive reference 496](#research-archive-496)) · Independent support-eight endpoint ([archive reference 497](#research-archive-497))

## C35 native refinement of the loaded correction

Keep the base-109 aperture, support cap four, drive and tick fixed. Lift a 33-node degree-eight forward history to the 44-node degree-ten receiver and solve the target adjoint. The signed transfer gives \(3.773965338888\times10^{-5}\) at tick eight and agrees in complex coherence with direct native propagation within \(5.54\times10^{-18}\). The two-digit golden inverse recovers the complex correction within \(1.91\times10^{-17}\). The opening contributes \(+8.521\times10^{-6}\), led by support two, and the vacuum endpoint contributes \(-7.154\times10^{-6}\). Within this finite target, the forward residual integral is \(0.25768\) while the matched target adjoint residual integral is \(4.66\times10^{-15}\). The signed transfer uses the latter small residual to control the estimated error of the correction on that regulator. C35 matched native endpoint ([archive reference 498](#research-archive-498))

Holding both histories fixed, the first pair-creation contribution moves from \(+3.10179446\times10^{-5}\) on 44 energy nodes to \(+3.10094787\times10^{-5}\) on 66. The odd intermediate primaries alone give about \(-3.09487\times10^{-5}\) on the finer grid. This follows the finite eleven-channel selection rule for the degree-ten bra. The full continuum error budget also needs the outer spectral action, positive residual norms into other outputs, and Bob's endpoint error. The exact radial fusion removes the infinite intermediate primary sum from the signed number-preserving complement. Fixed pair and parity rows ([archive reference 498](#research-archive-498)) · [Exact mixed-product reduction](jt-virtual-return-fusion.md)

### Error target for the continuum sign

The corrected continuum surrogate ledger, the 44-node replay above, and the independent 55-node degree-eight replay use the same archived aperture. The comparisons below use $C=35$ and phase tick eight. The sufficient continuum-surrogate lower bound is $1.9203538841\times10^{-5}$, with the known surrogate charges already included. The two finite projections are $3.7739653389\times10^{-5}$ and $3.5239060055\times10^{-5}$. Their distances above the continuum threshold are $1.8536114548\times10^{-5}$ and $1.6035521214\times10^{-5}$. A continuum estimate centered on either value needs its own one-sided absolute error below the corresponding distance. Corrected scalar ledger ([archive reference 499](#research-archive-499)) · 44-node record ([archive reference 498](#research-archive-498)) · 55-node record ([archive reference 500](#research-archive-500))

For the signed transfer, let $R_f$ bound the sum of the launch mismatch and the integrated forward defect in the physical surrogate. Let $\eta_z$ bound the target adjoint error in supremum norm, including the terminal Bob and vacuum errors, and let $\eta_{\rm forms}$ bound the other signed form and endpoint evaluation errors. The preceding residual identity gives a sufficient inequality at tick eight,

$$
\widehat p_8-\eta_{\rm forms}-\tfrac12 R_f\eta_z>1.9203538841\times10^{-5}.
$$

For scale, if the continuum-centered estimate stays at the 44-node value and an independent continuum enclosure gives $R_f\le0.26$, the margin can cover $\eta_{\rm forms}\le9.26\times10^{-6}$ and $\eta_z\le7.12\times10^{-5}$ simultaneously. The finite run's defect of $0.25768$ motivates the trial budget. The required bounds must include the occupied field actions and transitions outside the trial history's primary support on both sides of the pairing. Occupied action and primary selection ([archive reference 296](#research-archive-296)) · [Exact radial reduction on the fixed histories](jt-virtual-return-fusion.md)

### Cross the two finite refinements

The adjoint charge can be localized to the source of the residual. For orthogonal support-shell projections \(P_k\), put \(R_k=\|P_k(a_*-f(0))\|+\int_0^1\|P_kr(t)\|dt\) and \(\eta_k=\sup_t\|P_k(z(t)-\widetilde z(t))\|\). Orthogonality in the overlap identity gives \(\tfrac12\sum_kR_k\eta_k\) in place of \(R_f\eta_z/2\). An \(M\)-supported trial with at most one pair creation per generator action has no forward residual above \(M+2\) in support occupation. If the exact tail convolution is used, the reconstructed residual lives entirely in the retained space. These statements restrict where a projected adjoint error must be estimated. Evolution into higher support can still change those projected errors, which must be bounded by the adjoint dynamics or its interface kernel. The certified 81-pair tail applies outside the large surrogate. It does not need to be repriced as if it were the smaller trial cutoff. Support-interface equations ([archive reference 501](#research-archive-501)) · Corrected scalar ledger ([archive reference 499](#research-archive-499))

The new C35 holdout keeps the aperture, heat, drive, and support cap four fixed. It uses 55 energy nodes at primary degree ten, with the interval-enclosed switch integral rounded to binary64. The tick-eight projection is $3.7452135324\times10^{-5}$. Forward propagation and Bob's independent backward pullback agree within $2.79\times10^{-16}$ in complex coherence. At fixed 55-node quadrature and switch integral the degree-eight to degree-ten change is $+2.21308\times10^{-6}$. Compared with the archived 44-node degree-ten endpoint, which used the earlier switch quadrature, the shift is $-2.87518\times10^{-7}$. The new finite center leaves a continuum error margin of $1.82486\times10^{-5}$. New crossed replay ([archive reference 502](#research-archive-502)) · Matched degree-eight control ([archive reference 500](#research-archive-500))

The separate terminal experiment compares $B_{55}^\dagger u_{0,55}$ with the isometric lift of $B_{44}^\dagger u_{0,44}$ using the same enclosed switch integral at both resolutions. The terminal difference is $0.0141654$ in norm. The support-zero, two, and four norms are $0.0141309$, $0.0009558$, and $0.0002520$. Support zero accounts for 99.5% of the squared difference. The 55-node backward state norm agrees with the crossed replay's Bob pullback to $1.7\times10^{-15}$. The discrepancy is about 199 times the illustrative uniform adjoint budget. This makes the support-vacuum part of Bob's terminal correction the first target for a signed physical enclosure. The discrepancy measures a finite-grid transfer and the continuum entanglement sign still requires the physical endpoint and loaded residual bounds. Terminal comparison ([archive reference 503](#research-archive-503)) · Executable ([archive reference 504](#research-archive-504))

### Enclose the signed support-vacuum endpoint

On the support-vacuum sector Bob's three rotating gates preserve the opposite-boundary label $s$. At fixed $s$, write $v_j(s,x)=K(s,x)e^{it_j(E_x-E_s-.74)}$, where $K$ is the heat-weighted real one-signal field with both energy tapers. The incoming label satisfies $E_s\le0.58$ and the outgoing label satisfies $0.72\le E_x\le C$. Bob's reverse pass starts with one excited port amplitude and zero emitted field. It stays in the span of that port and $v_0,v_1,v_2$. Write the field as $\sum b_i v_i$, let $a$ be the excited-port amplitude, and put $G_{ji}=\langle v_j,v_i\rangle$, $m=G_{jj}$, $d_j=(Gb)_j$. For reverse gate $j$, use the creation coefficient $w_j$ after extracting the carrier into $v_j$, and put $u_j=|w_j|\sqrt m$. The exact update is

$$
\begin{aligned}
a'&=a\cos u_j+i\overline{w_j}\operatorname{sinc}(u_j)d_j,\\
b'_j&=b_j+iw_j\operatorname{sinc}(u_j)a
      -\tfrac12|w_j|^2\operatorname{sinc}^2(u_j/2)d_j.
\end{aligned}
$$

The other coefficients are fixed. This is the rank-one adjoint rotation on the normalized field $v_j/\sqrt m$, extended continuously through $m=0$. The times are equally spaced, so $G$ has one common real mass and two complex off-diagonal values. The continuum $G$ uses the same separated high-band density as Alice's two-pulse integral. The $\varphi^4$ positive 109-point quadrature gives a uniform inner Gram error below $3.663\times10^{-37}$. To transfer it to the physical output field, use $|G_{ji}|\le45$ and $|w_j|\le0.1$. Each $1+3$ coefficient update has induced $\ell_1$ norm below 6 and its difference under an entrywise Gram error $\delta$ has norm below $\delta$. Bounds on the derivatives of $\cos(a\sqrt m)$, $\operatorname{sinc}(a\sqrt m)$ and $(\cos(a\sqrt m)-1)/m$ are $a^2/2,a^2/6,a^4/24$ for $a=|w_j|$. A three-step telescope followed by projection into the emitted field gives an operator error below $725\delta$, or $2.656\times10^{-34}$ for the exact inner node sums. Rank-one implementation ([archive reference 505](#research-archive-505)) · Uniform Gram budget ([archive reference 506](#research-archive-506))

On the 33-node regulator the three-mode reduction reproduces Bob's native vacuum pullback to $1.468\times10^{-15}$ in norm. Freeze the numerical vacuum endpoint and the one-signal endpoint of the archived forward tape as piecewise quadratic functions in the flat spectral measure. Their original Gauss samples specify the coefficients. Composite 81, 109 and 110 cosine rules and an independent 40-point-per-panel Gauss rule agree on the fixed functions within $4\times10^{-20}$ in complex coherence. The 109 solver recovers the four complex low-band contributions and their tick-eight and tick-35 reads. Native and golden holdouts ([archive reference 507](#research-archive-507)) · Frozen trial arrays ([archive reference 508](#research-archive-508))

The signed form has a separate interval calculation. Evaluate the three-mode update and the complex overlap at positive 109-point cosine nodes in Arb. In each tensor step continue only the integrated variable to a $\varphi^2$ ellipse. The low-energy panels have width at most $1/8$. The high taper panels have width at most $1/4$, and the remaining high panels have width at most two. On an ellipse of panel width $w$, the real extension is $w/4$ and the imaginary half-height is $w\sqrt5/4$. The real part of $x$ stays above the real part of $s$. The separated gamma quotient is therefore zero-free and its square root has an analytic branch continuous from the positive real kernel. The program verifies kernel magnitude bounds 20 and 150 in the two continuations using the heat factor and the beta-polynomial derivative. Extending the conjugated field uses conjugated coefficients and reversed phases. For the low-label continuation the Gram entries have modulus below $10^4$, and the coefficient update has total $\ell_1$ norm below $10^{10}$. The trial envelopes use the three quadratic cardinal functions and the original flat nodal magnitudes. The alias-moment factor is $1.126\times10^{-26}$ per unit panel width, obtained from the exact cosine fold and the Chebyshev integrals. Validated tensor implementation ([archive reference 509](#research-archive-509)) · Alias moment theorem ([archive reference 41](#research-archive-41))

At tick eight the resulting enclosure is $[2.6203099848,\,2.6222834338]\times10^{-5}$ with outward-rounded endpoints in the artifact. The inner Gram, outgoing signed integral, and incoming signed integral charge at most $8.262\times10^{-16}$, $2.216\times10^{-11}$ and $9.846\times10^{-9}$ respectively. This is the exact physical Bob support-vacuum block **on the frozen trial functions**. Thus in the full surrogate, the signed difference from the exact vacuum endpoint plus all occupied-sector contributions may be as low as about $-6.9996\times10^{-6}$ before the sufficient continuum threshold is reached. Their lower bound requires the loaded histories and the physical occupied lab actions. Signed interval and component budgets ([archive reference 510](#research-archive-510))

## Isolate the local Bob commutator at every opening strength

Keep the exact rotating continuum model. Let \(X_{L,j},X_{R,j}\) be the two heat-regularized support fields restricted to signal number \(j=0,1\). Let \(B\) be Bob's full chronological absorption block. By opposite-boundary locality \(BX_{L,1}=X_{L,0}B\). In the full physical model the two support fields commute, so \(K_j=-igA X_{L,j}X_{R,j}\), where \(A\) is the opening area. The same factorization holds on the common exact energy corner since the two side-specific energy projections commute and each left field commutes with the right projection and conversely. If support occupation is further capped, apply the support compression to the whole product. Bob preserves support count, so it intertwines those support projections and the following difference retains the same form after compression.

For \(u_1(t)=e^{tK_1}A_{01}\eta\), \(u_0(t)=e^{tK_0}\eta\), and \(c_R(t)=\langle B u_1(t),u_0(t)\rangle/2\), skew-adjointness yields the exact difference:

$$
\begin{aligned}
2[c_R(1)-c_R(0)]&=\int_0^1\langle (BK_1-K_0B)u_1(t),u_0(t)\rangle\,dt,\\
BK_1-K_0B&=-igA\,X_{L,0}(B X_{R,1}-X_{R,0}B).
\end{aligned}
$$

The source-off rotating coherence vanishes in the full physical continuum by locality. A finite numerical regulator can have a nonzero source-off value and its own induced commutator. Hold that value in the finite comparison. The integrated identity gives the entire opening response and does not expand in \(g\). Bob's right-side commutator can be split over his three gates. For a single gate with skew generator \(J\), its term is \([e^J,X_R]=\int_0^1 e^{(1-s)J}[J,X_R]e^{sJ}ds\), obtained by differentiating \(e^{(1-s)J}X_Re^{sJ}\). The product rule then charges each local commutator with the other two gates as unitary factors. This identifies the continuum form to enclose using the actual left-field actions and Bob's occupied first and third words. Separate absolute bounds on the two full opening terms throw away their exact common contribution. The loaded forward and vacuum histories still have to be enclosed to use this form for the entanglement sign. [Opposite-boundary commutation and leading response](jt-causal-receiver-convergence.md#define-the-receiver-by-bounded-local-boundary-gates) · [Exact energy-corner product](jt-virtual-return-fusion.md#the-mixed-product-on-the-energy-corner)

On a small native regulator the two legs can be weighted by the difference of their generator eigenvalues before time integration. The replay verifies the resulting signed integral against the change in the two directly evaluated endpoints and independently checks its derivative with the native opening action and Bob pullback. It tests the algebra of the new read on the actual receiver path. Native check ([archive reference 511](#research-archive-511)) · Replay data ([archive reference 512](#research-archive-512))

## Physical Alice preparation

On support vacuum and \(Q=1\), each Alice rotation at fixed right spectral label \(s\) couples one excited vacuum amplitude to one high-band vector \(v_j(s,x)\). The two pulse angles have equal magnitude \(a=0.195e^{-1/2}\). For \(E_x=x^2/12\), the vector is

$$
v_j(s,x)=\tfrac12 l(s)h(x)e^{-.45(E_s+E_x)}
 \sqrt{G_1(x,s)\mu'(x)}\,e^{iT_j(E_x-E_s-.74)}.
$$

Here \(l,h\) are the low and high beta apertures with the same physical cutoffs as the native lab. Put \(m=\|v_j\|^2\), \(w=\langle v_1,v_0\rangle\), \(u=a\sqrt m\), and use the continuously extended coefficient \(b=-a^2\operatorname{sinc}^2(u/2)/2\). Two rank-one rotations applied to the cold packet \(\eta(s)\) give the physical one-signal launch

$$
A_{01}\eta(s,x)=-ia\operatorname{sinc}(u)\,\eta(s)
\big[v_0(s,x)+(\cos u+bw)v_1(s,x)\big].
$$

The two moments use the exact \(\Gamma_1\) quotient. Its denominator is \((1-e^{-2\pi(x+s)})(1-e^{-2\pi(x-s)})\). For real \(s\) in the cold band, all outgoing quadrature ellipses stay in \(\Re x>s\). The finite 109-rule of radius \(\varphi^4\) integrates both scalar moments uniformly in \(s\), with errors below \(8.37\times10^{-38}\) for \(m\) and \(9.93\times10^{-38}\) for \(w\). The complex exponential is kept in the overlap. The bounds \(|\partial_m\cos u|\le a^2/2\), \(|\partial_m\operatorname{sinc}(u)|\le a^2/6\), \(|\partial_m b|\le a^4/24\), and \(|w|\le k_L^2\) propagate the moment error into the emission. Including the cold-seed enclosure gives a state radius below \(5.397\times10^{-18}\). This is a continuum function given by finite moment sums and the explicit emission kernel. On the identical native mesh the two-pulse formula agrees with two direct lab rotations to \(1.12\times10^{-14}\). Corrected launch and mod-109 checks ([archive reference 513](#research-archive-513)) · Preparation executable ([archive reference 514](#research-archive-514))

## Physical Bob absorption and the switch area

On \(Q=1\), the three rotating Bob gates have total integrated generator norm below \(0.374175267\), by the low-to-high gain bound. The absorption block has only odd chronological words because every generator flips the qubit. The exact ordered integral remainder after degree eight has norm at most \(0.374175267^9/9!\), with the full unitary on its remaining end. Thus words of degrees one, three, five and seven give a uniform error below \(3.962\times10^{-10}\) in the absorption operator or \(1.981\times10^{-10}\) in normalized coherence. The native check measures coherence error \(6.49\times10^{-16}\) for these words. Their physical matrix elements still require right-field actions on the loaded endpoints. Bob word enclosure ([archive reference 515](#research-archive-515)) · Detector polynomial executable ([archive reference 516](#research-archive-516))

For the opening, integrate the bump to scaled time \(0.995\) and bound its monotone remainder on \([0.995,1]\). Including the symmetric half gives area \(0.784485209584619513968554697615\) with radius \(5.67\times10^{-31}\). The archived 40-point value differs by \(1.894\times10^{-9}\). The uniform coherence charge from that difference is at most \(3.961\times10^{-5}\), using the heat-field norm, Duhamel for both histories, and \(\|B\|<0.375\). Using the nearest binary64 center of the enclosure lowers that uniform charge below \(4.633\times10^{-13}\). Opening area and continuum vacuum matrix ([archive reference 517](#research-archive-517))

## Physical vacuum component of the opening

For signal zero and support zero, the opening product before multiplication by its drive and duration has the real flat-measure kernel

$$
V(s,x)=\frac{ \sqrt{\mu'(s)\mu'(x)}\,e^{-.9(E_s+E_x)}}
 {4\,\operatorname{sinhc}(\pi(s+x))\operatorname{sinhc}(\pi(s-x))}.
$$

Use all eleven filter-aligned panels of the 33-node calculation, with the three orthonormal Legendre modes on each. Compositing the 109 rule on subpanels of width at most \(0.65\) gives the full 33-by-33 physical Galerkin matrix. The ellipse has radius \(\varphi^2\). Only one integration variable is complex at a time, so its height is below \(1/2\) and stays clear of the nearest zero of the analytic measure factor. For \(z=x+iy\), \(|\operatorname{sinhc}(z)|\ge\cos(y)\operatorname{sinhc}(x)\) for \(|y|<\pi/2\), by its integral formula. Combining this denominator with \(\operatorname{sinhc}(x)\ge e^{|x|}/(1+2|x|)\) cancels the exponential growth of the two density factors. The resulting polynomial envelope gives the tensor alias bound. Arb encloses every physical matrix entry within \(1.572\times10^{-16}\) of the corrected center. The Frobenius difference from the native vacuum block is at most \(0.017650\) before the drive and duration, with midpoint spectral norm \(0.014007\). Corrected global vacuum contraction ([archive reference 518](#research-archive-518)) · Galerkin enclosure implementation ([archive reference 519](#research-archive-519))

In the 33-node, degree-eight, support-six solver, the corrected vacuum block and enclosed duration give \(3.3769966618\times10^{-5}\) at tick eight with the frozen aperture. The prior native baseline gives \(3.3770091800\times10^{-5}\). The odd-node correction changes the previous patched replay by \(5.29\times10^{-14}\). Within the exact physical Galerkin block, the corrected center costs less than \(5.342\times10^{-16}\) in coherence by the matrix radius and unitarity of the vacuum history. The remaining \(1.344\times10^{-5}\) finite margin still has to cover the unresolved continuum actions for that path. Corrected C48 block and duration replay ([archive reference 520](#research-archive-520)) · Earlier raw patched replay ([archive reference 521](#research-archive-521)) · Matched baseline ([archive reference 522](#research-archive-522))

For the missing occupied terms the same signed cross form can be assembled from single physical field actions. Write \(X_L,X_R\) for the compressed heat fields on the exact corner and \(A\) for the opening area. For the skew generator \(K_1=-igA(X_LX_R+X_RX_L)/2\),

$$
\langle Z_i,K_1F_j\rangle
=-\tfrac{igA}{2}\big[\langle X_L Z_i,X_RF_j\rangle+
                        \langle X_R Z_i,X_LF_j\rangle\big].
$$

The signed contraction therefore uses only field halos of width one. For each common omitted primary sector, the missing complex cross term is bounded by the geometric mean of the two corresponding omitted field Gram masses. The follow-up bounds the occupied energy representation uniformly and isolates creation into support two as the largest positive signed contribution. Its fixed degree-ten dual makes the intermediate primary sum exact at eleven channels. The error budget still needs the continuum energy forms and both evolution residuals, including number-preserving returns. Occupied energy atlas and pair isolation ([archive reference 296](#research-archive-296)) · Continuum action theorem ([archive reference 523](#research-archive-523))

## 2026-12-01 levers and enclosure

This section reports three levers on the sufficient condition and two finite diagnostics. Every number carries a label. PROVED means a complete argument in this section or a cited proof. CHECKED means a stated computation on a stated grid or in ball arithmetic. ASSERTED means an unproved reading. CITED means an earlier result of this paper series. The predictions for these runs were registered before submission, and the record also lists how each prediction scored. Results, preregistration and job manifest ([archive reference 524](#research-archive-524))

### Read the magnitude instead of the tick-eight projection

The odd partial-transpose block has determinant \(pq-|c|^2\), so the test needs only \(|c|>\sqrt{p/2}\) once \(q\le1/2\). The rotating charge \(6.519\times10^{-8}\), the \(C=35\) energy charge \(2.487\times10^{-7}\) and the \(5.054\times10^{-10}\) ledger each bound a complex difference in modulus. The energy charge bounds every fixed Hermitian read of norm \(1/2\), and so it bounds \(\operatorname{Re}(e^{-i\theta}\delta c)\) at the phase of \(\delta c\). The signed residual identity also bounds a complex modulus. The sufficient condition therefore holds with the magnitude of the complex center in place of its tick-eight projection (PROVED):

$$
|\widehat c|-\eta_{\rm forms}-\tfrac12\sum_kR_k\eta_k>\sqrt{\bar p/2}+3.1440\times10^{-7}.
$$

Here \(\bar p\) is any certified upper bound on \(p\). The uniform value \(\bar p=7.1354550\times10^{-10}\) gives the earlier right side \(1.9203538841\times10^{-5}\). If only separate intervals for the tick-eight and tick-35 projections are available, use the distance from zero to the parallelogram they define. The separation of 27 ticks, with \(C^{27}=-I\), makes that parallelogram nearly a rectangle with condition number \(1.0145158202567968\) (CHECKED, equal to the archived value within \(5\times10^{-16}\)).

On the 55-node degree-ten holdout, \(\widehat c=(3.6565064+1.0577182i)\times10^{-5}\), so \(|\widehat c|=3.8064165\times10^{-5}\) against the projection \(3.7452135\times10^{-5}\). The margin over the uniform threshold rises from \(1.82486\times10^{-5}\) to **\(1.8860627\times10^{-5}\)**, or 49.55% one-sided relative accuracy (CHECKED). The archived frozen 33-node tape has \(|c|-\operatorname{Re}(e^{-2\pi i8/109}c)=4.05\times10^{-7}\) (CHECKED). Applying the magnitude read to the certified frozen detector endpoint \(3.3651070050\times10^{-5}\) needs tick-35 enclosures of its support-two and support-four first words. Those were not run tonight. Crossed 55-node replay ([archive reference 502](#research-archive-502)) · Frozen-tape replay ([archive reference 525](#research-archive-525))

### A state-dependent dark port

The dark-port bound integrates the first weak Bob insertion against the right spectral label of the state entering Bob. On input zero that state is exactly \(u_0=S_0\eta\), because Alice's ground port is dark and the opening preserves signal number. The Parseval inequality holds pointwise in the right label for every support sector. Let \(\bar K_\theta\) be the cellwise upper envelope of the phased kernel from the dark-port program, and let \(\widetilde u_0\) be any trial with \(\|u_0-\widetilde u_0\|\le\epsilon_0\). The square root of \(\langle\psi,\bar K_\theta\psi\rangle\) is a seminorm. Keeping the uniform strong-return and second-weak amplitudes then gives (PROVED)

$$
p\le\tfrac12\Big(\langle\widetilde u_0,\bar K_\theta\widetilde u_0\rangle^{1/2}
+\big(\sup\bar K_\theta\big)^{1/2}\epsilon_0+2.4658778\times10^{-6}+2.418\times10^{-9}\Big)^2 .
$$

The ball-arithmetic table on the archived cells reproduces the uniform \(p\le7.135454980\times10^{-10}\) to every printed digit and gives \(\sup\bar K_\theta=1.2466946\times10^{-9}\), attained on \(x\in[3.7676,3.7705]\) (CHECKED).

The task first asked whether the right-label density of the loaded vacuum history avoids the maximizer near 3.73. It does not (CHECKED, binary64 native histories at degree ten and support cap four).
- 47.19% of the 55-node history has right energy at least 0.72. Almost all of it is in support two (28.29%) and support four (18.90%).
- The density weighted by \(\bar K_\theta\) peaks at \(x=3.661\) on 55 nodes and between 3.66 and 4.02 on the other grids.
- The weighted fraction \(\langle\widetilde u_0,\bar K_\theta\widetilde u_0\rangle/\sup\bar K_\theta\) is 0.1628, 0.1607 and 0.1450 on 33, 44 and 55 nodes.

At \(\epsilon_0=0\) the 55-node history gives first-order amplitude \(1.3443850\times10^{-5}\), \(\bar p=1.2659818\times10^{-10}\) and \(\sqrt{\bar p/2}=7.9560726\times10^{-6}\) (CHECKED on the native history). The threshold falls from \(1.9203539\times10^{-5}\) to **\(8.2704680\times10^{-6}\)**. With lever one, the 55-node margin becomes **\(2.9793697\times10^{-5}\)**, so the one-sided error budget relaxes from 49.5% to 78.3% of \(|\widehat c|\).

The same native histories with Bob's full rotating and counter-rotating gates give \(p=2.950\times10^{-11}\), \(2.878\times10^{-11}\) and \(3.310\times10^{-11}\) on 55, 44 and 33 nodes. The state-dependent bound is therefore 4.3 times the native value (CHECKED). Each unit of \(\epsilon_0\) adds \(3.5308562\times10^{-5}\) to the amplitude. The 44-to-55-node change of the vacuum history after the isometric lift is \(0.017425\), and the 33-to-44-node change is \(0.075296\) (CHECKED). At \(\epsilon_0=0.0174\) the threshold would be \(8.578\times10^{-6}\). That is the energy-refinement change only. The primary-degree change is about one unit, as shown [below](#the-vacuum-history-is-not-converged-in-primary-degree).

Two inputs are still missing before \(\bar p\) is certified:
- a continuum bound \(\epsilon_0\) on the vacuum history;
- an Arb evaluation of \(\langle\widetilde u_0,\bar K_\theta\widetilde u_0\rangle\) on the trial frozen as a piecewise polynomial in flat measure. The second input is now supplied on the frozen 33-node endpoint by the [frozen-vacuum integration](#integrate-the-dark-port-on-the-frozen-vacuum).

The same \(\epsilon_0\) also enters the coherence through \(\tfrac12\|Bf_1\|\epsilon_0\le2.107\times10^{-4}\epsilon_0\) (CITED bound \(\|Bf_1\|<4.213851\times10^{-4}\)). Arb cell table ([archive reference 14](#research-archive-14)) · Native densities ([archive reference 526](#research-archive-526)) · Executable ([archive reference 527](#research-archive-527))

### The corner does not lower the pair-creation gain

On support vacuum one creation obeys Parseval with equality. Hence \(\|P_Ca_R^\dagger P_C\|^2\ge K_{R_C}(x)\) for every corner label \(x\), with \(R_C=\sqrt{420}\), and the left creator obeys the same bound by reflection (PROVED). The certified 109-clock kernel gives \(K_{R_C}(0)=44.448467907727\) with radius \(7\times10^{-15}\). This is the largest value on the scan in steps of \(27/109\) (CHECKED). The single corner creator therefore has norm at least \(6.666968\).
- Any pair gain built as \(|g|A\) times the product of two single-creator norms is at least \(24.4084\) (PROVED). The uniform \(\gamma=27.234616\) is reproduced (CHECKED), with \(D_{12}=7.0423763\) only 5.6% above the Parseval single-creator floor.
- The asserted \(\gamma\approx3\) is therefore unavailable by norms.
- The compressed native pair creator on support vacuum has norm \(9.073\) on every tested grid, so the product bound overstates the true layer-zero norm by about a factor of three (CHECKED, native).
- Along the loaded history the effective gain \(\|UP_j u_0\|/\|P_j u_0\|\) is \(5.51\) on support zero and \(1.42\) on support two (CHECKED, native).

A certified \(\gamma\) near 9 would move the 81-pair factorial cutoff to 32 pairs, still far above the native caps. The middle shells therefore need the state-dependent return through \(F^\dagger e^{tL}F\). Corner kernel and moment bound ([archive reference 14](#research-archive-14)) · Two-crossing bound ([archive reference 528](#research-archive-528))

### Support-middle shells on the 44-node degree-eight history

Raising the support cap from four to six to eight at \(C=35\) on 44 nodes and degree eight gives the following (CHECKED, native diagnostic, not a bound).
- The tick-eight changes are \(-2.9801\times10^{-7}\) and \(+2.9170\times10^{-8}\).
- The direct contribution of shell six is \(+3.196\times10^{-9}\) at cap six. Shell eight contributes \(-1.135\times10^{-9}\) at cap eight.
- At cap eight the support populations are 0.3596, 0.4146, 0.1687, 0.0478 and 0.0093.

The finite support return is therefore far below the margin from cap six on. It is not yet enclosed. Support caps four, six and eight ([archive reference 529](#research-archive-529))

### Shell-projected residual diagnostic

The requested reference is 77 nodes at degree twelve. Its vacuum history and Bob pullback ran on Beast in 388 s. One reference opening action on a one-signal trial mode then took 53 s, so the 33 trial modes and the 33-step reference adjoint each exceed the 15-minute job limit. The diagnostic therefore runs in stages:
- the 77-node degree-twelve terminal gaps;
- the complete shell split against a 55-node degree-twelve reference, which isolates the dense degree twelve.

The full split ran in five staged jobs: the reference target, three residual column blocks, the reference adjoint and the assembly. The 55-node degree-ten trial against the 55-node degree-twelve reference gives the following per support shell (CHECKED, native binary64 diagnostic, not a bound).

| Shell | \(R_k\) | sampled \(\eta_k\) | \(\tfrac12R_k\eta_k\) | signed pairing, modulus | signed pairing, tick eight |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | \(3.0\times10^{-15}\) | 0.048671 | \(7.4\times10^{-17}\) | \(4.4\times10^{-18}\) | \(-4.3\times10^{-18}\) |
| 2 | 0.27729 | 0.028170 | \(3.906\times10^{-3}\) | \(1.6323\times10^{-5}\) | \(+1.2249\times10^{-5}\) |
| 4 | 0.072023 | 0.0078450 | \(2.825\times10^{-4}\) | \(8.822\times10^{-7}\) | \(-8.707\times10^{-7}\) |

- Shell localization lowers the Cauchy–Schwarz charge from \(\tfrac12R_f\eta_z=7.724\times10^{-3}\) to \(\tfrac12\sum_kR_k\eta_k=4.188\times10^{-3}\). That is still 140 times the margin.
- The signed pairing is \(3\times10^{-3}\) to \(4\times10^{-3}\) of its Cauchy–Schwarz product in each occupied shell.
- The support-vacuum residual vanishes, because the degree change acts only on occupied primaries.
- The 108- and 110-point time grids give the same \(\eta_k\) to eight digits.
- The terminal adjoint gaps are 0.04866, 0.01356 and 0.00513 in shells zero, two and four. The 77-node degree-twelve reference gives 0.04901, 0.01356 and 0.00513, so the energy refinement adds almost nothing.

The signed transfer gives the degree-twelve reference coherence \((3.5703+2.1378i)\times10^{-5}\), with tick-eight value \(4.1486\times10^{-5}\). It differs from the degree-ten estimate by \(1.083\times10^{-5}\) in modulus. The smoke test on 22 against 33 nodes at degree four had three properties (CHECKED).
- The reconstructed adjoint matched its terminal and initial values within \(7\times10^{-17}\).
- The per-shell signed pairings and terminal term summed to the full estimate error \(2.077\times10^{-6}\).
- The shell-localized Cauchy–Schwarz charge \(\tfrac12\sum_kR_k\eta_k=2.43\times10^{-2}\) exceeded that error by four orders of magnitude.

This is a diagnostic, not a proof. Shell split ([archive reference 530](#research-archive-530)) · 77-node terminal gaps ([archive reference 18](#research-archive-18)) · Smoke record ([archive reference 531](#research-archive-531)) · Staged executable ([archive reference 532](#research-archive-532))

### The vacuum history is not converged in primary degree

The terminal stage of the shell diagnostic exposed the largest error on the current tapes. Lifting the 55-node degree-ten vacuum history into the 77-node degree-twelve basis leaves a gap of \(0.96203\) in norm. A degree-only reference at 55 nodes gives \(0.96202\), while the 44-to-55-node change at degree ten is only \(0.017425\) (CHECKED, native). The primary-degree truncation therefore controls the history error, not the energy grid. A ladder at 33 nodes and support cap four gives the following (CHECKED, native binary64 diagnostic, not a bound). Every vacuum and Bob defect is below \(1.3\times10^{-13}\), and the Krylov orders are 35 to 40.

| Primary degree | native \(c\) | \(\lvert c\rvert\) | tick-eight \(c\) | vacuum gap from the previous degree | vacuum mass in supports 0 / 2 / 4 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 8 | \((3.2822+1.0428i)\times10^{-5}\) | \(3.4439\times10^{-5}\) | \(3.4034\times10^{-5}\) | — | 0.374 / 0.412 / 0.214 |
| 10 | \((3.5132+0.9346i)\times10^{-5}\) | \(3.6354\times10^{-5}\) | \(3.5621\times10^{-5}\) | 1.0109 | 0.169 / 0.569 / 0.263 |
| 12 | \((3.3792+2.0044i)\times10^{-5}\) | \(3.9289\times10^{-5}\) | \(3.9181\times10^{-5}\) | 0.9633 | 0.138 / 0.529 / 0.333 |
| 14 | \((2.8883+2.8323i)\times10^{-5}\) | \(4.0452\times10^{-5}\) | \(3.8469\times10^{-5}\) | 0.8757 | 0.144 / 0.490 / 0.366 |
| 16 | \((1.5709+2.0944i)\times10^{-5}\) | \(2.6180\times10^{-5}\) | \(2.3388\times10^{-5}\) | 0.8031 | 0.084 / 0.545 / 0.372 |
| 18 | \((0.9047+1.1294i)\times10^{-5}\) | \(1.4471\times10^{-5}\) | \(1.3128\times10^{-5}\) | not run | 0.061 / 0.559 / 0.380 |

- The vacuum mass by primary degree does not decay. The top retained degree carries the largest support-four mass at every degree: 0.0915, 0.1071, 0.0904, 0.0663 and 0.0556 at degrees 10 to 18.
- The degree-ten and degree-twelve histories have overlap amplitude 0.539. Mass that the lower degree cannot hold accounts for only 22% of their squared gap.
- The degree-eight point reproduces the frozen tape's coherence, so the certified frozen detector sits at the start of this ladder.
- At degree eighteen the native \(|c|=1.447\times10^{-5}\) falls below the uniform threshold \(1.9203539\times10^{-5}\). It stays above the state-dependent \(8.27\times10^{-6}\) computed on the degree-ten history.

The drop is not an artifact of the 33-node energy grid (CHECKED, native). At 44 nodes, degree fourteen gives \(c=(3.0453+2.9573i)\times10^{-5}\), with tick-eight value \(4.0431\times10^{-5}\). Degree sixteen gives \((1.7463+2.1819i)\times10^{-5}\), with tick-eight value \(2.5348\times10^{-5}\). The fourteen-to-sixteen tick-eight change is \(-1.508\times10^{-5}\) on both grids, and the finer grid raises each value by 5% to 8%. In this truncated model, raising the primary degree from 14 to 18 lowers the native coherence toward and below the threshold (ASSERTED reading). It is not yet known whether the coherence converges at higher degree or at higher support cap. The support-four vacuum mass is 0.38 at degree eighteen.

Degree ladder receipts ([archive reference 524](#research-archive-524)) · Ladder executable ([archive reference 533](#research-archive-533)) · Degree-only gap anatomy ([archive reference 17](#research-archive-17))

### Where the witness stands

The witness is not closed. On the 55-node native center the margin was \(1.82486\times10^{-5}\) with the projection and the uniform dark port. Lever one raises it to \(1.88606\times10^{-5}\) (PROVED inequality, CHECKED value). Adding the state-dependent dark port at \(\epsilon_0=0\) raises it to \(2.97937\times10^{-5}\) (PROVED conditional inequality, CHECKED native value). The same night's [frozen-vacuum integration](#integrate-the-dark-port-on-the-frozen-vacuum) evaluates the form exactly on the frozen endpoint against this section's Arb cells. Its weighted fraction is \(0.0829\) of \(\sup\bar K_\theta\), and its sufficient threshold is \(6.633\times10^{-6}+1.766\times10^{-5}\epsilon_0\) (CITED). The certified frozen-detector allowance for the exact-history correction therefore rises from \(1.4447531\times10^{-5}\) to \(2.7018070\times10^{-5}-1.766\times10^{-5}\epsilon_0\). This beats the uniform threshold only while \(\epsilon_0<0.7118\).

Five inputs are still missing.
1. A continuum bound \(\epsilon_0\) on the loaded vacuum history. It costs \(2.107\times10^{-4}\epsilon_0\) in the coherence by the norm route and \(3.531\times10^{-5}\epsilon_0\) in the dark-port amplitude. The energy refinement alone suggests \(\epsilon_0\approx0.0174\). The degree ladder, however, shows the primary-degree truncation moving the vacuum history by about one unit, so the norm route fails on the current tapes.
2. The signed one-signal residual pairing. The physical signal adjoint already has terminal mismatch \(0.0352\) on support vacuum (CITED above), which rules out the uniform product.
3. The support-middle return through \(F^\dagger e^{tL}F\). The corner result shows that a norm-only tail cannot replace it.
4. Tick-35 enclosures of the occupied first words, if lever one is to act on the frozen detector.
5. Control of the primary-degree truncation. The [degree ladder](#the-vacuum-history-is-not-converged-in-primary-degree) moves the native coherence by up to \(1.5\times10^{-5}\) per two-degree step and takes \(|c|\) below the uniform threshold at degree eighteen on 33 nodes (CHECKED, native). Until the coherence is shown to converge in degree, or the high-degree return is bounded with its sign, the finite margins above are not evidence that the continuum witness is positive (ASSERTED reading).

In numbers, let \(\epsilon_0\) and \(\epsilon_1\) bound the vacuum and signal endpoint errors of the frozen tapes. The cited endpoint bound \(\tfrac12(\epsilon_0\|Bf_1\|+\epsilon_1\|B^*f_0\|+0.312\,\epsilon_0\epsilon_1)\), with \(\|Bf_1\|<4.213851\times10^{-4}\) and \(\|B^*f_0\|<0.196089\), gives two norm-route conditions (PROVED arithmetic on CITED bounds). With \(\epsilon_1=0\), closure needs \(\epsilon_0<0.11832\). With \(\epsilon_0=0\), it needs \(\epsilon_1<2.7557\times10^{-4}\). The native vacuum history changes by \(0.88\) to \(1.01\) per two-degree step of the primary truncation (CHECKED, native, not a bound). That is about eight times above the first condition. The signal launch mismatch \(0.30949\) is three orders above the second, so the signal history still has to go through the signed residual pairing. Bob endpoint norms ([archive reference 33](#research-archive-33))

A golden-ellipse truncation bound \(2M\rho^{-N}/(\rho-1)\) for the evolved history would be rigorous with an a-priori \(M\). The only available \(M\) grows like the exponential of the opening norm \(108.938465\) (CITED from the twelve-moment opening bound ([archive reference 534](#research-archive-534))), which would need more than a hundred nodes per panel (ASSERTED estimate). An optimized Schur radius \(R=0.480\) in place of \(\varphi^2/8\) lowers the order-24 occupied-atlas Taylor charge from \(1.162\times10^{-2}\) to \(8.95\times10^{-6}\), plus about \(10^{-9}\) of ball rounding (CITED from a same-night golden-bound test of the estimate in the occupied energy atlas ([archive reference 296](#research-archive-296))). None of the three charges in the threshold above is that Taylor charge, and the forms ledger was not re-evaluated with it tonight. The golden and base-109 quantities served here as predictions and as dense and void controls. The preregistered scores are in the results directory: the Arb and corner predictions hit, while the golden \(\varphi^{-8}\) predictions for the dark-port fraction and the cap-eight ratio missed by factors of 6.8 and 4.6. The dense 108-clock and void 110-clock cell grids agree with the 109 grid within 0.3% in \(\sup\bar K_\theta\), with the void grid slightly tighter.

## Continuous signed return on the original C28 detector

### Preserve one sufficient signed direction

Keep the original C28 incident source and reciprocal detector. For support $j=2,4$, write $b_j=\langle v_j,U_{28}\eta\rangle$ and let $\Gamma_j$ be the existing reciprocal bound. Use the four real coordinates $b=(\operatorname{Re}b_2,\operatorname{Im}b_2)/\sqrt{\Gamma_2}\oplus(\operatorname{Re}b_4,\operatorname{Im}b_4)/\sqrt{\Gamma_4}$. The odd determinant is positive whenever $\|b\|>3.113711\times10^{-7}$. The fixed unit vector $q=(-557,170,-794,-176)/\|(-557,170,-794,-176)\|$ gives the sufficient one-sided test $q\cdot b>3.113711\times10^{-7}$. Its degree-eighteen trial value is above $3.1059078600\times10^{-6}$, leaving $2.794536801\times10^{-6}$ for adverse signed changes. The frozen degree-twelve value is negative, and degrees fourteen and sixteen are positive. Original reciprocal detector data ([archive reference 449](#research-archive-449)) · Interval direction and budget ([archive reference 535](#research-archive-535))

The map $T$ from a physical state into the two scaled complex coordinates satisfies $\|T\|\le\sqrt{\|K_\theta\|+\sigma}<3.640884\times10^{-5}$. The reciprocal estimates sum over orthogonal support sectors, and $k_\ell\le K_\theta$. Averaging the original launch errors gives a signed charge below $1.63608\times10^{-7}$. For the midpoint terminal on nine right cardinal points with the original left cardinals, orthogonal projection and rounding cost less than $6.08549\times10^{-7}$. The five-point terminal's corresponding bound is $7.58975\times10^{-6}$. The five-point overlap is the archive center, with its signed change to the finer energy representation still to be enclosed. Physical launch ([archive reference 447](#research-archive-447)) · Midpoint terminal projections ([archive reference 438](#research-archive-438))

The direct incident detector calculation sharpens the terminal bound. On each support sector $j$, use the frozen incident test $h_j$ and compute the squared norm of the physical midpoint minus the archived terminal. If $B$ is the exact right-cardinal mixed form of the midpoint and $M_2$ is its squared-multiplier form, the orthogonal residual uses $M_2-B^\dagger B$. Add the squared coefficient difference of $Bh_j$ from the archive and charge rounded left embeddings separately. Divide each sector's residual norm by $\sqrt{\Gamma_j}$. The two residual rows have orthogonal supports, so their joint operator error is the larger of these two norms. This gives $3.35154\times10^{-7}$ on the nine-point representation and $4.29207\times10^{-6}$ on the five-point representation, before multiplying by the launch norm. Incident-only terminal intervals ([archive reference 536](#research-archive-536))

For the incident launch, average the two frozen vacuum cardinals before forming the physical squared error. The two modeled polarized launches average to the normalized cold packet with its free phase. Gauss integration of the pointwise squared difference, with the analytic ellipse charge, seed transform error and original physical remainder included, gives a preparation error below $0.00149385$ on the nine-point lift. Multiplying by the two-coordinate detector norm gives a joint error below $5.43893\times10^{-8}$. Including the prepared norm in the nine-point terminal bound gives a joint terminal charge below $3.35655\times10^{-7}$. Incident-only source intervals ([archive reference 537](#research-archive-537))

### Enclose exterior support occupation

Let $K$ be the skew-adjoint generator on the exact energy corner for unit opening time. In support-pair occupation it is block tridiagonal with adjacent coupling norm bounded by $\gamma=27.234617$. Let $U_p$ retain layers $0,\ldots,p$ with continuous boundary energies and every primary degree. The source starts in layer zero and the detector starts in layers one and two. Duhamel across the occupation interface sees a forward factor $(\gamma t)^{p+1}/(p+1)!$ and a backward factor $(\gamma(1-t))^{p-2}/(p-2)!$. Including one boundary coupling and integrating the product gives $\|T\|\|\eta\|\gamma^{2p}/(2p)!$. Duality over the two normalized terminal directions gives the joint bound. The exterior of 40 support pairs costs less than $3.30\times10^{-9}$, allowing the frozen launch norm as well. Adjacent-layer proof ([archive reference 534](#research-archive-534)) · Occupation intervals ([archive reference 535](#research-archive-535))

### Integrate the signed return in time and scale

For an orthogonal retained projection $P$, put $Q=I-P$ and let $u_P,v_P$ be the projected forward and adjoint histories. With both endpoints retained, the exact complex correction is
$$
\int_0^1\!\int_0^t\langle z(t),U(t,s)f(s)\rangle\,ds\,dt,
\qquad f=QKu_P,\qquad z=QK^\dagger v_P .
$$
The two Duhamel substitutions leave the full middle propagator, including every return through the omitted space. Nonexact numerical histories also contribute their endpoint defects and the residual inside $P$.

For absolutely continuous trial histories, take their archived endpoints as source and detectors during the comparison. Set $r=Ku-u'$ and $z=v'+K^\dagger v$, now with both the retained and omitted residuals included. Then the exact correction from the trial endpoint read is
$$
\langle v(1),U(1,0)u(0)-u(1)\rangle
=\int_0^1\langle v(t),r(t)\rangle\,dt+\langle z,\mathcal V_U r\rangle_{L^2}.
$$
The first term is the direct residual read. The second follows by evolution of $U(t,0)u(0)-u(t)$ and differentiation of its pairing with $v(t)$. For a cut that retains $u$ and $v$, the direct read only uses $Pr$. Roundoff, spatial projection and time discretization can enter through these residuals and the separately bounded endpoints.

Take a nonnegative reference $D$ with the omitted directions above $L$. Positive degree and occupation cuts can use the maximum of degree and occupation after scaling them to the same threshold. For omitted directions $a,b$ the signed Golden Bridge identity is
$$
\langle a,b\rangle=\int_0^\tau
 \langle D^{1/2}e^{-yD/2}a,D^{1/2}e^{-yD/2}b\rangle\,dy
 +\langle a,e^{-\tau D}b\rangle,\qquad
 \tau=\frac{2m\log\varphi}{L}.
$$
Take $a=z(t)$ and $b=QU(t,s)f(s)$. The filter acts after the actual evolution. The boundary weight is at most $\varphi^{-2m}$. Unitarity, $\|K\|<109$, and the area $1/2$ of the time triangle bound its contribution by $9.50\times10^{-10}$ at $m=20$. The launch, nine-point terminal, exterior occupation and scale charges total less than $7.765\times10^{-7}$. At least $2.01813\times10^{-6}$ remains available for the adverse occupied return, energy-history matching and retained numerical errors against the degree-eighteen center. Scale budget ([archive reference 535](#research-archive-535))

The C48 Wilson atlas also encloses scalar kernel substitution on the smaller C28 corner. Its order-54 generator error is below $3.471\times10^{-9}$ for the same opening. Unitary Duhamel and the two-coordinate detector norm charge less than $1.27\times10^{-13}$ in this normalization. The atlas gives a continuous separated kernel for computing the retained energy moments and the occupied residuals. Their comparison with the frozen Gauss-cardinal histories still needs an enclosure. Uniform Wilson kernel estimate ([archive reference 455](#research-archive-455)) · Atlas intervals ([archive reference 452](#research-archive-452))

With the direct incident launch and nine-point terminal enclosures the five known charges sum to less than $3.9430\times10^{-7}$. This includes support occupation beyond 40 pairs and the scale boundary. A finite replay capped at six support quanta includes three pairs, so its return through layers four to forty still enters the interior comparison, along with the higher primary degrees and the retained energy moments.

### Use the sign at equal times

Let $\mathcal V_U f(t)=\int_0^t U(t,s)f(s)\,ds$, $C=\operatorname{Re}\int_0^1\langle z(t),f(t)\rangle dt$, $F=\|f\|_{L^2}$ and $Z=\|z\|_{L^2}$. For every $0<k<\pi$,
$$
\left|\operatorname{Re}\langle z,\mathcal V_U f\rangle+\frac{\cot k}{k}C\right|
\le\frac{FZ}{k\sin k}.
$$
Multiplication by $U(t,0)$ conjugates ordinary Volterra integration $V$ to $\mathcal V_U$ in the unitary case. Set $a=-\cot k/k$. The operator $(V-aI)^\dagger(V-aI)-a^2I$, after reversing time, has kernel $\min(t,s)-a$. Its positive spectrum solves $g''=-\lambda^{-1}g$, $g'(1)=0$ and $g(0)=-ag'(0)$. The first positive frequency is $k$, so $\|V-aI\|^2=a^2+k^{-2}$. Taking $k=2\pi/3$ gives a signed shift $\sqrt3\,C/(2\pi)$ and a radius $\sqrt3\,FZ/\pi$. The choice $k=\pi/2$ gives the unshifted bound. The two norms and the mixed pairing of the physical residuals remain to be enclosed. [Ransford and Walsh, Theorem 2.1](https://arxiv.org/abs/2206.09947)

The same inequality encloses both complex reads at once. Work over the reals with inner product $\operatorname{Re}\langle\cdot,\cdot\rangle$ and use the four detector rows $v_2,iv_2,v_4,iv_4$, each divided by its sector's $\sqrt{\Gamma_j}$. Let $Z:\mathbb R^4\to L^2([0,1];\mathcal H_{\mathbb R})$ have their backward defects as columns, $G=Z^{\mathsf T}Z$, and $c=Z^{\mathsf T} f$. Then the real signed correction vector $\delta$ satisfies
$$
\delta\in a c+\frac{\|f\|_{L^2}}{k\sin k}\,G^{1/2}\mathbb B_4 ,
\qquad a=-\frac{\cot k}{k}.
$$
Indeed $\delta-a c=Z^{\mathsf T}(\mathcal V_U-aI)f$ and the adjoint maps the time-space unit ball onto $G^{1/2}\mathbb B_4$. After adding the endpoint and other residual radii, the sufficient test is that this translated error set around the trial read stay outside the ball of radius $3.113711\times 10^{-7}$. This uses the same two original detector directions. Their complex Gram structure means two adjoint histories suffice for the four real quadratures.

### Extend the signed bound to contractive evolution

The shifted bound holds for any strongly continuous evolution family of contractions satisfying $U(t,s)U(s,r)=U(t,r)$ and $U(t,t)=I$. On any finite ordered set of times, start with one isometry $J_s$ into a larger real Hilbert space. For the next time $t$, put $B=U(t,s)$ and $J_t=J_s B^{\mathsf T}+E(I-BB^{\mathsf T})^{1/2}$, where $E$ is an isometry into a fresh orthogonal copy. Then $J_t$ is isometric and $J_t^{\mathsf T}J_s=B$. The cocycle gives $J_t^{\mathsf T}J_r=U(t,r)$ at every earlier $r$. Thus the kernel on all times is positive. Its Gram space gives a common family of isometries, strongly continuous since $\|J_t x-J_s x\|^2=2\|x\|^2-2\langle x,U(t,s)x\rangle$ for $t\ge s$. The map $J:f\mapsto J_t f(t)$ is isometric on the time space, and $\mathcal V_U-aI=J^{\mathsf T}(V-aI)J$. This yields the same bound by compression. [Sz.-Nagy's contraction dilation](https://acta.bibl.u-szeged.hu/38571/1/math_015.pdf#page=93)

On an interval of length $T$ the signed shift and radius are both multiplied by $T$. A factorizable growth envelope $\|U(t,s)\|\le m(t)/m(s)$ with positive bounded $m$ and bounded $1/m$ gives the same formula with $f$ replaced by $f/m$ and $z$ by $mz$. The signed same-time product stays unchanged. In a normalized positive Euclidean transfer semigroup, such as the fixed-lattice Yang–Mills transfer, the contraction bound can be used directly once the two regulators have matched residuals on a common Hilbert space. [Osterwalder and Seiler, lattice gauge transfer](https://doi.org/10.1016/0003-4916(78)90039-8)

### Evaluate the first crossing with every primary degree

Divide the two support fields by $14.085$, and write $C_L,C_R$ for their creation parts. The support-two initial slope is proportional to $\langle C_L^\dagger v_2,C_R\eta\rangle$ through the unique support-one primary. The support-four slope is zero. Its second derivative is proportional to $\langle(C_LC_R)^\dagger v_4,C_LC_R\eta\rangle$. In this pairing $(C_LC_R)^\dagger v_4$ contains only even support-two degrees through ten, since the detector has degree at most ten and pair annihilation cannot increase primary degree.

For the total first-pair action, let $k(s)$ be the normalized one-field squared gain at the incoming cold label $s$. The distinguishable-pair auxiliary Wilson transform shares that incoming label for both insertions. Parseval on the transform and independent integration over the two outgoing energies give the mass $\int|\eta(s)|^2 k(s)^2ds$. An Arb calculation on the full C28 corner encloses it in $[0.0320120747413467,0.0320120747413470]$. Identical-particle symmetrization costs at most two in squared norm. Thus $\|C_LC_R\eta\|<0.253030$ before multiplying by the opening angle. This encloses the first outgoing support pair over all primary degrees and both continuous energies. Physical first-pair receipt ([archive reference 538](#research-archive-538)) · Interval quadrature ([archive reference 456](#research-archive-456))

For an occupied trial column, the inverse auxiliary Wilson transform gives a positive residual form on each spectator and outgoing fibre. If $F$ is the weighted incoming profile and $\widehat c_j$ are the trial's finite auxiliary coefficients, then
$$
\sum_{j\ge0}|(WF)_j-\widehat c_j|^2
=\int\left|F(x)-\sum_{j\le D}\widehat c_j P_j(x^2)\right|^2d\nu(x).
$$
This form encloses unresolved energy and primary error in the same norm. Its expansion uses a single signed cross integral and two positive norms. The Bose map gives the physical norm bound on the residual. For the signed Volterra term, the physical mixed read uses that angular map on both vectors. These continuum occupied residual forms on the original source and detector remain the outstanding calculation. Physical Bose map and Parseval ([archive reference 50](#research-archive-50))

For a trial history stored as $\sum_j e^{iE_jt}u_j$, the residual columns are $r_j=(K-iE_j)u_j$. Its squared time norm is the contraction of $\langle r_i,r_j\rangle$ with $\Theta_{ij}=\int_0^1e^{i(E_j-E_i)t}dt$. Factoring this positive time matrix lets the action be applied to the combined columns first. The same construction gives $G$ on the two adjoint histories and, using their common time Gram with the forward history, the signed vector $c$. It isolates the physical calculation to spatial residual forms on a bank of fixed wave packets over the original energy apertures. [Time compression on earlier JT histories](#compress-the-degree-eighteen-time-defect-in-two-bases)

### Compare the retained and enlarged opening histories

On the common 55-node grid with support cap six, the two-time signed degree-eighteen to degree-twenty return is $(-1.565810-0.581353i)\times10^{-6}$. The contraction of the two finite time histories agrees with the separate endpoint difference to $1.22\times10^{-19}$. Its scale integral and boundary reconstruct that same return to $1.36\times10^{-21}$. Sixteen time directions enclose coefficient compression on the numerical histories at $5.31\times10^{-14}$. The largest downward real contributions are support two at degree 20 and support four at degrees 19 and 20. Finite time and scale replay ([archive reference 539](#research-archive-539))

At degree twenty, the 99-node calculation lifts the same source and projects the same midpoint detector onto nine right cardinals per panel. The joint change in the two scaled complex reads is $9.25\times10^{-10}$ or less on this finite comparison, including the change of terminal projection. The initial support-two slope and support-four second derivative also agree closely on the two grids. Degree-twenty energy holdout ([archive reference 540](#research-archive-540))

At degree twenty-two the fixed signed direction reads $2.242729\times10^{-7}$, below its sufficient threshold, even though the joint norm is $1.145445\times10^{-6}$ and both individual moduli still exceed the normalized threshold. The support-two coordinate goes from $(-0.437160+1.079649i)\times10^{-6}$ at degree twenty to $(0.450445+0.968581i)\times10^{-6}$ at degree twenty-two. The latter history retains the imaginary support-two read as the larger contribution. Together these finite controls favor enclosing the two original complex coordinates and using their joint norm. The physical determinant still requires the occupied continuum error and the matching from the frozen energy histories. Degree-twenty-two control ([archive reference 541](#research-archive-541))

On the independent 99-node, degree-twenty-two replay, the fixed real read is $2.232062\times10^{-7}$ and the joint norm is $1.146549\times10^{-6}$. The two coordinates move by $1.8161\times10^{-9}$ in joint norm between the 55- and 99-node controls, compared with $1.33573\times10^{-6}$ between degrees twenty and twenty-two at 99 nodes. Subtracting the sufficient threshold and the five known charges from the finer degree-twenty-two center leaves over $4.4087\times10^{-7}$ for the unresolved joint error. An enclosure below this amount on the original detector suffices. It must include the physical occupied return through the higher primary degrees and occupations, the retained energy moment comparison, and the remaining numerical defects. The degree-twenty-two finite norm and its energy holdout quantify the required accuracy. Finer degree-twenty-two replay ([archive reference 542](#research-archive-542))

### Enclose the vacuum energy defect and locate the degree return

The vacuum-to-vacuum block has a real scalar kernel $J(r,t)$ on the exact C28 spectral square. Lift the stored native matrix into the orthonormal polynomial cardinals to make a kernel $J_N$. The complete energy mismatch, including the part orthogonal to the cardinals, is bounded in operator norm by $\big(\int\!\int |J-J_N|^2\,dr\,dt\big)^{1/2}$. Evaluate both kernels on split Gauss rules and use a Bernstein ellipse of parameter $\varphi^2$ on each subpanel, with only one variable complex at a time. The proof of the analytic envelope preserves the cancellation between the two heated spectral densities and the two inverse hyperbolic-sine factors. The symmetric part of the lifted kernel has at most the same error and gives a skew-adjoint generator after multiplication by the opening phase.

On the 99-node trial this gives a vacuum block generator error below $7.088\times10^{-5}$. Unitary Duhamel charges less than $2.585\times10^{-9}$ to the original two-detector norm with the frozen launch included. On the 55-node trial the corresponding charge is below $1.055\times10^{-7}$. The 52-point subpanel rule encloses the squared integral with analytic error below $1.6670\times10^{-20}$ on the 99-node comparison. The order-28 analytic bound was larger, while its summed samples agreed with the refined rule at the reported precision. This closes the vacuum block's energy comparison. Continuous vacuum-kernel enclosures ([archive reference 543](#research-archive-543)) · Arb implementation ([archive reference 544](#research-archive-544))

Keep the energy nodes, source, and detector fixed at 55. Raising the support cap from six to eight at degree 22 moves the two-coordinate read by $1.1332\times10^{-7}$. Raising the degree from 22 to 24 at support cap six moves it by $9.2984\times10^{-7}$. The next step, degree 24 to 26, moves it by $7.4809\times10^{-7}$. The degree-24 and degree-26 joint norms are $1.053434\times10^{-6}$ and $1.197133\times10^{-6}$. The two degree steps both exceed the earlier fine-grid degree-22 error allowance. These finite observations locate the dominant tested sensitivity in primary degree and leave its sign in the physical limit open. Occupation holdout ([archive reference 545](#research-archive-545)) · Degree 24 ([archive reference 546](#research-archive-546)) · Degree 26 ([archive reference 547](#research-archive-547))

The nearest point to zero in the convex hull of the degree-22, 24, and 26 reads gives a real direction whose minimum fitted read is $8.44998\times10^{-7}$. The normalized integer direction proportional to $(824300,495412,62431,266830)$ gives $8.41290\times10^{-7}$ on the degree-22 occupation holdout. Freeze it before the degree-28 run. At degree 28 the signed read falls to $4.62159\times10^{-7}$, leaving only $1.50788\times10^{-7}$ above threshold before any charges. The joint norm grows to $1.422877\times10^{-6}$ on the same holdout. This preserves a finite joint witness through the phase rotation and motivates an enclosure of both complex coordinates. Frozen direction ([archive reference 548](#research-archive-548)) · Degree-28 holdout ([archive reference 549](#research-archive-549))

The physical generator already reaches degree 24 on its first action. Take the unit test equal to the constant on $[5.9,6.1]^2$ in the exchange-even support-two primary of degree 24. With the fixed primary phase removed, its mixed first-pair kernel before testing and multiplication by the opening angle is
$$
\frac{
 e^{-\tau(E_r+E_t+2E_x)}
 \sqrt{\mu'(r)\mu'(t)\mu'(x)}\,G_1(r,x)G_1(t,x)
 }{4\sqrt{G_2(r,t)}}P_{24}(x^2;r,t).
$$
Here $x$ runs over the whole cold input aperture, and the normalized source includes its free phase. The two outgoing integrations are on the test cell. The physical equal-particle factor is $\sqrt2$. Analytic quadrature of the complex integral, with the opening angle and seed error included, gives real part in $[-0.132524627,-0.132524624]$ and imaginary part in $[0.016185443,0.016185446]$ in the phase-removed convention. After the original incident launch remainder, the norm of the first action outside degree 22 is larger than $0.133375$. This is a continuum lower bound from a single test in the omitted subspace. The propagated contribution to the detector uses the full signed dynamics. Degree-24 physical cell ([archive reference 550](#research-archive-550)) · Interval calculation ([archive reference 551](#research-archive-551))

### Test the shifted Volterra estimate on the actual residuals

For any real unit combination $q$ of the detector rows, set $z_q=Zq$, $F=\|f\|_{L^2}$, $G=Z^{\mathsf T}Z$, and $c=Z^{\mathsf T}f$. Testing ordinary Volterra integration on the unit function $\sqrt2\cos(\pi t)$ gives $\|V-aI\|\ge\sqrt{a^2+\pi^{-2}}$ for every real shift $a$. Its Volterra image is orthogonal to the test function. Consequently the possible downward correction allowed by the shifted norm estimate is at least
$$
F\|z_q\|\|V-aI\|-a\,q^{\mathsf T}c
\ \ge\ \pi^{-1}\sqrt{q^{\mathsf T}\big(F^2G-cc^{\mathsf T}\big)q}.
$$
The scalar under the square root is the Gram determinant of $f,z_q$. An orthogonal projection of both residuals can only decrease it. In particular, a positive lower bound on this determinant from a rigorously matched piece of the continuum would give a limitation on the whole shifted estimate.

On the finite degree-22 histories, the actions into degrees 23 and 24 alone give a sampled forward time norm of $2.32203$ and adjoint time norms of $2.35623\times10^{-5}$ and $2.15327\times10^{-5}$. The smallest directional value of the displayed lower bound is $1.57734\times10^{-5}$ on those samples, about 36 times the earlier $4.4087\times10^{-7}$ budget. A physical limitation for the continuum requires the corresponding projected residual intervals. Sampled time Gram ([archive reference 552](#research-archive-552))

Integrating the retained adjoint and enlarged forward harmonics directly gives $\Delta b_2=(4.299623-5.059552i)\times10^{-7}$ and $\Delta b_4=(6.183438+2.034382i)\times10^{-7}$. Their joint discrepancy from the independent finite endpoints is below $1.14\times10^{-19}$. The time compression bound on these numerical histories is $8.06\times10^{-13}$ in the joint norm. The degree-24 support-two and support-four sectors contribute the largest terms. Harmonic time and Golden scale replay ([archive reference 553](#research-archive-553))

The initial independently sampled contraction disagreed by $6.4572\times10^{-8}$, confined to the six-particle shells. Three and four BLAS threads span the same degree-23 and degree-24 six-particle primary spaces to within $2.20\times10^{-14}$ in the basis check, with almost a full sign change on some directions. Record the angular bases on the tapes and apply their overlap matrix before combining independent runs. On the same 24 time nodes the aligned contraction agrees with the harmonic result to $4.89\times10^{-19}$. The shell labels identify the subspace and its multiplicity. The actual basis vectors determine how its coordinates pair. Original discrepancy ([archive reference 554](#research-archive-554)) · Primary basis check ([archive reference 555](#research-archive-555)) · Aligned replay ([archive reference 556](#research-archive-556))

### Bound the return using spectral forms on the lifted packets

Set $K=-iH$ and let $V$ collect the lifted forward and backward packet columns, with rounded real frequencies in a diagonal matrix $D$. The full physical modal residual is $R=HV-VD$. For one forward and one backward frequency $E,D_i$, put $g(\omega)=e^{-i\omega}$ and let $\ell_{D_i,E}$ be its affine interpolant at the two frequencies, using the tangent at equality. The exact factor of the spectral measure between the two parent packets in the quadratic Duhamel term is
$$
-(\omega-D_i)(\omega-E)
\int_{0\le s\le t\le1} e^{-i[(1-t)D_i+(t-s)\omega+sE]}\,ds\,dt
= g(\omega)-\ell_{D_i,E}(\omega).
$$
This is the order-two Hermite–Genocchi formula and holds at coincident frequencies by continuity. It moves both residual factors onto the scalar spectral kernel. After including the launch and terminal coefficients and taking the real part, the remaining oscillatory coefficient has Hermitian rank at most two. The subtracted interpolation contributes an affine matrix function of $\omega$. [Divided-difference integral](https://arxiv.org/abs/math/0502036)

The physical fields commute, with $H=\lambda XY$, $X=SYS$, and $SV=V$ for the signed boundary exchange $S$. Write $h=xy$ and $s=x^2+y^2$ in their joint spectrum. For each $h\in[-1,1]$, $2|h|\le s\le1+h^2$. A proposed Hermitian bound on the adverse signed kernel of the form $A_0+hA_1+sA_2$ can therefore be checked on those two scalar curves. Its physical integral uses $\operatorname{tr}$ against
$$
V^\dagger V,\qquad (YV)^\dagger S(YV),\qquad 2(YV)^\dagger YV .
$$
For every selected packet the last two forms use one right-field action. If the resolved projection commutes with $S$, its orthogonal complement enters the exchange form only quadratically. This is where all-primary Wilson Parseval can supply a physical remainder. An interval-checked matrix bound and the corresponding physical packet forms would give the signed certificate. [Physical exchange folding](#fold-the-occupied-time-form-across-boundary-exchange) · All-primary single-field Parseval ([archive reference 50](#research-archive-50))

Additional spectral windows can use the original packet-residual relation directly. For real $a$ and $\eta>0$, put $L_{a,\eta}(H)=\eta^2[(H-a)^2+\eta^2]^{-1}$. Completing the square gives
$$
\langle\chi,L_{a,\eta}(H)\chi\rangle
=\inf_w\big(\|\chi-(H-a)w\|^2+\eta^2\|w\|^2\big).
$$
Substitute $\chi=Rc$ and test $w=Vc$. The Hamiltonian cancels in the trial residual and gives
$$
R^\dagger L_{a,\eta}(H)R
\preceq (D-a)V^\dagger V(D-a)+\eta^2V^\dagger V .
$$
The right side uses only the exact cardinal Gram. In particular the bound on a Ritz column's residual at its own frequency is $\eta^2$ times the parent column's squared norm. A different finite trial $w$ can tighten an individual form with one action on the packet difference. These window bounds constrain the physical residual spectral measure without choosing a higher primary cutoff.

The normalized incident packet already gives one physical window control. Use it as a constant trial, with frequency zero, and set the window width to $1/109$. Its residual is $H\eta$. The window inequality has right side $1/109^2$, while the degree-24 cell proves $\|H\eta\|>0.133375$. The Lorentz-window weight in the normalized residual is therefore below $0.00474$. This bounds a spectral read on the full physical initial action. The evolved occupied packets require their own window forms.

An abstract scalar control shows why to resolve a spectral window. In the constant-residual case the real triangular kernel is $(1-\cos\omega)/\omega^2$, with value $1/2$ at zero. The positive measures $(\delta_{-2\pi}+6\delta_0+\delta_{2\pi})/8$ and $(\delta_{-\pi}+\delta_{\pi})/2$ have the same first four moments, including mass. Their triangular reads are $3/8$ and $2/\pi^2$. Their $L_{0,1}$ reads are $3/4+1/[4(1+4\pi^2)]$ and $1/(1+\pi^2)$. Thus the extra window separates the two spectral models inside the allowed frequency interval. The C28 packet forms determine how much leverage the same kind of window has on the physical return.


### Enclose the first omitted two-particle return through one support

Let $z_\ell(s)$ be either matched, exchange-even, degree-22 adjoint and let $w(s)=P_{2,24}f_{24}(s)$ be the two-particle, degree-24 part of the enlarged forward history. Write $z_{\ell,0}$ and $z_{\ell,2}$ for the vacuum and two-particle parts of the adjoint. The full physical generator pairing on this shell is
$$
 \langle z_\ell,K w\rangle
 =-igA\,
 \langle C_R z_{\ell,0}+2A_R z_{\ell,2},\ \mathcal R A_Rw\rangle .
$$
The radial Wick insertion preserves the primary degree. In the term with a creator on $w$, the intermediate primary degree is at least 24, whereas annihilation from $z_\ell$ has degree at most 22. The two surviving terms pass through the unique one-support primary. There $\mathcal R$ swaps its two energy labels. The exact reduction therefore needs the vacuum and the twelve even two-particle degrees of the adjoint, along with $w$. There is no virtual primary sum in this shell's reduced form. [Physical mixed Wick product](#fold-the-occupied-time-form-across-boundary-exchange) · Matched mode archives ([archive reference 557](#research-archive-557))

The 55-node evaluation gives $(1.001963-2.399628i)\times10^{-7}$ and $(2.900228+0.594385i)\times10^{-7}$ for this shell in the two original detector coordinates. These reproduce the independently recorded degree-24 two-particle terms. In the first coordinate the vacuum and scattering contributions have imaginary parts $+1.942005\times10^{-7}$ and $-4.341633\times10^{-7}$. The decomposition ranks the actual energy regions contributing to this cancellation. Folded native evaluation and panel ranking ([archive reference 558](#research-archive-558)) · Independent harmonic shell sum ([archive reference 553](#research-archive-553))

For the continuum calculation, let $(r,x)$ denote the adjoint spectator and active labels, and $(t,y)$ the corresponding forward labels. Use the orthonormal Gauss cardinals to lift each stored packet to its original energy intervals. On a selected rectangle, integrate over $x$ and $y$ with one right-field kernel on each leg, then contract at $(r,t)$ after the swap. The vacuum uses the three labels $r,t,y$. This reduces each four-variable integral to two three-variable actions. Contract these forms against the exact time integral of the archived Ritz harmonics, with both complex phases retained. On a common energy square the clipping preserves exchange. For a single asymmetric rectangle, the integral is the specified part of the expanded folded form.

For each spatial quadrature estimate, vary one label at a time inside an ellipse in $|\operatorname{Im}s|<1/2$. The gamma recurrence puts the Wilson numerator in a polynomial in the squared labels. For real parts $a,b,c$ of the spectator, intermediate and active labels, respectively, the net exponential in a heated one-support kernel is bounded using
$$
 |b|+|c|-\max(|a|,|b|)-2\max(|b|,|c|)+\max(|a|,|c|)\le0 .
$$
With a single complex label, the remaining factors are bounded by the rational Wilson coefficients and the distance to the gamma and spectral-density zeros. For a one-axis kernel bound $M$ on a $\rho$-ellipse, the degree-$(2N-5)$ Chebyshev truncation has error at most $2M\rho^{4-2N}/(1-\rho^{-1})$. Multiplying by the degree-four cardinals stays within Gauss exactness. A telescoping sum over the axes and Cauchy–Schwarz in the exact cardinal norms then give an operator error for each block. The exact time matrix transfers those block errors to the two detector coordinates. [Bernstein ellipse estimates](https://www.chebfun.org/docs/guide/guide04.html#4.5-convergence-of-chebyshev-interpolants) · Wilson moments and interval quadrature ([archive reference 559](#research-archive-559))

On $[5.9,6.1]^2$ the unit degree-zero and degree-24 indicators have a physical Hamiltonian matrix element in $[0.0004252495158122545,0.0004252495158122546]$. On $[3.4,3.6]^2$ the corresponding interval is $[0.0020159729471241144,0.0020159729471241152]$. On the lifted histories the first detector's signed contributions from these two common-square cuts are about $-2.534\times10^{-15}+2.900\times10^{-15}i$ and $2.253\times10^{-12}-7.500\times10^{-12}i$. These contacts carry little of the time return of the actual packets. Normalized contacts and signed intervals ([archive reference 560](#research-archive-560))


Let the adjoint vacuum label run over $[0.65,2.05]$ and both forward labels over $[\sqrt{8.64},6.5]$. All eight panel products in this box have certified three-variable continuum integrals. The three largest occupied rectangles from the 55-node ranking also have certified four-variable integrals over their full panels. In the first detector the largest rectangle gives about $(0.963940-0.558540i)\times10^{-7}$. Moving its adjoint active label from $[\sqrt{8.64},\sqrt{19.2}]$ to $[\sqrt{19.2},6.5]$ gives $(-0.670225-0.124919i)\times10^{-7}$. The reversal of the real part persists in the continuum integrals. All panel intervals, including the two reflected vacuum pairs ([archive reference 561](#research-archive-561))

| Certified part of the folded form | Support-two detector, in units of $10^{-7}$ | Support-four detector, in units of $10^{-7}$ |
| --- | --- | --- |
| Complete compact vacuum box | $1.296605+1.720357i$ | $2.353026+0.406695i$ |
| Three occupied rectangles | $0.921252-0.718719i$ | $-0.230011-0.004386i$ |

The table shows rounded centers. The component radii of both compact totals are below $2.3\times10^{-15}$ before rounding. On the same fixed lifts, the complete one-support form changes by $3.5653\times10^{-10}$ in joint norm when the quadrature is refined from 55 to 99 nodes and by $4.8392\times10^{-14}$ from 99 to 121. These are whole-shell finite checks of the energy integral with unchanged time histories. In the first detector, the 121-node imaginary scattering contribution outside the three enclosed rectangles is still about $-3.63\times10^{-7}$. The complementary energy integral and the passage from the lifted histories to the physical evolution still enter the odd determinant budget. Compact continuum enclosures and full-shell quadrature holdouts ([archive reference 561](#research-archive-561))

A joint remainder bound can use the positive Gram on the intermediate space. Put $L_\ell=C_Rz_{\ell,0}+2A_Rz_{\ell,2}$ and $M=A_Rw$. If $P$ projects onto the resolved intermediate energies and $\widetilde P=\mathcal R P\mathcal R$, the complement of $\langle PL_\ell,\mathcal R\widetilde P M\rangle$ in the complete folded form is $\langle (1-P)L_\ell,\mathcal R(1-\widetilde P)M\rangle$. Define the two-by-two Gram $G_{\ell k}=\int_0^1\langle(1-P)L_\ell,(1-P)L_k\rangle\,ds$. Duality on the two detector coordinates and Cauchy–Schwarz in time give the joint charge
$$
 |g|A \sqrt{\|G\|_{\mathrm{op}}\int_0^1\|(1-\widetilde P)M\|^2\,ds}.
$$
Both norms use one-support fields. A complete intermediate projection involves the full active input integrals on each side. The individual rectangles above provide signed contributions to that calculation.

### Enclose the full two-particle energy return

Integrate the folded degree-24 two-particle term on the entire C28 spectral square. Keep the original 55-node Ritz histories and their exact piecewise degree-four cardinal lifts. For each interval of adjoint spectator energy, integrate both active labels and the forward spectator over $[0,\sqrt{336}]$. The seven adjoint spectator intervals partition the corner. Their sum includes the full vacuum and occupied terms for this shell.

Use a Bernstein ellipse of parameter $2.4$ on each of 25 Gauss subpanels, with imaginary height at most $0.4165$. The one-axis envelope uses the Wilson recurrence on short real boxes. For real $s$ and $|b|\le h$, the integral representation of $\operatorname{sinhc}$ bounds $|\operatorname{sinhc}(\pi(s+ib))|$ between $\cos(\pi h)\operatorname{sinhc}(\pi s)$ and $\operatorname{sinhc}(\pi s)$. Keep the heated decay and the cancellation of the real exponent in the earlier estimate. In a square-root link at index $j$, the factors $j\pm i(r\pm x)$ have real part at least $j-h$ in modulus. Using the local ranges of the real sums and differences gives lower and upper link bounds $L_j^-,L_j^+$. If $D_j^+$ bounds the magnitude of the diagonal multiplier, propagate the nonnegative recurrence majorant
$$
M_{j+1}=\frac{D_j^+ M_j+L_{j-1}^+M_{j-1}}{L_j^-}.
$$
The 64-point rule per subpanel uses 1600 energy nodes. The analytic Gauss error in each final coordinate is below $5.32\times10^{-14}$ after weighting by the Ritz coefficients. [Wilson recurrence](https://arxiv.org/abs/math/9602214) · Analytic Gauss rule ([archive reference 562](#research-archive-562)) · Full receipt ([archive reference 563](#research-archive-563))

Enclose the spectral coefficients and the lifted cardinals in Arb. The real Wilson calculation carries a binary64 center and a radius through the sampled recurrence. If the recurrence is $p_{j+1}=\alpha_jp_j-\beta_jp_{j-1}$, the propagated radius uses $|\alpha_j|e_j+|\beta_j|e_{j-1}$ and the two coefficient errors weighted by $|\widehat p|+e$. Add a product and subtraction rounding charge before integrating over the active label. The spatial Gram carries the positive dot-product error from both field actions into the exact complex time integral. The two resulting arithmetic charges are below $1.7390\times10^{-9}$ and $1.1713\times10^{-9}$. The compiled calculation contains the independent Arb interval for the largest occupied rectangle. Sample recurrence ([archive reference 564](#research-archive-564)) · Time contraction and interval transfer ([archive reference 565](#research-archive-565)) · Independent rectangle enclosure ([archive reference 561](#research-archive-561))

| Original detector coordinate | Real part of the full shell, in units of $10^{-7}$ | Imaginary part of the full shell, in units of $10^{-7}$ |
| --- | --- | --- |
| Support two | $[0.983316,1.018097]$ | $[-2.420292,-2.385510]$ |
| Support four | $[2.888979,2.912405]$ | $[0.582214,0.605640]$ |

The occupied energies outside the three previously enclosed rectangles give an imaginary contribution in $[-3.642,-3.611]\times10^{-7}$ in the support-two detector. This certifies the previously sampled large complementary scattering term. An independent Arb evaluation at the exact original 55 Gauss nodes encloses the same folded collocation to binary64 reporting precision. Subtracting it from the full continuum intervals bounds the norm of the two-coordinate change by $3.273\times10^{-9}$. The comparison holds for the complete degree-24 two-particle shell on these fixed histories. Exact collocation ([archive reference 566](#research-archive-566)) · Full integrals, complements and collocation comparison ([archive reference 563](#research-archive-563))

For an omitted exchange-even component $w_{n,d}$ of occupation $n\ge2$ and degree $d>22$, the same selection argument gives
$$
\langle z_\ell,Kw_{n,d}\rangle
=-igA\,\langle C_Rz_{\ell,n-2}+2A_Rz_{\ell,n},\,\mathcal R A_Rw_{n,d}\rangle .
$$
In particular the remaining degree-24 four-particle term passes through a three-particle intermediate sector and has a finite matched joint norm of $4.2884\times10^{-7}$. Its continuous energy form and the comparison of the lifted histories with full physical evolution remain in the determinant budget. Independent finite shell decomposition ([archive reference 553](#research-archive-553))


### Integrate all primary degrees on the momentum simplex

In the C28 zero-signal branch, all support particles have weight one. In the canonical momentum representation of the $n$-particle sector write $p_i=q u_i$ with $q=\sum_i p_i$ and $\sum_i u_i=1$. In flat $dq$ and normalized Dirichlet $(2,\ldots,2)$ measure $d\pi_n(u)$, the angular wavefunction is
$$
F(\ell,q,u)=
\frac{q^{(n-1)/2}\,\psi(\ell;q u)}{\sqrt{\Gamma(2n)}\prod_i\sqrt{u_i}} .
$$
The opposite parabolic generator resolves the angular Jacobi operator with eigenvalue $d(d+2n-1)$ on the orthogonal polynomial space of exact degree $d$. This is the physical primary grading, including every Bose-symmetric copy. Degree zero consists of the angular constants at each $q,\ell,n$, with the vacuum included. Both boundary Hamiltonians preserve the grading. [Momentum conventions and primary decomposition](https://arxiv.org/html/2611.15452v1#S3.SS1)

Lift the fractions to squared block lengths $u_i=|\omega_i|^2$ on $S^{4n-1}$, with four real coordinates per block. The sphere's normalized surface measure induces $d\pi_n$. The polynomials of degree at most $d$ in the block lengths come from the block-rotation-invariant spherical harmonics of degrees $0,2,\ldots,2d$. Taking the orthogonal difference identifies the primary $d$ space with harmonic degree $2d$. With $\rho=\varphi^2$, the spherical Poisson operator at radius $r=\varphi^{-\sigma}$ therefore gives the Golden scale operator $S_\sigma=\rho^{-\sigma D}$, where $D$ is the primary degree. [Spherical Poisson integral](https://arxiv.org/abs/1511.05986)

Average the Poisson denominator over the independent orientations of the blocks. Using the Gamma inverse-power integral and the moment generating function $2I_1(z)/z$ of a coordinate on $S^3$ gives one real scale integral for the resulting kernel,
$$
(S_\sigma F)(u)=\int K_r(u,v) F(v)\,d\pi_n(v),\qquad
K_r(u,v)=\frac{1-r^2}{\Gamma(2n)}
\int_0^\infty h^{2n-1}e^{-(1+r^2)h}
\prod_{i=1}^n\frac{2I_1(2rh\sqrt{u_iv_i})}{2rh\sqrt{u_iv_i}}\,dh .
$$
Each factor at zero is one. The kernel is symmetric and positive, with unit mass in $v$. Bose symmetry is preserved by simultaneous permutation of the blocks. The scale integration stays one-dimensional at every occupation. The remaining simplex has dimension $n-1$. [Modified Bessel integral representation](https://dlmf.nist.gov/10.32.E2)

Use $h=\rho^j y/109$ on $1\le y\le\rho$. Let $\beta=1+r^2-2r\sum_i\sqrt{u_iv_i}\ge(1-r)^2$. The bound $2I_1(z)/z\le e^z$ gives an upper bound $(1-r^2)\beta^{-2n}\Gamma(2n,\beta H)/\Gamma(2n)$ on the scale tail above $H$. The lower tail below $h_0$ is at most $(1-r^2)h_0^{2n}/\Gamma(2n+1)$. The 32- and 40-point Golden-cell rules enclosed two sample kernels in Arb, with outward intervals agreeing with independent positive expansions of the spherical denominator. The four-particle simplex replay gave the constant and quadratic reads to $9.60\times10^{-12}$ and $1.44\times10^{-12}$ on the finer spatial rule. The grouped pair and four-particle degree-24 controls agreed with $\rho^{-24\sigma}$ times their input values to $1.42\times10^{-14}$ in absolute error. For an infinite-degree complex pair packet the scale interval $[1/4,3/4]$ above degree 22 gave $0.00018396437424044-0.00001779127749313i$. The independent finite Jacobi sum differed by $3.82\times10^{-17}$, with a separate analytic bound on its remaining degrees of $2.13\times10^{-17}$. These are checks of the angular operator. Implementation ([archive reference 567](#research-archive-567)) · Kernel intervals and numerical controls ([archive reference 568](#research-archive-568))

#### Insert the integral into the original signed return

Let $P$ be the exact degree-through-22 projection on the physical energy corner, and $Q=I-P$. Use the exact retained adjoint $z_\ell(t)=e^{(t-1)PKP}v_\ell$ for the original normalized detector row and the full forward evolution $u(t)=e^{tK}\eta$. Put $a_\ell(t)=-QKz_\ell(t)$ and $b(t)=Qu(t)$. The difference from the exact degree-22 endpoint is $\int_0^1\langle a_\ell(t),b(t)\rangle dt$. For these exterior states the Golden Bridge gives
$$
\langle a_\ell,b\rangle
=(\ln\rho)\int_0^\infty
\langle D^{1/2}S_{\sigma/2}a_\ell,D^{1/2}S_{\sigma/2}b\rangle\,d\sigma.
$$
The integral converges absolutely by applying the spectral theorem to the two positive diagonal integrals and Cauchy–Schwarz. On any finite interval $[\sigma_0,\sigma_1]$ the scale contribution is exactly $\langle a_\ell,(S_{\sigma_0}-S_{\sigma_1})b\rangle$. This evaluates scale intervals by two Poisson reads. The tail above $\sigma=1$ is at most $\rho^{-23}$ in operator norm on $Q$. Using $\|K\|\le109$, the norm-one incident state and the detector norm bound $3.640884\times10^{-5}$ gives a joint tail charge below $9.666\times10^{-13}$. If a packet has $D^\alpha$ norm for $0<\alpha\le1$, the omitted scale interval $[0,\epsilon]$ can also be bounded by $(\epsilon\ln\rho)^\alpha\|D^\alpha a_\ell\|\|b\|$ using $\min(1,x)\le x^\alpha$. [Signed Duhamel and detector normalization](#continuous-signed-return-on-the-original-c28-detector) · Scale bounds ([archive reference 568](#research-archive-568))

The filter acts on the exterior states at the location specified by the return. The incident packet satisfies $S_{1/24}\eta=\eta$, and its certified degree-24 first action gives
$$
\|[S_{1/24},H]\eta\|\ \ge\ (1-\rho^{-1})\|P_{2,24}H\eta\|\ >\ 0.08243.
$$
Here $H=iK$ is the opening Hamiltonian. The positive tail bound uses the location of the filter after the physical action. Original omitted degree-24 first action ([archive reference 550](#research-archive-550)) · Commutator and scale enclosures ([archive reference 568](#research-archive-568))

#### Apply the opening in the same continuous variables

The same momentum chart supplies the full field action. In the right gauge $L_q=-\tfrac12\partial_\ell^2+(q+2)e^{-\ell}$ and $H_R$ corresponds to $L_q/6$. At fixed $q$ use the one-dimensional Kontorovich–Lebedev transform for $L_q$, with the original cutoff $s\le\sqrt{336}$ and heat multiplier $\exp(-.45s^2/12)$. Between the two heats the native right field is $e^{-\ell}(a^\dagger(\sqrt p)+a(\sqrt p))$ as a form. Creation inserts one momentum with bosonic symmetrization, and annihilation integrates one momentum. In the one-sided energy chart this insertion can also use the Gauss hypergeometric kernel $F_1$ for the length integral. Transform back by the length-dependent dilation before reflecting to the left field. In canonical momentum gauge the reflection combines complex conjugation with the tensor Hankel transform of kernel $J_1(2\sqrt{pv})$. Project both boundary energies to the same corner. This defines the action $H=gA X_L X_R$ on functions of the continuous momenta, with all primary degrees present. [Canonical gauge and heat regularization](https://arxiv.org/html/2611.15452v1#S2.SS2) · [Hankel reflection](https://arxiv.org/html/2611.15452v1#S2.SS1) · [One-sided energy insertion](https://arxiv.org/html/2611.15452v1#S7.SS2) · [Native field normalization](jt-causal-receiver-convergence.md#build-the-receiver-in-joint-boundary-energies)

For the physical evolution one can apply Chebyshev polynomials of $H/109$ using these continuous actions. The golden ellipse of radius $\rho$ gives the uniform order-$m$ exponential remainder $2\exp(109(\rho-\rho^{-1})/2)\rho^{-(m+1)}/(1-\rho^{-1})$ at unit time. At order 135 the joint normalized detector charge from this polynomial tail is below $1.420\times10^{-8}$. If each Chebyshev recurrence step has a physical vector defect bounded by $\epsilon$, the Bessel coefficients and the second-kind recurrence bound give an additional joint detector charge below $1.893\epsilon$. The next continuum calculation is to enclose the momentum-space field actions on the evolving source and adjoints. The exact angular integral and its numerical controls leave the odd Choi determinant open. [Chebyshev expansion and recurrence bound](#trace-the-dark-population-one-boundary-fibre-at-a-time) · Physical norm and propagation budgets ([archive reference 568](#research-archive-568))


### Apply the momentum opening to the original cold packet

Take the first mixed creation $C_RC_L\eta$ of the C28 opening. Write $R=\sqrt{336}$ and $h(s)=e^{-.45s^2/12}$. The cold source is the same normalized length Gaussian, compact energy taper and free phase as in the original test. Write $\eta_\mu$ for its wavefunction in $d\mu$. Apply the left creator first. It preserves the incident right energy $s$, then the right creator preserves the left energy produced in the first insertion. Both fields include the original heat and energy cut. This order makes the two right-gauge computations explicit. [Vacuum creation in joint energies](https://arxiv.org/html/2611.15452v1#S7.SS5) · Original cold source and energy-cell executable ([archive reference 551](#research-archive-551))

At outgoing right energy label $t$, total momentum $q$ and fraction $u=p_1/q$, set
$$
B(s,p)=\int_0^R h(r)\,F_1(s,r;p,0)\,d\mu(r).
$$
Use the weight-one insertion kernel $F_1$. In normalized Beta $(2,2)$ angular measure, the momentum wave after the two creations is
$$
\frac{q^{3/2}h(t)}{8\sqrt3}
 \int_{\rm cold}\eta_\mu(s)h(s)^2
 \sum_{i=1}^2 F_1(t,s;q,p_i)B(s,p_i)\,d\mu(s),\qquad
 (p_1,p_2)=(qu,q(1-u)).
$$
The two terms add by Bose symmetry. The factor includes the native $1/2$ on each creation and the change from $dp_1\,dp_2$ to $dq\,d\pi(u)$. Multiplying by $\sqrt{\mu'(t)}$ changes the final right-energy density to flat measure. This formula evaluates the full angular wave at a prescribed $(t,q)$. [Insertion kernel](https://arxiv.org/html/2611.15452v1#S7.SS2) · [Radial normalization](https://arxiv.org/html/2611.15452v1#S7.SS4) · [Native field normalization](jt-causal-receiver-convergence.md#build-the-receiver-in-joint-boundary-energies)

Let $j_d$ be the normalized Jacobi $(1,1)$ polynomial with positive endpoint at $u=1$. For even $d$ the two angular assignments give equal integrals. Testing in the exact angular and radial decompositions gives the common kernel identity
$$
\int j_d(u) F_1(t,s;q,qu)F_1(s,r;qu,0)\,d\pi(u)
=
\frac{\sqrt6}{q^{3/2}}\chi^{2+d}_{r,t}(q)
\frac{G_1(r,s)G_1(t,s)}{\sqrt{G_2(r,t)}}P_d(s^2;r,t).
$$
Here $P_d$ is the normalized native Wilson recurrence and $\chi$ is the real radial function. To obtain the identity at each real $r,s,t,q>0$, localize the incoming wave in $s$ and the left-energy multiplier in $r$ and use continuity of the two kernels. The oscillator sign and the radial phase cancel in the positive-ending Jacobi convention, giving the phase-removed Wilson form of the original indicator. This yields two evaluations on the same cold state, one using the momentum wave and one projecting a single Wilson degree. Primary sign and Wilson phase ([archive reference 311](#research-archive-311)) · Continuum momentum pilot ([archive reference 569](#research-archive-569))

For the interval calculation, the Bessel-product formula bounds the analytic $F_1$ kernel with shifted momenta of real part at least $c>0$. If one energy has imaginary magnitude at most $h<1$, the bound is $c^{-1}(\pi h/\sin\pi h)^2$. Splitting the $u$ interval keeps the shifted momenta in the right half plane. A polynomial of degree $2N-3-d$ approximates the smooth kernel while leaving the Jacobi polynomial and the Beta factor inside Gauss exactness. Cauchy–Schwarz bounds the integral and sampled absolute angular weight by one. The analytic cold-packet bound follows by majorizing the Bessel cosine integral using $\cosh v\ge e^v/2$ and integrating the Gaussian length transform. [Bessel product and insertion normalization](https://arxiv.org/html/2611.15452v1#S7.SS2) · Independent fibre intervals ([archive reference 570](#research-archive-570))


The degree-24 density was enclosed independently at $(r,t,q)=(6,6,36)$ and $(5.94,6.08,64)$. The momentum and Wilson intervals overlap at each point, with complex differences bounded by $4.243\times10^{-10}$ and $6.601\times10^{-10}$. On the whole original $[5.9,6.1]^2$ test cell, fix $q=36$ and evaluate the angular read with the momentum kernels. Divide by the real radial test at each spectral node to recover the physical coefficient. Its sampled values are strictly positive. For analytic error in the two output labels and the cold input, use the equivalent Wilson kernel and its three-term recurrence majorant. The spectral quadrature samples themselves use the continuous momentum field. This closes the original cell with 16 nodes per output label, 160 cold nodes and 260 angular nodes. Fibre enclosure ([archive reference 570](#research-archive-570)) · Cell enclosure ([archive reference 571](#research-archive-571))

| Component | Continuum momentum interval on the original unit test |
| --- | --- |
| Real | $[-0.13252462601765383,-0.13252462555355762]$ |
| Imaginary | $[0.01618544458695862,0.016185445051054768]$ |

Both intervals lie inside the independently archived Wilson enclosure. After the existing physical launch charge, the omitted first-action norm on the original incident state exceeds $0.13337526017$. This calculation concerns the first generator action. Complete momentum receipt and source comparison ([archive reference 572](#research-archive-572)) · Earlier Wilson interval ([archive reference 550](#research-archive-550))

Apply the Golden Poisson operator directly to the sampled angular wave at $t=6,\ q=64$ with all degrees present in its momentum formula. The refined degree-24 coefficient agrees with the Wilson coefficient to $8.71\times10^{-9}$. At scale $1/4$ its Poisson projection agrees with $\rho^{-6}$ times its unfiltered coefficient to $2.33\times10^{-16}$. At this momentum sample about 58.2 percent of the angular squared norm lies above degree 22. The first coarse rule gave a large shape discrepancy. The high-order Jacobi diagnostic also became unstable with generic polynomial evaluation and was replaced by the normalized Gegenbauer recurrence. At the refined quadrature the signed omitted angular read at $u=0.37$ across scales $[1/8,1/2]$ is about $-0.01048790+0.00095396i$ before the pulse factor. The pointwise norm and Poisson computations are numerical convergence checks. The full propagated detector overlap still requires repeated physical field actions and their residual bounds. Refinement histories, sampled angular wave and signed scale reads ([archive reference 572](#research-archive-572))

### A joint signed criterion for the C28 Choi blocks

Use the exact continuum C28 one-signal outputs $X,Z$ of the polarized receiver. Here $X=B_0^{(1)}S_0\eta$ and $Z$ includes both the centered Alice zero-signal history and the rotating absorption of her retained two-signal history. Put $t_0=109/12$, $Y=t_0 Z$, and $P_\pm=\|X\pm Y\|^2$. A sufficient condition for **both unrestricted partial-transpose determinants to be strictly positive** is

$$
W=(1-\kappa)P_+-(1+\kappa)P_->3.47\times10^{-11},
\qquad \kappa=\frac{4}{109}.
$$

The two-signal amplitude enters coherently in each $P_\pm$. The subtraction uses the same calibrated phases, opening and Bob pulse train as the even receiver. [Polarized receiver and weak-pulse estimates](#polarize-the-even-gain-in-two-positive-receiver-reads) · Even error ledger ([archive reference 420](#research-archive-420))

For the even sign, write $S=P_++P_-=2(\|X\|^2+t_0^2\|Z\|^2)$ and $\Delta=P_+-P_-=4t_0\operatorname{Re}\langle X,Z\rangle$. The weak covariance error is at most $\omega=2.470\times10^{-15}$. The weak and higher-signal estimates give $\|x_C\|\le\|X\|+\epsilon_x$ and $\|z_C\|\le\|Z\|+\epsilon_z$ with $\epsilon_x=2.419\times10^{-9}$ and $\epsilon_z=1.658\times10^{-7}$. Use the outward energy charges $\delta_x=2.519\times10^{-9}$, $\delta_z=2.935\times10^{-8}$ and $\delta_{\rm out}=8.443\times10^{-13}$. Substitution into the physical covariance estimate gives

$$
4t_0 G_{\rm full}\ge\Delta-A_*-B_*\sqrt S,\qquad
A_*=4t_0(\omega+\delta_x\delta_z+\delta_z\epsilon_x+\delta_x\epsilon_z+\delta_{\rm out}),\qquad
B_*=\frac{4t_0}{\sqrt2}\sqrt{\delta_z^2+(\delta_x/t_0)^2}.
$$

The coefficient of $\sqrt S$ follows by Cauchy–Schwarz on the two norms. The inequality $B_*\sqrt S\le\kappa S+B_*^2/(4\kappa)$ shows that $4t_0G_{\rm full}\ge W-A_*-B_*^2/(4\kappa)$. The last two terms sum to less than $3.467\times10^{-11}$ using the displayed outward charges. Positive $G_{\rm full}$ implies $r>0.451387p$ and a positive even determinant when $p>0$. Energy charges ([archive reference 415](#research-archive-415)) · [Even population criterion](#use-alices-retained-port-to-sharpen-the-even-block-test)

For the odd sign, the same read obeys the identity

$$
W=2(\kappa^{-1}-\kappa)\|X\|^2-2\kappa\|Y-\kappa^{-1}X\|^2.
$$

The threshold forces $\|X\|>7.984\times10^{-7}$. Project the full incident output onto the retained left energies and one signal. The forward energy error there is at most $\delta_x$ and the corner one-signal weak remainder is below $10^{-13}$. Thus $\sqrt{2p}\ge\|X\|-\delta_x-10^{-13}$, so $p>3.16\times10^{-13}$. With $q>0.4999999579996$ and $|c|<1.364514\times10^{-7}$ this gives $pq-|c|^2>1.39\times10^{-13}$. [Weak charge and signal grading](#polarize-the-even-gain-in-two-positive-receiver-reads) · Unrestricted bright diagonal and coherence ([archive reference 130](#research-archive-130))

#### Transfer the recorded receiver read to the continuum

The archived $C=28$ replay through degree ten, support cap four and 55 energy nodes gives $\widehat W\in[1.64047249,1.64047251]\times10^{-10}$ for this choice of $\kappa$. Let $\widehat w_\pm$ be its rounded Bob output vectors in their isometric energy-cardinal embedding. For the corresponding exact continuum outputs $w_\pm=X\pm Y$, pad the one-signal output by zero in the other signal sectors when comparing them. Define $E^2=\|w_+-\widehat w_+\|^2+\|w_--\widehat w_-\|^2$. For $a=1-\kappa$, $b=1+\kappa$, and any $\lambda>b$, completing the square in each output gives

$$
W\ge\frac{\lambda a}{\lambda+a}\|\widehat w_+\|^2
      -\frac{\lambda b}{\lambda-b}\|\widehat w_-\|^2-\lambda E^2 .
$$

Taking $\lambda=5/2$ and using the archived lower plus and upper minus probabilities gives $W>3.57\times10^{-11}$ if $E\le5.0\times10^{-6}$. This tolerance includes the physical launch, the unit-time opening, and the comparison of the reduced continuum Bob maps with the recorded full finite Bob outputs. The archived probabilities supply the centers for the comparison. The physical error $E$ still needs an enclosure. Finite output tape and probability intervals ([archive reference 424](#research-archive-424))

#### Apply the Golden Bridge integral to the joint receiver error

Propagate the three launch components $\boldsymbol\xi=(\eta,\alpha V_A\eta-g\eta,\alpha W_A\eta)$ in a direct sum. The first two use the zero-signal opening and the last uses the two-signal opening. Write $K$ for their skew-adjoint generator and $T_\pm f=B_0^{(1)}f_0\pm t_0(B_0^{(1)}f_1+B_2^R f_2)$ for the terminal map. All particles have weight one. In the two-signal opening use the same Dirichlet angular formula on the simplex of all momenta, symmetrize within each species, and preserve the two signal momenta in the right support creation or annihilation. The left action still follows by the full reflection. [All-degree angular kernel](#integrate-all-primary-degrees-on-the-momentum-simplex) · [Continuous field and reflection](#apply-the-opening-in-the-same-continuous-variables)

For a differentiable trial $\widetilde u(s)$ set $r=K\widetilde u-\dot{\widetilde u}$ and $z(s)=e^{(s-1)K}T_\pm^*h$ for an output test $h$. The real error read equals the launch error paired with $z(0)$, the terminal difference $T_\pm\widetilde u(1)-\widehat w_\pm$ paired with $h$, and $\int_0^1\operatorname{Re}\langle z(s),r(s)\rangle ds$. For the exact primary projection $P=\mathbf1_{D\le22}$ with $Q=I-P$, the exterior part of the last term is

$$
(\log\rho)\int_0^1\!\int_0^\infty
\operatorname{Re}\big\langle D^{1/2}S_{\sigma/2}Qz(s),
                            D^{1/2}S_{\sigma/2}Qr(s)\big\rangle\,d\sigma\,ds .
$$

This is a real signed integral in both opening time and Golden Bridge scale. Over a finite scale interval its inner integral uses the difference of two Poisson reads. In the comparison with exact projected opening histories, $\|Qr_j(s)\|\le109\|\xi_j\|$ in each launch component. Using $\|B_0^{(1)}\|<5.284\times10^{-5}$, $\|B_2^R\|\le1$, $\|\xi_1\|<1.68$, and the first weak Alice bound $\|\xi_2\|<4.40\times10^{-4}$, the contribution from $\sigma>1$ to the joint two-output norm is at most

$$
\sqrt2\,109\,\rho^{-23}
\left[5.284\times10^{-5}(1+1.68t_0)+4.40\times10^{-4}t_0\right]
<1.9\times10^{-10}.
$$

The remaining calculation must enclose the propagated contribution at scales between zero and one, together with launch, retained evolution and terminal comparison errors, tightly enough to give the lower bound on $W$. Both physical determinant signs remain open. [Golden scale identity and endpoint bounds](#insert-the-integral-into-the-original-signed-return) · Uniform opening norm ([archive reference 534](#research-archive-534)) · Signal-resolved weak bounds ([archive reference 426](#research-archive-426))

#### Keep the positive and negative support contributions in the Golden integral

Use the support particles' own primary degree $D_s$, defined by their diagonal lowest-weight decomposition before coupling it to the signal representation. At fixed support occupation it acts in the support momentum fractions with the Dirichlet Poisson kernel above. The right boundary Hamiltonian uses the support total momentum and preserves $D_s$. The left Hamiltonian and the reflection also preserve it because the support primary spaces are invariant under the support $\mathfrak{sl}_2$ action. Bob's signal field acts as the identity on the support variables in the length gauge. Dressing by the two Hamiltonians, pulling back the left field, and applying pulse phases preserve these labels. Thus $B_0^{(1)}$ and $B_2^R$ both intertwine $D_s$ and support occupation between their input and output sectors. The opening changes the support particles and their internal degree. [Canonical matter representation](https://arxiv.org/html/2611.15452v1#S2.SS1) · [Support angular integral](#integrate-all-primary-degrees-on-the-momentum-simplex)

Write $w_\pm=X\pm t_0Z$, $a=1-\kappa$, $b=1+\kappa$, and $P=\mathbf1_{D_s\le10}$ on Bob's output. For $Q=I-P$ and $S_\sigma^s=\rho^{-\sigma D_s}$ the signed observable is exactly

$$
W=a\|Pw_+\|^2-b\|Pw_-\|^2+
(\log\rho)\int_0^\infty\!\!
\left[a\|D_s^{1/2}S_{\sigma/2}^sQw_+\|^2-
      b\|D_s^{1/2}S_{\sigma/2}^sQw_-\|^2\right]d\sigma .
$$

A lower bound can discard the positive exterior integral. The negative term is a positive scale integral of the minus packet, with its sign and weight applied at the end. In each sector the two signal histories remain coherent. This projection can be applied to the prepared terminal tests before the backward opening because Bob intertwines it. [Scale integration on the omitted subspace](#insert-the-integral-into-the-original-signed-return)

There is also a signed correction version on the original recorded outputs. Let $\delta_\pm=w_\pm-\widehat w_\pm$ and

$$
L=\operatorname{Re}\left(a\langle\widehat w_+,\delta_+\rangle-
                         b\langle\widehat w_-,\delta_-\rangle\right).
$$

Expansion of the squares gives $W\ge\widehat W+2L-b\|\delta_-\|^2$. It suffices to prove $L\ge-4.58\times10^{-11}$ and $\|\delta_-\|\le6.0\times10^{-6}$ on the original degree-ten archive. The terminal tests $aB^\dagger\widehat w_+$ and $-bB^\dagger\widehat w_-$, with $B=(B_0^{(1)},B_2^R)$ on the two launch sectors, give one real adjoint error integral for $L$. Since the degree-ten archive is supported in $D_s\le10$, the square on the minus error is the sum of $\|P\delta_-\|^2$ and the positive exterior integral above. The sufficient inequality permits arbitrary plus-branch error orthogonal to the signed terminal test. Archived plus and minus reads ([archive reference 424](#research-archive-424)) · [Opening error identity](#apply-the-golden-bridge-integral-to-the-joint-receiver-error)

#### Bound both sides of the support occupation boundary

Write $N$ for the number of support pairs. Both polarized launches start at $N=0$. In either signal sector the opening has adjacent coupling norm bounded by $\gamma=27.234617$. For any $h>0$, apply the bounded weight $\exp(h\min(N,j))$. The Hermitian part of the conjugated skew generator has norm at most $2\gamma\sinh h$ because the diagonal stays skew and the two adjacent links gain the factors $e^{\pm h}$. The weighted evolution, in either time direction and with any support truncation, has growth at most $\exp(2\gamma |t|\sinh h)$. This follows by differentiating the weighted norm squared. A terminal Bob map preserves $N$ and therefore commutes through the weight as an intertwiner. Uniform adjacent coupling ([archive reference 528](#research-archive-528))

Let $\mu_0=5.284\times10^{-5}$ and $\mu_2=0.50482$ bound the two Bob maps. The second follows from $\sin(\sqrt2 L_B B_{\rm lab})$ with $L_B=6.666980$ and $B_{\rm lab}<0.056123653$. The first-weak Alice pair launch obeys

$$
\|W_A\eta\|\le\sqrt2 H_{\rm w}\int_0^{A_{\rm lab}}\min(1,L_B u)\,du
<2.1510\times10^{-4}.
$$

Here $H_{\rm w}=0.000941450$ and $A_{\rm lab}<0.236546958$. Before her weak insertion the rotating ground port has norm bounded by $\min(1,L_Bu)$. Use the existing $2.447$ bound on either zero-signal launch. Thus either receiver output, with or without support truncation, has norm at most

$$
M=2.447\mu_0+t_0\mu_2(2.1510\times10^{-4})<0.001116 .
$$

In particular the negative degree tail at scales $\sigma>2$ in the preceding squared-output integral costs at most $bM^2\rho^{-22}<8.3\times10^{-16}$. Original pulse constants ([archive reference 78](#research-archive-78)) · [Bob rotating gain](#charge-bobs-high-energy-input-by-its-signal-number) · [Polarized launch norm](#compare-the-two-physical-phased-probabilities-directly)

Let $W_p$ use the exact opening compressed to $N\le p$, keeping all primary degrees and continuous energies. The difference of two squared receiver norms is the real pairing of the output difference with the sum of the exact and compressed outputs. Insert Duhamel into the difference. For each input sector $i$, the residual is supported at $N=p+1$ and costs $\gamma\|\xi_i\|e^{-hp+2\gamma t\sinh h}$ by the weighted bound. The backward test has norm at that interface at most $2\mu_i M e^{-h(p+1)+2\gamma(2-t)\sinh h}$. This uses the weight on both final histories, the support-preserving Bob map, and then the backward evolution. The products are uniform in $t$. Summing the two input sectors and the two probability signs gives

$$
|W-W_p|\le 4\gamma M^2
\int_0^1\exp\!\big[-h(2p+1)+4\gamma\sinh h\big]\,dt .
$$

At the Golden tilt $h=\log\rho$ one has $2\sinh h=\sqrt5$. The bound is below $2.65\times10^{-12}$ at $p=72$, $3.86\times10^{-13}$ at $p=73$, and $6.0\times10^{-14}$ at $p=74$. This includes every excursion beyond the occupation ceiling that returns before Bob's measurement. The degree and time residuals inside the resulting occupation range still enter the sign test.

#### Integrate Alice's high signal degree before the opening

The internal degree $D_{\rm sig}$ of the two signals, taken before coupling their representation to the supports, is conserved during the two-signal opening. The support field changes only support momenta and the free boundary energies respect the separate signal irreducible representations. The same Golden operator on the two-signal fractions therefore commutes with that opening. Its tail can be charged on the initial $W_A\eta$ once.

For the finite pulse approximation $\Psi_n$ keep the exact pre-insertion rotating history. On the charge-three evolution after the weak insertion keep Dyson orders through $n-1$ for even $n$. Only even orders contribute to the excited two-signal port. Cumulative angle gives the unitary remainder $(\sqrt3 L_B(A_{\rm lab}-u))^n/n!$. Integrate this against the source norm $\sqrt2 H_{\rm w} L_B u$. The beta integral yields

$$
\|W_A\eta-\Psi_n\|\le
\frac{\sqrt2 H_{\rm w}L_B A_{\rm lab}^{2}(\sqrt3 L_B A_{\rm lab})^n}{(n+2)!}.
$$

At $n=16$ the bound is below $7.46\times10^{-13}$ on the full launch, or $4.85\times10^{-12}$ in the joint receiver norm after the two factors $t_0\mu_2$. The remaining launch-degree charge uses a positive scalar. For any $d_*>0$ and $\tau>0$,

$$
\|\mathbf1_{D_{\rm sig}\ge d_*}W_A\eta\|
\le 7.46\times10^{-13}+
\left[\frac{\log\rho}{1-\rho^{-\tau d_*}}
   \int_0^\tau \|D_{\rm sig}^{1/2}S_{\sigma/2}^{\rm sig}\Psi_{16}\|^2\,d\sigma
\right]^{1/2}.
$$

This follows from $I-S_\tau^{\rm sig}\ge(1-\rho^{-\tau d_*})\mathbf1_{D_{\rm sig}\ge d_*}$. The integral uses only Alice's two physical pulses. The squared norm of any certified lower-degree component can be subtracted with its own Golden weight before the division. The local positive integral and the signed opening return in the retained signal sectors remain to be evaluated. [Alice preparation and pulse order](#physical-alice-preparation) · [Full angular kernel](#integrate-all-primary-degrees-on-the-momentum-simplex)

#### Integrate the original phased gain by support sector

Integrate $K_\theta(H_R)$ on the exact energy cardinals of the saved degree-sixteen and degree-eighteen C28 endpoints, using the same 218 subdivisions per Golden shell and 872 outgoing cells. The complete occupation and degree groups on the zero-signal waves label the support primary spaces. For each support occupation count the degree multiplicities by the difference of adjacent symmetric mode counts. This matches the archived row mask. Positive integration of the cardinal Grams gives separate probabilities below and above degree ten in each occupation. These are the bare zero-signal probabilities on the frozen histories. Sector integration code ([archive reference 573](#research-archive-573)) · Both matched archives and interval ledger ([archive reference 574](#research-archive-574))

On the degree-eighteen replay at least $53.41$ percent of the plus probability lies above degree ten. Retain every primary in the first support pair, and degrees through ten at every support occupation. Call this projection $P_*$ and let $D_{+,*}=\|C_\theta P_* f_+\|^2$, $D_-=\|C_\theta f_-\|^2$ on the physical zero-signal histories. The frozen $D_{+,*}$ is above $2.78822\times10^{-10}$ at degree eighteen and $3.11955\times10^{-10}$ at degree sixteen. The two total frozen minus upper bounds are $6.35326\times10^{-11}$ and $6.00520\times10^{-11}$ respectively. The support split sums to the independent refined degree-eighteen detector intervals. Refined all-support read ([archive reference 443](#research-archive-443))

Use the existing local comparison $K_\theta\ge m K_0$ through label $654/109$ and $K_0<\tau$ above it. Here $m=.000624003$, $\tau=1.554648\times10^{-12}$ and the Bob dressing coefficient is $k=.002619238$. Since $P_*$ intertwines both Bob maps, apply the dressing estimate to the projected plus branch and the full minus branch. With $q=\|B_2^RS_2\alpha W_A\eta\|$, $c=k/\sqrt m$ and $\epsilon=t_0q+k\sqrt\tau\,2.447$, the full physical signed read satisfies

$$
W\ge a\big[(1-c)\sqrt{D_{+,*}}-\epsilon\big]_+^2
      -b\big[(1+c)\sqrt{D_-}+\epsilon\big]^2.
$$

The right side exceeds $3.6700\times10^{-11}$ if $D_{+,*}\ge2.67\times10^{-10}$, $D_-\le6.90\times10^{-11}$ and $q\le1.90\times10^{-7}$. This certifies both signs while leaving the exterior plus probability free. The minus tail over $I-P_*$ still has the positive scale integral above. The degree-eighteen frozen intervals and the certified Alice preparation charge leave amplitude allowances of $1.6217\times10^{-7}$ on the projected plus detector and $2.0435\times10^{-7}$ on the full minus detector. The propagated comparisons and the physical rotating pair bound still need enclosures. Phased-to-unphased and dressing bounds ([archive reference 435](#research-archive-435)) · Physical preparation charge ([archive reference 447](#research-archive-447))

### Enclose the physical Alice pair source before opening

Reflect Alice's left lab to its one-sided energy chart. At cold spectator label $s$ let $v_i$ be the exact one-signal emitting column at clock $i=1,2$, and set $m=\|v_i\|^2$, $w=\langle v_2,v_1\rangle$. The two equal pulse angles are $\theta_A=0.195e^{-1/2}$. Put $l(u)=u\operatorname{sinc}(u\sqrt m)$ and $c(u)=\cos(u\sqrt m)$. Apart from the common factor $-i\eta(s)$, the rotating ground state during the first pulse is $l(u)v_1$. During the second it is $l(\theta_A)v_1+\beta(u)v_2$, with

$$
\beta(u)=c(\theta_A)l(u)-\tfrac12u^2
\operatorname{sinc}^2(u\sqrt m/2)\,w\,l(\theta_A).
$$

This is the rank-one rotation on the vacuum and the span of $v_i$ during pulse $i$. Let $K_0(H_L)$ be the physical unphased weak gain on the active energy. For a one-signal state $f$ the labelled creation has squared norm $\langle f,K_0(H_L)f\rangle$ by Wilson Parseval. Bose symmetrization with the physical coefficient gives a squared upper bound of twice this form. If $f_u$ is the rotating ground state at cumulative angle $u$, the exact first-weak two-signal launch therefore satisfies

$$
\|W_A\eta\|\le
\sqrt2\int_0^{2\theta_A}\big\|K_0(H_L)^{1/2}f_u\big\|\,du .
$$

The later rotating history and the final pair projection are contractions. Use the upper piecewise scalar multiplier for $K_0$ in the whole Gram of $v_1,v_2$. The off-diagonal entry preserves their clock phase. The 256-subdivision cold and 64-subdivision angle Golden cells enclose the integral on the normalized Gaussian and the exact C28 corner. They give **$\|W_A\eta\|<4.2742\times10^{-5}$**, with zero-signal polarized norms below $2.048824$ and $0.911379$. The coarser enclosure gives $4.674\times10^{-5}$ for the launch. Multiplying the same angle integrand by $(\sqrt3 L_B(2\theta_A-u))^n/n!$ gives a rotating series remainder below $4.910\times10^{-9}$ at $n=10$ and $1.657\times10^{-13}$ at $n=16$. [Rank-one physical preparation](#physical-alice-preparation) · Occupied Wilson gain ([archive reference 50](#research-archive-50)) · Code and interval outputs ([archive reference 575](#research-archive-575))

Cut the incoming active label at the weak insertion at $x_0$. The pre-insertion state is an integral of the emitting $v_i$ times survivor amplitudes of modulus at most one. Its discarded detector norm is at most $u$ times the largest weighted outgoing tail of either $v_i$. At fixed $s$, log concavity of the gamma quotient gives $G_1(x,s)\le G_1(x,0)$. The tail squared norm of the weighted $v_i$ is bounded by

$$
\overline K_0(x_0)\,\frac{\coth(\pi x_0)}{4b^2}
(1+bx_0^2)e^{-bx_0^2},\qquad b=.075 ,
$$

where $\overline K_0(x_0)$ bounds $K_0$ for all $x\ge x_0$. The launch error is at most $\sqrt2(2\theta_A)^2/2$ times the square root of this expression. At $x_0=7$ the full launched state changes by less than $3.506\times10^{-9}$. Opening unitarity and Bob's $\mu_2$ gain bound give a change in the rotating pair response below **$1.77\times10^{-9}$**. This bound concerns the weak insertion's incoming label. The two local rotations and the opening still use their original energy domain. Positive weak gain tail ([archive reference 134](#research-archive-134)) · Source integral and label cuts ([archive reference 575](#research-archive-575))

#### Retain the pair Gram and integrate its exchange terms

Let $J_i$ be Alice's strong two-to-three signal creator per unit angle at clock $i$. Put $G_{ij}=J_i^\dagger J_j$ on the pair space, $C_i(u)=\cos(u\sqrt{G_{ii}})$ and $A_i(u)=\sin(u\sqrt{G_{ii}})/\sqrt{G_{ii}}$ with its continuous value at zero. If the weak insertion falls in the first pulse with remaining angle $u$, its exact pair output map is

$$
C_2(\theta_A)C_1(u)-A_2(\theta_A)G_{21}A_1(u).
$$

For a weak insertion in the second pulse the map is $C_2(u)$. Both formulas follow by taking the excited-to-excited block of the two strong charge-three rotations. These maps require pair-space functions and the mixed Gram $G_{21}$.

Use the one-sided Liouville transform for $J_i$ and tag its added signal before symmetrization. The pair Gram has one direct contraction and two exchanges. The direct contraction is the occupied Parseval multiplier on the active energy with the product of pulse weights, including the time difference. In one exchange the two signals have a common spectator momentum $z$. Momentum $y$ is replaced by $x$ and the two insertions at hot intermediate label $t$ have factors

$$
\frac{\sqrt{xy}}4 F_1(t,s;x+y+z,x+z)\,F_1(t,r;x+y+z,y+z).
$$

The factors multiply the two exterior cold heat and aperture weights, the squared intermediate hot weight, and the pulse phases. They follow by exchanging the tagged particle with one of the two old particles. The opposite boundary projection can be imposed on the pair endpoints since the exact one-sided fields intertwine it. The two exchanges are related by swapping the identical signals. Under rescaling $x=(z+2)X_0$ and $y=(z+2)Y_0$, both insertion ratios and the momentum Jacobian make the log-coordinate exchange kernel independent of $z$. [Canonical insertion and normalization](https://arxiv.org/html/2611.15452v1#S7.SS2) · Occupied Parseval ([archive reference 50](#research-archive-50))

Shift the full Bessel contour by $\theta=\pi/2-.13$. The resulting bound $|K_{2it}(v)|\le e^{-2\theta t}K_0(v\cos\theta)$ gives

$$
|F_1(t,s;T,S)|\le
\frac{e^{-2\theta(t+s)}}{\cos^2\theta}\,
\frac{\log[(T+2)/(S+2)]}{T-S} .
$$

The factor $\cos^{-2}\theta$ comes from the change of length variable. In log coordinates $\log x,\log y$ the momentum part of the absolute exchange kernel is bounded by

$$
\log(1+y/(x+z+2))\log(1+x/(y+z+2)).
$$

The spectral weights in the two exchanges have rank-one upper envelope in the two cold labels. The product of its squared norm and the hot scalar integral is bounded by

$$
C_*=\sec^4\theta\,I_{\rm hot} I_{\rm cold}<888.728,\qquad
I_m=\int_m\frac{r}{2\pi^2}\exp(.52r-.075r^2)\operatorname{taper}_m(r)^2\,dr .
$$

The actual positive hot and cold tapers are in these Golden energy-cell integrals. The total bound for both exchanges carries a factor $C_*/2$. For $L>0$, on $|\log(x/y)|>L$ the momentum envelope is bounded by $|r|e^{-|r|}+e^{-2|r|}$ with $r=\log(x/y)$. Young's integral bound gives a combined exchange omission at most $C_*[(L+1)e^{-L}+e^{-2L}/2]$. At $L=28\log\rho$ it is less than $4.919\times10^{-8}$ in each $G_{ij}$. [Bessel real-line integral](https://dlmf.nist.gov/10.32.E9) · Outward exchange charges ([archive reference 576](#research-archive-576))

At $x<x_0$ the same momentum envelope is bounded by $x\log(1+y/2)/(2+y)$. Its rank-one norm on $dx/x$ and $dy/y$ is $x_0\sqrt{\zeta(3)-1}/2$. For the second factor, the substitution $w=2/(y+2)$ gives $\frac14\int_0^1 w(\log w)^2/(1-w)\,dw$. The positive geometric series gives $(\zeta(3)-1)/2$ for its squared norm. Applying the same bound when $y<x_0$ and using $x_0=\rho^{-24}$ costs less than $1.861\times10^{-8}$ in each Gram. The two omissions together cost less than $6.779\times10^{-8}$, with the direct contraction kept exactly.

For the remaining pair Gram functions use their entire series in $G_{ii}$. With $\|G_{ii}\|\le3L_B^2$, the operator Lipschitz estimates for cosine and sine divided by its argument follow from $A^k-B^k=\sum_{j=0}^{k-1}A^j(A-B)B^{k-1-j}$. Use the larger Gram norm after adding the omitted-tail bound. The effect of both Gram omissions on the physical Alice launch is below $1.252\times10^{-13}$. Keeping powers through six in each Gram function adds less than $8.730\times10^{-14}$. The resulting combined launch error is below **$2.125\times10^{-13}$**. This is a bound on replacing the Gram integrals by the stated regions and functions. The exchanges on the retained region still need to be evaluated. Pair-space interval arithmetic ([archive reference 577](#research-archive-577)) · Complete bound ledger ([archive reference 576](#research-archive-576))

#### Update the joint support and signal-scale charges

Use the new distinct receiver amplitude envelopes $M_+<3.04248\times10^{-4}$ and $M_-<2.44146\times10^{-4}$ from the physical launch integrals. The two-sided occupation estimate now has prefactor $2\gamma(aM_+^2+bM_-^2)$ and Golden tilt $h=\frac45\log\rho$. Retaining up to 72 support pairs changes $W$ by less than $3.665\times10^{-14}$, including exits and returns. The previous degree-ten negative probability scale tail above two is below $3.941\times10^{-17}$. The high internal signal degree is conserved by the opening. For $D_{\rm sig}\ge24$, the square root of its scale-integral contribution above one, propagated through Bob's rotating port, costs less than $2.082\times10^{-10}$ in amplitude by $\mu_2\rho^{-12}\|W_A\eta\|$. The positive degree integral at lower scales and the physical unit-time comparisons still decide both signs. Occupation and signal-scale ledger ([archive reference 576](#research-archive-576))

#### Expand the pair rotation in Bose exchanges

Let $R(t,s)$ denote the exact pair-to-pair block of the post-insertion rotating evolution from cumulative angle $s$ to $t$. For $R_0$ treat the newly emitted third signal as distinguishable during this evolution. Both are compressions of unitaries. Eliminating the three-signal ground port gives the pair equation

$$
\partial_t R(t,s)=-\int_s^t G(t,u)R(u,s)\,du,\qquad R(s,s)=I.
$$

The tagged equation uses the direct scalar Gram $G_0$. Its propagator preserves the internal degree of the original pair. Writing $E(t,u)=G(t,u)-G_0(t,u)$ for the two exchanges and using the tagged forced equation gives the exact integral

$$
R(t,s)=R_0(t,s)-\int_{s\le u\le v\le t}R_0(t,v)E(v,u)R(u,s)\,du\,dv .
$$

Each exchange is a labelled creator, a momentum permutation, and a labelled adjoint. The two labelled creator gains are at most $L_B$, so $\|E(v,u)\|\le 2L_B^2$. Iterating the integral $m$ times leaves a remainder bounded by $(2L_B^2)^m(t-s)^{2m}/(2m)!$. The factors of $R_0$ and the remaining $R$ have norm at most one, and the ordered simplex has volume $(t-s)^{2m}/(2m)!$. On Alice's weak source the actual angle-rate integral above supplies the remainder with $n=2m$ and $(\sqrt2 L_B)^n$ in place of $(\sqrt3 L_B)^n$. Through four explicit Bose exchanges the remaining launch error is below $6.464\times10^{-10}$. Through seven exchanges it is below $6.464\times10^{-15}$. The kernel inside each kept exchange uses the bounded relative momentum region and the pair-space energy integrations above. Angle-rate bounds ([archive reference 575](#research-archive-575)) · Exchange envelopes ([archive reference 576](#research-archive-576))

#### Integrate the signal-degree complement of the tagged term

In $R_0$ the pair degree is preserved, so the degree cutoff can be applied at the weak source. At fixed cold incoming spectator $s$ and cold outgoing active label $y$, the two-clock profiles of the first and weak signal insertions have the same scalar energy dependence in the intermediate hot label $x$ except for their relative phase. Write

$$
F_\delta(x)=\mathbf1_{[\sqrt{8.64},\sqrt{336}]}(x)
h(x)^2 e^{-.075x^2+i\delta x^2},
\qquad \delta\in\{0,\pm1.95/(12\sqrt3)\}.
$$

For every $s,y$ the unnormalized degree measure is $\mu'(x)G_1(x,s)G_1(x,y)\,dx$. The inequalities $G_1(x,s),G_1(x,y)\le G_1(x,0)$ majorize it by the single reference measure

$$
\omega(x)\,dx=
2\pi^2x^5\coth(\pi x)\operatorname{csch}^2(\pi x)\,dx .
$$

Subtract any polynomial in $x^2$ of degree at most $L$ before projecting onto degrees above $L$. By Parseval the positive residual in the reference measure bounds the omitted ordered squared norm, with the fibre normalization cancelling in the physical radial prefactor. Take the orthogonal reference polynomials $P_j$ normalized by $\int\omega P_iP_j=\delta_{ij}/6$. The squared residual is

$$
I_L(\delta)=\int_0^\infty\omega|F_\delta|^2dx
-6\sum_{j=0}^L\left|\int_0^\infty\omega P_jF_\delta dx\right|^2.
$$

The polynomial norm uses the full reference measure. The coefficients only need the two finite hot panels from the support of $F_\delta$. Their quadrature uses the Golden ellipse and the normalized Wilson recurrence at $s=y=0$. The two same-clock terms each use half the physical amplitude prefactor $\theta_A^2\sqrt{2 C_y C_s}/4$, and the cross-clock term uses the full prefactor. With cold aperture $\ell$, $C_y=\int_{\rm cold}\ell(y)^2e^{-.075y^2}\,d\mu(y)$ and $C_s=\int_{\rm cold}|\eta(s)|^2\ell(s)^2e^{-.075s^2}\,ds$ in flat seed normalization. The half factors follow by integrating the new same-clock ground amplitude bound $u$ on each pulse. The carried first-clock amplitude is bounded by $\theta_A$ throughout the second pulse. Tagged post-insertion contractions preserve this degree and introduce no dependence on $x$. Thus the resulting upper bound applies to the entire zero-exchange term on the physical pulse history. The kept Bose exchange terms require their own degree integral. [Wilson reference normalization](https://dlmf.nist.gov/18.25.ii) · Certified reference-complement executable ([archive reference 578](#research-archive-578))

| Retained signal degree $L$ | Upper norm of the omitted zero-exchange launch |
| --- | --- |
| 22 | $1.2892\times10^{-5}$ |
| 108 | $2.9650\times10^{-6}$ |
| 432 | $5.6601\times10^{-7}$ |
| 872 | $1.3957\times10^{-7}$ |

The 512-point outward quadrature through degree 872 reproduces the three earlier 150-point comparisons and keeps the full omitted primary sum in each tail. Since the opening preserves the internal signal degree, Bob's gain $\mu_2$ bounds the omitted tagged term at $L=872$ by **$7.046\times10^{-8}$** in the rotating pair amplitude. The same gain bounds the exchanges of order five and above by $3.264\times10^{-10}$. The sum of these two charges is less than $7.079\times10^{-8}$. A bound of $1.19\times10^{-7}$ on the coherent physical receiver output of the tagged term retained through degree 872 and all four kept exchange terms would therefore give the required $q\le1.90\times10^{-7}$. This uses the original full weak energy range. The positive launch reduction supplies these two error charges, and the retained exchanges and their true unit-time receiver response still require an enclosure. Outward degree tails and receiver transfer ([archive reference 579](#research-archive-579)) · [Joint physical sign test](#integrate-the-original-phased-gain-by-support-sector)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/jt-rotating-coherence-theorem.md`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_rotating_signed_residual.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/jt-descending-continuum-detector.md#the-full-frozen-continuum-detector-bound`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-primal-and-dual.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_history_tapes.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-vacuum-launch.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_vacuum_launch.py`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-signal-launch.json`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_signal_launch.py`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-signal-launch-holdout.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_signal_launch_holdout.py`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-vacuum-dual-terminal.json`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_vacuum_dual_terminal.py`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/dark-port-cells-and-corner-gamma-job-d9a70eb14719.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/jt-frozen-dark-port-continuum.json`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/jt_frozen_dark_port.py`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/gap-anatomy-55-10-vs-55-12-job-ea4418a7c457.json`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/gap-anatomy-55-10-vs-77-12-job-75353784e247.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-dark-port-heldout-degree12.json`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/jt_saved_vacuum_dark_probe.py`
- <a id="research-archive-21"></a>Archive reference 21 · `research/papers/mathematics-of-hidden-information/code/jt_bob_vacuum_profile.py`
- <a id="research-archive-22"></a>Archive reference 22 · `research/papers/mathematics-of-hidden-information/code/results/jt-bob-vacuum-profile.json`
- <a id="research-archive-23"></a>Archive reference 23 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-vacuum-terminal-transport.json`
- <a id="research-archive-24"></a>Archive reference 24 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_vacuum_terminal_transport.py`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-terminal-mismatch-replay-55.json`
- <a id="research-archive-26"></a>Archive reference 26 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_terminal_mismatch_replay.py`
- <a id="research-archive-27"></a>Archive reference 27 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-terminal-mismatch-split-44.json`
- <a id="research-archive-28"></a>Archive reference 28 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-terminal-mismatch-replay-66.json`
- <a id="research-archive-29"></a>Archive reference 29 · `research/papers/mathematics-of-hidden-information/jt-golden-cutoff-and-parity-clock.md#a-smaller-physical-energy-corner`
- <a id="research-archive-30"></a>Archive reference 30 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-vacuum-transport-cut.json`
- <a id="research-archive-31"></a>Archive reference 31 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_occupied_transport_cut.py`
- <a id="research-archive-32"></a>Archive reference 32 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-occupied-transport-cut.json`
- <a id="research-archive-33"></a>Archive reference 33 · `research/papers/mathematics-of-hidden-information/jt-descending-continuum-detector.md#bob-endpoint-norms-for-the-opening-history-error`
- <a id="research-archive-34"></a>Archive reference 34 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_support_interface_probe.py`
- <a id="research-archive-35"></a>Archive reference 35 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-support-interface-probe-cap-4.json`
- <a id="research-archive-36"></a>Archive reference 36 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-support-interface-probe-cap-6.json`
- <a id="research-archive-37"></a>Archive reference 37 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-support-interface-probe-cap-6-20-degree-8.json`
- <a id="research-archive-38"></a>Archive reference 38 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-support-interface-probe-cap-4-30-degree-6.json`
- <a id="research-archive-39"></a>Archive reference 39 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-support-interface-probe-cap-4-40-degree-6.json`
- <a id="research-archive-40"></a>Archive reference 40 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-support-interface-probe-cap-6-40-degree-6.json`
- <a id="research-archive-41"></a>Archive reference 41 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md#a-uniform-error-bound-for-the-physical-kernel`
- <a id="research-archive-42"></a>Archive reference 42 · `research/papers/mathematics-of-hidden-information/jt-golden-cutoff-and-parity-clock.md#a-heat-bound-from-a-positive-moment-hierarchy`
- <a id="research-archive-43"></a>Archive reference 43 · `research/papers/mathematics-of-hidden-information/code/jt_separated_opening_polynomial.py`
- <a id="research-archive-44"></a>Archive reference 44 · `research/papers/mathematics-of-hidden-information/code/results/jt-direct-vacuum-positive.json`
- <a id="research-archive-45"></a>Archive reference 45 · `research/papers/mathematics-of-hidden-information/code/results/jt-separated-opening-polynomial.json`
- <a id="research-archive-46"></a>Archive reference 46 · `research/papers/mathematics-of-hidden-information/code/results/jt-separated-endpoint-probe.json`
- <a id="research-archive-47"></a>Archive reference 47 · `research/papers/mathematics-of-hidden-information/code/results/jt-one-sided-witness-interpolation.json`
- <a id="research-archive-48"></a>Archive reference 48 · `research/papers/mathematics-of-hidden-information/jt-golden-continuum-certificate.md#the-incoming-cold-geometry-packet`
- <a id="research-archive-49"></a>Archive reference 49 · `research/papers/mathematics-of-hidden-information/code/results/jt-one-sided-vacuum-reflection.json`
- <a id="research-archive-50"></a>Archive reference 50 · `research/papers/mathematics-of-hidden-information/jt-primary-multiplicity-and-109-clocks.md#a-parseval-bound-for-an-occupied-insertion`
- <a id="research-archive-51"></a>Archive reference 51 · `research/papers/mathematics-of-hidden-information/code/results/jt-scalar-vacuum-lab.json`
- <a id="research-archive-52"></a>Archive reference 52 · `research/papers/mathematics-of-hidden-information/code/jt_scalar_vacuum_lab.py`
- <a id="research-archive-53"></a>Archive reference 53 · `research/papers/mathematics-of-hidden-information/code/results/jt-reflected-witness-radial-16-4-4.json`
- <a id="research-archive-54"></a>Archive reference 54 · `research/papers/mathematics-of-hidden-information/code/results/jt-reflected-witness-probe-33-8-4.json`
- <a id="research-archive-55"></a>Archive reference 55 · `research/papers/mathematics-of-hidden-information/code/results/jt-reflected-witness-probe-33-12-4.json`
- <a id="research-archive-56"></a>Archive reference 56 · `research/papers/mathematics-of-hidden-information/code/results/jt-reflected-witness-probe-55-8-4.json`
- <a id="research-archive-57"></a>Archive reference 57 · `research/papers/mathematics-of-hidden-information/code/results/jt-reflected-witness-scalar-radial-33-8-4.json`
- <a id="research-archive-58"></a>Archive reference 58 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-primary-tail.json`
- <a id="research-archive-59"></a>Archive reference 59 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-block-probe-16.json`
- <a id="research-archive-60"></a>Archive reference 60 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-block-probe-33.json`
- <a id="research-archive-61"></a>Archive reference 61 · `research/papers/mathematics-of-hidden-information/code/results/jt-vacuum-right-seed-actions.json`
- <a id="research-archive-62"></a>Archive reference 62 · `research/papers/mathematics-of-hidden-information/code/jt_radial_lab_partial_mass.py`
- <a id="research-archive-63"></a>Archive reference 63 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-block-binned-control.json`
- <a id="research-archive-64"></a>Archive reference 64 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-partial-mass.json`
- <a id="research-archive-65"></a>Archive reference 65 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-diagonal-bound-4-fine.json`
- <a id="research-archive-66"></a>Archive reference 66 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-diagonal-bound-3-fine.json`
- <a id="research-archive-67"></a>Archive reference 67 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-block-weighted-control.json`
- <a id="research-archive-68"></a>Archive reference 68 · `research/papers/mathematics-of-hidden-information/code/jt_radial_lab_diagonal_bound.py`
- <a id="research-archive-69"></a>Archive reference 69 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-bound-all-weights.json`
- <a id="research-archive-70"></a>Archive reference 70 · `research/papers/mathematics-of-hidden-information/code/results/jt-frozen-detector-continuum-ledger.json`
- <a id="research-archive-71"></a>Archive reference 71 · `research/papers/mathematics-of-hidden-information/jt-rotating-coherence-theorem.md#excitation-grading-gives-a-quadratic-error`
- <a id="research-archive-72"></a>Archive reference 72 · `research/papers/mathematics-of-hidden-information/code/jt_radial_lab_low_quadrature.py`
- <a id="research-archive-73"></a>Archive reference 73 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-low-quadrature-1.json`
- <a id="research-archive-74"></a>Archive reference 74 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-low-quadrature-2.json`
- <a id="research-archive-75"></a>Archive reference 75 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-low-quadrature-3.json`
- <a id="research-archive-76"></a>Archive reference 76 · `research/papers/mathematics-of-hidden-information/code/jt_radial_signed_recurrence.py`
- <a id="research-archive-77"></a>Archive reference 77 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-signed-recurrence.json`
- <a id="research-archive-78"></a>Archive reference 78 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-port-remainder.json`
- <a id="research-archive-79"></a>Archive reference 79 · `research/papers/mathematics-of-hidden-information/code/jt_rotating_port_remainder.py`
- <a id="research-archive-80"></a>Archive reference 80 · `research/papers/mathematics-of-hidden-information/code/jt_radial_signed_overlap.py`
- <a id="research-archive-81"></a>Archive reference 81 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-signed-fixed-pilot.json`
- <a id="research-archive-82"></a>Archive reference 82 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-separable.json`
- <a id="research-archive-83"></a>Archive reference 83 · `research/papers/mathematics-of-hidden-information/code/jt_radial_lab_separable_probe.py`
- <a id="research-archive-84"></a>Archive reference 84 · `research/papers/mathematics-of-hidden-information/code/jt_radial_lab_signed_gram.py`
- <a id="research-archive-85"></a>Archive reference 85 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w1.json`
- <a id="research-archive-86"></a>Archive reference 86 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-high-signed.json`
- <a id="research-archive-87"></a>Archive reference 87 · `research/papers/mathematics-of-hidden-information/code/jt_radial_jacobi_moments.py`
- <a id="research-archive-88"></a>Archive reference 88 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-jacobi-256.json`
- <a id="research-archive-89"></a>Archive reference 89 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w2.json`
- <a id="research-archive-90"></a>Archive reference 90 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w3.json`
- <a id="research-archive-91"></a>Archive reference 91 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w4-up-signed-fine.json`
- <a id="research-archive-92"></a>Archive reference 92 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w4.json`
- <a id="research-archive-93"></a>Archive reference 93 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w5.json`
- <a id="research-archive-94"></a>Archive reference 94 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w6.json`
- <a id="research-archive-95"></a>Archive reference 95 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w7-up-signed-fine.json`
- <a id="research-archive-96"></a>Archive reference 96 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w7.json`
- <a id="research-archive-97"></a>Archive reference 97 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w8.json`
- <a id="research-archive-98"></a>Archive reference 98 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w9.json`
- <a id="research-archive-99"></a>Archive reference 99 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w10.json`
- <a id="research-archive-100"></a>Archive reference 100 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w11-up-signed-fine.json`
- <a id="research-archive-101"></a>Archive reference 101 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w11.json`
- <a id="research-archive-102"></a>Archive reference 102 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w12.json`
- <a id="research-archive-103"></a>Archive reference 103 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w13.json`
- <a id="research-archive-104"></a>Archive reference 104 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w14.json`
- <a id="research-archive-105"></a>Archive reference 105 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w15-up-signed-fine.json`
- <a id="research-archive-106"></a>Archive reference 106 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w19-up-signed-fine.json`
- <a id="research-archive-107"></a>Archive reference 107 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w15.json`
- <a id="research-archive-108"></a>Archive reference 108 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w16.json`
- <a id="research-archive-109"></a>Archive reference 109 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w17.json`
- <a id="research-archive-110"></a>Archive reference 110 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w18.json`
- <a id="research-archive-111"></a>Archive reference 111 · `research/papers/mathematics-of-hidden-information/code/results/jt-bessel-lab-transfer-w19.json`
- <a id="research-archive-112"></a>Archive reference 112 · `research/papers/mathematics-of-hidden-information/code/jt_bessel_lab_transfer.py`
- <a id="research-archive-113"></a>Archive reference 113 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w19.json`
- <a id="research-archive-114"></a>Archive reference 114 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w20.json`
- <a id="research-archive-115"></a>Archive reference 115 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w21.json`
- <a id="research-archive-116"></a>Archive reference 116 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w22.json`
- <a id="research-archive-117"></a>Archive reference 117 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w23-up-signed-fine.json`
- <a id="research-archive-118"></a>Archive reference 118 · `research/papers/mathematics-of-hidden-information/code/results/jt-bessel-lab-transfer-w23.json`
- <a id="research-archive-119"></a>Archive reference 119 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w23.json`
- <a id="research-archive-120"></a>Archive reference 120 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w24.json`
- <a id="research-archive-121"></a>Archive reference 121 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w25.json`
- <a id="research-archive-122"></a>Archive reference 122 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w26.json`
- <a id="research-archive-123"></a>Archive reference 123 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w27-up-signed-fine.json`
- <a id="research-archive-124"></a>Archive reference 124 · `research/papers/mathematics-of-hidden-information/code/results/jt-bessel-lab-transfer-w27.json`
- <a id="research-archive-125"></a>Archive reference 125 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w27.json`
- <a id="research-archive-126"></a>Archive reference 126 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w28.json`
- <a id="research-archive-127"></a>Archive reference 127 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w29.json`
- <a id="research-archive-128"></a>Archive reference 128 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-lab-signed-gram-w30.json`
- <a id="research-archive-129"></a>Archive reference 129 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-w31-up-signed-fine.json`
- <a id="research-archive-130"></a>Archive reference 130 · `research/papers/mathematics-of-hidden-information/code/results/jt-bessel-lab-transfer-w31.json`
- <a id="research-archive-131"></a>Archive reference 131 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-port-lower.json`
- <a id="research-archive-132"></a>Archive reference 132 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-trial-holdout.json`
- <a id="research-archive-133"></a>Archive reference 133 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-port-relative.json`
- <a id="research-archive-134"></a>Archive reference 134 · `research/papers/mathematics-of-hidden-information/code/jt_dark_port_lower.py`
- <a id="research-archive-135"></a>Archive reference 135 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md#a-quadratic-continuum-energy-tail-term`
- <a id="research-archive-136"></a>Archive reference 136 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-resolvent-windows.json`
- <a id="research-archive-137"></a>Archive reference 137 · `research/papers/mathematics-of-hidden-information/code/jt_dark_resolvent_window_probe.py`
- <a id="research-archive-138"></a>Archive reference 138 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-resolvent-first-order.json`
- <a id="research-archive-139"></a>Archive reference 139 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-dual-window-holdout.json`
- <a id="research-archive-140"></a>Archive reference 140 · `research/papers/mathematics-of-hidden-information/code/jt_dark_dual_penalty_probe.py`
- <a id="research-archive-141"></a>Archive reference 141 · `research/papers/mathematics-of-hidden-information/code/results/jt-109-continuum-quadrature/cold-seed-enclosure.json`
- <a id="research-archive-142"></a>Archive reference 142 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-trace-fibre.json`
- <a id="research-archive-143"></a>Archive reference 143 · `research/papers/mathematics-of-hidden-information/code/jt_dark_trace_fibre.py`
- <a id="research-archive-144"></a>Archive reference 144 · `research/papers/mathematics-of-hidden-information/code/results/jt-choi-trace-fibre-control.json`
- <a id="research-archive-145"></a>Archive reference 145 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-history-audit/dark-port-noise.json`
- <a id="research-archive-146"></a>Archive reference 146 · `research/papers/mathematics-of-hidden-information/code/jt_choi_trace_fibre.py`
- <a id="research-archive-147"></a>Archive reference 147 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-first-word.json`
- <a id="research-archive-148"></a>Archive reference 148 · `research/papers/mathematics-of-hidden-information/code/jt_dark_vacuum_first_word.py`
- <a id="research-archive-149"></a>Archive reference 149 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-word-controls.json`
- <a id="research-archive-150"></a>Archive reference 150 · `research/papers/mathematics-of-hidden-information/code/jt_dark_trace_moment_probe.py`
- <a id="research-archive-151"></a>Archive reference 151 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-cyclic-holdouts.json`
- <a id="research-archive-152"></a>Archive reference 152 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-lift-residual.json`
- <a id="research-archive-153"></a>Archive reference 153 · `research/papers/mathematics-of-hidden-information/code/jt_dark_vacuum_lift_residual.py`
- <a id="research-archive-154"></a>Archive reference 154 · `research/papers/mathematics-of-hidden-information/code/results/jt-hot-field-second-anchor.json`
- <a id="research-archive-155"></a>Archive reference 155 · `research/papers/mathematics-of-hidden-information/code/jt_hot_field_second_anchor.py`
- <a id="research-archive-156"></a>Archive reference 156 · `research/papers/mathematics-of-hidden-information/code/jt_dark_trace_shell_probe.py`
- <a id="research-archive-157"></a>Archive reference 157 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-trace-shell-controls.json`
- <a id="research-archive-158"></a>Archive reference 158 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-joint-refinement.json`
- <a id="research-archive-159"></a>Archive reference 159 · `research/papers/mathematics-of-hidden-information/code/jt_hot_field_third_anchor.py`
- <a id="research-archive-160"></a>Archive reference 160 · `research/papers/mathematics-of-hidden-information/code/results/jt-hot-field-third-anchor.json`
- <a id="research-archive-161"></a>Archive reference 161 · `research/papers/mathematics-of-hidden-information/code/jt_vacuum_wilson_return.py`
- <a id="research-archive-162"></a>Archive reference 162 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-trace-residual-probe.json`
- <a id="research-archive-163"></a>Archive reference 163 · `research/papers/mathematics-of-hidden-information/code/jt_dark_trace_residual_probe.py`
- <a id="research-archive-164"></a>Archive reference 164 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cyclic-time-certificate.json`
- <a id="research-archive-165"></a>Archive reference 165 · `research/papers/mathematics-of-hidden-information/code/jt_dark_trace_time_certificate.py`
- <a id="research-archive-166"></a>Archive reference 166 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cyclic-cap-correction.json`
- <a id="research-archive-167"></a>Archive reference 167 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-first-two-links.json`
- <a id="research-archive-168"></a>Archive reference 168 · `research/papers/mathematics-of-hidden-information/code/jt_dark_first_two_links.py`
- <a id="research-archive-169"></a>Archive reference 169 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cyclic-halo.json`
- <a id="research-archive-170"></a>Archive reference 170 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-anchor-gram.json`
- <a id="research-archive-171"></a>Archive reference 171 · `research/papers/mathematics-of-hidden-information/code/jt_dark_cold_anchor_gram.py`
- <a id="research-archive-172"></a>Archive reference 172 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-third-observable.json`
- <a id="research-archive-173"></a>Archive reference 173 · `research/papers/mathematics-of-hidden-information/code/jt_dark_cold_third_observable.py`
- <a id="research-archive-174"></a>Archive reference 174 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-cold-mass.json`
- <a id="research-archive-175"></a>Archive reference 175 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-creation-head.json`
- <a id="research-archive-176"></a>Archive reference 176 · `research/papers/mathematics-of-hidden-information/code/jt_dark_cold_creation_head.py`
- <a id="research-archive-177"></a>Archive reference 177 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-creation-head4.json`
- <a id="research-archive-178"></a>Archive reference 178 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-four-vector-return-head4.json`
- <a id="research-archive-179"></a>Archive reference 179 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-four-vector-return.json`
- <a id="research-archive-180"></a>Archive reference 180 · `research/papers/mathematics-of-hidden-information/code/jt_dark_four_vector_return.py`
- <a id="research-archive-181"></a>Archive reference 181 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-four-vector-return-head12-link.json`
- <a id="research-archive-182"></a>Archive reference 182 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-positive-occupation-chain.json`
- <a id="research-archive-183"></a>Archive reference 183 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-link-head4.json`
- <a id="research-archive-184"></a>Archive reference 184 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-angular-gram.json`
- <a id="research-archive-185"></a>Archive reference 185 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fourth_action_gram.py`
- <a id="research-archive-186"></a>Archive reference 186 · `research/papers/mathematics-of-hidden-information/code/jt_dark_coherent_creation.py`
- <a id="research-archive-187"></a>Archive reference 187 · `research/papers/mathematics-of-hidden-information/code/jt_dark_degree_zero_paths.py`
- <a id="research-archive-188"></a>Archive reference 188 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-degree-zero-paths.json`
- <a id="research-archive-189"></a>Archive reference 189 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coherent-creation-d0.json`
- <a id="research-archive-190"></a>Archive reference 190 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coherent-creation-d4.json`
- <a id="research-archive-191"></a>Archive reference 191 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-link-head12.json`
- <a id="research-archive-192"></a>Archive reference 192 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coherent-creation-adjoint-d0.json`
- <a id="research-archive-193"></a>Archive reference 193 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fourth_boundary.py`
- <a id="research-archive-194"></a>Archive reference 194 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-anchor-tail.json`
- <a id="research-archive-195"></a>Archive reference 195 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fourth_pair.py`
- <a id="research-archive-196"></a>Archive reference 196 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-boundary-d0.json`
- <a id="research-archive-197"></a>Archive reference 197 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-boundary-native-controls.json`
- <a id="research-archive-198"></a>Archive reference 198 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-boundary-d6.json`
- <a id="research-archive-199"></a>Archive reference 199 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-pair-d6.json`
- <a id="research-archive-200"></a>Archive reference 200 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-boundary-d10.json`
- <a id="research-archive-201"></a>Archive reference 201 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-quartic-cold-d10.json`
- <a id="research-archive-202"></a>Archive reference 202 · `research/papers/mathematics-of-hidden-information/code/jt_dark_quartic_cold.py`
- <a id="research-archive-203"></a>Archive reference 203 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-pair-d10.json`
- <a id="research-archive-204"></a>Archive reference 204 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-cone.json`
- <a id="research-archive-205"></a>Archive reference 205 · `research/papers/mathematics-of-hidden-information/code/jt_dark_cold_cone.py`
- <a id="research-archive-206"></a>Archive reference 206 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-boundary-diagonal-d12.json`
- <a id="research-archive-207"></a>Archive reference 207 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-link-head18.json`
- <a id="research-archive-208"></a>Archive reference 208 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-diagonal-d12.json`
- <a id="research-archive-209"></a>Archive reference 209 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-quartic-cold-d12.json`
- <a id="research-archive-210"></a>Archive reference 210 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-pair-d12.json`
- <a id="research-archive-211"></a>Archive reference 211 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-five-vector-return.json`
- <a id="research-archive-212"></a>Archive reference 212 · `research/papers/mathematics-of-hidden-information/code/jt_dark_five_vector_return.py`
- <a id="research-archive-213"></a>Archive reference 213 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fifth_pair.py`
- <a id="research-archive-214"></a>Archive reference 214 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-probe-d12.json`
- <a id="research-archive-215"></a>Archive reference 215 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-pair-d12.json`
- <a id="research-archive-216"></a>Archive reference 216 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-phase-lift-d12.json`
- <a id="research-archive-217"></a>Archive reference 217 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-pair-phase-d12.json`
- <a id="research-archive-218"></a>Archive reference 218 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fifth_phase_lift.py`
- <a id="research-archive-219"></a>Archive reference 219 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fifth_action.py`
- <a id="research-archive-220"></a>Archive reference 220 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-action-boundary-d8.json`
- <a id="research-archive-221"></a>Archive reference 221 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-action-d8.json`
- <a id="research-archive-222"></a>Archive reference 222 · `research/papers/mathematics-of-hidden-information/code/jt_dark_fifth_relative.py`
- <a id="research-archive-223"></a>Archive reference 223 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-cold-creation-head8.json`
- <a id="research-archive-224"></a>Archive reference 224 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-relative-boundary-d12.json`
- <a id="research-archive-225"></a>Archive reference 225 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-relative-d12.json`
- <a id="research-archive-226"></a>Archive reference 226 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-gains-boundary-d12.json`
- <a id="research-archive-227"></a>Archive reference 227 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fifth-gains-d12.json`
- <a id="research-archive-228"></a>Archive reference 228 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-exterior-corner.json`
- <a id="research-archive-229"></a>Archive reference 229 · `research/papers/mathematics-of-hidden-information/code/jt_dark_exterior_corner.py`
- <a id="research-archive-230"></a>Archive reference 230 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-ambiguity.json`
- <a id="research-archive-231"></a>Archive reference 231 · `research/papers/mathematics-of-hidden-information/code/jt_dark_six_vector_ambiguity.py`
- <a id="research-archive-232"></a>Archive reference 232 · `research/papers/mathematics-of-hidden-information/code/jt_dark_mixed_fifth_return.py`
- <a id="research-archive-233"></a>Archive reference 233 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-mixed-fifth-boundary-d12-h8.json`
- <a id="research-archive-234"></a>Archive reference 234 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-mixed-fifth-return-d12-h8.json`
- <a id="research-archive-235"></a>Archive reference 235 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-ambiguity-d12-h8.json`
- <a id="research-archive-236"></a>Archive reference 236 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-target-d12-h8.json`
- <a id="research-archive-237"></a>Archive reference 237 · `research/papers/mathematics-of-hidden-information/code/jt_dark_six_vector_phase_target.py`
- <a id="research-archive-238"></a>Archive reference 238 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-retained-d12-h8.json`
- <a id="research-archive-239"></a>Archive reference 239 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-omitted-one-support-source-d12.json`
- <a id="research-archive-240"></a>Archive reference 240 · `research/papers/mathematics-of-hidden-information/code/jt_dark_third_return.py`
- <a id="research-archive-241"></a>Archive reference 241 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-omitted-one-support-source-d18.json`
- <a id="research-archive-242"></a>Archive reference 242 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-positive-phase-gain-d12.json`
- <a id="research-archive-243"></a>Archive reference 243 · `research/papers/mathematics-of-hidden-information/code/jt_dark_positive_phase_gain.py`
- <a id="research-archive-244"></a>Archive reference 244 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-phase-residual-refinement.json`
- <a id="research-archive-245"></a>Archive reference 245 · `research/papers/mathematics-of-hidden-information/code/jt_dark_phase_residual_probe.py`
- <a id="research-archive-246"></a>Archive reference 246 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-quartic-cold-d18.json`
- <a id="research-archive-247"></a>Archive reference 247 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-refined-one-return-d12.json`
- <a id="research-archive-248"></a>Archive reference 248 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-refined-mixed-fifth-return-d12-h8.json`
- <a id="research-archive-249"></a>Archive reference 249 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-refined-d12-h8.json`
- <a id="research-archive-250"></a>Archive reference 250 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-one-support-fifth-boundary-d18.json`
- <a id="research-archive-251"></a>Archive reference 251 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-refined-one-return-d18.json`
- <a id="research-archive-252"></a>Archive reference 252 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-hybrid-mixed-fifth-return-d18-d12-h8.json`
- <a id="research-archive-253"></a>Archive reference 253 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-d18-d12-h8.json`
- <a id="research-archive-254"></a>Archive reference 254 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-ambiguity-d18-d12-h8.json`
- <a id="research-archive-255"></a>Archive reference 255 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-phase-residual-d18-cold-controls.json`
- <a id="research-archive-256"></a>Archive reference 256 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-three-support-fifth-boundary-d18-h8.json`
- <a id="research-archive-257"></a>Archive reference 257 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-d18-h8.json`
- <a id="research-archive-258"></a>Archive reference 258 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coherent-one-tail-d18-through30.json`
- <a id="research-archive-259"></a>Archive reference 259 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coherent-one-return-d18.json`
- <a id="research-archive-260"></a>Archive reference 260 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coherent-mixed-fifth-return-d18-d12-h8.json`
- <a id="research-archive-261"></a>Archive reference 261 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-coherent-d18-h8.json`
- <a id="research-archive-262"></a>Archive reference 262 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-one-support-phase-direction-d18.json`
- <a id="research-archive-263"></a>Archive reference 263 · `research/papers/mathematics-of-hidden-information/code/jt_dark_physical_six_vector_phase.py`
- <a id="research-archive-264"></a>Archive reference 264 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-fourth-diagonal-d18.json`
- <a id="research-archive-265"></a>Archive reference 265 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-phase-quartic-d18-h8.json`
- <a id="research-archive-266"></a>Archive reference 266 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-projected-target-d18-h8.json`
- <a id="research-archive-267"></a>Archive reference 267 · `research/papers/mathematics-of-hidden-information/code/jt_dark_projected_six_vector_phase.py`
- <a id="research-archive-268"></a>Archive reference 268 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-physical-projection-d18-h8.json`
- <a id="research-archive-269"></a>Archive reference 269 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-six-vector-original-compression-d18-h8.json`
- <a id="research-archive-270"></a>Archive reference 270 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-vacuum-trial.json`
- <a id="research-archive-271"></a>Archive reference 271 · `research/papers/mathematics-of-hidden-information/code/jt_dark_band_vacuum_trial.py`
- <a id="research-archive-272"></a>Archive reference 272 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-vacuum-first-word.json`
- <a id="research-archive-273"></a>Archive reference 273 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-vacuum-second-word.json`
- <a id="research-archive-274"></a>Archive reference 274 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-saved-trials.json`
- <a id="research-archive-275"></a>Archive reference 275 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-terminal.json`
- <a id="research-archive-276"></a>Archive reference 276 · `research/papers/mathematics-of-hidden-information/code/jt_prepare_dark_band_terminal.py`
- <a id="research-archive-277"></a>Archive reference 277 · `research/papers/mathematics-of-hidden-information/jt-one-sided-continuum-witness-bound.md`
- <a id="research-archive-278"></a>Archive reference 278 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-launch.json`
- <a id="research-archive-279"></a>Archive reference 279 · `research/papers/mathematics-of-hidden-information/code/jt_dark_band_launch.py`
- <a id="research-archive-280"></a>Archive reference 280 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-terminal-corners.json`
- <a id="research-archive-281"></a>Archive reference 281 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-native-backward.json`
- <a id="research-archive-282"></a>Archive reference 282 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-backward-origin.json`
- <a id="research-archive-283"></a>Archive reference 283 · `research/papers/mathematics-of-hidden-information/code/jt_dark_band_terminal_native.py`
- <a id="research-archive-284"></a>Archive reference 284 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-native-forward.json`
- <a id="research-archive-285"></a>Archive reference 285 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-forward-origin.json`
- <a id="research-archive-286"></a>Archive reference 286 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-native-halo.json`
- <a id="research-archive-287"></a>Archive reference 287 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-physical-vacuum-defect.json`
- <a id="research-archive-288"></a>Archive reference 288 · `research/papers/mathematics-of-hidden-information/code/jt_dark_band_vacuum_defect.py`
- <a id="research-archive-289"></a>Archive reference 289 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-wide-24.json`
- <a id="research-archive-290"></a>Archive reference 290 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-wide-origin.json`
- <a id="research-archive-291"></a>Archive reference 291 · `research/papers/mathematics-of-hidden-information/code/jt_dark_weighted_band.py`
- <a id="research-archive-292"></a>Archive reference 292 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-weighted-band.json`
- <a id="research-archive-293"></a>Archive reference 293 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-weighted-band-native.json`
- <a id="research-archive-294"></a>Archive reference 294 · `research/papers/mathematics-of-hidden-information/code/jt_dark_signed_return.py`
- <a id="research-archive-295"></a>Archive reference 295 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-signed-return.json`
- <a id="research-archive-296"></a>Archive reference 296 · `research/papers/mathematics-of-hidden-information/jt-occupied-wilson-energy-atlas.md`
- <a id="research-archive-297"></a>Archive reference 297 · `research/papers/mathematics-of-hidden-information/code/jt_dark_refrozen_band.py`
- <a id="research-archive-298"></a>Archive reference 298 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-refrozen-band.json`
- <a id="research-archive-299"></a>Archive reference 299 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-midpoint-adjoint.json`
- <a id="research-archive-300"></a>Archive reference 300 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-midpoint-endpoint-intervals.json`
- <a id="research-archive-301"></a>Archive reference 301 · `research/papers/mathematics-of-hidden-information/code/jt_dark_midpoint_terminal.py`
- <a id="research-archive-302"></a>Archive reference 302 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-exterior-resolvent.json`
- <a id="research-archive-303"></a>Archive reference 303 · `research/papers/mathematics-of-hidden-information/code/jt_dark_gram_obstruction.py`
- <a id="research-archive-304"></a>Archive reference 304 · `research/papers/mathematics-of-hidden-information/rst-resolvent-arrival-clock.md#the-same-real-probabilities-give-the-golden-inverse-square-root-read`
- <a id="research-archive-305"></a>Archive reference 305 · `research/papers/mathematics-of-hidden-information/btz-native-signed-virtual-return.md`
- <a id="research-archive-306"></a>Archive reference 306 · `research/papers/mathematics-of-hidden-information/code/jt_dark_resolvent_coupling.py`
- <a id="research-archive-307"></a>Archive reference 307 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coupling-energy.json`
- <a id="research-archive-308"></a>Archive reference 308 · `research/papers/mathematics-of-hidden-information/jt-primary-multiplicity-and-109-clocks.md#apply-the-bound-to-the-opening`
- <a id="research-archive-309"></a>Archive reference 309 · `research/papers/mathematics-of-hidden-information/code/jt_dark_coupling_core.py`
- <a id="research-archive-310"></a>Archive reference 310 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coupling-core.json`
- <a id="research-archive-311"></a>Archive reference 311 · `research/papers/mathematics-of-hidden-information/code/jt_dark_crossed_wilson_moments.py`
- <a id="research-archive-312"></a>Archive reference 312 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-crossed-wilson-moments.json`
- <a id="research-archive-313"></a>Archive reference 313 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-coupling-integral.json`
- <a id="research-archive-314"></a>Archive reference 314 · `research/papers/mathematics-of-hidden-information/code/jt_dark_vacuum_coupling_integral.py`
- <a id="research-archive-315"></a>Archive reference 315 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-resolvent-peak.json`
- <a id="research-archive-316"></a>Archive reference 316 · `research/papers/mathematics-of-hidden-information/code/jt_dark_vacuum_resolvent_peak.py`
- <a id="research-archive-317"></a>Archive reference 317 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-matched-spectral-model.json`
- <a id="research-archive-318"></a>Archive reference 318 · `research/papers/mathematics-of-hidden-information/code/jt_dark_vacuum_matched_obstruction.py`
- <a id="research-archive-319"></a>Archive reference 319 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-occupied-one-scattering.json`
- <a id="research-archive-320"></a>Archive reference 320 · `research/papers/mathematics-of-hidden-information/code/jt_dark_occupied_coupling.py`
- <a id="research-archive-321"></a>Archive reference 321 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-coupling-angular-scan.json`
- <a id="research-archive-322"></a>Archive reference 322 · `research/papers/mathematics-of-hidden-information/code/jt_primary_basis_certificate.py`
- <a id="research-archive-323"></a>Archive reference 323 · `research/papers/mathematics-of-hidden-information/code/jt_dark_occupied_ground_coupling.py`
- <a id="research-archive-324"></a>Archive reference 324 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-occupied-ground-intervals.json`
- <a id="research-archive-325"></a>Archive reference 325 · `research/papers/mathematics-of-hidden-information/code/jt_dark_occupied_higher_coupling.py`
- <a id="research-archive-326"></a>Archive reference 326 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-occupied-higher-intervals.json`
- <a id="research-archive-327"></a>Archive reference 327 · `research/papers/mathematics-of-hidden-information/code/jt_dark_occupied_tail_cauchy.py`
- <a id="research-archive-328"></a>Archive reference 328 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-occupied-tail-cauchy.json`
- <a id="research-archive-329"></a>Archive reference 329 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-both-contacts-spectral-model.json`
- <a id="research-archive-330"></a>Archive reference 330 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-midpoint-shifted-reads.json`
- <a id="research-archive-331"></a>Archive reference 331 · `research/papers/mathematics-of-hidden-information/code/jt_dark_common_shifted_basis.py`
- <a id="research-archive-332"></a>Archive reference 332 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-common-shifted-basis.json`
- <a id="research-archive-333"></a>Archive reference 333 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-shifted-lift.json`
- <a id="research-archive-334"></a>Archive reference 334 · `research/papers/mathematics-of-hidden-information/code/jt_dark_shifted_lift.py`
- <a id="research-archive-335"></a>Archive reference 335 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-shifted-covariance.json`
- <a id="research-archive-336"></a>Archive reference 336 · `research/papers/mathematics-of-hidden-information/code/jt_dark_time_residual.py`
- <a id="research-archive-337"></a>Archive reference 337 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-time-residual.json`
- <a id="research-archive-338"></a>Archive reference 338 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-time-primary-halo.json`
- <a id="research-archive-339"></a>Archive reference 339 · `research/papers/mathematics-of-hidden-information/code/jt_grouped_support_opening.py`
- <a id="research-archive-340"></a>Archive reference 340 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-primary16-signed-return.json`
- <a id="research-archive-341"></a>Archive reference 341 · `research/papers/mathematics-of-hidden-information/code/jt_dark_primary_return.py`
- <a id="research-archive-342"></a>Archive reference 342 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-direction-holdouts.json`
- <a id="research-archive-343"></a>Archive reference 343 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-primary-energy-return.json`
- <a id="research-archive-344"></a>Archive reference 344 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-refrozen-14-16.json`
- <a id="research-archive-345"></a>Archive reference 345 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-refrozen-return-holdouts.json`
- <a id="research-archive-346"></a>Archive reference 346 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-bracketing-14-18.json`
- <a id="research-archive-347"></a>Archive reference 347 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-bracketing-14-18-adjoint.json`
- <a id="research-archive-348"></a>Archive reference 348 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-bracketing-time-core.json`
- <a id="research-archive-349"></a>Archive reference 349 · `research/papers/mathematics-of-hidden-information/code/jt_dark_ground_pair_time_integral.py`
- <a id="research-archive-350"></a>Archive reference 350 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-ground-pair-time-integral.json`
- <a id="research-archive-351"></a>Archive reference 351 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-low-pair-time-integrals.json`
- <a id="research-archive-352"></a>Archive reference 352 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-vacuum-pair-time-complete.json`
- <a id="research-archive-353"></a>Archive reference 353 · `research/papers/mathematics-of-hidden-information/code/jt_dark_pair_collocation.py`
- <a id="research-archive-354"></a>Archive reference 354 · `research/papers/mathematics-of-hidden-information/code/jt_dark_matched_odd_derivative.py`
- <a id="research-archive-355"></a>Archive reference 355 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-matched-odd-derivative.json`
- <a id="research-archive-356"></a>Archive reference 356 · `research/papers/mathematics-of-hidden-information/code/jt_dark_matched_occupied_read.py`
- <a id="research-archive-357"></a>Archive reference 357 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-matched-occupied-reads.json`
- <a id="research-archive-358"></a>Archive reference 358 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-matched-odd-halo20.json`
- <a id="research-archive-359"></a>Archive reference 359 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-positive-high-degree-forward.json`
- <a id="research-archive-360"></a>Archive reference 360 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-signed-odd-halo-return.json`
- <a id="research-archive-361"></a>Archive reference 361 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-hot-band-subspace.json`
- <a id="research-archive-362"></a>Archive reference 362 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-hot-band-subspace-holdouts.json`
- <a id="research-archive-363"></a>Archive reference 363 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-rank2-phase-adjoint.json`
- <a id="research-archive-364"></a>Archive reference 364 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-rank2-phase-returns.json`
- <a id="research-archive-365"></a>Archive reference 365 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-balanced-detector-phase.json`
- <a id="research-archive-366"></a>Archive reference 366 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-band-continuum-pair-actions.json`
- <a id="research-archive-367"></a>Archive reference 367 · `research/papers/mathematics-of-hidden-information/code/jt_dark_band_pair_actions.py`
- <a id="research-archive-368"></a>Archive reference 368 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-within-frame-energy.json`
- <a id="research-archive-369"></a>Archive reference 369 · `research/papers/mathematics-of-hidden-information/code/jt_dark_pair_energy_holdout.py`
- <a id="research-archive-370"></a>Archive reference 370 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-lowering-gram-controls.json`
- <a id="research-archive-371"></a>Archive reference 371 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-action-gram.json`
- <a id="research-archive-372"></a>Archive reference 372 · `research/papers/mathematics-of-hidden-information/code/jt_dark_third_action_gram.py`
- <a id="research-archive-373"></a>Archive reference 373 · `research/papers/mathematics-of-hidden-information/code/jt_dark_third_integrated.py`
- <a id="research-archive-374"></a>Archive reference 374 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-integrated-degree-zero.json`
- <a id="research-archive-375"></a>Archive reference 375 · `research/papers/mathematics-of-hidden-information/code/jt_dark_third_total_parseval.py`
- <a id="research-archive-376"></a>Archive reference 376 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-total-parseval-control.json`
- <a id="research-archive-377"></a>Archive reference 377 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-return-degree-zero-control.json`
- <a id="research-archive-378"></a>Archive reference 378 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-return.json`
- <a id="research-archive-379"></a>Archive reference 379 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-link-lower.json`
- <a id="research-archive-380"></a>Archive reference 380 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-total-parseval.json`
- <a id="research-archive-381"></a>Archive reference 381 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-integrated-degree-one.json`
- <a id="research-archive-382"></a>Archive reference 382 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-link-degree-one.json`
- <a id="research-archive-383"></a>Archive reference 383 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-integrated-head4.json`
- <a id="research-archive-384"></a>Archive reference 384 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-integrated-head12.json`
- <a id="research-archive-385"></a>Archive reference 385 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-integrated-head18.json`
- <a id="research-archive-386"></a>Archive reference 386 · `research/papers/mathematics-of-hidden-information/code/results/jt-dark-third-positive-anchor.json`
- <a id="research-archive-387"></a>Archive reference 387 · `research/papers/mathematics-of-hidden-information/code/jt_dark_third_positive_anchor.py`
- <a id="research-archive-388"></a>Archive reference 388 · `research/papers/mathematics-of-hidden-information/code/results/jt-c48-all-signed-fine.json`
- <a id="research-archive-389"></a>Archive reference 389 · `research/papers/mathematics-of-hidden-information/code/results/jt-alice-emission-probability.json`
- <a id="research-archive-390"></a>Archive reference 390 · `research/papers/mathematics-of-hidden-information/code/jt_alice_emission_probability.py`
- <a id="research-archive-391"></a>Archive reference 391 · `research/papers/mathematics-of-hidden-information/code/results/jt-alice-emission-probability-4096.json`
- <a id="research-archive-392"></a>Archive reference 392 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-block-native-p2d2.json`
- <a id="research-archive-393"></a>Archive reference 393 · `research/papers/mathematics-of-hidden-information/code/jt_even_block_probe.py`
- <a id="research-archive-394"></a>Archive reference 394 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-retained-port-controls.json`
- <a id="research-archive-395"></a>Archive reference 395 · `research/papers/mathematics-of-hidden-information/code/results/jt-radial-weak-even-bound.json`
- <a id="research-archive-396"></a>Archive reference 396 · `research/papers/mathematics-of-hidden-information/code/jt_radial_weak_even_bound.py`
- <a id="research-archive-397"></a>Archive reference 397 · `research/papers/mathematics-of-hidden-information/code/results/jt-retained-pair-commutator-w2.json`
- <a id="research-archive-398"></a>Archive reference 398 · `research/papers/mathematics-of-hidden-information/code/jt_retained_pair_commutator.py`
- <a id="research-archive-399"></a>Archive reference 399 · `research/papers/mathematics-of-hidden-information/code/results/jt-retained-pair-radial-controls.json`
- <a id="research-archive-400"></a>Archive reference 400 · `research/papers/mathematics-of-hidden-information/code/results/jt-alice-retention-covariance.json`
- <a id="research-archive-401"></a>Archive reference 401 · `research/papers/mathematics-of-hidden-information/code/jt_alice_retention_covariance.py`
- <a id="research-archive-402"></a>Archive reference 402 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-common-port-controls.json`
- <a id="research-archive-403"></a>Archive reference 403 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-full-common-output-controls.json`
- <a id="research-archive-404"></a>Archive reference 404 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-cold-regional-phases.json`
- <a id="research-archive-405"></a>Archive reference 405 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-retained-energy-exit.json`
- <a id="research-archive-406"></a>Archive reference 406 · `research/papers/mathematics-of-hidden-information/code/jt_even_energy_exit.py`
- <a id="research-archive-407"></a>Archive reference 407 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-normal-ordered-output-tapes.json`
- <a id="research-archive-408"></a>Archive reference 408 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-frozen-output-intervals.json`
- <a id="research-archive-409"></a>Archive reference 409 · `research/papers/mathematics-of-hidden-information/code/jt_even_frozen_outputs.py`
- <a id="research-archive-410"></a>Archive reference 410 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-split-cold-output-tapes.json`
- <a id="research-archive-411"></a>Archive reference 411 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-common-difference.json`
- <a id="research-archive-412"></a>Archive reference 412 · `research/papers/mathematics-of-hidden-information/code/jt_even_matter_holdout.py`
- <a id="research-archive-413"></a>Archive reference 413 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-matter-holdout.json`
- <a id="research-archive-414"></a>Archive reference 414 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-shifted-receiver.json`
- <a id="research-archive-415"></a>Archive reference 415 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-lower-energy-corner.json`
- <a id="research-archive-416"></a>Archive reference 416 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-time-criterion.json`
- <a id="research-archive-417"></a>Archive reference 417 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-direct-c28-degree6.json`
- <a id="research-archive-418"></a>Archive reference 418 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-direct-c28-degree8.json`
- <a id="research-archive-419"></a>Archive reference 419 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-weak-read-budget.json`
- <a id="research-archive-420"></a>Archive reference 420 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-polarized-criterion.json`
- <a id="research-archive-421"></a>Archive reference 421 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-polarized-c28-degree6.json`
- <a id="research-archive-422"></a>Archive reference 422 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-polarized-c28-degree8.json`
- <a id="research-archive-423"></a>Archive reference 423 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-direct-c28-degree10.json`
- <a id="research-archive-424"></a>Archive reference 424 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-polarized-c28-degree10.json`
- <a id="research-archive-425"></a>Archive reference 425 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-bare-dressing.json`
- <a id="research-archive-426"></a>Archive reference 426 · `research/papers/mathematics-of-hidden-information/code/jt_even_weak_budget.py`
- <a id="research-archive-427"></a>Archive reference 427 · `research/papers/mathematics-of-hidden-information/code/jt_even_bare_dressing.py`
- <a id="research-archive-428"></a>Archive reference 428 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-unphased-cardinals.json`
- <a id="research-archive-429"></a>Archive reference 429 · `research/papers/mathematics-of-hidden-information/code/jt_even_unphased_cardinals.py`
- <a id="research-archive-430"></a>Archive reference 430 · `research/papers/mathematics-of-hidden-information/code/jt_even_phased_cardinals.py`
- <a id="research-archive-431"></a>Archive reference 431 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-phased-cardinals.json`
- <a id="research-archive-432"></a>Archive reference 432 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-pair-absorption.json`
- <a id="research-archive-433"></a>Archive reference 433 · `research/papers/mathematics-of-hidden-information/code/jt_even_pair_certificate.py`
- <a id="research-archive-434"></a>Archive reference 434 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-pair-certificate.json`
- <a id="research-archive-435"></a>Archive reference 435 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-history-budget.json`
- <a id="research-archive-436"></a>Archive reference 436 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-phase-drift.json`
- <a id="research-archive-437"></a>Archive reference 437 · `research/papers/mathematics-of-hidden-information/code/jt_even_phased_terminal.py`
- <a id="research-archive-438"></a>Archive reference 438 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-phased-terminal.json`
- <a id="research-archive-439"></a>Archive reference 439 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-phased-adjoint.json`
- <a id="research-archive-440"></a>Archive reference 440 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-physical-multiplier.json`
- <a id="research-archive-441"></a>Archive reference 441 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-exchange-adjoint.json`
- <a id="research-archive-442"></a>Archive reference 442 · `research/papers/mathematics-of-hidden-information/code/jt_exchange_coordinates.py`
- <a id="research-archive-443"></a>Archive reference 443 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-high-phased.json`
- <a id="research-archive-444"></a>Archive reference 444 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-scalar-frontier.json`
- <a id="research-archive-445"></a>Archive reference 445 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-high-pair-d12.json`
- <a id="research-archive-446"></a>Archive reference 446 · `research/papers/mathematics-of-hidden-information/code/jt_even_physical_launch.py`
- <a id="research-archive-447"></a>Archive reference 447 · `research/papers/mathematics-of-hidden-information/code/results/jt-even-physical-launch.json`
- <a id="research-archive-448"></a>Archive reference 448 · `research/papers/mathematics-of-hidden-information/code/results/jt-joint-choi-scalar-certificate.json`
- <a id="research-archive-449"></a>Archive reference 449 · `research/papers/mathematics-of-hidden-information/code/results/jt-odd-c28-incident-dual.json`
- <a id="research-archive-450"></a>Archive reference 450 · `research/papers/mathematics-of-hidden-information/code/jt_odd_c28_incident_adjoint.py`
- <a id="research-archive-451"></a>Archive reference 451 · `research/papers/mathematics-of-hidden-information/code/results/jt-odd-c28-cubic-window.json`
- <a id="research-archive-452"></a>Archive reference 452 · `research/papers/mathematics-of-hidden-information/code/results/jt-occupied-energy-atlas/wilson-atlas.json`
- <a id="research-archive-453"></a>Archive reference 453 · `research/papers/mathematics-of-hidden-information/code/results/jt-odd-c28-cubic-window-controls.json`
- <a id="research-archive-454"></a>Archive reference 454 · `research/papers/mathematics-of-hidden-information/code/jt_dark_cubic_window_probe.py`
- <a id="research-archive-455"></a>Archive reference 455 · `research/papers/mathematics-of-hidden-information/jt-occupied-wilson-energy-atlas.md#the-schur-multiplier-bound`
- <a id="research-archive-456"></a>Archive reference 456 · `research/papers/mathematics-of-hidden-information/code/jt_vacuum_right_seed_actions.py`
- <a id="research-archive-457"></a>Archive reference 457 · `research/papers/mathematics-of-hidden-information/code/results/jt-vacuum-wilson-gaussian.json`
- <a id="research-archive-458"></a>Archive reference 458 · `research/papers/mathematics-of-hidden-information/code/jt_vacuum_wilson_gaussian.py`
- <a id="research-archive-459"></a>Archive reference 459 · `research/papers/mathematics-of-hidden-information/jt-spf-lazy-tail-2026-12-01.md#task-5-the-exact-obstruction`
- <a id="research-archive-460"></a>Archive reference 460 · `research/papers/mathematics-of-hidden-information/code/results/jt-pair-incoming-parity.json`
- <a id="research-archive-461"></a>Archive reference 461 · `research/papers/mathematics-of-hidden-information/code/jt_pair_incoming_parity.py`
- <a id="research-archive-462"></a>Archive reference 462 · `research/papers/mathematics-of-hidden-information/code/results/jt-pair-parity-commutator-tail.json`
- <a id="research-archive-463"></a>Archive reference 463 · `research/papers/mathematics-of-hidden-information/code/results/jt-four-support-symmetry.json`
- <a id="research-archive-464"></a>Archive reference 464 · `research/papers/mathematics-of-hidden-information/code/jt_four_support_symmetry.py`
- <a id="research-archive-465"></a>Archive reference 465 · `research/papers/mathematics-of-hidden-information/code/results/jt-vacuum-wilson-return.json`
- <a id="research-archive-466"></a>Archive reference 466 · `research/papers/mathematics-of-hidden-information/code/jt_one_sided_alice_fibre.py`
- <a id="research-archive-467"></a>Archive reference 467 · `research/papers/mathematics-of-hidden-information/code/results/jt-one-sided-alice-fibre-parseval.json`
- <a id="research-archive-468"></a>Archive reference 468 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_vacuum_transport_cut.py`
- <a id="research-archive-469"></a>Archive reference 469 · `research/papers/mathematics-of-hidden-information/code/jt_direct_vacuum_transport_powers.py`
- <a id="research-archive-470"></a>Archive reference 470 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-direct-radial-density-spot.json`
- <a id="research-archive-471"></a>Archive reference 471 · `research/papers/mathematics-of-hidden-information/code/results/jt-direct-vacuum-transport-powers-54.json`
- <a id="research-archive-472"></a>Archive reference 472 · `research/papers/mathematics-of-hidden-information/code/results/jt-alice-physical-radial-fibres.json`
- <a id="research-archive-473"></a>Archive reference 473 · `research/papers/mathematics-of-hidden-information/code/results/jt-bob-physical-radial-fibres.json`
- <a id="research-archive-474"></a>Archive reference 474 · `research/papers/mathematics-of-hidden-information/code/jt_direct_vacuum_positive.py`
- <a id="research-archive-475"></a>Archive reference 475 · `research/papers/mathematics-of-hidden-information/code/jt_positive_radial_fibre.py`
- <a id="research-archive-476"></a>Archive reference 476 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-fibre-slab.json`
- <a id="research-archive-477"></a>Archive reference 477 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-full-fibre.json`
- <a id="research-archive-478"></a>Archive reference 478 · `research/papers/mathematics-of-hidden-information/code/results/jt-direct-vacuum-positive-row64.json`
- <a id="research-archive-479"></a>Archive reference 479 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-cold-cell-15-slab-6.json`
- <a id="research-archive-480"></a>Archive reference 480 · `research/papers/mathematics-of-hidden-information/code/jt_positive_radial_cell.py`
- <a id="research-archive-481"></a>Archive reference 481 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-coverage-117.json`
- <a id="research-archive-482"></a>Archive reference 482 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-coverage-25.json`
- <a id="research-archive-483"></a>Archive reference 483 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-cold-cell-21-full.json`
- <a id="research-archive-484"></a>Archive reference 484 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-cold-cell-22-full.json`
- <a id="research-archive-485"></a>Archive reference 485 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-full-domain-initial.json`
- <a id="research-archive-486"></a>Archive reference 486 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-full-domain-positive-tail.json`
- <a id="research-archive-487"></a>Archive reference 487 · `research/papers/mathematics-of-hidden-information/code/results/jt-positive-radial-full-domain-sharp.json`
- <a id="research-archive-488"></a>Archive reference 488 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-pair-fibre.json`
- <a id="research-archive-489"></a>Archive reference 489 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_wilson_cardinals.py`
- <a id="research-archive-490"></a>Archive reference 490 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-pair-spectral-tail.json`
- <a id="research-archive-491"></a>Archive reference 491 · `research/papers/mathematics-of-hidden-information/code/jt_loaded_pair_spectral_tail.py`
- <a id="research-archive-492"></a>Archive reference 492 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/job-db9593266533/report.json`
- <a id="research-archive-493"></a>Archive reference 493 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/job-9c75bd3a84d7/report.json`
- <a id="research-archive-494"></a>Archive reference 494 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/signed-control.json`
- <a id="research-archive-495"></a>Archive reference 495 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/job-5bc251ac3bc2/report.json`
- <a id="research-archive-496"></a>Archive reference 496 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/job-334fb70a4dff/report.json`
- <a id="research-archive-497"></a>Archive reference 497 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-coherence-audit/job-b538d63bdc48/report.json`
- <a id="research-archive-498"></a>Archive reference 498 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-581994e08702/report.json`
- <a id="research-archive-499"></a>Archive reference 499 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c35-ledger-corrected.json`
- <a id="research-archive-500"></a>Archive reference 500 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-cutoff/job-c147e42e8e34/report.json`
- <a id="research-archive-501"></a>Archive reference 501 · `research/papers/mathematics-of-hidden-information/jt-rotating-coherence-theorem.md#eliminate-the-missing-support-tail-at-the-active-boundary`
- <a id="research-archive-502"></a>Archive reference 502 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-coherence-audit/job-541c84d0e6da/report.json`
- <a id="research-archive-503"></a>Archive reference 503 · `research/papers/mathematics-of-hidden-information/code/results/jt-adjoint-endpoint-holdout/job-5ab4e6b88ed4/report.json`
- <a id="research-archive-504"></a>Archive reference 504 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_adjoint_endpoint_holdout.py`
- <a id="research-archive-505"></a>Archive reference 505 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_bob_vacuum_bridge.py`
- <a id="research-archive-506"></a>Archive reference 506 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/bob-vacuum-109-gram.json`
- <a id="research-archive-507"></a>Archive reference 507 · `research/papers/mathematics-of-hidden-information/code/results/jt-bob-vacuum-bridge/job-b273631e0de9/report.json`
- <a id="research-archive-508"></a>Archive reference 508 · `research/papers/mathematics-of-hidden-information/code/results/jt-bob-vacuum-bridge/job-b273631e0de9/trial.npz`
- <a id="research-archive-509"></a>Archive reference 509 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_bob_signed_quadrature.py`
- <a id="research-archive-510"></a>Archive reference 510 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/bob-vacuum-signed-109.json`
- <a id="research-archive-511"></a>Archive reference 511 · `research/papers/mathematics-of-hidden-information/code/jt_opening_commutator_check.py`
- <a id="research-archive-512"></a>Archive reference 512 · `research/papers/mathematics-of-hidden-information/code/results/jt-opening-commutator-check.json`
- <a id="research-archive-513"></a>Archive reference 513 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c48-alice-corrected.json`
- <a id="research-archive-514"></a>Archive reference 514 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_alice_two_pulse_enclosure.py`
- <a id="research-archive-515"></a>Archive reference 515 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/bob-polynomial.json`
- <a id="research-archive-516"></a>Archive reference 516 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_bob_rotating_polynomial.py`
- <a id="research-archive-517"></a>Archive reference 517 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/vacuum-atlas.json`
- <a id="research-archive-518"></a>Archive reference 518 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c48-vacuum-corrected.json`
- <a id="research-archive-519"></a>Archive reference 519 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_vacuum_galerkin_enclosure.py`
- <a id="research-archive-520"></a>Archive reference 520 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-13b77f1d744d/report.json`
- <a id="research-archive-521"></a>Archive reference 521 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-signed-residual/job-21aeb5d84174/report.json`
- <a id="research-archive-522"></a>Archive reference 522 · `research/papers/mathematics-of-hidden-information/code/results/jt-rotating-coherence-audit/job-475c9ca5f754/report.json`
- <a id="research-archive-523"></a>Archive reference 523 · `research/papers/mathematics-of-hidden-information/jt-golden-continuum-certificate.md#conditional-termination-theorem-for-the-physical-witness`
- <a id="research-archive-524"></a>Archive reference 524 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/manifest.json`
- <a id="research-archive-525"></a>Archive reference 525 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-718c423e442c/report.json`
- <a id="research-archive-526"></a>Archive reference 526 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/vacuum-dark-density-job-918f8e0462c1.json`
- <a id="research-archive-527"></a>Archive reference 527 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_vacuum_dark_density.py`
- <a id="research-archive-528"></a>Archive reference 528 · `research/papers/mathematics-of-hidden-information/jt-golden-cutoff-and-parity-clock.md#a-support-excursion-crosses-the-boundary-twice`
- <a id="research-archive-529"></a>Archive reference 529 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/support-middle-c35-44-deg8-caps-4-6-8-job-5b79dd693482.json`
- <a id="research-archive-530"></a>Archive reference 530 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/shell-residual-diagnostic-55-10-vs-55-12-job-eaf70688c8d3.json`
- <a id="research-archive-531"></a>Archive reference 531 · `research/papers/mathematics-of-hidden-information/code/results/jt-enclosure-2026-12-01/smoke-shell-22-33-deg4-cap2-job-e19d6f68e131.json`
- <a id="research-archive-532"></a>Archive reference 532 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_shell_residual_staged.py`
- <a id="research-archive-533"></a>Archive reference 533 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_degree_ladder.py`
- <a id="research-archive-534"></a>Archive reference 534 · `research/papers/mathematics-of-hidden-information/jt-golden-cutoff-and-parity-clock.md`
- <a id="research-archive-535"></a>Archive reference 535 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-continuous-budget.json`
- <a id="research-archive-536"></a>Archive reference 536 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-incident-terminal.json`
- <a id="research-archive-537"></a>Archive reference 537 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-incident-source.json`
- <a id="research-archive-538"></a>Archive reference 538 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-first-pair-parseval.json`
- <a id="research-archive-539"></a>Archive reference 539 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-continuous-return-d18-d20-n55.json`
- <a id="research-archive-540"></a>Archive reference 540 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d20-n99.json`
- <a id="research-archive-541"></a>Archive reference 541 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d22-n55.json`
- <a id="research-archive-542"></a>Archive reference 542 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d22-n99.json`
- <a id="research-archive-543"></a>Archive reference 543 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-vacuum-energy-defect.json`
- <a id="research-archive-544"></a>Archive reference 544 · `research/papers/mathematics-of-hidden-information/code/jt_c28_vacuum_energy_defect.py`
- <a id="research-archive-545"></a>Archive reference 545 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d22-n55-cap8.json`
- <a id="research-archive-546"></a>Archive reference 546 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d24-n55.json`
- <a id="research-archive-547"></a>Archive reference 547 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d26-n55.json`
- <a id="research-archive-548"></a>Archive reference 548 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-refrozen-direction-d22-d26.json`
- <a id="research-archive-549"></a>Archive reference 549 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-endpoint-d28-n55.json`
- <a id="research-archive-550"></a>Archive reference 550 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-first-exterior-pair-d24.json`
- <a id="research-archive-551"></a>Archive reference 551 · `research/papers/mathematics-of-hidden-information/code/jt_c28_first_exterior_pair.py`
- <a id="research-archive-552"></a>Archive reference 552 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-residual-gram-d22-d24-n55.json`
- <a id="research-archive-553"></a>Archive reference 553 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-harmonic-return-d22-d24-n55.json`
- <a id="research-archive-554"></a>Archive reference 554 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-sampled-return-d22-d24-n55.json`
- <a id="research-archive-555"></a>Archive reference 555 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-primary-gauge-check.json`
- <a id="research-archive-556"></a>Archive reference 556 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-aligned-return-d22-d24-n55.json`
- <a id="research-archive-557"></a>Archive reference 557 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-one-support-tapes.json`
- <a id="research-archive-558"></a>Archive reference 558 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-one-support-panels.json`
- <a id="research-archive-559"></a>Archive reference 559 · `research/papers/mathematics-of-hidden-information/code/jt_c28_occupied_cell.py`
- <a id="research-archive-560"></a>Archive reference 560 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-occupied-cells.json`
- <a id="research-archive-561"></a>Archive reference 561 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-occupied-panel-enclosures.json`
- <a id="research-archive-562"></a>Archive reference 562 · `research/papers/mathematics-of-hidden-information/code/jt_c28_folded_energy_rule.py`
- <a id="research-archive-563"></a>Archive reference 563 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-complete-two-particle-return.json`
- <a id="research-archive-564"></a>Archive reference 564 · `research/papers/mathematics-of-hidden-information/code/jt_c28_folded_energy_kernel.c`
- <a id="research-archive-565"></a>Archive reference 565 · `research/papers/mathematics-of-hidden-information/code/jt_c28_full_one_support.py`
- <a id="research-archive-566"></a>Archive reference 566 · `research/papers/mathematics-of-hidden-information/code/jt_c28_one_support_collocation.py`
- <a id="research-archive-567"></a>Archive reference 567 · `research/papers/mathematics-of-hidden-information/code/jt_golden_primary_poisson.py`
- <a id="research-archive-568"></a>Archive reference 568 · `research/papers/mathematics-of-hidden-information/code/results/jt-golden-primary-poisson.json`
- <a id="research-archive-569"></a>Archive reference 569 · `research/papers/mathematics-of-hidden-information/code/jt_c28_momentum_opening.py`
- <a id="research-archive-570"></a>Archive reference 570 · `research/papers/mathematics-of-hidden-information/code/jt_c28_momentum_fibre_certificate.py`
- <a id="research-archive-571"></a>Archive reference 571 · `research/papers/mathematics-of-hidden-information/code/jt_c28_momentum_cell.py`
- <a id="research-archive-572"></a>Archive reference 572 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-momentum-opening.json`
- <a id="research-archive-573"></a>Archive reference 573 · `research/papers/mathematics-of-hidden-information/code/jt_c28_golden_receiver_sectors.py`
- <a id="research-archive-574"></a>Archive reference 574 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-golden-receiver-sectors.json`
- <a id="research-archive-575"></a>Archive reference 575 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-alice-pair-integral.json`
- <a id="research-archive-576"></a>Archive reference 576 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-alice-pair-budget.json`
- <a id="research-archive-577"></a>Archive reference 577 · `research/papers/mathematics-of-hidden-information/code/jt_c28_alice_pair_budget.py`
- <a id="research-archive-578"></a>Archive reference 578 · `research/papers/mathematics-of-hidden-information/code/jt_c28_tagged_pair_tail.py`
- <a id="research-archive-579"></a>Archive reference 579 · `research/papers/mathematics-of-hidden-information/code/results/jt-c28-tagged-pair-tail.json`
