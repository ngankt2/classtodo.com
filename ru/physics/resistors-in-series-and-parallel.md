# Последовательное и параллельное соединение резисторов

Найдите эквивалентное сопротивление и рассчитайте напряжение, ток и мощность в цепях постоянного тока.

## Эквивалентная последовательная цепь

В последовательной цепи ток идёт по единственному пути. Ток через все элементы одинаков, а падения напряжения в сумме дают напряжение источника. Разрыв в любом месте обесточивает всю цепь.

> [Фигура 10.11](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-11>). Последовательное и параллельное соединения

> [Фигура 10.12](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-12>). Эквивалентная последовательная цепь

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Фигура 10.13](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-13>). Пять резисторов последовательно

### Пример 10.2 · Пять резисторов последовательно

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Эквивалентная параллельная цепь

Параллельные ветви соединены с одними и теми же двумя узлами, поэтому напряжение на них одинаково. Ток источника равен сумме токов ветвей. Добавление проводящей ветви снижает эквивалентное сопротивление.

> [Фигура 10.14](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-14>). Эквивалентная параллельная цепь

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Пример 10.3 · Эквивалентная параллельная цепь

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Упрощение смешанной цепи

Замените каждую группу её эквивалентным сопротивлением, затем найдите токи и напряжения отдельных элементов. Проверьте, что мощность источника равна суммарной рассеиваемой мощности. Под нагрузкой напряжение падает и на реальных проводах.

### Электрическая мощность

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Таблица 10.1**

|  | Последовательно | Параллельно |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Фигура 10.15](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-15>). Упрощение смешанной цепи

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Фигура 10.16](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-16>). Параллельная группа с последовательным резистором

### Пример 10.4 · Параллельная группа с последовательным резистором

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Фигура 10.17](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-17>). Падение напряжения в питающих проводах

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Фигура 10.18](<https://classtodo.com/ru/science/resistors-in-series-and-parallel#figure-10-18>). Нахождение напряжения источника

### Пример 10.5 · Нахождение напряжения источника

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

Адаптация ClassTodo с переписанными пояснениями и подписями. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ru/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
