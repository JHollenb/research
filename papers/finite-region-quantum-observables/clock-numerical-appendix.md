# Clock numerical appendix

This appendix records the finite metaplectic example and continuum quadratures associated with [Calibrated Quantum Clocks and Next-Order Gravity Matching](calibrated-quantum-clocks.md). The clock theorem fixes the physical detector and its interaction before changing numerical resolution.

## A finite grid for a real canonical squeeze

Let $\varphi=(1+\sqrt5)/2$ and $C=\left(\begin{smallmatrix}2&1\\1&1\end{smallmatrix}\right)$. Its eigenvalues are $\varphi^{\pm2}$, so $C^s=\exp(s\log C)$ is a real symplectic flow. Use the expanding odd centered grids $N=109^n$ at fixed $\hbar$, with centered cell embedding $I_N$ into $L^2(\mathbb R)$. For $0\le r\le1$, factor $C^r$ into position, momentum, and position shears. The chirp and centered Fourier operators give their finite implementation $V_N(r)$. Choose its metaplectic phase so $V_N(0)=I$ and $V_N(1)=\widetilde U_N$, the native finite tick in that phase convention. At $s=k+r$ with integral $k$ take $W_N(s)=\widetilde U_N^kV_N(r)$.

Centered Fourier sampling gives a cell reconstruction error $O_{f,T}(N^{-1/2})$ for fixed Schwartz data on $|s|\le T$. Unitarity and density extend the strong convergence of the reconstructed paths to every fixed $L^2$ input, uniformly on compact intervals. The real metaplectic flow has squeeze parameter $2s\ln\varphi$, so the reference Gaussian squared overlap for displacement $d$ is $\operatorname{sech}(2d\ln\varphi)$. The half- and full-tick values are $2/\sqrt5$ and $2/3$. The native finite projective period is $54\cdot109^{n-1}$. The real coordinate $s$ measures squeeze advance. A physical clock still needs its own time and detector calibration. [Shear factorization and uniform convergence](https://github.com/JHollenb/jacobs-notebook/blob/75236b8936e4fcb6ab9184060b65f85fb3d9929c/quantum/papers/support/golden-bridge-continuum-gradiometer.md#64-fractional-ticks-on-the-same-grid) · Fractional-tick evidence ([archive reference 1](#research-archive-1))

## Compactifying the energy integrals

For the matched Weyl-squared response and Gaussian pulse, substitute $\nu=x/[a(1-x)]$ and apply the midpoint rule on $0<x<1$. The Jacobian is $1/[a(1-x)^2]$. The matched response integrand is $O(\nu^{-3})$ at large energy and extends continuously after the substitution. The pulse integrand has Gaussian decay. The original $109^n$ grids and the independent 113-point grid give comparable numerical convergence under ordinary quadrature bounds. At $z=0.7i$ the dispersive remainder in the test fixture approaches $1.8542814741\times10^{-7}$, with recorded errors $4.54\times10^{-12}$ and $3.82\times10^{-16}$ on the 109- and $109^2$-cell grids. Cutoff and quadrature data ([archive reference 2](#research-archive-2))

At a fixed center the $J_C(\nu)\sim A_C\nu^8$ tail gives a logarithm in the unsubtracted degree-eight inverse-response moment. Sampling the energy cutoff at $\Lambda_s=109^s/a$ exposes a constant asymptotic increment $2A_C\ln109$ per depth. In the specified finite-mass model the same moment saturates, with late increments proportional in order to $109^{-3s}$. These are two detector support models with a common cutoff scale. [Logarithm and finite-mass crossover](../mathematics-of-hidden-information/clock-logarithmic-refinement.md)

## Replay

The [geometry replay instructions](../mathematics-of-hidden-information/code/geometry-109/README.md) list dependencies and commands. The relevant scripts are continuum clock ([archive reference 3](#research-archive-3)), canonical prediction ([archive reference 4](#research-archive-4)), moving support ([archive reference 5](#research-archive-5)), and next-order matching ([archive reference 6](#research-archive-6)).

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/continuum-golden-fractional.json`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/geometry-109/receipts/clock-next-order-matching.json`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/geometry-109/quantum_clock_continuum.py`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/code/geometry-109/canonical_clock_predictions.py`
- <a id="research-archive-5"></a>Archive reference 5 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_velocity_matching.py`
- <a id="research-archive-6"></a>Archive reference 6 · `research/papers/mathematics-of-hidden-information/code/geometry-109/clock_next_order_matching.py`
