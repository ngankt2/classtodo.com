# Удельное электрическое сопротивление и сопротивление

Узнайте, как материал, размеры и температура провода влияют на его сопротивление.

## Длина и площадь поперечного сечения

Удельное сопротивление характеризует материал. У однородного провода большая длина повышает сопротивление, а большая площадь сечения понижает его. Удельная проводимость обратна удельному сопротивлению.

> [Фигура 9.13](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-9-13>). Однородный проводник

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

> [Фигура 9.14](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-9-14>). Условные обозначения резисторов

> [Фигура 9.15](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-9-15>). Длина и площадь поперечного сечения

**OpenStax · Таблица 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Пример 9.5 · Однородный проводник

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Термисторы

Около опорной температуры часто подходит линейное приближение. У большинства металлов температурный коэффициент положительный, у некоторых полупроводников — отрицательный. Термисторы используют изменение сопротивления для измерения температуры.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Фигура 9.17](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-9-17>). Термисторы

### Пример 9.6 · Термисторы

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Коаксиальный кабель

Цветовые полосы на резисторе указывают его номинал и допуск. Сопротивление тензодатчика меняется при растяжении. В коаксиальном кабеле ток утечки проходит между проводниками радиально через цилиндрические слои изоляции.

> [Фигура 9.16](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-9-16>). Цветные полосы резистора

> [Иллюстрация](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-strain-gauge>). Тензодатчик

> [Фигура 9.18](<https://classtodo.com/ru/science/resistivity-and-resistance#figure-9-18>). Коаксиальный кабель

### Пример 9.7 · Коаксиальный кабель

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

Адаптация ClassTodo с переписанными пояснениями и подписями. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ru/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
