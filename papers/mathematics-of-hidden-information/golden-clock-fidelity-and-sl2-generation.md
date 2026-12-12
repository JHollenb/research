---
title: "Golden-clock fidelity and SL_2 generation at 109"
type: research-note
status: draft
date: 2026-11-30
author: Jacob Hollenbeck with Claude
tags:
  - research
  - mathematics
  - hidden-information
  - base-109
  - golden-ratio-bridge
  - weyl-heisenberg
  - quantum-state-discrimination
  - binary-icosahedral
  - p-adic-groups
---

# Golden-clock fidelity and SL_2 generation at 109

This note gives complete proofs of two results that the drafts only sketch, and of a third that places the first in a general dichotomy.

Result 1 is the return-time fidelity law for the finite quantum golden map (the draft's "Theorem 3"), together with equation (1) on which it rests and the optimal coherent read of the top-digit clock.
Source: [Gaussian and golden observer geometry, §3.2–§3.4](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#3-the-golden-map-and-its-quantum-return-times) and Even and odd returns of the golden map ([archive reference 1](#research-archive-1)).

Result 2 is the statement that the two golden reductions of the binary icosahedral group generate $\mathrm{SL}_2(\mathbb Z/109^e)$ for every $e\ge1$.
Source: [The icosahedral quotient of the 109 map, lines 58–63 and 115–123](../hidden-information-109/icosahedral-and-poincare.md#the-iwasawa-lift-of-the-dimension-ladder).

Result 3 (§6) says which symmetries survive a reading at precision $p^m$. Symmetries of finite order are hidden only at $p=2$, $m=1$, and only as involutions; this is Minkowski's classical theorem and the fact that forces Anthropic's lattice paper 01 to work at $p=2$. Symmetries of infinite order are hidden at every level of every prime, and for $\mathrm{SL}_2(\mathbb Z)$ at odd $p$ their hidden layers obey the fidelity law of Result 1 with a shift $k$. This holds for every such element read from a suitable stabilizer start state, and from the position state whenever the element's upper-right entry is a unit modulo $p$, as it is for the golden map.
Source: Where Anthropic's formal-math papers meet the hidden-information work ([archive reference 2](#research-archive-2)).

Every statement carries one of three labels.
**Proved here** means the proof is written out in this note.
**Verified by computation** means the stated fact was checked by the script code/golden_clock_fidelity_check.py ([archive reference 3](#research-archive-3)), and the note says what was computed.
**Cited** means the fact is standard and is used with a named reference, without proof here.

No claim in either draft turned out to be false at $p=109$.
Several steps needed an extra hypothesis or an omitted argument, and these are listed with line numbers in §7.

## 1. Setup and conventions

### 1.1 The golden matrix

Let $Q=\begin{pmatrix}1&1\\1&0\end{pmatrix}$ and $C=Q^2=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, with $F_0=0$, $F_1=1$ the Fibonacci numbers.

**Lemma 1.1.** *(Proved here.)* For every integer $t\ge1$,

$$
C^t=\begin{pmatrix}F_{2t+1}&F_{2t}\\F_{2t}&F_{2t-1}\end{pmatrix},\qquad \det C=1,\qquad C^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}\in\mathrm{SL}_2(\mathbb Z).
$$

*Proof.* $Q^n=\begin{pmatrix}F_{n+1}&F_n\\F_n&F_{n-1}\end{pmatrix}$ for $n\ge1$ by induction, since multiplying by $Q$ applies $F_{k+1}=F_k+F_{k-1}$ to each column, and $C^t=Q^{2t}$. $\square$

Since $C\in\mathrm{SL}_2(\mathbb Z)$, every power $C^n$ with $n\in\mathbb Z$ is an integer matrix of determinant one, and congruences between such matrices are entrywise.

### 1.2 Weyl operators

Fix an odd prime $p$ and an integer $e\ge1$, and put $N=p^e$ and $R=\mathbb Z/N\mathbb Z$.
The Hilbert space is $\mathbb C^N$ with orthonormal basis $|z\rangle$, $z\in R$.
Put $\omega=e^{2\pi i/N}$; for $r\in R$ the number $\omega^r$ is well defined.
Since $N$ is odd, $2$ is invertible in $R$, and $r/2$ means $r\cdot2^{-1}\in R$.
Phase-space labels are column vectors $v=(q,m)^{\mathsf T}\in R^2$, and

$$
D(q,m)|z\rangle=\omega^{m(z+q/2)}|z+q\rangle,\qquad X=D(1,0),\qquad Z=D(0,1).
$$

Then $X|z\rangle=|z+1\rangle$, $Z|z\rangle=\omega^z|z\rangle$, $ZX=\omega XZ$, and $D(q,m)=\omega^{qm/2}X^qZ^m$.

**Lemma 1.2.** *(Proved here.)*
(a) $\langle z|D(q,m)|z\rangle=0$ if $q\ne0$ and $=\omega^{mz}$ if $q=0$.
(b) $|x\rangle\langle x|=N^{-1}\sum_{m\in R}\omega^{-mx}D(0,m)$.
(c) An operator commuting with $X$ and $Z$ is a scalar.
(d) If $D(v)=cD(w)$ for a scalar $c$, then $v=w$.

*Proof.* (a) $D(q,m)$ maps $|z\rangle$ to a multiple of $|z+q\rangle$. (b) Both sides are diagonal, and the right side has diagonal entry $N^{-1}\sum_m\omega^{m(z-x)}=\delta_{zx}$. (c) $Z$ has the distinct eigenvalues $\omega^z$, so a commuting operator is diagonal; commuting with $X$ forces all diagonal entries to be equal. (d) Comparing which basis vector $|z\rangle$ is sent to gives equal shifts, and then $\omega^{mz}=c'\omega^{m'z}$ for all $z$ forces $m=m'$. $\square$

### 1.3 The golden unitary

Let $\widehat L|z\rangle=\omega^{z^2/2}|z\rangle$ and let $\mathcal F|z\rangle=N^{-1/2}\sum_k\omega^{-kz}|k\rangle$ be the negative-phase Fourier transform. Put

$$
U=\mathcal F^\dagger\,\widehat L^{-1}\,\mathcal F\,\widehat L .
$$

**Lemma 1.3 (covariance).** *(Proved here; also verified by computation.)* For every $v\in R^2$,

$$
U\,D(v)\,U^\dagger=D(Cv),\qquad\text{hence}\qquad U^n D(v)U^{-n}=D(C^nv)\quad(n\in\mathbb Z).
$$

*Proof.* First, $\widehat LD(q,m)\widehat L^{-1}|z\rangle=\omega^{-z^2/2+m(z+q/2)+(z+q)^2/2}|z+q\rangle=\omega^{(m+q)(z+q/2)}|z+q\rangle$, so $\widehat LD(v)\widehat L^{-1}=D(\Lambda v)$ with $\Lambda=\begin{pmatrix}1&0\\1&1\end{pmatrix}$.
Second, a direct computation gives $\mathcal FX\mathcal F^\dagger=Z^{-1}$ and $\mathcal FZ\mathcal F^\dagger=X$, so $\mathcal FD(q,m)\mathcal F^\dagger=\omega^{qm/2}Z^{-q}X^m=\omega^{qm/2-qm}X^mZ^{-q}=D(m,-q)$, that is, $\mathcal FD(v)\mathcal F^\dagger=D(Jv)$ with $J=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$.
Composing the four conjugations in the order they act gives $UD(v)U^\dagger=D(J^{-1}\Lambda^{-1}J\Lambda v)$, and

$$
J^{-1}\Lambda^{-1}J=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad \begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}1&0\\1&1\end{pmatrix}=C. \qquad\square
$$

The script applies $U$ to random vectors by FFT and checks $UD(v)\psi=D(Cv)U\psi$ for $(p,e)\in\{(3,3),(5,3),(7,3),(11,2),(13,2),(109,1),(109,2)\}$ and several $v$. The error is below $5\times10^{-13}$ in every case. As a negative control at $p=11$, $e=2$, the error is $2.1\times10^{-15}$ with $C$ and at least $3.8$ with the wrong matrix $\begin{pmatrix}1&1\\1&2\end{pmatrix}$.

**Corollary 1.4 (projective order).** *(Proved here.)* $U^n$ is a scalar if and only if $C^n\equiv I\pmod N$.

*Proof.* If $C^n\equiv I$, then $U^n$ commutes with $X$ and $Z$ and is scalar by Lemma 1.2(c). If $U^n=c$, then $D(C^nv)=D(v)$ for all $v$, so $C^nv=v$ by Lemma 1.2(d). $\square$

### 1.4 Hypotheses

Sections 2–4 use the following hypotheses, and each statement names the ones it uses.

- **(H0)** $p$ is an odd prime, $e\ge1$, $N=p^e$.
- **(H1)** $h\ge1$ is an integer with $C^h\equiv I\pmod p$. Define the integer matrix $A$ by $C^h=I+pA$.
- **(H2)** $A_{12}\not\equiv0\pmod p$. By Lemma 1.1, $pA_{12}=F_{2h}$, so (H2) says $v_p(F_{2h})=1$.
- **(H3)** $e\ge2$ (needed only for the top-digit clock, §4).
- **(H4)** $p\equiv1\pmod 4$ (needed only to put the two-copy formulas in the form printed in the draft; the general form is given).

Because $\det(I+pA)=1$, we have $p\,\mathrm{tr}A+p^2\det A=0$, so $\mathrm{tr}A\equiv0\pmod p$ and $A_{22}\equiv-A_{11}\pmod p$.

**Facts at $p=109$.** *(Verified by computation, exact integers.)*
The roots of $X^2-3X+1$ modulo 109 are 12 and 100, with $12\cdot100\equiv1$.
$12^{18}\equiv45$, $12^{27}\equiv-1$, $12^{54}\equiv1\pmod{109}$, so the order of 12 divides 54 but neither 27 nor 18, and hence equals 54.
The order of $C$ modulo 109 is $h=54$.
$C^{54}\equiv I+109A\pmod{109^2}$ with $A\equiv\begin{pmatrix}13&26\\26&-13\end{pmatrix}\equiv13(2C-3I)\pmod{109}$.
The Hensel lift $\lambda\equiv9059\pmod{109^2}$ of 12 has $\lambda^{54}\equiv1+55\cdot109$, and $\lambda^{-54}\equiv1-55\cdot109\pmod{109^2}$; also $13\cdot21\equiv55$ and $2\cdot12-3=21$, $2\cdot100-3\equiv-21$.
$v_{109}(F_{108})=1$.
So (H0)–(H2) hold with $h=54$ and $A_{12}=26$, and $109\equiv1\pmod4$ gives (H4).

**What is specific to 109.** *(Verified by computation for the listed primes; the Wall–Sun–Sun equivalence is Cited.)*
(H1) holds for every odd prime with $h=h_p$, the order of $C$ modulo $p$.
(H2) with $h=h_p$ holds for every odd prime $p\le61$ and for $p=101,109$; the script lists $(p,h_p)$ for these, for example $(3,4)$, $(5,10)$, $(7,8)$, $(11,5)$, $(13,14)$, $(53,54)$, $(109,54)$, all with $v_p(F_{2h_p})=1$.
For $p\ne5$, $h_p$ divides $p-\left(\frac5p\right)$, and by the classical valuation law for Fibonacci numbers (Lucas; see Lengyel 1995) $v_p(F_{2h_p})=v_p(F_{p-(5/p)})$, so (H2) fails exactly at Wall–Sun–Sun primes, of which none is known (Wall 1960; Sun and Sun 1992). Even there the fidelity law holds in the shifted form of Corollary 6.5.
Nothing in §§2–4 uses the value 54 or the number 109 beyond (H0)–(H4); the 109-specific content is the values $h=54$, $A\equiv13(2C-3I)$, $A_{12}/2=13$, and $109\equiv1\pmod4$.

## 2. Equation (1)

**Lemma 2.1 ($p$-power lifting).** *(Proved here.)* Let $p$ be an odd prime, $k\ge1$, and $M=I+p^kB$ with $B$ an integer matrix (or a matrix over $\mathbb Z/p^K$ for any $K$).
(a) $M^p\equiv I+p^{k+1}B\pmod{p^{k+2}}$.
(b) For every integer $u\ge0$, $M^u\equiv I+up^kB\pmod{p^{k+1}}$.
(c) If moreover $M\in\mathrm{SL}_2(\mathbb Z)$, then (b) holds for all $u\in\mathbb Z$.

*Proof.* (a) By the binomial theorem, $M^p=\sum_{i=0}^p\binom pi p^{ik}B^i$. The terms $i=0,1$ give $I+p^{k+1}B$. For $2\le i\le p-1$, $p\mid\binom pi$, so the term is divisible by $p^{1+ik}$ and $1+ik\ge1+2k\ge k+2$. For $i=p$ the term is divisible by $p^{pk}$ and $pk\ge3k\ge k+2$. (b) Every term with $i\ge2$ is divisible by $p^{2k}$ and $2k\ge k+1$. (c) $\det M=1$ gives $p^k\mathrm{tr}B=-p^{2k}\det B$, so $\mathrm{tr}B\equiv0\pmod{p^k}$. Cayley–Hamilton gives $M^{-1}=(\mathrm{tr}M)I-M=I+p^k\big((\mathrm{tr}B)I-B\big)\equiv I-p^kB\pmod{p^{k+1}}$, and (b) applied to $M^{-1}$ gives the negative powers. $\square$

The hypothesis that $p$ is odd is used in (a): for $p=2$, $k=1$ the term $\binom22p^{2}B^2$ is not divisible by $p^{3}$.

**Proposition 2.2 (equation (1)).** *(Proved here; verified by computation at $p=109$.)* Assume (H0) and (H1). For every nonzero integer $m$, write $s=1+v_p(m)$ and $u=m/p^{s-1}$, so $p\nmid u$. Then

$$
C^{hm}\equiv I+p^s\,u\,A\pmod{p^{s+1}}. \tag{1}
$$

*Proof.* We show by induction on $r\ge0$ that $C^{hp^r}=I+p^{r+1}B_r$ with $B_r$ an integer matrix and $B_r\equiv A\pmod p$. For $r=0$ take $B_0=A$. If it holds for $r$, Lemma 2.1(a) with $k=r+1$ gives $C^{hp^{r+1}}=(I+p^{r+1}B_r)^p\equiv I+p^{r+2}B_r\pmod{p^{r+3}}$, so $B_{r+1}\equiv B_r\equiv A\pmod p$. Now $C^{hm}=(C^{hp^{s-1}})^u=(I+p^sB_{s-1})^u$, and Lemma 2.1(c) gives $C^{hm}\equiv I+up^sB_{s-1}\equiv I+p^suA\pmod{p^{s+1}}$, because $p^s(B_{s-1}-A)\equiv0\pmod{p^{s+1}}$. $\square$

Only $A\bmod p$ enters (1), which is why the draft may write $A=13(2C-3I)\pmod p$.
The script checks (1) at $p=109$, $h=54$ with exact integers for all $0<|m|\le400$ and for $m=\pm u\,109^k$ with $k\le4$ and $u\in\{1,2,5,54,108,110\}$: 848 values of $m$, no failures.

**Corollary 2.3 (entries of a return).** *(Proved here.)* Assume (H0)–(H2). Let $j\ne0$, put $s_j=\min\{e,1+v_p(j)\}$, and write $C^{hj}\equiv\begin{pmatrix}a&b\\c&d\end{pmatrix}\pmod{p^e}$.
If $s_j<e$, then $a\equiv d\equiv1\pmod{p^{s_j}}$ and $\gcd(b,p^e)=p^{s_j}$.
If $s_j=e$, then $C^{hj}\equiv I\pmod{p^e}$.

*Proof.* Apply (1) with $m=j$ and $s=1+v_p(j)$. Then $a\equiv1+p^suA_{11}$, $d\equiv1+p^suA_{22}$, $b\equiv p^suA_{12}\pmod{p^{s+1}}$. If $s<e$, then $u$ and $A_{12}$ are units modulo $p$ by (H2), so $b$ has $p$-adic valuation exactly $s$, and $s<e$ makes this visible modulo $p^e$. If $s\ge e$, then $C^{hj}\equiv I\pmod{p^s}$, hence modulo $p^e$. $\square$

This is the step the draft states as "(1) gives $v_p(b)=s_j$" (geometry109 line 268). It needs $A_{12}\not\equiv0$, which is (H2) and holds at 109 since $A_{12}=26$.

**Corollary 2.4 (order at depth $e$).** *(Proved here; verified by computation at 109 for $e\le6$.)* Assume (H0), (H1) with $h$ equal to the order of $C$ modulo $p$, and $A\not\equiv0\pmod p$ (implied by (H2)). Then the order of $C$ modulo $p^e$ is $hp^{e-1}$, and by Corollary 1.4 this is also the projective order of $U$. At $p=109$ the order is $54\cdot109^{e-1}$.

*Proof.* If $C^n\equiv I\pmod{p^e}$, then $C^n\equiv I\pmod p$, so $n=hm$. If $m\ne0$ and $s=1+v_p(m)<e$, then (1) shows $C^{hm}\not\equiv I\pmod{p^{s+1}}$, since $p^suA\not\equiv0\pmod{p^{s+1}}$. So $C^{hm}\equiv I\pmod{p^e}$ if and only if $v_p(m)\ge e-1$. $\square$

## 3. The position law and the fidelity theorem

**Lemma 3.1 (position law).** *(Proved here.)* Let $N$ be odd, $G=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in\mathrm{SL}_2(\mathbb Z/N)$, and let $U_G$ be a unitary with $U_GD(v)U_G^\dagger=D(Gv)$ for all $v$. Put $g=\gcd(b,N)$. For all $x,z\in\mathbb Z/N$,

$$
|\langle z|U_G|x\rangle|^2=\begin{cases}g/N,& z\equiv ax\pmod g,\\0,&\text{otherwise.}\end{cases}
$$

*Proof.* $|\langle z|U_G|x\rangle|^2=\langle z|U_G|x\rangle\langle x|U_G^\dagger|z\rangle$, and by Lemma 1.2(b) and covariance,

$$
U_G|x\rangle\langle x|U_G^\dagger=\frac1N\sum_{m}\omega^{-mx}D(bm,dm).
$$

By Lemma 1.2(a) the diagonal entry of $D(bm,dm)$ at $z$ vanishes unless $bm\equiv0\pmod N$, and then it equals $\omega^{dm(z+bm/2)}=\omega^{dmz}$. The $m$ with $bm\equiv0$ are $m=(N/g)k$, $0\le k<g$. Hence the probability is $N^{-1}\sum_{k=0}^{g-1}e^{2\pi ik(dz-x)/g}$, which is $g/N$ if $dz\equiv x\pmod g$ and $0$ otherwise. Since $g\mid b$, $ad\equiv1\pmod g$, so $dz\equiv x$ is equivalent to $z\equiv ax\pmod g$. $\square$

**Theorem 3.2 (return-time fidelity; the draft's Theorem 3).** *(Proved here; verified by computation.)* Assume (H0)–(H2). Fix $x\in\mathbb Z/p^e$ and put $|\psi_j\rangle=U^{hj}|x\rangle$ for $j\in\mathbb Z$. For $j\in\mathbb Z$ put $s_j=\min\{e,1+v_p(j)\}$, with $s_0=e$.

(a) The position distribution of $|\psi_j\rangle$ is uniform on the $p^{e-s_j}$ positions $z\equiv x\pmod{p^{s_j}}$. When $s_j=e$, $|\psi_j\rangle$ equals $|x\rangle$ up to a phase.

(b) For $j\ne j'$, with $s=\min\{e,1+v_p(j'-j)\}$,

$$
F(j,j')=|\langle\psi_j|\psi_{j'}\rangle|^2=p^{-(e-s)}. \tag{2}
$$

At $p=109$, $h=54$ this is exactly the draft's statement.

*Proof.* (a) Let $G=C^{hj}\bmod p^e$; $U^{hj}$ satisfies the covariance in Lemma 3.1 by Lemma 1.3. If $s_j<e$, Corollary 2.3 gives $g=p^{s_j}$ and $a\equiv1\pmod{p^{s_j}}$, and Lemma 3.1 gives probability $p^{s_j}/p^e$ on each $z\equiv x\pmod{p^{s_j}}$ and zero elsewhere. If $s_j=e$, $C^{hj}\equiv I\pmod{p^e}$ and $U^{hj}$ is a scalar by Corollary 1.4.
(b) $U$ is unitary, so $\langle\psi_j|\psi_{j'}\rangle=\langle x|U^{h(j'-j)}|x\rangle$ and $F(j,j')=|\langle x|\psi_{j'-j}\rangle|^2$. This is the probability of position $x$ in part (a) for time $j'-j$, namely $p^{s}/p^e$. $\square$

The script builds $|\psi_j\rangle$ by applying $U$ with FFTs and compares every pairwise fidelity and every position distribution with (2) and (a). The cases are $(p,e,x)=(3,3,1)$ with $h=4$ and $j<19$, $(5,3,2)$ with $h=10$ and $j<51$, $(7,3,3)$ with $h=8$ and $j<99$, $(11,2,1)$, $(13,2,5)$, and $(109,2,1)$ and $(109,2,37)$ with $h=54$ and $0\le j\le218$. The maximum absolute error is $4\times10^{-12}$. These ranges include pairs with $v_p(j'-j)=0,1,2$ at depth three, so the full law is exercised and not only the forward/inverse pairs. At $p=109$, depth $e\ge3$ is covered by the proof, not by simulation.

**Corollary 3.3 (equal records, different fidelities).** *(Proved here.)* Assume (H0)–(H2).
(a) For $1\le s<e$, the times $j=p^{s-1}$ and $j'=-p^{s-1}$ have the same position distribution, and $F(j,j')=p^{-(e-s)}$ because $v_p(2p^{s-1})=s-1$ ($p$ odd). The position record has Shannon entropy $(e-s)\ln p=-\ln F$.
(b) At $p=109$, $e=3$: steps $54$ and $54\cdot110$ both have $s_j=1$ and relative valuation one, so $F=1/109$; steps $54$ and $108$ have the same position distributions and $F=1/109^2$.
In general $H_{\rm pos}(\psi_j)=-\ln F(j,j')$ holds exactly when $s_j=s_{j'-j}$.

**Corollary 3.4 (binary coherent read).** *(Cited: Helstrom bound; Proved here: its value.)* For two pure states with equal priors and squared overlap $F$, the optimal success probability is $\tfrac12\big(1+\tfrac12\|\rho_0-\rho_1\|_1\big)$ (Helstrom 1976). Here $\rho_0-\rho_1$ has rank at most two, trace zero, and $\mathrm{tr}(\rho_0-\rho_1)^2=2(1-F)$, so its nonzero eigenvalues are $\pm\sqrt{1-F}$ and the optimum is $\tfrac12(1+\sqrt{1-F})$. *(Verified by computation.)* For $F=1/109$ this is $99.770114\%$ and for $F=1/109^2$ it is $99.997896\%$, matching the draft's $99.7701\%$ and $99.9979\%$.

**Remark 3.5 (without (H2)).** *(Proved here.)* Lemma 3.1 holds for any odd $N$ with no hypothesis on $C$. If (H2) failed, $v_p(b)$ could exceed $s_j$ and the support of the record would be smaller than (a) states. The closed form (2) therefore needs (H2), and not just (H1). Corollary 6.5 shows that for $C$ the general closed form (6) holds without (H2), with $s$ shifted by $k_p=v_p(F_{2h_p})$.

## 4. The top-digit clock and its optimal read

Assume (H0)–(H3) in this section. Put $\delta=p^{e-1}$, $t_e=hp^{e-2}$, $V=U^{t_e}$, and $\zeta=\omega^\delta=e^{2\pi i/p}$. In exponents of $\zeta$, integers are read modulo $p$, and $A_{12}/2$ means $A_{12}\cdot2^{-1}\in\mathbb F_p$.

**Lemma 4.1.** *(Proved here.)* For every $j\in\mathbb Z$, $C^{jt_e}\equiv I+j\delta A\pmod{p^e}$.

*Proof.* If $p\nmid j$, apply (1) with $m=jp^{e-2}$, so $s=e-1$ and $u=j$. If $p\mid j$ (including $j=0$), then (1) gives $C^{jt_e}\equiv I\pmod{p^e}$, and $j\delta A\equiv0\pmod{p^e}$. $\square$

Consequently, by Theorem 3.2, for $p\nmid j$ the state $V^j|x\rangle$ is uniform on the fiber $\{x+\delta a:a\in\mathbb F_p\}$, and distinct ticks $j\not\equiv j'\pmod p$ have $F=1/p$.

On the fiber $\mathcal H_x=\mathrm{span}\{|x+\delta a\rangle:a\in\mathbb F_p\}$ define $X_\delta|x+\delta a\rangle=|x+\delta(a+1)\rangle$ (the restriction of $D(\delta,0)$) and $Z_x|x+\delta a\rangle=\zeta^a|x+\delta a\rangle$ (the restriction of $\omega^{-x}D(0,1)$).

**Proposition 4.2.** *(Proved here.)*
(i) $V\mathcal H_x=\mathcal H_x$.
(ii) $V$ commutes with $D(\delta,0)$.
(iii) On $\mathcal H_x$, $VZ_xV^\dagger=\zeta^{A_{12}/2+A_{22}x}\,X_\delta^{A_{12}}Z_x$. At $p=109$ this is $VZ_xV^\dagger=\zeta^{13-13x}X_\delta^{26}Z_x$, the draft's relation (geometry109 line 297).

*Proof.* (i) $(I+\delta A)(0,p)^{\mathsf T}=(\delta pA_{12},\,p+\delta pA_{22})^{\mathsf T}\equiv(0,p)^{\mathsf T}$ since $\delta p=p^e$. So $V$ commutes with $D(0,p)$, which acts on $|z\rangle$ by $\omega^{pz}$; its $\omega^{px}$-eigenspace is $\{z\equiv x\pmod{p^{e-1}}\}=\mathcal H_x$, and $V$ preserves it.
(ii) $(I+\delta A)(\delta,0)^{\mathsf T}=(\delta+\delta^2A_{11},\,\delta^2A_{21})^{\mathsf T}\equiv(\delta,0)^{\mathsf T}$, because $\delta^2=p^{2e-2}\equiv0\pmod{p^e}$ when $e\ge2$.
(iii) $VD(0,1)V^\dagger=D(\delta A_{12},1+\delta A_{22})$, and on $|x+\delta a\rangle$ this gives the phase $\omega^{(1+\delta A_{22})(x+\delta a+\delta A_{12}/2)}=\omega^{x}\zeta^{a+A_{12}/2+A_{22}x}$ (dropping multiples of $\delta^2$) and moves the vector to $|x+\delta(a+A_{12})\rangle$. Since $X_\delta^{A_{12}}Z_x|x+\delta a\rangle=\zeta^a|x+\delta(a+A_{12})\rangle$, multiplying by $\omega^{-x}$ gives (iii). $\square$

**Theorem 4.3 (phase spectrum).** *(Proved here; verified by computation.)* In the basis $|k\rangle=p^{-1/2}\sum_a\zeta^{-ka}|x+\delta a\rangle$, $k\in\mathbb F_p$, the operator $V$ is diagonal with eigenvalues

$$
u_k=c\,\zeta^{f(k)},\qquad f(k)=-\tfrac{A_{12}}2k^2-A_{22}x\,k,
$$

for a constant $c$ of modulus one. Completing the square, $f(k)=\alpha(k-k_0)^2+f_0$ with $\alpha=-A_{12}/2\ne0$ and $k_0=-A_{22}x/A_{12}$. At $p=109$, $f(k)=-13k^2+13xk=-13(k-x/2)^2+13x^2/4$.

*Proof.* $X_\delta|k\rangle=\zeta^k|k\rangle$ and $Z_x|k\rangle=|k-1\rangle$ by direct substitution. $X_\delta$ has $p$ distinct eigenvalues on $\mathcal H_x$ and commutes with $V$, so $V|k\rangle=u_k|k\rangle$. Applying Proposition 4.2(iii) to $|k\rangle$, the left side is $u_{k-1}u_k^{-1}|k-1\rangle$ and the right side is $\zeta^{A_{12}/2+A_{22}x+A_{12}(k-1)}|k-1\rangle$, so $u_{k-1}/u_k=\zeta^{A_{12}k-A_{12}/2+A_{22}x}$. The function $\tilde u_k=\zeta^{f(k)}$ is well defined on $\mathbb F_p$ and satisfies $f(k-1)-f(k)=A_{12}k-A_{12}/2+A_{22}x$, the same recurrence. Hence $u_k/\tilde u_k$ is constant around the cycle. $\square$

At $p=109$ the recurrence reads $u_{k-1}/u_k=\zeta^{26k-13-13x}$, as in the draft.
The script computes the fiber Fourier coefficients of $V^j|x\rangle$ for all $j\in\mathbb F_p$, by FFT propagation, and compares them with $p^{-1/2}\zeta^{jf(k)}$ up to a global phase, using the $A$ computed for each prime. The maximum deviation is about $10^{-12}$ in every case with $e\ge2$. The probability outside the fiber, computed as one minus the fiber mass, is below $5\times10^{-13}$, which is rounding level.

Since $\langle k|x\rangle=p^{-1/2}$, the clock states are

$$
|\psi_j\rangle:=V^j|x\rangle=c^j\,p^{-1/2}\sum_{k\in\mathbb F_p}\zeta^{jf(k)}|k\rangle,\qquad j\in\mathbb F_p .
$$

The value of $f$ is $f_0$ at one momentum and takes each of $(p-1)/2$ other values at two momenta, so the orbit spans a space of dimension $(p+1)/2$: 55 at 109.

**Corollary 4.4 (explicit two-digit phases, draft line 283).** *(Proved here; verified by computation.)* At $p=109$, $e=2$, $x=1$, up to global phase,

$$
\big(U^{\pm54}|1\rangle\big)(1+pj)=p^{-1/2}\zeta^{\pm j^2/52-j/2},\qquad j\in\mathbb F_p .
$$

*Proof.* $\langle x+\delta a|\psi_{\pm1}\rangle=c^{\pm1}p^{-1}\sum_k\zeta^{\pm f(k)-ka}$. For $\beta,\gamma\in\mathbb F_p$ with $\gamma\ne0$, shifting $k$ gives $\sum_k\zeta^{\gamma k^2+\beta k}=\zeta^{-\beta^2/(4\gamma)}\sum_k\zeta^{\gamma k^2}$, and the last sum has modulus $\sqrt p$ (Gauss). With $\gamma=\mp13$ and $\beta=\pm13-a$, the phase is $\zeta^{\pm(a\mp13)^2/52}$, which equals $\zeta^{\pm a^2/52-a/2}$ times a constant. $\square$

The script propagates $U^{54}|1\rangle$ and $U^{54\cdot108}|1\rangle$ (the second is $U^{-54}|1\rangle$ times the scalar $U^{54\cdot109}$) on $\mathbb C^{109^2}$ by FFT and finds a maximum deviation of $6.4\times10^{-13}$ from the formula up to global phase.

### 4.1 Optimal discrimination of a cyclic pure-state family

**Theorem 4.5.** *(Proved here.)* Let $\{|v_\ell\rangle:\ell\in\mathcal L\}$ be orthonormal vectors in a Hilbert space $\mathcal K$, indexed by a set $\mathcal L\subseteq\mathbb Z/p$ of distinct labels. Let $w_\ell>0$ with $\sum_\ell w_\ell=1$, and put $|\phi_j\rangle=\sum_{\ell\in\mathcal L}\sqrt{w_\ell}\,\zeta^{j\ell}|v_\ell\rangle$ for $j\in\mathbb Z/p$, each with prior $1/p$. For every POVM $\{E_j\}_{j\in\mathbb Z/p}$ on $\mathcal K$,

$$
\frac1p\sum_j\langle\phi_j|E_j|\phi_j\rangle\le\frac1p\Big(\sum_{\ell\in\mathcal L}\sqrt{w_\ell}\Big)^2,
$$

with equality for $E_j=|\mu_j\rangle\langle\mu_j|$ (plus the projector onto the orthogonal complement of $\mathcal S=\mathrm{span}\{|v_\ell\rangle\}$ added to $E_0$), where $|\mu_j\rangle=p^{-1/2}\sum_{\ell\in\mathcal L}\zeta^{j\ell}|v_\ell\rangle$.

*Proof.* Let $\Pi$ be the projector onto $\mathcal S$. The compressed effects $E'_j=\Pi E_j\Pi$ are positive on $\mathcal S$, sum to $I_{\mathcal S}$, and give the same success probability because every $|\phi_j\rangle\in\mathcal S$. Let $T$ be the unitary on $\mathcal S$ with $T|v_\ell\rangle=\zeta^\ell|v_\ell\rangle$, so $|\phi_j\rangle=T^j|\phi_0\rangle$. Define $\bar E=\frac1p\sum_rT^{-r}E'_rT^{r}$. Then $\{T^j\bar ET^{-j}\}_j$ is a POVM on $\mathcal S$, since $\sum_jT^j\bar ET^{-j}=\frac1p\sum_{r}\sum_jT^{j-r}E'_rT^{r-j}$ and the substitution $j\mapsto j+r$, followed by summing over $r$, gives $\frac1p\sum_jT^j\big(\sum_rE'_r\big)T^{-j}=I_{\mathcal S}$. Its success probability is $\langle\phi_0|\bar E|\phi_0\rangle=\frac1p\sum_r\langle\phi_r|E'_r|\phi_r\rangle$, the same as the original measurement.
In the basis $|v_\ell\rangle$, $(T^j\bar ET^{-j})_{\ell\ell'}=\zeta^{j(\ell-\ell')}\bar E_{\ell\ell'}$. Summing over $j$ and using that the labels are distinct modulo $p$ gives $p\,\bar E_{\ell\ell}=1$, so $\bar E_{\ell\ell}=1/p$. Positivity gives $|\bar E_{\ell\ell'}|\le\sqrt{\bar E_{\ell\ell}\bar E_{\ell'\ell'}}=1/p$. Hence the success probability is $\sum_{\ell,\ell'}\sqrt{w_\ell w_{\ell'}}\,\bar E_{\ell\ell'}\le\frac1p(\sum_\ell\sqrt{w_\ell})^2$.
For the stated measurement, $\sum_j|\mu_j\rangle\langle\mu_j|=\sum_{\ell,\ell'}\big(\frac1p\sum_j\zeta^{j(\ell-\ell')}\big)|v_\ell\rangle\langle v_{\ell'}|=\Pi$, and $|\langle\mu_j|\phi_j\rangle|^2=\frac1p(\sum_\ell\sqrt{w_\ell})^2$ for every $j$. $\square$

This measurement is the square-root ("pretty good") measurement for this ensemble. Its optimality for symmetric and geometrically uniform pure states is also known from Ban, Kurokawa, Momose and Hirota (1997) and Eldar and Forney (2001) *(Cited; not needed for the proof above)*.
*(Verified by computation.)* For $n=1,2$ copies at $p=109$, the script checks the Holevo–Yuen–Kennedy–Lax optimality conditions (Holevo 1973; Yuen, Kennedy and Lax 1975) for this measurement in the label model: $Y=\frac1p\sum_jE_j\rho_j$ is Hermitian to $10^{-18}$, and $Y-\rho_j/p\succeq0$ with minimum eigenvalue $\ge-4\times10^{-17}$.

### 4.2 Success probabilities for $n$ copies

For $n$ independent copies of the same tick, $|\psi_j\rangle^{\otimes n}=c^{jn}p^{-n/2}\sum_{\mathbf k\in\mathbb F_p^n}\zeta^{j\sum_if(k_i)}|k_1\cdots k_n\rangle$. Grouping basis vectors by $\ell=\sum_if(k_i)\bmod p$ gives orthonormal $|v_\ell\rangle$ with weights $w_\ell=\#\{\mathbf k:\sum_if(k_i)=\ell\}/p^n$, and the phases $c^{jn}$ do not change any success probability. Replacing $f$ by $f-f_0$ translates every label by $nf_0$ and leaves the multiset of weights unchanged, so we may use $f(k)=\alpha y^2$ with $y=k-k_0$ and $\alpha\ne0$.

**Corollary 4.6.** *(Proved here; verified by computation.)* Assume (H0)–(H3) and let $\varepsilon=\left(\frac{-1}p\right)$. The optimal success probability for identifying $j\in\mathbb F_p$ (uniform prior) from $n$ copies is $P_n=p^{-1}(\sum_\ell\sqrt{w_\ell})^2$, and:

$$
P_1=\frac{\big(1+(p-1)/\sqrt2\big)^2}{p^2},\qquad
P_2=\frac{\big(\sqrt{p+\varepsilon(p-1)}+(p-1)\sqrt{p-\varepsilon}\big)^2}{p^3},
$$

$$
P_{2r}=\frac{\Big(\sqrt{1+(p-1)(\varepsilon/p)^r}+(p-1)\sqrt{1-(\varepsilon/p)^r}\Big)^2}{p^2},\qquad 1-P_{2r}=\frac{p-1}4\,p^{-2r}+O(p^{-3r}).
$$

Under (H4), $\varepsilon=1$, and these are the draft's formulas: $P_2=\big(\sqrt{2p-1}+(p-1)\sqrt{p-1}\big)^2/p^3$, and $P_{2r}=\big(\sqrt{1+(p-1)p^{-r}}+(p-1)\sqrt{1-p^{-r}}\big)^2/p^2$.

*Proof.* The optimality is Theorem 4.5.
$n=1$: $\alpha y^2$ takes the value 0 once and each value in $\alpha(\mathbb F_p^{\times})^2$ twice, so $\sum\sqrt{w_\ell}=p^{-1/2}\big(1+\frac{p-1}2\sqrt2\big)$.
$n=2$: the labels are $\alpha(y_1^2+y_2^2)$. Let $r(c)=\#\{(y_1,y_2):y_1^2+y_2^2=c\}$ and let $\chi$ be the quadratic character. Since $y^2=a$ has $1+\chi(a)$ solutions (with $\chi(0)=0$), $r(c)=\sum_{a+b=c}(1+\chi(a))(1+\chi(b))=p+\sum_a\chi(a)\chi(c-a)$. For $c\ne0$ and $a\ne0$, $\chi(a(c-a))=\chi(a^2)\chi(c/a-1)=\chi(c/a-1)$, and as $a$ runs over $\mathbb F_p^\times$, $t=c/a-1$ runs over $\mathbb F_p\setminus\{-1\}$, so the sum is $\sum_{t\ne-1}\chi(t)=-\chi(-1)$. So $r(c)=p-\varepsilon$ for $c\ne0$, and $r(0)=p^2-(p-1)(p-\varepsilon)=p+\varepsilon(p-1)$. Multiplication by $\alpha$ permutes the nonzero labels, so $w_0=(p+\varepsilon(p-1))/p^2$ and $w_\ell=(p-\varepsilon)/p^2$ for $\ell\ne0$, which gives $P_2$. For $\varepsilon=1$ the draft's alternative count is also valid: with $\iota^2=-1$ ($\iota=33$ at 109), $(y_1,y_2)\mapsto(y_1+\iota y_2,\,y_1-\iota y_2)$ is a bijection carrying $y_1^2+y_2^2$ to the product $uv$, which is 0 for $2p-1$ pairs and equal to each $c\ne0$ for $p-1$ pairs.
$n=2r$: the label is a sum of $r$ independent two-copy labels, so the weight vector is the $r$-fold convolution of $\mu=u+\frac\varepsilon p(\delta_0-u)$, where $u$ is uniform on $\mathbb F_p$ (check: $\mu(0)=\frac1p+\frac\varepsilon p(1-\frac1p)$ and $\mu(\ell)=\frac1p-\frac{\varepsilon}{p^2}$ for $\ell\ne0$). With $\epsilon_0=\delta_0-u$ one has $u*u=u$, $u*\epsilon_0=0$, $\epsilon_0*\epsilon_0=\epsilon_0$, hence $\mu^{*r}=u+(\varepsilon/p)^r\epsilon_0$, which gives $P_{2r}$.
Asymptotics: put $\eta=(\varepsilon/p)^r$ and $S=\sqrt{1+(p-1)\eta}+(p-1)\sqrt{1-\eta}$. Expanding to second order, the linear terms cancel and $S=p-\frac{p(p-1)}8\eta^2+O(\eta^3)$, so $P_{2r}=S^2/p^2=1-\frac{p-1}4\eta^2+O(\eta^3)$ with $\eta^2=p^{-2r}$. $\square$

*(Verified by computation.)*
At $p=109$: $P_1=0.5038073449$, $P_2=0.9984301922$, and $1-P_4=1.9042\times10^{-7}$ (the leading term gives $1.9127\times10^{-7}$; the draft says "about $1.90\times10^{-7}$").
Exact rational convolution of the 109 phase labels confirms the weights $u+p^{-r}(\delta_0-u)$ for 2, 4, 6 and 8 copies.
Independently of the derivation, the script forms the $p\times p$ Gram matrix of the FFT-propagated clock states, computes the square-root-measurement success $\frac1p\sum_j\big((G^{1/2})_{jj}\big)^2$ for one copy ($G$) and two copies ($G^{\circ2}$), and compares with the closed forms. The cases are $(p,e)=(3,3),(5,3),(7,3),(11,2),(13,2),(109,2)$, which covers both $\varepsilon=+1$ ($p=5,13,109$) and $\varepsilon=-1$ ($p=3,7,11$). The two-copy values agree within $2\times10^{-12}$. The one-copy values agree within $1.2\times10^{-8}$, and this larger difference comes from taking the square root of a rank-deficient Gram matrix (rank $(p+1)/2$).

**Remark 4.7 (two-copy Gram matrix, draft line 317).** *(Proved here.)* With the completed-square phases, $\langle\psi_j|\psi_{j'}\rangle=p^{-1}\sum_y\zeta^{\alpha(j'-j)y^2}$. Its square is $p^{-2}\sum_cr(c)\zeta^{\alpha(j'-j)c}=p^{-2}\big(r(0)-(p-\varepsilon)\big)=\varepsilon/p$ for $j\ne j'$. So the two-copy ensemble has the constant off-diagonal inner product $\varepsilon/p$, which is $1/p$ at 109. This is consistent with $F=1/p$ from Theorem 3.2, and the script finds all one-copy pairwise fidelities equal to $1/109$ to $3\times10^{-14}$.

**Proposition 4.8 (position-only reads).** *(Proved here; values verified.)* With $n$ copies and only position records, the best success probability for a uniform $j\in\mathbb F_p$ is $(2p^n-1)/p^{n+1}$, and it is $1/(p-1)$ if $j$ is known to be nonzero.

*Proof.* The tick $j=0$ gives the all-$x$ record with probability one. Each nonzero tick gives independent uniform records on the fiber (Lemma 4.1 and Theorem 3.2), so every record has probability $p^{-n}$ under each nonzero tick. The Bayes rule guesses $0$ on the all-$x$ record and any nonzero tick otherwise, giving $\frac1p+\frac{p^n-1}{p}\cdot p^{-n}$. If $j\ne0$ is known, all records are uninformative. $\square$

At 109 these are $1.826446\%$ for one copy and $1.834785\%$ for two, as in the draft's table.

## 5. The two golden branches generate $\mathrm{SL}_2(\mathbb Z/109^e)$

### 5.1 Setup

Let $\varphi$ satisfy $\varphi^2=\varphi+1$, and let $\mathbb H$ be the Hamilton quaternions over $\mathcal O=\mathbb Z[\varphi,\tfrac12]$, with $i^2=j^2=-1$ and $k=ij=-ji$. Put $s=i$ and $t=\tfrac12(1-\varphi i+\varphi^{-1}j)$, with $\varphi^{-1}=\varphi-1$. Let $\sigma$ be the Galois automorphism $\varphi\mapsto1-\varphi$, applied to coordinates.

**Fact 5.1.** *(Verified by computation, exact arithmetic in $\mathbb Q(\varphi)$; the identification with $2I$ is Cited, e.g. Conway and Smith 2003, Ch. 3.)* $s^2=t^3=(st)^5=-1$, and the closure of $\{s,t\}$ under multiplication has exactly 120 elements, the binary icosahedral group $2I$. Since $s$ and $t$ have coordinates in the ring $\mathcal O$, so does every element of $2I$.

**Hypotheses for Result 2.** Let $p$ be a prime with $p\equiv1$ or $9\pmod{20}$, which is equivalent to $\left(\frac5p\right)=\left(\frac{-1}p\right)=1$. Then $X^2-X-1$ and $X^2+1$ have simple roots modulo $p$ (the discriminants $5$ and $-4$ are units), and Hensel's lemma gives unique compatible lifts $\varphi_e$ and $\iota_e$ in $\mathbb Z/p^e$ of chosen roots $\varphi_1,\iota_1$. At $p=109$: $\varphi_1=11$, the other root is $1-11\equiv99$, and $\iota_1=33$. The proof of the base case uses $p=109$; the lifting step uses only $p\ge5$.

For a root $\phi$ of $X^2-X-1$ in $\mathbb Z/p^e$, define $\rho_\phi:\mathbb H\to M_2(\mathbb Z/p^e)$ by $\varphi\mapsto\phi$, $\tfrac12\mapsto2^{-1}$, and

$$
i\mapsto S=\begin{pmatrix}0&-1\\1&0\end{pmatrix},\qquad j\mapsto D=\begin{pmatrix}\iota_e&0\\0&-\iota_e\end{pmatrix},\qquad k\mapsto SD=\begin{pmatrix}0&\iota_e\\ \iota_e&0\end{pmatrix}.
$$

**Lemma 5.2.** *(Proved here.)* $\rho_\phi$ is a ring homomorphism with $\det\rho_\phi(a+bi+cj+dk)=a^2+b^2+c^2+d^2$ evaluated at $\phi$. Hence $\rho_\phi(2I)\subseteq\mathrm{SL}_2(\mathbb Z/p^e)$. Moreover $\rho_\phi(\sigma(q))=\rho_{1-\phi}(q)$.

*Proof.* $\mathcal O\to\mathbb Z/p^e$ is a ring map because $\phi^2=\phi+1$ and 2 is a unit. $S^2=D^2=-I$ (since $\iota_e^2=-1$) and $SD=-DS$, so $S,D,SD$ satisfy Hamilton's relations, and an $\mathcal O$-linear map that respects the multiplication table of $1,i,j,k$ is multiplicative. The image of $a+bi+cj+dk$ is $\begin{pmatrix}a+c\iota&-b+d\iota\\b+d\iota&a-c\iota\end{pmatrix}$, with determinant $a^2+c^2+b^2+d^2$. The last claim holds because evaluating $\sigma(r+s\varphi)=(r+s)-s\varphi$ at $\phi$ equals evaluating $r+s\varphi$ at $1-\phi$. $\square$

Write $T=\rho_{\varphi_e}(t)$ and $T'=\rho_{1-\varphi_e}(t)$. The joined group at level $e$ is

$$
G^{(e)}=\big\langle\rho_{\varphi_e}(2I),\,\rho_{1-\varphi_e}(2I)\big\rangle=\langle S,T,T'\rangle\subseteq\mathrm{SL}_2(\mathbb Z/p^e).
$$

Because $\varphi_{e+1}\equiv\varphi_e$ and $\iota_{e+1}\equiv\iota_e\pmod{p^e}$, reduction modulo $p^e$ maps $S,T,T'$ at level $e+1$ to $S,T,T'$ at level $e$, so it maps $G^{(e+1)}$ onto $G^{(e)}$.

**Fact 5.3.** *(Verified by computation.)* At $p=109$, level one: $S=\begin{pmatrix}0&108\\1&0\end{pmatrix}$, $T=T_{11}=\begin{pmatrix}2&60\\49&108\end{pmatrix}$, $T'=T_{99}=\begin{pmatrix}37&104\\5&73\end{pmatrix}=\rho_{11}(t^\sigma)$. Each branch has 120 distinct images (so $\rho$ is injective on $2I$ at every level), and the two branches share 24 elements.

### 5.2 The mixed word

Let $\mathcal W=s^3t^2t^\sigma t\,t^\sigma t\in\mathbb H$ and $W=\rho_{\varphi_e}(\mathcal W)=S^3T^2T'TT'T\in G^{(e)}$.

**Lemma 5.4.** *(Scalar part verified by computation; the rest Proved here.)* The scalar part of $\mathcal W$ is $(\varphi-3)/8$, so $\mathrm{tr}\,\rho_\phi(\mathcal W)=(\phi-3)/4$. Hence $\mathrm{tr}\,\overline W\equiv2\pmod p$ if and only if $\varphi_1\equiv11\pmod p$. Combined with $\varphi_1^2\equiv\varphi_1+1$, this forces $121\equiv12$, so $p=109$. So among all primes, this word reduces to a unipotent element only at $p=109$ on the branch $\varphi\equiv11$. At 109, $\overline W=W\bmod p=\begin{pmatrix}2&67\\13&0\end{pmatrix}$, computed both from the quaternion word and from the matrix word. On the other branch its trace is 24.

*Proof of the consequences.* The trace of $\rho(a+bi+cj+dk)$ is $2a$. The rest is arithmetic. $\square$

So the specific mechanism of the draft, a unipotent mixed word, is special to 109. §5.5 explains why generation itself is not special to 109.

### 5.3 Base case

**Lemma 5.5 (transvections generate).** *(Proved here.)* For a field $F$, $\mathrm{SL}_2(F)$ is generated by $E(x)=\begin{pmatrix}1&x\\0&1\end{pmatrix}$ and $E'(y)=\begin{pmatrix}1&0\\y&1\end{pmatrix}$, $x,y\in F$.

*Proof.* Let $M=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in\mathrm{SL}_2(F)$. If $c=0$ then $a\ne0$, and $E'(1)M$ has lower-left entry $a\ne0$, so assume $c\ne0$. Then $E((1-a)/c)M$ has upper-left entry 1. Next, $E'(-c)$ times that matrix is upper triangular with upper-left entry 1, hence of the form $\begin{pmatrix}1&b'\\0&1\end{pmatrix}$ by $\det=1$. Finally $E(-b')$ clears it. So $M$ is a product of inverses of elementary matrices. $\square$

**Theorem 5.6 (base case).** *(Proved here; verified by computation.)* $G^{(1)}=\mathrm{SL}_2(\mathbb F_{109})$.

*Proof.* Let $\overline N=\overline W-I=\begin{pmatrix}1&67\\13&-1\end{pmatrix}$. Cayley–Hamilton gives $(\overline W-I)^2=(\mathrm{tr}\overline W-2)\overline W=0$, so $\overline N^2=0$ and $\overline W^k=I+k\overline N$; since $\overline N\ne0$, $\overline W$ has order $p$.
$\overline N v_1=0$ for $v_1=(42,1)^{\mathsf T}$, since $42+67=109$ and $13\cdot42-1=545=5\cdot109$.
Let $g=-S=S^3\in\rho_{11}(2I)$. Then $\overline W'=g\overline Wg^{-1}\in G^{(1)}$ is unipotent and fixes $v_2=gv_1=(1,-42)^{\mathsf T}$, which is proportional to $(96,1)^{\mathsf T}$ because $-42^{-1}\equiv96\pmod{109}$.
Since $v_1,v_2$ are independent, $P=[v_1\,v_2]\in\mathrm{GL}_2(\mathbb F_p)$, and $P^{-1}\overline WP$ fixes $e_1$, is unipotent and is not $I$, so it is $E(\beta)$ with $\beta\ne0$; similarly $P^{-1}\overline W'P=E'(\gamma)$ with $\gamma\ne0$. The script gives $\beta=48$, $\gamma=21$.
Powers give $E(k\beta)$ and $E'(k\gamma)$ for all $k$, which are all of $E(\mathbb F_p)$ and $E'(\mathbb F_p)$. By Lemma 5.5, $P^{-1}G^{(1)}P\supseteq\mathrm{SL}_2(\mathbb F_p)$. Because $\mathrm{SL}_2$ is normal in $\mathrm{GL}_2$, conjugating back gives $G^{(1)}=\mathrm{SL}_2(\mathbb F_p)$. $\square$

*(Verified by computation.)* An independent breadth-first closure of $\{S,T_{11},T_{99}\}$ modulo 109 reaches exactly $1{,}294{,}920=109\cdot(109^2-1)=|\mathrm{SL}_2(\mathbb F_{109})|$ elements.

### 5.4 Lifting

**Lemma 5.7 (kernel layers).** *(Proved here.)* For $e\ge1$, let $K_e=\ker\big(\mathrm{SL}_2(\mathbb Z/p^{e+1})\to\mathrm{SL}_2(\mathbb Z/p^e)\big)$. The map $I+p^eY\mapsto Y\bmod p$ is an isomorphism $K_e\cong(\mathfrak{sl}_2(\mathbb F_p),+)$. For $\gamma\in\mathrm{SL}_2(\mathbb Z/p^{e+1})$, $\gamma(I+p^eY)\gamma^{-1}=I+p^e\,\bar\gamma Y\bar\gamma^{-1}$, where $\bar\gamma=\gamma\bmod p$.

*Proof.* Elements of $K_e$ have the form $I+p^eY$ with $Y$ determined modulo $p$. $\det(I+p^eY)\equiv1+p^e\mathrm{tr}Y\pmod{p^{e+1}}$ because $2e\ge e+1$, so the condition is $\mathrm{tr}Y\equiv0$. $(I+p^eY)(I+p^eY')\equiv I+p^e(Y+Y')$ because $p^{2e}\equiv0$. The conjugation formula holds because $p^eY$ modulo $p^{e+1}$ depends only on $Y$ modulo $p$. $\square$

**Lemma 5.8 (powers of a lift of a unipotent).** *(Proved here.)* Let $p\ge5$ and $K\ge2$. Let $x\in\mathrm{SL}_2(\mathbb Z/p^K)$ with $\mathrm{tr}\,x\equiv2\pmod p$, and put $n=x-I$. Then $x^{p^r}\equiv I+p^rn\pmod{p^{r+1}}$ for $1\le r\le K-1$.

*Proof.* Cayley–Hamilton gives $n^2=(x-I)^2=\tau x$ with $\tau=\mathrm{tr}\,x-2\equiv0\pmod p$. So $n^{2a}=\tau^ax^a$ and $n^{2a+1}=\tau^ax^an$, and $n^i\in p^{\lfloor i/2\rfloor}M_2$. In $x^p=\sum_i\binom pin^i$, the terms with $2\le i\le p-1$ lie in $p\cdot p^{\lfloor i/2\rfloor}M_2\subseteq p^2M_2$, and $n^p\in p^{(p-1)/2}M_2\subseteq p^2M_2$ because $p\ge5$. So $x^p=I+pB$ with $B\equiv n\pmod p$, and Lemma 2.1(a), applied repeatedly with $k=1,2,\dots$, gives $x^{p^r}\equiv I+p^rB\equiv I+p^rn\pmod{p^{r+1}}$. $\square$

The hypothesis $p\ge5$ is necessary for the first step. For $p=3$ the term $n^3=\tau xn$ survives modulo 9.

**Theorem 5.9 (generation at every level).** *(Proved here; verified by computation for $e\le6$.)* For every $e\ge1$, $G^{(e)}=\mathrm{SL}_2(\mathbb Z/109^e)$.

*Proof.* Induction on $e$, with the base case Theorem 5.6. Assume $G^{(e)}=\mathrm{SL}_2(\mathbb Z/p^e)$.
Step 1 (one kernel element). $W\in G^{(e+1)}$ has $\mathrm{tr}\,W\equiv2\pmod p$, so Lemma 5.8 with $r=e$ gives $W^{p^e}\equiv I+p^e\overline N\pmod{p^{e+1}}$. Thus $W^{p^e}\in K_e\cap G^{(e+1)}$ corresponds to $\overline N\in\mathfrak{sl}_2(\mathbb F_p)$.
Step 2 (a basis of the layer). Take $\gamma_1,\gamma_2,\gamma_3\in\rho_{\varphi_{e+1}}(2I)$ whose reductions are $g_1=\mathrm{diag}(76,33)$, $g_2=-I$, $g_3=\begin{pmatrix}71&4\\102&38\end{pmatrix}$. All three lie in $\rho_{11}(2I)$, and the script verifies this. By Lemma 5.7, $\gamma_iW^{p^e}\gamma_i^{-1}\in K_e\cap G^{(e+1)}$ corresponds to $g_i\overline Ng_i^{-1}$. In coordinates $Y=\begin{pmatrix}h&E\\F&-h\end{pmatrix}\mapsto(h,E,F)$, these are $(1,42,96)$, $(1,67,13)$, $(13,52,24)$, with determinant $11\not\equiv0\pmod{109}$. Since $K_e\cong\mathbb F_p^3$ and $\mathbb F_p$ is a prime field, the subgroup they generate is their $\mathbb F_p$-span, which is all of $K_e$. So $K_e\subseteq G^{(e+1)}$.
Step 3 (conclusion). Let $y\in\mathrm{SL}_2(\mathbb Z/p^{e+1})$. By the induction hypothesis and the surjection $G^{(e+1)}\to G^{(e)}$, some $\gamma\in G^{(e+1)}$ satisfies $\gamma\equiv y\pmod{p^e}$. Then $\gamma^{-1}y\in K_e\subseteq G^{(e+1)}$, so $y\in G^{(e+1)}$. $\square$

*(Verified by computation.)* With Hensel lifts to $109^7$, the script checks $W^{p^r}\equiv I+p^r\overline N\pmod{p^{r+1}}$ for $r=1,\dots,6$. At each level $e+1$ with $e=1,\dots,5$, it checks that the three lifted conjugates of $W^{p^e}$ lie in $K_e$ and have a nonzero $3\times3$ determinant modulo 109. The lifted $W$ has $v_{109}(\mathrm{tr}W-2)=1$, so the proof genuinely uses only $\mathrm{tr}W\equiv2\pmod p$, not $\mathrm{tr}W=2$.

**Corollary 5.10.** *(Proved here.)*
(a) $W$ has order exactly $109^e$ in $\mathrm{SL}_2(\mathbb Z/109^e)$. By Lemma 5.8, $W^{p^{e-1}}\equiv I+p^{e-1}\overline N\not\equiv I$ and $W^{p^e}\equiv I\pmod{p^e}$. *(Also verified for $e\le7$.)*
(b) The closure in $\mathrm{SL}_2(\mathbb Z_{109})$ of the group generated by the two $109$-adic branches is $\mathrm{SL}_2(\mathbb Z_{109})$. A closed subgroup $H$ of a profinite group equals $\bigcap_e\pi_e^{-1}\pi_e(H)$, and Theorem 5.9 gives $\pi_e(H)=\mathrm{SL}_2(\mathbb Z/109^e)$ for every $e$.
(c) For $p\ge5$, the reduction $\mathrm{SL}_2(\mathbb Z/p^2)\to\mathrm{SL}_2(\mathbb F_p)$ has no group-theoretic section. A section would send the order-$p$ element $\overline W$ (or $E(1)$ for general $p$) to a lift of order $p$, but by Lemma 5.8 every lift $x$ satisfies $x^p\equiv I+p\,n\not\equiv I\pmod{p^2}$. *(At 109, 200 random lifts of $\overline W$ were checked to have $x^p\ne I$.)*

### 5.5 Other primes

**Proposition 5.11 (lifting for any $p\ge5$).** *(Proved here; it is a form of Serre's lemma, Cited: Serre, Abelian $\ell$-adic Representations, IV-23, Lemma 3.)* Let $p\ge5$ and let $H\le\mathrm{SL}_2(\mathbb Z/p^e)$ have reduction $\mathrm{SL}_2(\mathbb F_p)$. Then $H=\mathrm{SL}_2(\mathbb Z/p^e)$.

*Proof.* The argument is the induction of Theorem 5.9 with a different kernel element and different conjugators. Choose $x\in H$ reducing to $E(1)$. By Lemma 5.8, $x^{p^{e'}}$ gives the element $E_0=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ of $\mathfrak{sl}_2(\mathbb F_p)$ in the layer $K_{e'}$. Conjugating by elements of $H$ whose reductions are $I$, $S$ and $E'(1)$ gives the coordinates $(0,1,0)$, $(0,0,-1)$ and $(-1,1,-1)$, whose determinant is $1$. Step 3 is unchanged. $\square$

Serre notes that the analogous statement fails for $p=3$, which matches the restriction $p\ge5$ in Lemma 5.8.

*(Verified by computation.)* For the other primes $p\equiv1,9\pmod{20}$ below 109, namely $p=29,41,61,89,101$, a breadth-first closure shows that $\langle S,T,T'\rangle$ modulo $p$ has order $p(p^2-1)$, so it is $\mathrm{SL}_2(\mathbb F_p)$. By Proposition 5.11, the two golden branches therefore generate $\mathrm{SL}_2(\mathbb Z/p^e)$ for every $e$ at these primes too, although the word $W$ is not unipotent there (its traces are, e.g., 8 and 27 at $p=29$). The conclusion of Result 2 is therefore not special to 109; the explicit trace-2 witness is.

## 6. Which symmetries survive a precision reading

This section proves the dichotomy that separates the class-state construction of Anthropic's lattice paper 01 from the golden clock. A reading at precision $p^m$ can hide a symmetry of finite order only when $p=2$ and $m=1$, and then only an involution. A symmetry of infinite order stays partly hidden at every precision of every prime, and past a threshold level $k$ each further digit reveals exactly one base-$p$ digit of it. For $\mathrm{SL}_2(\mathbb Z)$ at odd $p$ the hidden layers obey the fidelity law of Theorem 3.2 shifted by $k$. The law depends on the element only through two integers $h$ and $k$, once the start state is one to which the hidden layer is visible (Theorem 6.4(iii)–(iv)). The group-theoretic half is classical. §6.6 and §6.7 fold in the sign level and the three clocks, §6.8 states the result as one theorem, §6.9–§6.11 add the trace fold and the hidden qubits to it and show that digit entanglement and the condition-number ladder are separate, and §6.12 says which parts are already in the literature.

### 6.1 Setting

Let $L\cong\mathbb Z^n$ be a lattice and $\Gamma\le\mathrm{GL}(L)$ a group of its symmetries. An observer who reads $L$ at precision $p^m$ sees $L/p^mL$. A symmetry $\gamma$ is hidden from that observer when it acts trivially on $L/p^mL$, that is, when $\gamma\equiv I\pmod{p^m}$ in some (equivalently every) basis. The symmetries hidden at level $m$ form the normal subgroup

$$
K_m(\Gamma)=\Gamma\cap\ker\big(\mathrm{GL}_n(\mathbb Z)\to\mathrm{GL}_n(\mathbb Z/p^m)\big),\qquad \Gamma=K_0\supseteq K_1\supseteq K_2\supseteq\cdots,
$$

and the layer revealed by the $m$-th digit is $K_{m-1}/K_m$. This is the group analogue of the visibility ladder $L_j=K_{j-1}/K_j$ of the [foundations paper, Proposition 4.1](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/mathematics-of-hidden-information.md#4-observer-filtrations-and-visibility-ladders), which is stated there for additive kernels; here the $K_m$ are normal subgroups, possibly non-abelian, and the indexing starts at $K_0=\Gamma$. For a matrix $M\ne I$ write $v_p(M-I)$ for the largest $k$ with $M\equiv I\pmod{p^k}$.

### 6.2 Finite-order symmetries

**Lemma 6.1 (lifting at every prime).** *(Proved here.)* Let $p$ be prime, $k\ge1$, and $M=I+p^kX$ with $X$ an integer $n\times n$ matrix and $X\not\equiv0\pmod p$.
(a) For every integer $u\ge0$, $M^u\equiv I+up^kX\pmod{p^{k+1}}$. In particular $M^\ell\not\equiv I\pmod{p^{k+1}}$ for every prime $\ell\ne p$.
(b) If $p$ is odd, or $p=2$ and $k\ge2$, then $M^p\equiv I+p^{k+1}X\pmod{p^{k+2}}$, so $M^p\ne I$.

*Proof.* (a) In $M^u=\sum_i\binom ui p^{ik}X^i$ every term with $i\ge2$ is divisible by $p^{2k}$, and $2k\ge k+1$. For $\ell\ne p$ the coefficient $\ell$ is a unit modulo $p$. (b) For odd $p$ this is Lemma 2.1(a), whose proof never uses $n=2$. For $p=2$, $M^2=I+2^{k+1}X+2^{2k}X^2$ and $2k\ge k+2$ when $k\ge2$. $\square$

The exception $p=2$, $k=1$ is real: $-I=I+2(-I)$ has $(-I)^2=I$.

**Theorem 6.2 (finite symmetries are visible by the second binary digit).** *(Proved here; Cited for priority: Minkowski 1887, as stated in Serre 2007, Lemma 1.)* Let $\gamma\in\mathrm{GL}_n(\mathbb Z)$ have finite order and $\gamma\equiv I\pmod{p^m}$ with $m\ge1$.
(a) If $p$ is odd, or $p=2$ and $m\ge2$, then $\gamma=I$.
(b) If $p=2$ and $m=1$, then $\gamma^2=I$.
Consequently, for every finite $\Gamma$: $K_m(\Gamma)=1$ for every odd $p$ and every $m\ge1$; and at $p=2$, $K_2(\Gamma)=1$ while $K_1(\Gamma)$ is an elementary abelian 2-group with at most $2^n$ elements.

*Proof.* (a) Suppose $\gamma\ne I$. A suitable power of $\gamma$ has prime order $\ell$ and is still $\equiv I\pmod{p^m}$, so assume $\gamma$ has prime order $\ell$. Put $k=v_p(\gamma-I)\ge m$ and $\gamma=I+p^kX$ with $X\not\equiv0\pmod p$. If $\ell\ne p$, Lemma 6.1(a) gives $\gamma^\ell\ne I$; if $\ell=p$, Lemma 6.1(b) applies because $k\ge m\ge2$ when $p=2$, and gives $\gamma^p\ne I$. Both contradict $\gamma^\ell=I$.
(b) Write $\gamma=I+2X$. Then $\gamma^2=I+4(X+X^2)\equiv I\pmod4$ and $\gamma^2$ has finite order, so $\gamma^2=I$ by (a).
For the consequences, a group of exponent 2 is abelian; its elements are commuting involutions, hence simultaneously diagonalizable over $\mathbb Q$ with eigenvalues $\pm1$, so the group embeds in $\{\pm1\}^n$. $\square$

Paper 01 uses exactly the $p=2$ case, and names it. Its Proposition 2.1 ("Minkowski's lemma") reads "Let $L$ be a lattice, and $h\in O(L)$ with $(h-1)L\subseteq4L$. Then $h=1$", and it cites the same Minkowski paper as stated in Serre 2007, Lemma 1. Its hidden subgroup $H$ consists of classes acting as $1+2X$ on $J^\sharp/2^\kappa J$, and Lemma 2.5(d) states that $H$ "is an elementary abelian 2-group … generated by at most $r$ elements; and $H\cap\Gamma_1=\{0\}$", where the elements of $\Gamma_1$ act as $1+4Y$. The proof of its Theorem 33.2 invokes "the well-known fact that an element of finite order of $GL_r(\mathbb Z)$ that is congruent to 1 modulo 2 has order at most two". All three follow from Theorem 6.2 at $p=2$. The paper states them in its own setting, a lattice $J$ with dual $J^\sharp$ (and, in Theorem 33.2(a), the stronger hypothesis $h-1\in4\mathfrak n$), and its $H$ is isomorphic to a subgroup of $K_1(O(J))$ rather than equal to it.

*(Verified by computation.)* The script code/symmetry_survival_check.py ([archive reference 4](#research-archive-4)) enumerates the full automorphism groups of $\mathbb Z^4$ (order 384), $A_2$ (12), $A_3$ (48), $D_4$ (1152; $D_4$ is the Barnes–Wall lattice $\mathrm{BW}_4$), and $E_6$ (103680), and intersects each with the kernel modulo $p^m$ for $p\in\{2,3,5,7\}$ and $m\in\{1,2,3\}$. Every intersection is trivial except at $2^1$, where it has 16 elements for $\mathbb Z^4$ (the diagonal sign changes) and 2 elements ($\pm I$) for the four root lattices, each of exponent 2 and abelian. As a control on the hypothesis, the infinite-order matrix $\begin{pmatrix}1&9\\0&1\end{pmatrix}$ lies in the kernel modulo $3^2$.

### 6.3 Infinite-order symmetries

**Theorem 6.3 (unit symmetries are hidden at every level).** *(Proved here; the computation is the standard lifting-the-exponent argument.)* Let $\gamma\in\mathrm{GL}_n(\mathbb Z)$ have infinite order, let $p$ be prime, and let $N_m$ be the order of $\gamma$ modulo $p^m$. For odd $p$ put $m_0=1$; for $p=2$ put $m_0=2$. Put $b=N_{m_0}$ and $k=v_p(\gamma^{b}-I)$, which is finite because $\gamma^b\ne I$, and satisfies $k\ge m_0$.
(a) $N_m=b\,p^{\max(0,m-k)}$ for every $m\ge m_0$.
(b) $K_m(\langle\gamma\rangle)=\langle\gamma^{N_m}\rangle$ is infinite cyclic, so it is nontrivial at every level.
(c) For $m\ge\max(k,m_0)$ the layer $K_m/K_{m+1}$ is cyclic of order $p$; for $m_0\le m<k$ it is trivial. Each digit of precision beyond the $k$-th reveals exactly one base-$p$ digit of the return time, and no finite precision reveals all of $\langle\gamma\rangle$.

*Proof.* (a) If $\gamma^n\equiv I\pmod{p^m}$ with $m\ge m_0$, then $\gamma^n\equiv I\pmod{p^{m_0}}$, so $b\mid n$. Write $n=bt$ and $M=\gamma^b=I+p^kX$ with $X\not\equiv0\pmod p$. Iterating Lemma 6.1(b) (valid because $k\ge2$ when $p=2$) gives $M^{p^r}=I+p^{k+r}X_r$ with $X_r\equiv X\pmod p$. For $t=p^ru$ with $p\nmid u$, Lemma 6.1(a) gives $M^t\equiv I+up^{k+r}X_r\not\equiv I\pmod{p^{k+r+1}}$. Hence $M^t\equiv I\pmod{p^m}$ if and only if $k+r\ge m$, and the least such $t$ is $p^{\max(0,m-k)}$. (b) $K_m(\langle\gamma\rangle)=\{\gamma^n:N_m\mid n\}$, which is infinite because $\gamma$ has infinite order. (c) $K_m/K_{m+1}\cong\mathbb Z/(N_{m+1}/N_m)$. $\square$

For $C$ at $p=109$ this gives $b=54$, $k=1$, $N_m=54\cdot109^{m-1}$, which is Corollary 2.4.

*(Verified by computation.)* For $C$, $\begin{pmatrix}3&1\\2&1\end{pmatrix}$, $\begin{pmatrix}5&2\\2&1\end{pmatrix}$, the unipotent $\begin{pmatrix}1&1\\0&1\end{pmatrix}$, $\begin{pmatrix}1+p^4&p^2\\p^2&1\end{pmatrix}$ (which has $k=2$), and the $3\times3$ companion matrix of $x^3-x-1$, the script compares the order modulo $p^m$ with (a) for $p\in\{2,3,5,7,11,13,109\}$ (the $3\times3$ case for $p\le13$) and $m_0\le m\le5$ ($m\le4$ at 109). The order is found by brute force, independently of (a), whenever the predicted order is at most $2\times10^5$. In the remaining cases it is taken as the least $b\,p^j$ with $\gamma^{bp^j}\equiv I$; the script prints these cases. They are most cases at $p=109$ with $m\ge3$; $C$, $\begin{pmatrix}3&1\\2&1\end{pmatrix}$ and the unipotent matrix at $p=13$, $m=5$; and the $3\times3$ matrix at $(p,m)=(11,5),(13,4),(13,5)$. The least $b\,p^j$ is the order because the kernel of reduction modulo $p^{m_0}$ is a $p$-group, so these cases test the value of $k$ but assume the shape $b\,p^j$. There are no mismatches. Two cases have $k>m_0$ without being built to: $\begin{pmatrix}5&2\\2&1\end{pmatrix}$ at $p=13$ ($h=14$, $k=2$) and $\begin{pmatrix}3&1\\2&1\end{pmatrix}$ at $p=2$ ($b=4$, $k=3$).

### 6.4 The fidelity law for every unit clock

**Theorem 6.4 (return-time fidelity for any infinite-order element of $\mathrm{SL}_2(\mathbb Z)$).** *(Proved here; verified by computation.)* Let $p$ be odd, $e\ge1$, $N=p^e$, and $\gamma=\begin{pmatrix}\alpha&\beta\\ \gamma_{21}&\delta\end{pmatrix}\in\mathrm{SL}_2(\mathbb Z)$ of infinite order. Let $h$ be the order of $\gamma$ modulo $p$, $k=v_p(\gamma^h-I)$, and $A$ the integer matrix with $\gamma^h=I+p^kA$.
(i) There is a unitary $U_\gamma$ on $\mathbb C^N$ with $U_\gamma D(v)U_\gamma^\dagger=D(\gamma v)$ for all $v$, unique up to a phase.
(ii) $A\not\equiv0\pmod p$, and if $\beta\not\equiv0\pmod p$ then $A_{12}\not\equiv0\pmod p$.
(iii) If $A_{12}\not\equiv0\pmod p$, then for $x\in\mathbb Z/N$ and $|\psi_j\rangle=U_\gamma^{hj}|x\rangle$,

$$
F(j,j')=|\langle\psi_j|\psi_{j'}\rangle|^2=p^{-(e-s)},\qquad s=\min\{e,\;k+v_p(j'-j)\}. \tag{6}
$$

(iv) Without any condition on $A_{12}$, there is $g\in\mathrm{SL}_2(\mathbb Z)$ such that the states $U_\gamma^{hj}U_g|x\rangle$ satisfy (6). If $\beta\not\equiv0\pmod p$, $g=I$ works.

*Proof.* (i) The proof of Lemma 1.3 shows that $\widehat L$ realizes $\Lambda=\begin{pmatrix}1&0\\1&1\end{pmatrix}$ and $\mathcal F$ realizes $J=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$; it never uses $C$. The matrices $J^{-1}=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ and $J^{-1}\Lambda^{-1}J=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ generate $\mathrm{SL}_2(\mathbb Z)$, so $J$ and $\Lambda$ do, and products of realizing unitaries realize products. Two realizations differ by an operator commuting with $X$ and $Z$, which is a scalar by Lemma 1.2(c).
(ii) $A\not\equiv0$ by the choice of $k$. Since $\gamma^h$ commutes with $\gamma$, $A\gamma=\gamma A$. As in §1.4, $\det(I+p^kA)=1$ gives $\mathrm{tr}A\equiv0\pmod p$. Suppose $A_{12}\equiv0$. Then $A\bmod p$ is lower triangular with diagonal $(a_0,-a_0)$. If $a_0\not\equiv0$, the $-a_0$-eigenspace of $A\bmod p$ is the line $\mathbb F_pe_2$; if $a_0\equiv0$, $A\bmod p$ is a nonzero multiple of $\begin{pmatrix}0&0\\1&0\end{pmatrix}$ and its kernel is $\mathbb F_pe_2$. Either way $\gamma\bmod p$, which commutes with $A\bmod p$, preserves $\mathbb F_pe_2$, so $\gamma e_2=(\beta,\delta)^{\mathsf T}$ has $\beta\equiv0\pmod p$.
(iii) The induction of Proposition 2.2, started at exponent $k$ instead of 1 and using Lemma 6.1(b), gives $\gamma^{hp^r}=I+p^{k+r}B_r$ with $B_r\equiv A\pmod p$. For $m=p^vu\ne0$ with $p\nmid u$, Lemma 2.1(c) then gives $\gamma^{hm}\equiv I+p^{k+v}uA\pmod{p^{k+v+1}}$. If $k+v<e$, the upper-right entry of $\gamma^{hm}\bmod p^e$ has valuation exactly $k+v$ (because $u$ and $A_{12}$ are units) and the upper-left entry is $\equiv1\pmod{p^{k+v}}$, so Lemma 3.1 at $x$ gives $|\langle x|U_\gamma^{hm}|x\rangle|^2=p^{k+v}/p^e$. If $k+v\ge e$, then $\gamma^{hm}\equiv I\pmod{p^e}$, $U_\gamma^{hm}$ is a scalar by the argument of Corollary 1.4, and the fidelity is $1$. Apply this with $m=j'-j$, as in the proof of Theorem 3.2(b).
(iv) $A\bmod p$ is nonzero with trace zero, so it is not a scalar ($cI$ with $2c=0$ forces $c=0$ for odd $p$). Hence some $v\in\mathbb F_p^2$ is not an eigenvector of $A\bmod p$. Since $\mathrm{SL}_2(\mathbb Z)\to\mathrm{SL}_2(\mathbb F_p)$ is onto, some $g\in\mathrm{SL}_2(\mathbb Z)$ has second column reducing to $v$. The element $\gamma'=g^{-1}\gamma g$ has the same $h$ and $k$ as $\gamma$, and its layer matrix is $A'=g^{-1}Ag$. Since $A'e_2=g^{-1}Av$ and $Av\notin\mathbb F_pv$, $A'e_2\notin\mathbb F_pe_2$, so $A'_{12}\not\equiv0$. The unitary $U_g^\dagger U_\gamma U_g$ realizes $\gamma'$, so by (i) it equals $U_{\gamma'}$ up to a phase. Therefore $|\langle x|U_g^\dagger U_\gamma^{hm}U_g|x\rangle|=|\langle x|U_{\gamma'}^{hm}|x\rangle|$, and (iii) for $\gamma'$ gives (6) for the states $U_\gamma^{hj}U_g|x\rangle$. If $\beta\not\equiv0$, then (ii) gives $A_{12}\not\equiv0$ and $g=I$. $\square$

So the fidelity law depends on the clock only through $h$ and $k$. Every infinite-order element of $\mathrm{SL}_2(\mathbb Z)$ whose upper-right entry is a unit modulo $p$ gives the same law from the position state, whether it is hyperbolic like $C$ or unipotent like $\begin{pmatrix}1&1\\0&1\end{pmatrix}$, and by (iv) every infinite-order element gives it from a suitable stabilizer state $U_g|x\rangle$. The hypothesis in (iii) is needed for the position state. At $p=3$, $e=3$, the position state gives $F=1$ for every pair under $\begin{pmatrix}1&0\\1&1\end{pmatrix}$, $F=0$ under $\begin{pmatrix}4&9\\27&61\end{pmatrix}$, and $F=1/3$ where (6) predicts $1/9$ under $\begin{pmatrix}1&3\\1&4\end{pmatrix}$; all three have $A_{12}\equiv0$.

**Corollary 6.5 (the golden law at every odd prime).** *(Proved here.)* Take $h=h_p$, the order of $C$ modulo $p$. The upper-right entry of $C$ is 1, so $A_{12}\not\equiv0$ at every odd prime, and $p^kA_{12}=F_{2h}$ gives $k_p=v_p(F_{2h_p})$. Hence Theorem 3.2 holds at every odd prime in the form (6) with $k=k_p$. At primes that are not Wall–Sun–Sun primes $k_p=1$ and (6) is (2). At a Wall–Sun–Sun prime, if one exists, the law shifts by $k_p-1$ digits instead of failing. This replaces the caveat in Remark 3.5 and in §1.4: hypothesis (H2) is needed for the form (2), not for the existence of a closed law.

*(Verified by computation.)* The script builds $U_\gamma$ without using §1.3 or Lemma 3.1: it takes the fixed vector $\phi_0$ of $D(\beta,\delta)$, whose eigenvalue-one space has dimension one in every case, and sets $U_\gamma|z\rangle=D(z\alpha,z\gamma_{21})\phi_0$. It checks unitarity and both covariance relations to $3\times10^{-13}$, then compares all pairwise fidelities of $|\psi_0\rangle,\dots,|\psi_J\rangle$ ($J+1=42$ or $61$ states) with (6). The cases are $C$ at $(p,e)=(3,4),(5,3)$; $\begin{pmatrix}3&1\\2&1\end{pmatrix}$ at $(3,4),(7,3)$; $\begin{pmatrix}5&2\\2&1\end{pmatrix}$ at $(5,3)$, $(13,2)$ and $(13,3)$, where $k=2$ arises naturally; $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ at $(3,5),(7,3)$; and $\begin{pmatrix}82&9\\9&1\end{pmatrix}$ at $(3,5)$ and $\begin{pmatrix}626&25\\25&1\end{pmatrix}$ at $(5,3)$, both built with $k=2$. The largest deviation from (6) is $4.2\times10^{-12}$. At $(13,2)$, $k=e$, so (6) predicts $F=1$ and the check only confirms that $U_\gamma^h$ is a scalar; $(13,3)$ is the nontrivial test of a naturally occurring $k=2$. In the three nontrivial $k=2$ cases, the law with $k$ forced to 1 is off by $0.67$ to $0.92$, so the shift by $k$ is detected, not absorbed. For part (iv), the script takes the three matrices with $A_{12}\equiv0$ listed above at $(p,e)=(3,3)$. From the position state their deviations from (6) are $0.889$, $0.333$ and $0.667$; from $U_g|1\rangle$ with $g=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ they are at most $4\times10^{-14}$.

### 6.5 Why the two programs split

**Corollary 6.6 (definite versus indefinite).** *(Proved here from Theorems 6.2–6.4; the finiteness of $O(L)$ is Cited as standard.)*
(a) If $\Gamma$ preserves a positive-definite form on $L$, then $\Gamma\le O(L)$ is finite, because $O(L)$ is a discrete subgroup of the compact group $O(n)$. By Theorem 6.2, a reading at precision $p^m$ hides no symmetry for odd $p$, hides at most an elementary abelian 2-group at precision 2, and hides nothing at precision 4.
(b) If $\Gamma$ contains an element of infinite order, which is impossible when $\Gamma$ preserves a definite form, then by Theorem 6.3 a reading at any precision of any prime hides a nontrivial cyclic group at every level, and past level $k$ each digit reveals one base-$p$ digit of it. For $\Gamma\le\mathrm{SL}_2(\mathbb Z)$ and odd $p$, the hidden layers are distinguishable by a quantum reading from a suitable start state with fidelity exactly $p^{-(e-s)}$ (Theorem 6.4(iii)–(iv)). Elements of determinant $-1$, such as $Q$, reverse the commutation phase of the Weyl operators, are realized by antiunitaries rather than unitaries, and are not covered.

The hidden subgroup of paper 01 is a group of isometries of a positive-definite lattice acting trivially modulo 2 (its Lemma 2.5(d)). Part (a) is why that construction is a construction at $p=2$, and why its hidden group meets the level-4 kernel trivially (its Theorem 33.2(a)). The golden map preserves the indefinite form $x^2-xy-y^2$: the Gram matrix of $2(x^2-xy-y^2)$ is $B=\begin{pmatrix}2&-1\\-1&-2\end{pmatrix}$, and $C^{\mathsf T}BC=B$ and $Q^{\mathsf T}BQ=-B$, and $\det B=-5$ *(verified by computation)*. $C$ has infinite order, so it falls under (b) at every odd prime. The split between the two programs is the split between definite and indefinite forms.

This explains why $p=2$ is forced on the paper 01 construction. It does not describe what that paper's algorithm does with its many binary levels, which carry the lattice data rather than the hidden isometries.

### 6.6 The sign level

The finite-order part of a symmetry group carries its signs: the parity $-I$, and reversors such as the quarter-turn $J=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$, which satisfies $JCJ^{-1}=C^{-1}$ and $J^2=-I$. Theorem 6.2 already says that none of them can hide at an odd prime. This section says what they do instead: they act on the hidden layers, and the sign combines with the clock to give the hidden group one extra $\mathbb Z/2$ at every level.

**Theorem 6.7 (the sign level).** *(Proved here; verified by computation.)* Let $p$ be odd, $\gamma\in\mathrm{SL}_2(\mathbb Z)$ of infinite order, and $h$, $k$, $N_m=h\,p^{\max(0,m-k)}$ as in Theorem 6.3.
(a) In any group $G\le\mathrm{GL}_2(\mathbb Z)$ containing $\gamma$, every element of finite order other than $I$, in particular $-I$ and every reversor of finite order, acts nontrivially on $L/pL$. So every $K_m(G)$ is torsion-free.
(b) $-I\in\langle\gamma\bmod p\rangle$ if and only if $h$ is even. In that case $\gamma^{h/2}\equiv-I\pmod p$ and $\gamma^{N_m/2}\equiv-I\pmod{p^m}$ for every $m\ge1$. If $h$ is odd, no power of $\gamma$ is $\equiv-I$ modulo any $p^m$.
(c) If $h$ is even, $K_m(\langle\gamma,-I\rangle)=\langle-\gamma^{N_m/2}\rangle$, which contains $K_m(\langle\gamma\rangle)=\langle\gamma^{N_m}\rangle$ with index 2. Neither $-I$ nor $\gamma^{N_m/2}$ is hidden at level $m$, but their product is. So at every level the hidden group has one extra $\mathbb Z/2$, the sign of the half-return. This bit does not accumulate: for $m\ge k$, $K_{m+1}=\langle(-\gamma^{N_m/2})^p\rangle$, so the layer revealed by each further digit is still $\mathbb Z/p$.
(d) If $\rho\in\mathrm{GL}_2(\mathbb Z)$ satisfies $\rho\gamma\rho^{-1}=\gamma^{-1}$, then conjugation by $\rho$ preserves each $K_m(\langle\gamma\rangle)$ and acts on each layer $K_m/K_{m+1}\cong\mathbb Z/p$ ($m\ge k$) as $-1$. In coordinates, if $\gamma^{N_m}=I+p^mX$, then $\gamma^{-N_m}\equiv I-p^mX\pmod{p^{m+1}}$.
(e) Let $\Pi|z\rangle=|-z\rangle$ on $\mathbb C^{p^e}$. Then $\Pi D(v)\Pi^{-1}=D(-v)$, and $\Pi$ commutes with every $U_\gamma$. If $h$ is even, $U_\gamma^{N_e/2}=c\,\Pi$ for a phase $c$. So the half-period sends $|x\rangle$ to $|-x\rangle$ up to a phase, every $U_\gamma$ conserves parity, and on the parity eigenstates $(|x\rangle\pm|-x\rangle)/\sqrt2$ with $x\not\equiv0$ the value of the finite Wigner function at the origin, $W(0,0)=\mathrm{tr}(\rho\Pi)/p^e$, stays equal to $\pm p^{-e}$ at all times.

*Proof.* (a) Theorem 6.2 with $m=1$.
(b) An element $g\in\mathrm{SL}_2(\mathbb F_p)$ with $g^2=I$ is $\pm I$: otherwise its eigenvalues would be $1$ and $-1$ and $\det g=-1$. If $h$ is even, $(\gamma^{h/2})^2\equiv I$ and $\gamma^{h/2}\not\equiv I$, so $\gamma^{h/2}\equiv-I\pmod p$. If $\gamma^n\equiv-I\pmod p$, then $h\mid2n$ and $h\nmid n$, so $h$ is even. For the lift, write $\gamma^{h/2}=-(I+p^{k'}Y)$ with $Y\not\equiv0\pmod p$; $k'$ is finite because $\gamma^{h/2}\ne-I$ ($\gamma$ has infinite order). Then $\gamma^h=I+2p^{k'}Y+p^{2k'}Y^2$, and since $p$ is odd, $k'=k$. Put $M=I+p^kY$. Iterating Lemma 6.1(b) gives $M^{p^r}\equiv I\pmod{p^{k+r}}$, so $\gamma^{(h/2)p^r}=(-1)^{p^r}M^{p^r}\equiv-I\pmod{p^{k+r}}$. Taking $r=\max(0,m-k)$ gives $\gamma^{N_m/2}\equiv-I\pmod{p^m}$. If $h$ is odd, no power is $-I$ modulo $p$, hence modulo $p^m$.
(c) The elements of $\langle\gamma,-I\rangle$ are $\pm\gamma^n$. Here $\gamma^n\in K_m$ if and only if $N_m\mid n$, and $-\gamma^n\in K_m$ if and only if $\gamma^n\equiv-I\equiv\gamma^{N_m/2}\pmod{p^m}$, that is, if and only if $n\equiv N_m/2\pmod{N_m}$. So $K_m=\langle-\gamma^{N_m/2}\rangle$, and $(-\gamma^{N_m/2})^2=\gamma^{N_m}$.
(d) $\rho\gamma^n\rho^{-1}=\gamma^{-n}$, so $\rho$ preserves $K_m$ and inverts its cyclic layers. In coordinates, $I=(I+p^mX)(I+p^mX')=I+p^m(X+X')+p^{2m}XX'$ gives $X'\equiv-X\pmod p$.
(e) $\Pi D(q,m)\Pi^{-1}|z\rangle=\omega^{-m(z-q/2)}|z-q\rangle=D(-q,-m)|z\rangle$, so $\Pi$ realizes $-I$. By Theorem 6.4(i), $U_\gamma$ is a phase times a product of $\widehat L^{\pm1}$ and $\mathcal F^{\pm1}$, and $\Pi$ commutes with both: $(-z)^2=z^2$, and $\mathcal F|-z\rangle=\Pi\mathcal F|z\rangle$. If $h$ is even, (b) gives $\gamma^{N_e/2}\equiv-I\pmod{p^e}$, so $U_\gamma^{N_e/2}$ and $\Pi$ realize the same element and differ by a scalar (Lemma 1.2(c)). For odd $N$ the phase-point operator at the origin of the standard finite Wigner function is $N^{-1}\sum_vD(v)=\Pi$ (Gross 2006), which gives $W(0,0)=\mathrm{tr}(\rho\Pi)/N$; on $(|x\rangle\pm|-x\rangle)/\sqrt2$ this is $\pm1/N$, and it is conserved because $\Pi$ commutes with $U_\gamma$. $\square$

At $p=109$, $h=54$ and $k=1$, so $C^{27\cdot109^{e-1}}\equiv-I\pmod{109^e}$ and $U^{27\cdot109^{e-1}}=c\,\Pi$ at every depth. This proves the draft's half-period parity claim (geometry109 line 249), which §8 listed as not verified. The elements $\pm C^nJ$ of $\langle C,J\rangle$ satisfy $(C^nJ)^2=-I$, so they have order 4 and are never hidden, and $K_m(\langle C,J\rangle)=K_m(\langle C,-I\rangle)=\langle-C^{27\cdot109^{m-1}}\rangle$.

The sign is therefore not attached to any particular depth. It is present at every depth, carried by the half-period $27\cdot109^{e-1}$, and what changes with depth is only the length of that half-period.

*(Verified by computation.)* The script checks $JCJ^{-1}=C^{-1}$ and $J^2=-I$. For $C$, $\begin{pmatrix}1&1\\0&1\end{pmatrix}$, its negative, $\begin{pmatrix}3&1\\2&1\end{pmatrix}$, and the maximal split and non-split companion matrices at $p\in\{5,7,13,29,109\}$, it checks that $-I$ occurs in $\langle\gamma\bmod p\rangle$ exactly when $h$ is even (for example $h=7$ for $C$ at $p=29$, with no sign), and that $\gamma^{N_m/2}\equiv-I\pmod{p^m}$ for $m\le4$. It conjugates $C^{54\cdot109^{m-1}}$ by $J$ modulo $109^{m+1}$ for $m=1,2,3$ and checks that the layer digit changes sign; at $m=1$ the digit of $C^{54}$ is $\begin{pmatrix}13&26\\26&96\end{pmatrix}$ and that of $JC^{54}J^{-1}$ is $\begin{pmatrix}96&83\\83&13\end{pmatrix}$. As a control, conjugation by $\begin{pmatrix}1&1\\0&1\end{pmatrix}$, which does not normalize $\langle C\rangle$, gives $\begin{pmatrix}39&83\\26&70\end{pmatrix}$, not the negative. With the FFT form of $U$ at $N=109$ and $N=109^2$, $U^{27}$ and $U^{2943}$ equal $c\,\Pi$ on a random vector with $|c|=1$ to twelve digits and residual at most $5\times10^{-14}$, while one step earlier the residual from the nearest multiple of $\Pi v$ is $0.999$. $\Pi$ commutes with $U$ to $6\times10^{-16}$, and after 777 golden steps at $N=109^2$ the two parity states still have $N\,W(0,0)=\pm1.000000000000$.

### 6.7 Three clocks, one law

**Theorem 6.8 (three clock types).** *(Proved here; verified by computation.)* Let $p$ be odd, $\gamma\in\mathrm{SL}_2(\mathbb Z)$, $t=\mathrm{tr}\,\gamma$ and $\Delta=t^2-4$.
(a) If $|t|\le1$, $\gamma$ has finite order 4, 6 or 3 (for $t=0,1,-1$), the same order modulo $p$, and it is never hidden. If $|t|\ge2$ and $\gamma\ne\pm I$, $\gamma$ has infinite order.
(b) For $\gamma$ of infinite order, the reduction modulo $p$ has exactly one of three types.
- Split, when $\left(\frac\Delta p\right)=1$: $\gamma$ is conjugate over $\mathbb F_p$ to $\mathrm{diag}(\lambda,\lambda^{-1})$, and $h=\mathrm{ord}\,\lambda$ divides $p-1$.
- Non-split, when $\left(\frac\Delta p\right)=-1$: the eigenvalues are $\lambda$ and $\lambda^{-1}=\lambda^p$ in $\mathbb F_{p^2}\setminus\mathbb F_p$, and $h$ divides $p+1$.
- Null, when $p\mid\Delta$: $\gamma\equiv\varepsilon(I+N)$ with $\varepsilon=\pm1$ and $N^2\equiv0$, and $h\in\{1,2\}$ if $N\equiv0$, otherwise $h=p$ for $\varepsilon=1$ and $h=2p$ for $\varepsilon=-1$.
(c) For $p\ge5$ the maximal values $p-1$, $p$ (and $2p$), and $p+1$ are each attained by an infinite-order element of $\mathrm{SL}_2(\mathbb Z)$. At $p=3$ the split type is empty, because $\mathbb F_3^\times=\{\pm1\}$ forces $\lambda=\lambda^{-1}$ and hence $p\mid\Delta$; the null and non-split maxima are still attained.
(d) In every type, Theorems 6.3, 6.4 and 6.7 apply unchanged. The type constrains $h$ as in (b), and $h$ decides whether there is a sign bit ($h$ even). It does not change the layer structure (one $\mathbb Z/p$ per level past $k$) or the fidelity law (6).

*Proof.* (a) For $t=0,1,-1$ the characteristic polynomial $x^2-tx+1$ is $\Phi_4$, $\Phi_6$ or $\Phi_3$, so by Cayley–Hamilton $\gamma$ has order 4, 6 or 3, and Theorem 6.2 says reduction modulo $p$ is injective on $\langle\gamma\rangle$. For $|t|=2$, $(\gamma-\tfrac t2I)^2=0$, so $\gamma=\pm(I+N)$ with $N^2=0$, and $\gamma^n=(\pm1)^n(I+nN)\ne I$ for $n\ne0$ unless $N=0$. For $|t|\ge3$ there is a real eigenvalue of absolute value greater than 1.
(b) If $p\nmid\Delta$, the characteristic polynomial has two distinct roots with product 1. They lie in $\mathbb F_p$ when $\Delta$ is a square, and otherwise in $\mathbb F_{p^2}$, where Frobenius swaps them, so $\lambda^p=\lambda^{-1}$ and $\lambda^{p+1}=1$. In both cases $\gamma\bmod p$ is diagonalizable and has the order of $\lambda$. If $p\mid\Delta$, then $t\equiv2\varepsilon$, Cayley–Hamilton gives $(\gamma-\varepsilon I)^2\equiv0$, and $\gamma^n\equiv\varepsilon^n(I+nN)$ with $N=\varepsilon\gamma-I$.
(c) Split ($p\ge5$, so that a primitive root $g$ has $g\ne g^{-1}$): take a primitive root $g$ modulo $p$ and an integer $t\ge3$ with $t\equiv g+g^{-1}$. The companion matrix $\begin{pmatrix}t&-1\\1&0\end{pmatrix}$ has eigenvalues $g^{\pm1}$ modulo $p$, so $h=p-1$, and it has infinite order because $t\ge3$. Non-split: the norm-one group of $\mathbb F_{p^2}^\times$ is cyclic of order $p+1$. Take a generator $\lambda$ and an integer $t\ge3$ with $t\equiv\lambda+\lambda^p$; then $h=p+1$. Null: $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ and its negative give $h=p$ and $2p$.
(d) Theorems 6.3, 6.4 and 6.7 assume only that $\gamma\in\mathrm{SL}_2(\mathbb Z)$ has infinite order, plus, for the position state in 6.4(iii), that $A_{12}\not\equiv0$. By 6.4(ii) that condition is automatic when the upper-right entry of $\gamma$ is a unit modulo $p$, as it is for the companion matrices and the unipotent ones above. $\square$

At $p=109$ the three clocks of lengths 108, 109 and 110 in the second-level post ([archive reference 5](#research-archive-5)) and the 108 and 110 post ([archive reference 6](#research-archive-6)) are the maximal clocks of the three types: split (boost), null (null rotation) and non-split (rotation). The script realizes them with infinite-order integer matrices: $\begin{pmatrix}4&-1\\1&0\end{pmatrix}$ with $h=108$, $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ and its negative with $h=109$ and $218$, and $\begin{pmatrix}6&-1\\1&0\end{pmatrix}$ with $h=110$. Each has $k=1$, so each is hidden one 109-ary digit per level past the first, with the same fidelity law. The golden matrix $C$ is a split clock of length $h=54$. Modulo 109 it lies in a split torus conjugate to the one generated by $\begin{pmatrix}4&-1\\1&0\end{pmatrix}$, not in that torus itself.

*(Verified by computation.)* The script checks that the traces $0,1,-1$ give orders 4, 6, 3 over $\mathbb Z$ and modulo $3,5,7,11,13,109$. It takes 324 infinite-order matrices (two families with each trace $2\le|t|\le61$, plus matrices $\pm\begin{pmatrix}1&qj\\0&1\end{pmatrix}$ and $\pm\begin{pmatrix}1+qj&q\\-qj^2&1-qj\end{pmatrix}$ that are $\equiv\pm I$ modulo $q$) and reduces each modulo $p\in\{3,5,7,11,13,29,109\}$. In all 2,268 cases $h$ lies where (b) says, including the refinement by $\varepsilon$ in the null type. Each of the five branches occurs (split 513, non-split 735, null scalar 96, null with $\varepsilon=\pm1$ 462 each), and no case at $p=3$ is split. For the four clocks at 109 above, it checks the order law of Theorem 6.3 through $109^4$ and that the upper-right entry of $\gamma^{hm}$ has valuation $\min(4,1+v_{109}(m))$ for 42 values of $m$, which is the arithmetic input of Theorem 6.4. It simulates the fidelity law (6) with the independently built $U_\gamma$ for a split, a null and a non-split clock at $(p,e)=(7,3)$ and $(13,2)$; the largest deviation is $2\times10^{-13}$.

### 6.8 The tower in one statement

**Theorem 6.9 (precision readings of $\mathrm{SL}_2(\mathbb Z)$ at an odd prime).** *(Proved here, as the conjunction of Theorems 6.2–6.8, 6.11 and 6.14, Proposition 6.12 and the normalizer argument below; verified by computation.)* Let $p$ be odd and read $\mathbb Z^2$, and its quantum lift on $\mathbb C^{p^e}$, at precision $p^e$.
(i) The symmetries of finite order, namely the sign $-I$ and the elliptic elements of order 3, 4 and 6 (among them the quarter-turn $J$, realized by the Fourier transform), are visible at the first digit and never hidden. The only ones that normalize a given clock $\langle\gamma\rangle$ are $\pm I$, which fix its layers, and reversors of $\gamma$, which act on them as $-1$; elements of order 3 and 6 normalize no clock. For the whole group $\mathrm{SL}_2(\mathbb Z)$ the layer at each level $m\ge1$ is $\Gamma(p^m)/\Gamma(p^{m+1})\cong\mathfrak{sl}_2(\mathbb F_p)$, on which finite-order elements act by conjugation.
(ii) Every symmetry of infinite order is a clock of one of three types, split, null or non-split. Its first-digit period $h$ divides $p-1$, equals $p$ or $2p$, or divides $p+1$.
(iii) For each clock, past a threshold $k$, each further digit hides exactly one more base-$p$ digit of its return time. A quantum reading from a suitable start state distinguishes two returns with fidelity $p^{-(e-s)}$, $s=\min(e,k+v_p(j'-j))$, for all three types.
(iv) When $h$ is even, the half-period is the sign: $\gamma^{N_e/2}\equiv-I\pmod{p^e}$, its quantum lift is the parity $\Pi$, and together with $-I$ it gives the hidden group one extra $\mathbb Z/2$ at every level without changing the per-digit layers.
(v) The trace, which keeps only the conjugacy class, reads the layer at level $m$ through the quadratic form $\det$ on $\mathfrak{sl}_2(\mathbb F_p)$, at valuation $2m$: $\mathrm{tr}\,\varepsilon(I+p^mX)-2\varepsilon=-\varepsilon p^{2m}\det X$. For a clock it reads the return $\gamma^n$ at valuation $2s_n+\eta$, where $\eta=0$ for split and non-split clocks and $\eta\ge1$ for null clocks with $\gamma\bmod p\ne\pm I$. So at precision $p^e$ the return test $\mathrm{tr}\,\gamma^n\equiv2$ detects only returns to level $\lceil e/2\rceil$, although the trace values themselves carry more. The trace gives each return the same value as its reverse (the reversor's $-1$ in (i)), and the Chebyshev maps $D_n=\mathrm{tr}\circ(\gamma\mapsto\gamma^n)$ move the valuation by $2v_p(n)$. The Chebyshev fold $D_2(p^eu)-D_2(0)=p^{2e}u^2$ can be read as the quarter-turn deformed into a clock with $h=4$, $k=e$. For split and non-split clocks the sign is recovered at valuation $s_n+k$ by the polarization $\mathrm{tr}((\gamma^n-I)(\gamma^h-I))$. The quantum trace $|\mathrm{tr}\,U_G|^2=\#\mathrm{Fix}(G)$ separates all $e+1$ depths.
(vi) For a split or non-split clock with $e>k$, a reversor $\rho$ exists modulo $p^e$. Let $a$ be an eigenvector of $U_\gamma$, and suppose $U_\rho a$ has the same first-level eigenvalue and a different hidden charge. Then $a$ and $U_\rho a$ span a qubit whose $X$ coordinate survives the first-level clock (probability $1$), is erased by the hidden clock $U_\gamma^h$ (probability $\tfrac12$), and is invisible to every Weyl operator $D(p^{e-k}w)$. A split clock with $h$ even has $p^{e-k}-1$ such eigenvalue pairs. At $e=k+1$ each eigenvalue in a pair has multiplicity $(p-1)p^{k-1}/h$, so the hidden qubits of digit $k+1$ number $(p-1)^2p^{k-1}/h$: 108 at $p=109$ for a maximal clock ($h=108$), and 216 for the golden map ($h=54$).

*Proof of the normalizer statement in (i).* Let $\delta$ have finite order and $\delta\gamma\delta^{-1}=\gamma^{\pm1}$. If the sign is $+$, $\delta$ commutes with $\gamma$. For hyperbolic $\gamma$ it is then diagonal in $\gamma$'s eigenbasis with eigenvalues $\pm1$; the eigenlines of $\gamma$ are irrational and those of a rational involution with eigenvalues $1,-1$ are rational, so $\delta=\pm I$. For $\gamma=\pm(I+N)$ with $N\ne0$, $\delta$ preserves $\ker N$ and has the form $\pm(I+cN)$, which has finite order only for $c=0$. If the sign is $-$ and $\delta$ has order 3 or 6, then $\delta^3=\pm I$ is central, while an odd power of a reversor still reverses, so $\gamma=\gamma^{-1}$, which is impossible for infinite order. $\square$

*(Verified by computation.)* At $p=109$ the script computes the trace of conjugation on $\mathfrak{sl}_2(\mathbb F_{109})$: $3$ for $-I$, $-1$ for $J$, and $0$ for the elements $\begin{pmatrix}0&-1\\1&-1\end{pmatrix}$ and $\begin{pmatrix}1&-1\\1&0\end{pmatrix}$ of order 3 and 6. A scalar $-1$ would give $-3$. Of the four, only $-I$ and $J$ send $C$ to $C^{\pm1}$.

For the 109 tower this says the following. The first digit carries the clock periods ($h=54$ for the golden map; 108, 109 and 110 for the three maximal clocks). For each clock, every deeper digit carries one hidden $\mathbb Z/109$ layer of its return time, of the same form at every depth and read with the same fidelity law. For the full symmetry group the layer at every depth is the same $\mathfrak{sl}_2(\mathbb F_{109})$, which Theorem 5.9 shows the two golden branches fill. The sign rides along at every depth as the half-period $27\cdot109^{e-1}$. What changes from depth to depth is the integer $e-s$ in the fidelity, not the kind of structure. The trace fold and the hidden qubits are clauses (v) and (vi). The theorem does not cover the entanglement between digits or the condition-number ladder, and neither is a statement about clocks. Digit entanglement changes when a clock is conjugated by a Clifford unitary (Proposition 6.16). So no invariant of the tower determines it, and for the diagonal torus it is fixed by the conductor (Proposition 6.15). The condition-number ladder is a property of the cyclic Weyl measurement family. It comes from the full-group layers of (i) acting on directions, one factor $p$ per layer, and it is the same for every clock (Theorem 6.17).

### 6.9 The trace coordinate and the Chebyshev fold

§6.9–§6.11 treat the three phenomena that Theorem 6.9 as first stated left out: the Chebyshev fold, the hidden qubits with the entanglement between digits, and the condition-number ladder. Notation is that of §1 and §6: $p$ is odd, $N=p^e$, $D(v)$ is the Weyl operator at label $v\in(\mathbb Z/N)^2$, $U_G$ realizes $G\in\mathrm{SL}_2$ with $U_GD(v)U_G^\dagger=D(Gv)$, $K_m$ is the level-$m$ congruence kernel, and for a clock $\gamma$ of infinite order $h$, $k$, $A$ and $N_m=h\,p^{\max(0,m-k)}$ are as in Theorems 6.3–6.4. New symbols: $t=\mathrm{tr}\,\gamma$ and $\Delta=t^2-4$ as in Theorem 6.8; $s_n=v_p(\gamma^n-I)$, without the truncation at $e$ used in (6); $Y=2\gamma-tI$; the scalar depth $\sigma=v_p(Y)$; and the nilpotency excess $\eta=v_p(\Delta)-2\sigma$, with $\eta=\infty$ when $\Delta=0$. The Lucas polynomials are written $\mathcal U_n(t)$, so they are not confused with unitaries. The Dickson polynomials are written $D_n(x)$; Weyl operators always carry an argument, $D(v)$. The checks are in code/tower_extensions_check.py ([archive reference 7](#research-archive-7)).

The source drafts use the normalized Chebyshev map $D_2(x)=x^2-2$ and its fold $D_2(p^eu)-D_2(0)=p^{2e}u^2$ ([geometry109, §4](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#4-quadratic-folds-displaced-reads-and-missing-dimensions)). This section shows that the fold is the reading of the tower through the trace, which is the coordinate that forgets everything about $\gamma$ except its conjugacy class. The trace reads layer $m$ at digit $2m$ through a quadratic form, it loses the sign of each return, and the Chebyshev maps are the trace shadows of the power maps of the clock.

**Lemma 6.10 (Lucas and Dickson).** *(Classical; verified by computation.)* Let $\gamma\in\mathrm{SL}_2(\mathbb Z)$ and define $\mathcal U_0=0$, $\mathcal U_1=1$, $\mathcal U_{n+1}=t\,\mathcal U_n-\mathcal U_{n-1}$, and $D_0=2$, $D_1=x$, $D_{n+1}=xD_n-D_{n-1}$. For every integer $n$:
(a) $\gamma^n=\mathcal U_n(t)\,\gamma-\mathcal U_{n-1}(t)\,I$;
(b) $\mathrm{tr}\,\gamma^n=D_n(t)$, and $D_m(D_n(x))=D_{mn}(x)$;
(c) $2\gamma^n-D_n(t)\,I=\mathcal U_n(t)\,Y$, where $Y=2\gamma-tI$ is traceless with $Y^2=\Delta I$;
(d) $D_n(t)^2-4=\Delta\,\mathcal U_n(t)^2$.

*Proof.* (a) Cayley–Hamilton, $\gamma^2=t\gamma-I$, and induction in both directions. (b) Take the trace of (a): $D_n=t\,\mathcal U_n-2\,\mathcal U_{n-1}$ satisfies the Dickson recursion. Composition follows from $\mathrm{tr}((\gamma^n)^m)=D_m(\mathrm{tr}\,\gamma^n)$, applied to any $\gamma$ with trace $x$. (c) Substitute (a) and (b). $Y^2=4\gamma^2-4t\gamma+t^2I=\Delta I$. (d) Square (c). The left side is $4\gamma^{2n}-4D_n\gamma^n+D_n^2I=(D_n^2-4)I$ by Cayley–Hamilton for $\gamma^n$, and the right side is $\mathcal U_n^2\Delta I$. $\square$

$D_n(x)=2T_n(x/2)$ is the normalized Chebyshev polynomial, so $D_2$ is the source's map.

**Theorem 6.11 (the trace coordinate).** *(Proved here; verified by computation.)* Let $p$ be odd.
(a) *Fold at the centre.* For $\varepsilon=\pm1$, $m\ge1$ and $M=\varepsilon(I+p^mX)\in\mathrm{SL}_2(\mathbb Z_p)$,
$$
\mathrm{tr}\,M-2\varepsilon=-\varepsilon\,p^{2m}\det X .
$$
So $v_p(\mathrm{tr}\,M-2\varepsilon)\ge2m$, with equality exactly when $X\bmod p$ is not nilpotent. The trace sees a layer-$m$ element $X\bmod p\in\mathfrak{sl}_2(\mathbb F_p)$ only through the quadratic form $\det$, at valuation $2m$ (the $(2m+1)$-st base-$p$ digit). In particular $X$ and $-X$ give the same reading at that digit.
(b) *The source's fold read as a clock.* For $x\in\mathbb Z$ put $g_x=\begin{pmatrix}x&-1\\1&0\end{pmatrix}$, so that $\mathrm{tr}\,g_x=x$ and $D_2(x)=\mathrm{tr}\,g_x^2$. Let $x=p^eu$ with $e\ge1$ and $u$ a unit. Then $g_x\equiv J^{-1}\pmod{p^e}$ with $v_p(g_x-J^{-1})=e$, and $g_x$ is a clock of infinite order with $h=4$ and $k=e$. Its half-period $g_x^2=-I+x\,g_x$ lies in $-K_e$. The source's fold $D_2(x)-D_2(0)=\mathrm{tr}\,g_x^2+2=p^{2e}u^2$ is (a) with $\varepsilon=-1$, $m=e$ and $X=-u\,g_x$ ($\det X=u^2$). The fiber of $D_2(0)$ at output depth $K$ has $p^{\lfloor K/2\rfloor}$ points. An output read to $K$ digits fixes the input to only $\lceil K/2\rceil$ digits, which is the depth doubling of (a). This is a reading of the source, which treats $D_2$ as an angle-doubling polynomial with no group attached, and the fiber count runs over the family of clocks $g_x$, not over a single clock.
(c) *Depth law.* Let $\gamma\in\mathrm{SL}_2(\mathbb Z)$. Then $\eta\ge0$, and $\eta=0$ exactly when $Y/p^\sigma\bmod p$ is not nilpotent. For every $n$ with $s_n\ge1$,
$$
v_p(\mathrm{tr}\,\gamma^n-2)=2s_n+\eta .
$$
If $p\nmid\Delta$ (split and non-split clocks), then $\sigma=\eta=0$. If $\gamma^n=I+p^{s_n}X_n$, the leading digit is $(\mathrm{tr}\,\gamma^n-2)/p^{2s_n}\equiv-\det X_n\pmod p$, and its Legendre symbol is $\left(\frac\Delta p\right)$. Null clocks with $\gamma\bmod p\ne\pm I$ have $\sigma=0$ and $\eta\ge1$. Unipotent clocks have $\eta=\infty$.
(d) *The trace observer.* If $p\nmid\Delta$, then for every $e\ge1$
$$
\{n\ge1:\mathrm{tr}\,\gamma^n\equiv2\pmod{p^e}\}=\{n\ge1:N_{\lceil e/2\rceil}\mid n\}.
$$
So the return test by trace, $\mathrm{tr}\,\gamma^n\equiv2\pmod{p^e}$, detects only returns to level $\lceil e/2\rceil$: the layers $K_m$ with $\max(k,\lceil e/2\rceil)\le m<e$, which the group reading at precision $p^e$ separates, all pass it. The trace values themselves carry more than the test: the sequence $n\mapsto\mathrm{tr}\,\gamma^n\bmod p^e$ is not periodic with period $N_{\lceil e/2\rceil}$ (for $C$ at $109^2$, $\mathrm{tr}\,C=3$ but $\mathrm{tr}\,C^{55}\equiv7088$), and the polarization in (f), which is built from traces, separates deeper levels. For $s\ge k$, the $p-1$ returns $\gamma^{N_su}$ ($1\le u\le p-1$) are distinct modulo $p^{s+1}$, but they have exactly $(p-1)/2$ distinct traces modulo $p^{2s+1}$, because $u$ and $-u$ give the same trace.
(e) *Chebyshev maps move depth by layers.* If $s_n\ge1$ and $m\ge1$, then $v_p(D_m(\mathrm{tr}\,\gamma^n)-2)=2(s_n+v_p(m))+\eta$. So $D_m$ with $p\nmid m$, and in particular every iterate $D_2^{\,r}=D_{2^r}$, leaves the depth unchanged, while $D_p$ moves it by one layer, which is two trace digits.
(f) *The signed read is the polarization.* Let $\gamma^h=I+p^kA$ and $n=hp^vu$ with $p\nmid u$, so that $s_n=k+v$. Then
$$
B(n):=\mathrm{tr}\,\gamma^{n+h}-\mathrm{tr}\,\gamma^n-\mathrm{tr}\,\gamma^h+2=\mathrm{tr}\big((\gamma^n-I)(\gamma^h-I)\big)\equiv p^{s_n+k}\,u\,\mathrm{tr}(A^2)\pmod{p^{s_n+k+1}},
$$
and $B(-n)\equiv-B(n)\pmod{p^{s_n+k+1}}$. If $p\nmid\Delta$, then $\mathrm{tr}(A^2)\equiv-2\det A\pmod p$ is a unit. The unsigned trace defect then sits at depth $2s_n$, while $B$ sits at depth $s_n+k$ and carries $u$ with its sign.

*Proof.* (a) $1=\det(I+p^mX)=1+p^m\mathrm{tr}X+p^{2m}\det X$ gives $p^m\mathrm{tr}X=-p^{2m}\det X$. Then $\mathrm{tr}\,M-2\varepsilon=\varepsilon p^m\mathrm{tr}X$. Modulo $p$, $X$ is traceless, and a traceless $2\times2$ matrix with $\det\equiv0$ is nilpotent, and conversely.
(b) $g_x-J^{-1}=\begin{pmatrix}x&0\\0&0\end{pmatrix}$. Cayley–Hamilton gives $g_x^2=xg_x-I$, so $g_x^4-I=x\,(x^2g_x-2g_x-xI)$, and the bracket is $\equiv-2J^{-1}$, a unit matrix, modulo $p$. Hence $h=4$ (the order of $J^{-1}$) and $k=v_p(g_x^4-I)=e$. The clock has infinite order because $|x|\ge3$ (Theorem 6.8(a)). The fold identity is (a) with $M=g_x^2=-(I+p^e(-ug_x))$. Finally, $D_2(x)\equiv D_2(0)\pmod{p^K}$ iff $x^2\equiv0$, iff $v_p(x)\ge\lceil K/2\rceil$, which gives $p^{K-\lceil K/2\rceil}$ residues modulo $p^K$.
(c) $Y^2=\Delta I$ gives $v_p(\Delta)\ge2\sigma$, with equality iff $(Y/p^\sigma)^2\not\equiv0\pmod p$. By Lemma 6.10(c), $2(\gamma^n-I)=(D_n-2)I+\mathcal U_nY$. The matrix $\bar Y=Y/p^\sigma\bmod p$ is traceless and nonzero, so it is not a scalar ($p$ odd), and therefore $v_p(aI+bY)=\min(v_p(a),v_p(b)+\sigma)$. Hence $s_n=\min(v_p(D_n-2),\tau)$ with $\tau=v_p(\mathcal U_n)+\sigma$. If $s_n\ge1$, then $D_n\equiv2$, so $D_n+2$ is a unit, and Lemma 6.10(d) gives $v_p(D_n-2)=v_p(\Delta)+2v_p(\mathcal U_n)=2\tau+\eta\ge\tau$. So $s_n=\tau$ and $v_p(D_n-2)=2s_n+\eta$. If $p\nmid\Delta$, then $\bar Y^2=\Delta\ne0$ and $\sigma=\eta=0$. The leading digit is (a). Modulo $p$, $X_n$ commutes with the regular semisimple $\gamma$, so $X_n\equiv\beta\bar Y$ with $\beta\in\mathbb F_p^\times$, and $-\det X_n\equiv-\beta^2\det\bar Y=\beta^2\Delta$. For null clocks with $\gamma\bmod p\ne\pm I$, $\bar Y$ is nonzero and nilpotent, so $\sigma=0$ and $\eta\ge1$.
(d) If $p\nmid\Delta$ and $\mathrm{tr}\,\gamma^n\equiv2\pmod p$, the semisimple $\gamma^n\bmod p$ has both eigenvalues $1$, so $s_n\ge1$. By (c), $\mathrm{tr}\,\gamma^n\equiv2\pmod{p^e}$ iff $2s_n\ge e$, iff $s_n\ge\lceil e/2\rceil$, iff $N_{\lceil e/2\rceil}\mid n$ (Theorem 6.3). For the returns, Lemma 6.1 gives $\gamma^{N_su}\equiv I+p^su\,X\pmod{p^{s+1}}$ for a fixed $X\not\equiv0$, so the $p-1$ returns are distinct modulo $p^{s+1}$. By (c), $(\mathrm{tr}\,\gamma^{N_su}-2)/p^{2s}\equiv-u^2\det X$, which depends on $u$ only through $u^2$.
(e) $D_m(\mathrm{tr}\,\gamma^n)=\mathrm{tr}\,\gamma^{nm}$ by Lemma 6.10(b), and $s_{nm}=s_n+v_p(m)$ by Lemma 6.1(a)–(b) applied to $\gamma^n=I+p^{s_n}X$. Then apply (c).
(f) For any $P$, $Q$, $\mathrm{tr}((P-I)(Q-I))=\mathrm{tr}PQ-\mathrm{tr}P-\mathrm{tr}Q+2$. By the proof of Theorem 6.4(iii), $\gamma^{\pm n}-I\equiv\pm p^{s_n}uA\pmod{p^{s_n+1}}$, and $\gamma^h-I=p^kA$. The trace of $A$ is $\equiv0\pmod p$ (§1.4), so $\mathrm{tr}(A^2)\equiv-2\det A$. For $p\nmid\Delta$, $A$ is not nilpotent modulo $p$ (it is $X_h$ in (c)), so $\det A$ is a unit. $\square$

Part (f) has the shape of the source's Proposition 4, an even function read through a displaced difference: $F(R)=\mathrm{tr}\,\gamma^{hR}$ is even in $R\in\mathbb Z_p$. The trace is the quadratic form $-\det$ on the layer, read at valuation $2s_n$, and the displaced read is its polarization against the first-return layer $A$, read at valuation $s_n+k$. For $C$ at 109 ($k=1$) these are valuations $2s$ and $s+1$, that is, digits $2s+1$ and $s+2$ counting from 1. At $s=3$ they are the seventh and fifth digits, which are the numbers the source quotes for its case $e=3$, $s=1$, when the source's $e$ is identified with $s_n$ and its $s$ with $k$ (a displacement by $p^k$). With a displacement by 1 the identification does not match the source's hypotheses, since the source needs $s\ge1$.

What the fold says about the tower is the following. The trace map $\mathrm{SL}_2\to\mathbb A^1$ is the quotient by conjugation. On the layer $\Gamma(p^m)/\Gamma(p^{m+1})\cong\mathfrak{sl}_2(\mathbb F_p)$ of Theorem 6.9(i), the trace restricts to the quadratic form $\det$, shifted to digit $2m$. Three things are lost.
- Depth is doubled, so at precision $p^e$ the return test by trace detects only returns to level $\lceil e/2\rceil$ (d).
- The sign is lost. The trace is a class function, and the reversor $\rho$ of Theorem 6.7(d) conjugates $\gamma^n$ to $\gamma^{-n}$, acting on each layer as $-1$ (d), (f).
- Nilpotent layers are read late or never ($\eta\ge1$ for null clocks with $\gamma\bmod p\ne\pm I$, $\eta=\infty$ for unipotent ones; null clocks with $\gamma\equiv\pm I\pmod p$ can have $\eta=0$).

The Chebyshev semigroup $\{D_n\}$ acts on trace values as multiplication acts on exponents, and it moves depth only through $v_p(n)$. The archimedean dynamics of $D_2$ (Lyapunov exponent $\ln2$ on $[-2,2]$) has no $p$-adic counterpart near $\pm2$. There, $D_2(\pm2+y)-2=\pm4y+y^2$ has the valuation of $y$, so doubling never creates or destroys a hidden digit.

**Proposition 6.12 (the quantum trace is not folded in depth).** *(Proved here; the identity $|\mathrm{tr}\,U_G|^2=\#\mathrm{Fix}(G)$ is the standard computation for the character of the Weil representation; verified by computation.)* For $G\in\mathrm{SL}_2(\mathbb Z/p^e)$, $|\mathrm{tr}\,U_G|^2=\#\{w\in(\mathbb Z/p^e)^2:Gw=w\}$. If $G=I+p^sX$ with $s<e$ and $X\not\equiv0\pmod p$, then
$$
|\mathrm{tr}\,U_G|^2=p^{\min(e+s,\;2s+v_p(\det X))}=p^{\min(e+s,\;v_p(\mathrm{tr}\,G-2))},
$$
and $|\mathrm{tr}\,U_G|^2=p^{2e}$ if $s\ge e$. In the second form $G$ is lifted to $\mathrm{SL}_2(\mathbb Z_p)$; the value does not depend on the lift, because both forms equal $p^{2s+\min(e-s,\,v_p(\det X))}$ and $\det X$ is determined modulo $p^{e-s}$. For a split or non-split clock this is $p^{2s}$ for $0\le s\le e$. So the quantum trace on $\mathbb C^{p^e}$ separates all $e+1$ depths, whereas the classical trace modulo $p^e$ is $2$ for every $s\ge\lceil e/2\rceil$. Both are class functions, so neither one sees the sign of a return.

*Proof.* $\mathrm{Ad}_{U_G}:Z\mapsto U_GZU_G^\dagger$ permutes the Hilbert–Schmidt orthogonal basis $\{D(w)\}$ exactly, by covariance, with $D(w)\mapsto D(Gw)$. Its trace is the number of fixed labels. As a superoperator, $\mathrm{Ad}_{U}=U\otimes\bar U$, so its trace is $|\mathrm{tr}\,U|^2$. Next, $Gw=w$ iff $Xw\equiv0\pmod{p^{e-s}}$. $X$ is primitive with Smith form $\mathrm{diag}(1,p^{d})$, $d=v_p(\det X)$, so the solutions number $p^{2s}\cdot p^{\min(d,e-s)}$. The second form uses (a) of Theorem 6.11. $\square$

So the quantum reading at dimension $p^e$ reads the trace defect to $e+s\ge2s$ digits, while the classical trace at precision $p^e$ reads it to $e$ digits.

*(Verified by computation.)* Lemma 6.10: the matrix identity, the trace identity and (d) hold for 8 matrices (including $C$, $\begin{pmatrix}5&2\\2&1\end{pmatrix}$, unipotent and null-type ones) and $|n|\le25$, and $D_m\circ D_n=D_{mn}$ holds for $m,n\le6$ at 41 integer points, with 0 failures. Theorem 6.11(a): 2160 elements $\varepsilon(I+p^mX)$, random conjugates of congruence words at $p\in\{3,5,109\}$ and $m\le3$, satisfy the identity exactly. The valuation is exactly $2m$ in all 1354 non-nilpotent cases and greater than $2m$ in all 806 nilpotent cases. The control "valuation $m$" matched 0 cases. (b): for $p\in\{101,107,109,113,269\}$, $e\le3$ and five values of $u$, all listed identities hold, including $h=4$, $k=e$ and $v_p(D_2^{\,r}(x)-D_2^{\,r}(0))=2e$ for $r=1,\dots,12$, with 0 failures. The fiber of $D_2(0)$ has $1,109,109$ points at output depths $1,2,3$ for $p=109$, and $1,3,3,9,9,27,27,81$ at depths $1,\dots,8$ for $p=3$. (c): the depth law holds for 630 (clock, $n$) pairs with 0 failures. The 15 clocks include $C$ at $p=5,7,13,29,109$ ($\eta=1$ at $p=5$, where $5\mid\Delta$), the maximal split and non-split companions at 109, $\begin{pmatrix}5&2\\2&1\end{pmatrix}$ at 13 ($k=2$), the null clocks $\begin{pmatrix}1&1\\p&1+p\end{pmatrix}$ at $3,7,109$ ($\eta=1$), the unipotent $\pm\begin{pmatrix}1&1\\0&1\end{pmatrix}$ ($\eta=\infty$), and the scalar-type $\begin{pmatrix}1+p^4&p^2\\p^2&1\end{pmatrix}$ at $3,5$ ($\sigma=2$, $\eta=0$). Controls: "valuation $s_n$" matched 0 of 378 cases with $\eta=0$, and "valuation $2s_n$" matched 0 of 168 cases with $0<\eta<\infty$. At 109 the leading trace digit of $C^{54}$ is 82 $=-\det A$ with Legendre symbol $+1=\left(\frac5{109}\right)$. The split $\begin{pmatrix}4&-1\\1&0\end{pmatrix}$ gives 22 with symbol $+1$, and the non-split $\begin{pmatrix}6&-1\\1&0\end{pmatrix}$ gives 91 with symbol $-1$. For each of the three, the $108$ returns $n=hu$ give exactly 54 distinct leading digits. (d): on $[1,2N_{\lceil e/2\rceil}+7]$ the set of $n$ with $\mathrm{tr}\,\gamma^n\equiv2\pmod{109^e}$ is exactly the multiples of $N_{\lceil e/2\rceil}$. For $C$ the period is $54,54,5886,5886,641574,641574$ for $e=1,\dots,6$. For the split clock it is $108,108,11772,11772$, and for the non-split clock $110,110,11990,11990$, for $e=1,\dots,4$. Control: for the null clock $\begin{pmatrix}1&1\\109&110\end{pmatrix}$ ($h=109$), $\mathrm{tr}\,\gamma^n\equiv2\pmod{109}$ for 500 of 500 values of $n$. The 108 returns $C^{54\cdot109^{s-1}u}$ give 54 distinct traces modulo $109^{2s+1}$ for $s=1,2$. (e): $v_{109}(D_2^{\,r}(\mathrm{tr}\,C^{54})-2)=2$ for $r=0,\dots,12$. $v_{109}(D_{109}(\mathrm{tr}\,C^{54})-2)=4$, which equals $v_{109}(\mathrm{tr}\,C^{5886}-2)$. For $D_3,D_5,D_7,D_{218},D_{109^2}$ the valuations are $2,2,2,4,6$. (f): with $A=\begin{pmatrix}13&26\\26&-13\end{pmatrix}$, $\mathrm{tr}A^2\equiv55$, for $n=54\cdot109^vu$ with $v\le2$ and $u\in\{1,2,5\}$, $v_{109}(B(n))=s+1$, its digit is $55u$, and $B(-n)\equiv-B(n)$, with 0 failures. The trace defect is at digit $3,5,7$ and the signed read at digit $3,4,5$ for $s=1,2,3$. Proposition 6.12: for 126 cases (6 clocks, 7 exponents, $(p,e)=(3,4),(5,3),(7,3)$), the dense $U_G$, an independent $O(N)$ trace formula and a direct count of fixed labels agree with the prediction, with 0 failures and largest float error $8.7\times10^{-11}$. At 109, with the $O(N)$ trace, $|\mathrm{tr}\,U_{C^n}|^2$ is $11881=109^2$ at $n=54,108$, $1.4115816\times10^8=109^4$ at $n=5886,11772$, and $1.6771001\times10^{12}=109^6$ at $n=641574$ for $e=3$, all equal to the prediction. At $e=2$, $n=54$ and $108$ have $\mathrm{tr}\,C^n\equiv2\pmod{109^2}$, the same as the identity, but $|\mathrm{tr}\,U|^2=109^2\ne109^4$, so the quantum trace separates what the classical trace does not.

### 6.10 Hidden qubits and digit entanglement

The second-level post ([archive reference 5](#research-archive-5)) reports three facts at $N=109^2$ for the diagonal torus $P_a|x\rangle=|ax\rangle$. First, 108 qubits live in the hidden layer, with read-out probabilities $1$ (first-level clock), $1/2$ (hidden clock) and $1/2$ (full clock). Second, the Fourier transform maps each qubit plane to itself with leakage $3\times10^{-12}$. Third, a clock eigenstate has digit entanglement $\log_2108$ when its charge is nonzero and $0$ when its charge is zero, from which the post concludes that "the hidden charge is entanglement between the two base-109 digits". The first two facts are a theorem about every split and non-split clock, built from Theorem 6.3 and the reversor of Theorem 6.7(d), except that 108 is the count for a maximal clock: a split clock of smaller period has more hidden qubits, 216 for the golden map. The third is exact for the diagonal torus, but it is not a property of the clock.

**Lemma 6.13 (hidden layers commute with coarse Weyl operators).** *(Proved here; verified by computation.)* Let $1\le m\le e$ and $G\in\mathrm{SL}_2(\mathbb Z)$. Then $U_G$ commutes with every $D(p^{e-m}w)$, $w\in(\mathbb Z/p^e)^2$, iff $G\equiv I\pmod{p^m}$.

*Proof.* $U_GD(p^{e-m}w)U_G^\dagger=D(p^{e-m}Gw)$, which equals $D(p^{e-m}w)$ iff $p^{e-m}(G-I)w\equiv0\pmod{p^e}$. Distinct labels give distinct operators, even up to phase. This holds for all $w$ iff $G\equiv I\pmod{p^m}$. $\square$

The operators $D(p^{e-m}w)$ depend on $w$ only modulo $p^m$. Their phases depend on the lowest $m$ digits of the position, and their shifts move the highest $m$ digits. At $e=2$, $m=1$ they are the first-digit observer of the post.

Let $\gamma$ be a clock with $p\nmid\Delta$ (split or non-split, so $\gcd(h,p)=1$), and let $e>k$. Since $\gamma^{N_e}\equiv I\pmod{p^e}$, $U_\gamma^{N_e}$ is a scalar. Rephase so that $U=U_\gamma$ has $U^{N_e}=I$. Put $U_{\mathrm{vis}}=U^{p^{e-k}}$, of order $h$, and $U_{\mathrm{hid}}=U^{h}$, of order $p^{e-k}$. $U_{\mathrm{hid}}$ realizes $\gamma^h\in K_k$. An eigenvalue $\mu$ of $U$ is determined by its *first-level value* $\mu^{p^{e-k}}$ and its *hidden charge* $\mu^h$, by the Chinese remainder theorem. For a unitary $V$ of finite order $|V|$ write $P_V(+X)=|V|^{-1}\sum_{t}|\langle+|V^t|+\rangle|^2$. This is the probability of finding $|+\rangle$ again after $V$ acts for a uniformly random time, and it is the twirl read-out of the post.

**Theorem 6.14 (hidden qubits).** *(Proved here; verified by computation.)* With $\gamma$, $e>k$ and $U$ as above:
(a) *Reversors exist modulo $p^e$.* There is $\rho\in\mathrm{SL}_2(\mathbb Z)$ with $\rho\gamma\rho^{-1}\equiv\gamma^{-1}$ and $\rho^2\equiv-I\pmod{p^e}$. For a null clock with $\gamma\bmod p\ne\pm I$, such a $\rho$ exists iff $p\equiv1\pmod4$.
(b) $U_\rho UU_\rho^{-1}=c\,U^{-1}$ with $c^{N_e}=1$, so $U_\rho$ maps the eigenspace $E_\mu$ onto $E_{c/\mu}$. It inverts the hidden charge up to the fixed phase $c^h$, which is the quantum form of Theorem 6.7(d).
(c) Let $a\in E_\mu$ be a unit vector and $b=U_\rho a$. Suppose $\mu$ and $c/\mu$ have the same first-level value and different hidden charges, and put $|\pm\rangle=(a\pm b)/\sqrt2$. Then:
 (i) $P_{U_{\mathrm{vis}}}(+X)=1$: the first-level clock keeps the $X$ coordinate;
 (ii) $P_{U_{\mathrm{hid}}}(+X)=P_U(+X)=\tfrac12$: the hidden clock erases it;
 (iii) $\langle+|Z|+\rangle=\langle-|Z|-\rangle$ for every $Z$ in the span of the $D(p^{e-k}w)$: the $X$ coordinate is invisible at precision $p^k$;
 (iv) if $h$ is even, $U_\rho b\in\mathbb C\,a$, so $U_\rho$ acts on $\mathrm{span}\{a,b\}$ as a bit flip up to phases.
(d) *Count for split clocks.* If $\gamma$ is split, every $N_e$-th root of unity is an eigenvalue of $U$. The unordered pairs $\{\mu,c/\mu\}$ satisfying (c) number $p^{e-k}-1$ if $h$ is even and $(p^{e-k}-1)/2$ if $h$ is odd. For the diagonal torus generated by a primitive root $g$ modulo $p^2$ (any lift of $\mathrm{diag}(g,g^{-1})$ to $\mathrm{SL}_2(\mathbb Z)$; $h=p-1$, $k=1$) at $e=2$, the pairs are the $p-1$ planes $\{\chi,\bar\chi\}$ of characters with $r\bmod(p-1)\in\{0,\tfrac{p-1}2\}$ and nonzero charge $r\bmod p$. These are the 108 hidden qubits at $p=109$. At $e=k+1$, each eigenvalue with nontrivial hidden charge has multiplicity $(p-1)p^{k-1}/h$, so each pair carries that many orthogonal qubit planes: one for the diagonal torus, and two for the golden $C$ at $109^2$, which therefore has 216 hidden qubit planes.

*Proof.* (a) Since $\gamma\bmod p$ is not scalar, $\gamma$ is conjugate over $\mathrm{GL}_2(\mathbb Z_p)$ to its companion matrix $\begin{pmatrix}t&-1\\1&0\end{pmatrix}$. The reversors of the companion matrix include $\rho_0=\begin{pmatrix}a&b\\ta+b&-a\end{pmatrix}$, with $\det\rho_0=-(a^2+tab+b^2)$ and $\mathrm{tr}\rho_0=0$, hence $\rho_0^2=-\det(\rho_0)I$. The binary form $a^2+tab+b^2$ has discriminant $\Delta$. When $p\nmid\Delta$ it is nondegenerate modulo $p$ and represents $-1$, and the solution lifts to $\mathbb Z/p^e$ by Hensel's lemma, because the gradient $(2a+tb,ta+2b)$ vanishes modulo $p$ only at $0$. When $p\mid\Delta$ the form is $(a+tb/2)^2$ modulo $p$, which represents $-1$ iff $p\equiv1\pmod4$, and the lift is the same. The family $\rho_0$ contains every reversor of the companion matrix $\gamma_t$. With $S=\begin{pmatrix}0&1\\1&0\end{pmatrix}$, which reverses $\gamma_t$, every solution of $X\gamma_t=\gamma_t^{-1}X$ is $S$ times an element of the centralizer $\{xI+y\gamma_t\}$, and $S(bI+a\gamma_t)=\rho_0$. So the condition $p\equiv1\pmod4$ is also necessary in the null case. Conjugating back preserves the determinant and the trace, and $\mathrm{SL}_2(\mathbb Z)\to\mathrm{SL}_2(\mathbb Z/p^e)$ is onto.
(b) $U_\rho UU_\rho^{-1}$ realizes $\gamma^{-1}$, so it equals $cU^{-1}$ for a phase $c$ (Theorem 6.4(i)). Raising to the $N_e$-th power gives $I=c^{N_e}I$.
(c) (i) $U_{\mathrm{vis}}$ has the same eigenvalue on $a$ and $b$, so $|\pm\rangle$ are its eigenvectors. (ii) If $U_{\mathrm{hid}}$ has eigenvalues $\eta_a\ne\eta_b$, both $p^{e-k}$-th roots of unity, then $|\langle+|U_{\mathrm{hid}}^t|+\rangle|^2=\tfrac12+\tfrac12\mathrm{Re}(\eta_a/\eta_b)^t$, which averages to $\tfrac12$ over a period. The same argument applies to $U$. (iii) By Lemma 6.13 with $m=k$, $D=D(p^{e-k}w)$ commutes with $U_{\mathrm{hid}}$, so $\langle a|D|b\rangle=(\eta_b/\eta_a)\langle a|D|b\rangle=0$, and likewise $\langle b|D|a\rangle=0$. The cross terms in $\langle\pm|D|\pm\rangle$ therefore vanish. (iv) $\rho^2\equiv-I$, so $U_\rho^2$ is a phase times $\Pi$, and $\Pi$ is a phase times $U^{N_e/2}$ by Theorem 6.7(e). So $U_\rho^2$ is a scalar on $E_\mu$, and $U_\rho b=U_\rho^2a\in\mathbb Ca$.
(d) A split $\gamma$ is conjugate in $\mathrm{SL}_2(\mathbb Z/p^e)$ to $\mathrm{diag}(\lambda,\lambda^{-1})$ by some $g$, and $\lambda$ has order $N_e$ modulo $p^e$. $P_\lambda$ realizes this diagonal matrix exactly: $P_aD(q,m)P_a^{-1}=D(aq,a^{-1}m)$. The Fourier transform $\mathcal F$ realizes $J$, and $\mathcal FP_a\mathcal F^{-1}=P_{a^{-1}}$. So $U'=U_gP_\lambda U_g^{-1}$ realizes $\gamma$ with $U'^{N_e}=I$, and $U_{gJg^{-1}}=U_g\mathcal FU_g^{-1}$ reverses it with $c=1$. Every other reversor differs from this one by an element of the centralizer of $\gamma$, whose realization commutes exactly with $U'$. Rephasing $U$ by $\xi$ multiplies $c$ by $\xi^2$ and leaves the pairs unchanged. On the character $|\chi\rangle$, $P_\lambda$ has eigenvalue $\chi(\lambda)^{-1}$. Restriction of characters of $(\mathbb Z/p^e)^\times$ to $\langle\lambda\rangle$ is onto, so every $N_e$-th root of unity occurs. With $c=1$, the first-level value $\nu$ is fixed by inversion iff $\nu^2=1$, which gives $\nu=\pm1$ if $h$ is even and $\nu=1$ if $h$ is odd. The hidden charge is fixed only at $1$, because $p^{e-k}$ is odd. Each fixed first-level value carries $p^{e-k}-1$ nontrivial charges, which form $(p^{e-k}-1)/2$ inverse pairs. For the torus, $\chi_r(g^{p})$ depends on $r\bmod(p-1)$, which must be $0$ or $(p-1)/2$, and the charge is $r\bmod p$. The characters with nonzero charge are primitive, so $\mathcal F|\chi\rangle$ is a Gauss sum times $|\bar\chi\rangle$. For the multiplicity at $e=k+1$: in the model $U'$, $P_\lambda$ permutes the position basis by $x\mapsto\lambda x$, and each orbit of length $L$ carries every $L$-th root of unity once. An eigenvalue with nontrivial hidden charge has order divisible by $p=p^{e-k}$, so it comes only from orbits of units, which have length $N_e$; orbits of non-units have length dividing $N_{e-1}=h$. There are $\varphi(p^e)/N_e=(p-1)p^{k-1}/h$ orbits of units. $\square$

The qubits are hidden at precision $p^k$ in the sense of (iii). At $e=k+1$ they are qubits of the digit $k+1$, the second digit when $k=1$. By (d), at $e=k+1$ the number of eigenvalue pairs is the number of first-level values fixed by the reversor (two when $h$ is even) times $(p-1)/2$, and each pair carries $(p-1)p^{k-1}/h$ orthogonal qubit planes. The count does not depend on the chosen reversor. For non-split clocks the properties (i)–(iv) hold on every plane, but some eigenvalues can be absent, so the count in (d) is an upper bound. In the checks below it is attained for every split clock and for the non-split clock at $7^2$ (6 pairs), but not for the non-split clock at $5^3$ (20 of 24 pairs).

**Proposition 6.15 (the entanglement tent of a character).** *(Proved here; verified by computation.)* Let $\chi$ be a Dirichlet character modulo $p^e$ of conductor $p^f$, and $|\chi\rangle=\varphi(p^e)^{-1/2}\sum_x\chi(x)|x\rangle$. Write $x=x_0+p^my$ with $x_0\in\mathbb Z/p^m$ (the low $m$ digits) and $y\in\mathbb Z/p^{e-m}$. Across the cut $\mathbb C^{p^e}=\mathbb C^{p^m}\otimes\mathbb C^{p^{e-m}}$ the Schmidt spectrum of $|\chi\rangle$ is flat, and
$$
S_m=\log_2\varphi\big(p^{\min(m,f-m)}\big)\ (1\le m<f),\qquad S_m=0\ (m\ge f).
$$

*Proof.* Rows are indexed by units $x_0$ modulo $p^m$, and $\psi(x_0,y)=\chi(x_0)\chi(1+p^mx_0^{-1}y)$. If $m\ge f$, the second factor is $1$ and the state is a product. If $f\le2m$ and $m<f$, then $(1+p^ma)(1+p^mb)\equiv1+p^m(a+b)\pmod{p^{2m}}$. So $t\mapsto\chi(1+p^mt)$ is a primitive additive character of $\mathbb Z/p^{f-m}$, and row $x_0$ is a multiple of the additive character with frequency $x_0^{-1}\bmod p^{f-m}$. Rows in different classes modulo $p^{f-m}$ are orthogonal, and rows in the same class are proportional. That gives $\varphi(p^{f-m})$ equal classes and a flat spectrum. If $2m<f$, take rows $x_0\ne x_0'$ with $d=x_0'-x_0$, $j=v_p(d)<m$. Their inner product is $\sum_{x\equiv x_0}\bar\chi(1+d/x)$. As $x$ runs over $x_0+p^m\mathbb Z$, $d/x$ covers $d/x_0+p^{m+j}\mathbb Z$, each value $p^j$ times. If $1+d/x_0$ is a unit, the sum is a sum of $\bar\chi$ over a coset of $1+p^{m+j}\mathbb Z_p$. It vanishes because $m+j<2m<f$, so $\chi$ is nontrivial there. If $1+d/x_0$ is not a unit, every term is $0$. So the $\varphi(p^m)$ rows are orthogonal and of equal norm. $\square$

The conductor is a layer quantity. $p^f$ is the least level at which the hidden part of the torus, $\{P_a:a\equiv1\pmod{p^f}\}$, acts trivially on $|\chi\rangle$. So for the diagonal torus, digit entanglement is a function of the layer depth of the eigenvector. At $e=2$, $m=1$: charge $\ne0$ means $f=2$ and $S=\log_2108$, and charge $0$ means $f\le1$ and $S=0$, which is the post's table. Proposition 6.16 shows that this link holds for the diagonal representative only.

**Proposition 6.16 (digit entanglement is not a clock invariant).** *((a) and (b) proved here; (c) and (d) verified by computation.)* At $N=p^2$, $m=1$:
(a) The chirp $Q=\mathrm{diag}(\omega^{z^2/2})$ realizes $\Lambda=\begin{pmatrix}1&0\\1&1\end{pmatrix}$, so $QP_aQ^{-1}$ realizes the conjugate clock $\Lambda\,\mathrm{diag}(a,a^{-1})\Lambda^{-1}$. Write $\chi(1+py)=\zeta^{j'y}$, where $j'$ is a unit multiple of the charge. The eigenvector $Q|\chi\rangle$ has Schmidt rank $p-1$ if $j'=0$, $(p-1)/2$ if $j'$ is a non-square, and $(p+1)/2$ if $j'$ is a nonzero square. The Schmidt weights are the fiber sizes of $x_0\mapsto x_0+j'x_0^{-1}$ on $\mathbb F_p^\times$.
(b) The hidden clock $P_{1+p}$ has a product eigenbasis $|x_0\rangle\otimes|f_\kappa\rangle$, where $f_\kappa$ is a Fourier mode of the high digit.
(c) The states $U^{\pm h}|x\rangle$ of Theorem 6.4, which have mutual fidelity $p^{-1}$ at $e=2$, can be product states.
(d) Conjugate clocks can give unique eigenvectors with different digit entanglement.
Consequently, digit entanglement is not determined by any conjugation-invariant datum of the clock. That rules out $h$, $k$, $N_m$, $\Delta$, the type, the fidelity law (6), the sign level, the trace data of §6.9 and the qubit structure of Theorem 6.14. Digit entanglement is a property of the clock's position relative to the digit factorization $\mathbb C^{p^2}=\mathbb C^p\otimes\mathbb C^p$, which the Clifford group does not preserve.

*Proof.* (a) $Q$ is $\widehat L$ of §1, which realizes $\Lambda$. $\psi(x_0+py)$ is a phase in $x_0$ times $\zeta^{y(x_0+j'x_0^{-1})}$, because $(x_0+py)^2/2\equiv x_0^2/2+px_0y\pmod{p^2}$. Rows with equal frequency are proportional, and rows with distinct frequencies are orthogonal. For $j'=0$ the map is injective. For $j'\ne0$ the fiber of $s$ has $1+\left(\frac{s^2-4j'}p\right)$ elements, and counting the $s$ with a nonempty fiber gives the ranks. (b) $(1+p)(x_0+py)=x_0+p(y+x_0)$, a shift of the high digit controlled by the low digit. (c) and (d) are the computed examples below; for (c), $U^h|x\rangle$ is supported on $x+p^k\mathbb Z$, which at $k=1$, $e=2$ fixes the low digit. They suffice because every datum listed is invariant under $\gamma\mapsto g\gamma g^{-1}$, and the qubit structure is carried along by $U_g$. $\square$

So the post's sentence "the hidden charge is entanglement between the two base-109 digits" is exact for the diagonal torus (Proposition 6.15), but false as a statement about the hidden layer. By (d), for the clock $\begin{pmatrix}4&-1\\1&0\end{pmatrix}$, which generates a conjugate of the same torus, the chosen charge-0 eigenvectors $U_g|\chi\rangle$ are maximally entangled and the charged ones are not. The charge-0 eigenspaces are at least two-dimensional, so other choices there give less entanglement; the charged eigenspaces are one-dimensional, which is what the argument uses. By (c), the hidden-layer fidelity $1/109$ is carried by a product state. The same holds for the $U^{\pm54}|x_0\rangle$ states of the sign post ([archive reference 8](#research-archive-8)), whose quadratic phases sit on one digit. The mirror-pairing claim of the tent post ([archive reference 9](#research-archive-9)) is not treated here.

*(Verified by computation.)* Lemma 6.13 at $(p,e)=(5,3)$: $U_{C^n}$ with $C^n\in K_m$ commutes with every $D(p^{e-m}w)$, $m=1,2$, to $6.9\times10^{-15}$. Control: for $C^n\in K_{m-1}\setminus K_m$ some commutator has norm at least $1.50$. Diagonal torus at $109^2$ (primitive root 6): the 108 planes with $r\bmod108\in\{0,54\}$ and nonzero charge are listed by the formula and each is checked. $\mathcal F$ maps $\chi$ into $\mathbb C\bar\chi$ and $\bar\chi$ into $\mathbb C\chi$ with leakage at most $7.8\times10^{-15}$ (the post reports $3\times10^{-12}$). The two states agree in first-level eigenvalue to $6.4\times10^{-15}$, and their hidden eigenvalues differ by at least $0.058$. On three planes ($r\bmod108=54,0,0$), $P(+X)$ is $1.000000000000$ for the first-level clock and $0.500000000000$ for both the hidden clock $P_{1+109}$ and the full clock. The first-digit distributions of $|\pm\rangle$ differ by at most $1.2\times10^{-17}$, and $\max_w|\langle D(109w)\rangle_+-\langle D(109w)\rangle_-|\le5.5\times10^{-17}$. Control: the total variation between the full position distributions of $|\pm\rangle$ is $0.6366$. At $109^3$ (structure only, no instruments): $108\cdot109=11772$ new planes at level 3 by count, with Fourier leakage $3.0\times10^{-14}$ measured on one of them. Reversors (a), counted as the number of $(a,b)$ with $\det\rho_0=1$: at $5,5^2,7,7^2,11,11^2,13,13^2,109$ the split counts are $4,20,6,42,10,110,12,156,108$ and the non-split counts are $6,30,8,56,12,132,14,182,110$. The null reversor exists at 5, 13, 109 and not at 7, 11. Also $JCJ^{-1}=C^{-1}$. Theorem 6.14 with dense $U_\gamma$ and $U_\rho$ for companion clocks, all with $k=1$:

| Clock | $p^e$ | $h$ | $N_e$ | Nonzero eigenspaces | Fixed first-level value | Of which charge 0 | Qubit eigenvectors | Max deviation | Control |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| split, $t=8$ | $7^2$ | 6 | 42 | 42 | 14 | 2 | 12 | $2.5\times10^{-14}$ | 0.290 |
| non-split, $t=3$ | $7^2$ | 8 | 56 | 49 | 13 | 1 | 12 | $1.2\times10^{-14}$ | 0.266 |
| split, $t=5$ | $5^3$ | 4 | 100 | 100 | 50 | 2 | 48 | $1.6\times10^{-13}$ | 0.115 |
| non-split, $t=6$ | $5^3$ | 6 | 150 | 125 | 41 | 1 | 40 | $1.2\times10^{-13}$ | 0.123 |
| split, $t=4$ | $13^2$ | 12 | 156 | 156 | 26 | 2 | 24 | $1.7\times10^{-13}$ | 0.131 |

"Max deviation" is the largest deviation of $(P_{\mathrm{vis}},P_{\mathrm{hid}})$ from $(1,\tfrac12)$, of $X$-invisibility under all $D(p^{e-k}w)$, and of $U_\rho$ from antidiagonal on the plane. "Control" is the smallest, over planes, of the largest $|\langle D(w)\rangle_+-\langle D(w)\rangle_-|$ over 12 random full-precision labels. It shows that the $X$ coordinate is visible at full precision. The split rows match (d): $12=2\cdot6$, $48=2\cdot24$, $24=2\cdot12$ eigenvectors, that is $p^{e-k}-1$ pairs. The non-split rows have unoccupied eigenvalues (49 of 56 and 125 of 150 occupied). Their pair counts are 6 of a possible 6 at $7^2$ and 20 of 24 at $5^3$. Multiplicity in (d), added after an audit found that the first version counted eigenvalue pairs as qubits: with the dense covariant unitary at $13^2$ ($t=14$, $h=6$), $7^2$ ($t=6$, $h=3$) and $7^2$ ($t=8$, $h=6$), every eigenvalue with nontrivial charge has multiplicity 2, 2 and 1, as predicted, and the full multiplicity histograms $\{2,4,5\}$, $\{2,4,5\}$ and $\{1,2,3\}$ match the orbit count (the higher values come from non-unit orbits and the zero vector). The check is invariant under rephasing $U$ by an $N_e$-th root of unity. Golden $C$ at $109^2$, with eigenvectors $U_g|\chi\rangle$ for $g^{-1}Cg=\mathrm{diag}(\lambda,\lambda^{-1})$ (eigen-residuals at most $1.2\times10^{-15}$): for planes from torus labels $(r\bmod108,\ \text{charge})=(0,5),(54,7),(27,3)$, $P(+X)$ is $1.000000000000$ after $U^{109}$ and $0.500000000000$ after $U^{54}$. After the first level of the full torus it is $1,1,0.5$. The plane with label 27 is a qubit for $C$, whose first level has order 54, but not for the torus, whose first level has order 108. Proposition 6.15: the tent formula and flat spectrum hold for every character and every cut at $(p,e)=(3,5),(5,4),(7,3)$, 2736 cases with 0 failures. At $109^2$, over 368 characters, only two values occur: $0$ (3 characters, all charge 0) and $6.754888=\log_2108$ (365, all charge $\ne0$). At $109^3$ the cut entropies $(S_1,S_2)$ are $(6.7549,6.7549)$ for $f=3$, $(6.7549,0)$ for $f=2$, and $(0,0)$ for $f\le1$. Proposition 6.16 at $109^2$: (a) over 218 characters, $Q|\chi\rangle$ has (entropy, rank) $(6.7549,108)$ for $j'=0$, $(5.7549,54)$ for non-square $j'$, and $(5.7734,55)$ for square $j'$, with 0 fiber-count failures. (b) eigen-residual and entropy at most $3.5\times10^{-14}$. (c) $U^{54}|1\rangle$ has digit entropy $0$ (Schmidt rank 1), and its fidelity with $U^{-54}|1\rangle$ is $0.009174311927=1/109$. (d) for $\begin{pmatrix}4&-1\\1&0\end{pmatrix}$, eigenvectors $U_{g}|\chi\rangle$ (residual $1.1\times10^{-15}$): charge 0 gives $(6.755,108)$ and charge $\ne0$ gives $(5.312,54)$ or $(5.333,54)$. For the diagonal torus these are $(0,1)$ and $(6.755,108)$.

### 6.11 The condition-number ladder

The [quantum-information note](quantum-information-and-geometry.md#exact-noise-gains-for-cyclic-weyl-tomography) proves that tomography with the $N+N/p$ primitive cyclic Weyl bases at $N=p^e$ (stated there for $p=109$) has best condition number $p^{(e-1)/2}$. The post on zero ([archive reference 10](#research-archive-10)) quotes this as a ladder of the tower. This section places the result relative to Theorem 6.9. The ladder is produced by the layers of the full group acting on directions, one factor $p$ per layer, and the clock plays no part in it.

For primitive $u\in(\mathbb Z/p^e)^2$ ($u\not\equiv0\pmod p$), the line $\ell_u=\{tu\}$ carries the cyclic group $\{D(tu)\}$, of order $p^e$. The lines are the $p^e+p^{e-1}$ points of $\mathbb P^1(\mathbb Z/p^e)$. $D(u)$ has $p^e$ distinct eigenvalues, so it has an orthonormal eigenbasis $\mathcal B_\ell$. For weights $w_\ell>0$ the frame operator on operators is $\mathfrak F=\sum_\ell w_\ell\sum_{b\in\mathcal B_\ell}|P_b\rangle\!\rangle\langle\!\langle P_b|$, with $P_b=|b\rangle\langle b|$. The square roots of its eigenvalues are the singular values of the measurement map, and $\kappa$ is the ratio of the largest to the smallest of them on traceless operators.

**Theorem 6.17 (the frame ladder of the cyclic Weyl family).** *(Proved here; (a)–(d) restate the frame theorem of the quantum-information note in this notation; verified by computation.)*
(a) $\mathfrak F$ is diagonal in the Weyl basis, with eigenvalue $\sum_{\ell\ni w}w_\ell$ on $D(w)$.
(b) *Incidence.* A label $w\ne0$ of valuation $v=v_p(w)$ lies on exactly $p^v$ primitive lines. These lines form one orbit of the hidden part $\langle\nu^{p^{e-v}}\rangle\subset K_{e-v}$ of a null clock $\nu$, a transvection with $h=p$ and $k=1$. Equivalently, the $p^v$ lines are the fiber of reduction to $\mathbb P^1(\mathbb Z/p^{e-v})$. This fiber is filtered by the reductions to $\mathbb P^1(\mathbb Z/p^j)$, $e-v\le j\le e$, and at each step the layer $\Gamma(p^j)/\Gamma(p^{j+1})\cong\mathfrak{sl}_2(\mathbb F_p)$ acts transitively on a fiber of size $p$.
(c) *Uniform weights.* On traceless operators the spectrum of $\mathfrak F$ is $p^v$ with multiplicity $p^{2(e-v)}-p^{2(e-v-1)}$, for $0\le v\le e-1$. So $\kappa=p^{(e-1)/2}$.
(d) *Optimality.* For any positive weights, $\kappa\ge p^{(e-1)/2}$, with equality only for uniform weights.
(e) *The ladder is a full-group invariant.* With uniform weights, $\mathrm{Ad}_{U_G}$ commutes with $\mathfrak F$ for every $G\in\mathrm{SL}_2(\mathbb Z/p^e)$. The eigenspaces are the valuation shells, which are the $\mathrm{SL}_2$-orbits of nonzero labels. So $\kappa$ and the whole spectrum are the same for every clock.
(f) *What the clock does change.* The number of $\langle\gamma\rangle$-orbits on lines (the minimum number of starting directions for a sweep by $\gamma$) depends on the clock. For split $\gamma$ with $p\nmid\Delta$ it is
$$
2+\sum_{m=1}^{e}c_m+\sum_{m=1}^{e-1}c_m,\qquad c_m=\frac{\gcd(2,h)\,(p-1)\,p^{\min(m,k)-1}}{h},
$$
which is $2+(2e-1)\gcd(2,h)(p-1)/h$ when $k=1$. For non-split $\gamma$ it is $\gcd(2,h)(p+1)p^{\min(e,k)-1}/h$. The ladder has $e-1$ rungs, while the hidden return time has $\max(0,e-k)$ digits ($N_e/N_1=p^{\max(0,e-k)}$). For $e\ge2$ they coincide iff $k=1$; at $e=1$ both are $0$.

*Proof.* (a) $\sum_b|P_b\rangle\!\rangle\langle\!\langle P_b|$ is the Hilbert–Schmidt orthogonal projection onto the operators diagonal in $\mathcal B_\ell$, which is $\mathrm{span}\{D(tu)\}$. The $D(w)$ are orthogonal.
(b) Write $w=p^vu_0$ with $u_0$ primitive. A primitive line contains $w$ iff it reduces to $\ell_{u_0}$ modulo $p^{e-v}$. The fiber of $\mathbb P^1(\mathbb Z/p^e)\to\mathbb P^1(\mathbb Z/p^{e-v})$ has $p^v$ points. Choose $y$ with $\det(u_0,y)$ a unit and a functional $\phi$ with $\phi(u_0)=1$, $\phi(y)=0$. Then $\nu=I+y\phi$ is a transvection, $\nu^n=I+n\,y\phi$, and $\nu^{np^{e-v}}u_0=u_0+np^{e-v}y$. For $0\le n<p^v$ these give $p^v$ distinct lines, all through $w$. For the layer form: $I+p^jX$ sends $u\mapsto u+p^jXu$, and $Xu$ covers $\mathbb F_p^2/\mathbb F_pu$ as $X$ ranges over $\mathfrak{sl}_2(\mathbb F_p)$.
(c) Count labels of valuation $v$: $p^{2(e-v)}-p^{2(e-v-1)}$.
(d) A label of valuation $0$ lies on one line, so $\lambda_{\min}\le w_*=\min_\ell w_\ell$. Over each point of $\mathbb P^1(\mathbb F_p)$ lie $p^{e-1}$ lines, all through the labels of valuation $e-1$ above it. Those labels have eigenvalue at least $p^{e-1}w_*$, with equality iff every weight in the fiber equals $w_*$.
(e) $U_G$ maps $\mathcal B_{\ell}$ to $\mathcal B_{G\ell}$, because $U_GD(tu)U_G^\dagger=D(tGu)$. So $\mathrm{Ad}_{U_G}$ permutes the projections $|P_b\rangle\!\rangle$. $\mathrm{SL}_2(\mathbb Z/p^e)$ is transitive on primitive vectors and preserves valuation.
(f) Split: conjugate to $\mathrm{diag}(\lambda,\lambda^{-1})$ over $\mathbb Z_p$. In the chart $(1,y)$, $\gamma$ acts by $y\mapsto\lambda^{-2}y$. A slope of valuation $j$ is a unit modulo $p^{e-j}$, and $\lambda^2$ has order $N_{m}/\gcd(2,h)$ modulo $p^{m}$, so the orbits there number $\varphi(p^m)\gcd(2,h)/N_m=c_m$ with $m=e-j$. The chart $(x,1)$ with $p\mid x$ contributes $m=1,\dots,e-1$, and the two eigenlines are fixed. Non-split: if $\gamma^n$ fixes the line of a primitive $u$ modulo $p^e$, write $\gamma^n=aI+bY$ (Lemma 6.10(c)), so that $bYu\equiv(c-a)u$. If $b=p^jb'$ with $j<e$ and $b'$ a unit, then $p^j\mid c-a$, and $Y$ would have an eigenline modulo $p$. It has none, because $\Delta$ is a non-square. So $b\equiv0\pmod{p^e}$ and $\gamma^n\equiv aI$ with $a^2\equiv1$, that is $\gamma^n\equiv\pm I$. So $\langle\gamma\rangle/(\langle\gamma\rangle\cap\{\pm I\})$, of order $N_e/\gcd(2,h)$, acts freely, giving $(p+1)p^{e-1}\gcd(2,h)/N_e$ orbits. $\square$

Thus the condition-number ladder does not extend Theorem 6.9 for any clock. It comes from clause (i), the layers $\mathfrak{sl}_2(\mathbb F_p)$ of the full group, acting on directions rather than on returns, together with the frame computation. A label of valuation $v$ is seen by $p^v$ bases because $v$ layers each multiply the fiber by $p$, and those $p^v$ bases are one orbit of a hidden null clock. For $C$ at 109 the numbers agree with the return-time tower ($\kappa^2=109^{e-1}=N_e/N_1$), but only because $k=1$. The ladder also depends on the measurement family. The finite-field mutually unbiased bases on the same $\mathbb C^{p^e}$ (Wootters and Fields 1989), whose phase space $\mathbb F_{p^e}^2$ has no congruence filtration, give a tight frame with $\kappa=1$. *(Cited; not computed here.)* What the clock changes is the number of starting directions, which is $8e-2$ for $C$ at 109, as in the source.

*(Verified by computation.)* (b): every label at $(p,e)=(3,2),(3,3),(5,2),(5,3),(7,2),(7,3)$ (12, 36, 30, 150, 56 and 392 lines) lies on exactly $p^{v}$ lines. At $109^2$ and $109^3$, for 30 random labels covering every valuation, the lines through the label are exactly the orbit $\{\ell(u_0+np^{e-v}y)\}$ of the hidden null-clock part, of size $p^v$, with 0 failures. (c): with the measurement map built from numerically computed eigenbases of each $D(u)$, the traceless spectrum matches (c) to $5.2\times10^{-15}$, $6.6\times10^{-14}$, $3.6\times10^{-14}$ and $1.8\times10^{-13}$ at $(3,2),(3,3),(5,2),(7,2)$. Then $\kappa=1.732051,3.000000,2.236068,2.645751$, equal to $p^{(e-1)/2}$. Random weights in $[0.5,1.5]$ give $\kappa=2.680,4.237,3.364,3.835$. This is a spot check of (d), whose proof is analytic. (f): at 109 the orbit counts on primitive lines are $6,14,22$ for $C$, $4,8,12$ for the split $\begin{pmatrix}4&-1\\1&0\end{pmatrix}$ and $2,2,2$ for the non-split $\begin{pmatrix}6&-1\\1&0\end{pmatrix}$ at $e=1,2,3$, each equal to the formula. The rungs-versus-digits comparison at $e=4$: $C$ at 109 has $k=1$ and $N_4/N_1=1295029=\kappa^2$, while $\begin{pmatrix}5&2\\2&1\end{pmatrix}$ at 13 has $k=2$ and $N_4/N_1=169$ against $\kappa^2=2197$.

### 6.12 What is in the literature

A literature search (2026-11-30) found most of this section already published. Theorem 6.2 is Minkowski's theorem (Minkowski 1887; Serre 2007, Lemma 1), and paper 01 uses its $p=2$ case. Theorems 6.2(a) and 6.3 also follow from the structure of congruence subgroups of $\mathrm{GL}_n(\mathbb Z_p)$: the first congruence subgroup (the second when $p=2$) is uniform, hence torsion-free, and the $p$-th power map shifts its filtration by one level (Dixon, du Sautoy, Mann and Segal 1999, Theorems 4.5 and 5.2 and Lemma 4.10). For the golden matrix, Theorem 6.3 is Wall's lifting of Pisano periods, and for elements of $\mathrm{SL}_2(\mathbb Z)$ whose discriminant is prime to $p$ (the split and non-split types, not the null type) the same valuation formula is Chandra 2026, Lemma 4.3. Theorem 6.8 restates the conjugacy classes of $\mathrm{SL}_2(\mathbb F_p)$ (Dornhoff 1971, Theorem 38.1). Corollary 6.6 adds only the classical finiteness of $O(L)$ for definite $L$. In Theorem 6.7(e), the realization of $-I$ by parity is standard (Mezzadri 2002; Gross 2006, Theorem 6), parity commuting with the cat propagator is noted by Lakshminarayan and Balazs (1993), and the conservation of $W(0,0)$ is the case $a=0$ of Clifford covariance (Gross 2006, Theorem 7). The position law, Lemma 3.1, is the stabilizer-overlap formula (Gross 2006, Theorem 6 and Lemma 9; Kueng and Gross 2015, Lemma 2) and the modulus of the Hannay–Berry propagator. Theorem 4.5 is the optimality of the square-root measurement for geometrically uniform states (Ban et al. 1997; Eldar and Forney 2001, Theorem 4 in the arXiv version).

We did not find stated: the fidelity law of Theorems 3.2 and 6.4 (the value $p^{-(e-s)}$ with $s=\min(e,k+v_p(j'-j))$ for every infinite-order element of $\mathrm{SL}_2(\mathbb Z)$), the criterion in 6.4(ii), the start state in 6.4(iv), Corollary 6.5, the half-period identity $U_\gamma^{N_e/2}=c\,\Pi$, or the combined statement of Theorem 6.9. The closest work is Kelmer (2008) on matrix elements of the cat map modulo prime powers, and Koirala's (2026, Lemma 3.4) upper bound $\sqrt{\gcd(N,b_r)/N}$ on entries of propagator powers, which he attributes to Kim and Koirala (2023, Proposition 8). Each of these statements is a short consequence of the cited facts, so what this note supplies is their assembly and complete proofs, not new ingredients. The search did not read Hannay–Berry 1980, Keating 1991, Knabe 1990 or Dyson–Falk 1992 in full, and did not read the Weil-representation papers of Cliff–McNeilly–Szechtman or Gurevich–Hadani; "not found" means not found in what was read.

Theorem 6.4 and Corollary 6.5 are not in the sources this note cites, and a quick search during the audit did not find them stated. They say that the return-time fidelity law of the golden clock is a property of every infinite-order element of $\mathrm{SL}_2(\mathbb Z)$ at every odd prime, that it depends on the element only through $h$ and $k$ once the start state sees the hidden layer, and that for the golden map it survives at Wall–Sun–Sun primes with a shift. The closest work found is Kelmer's study of the quantized cat map modulo prime powers, which concerns matrix elements of eigenfunctions rather than return-time fidelities; the quantized cat map of Hannay and Berry and of Kurlberg and Rudnick; and Dyson and Falk on cat-map periods modulo prime powers, which overlaps Theorem 6.3. Theorem 6.4 is a short consequence of the position law (Lemma 3.1) and the lifting argument, so it may well be folklore. It is not claimed as new until a proper literature check is done.

For §6.9–§6.11 no literature search was made. Their classical ingredients are Lemma 6.10 (Chebyshev, Dickson and Lucas identities); the expansion of $\det(I+p^mX)$ behind Theorem 6.11(a); the trace as the conjugation quotient of $\mathrm{SL}_2$; $|\mathrm{tr}\,U_G|^2=\#\mathrm{Fix}(G)$, the standard computation of the modulus of the Weil character (stated for finite fields by Howe 1973 and Gérardin 1977); Gauss sums for $\mathcal F|\chi\rangle\propto|\bar\chi\rangle$; Hensel lifting for reversors; and Theorem 6.17(a)–(d), which is the frame theorem of the quantum-information note. These citations are from memory and were not checked, and Theorem 6.11(c)–(f), Theorem 6.14 and Propositions 6.15–6.16 are not claimed as new.

Not verified in §6.9–§6.11: the mirror-pairing of digits (post 045359); the $P(+X)$ instruments at $109^3$ (only plane counts, Fourier leakage and tent entropies were computed there); the qubit counts for non-split clocks, which were measured but not proved; and the tightness of the finite-field frame, which is cited.

## 7. Gaps and corrections in the source drafts

No statement checked here is false at $p=109$. The following steps were missing or need a hypothesis that the drafts do not state.

[gaussian-and-golden-observer-geometry109.md](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md):

- Lines 243–246, equation (1): the "binomial expansion" sketch is correct, but it needs the $p$-power lifting step (Lemma 2.1), which uses that $p$ is odd. The inverse case $m<0$ needs $\mathrm{tr}A\equiv0$, which follows from $\det C=1$. Full proof: Proposition 2.2.
- Line 249, "the order at depth $e$ is $54p^{e-1}$": correct. It needs $A\not\equiv0\pmod p$ (Corollary 2.4). The projective-order claim needs Lemma 1.2(d) as well as (c).
- Lines 253–268, Theorem 3: correct as stated. The step "(1) gives $v_p(b)=s_j$" (line 268) needs $A_{12}\not\equiv0\pmod p$, which is hypothesis (H2) (here $A_{12}=26$). For a general odd prime it is the extra hypothesis $v_p(F_{2h})=1$, which fails exactly at Wall–Sun–Sun primes. Full proof: Theorem 3.2.
- Line 276: "$(1+\sqrt{1-F})/2$" is Helstrom's bound (cited), and the percentages are correct (Corollary 3.4).
- Lines 294–300: correct. They use $e\ge2$ (stated at line 292) and $A_{12}\not\equiv0$ (needed to call the phase labels a nondegenerate quadratic). Full proof: Proposition 4.2 and Theorem 4.3.
- Lines 302–308, optimality of the Fourier receiver: correct. Two steps are implicit: compressing an arbitrary POVM to the orbit span, and that the phase labels are distinct modulo $p$. Full proof: Theorem 4.5.
- Lines 310–322: the count "$2p-1$ pairs with zero product and $p-1$ for each nonzero product", and with it $P_2$ and $P_{2r}$, use $p\equiv1\pmod4$. This holds at 109. For $p\equiv3\pmod4$ the counts are $1$ and $p+1$, and the general formulas with $\varepsilon=\left(\frac{-1}p\right)$ are in Corollary 4.6.
- Lines 324, 326, 328: the numbers $1.90\times10^{-7}$, $(2p^n-1)/p^{n+1}$, $P_1=0.5038073449$ and $P_2=0.9984301922$ are correct.

[icosahedral-and-poincare.md](../hidden-information-109/icosahedral-and-poincare.md):

- Line 63, base case: the argument is correct, but it leaves three things implicit. The conjugator can be taken as $-S=S^3$. The change-of-basis matrix to the two fixed lines has determinant $-54$, so it is not in $\mathrm{SL}_2$, which is harmless because $\mathrm{SL}_2$ is normal in $\mathrm{GL}_2$. And the "transvections generate" fact is Lemma 5.5. Full proof: Theorem 5.6.
- Line 85, "real spinor trace $(\varphi-3)/4$": correct as the $2\times2$ matrix trace. The quaternion scalar part is $(\varphi-3)/8$.
- Lines 119–123, "generate $SL_2(R_e)$ at every level": correct. Four points were missing. $W^p\equiv I+pN\pmod{p^2}$ needs $p\ge5$ (Lemma 5.8). $N$ in "$W^{p^r}=I+p^rN$" must be read modulo $p$, because the lifted $W$ has $\mathrm{tr}W\ne2$ at level two. The conjugators must be taken as lifted group elements at level $e+1$. And the final step from "the layer is contained in the group" to "the whole level is the group" was not written out. Full proof: Lemmas 5.7–5.8 and Theorem 5.9.
- The trace-2 property of $W$ holds only at $p=109$ (Lemma 5.4). So the draft's argument, though correct for 109, does not transfer to other primes as written. Generation at the other tested primes follows from Proposition 5.11 together with a computed base case.

## 8. Verification record

Script: code/golden_clock_fidelity_check.py ([archive reference 3](#research-archive-3)). Run with `python3 golden_clock_fidelity_check.py` from the `code/` directory (Python 3.10, numpy 2.1). It took 40 s on the laptop with a 191 MB peak memory footprint. All congruences use exact Python integers. The quantum checks apply $U$ to vectors with FFTs, so the largest object is a vector of length $109^2$ and no dense $N\times N$ matrix is built. Selected output:

```
roots of X^2-3X+1 mod 109: [12, 100]  product mod p: 1
12^18, 12^27, 12^54 mod 109: 45 108 1
Hensel lift of 12 mod p^2: 9059  lambda^54 mod p^2 = 1 + p* 55
order of C mod 109: 54   C^54 = I + p*A mod p^2 with A mod p = (13, 26, 26, 96)
13(2C-3I) mod p: (13, 26, 26, 96)  13*21 mod p: 55  eigen 2*12-3, 2*100-3 mod p: 21 88
order of C mod 109^e = 54*109^(e-1) for e=1..6 (checked h and h/q for q|h prime)
equation (1) C^(54m) = I + p^s u A mod p^(s+1) holds for 848 values of m (|m|<=400 and m=±u p^k, k<=4)
covariance control at p=11,e=2: max error with C 2.1e-15, min error with wrong matrix [[1,1],[1,2]] 3.84
p=109,e=2,x=1: cov_err 0.0, fid_err 4e-12, pos_err 3e-12, phase_err 1e-12, P1_srm 0.503807352474 vs 0.503807344898, P2_srm 0.998430192168 vs 0.998430192166
explicit two-digit phases: max deviation from the formula up to global phase: 6.4e-13
P_1 = 0.5038073449   P_2 = 0.9984301922   1-P_4 = 1.9042e-07
position-only best success: 1.826446% (1 copy), 1.834785% (2 copies)
Helstrom for F=1/p: 99.770114%   F=1/p^2: 99.997896%
n=1: span dim 55, Fourier-measurement success 0.5038073449, min eig(Y - rho_j/p) -2.08e-17
n=2: span dim 109, Fourier-measurement success 0.9984301922, min eig(Y - rho_j/p) -3.92e-18
|<s,t>| over Q(phi) = 120;  s^2 = t^3 = (st)^5 = -1 exactly
real word W: scalar part = -3/8 + phi/8; matrix trace (phi-3)/4
S = (0,108,1,0)  T_11 = (2,60,49,108)  T_99 = (37,104,5,73);  distinct reductions 120, 120; common 24
W mod 109 = (2, 67, 13, 0);  N^2 = 0;  g = -S sends slope 42 to slope 96
in basis (42,1),(96,1): W -> (1, 48, 0, 1)   gWg^-1 -> (1, 0, 21, 1)
|<S,T11,T99>| = 1294920   |SL_2(F_109)| = 1294920
W^(p^r) = I + p^r N mod p^(r+1) for r=1..6, and W has order p^e mod p^e for e=1..7
conjugate rows (h,E,F): (1,42,96), (1,67,13), (13,52,24); det mod p = 11
p=29,41,61,89,101: |<both branches>| = p(p^2-1) in each case
ALL CHECKS PASSED
```

Second script: code/symmetry_survival_check.py ([archive reference 4](#research-archive-4)), for §6. Run with `python3 symmetry_survival_check.py` from `code/`. It took 59 s on the laptop (most of it enumerating the 103680 automorphisms of $E_6$) with about 90 MB peak memory; parts E and F check §6.6 and §6.7. It was revised after an independent audit, which found that the first version's text overclaimed which order checks were brute force and that its only naturally occurring $k=2$ fidelity case had $k=e$. Selected output:

```
  Z^4: |Aut| = 384; |Aut cap Gamma(p^m)| = 2^1:16 2^2:1 2^3:1 3^1:1 3^2:1 3^3:1 5^1:1 ... 7^3:1
  D4 (= BW_4): |Aut| = 1152; |Aut cap Gamma(p^m)| = 2^1:2 2^2:1 2^3:1 3^1:1 ... 7^3:1
  E6: |Aut| = 103680; |Aut cap Gamma(p^m)| = 2^1:2 2^2:1 2^3:1 3^1:1 ... 7^3:1
  control: infinite-order [[1,9],[0,1]] lies in Gamma(3^2): True
  C=[[2,1],[1,1]]: p=2:(N2=3,k=2) p=3:(N1=4,k=1) ... p=13:(N1=14,k=1,p-power search at m=[5]) p=109:(N1=54,k=1,p-power search at m=[3, 4])
  [[3,1],[2,1]]: p=2:(N2=4,k=3) ...
  [[5,2],[2,1]]: ... p=13:(N1=14,k=2) p=109:(N1=110,k=1,p-power search at m=[3, 4])
  orders mod p^m equal base*p^max(0,m-k) for every listed case
  [[5,2],[2,1]] p=13 e=2: h=14 k=2 [k>=e: law predicts F=1 only] ... fid_err 4.8e-13 over 42 states  (k=1 law error 0.923)
  [[5,2],[2,1]] p=13 e=3: h=14 k=2 [k<e] A12 mod p=6 rank(fix)=1 cov_err 9.1e-16 unit_err 2.4e-13 fid_err 4.2e-12 over 61 states  (k=1 law error 0.923)
  [[82,9],[9,1]] p=3 e=5: h=1 k=2 [k<e] A12 mod p=1 rank(fix)=1 cov_err 7.2e-16 unit_err 5.4e-15 fid_err 2.8e-14 over 61 states  (k=1 law error 0.667)
  [[1,0],[1,1]] p=3 e=3: h=3 k=1 A mod p=[[0, 0], [1, 0]]; position start: law error 0.889; start U_g|1> with g=((1, 1), (0, 1)): law error 2.0e-14
  [[4,9],[27,61]] p=3 e=3: h=1 k=1 A mod p=[[1, 0], [0, 2]]; position start: law error 0.333; start U_g|1> with g=((1, 1), (0, 1)): law error 5.1e-15
  [[1,3],[1,4]] p=3 e=3: h=3 k=1 A mod p=[[0, 0], [2, 0]]; position start: law error 0.667; start U_g|1> with g=((1, 1), (0, 1)): law error 3.7e-14
  C^T B C = B for B = 2(x^2 - xy - y^2): True;  Q^T B Q = -B: True;  det B = -5
  J C J^-1 = C^-1 and J^2 = -I: True
  C: p=5:h=10,sign p=7:h=8,sign p=13:h=14,sign p=29:h=7,no sign p=109:h=54,sign
  -T: p=5:h=10,sign p=7:h=14,sign p=13:h=26,sign p=29:h=58,sign p=109:h=218,sign
  conjugation by J negates the layer digit for m = 1, 2, 3 at 109, and conjugation by T does not: True
  action on the sl2(F_109) layer: -I: trace 3, normalizes <C>: True; J: trace -1, normalizes <C>: True; order 3: trace 0, normalizes <C>: False; order 6: trace 0, normalizes <C>: False
  109^2: U^2943 = c*Pi with |c| = 1.000000000000, residual 5.0e-14; control U^2942: residual 1.000; |U Pi - Pi U| = 6.4e-16
  W(0,0) after 777 golden steps, parity -: N*W = -1.000000000000
  324 infinite-order matrices x 7 primes (3..109) = 2268 cases; branches {'split': 513, 'nonsplit': 735, 'null scalar': 96, 'null eps=+1': 462, 'null eps=-1': 462}; split cases at p=3: 0; violations: 0
  109 split, h = p-1: trace 4, h = 108, k = 1; order law m <= 4: True; upper-right valuation = k + v_p(m): True
  109 non-split, h = p+1: trace 6, h = 110, k = 1; order law m <= 4: True; upper-right valuation = k + v_p(m): True
  p=7 e=3 non-split: h=8 k=1 cov_err 1.4e-16 fid_err 4.6e-15
ALL CHECKS PASSED
```

Third script: code/tower_extensions_check.py ([archive reference 7](#research-archive-7)), for §6.9–§6.11. Run with `python3 tower_extensions_check.py` from the `code/` directory (Python 3.10.14, numpy 2.1.1). It imports the Weyl operator, covariant unitary, golden FFT propagator and integer helpers from code/symmetry_survival_check.py ([archive reference 4](#research-archive-4)). On the laptop the final run, after the audit fixes, took 35.6 s wall clock (part 3: 6.6 s), with a peak memory footprint of 723 MB and a maximum resident set of 815 MB. Over the last three runs the footprint ranged from 535 to 723 MB and the resident set from 0.73 to 1.02 GB. All congruences use exact Python integers. The quantum checks use FFT kernels at $109^2$ and $109^3$, dense unitaries up to $N=343$, and dense frame operators up to $N^2=2401$. It prints ALL CHECKS PASSED. Selected output:

```
Thm 6.11(c): v_p(tr g^n - 2) = 2 s_n + eta for 630 (clock, n) pairs: 0 failures; control 'valuation s_n' matched 0/378 eta=0 cases; control 'valuation 2 s_n' matched 0/168 null cases with 0 < eta < inf
Thm 6.11(e): v_109(D_2^r(tr C^54) - 2) for r = 0..12: [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]; D_109: 4 (= tr C^5886: 4); D_3, D_5, D_7, D_218, D_109^2: [2, 2, 2, 4, 6]
Thm 6.11(f): ... (tr A^2 = 55), B(-n) = -B(n): 0 failures; s=1: trace defect at digit 3, signed read at digit 3; s=2: trace defect at digit 5, signed read at digit 4; s=3: trace defect at digit 7, signed read at digit 5
Prop 6.12 at 109 (golden C, O(N) trace): ... e=2 n=54: s=1 |tr U|^2=11881 (pred 11881; tr G = 2 mod p^e: True) ...
  plane c=54: P(+X) after first-level clock 1.000000000000, hidden clock D(1+109) 0.500000000000, full clock 0.500000000000; ...
  p=13^2 t=14: h=6 k=1 N_e=78; charged eigenvalues 72 all of multiplicity 2 (pred (p-1)p^(k-1)/h; full histogram [2, 4, 5]); eigenvalue pairs 12 -> qubit planes 24
Prop 6.16(c) U^54|1> at 109^2: digit entropy -0.0e+00 (Schmidt rank 1), fidelity with U^-54|1> = 0.009174311927 (1/109 = 0.009174311927)
Prop 6.16(d) split clock [[4,-1],[1,0]] eigenvectors U_g|chi> (eigen-residual 1.1e-15), (entropy, rank): {'charge 0': [(6.755, 108)], 'charge != 0': [(5.312, 54), (5.333, 54)]}
Thm 6.17(c) measurement map built from eigenbases of D(u): (3,2): spectrum error 5.2e-15, kappa 1.732051 (p^((e-1)/2) = 1.732051), random weights 2.680; (3,3): ... kappa 3.000000 ...
Thm 6.17(f) number of <g>-orbits on primitive lines at 109: C e=1: 6 (pred 6); ... C e=2: 14 (pred 14); ... C e=3: 22 (pred 22); ...
ALL CHECKS PASSED
```

The script prints $\sigma$ and $\eta$ as `sigma` and `eta`; its variable names `k0` and `delta` are the same quantities.

Not verified here: its Section 3.5 composite-modulus results, and the Weil-character and orbit claims in the icosahedral draft. These were outside the scope of this note. At $p=109$ the quantum model was simulated only at $e\le2$; depth $e\ge3$ at 109 rests on the proofs, and the depth-three behaviour was simulated at $p=3,5,7$.

## References

- C. W. Helstrom, *Quantum Detection and Estimation Theory*, Academic Press, 1976.
- A. S. Holevo, "Statistical decision theory for quantum systems", *J. Multivariate Anal.* 3 (1973) 337–394.
- H. P. Yuen, R. S. Kennedy, M. Lax, "Optimum testing of multiple hypotheses in quantum detection theory", *IEEE Trans. Inf. Theory* 21 (1975) 125–134.
- M. Ban, K. Kurokawa, R. Momose, O. Hirota, "Optimum measurements for discrimination among symmetric quantum states and parameter estimation", *Int. J. Theor. Phys.* 36 (1997) 1269–1288.
- D. Gross, "Hudson's theorem for finite-dimensional quantum systems", *J. Math. Phys.* 47 (2006) 122107.
- Y. C. Eldar, G. D. Forney, "On quantum detection and the square-root measurement", *IEEE Trans. Inf. Theory* 47 (2001) 858–872.
- K. Ireland, M. Rosen, *A Classical Introduction to Modern Number Theory*, 2nd ed., Springer, 1990, Ch. 6 and 8 (Gauss and Jacobi sums).
- J.-P. Serre, *Abelian $\ell$-adic Representations and Elliptic Curves*, Benjamin, 1968, IV-23, Lemma 3.
- J. H. Conway, D. A. Smith, *On Quaternions and Octonions*, A K Peters, 2003, Ch. 3.
- D. D. Wall, "Fibonacci series modulo $m$", *Amer. Math. Monthly* 67 (1960) 525–532.
- Z.-H. Sun, Z.-W. Sun, "Fibonacci numbers and Fermat's last theorem", *Acta Arith.* 60 (1992) 371–388.
- T. Lengyel, "The order of the Fibonacci and Lucas numbers", *Fibonacci Quart.* 33 (1995) 234–239.
- H. Minkowski, "Zur Theorie der positiven quadratischen Formen", *J. reine angew. Math.* 101 (1887) 196–202.
- J.-P. Serre, "Bounds for the orders of the finite subgroups of $G(k)$", in *Group Representation Theory*, EPFL Press, 2007, 405–450, Lemma 1; arXiv:1011.0346.
- J. H. Hannay, M. V. Berry, "Quantization of linear maps on a torus — Fresnel diffraction by a periodic grating", *Physica D* 1 (1980) 267–290.
- P. Kurlberg, Z. Rudnick, "Hecke theory and equidistribution for the quantization of linear maps of the torus", *Duke Math. J.* 103 (2000) 47–77.
- D. Kelmer, "On matrix elements for the quantized cat map modulo prime powers", arXiv:0802.3237 (2008).
- J. D. Dixon, M. P. F. du Sautoy, A. Mann, D. Segal, *Analytic Pro-$p$ Groups*, 2nd ed., Cambridge University Press, 1999.
- L. Dornhoff, *Group Representation Theory, Part A*, Marcel Dekker, 1971, Theorem 38.1.
- A. Chandra, "Arithmetic landscape functions for the discrete cat map", arXiv:2607.24857 (2026), Lemma 4.3.
- F. Mezzadri, "On the multiplicativity of quantum cat maps", arXiv:math-ph/0110028 (2002).
- A. Lakshminarayan, N. L. Balazs, "On the quantum cat and sawtooth maps — return to generic behaviour", arXiv:chao-dyn/9307005 (1993).
- R. Kueng, D. Gross, "Qubit stabilizer states are complex projective 3-designs", arXiv:1510.02767 (2015), Lemma 2.
- R. Koirala, "Equidistribution of eigenfunctions of quantum cat maps", arXiv:2605.06569 (2026).
- E. Kim, R. Koirala, "Bounds on eigenfunctions of quantum cat maps", *Physica Scripta* 98(11) (2023) 115123, Proposition 8.
- F. J. Dyson, H. Falk, "Period of a discrete cat mapping", *Amer. Math. Monthly* 99 (1992) 603–614.
- Anthropic, formal-math repository, lattices paper 01, *Quasi-polynomial quantum algorithms* (local copy ([archive reference 11](#research-archive-11))), Lemma 2.5(d) and Theorem 33.2(a).

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `obsidian/timestamps/2026/11/29/145534-even-and-odd-returns-of-the-golden-map.md`
- <a id="research-archive-2"></a>Archive reference 2 · `obsidian/timestamps/2026/11/30/155936-where-anthropics-formal-math-papers-meet-the-hidden-information-work.md`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/golden_clock_fidelity_check.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/symmetry_survival_check.py`
- <a id="research-archive-5"></a>Archive reference 5 · `obsidian/timestamps/2026/11/26/043456-the-second-level-of-the-109-tower-hidden-qubits-digit-entanglement-and-three-lorentz-clocks.md`
- <a id="research-archive-6"></a>Archive reference 6 · `obsidian/timestamps/2026/11/26/231204-what-108-and-110-mirror-around-109.md`
- <a id="research-archive-7"></a>Archive reference 7 · `research/papers/mathematics-of-hidden-information/code/tower_extensions_check.py`
- <a id="research-archive-8"></a>Archive reference 8 · `obsidian/timestamps/2026/11/27/202544-where-the-sign-lives-in-the-109-tower.md`
- <a id="research-archive-9"></a>Archive reference 9 · `obsidian/timestamps/2026/11/26/045359-entanglement-up-the-tower-a-tent-over-the-conductor-and-mirror-paired-digits.md`
- <a id="research-archive-10"></a>Archive reference 10 · `obsidian/timestamps/2026/11/27/214244-what-zero-means-in-the-109-tower.md`
- <a id="research-archive-11"></a>Archive reference 11 · `thirdparty/formal-math/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf`
