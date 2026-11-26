# Resistività e resistenza

Scopri come materiale, dimensioni e temperatura di un filo influiscono sulla sua resistenza.

## Lunghezza e area della sezione

La resistività è una proprietà del materiale. In un filo uniforme, una maggiore lunghezza aumenta la resistenza e una sezione maggiore la riduce. La conduttività è il reciproco della resistività.

> [Figura 9.13](<https://classtodo.com/it/science/resistivity-and-resistance#figure-9-13>). Conduttore uniforme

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

> [Figura 9.14](<https://classtodo.com/it/science/resistivity-and-resistance#figure-9-14>). Simboli dei resistori

> [Figura 9.15](<https://classtodo.com/it/science/resistivity-and-resistance#figure-9-15>). Lunghezza e area della sezione

**OpenStax · Tabella 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Esempio 9.5 · Conduttore uniforme

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Termistori

Vicino a una temperatura di riferimento è spesso valida un’approssimazione lineare. La maggior parte dei metalli ha coefficiente di temperatura positivo, alcuni semiconduttori negativo. I termistori misurano la temperatura tramite la variazione di resistenza.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Figura 9.17](<https://classtodo.com/it/science/resistivity-and-resistance#figure-9-17>). Termistori

### Esempio 9.6 · Termistori

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Cavo coassiale

Le bande colorate indicano valore e tolleranza del resistore. Un estensimetro cambia resistenza quando si allunga. In un cavo coassiale, la corrente di dispersione passa radialmente tra i conduttori attraverso le superfici cilindriche dell’isolante.

> [Figura 9.16](<https://classtodo.com/it/science/resistivity-and-resistance#figure-9-16>). Bande colorate del resistore

> [Illustrazione](<https://classtodo.com/it/science/resistivity-and-resistance#figure-strain-gauge>). Estensimetro

> [Figura 9.18](<https://classtodo.com/it/science/resistivity-and-resistance#figure-9-18>). Cavo coassiale

### Esempio 9.7 · Cavo coassiale

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

adattamento ClassTodo con spiegazioni e didascalie riscritte. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/it/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
