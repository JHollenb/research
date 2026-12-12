# Einstein tree amplitude and nonlinear two-cap matching

The harmonic-gauge Einstein equations and the four-source Einstein action give the same four-graviton tree residue for the right angle, the golden angles, and a generic angle. The projected cubic current yields this residue through the two spherical caps of a fixed diamond. The wave-dependent caps change the quartic bulk action through cap displacement and the changing radial endpoint of their intersection. A two-wave calculation on the refitted null caps verifies the cancellation of affine-normal rescalings between metric joint and cap terms. The finite-diamond relative $S$-matrix with independently prepared spherical boundary states still needs its four-source reduced Hamiltonian calculation. Prior angular evolution and linear two-cap map ([archive reference 1](#research-archive-1)) · Quantum Map ([archive reference 2](#research-archive-2))

## Derive the tree residue directly from Einstein evolution

Use signature $(-+++)$ and input three on-shell waves with independently marked amplitudes. In the metric retain square-free products of the three marks. Give the coefficient at label set $I$ momentum $p_I=\sum_{i\in I}p_i$, so a derivative multiplies it by $ip_I$. In harmonic coordinates set $C^\mu=g^{\rho\sigma}\Gamma^\mu_{\rho\sigma}$ and use $R^{\rm red}_{\mu\nu}=R_{\mu\nu}-\nabla_{(\mu}C_{\nu)}$. Its linear term is $-\Box h_{\mu\nu}/2$. At each two-wave label, first compute the source with the corresponding metric coefficient zero and then divide by the linear propagator $p_I^2/2$ with a minus sign. All three pairs are off shell in the non-collinear tests. Contract $-2R^{\rm red}_{123}$, evaluated with the three pair solutions present, with a fourth transverse trace-free polarization at $p_4=-p_{123}$. This is the amputated coefficient in the chosen normalization. Setting all pair currents to zero gives a contact-only control. [Perturbiner recursion in Einstein gravity](https://arxiv.org/abs/1705.00626) · Our reduced Ricci implementation ([archive reference 3](#research-archive-3))

With $s=1$, $x=-t/s$, $v=x(1-x)$, and the common Feynman phase and $\kappa^2$ removed, the results are $1/(4v)$ for $--++$, $(1-x)^4/(4v)$ for $-+-+$, and $x^4/(4v)$ for $-++-$. The all-plus and single-minus tree residues vanish. The four angles were $x=1/2,\varphi^{-2},\varphi^{-1},0.36$. The largest single-leg pure-gauge replacement response was below $7.0\times10^{-17}$. Removing the exchange currents gives a gauge replacement response as large as $0.437$ at $x=\varphi^{-2}$ in the all-plus and two-minus controls. The gauge replacements use $p_{(\mu}\xi_{\nu)}$ with $p\cdot\xi=0$ for each leg. The pair Ricci and harmonic constraint residuals are at roundoff. These results agree with the independent KLT shapes in the normalization that removes $\kappa^2$. Independent tree shapes ([archive reference 4](#research-archive-4)) · Raw real and modular results ([archive reference 5](#research-archive-5))

### Keep the golden momenta in the 109 field

Write $d=4x(1-x)$. The golden values of $d$ are nonsquares in $\mathbb F_{109}$, so the real scattering plane's square-root chart cannot be used directly. In the same field $i=33$ satisfies $i^2=-1$. Choose transverse components $a=(1+d)/2$ and $b=(1-d)/(2i)$. Then $a^2+b^2=d$, and the null directions with longitudinal component $2x-1$ are defined without a field extension. Normalize each outgoing polarization tensor by $d$ after constructing it with screen vectors multiplied by the formal planar sine. Restore the little-group azimuth phases of the fixed incoming frames. The resulting residues are

| $x\bmod109$ | $--++$ | $-+-+$ | $-++-$ | $++++$ | $-+++$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| 55 | 1 | 75 | 75 | 0 | 0 |
| 100 | 33 | 57 | 39 | 0 | 0 |
| 12 | 77 | 79 | 40 | 0 | 0 |

Every entry equals the reduction of its analytic shape, and all 60 gauge replacement reads vanish exactly in the field. The singularity of the real planar chart at these two finite-field points is a coordinate obstruction. The tree residues and their helicity tests are defined on both branches.

## Match rays, screen frames, and induced metrics at the nonlinear corner

Construct a real mixed quadratic metric from two monochromatic waves of frequencies $1.3$ and $0.9$, along the $z$- and $x$-axes with linear polarizations $xx-yy$ and $yz+zy$, and vertex phases $0.31$ and $0.97$. Include the four sum and difference Fourier currents obtained by the same reduced Ricci pair solver. The mixed Ricci and harmonic constraints of those coefficients have combined residual below $1.2\times10^{-16}$. The finite-dose metric retains both linear sources and their mixed term. Higher terms and the single-source quadratic terms are outside this mixed-order construction.

Place the tips at coordinate times $-R,R$ on the central worldline. Start at both in orthonormal tip frames, fix one past launch direction, and solve for the two affine distances and the two future angular parameters that bring the rays to the same event. Parallel transport both screens. At the joint project each into the plane orthogonal to both null normals. Compute the angular Jacobi columns by varying launch direction at fixed affine distance and projecting out the normal components. The angular chart change between their common screen coordinates intertwines the two induced metrics. This is a test of nonlinear characteristic geometry with both caps taken from the **same** constructed spacetime. Nonlinear corner executable ([archive reference 6](#research-archive-6)) · Corner data ([archive reference 7](#research-archive-7)) · [Characteristic matching of fields and frames](https://arxiv.org/html/2611.34924v1#S3.SS6)

Across radii $1.7,3.4$ and amplitude steps $1/109,1/218$, the largest intersection gap is $4.6\times10^{-14}$, and the largest induced-metric residual after the angular chart change is $9\times10^{-15}$. At $R=1.7$ and step $1/109$, the mixed area-density response divided by $R^2$ is $+0.26218$ and the mixed screen rotation is $+0.19521$. With the pair current removed, the same geometric integration gives $-0.63852$ and $+0.32186$. The changed signs and magnitudes distinguish the Einstein pair current from nonlinear geodesic propagation through the two linear waves alone.

## Recover the projected tree residue through both spherical caps

For this separate calculation keep the boundary of the background Minkowski diamond fixed. Let $A$ be the transverse trace-free contraction of the connected cubic source obtained directly from the Ricci recursion above. At the on-shell total momentum $p=(p_0,\boldsymbol p)$, the projected cubic equation is $\Box H=-A e^{ip\cdot X}$. Evolve its time coefficient with $\ddot H_t+|\boldsymbol p|^2 H_t=Ae^{ip_0t}$. The analyzer is the free conjugate phase $u=e^{-ip\cdot X}$. The current $J^\mu=u\partial^\mu H-H\partial^\mu u$ has constant divergence $-A$. Thus, on the two cap boundaries together,

$$
-\frac{1}{\operatorname{Vol}(D_R)}\int_{\partial D_R}J^\mu\,d\Sigma_\mu=A,
\qquad \operatorname{Vol}(D_R)=\frac{2\pi}{3}R^4.
$$

The implementation integrates the resonant time response and the two cap fluxes separately. At three radii it reproduces the tree residue in the five helicity assignments and at all three angles, with maximum absolute error $3.6\times10^{-13}$. Adding a specified free homogeneous component changes the individual cap fluxes and leaves their sum invariant to $2.4\times10^{-13}$. In this fixture the largest change in one normalized cap flux exceeds $0.42$. This demonstrates why a single cap can carry a preparation-dependent contribution even when the combined tree read is fixed. Flux executable ([archive reference 8](#research-archive-8)) · Flux and homogeneous controls ([archive reference 9](#research-archive-9))

For a scalar analyzer phase with the same energy and mismatched spatial momentum $\boldsymbol Q$, the divergence instead reads $-Ae^{i\boldsymbol Q\cdot\boldsymbol X}$. The normalized diamond aperture for $z=R|\boldsymbol Q|$ is

$$
W(z)=\frac{12[2(1-\cos z)-z\sin z]}{z^4},\qquad W(0)=1,
\qquad |W(z)|\le \min(1,12(z+4)/z^4).
$$

It follows by integrating the signed plane wave through the spatial slices at radius $R-|t|$. In the separate cap computation, the angular projection of the spatial current vanishes because $(\boldsymbol p+\widetilde{\boldsymbol p})\cdot\boldsymbol Q=0$ at equal energy. The measured mismatch at $|\boldsymbol Q|=0.8$ and $R=109$ is $1.26438\times10^{-5}$ in units of $A$. This is a controlled large-radius direction test of the projected current on a fixed diamond.

## Read all four sources in the stationary Einstein action

Use four independent parameters $a_i$ with $a_i^2=0$ to extract the coefficient $[,\cdot\,]_{1234}$ of their product. Enter all four on-shell plane waves in the metric and solve all six quadratic currents. In the first-derivative representative of the Einstein action use

$$
\mathcal L_\Gamma=\sqrt{-g}\,g^{ij}\left(\Gamma^a{}_{ib}\Gamma^b{}_{ja}-\Gamma^a{}_{ij}\Gamma^b{}_{ab}\right).
$$

The prefactor $2/\kappa^2$ and the four external metric factors $\kappa$ make the coefficient $2[\mathcal L_\Gamma]_{1234}$ in units of $\kappa^2$. The full product has zero total Fourier momentum, so the density is constant and the fixed-domain integral divides out by the diamond volume. A divergence constructed from the translation-covariant Fourier coefficients gives zero at this label on the fixed domain. In the stationary flat-space tree calculation, any undetermined cubic field enters through the free quadratic form paired with an on-shell leg. After integration by parts that term vanishes because the free leg satisfies the linear Einstein equation. This stationary argument makes no assertion about finite-boundary conditions for resonant cubic fields. Four-source implementation ([archive reference 10](#research-archive-10)) · Action and Ricci comparisons ([archive reference 11](#research-archive-11))

The independent action evaluation agrees with the Ricci read to $4.5\times10^{-16}$ across four angles and five helicity choices. The 15 modular amplitudes agree exactly, and all 60 longitudinal replacements vanish in $\mathbb F_{109}$. In the right-angle $++++$ fixture the contact and exchange contributions are $-19/32$ and $+19/32$. The right-angle $--++$ fixture gives $-11/32$ and $43/32$, summing to 1. These decompositions use the specified first-derivative representative and harmonic-gauge perturbiner. Raw real and modular rows ([archive reference 11](#research-archive-11))

## Move the null graphs through quadratic order

Write the cap graphs as $t_\pm(\mathbf x)=\pm(R-r)+u_{\pm,1}+u_{\pm,2}+O(a^3)$, where $u_{\pm,j}$ has degree $j$ in the sources, and let $\mathcal L_j$ be the degree-$j$ part of $\mathcal L_\Gamma$. For a null graph with background slope $w=\pm1$, put $k=(1,-w\hat{\mathbf n})$, with $w=1$ on the lower graph, and write $g^{-1}=\eta^{-1}+q_1+q_2+O(a^3)$. Expanding the graph eikonal equation at the unperturbed graph gives

$$
\begin{aligned}
 2w\,\partial_r u_1 &= -q_1(k,k),\\
 2w\,\partial_r u_2 &= -q_2(k,k)-u_1\partial_t q_1(k,k)
                         +2q_1\bigl(k,(0,\nabla u_1)\bigr)-|\nabla u_1|^2.
\end{aligned}
$$

Both radial equations have zero displacement at their tip. The first integrates each plane wave analytically, and the second integrates the mixed source on both graphs. A constant anisotropic metric gives the exact ellipsoidal cone and checks the displacements to $4.5\times10^{-16}$. Pulling Minkowski back by a time-dependent Fourier diffeomorphism that fixes both tips provides independently known first and mixed displacements. Their maximum discrepancy is $1.9\times10^{-13}$. Eikonal and integration code ([archive reference 12](#research-archive-12))

Expanding the time integral at fixed $r<R$ gives the upper minus lower cap contribution from $\mathcal L_3 u_1+\mathcal L_2 u_2+(\partial_t\mathcal L_2)u_1^2/2$. The radial endpoint moves by $d_1=(u_{+,1}-u_{-,1})/2$ at $t=0$ and $r=R$. To leading order its oriented thin-shell integral contains the gap $-2(r-R)+(u_{+,1}-u_{-,1})$. Integrating from $R$ to $R+d_1$ gives the additional edge contribution

$$
R^2\int d\Omega\,\left[\mathcal L_2(0,R\hat{\mathbf n})\,(u_{+,1}-u_{-,1})^2/4\right]_{1234}.
$$

This edge contribution comes from the bulk integration domain. The gravitational joint action supplies its own term. For the right angle at $R=1.7$, the volume-normalized $--++$ bulk read moves from $1$ to $1.19588308$. The three larger signed shape terms are $+0.60735779$, $-0.08346341$, and $-0.32801130$, with the last coming from the endpoint. The $++++$ read moves from zero on the fixed domain to $+0.06079289$ at $R=1.7$ and $-0.21072922$ at $R=3.4$. The same panel includes the real golden angle $x=(3-\sqrt5)/2$. The normalized terms agree between the two quadrature orders to $1.6\times10^{-15}$. These are bulk components in a specified action representative, so the all-plus shape response measures the terms the finite-boundary comparison must account for. Moving bulk measurements ([archive reference 13](#research-archive-13))

## Compare affine normalizations at the shared joint

For a local angular patch, use parameters $\lambda_\pm$ increasing from each regular tip to the shared joint. Let $A(\lambda)$ be the angular area density and $\Theta=A'/A$. Orient the normalization-dependent combination as $J-C_+-C_-$, omitting the common gravitational prefactor, with

$$
J=A_S\log|\ell_+\cdot\ell_-/2|,\qquad C_\pm=\int A'_\pm\log(\ell_{\rm ct}|\Theta_\pm|)\,d\lambda_\pm.
$$

Pull both cap densities into the same angular coordinates at the joint. A constant rescaling $\ell_\pm\mapsto b_\pm\ell_\pm$ sends $\Theta_\pm\mapsto b_\pm\Theta_\pm$. The joint shifts by $A_S\log(b_+b_-)$ and each cap shifts by $A_S\log b_\pm$ because $A(0)=0$. The cancellation holds for each geometry and hence for its source derivatives. This choice of boundary action still has a reference length. Its rescaling $\ell_{\rm ct}\mapsto L\ell_{\rm ct}$ changes the combination by $-2A_S\log L$. [Metric null action, Appendix A](https://arxiv.org/html/1609.00207#A)

Refit the common corner of the real two-wave metric for each source sign combination and integrate along both rays. The angular Jacobi columns give the area and expansion in the transported screens. The test uses one angular patch, radii $1.7$ and $3.4$, paired source steps $1/109$ and $1/218$, and affine scales $109$ and $1/3$. At $R=1.7$ and step $1/109$ with the pair current the joint response changes from $-1.73287$ to $+0.98932$. The combined response is $-1.68450$ in both normalizations. The largest affine discrepancy is $3.3\times10^{-10}$ before finite differencing and $5.2\times10^{-6}$ on the mixed derivative. The reference-length identity for doubling agrees on the mixed derivative to $9.4\times10^{-7}$. The flat-cone check uses $-2R^2[\log(2\ell_{\rm ct}/R)+1/2]$, agreeing within $3.5\times10^{-9}$. Patch calculation ([archive reference 14](#research-archive-14)) · Joint and cap responses ([archive reference 15](#research-archive-15))

The finite-diamond relative $S$-matrix still needs the four-source read at fixed reduced canonical data. The null normalization check uses the metric expansion counterterm. The relative-evolution construction instead calls for varying the framed cap and joint terms and their embeddings in $H_c=H\circ\iota-\Theta(\partial_t\iota)+\partial_t\chi$. The four-source calculation needs those terms together with the nonlinear bulk fields and a common incoming and outgoing packet normalization. [Moving caps in the reduced Hamiltonian](https://arxiv.org/html/2611.34924v1#S3.SS4) · [Boundary variation and embedding charge](https://arxiv.org/html/2611.34924v1#A2.SS2) · [Relative evolution and source contacts](https://arxiv.org/html/2611.34924v1#A3.SS2)

## Recover the bulk density by measuring its moving aperture

Shape calculus studies how integrals change when their domains move. Its simplest aperture calibration is an average over the actual domain. For a continuous coordinate density $f$ and shrinking domains around one point, $\int_D f/\mathrm{Vol}_{\rm coord}(D)$ converges to the value of the density at that point. Apply this calibration to the specified first-derivative Einstein density in the harmonic chart, using the same wave-dependent domain for the action and for the coordinate volume. Keep the tips at fixed coordinate displacement $2R\,\partial_t$. [Hadamard shape calculus](https://arxiv.org/abs/1509.01816) · [Finite-aperture stencil](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-finite-aperture-recovery-theorem)

Let $g_c(a)=g(0,a)$ be the metric frozen at the center. To leading order in the aperture it gives the volume ratio

$$
W(a)=\frac{\mathrm{Vol}_{\rm coord}(D_R(g_c(a)))}{\mathrm{Vol}_{\rm coord}(D_R(\eta))}
    =\frac{(-g_{c,00}(a))^2}{\sqrt{-\det g_c(a)}}.
$$

The frozen metric sends the diamond to a Minkowski diamond with proper tip separation $2R\sqrt{-g_{c,00}}$. Volume scales with the fourth power of that separation, and the coordinate Jacobian supplies the determinant in the denominator. The four-wave observer normalized by the background volume therefore tends to $2[\mathcal L_\Gamma(0,a)W(a)]_{1234}$. Dividing by the moving volume before taking the four-source coefficient gives $2[\mathcal L_\Gamma(0,a)]_{1234}$. In the transverse trace-free fixtures $W_1=0$ and $\mathcal L_\Gamma$ starts at source degree two. The difference of the two limits is exactly $2[\mathcal L_2(0,a)W_2(a)]_{1234}$.

The cap and edge give an independent calculation of this volume correction. Set $h_{i,nn}=\hat n^a h_{i,ab}\hat n^b$ for spatial indices and write $\langle\cdot\rangle$ for the normalized sphere average. At a mixed label $ij$, the cap gives $-\tfrac32(\operatorname{tr}_s h_{ij}/3+h_{ij,00})+\tfrac34\langle h_{i,nn}h_{j,nn}\rangle$. The radial edge gives $3\langle h_{i,nn}h_{j,nn}\rangle$. These follow from the two roots of $g_{00}(t-t_{\rm tip})^2+2rg_{0n}(t-t_{\rm tip})+r^2 g_{nn}=0$ and the oriented thin-shell integral. The sphere average of the product is $(\operatorname{tr}_s h_i\operatorname{tr}_s h_j+2\operatorname{tr}_s(h_i h_j))/15$. All denominators here are units in base 109.

### The two aliases in base 109

The normalized smooth small-aperture series has even powers of $R$. In dimensionless coordinates, reversing $R$ and inverting all four coordinates interchanges the two tips and gives the same integral. In the background-volume read the stationary coefficient and the volume correction are both of order $R^0$. In a model with independent constant contributions $B,V$ and the first two radius coefficients, $(B,V)\mapsto(B+d,V-d)$ leaves every radius sample fixed. Measuring the moving volume supplies the missing record. This ambiguity persists under arbitrary digit lifts.

Once the constant is calibrated, take the squared radii at consecutive golden steps with $q=\varphi^{-2}$ and nodes $(1,q,q^2)$. Ordinary three-node Lagrange interpolation at zero preserves the constant and kills the $R^2$ and $R^4$ coefficients. The two first-digit node sets are $(1,100,81)$ and $(1,12,35)$, with determinants $49$ and $100$ and weights $(58,108,53)$ and $(53,108,58)$. Adjacent reads therefore cancel those two powers at each lifted precision. At stride $27$ the nodes reduce to $(1,-1,1)$. A constant and a quartic-in-radius coefficient then alias at the first digit. The determinant has valuation one on both lifts, so one extra digit repairs this sampling collision. For an analytic real radius dependence the degree-two interpolation in $R^2$ leaves an $O(R^6)$ remainder. The modular replay checks the polynomial identities and the native constant term. [Existing golden aperture theorem](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#golden-finite-aperture-recovery-theorem) · Shared Hensel roots ([archive reference 16](#research-archive-16))

### Check against the Einstein perturbiner

The two volume calculations agree on every mixed pair coefficient through $109^4$. After volume calibration the action read agrees with the independent amputated Ricci read for all five helicity fixtures, at $x=1/2,q,1-q$ on both arithmetic branches. Crossing also preserves the cap and edge corrections after permuting helicities. The physical golden setting uses $\varphi>1$ and its crossed angle $1-q$. The two base-109 reductions of that algebraic calculation are kept separately.

At the right angle the all-plus read before calibration has low-to-high digits $(53,100,11,5)_{109}$. Its first digit splits as $7+46=53$ from the cap and edge, and the calibrated four-digit read is zero. The $--++$ constant changes from $(95,86,52,100)_{109}$ to $(1,0,0,0)_{109}$. The result treats the coordinate-volume normalization of the harmonic-chart bulk action. The finite-boundary scattering comparison still requires the framed boundary action and independently prepared packets. Exact replay ([archive reference 17](#research-archive-17)) · Four-digit results ([archive reference 18](#research-archive-18))

## Resolve the finite-radius coefficients in base 109

Rescale the radial coordinate by $r=Rs$ and evolve the two null graphs as polynomials in $R$ through degree eight. Replace every Fourier phase by its formal Taylor jet, with the selected lift of $i^2=-1$. Integrate each radius coefficient using polynomial moments. The radial rule uses $\int_0^1s^k ds=1/(k+1)$, and the angular rule uses a lifted order-18 azimuth clock and exact cosine moments. At degree $k$ in $R$ the angular integrands have degree at most $k+6$. The replay checks all 680 Cartesian sphere moments through degree 14. A static Fourier coordinate change of Minkowski fixes both tips and supplies known null graphs on both caps, matching all 38,880 tested first- and second-source Taylor entries. All these checks are exact through $109^4$. Radius-series code ([archive reference 19](#research-archive-19))

Write $A_j(R)$ for the degree-$j$ action contribution already divided by the background volume and $V_j(R)$ for the relative coordinate-volume contribution. A first-order transverse trace-free plane wave gives $V_1(R)=0$ because its spherical average can only contract its polarization with the spatial trace or its own momentum. The full degree-four normalization therefore reads $A_4(R)-[A_2(R)V_2(R)]_{1234}$. Here $A_2$ is averaged over the unperturbed diamond, and $V_2$ is calculated from the moving caps and their radial endpoint. This subtracts the finite-radius volume term as well as the constant correction. The constant agrees with the earlier small-diamond limit, the odd coefficients vanish, and the five helicity fixtures obey crossing for all the computed coefficients on both algebraic branches. Exact radius coefficients ([archive reference 20](#research-archive-20))

### Golden reads locate the first uncancelled coefficient

Let $z=R^2$ and write the resulting polynomial as $C_0+C_2z+C_4z^2+C_6z^3+C_8z^4$. For the native series truncated through $R^6$, interpolation at zero from $(1,q,q^2)$ leaves the offset $q^3C_6$. The next golden tick $q^3$ differs from the quadratic forecast by $C_6(q^3-1)(q^3-q)(q^3-q^2)$. The reciprocal design gives the offset $q^{-3}C_6$. Solving those two constant estimates recovers $C_0$ and $C_6$ with a determinant $q^3-q^{-3}=-8\sqrt 5$, a unit with first digits 50 and 59 on the two branches. For the degree-eight series the four-node constant estimate still has the exact offset $-q^6 C_8$. A fifth consecutive node subtracts it. The five-node weights leave an $O(R^{10})$ remainder for the corresponding analytic small-radius series. The modular calculations evaluate the Taylor polynomials. Golden polynomial replays ([archive reference 20](#research-archive-20))

For the right-angle all-plus channel the first digits of $(C_0,C_2,C_4,C_6,C_8)$ are $(0,79,40,46,98)$. The two forward three-node estimates of the sixth-order truncation give 38 and 27. The next-tick errors are 36 and 9. The four-node solve recovers the all-plus zero through four digits in the sixth-order truncation. Including the eighth-order term gives first-digit offsets 72 and 91 and the five-node solve again recovers zero. These finite-radius terms survive the volume calibration of the constant. Readouts and controls ([archive reference 20](#research-archive-20))

### An angular zero of the sixth-order term

Scan the 54 noncollinear angle addresses modulo 109 up to $x\leftrightarrow 1-x$. In the $++++$ channel $C_6$ vanishes at $x=34$ and the crossed address 76. The scan finds zero such addresses in $--++$. At the all-plus root the derivative is $108$ modulo 109, giving unique Hensel lifts. The two lifts have low-to-high digits $(34,103,105,12)$ and $(76,5,3,96)$. At these addresses the sixth-order leakage vanishes through $109^4$ while $C_8$ starts with digit 79. The branch $q=100\bmod109$ lands at $x=q^3=34\bmod109$, but the lifted golden angle starts $(34,98,\ldots)$ and its $C_6$ starts $(0,5,\ldots)$. The first digit of the golden clock locates the zero and the independent Hensel solve supplies its higher digits. This is a zero of the harmonic-chart aperture correction in the base-109 ring. The finite relative $S$-matrix still requires the framed boundary terms and external wave-packet calculation. Full angle scan and lifted roots ([archive reference 20](#research-archive-20))

## Use the 109 dimensions to choose radii

The dimension catalogue has two relevant mechanisms. The first groups powers into multiplicative phase classes. The second is the chain of ideals in a Taylor ring, where multiplication by the local coordinate is a Jordan shift. In the radius calculation multiplication by $R^2$ acts separately on $\mathbb F_{109}[[R^2]]$ and $R\mathbb F_{109}[[R^2]]$. These are the infinite even and odd subspaces. In the 109-layer jet they truncate to chains of lengths 55 and 54, the same lengths as multiplication by a nilpotent coordinate squared in the catalogue. The Einstein bulk series here belongs to the even chain. Golden clocks and the 109-layer jet ([archive reference 21](#research-archive-21)) · Even and odd Jordan chains ([archive reference 22](#research-archive-22)) · Cyclic-code dimensions ([archive reference 23](#research-archive-23))

### Multiplicative periods predict the sampling ranks

With $z=R^2$, let $z_j=z_0 q^{dj}$ where $q=\varphi^{-2}$ has order 54 modulo 109 and $z_0$ is a unit. The stride $d$ leaves a subgroup of size $L=54/\gcd(54,d)$. For every power $z^k$, the normalized producer phase is $q^{dk}$. Thus the observer sees the same phase for every degree in a class modulo $L$. For finite polynomials the kernel on the full $L$-node clock is the ideal $(z^L-z_0^L)$. Equivalently, at a unit anchor the read combines infinitely many possible degree labels into $L$ classes, with a separate convergence requirement for an actual infinite-series evaluation. The finite rank of $m$ consecutive degrees read at $m$ consecutive ticks is $\min(m,L)$. The dimension catalogue's code deserts arise from irreducible factor sizes. The same grouping by a subgroup controls a different object here, the rank of the radius sampling matrix. Catalogue's degree-folding test ([archive reference 24](#research-archive-24))

Five uniform golden reads can have ranks $1,2,3,5$ at one digit. Rank 4 is missing. Stride 9 is the largest divisor stride of 54 leaving enough distinct nodes to recover $1,R^2,R^4,R^6,R^8$. On the $q=100$ branch its first five squared-radius ratios are $(1,64,63,108,45)$. The sixth is 46. The $q=12$ branch traverses the same subgroup in reverse. Adjacent radii also recover all five coefficients.

### The Jordan filtration predicts lost digits

Write $a=v_{109}(R_0)$ and use the algebraic lift of the golden phase. On both branches $v_{109}(q^{54}-1)=1$. Binomial lifting gives, for $i\ne j$,

$$
v_{109}(z_j-z_i)=2a+\begin{cases}
0,&L\nmid j-i,\\
1+v_{109}(d)+v_{109}((j-i)/L),&L\mid j-i.
\end{cases}
$$

In the Newton basis $N_k(z)=\prod_{i<k}(z-z_i)$, the $k$th pivot therefore loses

$$
\ell_k=2ak+(1+v_{109}(d))\lfloor k/L\rfloor+v_{109}(\lfloor k/L\rfloor!).
$$

Every later entry of that Newton column is divisible by the same power. Its product contains at least $\lfloor k/L\rfloor$ consecutive quotients of multiples of $L$, whose product is divisible by $\lfloor k/L\rfloor!$. The next tick attains the minimum, so the sequence is a $109$-ordering in Bhargava's sense. Dividing out the column costs leaves a unit triangular matrix. The input basis change is unit triangular and the costs are increasing, so these are also the Smith invariant valuations. The exact replay checks the five-column losses independently with minors and the long pivot sequence across the first factorial carry. It reconstructs the four known digits of the native Einstein coefficient vector by embedding those digits as fixed coefficients and generating higher-precision polynomial reads. [Bhargava's $P$-orderings](https://doi.org/10.1515/CRLL.1997.490.101) · Exact replay ([archive reference 25](#research-archive-25)) · Precision and schedule data ([archive reference 26](#research-archive-26))

| Radius anchor | Golden stride | Rank at one digit | Digits lost by Newton order | Input digits for four coefficient digits |
| --- | ---: | ---: | --- | ---: |
| Unit | 1 or 9 | 5 | $(0,0,0,0,0)$ | 4 |
| Unit | 18 | 3 | $(0,0,0,1,1)$ | 5 |
| Unit | 27 | 2 | $(0,0,1,1,2)$ | 6 |
| Unit | 54 | 1 | $(0,1,2,3,4)$ | 8 |
| $v_{109}(R_0)=1$ | 1 | 1 | $(0,2,4,6,8)$ | 12 |

At stride 54 the nodes coincide at the first digit. The local Newton coordinates distinguish successive Taylor orders at that single residue the way repeated-root checks distinguish the catalogue's Jordan layers. For radii divisible by 109, the two-digit separation between the first few orders comes from squaring $R$. At the right angle the $R^2$ coefficient is a unit in both tested helicities, so $v_{109}(F(R)-F(0))=2v_{109}(R)$ holds for the computed polynomial at such radii. All the higher computed terms are strictly deeper in the digit filtration.

### Hold out two additional Einstein orders

The smallest subgroup clock with enough room for five degrees has six nodes. Lift the stride-9 radius ratio $\rho^9$ with $\rho=\varphi^{-1}$ to an exact order-12 unit via $(\rho^9)^{109^{e-1}}\bmod109^e$. Its square has exact order six. The six equal weights isolate degrees divisible by six in $z$, which predicts cancellation of $R^2$ through $R^{10}$ and a fold of $R^{12}$ into the constant. The unadjusted algebraic golden ratio returns only modulo 109 at this period, and its equal-weight cancellations leak at higher digits. For the $q=100$ branch the six lifted radius labels reduce to $(1,101,64,33,63,41)$. These are modular radius ratios.

The native right-angle bulk computation now reaches $R^{12}$ using exact polynomial integration with all 1,330 angular moments through degree 18 checked. It retains the old coefficients through $R^8$. The new $R^{10}$ digits start with 84 for $++++$ and 8 for $--++$. The $R^{12}$ digits start with 57 and 93. The six-node Fourier inverse gives exactly the predicted alias on both branches through $109^4$. Moving to the nine-node subgroup at stride 6 recovers all seven computed coefficients, including the constants 0 and 1. The corresponding nine-node mean first aliases $R^{18}$. Extended Einstein coefficients and both subgroup replays ([archive reference 26](#research-archive-26))

### Check candidate stationary radii against the higher orders

Stationarity of the computed bulk polynomial is a separate test from invertibility of the observer. At order $R^8$, the derivative has nonzero roots $R=53,56$ for $++++$ and $R=17,92$ for $--++$ modulo 109. Each root lifts through four digits in that truncation. Adding the independently computed $R^{10}$ and $R^{12}$ terms leaves only $R=0$ stationary at the first digit in either channel. The low-degree candidates are truncation-dependent. The structural prediction here concerns which radius schedules can distinguish degrees. Determining stationary radii of the full bulk function, or of the framed relative $S$-matrix, requires a separate calculation. Stationary-radius holdout ([archive reference 26](#research-archive-26))

## Check the specified radius addresses

Evaluate the right-angle $++++$ and $--++$ harmonic-chart bulk polynomials at the integer addresses $24,36,54,81,108,109,110$, through four base-109 digits. These are dimensionless radius labels in the $s=1$ normalization. Unit-radius results are evaluations of the Taylor truncations. In the same replay, interpret each integer as a golden tick stride with a unit anchor. That second use changes the spacing of the samples instead of evaluating the action at the integer radius. Selected-radius implementation ([archive reference 27](#research-archive-27))

| Address | Golden tick of $R^2\bmod109$ on the $q=100$ branch | Order of $R^2$ if used as a multiplier | Rank of five reads if used as a stride | Input digits for four coefficient digits at that stride |
| ---: | ---: | ---: | ---: | ---: |
| 24 | 37 | 54 | 5 | 4 |
| 36 | 26 | 27 | 3 | 5 |
| 54 | 15 | 18 | 1 | 8 |
| 81 | 4 | 27 | 2 | 6 |
| 108 | 0 | 1 | 1 | 8 |
| 109 | — | — | 5 | 4 |
| 110 | 0 | 1 | 5 | 4 |

As a squared-radius multiplier, 24 generates the full 54-element square subgroup. As a stride it leaves period nine, so it also carries the seven orders through $R^{12}$ in a uniform golden read. As strides, 109 agrees with stride 1 and 110 with stride 2 at the first digit. The integer radius 109 lies at positive 109-adic valuation. Its higher powers vanish through the first four digits, whereas its stride is full rank because it is coprime to 54.

### The center radius has a bound on omitted orders

Let $F(R)$ be the full formal radius series at fourth degree in the sources for this bulk fixture. For positive $a=v_{109}(R)$ it defines a convergent 109-adic series and satisfies

$$F(R)\equiv C_0+C_2R^2\pmod{109^{4a}}.$$

To bound the radius tail, the denominators of any degree-$k$ summand have at most sixteen factors, each dividing $(k+7)!$, apart from units in the wave and pair data. The first-order scaled displacement and gradient use at most three such factors from the exponential, its radial average and the angular derivative of that average. The mixed displacement uses at most seven from products and one radial integration. Multiplication by the remaining phase and the final radial and angular integrations use at most ten in the quartic action. The quadratic moving-volume contribution uses at most nine and the quadratic background action at most four. The angular moment denominator divides $(k+7)!$ since the angular degree is at most $k+6$. All the remaining time and radial moment denominators have arguments at most $k+7$. Thus for $4\le k\le101$ every denominator is a unit. For $k\ge102$, Legendre's bound gives $v_{109}(C_kR^k)\ge ak-16(k+7)/108\ge4a$, and the valuation grows with $k$. This bounds the uncomputed radius orders without making a claim about other source orders or boundary terms.

At $R=109$ the resulting four low-to-high digits are $(0,0,79,98)$ for $++++$ and $(1,0,84,43)$ for $--++$. For a precision exponent $e\ge1$, setting $R=109^e$ places the leading correction at digit position $2e$ and suppresses the higher radius terms through position $4e-1$. If $e$ denotes Euler's number, the ordinary real constant supplies no canonical residue here. The 109-adic exponential series at 1 diverges, since its terms $1/n!$ do not tend to zero. Base-109 center calculation ([archive reference 28](#research-archive-28)) · [Conrad on the $p$-adic exponential](https://kconrad.math.uconn.edu/blurbs/gradnumthy/infseriespadic.pdf)

### The neighbors read a slope

For each even truncation, $F(110)-F(108)=F(1+109)-F(1-109)$. The first digit cancels and the difference is $218F'(1)$ modulo $109^3$. Through $109^4$ the expression also includes $109^3F'''(1)/3$. The replay checks this identity exactly for both helicities. The neighboring addresses are therefore a centered difference read of the unit-radius polynomial and the center address is a read of the small-radius expansion. Neighbor reads and slope replay ([archive reference 28](#research-archive-28))

### Higher-order check at the chosen unit radii

The exact Einstein calculation now includes $R^{14},R^{16},R^{18},R^{20}$ and checks all 3,654 angular monomials through degree 26. The full four-digit prefixes through $R^{12}$ reproduce the previous run. In the $R^{20}$ truncation, the first digits of the unit-address responses and slopes are as follows. The center row uses the same convention and is also covered by the all-orders radius-tail bound for this source coefficient.

| $R$ | $++++$ value | $--++$ value | $++++$ slope | $--++$ slope |
| ---: | ---: | ---: | ---: | ---: |
| 24 | 97 | 24 | 46 | 56 |
| 36 | 55 | 47 | 23 | 59 |
| 54 | 99 | 54 | 7 | 87 |
| 81 | 55 | 10 | 88 | 28 |
| 108 | 54 | 91 | 38 | 31 |
| 109 | 0 | 1 | 0 | 0 |
| 110 | 54 | 91 | 71 | 78 |

At order 16 the $--++$ value at 24 and the $++++$ slope at 81 have zero first digits. The order-18 and order-20 checks change both. At order 18 the $--++$ value at 36 has a zero first digit and order 20 changes it to 47. All unit-address slopes in the order-20 panel are nonzero at the first digit. At 109 the slope begins $(0,49)$ in $++++$ and $(0,59)$ in $--++$, as follows from $F'(R)=2C_2R\bmod109^{3a}$ at positive valuation $a$. The isolated low-order zeros at the unit radii identify dependence on the truncation. All truncations and four-digit reads ([archive reference 28](#research-archive-28))

## The quadratic radius fold and the Chebyshev critical point

Put $p=109$ and $R=p^e u$ with $e\ge1$ and unit $u$. Since the radius read is even and $C_2$ is a unit in both right-angle helicity channels, the bound on the omitted radius orders gives

$$
p^{-2e}\bigl(F(p^e u)-F(0)\bigr)\equiv C_2u^2\pmod{p^{2e}},
\qquad v_p(F(R)-F(0))=2v_p(R).
$$

The exponent $e$ sets the input scale. Each increment of $e$ moves the leading correction two more digits into the raw read and gives two more digits of separation from terms of degree four and above. Subtracting the baseline and shifting back $2e$ places exposes the quadratic response. This requires corresponding absolute precision in the original read. At $R=109^2$, all eight digits are fixed by the archived four digits of $C_2$ and the tree constants. The low-to-high digits are $(0,0,0,0,79,98,44,37)$ for $++++$ and $(1,0,0,0,84,43,104,36)$ for $--++$. Radius coefficients used in the replay ([archive reference 28](#research-archive-28))

The degree-two Chebyshev polynomial from the chaos study has the same local law. For $D_2(x)=x^2-2$, the shifted value is $D_2(p^e u)-D_2(0)=p^{2e}u^2$. At $e=1$ the 109 inputs $pu$ agree modulo $p^2$. The next digit has 55 distinct values, including zero, as proved by the pairing $u\leftrightarrow-u$. That pairing persists at finer precisions. It is the same symmetry that removes the radius sign in the Einstein bulk read. The square of $109$ here indicates a digit layer in $\mathbb Z/109^2\mathbb Z$. The Chebyshev map's chaotic behavior in its real form concerns iteration of the map. Chebyshev critical fiber at two digits ([archive reference 29](#research-archive-29)) · Chebyshev polynomial and phase doubling ([archive reference 30](#research-archive-30))

There is a new difference between the two Einstein helicities. The normalized first digit is $79u^2$ for $++++$ and $84u^2$ for $--++$. Euler's criterion gives $79^{54}=-1$ and $84^{54}=1$ in $\mathbb F_{109}$. The two images for unit $u$ are therefore the 54 nonsquares and the 54 nonzero squares, respectively. The exhaustive first-digit replay gives 55 outputs per channel including zero, with only zero shared. The square classes refer to the stated stripped bulk normalization. Native coefficients ([archive reference 28](#research-archive-28))

The equivalence to squaring also admits an exact local change of radius. For $R$ in $p\mathbb Z_p$, define

$$
U(R)=R\sqrt{\frac{F(R)-F(0)}{C_2R^2}}.
$$

The ratio extends to 1 at the origin. Its difference from 1 lies in $p^{2e}\mathbb Z_p$ at depth $e$, so there is a unique square root congruent to 1 modulo $p$. Consequently $U(R)\equiv R\bmod p^{3e}$ and $F(R)-F(0)=C_2U(R)^2$ throughout the small-radius disc. The radius rescaling itself is invertible there. With $R=pt$ the scaled coordinate $U(pt)/p$ is $t+p^2H(t)$ for a converging power series $H$ with integral coefficients. Such an $H$ is 1-Lipschitz, and solving $t=w-p^2H(t)$ is a contraction. The first correction is $(C_4/(2C_2))R^3$, whose residue is 72 for $++++$ and 77 for $--++$. This is a quadratic normal form for the bulk observable in the specified gauge and normalization.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/null-cone-angular-shear-and-tree-fixtures.md`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/indexes/quantum-map.md#four-graviton-scattering-and-ultraviolet-matching`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/einstein_four_graviton_perturbiner.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/null-cone-angular-shear-and-tree-fixtures.md#independent-flat-space-tree-target`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/einstein-four-graviton-perturbiner.json`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/einstein_two_cap_corner.py`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/einstein-two-cap-corner.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/einstein_tree_diamond_flux.py`
- <a id="research-archive-9"></a>Archive reference 9 · `research/papers/mathematics-of-hidden-information/code/results/einstein-tree-diamond-flux.json`
- <a id="research-archive-10"></a>Archive reference 10 · `research/papers/mathematics-of-hidden-information/code/einstein_four_source_action.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/einstein-four-source-action.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/einstein_moving_bulk_action.py`
- <a id="research-archive-13"></a>Archive reference 13 · `research/papers/mathematics-of-hidden-information/code/results/einstein-moving-bulk-action.json`
- <a id="research-archive-14"></a>Archive reference 14 · `research/papers/mathematics-of-hidden-information/code/einstein_null_action_normalization.py`
- <a id="research-archive-15"></a>Archive reference 15 · `research/papers/mathematics-of-hidden-information/code/results/einstein-null-action-normalization.json`
- <a id="research-archive-16"></a>Archive reference 16 · `prime-spf-exploration/2026-11-22/mills-mask/golden_bridge_solver.py`
- <a id="research-archive-17"></a>Archive reference 17 · `research/papers/mathematics-of-hidden-information/code/einstein_golden_shape109.py`
- <a id="research-archive-18"></a>Archive reference 18 · `research/papers/mathematics-of-hidden-information/code/results/einstein-golden-shape109.json`
- <a id="research-archive-19"></a>Archive reference 19 · `research/papers/mathematics-of-hidden-information/code/einstein_golden_radius109.py`
- <a id="research-archive-20"></a>Archive reference 20 · `research/papers/mathematics-of-hidden-information/code/results/einstein-golden-radius109.json`
- <a id="research-archive-21"></a>Archive reference 21 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md#the-golden-clocks`
- <a id="research-archive-22"></a>Archive reference 22 · `obsidian/timestamps/2026/11/25/215731-how-base-109-predicts-what-an-observer-misses.md#one-cycle-different-dimensions`
- <a id="research-archive-23"></a>Archive reference 23 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109-math-edition.md#cyclic-codes-of-length-109`
- <a id="research-archive-24"></a>Archive reference 24 · `obsidian/timestamps/2026/11/25/215731-how-base-109-predicts-what-an-observer-misses.md#what-bob-sees-in-the-gravity-calculation`
- <a id="research-archive-25"></a>Archive reference 25 · `research/papers/mathematics-of-hidden-information/code/einstein_radius_dimensions109.py`
- <a id="research-archive-26"></a>Archive reference 26 · `research/papers/mathematics-of-hidden-information/code/results/einstein-radius-dimensions109.json`
- <a id="research-archive-27"></a>Archive reference 27 · `research/papers/mathematics-of-hidden-information/code/einstein_selected_radii109.py`
- <a id="research-archive-28"></a>Archive reference 28 · `research/papers/mathematics-of-hidden-information/code/results/einstein-selected-radii109.json`
- <a id="research-archive-29"></a>Archive reference 29 · `obsidian/timestamps/2026/11/26/231204-what-108-and-110-mirror-around-109.md`
- <a id="research-archive-30"></a>Archive reference 30 · `obsidian/timestamps/2026/11/26/104138-a-chebyshev-scrambler-on-the-109-level-system-it-scrambles-but-does-not-link-the-two-clocks.md`
