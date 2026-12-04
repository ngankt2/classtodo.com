# Standing Waves and Resonance

Find nodes, antinodes, and resonant frequencies on a string, then test your predictions in StringLab.

## Learning objectives

- Explain how two traveling waves produce a stationary pattern.
- Locate nodes and antinodes and calculate the normal modes of a stretched string.
- Recognize standing waves and resonance in rods, instruments, and structures.

## How standing waves form

A standing wave has positions that stay still even while the medium elsewhere oscillates. It can form when two waves of equal amplitude and frequency travel in opposite directions in the same medium. On a string, the second wave can be the reflection of the first.

Resonance occurs when periodic driving is close to a natural frequency of the system. A timely push on a swing gives a larger swing, and a driver on a string can similarly build a large standing-wave response. Vibrations can also make stationary patterns on a liquid surface, as Figure 16.25 illustrates.

> [Figure 16.25](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-25>). Vibrations from a box fan produce standing waves on a bowl of milk. Reflected lamplight makes the pattern visible. Photograph by David Chelton, hosted by OpenStax.

> [Figure 16.26](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-26>). Red travels left, blue travels right, and black shows their sum. At 0 and half a period the waves reinforce. At one quarter and three quarters of a period, the waves cancel.

The two waves in Figure 16.26 travel along the $`x`$-axis. Let $`A`$ be the amplitude of each wave, $`k=2\pi/\lambda`$ the wave number, and $`\omega=2\pi/T`$ the angular frequency for period $`T`$. The minus sign in the time term gives motion toward positive $`x`$, while the plus sign gives motion toward negative $`x`$.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Apply the identity $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. The two terms containing $`\cos(kx)\sin(\omega t)`$ cancel. The other two add.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

In Equation 16.14, the sine factor determines how the amplitude varies with position. The time factor makes adjacent loops oscillate in opposite phase. The waves reinforce at $`t=nT/2`$ for $`n=0,1,2,\ldots`$. At $`t=T/4,\,3T/4,\,5T/4,\ldots`$ the string crosses equilibrium everywhere at that instant.

## Nodes and antinodes

A node has zero displacement for all time. To find the nodes, set $`\sin(kx)=0`$, so $`kx=n\pi`$. An antinode is halfway between neighboring nodes, where $`\lvert\sin(kx)\rvert=1`$. Its displacement varies between $`-2A`$ and $`2A`$ when each traveling wave has amplitude $`A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Figure 16.27](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-27>). Red dots are nodes, separated by half a wavelength. Blue dots are antinodes, a quarter wavelength from the nearest node.

Figure 16.27 shows nodes at $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ and antinodes at $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. The wave patterns change shape over time while these positions stay fixed.

## Normal modes of a stretched string

On a plucked string, pulses reflect at the two fixed ends. In the experiment in Figure 16.28, a vibrator drives the string instead. The pulley provides a fixed boundary on the far side. A nearly stationary driver end approximates a second node. The string between them has length $`L`$ and uniform linear mass density $`\mu`$.

> [Figure 16.28](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-28>). The hanging mass supplies the tension. The vibrating span has length L and uniform linear mass density. Each end of the span is treated as a node.

If the pulley is frictionless and the hanging mass is at rest, the tension $`F_T`$ equals $`mg`$. The speed follows Equation 16.7 of the textbook.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Two fixed ends require a node at each end. Therefore an integer number of half-wavelengths must fit along the string. For one loop, $`\lambda_1=2L`$ and $`f_1=v/(2L)`$. Two loops give $`\lambda_2=L`$ and $`f_2=2f_1`$. Three and four loops have wavelengths $`2L/3`$ and $`L/2`$, with frequencies $`3f_1`$ and $`4f_1`$.

> [Figure 16.29](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-29>). The first four normal modes fit one through four half-wavelengths along the same string. The drawings use equal amplitudes to make the shapes easy to compare.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

The normal modes are the allowed standing-wave shapes. Their frequencies are the natural frequencies. $`f_1`$ is the fundamental or first harmonic. Higher modes are overtones. The second harmonic is the first overtone, and the third harmonic is the second overtone.

## Calculate the first three resonances

### Example 16.7 · Standing waves on a string

A vibrator drives a string with $`L=2.00\,\mathrm{m}`$ and $`\mu=0.006\,\mathrm{kg/m}`$. A $`2.00\,\mathrm{kg}`$ mass hangs from the string over an ideal pulley. Find the wave speed, sketch the first three modes with their wavelengths, and calculate the three drive frequencies.

> [Figure 16.30](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-30>). An adjustable vibrator drives the string in Example 16.7. The hanging mass sets the tension.

1. Use the hanging weight to find the tension and calculate the wave speed.
2. Start with one half-wavelength between the nodes. Add another half-wavelength for each higher mode. Figure 16.31 shows why a quarter-wavelength would violate the fixed boundary.
3. Use $`f=v/\lambda`$ for each mode.

> [Figure 16.31](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-31>). The left pattern has a node at each fixed end. The right pattern would require an antinode at the right attachment.

### Solution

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

> [Illustration](<https://classtodo.com/science/standing-waves-and-resonance#figure-first-three-modes>). Solution diagram for Example 16.7. The string fits one, two or three half-wavelengths.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

The example changes the driver frequency while keeping the tension and wave speed fixed. With a fixed drive frequency, changing the hanging mass changes the wave speed and can bring a different mode into resonance.

## What changes with the boundary conditions?

### Check your understanding 16.7

Equations 16.15 and 16.16 were derived with nodes at both ends. Do they also give the nonzero frequencies when both ends are antinodes? What changes in the shapes?

<details>
<summary>Show solution</summary>

Yes. Adjacent antinodes are separated by half a wavelength, just as adjacent nodes are, so $`L=n\lambda/2`$ still holds. A cosine-shaped spatial factor places antinodes at both ends.

</details>

> [Figure 16.32](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-32>). Both arrangements shown have one wavelength along the bar. The supports sit at nodes. The ends are nodes in (a) and antinodes in (b).

> [Figure 16.33](<https://classtodo.com/science/standing-waves-and-resonance#figure-16-33>). A wavelength runs between the nearest points at which both the displacement and the slope repeat.

The bar in Figure 16.32(a) can support the mode with $`\lambda=2L`$ as well as the illustrated mode with $`\lambda=L`$. In Figure 16.32(b), supports at $`L/4`$ and $`3L/4`$ require additional nodes. They exclude the $`\lambda=2L`$ mode, which would have a single interior node at $`L/2`$. Away from resonance, the bar can still vibrate, usually with smaller amplitude under the same drive.

StringLab also lets you compare one fixed end and one free end. A node at one end and an antinode at the other require an odd number of quarter-wavelengths, so $`L=(2n-1)\lambda/4`$. The allowed frequencies are odd multiples of $`v/(4L)`$.

## Resonance beyond strings

Air columns in instruments such as flutes can resonate. Engineers can also use resonance to diagnose machinery. They record the sound and use Fourier analysis to find frequencies with strong peaks. Comparing those peaks with a part’s natural frequencies can help identify the vibration. Changing the part’s size or material can shift its resonant frequencies.

Earthquake shaking can drive a building or a long-span roof near a natural frequency and amplify its motion. Reflected seismic waves may reinforce at some locations and cancel at others, so shaking can vary even over short distances.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Standing Waves and Resonance](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
