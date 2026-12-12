# The spin-six semishort spectrum and the first long-family window in rank-two ABJM

The isolated interacting factor of rank-two ABJM at \(k=1\) has three fixed-dimension semishort contributions to the spin-six singlet cut at \((\Delta,J)=(8,6)\). Their sum gives a signed continuous constituent-gap spectrum in the centered shear–force read. The calculation uses the same two compact preparations, three apertures, and force regulator as the spin-four cut. Radial evolution gives a complementary observation of the conformal dimensions. The window \(7<\Delta<8\) reduces to two long multiplet families, which separate under a superprimary projection. [Dimension-six predecessor](abjm-semishort-spin4.md) · Rest-window conventions ([archive reference 1](#research-archive-1))

## Transfer the three spin-six semishorts

Let \(P_L,P_R\) be highest-spin translations of the left and right spin-two stresses in the generalized-free stress multiplet. The spin-six conformal-primary seed is

$$
X_6=(P_L^2-\tfrac{12}{5}P_LP_R+P_R^2)(T\otimes T).
$$

For even relative derivative order \(N\), the highest-spin seed at \((6+N,4+N)\) uses \(c_k P_L^kP_R^{N-k}\), with \(c_0=1\) and

$$
\frac{c_{k+1}}{c_k}=-\frac{(N-k)(N+4-k)}{(k+1)(5+k)}.
$$

Each stress has collinear weight \((3+2)/2=5/2\), so the lowering of \(P^kT\) is proportional to \(k(k+4)P^{k-1}T\). The recurrence makes the diagonal lowering annihilate the seed. The other special conformal lowerings vanish on the highest chiral oscillator. At \(N=2\) five charge chains lower the seed to candidate superprimaries. Orthogonal projection onto the joint superconformal and \(SO(8)\) highest-weight kernel, reversal of the chains, and singlet conformal-primary projection give mutually orthogonal components. The coefficients below are squared norms divided by the full projected generalized-free norm. The same computation at \(N=0\) reproduces all five previously derived spin-four fractions. Exact projector and solver ([archive reference 2](#research-archive-2)) · Saved rational rows ([archive reference 3](#research-archive-3))

| Multiplet | Fraction of generalized-free spin-six norm | Rank-two weight per bottom OPE coefficient squared |
| --- | ---: | ---: |
| Long \((A,0)_{2,0}\) | \(10/143\) | |
| \((A,2)_3\) | \(72/143\) | \(735/13312\) |
| \((A,+)_4\) | \(70/187\) | \(18865/557056\) |
| \((A,2)_5\) | \(140/2717\) | \(40425/9961472\) |
| Long \((A,0)_{6,0}\) | \(3/4199\) | |

The five fractions sum to one. In the last column the denominator is the **full generalized-free projected Gram in free stress units**, including both Wick pairings. Each coefficient equals the fractional norm divided by the generalized-free bottom OPE coefficient squared and multiplied by \((C_i/C_f)^2=16/9\). In the single-Wick kernel convention of \(q_4\), double these three transfer coefficients. The two generalized-free long numbers give reference norm shares at the generalized-free dimensions. [Generalized-free scalar OPE weights](https://arxiv.org/html/1711.07343#S2) · [Single-Wick normalization of \(q_4\)](abjm-semishort-spin4.md#semishort-spin-four-transfer-lemma)

The physical semishort components have fixed dimensions and a unique superconformal three-point structure with the two external stress multiplets. Differentiating the generalized-free product at the exchanged vertex therefore supplies the common separated two-stress tensor kernel. The full spin-six stress record sees the one combination \(q_6\) formed by contracting the last column with the three bottom OPE weights. The base-109 row is \((107,86,52)\), with null direction \((86,-107,0)\), and the exact rational row was evaluated through \(109^4\). Extra reads of this common \((8,6)\) kernel have the same rank-one dependence on the three weights. [Semishort contents and three-point uniqueness](https://arxiv.org/html/1406.4814#S4.SS1)

At \(16/c_T=0.75\) the published generic bootstrap graph gives graph-read intervals \([12.04,13.50]\), \([22,23]\), and \([18,20.5]\) in that order. Taking these as outward intervals on the plotted numerical bounds gives \(q_6\in[1.48285,1.60748]\) in full generalized-free Gram units. The graph uses \(j_{\max}=20\) and \(\Lambda=19\). [Published OPE bounds, Figure 2](https://arxiv.org/pdf/1412.0334#page=36)

## Resolve the continuous spin-six gap

Fix the total rest energy \(E\), and use \(d=(E_2-E_1)/E\in(0,1)\), \(x=(1-d)/2\), \(y=(1+d)/2\), \(r=|\mathbf p_1|/E\), \(p=xy\), \(u=x^2+y^2\), and \(s=r^2\). Polarize the degree-six Lorentz harmonic

$$
H_{6,3}=t\left(t^2+\tfrac38(X^2+Y^2)\right)(X+iY)^3
$$

and contract its slots with the two stress polarization tensors and \(p_1^{\otimes2}-\frac{12}{5}p_1p_2+p_2^{\otimes2}\). Here the derivative momenta in the contraction are in units of \(E\). The azimuthal average against the ordered shear and force is \(iE^3 w(Er)r^2(x-y)Q/2560\), with the Fourier phase chosen as for spin four. The exact polynomial is

$$
\begin{aligned}
Q(p,u,s)={}&-33s^4+(-32u+376p)s^3+(72u^2-480pu-192p^2)s^2\\
           &+(-96pu^2+192p^2u+768p^3)s+128p^3u-448p^4 .
\end{aligned}
$$

The azimuthal amplitude is odd under constituent exchange. A first-leg filter \(g\) enters the half-domain through \(g(Ex,Er)-g(Ey,Er)\). With the common phase and normalization stripped, the unweighted shape is

$$
F_{6,E}(d)=d\int_0^x
\frac{r^3 Q(xy,x^2+y^2,r^2)\,w(Er)}{\sqrt{(x^2-r^2)(y^2-r^2)}}\,dr.
$$

With the force set to one the integral is \(F_6(d)\). Substituting \(x^2-r^2=d\sinh^2 z\) removes the square-root threshold. The resulting monomial integrals give

$$
\begin{aligned}
F_6(d)={}&\frac{d(121d^{10}-6815d^8-8892d^6+7812d^4+2001d^2+9)}{2048}\log d\\
         &+\frac{d(d^2-1)(14399d^8+426334d^6-87026d^4-177826d^2-2961)}{122880}.
\end{aligned}
$$

Its leading endpoint terms are \(-\frac{9}{2048}d\log(1/d)\) at zero and \(\frac{8}{15}(1-d)^6\) at one. The radial quadrature resolves crossings at \(d\simeq0.00422205,\ 0.20960004,\ 0.50054230\). The gap density is a signed amplitude. At real Euclidean delay its outer product gives a positive Gram. For \(n>-2\) the exact Mellin law is

$$
M_n^{(6)}=\int_0^1 d^n F_6(d)\,dd
 =\frac{96(4n-7)(n^4+20n^3+104n^2+76n-75)}
 {[(n+2)(n+4)(n+6)(n+8)(n+10)(n+12)]^2}.
$$

The weighted read \(M_{7/4}^{(6)}\) vanishes exactly. The denominator acquires the extra squared factor \(n+12\) relative to spin four. Its poles meet 109 first at \(n=97\). At \(97,99,101,103,105,107\) each moment has valuation \(-2\), with divided residues \((10,7,2,79,87,62)\) for \(109^2 M_n^{(6)}\). The rational solver replayed all six divided values through \(109^4\). On the real golden-delay schedule, three reads of \(\int F_6(d)\sinh(\tau d)\,dd/\tau\) at \(\tau=0.35\varphi^{-j}\) forecast the fourth to \(7.8\times10^{-15}\) absolute. Their quadratic fit in \(\tau^2\) recovers \(M_1,M_3/3!,M_5/5!\) to relative errors \(7.9\times10^{-9},4.5\times10^{-6},2.4\times10^{-3}\), respectively. Exact identities, lifted residues and held-out read ([archive reference 4](#research-archive-4))

An independent ordered-pair tensor replay at \(E=1,5,8,9.5\) agrees with the azimuthal polynomial to within \(8.5\times10^{-15}\) relative and with the integrated five-port amplitudes within \(2.8\times10^{-8}\) relative. The one-Wick \(|m|=3\) rest normalization at unit energy is \(1.0245428595\times10^{-10}\) in free stress units from the positive tensor convolution. Its energy factor is \(E^{13}\). Each differentiated vertex contributes \(E^2\), which cancels the extra \(E^2\) from the square root of the norm relative to spin four. This leaves the same overall \(E^9\) in the cut before force and external filters. Summing the two conjugate helicities and integrating the original middle-delay kernel gives \(q_6K_6\). At zero middle momentum, depth \(0.95\) and Euclidean delay \(0.15\), its compact-source cross entry lies in \([-1.253,-1.155]\times10^{-7}\) and its signed-pair entry in \([-9.247,-8.530]\times10^{-8}\) in the established port units. These intervals vary the graphical OPE input. The 80- and 112-node middle-energy grids differ by \(2.0\times10^{-7}\) in relative matrix norm. Tensor replay, spectral curves and normalized Gram ([archive reference 4](#research-archive-4))

## Extend the gap laws to spins eight and ten

The same highest-spin derivative recurrence gives \((1,-32/5,56/5,-32/5,1)\) for \(X_8\) and \((1,-12,45,-480/7,45,-12,1)\) for \(X_{10}\). Use the weight-three harmonic with leading monomial \(t^{J-3}(X+iY)^3\) and remove the common azimuthal factor \(iE^{J-3}w(Er)/8\) before folding and integrating. With this normalization the spin-six law above carries an additional multiplier of \(320\). For \(D_\ell(n)=\prod_{j=1}^{\ell}(n+2j)^2\) the two higher constant-force laws are

$$
\begin{aligned}
\widetilde M_n^{(8)}&=
\frac{3(n-1)^2(2n-11)(n^4+20n^3+74n^2-194n-210)}{14 D_7(n)},\\
\widetilde M_n^{(10)}&=
\frac{(n-3)^2(n-1)^2(4n-41)(n^4+20n^3+36n^2-536n-58)}{20 D_8(n)}.
\end{aligned}
$$

Both azimuthal polynomials remain exactly exchange odd. The pole sequences extend to \(n=-14\) and \(-16\), so the first nonintegral 109-adic orders are \(95\) and \(93\). The leading opposite-delay response in the constant-force limit starts at cubic order for spin eight and quintic order for spin ten, by the exact zeros at \(n=1\) and \(n=1,3\), respectively. For spin ten the quartic factor takes the value \(-18\cdot109\) at \(n=-14\). At order \(95\) it cancels exactly one of the two powers of 109 in the denominator. Thus \(v_{109}(\widetilde M_{95}^{(10)})=-1\) and \(109\widetilde M_{95}^{(10)}\equiv93\pmod{109}\). This exception distinguishes a numerator cancellation from a missing denominator pole. These exact shapes are per common maximal-spin kernel. The finite-rank aggregate transfer weights and fully regulated port Grams for spins eight and ten still require their own inputs and evaluation. Exact polarized contractions, moment laws and residues ([archive reference 4](#research-archive-4))

## Separate the first long families by radial evolution

Consider the \(SO(8)\)-singlet **conformal primaries** of spin six in the stress-multiplet OPE, in the isolated interacting factor. The window \(7<\Delta<8\) has the following two possible origins.

| Long superprimary | Spin-six conformal primary in the window |
| --- | --- |
| \(j=2,\ 3<\Delta_{\rm sp}<4\) | \((\Delta,J)=(\Delta_{\rm sp}+4,6)\) at the all-aligned eight-supercharge level |
| \(j=6,\ 7<\Delta_{\rm sp}<8\) | \((\Delta,J)=(\Delta_{\rm sp},6)\) at the bottom |

To see the restriction, even long bottom spins \(j\leq 0\) can gain at most four units of spin after quotienting by translations. For \(j=4\), two extra spin units would first require four aligned supercharges in \(\wedge^4\mathbf 8_v\), which contains no \(SO(8)\) singlet. The next integral level is at least three, giving dimension above eight by the long bound \(\Delta_{\rm sp}>5\). For \(j=2\), all eight aligned charges form the singlet \(\wedge^8\mathbf 8_v\), at level four. For \(j=6\) only the bottom can lie below eight, and \(j\geq8\) is above the window by unitarity. The fixed semishort singlets of spin six start at dimension eight. The protected multiplets in this OPE have lower singlet spins. The argument uses the primary projection since translation descendants can otherwise enter a spin-six angular channel. [Multiplet contents and character derivation](https://arxiv.org/html/1406.4814#S4.SS1)

The published spin-two long-gap plot at \(c_T=64/3\) gives the conservative graphical upper bound \(\Delta_{\rm sp}<3.5\) for the lowest spin-two long multiplet under that numerical bootstrap truncation. In the singlet superblock the coefficient of \(g_{\Delta_{\rm sp}+4,6}\) relative to the long bottom scalar-pair coefficient is

$$
A(\Delta_{\rm sp})=\frac{128}{77}\prod_{a=1}^4\frac{\Delta_{\rm sp}+2a}{\Delta_{\rm sp}+2a+1}.
$$

This is positive and increasing, with \(A(3)=1\) and \(A(3.5)=55936/54145\). The published bound therefore places a candidate in \(7<\Delta<7.5\) with a nonzero stress-multiplet **bottom-scalar** pair coefficient. Its scalar-pair coefficient is between \(1\) and about \(1.03308\) times the long bottom coefficient in the same conformal block convention. The weight in the centered shear–force ports requires a two-stress component calculation. [Spin-two long-gap bounds, Figure 3](https://arxiv.org/pdf/1406.4814#page=39) · [Singlet long superblock, Eq. C.33](https://arxiv.org/html/1406.4814#A3)

Let \(v\) be the port map after projection onto spin-six singlet conformal primaries. On the radial cylinder \(D\) is the dilation generator. Put \(B=\varphi^{-D}\), \(b_*=\varphi^{-8}\), and \(G_n=v^\dagger B^n v\). Apply the same polynomial subtraction on each side of the positive read:

$$
H_n=G_{n+2}-2b_*G_{n+1}+b_*^2G_n
   =v^\dagger B^n(B-b_*)^2v.
$$

If \(\mu\) is the positive matrix measure in \(b\) seen by the ports, \(H_n\) gives all moments of \((b-b_*)^2\mu\). Polynomials are dense on its compact support, so the full record determines this weighted measure. Division then recovers \(\mu\) off the atom \(b=b_*\). At that atom all three semishorts and any exactly coincident long contributions share the radial kernel. Resolving the two long origins inside the open window uses the orthogonal projector onto \(\bigcap_\alpha\ker S_\alpha\), with \(S_\alpha=Q_\alpha^\dagger\) on the cylinder. The spin-six bottom lies in this kernel. The spin-two top conformal primary lies in its orthogonal complement, since that state is generated by raising supercharges and conformal-primary subtraction. The projector preserves dimension, spin, and \(SO(8)\) representation, so the two projected radial records give the individual measures even at coincident dimensions.

A four-read test gives a finite lower bound. For a scalar port combination \(z\), let \(c=z^\dagger(H_1-b_*H_0)z\), and let \(b_{\max}=\varphi^{-7}\) from spin-six unitarity. The unfiltered port weight with \(7<\Delta<8\) is at least

$$
\frac{\max\{0,c-\eta(1+b_*)^3\}}{(b_{\max}-b_*)^3}
$$

if each of the four scalar Gram reads used to compute \(c\) has absolute error at most \(\eta\). Indeed, \(c\) is the integral of \((b-b_*)^3\). Above dimension eight that cubic is nonpositive. Below it the cubic is bounded by \((b_{\max}-b_*)^3\). A positive certificate detects long spectral weight in the selected ports. The squared subtraction suppresses near-coincident real dimensions quadratically, which determines the sensitivity cost of division near eight. [Positive support method used in the ABJM contour](abjm-finite-rank-golden-contour-inverse.md#certify-four-slot-closure-with-one-positive-read)

For integer test dimensions the two base-109 golden roots \(11,99\) have order 108. Dimension eight has \(b_*\) residues \(21,26\) and dimension seven has residues \(13,67\), so the unit-separated control is visible at the first digit. An integer dimension shifted by 108 aliases at the first digit. Its lifted difference has valuation one and the positive Gram filter has valuation two. The solver recovered a three-digit injected weight from a five-digit filtered record under both roots. The physical inverse for unknown real dimensions uses the real golden transform and positive measurements. Integer control replay ([archive reference 4](#research-archive-4))

The separated \((8,6),|m|=3\) rest cut, the next two constant-force shapes, the two-family long window, and its radial projector are fixed by these results. The spin-six semishort cut has since been evaluated through all six loaded orderings and all 13 helicities. Long dimensions and overlaps, higher-twist semishorts, normalized higher-spin Grams, and the matched detector remain inputs to the inclusive curvature calculation. [All six loaded orderings](abjm-loaded-four-point-cuts.md#carry-spin-six-through-all-six-loaded-orderings)

## Resolve the conserved two-stress structures across the long window

For a spin-six singlet conformal primary \(O_{\Delta,6}\), consider the parity-even separated three-point function \(\langle O_{\Delta,6}(\infty,w)T(x,z_1)T(0,z_2)\rangle\) in the Euclidean conformal frame. Write \(x=rn\), \(n^2=1\), and \(p=\Delta-6\). Factor out \(r^p\). The remaining polynomial has degrees \((2,2,6)\) in the null polarizations \((z_1,z_2,w)\), and uses the invariants \(A=z_1\cdot n,\ B=z_2\cdot n,\ C=w\cdot n,\ D=z_1\cdot z_2,\ F=z_1\cdot w,\ G=z_2\cdot w\). Bose symmetry pairs \(A\) with \(B\) and \(F\) with \(G\). The simultaneous reversal of \(n\) has even total degree in these monomials. Set \(n=(0,0,1)\) and use \(z(s)=(1-s^2,i(1+s^2),2s)\) to account for all three-dimensional Gram relations. The Bose-symmetric polynomial space has dimension nine.

External conservation applies the Thomas derivative \(D_z=(1/2+z\cdot\partial_z)\partial_z-\tfrac12z\,\partial_z^2\), before restricting to null polarizations, followed by the divergence at \(x\). On a monomial of degree \(k\) in \(n\), the \(x\)-derivative divides out \(r^{p-1}\) and acts as \((p-k)n_i+\partial_{n_i}\). Bose symmetry enforces conservation at the other stress insertion. In the nine independent columns the conservation operator has rank seven throughout \(1<p<2\). Exact elimination gives two independent null columns over \(\mathbb Q(p)\), and a seven-row minor proportional to

$$
(p-4)(p-2)(p+12)(p^2+9p+15)
$$

has no root inside the interval. Thus the parity-even long two-stress vertex has **two conformal tensor structures before imposing the superconformal component relations**. The generalized-free spin-six seed from the earlier shell gives \(C^2F^2G^2\). For that polynomial the divergence vanishes at \(p=2\) and is nonzero throughout \(1<p<2\). This is a direct obstruction to extending the spin-six semishort overlap to the long window by changing the dimension in the propagator alone. [Conformal polarization and conservation formalism](https://arxiv.org/abs/1107.3554) · Exact Ward calculation and basis ([archive reference 5](#research-archive-5))

At a supplied \(\Delta\), evaluate the two conserved structures at the separated polarization triples \((s_1,s_2,s_3)=(-2,0,1),(2,2,1)\). Their \(2\times2\) determinant is nonzero throughout \(7<\Delta<8\). The exact rational rank check isolates all real roots of the determinant numerator on the interval. Each complex null-polarization evaluation represents a specified linear combination of real tensor components. The two resulting numbers determine the two coefficients by matrix inversion. At the rational test point \(\Delta=29/4\), the base-109 solver recovers injected coefficients \((17,-9)\) through \(109^4\). The test establishes the separated polarization inverse. It has no input from the interacting radial spectrum or the regulated shear–force port amplitudes. Two-read matrix and exact replay ([archive reference 5](#research-archive-5))

The available rank-two numerical bootstrap spin-two gap bounds the bottom-scalar candidate discussed above. The newer precision extremal analysis publishes rank-two **spin-zero** long estimates. The earlier spin-two and spin-four extremal plots stop near \(16/c_T=0.71\), while the isolated rank-two factor is at \(0.75\). The archived loaded energy records evolve with flat-space energy. The radial theorem needs matrix elements of the dilation generator \(D\) on spin-six primary-projected states. The remaining physical data are the long dimensions and amplitudes from those radial records, or equivalent complete bootstrap data with the appropriate superconformal component transfer. [Precision bootstrap, Appendix A.2](https://arxiv.org/html/2412.14094#A2.SS2) · [Earlier spin-two and spin-four extremal spectrum](https://arxiv.org/html/1711.07343#S5)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/abjm-pair-spectroscopy109.md#calculate-the-rest-window-subtractions-on-the-original-ports`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/abjm_leading_twist_stress_tower.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/abjm-leading-twist-stress-tower.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/abjm-spin6-rest-spectrum.json`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/results/abjm-long-spin-six-ward.json`
