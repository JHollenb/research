---
title: "Hidden-Information Benchmark: Corrected Organisms C--F"
type: benchmark-specification
status: preregistration-draft
date: 2026-11-24
updated: 2026-11-24
author: Jacob Hollenbeck
tags: [hidden-information, probing, masking, cross-entropy, secret-sharing, interpretability]
---

# Hidden-Information Benchmark

**Corrected organisms C--F**

This specification replaces the invalid extension and accuracy tests in the
earlier draft and adds two masking organisms. The earlier A/B text is not
present in the repository, so this file does not reconstruct it from memory.
It is authoritative for organisms C and D and introduces E and F.

The first controlled implementation is reported separately in
[`benchmark-results.md`](benchmark-results.md). Keeping the result separate
preserves the distinction between the measurement contract and its outcome.

## 1. Common measurement contract

### 1.1 Stochastic writers and lifted observers

A randomized writer is a map

$$
W:S\times\Omega\longrightarrow X,
$$

where $S$ is the target, $\Omega$ is independent writer randomness, and $X$ is
the carrier. A probe feature map $\phi:X\to V$ lifts the stochastic system to
the vector space of integrable random variables. Statistical hiding from a
linear-logit probe class is the kernel condition

$$
\operatorname{Cov}\bigl(\phi(X),\mathbf 1_{S=j}\bigr)=0
\quad\text{for every class }j.
$$

Thus randomized writers do not require a second meaning of hiddenness. They
require a lifted carrier and an explicitly declared feature class.

### 1.2 Probe score

Accuracy is never the authority for a hiding claim. For a feature class
$\Phi$, let $\mathcal V_\Phi$ be the affine multiclass-logit probes built from
those features and define the population cross-entropy gain in bits by

$$
G_\Phi
=H_2(S)-\inf_{f\in\mathcal V_\Phi}
\mathbb E[-\log_2 f_S(X)].
$$

The constant prior predictor attains $H_2(S)$, so $G_\Phi\ge0$. Exact blindness
means $G_\Phi=0$. In empirical work, report held-out cross-entropy gain with
cross-fitting, uncertainty intervals, and a label-permutation diagnostic. Do
not convert a small gain into a scientific null by thresholding it.

### 1.3 CE-blindness lemma

Let $Z$ be the one-hot encoding of $S$, and suppose every class has nonzero
probability. For affine logits over a linear feature space $\Phi$, the best
population cross-entropy equals $H(S)$ if and only if

$$
\operatorname{Cov}(\phi(X),Z_j)=0
$$

for every $\phi\in\Phi$ and class $j$.

**Proof.** Evaluate the convex population cross-entropy at the constant
prior logits. Its gradient in every feature direction is the corresponding
feature/class-indicator covariance. All covariances vanish exactly when this
point is stationary, hence globally minimizing. Conversely, a nonzero
gradient supplies a descent direction. $\square$

Zero logits may replace prior logits only for a uniform target. This is the
population statement behind linear guardedness; finite-sample probe fitting is
an estimator of it, not the proof.

### 1.4 Evidence statuses

Each run keeps four statuses separate:

- `mechanics_status`: identities, shapes, splits, custody, and declared probe
  class are valid;
- `instrument_status`: optimization and scoring recover the supplied positive
  controls;
- `trend_status`: signed held-out CE gains, dose curves, and interventions;
- `terminal_status`: only a named, powered terminal claim, never a synonym for
  a missing trend.

### 1.5 Compatibility requirement for retained organism B

The source text for organism B is absent from this checkout. If that organism
is retained, its polynomial-feature family must be written as an explicit
interaction ladder and scored by the same CE gain. Its claimed first visible
rung is $p-1$; the replacement draft must prove zero feature/class covariance
below that rung and provide a positive-control feature at rung $p-1$. No
accuracy-based chance criterion survives this revision.

## 2. Organism C: extension-sensitive mod-$p$ probes

### C.1 Objects

Fix a prime $p$ and $K=Y=C_p$. Compare the two extensions

$$
E_{\mathrm{split}}:
0\to C_p\xrightarrow{k\mapsto(k,0)}C_p\oplus C_p
\xrightarrow{(k,y)\mapsto y}C_p\to0
$$

and

$$
E_{\mathrm{nonsplit}}:
0\to C_p\xrightarrow{k\mapsto pk}C_{p^2}
\xrightarrow{x\mapsto x\bmod p}C_p\to0.
$$

The first represents zero and the second a nonzero element of
$\operatorname{Ext}^1(C_p,C_p)\cong C_p$.

### C.2 Probe class and target

The probe class is not a real logistic classifier. It is

$$
\mathcal P_X=\operatorname{Hom}_{\mathbb Z}(X,C_p),
$$

and every probe outputs a residue modulo $p$. The target is the embedded kernel
coordinate. A successful probe is a retraction $r:X\to K$ satisfying
$r\circ i=1_K$.

### C.3 Extension--probe proposition

An extension $0\to K\xrightarrow{i}X\to Y\to0$ admits such a probe if and only
if it splits. Equivalently, the probe succeeds if and only if its Yoneda class
in $\operatorname{Ext}^1(Y,K)$ is zero.

**Proof.** A retraction of $i$ splits the sequence, and a splitting identifies
$X\cong K\oplus Y$, whose first projection retracts $i$. $\square$

For $C_{p^2}$, every homomorphism to $C_p$ kills $pC_{p^2}=i(K)$, so no probe
can succeed. For $C_p\oplus C_p$, projection onto the first coordinate is the
required positive control.

### C.4 What is no longer claimed

The carry predicate $[a_0+b_0\ge p]$ is a real halfspace and is perfectly
classifiable by a logistic probe. Failure to linearly regress its numerical
value is irrelevant. Nor does failure to decode a masked high digit isolate an
extension: independent high digits can hide it in both split and nonsplit
controls. Those tests are removed.

### C.5 Required outcomes

- Exact algebraic check: the split control has a retraction.
- Exact algebraic check: the nonsplit extension has none.
- Any learned implementation must recover the split control before a nonsplit
  failure is interpretable.
- Real-logit carry accuracy is retained, if desired, only as a demonstration
  of the discarded instrument.

## 3. Organism D: interaction-order visibility

### D.1 Writer

Let $S$ be uniform in $\mathbb F_p$. Sample $X_1,\ldots,X_{k-1}$ uniformly and
independently and set

$$
X_k=S-\sum_{i=1}^{k-1}X_i.
$$

Equivalently, sample all $X_i$ independently and define
$S=\sum_iX_i$. Every proper subset of shares is independent of $S$.

### D.2 Interaction ladder

Let $\Phi_r$ be the linear span of all finite-valued features depending on at
most $r$ shares. Then

$$
\Phi_0\subseteq\Phi_1\subseteq\cdots\subseteq\Phi_k
$$

is the probe visibility ladder. For every $r<k$, each feature is uncorrelated
with every class indicator, so the CE-blindness lemma gives

$$
G_{\Phi_r}=0.
$$

At $r=k$, the sum of all shares recovers $S$ exactly. Organism D therefore has
exact interaction depth $k$.

### D.3 Why accuracy was invalid

For $S=X_1\mathbin{\mathrm{XOR}}X_2$ with uniform bits, each share is
independent of $S$. Nevertheless the thresholded additive score implementing
$X_1\mathbin{\mathrm{OR}}X_2$ has $75\%$ accuracy. Its population
cross-entropy cannot beat the constant prior predictor because both feature
covariances vanish. Report CE gain, not accuracy above $50\%$.

### D.4 Finite and empirical protocols

The finite organism enumerates all $p^k$ share tuples and checks every
lower-order indicator basis exactly. The learned organism fits each rung with
identical cross-fitting, regularization selection, and sample budget. Report
CE gain in bits at every rung, including counter-trends and finite-sample
deviations from zero.

## 4. Organism E: two-sided masking transfer

### E.1 Attack-side statement

The Ishai--Sahai--Wagner compiler transforms a Boolean circuit of size $n$ into
a perfectly $t$-private circuit of size $O(nt^2)$ in the probing model. Any
adversary observing at most $t$ declared wires has a view independent of the
secret. This supplies a constructive attack-side organism: compile a known
computation and test whether passive monitors with the matching site budget
obtain zero held-out CE gain.

This theorem concerns bounded wire probes. It does not automatically cover an
interpretability method that reads every activation, forms arbitrary global
features, or uses unbounded samples. Every E result must state site budget,
feature class, and sample count.

### E.2 Defense-side experiment, not theorem

The AI-side defense claim is causal and falsifiable:

> Intervening on mask or nuisance carriers may restore visibility that is
> absent to a passive bounded probe.

Test paired interventions:

1. passive readout under native fresh masks;
2. oracle clamp of declared mask inputs while preserving the secret;
3. same-secret activation patching of the mask carrier;
4. different-secret target-carrier patching;
5. sham clamps and off-carrier patches; and
6. a functionality check proving the consumer still computes the declared
   output whenever preservation is claimed.

The primary outcome is the change in held-out CE gain and downstream consumer
behavior. A restored probe with broken computation is not a repair result.

### E.3 Randomness boundary

Do not claim a universal requirement of $t$ fresh random elements per nonlinear
gate. Randomness lower bounds depend on the masking gadget, field, probing
notion, and composition rule; some constructions reuse or amortize masks.
Restricted private-multiplication models do have linear lower bounds, which
motivate the intervention but do not prove it for arbitrary networks.

### E.4 Fresh-product composition lemma

Let $S$ be the secret and let $V_1,\ldots,V_m$ be local monitor views. If,
conditional on $S$, the views are independent and every conditional law
$\mathcal L(V_i\mid S=s)$ is independent of $s$, then the joint view is also
independent of the secret:

$$
\mathcal L(V_1,\ldots,V_m\mid S=s)
=\prod_i\mathcal L(V_i\mid S=s)
=\prod_i\mathcal L(V_i).
$$

This is the elementary probability law behind fresh-randomness composition.
Marginal blindness alone is insufficient: shared writer randomness can couple
two locally blind views into a secret-dependent joint view. Accordingly, the
composition experiment must include a cross-gadget randomness-reuse hostile
control while checking that the native consumer still computes the same
function. When the gadget has only finitely many mask coordinates, enumerate
every partial-reuse pattern rather than comparing only the two endpoints. A
leak in a reuse arm diagnoses failed stochastic composition rather than failed
functionality.

### E.5 Randomness-sharing graph panel

Freshness is sufficient in E.4, not necessary in every circuit. To study
amortization without smuggling in a universal per-gate lower bound, let a
partition of the nonlinear gates specify equality of their gadget-randomness
coordinates. Enumerate every partition, retain the native truth-table check,
and compare the secret-conditional law of every allowed observer view.

For order-one Boolean ISW gates, the first exact panel uses two four-gate DAGs:
a left-associated chain and a fork--join followed by a tail gate. It also
records the **local interaction graph** on gates, with an edge for a direct
parent--child relation or for two gate outputs consumed by the same next gate.
The following are measurements, not assumptions:

1. which mask partitions are private;
2. whether a single reused pair is private exactly off that graph; and
3. whether several pairwise-safe identifications remain jointly safe.

The third item is essential. Pairwise compatibility need not compose, just as
pairwise-independent random variables need not be jointly independent. Any
general randomness-reuse theorem must therefore take the entire partition and
circuit DAG as input, not merely attach a safe/unsafe label to each gate pair.

## 5. Organism F: noisy character-product law

### F.1 Exact identity

Let independent uniform shares $X_i\in\mathbb F_p$ define
$S=\sum_iX_i$. Conditional on the shares, let leaks $L_i$ be independent, with
each $L_i$ depending only on $X_i$. For a character $\chi$ of
$(\mathbb F_p,+)$, define the posterior per-share bias

$$
b_i(L_i)=\mathbb E[\chi(X_i)\mid L_i].
$$

Then

$$
\mathbb E[\chi(S)\mid L_1,\ldots,L_k]
=\prod_{i=1}^k b_i(L_i).
$$

**Proof.** The factorized prior and leak channel make the shares conditionally
independent given their individual leaks. Apply
$\chi(\sum_iX_i)=\prod_i\chi(X_i)$ and factor the conditional expectation.
$\square$

This is the noisy counterpart of the exact interaction ladder: exact layer
sizes add, while independent character biases multiply.

### F.2 Quantitative prediction

If $|b_i(L_i)|\le\rho<1$ almost surely, then the secret-character bias is at
most $\rho^k$. An ordinary bounded-correlation estimator therefore needs on
the order of $\rho^{-2k}$ independent samples for constant signal-to-noise.
The exponential statement is conditional on the independent channel, fixed
probe, and uniform bias bound; it is not a universal lower bound for every
adaptive estimator.

### F.3 Experiment

Sweep $k$, noise level, and sample count. Record:

- every per-share character bias;
- the predicted product and measured joint bias;
- held-out CE gain in bits;
- log-bias and log-sample curves;
- independent-noise, correlated-noise, noiseless-share, and shuffled-leak
  controls.

The exact product identity is the mechanics claim. Exponential sample scaling
is a quantitative trend to estimate, with the stated assumptions visible.

## 6. Three-subspace channel corollary

For a linear writer, monitor, and consumer, mark the writer image and the two
observer kernels in one carrier. This is a three-subspace, hence $D_4$, system.
Its injective indecomposables are exactly nine channel types:

1. eight one-dimensional Boolean atoms, one for each membership pattern in
   the three marked subspaces; and
2. the two-dimensional carrier with three distinct marked lines.

Only the ninth type has nonzero distributivity defect. Thus the exact
three-subspace classification supplies a finite channel alphabet for the
linear writer--monitor--consumer control. It does not classify organisms D--F,
whose stochastic and nonlinear feature structures are additional data.

## 7. Citation ledger

- Y. Ishai, A. Sahai, and D. Wagner. [*Private Circuits: Securing Hardware
  against Probing Attacks*](https://iacr.org/archive/crypto2003/27290462/27290462.pdf).
  CRYPTO 2003. Source for the bounded-probe compiler and $O(nt^2)$ size.
- N. Belrose et al. [*LEACE: Perfect Linear Concept Erasure in Closed
  Form*](https://proceedings.neurips.cc/paper_files/paper/2023/file/d066d21c619d0a78c5b557fa3291a8f4-Paper-Conference.pdf).
  NeurIPS 2023. Source for linear guardedness, equal class means, and zero
  feature/class covariance.
- A. Duc, S. Dziembowski, and S. Faust. [*Unifying Leakage Models: From
  Probing Attacks to Noisy Leakage*](https://www.iacr.org/archive/eurocrypt2014/84410165/84410165.pdf).
  EUROCRYPT 2014. Source for the noisy-leakage-to-probing reduction, not a
  universal randomness lower bound.
- S. Belaïd et al. [*Randomness Complexity of Private Circuits for
  Multiplication*](https://www.iacr.org/archive/eurocrypt2016/96650263/96650263.pdf).
  EUROCRYPT 2016. Restricted Boolean-multiplication randomness bounds.
- S. Belaïd et al. [*Private Multiplication over Finite
  Fields*](https://www.iacr.org/archive/crypto2017/10401326/10401326.pdf).
  CRYPTO 2017. Field-valued constructions and model-specific lower bounds.
- F. Pasqualetti, F. Dörfler, and F. Bullo. [*Attack Detection and
  Identification in Cyber-Physical Systems*](https://arxiv.org/abs/1202.6144).
  Source for monitor-relative undetectability in linear systems. The nine
  $D_4$ channel types above are a representation-theoretic corollary, not a
  theorem from this paper.
