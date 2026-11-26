# 电阻率与电阻

了解导线的材料、尺寸和温度如何影响电阻。

## 长度和横截面积

电阻率是材料属性。对于均匀导线，长度越大，电阻越大；横截面积越大，电阻越小。电导率等于电阻率的倒数。

> [图 9.13](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-9-13>). 均匀导体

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

> [图 9.14](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-9-14>). 电阻符号

> [图 9.15](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-9-15>). 长度和横截面积

**OpenStax · 表 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0.0038 |
| Cu | $`1.68\times10^{-8}`$ | 0.0039 |
| Al | $`2.65\times10^{-8}`$ | 0.0039 |
| W | $`5.60\times10^{-8}`$ | 0.0045 |
| Fe | $`9.71\times10^{-8}`$ | 0.0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### 示例 9.5 · 均匀导体

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## 热敏电阻

在参考温度附近，常可采用线性近似。大多数金属的电阻温度系数为正，一些半导体为负。热敏电阻利用阻值随温度变化来测温。

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [图 9.17](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-9-17>). 热敏电阻

### 示例 9.6 · 热敏电阻

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## 同轴电缆

电阻色环表示阻值和允许偏差。应变片拉伸时阻值会变化。同轴电缆的两根导体之间，漏电流沿径向穿过绝缘层及其圆柱面。

> [图 9.16](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-9-16>). 电阻色环

> [插图](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-strain-gauge>). 应变片

> [图 9.18](<https://classtodo.com/zh-hans/science/resistivity-and-resistance#figure-9-18>). 同轴电缆

### 示例 9.7 · 同轴电缆

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/zh-hans/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
