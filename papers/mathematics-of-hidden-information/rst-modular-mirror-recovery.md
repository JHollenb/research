---
title: "Gaussian Partner Modes and Mirror Recovery at the RST Cut"
type: research-note
status: draft
date: 2026-12-01
tags: [rst, black-hole-information, gaussian, recovery, base-109]
---

# Gaussian Partner Modes and Mirror Recovery at the RST Cut

The exact Gaussian purification partner of an original RST radiation packet uses an opposite-half-line mode and a signed creation term on the already collected side. The matched finite mirror bank alone cannot give perfect recovery, even on a heralded branch. It does give an arbitrarily accurate receiver in a sequence of base-109 refinements if a boundary instrument has access to the mirror modes and delivers its classical outcome. Four untouched species at two digits give a conditional Bell infidelity at most about \(6.04\times10^{-7}\). These results use the original affine vacuum and cut \(u=17.487682071\). The ordinary outgoing matter channel remains exactly replacement. [Original channel and observer](rst-diary-radiation.md#normalize-the-swaps-on-the-affine-current-algebra) · Replay ([archive reference 1](#research-archive-1))

## Identify the two pieces of the exact partner

Use dilations of the incoming affine coordinate about \(v_c=p(u)\). On each side of the cut the dimensionless modular modes have occupation \(n(\omega)=(e^{2\pi\omega}-1)^{-1}\). The opposite sides of the affine vacuum have two-mode squeezed covariance \(\sqrt{n(1+n)}\) per frequency. Equivalently take two independent vacuum annihilators \(c,d\) and represent the marked half-line modes by \(a(f)=c(\sqrt{1+n}f)+d^\dagger(\sqrt n f)\), \(b(f)=d(\sqrt{1+n}f)+c^\dagger(\sqrt n f)\) in a real packet convention. This is the same real linear canonical calculation as the Gaussian appendix's two-mode phase-sensitive read. The physical occupation spectrum in this calculation comes from the localized affine vacuum. [Half-line modular dilation](https://arxiv.org/abs/funct-an/9302008) · [Gaussian partner construction in free fields](https://arxiv.org/abs/1807.03467) · [Gaussian conjugate read](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#a2-the-real-metaplectic-kernel-and-phase-recovery)

For a normalized real packet \(f\) in one frequency cell, put

$$
\nu=\langle f,nf\rangle,\qquad h=(n-\nu)f,\qquad g=\sqrt{n(1+n)}f.
$$

The term \(h\) is the signed residual after projection onto the collected packet. It is orthogonal to \(f\) and to the other disjoint retained packet modes. The Gaussian partner is

$$
B=\frac{b(g)-a^\dagger(h)}{\sqrt{\nu(1+\nu)}} .
$$

Indeed, for \(c_0=c(\sqrt{1+n}f)/\sqrt{1+\nu}\) and \(d_0=d(\sqrt n f)/\sqrt\nu\), the two canonical modes are \(a(f)=\sqrt{1+\nu}\,c_0+\sqrt\nu\,d_0^\dagger\) and \(B=\sqrt{1+\nu}\,d_0+\sqrt\nu\,c_0^\dagger\). Their joint state is exactly a pure squeezed pair. Also \(\|g\|^2-\|h\|^2=\nu(1+\nu)\), so \([B,B^\dagger]=1\). Reversing the sign of the \(h\) term adds the same-side covariance instead of subtracting it. This is the signed comparison that equal norm data would erase. Signed quadratic comparison ([archive reference 2](#research-archive-2)) · Moment replay ([archive reference 3](#research-archive-3))

On the other side of the cut alone, any operator commutes with \(a(h)\). The exact partner has \([B,a(h)]=\|h\|^2/\sqrt{\nu(1+\nu)}>0\) on every nonzero-width frequency cell. The \(h\) component is compactly supported in frequency. Its commutator with a collected current, as a function of modular time, is analytic and nonzero. It therefore cannot vanish on an entire earlier open interval. This partner cannot be operated on by a boundary instrument localized in the strict commutant of all early current observables. The conclusion uses operatorwise preservation of that early algebra. [Earlier causal-prefix requirement](rst-diary-radiation.md#an-unchanged-affine-vacuum-and-causal-prefix-force-loss)

## What the finite mirror bank can recover

Consider the original matched packet on the other half-line, using \(b(f)\), and reserve the packet pairs in untouched spectator species distinct from the encoded diary and collapse. The two-mode Gaussian covariance has diagonal blocks \(qI\) and cross block \(cZ\) in units where the vacuum block is \(I/2\). Here \(q=\nu+1/2\), \(c=\langle f,\sqrt{n(1+n)}f\rangle\), and \(Z=\operatorname{diag}(1,-1)\). The function \(\sqrt{x(1+x)}\) is strictly concave, so \(c<c_*=\sqrt{\nu(1+\nu)}\). Both symplectic eigenvalues are \(\sqrt{q^2-c^2}>1/2\). The paired Gaussian density is thus faithful for every finite bank with full packet occupations.

A faithful shared resource cannot yield a perfect Bell pair from only local operations on the two sides and classical communication, even at nonzero heralded probability. Fix the protocol and a branch. Its probability of a successful non-Bell output is a positive effect on the resource state. If that effect has zero expectation in a faithful state, the effect is zero. The same branch would then produce a perfect Bell pair on every product resource on which it succeeds. Local operations and classical communication cannot do that starting from a product across the two parties, with the input and reference initially on one side. Hence the branch has zero success probability on every product vector. Its positive success effect is zero because the product vectors span the space. This applies to access restricted to the matched finite mirror bank, with no other shared resource.

For approximate recovery, compare each actual pair to the pure pair with the same occupation and covariance \(c_*\). The Gaussian integral for their overlap gives

$$
\langle\Psi_*|\rho_{\rm pair}|\Psi_*\rangle
=\frac{1}{(2q)^2-(c+c_*)^2}
=\frac{1}{1+(c_*-c)(3c_*+c)} .
$$

This follows by integrating the product of their normalized Gaussian Wigner densities. Disjoint frequency cells and distinct untouched species factorize. Let \(O\) be the product of these overlaps. Use the same unconditional concentration and Bell read as in the exact boundary-record construction, designed for the ideal pure bank with the same known marginal \(\sigma_R\). Its largest Schmidt probability is \(\prod_j(1+\nu_j)^{-s}\), with \(s\) the species count. Four species suffice at the first digit and one suffices at the second. With the ideal resource the failure effect for the Bell test annihilates \(|\Psi_*\rangle\) for the full bank. It obeys \(0\le E_{\rm fail}\le I-|\Psi_*\rangle\langle\Psi_*|\), so the same protocol on the true resource has \(1-F_{\rm Bell}\le 1-O\). This bound includes every outcome. Discarding the boundary record leaves the original detector state for every input by trace preservation of the remote instrument. [Exact concentration and record protocol](rst-diary-radiation.md#construct-the-signed-channel-with-a-boundary-record)

With \(y=2\pi\omega\), the base-109 bank divides \([\ln109,2\ln109]\) into \(109^e\) cells. The integrals for \(\nu,c\) use \(\ln(1-e^{-y})\) and \(\ln\tanh(y/4)\). Over a cell of width \(\Delta\), the Jensen loss \(c_*-c\) is at most \(\sup|(\sqrt{x(1+x)})''|\operatorname{Var}(n)/2\), and \(\operatorname{Var}(n)\le(\sup|n'|)^2\Delta^2/12\). Hence the total infidelity bound is \(O(109^{-e})\) for fixed species count on this fixed band, with constants given by cell derivatives. The exact signed covariance used in the comparison can be read using the existing golden phase bank. Its first-digit address is \(55j\bmod109\) on golden returns, a permutation of all 109 phase addresses. [Golden phase bank](dilaton-radiation-paulis.md#test-species-population-recovery-on-the-base-109-golden-bank) · Gaussian integrals and error computation ([archive reference 3](#research-archive-3))

| Packets per species | Largest ideal Schmidt probability, four species | Bell infidelity upper bound from the overlap |
| --- | --- | --- |
| \(109\) | \(0.42879564\) | \(6.58109\times10^{-5}\) |
| \(109^2\) | \(8.22819\times10^{-41}\) | \(6.03815\times10^{-7}\) |

The native strong-coupling boundary still has to realize a causal coupling to the diary and deliver a record to the observer or produce a different signed radiation representative. The mirror calculation specifies the quantum resource and its exact loss at each regulator, conditional on that access. The passive affine ray and its standard detector supply the original constant channel. Native boundary and cut requirements ([archive reference 4](#research-archive-4)) · Hard-problem status ([archive reference 5](#research-archive-5))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/rst-modular-mirror-partner.json`
- <a id="research-archive-2"></a>Archive reference 2 · `linearization-boundary/linearization-boundary-paper.md#43-conjugate-pairs-and-displaced-quadrature`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/rst_modular_mirror_partner.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/hawking-information-recovery.md#remaining-calculations`
- <a id="research-archive-5"></a>Archive reference 5 · `obsidian/indexes/2026-11-28-quantum-problems-and-our-research.md#2-black-hole-information`
