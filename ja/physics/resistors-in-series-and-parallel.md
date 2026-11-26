# 抵抗の直列接続と並列接続

合成抵抗を求め、直流回路の電圧・電流・電力を予測します。

## 直列回路の等価回路

直列回路では電流の経路が一つです。各素子を同じ電流が流れ、電圧降下の合計は電源電圧に等しくなります。一箇所を切ると、回路全体の電流が止まります。

> [図 10.11](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-11>). 直列接続と並列接続

> [図 10.12](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-12>). 直列回路の等価回路

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [図 10.13](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-13>). 5個の抵抗の直列接続

### 例 10.2 · 5個の抵抗の直列接続

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## 並列回路の等価回路

並列の枝は同じ二つの節点を共有するため、電圧が等しくなります。電源から流れる電流は各枝の電流の和です。導通する枝を増やすと合成抵抗は小さくなります。

> [図 10.14](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-14>). 並列回路の等価回路

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### 例 10.3 · 並列回路の等価回路

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## 混合回路の簡略化

抵抗のまとまりを合成抵抗に置き換え、そこから各素子の電流と電圧を逆算します。電源が供給する電力と消費電力の合計が等しいことを確認します。実際の導線でも負荷に電流が流れると電圧が低下します。

### 電力

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · 表 10.1**

|  | 直列 | 平行 |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [図 10.15](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-15>). 混合回路の簡略化

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [図 10.16](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-16>). 並列部分と直列抵抗

### 例 10.4 · 並列部分と直列抵抗

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [図 10.17](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-17>). 電源線の電圧降下

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [図 10.18](<https://classtodo.com/ja/science/resistors-in-series-and-parallel#figure-10-18>). 電源電圧の求め方

### 例 10.5 · 電源電圧の求め方

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo は、書き出しの説明とキャプションを合わせています。 [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ja/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
