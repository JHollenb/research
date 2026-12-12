---
title: "How many questions does it take to see a matroid’s roots?"
type: technical-blog
status: draft
date: 2026-11-24
author: Jacob Hollenbeck
tags: [hidden-information, matroids, decision-trees, query-complexity, real-rootedness, 109]
---

# How many questions does it take to see a matroid’s roots?

Give an algorithm the points, lines, and rank-three flats of a rank-five
matroid. Give it the dual Chow coefficients modulo $q^{17}$ as well, for an
odd prime $q\ge17$. There are two matroids in the family for which all those
inputs agree. One has four real roots and the other has zero. Every algorithm
using only those inputs faces the same ambiguity. The case $q=109$ is the
worked numerical instance. The 109 construction ([archive reference 1](#research-archive-1))

What if the algorithm can ask for the **full rank of any set**? The root
condition becomes decidable, but a different limit appears. On the
coalescence family at 109, some hidden selection of hyperplanes forces an
exact deterministic algorithm to make all $109^{16}$ rank queries in the
worst case. Even an adaptive randomized algorithm with error at most $1/3$
needs at least $1.27\times10^{32}$ queries in expectation on some input,
rounded to three significant figures. Across field sizes the order of
growth is $\Theta(n^{16/7})$ on this family, where $n$ is the number of
matroid elements. These counts apply when the algorithm is given the
ground set and the public construction and learns which blocks were
selected through the oracle.

## Which conjectures failed?

Caiolo, Ferroni, and Hoster conjectured that every matroid’s dual Chow
polynomial has only real, nonpositive roots and proposed the corresponding
real-rootedness and interlacing statement for the dual right augmented
polynomial. The rank-five construction in Cinna Davis’s *Solved
Conjectures* repository gives a dual Chow quartic with no real roots and a
dual right augmented quintic with only one real root. Our follow-up shows
that **strict coefficient log-concavity still holds for both polynomials
in every rank-five matroid**. An algorithm that accepts log-concavity as a
certificate of real-rootedness gives the wrong answer on this family.
[Caiolo–Ferroni–Hoster, Conjecture 7.3](https://arxiv.org/html/2605.28474v1#S7.SS2) ·
[Davis’s counterexample](https://github.com/1337isnot1337/solved-conjectures/blob/main/results/caiolo-ferroni-hoster/PROOF.md) ·
Our rank-five proof ([archive reference 2](#research-archive-2))

Binder and Vecchi conjectured real-rootedness for all refined
Hodge–Poincaré polynomials. The ordinary Chow counterexamples of Bérczi,
Coron, Eur, and Li settle degree zero. Our follow-up shows that even among
simple matroids there are counterexamples in each fixed positive
homological degree. Those coefficients fail log-concavity as well. The
oracle lower bound below concerns the real-rootedness of the **dual Chow
polynomial** in the rank-five family.
[Binder–Vecchi, Conjecture 1.5](https://arxiv.org/html/2609.15946v1#S1) ·
Positive-degree proof ([archive reference 3](#research-archive-3))

## One query can read one block

The standard matroid **independence oracle** answers whether a requested
set is independent. A **rank oracle** returns the size of a largest
independent subset of any requested set. An algorithm may choose its next
query using every answer so far. These are the black-box interfaces used
in matroid optimization, including work on basis finding and matroid
intersection. [Edmonds on matroid greedy optimization](https://deltadbu.github.io/UCAS_algorithm_course/Lectures/Edmonds1971.pdf) ·
[Rank and independence oracles in matroid intersection](https://drops.dagstuhl.de/storage/00lipics/lipics-vol349-wads2025/html/LIPIcs.WADS.2025.50/LIPIcs.WADS.2025.50.html)

The construction starts from a rank-five matroid $M_0$ and lists
$m=q^{16}$ candidate blocks. A hidden subset $J$ of the blocks is
coalesced. All $2^m$ choices define valid matroids $M_J$. The construction
preserves every independent set of size at most four. A five-element
basis of $M_0$ is removed exactly when it lies inside a selected block.
Distinct blocks intersect in rank at most three, so each basis belongs to
at most one candidate. That is how each selected block changes the
matroid independently of the other selections.
[The independent-set construction](https://github.com/1337isnot1337/solved-conjectures/blob/main/results/caiolo-ferroni-hoster/PROOF.md#construction-and-matroid-verification)

Consider a full rank query on an arbitrary set $A$. If its old rank is
at most four, the answer is fixed. If its old rank is five, the new rank
falls to four exactly when $A$ is contained in a selected block. To see
the reverse implication, choose an old independent four-set $I\subseteq A$.
If every extension of $I$ inside $A$ is dependent after coalescence, all
elements of $A$ outside the old closure of $I$ belong to the same selected
block, since at most one block contains $I$. The block also contains the
old closure of $I$ because it is a flat in the geometry before truncation.
Thus it contains $A$. It follows that even an arbitrarily large query
reveals at most one bit of $J$. Conversely, for any candidate block one
can query a fixed old basis inside it to read that bit.

In particular, the capped oracle $A\mapsto\min(4,\operatorname{rank}(A))$
gives identical answers for every $J$. This holds even for adaptive
queries on arbitrarily large sets.

## Real-rootedness becomes a threshold decision

Write $b=|J|$. Each coalesced block contributes the same correction to
the flag counts. The three gamma coefficients of the dual Chow quartic
therefore depend affinely on $b$, and their discriminant $D(b)$ is
quadratic in $b$. The starting polynomial has a positive discriminant.
At full coalescence the discriminant is negative for every prime power
$q\ge17$. A quadratic with opposite endpoint signs has a unique crossing
in the interval. With the positive constant and leading gamma
coefficients, $D\ge0$ gives a real-rooted quartic and $D<0$ gives zero
real roots. Thus the decision is whether $b$ has reached a threshold $k$.
At $q=109$, the first count on the nonreal side is
$k=380139205461476571302800626463294$.
The threshold calculation at 109 ([archive reference 4](#research-archive-4)) ·
[The full-coalescence sign certificate](https://github.com/1337isnot1337/solved-conjectures/blob/main/results/caiolo-ferroni-hoster/PROOF.md#dual-gamma-polynomial-certificate)

For the starting sign across field sizes, the uncoalesced flags come
from the product of the eight-dimensional subspace lattice and the
Boolean lattice on $q^4$ points. Substituting those flags in the gamma
formula gives a degree-44 polynomial $D(0)$ in $q$, with leading
coefficient 9, 39 positive coefficients and six zero coefficients. In
particular it is positive for $q>0$. The starting and ending $g_2$ are
positive, so the interpolated $g_2$ stays positive throughout.
[Flag recurrence and gamma formula](https://github.com/1337isnot1337/solved-conjectures/blob/main/results/caiolo-ferroni-hoster/PROOF.md#exact-flag-enumeration)

This is the classical **decision-tree model** for a threshold on $m$
hidden bits. An adversary can answer the first $k-1$ distinct block
queries with ones and every later query with zeros. Until the final bit
is read, both answers remain possible. Reading all bits also suffices,
so the deterministic worst-case query count is exactly $m$ for either
oracle. The lower bound holds for rank queries and the scan uses only
independence queries on old bases.
[Decision trees and sensitivity](https://homepages.cwi.nl/~rdewolf/publ/other/tcs.pdf)

Randomization still requires a constant fraction of the bits. Fix a
selection with exactly $k$ ones and compare it with each of the $k$
selections obtained by removing one block. Run the two algorithms with
the same random choices. Their answers can differ only if the run
queries the block where the inputs differ. If the allowed error is
$\varepsilon$, their answers must differ with probability at least
$1-2\varepsilon$. Summing over the $k$ choices gives at least
$(1-2\varepsilon)k$ expected queries. Starting from $k-1$ gives the
analogous bound $(1-2\varepsilon)(m-k+1)$. Together these yield

$$
 (1-2\varepsilon)\max\{k,m-k+1\}
 \ge (1-2\varepsilon)(m+1)/2,
$$

and hence $\Omega(m)$ for any fixed $\varepsilon<1/2$, without any estimate
of the threshold location. The ground set has
$n=1+q+\cdots+q^7+q^4=\Theta(q^7)$ elements, so $m=q^{16}$ gives the
claimed exponent. The hard inputs can differ in a single block.

## How the residue changes the answer

Now report a different statistic. Let $P_q(x)$ be the per-block change in the
dual Chow quartic, so $H_b^*=H_0^*+bP_q$. The three per-block gamma
differences are

$$
 -q^6,\qquad -q^2(3q^4+5q^3+7q^2+5q+2),\qquad
 -2q(q+1)^2(q^2+1).
$$

They are all divisible by $q$, while the $x^2$ coefficient satisfies

$$
  [x^2]P_q(x)=qu_q,\qquad
  u_q\equiv-2(q+1)^2(q^2+1)\equiv-2\pmod q.
$$

Thus $u_q$ is a unit for every odd prime $q$. If the coefficients are
reported modulo $q^{17}$ and the baseline is known, subtract the baseline’s
$x^2$ coefficient, divide by $q$, and multiply by the inverse of $u_q$. The
result is $b\bmod q^{16}$. Since $0\le b\le q^{16}$, the only collision is
between **no blocks and all blocks**. At precision $q^{18}$ the same
arithmetic recovers the whole block count. The depths 17 and 18 come from
$m=q^{16}$; nothing in this modular step is special to 109.
The 109 instance ([archive reference 1](#research-archive-1))

Here is the resulting observer-fiber comparison. It is not a speedup between
algorithms receiving the same input: the coefficient observer is being handed
a polynomial statistic that the rank-only algorithm must infer.

| Declared observer | Information remaining about $b$ |
| --- | --- |
| Capped rank at four | All block selections lie in one observer fiber |
| Coefficients modulo $q^{17}$ | Only the endpoint pair $0,q^{16}$ collides |
| Coefficients modulo $q^{18}$ | $b$ is recovered exactly |
| Full-rank oracle | Each query can expose at most one block bit; exact decision takes $q^{16}$ queries deterministically |

Combining the $q^{17}$ coefficient report with one rank query distinguishes
the two endpoints, but that is a joint-observer statement, not a generic
query-complexity acceleration. This is a foundational **algorithm model**.
Edmonds’s greedy algorithm
uses the same independence interface to find a maximum-weight basis in
at most $n$ independence queries. The root question on that interface
requires many more queries because its answer can change at any of a
large number of individual blocks. With the block count supplied, a
single discriminant sign decides the root question in this family. The
input determines whether the work is inspecting the matroid or testing
a quadratic. [Edmonds’s greedy algorithm](https://deltadbu.github.io/UCAS_algorithm_course/Lectures/Edmonds1971.pdf)

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/blog.md#the-two-visibility-depths-at-109`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/matroid-follow-up.md#why-rank-five-retains-log-concavity`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/matroid-follow-up.md#the-rank-nine-certificate`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/blog.md#how-many-hyperplanes-does-it-take`
