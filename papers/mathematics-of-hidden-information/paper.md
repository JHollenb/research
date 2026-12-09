---
title: "A Mathematics of Hidden Information"
type: research-paper
status: draft
date: 2026-11-24
updated: 2026-12-08
author: Jacob Hollenbeck
tags: [category-theory, observability, hidden-information, filtrations, exact-sequences, optimal-recovery]
---

# A Mathematics of Hidden Information

**Observer Diagrams, Optimal Recovery, and Controlled Benchmarks**

Jacob Hollenbeck

## Abstract

An observer diagram specifies a state carrier, how states are written, the record an observer emits, and the consumer used to test what survives. For linear maps $q$ and $c$ in an abelian category the distinctions missed by $q$ and recovered by $c$ form $\ker q/(\ker q\cap\ker c)$. We use classical exact-sequence tools to track this object under composition, refinement and extensions of systems. In finite dimensions the same design question has a metric form. For convex symmetric signal and error classes we state the exact minimax recovery radius and an attaining linear estimator, following the classical finite-dimensional optimal-recovery argument. The resulting methodology specifies a record, a target fixed before measurement, and an intervention or held-out comparison before measuring recovery. We test it on finite algebraic examples, compositional masking, a rank-oracle versus coefficient-access comparison, and one sealed native model intervention experiment.

## 1. Observation, recovery, and evidence

A record partitions the states that can produce it. A second record or a fixed consumer resolves a distinction if it separates a pair in an observation fiber. A recovery claim specifies the carrier, the admissible states, the primary record, the additional read, and the target. In experiments the consumer acts on the retained physical or computational state. Reconstructing a label in an external decoder can measure available information while leaving open whether the native consumer uses it.

Sections 2–5 give the exact algebraic bookkeeping for linear observers. Kernels, images, the snake lemma, extension classes and the subspace classification are classical. Section 7 identifies the filtration with established Kalman observability. Section 8 gives a finite minimax form for bounded error, followed by benchmark designs that test the observer and the consumer on the same states. The contribution is the common formulation and its explicit use in these comparisons.

The domain examples use different mathematical hypotheses. The [standalone physics papers](../finite-region-quantum-observables/README.md) give the Hamiltonian, channel, and EFT results. The [ABJM supplement](abjm-recovery-proofs.md) gives the contour and spectral proofs. The [modular observer geometry](gaussian-and-golden-observer-geometry109.md) treats the arithmetic and wave constructions.

## 2. Observer diagrams form a natural category

Let $\mathcal A$ be an abelian category and let $\Gamma$ be a group. Write
$B\Gamma$ for the one-object category with endomorphism group $\Gamma$.

### Definition 2.1 (observation shape)

An **observation shape** is a finite category $J$ with a distinguished state
vertex $x$ and labelled vertices or arrows for writers, observers and
consumers. Labels record semantics but do not alter the categorical
construction. A diagram of shape $J$ with $\Gamma$-action is a functor

$$
D:J\times B\Gamma\longrightarrow\mathcal A.
$$

The value $D(x)$ is the carrier. Naturality in $B\Gamma$ says that every arrow
of the diagram is equivariant. Lift maps, quotient maps, boundaries and
readouts are simply additional arrows of $J$.

### Definition 2.2 (observer-diagram category)

For fixed $J$, define

$$
\operatorname{Obs}_{J,\Gamma}(\mathcal A)
=\operatorname{Fun}(J\times B\Gamma,\mathcal A).
$$

Morphisms are natural transformations. If $u:J\to J'$ preserves the marked
state and labels, precomposition gives a reindexing functor
$u^*: \operatorname{Obs}_{J',\Gamma}(\mathcal A)
\to\operatorname{Obs}_{J,\Gamma}(\mathcal A)$.

Allowing the shape to vary gives the Grothendieck-construction category of
pairs $(J,D)$:
a morphism $(J,D)\to(J',D')$ is a shape map $u:J\to J'$ together with a
natural transformation $D\to u^*D'$. Each fixed-shape fiber retains the
abelian structure needed below.

### Proposition 2.3 (pointwise exactness)

For every fixed $J$ and $\Gamma$,
$\operatorname{Obs}_{J,\Gamma}(\mathcal A)$ is abelian. Kernels, cokernels,
images, finite products and exactness are computed pointwise. Reindexing is
exact.

**Proof.** A functor category valued in an abelian category is abelian, with
the abelian operations constructed object by object. Precomposition changes
only the index at which each value is read, so it preserves those pointwise
constructions. This is a standard functor-category theorem [3,4]. $\square$

This fact is deliberately modest. The natural category was already
available. The proposed step is to select its observer-relative subobjects as
the primary invariants.

## 3. Hidden, recovered and residual functors

Fix the observation shape with a carrier vertex $x$ and two arrows
$q:x\to y$ and $c:x\to z$. For a diagram $D$, write $X_D=D(x)$ and similarly
for its outputs.

### Definition 3.1 (hidden, residual and recovery functors)

Define

$$
K(D)=\ker(q_D),
\qquad
H(D)=\ker(q_D,c_D)=K(D)\cap\ker(c_D),
\qquad
R(D)=K(D)/H(D).
$$

Naturality of a morphism of observer diagrams carries each kernel into the
corresponding kernel, so $K,H$, and $R$ are functors on the fixed-shape
category. The consumer is an exact repair on $D$ when $H(D)=0$.

An **additive size** is an isomorphism-invariant function $\mu$ from the
objects under consideration to a commutative additive monoid such that

$$
0\to A\to B\to C\to0
\quad\Longrightarrow\quad
\mu(B)=\mu(A)+\mu(C).
$$

Examples are vector-space dimension, composition length, and
$\log_2|{-}|$ on finite abelian groups. The recovered capacity is
$\mu(R(D))$; all capacity formulas below hold for any such $\mu$.

### Proposition 3.2 (universal recovery formula)

There is a canonical isomorphism

$$
R(D)\cong\operatorname{im}(c_D|_{K(D)}).
$$

Consequently $c_D$ repairs all $q_D$-hidden information exactly if and only if
$(q_D,c_D):X_D\to D(y)\oplus D(z)$ is monic.

**Proof.** This is the first isomorphism theorem applied to
$c_D|_{K(D)}$. $\square$

The formula distinguishes what $q$ loses, what $c$ recovers from that loss,
and what remains invisible to both.

### Proposition 3.3 (parallel observer law)

For observers $q_i:X\to Y_i$, let
$Q_I=(q_i)_{i\in I}:X\to\bigoplus_{i\in I}Y_i$. Then

$$
K_{Q_I}=\bigcap_{i\in I}K_{q_i}.
$$

Adding a consumer $c$ recovers

$$
\frac{\bigcap_iK_{q_i}}
{(\bigcap_iK_{q_i})\cap\ker c}.
$$

Its additive size is the exact marginal capacity of adding $c$ to the
observer family. This is again the first isomorphism theorem.

### Proposition 3.4 (sequential observer law)

For composable observers $X\xrightarrow{q}Y\xrightarrow{r}Z$, there is a
natural short exact sequence

$$
0\longrightarrow\ker q
\longrightarrow\ker(rq)
\xrightarrow{q}
\operatorname{im}q\cap\ker r
\longrightarrow0.
$$

Thus, for every additive size,

$$
\mu(\ker(rq))=\mu(\ker q)+
\mu(\operatorname{im}q\cap\ker r).
$$

This is the first isomorphism theorem applied to $q|_{\ker(rq)}$.

The category now contributes more than notation. The evaluation functors are
exact, so $K$ and $H$, being kernels of natural transformations between them,
are left exact. The quotient functor $R=K/H$ need not be left exact.

### Proposition 3.5 (snake-lemma recovery defects)

Let

$$
0\longrightarrow D'\longrightarrow D\longrightarrow D''\longrightarrow0
$$

be a short exact sequence of observer diagrams. Write $K',H',R'$ and so on
for the three functors above. Let

$$
Q_D=(q_D,c_D):X_D\longrightarrow D(y)\oplus D(z),
$$

so that $H(D)=\ker Q_D$. Applying the snake lemma to the morphisms of
pointwise short exact sequences defined by $q$ and $Q$ gives connecting maps

$$
\delta_q:K''\longrightarrow\operatorname{coker}q',
\qquad
\delta_{(q,c)}:H''\longrightarrow\operatorname{coker}(q',c').
$$

The snake sequences identify

$$
I_K:=\operatorname{im}(K\to K'')=\ker\delta_q,
\qquad
I_H:=\operatorname{im}(H\to H'')=\ker\delta_{(q,c)}.
$$

Then $R'\to R$ is monic. The failure of
$R'\to R\to R''$ to be exact in the middle and at the right endpoint is
measured exactly by

$$
\mathfrak M_R
=\frac{\ker(R\to R'')}{\operatorname{im}(R'\to R)}
\cong\frac{H''\cap I_K}{I_H}
=\frac{H''\cap\ker\delta_q}{\ker\delta_{(q,c)}},
$$

and

$$
\mathfrak T_R
=\operatorname{coker}(R\to R'')
\cong\frac{K''}{H''+I_K}
=\frac{K''}{H''+\ker\delta_q}.
$$

Equivalently, the first isomorphism theorem gives the image forms

$$
\mathfrak M_R
\cong\delta_{(q,c)}\bigl(H''\cap\ker\delta_q\bigr),
\qquad
\mathfrak T_R
\cong\frac{\delta_q(K'')}{\delta_q(H'')}.
$$

In particular, $R$ preserves this short exact sequence if and only if both
defects vanish.

**Proof.** The two snake-lemma sequences begin

$$
0\to K'\to K\to K''\xrightarrow{\delta_q}\operatorname{coker}q'
$$

and

$$
0\to H'\to H\to H''\xrightarrow{\delta_{(q,c)}}
\operatorname{coker}(q',c').
$$

Exactness proves $I_K=\ker\delta_q$ and
$I_H=\ker\delta_{(q,c)}$.

A class in $R'=K'/H'$ that dies in $R=K/H$ has a representative
whose image in $K$ lies in $H$. Pointwise monicity gives
$K'\cap H=H'$, so $R'\to R$ is monic.

A class $[k]\in R$ maps to zero in $R''$ precisely when its image
$k''\in K''$ lies in $H''$. Because $k''$ came from $K$, it lies in $I_K$.
Sending $[k]$ to the class of $k''$ in $(H''\cap I_K)/I_H$ is well defined.
Changing $k$ by $H$ changes $k''$ by $I_H$, and changing $[k]$ by an element
from $R'$ leaves $k''$ unchanged. Every element of $H''\cap I_K$ has a lift
in $K$, so the map is onto. Its kernel consists exactly of the classes coming
from $R'$, proving the first isomorphism.

Finally, the image of $R=K/H$ in $R''=K''/H''$ is
$(I_K+H'')/H''$. Quotienting $R''$ by that image gives
$K''/(H''+I_K)$. Substituting the two snake-lemma kernel identities gives the
displayed intrinsic formulas. The argument is valid in any abelian category
by the usual subobject calculus. $\square$

The proposition isolates two distinct failures. $\mathfrak M_R$ records residual
states in $H''$ that lift through $K$ but not through $H$.
$\mathfrak T_R$ records hidden states of the quotient system that do not lift
through $K$ even after residual states are ignored.

### Proposition 3.6 (derived closure for the free shape)

Assume the underlying abelian category has enough injectives (this hypothesis is used for the derived functors and in the proof), take trivial $\Gamma$, and
use the free observation shape with arrows $q:x\to y$ and $c:x\to z$. The
total right-derived kernel functors are represented by the two-term complexes

$$
\mathbf RK(D)\simeq[X_D\xrightarrow{q_D}D(y)],
\qquad
\mathbf RH(D)\simeq
[X_D\xrightarrow{(q_D,c_D)}D(y)\oplus D(z)],
$$

placed in cohomological degrees zero and one. Consequently

$$
R^0K=K,
\quad R^1K=\operatorname{coker}q,
\quad R^iK=0\ (i\ge2),
$$

and

$$
R^0H=H,
\quad R^1H=\operatorname{coker}(q,c),
\quad R^iH=0\ (i\ge2).
$$

**Proof (sketch).** For this free finite shape, evaluation at each vertex is exact and
has an exact left adjoint given by extension along the finitely many directed
paths. It therefore preserves injectives. Applying the evaluation functors to
an injective resolution of $D$ gives injective resolutions of the vertex
objects (the exactness and adjoint claims are asserted here, not written out in full), and the derived kernel is the homotopy fiber of the induced map
between them. Since $D$ is concentrated in degree zero, that fiber is the
displayed two-term complex. Its only cohomology objects are the ordinary
kernel in degree zero and cokernel in degree one. $\square$

Thus the proposed derived theory does not supply an additional open problem
for this free shape. The connecting maps in Proposition 3.5 are the first
boundary maps of these degree-zero/degree-one calculations.

## 4. Observer filtrations and visibility ladders

Let $q:X\to Y$ be coarse and let $c_0,c_1,\ldots,c_d$ be an ordered family of
recovery consumers $c_j:X\to Z_j$. Define cumulative residual kernels

$$
K_{-1}=\ker q,
\qquad
K_j=\ker q\cap\bigcap_{i=0}^{j}\ker c_i.
$$

### Proposition 4.1 (associated-graded visibility ladder)

For every $j\ge0$, the information first exposed at rung $j$ is the canonical
layer

$$
L_j=K_{j-1}/K_j
\cong\operatorname{im}(c_j|_{K_{j-1}}).
$$

The quotients $L_j$ are the associated-graded objects of the residual-kernel
filtration. The ladder recovers all $q$-hidden information through depth $d$
if and only if $K_d=0$. For every additive size $\mu$,

$$
\mu(K_{-1})=\mu(K_d)+\sum_{j=0}^{d}\mu(L_j).
$$

**Proof.** Apply Proposition 3.2 to the restricted carrier $K_{j-1}$ and
consumer $c_j$. The residual kernel is $K_j$. The first isomorphism theorem
gives the displayed layer, and additivity over the resulting short exact
sequences telescopes. $\square$

### Definition 4.2 (visibility depth)

For a nonzero subobject $S\subseteq\ker q$, its **visibility depth** is the
least $j$ for which the composite $S\to X\xrightarrow{c_j}Z_j$ is nonzero.
The **exact repair depth** of the whole hidden object is the least $d$ with
$K_d=0$.

“Visibility ladder” is our observer-relative interpretation of this ordinary
associated-graded construction. The definition applies to Taylor
coefficients, $p$-adic precision, sensor
additions, time-delayed readouts, spectral-sequence pages and any other ordered
consumer family. The order is part of the instrument; it is not intrinsic to
$X$ alone.

## 5. Representation and classification

The preceding facts require no splitting. A stronger atomic description is
available when observers admit compatible projectors.

### Definition 5.1 (commuting split observer family)

Let $V$ be an object of an idempotent-complete additive category. A family of
visible projectors $e_1,\ldots,e_m\in\operatorname{End}(V)$ is a **commuting
split observer family** when

$$
e_i^2=e_i,
\qquad
e_ie_j=e_je_i.
$$

The hidden projector for observer $i$ is $1-e_i$. A split epimorphism
$q_i:V\to Y_i$ with section $s_i$ supplies $e_i=s_iq_i$; commutativity is an
additional compatibility condition, not an automatic fact.

### Proposition 5.2 (Boolean decomposition by commuting idempotents)

For $\sigma=(\sigma_1,\ldots,\sigma_m)\in\{0,1\}^m$, define

$$
P_\sigma=
\prod_{i=1}^m e_i^{\sigma_i}(1-e_i)^{1-\sigma_i},
\qquad
V_\sigma=\operatorname{im}P_\sigma.
$$

Then the $P_\sigma$ are pairwise orthogonal idempotents whose sum is the
identity, and

$$
V\cong\bigoplus_{\sigma\in\{0,1\}^m}V_\sigma.
$$

Observer $i$ is visible on exactly the atoms with $\sigma_i=1$. Every morphism
intertwining the marked projectors preserves the atomic decomposition. Over a
field, two finite-dimensional marked systems are isomorphic if and only if

$$
\dim V_\sigma=\dim V'_\sigma
\quad\text{for every }\sigma.
$$

**Proof.** Commutativity permits the products to be reordered. Each factor is
idempotent, so every $P_\sigma$ is idempotent. If $\sigma\ne\tau$, some
coordinate contributes $e_i(1-e_i)=0$, proving orthogonality. Expanding
$\prod_i(e_i+(1-e_i))$ gives $\sum_\sigma P_\sigma=1$. The direct-sum
decomposition follows. An intertwining morphism commutes with every polynomial
in the $e_i$, hence with every $P_\sigma$. Over a field, choose a basis in each
atom; equality of all dimensions gives an isomorphism respecting every
projector, and necessity is immediate. $\square$

With a commuting $\Gamma$-action, every atom is $\Gamma$-stable. Dimensions
must then be replaced by the isomorphism classes of the atomic
$\Gamma$-representations. This holds over any field: an isomorphism of marked systems commuting with $\Gamma$ restricts to a $\Gamma$-isomorphism $V_\sigma\to V'_\sigma$ on each atom, and a direct sum of such isomorphisms respects the projectors and $\Gamma$. If the characteristic does not divide $|\Gamma|$ (Maschke), each atom is semisimple and these classes are determined by the multiplicities of the irreducible representations; the multiplicity form is not claimed otherwise. This is the representation-theoretic form of the
classification.

### Proposition 5.3 (Yoneda classification of a nonsplit observer)

Fix objects $K$ and $Y$ in an abelian category. Equivalence classes of exact
observer sequences

$$
0\longrightarrow K\longrightarrow X\xrightarrow{q}Y\longrightarrow0
$$

are classified by $\operatorname{Ext}^1(Y,K)$. The observer has a section if
and only if its extension class is zero.

**Proof.** This is the Yoneda description of $\operatorname{Ext}^1$ [4]. The
zero class is represented by the split extension $K\oplus Y$, and a section
is equivalent to a splitting. $\square$

Propositions 5.2 and 5.3 describe different regimes. Visibility atoms classify
compatible split observers. Extension classes classify how the same visible
quotient and hidden kernel may be glued when no section exists. A theory that
records only dimensions or cardinalities cannot distinguish these cases.

### Definition 5.4 (distributivity defect)

For subobjects $A,B,C\subseteq X$, define

$$
\Delta(A;B,C)=
\frac{A\cap(B+C)}{(A\cap B)+(A\cap C)}.
$$

The denominator is always a subobject of the numerator. This is the standard
quotient measuring failure of distributivity in the modular subobject lattice;
“interaction defect” is only our observer interpretation. It vanishes in a
distributive subobject lattice, but need not vanish even for vector spaces.

If $A,B,C$ are observer kernels, $B\cap C$ is the kernel of the **joint**
observer $(q_B,q_C)$. By contrast, $B+C$ is the kernel of the common
coarsening $X\to X/(B+C)$, through which the quotient observers by $B$ and
$C$ both map. Thus $\Delta(A;B,C)$ measures failure of distributivity against
a common coarsening; it must not be described as the kernel of a joint
observer.

For example, in $\mathbb F_5^2$ take
$A=\langle(1,0)\rangle$, $B=\langle(1,1)\rangle$, and
$C=\langle(0,1)\rangle$. Then $B+C=\mathbb F_5^2$, so the numerator has
dimension one, while $A\cap B=A\cap C=0$. Hence
$\dim\Delta(A;B,C)=1$. Every subspace is the kernel of a linear observer, so
this is already a nonzero three-subspace distributivity defect. The three
distinct lines form an indecomposable system: a decomposition of the plane
into two lines could contain at most two distinct one-dimensional summands.

The extension class and the distributivity defect are independent warnings:
one concerns gluing along a quotient, the other concerns non-distributive
interaction among simultaneous kernels.

### Theorem 5.5 (classical $n$-subspace representation boundary)

Let $k$ be an algebraically closed field. A finite-dimensional carrier $V$
with $n$ marked observer kernels $K_1,\ldots,K_n$ is an $n$-subspace system.
Equivalently, it is a representation of the star quiver with outer spaces
$K_i$, central space $V$, and injective arrows $K_i\hookrightarrow V$. Its
classification has the following representation types:

1. for $n=3$, the underlying graph is Dynkin $D_4$, so the problem is of
   finite type;
2. for $n=4$, the graph is affine $\widetilde D_4$, and the problem is tame,
   with one-parameter families among its indecomposables; and
3. for $n\ge5$, the problem is wild.

This is the classical three- and four-subspace boundary, obtained from
Gabriel's theorem and the Gel'fand--Ponomarev classification [7--9]. The
system of three distinct lines in a plane above is the $D_4$ indecomposable
with dimension vector $(2;1,1,1)$. Its nonzero $\Delta$ detects that summand,
but $\Delta$ alone is not a complete invariant for arbitrary triples.

This prior classification makes the scope exact. A complete list of atomic
observer types is reasonable for three kernels, parametric at four, and
impossible in the ordinary classification sense from five onward. Any new
classification theorem must therefore impose additional structure on the
observer shape.

## 6. Finite algebraic specimens

### 6.1 Residue and phase reads

Over $\mathbb Z/35\mathbb Z$, record $q(x)=x\bmod5$ and use $c(x)=x\bmod7$ as the consumer. The primary kernel is $5\mathbb Z/35\mathbb Z$. Its seven elements map bijectively to the second record, so the recovered group is the whole kernel. Keeping only the first digit and measuring a second residue are different operations here.

Over $\mathbb F_{17}$ the evaluation map $x\mapsto x^2$ identifies $x$ with $-x$ on the nonzero field elements. A calibrated odd record supplies the missing sign. This is a nonlinear fiber example and uses the same operational test of a pair, with no linear-kernel claim for squaring. The polynomial visibility ladder and exact phase-resolved examples are in the [finite specimens](observer-methods-supplement.md#finite-algebraic-and-quantum-instrument-specimens).

### 6.2 Split and nonsplit systems

For a short exact sequence, the middle and terminal defects of recovery can occur independently. The examples in the supplement compute them by keeping the writer, observer and consumer maps fixed in a commutative diagram. Another pair of examples has the same dimensions and associated graded pieces while differing in whether an equivariant section exists. The extension class distinguishes the pair. [Defect and extension examples](observer-methods-supplement.md#64-the-extension-that-dimensions-miss)

### 6.3 Equal quantum records and different retained states

Let $P$ project onto a two-dimensional code at one eigenvalue of an observed unitary. The Lüders read $\rho\mapsto P\rho P$ preserves the code. A finer read in two rank-one projections summing to $P$, followed by classical coarse-graining, gives the same observed outcome probabilities for every input but removes the off-diagonal entries in the retained code block. Measuring a complementary basis on a prepared superposition tests that difference. Quantum recovery of an unknown code state requires a physical decoder and can be tested with a reference. The [finite realization](observer-methods-supplement.md#67-quantum-instruments-and-the-golden-fourier-qubit) specifies the unitary and companion Fourier read.

### 6.4 Rank-oracle and coefficient access

On the specified rank-five matroid family, deciding dual Chow real-rootedness from rank-oracle queries needs $\Theta(n^{16/7})$ queries in the worst case. The direct coefficient observer has different information. Modulo $q^{17}$ it leaves one ambiguous endpoint pair in the specified block-count interval, and modulo $q^{18}$ it identifies the block count for every odd prime $q\ge17$. The query count is proved in the supplement for this family: the rank-response calculation reduces the decision to deciding $\sigma(z)\ge k_q$ in the classical bit-query model [13], with $m=q^{16}$ blocks and $n=\Theta(q^7)$ elements. Reading every bit gives the exact deterministic upper bound $m$, and a coupling argument gives the randomized lower bound $(1-2\varepsilon)(m+1)/2$ for error $\varepsilon<1/2$. The block-count interval uses Davis's construction [12] and the discriminant certificate in the supplement. A query lower bound and a coefficient precision threshold describe two distinct access models. [Family construction and certificates](observer-methods-supplement.md#66-matroid-rank-and-coefficient-precision-observers)

### 6.5 Node thickness and branch identity

Let $p=109$ and let the inputs be sections $X=n$ in the golden and cyclotomic discs of the three-branch gluing. The polynomial map $n\mapsto A_n$ takes each disc bijectively onto $p^4\mathbb Z_p$. Consider a nonzero output $A_n$ and its associated genus-two model $C_{A_n}$. One observation $q_e$ is the model over $\mathbb Z/p^e\mathbb Z$. For the target $m=v_p(A_n)$, taking the length of its relative singular subscheme gives $\min(e,m)$. All inputs of thickness at least $e$ give the same model at that precision, so they belong to one observation fiber of $q_e$. The least precision that identifies a given thickness $m$ is $e=m+1$. The length is intrinsic because the first Fitting ideal of the relative differentials is $(u,v)$ in the local equation $uv=A_n$. [Proof for the stable node](109-and-the-geometry-of-hidden-information.md#the-precision-needed-to-recover-thickness)

For the separate target of which branch supplied $n$, even the full parameter $A_n$ has both labels in each fiber. The additional read $c(n)$ is the bit reporting whether the golden polynomial vanishes modulo $p^2$. Together the marked parameter $A_n\bmod p^e$ and $c(n)$ determine $n\bmod p^{e-2}$ for $e\ge4$. On each labeled disc, the valuation of the difference of two parameters is exactly two more than the valuation of the difference of the inputs. Thus the precision ladder resolves the depth target, while the branch bit resolves a distinction that stays in the intersection of all the parameter fibers. [Two-branch inverse and finite-precision proof](../hidden-information-109/paper.md#proposition-209-the-section-parameter-has-two-109-adic-preimages)

## 7. The Kalman observability filtration

The most direct natural specimen is the classical discrete-time linear system

$$
x_{t+1}=Ax_t,
\qquad
y_t=Cx_t,
$$

on a finite-dimensional vector space $V$. Take the ordered consumers
$c_j=CA^j$. There is no first observer, which in the notation of Section 4 means $q=0$, so $K_{-1}=\ker q=V$ and $\operatorname{rank}\mathcal O_{-1}=0$ (the empty observer). Take the cumulative observer

$$
\mathcal O_d:V\longrightarrow Y^{d+1},
\qquad
x\longmapsto(Cx,CAx,\ldots,CA^dx).
$$

Its residual-kernel filtration is

$$
K_d=\ker\mathcal O_d
=\bigcap_{j=0}^{d}\ker(CA^j).
$$

Thus Proposition 4.1 is exactly the observability filtration. Its
associated-graded dimensions satisfy

$$
\dim(K_{j-1}/K_j)
=\operatorname{rank}\mathcal O_j-
\operatorname{rank}\mathcal O_{j-1}.
$$

These rank increments determine the classical observability indices: in the
multi-output case they form the conjugate partition of the index sequence;
for a scalar output they are one until the observability index is reached and
zero afterward. The system is observable precisely when $K_d=0$ for some
$d$, equivalently by $d=\dim V-1$ after Cayley--Hamilton [1,2].

For a concrete three-state example, take

$$
A=
\begin{pmatrix}
0&1&0\\
0&0&1\\
0&0&0
\end{pmatrix},
\qquad
C=\begin{pmatrix}1&0&0\end{pmatrix}.
$$

Then $C,CA,CA^2$ read the three coordinates in order. Starting from $V$, the
residual dimensions are $3,2,1,0$, all three associated-graded layers have
dimension one, and $\mathcal O_2$ is the identity matrix.

This example changes the status of the ladder. It is not a new construction;
it is established observability theory expressed in the common diagrammatic
language. The value of the language is that the same filtration can now be
compared, without changing definitions, to algebraic and arithmetic observer
systems.

The [realization and delayed-observer extensions](observer-methods-supplement.md#applications-of-delayed-observation) give additional tests of the filtration.

## 8. Optimal recovery and controlled tests

### 8.1 A sharp minimax recovery radius

Let $K$ be a compact centrally symmetric convex set of perturbations in
a finite-dimensional state space, $E$ such a set of read errors, and
$y=Ax+e$ with $x\in K$, $e\in E$. The target is a linear functional $\ell$.
Write $h_K$ for the support function of $K$. The worst-case absolute
error, minimized over all estimators including nonlinear estimators, is

$$
R
=\max_{\substack{x\in K,\ e\in E\\Ax+e=0}}|\ell(x)|
=\min_w\bigl[h_K(\ell-A^*w)+h_E(w)\bigr].
$$

The maximum gives indistinguishable perturbations $(x,e)$ and $(-x,-e)$
with opposite targets and the same zero record. For the upper bound,
equip the product of the spans of $K$ and $E$ with unit ball $K\times E$.
The functional $(\ell,0)$ has restricted norm $R$ on the kernel of
$(x,e)\mapsto Ax+e$. Hahn–Banach gives a norm-preserving extension.
Every such extension differs from $(\ell,0)$ by a pullback of a functional
of the read. Its norm is the sum of the two support functions above,
and the resulting estimator is $w^*y$. This is the finite-dimensional
symmetric optimal-recovery argument. [Deterministic observation errors in optimal recovery](https://arxiv.org/abs/2004.00192)

In particular, a worst-case indistinguishable pair is a lower-bound witness. A matching estimator shows that the proposed error allowance is attained under the same signal and noise sets. Either quantity can change when the observer, admissible perturbations, or target changes.

### 8.2 Signed contrasts with nuisance responses

Let the target responses range over the box $\mathcal C=[m-r,m+r]$ and the free nuisance responses span the columns of $N$. The $\ell_\infty$ distance of the target box to the nuisance space is

$$
D=\min_{c\in\mathcal C,\theta}\|c-N\theta\|_\infty=
\max_{\substack{N^{\mathsf T}w=0\\\|w\|_1\le1}}
\left(m^{\mathsf T}w-r^{\mathsf T}|w|\right).
$$

The quotient by $\operatorname{ran}N$ identifies the dual with its annihilator. The support of the unit read cube is $\|w\|_1$, and minimizing over the target box chooses its signed endpoint in each coordinate. This gives the equality by convex separation. Take two hypotheses: target present, with records $c+N\theta+e$ for $c\in\mathcal C$, and detector only, with records $N\theta'+e'$; each error satisfies $\|e\|_\infty,\|e'\|_\infty\le\eta$. A common record exists iff $\|c+N(\theta-\theta')\|_\infty\le\|e'-e\|_\infty\le2\eta$ for some $c,\theta,\theta'$ (taking $e'-e$ of that size is possible), and the minimum defining $D$ is attained because $\mathcal C$ is compact and $\operatorname{ran}N$ is a subspace. So the possible records are disjoint exactly when $D>2\eta$. The difference of the error balls has twice the radius. This formulation diagnoses which additional measurements change the distance. The [domain example](abjm-recovery-proofs.md#minimax-separation-on-the-archived-detector-design) applies it to calibrated spectral reads with a specified nuisance family.

### 8.3 Metric and noisy observers

A finite minimax guarantee depends on the declared signal and error sets. A stochastic observer instead requires an input distribution and a scoring rule. For the controlled masking task, population conditional distributions below interaction depth four agree exactly while a cross-fitted read of the order-four feature gives $0.999866$ bits of conditional cross-entropy gain. Independent binary leakage follows the $2^{-k}$ bias law through eight shares. Native outputs and bounded observer distributions can be checked separately on all inputs.

For the nonlinear masked AND, all 561 declared views of order at most two have zero conditional total variation across secrets. The order-two budget declares 33 sites, and the views are the 33 single sites together with all $\binom{33}{2}=528$ site pairs ($33+528=561$; no empty view is counted) [(report)](benchmark-results.md). Composing two gates with fresh randomness preserves the declared privacy. Reuse can keep the truth table correct and raise the maximum conditional variation to $0.25$. In two four-gate DAGs, exact enumeration permits some shared-randomness patterns. The chain pattern ABAB combines two individually safe identifications and leaks at $1/16$ maximum total variation. These are finite classifications of the specified observers. Strong non-interference and probe-isolating non-interference supply broader sufficient guarantees in the established masking literature [14, 15]. [Benchmark design](benchmark-spec.md) · [Measured and exact controls](benchmark-results.md)

### 8.4 Independent predictive specimens

A Qwen2.5-1.5B experiment, run by the author [16], supplies a native
system chosen before the intervention was measured. The model, address and protocol were fixed by the author, so this is the author's own report and not an outside replication. The carrier was one 128-dimensional cached descriptor value at the
layer-22, KV-group-1 read used by the next-token capital consumer. A nested
observer used country-centroid axes fitted on training descriptors, with two of
ten city descriptors per country held out in each of five folds. The panel
contained 200 descriptors from 20 countries. At observer rank three, a
cross-country edit restricted to the observer kernel moved the donor-capital
margin by median $+5.19$ logits, versus $-0.08$ for a norm-matched same-country
kernel edit; the cross-country effect was larger in all 200 paired cases.

Before executing the finite edited branches, the experiment sealed the local
prediction made by the restricted native derivative $JP_K$, where $J$ is the
capital-margin gradient and $P_K$ projects into the observer kernel. At 2.5%
of the donor dose, all 200 predicted signs were correct, Pearson correlation
was $0.9998$, and mean absolute error was $0.0011$ logits. The nested rank
ladder then reduced the median cross-country kernel effect from $+5.19$ at rank
3 to $+2.63$, $+0.50$, and $+0.02$ at ranks 6, 12, and 19. At rank 19 the
kernel still retained 51% of the median local gradient norm, separating the
country-aligned donor contrast from other locally recoverable directions.

This is a bounded prospective test by the author: an observer kernel
and recovery consumer specified in a pretrained native system predicted the
first-order response, at the 2.5% donor dose only, before that intervention was measured. The rank ladder and the full-dose effects were measured, not sealed predictions. The scope remains one frozen model,
one cache address, one prompt family, donor-defined edits, and correlated
country blocks. It does not establish a universal neural visibility ladder.
[Frozen protocol](../../../saturn-pub/packages/mdb-experiments/experiments/observer-visibility/STRONG-PROTOCOL.md) ·
[measured findings](../../../saturn-pub/packages/mdb-experiments/experiments/observer-visibility/STRONG-FINDINGS.md) ·
[sealed prediction ledger](../../../saturn-pub/packages/mdb-experiments/results/observer-visibility/job-05be42f17fef/published-rows.jsonl)

### 8.5 Scope

The exact theory specifies a diagram and a declared comparison. Its classification becomes wild for sufficiently general families, and statistical stability requires a metric or distribution in addition to exact rank. For a new application, choose the read and native consumer before looking at the intervention result. A held-out failure can reflect observer design, access restrictions, noise, or a missing dynamical channel. The domain calculation is needed to distinguish these cases.

### 8.6 Continuous golden observers

In logarithmic scale, uniform samples identify Mellin frequencies separated by $2\pi$ divided by the log stride. For a known pair of aliased frequencies, the primary row on their two amplitudes is $(1,1)$ and its kernel is the difference direction. A shifted comb recovers that direction when it gives the two frequencies different relative phases. In the golden theta example the primary read is angular averaging. Its kernel comprises the zero-mean angular profiles, and the resulting Mellin integral retains the ideal norm counts. These are linear instances of Proposition 3.2 on specified function spaces. [Golden Mellin sampling and the theta calculation](gaussian-and-golden-observer-geometry109.md#appendix-a-continuous-golden-transforms-and-what-their-observers-recover)

For a continuous metaplectic chirp with a fixed Gaussian envelope, the position distribution has the same value on every pair of phase coefficients. On smooth density kernels $\rho(x,y)$, the position read $q(\rho)(x)=\rho(x,x)$ and a displaced coherence read $c_h(\rho)(x)=\rho(x+h,x)$ are linear. On the prepared family, one calibrated shear identifies the chirp slope and leaves an exact phase-wrap ambiguity in the linear coefficient. Two shears of irrational ratio resolve that ambiguity in the exact records. Here Proposition 3.2 describes which operator differences a read sees. Parameter identifiability follows on the declared family, and quantum channel recovery still requires a test of the retained state. [Continuous conjugate, shear and quadrature reads](gaussian-and-golden-observer-geometry109.md#a2-the-real-metaplectic-kernel-and-phase-recovery)

With shears of ratio \(\varphi\), the integrated complex overlaps remove the chirp slope from the phase and convert the earlier exact inverse to a finite-error one on a bounded prior. The quadratic norm of the golden field supplies a lower bound on the separation between admissible phase wraps. The same move from a full reconstruction to a target-specific bound also applies to a flagged quantum channel. Receipt and a Bell projection yield a sharp worst-case coherent-information bound, even when those two reads leave most of the success matrix unidentified. [Golden phase separation](gaussian-and-golden-observer-geometry109.md#a-finite-error-bound-for-two-golden-shears) · [Flagged channel theorem](btz-outgoing-field-recovery-and-meter-bound.md#a-direct-two-observable-bound-for-the-limiting-rate)

## 9. Executable finite verification

The bundled standard-library program checks:

- the parallel and sequential kernel laws over $\mathbb F_5$;
- all eight atoms of three conjugated commuting idempotents;
- failure of the atomic construction for a noncommuting pair;
- a nonzero three-subspace distributivity defect;
- CRT repair modulo 35;
- the characteristic-five visibility ladder;
- even/odd phase recovery over $\mathbb F_{17}$;
- split versus nonsplit $C_2$ extensions;
- independent middle- and terminal-defect examples for recovery; and
- the three-state Kalman observability filtration;
- mod-$p$ retraction probes on split and nonsplit extensions;
- CE blindness below the full interaction order; and
- the independent-leak character-product law; and
- every randomness-equality partition of two four-gate order-one circuit DAGs.

Run

```bash
cd code
python3 run_all.py --out-dir results
```

The controlled masking experiment is reproduced separately:

```bash
python3 masking_transfer.py --out-dir results/masking-transfer-v1
python3 randomness_graphs.py --out-dir results/randomness-graphs-v1
```

The checks are finite verifications of the examples, classical propositions, and
benchmark mechanics. The second command adds cross-fitted probes, intervention
arms, a nonlinear masked-AND gate, native-consumer checks and the noisy sample
curve. It also checks two-gate stochastic composition with fresh and reused
randomness. The third command is standard-library exact enumeration of larger
randomness-sharing graphs. None replaces the symbolic proofs, and the masking
run remains a controlled finite/statistical organism rather than a
pretrained-model result.

From the same code directory, `python3 matroid_followup.py` checks the
baseline forward-difference certificate, the two discriminant signs on
either side of the threshold at 109, and the general modular block-count
identity at $q=17,19,109$. The threshold is specific to the computed 109
instance; the modular checks exercise the odd-prime theorem. The verifier
uses exact integer arithmetic and the flag recurrence in the [matroid supplement](observer-methods-supplement.md#66-matroid-rank-and-coefficient-precision-observers).

## 10. Conclusion

An observer diagram makes the information deficit depend on a declared record and target. Exact recovery identifies the part of the primary fiber visible to a companion map. The minimax form adds the error scale and gives an explicit lower-bound pair and upper-bound estimator. Controlled benchmarks then test whether the information is actually used by a consumer. The algebraic ingredients and the sharp recovery argument have established precedents. The contribution here is a common formulation with specified tests and independent examples.

The [verification supplement](observer-methods-supplement.md) retains the extended finite constructions. The [physics collection](../finite-region-quantum-observables/README.md) and the [ABJM supplement](abjm-recovery-proofs.md) supply the separate physical hypotheses and proofs.

## Companion proofs

<a id="66-matroid-rank-and-coefficient-precision-observers"></a>[6.6 Matroid rank and coefficient-precision observers](observer-methods-supplement.md#66-matroid-rank-and-coefficient-precision-observers)

<a id="67-quantum-instruments-and-the-golden-fourier-qubit"></a>[6.7 Quantum instruments and the golden Fourier qubit](observer-methods-supplement.md#67-quantum-instruments-and-the-golden-fourier-qubit)

<a id="68-conditional-entanglement-recovery-from-a-larger-output"></a>[6.8 Conditional entanglement recovery from a larger output](observer-methods-supplement.md#68-conditional-entanglement-recovery-from-a-larger-output)

<a id="73-when-a-delayed-observer-preserves-unstable-dimension"></a>[7.3 When a delayed observer preserves unstable dimension](observer-methods-supplement.md#73-when-a-delayed-observer-preserves-unstable-dimension)

<a id="abjm-two-read-mellin-mirror-recovery-theorem"></a>[ABJM two-read Mellin mirror recovery theorem](abjm-recovery-proofs.md#abjm-two-read-mellin-mirror-recovery-theorem)

<a id="continuous-spectrum-of-the-exchange-odd-abjm-block"></a>[Continuous spectrum of the exchange-odd ABJM block](abjm-recovery-proofs.md#continuous-spectrum-of-the-exchange-odd-abjm-block)

<a id="crossed-ward-recovery-theorem-for-abjm-radar-probes"></a>[Crossed Ward recovery theorem for ABJM radar probes](abjm-recovery-proofs.md#crossed-ward-recovery-theorem-for-abjm-radar-probes)

<a id="exchange-odd-delay-recovery-theorem"></a>[Exchange-odd delay recovery theorem](abjm-recovery-proofs.md#exchange-odd-delay-recovery-theorem)

<a id="from-partial-readouts-to-physical-tests"></a>[From partial readouts to physical tests](../finite-region-quantum-observables/low-dimensional-gravity-receivers.md#bilinear-error-budget-for-the-physical-test)

<a id="golden-clock-bounds-on-two-physical-sub-responses"></a>[Golden-clock bounds on two physical sub-responses](../finite-region-quantum-observables/low-dimensional-gravity-receivers.md#three-mode-vacuum-enclosure)

<a id="golden-delay-recovery-theorem-for-positive-matrix-spectra"></a>[Golden-delay recovery theorem for positive matrix spectra](observer-methods-supplement.md#golden-delay-recovery-theorem-for-positive-matrix-spectra)

<a id="golden-finite-aperture-recovery-theorem"></a>[Golden finite-aperture recovery theorem](abjm-recovery-proofs.md#golden-finite-aperture-recovery-theorem)

<a id="golden-radial-recovery-below-the-spin-six-semishort-dimension"></a>[Golden radial recovery below the spin-six semishort dimension](abjm-recovery-proofs.md#golden-radial-recovery-below-the-spin-six-semishort-dimension)

<a id="golden-stride-spectral-recovery-theorem"></a>[Golden-stride spectral recovery theorem](observer-methods-supplement.md#golden-stride-spectral-recovery-theorem)

<a id="same-branch-retarded-singlet-theorem-for-abjm"></a>[Same-branch retarded singlet theorem for ABJM](abjm-recovery-proofs.md#same-branch-retarded-singlet-theorem-for-abjm)

<a id="separated-cubic-contour-recovery-theorem"></a>[Separated cubic contour recovery theorem](abjm-recovery-proofs.md#separated-cubic-contour-recovery-theorem)

<a id="sharp-bounds-from-indistinguishable-pairs-and-signed-contrasts"></a>[Sharp bounds from indistinguishable pairs and signed contrasts](#81-a-sharp-minimax-recovery-radius)

<a id="short-gap-recovery-theorem-for-the-cubic-abjm-identity-term"></a>[Short-gap recovery theorem for the cubic ABJM identity term](abjm-recovery-proofs.md#short-gap-recovery-theorem-for-the-cubic-abjm-identity-term)

<a id="spin-six-semishort-transfer-and-its-continuous-spectrum"></a>[Spin-six semishort transfer and its continuous spectrum](abjm-recovery-proofs.md#spin-six-semishort-transfer-and-its-continuous-spectrum)

<a id="the-golden-ratio-transform-and-its-inverse"></a>[The golden-ratio transform and its inverse](observer-methods-supplement.md#the-golden-ratio-transform-and-its-inverse)

## References

[1] R. E. Kalman. [*On the General Theory of Control
Systems*](https://www.control.utoronto.ca/~broucke/ece557f/kalman.pdf).
Proceedings of the First IFAC Congress, 1960.

[2] R. E. Kalman. [*Mathematical Description of Linear Dynamical
Systems*](https://doi.org/10.1137/0301010). Journal of the Society for
Industrial and Applied Mathematics, Series A: Control, 1(2), 1963.

[3] S. Mac Lane. *Categories for the Working Mathematician*. Second edition,
Springer, 1998.

[4] C. A. Weibel. *An Introduction to Homological Algebra*. Cambridge
University Press, 1994.

[5] F. Chazal, W. Crawley-Boevey, and V. de Silva. [*The Observable Structure
of Persistence Modules*](https://doi.org/10.4310/HHA.2016.v18.n2.a14).
Homology, Homotopy and Applications 18(2), 2016.

[6] W. Crawley-Boevey. [*Decomposition of Pointwise Finite-Dimensional
Persistence Modules*](https://arxiv.org/abs/1210.0819). Journal of Algebra
and Its Applications 14(5), 2015.

[7] P. Gabriel. [*Unzerlegbare Darstellungen
I*](https://doi.org/10.1007/BF01298413). Manuscripta Mathematica 6,
71--103, 1972.

[8] I. M. Gel'fand and V. A. Ponomarev. *Problems of Linear Algebra and
Classification of Quadruples of Subspaces in a Finite-Dimensional Vector
Space*. In *Hilbert Space Operators and Operator Algebras*, Colloquia
Mathematica Societatis János Bolyai 5, 163--237, North-Holland, 1972.

[9] G. W. Schwarz and D. L. Wehlau. [*Invariants of Four
Subspaces*](https://doi.org/10.5802/aif.1634). Annales de l'Institut Fourier
48(3), 667--697, 1998.

[10] J. Hollenbeck. *109 and a Mathematics of Hidden Information: Filtered
Visibility, CRT Observability, and Arithmetic Localization*. Draft, 2026.

[11] G. Caiolo, L. Ferroni, and E. Hoster. [*Dual Chow Polynomials of
Matroids and Posets*](https://arxiv.org/abs/2605.28474). arXiv:2605.28474, 2026.

[12] C. Davis. [*Counterexample to the Caiolo–Ferroni–Hoster
Conjecture*](https://github.com/1337isnot1337/solved-conjectures/blob/main/results/caiolo-ferroni-hoster/PROOF.md).
Solved Conjectures, 2026.

[13] H. Buhrman and R. de Wolf. [*Complexity Measures and Decision Tree
Complexity: A Survey*](https://homepages.cwi.nl/~rdewolf/publ/other/tcs.pdf).
Theoretical Computer Science 288(1), 21–43, 2002.

[14] G. Barthe, S. Belaïd, F. Dupressoir, P.-A. Fouque, B. Grégoire,
P.-Y. Strub, and R. Zucchini. [*Strong Non-Interference and Type-Directed
Higher-Order Masking*](https://doi.org/10.1145/2976749.2978427). Proceedings of
the 2016 ACM SIGSAC Conference on Computer and Communications Security,
116–129, 2016. [Long version](https://eprint.iacr.org/2015/506.pdf).

[15] G. Cassiers and F.-X. Standaert. [*Trivially and Efficiently Composing
Masked Gadgets With Probe Isolating
Non-Interference*](https://doi.org/10.1109/TIFS.2020.2971153). IEEE
Transactions on Information Forensics and Security 15, 2542–2555, 2020.

[16] J. Hollenbeck. [*Controlled Recovery and the Observer Rank
Ladder*](../../../saturn-pub/packages/mdb-experiments/experiments/observer-visibility/STRONG-FINDINGS.md).
Experiment report and sealed prediction ledger, 2026.

[17] E. B. Davies and J. T. Lewis. [*An Operational Approach to Quantum
Probability*](https://doi.org/10.1007/BF01647093). Communications in
Mathematical Physics 17, 239--260, 1970.

[18] E. Knill and R. Laflamme. [*Theory of Quantum Error-Correcting
Codes*](https://doi.org/10.1103/PhysRevA.55.900). Physical Review A 55,
900--911, 1997.

[19] S. Gurevich, R. Hadani, and R. Howe. [*Quadratic Reciprocity and the
Sign of the Gauss Sum via the Finite Weil
Representation*](https://arxiv.org/abs/0808.2447). International Mathematics
Research Notices 2010(19), 3729--3745, 2010.

[20] H. Fattal, T. S. Cubitt, Y. Yamamoto, S. Bravyi, and I. L. Chuang.
*Entanglement in the Stabilizer Formalism*. arXiv:quant-ph/0406168, 2004.

[21] F. Pastawski, B. Yoshida, D. Harlow, and J. Preskill. *Holographic
Quantum Error-Correcting Codes: Toy Models for the Bulk/Boundary
Correspondence*. Journal of High Energy Physics 2015(6), 149, 2015.
