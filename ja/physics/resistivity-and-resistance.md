# 抵抗率と電気抵抗

導線の材質、寸法、温度が電気抵抗に及ぼす影響を調べます。

## 長さと断面積

抵抗率は材料固有の性質です。一様な導線では長くなると抵抗が増え、断面積が大きくなると抵抗は減ります。導電率は抵抗率の逆数です。

> [図 9.13](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-9-13>). 一様な導体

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

> [図 9.14](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-9-14>). 抵抗器の回路記号

> [図 9.15](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-9-15>). 長さと断面積

**OpenStax · 表 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0.0038 |
| Cu | $`1.68\times10^{-8}`$ | 0.0039 |
| Al | $`2.65\times10^{-8}`$ | 0.0039 |
| W | $`5.60\times10^{-8}`$ | 0.0045 |
| Fe | $`9.71\times10^{-8}`$ | 0.0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### 例 9.5 · 一様な導体

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## サーミスタ

基準温度の近くでは線形近似がよく使えます。多くの金属では抵抗の温度係数は正で、一部の半導体では負です。サーミスタは抵抗の変化を利用して温度を測ります。

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [図 9.17](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-9-17>). サーミスタ

### 例 9.6 · サーミスタ

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## 同軸ケーブル

抵抗器の色帯は抵抗値と許容差を表します。ひずみゲージは引き伸ばすと抵抗が変わります。同軸ケーブルの導体間の漏れ電流は、絶縁体の円筒面を半径方向に横切ります。

> [図 9.16](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-9-16>). 抵抗器の色帯

> [イラスト](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-strain-gauge>). ひずみゲージ

> [図 9.18](<https://classtodo.com/ja/science/resistivity-and-resistance#figure-9-18>). 同軸ケーブル

### 例 9.7 · 同軸ケーブル

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo は、書き出しの説明とキャプションを合わせています。 [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ja/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
