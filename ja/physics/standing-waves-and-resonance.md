# 定常波と共振

張った弦の節・腹と共振周波数を求め、StringLabで予測を確かめよう。

## 学習目標

- 2つの進行波が重なって、位置の変わらない波形を作るしくみを説明する。
- 節と腹の位置を求め、張った弦の固有振動モードの振動数を計算する。
- 棒、楽器、建造物における定常波と共振を見分ける。

## 定常波ができるしくみ

定常波では、媒質のほかの部分が振動していても、動かない点がある。同じ振幅と振動数をもつ2つの波が同じ媒質中を逆向きに進むと、この波形が生じることがある。弦では、一方の波がもう一方の反射波である場合がある。

周期的な力の振動数が系の固有振動数に近いと、共振が起こる。ブランコをタイミングよく押すと振れ幅が大きくなる。同様に、加振器で弦を振動させると大きな振幅の定常波ができる。図 16.25 のように、液面にも位置の変わらない波模様が生じることがある。

> [図 16.25](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-25>). 四角い扇風機の振動によって牛乳の表面に定常波ができる。ランプの反射光で波の模様が分かる。 撮影は David Chelton。OpenStax が画像を提供している。

> [図 16.26](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-26>). 赤の波は左へ、青の波は右へ進む。黒の線は2つの波の和である。周期の初めと半周期後には波が強め合い、4分の1周期後と4分の3周期後には打ち消し合う。

図 16.26 の2つの波は $`x`$ 軸に沿って進む。$`A`$ は各波の振幅、$`k=2\pi/\lambda`$ は波数、$`\omega=2\pi/T`$ は周期 $`T`$ に対応する角振動数である。時間を含む項の負号は $`x`$ の正方向への伝播を、正号は $`x`$ の負方向への伝播を表す。

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

三角恒等式 $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$ を使う。$`\cos(kx)\sin(\omega t)`$ を含む2項は打ち消し合い、残った2項は足し合わされる。

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

式 16.14 では、正弦の因子によって振幅の位置依存性が決まる。時間の因子により、隣り合う区間は逆位相で振動する。$`n=0,1,2,\ldots`$ に対して $`t=nT/2`$ のとき、2つの波は強め合う。$`t=T/4,\,3T/4,\,5T/4,\ldots`$ では、弦上のどの点も同時に平衡位置を通過する。

## 節と腹

節の変位は常にゼロである。節を求めるには $`\sin(kx)=0`$ と置く。すると $`kx=n\pi`$ が得られる。腹は隣り合う節の中点にあり、そこで $`\lvert\sin(kx)\rvert=1`$ となる。各進行波の振幅が $`A`$ のとき、腹の変位は $`-2A`$ と $`2A`$ の間で変化する。

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [図 16.27](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-27>). 赤い点が節で、隣の節まで半波長である。青い点が腹で、最も近い節まで4分の1波長である。

図 16.27 では、$`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ に節があり、$`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$ に腹がある。弦の形は時間とともに変化するが、節と腹の位置は変わらない。

## 張った弦の固有振動モード

弦をはじくと、パルスは固定された両端で反射する。図 16.28 の実験では、加振器で弦を駆動する。滑車の位置が反対側の固定境界になる。加振器につながる端の変位は小さいので、近似的にもう一つの節とみなせる。両端の間の弦の長さは $`L`$、線密度は一様で $`\mu`$ である。

> [図 16.28](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-28>). つり下げたおもりが張力を生む。振動部分の長さは L、線密度は一様である。振動部分の両端を節とみなす。

滑車に摩擦がなく、つり下げたおもりが静止しているとき、張力 $`F_T`$ はおもりに働く重力 $`mg`$ に等しい。波の速さは教科書の式 16.7 で求められる。

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

両端が固定されているため、どちらの端も節でなければならない。したがって弦の長さは半波長の整数倍になる。腹が1つなら $`\lambda_1=2L`$ と $`f_1=v/(2L)`$、2つなら $`\lambda_2=L`$ と $`f_2=2f_1`$ である。腹が3つと4つの場合、波長はそれぞれ $`2L/3`$ と $`L/2`$、振動数は $`3f_1`$ と $`4f_1`$ になる。

> [図 16.29](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-29>). 同じ弦で、最初の4つの固有振動モードは、半波長が1個から4個入ったものに当たる。形を比べやすくするため、図の振幅はそろえてある。

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

固有振動モードとは、境界条件を満たす定常波の形である。その振動数を固有振動数という。$`f_1`$ は基本振動数であり、第1次の調波に当たる。それより上の成分を倍音と呼ぶ。第2次の調波は第1倍音、第3次の調波は第2倍音である。

## 最初の3つの共振周波数を求める

### 例題 16.7 · 弦に生じる定常波

加振器で $`L=2.00\,\mathrm{m}`$、$`\mu=0.006\,\mathrm{kg/m}`$ の弦を振動させる。弦は理想的な滑車を通り、質量 $`2.00\,\mathrm{kg}`$ のおもりをつり下げている。波の速さを求め、最初の3つのモードを波長とともに描き、それぞれの加振周波数を計算する。

> [図 16.30](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-30>). 例題 16.7 では、調整可能な加振器で弦を振動させる。おもりの質量が張力を決める。

1. おもりに働く重力から弦の張力を求め、波の速さを計算する。
2. 両端の節の間に半波長を入れた波形から始める。次のモードごとに半波長を追加する。図 16.31 は、4分の1波長を追加すると固定端の条件を満たさなくなる理由を示す。
3. 各モードに $`f=v/\lambda`$ を適用する。

> [図 16.31](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-31>). 左の波形は各固定端に節がある。右の波形には、右側の固定点に腹が必要になる。

### 解答

```math
\begin{aligned}
        v&=\sqrt{\frac{mg}{\mu}}\\
         &=\sqrt{\frac{(2.00\,\mathrm{kg})(9.8\,\mathrm{m/s^2})}{0.006\,\mathrm{kg/m}}}\\
         &\approx57.15\,\mathrm{m/s}
      \end{aligned}
```

```math
\begin{aligned}
        \lambda_1&=4.00\,\mathrm{m}\\
        \lambda_2&=2.00\,\mathrm{m}\\
        \lambda_3&=\frac{4.00}{3}\,\mathrm{m}\approx1.33\,\mathrm{m}
      \end{aligned}
```

> [イラスト](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-first-three-modes>). 例題 16.7 の解答図。弦の長さはそれぞれ半波長の1倍、2倍、3倍である。

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

この例では、張力と波の速さを一定にしたまま加振周波数を変えた。加振周波数を一定にしておもりの質量を変える方法でも、波の速さが変わり、別のモードを共振させられる。

## 境界条件を変えると何が変わるか

### 理解度を確認 16.7

式 16.15 と式 16.16 は、両端が節の場合に導いた。両端が腹の場合も、0 でない固有振動数を求めるのに使えるだろうか。モードの形はどう変わるだろうか。

<details>
<summary>解答を見る</summary>

使える。波の腹どうしの間隔は節どうしと同じく半波長なので、$`L=n\lambda/2`$ が成り立つ。位置の因子を余弦にすると、両端が腹になる。

</details>

> [図 16.32](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-32>). どちらも棒の上に1波長分の波ができており、支持点は節にある。(a) では両端が節、(b) では両端が腹である。

> [図 16.33](<https://classtodo.com/ja/science/standing-waves-and-resonance#figure-16-33>). 変位と傾きが両方とも同じになる最も近い2点の間の距離が波長である。

図 16.32(a) の棒は、図に示した $`\lambda=L`$ のモードだけでなく $`\lambda=2L`$ のモードでも振動できる。図 16.32(b) では $`L/4`$ と $`3L/4`$ にある支持点が節になる必要がある。棒の内側に $`L/2`$ の節を1つしかもたない $`\lambda=2L`$ のモードは、この条件を満たさない。共振から外れても棒は振動するが、同じ加振条件では通常、振幅は小さくなる。

StringLab では、一方が固定端でもう一方が自由端の場合も調べられる。節と腹が両端に1つずつあるには、弦の長さが4分の1波長の奇数倍、つまり $`L=(2n-1)\lambda/4`$ でなければならない。許される振動数は $`v/(4L)`$ の奇数倍である。

## 弦以外の系での共振

フルートなどの楽器の気柱は共振する。共振は機械の診断にも役立つ。音を録音してフーリエ解析を行い、スペクトルで際立つピークを探す。ピークを各部品の固有振動数と比べると、振動源を特定できる場合がある。部品の寸法や材質を変えると、共振周波数も変化する。

地震の揺れの振動数が建物や大きな屋根の固有振動数に近いと、その構造物の揺れが増幅されることがある。反射した地震波が強め合う場所もあれば、打ち消し合う場所もある。そのため、近い場所でも揺れの強さが異なることがある。

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 定常波と共振](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

ClassTodo による翻案。解説と図の説明を改め、次のライセンスで公開しています： [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ja/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
