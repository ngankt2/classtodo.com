# Połączenie szeregowe i równoległe rezystorów

Oblicz rezystancję zastępczą oraz napięcie, natężenie i moc w obwodach prądu stałego.

## Równoważny obwód szeregowy

Obwód szeregowy ma jedną drogę przepływu prądu. Przez każdy element płynie ten sam prąd, a suma spadków napięcia jest równa napięciu źródła. Otwarcie jednego połączenia przerywa przepływ w całym obwodzie.

> [Rysunek 10.11](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-11>). Połączenia szeregowe i równoległe

> [Rysunek 10.12](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-12>). Równoważny obwód szeregowy

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Rysunek 10.13](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-13>). Pięć rezystorów połączonych szeregowo

### Przykład 10.2 · Pięć rezystorów połączonych szeregowo

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Równoważny obwód równoległy

Gałęzie równoległe są przyłączone do tych samych dwóch węzłów, więc mają jednakowe napięcie. Prąd źródła jest sumą prądów gałęzi. Dodanie przewodzącej gałęzi zmniejsza rezystancję zastępczą.

> [Rysunek 10.14](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-14>). Równoważny obwód równoległy

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Przykład 10.3 · Równoważny obwód równoległy

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Upraszczanie obwodu mieszanego

Zastąp każdą grupę jej rezystancją zastępczą, a następnie oblicz prądy i napięcia poszczególnych elementów. Sprawdź, czy moc źródła jest równa łącznej mocy rozpraszanej. Rzeczywiste przewody także powodują spadek napięcia pod obciążeniem.

### Moc elektryczna

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tabela 10.1**

|  | Szeregowo | Równolegle |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Rysunek 10.15](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-15>). Upraszczanie obwodu mieszanego

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Rysunek 10.16](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-16>). Grupa równoległa z rezystorem szeregowym

### Przykład 10.4 · Grupa równoległa z rezystorem szeregowym

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Rysunek 10.17](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-17>). Spadek napięcia na przewodach zasilających

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Rysunek 10.18](<https://classtodo.com/pl/science/resistors-in-series-and-parallel#figure-10-18>). Wyznaczanie napięcia źródła

### Przykład 10.5 · Wyznaczanie napięcia źródła

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo adaptacja z przepisywanymi wyjaśnieniami i podpisami. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/pl/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
