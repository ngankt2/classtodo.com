# Pendulums

Compare simple, physical and torsional pendulums and use their periods to measure physical quantities.

## Learning objectives

- Identify the forces on a simple pendulum and relate its period and frequency to length and gravity.
- Find the period of a physical or torsional pendulum from its moment of inertia and restoring torque.

## The simple pendulum

A pendulum clock uses the regular swing of a weight to mark time. In the simple model, a point mass m hangs from a light, inextensible string of length L. We neglect air drag and friction at the pivot.

> [Figure 15.20](<https://classtodo.com/science/pendulums#figure-15-20>). The tangential component of gravity pulls the bob back toward the lowest point.

The bob feels weight and string tension. Tension points along the string and contributes no torque about the pivot. If $`\theta`$ is measured from vertical, the arc displacement is $`s=L\theta`$ and the tangential component of weight is $`-mg\sin\theta`$.

```math
\begin{aligned}\tau &= -mgL\sin\theta \\ I &= mL^2 \\ \frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} &= -\frac{g}{L}\sin\theta\end{aligned}
```

At small angles, $`\sin\theta\approx\theta`$ when $`\theta`$ is in radians. The discrepancy is about one percent near 15°. Then the equation becomes the same kind as for a spring. The mass cancels even in the exact ideal equation, but the period only becomes nearly independent of amplitude in the small-angle regime.

```math
\frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} \approx -\frac{g}{L}\theta\tag{15.17}
```

```math
\omega = \sqrt{\frac{g}{L}}\tag{15.18}
```

```math
T = 2\pi\sqrt{\frac{L}{g}}\tag{15.19}
```

```math
f = \frac{1}{T} = \frac{1}{2\pi}\sqrt{\frac{g}{L}}
```

Longer pendulums swing more slowly. Stronger gravity shortens the period. A clockmaker can tune the period by changing the length, and a precisely measured length and period can be used to estimate g.

### Example 15.3 · Measure gravity using a pendulum

A pendulum of length 0.75000 m oscillates with a small amplitude and period 1.7357 s. Estimate local g.

1. Square $`T=2\pi\sqrt{\frac{L}{g}}`$ and rearrange to get $`g=\frac{4\pi^2 L}{T^2}`$.
2. Insert the measured length and period: $`g=\frac{4\pi^2\,(0.75000\,\mathrm{m})}{(1.7357\,\mathrm{s})^2}\approx9.8281\,\mathrm{m/s^2}`$. Local gravity can differ from the rounded value 9.8 m/s². For a measurement at this precision, keep the release angle near or below 0.5° so the small-angle approximation introduces very little error.

### Check your understanding 15.4

Two ideal pendulums hang from the same ceiling with their bobs 2 cm above the floor. The masses are 10 and 100 kg and both are released from 12°. How do their motions compare?

<details>
<summary>Show solution</summary>

Treating both bobs as points, the lengths and starting angles are the same. Their angle-versus-time curves and periods match. The heavier bob has proportionally greater tension and energy.

</details>

## The physical pendulum

A swinging rigid object need not have all its mass at a single point. Let d be the distance from the pivot to the center of mass and I the moment of inertia about the pivot. Gravity acts at the center of mass and creates torque $`-mgd\sin\theta`$.

> [Figure 15.21](<https://classtodo.com/science/pendulums#figure-15-21>). Gravity produces a torque about the pivot through the center of mass.

```math
\begin{aligned}I\frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} &\approx -mgd\theta \\ \theta(t) &= \Theta\cos(\omega t + \phi)\end{aligned}
```

```math
\omega = \sqrt{\frac{mgd}{I}}\tag{15.20}
```

```math
T = 2\pi\sqrt{\frac{I}{mgd}}\tag{15.21}
```

The amplitude $`\Theta`$ and phase $`\phi`$ describe how the object was set in motion. If all the mass is concentrated a distance L from the pivot, $`I=mL^2`$ and $`d=L`$, giving the simple-pendulum formula.

### Example 15.4 · Tune a pendulum to a building’s sway

Model a counterweight as a uniform 100-metric-ton beam pivoted at one end. The building has a sway mode at 0.50 Hz. What beam length gives that natural frequency in the simplified model?

> [Illustration](<https://classtodo.com/science/pendulums#figure-example-15-4>). The physical pendulum serves as a simplified model of a tuned mass damper.

1. $`T=\frac{1}{0.50\,\mathrm{Hz}}=2.0\,\mathrm{s}`$. For a beam of length L, $`d=L/2`$. The parallel-axis theorem gives $`I=\frac{mL^2}{12}+m\left(\frac{L}{2}\right)^2=\frac{mL^2}{3}`$.
2. Then $`T=2\pi\sqrt{\frac{2L}{3g}}`$, and $`L=\frac{3gT^2}{8\pi^2}\approx1.49\,\mathrm m`$. The mass cancels from the period but influences how strongly the damper couples to the structure.
3. A tuned damper uses relative motion and energy dissipation to reduce a building’s response. The calculation gives the model’s tuning length.

## The torsional pendulum

Suspend a rigid body on a wire and twist it about the wire. Over a small range the wire exerts a torque proportional to the angle, with torsion constant $`\kappa`$. The torque points back toward the untwisted position.

> [Figure 15.22](<https://classtodo.com/science/pendulums#figure-15-22>). Twisting the wire creates a restoring torque.

```math
\begin{aligned}\tau &= -\kappa\theta \\ I\frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} &= -\kappa\theta\end{aligned}
```

```math
T = 2\pi\sqrt{\frac{I}{\kappa}}\tag{15.22}
```

The units are kg·m² for I and N·m per radian for $`\kappa`$. With radians dimensionless, $`\sqrt{\frac{I}{\kappa}}`$ is measured in seconds. A stiffer wire means a shorter period when inertia is fixed.

### Example 15.5 · Find the torsion constant of a wire

A 0.30 m uniform rod of mass 4.00 kg hangs horizontally from its center. Twist it by 10° and release it. The period is 0.50 s. Find $`\kappa`$.

> [Figure 15.23](<https://classtodo.com/science/pendulums#figure-15-23>). Integrate the distance squared over the rod to find its moment of inertia.

1. The linear density is $`\lambda=\frac{m}{L}`$. Integrating $`x^2\lambda\,\mathrm{d}x`$ from $`-L/2`$ to $`+L/2`$ gives $`I=\frac{mL^2}{12}=0.030\,\mathrm{kg\cdot m^2}`$.
2. Rearrange the period expression: $`\kappa=I\left(\frac{2\pi}{T}\right)^2\approx4.74\,\mathrm{N\cdot m/rad}`$. OpenStax reports 4.73 N·m with its rounding.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.4 Pendulums](<https://openstax.org/books/university-physics-volume-1/pages/15-4-pendulums>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/pendulums>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
