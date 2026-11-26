# Résistances en série et en parallèle

Calculez la résistance équivalente et prévoyez la tension, l’intensité et la puissance dans des circuits en courant continu.

## Circuit équivalent en série

Un circuit en série ne comporte qu’un chemin. La même intensité traverse chaque composant et la somme des chutes de tension est égale à la tension du générateur. Ouvrir une connexion interrompt le courant dans tout le circuit.

> [Graphique 10.11](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-11>). Montages en série et en parallèle

> [Graphique 10.12](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-12>). Circuit équivalent en série

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Graphique 10.13](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-13>). Cinq résistances en série

### Exemple 10.2 · Cinq résistances en série

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Circuit équivalent en parallèle

Les branches en parallèle partagent les mêmes deux nœuds et ont donc la même tension. L’intensité fournie est la somme des intensités de branche. Ajouter une branche conductrice réduit la résistance équivalente.

> [Graphique 10.14](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-14>). Circuit équivalent en parallèle

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Exemple 10.3 · Circuit équivalent en parallèle

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Réduction d’un montage mixte

Réduisez chaque groupe à sa résistance équivalente, puis remontez aux courants et tensions de chaque composant. Vérifiez que la puissance fournie égale la puissance totale dissipée. Sous charge, les fils réels causent eux aussi une chute de tension.

### Puissance électrique

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tableau 10.1**

|  | Série | Parallèle |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Graphique 10.15](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-15>). Réduction d’un montage mixte

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Graphique 10.16](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-16>). Groupe en parallèle avec une résistance en série

### Exemple 10.4 · Groupe en parallèle avec une résistance en série

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Graphique 10.17](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-17>). Chute de tension dans les fils d’alimentation

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Graphique 10.18](<https://classtodo.com/fr/science/resistors-in-series-and-parallel#figure-10-18>). Calcul de la tension de la source

### Exemple 10.5 · Calcul de la tension de la source

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

Adaptation ClassTodo avec explications et légendes réécrites. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/fr/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
