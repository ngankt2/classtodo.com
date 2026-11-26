# Energy in Simple Harmonic Motion

Follow the exchange of kinetic and potential energy and examine stable equilibrium.

## Learning objectives

- Track kinetic and potential energy in a frictionless mass–spring system.
- Distinguish stable and unstable equilibrium on a potential-energy graph.

## How the spring stores and releases energy

Stretching or compressing a spring takes work. If there is no loss to heating or sound, this work is stored as elastic potential energy. The force is conservative, so its work between two positions equals minus the change in potential energy.

```math
\begin{aligned}W &= \int_{x_i}^{x_f} F_x\,\mathrm{d}x \\ &= \int_{x_i}^{x_f} (-kx)\,\mathrm{d}x = -\Delta U \\ U(x) &= \tfrac12 kx^2\end{aligned}
```

An ideal block and spring exchange kinetic energy $`K=\tfrac12 mv^2`$ and elastic potential energy $`U=\tfrac12 kx^2`$. Release from +A: U is largest, K is zero and the spring accelerates the block toward the center. At $`T/4`$ it crosses the center at $`v=-A\omega`$. At $`T/2`$ it reaches −A and stops momentarily before returning.

> [Figure 15.11](<https://classtodo.com/science/energy-in-simple-harmonic-motion#figure-15-11>). Elastic energy is greatest at either end. Kinetic energy is greatest at the center.

If the initial phase is zero, U follows $`\cos^2(\omega t)`$ and K follows $`\sin^2(\omega t)`$. They each repeat after half of the displacement period, and their sum stays constant at $`\tfrac12 kA^2`$.

> [Figure 15.12](<https://classtodo.com/science/energy-in-simple-harmonic-motion#figure-15-12>). Kinetic and potential energy trade places while total energy stays flat.

## Equilibrium on a potential-energy graph

Read the force from the graph as $`F=-\frac{\mathrm{d}U}{\mathrm{d}x}`$. The bottom of the spring’s parabolic well is stable: a small displacement makes the force point back toward the bottom. With a fixed total energy, turning points occur at $`U=E`$, and the gap $`E-U`$ is kinetic energy.

> [Figure 15.13](<https://classtodo.com/science/energy-in-simple-harmonic-motion#figure-15-13>). Where potential meets total energy, kinetic energy is zero and the direction reverses.

A marble in an upright bowl returns toward the bottom. On top of an inverted bowl it rolls away after a small disturbance. Even a stationary point that restores motion on only one side is unstable to perturbations on the other side.

> [Figure 15.14](<https://classtodo.com/science/energy-in-simple-harmonic-motion#figure-15-14>). Only the first point restores the object after a small displacement in either direction.

> [Figure 15.15](<https://classtodo.com/science/energy-in-simple-harmonic-motion#figure-15-15>). Reading the negative slope tells which way the force points on each side.

## Why atoms can oscillate like springs

Two neutral atoms can attract at intermediate separation and repel strongly at short separation. A model of this van der Waals interaction is the Lennard–Jones 12–6 potential. The parameters ε and σ depend on the pair of atoms.

```math
U(r) = 4\varepsilon\!\left[\left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^6\right]
```

> [Figure 15.16](<https://classtodo.com/science/energy-in-simple-harmonic-motion#figure-15-16>). Close to the minimum, two atoms can vibrate about their equilibrium separation.

The well is asymmetric: compression raises energy rapidly, while the attraction becomes weaker at long range. With enough energy the atoms can separate. Close to the minimum, expanding in powers of the displacement gives $`U\approx U_{\min}+\tfrac12 k_{\mathrm{eff}}(x-x_{\min})^2`$, where $`k_{\mathrm{eff}}`$ is the curvature at the minimum. The leading force is then approximately linear, just like a spring.

```math
\begin{gathered}(1+x)^n = 1 + nx \\ {}+ \frac{n(n-1)}{2!}x^2 \\ {}+ \frac{n(n-1)(n-2)}{3!}x^3 + \cdots\end{gathered}
```

## Find speed from energy conservation

```math
E = \tfrac12 kx^2 + \tfrac12 mv^2 = \tfrac12 kA^2\tag{15.12}
```

```math
|v| = \sqrt{\frac{k}{m}\left(A^2 - x^2\right)}\tag{15.13}
```

The energy equation gives speed, while direction determines the sign of velocity. Speed is zero at the ends and largest at $`x=0`$. Doubling amplitude multiplies the total energy by four.

### Check your understanding 15.1

Why can a stiff ruler snap back with more energy than a loose spring displaced by the same distance?

<details>
<summary>Show solution</summary>

Within the elastic model, the larger stiffness produces a greater restoring force and stores more energy, $`U=\tfrac12 kx^2`$, for the same displacement.

</details>

### Check your understanding 15.2

How could you reduce the maximum speed of a simple harmonic oscillator?

<details>
<summary>Show solution</summary>

Since $`v_{\max}=A\sqrt{\frac{k}{m}}`$, you can reduce A, use a smaller k or increase m while keeping the other quantities fixed.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.2 Energy in Simple Harmonic Motion](<https://openstax.org/books/university-physics-volume-1/pages/15-2-energy-in-simple-harmonic-motion>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/energy-in-simple-harmonic-motion>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
