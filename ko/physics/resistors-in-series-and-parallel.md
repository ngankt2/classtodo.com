# 저항의 직렬 및 병렬 연결

등가 저항을 구하고 직류 회로의 전압, 전류, 전력을 예측합니다.

## 직렬 등가 회로

직렬 회로에는 전류가 흐르는 경로가 하나뿐입니다. 각 소자에는 같은 전류가 흐르며 전압 강하의 합은 전원 전압과 같습니다. 한 곳만 끊어져도 회로 전체의 전류가 멈춥니다.

> [.... 10.11](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-11>). 직렬 연결과 병렬 연결

> [.... 10.12](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-12>). 직렬 등가 회로

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [.... 10.13](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-13>). 저항기 5개의 직렬 연결

### 예시 10.2 · 저항기 5개의 직렬 연결

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## 병렬 등가 회로

병렬 가지들은 같은 두 접점을 공유하므로 전압이 같습니다. 전원 전류는 가지 전류의 합입니다. 전류가 흐르는 가지를 추가하면 등가 저항이 줄어듭니다.

> [.... 10.14](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-14>). 병렬 등가 회로

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### 예시 10.3 · 병렬 등가 회로

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## 혼합 회로 간소화

저항 묶음을 등가 저항으로 바꾼 뒤 개별 소자의 전류와 전압을 역으로 계산합니다. 전원에서 공급한 전력이 전체 소비 전력과 같은지 확인합니다. 실제 도선에도 부하가 걸리면 전압 강하가 생깁니다.

### 전력

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · 표 10.1**

|  | 직렬 | 병렬 |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [.... 10.15](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-15>). 혼합 회로 간소화

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [.... 10.16](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-16>). 병렬 묶음과 직렬 저항

### 예시 10.4 · 병렬 묶음과 직렬 저항

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [.... 10.17](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-17>). 전원선의 전압 강하

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [.... 10.18](<https://classtodo.com/ko/science/resistors-in-series-and-parallel#figure-10-18>). 전원 전압 구하기

### 예시 10.5 · 전원 전압 구하기

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo는 재 작성 설명과 캡션을 준수합니다. 아래 라이센스 [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ko/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
