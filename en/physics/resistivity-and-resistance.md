# Resistivity and resistance

See how a wire’s material, dimensions and temperature affect its resistance.

## Length and cross-sectional area

Resistivity is a material property. For a uniform wire, a longer length increases resistance and a larger cross-sectional area decreases it. Conductivity is the reciprocal of resistivity.

> [Figure 9.13](<https://classtodo.com/science/resistivity-and-resistance#figure-9-13>). Uniform conductor

```math
\vec{J}=\sigma\vec{E},\quad \rho=\frac{1}{\sigma}
```

```math
\rho=\frac{E}{J}\tag{9.6}
```

```math
R=\frac{V}{I}\tag{9.8}
```

```math
R=\rho\frac{L}{A}\tag{9.9}
```

> [Figure 9.14](<https://classtodo.com/science/resistivity-and-resistance#figure-9-14>). Resistor symbols

> [Figure 9.15](<https://classtodo.com/science/resistivity-and-resistance#figure-9-15>). Length and cross-sectional area

**OpenStax · Table 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0.0038 |
| Cu | $`1.68\times10^{-8}`$ | 0.0039 |
| Al | $`2.65\times10^{-8}`$ | 0.0039 |
| W | $`5.60\times10^{-8}`$ | 0.0045 |
| Fe | $`9.71\times10^{-8}`$ | 0.0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Example 9.5 · Uniform conductor

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Thermistors

Near a reference temperature, a linear approximation often works. Most metals have a positive temperature coefficient, while some semiconductors have a negative one. Thermistors use the change in resistance to measure temperature.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Figure 9.17](<https://classtodo.com/science/resistivity-and-resistance#figure-9-17>). Thermistors

### Example 9.6 · Thermistors

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Coaxial cable

Resistor color bands indicate the value and tolerance. A strain gauge changes resistance as it stretches. In a coaxial cable, leakage between the conductors crosses the insulation radially, through cylindrical surfaces.

> [Figure 9.16](<https://classtodo.com/science/resistivity-and-resistance#figure-9-16>). Resistor color bands

> [Illustration](<https://classtodo.com/science/resistivity-and-resistance#figure-strain-gauge>). Strain gauge

> [Figure 9.18](<https://classtodo.com/science/resistivity-and-resistance#figure-9-18>). Coaxial cable

### Example 9.7 · Coaxial cable

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
