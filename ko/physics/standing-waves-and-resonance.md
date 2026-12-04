# 정상파와 공명

팽팽한 줄에서 마디와 배, 공명 진동수를 구한 뒤 StringLab에서 예측을 확인해 보세요.

## 학습 목표

- 두 진행파가 겹쳐 공간상 위치가 고정된 파형을 만드는 과정을 설명한다.
- 팽팽한 줄의 마디와 배를 찾고 고유 진동 모드의 진동수를 계산한다.
- 막대, 악기, 구조물에서 정상파와 공명을 알아본다.

## 정상파가 생기는 원리

정상파에서는 매질의 다른 부분이 진동하는 동안에도 움직이지 않는 점이 있다. 진폭과 진동수가 같은 두 파동이 같은 매질에서 서로 반대 방향으로 진행하면 이런 파형이 생길 수 있다. 줄에서는 한 파동이 다른 파동의 반사파일 수 있다.

주기적으로 가하는 힘의 진동수가 계의 고유 진동수에 가까워지면 공명이 일어난다. 그네를 알맞은 때에 밀면 진폭이 커진다. 마찬가지로 줄에 연결된 진동 발생기는 진폭이 큰 정상파를 만들 수 있다. 그림 16.25처럼 액체 표면에도 떨림으로 위치가 고정된 물결무늬가 생길 수 있다.

> [그림 16.25](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-25>). 사각형 선풍기의 진동이 우유 표면에 정상파를 만든다. 조명에서 반사된 빛으로 무늬를 볼 수 있다. 촬영 David Chelton. 사진 제공 OpenStax.

> [그림 16.26](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-26>). 빨간 파동은 왼쪽으로, 파란 파동은 오른쪽으로 진행한다. 검은 선은 두 파동의 합이다. 주기 시작점과 반주기에서 두 파동이 보강된다. 4분의 1주기와 4분의 3주기에서는 서로 상쇄된다.

그림 16.26의 두 파동은 $`x`$축을 따라 진행한다. 각 파동의 진폭은 $`A`$, 파수는 $`k=2\pi/\lambda`$, 주기 $`T`$에 해당하는 각진동수는 $`\omega=2\pi/T`$이다. 시간항의 음수 부호는 $`x`$의 양의 방향을, 양수 부호는 $`x`$의 음의 방향을 나타낸다.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

삼각함수 항등식 $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$을 이용한다. $`\cos(kx)\sin(\omega t)`$를 포함하는 두 항은 서로 상쇄되고 나머지 두 항은 더해진다.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

식 16.14에서 사인 인수는 진폭이 위치에 따라 어떻게 달라지는지 정한다. 시간에 따른 인수 때문에 이웃한 두 구간은 서로 반대 위상으로 진동한다. $`n=0,1,2,\ldots`$에 대해 $`t=nT/2`$일 때 두 파동은 보강된다. $`t=T/4,\,3T/4,\,5T/4,\ldots`$일 때는 줄 위의 모든 점이 동시에 평형 위치를 지난다.

## 마디와 배

마디의 변위는 언제나 0이다. 마디를 찾으려면 $`\sin(kx)=0`$로 놓고 $`kx=n\pi`$를 얻는다. 배는 이웃한 두 마디의 중간에 있으며 그곳에서는 $`\lvert\sin(kx)\rvert=1`$이다. 각 진행파의 진폭이 $`A`$이면 배의 변위는 $`-2A`$에서 $`2A`$까지 변한다.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [그림 16.27](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-27>). 빨간 점은 반파장 간격으로 놓인 마디다. 파란 점은 배이며 가장 가까운 마디로부터 4분의 1파장 떨어져 있다.

그림 16.27에서 마디는 $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$에, 배는 $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$에 있다. 시간이 지나며 줄의 모양은 바뀌지만 이 위치들은 고정되어 있다.

## 팽팽한 줄의 고유 진동 모드

고정된 줄을 뜯으면 펄스가 양 끝에서 반사된다. 그림 16.28의 실험에서는 진동 발생기가 줄을 움직인다. 도르래 위치가 먼 쪽의 고정 경계가 된다. 진동 발생기 쪽 끝은 거의 움직이지 않으므로 두 번째 마디로 근사할 수 있다. 두 끝 사이 줄의 길이는 $`L`$이고 단위 길이당 질량은 $`\mu`$로 일정하다.

> [그림 16.28](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-28>). 매달린 추는 줄에 장력을 준다. 진동하는 부분의 길이는 L이고 단위 길이당 질량은 일정하다. 진동 구간 양 끝은 모두 마디로 본다.

도르래에 마찰이 없고 매달린 물체가 정지해 있으면 장력 $`F_T`$은 물체의 무게 $`mg`$와 같다. 파동의 속력은 교과서의 식 16.7로 구한다.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

양 끝이 고정된 줄에서는 두 끝에 각각 마디가 있어야 한다. 따라서 줄의 길이는 반파장의 정수배이다. 배가 하나면 $`\lambda_1=2L`$과 $`f_1=v/(2L)`$, 두 개면 $`\lambda_2=L`$과 $`f_2=2f_1`$이다. 배가 세 개와 네 개일 때 파장은 각각 $`2L/3`$와 $`L/2`$, 진동수는 각각 $`3f_1`$과 $`4f_1`$이다.

> [그림 16.29](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-29>). 같은 줄의 처음 네 고유 진동 모드에서는 반파장이 하나에서 네 개까지 들어간다. 그림에서는 모양을 비교하기 쉽도록 진폭을 같게 그렸다.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

고유 진동 모드는 경계 조건을 만족하는 정상파의 모양이다. 각 모드의 진동수를 고유 진동수라 한다. $`f_1`$은 기본 진동수이며 제1고조파의 진동수이다. 그보다 높은 모드는 배음이다. 제2고조파가 첫째 배음이고 제3고조파가 둘째 배음이다.

## 처음 세 공명 진동수 계산하기

### 예제 16.7 · 줄에서 생기는 정상파

진동 발생기로 $`L=2.00\,\mathrm{m}`$이고 $`\mu=0.006\,\mathrm{kg/m}`$인 줄을 진동시킨다. 줄은 이상적인 도르래를 지나고 끝에 질량 $`2.00\,\mathrm{kg}`$인 물체가 달려 있다. 파동의 속력을 구하고 처음 세 모드를 각각의 파장과 함께 그린 뒤, 세 가진 진동수를 계산하라.

> [그림 16.30](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-30>). 예제 16.7에서는 조절 가능한 진동 발생기가 줄을 움직인다. 추의 질량이 장력을 결정한다.

1. 매달린 물체의 무게로 장력을 구한 뒤 파동의 속력을 계산한다.
2. 양쪽 마디 사이에 반파장이 있는 기본 모드부터 시작한다. 다음 모드마다 반파장을 더한다. 그림 16.31은 4분의 1파장을 더하면 고정 경계 조건을 위반하는 이유를 보여 준다.
3. 각 모드에 $`f=v/\lambda`$을 적용한다.

> [그림 16.31](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-31>). 왼쪽 파형은 각 고정단에 마디가 있다. 오른쪽 파형이 나오려면 오른쪽 고정점에 배가 있어야 한다.

### 풀이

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

> [일러스트레이션](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-first-three-modes>). 예제 16.7의 풀이 그림. 모드에 따라 줄에 반파장이 한 개, 두 개, 세 개 들어간다.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

이 예에서는 장력과 파동의 속력을 고정하고 가진 진동수를 바꾼다. 가진 진동수를 고정하고 추의 질량을 바꾸면 속력이 변하여 다른 모드가 공명할 수 있다.

## 경계 조건을 바꾸면 무엇이 달라질까?

### 이해도 확인 16.7

식 16.15와 식 16.16은 양 끝이 마디라는 조건에서 유도했다. 양 끝이 배인 경우에도 0이 아닌 진동수를 구하는 데 쓸 수 있을까? 진동 모드의 모양은 어떻게 달라질까?

<details>
<summary>풀이 보기</summary>

그렇다. 이웃한 두 배 사이의 거리는 이웃한 두 마디 사이와 마찬가지로 반파장이므로 $`L=n\lambda/2`$이 여전히 성립한다. 공간 인수를 코사인으로 두면 양 끝이 배가 된다.

</details>

> [그림 16.32](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-32>). 두 배치 모두 막대에 한 파장이 들어가며 받침점은 마디이다. (a)에서 양 끝은 마디이고 (b)에서는 배이다.

> [그림 16.33](<https://classtodo.com/ko/science/standing-waves-and-resonance#figure-16-33>). 변위와 기울기가 모두 같은 가장 가까운 두 점 사이의 거리가 한 파장이다.

그림 16.32(a)의 막대는 그림에 제시된 $`\lambda=L`$ 모드와 $`\lambda=2L`$ 모드에서 모두 진동할 수 있다. 그림 16.32(b)에서 $`L/4`$과 $`3L/4`$의 받침점에는 마디가 더 필요하다. $`\lambda=2L`$ 모드는 막대 내부에 $`L/2`$ 위치의 마디 하나만 있으므로 이 배치에서는 허용되지 않는다. 공명에서 벗어나도 막대는 진동할 수 있지만, 같은 힘으로 가진하면 진폭은 대체로 더 작다.

StringLab에서는 한쪽이 고정단이고 다른 쪽이 자유단인 경우도 비교할 수 있다. 한쪽에 마디, 다른 쪽에 배가 있으려면 길이가 4분의 1파장의 홀수배여야 한다. 즉 $`L=(2n-1)\lambda/4`$이다. 가능한 진동수는 $`v/(4L)`$의 홀수배이다.

## 줄 이외의 계에서 일어나는 공명

플루트 같은 악기 속 공기 기둥은 공명할 수 있다. 공명은 기계 진동의 원인을 찾는 데도 쓰인다. 소리를 녹음하고 푸리에 분석으로 스펙트럼의 큰 봉우리에 해당하는 진동수를 찾는다. 이 진동수를 부품별 고유 진동수와 비교하면 진동원을 찾는 데 도움이 된다. 부품의 크기나 재료를 바꾸면 공명 진동수도 달라질 수 있다.

지진이 건물이나 넓은 지붕을 고유 진동수에 가깝게 흔들면 진동이 증폭될 수 있다. 반사된 지진파는 어떤 곳에서는 서로 보강되고 다른 곳에서는 상쇄된다. 그래서 서로 가까운 곳에서도 흔들림의 세기가 다를 수 있다.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 정상파와 공명](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

ClassTodo가 설명과 그림 설명을 새로 써서 재구성했습니다. 적용 라이선스: [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ko/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
