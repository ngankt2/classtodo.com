# 비저항과 전기 저항

도선의 재료, 치수, 온도가 저항에 미치는 영향을 알아봅니다.

## 길이와 단면적

비저항은 재료의 물성입니다. 균일한 도선이 길수록 저항이 커지고 단면적이 클수록 저항이 작아집니다. 전기 전도도는 비저항의 역수입니다.

> [.... 9.13](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-9-13>). 균일한 도체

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

> [.... 9.14](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-9-14>). 저항기 기호

> [.... 9.15](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-9-15>). 길이와 단면적

**OpenStax · 표 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0.0038 |
| Cu | $`1.68\times10^{-8}`$ | 0.0039 |
| Al | $`2.65\times10^{-8}`$ | 0.0039 |
| W | $`5.60\times10^{-8}`$ | 0.0045 |
| Fe | $`9.71\times10^{-8}`$ | 0.0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### 예시 9.5 · 균일한 도체

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## 서미스터

기준 온도 근처에서는 흔히 선형 근사가 가능합니다. 대부분의 금속은 온도 계수가 양수이고 일부 반도체는 음수입니다. 서미스터는 저항 변화를 이용해 온도를 측정합니다.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [.... 9.17](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-9-17>). 서미스터

### 예시 9.6 · 서미스터

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## 동축 케이블

저항기의 색 띠는 저항값과 허용 오차를 나타냅니다. 스트레인 게이지는 늘어날 때 저항이 바뀝니다. 동축 케이블에서 도체 사이의 누설 전류는 절연층의 원통면을 반지름 방향으로 통과합니다.

> [.... 9.16](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-9-16>). 저항기의 색 띠

> [일러스트레이션](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-strain-gauge>). 스트레인 게이지

> [.... 9.18](<https://classtodo.com/ko/science/resistivity-and-resistance#figure-9-18>). 동축 케이블

### 예시 9.7 · 동축 케이블

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo는 재 작성 설명과 캡션을 준수합니다. 아래 라이센스 [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ko/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
