# Resistividad y resistencia

Descubre cómo el material, las dimensiones y la temperatura de un hilo influyen en su resistencia.

## Longitud y sección transversal

La resistividad es una propiedad del material. Para un conductor uniforme, al aumentar la longitud aumenta la resistencia; al aumentar la sección transversal disminuye. La conductividad es la inversa de la resistividad.

> [Gráfico 9.13](<https://classtodo.com/es/science/resistivity-and-resistance#figure-9-13>). Conductor uniforme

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

> [Gráfico 9.14](<https://classtodo.com/es/science/resistivity-and-resistance#figure-9-14>). Símbolos de las resistencias

> [Gráfico 9.15](<https://classtodo.com/es/science/resistivity-and-resistance#figure-9-15>). Longitud y sección transversal

**OpenStax · Tabla 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Ejemplo 9.5 · Conductor uniforme

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Termistores

Cerca de una temperatura de referencia suele servir una aproximación lineal. La mayoría de los metales tienen coeficiente de temperatura positivo; algunos semiconductores, negativo. Los termistores miden la temperatura a partir del cambio de resistencia.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Gráfico 9.17](<https://classtodo.com/es/science/resistivity-and-resistance#figure-9-17>). Termistores

### Ejemplo 9.6 · Termistores

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Cable coaxial

Las bandas de colores de una resistencia indican su valor y tolerancia. Una galga extensométrica cambia de resistencia al estirarse. En un cable coaxial, la corriente de fuga cruza el aislamiento radialmente a través de superficies cilíndricas.

> [Gráfico 9.16](<https://classtodo.com/es/science/resistivity-and-resistance#figure-9-16>). Bandas de color de la resistencia

> [Ilustración](<https://classtodo.com/es/science/resistivity-and-resistance#figure-strain-gauge>). Galga extensométrica

> [Gráfico 9.18](<https://classtodo.com/es/science/resistivity-and-resistance#figure-9-18>). Cable coaxial

### Ejemplo 9.7 · Cable coaxial

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

Adaptación ClassTodo con explicaciones y capciones reescritas. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/es/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
