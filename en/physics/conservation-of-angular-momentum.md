# Conservation of Angular Momentum

Explain why a skater spins faster when pulling in their arms and solve problems where the moment of inertia changes.

## Learning objectives

- Apply conservation of angular momentum to find the angular velocity of a rotating system whose moment of inertia changes.
- Explain how rotational kinetic energy changes when both the moment of inertia and the angular velocity of a system change.

## The law of conservation of angular momentum

So far we have studied the angular momentum of point particles and rigid bodies, and the torques that change it, using Equation 11.8, which links the net external torque to the rate of change of angular momentum. Systems governed by this equation include a freely spinning bicycle tire that slows down because friction exerts a torque on it, and Earth itself, whose rotation slows over millions of years because of frictional forces on its tidal bulges.

Now suppose the net external torque on the system is zero, $`\sum\vec{\tau}=0`$. Then Equation 11.8 turns into the law of conservation of angular momentum.

### Law of conservation of angular momentum

The angular momentum of a system of particles about a point in a fixed inertial reference frame is conserved if there is no net external torque about that point:

```math
\frac{\mathrm{d}\vec{L}}{\mathrm{d}t}=0\tag{11.10}
```

or, equivalently,

```math
\vec{L}=\vec{l}_1+\vec{l}_2+\cdots+\vec{l}_N=\text{constant}\tag{11.11}
```

It is the total angular momentum $`\vec{L}`$ that is conserved. The angular momentum of any individual particle may change, as long as the sum stays constant. The law is the rotational counterpart of the conservation of linear momentum when the net external force on a system is zero.

## The spinning skater

Figure 11.14 shows an ice skater spinning. The net torque on her is very nearly zero: there is little friction between her skates and the ice, and that friction acts very close to the pivot. Because both $`|\vec{F}|`$ and $`|\vec{r}|`$ are small, $`|\vec{\tau}|`$ is negligible, so she can spin for a long time. She can also spin faster by pulling in her arms and legs. Why? Her angular momentum is constant, so

```math
L'=L
```

or

```math
I'\omega'=I\omega,
```

where primed quantities describe the state after she has pulled in her arms and reduced her moment of inertia. Because $`I'`$ is smaller, $`\omega'`$ must be larger to keep the angular momentum constant.

> [Figure 11.14](<https://classtodo.com/science/conservation-of-angular-momentum#figure-11-14>). (a) With negligible net torque, the skater's angular momentum is conserved. (b) Pulling in her arms lowers her moment of inertia and makes her spin much faster; the work she does raises her rotational kinetic energy.

It is instructive to follow her rotational kinetic energy as she pulls her arms in. Initially it is

```math
K_{\text{Rot}}=\frac{1}{2}I\omega^2,
```

and afterward it is

```math
K'_{\text{Rot}}=\frac{1}{2}I'(\omega')^2.
```

Since $`I'\omega'=I\omega`$, we can replace $`\omega'`$ by $`\frac{I}{I'}\omega`$:

```math
K'_{\text{Rot}}=\frac{1}{2}I'(\omega')^2=\frac{1}{2}I'\left(\frac{I}{I'}\omega\right)^2=\frac{1}{2}I\omega^2\left(\frac{I}{I'}\right)=K_{\text{Rot}}\left(\frac{I}{I'}\right).
```

Her moment of inertia has decreased, $`I'<I`$, so her final rotational kinetic energy is larger. The extra energy comes from the work she does pulling her arms inward; her arms do not move along a perfect circle but spiral inward. This work raises the rotational kinetic energy while her angular momentum stays the same. Because the setting is frictionless, no energy leaves the system: if she stretched her arms back out to their original positions, she would return to her original angular velocity and her kinetic energy would return to its original value.

## Angular momentum and the solar system

The solar system is another example of conservation of angular momentum at work in the universe. It formed from a huge cloud of gas and dust that was already rotating. Gravity made the cloud contract, and as it contracted its rotation rate increased because its angular momentum was conserved (Figure 11.15).

> [Figure 11.15](<https://classtodo.com/science/conservation-of-angular-momentum#figure-11-15>). The solar system condensed from a rotating cloud of gas and dust. The planets orbit and spin in the cloud's original direction, preserving its angular momentum. Credit: modification of work by NASA.

## Applying conservation of angular momentum

The next example has applications in engineering.

### Example 11.7 · Coupled flywheels

A flywheel spins without friction at $`\omega_0=600\,\mathrm{rev/min}`$ on a frictionless vertical shaft of negligible rotational inertia. A second flywheel, initially at rest and with three times the moment of inertia of the first, is dropped onto it (Figure 11.16). Friction between the surfaces quickly brings them to the same rotation rate, after which they spin together. (a) Use conservation of angular momentum to find the angular velocity $`\omega`$ of the combination. (b) What fraction of the initial kinetic energy is lost in the coupling?

> [Figure 11.16](<https://classtodo.com/science/conservation-of-angular-momentum#figure-11-16>). Two flywheels couple and rotate as one.

1. Strategy: part (a) gives the angular velocity of the coupled system directly; part (b) uses that result to compare the initial and final kinetic energies.
2. (a) No external torque acts on the system. Friction between the wheels produces only an internal torque, which cannot change the system's angular momentum. So $`I_0\omega_0=(I_0+3I_0)\omega`$, giving $`\omega=\frac{1}{4}\omega_0=150\,\mathrm{rev/min}=15.7\,\mathrm{rad/s}`$.
3. (b) Before contact only the first flywheel rotates, so the initial kinetic energy is $`\frac{1}{2}I_0\omega_0^2`$. The final kinetic energy is $`\frac{1}{2}(4I_0)\omega^2=\frac{1}{2}(4I_0)\left(\frac{\omega_0}{4}\right)^2=\frac{1}{8}I_0\omega_0^2`$.
4. The ratio of final to initial kinetic energy is $`\frac{\frac{1}{8}I_0\omega_0^2}{\frac{1}{2}I_0\omega_0^2}=\frac{1}{4}`$, so 3/4 of the initial kinetic energy is lost in the coupling.
5. Significance: the rotational inertia of the system increased, so the angular velocity decreased, as conservation of angular momentum predicts. Here the kinetic energy decreased because energy was lost in the coupling. Contrast this with the skater in Figure 11.14, who does work to pull her arms in and so adds rotational kinetic energy.

### Check your understanding 11.4

A playground merry-go-round rotates at 4.0 rev/min. Three children jump on, increasing the moment of inertia of the merry-go-round and children by 25%. What is the new rotation rate?

<details>
<summary>Show solution</summary>

By conservation of angular momentum, $`I(4.0\,\mathrm{rev/min})=1.25I\omega_{\text{f}}`$, so $`\omega_{\text{f}}=\frac{1.0}{1.25}(4.0\,\mathrm{rev/min})=3.2\,\mathrm{rev/min}`$.

</details>

### Example 11.8 · Dismount from a high bar

An 80.0-kg gymnast dismounts from a high bar. He starts the dismount at full extension, then tucks to complete a number of revolutions before landing. When fully extended his moment of inertia can be modeled as a rod 1.8 m long; in the tuck, as a rod half that length. His rotation rate at full extension is 1.0 rev/s, and he enters the tuck when his center of mass is 3.0 m high and moving horizontally. How many revolutions can he make if he comes out of the tuck at a height of 1.8 m? See Figure 11.17.

> [Figure 11.17](<https://classtodo.com/science/conservation-of-angular-momentum#figure-11-17>). After leaving the bar, the gymnast turns several times in a tuck before landing upright.

1. Strategy: conservation of angular momentum gives his rotation rate in the tuck, and free-fall kinematics gives the time to drop from 3.0 m to 1.8 m. Because he starts moving horizontally, the free-fall equations simplify. Since the answer comes from a ratio, we can keep rates in rev/s rather than converting to rad/s.
2. Fully extended: $`I_0=\frac{1}{12}mL^2=\frac{1}{12}(80.0\,\mathrm{kg})(1.8\,\mathrm{m})^2=21.6\,\mathrm{kg\cdot m^2}`$.
3. In the tuck: $`I_{\text{f}}=\frac{1}{12}mL_{\text{f}}^2=\frac{1}{12}(80.0\,\mathrm{kg})(0.9\,\mathrm{m})^2=5.4\,\mathrm{kg\cdot m^2}`$.
4. Conservation of angular momentum: $`I_{\text{f}}\omega_{\text{f}}=I_0\omega_0\Rightarrow\omega_{\text{f}}=\frac{I_0\omega_0}{I_{\text{f}}}=\frac{(21.6\,\mathrm{kg\cdot m^2})(1.0\,\mathrm{rev/s})}{5.4\,\mathrm{kg\cdot m^2}}=4.0\,\mathrm{rev/s}`$.
5. Time in the tuck: $`t=\sqrt{\frac{2h}{g}}=\sqrt{\frac{2(3.0-1.8)\,\mathrm{m}}{9.8\,\mathrm{m/s^2}}}\approx0.5\,\mathrm{s}`$. In 0.5 s at 4.0 rev/s he can complete two revolutions.
6. Significance: the number of revolutions depends on how long he is in the air. Here he leaves the bar moving horizontally. Leaving at an angle above or below the horizontal would give him more or less time in the air, which gymnasts must take into account when planning a dismount.

### Example 11.9 · Conservation of angular momentum in a collision

A bullet of mass $`m=2.0\,\mathrm{g}`$ moves horizontally at $`500.0\,\mathrm{m/s}`$. It strikes and becomes embedded in the edge of a solid disk of mass $`M=3.2\,\mathrm{kg}`$ and radius $`R=0.5\,\mathrm{m}`$. The disk is free to rotate about its axis and is initially at rest (Figure 11.18). What is the angular velocity of the disk immediately after the bullet is embedded?

> [Figure 11.18](<https://classtodo.com/science/conservation-of-angular-momentum#figure-11-18>). A horizontally fired bullet lodges in the rim of a disk that can turn freely about its vertical axis.

1. Strategy: for the bullet–disk system, no external torque acts along the vertical axis through the disk's center, so angular momentum about that axis is conserved. Just before the collision the bullet's angular momentum about the axis is $`mvR`$ and the disk's is zero, so the system's total is $`mvR`$. This must equal the angular momentum of the disk with the embedded bullet just after impact.
2. Initial angular momentum: $`L_{\text{i}}=mvR`$.
3. Moment of inertia with the bullet embedded: $`I=mR^2+\frac{1}{2}MR^2=\left(m+\frac{M}{2}\right)R^2`$. The final angular momentum is $`L_{\text{f}}=I\omega_{\text{f}}`$.
4. Setting $`L_{\text{i}}=L_{\text{f}}`$: $`mvR=\left(m+\frac{M}{2}\right)R^2\omega_{\text{f}}`$.
5. Solving: $`\omega_{\text{f}}=\frac{mvR}{(m+M/2)R^2}=\frac{(2.0\times10^{-3}\,\mathrm{kg})(500.0\,\mathrm{m/s})}{(2.0\times10^{-3}\,\mathrm{kg}+1.6\,\mathrm{kg})(0.50\,\mathrm{m})}=1.2\,\mathrm{rad/s}`$.
6. Significance: the system contains both a point particle and a rigid body, so the angular momentum before and after the collision must be set up carefully. Just before impact, the bullet's angular momentum is taken about the disk's rotation axis.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §11.3 Conservation of Angular Momentum](<https://openstax.org/books/university-physics-volume-1/pages/11-3-conservation-of-angular-momentum>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/conservation-of-angular-momentum>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
