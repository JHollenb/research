# The loaded first-support Gram at \(C=35\)

The continuum integrates the frozen one-signal opening history over energy rather than reading it at its native nodes. For its support-vacuum component, the full outgoing squared norm of the first support creation is known exactly by Wilson–Parseval, with every intermediate primary degree included. At \(C=35\) the time-integrated squared norms are \(14.74842245859642348\) for the right action and \(0.704106114051291951\) for the left. The arithmetic radii are below \(2.60\times10^{-18}\) and \(5.19\times10^{-19}\), respectively. These are continuous field norms on a frozen trial history. The error of the history itself still enters the entanglement test. Physical Gram and source history ([archive reference 1](#research-archive-1)) · Trial data and native refinements ([archive reference 2](#research-archive-2))

## The physical Gram between energy nodes

Take the bright history \(F_0(r,x,t)\) on one signal quantum and zero support quanta. The incident matter primary is the unique weight-one signal. Creating one support quantum gives one signal and one support, with no identical support quanta in the incident state. The positive discrete-series decomposition has one outgoing primary per degree. The angular normalization and creation coefficient cancel, leaving the unitary Wilson transform. In particular the bosonic Parseval inequality here is an equality. For the right outgoing label limited to \(R=\sqrt{420}\),

$$
\int_0^1\|C_R F_0(t)\|^2\,dt
=\int_0^1\int_0^R\int_0^R |F_0(r,x,t)|^2 K_R(x)\,dx\,dr\,dt,\qquad
K_R(x)=\frac14 e^{-b x^2}\int_0^R e^{-b u^2}G_1(u,x)\mu'(u)\,du ,
$$

where the basis is in flat measure and \(b=.075\). Left creation exchanges the two source energy coordinates. The exact right field on the energy corner preserves the left spectral label. The same formula also gives disjoint outgoing-energy intervals by restricting its inner integral. Wilson normalization and symmetrization ([archive reference 3](#research-archive-3))

The 33-node C35 forward record defines 30 actual trial modes by piecewise quadratic interpolation in each flat spectral coordinate. On each input panel use three orthonormal Legendre polynomials \(e_j\). The physical Gram on the active variable needs the real entries

$$
M_{ij}=\int e_i(x)e_j(x)K_R(x)\,dx .
$$

The spectator contributes an exact identity Gram. The native cardinal-to-Legendre matrix is orthogonal, from Gauss exactness for products of degree at most four. Each input coordinate therefore stays in the same physical norm all the way from the solver tape to the continuum Gram. The time dependence is integrated analytically for every pair of taped Ritz frequencies.

Both continuous integrals use subpanels of width at most \(1/2\), with golden ellipse radius \(\varphi^2\). The weight-one gamma factor is written using \(a(v)=v/(1-e^{-2\pi v})\). The positive integral for its inverse gives \(|a(v+iy)|\le a(v)/\cos(\pi y)\) in the chosen strip. The two quadrature errors are charged separately with the other variable real, using positive weights and the exact polynomial moment alias sums. The 108 rule gives a maximum analytic entry radius below \(5.224\times10^{-18}\). The independently reconstructed 109 rule overlaps it on the held-out first panel. Global continuum Gram and clock control ([archive reference 1](#research-archive-1)) · Executable ([archive reference 4](#research-archive-4))

The outgoing-energy interval \(24<E\le35\) carries fractions \(1.03546\times10^{-8}\) and \(3.65955\times10^{-8}\) of the right and left field masses on this history. The full energy cutoff for the receiver still uses the C35 bound. This measurement concerns the first support field on the fixed source history.

## Native primary cutoffs against the continuum total

All native rows below use the same trial history. Only the energy quadrature used to apply the first support field changes. Each value is the sum of resolved squared norms through intermediate degree 218.

| Energy nodes | Right resolved | Left resolved |
| ---: | ---: | ---: |
| 33 | 14.717966 | 0.977778 |
| 55 | 14.719896 | 0.722310 |
| 77 | 14.719898 | 0.695883 |
| Exact total across all primaries | 14.748422 | 0.704106 |

The 33- and 55-node left sums exceed the certified total by \(0.273672\) and \(0.018204\). For the same physical trial any partial sum over orthogonal primaries is at most the all-degree total. This gives a direct check of underresolved quadrature in the high-degree left action. At 77 nodes, the resolved degree-ten values are \(1.036103\) for the right leg and \(0.606034\) for the left. The right leg carries much more of its weight in high primary degrees. The 77-node remainders after subtracting the resolved sums remain diagnostics until the resolved integrals have their own bounds.

The first 109-digit bin on the 77-node right leg reads \(0.00949111\). The lifted degree-zero mass is \(0.00122234\), with \(0.00800803\) at degree 109 and \(0.00026074\) at degree 218. The first digit therefore mixes degrees whose opposite reflection signs matter in a virtual return. Primary and energy holdouts ([archive reference 2](#research-archive-2))

## The signed virtual return and its hidden parity

In the support-vacuum block, both orders of the opening start by creating one support quantum and then annihilate it. The intermediate representation has one signal and one support. In each primary the right amplitude has a real spectral kernel with a phase \((-i)^j\) times a real angular sign. Physical reflection conjugates this phase for the left amplitude and exchanges the boundary coordinates. Thus the mixed return of degree \(j\) gets the sign \((-1)^j\). Comparing the direct native left-right product through degree eight to this decomposition gives a complex difference of \(1.21\times10^{-18}\) on the taped history.

Write the time-integrated complex contribution before this sign as \(s_j\), and write \(j=109h+r\). The ordinary 109 phase bank observes \(S_r=\sum_h s_{109h+r}\). A second bank shifted by \(\pi/109\) observes \(e^{ir\pi/109}\sum_h(-1)^h s_{109h+r}\). Demodulation gives \(T_r=\sum_h(-1)^h s_{109h+r}\). The required sum is \(\sum_r(-1)^r T_r\). It needs the parity of the high digit even when many high digits are populated. The two banks recover the even-high and odd-high sums separately as \((S_r\pm T_r)/2\).

At 99 energy nodes, cutting through degree 108 gives \(+9.79510\times10^{-6}\) at tick eight. Adding degree 109 gives \(-9.19861\times10^{-6}\). Through degree 218 the alternating value is \(-1.89386\times10^{-7}\), and the companion phase recovers it with complex error below \(3.83\times10^{-18}\) on the supplied directions. Applying the alternating signs to the low-digit sums alone yields a complex value near \(1.86546\times10^{-5}+3.47470\times10^{-6}i\). Its frozen projection would exceed the remaining sign margin. The native fused contraction gives \(+1.78987\times10^{-7}\) on the same histories. These are finite readings of the angular cancellation. Signed return through degree 218 ([archive reference 5](#research-archive-5)) · Parity replay executable ([archive reference 6](#research-archive-6))

Increasing the primary cut to 436 gives \(+1.4659705\times10^{-7}\) on 99 nodes and \(+1.4659711\times10^{-7}\) on 110 nodes. Both use the same frozen histories. At this cut the first-digit-only projection is \(1.8777971\times10^{-5}\) on the 110-node mesh, producing an error of \(1.86314\times10^{-5}\) against the parity-resolved value. The follow-up reaches degree 872 and sums the complete upper virtual return by the exact radial insertion, removing the angular cutoff from this signed term. The absolute physical error of the outer spectral integrations remains in the budget. Degree-436 and 110-node holdout ([archive reference 7](#research-archive-7)) · [All-degree follow-up](jt-virtual-return-fusion.md)

### Replay the signed return using only two-digit clock ticks

For a phase frame at $\theta=2\pi(k/p+s/p^2)$ with $p=109$, demodulate the $p$-point Fourier component of residue $r$ by $e^{-2\pi i sr/p^2}$. The resulting complex read is $\sum_h s_{ph+r}e^{2\pi i sh/p}$. This is a Vandermonde system on the occupied high digits. The signed return follows by contracting its recovered coefficients with $(-1)^{h+r}$. The analog half-shift above recovers the parity sum directly. The digital frames here distinguish the individual high digits. Signed lifting in the optical model ([archive reference 8](#research-archive-8))

An archived-data replay synthesized each frame from the complex angular coefficients, then recovered its two quadratures from base-109 ticks 14, 41, 68 and 95. Through degree 218, the shifts $0,\pm36$ give condition number 1.02652, compared with 44.43124 for $0,\pm54$. Through degree 436, the shifts $0,\pm22,\pm44$ give condition number 1.05478 and recover the complex signed sum within $1.1\times10^{-17}$ on both energy grids. At 110 nodes the first-digit phase projection is $+1.8777971\times10^{-5}$ and the recovered tick-eight value is $+1.4659711\times10^{-7}$. The error quoted is the decoder's replay error on the archived finite coefficients. The radial reduction and continuum errors retain their separate bounds. Archived degree-218 coefficients ([archive reference 5](#research-archive-5)) · Archived degree-436 coefficients ([archive reference 7](#research-archive-7))

## Certified internal energy error for that return

Apply the physical all-degree field Gram to both forward and adjoint support-vacuum tapes. The new form also measures a high spectator-energy projection. The unaffected coordinate remains a three-column polynomial element, so its clipped Gram above \(C=24\) is exactly integrated by a three-node Gauss rule. On the active coordinate use the continuum Gram for outgoing energies \(24<E\le35\).

For one return order, \(C_L Z_0\) and \(C_R F_0\) use opposite active axes. On the intermediate left high-energy region apply Cauchy–Schwarz to the left-active norm on the adjoint and the left-spectator norm on the forward action. On the right high-energy region the two roles exchange. Repeat for the second return order. The sum over these regions gives a conservative bound on the complement of the joint \(C=24\) corner. Including the half from the symmetrized opening and the half from normalized Choi coherence gives

$$
\left|\delta c_{\rm virtual,\,internal\;C35\to C24}\right|<2.951\times10^{-8}.
$$

This bound includes every intermediate primary. It concerns the one signed support-vacuum return on the fixed trial histories. The remaining primary cancellation and other continuum action blocks still enter the full C35 sign. Physical active and spectator projections ([archive reference 1](#research-archive-1)) · Adjoint tape provenance ([archive reference 9](#research-archive-9))

## Odd-clock endpoint correction

The 108 and 109 interval check exposed a shared mapper that put the final node at the left panel endpoint for both parities. The odd clock ends at the cosine \(-\cos(\pi/109)\). Directly mapping every cosine node repairs the first moment and makes the independent Gram enclosures overlap. The correction applies to the previous C35 and C48 odd-clock vacuum and Alice outputs. The even-clock cold seed, heat-moment estimates, support cutoff and parity-clock coefficient inversion use unaffected quadratures. Original raw results remain archived.

The corrected C35 and C48 vacuum matrices each move by \(6.903\times10^{-7}\) in midpoint spectral norm. The certified absolute entry radii are \(7.690\times10^{-17}\) and \(1.572\times10^{-16}\), respectively, around the corrected centers. Both corrected Alice continuum state radii stay below \(5.397\times10^{-18}\). Corrected C35 vacuum ([archive reference 10](#research-archive-10)) · Corrected C48 vacuum ([archive reference 11](#research-archive-11)) · Corrected C35 Alice ([archive reference 12](#research-archive-12)) · Corrected C48 Alice ([archive reference 13](#research-archive-13))

Matched receiver replays move the frozen projection by \(+5.36\times10^{-14}\) at C35 and \(+5.29\times10^{-14}\) at C48. The corrected C35 closure ledger retains the sufficient exact surrogate target \(1.920354\times10^{-5}\). Corrected C35 native replay ([archive reference 14](#research-archive-14)) · Corrected C48 native replay ([archive reference 15](#research-archive-15)) · Corrected C35 ledger ([archive reference 16](#research-archive-16))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/physical-gram.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-4800e76d3bc1/report.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/jt-primary-multiplicity-and-109-clocks.md#a-parseval-bound-for-an-occupied-insertion`
- <a id="research-archive-4"></a>Archive reference 4 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_loaded_parseval_gram.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-4c5d90b3611f/report.json`
- <a id="research-archive-6"></a>Archive reference 6 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_loaded_virtual_return.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-aba725e8841f/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `obsidian/timestamps/2026/11/27/202544-where-the-sign-lives-in-the-109-tower.md`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-e32eba793895/report.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c35-vacuum-corrected.json`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c48-vacuum-corrected.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c35-alice-corrected.json`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c48-alice-corrected.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-718c423e442c/report.json`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/job-13b77f1d744d/report.json`
- <a id="research-archive-16"></a>Archive reference 16 · `research/papers/mathematics-of-hidden-information/code/results/jt-loaded-parseval/c35-ledger-corrected.json`
