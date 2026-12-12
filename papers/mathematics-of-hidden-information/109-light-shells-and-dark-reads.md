---
title: "109 Light Shells and Dark Reads"
author: "Jake Holl with Codex"
type: research-note
date: 2026-11-27
tags: [base-109, maxwell, quantum-optics, lensing, dark-matter, schwarzschild, hidden-information]
claim_status: "Exact Gaussian shell and observer ranks. Maxwell and thin-lens examples are analytic models. Near-critical Schwarzschild deflection was checked by ray quadrature."
---

# 109 Light Shells and Dark Reads

Put the same standing wave in front of three samplers. The line with 109 samples reads darkness. Its refinement to $109^2$ also reads darkness. Refine the same line to $109^3$ and it sees the wave. The threshold follows from the Gaussian wavevector. An independent probe can reveal the wave sooner. A change of representation makes this hidden light visible once the detector supplies the missing measurements. Prior sign and phase work ([archive reference 1](#research-archive-1)) · Replay and data ([archive reference 2](#research-archive-2))

## Maxwell gives the wave. The Gaussian factor gives the visibility.

In vacuum the divergence constraints and the two curl equations imply $\partial_t^2\mathbf E=c^2\Delta\mathbf E$. On a square torus of physical side $L$, use unit-square coordinates $q$ and integer wavevectors $(m,n)$. A transverse mode has $\nu=(c/L)\sqrt{m^2+n^2}$. The prime enters through the chosen spatial shell $m^2+n^2=p^k$, with $p=109$. On the $p^2$ shell the physical wavelength is $L/109$ and the frequency is $109c/L$. Sampling in time at intervals $L/(109^2c)$ puts one optical cycle into 109 samples. This is a sampling choice with a chosen length scale. [Maxwell’s field theory](https://doi.org/10.1098/rstl.1865.0008) · [Earlier Gaussian Fourier calculation](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md#2-the-same-conjugation-predicts-what-a-wave-detector-misses)

Write $J=3+10i$, so $J\bar J=109$. The integer circle of squared norm $p^k$ consists of

$$uJ^a\bar J^{k-a},\qquad a=0,\ldots,k,\quad u\in\{1,-1,i,-i\}.$$

This gives $4(k+1)$ wavevectors by unique factorization in the Gaussian integers. Let $i_e$ be the lift of 33 satisfying $i_e^2\equiv-1\pmod{p^e}$. Take samples along $q_j=j(1,-i_e)/p^e$ modulo the torus periods. A wavevector $(m,n)$ appears in DFT bin $m-i_en\bmod p^e$. Under this evaluation, $J$ has valuation one, since $\bar J$ reduces to 6 and their product is $p$. A wavevector with exponent $a$ has valuation $a$ and lands at DC exactly when $a\ge e$. The conjugate line exchanges $a$ and $k-a$.

For a given $a<e$, the four unit rotations occupy distinct nonzero bins. Different $a$ have different valuations. All hidden modes contribute only their sum to DC. Thus a single line has a kernel of dimension

$$\max\bigl(4\max(k-e+1,0)-1,0\bigr),$$

while combining the two conjugate lines gives the same expression with $k-e+1$ replaced by $k-2e+1$. In the joint read every mode outside the shared DC class is individually visible on at least one line. This is a coherent amplitude rank. An intensity-only camera has its own phase ambiguities.

| Sampling depth | One line on the $109^2$ shell | Both conjugate lines |
| ---: | ---: | ---: |
| 1 | 5 of 12 amplitudes | 9 of 12 |
| 2 | 9 of 12 | **12 of 12** |
| 3 | **12 of 12** | 12 of 12 |

At depth one, the axial modes from $J\bar J=109$ are hidden on both lines. The second digit separates them. The pure $J^2$ branch remains at DC on the original line until the third digit. The conjugate line sees it earlier. Direct circle enumeration and the existing phase-read solver checked shells through $p^4$ at 101, 109 and 113. The inert prime 107 provides a geometric control. Its norm-107 circle is empty and its norm-$107^2$ circle has only the four axial modes. Exact shell and sampling data ([archive reference 2](#research-archive-2))

![The original two sample depths read zero electric amplitude. The third sees the same wave. A second line recovers more of the 12-mode shell at every coarse depth.](figures/geometry-109/109-light-shell-visibility.png)

### Conjugate probe directions on a composite shell

The Gaussian evaluation can choose a conjugate branch independently at each split prime. For $N=53\cdot109=5{,}777$, the shell has $N=1^2+76^2=41^2+64^2$. Evaluating $i$ at $r=76$ or $s=2{,}256$ makes $1+76i$ or $41+64i$ vanish modulo $N$, respectively. The two roots agree modulo 109 and have opposite signs modulo 53. Thus $\gcd(N,r-s)=109$ and $\gcd(N,r+s)=53$. The supplied conjugate directions expose both primes through their different CRT support. [Gaussian probe geometry](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/109-and-the-geometry-of-hidden-information.md#2-the-same-conjugation-predicts-what-a-wave-detector-misses)

The golden-map position read supplies a second example of a geometric observer on a composite grid. Its support is the set of multiples of $\gcd(N,(C^t)_{12})$. The same $53\cdot109$ specimen returns on both prime branches at tick 54 and gives a sharp origin record. Its Gaussian roots still separate the two primes. [Composite quantum read and control](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/math/hidden-information/support/gaussian-and-golden-observer-geometry109.md#35-a-composite-position-read-measures-a-crt-fiber)

## The same pattern is dark to the field probes and visible to shear

Take $k_1=(-91,60)$ from $J^2$ and $k_2=(-60,-91)$ from $iJ^2$. They are perpendicular and have equal squared norm $109^2$. Let

$$f(q)=\cos(2\pi k_1\cdot q)-\cos(2\pi k_2\cdot q).$$

For $\Omega=2\pi c\cdot109/L$, a source-free standing wave is

$$\mathbf E=E_0 f\hat{\mathbf z}\cos(\Omega t),\qquad
\mathbf B=-\frac{E_0}{\Omega}\nabla_{\rm phys}\times(f\hat{\mathbf z})\sin(\Omega t).$$

At the original probe positions through depth two, both cosines are 1 and both sine factors in the gradient are zero. This gives zero electric and magnetic fields on the full probe lines at every time. The field has positive energy over the tile. The replay evaluated the first 109 ticks of each line and saw a normalized electric amplitude of $1.9550$ at depth three. A single separate probe at $q_*=(-91,60)/23762$ gives dot products $1/2$ and $0$, so it sees the exact amplitude $-2E_0$ at the electric antinode in time. The wave and its energy are the same in all three reads. Only the observer has changed.

Now use $\psi=\epsilon f$ as a small projected potential perturbation in a weak lens. Deflection is $\nabla\psi$, convergence is $\kappa=\tfrac12\Delta\psi$, and shear is the traceless part of its Hessian, with the standard component normalization. The signal at the original probes has zero deflection and convergence. Its Hessian is already

$$\frac{\operatorname{Hess}\psi}{4\pi^2\epsilon}=
\begin{pmatrix}-4681&10920\\10920&4681\end{pmatrix}.$$

Its eigenvalues are $\pm109^2$ in that normalization. A shear measurement therefore sees the contrast even on the coarse array. The older triangular pattern in the main 109 post was chosen so that its Hessian also vanished and the first surviving lens measurement was spin-three flexion. The square pattern gives a different prediction from the same analysis of derivatives. A small zero-mean contrast can sit on a positive background surface density. A lensing read measures the mass distribution and leaves the particle species undetermined. [Weak lensing observables](https://arxiv.org/abs/astro-ph/0504478) · Original flexion example ([archive reference 3](#research-archive-3))

There is also a controlled quantum version of dark to bright. Let $|c_1\rangle,|c_2\rangle$ be the orthogonal standing-wave modes built from the two opposite wavevector pairs. A balanced receiver separates $|B\rangle=(|c_1\rangle+|c_2\rangle)/\sqrt2$ and $|D\rangle=(|c_1\rangle-|c_2\rangle)/\sqrt2$. A photon prepared in $|D\rangle$ gives zero probability at the bright port. Applying a relative phase $\theta$ before the combiner gives

$$P_B(\theta)=\left|\frac{1-e^{i\theta}}2\right|^2=\sin^2(\theta/2).$$

A phase of $\pi$ sends the photon to the port that was dark, with certainty in the ideal combiner. This physically redistributes light by coherent interference. Precision can reveal the hidden mode, and a phase operation can route it. Quantum combiner replay ([archive reference 2](#research-archive-2))

## The black-hole darkness has a radial threshold

The electromagnetic multipoles of a Schwarzschild background obey a different wave equation. In geometric units, the radial reduction has the form

$$\left(\partial_t^2-\partial_{r_*}^2+V_\ell(r)\right)\Psi=0,\qquad
V_\ell(r)=\left(1-\frac{2M}{r}\right)\frac{\ell(\ell+1)}{r^2},\qquad
\frac{dr_*}{dr}=\left(1-\frac{2M}{r}\right)^{-1}.$$

The barrier peaks at $r=3M$, the photon sphere, for every electromagnetic multipole. The wave has outgoing and horizon channels with physical boundary conditions. In geometric optics, a ray launched inward from infinity is captured below the critical impact parameter $b_c=3\sqrt3M$, and turns back above it. With $u=M/r$ the equation is

$$\left(\frac{du}{d\phi}\right)^2=(M/b)^2-u^2+2u^3.$$

The maximum of $u^2-2u^3$ is $1/27$ at $u=1/3$ between infinity and the horizon. This gives the capture threshold. Finer detector measurements resolve trajectories on the escaping side of that boundary. Near the critical orbit the radial perturbation obeys $\delta u''=\delta u$ to first order in azimuth. Choosing an azimuth interval $2\ln\varphi$ reproduces the reciprocal golden gains $\varphi^{\pm2}$ in this linearization. This choice calibrates the golden transfer to the physical instability. [Electromagnetic wave potential](https://intlpress.com/site/pub/files/_fulltext/journals/atmp/2002/0006/0006-a003.pdf) · [Event Horizon Telescope on the shadow](https://doi.org/10.3847/2041-8213/AB0EC7)

Choose $b_\pm(e)=b_c(1\pm p^{-e})$ to test a real precision scale. The ray above the threshold escapes and the ray below it plunges. The escaping deflection behaves as

$$\alpha_e=e\ln p+\ln\!\bigl[216(7-4\sqrt3)\bigr]-\pi+o(1).$$

The replay checked capture by the minimum of the radial polynomial and integrated the escaping rays. At $p=109$, the deflections at depths two, three and four were $8.982786$, $13.673818$ and $18.365162$ radians. The last increment was $4.691344$, within $4\times10^{-6}$ radians of $\ln109$. The same logarithmic scale law worked at 101, 107, 113 and 269, including the prime that lacks the Gaussian light shell. The near-photon-sphere instability, the capture boundary, and the quantum scrambling of a black hole answer different questions. A scrambling calculation asks how an early perturbation spreads through later correlations, as in holographic shock-wave models. [Strong-deflection law](https://arxiv.org/abs/gr-qc/0208075) · [Black-hole scrambling](https://arxiv.org/abs/1306.0622) · Ray quadrature ([archive reference 2](#research-archive-2))

## What this says about dark matter

Dark matter can be visible to gravity while weak or absent in an electromagnetic emission map. Weak-lensing measurements of the Bullet Cluster infer a mass distribution displaced from the main X-ray gas. That is a real example of one observable seeing matter that another misses. The torus experiment supplies an exact model for how a particular read can go blind and how another read can recover a pattern. The astrophysical interpretation comes from the actual lensing, gas, and other measurements. Chaotic motion can rearrange matter or trajectories. Visibility depends on what couples to the detector and what its sampling keeps. [Bullet Cluster lensing](https://arxiv.org/abs/astro-ph/0608407)

There is also a precise physical meaning of converting a dark-sector excitation to light. In models with an axion–photon coupling, a magnetic field can enable conversion into photons. That prediction comes from an interaction Hamiltonian. Phase sampling can help identify that light if it is emitted. The new $109^e$ result predicts how to recover field amplitudes already present. The combiner shows how a controlled phase can physically redirect their intensity. [Sikivie’s axion-conversion proposal](https://doi.org/10.1103/PhysRevLett.51.1415) · Source replay ([archive reference 4](#research-archive-4))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `obsidian/timestamps/2026/11/27/202544-where-the-sign-lives-in-the-109-tower.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/light-shells.json`
- <a id="research-archive-3"></a>Archive reference 3 · `obsidian/timestamps/2026/11/23/1656-whats-special-about-109.md#a-mass-pattern-that-first-appears-in-flexion`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/light_shells.py`
