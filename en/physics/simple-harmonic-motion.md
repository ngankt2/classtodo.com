# Simple Harmonic Motion

Describe a mass on a spring using period, frequency and phase.

## Learning objectives

- Relate period, frequency and angular frequency.
- Recognize a linear restoring force and explain what phase means.
- Write the equations for a mass oscillating on a horizontal or vertical spring.

## Period and frequency

A guitar string and a playground swing both move back and forth around equilibrium. A full cycle returns to the same position with the same direction of motion. Repetition at equal time intervals makes the motion periodic.

> [Figure 15.2](<https://classtodo.com/science/simple-harmonic-motion#figure-15-2>). A plucked string vibrates and sets the surrounding air in motion, producing sound. Photo credit: Yutaka Tsutano.

The period T is the time for one cycle. Frequency f counts cycles per unit time. In SI, T is in seconds and f in hertz (1 Hz is one cycle per second). Shorter cycles mean higher frequency.

```math
f = \frac{1}{T}\tag{15.1}
```

### Example 15.1 · Find the frequency of an ultrasound wave

An ultrasound imaging device oscillates with a period of 0.400 μs. What frequency does it produce?

1. Convert the period to seconds: $`T=0.400\times10^{-6}\,\mathrm{s}`$. Invert it to get $`f=2.50\times10^6\,\mathrm{Hz}=2.50\,\mathrm{MHz}`$.
2. This is well above the approximate human hearing range of 20 Hz to 20 kHz. Such waves can be used for noninvasive imaging, including prenatal scans.

## What makes the motion harmonic?

In simple harmonic motion, acceleration always points toward equilibrium and is proportional in magnitude to the distance from it. On an ideal horizontal spring, Hooke’s law gives the restoring force. The amplitude A is the largest distance from equilibrium, measured here in meters.

```math
\begin{aligned}F_{\mathrm{s}} &= -kx \\ a &= -\frac{k}{m}x\end{aligned}
```

> [Figure 15.3](<https://classtodo.com/science/simple-harmonic-motion#figure-15-3>). On either side, the spring pulls or pushes the block toward equilibrium.

Force and acceleration vanish at $`x=0`$, although a moving block is fastest there. It comes momentarily to rest at each turning point $`x=\pm A`$. The ideal period depends on the mass m and stiffness k. A stiffer diving board bounces faster, while a heavier rider generally makes the oscillation slower. The amplitude alone does not change the period in the ideal model.

> [Figure 15.4](<https://classtodo.com/science/simple-harmonic-motion#figure-15-4>). The unstretched spring marks the horizontal system’s equilibrium.

## Position, velocity, acceleration and phase

Pull the block to +A and release it at $`t=0`$. A cosine begins at a maximum and repeats after its argument advances by $`2\pi`$, so take $`\omega=\frac{2\pi}{T}=2\pi f`$. Between $`t=0`$ and $`\frac{3T}{2}`$, the block repeats a cycle and then travels once more to the opposite extreme.

> [Figure 15.5](<https://classtodo.com/science/simple-harmonic-motion#figure-15-5>). After release, the block repeatedly crosses the center with its greatest speed.

> [Figure 15.6](<https://classtodo.com/science/simple-harmonic-motion#figure-15-6>). The time from one positive peak to the next is one period.

```math
\begin{aligned}x(t) &= A\cos\!\left(\frac{2\pi t}{T}\right) \\ &= A\cos(\omega t)\end{aligned}\tag{15.2}
```

If the timer starts at another point, add an initial phase $`\phi`$ measured in radians. The initial conditions are $`x(0)=A\cos\phi`$ and $`v(0)=-A\omega\sin\phi`$. Positive $`\phi`$ shifts the cosine toward earlier times. Sine represents the same family of motions with a different phase.

> [Figure 15.7](<https://classtodo.com/science/simple-harmonic-motion#figure-15-7>). The measurements start at a point other than a turning point, so the cosine needs a phase offset.

> [Figure 15.8](<https://classtodo.com/science/simple-harmonic-motion#figure-15-8>). Adding a positive phase to the argument shifts the curve left.

Differentiate x to find v, then differentiate v to get a. Acceleration reverses the sign of position. The speed reaches its maximum at equilibrium, and the magnitude of acceleration reaches its maximum at the turning points.

```math
x(t) = A\cos(\omega t + \phi)\tag{15.3}
```

```math
v(t) = -A\omega\sin(\omega t + \phi)\tag{15.4}
```

```math
a(t) = -A\omega^2\cos(\omega t + \phi)\tag{15.5}
```

```math
x_{\max} = A\tag{15.6}
```

```math
v_{\max} = A\omega\tag{15.7}
```

```math
a_{\max} = A\omega^2\tag{15.8}
```

### Example 15.2 · Write the equations for a spring-mounted block

A 2.00 kg block is attached to a 32.00 N/m spring and released from $`x=+0.02\,\mathrm{m}`$ on a frictionless track. Its period is 1.57 s. Write its displacement, velocity and acceleration.

1. The starting point is the positive extreme, so $`A=0.02\,\mathrm{m}`$, $`\phi=0`$ and $`\omega=\frac{2\pi}{1.57\,\mathrm{s}}\approx4.00\,\mathrm{rad/s}`$.
2. With t in seconds, $`x=0.02\cos(4.00t)\,\mathrm{m}`$, $`v=-0.08\sin(4.00t)\,\mathrm{m/s}`$ and $`a=-0.32\cos(4.00t)\,\mathrm{m/s^2}`$.

## The mass–spring period

Newton’s second law and Hooke’s law give $`\frac{\mathrm{d}^2x}{\mathrm{d}t^2}=-\frac{k}{m}x`$. The cosine solution has $`\frac{\mathrm{d}^2x}{\mathrm{d}t^2}=-\omega^2x`$. Matching the coefficients gives expressions for angular frequency, period and ordinary frequency.

```math
\omega = \sqrt{\frac{k}{m}}\tag{15.9}
```

```math
T = 2\pi\sqrt{\frac{m}{k}}\tag{15.10}
```

```math
f = \frac{1}{2\pi}\sqrt{\frac{k}{m}}\tag{15.11}
```

## A vertical spring

> [Figure 15.9](<https://classtodo.com/science/simple-harmonic-motion#figure-15-9>). Weight stretches the spring and fixes a new equilibrium location.

A hanging mass stretches the spring by $`\frac{mg}{k}`$ at equilibrium. Measuring y upward from that new equilibrium, the spring force is $`mg-ky`$ while weight is $`-mg`$. The net force is therefore $`-ky`$. Gravity shifts the equilibrium but leaves the natural frequency and period unchanged for this ideal spring.

> [Figure 15.10](<https://classtodo.com/science/simple-harmonic-motion#figure-15-10>). Velocity peaks in magnitude at the equilibrium crossing. Acceleration is opposite to displacement.

The same sine and cosine equations apply with y in place of x. Which curve starts at a maximum, a minimum or zero depends on where and how the object is released.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.1 Simple Harmonic Motion](<https://openstax.org/books/university-physics-volume-1/pages/15-1-simple-harmonic-motion>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/simple-harmonic-motion>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
