# Rolling Motion

Link linear and angular motion for a wheel that rolls with or without slipping, then use energy to compare rolling objects.

## Learning objectives

- Describe the physics of rolling motion without slipping.
- Relate the linear variables to the angular variables of an object rolling without slipping.
- Find the linear and angular accelerations in rolling motion with and without slipping.
- Calculate the static friction force needed for rolling without slipping.
- Use energy conservation to analyze rolling motion.

## Chapter 11: Angular momentum

> [Figure 11.1](<https://classtodo.com/science/rolling-motion#figure-11-1>). The spinning main blades keep the helicopter aloft. Angular momentum conservation would turn the body the other way, but the tail rotor’s thrust holds it steady.

Angular momentum is the rotational counterpart of linear momentum. Every massive object that rotates about an axis carries angular momentum: spinning flywheels, planets, stars, hurricanes, tornadoes and whirlpools are all examples.

The helicopter in the opening photo shows the idea. Its lift blades spin about a vertical axis through the body and carry angular momentum. To conserve angular momentum, the body tends to turn the opposite way. The small tail rotor pushes back against that turning and keeps the aircraft steady. Conservation of angular momentum is treated later in this chapter.

Most of the chapter explores the angular momentum of rigid bodies such as a spinning top, of point particles and of systems of particles. To complete the picture, it starts with rolling motion, which builds on the rotation concepts of the previous chapter.

## Rolling motion without slipping

Rolling combines rotation with translation, and we see it every day: car wheels on a highway, a plane’s wheels touching down on a runway, a robotic explorer’s wheels on another planet. Understanding the forces and torques in rolling matters in many practical situations. For the moments of inertia of common shapes, refer to Figure 10.20 in the chapter on fixed-axis rotation; it is useful for other rotation problems as well.

People have watched wheels roll without slipping since the wheel was invented. Consider a car’s tires on the road. If the driver floors the accelerator so the tires spin while the car does not move forward, there must be kinetic friction between the tires and the road. If the driver presses gently and the car moves forward, the tires roll without slipping. Surprisingly, the bottom of each tire is then at rest relative to the ground, so the friction between tire and road is static friction.

In Figure 11.2 the bicycle moves while the rider stays upright. Although the tires are rolling, their bottoms flatten slightly, do not slip, and stay at rest relative to the road for a measurable time. That can only happen if there is static friction between tire and road.

> [Figure 11.2](<https://classtodo.com/science/rolling-motion#figure-11-2>). (a) The tires do not slip: the slightly flattened bottom of each tire rests on the road for a measurable time. (b) The top of a rolling wheel is blurred by motion, while its bottom is momentarily at rest. Credit a: modification of work by Nelson Lourenço; credit b: modification of work by Colin Rose.

To analyze rolling without slipping, first express the velocity and acceleration of the wheel’s center of mass in terms of the angular variables of its rotation (Figure 11.3). In (a), static friction keeps the wheel from slipping. In (b), the contact point P is at rest relative to the surface. Relative to the center of mass, P moves with velocity $`-R\omega\,\hat{i}`$, where R is the wheel’s radius and $`\omega`$ its angular velocity about its axis.

> [Figure 11.3](<https://classtodo.com/science/rolling-motion#figure-11-3>). (a) A force F pulls the wheel; static friction, |f\_s| ≤ μ\_s N, keeps it from slipping. (b) Center-of-mass velocity and acceleration with ω = v\_CM/R and α = a\_CM/R; P is at rest on the surface. (c) In the CM frame, P moves at −Rω î.

The velocity of P relative to the surface is its velocity relative to the center of mass plus the velocity of the center of mass relative to the surface:

```math
\vec{v}_P = -R\omega\,\hat{i} + v_{\text{CM}}\,\hat{i}
```

Because P is at rest relative to the surface, $`v_P=0`$, which gives

```math
v_{\text{CM}} = R\omega\tag{11.1}
```

The speed of the wheel’s center of mass is its radius times its angular velocity: the linear variable on the left corresponds to the angular variable on the right. Differentiating Equation 11.1 with respect to time, with R constant and $`\alpha=\frac{d\omega}{dt}`$, gives the same correspondence for acceleration:

```math
a_{\text{CM}} = R\alpha\tag{11.2}
```

The distance traveled also follows from angular variables (Figure 11.4). As the wheel rolls from A to B, its rim lays down onto the ground exactly the distance the center of mass moves, $`d_{\text{CM}}`$. That length of rim is the arc length $`R\theta`$. Equating the two distances gives

```math
d_{\text{CM}} = R\theta\tag{11.3}
```

> [Figure 11.4](<https://classtodo.com/science/rolling-motion#figure-11-4>). As the wheel rolls, the arc Rθ from A to B lays onto the ground, equal to the distance d\_CM moved by the center of mass.

1. Problem-solving approach used in Example 11.1: draw a sketch and a free-body diagram, and choose axes with x down the incline and y perpendicular to it.
2. Identify the forces: the normal force, gravity and friction.
3. Write Newton’s second law in x and y, and Newton’s second law for rotation about the center of mass; then solve for the acceleration and the friction force.

### Example 11.1 · Rolling down an inclined plane

A solid cylinder of mass m and radius r starts from rest and rolls down an inclined plane without slipping. (a) What is its acceleration? (b) What condition must the coefficient of static friction $`\mu_{\text{s}}`$ satisfy so the cylinder does not slip?

> [Figure 11.5](<https://classtodo.com/science/rolling-motion#figure-11-5>). A solid cylinder rolls from rest down an incline without slipping. With x down the slope and y perpendicular to it, the forces are the normal force, static friction and the components of mg. Friction makes the cylinder roll instead of slide.

1. Strategy: sketch the situation and draw the free-body diagram (Figure 11.5), with x down the incline and y perpendicular to it. The forces are the normal force, gravity and static friction. Apply Newton’s laws in x and y and Newton’s law for rotation, then solve for the acceleration and the friction force.
2. (a) There is just enough friction to keep the cylinder from slipping, so $`f_{\text{s}}\le\mu_{\text{s}}N`$. From $`\sum F_x=ma_x`$ and $`\sum F_y=ma_y`$: $`mg\sin\theta-f_{\text{s}}=m(a_{\text{CM}})_x`$ and $`N-mg\cos\theta=0`$. Hence $`a_{\text{CM}}=g\sin\theta-\frac{f_{\text{s}}}{m}`$.
3. To bring in the moment of inertia, use Newton’s second law for rotation about the axis through the center of mass, $`\sum\tau_{\text{CM}}=I_{\text{CM}}\alpha`$. Only friction produces a torque about that axis: $`f_{\text{s}}r=I_{\text{CM}}\alpha`$. Rolling without slipping links the two accelerations: $`(a_{\text{CM}})_x=r\alpha`$.
4. Dropping the x subscript, substitute $`f_{\text{s}}=\frac{I_{\text{CM}}\alpha}{r}=\frac{I_{\text{CM}}a_{\text{CM}}}{r^2}`$: $`a_{\text{CM}}=g\sin\theta-\frac{I_{\text{CM}}a_{\text{CM}}}{mr^2}`$, so $`a_{\text{CM}}=\frac{mg\sin\theta}{m+(I_{\text{CM}}/r^2)}`$. This result does not depend on $`\mu_{\text{s}}`$.
5. For a solid cylinder, Figure 10.20 gives $`I_{\text{CM}}=\frac{mr^2}{2}`$, so $`a_{\text{CM}}=\frac{mg\sin\theta}{m+(mr^2/2r^2)}=\frac{2}{3}g\sin\theta`$ and $`\alpha=\frac{a_{\text{CM}}}{r}=\frac{2}{3r}g\sin\theta`$.
6. (b) Without slipping, $`f_{\text{s}}\le\mu_{\text{s}}N`$. The friction force is $`f_{\text{s}}=I_{\text{CM}}\frac{\alpha}{r}=\frac{I_{\text{CM}}}{r^2}\left(\frac{mg\sin\theta}{m+(I_{\text{CM}}/r^2)}\right)=\frac{mgI_{\text{CM}}\sin\theta}{mr^2+I_{\text{CM}}}`$.
7. With $`N=mg\cos\theta`$, the no-slip condition $`\frac{mgI_{\text{CM}}\sin\theta}{mr^2+I_{\text{CM}}}\le\mu_{\text{s}}mg\cos\theta`$ becomes $`\mu_{\text{s}}\ge\frac{\tan\theta}{1+(mr^2/I_{\text{CM}})}`$. For the solid cylinder, $`\mu_{\text{s}}\ge\frac{\tan\theta}{1+(2mr^2/mr^2)}=\frac{1}{3}\tan\theta`$.
8. Significance: the linear acceleration is proportional to $`\sin\theta`$, so a steeper incline gives a larger acceleration, as expected. The angular acceleration is also proportional to $`\sin\theta`$ but inversely proportional to the radius, so a larger cylinder spins up more slowly.
9. To avoid slipping, $`\mu_{\text{s}}`$ must be at least $`\frac{1}{3}\tan\theta`$. The steeper the incline, the larger the coefficient of static friction needed to keep the cylinder from slipping.

### Check your understanding 11.1

A hollow cylinder sits on an incline at 60°. The coefficient of static friction is $`\mu_{\text{s}}=0.6`$. (a) Does the cylinder roll without slipping? (b) Will a solid cylinder roll without slipping?

<details>
<summary>Show solution</summary>

(a) No-slip requires $`\mu_{\text{s}}\ge\frac{\tan\theta}{1+(mr^2/I_{\text{CM}})}`$. For a hollow cylinder $`I_{\text{CM}}=mr^2`$, so $`\mu_{\text{s}}\ge\frac{\tan60^\circ}{1+(mr^2/mr^2)}=\frac{1}{2}\tan60^\circ=0.87`$. The given 0.6 is smaller, so the hollow cylinder slips. (b) A solid cylinder needs $`\mu_{\text{s}}\ge\frac{1}{3}\tan60^\circ=0.58`$. The value 0.6 satisfies this, so the solid cylinder does not slip.

</details>

The acceleration found in Example 11.1 is worth restating, because it is very useful for any object rolling without slipping:

```math
a_{\text{CM}} = \frac{mg\sin\theta}{m + (I_{\text{CM}}/r^2)}\tag{11.4}
```

This acceleration is smaller than that of an object sliding without rotation down a frictionless incline. Two rolling objects with different rotational inertias also have different accelerations.

## Rolling motion with slipping

When the object slips, there is no static friction; the friction is kinetic and set by the coefficient of kinetic friction (Figure 11.6). The contact point P is no longer at rest on the surface, so $`v_P\ne0`$ and $`v_{\text{CM}}-R\omega\ne0`$. Therefore $`\omega\ne\frac{v_{\text{CM}}}{R}`$ and $`\alpha\ne\frac{a_{\text{CM}}}{R}`$.

> [Figure 11.6](<https://classtodo.com/science/rolling-motion#figure-11-6>). (a) The wheel slips, so kinetic friction acts between it and the surface. (b) The simple links between linear and angular variables no longer hold.

### Example 11.2 · Rolling down an inclined plane with slipping

A solid cylinder of mass m and radius r starts from rest and rolls down an inclined plane while slipping (Figure 11.7). (a) What is its linear acceleration? (b) What is its angular acceleration about an axis through the center of mass?

> [Figure 11.7](<https://classtodo.com/science/rolling-motion#figure-11-7>). A solid cylinder rolls from rest down an incline while slipping. The free-body diagram shows the normal force, kinetic friction and the components of mg.

1. Strategy: the free-body diagram is the same as in the no-slip case, except that friction is now kinetic. Use Newton’s second law along x for the linear acceleration and Newton’s second law for rotation for the angular acceleration.
2. (a) The forces along y sum to zero, so $`N=mg\cos\theta`$ and $`f_{\text{k}}=\mu_{\text{k}}N=\mu_{\text{k}}mg\cos\theta`$. Along x, $`\sum F_x=ma_x`$ gives $`mg\sin\theta-\mu_{\text{k}}mg\cos\theta=m(a_{\text{CM}})_x`$, so $`(a_{\text{CM}})_x=g(\sin\theta-\mu_{\text{k}}\cos\theta)`$.
3. (b) Friction gives the only torque about the axis through the center of mass: $`\sum\tau_{\text{CM}}=I_{\text{CM}}\alpha`$ becomes $`f_{\text{k}}r=I_{\text{CM}}\alpha=\frac{1}{2}mr^2\alpha`$. Solving, $`\alpha=\frac{2f_{\text{k}}}{mr}=\frac{2\mu_{\text{k}}g\cos\theta}{r}`$.
4. Significance: both accelerations are written in terms of $`\mu_{\text{k}}`$. The linear acceleration is the same as for an object sliding down an incline with kinetic friction. The angular acceleration is proportional to the normal force, which depends on $`\cos\theta`$; as $`\theta\to90^\circ`$ this force goes to zero, and so does the angular acceleration.

## Conservation of mechanical energy in rolling motion

The previous chapter introduced rotational kinetic energy. A rolling object carries rotational kinetic energy and translational kinetic energy, plus potential energy if the system has it. Including gravitational potential energy, the total mechanical energy of a rolling object is

```math
E_{\text{T}} = \frac{1}{2}mv_{\text{CM}}^2 + \frac{1}{2}I_{\text{CM}}\omega^2 + mgh
```

If no nonconservative forces remove energy as heat, the total energy of an object rolling without slipping stays constant throughout the motion. Energy is not conserved when the object slips, when kinetic friction produces heat, or when the object meets air resistance.

Why is energy conserved without slipping, when static friction is a nonconservative force? Look back at Figure 11.3: the contact point P is at rest relative to the surface. Its infinitesimal displacement $`d\vec{r}`$ relative to the surface is zero, so static friction does zero work. Energy conservation can therefore be applied to rolling, with some interesting results.

### Example 11.3 · Curiosity rover

The Curiosity rover (Figure 11.8) landed on Mars on August 6, 2012. Its wheels have a radius of 25 cm. Suppose astronauts reach Mars in 2050 and find the now-inactive Curiosity on the side of a basin. While taking it apart, an astronaut loses grip on a 5 kg wheel, which rolls without slipping to the bottom of the basin 25 m below. What is its speed at the bottom?

> [Figure 11.8](<https://classtodo.com/science/rolling-motion#figure-11-8>). The Mars Science Laboratory rover Curiosity under test on June 3, 2011, in the Spacecraft Assembly Facility at NASA’s Jet Propulsion Laboratory, Pasadena, California. Credit: NASA/JPL-Caltech.

1. Strategy: use conservation of mechanical energy. At the top the wheel is at rest and has only potential energy. At the bottom that energy has become translational plus rotational kinetic energy. Rolling without slipping gives $`v_{\text{CM}}=r\omega`$. The photo suggests a hollow cylinder is a good model for the wheel.
2. Energy at the top equals energy at the bottom: $`mgh=\frac{1}{2}mv_{\text{CM}}^2+\frac{1}{2}I_{\text{CM}}\omega^2`$, with $`I_{\text{CM}}=mr^2`$, $`r=0.25\,\mathrm{m}`$ and $`h=25.0\,\mathrm{m}`$.
3. Eliminate $`\omega`$ using $`\omega=\frac{v_{\text{CM}}}{r}`$: $`mgh=\frac{1}{2}mv_{\text{CM}}^2+\frac{1}{2}mr^2\frac{v_{\text{CM}}^2}{r^2}`$, so $`gh=\frac{1}{2}v_{\text{CM}}^2+\frac{1}{2}v_{\text{CM}}^2`$ and $`v_{\text{CM}}=\sqrt{gh}`$.
4. On Mars $`g=3.71\,\mathrm{m/s^2}`$, so $`v_{\text{CM}}=\sqrt{(3.71\,\mathrm{m/s^2})(25.0\,\mathrm{m})}=9.63\,\mathrm{m/s}`$.
5. Significance: the result is fairly accurate because Mars has very little atmosphere, so air resistance removes little energy. It also assumes smooth terrain with no rocks or bumps on the way down.
6. Here the kinetic energy is split equally between translation and rotation. Among the shapes in Figure 10.20, the hollow cylinder has the largest moment of inertia for a given mass and radius. Solid wheels, modeled as solid cylinders, would put more of the energy into translation, reach a higher linear speed and arrive at the bottom sooner.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §11.1 Rolling Motion](<https://openstax.org/books/university-physics-volume-1/pages/11-1-rolling-motion>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/rolling-motion>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
