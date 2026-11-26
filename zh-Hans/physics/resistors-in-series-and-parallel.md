# 电阻的串联与并联

求等效电阻，预测直流电路中的电压、电流和功率。

## 等效串联电路

串联电路只有一条通路。流过各元件的电流相同，各元件的电压降之和等于电源电压。任一处断开，整个回路都没有电流。

> [图 10.11](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-11>). 串联与并联

> [图 10.12](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-12>). 等效串联电路

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [图 10.13](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-13>). 五个电阻串联

### 示例 10.2 · 五个电阻串联

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## 等效并联电路

并联支路连接在同一对节点之间，因而电压相同。总电流等于各支路电流之和。增加一条导通的支路会降低等效电阻。

> [图 10.14](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-14>). 等效并联电路

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### 示例 10.3 · 等效并联电路

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## 混联电路的化简

先将一组电阻化成等效电阻，再逐步求出各元件的电流和电压。检查电源功率是否等于总耗散功率。实际导线带载时也会产生电压降。

### 电功率

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · 表 10.1**

|  | 串联 | 并联 |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [图 10.15](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-15>). 混联电路的化简

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [图 10.16](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-16>). 并联组与一个电阻串联

### 示例 10.4 · 并联组与一个电阻串联

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [图 10.17](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-17>). 供电导线上的电压降

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [图 10.18](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel#figure-10-18>). 求电源电压

### 示例 10.5 · 求电源电压

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/zh-hans/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
