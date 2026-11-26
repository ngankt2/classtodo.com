# Widerstände in Reihen- und Parallelschaltung

Bestimme den Ersatzwiderstand und berechne Spannung, Stromstärke und Leistung in Gleichstromschaltungen.

## Ersatzschaltung in Reihe

Eine Reihenschaltung hat nur einen Strompfad. Durch jedes Bauteil fließt derselbe Strom. Die Spannungsabfälle addieren sich zur Quellenspannung. Eine Unterbrechung stoppt den Strom im gesamten Kreis.

> [Abbildung 10.11](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-11>). Reihen- und Parallelschaltungen

> [Abbildung 10.12](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-12>). Ersatzschaltung in Reihe

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Abbildung 10.13](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-13>). Fünf Widerstände in Reihe

### Beispiel 10.2 · Fünf Widerstände in Reihe

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Ersatzschaltung parallel

Parallele Zweige sind mit denselben zwei Knoten verbunden und haben daher dieselbe Spannung. Der Gesamtstrom ist die Summe der Zweigströme. Ein zusätzlicher leitender Zweig senkt den Ersatzwiderstand.

> [Abbildung 10.14](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-14>). Ersatzschaltung parallel

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Beispiel 10.3 · Ersatzschaltung parallel

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Vereinfachung einer gemischten Schaltung

Fasse Gruppen von Widerständen zusammen und berechne anschließend die einzelnen Ströme und Spannungen. Prüfe, ob die Quellenleistung gleich der gesamten Verlustleistung ist. Reale Leitungen verursachen unter Last ebenfalls einen Spannungsabfall.

### Elektrische Leistung

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tabelle 10.1**

|  | Reihe | Parallel |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Abbildung 10.15](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-15>). Vereinfachung einer gemischten Schaltung

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Abbildung 10.16](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-16>). Parallelgruppe mit einem Reihenwiderstand

### Beispiel 10.4 · Parallelgruppe mit einem Reihenwiderstand

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Abbildung 10.17](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-17>). Spannungsabfall in der Zuleitung

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Abbildung 10.18](<https://classtodo.com/de/science/resistors-in-series-and-parallel#figure-10-18>). Bestimmung der Quellenspannung

### Beispiel 10.5 · Bestimmung der Quellenspannung

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo-Adaption mit neu geschriebenen Erklärungen und Beschriftungen. Lizenziert unter [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/de/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
