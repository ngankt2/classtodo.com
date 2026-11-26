# pH와 pOH

pH와 pOH의 뜻을 알아보고, 이온 농도로 계산하는 방법과 pH 측정값을 해석하는 방법을 익힙니다. 풀이가 포함된 예제로 확인할 수 있습니다.

## pH와 pOH는 무엇을 나타낼까?

pH는 하이드로늄 이온의 활동도에 상용로그를 취한 뒤 부호를 바꾼 값입니다. 묽은 용액에서는 몰 농도를 표준 농도로 나눈 값으로 활동도를 근사합니다. pOH는 수산화 이온에 대해 같은 방식으로 정의합니다. pH가 1 증가하면 하이드로늄 이온의 활동도는 10분의 1이 됩니다.

```math
\mathrm{pH}=-\log_{10}[\mathrm{H_3O^+}],\qquad \mathrm{pOH}=-\log_{10}[\mathrm{OH^-}]
```

```math
\mathrm{pH}+\mathrm{pOH}=\mathrm pK_{\mathrm w}=14.00\qquad(25\,{}^\circ\mathrm C)
```

**25 °C에서의 산성, 중성, 염기성 용액**

| 용액의 성질 | 이온 농도 | pH |
| --- | --- | --- |
| 산성 | $`[\mathrm{H_3O^+}]>[\mathrm{OH^-}]`$ | $`<7`$ |
| 중성 | $`[\mathrm{H_3O^+}]=[\mathrm{OH^-}]`$ | $`=7`$ |
| 염기성 | $`[\mathrm{H_3O^+}]<[\mathrm{OH^-}]`$ | $`>7`$ |

**그림 14.2 · 25 °C에서의 pH와 pOH 예시**

| 시료 | pH | pOH | $`[\mathrm{H_3O^+}]\;(\mathrm{mol/L})`$ | $`[\mathrm{OH^-}]\;(\mathrm{mol/L})`$ |
| --- | --- | --- | --- | --- |
| 산성 시료 | 4 | 10 | $`10^{-4}`$ | $`10^{-10}`$ |
| 순수한 물 | 7 | 7 | $`10^{-7}`$ | $`10^{-7}`$ |
| 염기성 시료 | 9 | 5 | $`10^{-9}`$ | $`10^{-5}`$ |

25 °C에서는 pH가 높을수록 pOH가 낮습니다.

물의 이온곱은 온도에 따라 달라지므로 중성인 용액의 pH도 달라집니다. pH는 0보다 작거나 14보다 클 수도 있습니다. 상용로그로 계산할 때는 농도의 유효 숫자 개수에 맞춰 pH의 소수 자릿수를 정합니다.

## 농도와 pH 사이의 환산

### 예제 14.4 · 하이드로늄 이온 농도로 pH 구하기

하이드로늄 이온 농도가 1.2 × 10⁻³ mol/L인 위액 시료의 pH를 구하세요.

1. $`\mathrm{pH}=-\log_{10}(1.2\times10^{-3})=2.92`$

### 이해도 확인 14.4

공기에 노출된 물에 이산화 탄소가 녹아 하이드로늄 이온 농도가 2.0 × 10⁻⁶ mol/L가 되었습니다. pH를 구하세요.

<details>
<summary>풀이 보기</summary>

$`-\log_{10}(2.0\times10^{-6})=5.70`$

</details>

### 예제 14.5 · pH로 하이드로늄 이온 농도 구하기

pH가 7.3인 혈액 시료의 하이드로늄 이온 농도를 구하세요.

1. $`[\mathrm{H_3O^+}]=10^{-7.3}\,\mathrm M\approx5\times10^{-8}\,\mathrm M`$

### 이해도 확인 14.5

pH가 −1.07일 때 묽은 용액의 근사식이 주는 농도는 얼마인가요?

<details>
<summary>풀이 보기</summary>

식을 그대로 적용하면 약 12 mol/L가 나옵니다. 이렇게 진한 용액에서는 활동도와 농도가 크게 다를 수 있습니다. 이 결과는 묽은 용액에 대한 근사식의 한계를 보여 줍니다.

</details>

### 예제 14.6 · 수산화 칼륨 용액의 pOH와 pH 구하기

25 °C에서 0.0125 mol/L KOH 용액의 pOH와 pH를 구하세요.

1. $`\mathrm{pOH}=-\log_{10}(0.0125)=1.903,\quad \mathrm{pH}=12.097`$

### 이해도 확인 14.6

식초 시료의 하이드로늄 이온 농도가 4 × 10⁻³ mol/L입니다. 25 °C에서 pOH와 pH를 구하세요.

<details>
<summary>풀이 보기</summary>

$`\mathrm{pOH}\approx11.6,\qquad \mathrm{pH}\approx2.4`$

</details>

## 빗물의 성질과 pH 측정

녹아 있는 이산화 탄소 때문에 보통 빗물은 약한 산성을 띱니다. 대기 중의 황 산화물과 질소 산화물은 더 강한 산을 만들어 빗물의 pH를 더욱 낮출 수 있습니다. 산성 물질이 침적되면 토양의 양분이 씻겨 나가고 나무가 손상되거나 탄산염 암석이 녹을 수 있습니다.

> [그림 14.3](<https://classtodo.com/ko/science/ph-and-poh#figure-14-3>). 산성 물질이 쌓이면 생태계가 손상되고 돌 표면이 침식될 수 있습니다. 사진: Chris M Morris; Eden, Janine and Jim/Flickr.

pH 전극을 표준 완충 용액으로 보정하면 pH를 수치로 읽을 수 있습니다. 만능 지시약과 pH 시험지는 색을 통해 pH의 범위를 추정하는 데 쓰입니다. 필요한 정밀도에 맞게 방법을 선택합니다.

> [그림 14.4](<https://classtodo.com/ko/science/ph-and-poh#figure-14-4>). 필요한 정밀도에 맞는 pH 측정기를 선택합니다. 사진: Jacopo Werther (b).

> [그림 14.5](<https://classtodo.com/ko/science/ph-and-poh#figure-14-5>). 지시약의 색으로 pH 범위를 추정합니다. 사진: Sahar Atwa.

## OpenStax

Paul Flowers, Klaus Theopold, Richard Langley, William R. Robinson. OpenStax. [Chemistry 2e · 14.2 pH와 pOH](<https://openstax.org/books/chemistry-2e/pages/14-2-ph-and-poh>).

ClassTodo가 설명과 그림 설명을 새로 써서 재구성했습니다. 적용 라이선스: [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ko/science/ph-and-poh>).

Access for free at <https://openstax.org/books/chemistry-2e/pages/1-introduction>
