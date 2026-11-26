# Precession of a Gyroscope

Use torque and angular momentum to explain why a spinning gyroscope precesses instead of falling over.

## Learning objectives

- Describe the physical processes underlying the phenomenon of precession.
- Calculate the precessional angular velocity of a gyroscope.

## What a gyroscope is

A gyroscope is a spinning disk whose axis of rotation is free to take any orientation (Figure 11.19). While the disk spins, the direction of its spin axis does not depend on the orientation of the body that encloses it. The body or vehicle carrying the gyroscope can be moved from place to place, and the spin axis keeps pointing the same way.

> [Figure 11.19](<https://classtodo.com/science/precession-of-a-gyroscope#figure-11-19>). A gyroscope: a spinning disk whose axis is free to point in any direction.

This makes gyroscopes very useful for navigation, especially where a magnetic compass cannot be used: in piloted and unpiloted spacecraft, intercontinental ballistic missiles, unmanned aerial vehicles, and satellites such as the Hubble Space Telescope.

## Why a spinning top precesses

We illustrate precession with a top. Place a top on a flat surface near Earth, tilted from the vertical. If it is not spinning, it falls over: gravity acting at its center of mass produces a torque $`\vec{r}\times M\vec{g}`$ about the contact point (Figure 11.20(a)). If the top is spinning about its own axis, it does not topple under this torque. Instead it precesses about the vertical, as in Figure 11.20(b). The torque on the center of mass is what supplies the change in angular momentum.

> [Figure 11.20](<https://classtodo.com/science/precession-of-a-gyroscope#figure-11-20>). (a) A top that is not spinning feels the torque r × Mg and falls over. (b) A top spinning about its axis OO′ does not fall but precesses about the z-axis.

Figure 11.21 shows the forces on a spinning top. The torque is perpendicular to the angular momentum vector, so according to $`d\vec{L}=\vec{\tau}\,dt`$ it changes the direction of $`\vec{L}`$ but not its magnitude. Because the torque is always horizontal and perpendicular to $`\vec{L}`$, the top precesses around a vertical axis. If the top is not spinning, it gains angular momentum in the direction of the torque and rotates about a horizontal axis, falling over just as we would expect.

> [Figure 11.21](<https://classtodo.com/science/precession-of-a-gyroscope#figure-11-21>). Gravity at the center of mass gives a torque τ perpendicular to L. The direction of L changes but not its magnitude, so the top precesses about the z-axis.

## Feeling precession with a bicycle wheel

You can experience this yourself by holding a spinning bicycle wheel and trying to turn it about an axis perpendicular to its spin axis. In Figure 11.22, the person lifts with her right hand and pushes down with her left, applying forces perpendicular to the spin axis. This creates a torque pointing straight toward her, and the change in angular momentum $`\Delta\vec{L}`$ points the same way. Adding $`\Delta\vec{L}`$ to $`\vec{L}`$ gives a new angular momentum turned toward her, so instead of tilting as she intends, the wheel axis swings to her left, perpendicular to the forces she exerts.

> [Figure 11.22](<https://classtodo.com/science/precession-of-a-gyroscope#figure-11-22>). (a) Lifting with the right hand and pushing down with the left makes a torque toward the person, and ΔL points the same way. (b) Adding ΔL to L turns the angular momentum toward her, so the wheel swings perpendicular to the forces she applies.

We all know how easily a bicycle tips over when we sit on it at rest. When we ride at a good pace, tipping it over means changing the angular momentum vectors of the spinning wheels.

### Gyroscope precession video

Watch the video on gyroscope precession for a complete demonstration of a precessing bicycle wheel.

Open the activity

Try the same thing with a spinning disk inside a box, such as a Blu-ray player. Moving the box in a straight line in any direction is easy, but rotating it about an axis perpendicular to the disk’s spin axis is hard: that rotation puts a torque on the box, which makes the angular momentum of the spinning disk precess.

## Precessional angular velocity

We can now calculate the precession rate of the top in Figure 11.21. The weight $`Mg`$ acts at the center of mass, a distance $`r`$ from the pivot along an axis tilted by $`\theta`$ from the vertical, so the magnitude of the torque is

```math
\tau = rMg\sin\theta
```

Thus, in a time $`dt`$ the angular momentum changes by

```math
dL = rMg\sin\theta\,dt
```

The tip of $`\vec{L}`$ moves on a horizontal circle of radius $`L\sin\theta`$. The angle the top precesses through in time $`dt`$ is therefore

```math
d\phi = \frac{dL}{L\sin\theta} = \frac{rMg\sin\theta}{L\sin\theta}\,dt = \frac{rMg}{L}\,dt
```

The precessional angular velocity is $`\omega_P = \frac{d\phi}{dt}`$, so $`\omega_P = \frac{rMg}{L}`$. Since $`L = I\omega`$, where $`\omega`$ is the spin angular velocity of the disk,

```math
\omega_P = \frac{rMg}{I\omega}\tag{11.12}
```

In this derivation we assumed $`\omega_P \ll \omega`$: the precessional angular velocity is much smaller than the angular velocity of the gyroscope disk. Precession adds a small component to the angular momentum along the z-axis. It shows up as a slight bobbing up and down while the gyroscope precesses, called nutation.

Earth itself acts like a gigantic gyroscope. Its angular momentum lies along its axis, which currently points at Polaris, the North Star. But Earth precesses slowly, about once every 26,000 years, because the Sun and the Moon exert a torque on its nonspherical shape.

### Example 11.10 · Period of precession

A gyroscope spins with its tip on the ground, with negligible frictional resistance. The disk has mass 0.3 kg and spins at 20 rev/s. Its center of mass is 5.0 cm from the pivot and the radius of the disk is 5.0 cm. What is the precessional period of the gyroscope?

1. Strategy: use Equation 11.12 to find the precessional angular velocity, then the period of precession.
2. Moment of inertia of the disk: $`I=\frac{1}{2}mr^2=\frac{1}{2}(0.30\,\mathrm{kg})(0.05\,\mathrm{m})^2=3.75\times10^{-4}\,\mathrm{kg\cdot m^2}`$.
3. Spin angular velocity: $`\omega = 20.0\,\mathrm{rev/s} = 20.0(2\pi)\,\mathrm{rad/s} = 125.66\,\mathrm{rad/s}`$.
4. Substitute into Equation 11.12: $`\omega_P=\frac{rMg}{I\omega}=\frac{(0.05\,\mathrm{m})(0.3\,\mathrm{kg})(9.8\,\mathrm{m/s^2})}{(3.75\times10^{-4}\,\mathrm{kg\cdot m^2})(125.66\,\mathrm{rad/s})}=3.12\,\mathrm{rad/s}`$.
5. Precessional period: $`T_P=\frac{2\pi}{3.12\,\mathrm{rad/s}}=2.0\,\mathrm{s}`$.
6. Significance: the precessional angular velocity, 3.12 rad/s or about 0.5 rev/s, is much smaller than the 20 rev/s spin of the disk. Precession therefore adds no large component to the angular momentum, and Equation 11.12 is a good approximation here.

### Check your understanding 11.5

A top has a precession frequency of 5.0 rad/s on Earth. What is its precession frequency on the Moon?

<details>
<summary>Show solution</summary>

The Moon’s gravity is 1/6 of Earth’s. Equation 11.12 shows the precession frequency is directly proportional to g, while the mass, moment of inertia and spin rate stay the same. So $`\omega_P(\text{Moon})=\frac{1}{6}\omega_P(\text{Earth})=\frac{1}{6}(5.0\,\mathrm{rad/s})=0.83\,\mathrm{rad/s}`$.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §11.4 Precession of a Gyroscope](<https://openstax.org/books/university-physics-volume-1/pages/11-4-precession-of-a-gyroscope>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/precession-of-a-gyroscope>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
