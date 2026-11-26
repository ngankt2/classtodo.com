# Forced Oscillations

Explain how a periodic driving force, damping and resonance set the response of an oscillator.

## Learning objectives

- Write the equation for an oscillator driven by a periodic force.
- Explain resonance and predict how frequency and damping affect the steady amplitude.
- Read a resonance curve and describe the meaning of bandwidth and Q.

## Put energy into an oscillator periodically

Lift a piano’s dampers and sound a note nearby. A string tuned to that note can start to vibrate because pressure waves exert a periodic force. The natural frequency belongs to the free, undamped oscillator. The driving frequency belongs to the external source and can be different.

> [Figure 15.28](<https://classtodo.com/science/forced-oscillations#figure-15-28>). With the dampers lifted, a sung note can excite a string tuned to that note. Photo credit: Matt Billings.

A ball on an elastic cord gives a similar demonstration. A slowly moving hand makes the ball follow the support, with little added bouncing. Near the natural frequency, successive movements can reinforce the swing. At very high frequencies, inertia leaves the ball with little displacement.

> [Figure 15.29](<https://classtodo.com/science/forced-oscillations#figure-15-29>). Moving the support close to the natural frequency gives a larger response.

## From the equation of motion to steady response

A variable-speed motor can drive a mass–spring setup in a viscous liquid. Represent the periodic force by $`F_0\sin(\omega t)`$, with $`F_0`$ its amplitude and $`\omega`$ its angular frequency. Spring force and drag are on the other side of the force balance.

> [Figure 15.30](<https://classtodo.com/science/forced-oscillations#figure-15-30>). Changing the motor speed changes the frequency of the driving force.

```math
\begin{gathered}m\frac{\mathrm{d}^2x}{\mathrm{d}t^2} + b\frac{\mathrm{d}x}{\mathrm{d}t} + kx \\ = F_0\sin(\omega t)\end{gathered}\tag{15.27}
```

Initially, the motion includes a transient determined by the starting conditions. With damping, the transient dies out. The steady response has the driving frequency and a phase shift relative to the force. Substituting this form into the differential equation and matching sine and cosine terms gives its amplitude.

```math
x(t) = A\cos(\omega t + \phi)\tag{15.28}
```

```math
\begin{aligned}A &= \frac{F_0}{\sqrt{m^2(\omega^2 - \omega_0^2)^2 + b^2\omega^2}} \\ \omega_0 &= \sqrt{\frac{k}{m}}\end{aligned}\tag{15.29}
```

At very low frequency, the displacement tends to the static value $`\frac{F_0}{k}`$. At high frequency, the amplitude falls as inertia dominates. At $`\omega=\omega_0`$ the formula gives $`A=\frac{F_0}{b\omega_0}`$. For weak damping the displacement peak is near $`\omega_0`$; minimizing the denominator puts it at $`\sqrt{\omega_0^2-\frac{b^2}{2m^2}}`$ when that quantity is real and positive.

## Resonance, bandwidth and applications

> [Figure 15.31](<https://classtodo.com/science/forced-oscillations#figure-15-31>). Weaker damping gives a taller and narrower resonance peak.

Small, well-timed pushes can build a large swing. The same principle makes weak driving near resonance produce a large response. With damping the steady state balances power supplied and lost. With no damping and exact resonance, the ideal model grows over time and has no finite steady amplitude.

Less damping raises and narrows the peak. The quality factor Q describes frequency selectivity. Figure 15.32 illustrates a width measured at half the amplitude. For the standard half-power bandwidth $`\Delta\omega`$, measured at $`1/\sqrt{2}`$ of the peak amplitude in the weakly damped case, $`Q\approx\frac{\omega_0}{\Delta\omega}\approx\frac{m\omega_0}{b}`$. The two bandwidth conventions give different widths.

> [Figure 15.32](<https://classtodo.com/science/forced-oscillations#figure-15-32>). The plot illustrates bandwidth. The level used to measure the width must be specified.

A radio uses a tuned resistor–inductor–capacitor circuit to select a station. MRI excites nuclei, commonly hydrogen nuclei, with radio-frequency waves, often on the order of 100 MHz depending on the magnetic field. Both rely on a strong response within a selected frequency range.

> [Figure 15.33](<https://classtodo.com/science/forced-oscillations#figure-15-33>). Pedestrians adjusted their steps to the bridge’s sway and could reinforce it. Added dampers reduced the motion. Photo credit: Adrian Pingstone / Wikimedia Commons.

The London Millennium Footbridge swayed laterally when pedestrians adjusted their steps to its motion. That synchronization reinforced the sway. The bridge closed for roughly two years, and added damping helped suppress the motion.

### Check your understanding 15.6

How can a singer’s sustained note make a glass vibrate strongly enough to break?

<details>
<summary>Show solution</summary>

A note near a natural vibration mode of the glass transfers energy efficiently. If the sound adds energy faster than damping removes it, the vibration grows. The glass can fail if the stress exceeds its strength.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.6 Forced Oscillations](<https://openstax.org/books/university-physics-volume-1/pages/15-6-forced-oscillations>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/forced-oscillations>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
