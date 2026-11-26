# Résistivité et résistance

Étudiez l’influence du matériau, des dimensions et de la température d’un fil sur sa résistance.

## Longueur et aire de la section

La résistivité est une propriété du matériau. Pour un fil uniforme, une plus grande longueur augmente la résistance, tandis qu’une section plus grande la diminue. La conductivité est l’inverse de la résistivité.

> [Graphique 9.13](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-9-13>). Conducteur uniforme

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

> [Graphique 9.14](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-9-14>). Symboles des résistances

> [Graphique 9.15](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-9-15>). Longueur et aire de la section

**OpenStax · Tableau 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Exemple 9.5 · Conducteur uniforme

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Thermistances

Près d’une température de référence, une approximation linéaire suffit souvent. Le coefficient de température de la plupart des métaux est positif, celui de certains semi-conducteurs est négatif. Une thermistance utilise la variation de résistance pour mesurer la température.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Graphique 9.17](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-9-17>). Thermistances

### Exemple 9.6 · Thermistances

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Câble coaxial

Le code couleur d’une résistance indique sa valeur et sa tolérance. La résistance d’une jauge de déformation change lorsqu’elle s’allonge. Dans un câble coaxial, le courant de fuite traverse l’isolant radialement à travers des surfaces cylindriques.

> [Graphique 9.16](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-9-16>). Anneaux de couleur d’une résistance

> [Illustration](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-strain-gauge>). Jauge de déformation

> [Graphique 9.18](<https://classtodo.com/fr/science/resistivity-and-resistance#figure-9-18>). Câble coaxial

### Exemple 9.7 · Câble coaxial

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

Adaptation ClassTodo avec explications et légendes réécrites. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/fr/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
