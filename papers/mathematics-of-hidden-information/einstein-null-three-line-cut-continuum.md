# Cutoff removal for three tidal lines on a finite null cone

At fixed radius $R=1.7$, a pair of null-side insertions with three contracted graviton lines has a transverse cutoff divergence even at separated affine times. The two-vertex, three-line graph has two loops. In the specified vacuum tidal kernel, two power subtractions and one common finite normalization give a regulator-independent continuum with a tail of order $\Lambda^{-2}$. Attaching the original four packets gives a nonzero complex coefficient in this prescription. This is an explicit cut built from the linear Weyl field and prescribed boundary insertions. The full Einstein matrix element also contains bulk, constrained cap, and boundary terms in the same interacting representation. [Finite-diamond matrix and cutoff question](einstein-finite-diamond-quantum-matching-data.md#the-interacting-cutoff-limit-at-fixed-radius) · Quantum Map ([archive reference 1](#research-archive-1))

## The vacuum tidal field on the reference cone

Center the past tip at Minkowski origin. In light-front coordinates with $ds^2=-2dx^+dx^-+d\boldsymbol x_\perp^2$, put

$$
x^+=u,\quad \boldsymbol x_\perp=uY,\quad x^-=Z+u|Y|^2/2,\quad U=-1/u.
$$

Then $ds^2=u^2(-2dU\,dZ+dY^2)$, and the future cone is $Z=0$. The affine generator $\ell=\partial_u|_{Y,Z}$ corresponds to $u^{-2}\partial_U$. The screen vectors $e_a=u^{-1}\partial_{Y_a}$ are orthonormal on the cone. The free gauge-invariant Weyl field in four dimensions has the correlators of a conformal primary of dimension three. In this chart the conformal weight and the two affine-generator factors give $E^{\rm cone}_{ab}=u^{-5}E^{\rm plane}_{ab}$ in the vacuum two-point function. We use the rescaled projected field $T=u^5(E_{11}^{\rm cone}-E_{22}^{\rm cone})/\sqrt2$. This relation uses free-field covariance in flat space. [Free Weyl correlator, section 3.2](https://arxiv.org/html/2110.10160#S3.SS2)

On the plane choose the linear gauge with metric wave components along the generator set to zero. In a unit screen tensor the tidal insertion is $\nu^2/2$ times the metric wave at positive affine frequency $\nu$. The two physical helicities sum to unit squared screen projection. The on-shell measure is $d\nu\,d^2q/[2\nu(2\pi)^3]$. An affine damping $e^{-\epsilon\nu}$ and transverse Gaussian multiplier $e^{-q^2/\Lambda^2}$ therefore give

$$
W_{\Lambda,\epsilon}(\tau,y)=
w_\epsilon(\tau)\,\delta_{\Lambda}(y),\qquad
w_\epsilon(\tau)=\frac{3}{8\pi}(\tau-i\epsilon)^{-4},\quad
\delta_{\Lambda}(y)=\frac{\Lambda^2}{4\pi}e^{-\Lambda^2|y|^2/4}.
$$

Here $\tau=U-U'$ and $y=Y-Y'$. The same field strength calculation gives zero for a pure-gauge polarization since the tidal projection contracts the metric polarization with two vectors annihilated by the momentum covector. The regulated transverse cutoff retains positivity of the two-point function. With the transverse cutoff fixed, smearing in $U$ makes the approach to $Z=0$ well defined by the on-shell integral. The $\nu^3$ factor is integrable at zero and a smooth affine test controls high $\nu$.

## The three-line cut and its subtractions

For the normally ordered cubic of the projected field, the fully contracted product is $6W_{\Lambda,\epsilon}^3$. Equivalently this is the kernel between two fifth-order source insertions when two legs at each end are assigned to external packets. We report the contraction with the stipulated external pair factors and without the two source couplings. The transverse transform of $\delta_\Lambda^3$ is exactly

$$
K_{\Lambda}(P)=\frac{\Lambda^4}{48\pi^2}
e^{-|P|^2/(3\Lambda^2)}.
$$

The divergence is supported at equal angles and persists when $\tau$ lies in an interval disjoint from zero, where the affine factor is proportional to $\tau^{-12}$. A term supported only at coincident boundary vertices pairs to zero on such a test. Thus it cannot cancel this cut by itself. This distinguishes a sharp-null restriction problem from an ordinary same-point ultraviolet subtraction. It leaves open cancellations with other terms in the complete gravitational kernel.

For a second regulator use the equally weighted mixture of Gaussian multipliers with scales $a=1,2$, each of the form $\exp(-a|q|^2/\Lambda^2)$. Each ordered triple of scales contributes

$$
\frac{\Lambda^4}{16\pi^2(abc)(1/a+1/b+1/c)}
\exp\!\left(-\frac{|P|^2}{(1/a+1/b+1/c)\Lambda^2}\right)
$$

before the mixture weight. For either regulator write the first three coefficients as $c_0\Lambda^4-c_1\Lambda^2|P|^2+c_2|P|^4$. The two finite $c_2$ values differ. Impose the same fourth-derivative normalization $\gamma=1/(864\pi^2)$ and define

$$
K^\mathrm{ren}_{\Lambda}(P)=
K_\Lambda(P)-c_0\Lambda^4+c_1\Lambda^2|P|^2+(\gamma-c_2)|P|^4.
$$

Taylor's formula for $e^{-x}$ gives

$$
\left|K^\mathrm{ren}_{\Lambda}(P)-\gamma|P|^4\right|
\le c_3|P|^6/\Lambda^2 ,
$$

with $c_3=1/(7776\pi^2)$ for the single Gaussian and $132097/(829440000\pi^2)$ for the mixture. In position space the transverse subtraction acts on the angular delta and its derivatives and is multiplied by the affine three-line distribution. This fixes one prescribed two-vertex kernel with subtractions along the generators. The coefficient $\gamma$ is a matching choice for this calculation.

The affine factor has a joint continuum with the transverse limit. Up to the stated constants, $w_\epsilon^3$ has positive-frequency spectrum $\mathbf1_{\omega>0}\omega^{11}e^{-\epsilon\omega}/11!$. On a smooth rapidly decaying test in both sets of variables, the longitudinal cutoff error is bounded by the test's $\omega^{12}|P|^4$ moment times a constant times $\epsilon$. The transverse error is bounded by its $\omega^{11}|P|^6$ moment times a constant times $\Lambda^{-2}$. Both follow by multiplying the preceding Taylor bound and $|e^{-\epsilon\omega}-1|\le\epsilon\omega$ by the absolute Fourier test. The two regulators can be removed jointly in this prescription. In the separated-window numerical example the affine distribution is evaluated directly at $\epsilon=0$.

### Energy damping couples the two cutoffs

An independent regulator damps the on-shell plane modes by $\exp[-b\nu-a|q|^2/(2\nu)]$. With $a=b$ this damps the inertial energy in the plane coordinates. For three lines, set $\omega=\nu_1+\nu_2+\nu_3$. At fixed $\nu_i$ the transverse convolution is a Gaussian with mass $\nu_1\nu_2\nu_3/(4\pi^2 a^2\omega)$ and exponent $-a|P|^2/(2\omega)$. The three line measures supply $\prod_i\nu_i^3$. The remaining simplex integral of $\prod_i\nu_i^4$ is $(4!)^3\omega^{14}/14!$. The exact joint spectrum in the same Fourier convention is therefore

$$
D\,\mathbf1_{\omega>0}\,\frac{\omega^{13}}{a^2}
e^{-b\omega-a|P|^2/(2\omega)},\qquad
D=\frac{6(4!)^3}{(16\pi)^3(4\pi^2)14!}.
$$

The divergent terms are proportional to $a^{-2}\omega^{13}$ and $-a^{-1}|P|^2\omega^{12}/2$. In the convention of the earlier transverse calculation the finite coefficient after just these power subtractions is $1/(1092\pi^2)$, or $72/91$ of the common target $\gamma$. Imposing $\gamma$ at the end leaves a transverse remainder bounded by $Da|P|^6\omega^{10}/48$. The damping $b$ changes the matched finite term by a bound proportional to $b|P|^4\omega^{12}$. Both bounds are integrable against a smooth test. This extends the continuum result to a regulator that couples transverse momentum and affine frequency, with an $O(a+b)$ error in the corresponding test seminorms.

### Separated angular contractions on a general graph

For a connected graph of $V$ distinct affine vertices and $E$ Gaussian-regulated tidal lines with no additional transverse derivatives, fix the angle of vertex $V$. For the remaining angles let $B$ be the reduced incidence matrix and let $A=B\,\mathrm{diag}(a_e^{-1})B^\mathsf{T}$. The matrix $A$ is positive definite. Fourier transformation in the $V-1$ relative angles gives the exact kernel

$$
\frac{\Lambda^{2L}}{(4\pi)^L\bigl(\prod_e a_e\bigr)\det A}
\exp[-Q(P)/\Lambda^2],\quad
Q(P)=\sum_{\mu=1}^2(P^{(\mu)})^\mathsf{T}A^{-1}P^{(\mu)},\quad L=E-V+1 .
$$

This follows by integrating the two real Gaussian quadratic forms in the relative angular coordinates. The three-line case follows with $V=2$. At $L=2$ the two divergent angular terms and the finite quartic polynomial follow from the same Taylor expansion. Matching the finite polynomial gives the $\Lambda^{-2}$ remainder for every such separated contraction. This statement concerns the angular integration with the affine vertices separated. The affine collision problem and the matching of the full Einstein vertices are additional parts of the physical calculation.

## Fixed-radius packet calculation

Use the two affine windows $[-0.60,-0.56]$ and $[-0.48,-0.45]$ in $U$, with the angular aperture $(1-|Y|^2/0.3^2)^8_+$. Their support lies inside the future cone side from the past tip between the first cap and the corner at $R=1.7$. In particular the Cartesian radius on the patch is $u(1+|Y|^2/2)/\sqrt2$. The affine switch is a smooth compact bump on each window. For the polynomial angular aperture without external packets, its angular Fourier moments are known exactly. The subtracted continuum value is the affine factor times $\gamma\int |\Delta_Y f|^2 d^2Y$. The two power-only continuum values differ by about eleven percent.

For the four-packet run, the original incoming pair supplies the two external tides in the first insertion and the original outgoing pair supplies the two in the second, with their phases retained. The discrete angular transform pairs opposite Fourier momenta and uses the matching value of $\gamma$. The exact tail inequality extends to such angular functions $A(U,Y)$ and $B(U',Y)$ by applying Cauchy–Schwarz to their Fourier transforms with a factor of $|P|^3$ on each. The numerical angular grid estimates the resulting moment. For the two regulators at $\Lambda=109^2$, the matched reads differ by about $5.2\times10^{-14}$ within each grid. The two packet and angular refinements estimate continuum values of $(4.9415+1.4045i)\times10^{-7}$ and $(4.9072+1.3940i)\times10^{-7}$. Their difference measures numerical integration on the external and angular data. It is larger than the transverse cutoff error within either grid. Both regulators give the same limiting kernel when the finite coefficient is matched. Executable proof checks and numerical replay ([archive reference 2](#research-archive-2)) · Full cutoff and packet data ([archive reference 3](#research-archive-3))

For smooth bulk test functions, causal perturbation theory constructs renormalized perturbative gravity products by extending distributions at coincident vertices. Taking a sharp null boundary introduces a separate restriction to the boundary. The separated-window calculation shows why replacing a smooth boundary prescription by a sharp restriction and reusing solely the flat-space two-loop subtraction requires a new proof. For the native four-graviton amplitude the required result is the combined boundary, cap, and bulk kernel with its own phase-matched state and normalization, including any cancellations of the generator-supported terms. [Bulk effective gravity construction](https://arxiv.org/abs/1306.1058) · [Finite-diamond state and phase prescription](einstein-finite-diamond-quantum-matching-data.md#when-the-incoming-state-fixes-the-native-matrix-element)

Resolving the normal momentum fixes a finite normalization of $1/(1092\pi^2)$ for all fixed unit-integral collars in the same geometric width convention. Both golden and base-109 width reads recover the corresponding packet coefficient with a fourth-order tail. Joint spectrum and packet calculation ([archive reference 4](#research-archive-4))

## Research archive references

These paths identify material in the original research workspace. The publication includes the notes and figures cited from Jacob’s Notebook.

- <a id="research-archive-1"></a>Archive reference 1 · `obsidian/indexes/quantum-map.md`
- <a id="research-archive-2"></a>Archive reference 2 · `research/papers/mathematics-of-hidden-information/code/einstein_null_three_line_cut.py`
- <a id="research-archive-3"></a>Archive reference 3 · `research/papers/mathematics-of-hidden-information/code/results/einstein-null-three-line-cut.json`
- <a id="research-archive-4"></a>Archive reference 4 · `research/papers/mathematics-of-hidden-information/einstein-null-normal-read-and-cut-matching.md`
