# Damped Oscillations

Compare underdamping, critical damping and overdamping.

## Learning objectives

- Describe the motion and energy loss of a damped oscillator.
- Write the damped equation and predict which of the three regimes applies.
- Connect free damping to the driven, damped equation in the next lesson.

## Why real oscillators lose energy

A plucked string eventually goes quiet. A swing slows when nobody pushes it. Air drag, internal friction and sound transfer energy out of the motion. Sometimes this is useful, as when car dampers stop the suspension from bouncing after a bump.

> [Figure 15.24](<https://classtodo.com/science/damped-oscillations#figure-15-24>). Periodic pushes replace some of the energy lost to damping. Photo credit: Bob Mical.

Put a mass on a spring in a viscous liquid. Let x measure displacement from static equilibrium, so constant forces such as weight have already set the origin. At low speeds, model drag as $`-bv`$, with damping coefficient $`b>0`$. The spring supplies $`-kx`$.

> [Figure 15.25](<https://classtodo.com/science/damped-oscillations#figure-15-25>). The liquid exerts drag opposing the motion, reducing each successive peak.

```math
m\frac{\mathrm{d}^2x}{\mathrm{d}t^2} + b\frac{\mathrm{d}x}{\mathrm{d}t} + kx = 0\tag{15.23}
```

The drag power is $`-bv^2`$, so mechanical energy decreases as the system converts it to other forms, usually heat. A continuing periodic drive can replace lost energy, which is the subject of the next lesson.

## Read the decaying oscillation

With weak enough damping, x is a cosine multiplied by a decreasing exponential. The phase $`\phi`$ and envelope scale $`A_0`$ come from the initial displacement and velocity. The envelope shrinks on a time scale $`\frac{2m}{b}`$.

```math
x(t) = A_0 e^{-\frac{bt}{2m}}\cos(\omega t + \phi)\tag{15.24}
```

> [Figure 15.26](<https://classtodo.com/science/damped-oscillations#figure-15-26>). The time between peaks is constant in the linear underdamped model.

Substituting the first and second derivatives into the motion equation gives the damped angular frequency. Its undamped counterpart is $`\omega_0`$. The damped period is $`\frac{2\pi}{\omega}`$, which is constant in this model but increases as b increases.

```math
\omega_0 = \sqrt{\frac{k}{m}}\tag{15.25}
```

```math
\omega = \sqrt{\omega_0^2 - \left(\frac{b}{2m}\right)^2}\tag{15.26}
```

## Three damping regimes

The sign of $`b^2-4mk`$ determines the type of response. If $`b<2\sqrt{mk}`$, the system is underdamped: it still crosses equilibrium repeatedly, with smaller successive peaks. At $`b=2\sqrt{mk}`$ it is critically damped. For the released system shown, this gives the quickest return to equilibrium without oscillation. If $`b>2\sqrt{mk}`$, the system is overdamped and returns more slowly without oscillating.

> [Figure 15.27](<https://classtodo.com/science/damped-oscillations#figure-15-27>). Critical damping can return a released oscillator to equilibrium quickly without repeated crossings.

Critical damping is a useful design target when a mechanism should settle quickly. For example, an initially settled system subject to a sudden constant force can approach its new equilibrium without overshoot.

### Check your understanding 15.5

Why are completely undamped oscillations unusual?

<details>
<summary>Show solution</summary>

Real oscillators interact with their surroundings. Drag, friction and radiation such as sound remove mechanical energy, even when the loss per cycle is small.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.5 Damped Oscillations](<https://openstax.org/books/university-physics-volume-1/pages/15-5-damped-oscillations>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/damped-oscillations>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
