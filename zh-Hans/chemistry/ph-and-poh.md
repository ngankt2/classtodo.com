# pH 和 pOH

了解 pH 和 pOH 的含义，练习用离子浓度进行计算，并学会解读 pH 测量结果。包含解题示例。

## pH 和 pOH 表示什么？

pH 是水合氢离子活度的常用对数的负值。在稀溶液中，活度可用摩尔浓度与标准浓度之比近似表示。pOH 对氢氧根离子的活度作同样的定义。pH 每升高一个单位，水合氢离子的活度就降为原来的十分之一。

```math
\mathrm{pH}=-\log_{10}[\mathrm{H_3O^+}],\qquad \mathrm{pOH}=-\log_{10}[\mathrm{OH^-}]
```

```math
\mathrm{pH}+\mathrm{pOH}=\mathrm pK_{\mathrm w}=14.00\qquad(25\,{}^\circ\mathrm C)
```

**25 °C 下的酸性、中性和碱性溶液**

| 溶液酸碱性 | 离子浓度 | pH |
| --- | --- | --- |
| 酸性 | $`[\mathrm{H_3O^+}]>[\mathrm{OH^-}]`$ | $`<7`$ |
| 中性 | $`[\mathrm{H_3O^+}]=[\mathrm{OH^-}]`$ | $`=7`$ |
| 碱性 | $`[\mathrm{H_3O^+}]<[\mathrm{OH^-}]`$ | $`>7`$ |

**图 14.2 · 25 °C 下 pH 和 pOH 的示例**

| 样品 | pH | pOH | $`[\mathrm{H_3O^+}]\;(\mathrm{mol/L})`$ | $`[\mathrm{OH^-}]\;(\mathrm{mol/L})`$ |
| --- | --- | --- | --- | --- |
| 酸性样品 | 4 | 10 | $`10^{-4}`$ | $`10^{-10}`$ |
| 纯水 | 7 | 7 | $`10^{-7}`$ | $`10^{-7}`$ |
| 碱性样品 | 9 | 5 | $`10^{-9}`$ | $`10^{-5}`$ |

在 25 °C 下，pH 越高，pOH 越低。

水的离子积随温度变化，因此中性溶液的 pH 也随温度变化。pH 可以小于 0，也可以大于 14。取常用对数后，浓度的有效数字位数决定 pH 在小数点后保留几位。

## 浓度与 pH 的相互换算

### 例题 14.4 · 由水合氢离子浓度求 pH

某胃液样品的水合氢离子浓度为 1.2 × 10⁻³ mol/L。求 pH。

1. $`\mathrm{pH}=-\log_{10}(1.2\times10^{-3})=2.92`$

### 检验理解 14.4

水与空气接触后，由于溶入二氧化碳，水合氢离子浓度为 2.0 × 10⁻⁶ mol/L。求 pH。

<details>
<summary>查看解答</summary>

$`-\log_{10}(2.0\times10^{-6})=5.70`$

</details>

### 例题 14.5 · 由 pH 求水合氢离子浓度

某血液样品的 pH 为 7.3。求其中水合氢离子的浓度。

1. $`[\mathrm{H_3O^+}]=10^{-7.3}\,\mathrm M\approx5\times10^{-8}\,\mathrm M`$

### 检验理解 14.5

把 pH = −1.07 代入稀溶液近似式，会得到怎样的浓度？

<details>
<summary>查看解答</summary>

直接代入可得约 12 mol/L。溶液浓度如此高时，活度和浓度可能相差很大。这个结果说明稀溶液近似的适用范围有限。

</details>

### 例题 14.6 · 求氢氧化钾溶液的 pOH 和 pH

在 25 °C 下，求 0.0125 mol/L 的 KOH 溶液的 pOH 和 pH。

1. $`\mathrm{pOH}=-\log_{10}(0.0125)=1.903,\quad \mathrm{pH}=12.097`$

### 检验理解 14.6

某食醋样品的水合氢离子浓度为 4 × 10⁻³ mol/L。求它在 25 °C 下的 pOH 和 pH。

<details>
<summary>查看解答</summary>

$`\mathrm{pOH}\approx11.6,\qquad \mathrm{pH}\approx2.4`$

</details>

## 雨水与 pH 测量

溶解的二氧化碳使普通雨水呈弱酸性。硫氧化物和氮氧化物在大气中可能形成更强的酸，使雨水的 pH 进一步降低。酸沉降会淋失土壤养分、损害树木，也可能溶解碳酸盐岩石。

> [图 14.3](<https://classtodo.com/zh-hans/science/ph-and-poh#figure-14-3>). 酸沉降可能损害生态系统，并侵蚀石材表面。 照片： Chris M Morris; Eden, Janine and Jim/Flickr.

用标准缓冲溶液校准后，pH 电极能给出数值。广泛 pH 试纸和通用指示剂可根据颜色估算 pH 的范围。按所需精度选择测量方法。

> [图 14.4](<https://classtodo.com/zh-hans/science/ph-and-poh#figure-14-4>). 根据所需的测量精度选择 pH 计。 照片： Jacopo Werther (b).

> [图 14.5](<https://classtodo.com/zh-hans/science/ph-and-poh#figure-14-5>). 根据指示剂的颜色估算 pH 的范围。 照片： Sahar Atwa.

## OpenStax

Paul Flowers, Klaus Theopold, Richard Langley, William R. Robinson. OpenStax. [Chemistry 2e · 14.2 pH 和 pOH](<https://openstax.org/books/chemistry-2e/pages/14-2-ph-and-poh>).

ClassTodo 改编，重写了解释和图注，采用以下许可协议发布： [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/zh-hans/science/ph-and-poh>).

Access for free at <https://openstax.org/books/chemistry-2e/pages/1-introduction>
