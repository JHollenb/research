# The icosahedral quotient of the 109 map

The split clock of length 108 and the norm-one clock of length 110 meet in an exact binary icosahedral group. Its projective action explains all 110 slope addresses on \(\mathbb P^1(\mathbb F_{109})\). The two golden branches have a common tetrahedral subgroup and one common cube. Joining both branches generates the ambient group, including the order-109 shear. Exact executable ([archive reference 1](#research-archive-1)) · All orbit and face records ([archive reference 2](#research-archive-2)) · Shared cube ([archive reference 3](#research-archive-3))

## The whole projective quotient

Write \(\varphi^2=\varphi+1\) and use real unit quaternions
\[
s=i,\qquad t=\tfrac12(1-\varphi i+\varphi^{-1}j).
\]
The norm identity \(\varphi^2+\varphi^{-2}=3\) gives \(\lVert t\rVert=1\). The scalar parts of \(s,t,st\) are \(0,\tfrac12,\tfrac{\varphi}{2}\). Hence \(s^2=t^3=(st)^5=-1\). These generate the binary icosahedral group \(2I\), whose central quotient is the spherical triangle group \((2,3,5)=A_5\). Exact closure gives 120 unit quaternions in \(\mathbb Q(\varphi)\) coordinates. This is the classical spherical triangle presentation with an explicit golden realization. [Binary group and the Poincaré space](https://arxiv.org/abs/gr-qc/0410094)

Reduce \(i\) to the Fourier matrix \(J=\left(\begin{smallmatrix}0&-1\\1&0\end{smallmatrix}\right)\) and \(j\) to \(\operatorname{diag}(33,-33)\). The two matrices anticommute and square to \(-I\). In the branch \(\varphi=11\) this gives
\[
S=\begin{pmatrix}0&-1\\1&0\end{pmatrix},
\qquad T=\begin{pmatrix}2&60\\49&108\end{pmatrix}.
\]
The traces of \(S,T,ST\) are \(0,1,11\) and their discriminants are \(105,106,8\). The first two are squares and the last is a nonsquare. The order-four and order-six rotations therefore sit in split tori of length 108. Their product has order ten in a norm-one torus of length 110. In the other golden branch the third discriminant is 96, also a nonsquare. Both reductions preserve the 120 distinct elements.

A cyclic stabilizer over an algebraic closure fixes two eigenlines. There are 15 order-two subgroups, 10 order-three subgroups and 6 order-five subgroups in \(A_5\). A point stabilizer here is cyclic, since the point stabilizer in the ambient projective group is affine and its unipotent kernel has characteristic 109. No distinct axes can share a point. This gives the complete exceptional orbit structure.

| Projective stabilizer | Icosahedral position | Orbit size | First field containing it | Normalized quotient value |
| ---: | --- | ---: | --- | --- |
| 2 | Edge midpoints | 30 | \(\mathbb F_{109}\) | \(\infty\) |
| 3 | Face centers | 20 | \(\mathbb F_{109}\) | 0 |
| 5 | Vertices | 12 | \(\mathbb F_{109^2}\) | 1 |
| 1 | Generic orbit | 60 | One orbit on \(\mathbb F_{109}\) | 96 |

The table uses the icosahedral convention. Dually, the 20 points are the vertices of a dodecahedron and the 12 are its faces. All 110 rational slope addresses are accounted for by \(20+30+60\). For every prime \(p\equiv49\pmod{60}\), the orders 2 and 3 are split and 5 is nonsplit, so the same construction gives \((p-49)/60\) generic rational orbits. **109 is the first prime in this class, and it has exactly one generic rational orbit.** Over \(\mathbb F_{109^2}\), the orbit of 12 joins the two rational exceptional orbits and there are 197 generic orbits.

Let \(V,F,E\) be the monic homogeneous orbit forms of degrees 12, 20 and 30 in the projective slope charts. The exact coefficients in the report satisfy
\[
 E^2=\alpha F^3+\beta V^5,\qquad
 (\alpha,\beta)=(25,84)\text{ or }(84,25)\pmod{109}.
\]
The divisors of the forms are invariant under \(2I\). The scalar factors induced by this action define characters and are trivial because \(2I\) is perfect. The disjoint orbit divisors make \(\alpha F^3/E^2\) an invariant rational map of degree 60, which is therefore the whole \(A_5\) quotient. It sends all the rational addresses to the three values in the table and sends the quadratic orbit to 1. On both branches \(\beta=-\alpha\) and \(\alpha\) is a square, so this is the \(E_8\) equation after rescaling over \(\mathbb F_{109}\) itself. The classical complex quotient has the same \((2,3,5)\) structure. [Klein's quotient and the \(E_8\) connection](https://math.ucr.edu/home/baez/icosahedron.pdf)

There is also an exact statement at **every base-109 precision**. Lift both golden roots and the square root of \(-1\) by Hensel. At a rational fixed point of order 2 or 3, the derivative of the stabilizer generator on the slope coordinate is a primitive root of that order modulo 109. Its difference from 1 is a unit, so each fixed point has one unique fixed lift. A lift of a free point stays free. Consequently \(\mathbb P^1(\mathbb Z/109^e\mathbb Z)\) retains one orbit of 20 and one of 30, with \((110\cdot109^{e-1}-50)/60\) free orbits. At two digits the exact replay gives 199 free orbits. This is a lift in precision, while the quadratic field adds the twelve new eigenlines.

## The cube and the homology sphere

Use the 60 group elements of \(A_5\) as directed edges. Right multiplication by \(S\) reverses a directed edge, \(T\) rotates the three edges at a vertex, and \(ST\) traces a pentagon. The resulting incidences have 20 vertices, 30 edges and 12 pentagons. Each vertex link is a cycle and every edge occurs with opposite orientations in its two faces. Connectivity follows from generation by \(S,T\), and the Euler characteristic is two. Thus the arithmetic incidence structure gives the dodecahedral \(S^2\).

The five Klein four subgroups of \(A_5\) have tetrahedral normalizers \(A_4\). The four order-three axes of each \(A_4\) give eight dodecahedral vertices. They form two opposite tetrahedra and their union is an inscribed cube. Each vertex belongs to two cubes and two different cubes meet in one antipodal pair. In this chart the common cube has addresses
\[
\{5,22,37,53,56,72,87,104\}.
\]
The classical dodecahedral rotation group permutes its five inscribed cubes in precisely this way. [Icosahedral action on the compound of five cubes](https://link.springer.com/article/10.1007/s40590-024-00600-z)

There is a different cube construction inside the solid dodecahedron. Put one cube at every original vertex, using the adjacent edge centers, face centers and the cell center. Glue the opposite pentagons with the shortest \(36^\circ\) twist. The exact incidence quotient has 22 vertices, 62 edges, 60 squares and 20 cubes. After contracting a spanning tree, the integral face-boundary presentation of \(H_1\) is a six-by-six matrix of determinant \(\pm1\) in both golden branches. This recovers \(H_1=0\) directly from the face label arithmetic. The antipodal and \(108^\circ\) gluing controls give \(|H_1|=2\) and 125, respectively. Cubical gluing records ([archive reference 2](#research-archive-2)) · [Natural cubulation and opposite-face twist](https://arxiv.org/html/1702.08080#S3.SS2)

The real quaternion lift identifies the \(36^\circ\) gluing with \(S^3/2I\). Its fundamental group has order 120. In the abelianization, \(2s=3t=5(s+t)\) and \(4s=6t=0\). The first two independent equations have determinant of magnitude 19, and the torsion equations have orders prime to 19, so the abelianization is trivial. Orientability and Poincaré duality give the integral homology of \(S^3\). Removing a small ball from the interior of a cubic cell yields a homology cube. Mayer–Vietoris gives the homology of a ball, and van Kampen leaves the same fundamental group \(2I\). The ordinary homology record has no first homology while the noncommuting loop data survive.

## How the two branches change the quantum map

Conjugation by the real quarter-turn \((1-j)/\sqrt2\) gives exactly the coordinate Galois conjugate of the quaternion group. The two groups share the binary tetrahedral subgroup of order 24. Modulo 109 the conjugator on slope labels is \(\operatorname{diag}(1,33)\) in \(\mathrm{PGL}_2\). The projective groups have exactly eight dodecahedral vertex labels in common and those are the vertices of their shared cube.

Joining the two reductions produces an actual order-109 element. For the two order-six generators \(T_{11},T_{99}\), the word
\[
S^3\,T_{11}^2\,T_{99}\,T_{11}\,T_{99}\,T_{11}
=\begin{pmatrix}2&67\\13&0\end{pmatrix}
\]
is nonidentity with trace 2. It fixes slope 42. Conjugation by an element of the first branch moves the fixed line to slope 96. In the basis of these two fixed lines, powers of the two unipotents supply all upper and lower transvections, which generate \(\mathrm{SL}_2(\mathbb F_{109})\). Thus each branch is a small spherical symmetry and the two together recover the whole ambient group. An ordinary uniform slope read invariant under both branches depends only on the total over the 110 directions. One branch allows three independent orbit sums.

For the actual 109-level Weil gate representation, the character for \(g\ne I\) inside either binary subgroup is the quadratic character of \(\operatorname{tr}(g)-2\). Every such matrix has \(g-I\) invertible. Exact inner products with the nine binary icosahedral characters give the following restriction. Primes label the Galois-related representations and parity is the action of the central \(-I\).

| Weil sector | Dimension | Binary icosahedral summands by dimension and multiplicity |
| --- | ---: | --- |
| Even | 55 | \(1+3\cdot3+3\cdot3'+4\cdot4_{\rm even}+4\cdot5\) |
| Odd | 54 | \(2\cdot2+2\cdot2'+4\cdot4_{\rm odd}+5\cdot6\) |

There is one invariant quantum line in each branch. Averaging the 120 native gates gives the orthogonal projector onto that line. The common tetrahedral subgroup has a five-dimensional fixed space. Inside it the two branch lines are **exactly orthogonal**. For subgroup averages \(P_{11},P_{99}\), their trace overlap is the mean Weil character on the set \(2I_{11}\,2I_{99}\). Each of its 600 matrices occurs 24 times among the \(120^2\) products. The character counts are one \(109\), 245 values \(+1\), and 354 values \(-1\), so \(\operatorname{Tr}(P_{11}P_{99})=(109+245-354)/600=0\). The native gate replay independently recovers both rank-one projectors and agrees with the exact character on all 120 elements of each branch. A state on one invariant line passes that branch's group-average projector with probability one and the other's with probability zero. [Weil character formula, equation 1.2](https://web.ma.utexas.edu/users/hadani/selfReducibility.pdf) · Exact overlap and native gate replay ([archive reference 2](#research-archive-2))

The same character decomposition gives 51 even and 49 odd operators commuting with one full binary subgroup, for a 100-dimensional commutant. The individual clock counts follow different symmetries. The 109 chirp has one singlet and 54 doublets, so its commutant dimension is \(1+54\cdot4=217\). In the conjugation action, each nonzero phase difference has multiplicity 108 because \((y-x)(y+x)=2k\) has 108 solutions for \(k\ne0\). The zero difference has \(2\cdot109-1=217\) solutions. The corresponding split and norm-one clock counts are 111 and 109 from their native spectral multiplicities. This recovers the original three gate counts and adds the joint group computation. Existing 109-level gate convention and clock spectra ([archive reference 4](#research-archive-4))

For an ordinary spatial rotation acting on the full spin-\(\ell\) multiplet, averaging over \(A_5\) has an all-spin selection rule. The spin-\(\ell\) representation is \(\operatorname{Sym}^{2\ell}\) of the quaternion double cover. Invariant forms of degrees 12, 20, and 30 with the degree-60 Klein relation give the Hilbert series
\[
\sum_{\ell\ge0}\dim(\mathcal H_\ell^{A_5})\,t^\ell
=\frac{1+t^{15}}{(1-t^6)(1-t^{10})}.
\]
The first positive spins surviving the full rotation average are 6, 10 and 12. Spin 8 contributes zero. This follows for all spins from the invariant ring. An independent exact character recurrence checks all spins through 30. The native test below uses the Euclidean angular multiplets of the crossed Ward cut. The flat Lorentzian rest panels use a fixed weight-three projection and supply a different readout. [Invariant ring](https://math.ucr.edu/home/baez/icosahedron.pdf) · [ABJM rest spin panels](../mathematics-of-hidden-information/abjm-spin6-and-long-spectrum.md#extend-the-gap-laws-to-spins-eight-and-ten)

## Test the action on the JT and ABJM receivers

The real and residue actions diverge on a specific word. Write \(T^\sigma\) for golden conjugation and \(W=S^3T^2T^\sigma TT^\sigma T\). Its real spinor trace is \((\varphi-3)/4\), which lies outside the ring of integers \(\mathbb Z[\varphi]\). A finite-order spinor has algebraic-integer trace, so the real rotation has infinite order. Reducing the very same word on the 11 branch gives the nonidentity matrix with trace 2 displayed above, of order 109. The joined real rotation groups generate a dense subgroup of \(SO(3)\). The closure contains the circle about the axis of \(W\), and an icosahedral rotation moves that axis to an independent one. The two circle generators and their Lie bracket span \(\mathfrak{so}(3)\). A vector invariant under both real groups is therefore a rotational scalar. [Original quaternion word and finite action](#how-the-two-branches-change-the-quantum-map)

### ABJM radial evolution and the fixed read

Use the original compact pulse and signed pair, both boundary settings, operator dimensions 2 and 3, and the fixed-ket prescription at gap 0.85. In the separated crossed Ward family the radial Gram is \(k_{n\ell}I\) on every spin block, and radial time evolution is scalar at fixed descendant level. Both commute with the icosahedral projectors. If \(a_{n\ell},b_{n\ell}\) are the native early and late Ward coefficients, a branch-filtered signed read is

\[
-2\operatorname{Im}\sum_{n,\ell}\frac{b_{n\ell}^\dagger P_\ell a_{n\ell}}{k_{n\ell}}.
\]

Sampling the native Ward wavefunction at rotated angular arguments agrees with rotation of the harmonic coefficients to within \(5.2\times10^{-14}\) of the reported late-state norm. The original eight unprojected level-10 reads reproduce the saved archive through the same level within \(3.0\times10^{-15}\) relative. On those eight rows, each branch's projector leaves **0.87–10.69%** of the signed fixed-port result. The time axis is fixed by a subgroup of order two, and fixing the directed spatial port pointwise leaves the identity. Source orders 8 and 12 change the unprojected reads by at most \(1.3\times10^{-4}\) relative. The two projected columns agree at \(45^\circ\) because exchanging the two spatial axes swaps the groups and fixes the shear and diagonal endpoints. Moving the port to \(15^\circ\) breaks this equivalence. In the dimension-two compact-pulse row, the level-six, spin-six term is \(+6.60\times10^{-17}\) on branch 11 and \(-1.75\times10^{-16}\) on branch 99. These are small terms of a finite Ward calculation. Native Ward operator ([archive reference 5](#research-archive-5)) · Archive ([archive reference 6](#research-archive-6)) · Fleet replay ([archive reference 7](#research-archive-7))

The two real projectors can be compared exactly. For a unit quaternion with scalar part \(a\), the spin-\(\ell\) character is \(U_{2\ell}(a)\), where \(U_j\) is the Chebyshev polynomial of the second kind. Average this character over all products of the two binary subgroups, retaining \(a\) in \(\mathbb Q(\sqrt5)\). The two rank-one real projectors have squared overlaps \(25/256\) at spin 6 and \(961/4096\) at spin 10. The corresponding Weil lines are orthogonal. No isometry can carry both Weil fixed lines to the two real fixed lines of either single multiplet. At spin 8 the shared tetrahedral projector has rank one and both full branch projectors vanish. This gives a complementary spin-eight read by selecting the shared subgroup after resolving spin. The reported native replay covers the regulated single Ward family. The complementary interacting response and dressed physical detector remain separate inputs to the compact curvature calculation. Exact character replay ([archive reference 8](#research-archive-8)) · [Compact finite-rank input ledger](../mathematics-of-hidden-information/occupied-jt-and-pole-matched-abjm.md#abjm-detector-residual-with-static-pole-and-sideband-data)

### JT opening and degree-resolved observations

The geometric action in standard JT has no faithful icosahedral subgroup. A finite subgroup of \(PSL_2(\mathbb R)\) lifts to a finite group in \(SL_2(\mathbb R)\). Averaging a positive quadratic form conjugates the lift into \(SO(2)\), where every finite subgroup is cyclic. We also tested the specific non-geometric transfer suggested by the clock, with the 109 Weil matrices acting on the first 109 even primary degrees \(d=2k\) at fixed joint energy. The vacuum transforms trivially. This identification commutes with free joint-energy evolution on the declared pair block. The vacuum-to-pair opening column is the symmetrized product of the left and right support creations, evaluated by the native Wilson recurrence at heat 0.45 and energy ceiling 35. The invariant projectors retain **4.26–4.29%** and **0.62–0.66%** of its squared norm on branches 11 and 99, respectively, across 40 and 64 energy nodes and three packet clocks. The Fourier generator changes the column by about **1.415 times its norm**. Thus the fixed source already breaks the candidate action in this opening block. Native first-pair calculation ([archive reference 9](#research-archive-9)) · Opening operator ([archive reference 10](#research-archive-10)) · [JT boundary algebra](https://arxiv.org/html/2611.15452v1#S2)

At fixed energy the degree-six three-support doublet has a one-dimensional complex commutant under the three separate right-insertion population reads into degrees 6, 7 and 9. The exact Gram matrices leave only scalar actions, so a unitary representation of the perfect binary icosahedral group that fixes all three reads acts trivially on this doublet. This is a constraint from the resolved support insertion. The coarse Bob Choi read and the continuum entanglement bound with the loaded receiver have their own operator and error ledger. Exact receiver matrices ([archive reference 11](#research-archive-11)) · [Continuum entanglement error budget](../mathematics-of-hidden-information/occupied-jt-and-pole-matched-abjm.md)

### Allow the ports to move

**JT.** The three native population effects span \(\operatorname{span}_{\mathbb R}(I,X,Z)\) exactly on the degree-six doublet. Any unitary that maps the entire effect span to itself preserves its Hilbert–Schmidt orthogonal line \(\mathbb R Y\). Its action on the traceless Hermitian matrices is a rotation preserving this unoriented line. The stabilizer is \(O(2)\) embedded in \(SO(3)\), with connected rotation subgroup and quotient of order two. Every homomorphism from the perfect group \(2I\) to this stabilizer is trivial, since its image first lies in the rotation subgroup and is then abelian. This extends the fixed-effect obstruction to arbitrary mixing of the three reads while the incoming doublet is preserved. Including the missing \(Y\) read removes this span obstruction and gives full tomography of the doublet. The native fixed Wilson opening already breaks the specified Weil action on the separate first-pair block. Exact effect-span replay ([archive reference 12](#research-archive-12))

**ABJM with the original flat clock.** Both real branches act on the Euclidean Ward directions in \((t_E,x,y)\). A direct Lorentzian relabeling would have to preserve the light cone. With flat signature \((-++)\), the same generators send the future null direction \((1,1,0)\) to spacelike vectors with squared norms \((5+\sqrt5)/4\) and \((5-\sqrt5)/4\). Wick conjugation gives complex coordinate matrices. A real Lorentz action of a finite subgroup fixes a future timelike direction by averaging, so its proper rotation image is cyclic in \(2+1\) dimensions. This explicit failure to preserve a null direction rules out the tested branch matrices as symmetries of the actual fixed-flat-time evolution and causal ports. Exact quaternion and null-direction replay ([archive reference 12](#research-archive-12))

**ABJM on the conformal cylinder.** There is an exact physical action of either individual real branch on the interacting theory if the clock is cylinder time and the source and port are transported on \(S^2\). Spatial rotations of the sphere commute with the cylinder Hamiltonian, the dilatation generator in radial quantization. For a covariantly defined smeared coupling, rotating its test function and its polarization conjugates the interaction operator by the same rotation. This equality persists through the time-ordered product and gives covariance for the family of co-rotated instruments. Bosonic stress ports see the projective \(A_5\) action. A generic directed port has an orbit of 60 settings for either branch. This specifies a covariant detector family on the cylinder. The existing compact experiment uses a fixed detector on the flat time slice, and its dressed finite-rank operator would need an independent map into that family. [ABJM superconformal symmetry](https://arxiv.org/abs/0806.1218) · [Cylinder Hamiltonian and angular rotations](https://arxiv.org/abs/1602.07982) · Exact port orbit ([archive reference 12](#research-archive-12))

The two cylinder actions carry the same mixed word \(W\) as the arithmetic construction. The primitive trace polynomial is \(16z^2+20z+5\). The real word has infinite order while its residue has order 109, so the joined arithmetic action cannot factor through these two physical rotation actions on the sphere. Exact word replay ([archive reference 12](#research-archive-12))

## The Iwasawa lift of the dimension ladder

Put \(p=109\) and \(R_e=\mathbb Z/p^e\). The dimension ladder's three clocks are subgroup towers inside one local matrix group. The split torus is \(R_e^\times\) embedded as \(\operatorname{diag}(u,u^{-1})\), the upper unipotent group is \((R_e,+)\), and the nonsplit torus consists of the norm-one units in the unramified quadratic ring over \(R_e\). Their orders are \(108p^{e-1}\), \(p^e\), and \(110p^{e-1}\), respectively. The original commutative algebra \(A_e=\mathbb F_p[R_e^\times]\) embeds by the split torus. The length-109 jet is the first additive-clock algebra and is also the principal-unit algebra on each branch of \(A_2\). The norm-one torus has its own principal-unit direction. The four scalar lines of the original definition see the two quaternion branches through their golden sign. Flipping \(\sqrt{-3}\) leaves this action unchanged. The extra choice of square root of \(-1\) is already available in the eight-line block, and its sign change conjugates the matrix action by \(S\). This realizes a local matrix extension of the definition. Its three congruence directions are matrix directions in \(\mathfrak{sl}_2\), whereas the three directions in R7 come from the abelian global unit quotient. Formal definition, data (ii)–(iv) and relations R6–R7 ([archive reference 13](#research-archive-13)) · [Completed group algebras](https://www.numdam.org/articles/10.1007/BF02684303/)

The two binary icosahedral groups generate \(SL_2(R_e)\) at **every** level. For the mixed word \(W\) above on the branch reducing \(\varphi\) to 11, set
\[
N=\overline W-I=\begin{pmatrix}1&67\\13&-1\end{pmatrix},\qquad N^2=0\pmod p.
\]
Cayley–Hamilton gives \((W-I)^2=(\operatorname{tr}W-2)W\), a multiple of \(p\). The binomial expansion therefore gives \(W^p=I+pN\bmod p^2\). Repeated powering gives \(W^{p^r}=I+p^rN\bmod p^{r+1}\) for \(r\ge1\), so \(W\) has order \(p^e\) at precision \(e\). Three conjugates of \(N\) by the first branch give rows \((1,42,96),(1,67,13),(13,52,24)\) in \((h,E,F)\) coordinates, with determinant 11 modulo \(p\). The congruence kernel from level \(e+1\) to level \(e\) is the additive \(\mathfrak{sl}_2(\mathbb F_p)\). Those three conjugates of \(W^{p^e}\) span it. The residue generation proved above starts the induction. The closure at infinite precision is \(SL_2(\mathbb Z_p)\), with completed group algebra \(\mathbb Z_p[[SL_2(\mathbb Z_p)]]\). The same binomial argument applies to every lift of \(\overline W\), so the reduction \(SL_2(R_2)\to SL_2(\mathbb F_p)\) has no group section. Each finite branch lifts with its original orders. A mixed word can acquire a new digit of order at each step. Exact lift through six digits ([archive reference 14](#research-archive-14))

The observer sits on the projective permutation module \(M_e=\mathbb F_p[\mathbb P^1(R_e)]\). Pushforward sums weights over lifts with the same lower digits. The actions commute with that fold, as in R2. Over each residue orbit, the module of invariant weights is identified with the invariant weights on one fiber under its stabilizer. In the affine ratio chart about a lifted fixed eigenline, an order-\(m\) stabilizer multiplies the fiber coordinate by a primitive \(m\)-th root. If the fiber has length \(p^{e-1}\), its additive group ring is \(\mathbb F_p[t]/(t^{p^{e-1}})\). The action on \(t^j/t^{j+1}\) is the \(j\)-th power of the multiplier as in R10. Hence the depth stays visible under averaging exactly when \(m\mid j\). The branch average has denominator 60, a unit in \(\mathbb F_p\), so these invariant graded dimensions add exactly.

| Residue orbit | Stabilizer order \(m\) | New branch-invariant directions from one digit to two |
| --- | ---: | ---: |
| Dodecahedral vertices, 20 | 3 | 36 |
| Edges, 30 | 2 | 54 |
| Free orbit, 60 | 1 | 108 |

The rank increment from level \(e\) to \(e+1\) is \(198p^{e-1}\). The total branch-invariant rank grows from 3 to 201 at level two. Each vertex of the shared cube has a common order-three stabilizer, which fixes a unique lift of that vertex at each depth. The two 20-orbits therefore continue to share exactly eight slopes. Under both branches together, transitivity of \(SL_2(R_e)\) on the projective line leaves a one-dimensional invariant subspace at every precision. Exact orbit and fold check ([archive reference 15](#research-archive-15))

The JT phase-address repair uses the one-coordinate additive fold and a companion read. Equivariance of its physical opening is a separate requirement, tested above on the first pair. The ABJM Euclidean calculation uses the real rotation representation and its real projector overlaps. The \(36,54,108\) rank split concerns projective digit records on one arithmetic branch. It supplies concrete algebraic observables for identifying what a precision fold erased.

### The seven-setting JT read and its minimal extension

Bob's aperture-power tags \((0,1,7)\) give the seven Fourier modes \(0,\pm1,\pm6,\pm7\). Suppose a proposed symmetry extension identifies their phase clock with the same order-109 shear \(U\) in the joined gate group. Conjugation by \(\operatorname{diag}(a,a^{-1})\) sends \(U\) to \(U^{a^2}\). The spectrum of \(U\) on any invariant complex space therefore contains every square multiple of each mode it already contains. The modes \(\pm1,\pm7\) are quadratic residues and \(\pm6\) are nonresidues. Together with the zero mode these force all \(1+54+54=109\) eigenvalues of \(U\). In particular, the seven-dimensional power read cannot itself carry this action.

The lower bound of 109 is attained in the mean-zero subspace of the permutation representation on the 110 slopes. The shear translates the 109 finite slopes and fixes infinity. Represent a nonzero Fourier mode by its values on the finite slopes and zero at infinity. Represent the zero mode by the constant one on finite slopes and \(-109\) at infinity. This realizes the full joined action on a minimal extension of the read. For this chosen embedding, taking all translates under even one of the two \(A_5\) branches spans all 109 dimensions. The exact rank check reduces the Fourier root to \(1024\) modulo 1091, where it has order 109. Rank 109 in both reductions gives a nonzero minor in characteristic zero. This extension is a symmetry statement about the aperture coordinates. The physical seven-setting covariance inverse and the continuum entanglement bound retain their existing scopes. Original aperture tags and solver ([archive reference 16](#research-archive-16)) · [Continuum entanglement error budget](../mathematics-of-hidden-information/occupied-jt-and-pole-matched-abjm.md)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `prime-spf-exploration/2026-11-26/icosahedral-109/icosahedral_map.py`
- <a id="research-archive-2"></a>Archive reference 2 · `prime-spf-exploration/2026-11-26/icosahedral-109/map.json`
- <a id="research-archive-3"></a>Archive reference 3 · `prime-spf-exploration/2026-11-26/icosahedral-109/shared-cube.png`
- <a id="research-archive-4"></a>Archive reference 4 · `prime-spf-exploration/2026-11-26/weil-three-tori/WEIL-THREE-TORI-FINDINGS.md`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/abjm_radar_radial_ward.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/results/abjm-radar-radial-ward/job-d2d5ec69d22c/report.json`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/results/poincare-native-symmetry/job-d85f7e8a1088/report.json`
- <a id="research-archive-8"></a>Archive reference 8 · `research/papers/mathematics-of-hidden-information/code/poincare_native_symmetry.py`
- <a id="research-archive-9"></a>Archive reference 9 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_pair_primary_spectrum.py`
- <a id="research-archive-10"></a>Archive reference 10 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_fused_support.py`
- <a id="research-archive-11"></a>Archive reference 11 · `research/papers/mathematics-of-hidden-information/code/results/jt-109-dimensional-clock-audit.json`
- <a id="research-archive-12"></a>Archive reference 12 · `research/papers/mathematics-of-hidden-information/code/results/poincare-physical-ports.json`
- <a id="research-archive-13"></a>Archive reference 13 · `obsidian/timestamps/2026/11/25/155314-the-iwasawa-structure-a-formal-definition-and-what-it-gives-for-free.md`
- <a id="research-archive-14"></a>Archive reference 14 · `prime-spf-exploration/2026-11-26/icosahedral-109/iwasawa-tower.json`
- <a id="research-archive-15"></a>Archive reference 15 · `prime-spf-exploration/2026-11-26/icosahedral-109/iwasawa_tower.py`
- <a id="research-archive-16"></a>Archive reference 16 · `prime-spf-exploration/2027-03-18/btz-finite-energy-receipt/jt_golden_aperture.py`
