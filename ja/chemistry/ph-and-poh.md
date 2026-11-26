# pH と pOH

pH と pOH の意味、イオン濃度から求める方法、測定値の読み方を学びます。例題と練習問題で確かめられます。

## pH と pOH は何を表すか

pH はオキソニウムイオンの活量の常用対数に負号を付けた値です。希薄溶液では、モル濃度を標準濃度で割った値で活量を近似できます。pOH は水酸化物イオンの活量を用いて同様に定義されます。pH が 1 増えると、オキソニウムイオンの活量は 10 分の 1 になります。

```math
\mathrm{pH}=-\log_{10}[\mathrm{H_3O^+}],\qquad \mathrm{pOH}=-\log_{10}[\mathrm{OH^-}]
```

```math
\mathrm{pH}+\mathrm{pOH}=\mathrm pK_{\mathrm w}=14.00\qquad(25\,{}^\circ\mathrm C)
```

**25 °C における酸性・中性・塩基性の水溶液**

| 液性 | イオン濃度 | pH |
| --- | --- | --- |
| 酸性 | $`[\mathrm{H_3O^+}]>[\mathrm{OH^-}]`$ | $`<7`$ |
| 中性 | $`[\mathrm{H_3O^+}]=[\mathrm{OH^-}]`$ | $`=7`$ |
| 塩基性 | $`[\mathrm{H_3O^+}]<[\mathrm{OH^-}]`$ | $`>7`$ |

**図 14.2 · 25 °C における pH と pOH の例**

| 試料 | pH | pOH | $`[\mathrm{H_3O^+}]\;(\mathrm{mol/L})`$ | $`[\mathrm{OH^-}]\;(\mathrm{mol/L})`$ |
| --- | --- | --- | --- | --- |
| 酸性の試料 | 4 | 10 | $`10^{-4}`$ | $`10^{-10}`$ |
| 純水 | 7 | 7 | $`10^{-7}`$ | $`10^{-7}`$ |
| 塩基性の試料 | 9 | 5 | $`10^{-9}`$ | $`10^{-5}`$ |

25 °C では pH が高いほど pOH は低くなります。

水のイオン積は温度によって変わるため、中性の pH も温度によって変わります。pH は 0 未満や 14 を超えることもあります。常用対数で計算するとき、濃度の有効数字の桁数が、pH の小数点以下の桁数に対応します。

## 濃度と pH の相互換算

### 例題 14.4 · オキソニウムイオン濃度から pH を求める

オキソニウムイオン濃度が 1.2 × 10⁻³ mol/L の胃液の pH を求めてください。

1. $`\mathrm{pH}=-\log_{10}(1.2\times10^{-3})=2.92`$

### 理解度を確認 14.4

空気に触れた水では、溶けた二酸化炭素の影響でオキソニウムイオン濃度が 2.0 × 10⁻⁶ mol/L になりました。pH を求めてください。

<details>
<summary>解答を見る</summary>

$`-\log_{10}(2.0\times10^{-6})=5.70`$

</details>

### 例題 14.5 · pH からオキソニウムイオン濃度を求める

pH 7.3 の血液試料について、オキソニウムイオン濃度を求めてください。

1. $`[\mathrm{H_3O^+}]=10^{-7.3}\,\mathrm M\approx5\times10^{-8}\,\mathrm M`$

### 理解度を確認 14.5

pH が −1.07 のとき、希薄溶液の近似式で計算すると濃度はいくらになりますか。

<details>
<summary>解答を見る</summary>

式にそのまま代入すると、約 12 mol/L になります。このような濃い溶液では活量と濃度が大きく異なることがあり、希薄溶液の近似が成り立つとは限りません。

</details>

### 例題 14.6 · 水酸化カリウム水溶液の pOH と pH を求める

25 °C で、0.0125 mol/L の水酸化カリウム水溶液の pOH と pH を求めてください。

1. $`\mathrm{pOH}=-\log_{10}(0.0125)=1.903,\quad \mathrm{pH}=12.097`$

### 理解度を確認 14.6

食酢のオキソニウムイオン濃度を 4 × 10⁻³ mol/L とします。25 °C での pOH と pH を求めてください。

<details>
<summary>解答を見る</summary>

$`\mathrm{pOH}\approx11.6,\qquad \mathrm{pH}\approx2.4`$

</details>

## 雨水の性質と pH の測り方

二酸化炭素が溶けているため、ふつうの雨水は弱い酸性です。大気中の硫黄酸化物や窒素酸化物からさらに強い酸ができると、雨水の pH が下がります。酸性物質の沈着は土壌から養分を流出させ、樹木に負担をかけたり、炭酸塩を含む岩石を溶かしたりすることがあります。

> [図 14.3](<https://classtodo.com/ja/science/ph-and-poh#figure-14-3>). 酸性物質の沈着は生態系や石材の表面に影響を及ぼすことがあります。 写真： Chris M Morris; Eden, Janine and Jim/Flickr.

pH 電極は標準緩衝液で校正してから使い、数値で pH を読み取ります。万能指示薬や pH 試験紙では、色から pH の範囲を見積もります。必要な精度に合わせて方法を選びます。

> [図 14.4](<https://classtodo.com/ja/science/ph-and-poh#figure-14-4>). 必要な精度に応じて pH 計を選びます。 写真： Jacopo Werther (b).

> [図 14.5](<https://classtodo.com/ja/science/ph-and-poh#figure-14-5>). 指示薬の色から pH の範囲を見積もれます。 写真： Sahar Atwa.

## OpenStax

Paul Flowers, Klaus Theopold, Richard Langley, William R. Robinson. OpenStax. [Chemistry 2e · 14.2 pH と pOH](<https://openstax.org/books/chemistry-2e/pages/14-2-ph-and-poh>).

ClassTodo による翻案。解説と図の説明を改め、次のライセンスで公開しています： [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ja/science/ph-and-poh>).

Access for free at <https://openstax.org/books/chemistry-2e/pages/1-introduction>
