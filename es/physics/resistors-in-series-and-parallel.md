# Resistencias en serie y en paralelo

Calcula la resistencia equivalente y predice la tensión, la corriente y la potencia en circuitos de corriente continua.

## Circuito equivalente en serie

Un circuito en serie tiene un solo camino. Por cada componente pasa la misma corriente y la suma de las caídas de tensión es igual a la tensión de la fuente. Al abrir una conexión, se interrumpe toda la corriente.

> [Gráfico 10.11](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-11>). Conexiones en serie y en paralelo

> [Gráfico 10.12](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-12>). Circuito equivalente en serie

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Gráfico 10.13](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-13>). Cinco resistencias en serie

### Ejemplo 10.2 · Cinco resistencias en serie

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Circuito equivalente en paralelo

Las ramas en paralelo comparten los mismos dos nodos y, por tanto, la misma tensión. La corriente de la fuente es la suma de las corrientes de rama. Añadir una rama conductora reduce la resistencia equivalente.

> [Gráfico 10.14](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-14>). Circuito equivalente en paralelo

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Ejemplo 10.3 · Circuito equivalente en paralelo

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Reducción de un circuito mixto

Sustituye cada grupo por su resistencia equivalente y deshaz la simplificación para obtener las corrientes y tensiones de cada elemento. Comprueba que la potencia de la fuente coincide con la potencia total disipada. Los cables reales también producen una caída de tensión bajo carga.

### Potencia eléctrica

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tabla 10.1**

|  | Serie | Paralelo |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Gráfico 10.15](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-15>). Reducción de un circuito mixto

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Gráfico 10.16](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-16>). Grupo en paralelo con una resistencia en serie

### Ejemplo 10.4 · Grupo en paralelo con una resistencia en serie

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Gráfico 10.17](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-17>). Caída de tensión en los cables

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Gráfico 10.18](<https://classtodo.com/es/science/resistors-in-series-and-parallel#figure-10-18>). Cálculo de la tensión de la fuente

### Ejemplo 10.5 · Cálculo de la tensión de la fuente

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

Adaptación ClassTodo con explicaciones y capciones reescritas. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/es/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
