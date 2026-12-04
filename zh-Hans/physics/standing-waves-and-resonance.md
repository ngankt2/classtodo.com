# 驻波与共振

找出绷紧的弦上的波节、波腹和共振频率，然后在 StringLab 中验证你的预测。

## 学习目标

- 解释两列行波怎样叠加形成位置不变的波形。
- 找出波节和波腹，并计算绷紧的弦的各阶简正模式所对应的频率。
- 识别弹性杆、乐器和建筑结构中的驻波与共振。

## 驻波是怎样形成的

在驻波中，有些位置始终不动，介质的其他部分仍在振动。两列振幅和频率相同的波在同一介质中沿相反方向传播时，可以叠加形成驻波。在弦上，其中一列波可以是另一列波的反射波。

周期性激励的频率接近系统的某个固有频率时，就会发生共振。踩准节奏推动秋千会加大摆幅。在弦上，振动发生器也能激发大振幅的驻波。振动还可以在液体表面形成位置不变的波纹，如图 16.25 所示。

> [图 16.25](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-25>). 方形风扇的振动使碗中的牛奶表面形成驻波。灯光的反射让波纹清晰可见。 摄影：David Chelton。图片由 OpenStax 托管。

> [图 16.26](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-26>). 红色波向左传播，蓝色波向右传播，黑色曲线表示两者的叠加。周期开始和经过半个周期时，两列波相互加强。经过四分之一和四分之三个周期时，两列波相互抵消。

图 16.26 中的两列波沿 $`x`$ 轴传播。设 $`A`$ 为每列波的振幅，$`k=2\pi/\lambda`$ 为波数，$`\omega=2\pi/T`$ 为周期 $`T`$ 所对应的角频率。时间项前的负号表示沿 $`x`$ 轴正向传播，正号表示沿 $`x`$ 轴负向传播。

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

应用三角恒等式 $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$。含 $`\cos(kx)\sin(\omega t)`$ 的两项相消，其余两项相加。

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

在式 16.14 中，正弦因子决定振幅随位置的变化。时间因子使相邻两个波瓣的振动相位相反。当 $`t=nT/2`$ 且 $`n=0,1,2,\ldots`$ 时，两列波相互加强。在 $`t=T/4,\,3T/4,\,5T/4,\ldots`$，弦上的各点同时经过平衡位置。

## 波节与波腹

波节的位移始终为零。令 $`\sin(kx)=0`$，得到 $`kx=n\pi`$，就能找出波节的位置。波腹位于两个相邻波节的中点，此处 $`\lvert\sin(kx)\rvert=1`$。若每列行波的振幅为 $`A`$，波腹处的位移就在 $`-2A`$ 与 $`2A`$ 之间变化。

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [图 16.27](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-27>). 红点表示波节，相邻波节相距半个波长。蓝点表示波腹，每个波腹离最近的波节四分之一个波长。

图 16.27 中的波节在 $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$，波腹在 $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$。弦的形状随时间变化，波节和波腹的位置保持不变。

## 绷紧的弦的简正模式

拨动两端固定的弦，脉冲会在两端反射。图 16.28 的实验改用振动发生器驱动弦。滑轮所在处构成远端的固定边界。与振动发生器相接的一端位移很小，可以近似看作第二个波节。两端之间弦长为 $`L`$，线密度 $`\mu`$ 均匀。

> [图 16.28](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-28>). 悬挂物体提供张力。振动段长为 L，线密度均匀。振动段两端均视为波节。

若滑轮无摩擦且悬挂物体处于静止状态，弦的张力 $`F_T`$ 等于悬挂物的重力 $`mg`$。波速可用教材中的式 16.7 求出。

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

弦的两端固定，因此两端都是波节。弦长必须等于半波长的整数倍。只有一个波瓣时，$`\lambda_1=2L`$ 和 $`f_1=v/(2L)`$。有两个波瓣时，$`\lambda_2=L`$ 和 $`f_2=2f_1`$。三个和四个波瓣所对应的波长分别为 $`2L/3`$ 和 $`L/2`$，频率分别为 $`3f_1`$ 和 $`4f_1`$。

> [图 16.29](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-29>). 同一根弦的前四阶简正模式分别容纳一至四个半波长。为便于比较波形，各图采用相同的振幅。

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

简正模式是满足边界条件的驻波波形，其频率是系统的固有频率。$`f_1`$ 是基频，也叫第一谐波的频率。高于基频的分量称为泛音。第二谐波是第一泛音，第三谐波是第二泛音。

## 计算前三个共振频率

### 例题 16.7 · 弦上的驻波

振动发生器驱动一根弦，已知 $`L=2.00\,\mathrm{m}`$ 和 $`\mu=0.006\,\mathrm{kg/m}`$。弦绕过理想滑轮，末端悬挂质量为 $`2.00\,\mathrm{kg}`$ 的物体。求波速，画出前三阶简正模式并标注各自的波长，然后求出这三个模式的激励频率。

> [图 16.30](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-30>). 例 16.7 中，可调振动发生器驱动弦。悬挂物的质量决定张力。

1. 利用悬挂物的重力求张力，再计算波速。
2. 从两波节之间只有半个波长的模式开始。每升一阶，再加半个波长。图 16.31 说明为什么加四分之一波长会违反端点固定的条件。
3. 对每个模式应用 $`f=v/\lambda`$。

> [图 16.31](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-31>). 左侧波形在每个固定端都有波节。右侧波形要求在右侧固定点出现波腹。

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

> [插图](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-first-three-modes>). 例 16.7 的解题示意图。弦长分别等于一个、两个或三个半波长。

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

本例保持张力和波速不变，改变激励频率。如果保持激励频率不变，也可以通过改变悬挂物的质量来改变波速，使另一个模式达到共振。

## 边界条件改变时会发生什么？

### 检验理解 16.7

式 16.15 和式 16.16 是在两端都是波节的条件下推导的。如果两端都是波腹，这两个公式仍能给出各个非零频率吗？波形会怎样变化？

<details>
<summary>查看解答</summary>

可以。相邻波腹之间和相邻波节之间的距离都是半个波长，因此 $`L=n\lambda/2`$ 仍然成立。空间因子为余弦时，两端都可以是波腹。

</details>

> [图 16.32](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-32>). 两种布置都在杆上呈现一个波长。支座都位于波节处。图 (a) 的两端是波节，图 (b) 的两端是波腹。

> [图 16.33](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance#figure-16-33>). 在波形上，既有相同位移又有相同斜率的最近两点之间的距离等于一个波长。

图 16.32(a) 中的杆既可以按 $`\lambda=2L`$ 的模式振动，也可以按图示的 $`\lambda=L`$ 模式振动。图 16.32(b) 中，$`L/4`$ 和 $`3L/4`$ 处的支座要求这些位置也必须是波节。这就排除了 $`\lambda=2L`$ 的模式，因为该模式在杆内只有 $`L/2`$ 处有一个波节。即使不处于共振状态，杆也可以振动，但在相同激励下振幅通常较小。

在 StringLab 中还可以比较一端固定、另一端自由的情形。固定端是波节，自由端是波腹，因此弦长必须是四分之一波长的奇数倍，即 $`L=(2n-1)\lambda/4`$。允许的频率是 $`v/(4L)`$ 的奇数倍。

## 其他系统中的共振

长笛等乐器中的空气柱会发生共振。工程师也可以利用共振诊断机器振动。他们记录声音并用傅里叶分析找出突出频峰，再将这些频率与各零件的固有频率比较，以确定振动来源。改变零件的尺寸或材料，可以改变其共振频率。

地震引起的振动如果接近建筑物或大跨度屋顶的固有频率，可能会放大结构的振动。反射地震波在某些地点相互加强，在另一些地点相互抵消，因此相距不远的地方也可能有不同的震动强度。

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 驻波与共振](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

ClassTodo 改编，重写了解释和图注，采用以下许可协议发布： [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/zh-hans/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
