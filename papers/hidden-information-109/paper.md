---
title: "109 and a Mathematics of Hidden Information: Filtered Visibility, CRT Observability, and Arithmetic Localization"
type: research-paper
status: draft
date: 2026-11-24
updated: 2026-12-08
author: Jacob Hollenbeck
tags: [number-theory, filtered-algebras, crt, semiprimes, cyclotomic-fields, algebraic-k-theory, hidden-information]
---

# 109 and a Mathematics of Hidden Information

**Filtered Visibility, CRT Observability, and Arithmetic Localization**

Jacob Hollenbeck

*November 24, 2026*

## Abstract

Several elementary structures meet at the prime 109: the multiplicative group
$\mathbb F_{109}^{\times}$ has order 108; the primitive cubic roots of
$T^3=-2$ and the primitive roots of the golden polynomial are characters of
that same group; a radix-six fold simultaneously erases three base-six address
digits modulo 108 and multiplies values by $-2$ modulo 109; Fibonacci return
times form a 109-adic ladder; a conductor-108 cyclotomic prime orbit is the
full primitive residue orbit; and the tame kernel of
$\mathbb Q(\sqrt{109})$ has order 108. Treated as a list, these facts invite
post hoc numerology. We instead give them a common mathematical organization.

We define a **cyclic filtered resonance datum**: an infinite cyclic source acts
on compatible filtered carriers, while declared consumers read quotients,
graded pieces, local supports, or localization boundaries. We prove a filtered
visibility theorem characterizing exactly when a coarse jet observer loses a
state and the higher quotient in which it is recovered. For polynomial folds
we prove an exact kernel formula, including repeated-root depth. We then define
a CRT observability framework for $N=pq$ in which unequal recurrence clocks,
equal-clock signed factor relations, independent root axes, and unequal lift
depths are four consumers of the same local product decomposition.

The global join is explicit. In $A=\mathbb Q(\beta)$ with
$\beta^2+\beta-1=0$, the prime element $11-12\beta$ has norm 109, and the
Steinberg symbol $\{11-12\beta,\beta\}$ has sole nontrivial finite tame
boundary $11\in\mathbb F_{109}^{\times}$. This boundary reconstructs the
golden root, fold radix, and order-nine phase. Quillen localization over
$\mathbb Q(\sqrt{109})$, together with Birch--Tate, makes the fiber above that
boundary word a torsor under a tame kernel of order 108. Finally, the exact
class numbers $h^-=19$, $h^+=1$ for $\mathbb Q(\zeta_{108})$ and
Stickelberger annihilation force a unique odd mod-19 Galois character; it is
surjective with kernel $\{1,53\}$. Consequently every nonprincipal completely
split prime orbit visits all 18 nonzero ideal classes exactly twice.

The result is not a new generic factoring algorithm. We determine the remaining
group-structure question exactly:
$K_2(\mathcal O_{\mathbb Q(\sqrt{109})})\cong C_2\times C_{54}$, whereas
$\mathbb F_{109}^{\times}\cong C_{108}$. Thus the equally sized groups are not
even abstractly isomorphic. We also prove an acquisition barrier for the
factoring panels: every successful witness is a polynomial-time factor
certificate, so a generic efficient procedure that acquires such witnesses
from $N$ alone would itself be a generic factoring algorithm. We do instantiate
one support consumer without factor input: powering the golden matrix by a
smooth exponent. It gives complementary finite-range coverage to Pollard
$p-1$, but is exactly the fixed-$P=3$ Lucas--Williams $p+1$ method, not a new
asymptotic speedup. Within those exact boundaries, 109 is a fully worked
specimen of a general principle: information annihilated by one observer may
remain exact in a deeper filtration, another CRT axis, or a global localization
fiber. We extend the specimen with four general theorems: a complete
direct-fold parameterization, an exact signature-collision law for acquisition
portfolios, a residue-anchored reciprocity fiber with an obstruction to direct
restriction into the compositum, and a colon-ideal theorem for intersecting
filtrations. Three
executable prototypes realize selective-visibility coding, joint-axis sensing,
and structured-factor screening. Over the 109-adic base, the norm-residue map,
Kato residue, and Teichmüller lift refine the global span to a single derived
étale pullback. Rees complexes identify spectral recovery pages, while sharp
109-adic noise and nonlinear inverse theorems extend visibility from exact
linear observers to robust analytic channels. The canonical unit decomposition
reveals 54 as the first hidden principal digit and produces an
inertia-corrected $C_2\times C_{54}$ phase carrier. Finally, the global
$C_{19}$ class group becomes a Stickelberger coefficient line over the torsor
of primitive base-109 phases. The final global construction glues the golden,
balanced, and cyclotomic integer rings at their selected
$\mathbb F_{109}$-point. Its coarse Picard group is exactly $C_{19}$, while
the framed primitive-phase localization family is controlled by a canonical
secondary class $\varepsilon_{109}\in C_2\times C_{54}$. This class
classifies the extension of the visible $C_{108}$ by the hidden tame kernel.
Restriction from $\mathbb Q$ and the two real Hilbert symbols prove
$\varepsilon_{109}=0$. An order-108 Steinberg symbol gives an explicit
section. The resulting primitive-phase descent gives a torsor under
$(C_2\times C_{54})\times C_{19}$ of cardinality $2052$. The available
global consumers determine its 2-primary section but leave a residual
$C_{27}$ canonicality defect. We compute the underlying Land--Tamme correction
carrier, whose positive Tor dimensions are $6\cdot2^{i-1}$; prove multi-axis
secondary flatness; give a non-split arithmetic control; and replace the last
class-number table input by an executable exact certificate for
$\operatorname{Cl}(\mathbb Q(\zeta_{108}))=C_{19}$. Finally, the correction
$E_1$-ring is identified with the suspended path algebra of the complete
three-vertex quiver. Its full $K$-theory is expressed by a convergent
cyclic-word tower, its 3-primary groups are computed exactly, and a no-go
theorem proves that correction $K$-theory cannot select among the residual 27
sections.

## 1. Introduction

The phrase *hidden information* is often used informally. A value vanishes, a
symmetry collapses several states, or a coarse measurement returns the same
answer on different inputs; one then says that the missing information is
"somewhere deeper." That language becomes mathematics only after four things
are named:

1. the state space and the action that moves states;
2. the observer that identifies them;
3. the kernel created by that observer; and
4. a higher-order consumer that recovers the identified state.

The prime 109 is a useful test case because the same size, 108, appears in
several systems with enough extra structure to distinguish a mechanism from a
cardinality coincidence. Write

$$
G=\mathbb F_{109}^{\times}=\langle6\rangle\cong C_{108}.
$$

The cubic fold roots, golden roots, subgroup clocks, residue characters, and
conductor-108 evaluation points can all be expressed as powers of the same
generator. More importantly, their writers and consumers can be made to
commute. The central example is

$$
6^3\equiv0\pmod{108},
\qquad
6^3\equiv-2\pmod{109}.
$$

Moving three radix-six digits is invisible to a 108-address consumer while it
acts nontrivially on a value carrier. This is a map between declared systems,
not just two formulas containing 108.

The paper makes four contributions.

**First, a natural object.** Section 2 replaces a checklist of properties with
a commuting datum: one cyclic source acts on compatible filtered carriers;
writer maps distribute its state; observers read specified quotients or graded
pieces. A rigidity theorem shows that the direct cubic/quadratic fold family,
with its natural compatibility, selects $(6,18,109)$.

**Second, an exact visibility ladder.** Section 3 proves that multiplication by
$t^s$ times a unit shifts the associated graded by exactly $s$. The theorem
identifies the kernel of every truncated observer and the first quotient that
recovers the hidden coefficient. An exact polynomial-GCD theorem specializes
this to repeated-root folds.

**Third, a semiprime theory.** Section 4 treats $\mathbb Z/N\mathbb Z$ as the
product of its local factors. Support, signed factor parameters, root axes, and
valuation depth become four observer types. Each yields an exact factor
certificate when the supplied witness differs locally. This unifies several
mechanisms without claiming that the witness is cheaply discoverable for a
generic semiprime. A fixed golden-matrix support search is then run from $N$
alone and identified with the classical Williams $p+1$ method.

**Fourth, a global explanation.** Sections 5 and 6 construct an explicit
Steinberg symbol, its tame boundary, a balanced localization fiber, and the
conductor-108 class-group character. The answer is a span through the common
residue field rather than an isomorphism between unrelated groups; in fact, we
determine the tame kernel as $C_2\times C_{54}$ and prove that such an
isomorphism is impossible.

Sections 10--20 then carry the specimen into a general program: they classify
the full direct-fold family, prove an exact acquisition-distribution theorem,
join the global span into a residue-anchored reciprocity fiber, extend
visibility to arbitrary ideals and intersecting filtrations, and instantiate
three native applications. The 109-adic refinement supplies a common étale
residue complex, spectral recovery, and robust nonlinear channels. The
reciprocity construction also proves why directly
restricting the golden symbol to the common field cannot preserve its phase:
ramification squares that phase and lowers its order from 108 to 54.
The last construction replaces the remaining global span by a three-branch
arithmetic star. Its coarse Picard group retains the actual cyclotomic class
group, and its localization extension retains the full tame-kernel translation
group. We identify the obstruction to descent by scalar multiplication,
prove it vanishes at 109, and give an explicit global lift of the primitive
phase. Section 21 separates existence from canonicality, computes the derived
correction carrier, proves the multi-axis extension theorem, exhibits a
non-flat arithmetic control, and closes the $C_{19}$ class-number input with
an exact executable certificate. Section 22 determines the correction
multiplication and $K$-theory and proves that this route contains no new
3-primary selector.

The distinction between proof and computation is maintained throughout.
Theorems are proved symbolically. Bounded enumerations test implementations,
map nearby examples, and preserve negative instrument results. Section 7
reports those panels and their exact scope. All programs are bundled in
[`code/`](code/README.md).

### 1.1 Claim vocabulary

We use four labels.

- An **identity** is an exact symbolic equality.
- A **theorem** follows from stated hypotheses and a proof.
- A **bounded observation** is an exhaustive computation inside a declared
  finite range.
- A **working interpretation** organizes the identities, theorems, and
  observations but is not itself a priority or universality claim.

Accordingly, "fully worked specimen" means that this paper names and joins the
source, carriers, observers, kernels, lift maps, and recovery consumers for one
example. It does not claim that no earlier mathematics studied information
hidden by quotients, filtrations, localization, or symmetry.

## 2. Cyclic filtered resonance

Let $p$ be an odd prime, $L=p-1$, and $R_e=\mathbb Z/p^e\mathbb Z$. The source
is the infinite cyclic group

$$
\Gamma=\langle z\rangle\cong\mathbb Z,
$$

or its Laurent group algebra $\mathbb Z[z,z^{-1}]$. The source remains
infinite because a lift or a non-semisimple carrier may have a longer return
than its level-one reduction. The finite group $C_L$ is a common coarse phase
quotient, not the universal source at every depth.

### Definition 2.1 (cyclic filtered resonance datum)

A cyclic filtered resonance datum is a tuple

$$
\mathcal R=
(\Gamma,\{M_{\alpha,e}\},\{\rho_{\alpha,e}\},\{\pi_{\alpha,e}\},
\{F^jM_{\alpha,e}\},\{W_\alpha\},\{C_{\alpha,j}\})
$$

such that:

1. $\rho_{\alpha,e}:\Gamma\to\operatorname{Aut}_{R_e}(M_{\alpha,e})$
   is a compatible family of representations and the level-one action factors
   through $C_L$;
2. the lift maps
   $\pi_{\alpha,e}:M_{\alpha,e+1}\to M_{\alpha,e}$ commute with the action;
3. every filtration
   $M_{\alpha,e}=F^0\supseteq F^1\supseteq\cdots$ is action-preserving;
4. each writer $W_\alpha$ maps a common source state into a carrier and is
   equivariant;
5. each consumer $C_{\alpha,j}$ factors through a declared quotient,
   associated graded piece, local support, or boundary map.

Equivalently, for every $g\in\Gamma$, all applicable squares of the form

$$
\begin{array}{ccc}
M_{\alpha,e+1}&\xrightarrow{\rho_{\alpha,e+1}(g)}&M_{\alpha,e+1}\\
\downarrow\pi_{\alpha,e}&&\downarrow\pi_{\alpha,e}\\
M_{\alpha,e}&\xrightarrow{\rho_{\alpha,e}(g)}&M_{\alpha,e}
\end{array}
$$

and

$$
\begin{array}{ccc}
M_{\alpha,e}&\xrightarrow{\rho_{\alpha,e}(g)}&M_{\alpha,e}\\
\downarrow C_{\alpha,j}&&\downarrow C_{\alpha,j}\\
Y_{\alpha,j}&\xrightarrow{\bar\rho_{\alpha,j}(g)}&Y_{\alpha,j}
\end{array}
$$

commute.

This definition prevents a common failure mode: two quantities are not one
"phase" merely because their periods agree. They belong to one resonance datum
only when the source action, lift maps, writers, and observers are specified
and compatible.

### 2.1 The 109 datum

At level one, use the carriers

$$
M_{\mathrm{fold}}=\mathbb F_{109}[T]/(T^3+2),
\qquad
M_{\mathrm{gold}}=\mathbb F_{109}[X]/(X^2-X-1),
$$

together with the address clock $\mathbb Z/108\mathbb Z$, the lift tower
$\mathbb Z/109^e\mathbb Z$, and jet blocks $\mathbb F_{109}[t]/(t^m)$.
The selected fold radix is $B=6$. Its cubic value is $-2$, while its cubic
address displacement is zero:

$$
B^3=-2\quad\text{in }\mathbb F_{109},
\qquad
B^3=0\quad\text{in }\mathbb Z/108\mathbb Z.
$$

The primitive phases used by the consumers are:

| Consumer | Values | exponents of $6$ |
|---|---:|---:|
| cubic fold $T^3=-2$ | $6,51,52$ | $1,37,73$ |
| golden roots $X^2-X-1$ | $11,99$ | $83,79$ |
| quarter turn | $6^{27}$ | $27$ |
| third turn | $6^{36}$ | $36$ |
| inversion | $6^{54}=-1$ | $54$ |
| full return | $6^{108}=1$ | $108$ |

The last four rows form the order chain $4,3,2,1$. Point evaluation, a Hasse
coefficient, a gap difference, a $p$-adic quotient, and a CRT GCD remain
distinct consumers even when they receive states from the same source.

```mermaid
flowchart LR
  S["cyclic source Γ; coarse phase C₁₀₈"] --> F["cubic fold carrier"]
  S --> G["golden carrier"]
  S --> A["address clock"]
  S --> J["Hasse jet tower"]
  S --> P["109-adic lift tower"]
  F --> D["gap consumer"]
  G --> D
  A --> Q["suffix consumer"]
  J --> H["derivative consumer"]
  P --> L["lift-depth consumer"]
```

### Theorem 2.2 (rigidity in the direct-fold family)

Suppose positive integer radices $B_3,B_2$ and a prime $p$ satisfy

$$
p=1+\frac{B_3^3}{2}=1+\frac{B_2^2}{3}
$$

and the shared-phase compatibility

$$
B_3B_2\equiv-1\pmod p.
$$

Then

$$
(B_3,B_2,p)=(6,18,109).
$$

**Proof.** From $3B_3^3=2B_2^2$, comparison of prime valuations gives all
positive integral solutions in the form

$$
B_3=6t^2,
\qquad
B_2=18t^3,
\qquad
p=1+108t^6
$$

for $t\ge1$. But

$$
B_3B_2=108t^5\le108t^6=p-1.
$$

The only positive integer in this interval congruent to $-1$ modulo $p$ is
$p-1$. Thus $108t^5=108t^6$, hence $t=1$. ∎

The theorem is deliberately bounded to the direct-fold family. It supplies a
natural uniqueness statement because every hypothesis belongs to the commuting
object; no unrelated property is appended after selecting 109.

## 3. The visibility ladder

The common local mechanism is a filtration shift.

### Theorem 3.1 (filtered visibility)

Let $0\le r<m$ and $s\ge0$. Let

$$
A=K[t]/(t^m),
\qquad
F^jA=t^jA,
$$

and let $O_r:A\to A/F^{r+1}A$ retain the jet through degree $r$. Suppose

$$
P=t^su,
\qquad u(0)\ne0.
$$

For multiplication $m_P(x)=Px$,

$$
\ker(O_r\circ m_P)=
\begin{cases}
A,&r<s,\\[3pt]
F^{r+1-s}A,&r\ge s.
\end{cases}
$$

Moreover,

$$
\operatorname{gr}^j(m_P):\operatorname{gr}^j(A)
\longrightarrow\operatorname{gr}^{j+s}(A)
$$

is multiplication by the nonzero scalar $u(0)$. A state whose first nonzero
coordinate is at depth $j$ is invisible through depth $j+s-1$, becomes exactly
recoverable at depth $j+s$, and is destroyed only if $j+s\ge m$.

**Proof.** Multiplication by the unit $u$ preserves every filtration level and
acts by $u(0)$ on each one-dimensional graded piece. Multiplication by $t^s$
sends $F^j/F^{j+1}$ to $F^{j+s}/F^{j+s+1}$. The composite is visible to
$O_r$ precisely when $j+s\le r$. Therefore all inputs of order at least
$r+1-s$ lie in the kernel when $r\ge s$, while for $r<s$ every product begins
beyond the retained jet. The associated-graded statement also gives the exact
inverse scalar at the first visible depth. ∎

The same argument holds in a discrete valuation ring with $F^j=p^jR$.
Jet depth and $p$-adic depth are therefore instances of the same theorem.

### Theorem 3.2 (exact fold visibility)

Let

$$
A_h=\mathbb F_p[T]/((T^n-a)^h),
$$

where $p\nmid2na$. Let $D_g$ be multiplication by $1-T^{2g}$, and put

$$
d=\gcd(n,2g),
\qquad
q=\frac{2g}{d}.
$$

Then

$$
\dim_{\mathbb F_p}\ker D_g=
\begin{cases}
d\min\!\left(h,p^{v_p(g)}\right),&a^q=1\pmod p,\\[4pt]
0,&a^q\ne1\pmod p.
\end{cases}
$$

**Proof.** For a monic carrier polynomial $F$ and multiplier $Q$, the kernel
of multiplication by $Q$ in $\mathbb F_p[T]/(F)$ has dimension
$\deg\gcd(F,Q)$. Indeed, if $F=DF_1$, $Q=DQ_1$, and
$\gcd(F_1,Q_1)=1$, then $F\mid Qx$ exactly when $F_1\mid x$.

A common root of $T^n=a$ and $T^{2g}=1$ exists exactly when $a^q=1$; when it
exists there are $d$ common roots because $p\nmid n$. In characteristic $p$,

$$
T^{2g}-1=
\left(T^{2g/p^{v_p(g)}}-1\right)^{p^{v_p(g)}}.
$$

Thus each common root occurs in the multiplier with multiplicity
$p^{v_p(g)}$, capped at $h$ by the carrier. Multiplying the number of common
roots by the capped multiplicity proves the formula. ∎

### 3.1 Complete invisibility at 109

Take $p=109$, $n=3$, $a=-2$, and $h=109$. At gap $g=54$,

$$
d=\gcd(3,108)=3,
\qquad
v_{109}(54)=0,
$$

so only three of the 327 carrier dimensions lie in the kernel. At

$$
g=54\cdot109=5{,}886,
$$

the common-root multiplicity becomes 109 and all 327 dimensions disappear
from the gap observer. The calculation is intrinsic to the nonsplit algebra;
one need not diagonalize the fold first.

### Proposition 3.3 (point values lift to Hasse jets)

Let a length-$L$ signal have polynomial $S_L(X)$. Repeating it $p$ times in
characteristic $p$ gives

$$
S_{pL}(X)=S_L(X)(X^L-1)^{p-1}.
$$

Near a simple $L$th root $\alpha$, write $X=\alpha+t$. Then
$X^L-1=t u(t)$ with $u(0)\ne0$. By Theorem 3.1, the repeat operation shifts
the leading visible coefficient by $p-1$: all lower Hasse coefficients vanish,
while degree $p-1$ recovers the original amplitude up to the known unit
$u(0)^{p-1}$.

For $p=109$ and $L=108$, the original amplitudes move exactly to jet degree
108. The information has not vanished; the declared point observer is too
coarse.

### 3.2 A Fibonacci lift ladder

The rank of apparition of 109 in the Fibonacci sequence is 27 and
$v_{109}(F_{27})=1$. The standard Lucas-sequence lifting law gives [5]

$$
v_{109}(F_m)=
\begin{cases}
0,&27\nmid m,\\[3pt]
1+v_{109}(m/27),&27\mid m.
\end{cases}
$$

Consequently the first four levels have valuations $1,2,3,4$ at indices
$27$, $27\cdot109$, $27\cdot109^2$, and $27\cdot109^3$. Each additional
$109$-adic digit delays visibility by a factor of 109.

## 4. CRT observability for semiprimes

Let $N=pq$ be squarefree. For the Fibonacci-matrix clock statements below,
assume additionally that $p$ and $q$ are odd and different from 5, so the
matrix is semisimple over the relevant quadratic extensions. The Chinese
remainder theorem gives

$$
R_N=\mathbb Z/N\mathbb Z
\cong\mathbb F_p\times\mathbb F_q.
$$

For an integer or operator-entry witness $w$, define its local depth profile

$$
\delta_N(w)=(v_p(w),v_q(w)).
$$

The first GCD observer reads support:

$$
O_1(w)=\gcd(N,w)
=\prod_{r\in\{p,q\}:v_r(w)\ge1}r.
$$

If $N\mid w$, the next observer reads depth two:

$$
O_2(w)=\gcd\!\left(N,\frac{w}{N}\right)
=\prod_{r\in\{p,q\}:v_r(w)\ge2}r.
$$

These are the first two rungs of a valuation observer ladder. Support is not
the only available local coordinate, however. A factor can also become visible
through an unequal parameter or an independent root direction. The following
four propositions give a common CRT framework.

### Proposition 4.1 (unequal clocks split support)

Let

$$
S=\begin{pmatrix}1&1\\1&2\end{pmatrix}
$$

and let $h_p,h_q$ be its exact orders modulo $p,q$. Since
$\operatorname{Tr}(S^k)=L_{2k}$, the witness

$$
G_N(k)=\gcd(N,L_{2k}-2)
$$

contains precisely the factors whose local clocks divide $k$. Indeed,
$S$ has determinant one and discriminant 5; under the stated restriction it is
semisimple, so trace 2 is equivalent to both eigenvalues being 1 and hence to
$S^k=I$.

Let $H=\operatorname{lcm}(h_p,h_q)$. If $h_p\ne h_q$, choose a prime
$\ell$ whose valuation differs between the two orders and put $k=H/\ell$.
Then exactly one local order divides $k$, so $G_N(k)$ is a proper factor.

The proposition is a decoder theorem: a supplied exact composite clock yields
a factor. It does not say that $H$ can be found more cheaply than factoring a
generic $N$.

### Proposition 4.2 (equal clocks reveal signed factor parameters)

Suppose $h_p=h_q=h$. Let

$$
\epsilon_p=\left(\frac5p\right),
\qquad
\epsilon_q=\left(\frac5q\right),
\qquad
e=\epsilon_p\epsilon_q,
$$

and define

$$
T=\epsilon_qp+\epsilon_pq.
$$

Because $h\mid p-\epsilon_p$ and $h\mid q-\epsilon_q$,

$$
N+e-T=(p-\epsilon_p)(q-\epsilon_q),
$$

so

$$
\boxed{T\equiv N+e\pmod{h^2}.}
$$

Once the correct integer lift of $T$ is selected, the signed factors are the
roots of

$$
X^2-TX+eN.
$$

Their absolute values are $p$ and $q$. Parities of
$(p-\epsilon_p)/h$ and $(q-\epsilon_q)/h$ strengthen the modulus to $4h^2$
for two split factors and $2h^2$ in the other cases, often making the centered
lift unique.

For $N=53\cdot109$ the local clocks both equal 54, so the support observer
cannot split them. The factor-parameter observer gives
$T=53-109=-56$, which recovers both factors from the quadratic.

### Proposition 4.3 (independent root axes split a direction)

Let $\ell$ be prime and suppose both $p$ and $q$ support nontrivial
$\ell$th roots of unity. Then

$$
\mu_\ell(R_N)
\cong\mu_\ell(\mathbb F_p)\times\mu_\ell(\mathbb F_q)
\cong C_\ell\times C_\ell.
$$

Given independent generators $u,v$, the $\ell+1$ projective directions

$$
v,
\qquad
uv^j\quad(j\in\mathbb F_\ell)
$$

include a direction equal to 1 at exactly one local factor. For that direction
$d$, $\gcd(N,d-1)$ is a proper factor.

**Proof.** Regard the root group as the two-dimensional vector space
$\mathbb F_\ell^2$. The local-coordinate kernels are two distinct
one-dimensional subspaces. The projective line lists every such direction, so
one of the displayed directions lies in either coordinate kernel but not both.
∎

Again, this is an efficiently checkable certificate after independent roots
are supplied. Their acquisition from an unfactored generic modulus remains a
separate problem.

### Proposition 4.4 (unequal lifts split depth)

If $w$ satisfies $\delta_N(w)=(2,1)$, then

$$
\gcd(N,w)=N,
\qquad
\gcd\!\left(N,\frac{w}{N}\right)=p.
$$

Thus a first-order observer can report complete return while a second-order
observer separates the factors.

For the matrix return $S^H-I$, the trace is a poor first-order instrument:
determinant one makes $\lambda+\lambda^{-1}-2$ quadratic near
$\lambda=1$. An off-diagonal entry retains the linear lift obstruction. For
$N=109\cdot653$ and $H=5{,}886$, this second-depth matrix entry recovers 109.
The decimal identity

$$
10^9+8=2^3\cdot3^2\cdot7\cdot109^2\cdot167
$$

provides another exact example. With $N=109\cdot167$,

$$
\gcd\!\left(N,\frac{10^9+8}{N}\right)=109.
$$

### 4.1 Unified interpretation

The propositions differ in what the local product records:

| CRT observer | Local data | What separates the factors |
|---|---|---|
| support | whether a return vanishes | unequal clock divisibility |
| parameter | signed local factor contribution | a lift of $T$ modulo $h^2$ or its parity refinement |
| axis | a coordinate in $C_\ell^2$ | a projective root direction |
| depth | valuation of a vanishing witness | unequal lift multiplicity |

The general principle is:

> A factor becomes observable when an accessible witness has unequal local
> support, unequal factor parameters, an independent axis direction, or unequal
> lift depth.

This is a theory of observability given witnesses. It is not a generic fast
factoring algorithm. Its plausible algorithmic use is diagnostic: moduli built
from recurrence-friendly, smooth, root-rich, or deliberately resonant factors
may expose several correlated witness surfaces.

### Proposition 4.5 (witness-acquisition barrier)

For each of Propositions 4.1--4.4, call a witness *successful* when the stated
decoder returns a divisor $d$ with $1<d<N$. Let $\mathcal A$ be an algorithm
that, from a squarefree semiprime $N$ alone, produces a successful clock,
factor-parameter, root-axis, or lift-depth witness with probability at least
$\varepsilon(N)$. If $\mathcal A$ runs in expected time $T(N)$ and emits a
witness of polynomial bit length, then $N$ can be factored in expected time

$$
O\!\left(\frac{T(N)+\operatorname{poly}(\log N)}{\varepsilon(N)}\right).
$$

**Proof.** Run $\mathcal A$, apply the corresponding decoder, and verify that
the returned integer is a proper divisor. Matrix powering, modular arithmetic,
integer square roots, and Euclidean GCDs are polynomial in the input and witness
bit lengths. Repeat after an unsuccessful output. The expected number of trials
is at most $1/\varepsilon(N)$. ∎

This proposition does not prove that fast acquisition is impossible. It locates
the entire unresolved complexity in one place: any generic polynomial-time
acquisition method with nonnegligible success probability *is already* a
generic randomized polynomial-time factoring algorithm. For the clock arm this
is consistent with the classical order-finding reduction: the exact order of a
random unit suffices, with efficient post-processing, to factor with high
probability [10]. The fixed Fibonacci matrix used here is a specialized order
source, not a way around order acquisition.

The bounded census in Section 7 supplies $p$ and $q$ before constructing local
orders, root bases, and lift profiles. It therefore certifies the decoders and
their prevalence, not an $N$-only acquisition algorithm. This distinction is
now recorded in the machine-readable result.

### 4.2 An $N$-only support search and its classical identity

There is one immediate way to search the support arm without knowing the
factors. Put

$$
S=\begin{pmatrix}1&1\\1&2\end{pmatrix},
\qquad
M_B=\operatorname{lcm}(1,2,\ldots,B),
$$

compute $S^{M_B}$ modulo $N$, and take the GCD of $N$ with all four entries of
$S^{M_B}-I$. This procedure receives only $N$ and $B$.

### Proposition 4.6 (smooth golden-clock factorer)

Let $N=pq$ for distinct primes and let

$$
D_B(N)=\gcd\bigl(N,(S^{M_B}-I)_{11},(S^{M_B}-I)_{12},
(S^{M_B}-I)_{21},(S^{M_B}-I)_{22}\bigr).
$$

Then

$$
D_B(N)=\prod_{r\in\{p,q\}:\,\operatorname{ord}_r(S)\mid M_B}r.
$$

In particular, $D_B(N)$ is a proper factor exactly when the two local return
predicates differ.

**Proof.** A prime $r\mid N$ divides every entry of $S^{M_B}-I$ exactly when
$S^{M_B}=I$ in $\operatorname{GL}_2(\mathbb F_r)$, equivalently when
$\operatorname{ord}_r(S)\mid M_B$. The Chinese remainder theorem combines the
two local predicates independently, and squarefreeness of $N$ gives the stated
product. ∎

This is a genuine $N$-only acquisition routine, but not a new one. The
characteristic polynomial of $S$ is

$$
X^2-3X+1,
$$

with discriminant 5. Proposition 4.6 is the matrix realization of the
fixed-parameter $P=3$, $Q=1$ Lucas method, hence a stage-one Williams $p+1$
method [11]. Pollard's $p-1$ method is the corresponding split-torus control
[12]. The two methods sample different local clocks, so a portfolio can cover
more inputs even though neither changes the generic complexity boundary.

The exact census for $7\le p<q<5{,}000$ contains 221,445 semiprimes. The table
reports proper-factor rates for the golden clock, base-2 Pollard $p-1$ with the
same $M_B$, and their union. The final two columns count successes unique to
one arm.

| $B$ | golden $p+1$ | Pollard $p-1$ | union | golden only | Pollard only |
|---:|---:|---:|---:|---:|---:|
| 5  | 1.49% | 2.67% | 2.98% | 676 | 3,284 |
| 7  | 4.12% | 5.55% | 6.75% | 2,662 | 5,827 |
| 11 | 12.88% | 13.91% | 18.78% | 10,792 | 13,072 |
| 17 | 24.50% | 26.19% | 36.15% | 22,072 | 25,816 |
| 29 | 41.10% | 41.85% | 55.68% | 30,636 | 32,292 |
| 43 | 47.93% | 47.80% | 65.98% | 40,272 | 39,992 |
| 71 | 49.82% | 49.99% | 69.51% | 43,242 | 43,622 |

At $B=29$, among the 665 pairs containing 109, the golden arm factors 474,
Pollard factors 468, and their union factors 528. Success for a fixed input
need not be monotone in $B$: after the second local clock also divides $M_B$,
the GCD changes from a proper factor to $N$. The optimized census uses known
$p,q$ only to tabulate these local predicates. The actual $N$-only routines
were independently run on every one of the 1,711 prime pairs below 300 for
each of the seven bounds, giving 11,977 pair-bound validations with no
disagreement.

Thus the search closes an implementation gap but not the generic-speedup
boundary. It proves that the observability framework contains a working
classical factorer and explains its complementarity. A new generic result
would still require a witness distribution or acquisition strategy beyond the
known smooth-order regime.

## 5. The global localization bridge

The local systems become a global arithmetic construction through a resultant
and a tame symbol.

### 5.1 Elimination and a prime element

Let

$$
f(x)=x^2+x-1,
\qquad
Q(x)=x^6-2x^3+4.
$$

Direct elimination gives

$$
\operatorname{Res}(f,Q)=109,
\qquad
Q(x)\equiv11-12x\pmod{f(x)}.
$$

Let $A=\mathbb Q(\beta)$ with $\beta^2+\beta-1=0$. Its ring of integers is
$\mathbb Z[\beta]$ and

$$
Q(\beta)=11-12\beta.
$$

Since $\beta+\beta'=-1$ and $\beta\beta'=-1$,

$$
N_{A/\mathbb Q}(11-12\beta)
=11^2-11(-12)-(-12)^2
=109.
$$

Therefore $\pi=11-12\beta$ is a prime element. At $P=(\pi)$,

$$
\bar\beta=\frac{11}{12}=10\pmod{109}.
$$

### 5.2 The explicit boundary writer

Consider the Steinberg symbol

$$
\xi=\{\pi,\beta\}
=\{11-12\beta,\beta\}
\in K_2(A).
$$

For a discrete valuation $v$, the tame boundary is [1, III.6; 4]

$$
\partial_v\{a,b\}
=(-1)^{v(a)v(b)}
\frac{a^{v(b)}}{b^{v(a)}}\pmod v.
$$

The element $\beta$ is a global unit. Hence every finite boundary of $\xi$ is
1 except at $P$, where

$$
\boxed{\partial_P\xi=\bar\beta^{-1}=11
\in\mathbb F_{109}^{\times}.}
$$

Writing $u=11$, this single residue value reconstructs the declared local
consumers:

$$
b=u^{-1}=10,
\qquad
B=\frac{u^2}{2}=6,
\qquad
\rho=\frac bB=38.
$$

They satisfy

$$
u^2-u-1=0,
\quad
B^3=-2,
\quad
\operatorname{ord}(u)=\operatorname{ord}(B)=108,
\quad
\operatorname{ord}(\rho)=9.
$$

Thus the global writer is explicit: the cubic phase polynomial supplies the
prime element, the golden unit supplies the second symbol entry, and the tame
boundary emits the primitive phase from which the golden and fold consumers
are derived.

```mermaid
flowchart LR
  X["{11−12β, β} in K₂(Q(√5))"] -->|"tame boundary"| U["11 in 𝔽₁₀₉×"]
  U --> G["golden roots 11 and 10"]
  U --> F["fold radix 6; phase 38"]
  U --> C["cyclotomic evaluation prime"]
  T["K₂(O_Q(√109)); 108 translations"] --> Y["boundary fiber Xᵤ"]
  Y -->|"common boundary word"| U
```

The construction also discriminates a cardinality control. The field
$\mathbb Q(\sqrt{197})$ has its own tame-kernel order match, but 197 does not
divide $N_{A/\mathbb Q}(Q(\beta))=109$. It receives no boundary from this
golden/cubic symbol.

### Theorem 5.1 (localization visibility)

Let $R$ be a Dedekind domain with fraction field $F$. Suppose $P=(\pi)$ is a
principal prime and $\epsilon\in R^\times$. Then

$$
\xi_{\pi,\epsilon}=\{\pi,\epsilon\}\in K_2(F)
$$

has boundary $\epsilon^{-1}\bmod P$ at $P$ and boundary 1 at every other
finite prime.

If $R$ is the ring of integers of a number field, Quillen localization gives
the short exact sequence [1, III.6.5; 3]

$$
0\longrightarrow K_2(R)
\longrightarrow K_2(F)
\xrightarrow{\oplus_v\partial_v}
\bigoplus_v k(v)^\times
\longrightarrow0.
$$

Consequently every finitely supported boundary word has a nonempty lift fiber,
and each fiber is a torsor under $K_2(R)$. When $K_2(R)$ is finite, the
complete boundary observer identifies exactly $|K_2(R)|$ global states.

**Proof.** The first statement follows immediately from the tame-symbol
formula: $v_P(\pi)=1$, all other finite valuations of $\pi$ vanish, and
$\epsilon$ is a unit everywhere. The second statement is the localization
sequence for a Dedekind domain. Quillen's computation gives
$K_2(k(v))=0$ for the finite residue fields, so the left map is injective. For
a ring of integers the relevant unit map is injective and the
Bass--Milnor--Serre theorem gives $SK_1(R)=0$, yielding the displayed short
exact segment. Fibers
of a surjective homomorphism are cosets of its kernel, hence torsors under
$K_2(R)$. ∎

### Definition 5.2 (balanced localization datum)

A pair $(R,P)$ is balanced when $K_2(R)$ is finite and

$$
|K_2(R)|=|k(P)^\times|.
$$

The residue field provides the visible phase alphabet; $K_2(R)$ is the hidden
translation group in every complete boundary fiber. Balance asserts equal
cardinality, not a canonical isomorphism.

### Corollary 5.3 (the balanced fiber at 109)

Let $K=\mathbb Q(\sqrt{109})$. Its ramified prime
$\mathfrak p=(\sqrt{109})$ has residue field $\mathbb F_{109}$. For the
quadratic character $\chi_{109}$, exact Bernoulli summation gives

$$
B_{2,\chi}=108,
\qquad
L(-1,\chi_{109})=-54,
\qquad
\zeta_K(-1)=\frac92.
$$

Birch--Tate is a theorem for this real abelian field [1, VI.8.6--8.8]. With
$w_2(K)=24$,

$$
|K_2(\mathcal O_K)|
=w_2(K)|\zeta_K(-1)|
=24\cdot\frac92
=108.
$$

Let $e_u$ be the boundary word with coordinate $u=11$ at $\mathfrak p$ and 1
elsewhere. The fiber

$$
X_u=\partial^{-1}(e_u)
$$

is a natural torsor with

$$
\boxed{|X_u|=108=|\mathbb F_{109}^{\times}|.}
$$

This is the precise $K_2$ statement. A complete tame-boundary observer sees
one word while conflating 108 global lifts. No identification of
$K_2(\mathcal O_K)$ with the cyclic residue group is asserted or needed.

### Theorem 5.4 (the balanced groups are not isomorphic)

For $K=\mathbb Q(\sqrt{109})$,

$$
K_2(\mathcal O_K)\cong C_2\times C_{54},
$$

whereas

$$
k(\mathfrak p)^\times=\mathbb F_{109}^{\times}\cong C_{108}.
$$

In particular, no abstract—and therefore no canonical—group isomorphism exists
between the tame kernel and the residue group.

**Proof.** Corollary 5.3 gives total order 108. Since the discriminant 109 is a
single prime congruent to 5 modulo 8, Deng and Li's 2-primary structure theorem
applies with $n=1$ and gives [8, Thm. 3(1)]

$$
K_2(\mathcal O_K)(2)\cong C_2\times C_2.
$$

For the odd part, Browkin's rank theorem states that, because
$109\not\equiv-3\pmod9$, the 3-rank of $K_2(\mathcal O_K)$ equals the 3-rank
of the class group of

$$
E_3=\mathbb Q(\sqrt{-3\cdot109})=\mathbb Q(\sqrt{-327})
$$

[9, Thm. 5.6]. Exact reduction of primitive positive-definite binary quadratic
forms of discriminant $-327$ gives 12 reduced classes. Hence the 3-Sylow of
$\operatorname{Cl}(E_3)$ has order 3 and rank one. The 3-primary part of the
tame kernel also has rank one; since its order is $27$, it is $C_{27}$.
Therefore

$$
K_2(\mathcal O_K)
\cong C_2\times C_2\times C_{27}
\cong C_2\times C_{54}.
$$

The residue-field unit group is cyclic. Equivalently, the tame kernel has four
elements killed by 2, while $C_{108}$ has only two. The groups cannot be
isomorphic. ∎

This result sharpens the meaning of balance. The visible alphabet and the
hidden translation group have equal cardinality but different internal
symmetry. The torsor statement is not a cautious substitute for an undiscovered
isomorphism; it is the strongest compatible relationship of this type.

## 6. The conductor-108 class-group character

Let

$$
L=\mathbb Q(\zeta_{108}),
\qquad
G=\operatorname{Gal}(L/\mathbb Q)
\cong(\mathbb Z/108\mathbb Z)^\times.
$$

The exact two-part certificate of Theorem 21.5 gives

$$
h^-(L)=19,
\qquad
h^+(L)=1.
$$

Therefore $\operatorname{Cl}(L)$ has order 19 and is cyclic. The entire class
group lies in the minus part. This proof is executable: the real-subfield
statement is a certified degree-18 class-group computation, and the relative
statement is an exact generalized-Bernoulli product in
$\mathbb Q(\zeta_{18})$.

### Theorem 6.1 (exact Galois action)

The action of $G$ on $\operatorname{Cl}(L)\cong\mathbb F_{19}$ is a
surjective character

$$
\theta:G\longrightarrow\mathbb F_{19}^{\times}
$$

with

$$
\ker\theta=\{1,53\}.
$$

Hence every nonzero ideal class has a Galois orbit of size 18. If a prime ideal
above a completely split rational prime is nonprincipal, its 36 conjugates
visit every nonzero class exactly twice.

**Proof.** Since $19\nmid|G|=36$, Maschke's theorem applies. The order-19
class group is one-dimensional over $\mathbb F_{19}$, so its action is a
character. Because the plus class number is one, complex conjugation acts as
$-1$; the character is odd.

Stickelberger annihilation [2, Ch. 6] implies that a nonzero odd character
component must
satisfy

$$
\sum_{a\in(\mathbb Z/108\mathbb Z)^\times}
a\,\theta(a)^{-1}\equiv0\pmod{19}.
$$

The group has the explicit coordinates

$$
(\mathbb Z/108\mathbb Z)^\times
\cong(\mathbb Z/4\mathbb Z)^\times
\times(\mathbb Z/27\mathbb Z)^\times
\cong C_2\times C_{18}.
$$

Let $\epsilon_4(a)=0$ for $a\equiv1\pmod4$ and 1 otherwise, and let
$j_{27}(a)$ be defined by $a\equiv2^{j_{27}(a)}\pmod{27}$. Since 2 generates
$\mathbb F_{19}^{\times}$, all 36 characters are

$$
\theta_{s,k}(a)
=(-1)^{s\epsilon_4(a)}2^{k j_{27}(a)},
\qquad
s\in\{0,1\},\quad k\in\mathbb Z/18\mathbb Z.
$$

Exact substitution in the Stickelberger congruence leaves one odd candidate:
$(s,k)=(1,16)$. Its image contains all 18 nonzero residues and direct
evaluation gives kernel $\{1,53\}$. The orbit conclusions follow from
orbit--stabilizer. ∎

This finite exhaustion is included as
`code/cyclotomic_character_certificate.py`; it is small enough to inspect in
full and does not depend on PARI's provisional class-group computation.

### 6.1 Why 109 is the complete local clock

For every rational prime $q\equiv1\pmod{108}$, the roots of
$\Phi_{108}$ modulo $q$ have order 108. At 109,

$$
109-1=108.
$$

Therefore the 36 roots are exactly the 36 primitive elements of the full
residue-field unit group. For every larger split prime they generate only the
order-108 subgroup of a larger unit group. Thus 109 is the unique split prime
for which the conductor-108 Galois labels are simultaneously the complete
primitive-character orbit of the residue field.

The tame boundary selects an actual member of this orbit. Since

$$
11=6^{83}\pmod{109},
$$

the evaluation primes

$$
(109,\zeta_{108}-11)
\quad\text{and}\quad
(109,\zeta_{108}-6)
$$

are Galois conjugate. The residue generator emitted by the Steinberg symbol is
therefore also a concrete cyclotomic prime label.

## 7. Computational evidence

The code performs exact integer, finite-field, polynomial, and ideal arithmetic
using Python, SymPy [7], and, for the optional ideal census, PARI/GP [6].
The finite panels serve three purposes: test the formulas against independent
implementations, map the prevalence of nearby behaviors, and retain instrument
limitations. They are not used in place of the proofs above.

### 7.1 Completed runs

The first four fleet panels ran on Beast. The closure and extension panels were
then added to and rerun in the self-contained paper-local suite.

| Panel | Job | Result |
|---|---|---|
| resonance, visibility, semiprimes, $K_2$ controls | `job-bd110df588c9` | pass; 4.27 s; 68.3 MB peak RSS |
| conductor-108 class-orbit census | `job-c136b6a80705` | pass; 5.34 s; 187.8 MB peak RSS |
| explicit localization bridge | `job-04c729f21ae4` | pass; 0.70 s; 11.0 MB peak RSS |
| exact Stickelberger character certificate | `job-840ea8163e29` | pass; 1.30 s; 11.8 MB peak RSS |
| tame-kernel structure closure | paper-local exact run | pass; 12 reduced forms; invariant factors $[2,54]$ |
| $N$-only golden-clock factorer | paper-local exact run | pass; 221,445 pairs; 11,977 direct validations |
| direct-fold family classification | paper-local exact run | pass; 700 parameters; 100 prime members |
| acquisition signature distribution | paper-local exact run | pass; 221,445 pairs; 35 occupied cells |
| residue-anchored reciprocity fiber | paper-local exact run | pass; 108-point torsor; order-54 obstruction |
| multifiltration visibility | paper-local exact run | pass; 917 cases; zero failures |
| native application organisms | paper-local exact run | pass; three prototypes |
| 109-adic étale resonance | paper-local exact run | pass; eight digits; order-108 Teichmüller phase |
| robust spectral visibility | paper-local exact run | pass; 5,000 trials; zero certified failures |
| phase/principal/inertia decomposition | paper-local exact run | pass; ten digits; mixed descent certified |
| arithmetic resonance star | paper-local exact run | pass; 108 extension classes; eight Smith types |
| post-splitting flatness program | paper-local exact run | pass; residual $C_{27}$; Tor dimensions $6\cdot2^{i-1}$ |
| correction path algebra | paper-local exact run | pass; path multiplication; 3-primary $K$-groups; cyclic words |
| exact conductor-108 class group | paper-local exact run | pass; $h^+=1$, $h^-=19$, class group $C_{19}$ |

The main bounded observations were:

- 4,464 direct polynomial-GCD cases matched Theorem 3.2 with zero failures.
- 952 finite-field filtered maps and 272 $p$-adic products matched Theorem 3.1.
- All 221,389 unequal-clock prime pairs among the 221,445 pairs
  $7\le p<q<5{,}000$
  yielded a proper factor from the supplied exact clock.
- The parity-refined parameter consumer recovered all 56 equal-clock pairs
  below 5,000.
- All 18,144 independent ordered cubic-root bases across 378 eligible prime
  pairs below 300 supplied a proper factor direction.
- Among 13,530 prime pairs below 1,000, 148 had a proper factor at the second
  matrix-return lift depth.
- The tame-kernel cardinality equality below 20,000 occurred at 109 and 197;
  only 109 was selected by the explicit golden/cubic norm.
- Among 61 completely split rational primes below 20,000 in
  $\mathbb Q(\zeta_{108})$, 60 nonprincipal rows visited every nonzero class
  twice and the prime 17,713 was principal. No third pattern appeared.
- The independent character certificate enumerated all 36 characters and
  found the unique odd Stickelberger candidate with kernel $\{1,53\}$.
- Exact reduced-form enumeration gave
  $h(\mathbb Q(\sqrt{-327}))=12$; the 2- and 3-primary structure theorems then
  gave $K_2(\mathcal O_{\mathbb Q(\sqrt{109})})\cong C_2\times C_{54}$.
- The semiprime result now records that its local witnesses were constructed
  from supplied factors; it is a decoder census, not an acquisition benchmark.
- The $N$-only golden-clock implementation matched its CRT support prediction
  on all 11,977 directly checked pair-bound cases. At $B=71$, its union with
  base-2 Pollard $p-1$ covered 69.51% of the bounded pair population, with
  substantial unique successes in both arms.
- The full direct-fold ray had 100 prime members through $t=700$, but
  only $t=1$ satisfied the primitive shared-phase compatibility.
- Six acquisition predicates split the prime pool into 35 signature cells and
  covered 86.80% of its semiprime pairs; the best fifth arm already covered
  86.76%, exposing sharply diminishing collision reduction.
- Ordinary compositum pullback changed the phase from 11 of order 108 to 12 of
  order 54, exactly as the ramification formula predicts.
- All 917 multifiltration cases matched the colon-ideal kernel theorem, and
  the application panel recovered every declared channel and sensor state.
- Eight-digit Hensel lifts verified the golden prime valuation, the canonical
  order-108 Teichmüller phase, and the order-54 ramified restriction.
- Linear and nonlinear base-109 channels recovered all 5,000 certified cases;
  all 4,000 one-digit-too-large hostile noises changed the recovered payload.
- The golden unit split into its order-108 phase and principal unit with first
  hidden digit 54; inertia correction produced invariant factors $[2,54]$, and
  the 36 primitive phases covered every nonzero $C_{19}$ class twice.
- Exact ideal identities gave $(f,q)=(109,x-10)$, the three-branch patching
  sequence gave $\operatorname{Pic}(A_{109})=C_{19}$, and all 108 possible
  secondary localization classes fell into the eight group structures of
  Proposition 20.5. The checker verifies the residue and norm identities of
  the explicit section in Theorem 20.6 and enumerates the split descent. The
  vanishing of $\varepsilon_{109}$ follows from the proof of that theorem.
- Transfer and both real Hilbert signatures reduced the 108 sections to the
  exact residual family $C_{27}$. The correction-carrier checker matched
  dimensions $6,12,24,48,96,192,384,768$ through degree eight and verified
  the multi-axis Ext product on an independent finite example.
- The exact class-group certificate proved $h^+=1$ using the degree-18 real
  subfield and evaluated the 18-character relative product as $622592/27$,
  giving $h^-=19$ and the full class group $C_{19}$.
- The correction-algebra checker enumerated its path basis through degree
  eight, verified associative concatenation exhaustively on the low-degree
  basis, reproduced all primitive cyclic-word counts through length 12, and
  checked the exact 3-adic finite-field formula through $K_{23}$.

### 7.2 The direct PARI certificate was diagnosed, not hidden

The split-prime census uses PARI's `bnfinit`. Its ideal identities are exact
relative to the returned BNF. PARI documents that `bnfcertify(B,1)` proves the
true class group is a quotient of the provisional one; it does not supply an
independent lower bound on the class number [6].

Two bounded probes ended after five and fifteen minutes. A later reviewed run
separated certification from the orbit census and enabled progress diagnostics.
PARI exposed a prime-search bound of

$$
209{,}422{,}645{,}399{,}292.
$$

The observed progress made the direct route computationally unreasonable, so
the job was cancelled after 47 seconds. This is an instrument limitation, not
evidence against the class group.

That route is no longer part of the proof. Theorem 21.5 replaces it with two
smaller exact calculations. For the degree-18 maximal real subfield,
`bnfcertify(B,1)` certifies that the true class group is a quotient of PARI's
trivial provisional group, proving $h^+=1$. Independently, exact arithmetic in
$\mathbb Q(\zeta_{18})$ evaluates all 18 odd generalized-Bernoulli factors and
the relative class-number formula, proving $h^-=19$. The provisional
degree-36 BNF census remains an independent finite reproduction of the
predicted orbit rule, not a proof dependency.

### 7.3 Reproduction

From this paper directory:

```bash
cd code
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run_all.py --out-dir results
```

This runs the sixteen core proof-check panels. The optional PARI census is:

```bash
python run_all.py --with-classgroup --out-dir results
```

The exact class-group certificate requires PARI/GP but not `cypari2`:

```bash
python run_all.py --with-exact-classgroup-certificate --out-dir results
```

Every requested program writes a JSON record with separate checks and a final
`mechanics_status`. The orchestrator exits nonzero unless all requested
mechanics checks pass. Host-specific scheduling is not required.

## 8. What the completed example implies

The formal structure is more general than the number 109.

### 8.1 Codes with declared blindness

Theorem 3.1 suggests code designs in which a low-order observer is intentionally
blind to a payload while a specified Hasse coefficient or $p$-adic quotient
recovers it exactly. Unlike an informal claim of obfuscation, the kernel and
recovery depth are proved in advance.

### 8.2 Sensors with recovery guarantees

A sensor that records only a quotient can lose a state without destroying it.
The filtration theorem says which next derivative, lift, or graded component
must be measured. This distinguishes absence of signal from insufficient
observer depth.

### 8.3 Recurrent systems with known observability depth

The fold and Fibonacci examples show two forms of delayed visibility: a
repeated root increases algebraic multiplicity, while a $p$-adic lift increases
return time. Both can be described by how an action moves the leading nonzero
class through a filtration.

### 8.4 Structured-factor diagnostics

The CRT framework suggests a portfolio for deliberately structured moduli:
test return support, signed parameters, root directions, and lift depths rather
than treating every failed first-order GCD as a null. The theory licenses the
decoders. Whether the relevant witnesses can be acquired efficiently is an
independent algorithmic question.

### 8.5 Local transparency with global memory

At a completely split rational prime, Frobenius supplies no local obstruction,
yet the primes above it may occupy nontrivial global ideal classes. At 109 the
residue labels are maximally transparent—the complete primitive unit orbit—at
the same time that the class group and the localization fiber retain global
memory. The example makes precise how local visibility and global information
can move in opposite directions.

## 9. Resolved boundaries and remaining falsifiers

The joined account has several strict limits.

1. **The isomorphism question is resolved negatively.** The equality
   $|K_2(\mathcal O_{\mathbb Q(\sqrt{109})})|=|\mathbb F_{109}^{\times}|=108$
   is a balance statement, while Theorem 5.4 proves the groups are
   $C_2\times C_{54}$ and $C_{108}$. The torsor fiber and visible alphabet are
   the correct relationship; no abstract group isomorphism exists.
2. **The global unification is derived and residue-anchored.** The
   explicit symbol lives in
   $K_2(\mathbb Q(\sqrt5))$; the balanced hidden fiber lives over
   $\mathbb Q(\sqrt{109})$; and the cyclotomic class orbit lives over
   $\mathbb Q(\zeta_{108})$. Section 15 constructs a homotopy pullback of the
   two 109-adic étale residue complexes and identifies the cyclotomic phase by
   its canonical Teichmüller lift. Direct restriction of the golden class still
   squares the phase. Proposition 15.3 proves that the global $C_{19}$ class
   group cannot live in the local Kummer residue, so a final integral motivic
   explanation must also retain the global equivariant Picard group.
3. **No new generic speedup is claimed.** The semiprime propositions decode
   supplied clocks, roots, relations, or lifted returns. Proposition 4.5 proves
   that a generic efficient acquisition procedure would itself be a generic
   factoring algorithm. Proposition 4.6 does give an $N$-only acquisition
   procedure in the smooth-order regime, but it is exactly fixed-$P=3$
   Williams $p+1$. Its complementary bounded coverage is useful evidence for
   a portfolio, not a new asymptotic complexity result.
4. **Rigidity is family-relative.** Section 10 classifies the entire direct
   cubic/quadratic equal-clock family and its compatibility defects. It is not
   a classification of every possible choice of fold degrees and weights.
5. **The bounded census is not universality.** The finite ranges test the
   implementation and show trends. The terminal mathematical claims are the
   proved identities and theorems, not extrapolations from those ranges.
6. **Robustness is 109-adic.** Theorems 17.1 and 17.2 give sharp guarantees for
   valuation-bounded noise and 1-Lipschitz analytic writers. They do not claim
   robustness to arbitrary real-valued or adversarial errors outside the
   declared 109-adic ball.
7. **The corrected carrier match is not yet a canonical map.** The natural
   inertia-corrected local carrier and the global tame kernel are both
   $C_2\times C_{54}$, but no canonical isomorphism between them is asserted.
   The mixed-weight stack uses the independently proved Stickelberger
   character; it does not yet derive that character internally.
8. **No historical priority claim.** "First fully worked example" refers to
   the internal program that motivated this construction. Filtrations,
   observability, CRT, tame symbols, class groups, and localization are
   established mathematical subjects.

These boundaries are also falsifiers. A claimed extension must provide
commuting maps, not just equal periods; a visibility claim must identify a
recovery quotient; a semiprime claim must include witness-acquisition cost; and
a global join must name its actual maps and fields.

## 10. Classification of the direct-fold resonance family

The rigidity statement can be extended from the selected point to the entire
equal-clock family.

### Theorem 10.1 (complete equal-clock parameterization)

All positive integral solutions of

$$
1+\frac{B_3^3}{2}=1+\frac{B_2^2}{3}=p
$$

are uniquely parameterized by $t\ge1$ as

$$
B_3=6t^2,
\qquad
B_2=18t^3,
\qquad
p(t)=1+108t^6.
$$

For every member, $0<B_3B_2<p(t)$ and its compatibility defect is

$$
\Delta(t)=p(t)-B_3B_2=1+108t^5(t-1).
$$

Consequently $\Delta(t)$ is strictly increasing and the primitive
shared-phase condition

$$
B_3B_2\equiv-1\pmod {p(t)}
$$

holds if and only if $t=1$. The corresponding member is
$(B_3,B_2,p)=(6,18,109)$.

**Proof.** The equal-clock equation is $3B_3^3=2B_2^2$. For a prime
$\ell\ne2,3$, comparison of valuations gives
$3v_\ell(B_3)=2v_\ell(B_2)$, hence the respective valuations are $2c_\ell$
and $3c_\ell$. At 2 the equation gives valuations $2c_2+1$ and $3c_2+1$;
at 3 it gives $2c_3+1$ and $3c_3+2$. Collecting the $c_\ell$ into $t$ gives
$B_3=6t^2$ and $B_2=18t^3$, and substitution gives $p(t)$. Conversely these
expressions satisfy the equation. Their product is $108t^5<p(t)$, so its
least positive negative residue has defect
$p(t)-108t^5=1+108t^5(t-1)$. This equals 1 exactly at $t=1$. ∎

Primality is an independent condition on $p(t)$. An exact deterministic
64-bit census through $t=700$ finds 100 prime values, beginning with
$t=1,6,7,8,9,11$.
Thus the equal-clock coincidence belongs to a substantial polynomial family;
what isolates 109 is the commuting shared-phase condition, not primality or
clock equality alone.

This classification also supplies a controlled way to search for weaker
resonances. Fixing a defect $c$ asks for $\Delta(t)=c$. Strict monotonicity
gives at most one member for every fixed $c$, so adding a phase relation does
not create an uncontrolled post hoc family.

## 11. Exact acquisition distributions

The factoring experiments can be predicted from local-return signatures
rather than enumerated pair by pair.

Let $\mathcal P$ be a finite set of primes and let $A_1,\ldots,A_k$ be
factor-free acquisition methods. For $r\in\mathcal P$, define its signature

$$
\sigma(r)=
\bigl(1_{A_1\text{ returns locally at }r},\ldots,
1_{A_k\text{ returns locally at }r}\bigr)\in\{0,1\}^k.
$$

The portfolio succeeds on $N=pq$ when at least one method returns at exactly
one factor, equivalently when $\sigma(p)\ne\sigma(q)$.

### Theorem 11.1 (signature-collision law)

Suppose the signature cells have sizes

$$
n_s=|\{r\in\mathcal P:\sigma(r)=s\}|,
\qquad
m=|\mathcal P|.
$$

Among unordered pairs of distinct primes, the exact number of portfolio
successes is

$$
\boxed{\binom m2-\sum_{s\in\{0,1\}^k}\binom{n_s}{2}.}
$$

If the two local signatures are instead independent draws from a distribution
with masses $\mu_s$, the success probability is

$$
\boxed{1-\sum_s\mu_s^2.}
$$

For one method with return probability $\alpha$, this reduces to
$2\alpha(1-\alpha)$.

**Proof.** A pair fails for the entire portfolio exactly when both primes lie
in the same signature cell. The cells partition the prime set, so the failed
pairs number $\sum_s\binom{n_s}{2}$. In the independent model the collision
probability is $\sum_s\mu_s^2$. ∎

The collision law is an information theorem as well as a factoring theorem.
The method vector is a coarse observer. Two factors are invisible to the
portfolio precisely when that observer identifies their local states. Adding
a method helps only to the extent that it splits an occupied signature cell.

For $B=71$ and primes $7\le r<5{,}000$, the executable panel compares
Pollard base 2 with the trace-$P$, determinant-one Lucas matrices

$$
S_P=\begin{pmatrix}1&1\\P-2&P-1\end{pmatrix},
\qquad P=3,4,5,6,7.
$$

The best subset at each method budget is:

| methods | best parameters | exact pair coverage |
|---:|---|---:|
| 1 | $P=4$ | 50.00% |
| 2 | $P=6,7$ | 69.93% |
| 3 | $P=5,6,7$ | 79.58% |
| 4 | $P=4,5,6,7$ | 84.32% |
| 5 | Pollard, $P=4,5,6,7$ | 86.76% |
| 6 | Pollard, $P=3,4,5,6,7$ | 86.80% |

All six methods together create 35 occupied signature cells and cover 192,220
of 221,445 pairs. Direct $N$-only execution on 2,976 method-pair cases below
150 matched the signature prediction without failure. The sixth arm adds only
87 pairs beyond the best five, demonstrating that raw method count is not the
right objective. Collision reduction per unit cost is.

This remains a bounded stage-one result. It neither models RSA-prime
selection nor establishes an asymptotic improvement over ECM or the number
field sieve. Its terminal claim is the exact distribution law; the portfolio
table is an observation about one declared prime pool.

## 12. A residue-anchored reciprocity object

The three global fields cannot be honestly identified, but their maps can be
joined into one fiber product.

Let $U=\mathbb F_{109}^{\times}$. Define:

- $\mathcal G$ to be the pointed golden boundary datum
  $\xi=\{11-12\beta,\beta\}$ with label $b_G(\xi)=11\in U$;
- $\mathcal T$ to consist of pairs $(u,x)$ with
  $x\in\partial^{-1}(e_u)\subset K_2(\mathbb Q(\sqrt{109}))$, labeled by
  $b_T(u,x)=u$;
- $\mathcal C$ to be the 36 evaluation primes
  $(109,\zeta_{108}-u)$ for primitive $u\in U$, labeled by $b_C=u$.

### Definition 12.1 (the 109 reciprocity fiber)

The residue-anchored reciprocity object is

$$
\mathfrak R_{109}
=\mathcal G\times_U\mathcal T\times_U\mathcal C.
$$

This is a single object in the category of sets over $U$, and more precisely a
torsor object because its middle factor carries the tame-kernel action.

### Theorem 12.2 (structure of the reciprocity fiber)

$\mathfrak R_{109}$ is nonempty and is naturally a torsor under

$$
K_2(\mathcal O_{\mathbb Q(\sqrt{109})})\cong C_2\times C_{54}.
$$

It therefore has 108 elements. Every element has the same residue anchor
$u=11$, the golden boundary phase and the cyclotomic evaluation label
$(109,\zeta_{108}-11)$.

**Proof.** Theorem 5.1 gives $b_G(\xi)=11$. The phase 11 is primitive, so it
labels exactly one member of $\mathcal C$. Localization is surjective onto the
finitely supported boundary word $e_{11}$, and its fiber is a torsor under the
kernel $K_2(\mathcal O_K)$. Taking the fiber product fixes the singleton golden
and cyclotomic coordinates and leaves precisely that localization fiber.
Theorem 5.4 identifies its translation group. ∎

The fiber product is not merely a convenient substitute for directly
restricting the golden symbol to a common field. That restriction is
obstructed by ramification.

### Proposition 12.3 (ramified restriction obstruction)

Let

$$
L=\mathbb Q(\sqrt5,\sqrt{109},\zeta_{108})
$$

and let $w$ lie over the golden prime
$P=(11-12\beta)$. Then the ramification index of $w/P$ is 2, and restriction
of the golden symbol satisfies

$$
\partial_w(\operatorname{res}_{L/\mathbb Q(\sqrt5)}\xi)
=11^2=12\pmod{109}.
$$

This phase has order 54, not 108. Hence ordinary restriction of this symbol to
the compositum cannot retain its primitive common phase.

**Proof.** The golden and conductor-108 cyclotomic fields are unramified at
109, while $\mathbb Q(\sqrt{109})$ is ramified there with index 2. Thus
$v_w(11-12\beta)=2$ and $v_w(\beta)=0$. The tame-symbol formula gives

$$
\partial_w\{11-12\beta,\beta\}
=\bar\beta^{-2}
=(\bar\beta^{-1})^2=11^2.
$$

Direct exponentiation in $\mathbb F_{109}^{\times}$ gives order 54. ∎

This identifies the missing global principle precisely: the three theories
join over a residue anchor with inertia retained. A root-stack or logarithmic
normalization might encode the half-valuation geometrically, but no such
identification is asserted here. The ordinary arithmetic object established
by the paper is $\mathfrak R_{109}$.

## 13. Multifiltration visibility

The one-variable visibility ladder extends to arbitrary quotient observers and
several intersecting filtrations through colon ideals.

Let $A$ be a commutative ring, let $J\subset A$ be any ideal, and let
$O_J:A\to A/J$ be the corresponding observer.

### Theorem 13.1 (general colon-kernel theorem)

For every writer $P\in A$,

$$
\boxed{\ker(O_J\circ m_P)=(J:P).}
$$

For observers $J_1,\ldots,J_r$ used jointly,

$$
\ker\bigl((O_{J_1},\ldots,O_{J_r})\circ m_P\bigr)
=\bigcap_i(J_i:P)
=\left(\bigcap_iJ_i:P\right).
$$

**Proof.** The first equality is the definition of the colon ideal:
$Px\in J$ exactly when $x\in(J:P)$. The kernel of the product observer is the
intersection of its component kernels, and colon by one element commutes with
arbitrary intersections. ∎

No monomial or linear hypothesis is needed for the exact blindness statement.
Filtration structure enters when one asks where a hidden class first returns.
Specialize now to

Let

$$
A=K[t_1,\ldots,t_d]/(t_1^{m_1},\ldots,t_d^{m_d})
$$

and write $t^{\mathbf s}=\prod_i t_i^{s_i}$. Monomial ideals include
rectangular jet cutoffs, unions of blind axes, and intersections of several
sensor masks.

### Corollary 13.2 (multifiltration recovery)

Let

$$
P=t^{\mathbf s}u,
\qquad u\in A^\times.
$$

Then Theorem 13.1 becomes

$$
\boxed{\ker(O_J\circ m_P)=(J:t^{\mathbf s}).}
$$

For monomial observers $O_{J_1},\ldots,O_{J_r}$ used jointly,

$$
\ker\bigl((O_{J_1},\ldots,O_{J_r})\circ m_P\bigr)
=\bigcap_i(J_i:t^{\mathbf s})
=\left(\bigcap_iJ_i:t^{\mathbf s}\right).
$$

On every surviving multigraded component, multiplication by $P$ shifts degree
$\mathbf a$ to $\mathbf a+\mathbf s$ and multiplies the leading coefficient by
the nonzero constant $u(0)$; the coefficient is therefore exactly
recoverable.

**Proof.** A unit preserves every ideal, so

$$
Px=t^{\mathbf s}ux\in J
\quad\Longleftrightarrow\quad
t^{\mathbf s}x\in J.
$$

The kernel formulas follow from Theorem 13.1. In the multigraded algebra, all
nonconstant terms of $u$ increase degree; the first surviving term is therefore
$u(0)t^{\mathbf a+\mathbf s}$. ∎

Theorem 3.1 is the case $d=1$ and $J=(t^{r+1})$. The new statement handles
several blind regions without imposing a total order on their depths. A state
is lost to all consumers exactly when its shifted monomial lies in every blind
ideal; it is recovered as soon as one consumer excludes that monomial from its
ideal.

The executable checker constructs the full linear maps over $\mathbb F_{109}$
for one- and two-variable truncated rings. Across 917 single- and joint-observer
cases, every computed kernel dimension equals the colon-ideal prediction.

## 14. Native applications

The theory now has three executable native uses. They are small exact
organisms intended to expose the mechanism, not production claims.

### Theorem 14.1 (selective-visibility channel)

Let $A=K[t]/(t^m)$, choose a payload block

$$
x=\sum_{i=0}^{k-1}a_it^{j+i},
$$

and write it through $P=t^su$ with $u(0)\ne0$ and $j+s+k\le m$. Every observer
through degree $j+s-1$ receives the same zero word, while the block at degrees
$j+s,\ldots,j+s+k-1$ recovers all $a_i$ by triangular substitution. The exact
payload is $k$ field symbols, or $k\log_2|K|$ bits.

**Proof.** No product term occurs below degree $j+s$. On the recovery block the
linear transformation is triangular with diagonal $u(0)$, hence invertible. ∎

The prototype over $\mathbb F_{109}$ writes three symbols through
$t^5(7+3t+4t^2)$. Its coarse output through degree 6 is constant, while degrees
7--9 recover 20.30 bits of payload. All 327 coordinate messages and 2,000
mixed messages were recovered exactly. This is selective visibility, not
encryption: an undeclared deeper observer can read the payload.

Second, a two-axis sensor uses

$$
A=\mathbb F_{109}[x,y]/(x^4,y^4),
\qquad
W(a,b)=ax+by,
\qquad
P=7xy.
$$

The $x^2y$ consumer reads $7a$ and the $xy^2$ consumer reads $7b$. Each sensor
alone leaves 109 possible joint states; together they recover all
$109^2=11{,}881$ states. This is a concrete joint-observer instance of Theorem
13.1.

Third, the factor screener runs the golden and Pollard consumers without
factor input. At $B=29$ it exhibits all four possible outcomes on explicit
semiprimes: neither method, golden only, Pollard only, and both. The signature
law then predicts portfolio coverage without rerunning every pair.

These prototypes separate what is guaranteed from what is merely suggested:
the algebra guarantees blindness and recovery in the declared channels; it
does not guarantee cryptographic secrecy, noisy-sensor optimality, or a
generic factoring speedup.

## 15. The 109-adic étale resonance complex

Passing to the 109-adic base removes two accidental choices. The residue phase
has a canonical multiplicative lift, and the golden and cyclotomic fields have
the same selected completion.

Put

$$
F=\mathbb Q_{109},
\qquad R=\mathbb Z_{109},
\qquad k=\mathbb F_{109},
\qquad n=108.
$$

The selected degree-one prime of $\mathbb Q(\sqrt5)$ and every evaluation prime
$(109,\zeta_{108}-u)$ have completion $F$. The ramified completion of
$\mathbb Q(\sqrt{109})$ is

$$
E=F(\sqrt{109}).
$$

Because $n=|k^\times|$ is prime to 109, the Teichmüller section is a canonical
group isomorphism

$$
\tau:k^\times\xrightarrow{\sim}\mu_{108}(F).
$$

Write $\omega=\tau(11)$. It is the unique 108th root of unity in $R$ reducing
to 11.

The Merkurjev--Suslin norm-residue theorem [13] and the cohomological residue
map give one complex

$$
K_2^M(F)/108
\xrightarrow{\sim}
H^2(F,\mu_{108}^{\otimes2})
\xrightarrow{\partial_{\mathrm{et}}}
H^1(k,\mu_{108})
\xrightarrow{\tau}
\mu_{108}(F).
$$

Kato's residue formalism identifies the middle boundary with the tame symbol
[14]. Since

$$
H^1(k,\mu_{108})
\cong k^\times/(k^\times)^{108}
=k^\times,
$$

the residue phase is retained without quotient loss.

### Theorem 15.1 (the local étale resonance class)

Let $\beta\in R$ be the Hensel lift of the root $10$ of
$X^2+X-1$, and put $\pi=11-12\beta$. Then $v_{109}(\pi)=1$, and

$$
\alpha_{109}
=\delta(\pi)\smile\delta(\beta)
\in H^2(F,\mu_{108}^{\otimes2})
$$

satisfies

$$
\partial_{\mathrm{et}}(\alpha_{109})=11,
\qquad
\tau\partial_{\mathrm{et}}(\alpha_{109})=\omega.
$$

Under the selected cyclotomic completion, the evaluation map is precisely

$$
\zeta_{108}\longmapsto\omega.
$$

Thus the resultant prime, Steinberg symbol, residue phase, and cyclotomic
evaluation point are four realizations of one 109-adic étale class and its
residue.

**Proof.** Hensel's lemma gives the unique $\beta\equiv10\pmod{109}$ and the
norm identity gives $v_{109}(\pi)=1$. The norm-residue map sends the Milnor
symbol $\{\pi,\beta\}$ to the displayed cup product. Compatibility of the
cohomological residue with the tame symbol gives
$\partial_{\mathrm{et}}(\alpha_{109})=\bar\beta^{-1}=11$. The Teichmüller
section is the unique multiplicative lift of the residue unit. Since 109 is
one modulo 108, the cyclotomic evaluation prime completes
$\mathbb Q(\zeta_{108})$ to $F$ and sends its distinguished root to that same
lift. ∎

### Definition 15.2 (derived 109-adic reciprocity fiber)

The ambitious reciprocity object is the homotopy pullback of the two local
residue complexes

$$
\mathscr E_{109}
=R\Gamma(F,\mu_{108}^{\otimes2})
\mathop{\times}^{h}_{R\Gamma(k,\mu_{108})[-1]}
R\Gamma(E,\mu_{108}^{\otimes2}),
$$

together with its component over $[11]\in H^1(k,\mu_{108})$ and the
Teichmüller realization $\tau$. Its degree-two points are pairs of local
cohomology classes over $F$ and $E$ with the same residue, including the
homotopy identifying those residues. The golden symbol supplies the $F$-class;
global localization lifts over $\mathbb Q(\sqrt{109})$ supply $E$-classes by
completion; and the cyclotomic evaluation is the Teichmüller realization of
their common residue. Completion retains the boundary component but, as
Theorem 18.4 proves, collapses the global tame-kernel translations between
different lifts.

The ramification obstruction also becomes transparent. Restricting
$\alpha_{109}$ to $E$ and forgetting its $F$-descent data makes the integral
$E$-valuation see ramification index two, hence residue $11^2=12$. Retaining
the paired point of $\mathscr E_{109}$ distinguishes that restricted class
from the independently localized $E$-class of residue 11. In this sense the
missing information was descent and source data.

There is, however, a strict global boundary.

### Proposition 15.3 (local Kummer obstruction to the class-group order)

For every integer $m$ prime to 109,

$$
H^1(k,\mu_m)=k^\times/(k^\times)^m
$$

is a quotient of the order-108 group $k^\times$. It contains no 19-torsion.
Therefore no local Kummer residue object over $\mathbb F_{109}$ can itself
contain the cyclotomic class group $C_{19}$.

**Proof.** Kummer theory gives the displayed group, and every quotient of
$k^\times\cong C_{108}$ has order dividing 108. Since $19\nmid108$, it has no
nonzero 19-primary subgroup. ∎

The theorem resolves the common origin of the resultant, tame boundary, and
primitive cyclotomic evaluation phase. The $C_{19}$ ideal-class orbit remains
a global equivariant Picard-group phenomenon. A genuinely integral motivic
object covering that final arm must combine weight one, where the Picard group
lives, with weight two, where $K_2$ and the norm-residue class live. The local
base cannot manufacture the missing 19-torsion.

## 16. Rees and spectral visibility

Filtered recovery can be phrased without choosing coordinates. Let
$(C^\bullet,d,F)$ be a complete separated cochain complex with decreasing
filtration and $dF^pC\subseteq F^pC$. Let $E_r^{p,q}$ be its spectral
sequence.

### Theorem 16.1 (spectral visibility ladder)

Suppose $x\in F^pC^{p+q}$ represents a class surviving to $E_r^{p,q}$ and

$$
dx\in F^{p+r}C^{p+q+1}.
$$

Let $[\operatorname{in}_{p+r}(dx)]$ denote the induced class in the target
group on page $E_r$. Then

Then

$$
d_j[x]=0\quad(0\le j<r),
\qquad
d_r[x]=[\operatorname{in}_{p+r}(dx)].
$$

In particular, page $r$ is the first recovery page exactly when this target
class is nonzero. A nonzero associated-graded term can still be cancelled by
an earlier boundary, so nonvanishing must be tested on $E_r$, not merely on
$E_0$.

**Proof.** Survival through page $r$ means that representatives can be chosen
whose differential vanishes modulo $F^{p+r}$. The definition of the spectral
differential takes the remaining class of $dx$ in the page-$r$ target
quotient. It is nonzero precisely under the stated recovery condition. ∎

The entire ladder is encoded by the Rees complex

$$
\mathcal R_F(C)
=\bigoplus_pF^pC\,z^{-p}.
$$

The first power of $z$ appearing in the differential of a Rees representative
is its candidate recovery page; page homology decides whether that candidate
survives. For a multifiltration $F^{\mathbf a}$ one uses

$$
\mathcal R_{\mathbf F}(C)
=\bigoplus_{\mathbf a}F^{\mathbf a}C\,
\mathbf z^{-\mathbf a}.
$$

Every nonnegative weight vector $\mathbf w$ specializes this object to the
one-dimensional filtration with depth $\mathbf w\cdot\mathbf a$. Hence the
same multi-Rees object simultaneously generates all weighted visibility
ladders; a writer of multidegree $\mathbf s$ appears at page
$\mathbf w\cdot\mathbf s$.

For the 109-adic filtration $F^p=109^pC$, a differential entry $109^r u$ with
$u$ a unit is invisible through page $r-1$ and appears as $\bar u$ on page
$r$. The executable panel checks first pages $1,2,3,5,8$ exactly.

## 17. Robust and nonlinear base-109 visibility

The non-Archimedean metric turns approximate observation into an exact digit
statement.

### Theorem 17.1 (sharp noisy recovery threshold)

Let $R=\mathbb Z_{109}$, let $U\in\operatorname{GL}_d(R)$, and let a payload
$x$ be defined modulo $109^k$. Suppose

$$
y=109^sUx+\eta,
\qquad
\eta\in109^{s+k}R^d.
$$

Then

$$
\boxed{x\equiv U^{-1}\frac{y}{109^s}\pmod{109^k}.}
$$

The threshold is sharp: noise in
$109^{s+k-1}R^d\setminus109^{s+k}R^d$ can change the highest retained base-109
digit. The exact capacity is

$$
dk\log_2(109)\ \text{bits}.
$$

**Proof.** Divide by $109^s$ and multiply by the integral inverse of $U$. The
transformed noise lies in $109^kR^d$ and vanishes modulo $109^k$. Conversely,
choosing noise $109^{s+k-1}Uv$ for a vector $v$ nonzero modulo 109 changes the
top retained digit. ∎

This also has a nonlinear form.

### Theorem 17.2 (nonlinear 109-adic recovery)

Let $G:R^d\to R^d$ be 1-Lipschitz and let

$$
\Phi(x)=Ux+109G(x),
\qquad U\in\operatorname{GL}_d(R).
$$

Then $\Phi$ is a bijective 109-adic isometry. If

$$
y=109^s\Phi(x)+\eta,
\qquad
\eta\in109^{s+k}R^d,
$$

then $x\bmod109^k$ is uniquely recoverable from $y$.

**Proof.** For fixed $z$, solving $\Phi(x)=z$ is equivalent to finding a fixed
point of

$$
T_z(x)=U^{-1}(z-109G(x)).
$$

This map contracts distances by at least a factor $109^{-1}$, so the
non-Archimedean contraction theorem gives a unique solution. Reduction modulo
$109^k$ commutes with the iteration. Since $U$ is invertible modulo 109 and the
correction is divisible by 109, differences retain their valuation, proving
the isometry and the noisy statement. ∎

The test organism uses $\Phi(x)=x+109x^2$. Across 5,000 combinations of one to
five payload digits and four writer depths, linear and nonlinear recovery had
zero failures. A hostile control placing noise one digit above the certified
threshold changed the recovered payload in all 4,000 applicable trials. The
largest tested payload carried 33.84 exact bits.

Together, Theorems 13.1, 16.1, 17.1, and 17.2 cover arbitrary ideal observers,
intersecting filtrations, simultaneous consumers, spectral-sequence recovery,
sharp approximate observation, information capacity, and a broad nonlinear
class. What remains outside the theory is stochastic real-valued noise without
a declared 109-adic error model and nonlinear maps whose Jacobian becomes
singular modulo 109.

## 18. Phase, principal unit, and inertia

The 109-adic unit group separates what the residue observer sees from what it
forgets:

$$
\mathbb Q_{109}^{\times}
\cong109^{\mathbb Z}\times\mu_{108}\times(1+109\mathbb Z_{109}).
$$

The three factors record valuation, Teichmüller phase, and principal-unit
depth. Let

$$
u=\beta^{-1}=\beta+1,
\qquad
\omega=\tau(11),
\qquad
\langle u\rangle=u\omega^{-1}\in1+109\mathbb Z_{109}.
$$

The tame observer retains $\omega$ and discards $\langle u\rangle$.

### Proposition 18.1 (the first hidden golden digit)

The principal factor satisfies

$$
\boxed{
\langle u\rangle
\equiv1+54\cdot109\pmod{109^2}
}
$$

and therefore

$$
\frac{\log\langle u\rangle}{109}
\equiv54\pmod{109}.
$$

**Proof.** Hensel lifting the golden root gives

$$
\beta\equiv10+83\cdot109\pmod{109^2},
$$

so $u=\beta+1\equiv11+83\cdot109$. Hensel lifting the 108th root of unity
11 gives

$$
\omega\equiv11+34\cdot109\pmod{109^2}.
$$

Since $11^{-1}\equiv10\pmod{109}$,

$$
u\omega^{-1}
\equiv1+(83-34)11^{-1}\cdot109
\equiv1+54\cdot109.
$$

The first term of the 109-adic logarithm has the same coefficient. ∎

Thus the first information hidden below the visible phase is exactly the
half-cycle value 54.

Ramified restriction acts differently on the two unit factors:

$$
\omega\longmapsto\omega^2,
\qquad
\log\langle u\rangle\longmapsto2\log\langle u\rangle.
$$

The first map has kernel $\mu_2$ and image $\mu_{54}$; the second is
invertible because 2 is a unit in $\mathbb Z_{109}$.

### Definition 18.2 (inertia-corrected phase carrier)

Let

$$
\mathcal I_{109}
=\operatorname{Gal}(\mathbb Q_{109}(\sqrt{109})/\mathbb Q_{109})
\times\mu_{54}(\mathbb Q_{109}).
$$

The first factor records the quadratic inertia sign lost by phase squaring;
the second is the visible squared phase.

### Theorem 18.3 (corrected structural match)

There are abstract group isomorphisms

$$
\mathcal I_{109}
\cong C_2\times C_{54}
\cong K_2(\mathcal O_{\mathbb Q(\sqrt{109})}).
$$

Meanwhile the principal-unit logarithm retains its entire lift and is recovered
after ramification by multiplication with $1/2\in\mathbb Z_{109}$.

**Proof.** The ramified extension is quadratic, and the image of squaring on
$\mu_{108}$ is $\mu_{54}$. Theorem 5.4 supplies the tame-kernel structure.
The logarithm identifies $1+109\mathbb Z_{109}$ with
$109\mathbb Z_{109}$, on which multiplication by two is invertible. ∎

### Theorem 18.4 (local completion annihilates the hidden translations)

Let $K=\mathbb Q(\sqrt{109})$, let $\mathfrak p$ be its ramified prime, and
let $E=K_{\mathfrak p}$. The composite

$$
K_2(\mathcal O_K)
\longrightarrow K_2(E)
\longrightarrow K_2(E)/108
$$

is zero. Consequently all 108 global lifts in a fixed localization fiber have
the same completed mod-108 class.

**Proof.** Every tame-kernel element has zero boundary at $\mathfrak p$. Under
the norm-residue isomorphism, the local boundary is

$$
H^2(E,\mu_{108}^{\otimes2})
\longrightarrow H^1(\mathbb F_{109},\mu_{108}).
$$

Its kernel is the unramified group
$H^2(\mathbb F_{109},\mu_{108}^{\otimes2})$, which vanishes because a finite
field has cohomological dimension one for coefficients prime to its
characteristic. Hence the local residue is injective, so a zero-boundary class
is zero modulo 108. Differences of localization lifts lie in
$K_2(\mathcal O_K)$ and therefore disappear after completion. ∎

No canonical isomorphism from the global tame kernel to $\mathcal I_{109}$ is
claimed; Theorem 18.4 rules out constructing one by ordinary local completion.
The result identifies a natural local carrier with exactly the right structure
and explains both factors: inertia restores the lost sign, while the squared
phase supplies $C_{54}$. A canonical comparison would have to be a secondary
global reciprocity invariant rather than a localization map.

## 19. Teichmüller--Stickelberger mixed descent

The global $C_{19}$ class group cannot be a subgroup of the local residue
phase, but it can be carried as a coefficient system over the symmetry torsor
of primitive phases.

Let

$$
G=(\mathbb Z/108\mathbb Z)^\times
$$

and let

$$
\mathcal P_{109}
=\{\omega^a:a\in G\}\subset\mu_{108}(\mathbb Q_{109})
$$

be the 36 primitive Teichmüller phases. Exponentiation makes
$\mathcal P_{109}$ a $G$-torsor. Let

$$
\theta:G\longrightarrow\mathbb F_{19}^{\times}
$$

be the unique odd Stickelberger character from Theorem 6.1, and write
$V_\theta=\mathbb F_{19}(\theta)$ for the corresponding one-dimensional
$G$-module.

### Definition 19.1 (mixed-weight resonance stack)

Let $\mathscr E_{109}^{\mathrm{prim}}$ be the union of the derived étale
residue fibers over primitive phases. Define

$$
\mathscr M_{109}
=\left(\mathscr E_{109}^{\mathrm{prim}}\times V_\theta\right)//G,
$$

the homotopy quotient for the diagonal action. Its first coordinate is the
weight-two norm-residue system; its second is the weight-one class-group line.

### Theorem 19.2 (class orbit as phase descent)

As a $G$-module,

$$
\operatorname{Cl}(\mathbb Q(\zeta_{108}))
\cong V_\theta.
$$

The stabilizer of every nonzero class is

$$
\ker\theta=\{1,53\}.
$$

Consequently the 36 primitive base-109 phase labels descend onto every nonzero
class exactly twice: for any fixed $c\ne0$, the map
$a\mapsto\theta(a)c$ has fibers of size two.

**Proof.** The class group is $C_{19}$ and hence a one-dimensional
$\mathbb F_{19}$-space. Since $19\nmid|G|$, its $G$-action is semisimple.
The Stickelberger calculation in Theorem 6.1 selects the unique character
$\theta$, which is surjective with the displayed kernel. Orbit--stabilizer
gives orbit size 18; a $G$-torsor has 36 elements, so every nonzero class has
two phase labels above it. ∎

This is the strongest proved mixed-weight join. The $C_{19}$ is not forced
into the order-108 residue group; it is a line attached equivariantly to the
torsor of primitive phases. What remains conjectural is a universal motivic
construction whose internal extension class produces $\theta$ without using
the independent Stickelberger calculation and which retains the global tame
kernel translations that local completion annihilates.

## 20. The arithmetic resonance star and its secondary class

The previous sections place three global arms over the same residue phase. We
now put the arms on one arithmetic scheme and isolate the precise obstruction
to descending the phase symmetry to the global localization lifts.

Let

$$
f(x)=x^2+x-1,
\qquad
q(x)=x^6-2x^3+4,
\qquad
h(x)=11-12x.
$$

### Proposition 20.1 (the exact intersection point)

In $\mathbb Z[x]$,

$$
\boxed{(f,q)=(109,x-10).}
$$

Consequently the golden and phase divisors have scheme-theoretic intersection
exactly $\operatorname{Spec}\mathbb F_{109}$, with no unrecorded nilpotent or
multiplicity.

**Proof.** Division gives $q\equiv h\pmod f$. The identities

$$
h=-12(x-10)-109,
\qquad
f=(x-10)^2+21(x-10)+109
$$

show $(f,h)\subseteq(109,x-10)$. Conversely,

$$
109=144f+34h-h^2,
$$

so $109\in(f,h)$, and then $x-10=-(h+109)/12$ belongs to the same ideal
because 12 is invertible modulo 109. Thus $(f,h)=(109,x-10)$, and
$(f,q)=(f,h)$. ∎

Let

$$
B_5=\mathcal O_{\mathbb Q(\sqrt5)},\qquad
B_{109}=\mathcal O_{\mathbb Q(\sqrt{109})},\qquad
B_\zeta=\mathcal O_{\mathbb Q(\zeta_{108})}.
$$

Use the selected golden prime, the ramified prime of $B_{109}$, and the
cyclotomic prime $(109,\zeta_{108}-11)$ to give surjections from all three
rings onto $k=\mathbb F_{109}$. Define the **arithmetic resonance star**

$$
\boxed{
A_{109}=B_5\times_k B_{109}\times_k B_\zeta.
}
$$

Its spectrum has three normal arithmetic branches glued at one closed point.
The normalization is $B_5\times B_{109}\times B_\zeta$, and the conductor
quotient is the diagram $k\to k^3$.

### Theorem 20.2 (the class group is intrinsic to the star)

The coarse Picard group of the arithmetic resonance star is

$$
\boxed{\operatorname{Pic}(A_{109})\cong C_{19}.}
$$

**Proof.** Iterated Milnor patching for the fiber product gives

$$
\prod_i B_i^\times
\longrightarrow(k^\times)^2
\longrightarrow\operatorname{Pic}(A_{109})
\longrightarrow\prod_i\operatorname{Pic}(B_i)
\longrightarrow0.
$$

The golden unit reduces to 11, which has order 108, and $\zeta_{108}$ also
reduces to 11. Hence the first map is surjective: in ratio coordinates, the
golden and cyclotomic unit images can realize an arbitrary pair in
$(k^\times)^2$. The two real quadratic branches have class number one, while
$\operatorname{Pic}(B_\zeta)\cong C_{19}$. The displayed sequence therefore
reduces to the asserted isomorphism. ∎

This is stronger than attaching an external line $V_\theta$: the actual
cyclotomic class group is a Picard invariant of the single glued ring. The
Stickelberger character is its genuine Galois action.

The higher localization layer contains one further datum. Put

$$
H=K_2(B_{109})\cong C_2\times C_{54},
$$

and let $C=\langle11\rangle=k^\times\cong C_{108}$. Inside
$K_2(\mathbb Q(\sqrt{109}))$, let $E_{109}$ be the inverse image of the
boundary subgroup supported at the ramified prime and equal to $C$ there.
Quillen localization gives an exact sequence

$$
0\longrightarrow H\longrightarrow E_{109}
\xrightarrow{\partial}C\longrightarrow0.
$$

Choose any $\widetilde u\in E_{109}$ with
$\partial\widetilde u=11$ and use additive notation in $K_2$.

### Definition 20.3 (secondary localization class)

Define

$$
\boxed{\varepsilon_{109}=108\widetilde u\in H.}
$$

### Theorem 20.4 (complete extension obstruction)

The element $\varepsilon_{109}$ is independent of the chosen lift and has the
following properties.

1. Under
   $\operatorname{Ext}^1(C_{108},H)\cong H/108H=H$, it is the class of the
   localization extension $E_{109}$.
2. The extension splits if and only if $\varepsilon_{109}=0$.
3. Integer exponentiation on global lifts factors through exponents modulo
   108 if and only if $\varepsilon_{109}=0$.
4. If representatives $b$ and $b+108$ act on a lift, their discrepancy is
   exactly $\varepsilon_{109}$:

   $$
   (b+108)\widetilde u-b\widetilde u=\varepsilon_{109}.
   $$

**Proof.** Since $H$ has exponent 54, $108H=0$. Replacing
$\widetilde u$ by $\widetilde u+h$ therefore leaves
$108\widetilde u$ unchanged. The standard presentation of an abelian
extension of $C_n$ by $H$ identifies its class in $H/nH$ with $n$ times a
lift of the cyclic generator. This proves the first two statements. The last
identity is immediate, and it vanishes for all representative changes exactly
when the extension class vanishes. ∎

Theorem 18.4 shows that completion modulo 108 annihilates $H$.
The class $\varepsilon_{109}$ records the translation in $H$ induced by
one full visible cycle.

### Proposition 20.5 (finite classification of possible extensions)

There are 108 possible secondary classes and eight possible abstract group
structures for $E_{109}$. Writing invariant factors multiplicatively, their
multiplicities are

| $E_{109}$ invariant factors | secondary classes |
|---|---:|
| $C_2\times C_{54}\times C_{108}$ | 1 |
| $C_2\times C_{5832}$ | 54 |
| $C_2\times C_2\times C_{2916}$ | 18 |
| $C_6\times C_{1944}$ | 18 |
| $C_2\times C_6\times C_{972}$ | 6 |
| $C_{18}\times C_{648}$ | 6 |
| $C_2\times C_{18}\times C_{324}$ | 2 |
| $C_{54}\times C_{216}$ | 3 |

The first row is the unique split class.

**Proof.** Write
$H=\langle r,s:2r=54s=0\rangle$ and
$\varepsilon_{109}=ar+bs$. Then $E_{109}$ has presentation matrix

$$
\begin{pmatrix}
2&0&0\\
0&54&0\\
-a&-b&108
\end{pmatrix}.
$$

Taking Smith normal form for all $2\cdot54=108$ pairs $(a,b)$ gives the
table. The split invariant factors occur only for $(a,b)=(0,0)$. ∎

### Theorem 20.6 (the localization extension splits at 109)

$$
\boxed{\varepsilon_{109}=0,\qquad E_{109}\cong C_2\times C_{54}\times C_{108}.}
$$

Put $\pi=\sqrt{109}$ and $v=(25\pi-261)/2$. The assignment
$11^j\mapsto j\{11,\pi v^2\}$ is an explicit section of the boundary map.

**Proof.** Let $y=\{11,-109\}\in K_2(\mathbb Q)$. Its tame value at 109 is 11.
At 11 the tame value is 1 because $-109\equiv1\pmod{11}$. All other finite
tame values are 1. Rational localization places $108y$ in
$K_2(\mathbb Z)\cong C_2$. The real Hilbert symbol detects the generator
$\{-1,-1\}$ of that group and sends even multiples to 1, so $108y=0$
[1, III.5.2.2, III.6.2.1 and III.6.5.1].

Let $z=\operatorname{res}_{K/\mathbb Q}(y)$ for $K=\mathbb Q(\sqrt{109})$.
Under restriction the finite tame symbols are mapped into the extended
residue field and raised to the ramification index, as in Proposition 12.3.
Thus $z$ has tame value $11^2$ at the unique prime above 109 and value 1
elsewhere. For any lift $x$ of the boundary word with phase 11,
$z-2x\in H$ and $108H=0$. Hence

$$
2\varepsilon_{109}=108z=\operatorname{res}_{K/\mathbb Q}(108y)=0.
$$

The two real Hilbert symbols are jointly injective on $H[2^\infty]$.
Indeed, $v$ satisfies $v^2+261v-1=0$, so it is an algebraic integer of
norm $-1$. It is positive at $\pi>0$ and negative at $\pi<0$.
The symbols $\{-1,-1\}$ and $\{-1,v\}$ have
trivial finite tame values because their entries are units. They are killed
by 2 and have real signatures $(-1,-1)$ and $(1,-1)$ respectively. They
therefore span $H[2^\infty]\cong C_2^2$ by Theorem 5.4. The class
$\varepsilon_{109}=108x$ has trivial real signatures, so it vanishes.
The group structure follows from Theorem 20.4.

For the explicit lift set $x_0=\{11,\pi v^2\}$. At the prime above 109,
$\pi v^2$ has valuation one and the tame value is 11. The prime 11 is
inert because $109\equiv-1\pmod{11}$, and in its residue field $\pi^2=-1$.
There $v=7(1+\pi)$, so $v^2=-\pi$ and $\pi v^2=1$. The tame value at
11 is therefore 1, and both entries are units at every other finite prime.
The residue 11 has order 108 and $108x_0=\varepsilon_{109}=0$, so $x_0$
has order 108 and induces the stated section. ∎

### Corollary 20.7 (primitive-phase descent)

Let $G=(\mathbb Z/108\mathbb Z)^\times$ and let $\mathcal T_a$ be the
localization fiber above $11^a$. By Theorem 20.6, integer multiplication on
$E_{109}$ depends only on the exponent modulo 108. The action
$b:(a,x)\mapsto(ab,bx)$ gives each orbit a unique representative
$(1,a^{-1}x)$ in the fiber over 11. The quotient is thus an $H$-torsor of
size 108. The translation by $h\in H$ on the fiber over $11^a$ is
$x\mapsto x+ah$, which descends to translation by $h$ in the fiber over 11.

Use the class-group action of Section 19 on
$\operatorname{Pic}(B_\zeta)\cong C_{19}$ for the second factor of the
diagonal action. Every orbit in the product has a unique representative in
$\mathcal T_1\times\operatorname{Pic}(B_\zeta)$, with no choice of a point of
$\mathcal T_1$. This gives a torsor under

$$
H\times C_{19}\cong(C_2\times C_{54})\times C_{19}
$$

of size $108\cdot19=2052$. For the fixed glued ring, the Picard action is
transported through Theorem 20.2 from the cyclotomic branch. On the family of
glued rings, cyclotomic conjugation carries the selected prime to its
conjugate. With $\sigma_b(\zeta_{108})=\zeta_{108}^b$, the direct image of the
prime labelled by $u$ has label $u^{b^{-1}}$, while precomposition of
evaluation by $\sigma_b$ has label $u^b$.

Theorem 20.6 treats the boundary subgroup supported at 109. For broader
localization-sequence splitting criteria in terms of twisted class groups,
see Caputo [16]. At the spectrum level the Land--Tamme correction spectrum
for pullback rings [15] supplies a setting for comparing the arithmetic star
with the inertia-corrected local carrier $\mathcal I_{109}$.

### Theorem 20.8 (secondary flatness criterion)

Let

$$
0\longrightarrow H\longrightarrow E\xrightarrow{q}C_n\longrightarrow0
$$

be an extension of abelian groups with $nH=0$. Fix a generator $c$ of $C_n$,
choose $x\in E$ with $q(x)=c$, and put $\varepsilon=nx\in H$. Suppose:

1. there are an integer $e\ge1$ and a **reference lift** $y\in E$ such that
   $q(y)=ec$ and $ny=0$;
2. there are homomorphisms $D_i:H[e]\to A_i$ whose product
   $D=\prod_iD_i$ is injective; and
3. every detector annihilates the secondary class: $D_i(\varepsilon)=0$.

Then $\varepsilon=0$ and the extension splits. In particular an
order-dividing-$n$ lift $x_0$ of $c$ exists; relative to any such choice,
every lift of $c$ is uniquely $x_0+h$ with $h\in H$.

**Proof.** Since $q(y-ex)=0$, the element $y-ex$ lies in $H$. Multiplication
by $n$ gives

$$
0=n(y-ex)=-e\varepsilon,
$$

so $\varepsilon\in H[e]$. The detector hypotheses give
$D(\varepsilon)=0$, and injectivity on $H[e]$ forces
$\varepsilon=0$. The extension class in
$\operatorname{Ext}^1(C_n,H)=H/nH$ therefore vanishes. The final statement is
the usual torsor description of the splittings. ∎

This is the global-extension analogue of the visibility ladder. The quotient
$C_n$ is the coarse observer, $H$ is its hidden translation group,
$\varepsilon$ is the holonomy after one visible cycle, the reference lift
confines that holonomy to $H[e]$, and the jointly injective consumers recover
it there.

Theorem 20.6 is its first arithmetic application. Take $n=108$, $e=2$,
$y=\operatorname{res}_{K/\mathbb Q}\{11,-109\}$, and let the two real Hilbert
symbols be the detectors. Restriction gives $108y=0$ and boundary phase
$11^2$, hence $2\varepsilon_{109}=0$. The real symbols are jointly injective
on $H[2]\cong C_2^2$ and annihilate $108x$, so the criterion yields
$\varepsilon_{109}=0$.

### Proposition 20.9 (the section parameter has two 109-adic preimages)

At the common residue $X=10$, put $p=109$ and use the golden, cyclotomic, and ramified equations

$$
f(X)=X^2+X-1,\qquad G(X)=\Phi_{108}(X)=X^{36}-X^{18}+1,\qquad
H(X)=(X-10)^2-p .
$$

Write $P=fGH$. The Hensel lifts of the common residue on the golden and cyclotomic branches are $\alpha\equiv a_f=9057\bmod p^2$ and $\tau\equiv a_G=8512\bmod p^2$, respectively. These residues are $10+83p$ and $10+78p$. Put $D_f=a_f+p^2\mathbb Z_p$ and $D_G=a_G+p^2\mathbb Z_p$.

Each restriction $P\colon D_i\to p^4\mathbb Z_p$ is bijective. Within either branch,

$$
v_p\bigl(P(n)-P(n')\bigr)=v_p(n-n')+2 \qquad (n\ne n').
$$

Every $A\in p^4\mathbb Z_p$ therefore has exactly two preimages in $10+p\mathbb Z_p$, one on each branch. For $e\ge4$, $A\bmod p^e$ and the branch label together determine precisely one residue $n\bmod p^{e-2}$. The branch label alone is one bit on this domain and can be read by testing whether $f(n)\equiv0\bmod p^2$.

**Proof.** For $n\equiv10\bmod p$, $H(n)/p\equiv-1\bmod p$. The roots of $f$ and $G$ at $10$ modulo $p$ are simple, with $f'(10)\equiv21$ and $G'(10)\equiv68\bmod p$. Consequently $v_p(f(n))\ge2$ holds exactly on $D_f$ and $v_p(G(n))\ge2$ holds exactly on $D_G$. The discs are disjoint. Outside their union in $10+p\mathbb Z_p$, all three factors have valuation one, so $v_p(P(n))=3$.

For $a\in\{a_f,a_G\}$ define $F_a(t)=P(a+p^2t)/p^4$. Since $P(a)\in p^4\mathbb Z$ and $P'(a)\in p^2\mathbb Z$, the constant and linear coefficients are integers. Also $P\bmod p$ is divisible by $(X-10)^4$, so the coefficient of $(X-a)^2$ in its Taylor expansion is zero modulo $p$. The factor $p^{2j}$ from substituting $X=a+p^2t$ handles all Taylor terms of degree $j\ge3$. Thus $F_a\in\mathbb Z[t]$, with all coefficients of degree at least two divisible by $p$. The remaining coefficients follow from evaluating $P$ and its derivative.

| $a$ | $f(a)/p^{d_f}\bmod p$ | $G(a)/p^{d_G}\bmod p$ | $H(a)/p\bmod p$ | $F_a(t)\bmod p$ |
| ---: | ---: | ---: | ---: | --- |
| $9057$ | $38$ with $d_f=2$ | $13$ with $d_G=1$ | $108$ | $51+54t$ |
| $8512$ | $4$ with $d_f=1$ | $60$ with $d_G=2$ | $108$ | $87+55t$ |

Here the linear coefficient is $P'(a)/p^2$. Modulo $p$ it is $21\cdot13\cdot108$ on the golden branch and $4\cdot68\cdot108$ on the cyclotomic branch. Both slopes are units. For any $y\in\mathbb Z_p$, the unique solution of $F_a(t)=y\bmod p$ lifts to a unique $t\in\mathbb Z_p$. Writing $F_a(t)=c_a+s_at+pU_a(t)$ with $s_a$ a unit and $U_a\in\mathbb Z[t]$, the divided difference is $s_a$ modulo $p$. Hence $v_p(F_a(t)-F_a(t'))=v_p(t-t')$. Rescaling the input by $p^2$ and the output by $p^4$ gives the stated valuation identity. This also gives the finite-precision inverse on each marked branch. ∎ [Simple-root lifting](https://stacks.math.columbia.edu/tag/03QD)

For example, the input sections $1197157$ and $555038$ lie on different branches and both give $P(n)\equiv p^4\bmod p^5$. The lift to a common exact value takes place in $\mathbb Z_p$. The glued intersection on either branch gives the thickness of the node with parameter $A=P(n)$, while the parameter loses the identity of the branch even at full precision. [Stable-node realization and precision threshold](../mathematics-of-hidden-information/109-and-the-geometry-of-hidden-information.md#the-precision-needed-to-recover-thickness)

## 21. Beyond splitting: canonicality, correction, controls, and closure

The vanishing of $\varepsilon_{109}$ proves that a section exists. It does not
by itself prove that the arithmetic diagram selects a unique section. This
section separates that canonicality question from existence, computes the
underlying derived correction carrier of the arithmetic star, supplies a
non-flat arithmetic control, extends secondary flatness to several quotient
axes, and replaces the remaining tabular class-number input by an executable
exact certificate.

### Theorem 21.1 (the residual canonicality defect is $C_{27}$)

Let $\mathcal S$ be the set of group-homomorphic sections of
$E_{109}\to C_{108}$. Then $\mathcal S$ is a torsor under

$$
\operatorname{Hom}(C_{108},H)\cong H
\cong C_2\times C_2\times C_{27}.
$$

Fix the explicit section $x_0$ from Theorem 20.6. Among its 108 translates:

1. 54 satisfy the same quadratic trace relation
   $x+\sigma x=\operatorname{res}_{K/\mathbb Q}\{11,-109\}$;
2. 27 have trivial values under both real Hilbert symbols; and
3. exactly 27 satisfy both conditions.

The surviving sections form the $C_{27}$-torsor $x_0+H[3^\infty]$.
Consequently transfer, quadratic conjugation, and the two real consumers
canonically determine the 2-primary part of the section but do not select its
3-primary translate.

**Proof.** Use the basis

$$
r=\{-1,-1\},\qquad s=\{-1,v\}
$$

of $H[2^\infty]\cong C_2^2$ from Theorem 20.6. Their real-signature vectors
are $(-1,-1)$ and $(1,-1)$. Quadratic conjugation swaps the real places, so in
additive coordinates

$$
\sigma(a,b,c)=(a+b,b,-c)
$$

on $C_2\times C_2\times C_{27}$. The action on the 3-primary part is $-1$
because corestriction lands in $K_2(\mathbb Z)\cong C_2$, while restriction
after corestriction is $1+\sigma$.

The trace condition on a translate by $h=(a,b,c)$ is
$(1+\sigma)h=(b,0,0)=0$, leaving $2\cdot27=54$ choices. Triviality of both
real signatures forces $a=b=0$, leaving exactly the 27 choices $(0,0,c)$;
all of them already satisfy the trace condition. ∎

Thus the explicit Steinberg section is distinguished but not yet canonical
from the existing consumers. A genuinely 3-primary consumer is necessary.

### Theorem 21.2 (the correction carrier of the three-branch node)

Let $R$ be the local ring of $A_{109}$ at its common closed point, let
$\widetilde R$ be its normalization, and let $k=\mathbb F_{109}$. Then

$$
0\longrightarrow R\longrightarrow\widetilde R
\longrightarrow k^2\longrightarrow0,
$$

and, for every $i\ge1$,

$$
\boxed{
\dim_k\operatorname{Tor}_i^R(k,\widetilde R)
=6\cdot2^{i-1}.
}
$$

Equivalently, the first dimensions are $6,12,24,48,\ldots$. The underlying
spectrum of the Land--Tamme correction ring
$k\mathbin{\odot}^{k^3}_R\widetilde R$ therefore has nonzero positive
homotopy in every degree.

**Proof.** The completed normalization is the product of three complete DVRs
with common residue field $k$. A minimal resolution of $k$ over their fiber
product is indexed in degree $i\ge1$ by length-$i$ branch words whose adjacent
letters differ. Hence

$$
\beta_i^R(k)=3\cdot2^{i-1},
\qquad
P_k^R(t)=\frac{1+t}{1-2t}.
$$

The normalization quotient is $k^2$. Tensoring the displayed normalization
sequence with $k$ shows

$$
\operatorname{Tor}_i^R(k,\widetilde R)
\cong\operatorname{Tor}_i^R(k,k)^{\oplus2}
$$

for all $i\ge1$; in degree one, injectivity of the diagonal map
$k\to k^3$ gives the same conclusion. Land--Tamme identify the underlying
spectrum of their correction ring with
$k\otimes_R^{\mathbb L}\widetilde R$ [15], whose positive homotopy groups are
these Tor groups. ∎

This computes the additive correction carrier. Section 22 determines its full
$E_1$ multiplication and $K$-theory and proves that the resulting 3-primary
consumer cannot select a point of the residual $C_{27}$-torsor.

### Proposition 21.3 (an arithmetic non-flat control)

Flatness is not automatic for number-field localization. Let $F$ be generated
by a root of

$$
X^6-793X^3+226981.
$$

Caputo proves that, at the prime 3, the localization sequence for every
$K_{2i}(F)_3$ is non-split even though the corresponding étale wild kernel is
trivial [16, Example 2]. The polynomial is irreducible, and modulo 3 it is

$$
(X+1)^6,
$$

consistent with the unique totally ramified prime used in the construction.
This is an arithmetic twisted control for the flat 109 specimen: local
vanishing alone does not force the global secondary extension to split.

### Theorem 21.4 (multi-axis secondary flatness)

Let

$$
A=\bigoplus_{j=1}^r C_{n_j}
$$

and let $0\to H\to E\to A\to0$ be an extension of finite abelian groups.
For the standard generator $c_j$ of the $j$th summand, choose a lift $x_j$ and
define

$$
\varepsilon_j=n_jx_j\pmod{n_jH}
\in H/n_jH.
$$

Then

$$
\boxed{
\operatorname{Ext}^1(A,H)
\cong\bigoplus_{j=1}^r H/n_jH,
}
$$

the extension is determined by the tuple
$(\varepsilon_1,\ldots,\varepsilon_r)$, and it splits if and only if every
axis class vanishes. The secondary flatness criterion of Theorem 20.8 may be
applied independently on each axis; jointly injective consumers on the
resulting torsion subgroups prove simultaneous flatness.

**Proof.** The functor $\operatorname{Ext}^1(-,H)$ takes finite direct sums in
the first variable to direct sums, and
$\operatorname{Ext}^1(C_n,H)\cong H/nH$. Under this identification the class
of a cyclic-axis restriction is $n$ times any generator lift. The full class
vanishes exactly when all its coordinates vanish. ∎

This is the extension-theoretic counterpart of intersecting filtrations and
simultaneous observers: several coarse quotient axes can carry independent
hidden holonomies.

### Theorem 21.5 (exact executable certificate for the $C_{19}$ class group)

The class group of $L=\mathbb Q(\zeta_{108})$ is exactly $C_{19}$, with the
following independent two-part certificate.

First, for the maximal real subfield $L^+$, PARI constructs the polynomial

$$
X^{18}-18X^{16}+135X^{14}-546X^{12}+1287X^{10}-1782X^8
+1386X^6-540X^4+81X^2-3.
$$

Its provisional class group is trivial, and `bnfcertify(B,1)` returns 1.
Because the true group is certified to be a quotient of the trivial group,

$$
h^+(L)=1.
$$

Second, enumerate the 18 odd characters by
$G\cong C_2\times C_{18}$, reduce each to its primitive conductor, and evaluate
the generalized Bernoulli sums exactly in $\mathbb Q(\zeta_{18})$. Their
product is

$$
\prod_{\chi\ \mathrm{odd}}L(0,\chi)=\frac{622592}{27}.
$$

The relative class-number formula, with 108 roots of unity and Hasse unit
index $Q_L=2$ (the standard cyclotomic unit-index theorem, since 108 is not a
prime power [2]), gives

$$
h^-(L)
=\frac{2\cdot108}{2^{18}}\frac{622592}{27}
=19.
$$

Therefore $h(L)=h^+(L)h^-(L)=19$, and a group of prime order 19 is cyclic.
The bundled exact certificate reproduces both computations; the degree-36
`bnfcertify` run is no longer needed.

## 22. The correction algebra and the canonicality no-go theorem

Section 21 computed only the additive homotopy groups of the Land--Tamme
correction ring. We now determine its multiplication, give a convergent model
for its full algebraic $K$-theory, compute its complete 3-primary $K$-theory,
and decide whether it can resolve the residual $C_{27}$ ambiguity.

Let $D_1,D_2,D_3$ be the completed DVR branches of the arithmetic star at its
common point, put

$$
B=D_1\times D_2\times D_3,qquad S=k^3,qquad k=\mathbb F_{109},
$$

and write

$$
R=B\times_S k,qquad
\mathcal C=k\mathbin{\odot}^{S}_R B.
$$

Thus $\mathcal C$ is the Land--Tamme correction $E_1$-ring and
$\pi_0\mathcal C=S$. Let $e_1,e_2,e_3$ be the primitive idempotents of $S$,
and define the off-diagonal $S$-bimodule

$$
V=\bigoplus_{i\ne j}k a_{ij},qquad
e_i a_{ij}e_j=a_{ij}.
$$

### Theorem 22.1 (the full correction multiplication is a path algebra)

There is an equivalence of $E_1$-$Hk$-algebras

$$
\boxed{
\mathcal C\simeq T_{HS}(\Sigma HV).
}
$$

Equivalently, $\pi_*\mathcal C$ is the graded path algebra of the complete
directed graph on three vertices without loops. A degree-$d$ basis element is
a branch word

$$
(i_0,i_1,\ldots,i_d),qquad i_{r-1}\ne i_r,
$$

and two words multiply by concatenation when the terminal vertex of the first
equals the initial vertex of the second; otherwise their product is zero.
Consequently

$$
\dim_k\pi_d\mathcal C=3\cdot2^d,qquad
\sum_{d\ge0}\dim_k\pi_d\mathcal C\,t^d=\frac3{1-2t}.
$$

**Proof.** Use the normalized conductor resolution associated to
$R=B\times_S k$. Each $D_i$ is a DVR, so its residue field has a two-term
minimal resolution. In the normalized resolution, a consecutive repetition
of the same branch contracts inside that two-term complex. The surviving
degree-$d$ summands are therefore indexed exactly by the displayed alternating
branch words. After tensoring with $k$, every remaining differential has a
coefficient in a branch maximal ideal and hence becomes zero.

The correction multiplication is the endomorphism-composition product in the
Land--Tamme construction, not the commutative multiplication on the ordinary
derived tensor product [15, Propositions 1.13--1.15]. On the normalized
resolution, composition joins the terminal branch of one word to the initial
branch of the next. It is zero when the idempotents do not match and is the
concatenated word when they do. Thus the strict normalized endomorphism DGA is
the tensor algebra on the six suspended arrows $a_{ij}$, proving the stated
$E_1$ equivalence. The dimension and Hilbert-series formulas follow by choosing
one of three initial vertices and one of two new vertices at each step. ∎

This explicitly exhibits why the correction multiplication differs from the
commutative multiplication on $k\otimes_R^{\mathbb L}B$: ordered branch
changes survive and concatenate.

### Theorem 22.2 (full $K$-theory model and exact 3-primary groups)

Let $M=\Sigma HV$. The augmentation $\mathcal C=T_{HS}(M)\to HS$ gives a
convergent description

$$
\boxed{
\operatorname{fib}\bigl(K(\mathcal C)\to K(S)\bigr)
\simeq \Sigma W(S;M),
}
$$

where $W(S;M)$ is the Lindenstrauss--McCarthy parametrized-endomorphism tower.
Its finite stages are built from the $C_m$-fixed points of the circular tensor
powers $M^{\otimes_S m}$, and the tower converges because $M$ is connected
[18]. This is a complete functorial model for the characteristic-primary part
of the correction $K$-theory.

The circular tensors split by closed branch words. Their number in length $m$
is

$$
c_m=\operatorname{tr}(A^m)=2^m+2(-1)^m,qquad A=J-I_3,
$$

and the number of primitive cyclic orbits is

$$
p_m=\frac1m\sum_{d\mid m}\mu(d)c_{m/d}.
$$

For every prime $\ell\ne109$, truncation induces an equivalence

$$
K(\mathcal C)^\wedge_\ell\simeq K(S)^\wedge_\ell.
$$

In particular, its 3-primary groups are exactly

$$
\boxed{
K_0(\mathcal C)^\wedge_3\cong\mathbb Z_3^3,qquad
K_{2m}(\mathcal C)^\wedge_3=0,qquad
K_{2m-1}(\mathcal C)^\wedge_3
\cong\left(C_{3^{3+v_3(m)}}\right)^3
}
$$

for $m\ge1$. Integrally, $K_0(\mathcal C)=\mathbb Z^3$ and
$K_1(\mathcal C)=(k^\times)^3\cong C_{108}^3$.

At the remaining prime 109, the Dundas--Goodwillie--McCarthy square gives the
exact normal form

$$
K(\mathcal C)^\wedge_{109}
\simeq
K(S)^\wedge_{109}
\mathop{\times}_{TC(S)^\wedge_{109}}
TC(\mathcal C)^\wedge_{109},
$$

and the primitive cyclic branch words above index its relative tower.

**Proof.** The tensor-algebra formula follows from Theorem 22.1. Since $M$ is
1-connective, the convergence theorem for the $K$-theory of a tensor algebra
on a connected bimodule applies [18]. The matrix $A$ has eigenvalues
$2,-1,-1$, giving $c_m$; Möbius inversion gives $p_m$.

The map $\mathcal C\to HS$ is an isomorphism on $\pi_0$. The
Dundas--Goodwillie--McCarthy theorem identifies its relative $K$-theory with
relative topological cyclic homology after completion [17]. Because both rings
are $H\mathbb F_{109}$-algebras, their relative $TC$ is $\ell$-adically trivial
for $\ell\ne109$. Hence the correction map is a $K$-equivalence at every such
prime. Quillen's finite-field calculation gives

$$
K_{2m}(k)=0,qquad K_{2m-1}(k)=C_{109^m-1}.
$$

Finally, the lifting-the-exponent identity
$v_3(109^m-1)=v_3(108)+v_3(m)=3+v_3(m)$ gives the displayed formula. The
statements about $K_0$ and $K_1$ follow from the corresponding invariance for
connective rings and the three idempotents of $S$. ∎

### Theorem 22.3 (correction $K$-theory cannot select a canonical section)

No 3-primary consumer functorially obtained from the correction ring and its
map $\mathcal C\to S$ distinguishes the 27 sections left by Theorem 21.1.

**Proof.** The sections differ by
$H[3^\infty]\cong C_{27}$ and have identical tame boundary on all three
branches. By Theorem 22.2,

$$
K(\mathcal C)^\wedge_3\xrightarrow{\ \sim\ }K(S)^\wedge_3.
$$

Thus every 3-complete correction $K$-class is determined by its three residue
classes. The 3-primary projection of the visible phase is

$$
11^4=35\pmod{109},
$$

of order 27, and its branch record is the diagonal tuple $(35,35,35)$.
Translation by any element of the hidden $C_{27}$ changes none of these
residues. All branch ratios are therefore 1, and all 27 sections have the same
image in $K(\mathcal C)^\wedge_3$. ∎

This closes the proposed correction-spectrum route to canonicality, but as a
no-go theorem rather than a selector. The correction algebra has abundant
positive homotopy and nontrivial 109-primary $K$-theory, yet at the prime 3 it
contains exactly the already-visible residue information. A canonical section,
if one exists, requires an external global 3-primary detector such as a
3-adic regulator, an étale Chern class, or a reciprocity character that acts
nontrivially on the tame-kernel $C_{27}$ itself.

## 23. Conclusion

The special role of 109 is not that it appears in many equations. It is that a
single residue phase can be followed through a complete chain of mathematical
consumers.

An infinite cyclic source acts on fold, golden, address, jet, and lift
carriers. The direct-fold compatibility is rigid at 109, and the full
equal-clock family shows exactly what that rigidity excludes. Filtration and
multifiltration theorems state when coarse observation loses information and
where it returns; the Rees theorem identifies the exact spectral page, and the
109-adic inverse theorems make recovery robust to certified noise and nonlinear
writers.

CRT turns four apparently different semiprime mechanisms into local
observability coordinates. The prime element $11-12\beta$ and the symbol
$\{11-12\beta,\beta\}$ emit the primitive residue phase 11. Localization
makes the hidden global lifts above a boundary word into a torsor of order 108,
while the structure calculation proves its translation group is
$C_2\times C_{54}$ rather than the cyclic visible group. Cyclotomic class
numbers and Stickelberger annihilation force the observed conductor-108 orbit.
The factoring panels supply polynomial-time decoders. Proposition 4.6 realizes
one of them as a classical $N$-only Williams $p+1$ search, Theorem 11.1 gives
the exact acquisition distribution of any finite portfolio, and Proposition
4.5 places every possible generic improvement in the cost and distribution of
acquired witnesses. The reciprocity fiber joins all three global arms while
the ramification obstruction explains why direct restriction of the golden
symbol into the ordinary common field loses the primitive phase. Over
$\mathbb Q_{109}$, the norm-residue class, Kato boundary, and Teichmüller phase
form a single derived étale pullback. Its local completeness and its inability
to contain the global $C_{19}$ class group are both proved. The unit
decomposition then separates the visible phase from its principal lift: the
first hidden digit is 54, quadratic inertia restores the sign killed by
squaring, and the resulting corrected carrier has the tame kernel's exact
$C_2\times C_{54}$ structure. The arithmetic resonance star then makes the
$C_{19}$ the actual Picard group of one glued ring. The class
$\varepsilon_{109}$ measures the translation induced by a full 108-step
visible phase cycle. Its vanishing proves that the cycle closes exactly in
the global extension. The visible cycle admits an explicit lift, each phase
still has 108 global lifts, and adjoining the cyclotomic Picard group after
descent gives the 2,052-point torsor. The secondary flatness theorem abstracts
the proof: a reference lift bounds the possible holonomy, and jointly
injective higher consumers decide whether it vanishes.
The post-splitting analysis makes the remaining ambiguity exact. Transfer and
the two real signatures select the 2-primary section but leave all 27
3-primary translates. The Land--Tamme correction carrier is correspondingly
not a discrete afterthought: its positive homotopy dimensions begin
$6,12,24,48$ and remain nonzero in every degree. The multi-axis theorem
extends the obstruction calculus to arbitrary finite abelian observer groups,
Caputo's field proves that non-flat arithmetic controls really occur, and the
two-part class-number certificate closes the cyclotomic $C_{19}$ input without
the infeasible degree-36 certification route.

This yields a precise mathematics of hidden information for one specimen:

> A symmetry or quotient can make a state invisible to one consumer while a
> compatible higher-order consumer retains and recovers it exactly.

The enduring object is not the number alone. It is the diagram of source,
carrier, observer, kernel, lift, and consumer that the number makes unusually
complete. The classification, collision, colon, and reciprocity theorems show
that this diagram extends beyond the original specimen without erasing the
limits of its evidence. The correction algebra is now explicit: it is the
suspended path algebra of the complete three-vertex quiver. Its full
$K$-theory is controlled by a convergent cyclic-word tower, and its 3-primary
groups are exactly those of the three residue fields. This proves that the
correction construction cannot select one point of the residual
$C_{27}$-torsor. The next canonicality test must therefore act directly on the
global 3-primary tame kernel rather than return to residue data in another
form.

## Acknowledgments

The computational investigation and manuscript development used Codex as a
collaborative coding and review system. All mathematical claims are stated with
their proof or theorem dependency, and the executable checks are bundled with
the paper.

## References

[1] C. A. Weibel. *The K-book: An Introduction to Algebraic K-theory*.
Graduate Studies in Mathematics 145, American Mathematical Society, 2013.
[Author PDF](https://www.sas.rochester.edu/mth/sites/doug-ravenel/otherpapers/Kbook.pdf).

[2] L. C. Washington. *Introduction to Cyclotomic Fields*, second edition.
Graduate Texts in Mathematics 83, Springer, 1997.
[Springer](https://link.springer.com/book/10.1007/978-1-4612-1934-7).

[3] D. Quillen. Higher algebraic K-theory I. In *Algebraic K-Theory I: Higher
K-Theories*, Lecture Notes in Mathematics 341, pp. 85–147, Springer, 1973.
[DOI](https://doi.org/10.1007/BFb0067053).

[4] J. Tate. Symbols in arithmetic. In *Actes du Congrès International des
Mathématiciens*, Nice, 1970, volume 1, pp. 201–211, 1971.

[5] T. Lengyel. The order of the Fibonacci and Lucas numbers. *The Fibonacci
Quarterly* 33(3):234–239, 1995.

[6] The PARI Group. General number fields: `bnfinit` and `bnfcertify`.
[PARI/GP reference manual](https://pari.math.u-bordeaux.fr/dochtml/ref/General_number_fields.html).

[7] A. Meurer, C. P. Smith, M. Paprocki, O. Čertík, S. B. Kirpichev,
M. Rocklin, A. Kumar, S. Ivanov, J. K. Moore, S. Singh, T. Rathnayake,
S. Vig, B. E. Granger, R. P. Muller, F. Bonazzi, H. Gupta, S. Vats,
F. Johansson, F. Pedregosa, M. J. Curry, A. R. Terrel, Š. Roučka,
A. Saboo, I. Fernando, S. Kulal, R. Cimrman, and A. Scopatz. SymPy:
symbolic computing in Python. *PeerJ Computer Science* 3:e103, 2017.
[DOI](https://doi.org/10.7717/peerj-cs.103).

[8] L.-T. Deng and Y.-X. Li. An application of Birch--Tate formula to tame
kernels of real quadratic number fields. *Proceedings of the Indian Academy of
Sciences (Mathematical Sciences)* 134:26, 2024.
[DOI](https://doi.org/10.1007/s12044-024-00793-3).

[9] J. Browkin. On the $p$-rank of the tame kernel of algebraic number fields.
*Journal für die reine und angewandte Mathematik* 432:135--149, 1992.
[DOI](https://doi.org/10.1515/crll.1992.432.135).

[10] M. Ekerå. On completely factoring any integer efficiently in a single run
of an order-finding algorithm. *Quantum Information Processing* 20:205, 2021.
[DOI](https://doi.org/10.1007/s11128-021-03069-1).

[11] H. C. Williams. A $p+1$ method of factoring. *Mathematics of
Computation* 39(159):225--234, 1982.
[DOI](https://doi.org/10.1090/S0025-5718-1982-0658227-7).

[12] J. M. Pollard. Theorems on factorization and primality testing.
*Mathematical Proceedings of the Cambridge Philosophical Society*
76(3):521--528, 1974.
[DOI](https://doi.org/10.1017/S0305004100049252).

[13] A. S. Merkur'ev and A. A. Suslin. K-cohomology of Severi--Brauer
varieties and the norm residue homomorphism. *Mathematics of the USSR-Izvestiya*
21(2):307--340, 1983.
[DOI](https://doi.org/10.1070/IM1983v021n02ABEH001793).

[14] K. Kato. A generalization of local class field theory by using
$K$-groups. I. *Journal of the Faculty of Science, University of Tokyo,
Section IA, Mathematics* 26(2):303--376, 1979.
[Repository](https://doi.org/10.15083/00077072).

[15] M. Land and G. Tamme. On the $K$-theory of pullbacks. *Annals of
Mathematics* 190(3):877--930, 2019.
[DOI](https://doi.org/10.4007/annals.2019.190.3.4).

[16] L. Caputo. Splitting in the $K$-theory localization sequence of number
fields. *Journal of Pure and Applied Algebra* 215(4):485--495, 2011.
[DOI](https://doi.org/10.1016/j.jpaa.2010.06.001).

[17] S. Raskin. On the Dundas--Goodwillie--McCarthy theorem. 2018.
[arXiv](https://arxiv.org/abs/1807.06709).

[18] A. Lindenstrauss and R. McCarthy. On the algebraic $K$-theory of formal
power series. *Journal of Topology* 5(1):165--189, 2012.
[arXiv](https://arxiv.org/abs/1010.6040).

