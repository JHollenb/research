---
title: "Hidden-Information Benchmark: First Controlled C--F Run"
type: experiment-report
status: measured-controlled-organism
date: 2026-11-24
updated: 2026-11-24
author: Jacob Hollenbeck
tags: [hidden-information, probing, masking, cross-entropy, secret-sharing, interpretability]
---

# Hidden-Information Benchmark: First Controlled C--F Run

This report implements the corrected C--F contract in
[`benchmark-spec.md`](benchmark-spec.md). It is deliberately separate from the
specification: the specification states the claims and controls, while this
file records the first result. The complete machine-readable receipt is
`code/results/masking-transfer-v1/report.json` ([archive reference 1](#research-archive-1)),
and the generated compact table is
`code/results/masking-transfer-v1/RESULTS.md` ([archive reference 2](#research-archive-2)).
The follow-up exact randomness-sharing receipt is
`code/results/randomness-graphs-v1/report.json` ([archive reference 3](#research-archive-3)),
with a generated table at
`code/results/randomness-graphs-v1/RESULTS.md` ([archive reference 4](#research-archive-4)).

## Result

The controlled organism behaved exactly as the theory predicted.

1. The mod-$5$ split extension had five retraction probes; the nonsplit
   $C_{25}$ extension had none.
2. For four binary additive shares, cross-fitted affine probes over interaction
   orders one, two and three obtained respectively $-7.8\times10^{-5}$,
   $-1.0\times10^{-4}$ and $-2.4\times10^{-4}$ held-out CE-gain bits. The
   order-four probe obtained $0.999866$ bits and $100\%$ accuracy. Exact
   enumeration proves that the population gains below order four are zero;
   the tiny negative empirical values are ordinary held-out estimation loss,
   not negative information.
3. Under native fresh masks, the single-site probe obtained
   $-6.9\times10^{-5}$ bits while the unchanged XOR consumer remained $100\%$
   correct.
4. Clamping the writer's nuisance masks *before encoding* exposed the secret in
   the last share. The single-site probe obtained $0.999866$ bits and the same
   native consumer remained $100\%$ correct.
5. Clamping the corresponding carrier coordinates *after encoding* did not
   expose the secret: the probe obtained $1.8\times10^{-5}$ bits and consumer
   correctness fell to $50.19\%$. This is a destructive patch, not a recovery.
6. A different-secret target-carrier patch drove the consumer to the patched
   target with $100\%$ accuracy and to the original secret with $0\%$, while a
   single-site probe remained blind. The carrier is causal even though each
   site is individually uninformative.
7. A Boolean ISW shared-AND gadget closed the nonlinear one-gate case. At
   probe order one, all 15 declared one-site views had zero conditional total
   variation across the four input-secret pairs. At order two, all 561 declared
   one- or two-site views had zero conditional total variation. The unchanged
   AND consumer was $100\%$ correct. A writer-side zero-mask encoding made the
   final share decode AND while preserving consumer correctness; zeroing the
   corresponding output-mask shares after the write left a blind final share
   and reduced consumer correctness to exactly $50\%$.
8. Two shared-AND gadgets were then composed to compute
   $(x\land y)\land z$. With fresh gadget randomness, all 28 order-one views
   and all 2,016 order-at-most-two views had zero conditional total variation;
   the native consumer and writer-clamp control were both $100\%$ correct.
   Reusing the first gadget's random masks in the second preserved $100\%$
   consumer correctness but broke privacy: maximum total variation was $0.25$,
   with three leaking order-one views and 179 leaking order-at-most-two views.
   The strongest witnesses were `g2_s10` at order one and
   (`g2_acc2_2`, `g2_d2`) at order two. Thus functionality does not certify
   stochastic composability.

   The order-two gadget has three pair masks, ordered $(01,02,12)$. Exhaustive
   classification of all eight fresh/reuse patterns found exactly one private
   pattern: `FFF`. Every nonempty reuse set leaked. The single-reuse patterns
   `FFR`, `FRF`, and `RFF` had maximum variation $0.125$ and respectively
   2, 4, and 4 leaking views. Two-mask reuse ranged from $0.125$ to $0.25$;
   full reuse reached $0.25$ over 179 views. These counts classify this circuit
   and declared observer family only; they are not a universal randomness
   lower bound.
9. The next panel classified all 15 equality partitions of four order-one
   gate masks on two larger DAGs, checking 96,256 complete masked executions
   per DAG. The left-associated chain had four private
   patterns: `ABAC`, `ABCA`, `ABCB`, and the all-fresh `ABCD`. The fork--join
   circuit had three: `ABCA`, `ABCB`, and `ABCD`. Every native truth table
   remained exact. For the six single-pair reuse patterns, privacy agreed
   exactly with nonadjacency in the local parent--child/co-parent interaction
   graph on both DAGs. That rule did not extend pairwise: chain pattern `ABAB`
   identifies only nonadjacent pairs yet leaked at maximum total variation
   $1/16$. Thus safe randomness reuse is a property of the whole circuit and
   reuse partition, not a gate-local freshness bit.
10. With independent binary-symmetric leaks of error $1/4$, the predicted joint
   character bias $2^{-k}$ agreed with the measured bias for $k=1,\ldots,8$;
   every deviation was within $1.68$ standard errors. The inverse-squared
   signal scale grew as $4^k$, from $4$ to $65{,}536$.

The five-fold label-permutation diagnostic scored
$-2.90\times10^{-4}$ held-out CE-gain bits. Every optimizer recovered the
supplied positive controls. The exact finite identities, rather than an
empirical threshold, authorize the zero-gain population claims.

## What the intervention establishes

This is a two-sided masking-transfer result in a controlled system:

$$
\text{native masks}
\Longrightarrow
\text{single-site CE blindness with correct native consumption},
$$

while

$$
\text{writer-side nuisance clamp}
\Longrightarrow
\text{single-site visibility with correct native consumption}.
$$

The distinction between writer-side and post-write intervention is essential.
The former changes the encoding while preserving its invariant. The latter
breaks the invariant. Readability after a destructive intervention would not
be evidence of a recovered mechanism; here it did not even become readable.

The result also demonstrates why passive probe failure is not nonexistence.
The unchanged XOR consumer uses a fourth-order relation that every lower-order
observer misses. A different-secret patch can change the consumer output
perfectly while leaving every single site marginally independent of the
secret.

The masked-AND panel shows that this is not confined to a linear additive
writer. The nonlinear gadget computes AND exactly while every allowed bounded
site view is independent of the full secret pair. The exact check covers one
gate at orders one and two; the cited ISW theorem, not this enumeration, is the
authority for compiled arbitrary circuits under its probing model.

The two-gate result isolates the compositional datum. With fresh gadget
randomness, conditional independence multiplies the local secret-independent
view laws, exactly as the fresh-product lemma predicts. Reusing randomness
preserves every truth-table output but introduces cross-gadget correlations.
This is a concrete hidden-information defect: nothing is wrong with either
declared consumer, yet the combined observer sees a relation that neither
local privacy argument licensed. The eight-pattern classification further
shows that, for this organism, the defect appears as soon as any one pair mask
is identified across the two gates.

The four-gate classification rejects the tempting extrapolation that every
gate must always receive a globally fresh mask. Nonlocal reuse can be exactly
private to a one-site observer. The topology matters: sibling gates already
interact through their common consumer, while some more distant gates can
share. But topology cannot be compressed to an independent decision for every
pair. The chain's `ABAB` arm is the smallest witness here: each reused pair is
safe alone, but the two identifications together create a visible law. This is
the randomness analogue of a higher-order compatibility defect.

## Evidence status

- **Mechanics:** valid exact identities, common-parent construction and exact
  replay digests.
- **Instrument:** positive controls recovered; label permutation retained as a
  negative diagnostic.
- **Trend:** writer-side clamping restores visibility; post-write clamping does
  not and breaks the consumer; cross-gadget randomness reuse preserves the
  consumer but can break hiddenness; nonlocal reuse can also remain exactly
  private, while pairwise-safe reuse need not be jointly safe.
- **Terminal claim:** bounded to this finite/statistical organism.

This run does not establish security against arbitrary white-box observers, a
universal randomness lower bound per nonlinear gate, safe recovery by arbitrary
activation patching, or a result on a pretrained neural model. The next exact
question is now sharper: characterize the private partitions of a circuit DAG
and the first genuinely higher-order obstruction to composing safe reuse
classes. The next empirical boundary is a learned or pretrained native consumer
whose internal nuisance carriers can be clamped without supplying the answer.

## Reproduction

From this directory:

```bash
cd code
python3 masking_transfer.py --out-dir results/masking-transfer-v1
python3 randomness_graphs.py --out-dir results/randomness-graphs-v1
```

The empirical harness requires NumPy and SciPy. The randomness-graph follow-up
and the separate exact verification suite use the standard library only.

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/results/masking-transfer-v1/report.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/results/masking-transfer-v1/RESULTS.md`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/randomness-graphs-v1/report.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/results/randomness-graphs-v1/RESULTS.md`
