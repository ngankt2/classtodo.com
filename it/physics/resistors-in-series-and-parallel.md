# Resistori in serie e in parallelo

Calcola la resistenza equivalente e prevedi tensione, corrente e potenza nei circuiti in corrente continua.

## Circuito equivalente in serie

Un circuito in serie ha un solo percorso. La stessa corrente attraversa tutti i componenti e la somma delle cadute di tensione è uguale alla tensione della sorgente. Aprire un collegamento interrompe l’intero circuito.

> [Figura 10.11](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-11>). Collegamenti in serie e in parallelo

> [Figura 10.12](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-12>). Circuito equivalente in serie

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Figura 10.13](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-13>). Cinque resistori in serie

### Esempio 10.2 · Cinque resistori in serie

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Circuito equivalente in parallelo

I rami in parallelo condividono i due nodi, quindi hanno la stessa tensione. La corrente fornita è la somma delle correnti dei rami. Aggiungere un ramo conduttivo riduce la resistenza equivalente.

> [Figura 10.14](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-14>). Circuito equivalente in parallelo

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Esempio 10.3 · Circuito equivalente in parallelo

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Riduzione di un circuito misto

Riduci ciascun gruppo alla sua resistenza equivalente, poi risali alle correnti e alle tensioni dei singoli elementi. Controlla che la potenza fornita coincida con quella dissipata. Anche i fili reali provocano una caduta di tensione sotto carico.

### Potenza elettrica

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tabella 10.1**

|  | Serie | Parallelo |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Figura 10.15](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-15>). Riduzione di un circuito misto

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Figura 10.16](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-16>). Gruppo in parallelo con un resistore in serie

### Esempio 10.4 · Gruppo in parallelo con un resistore in serie

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Figura 10.17](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-17>). Caduta di tensione nei fili di alimentazione

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Figura 10.18](<https://classtodo.com/it/science/resistors-in-series-and-parallel#figure-10-18>). Calcolo della tensione del generatore

### Esempio 10.5 · Calcolo della tensione del generatore

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

adattamento ClassTodo con spiegazioni e didascalie riscritte. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/it/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
