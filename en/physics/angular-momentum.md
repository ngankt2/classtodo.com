# Angular Momentum

Define the angular momentum of a particle, a system of particles and a rigid body, and relate its rate of change to torque.

## Learning objectives

- Describe the vector nature of angular momentum.
- Find the total angular momentum and torque about a chosen origin for a system of particles.
- Calculate the angular momentum of a rigid body rotating about a fixed axis.
- Calculate the torque on a rigid body rotating about a fixed axis.
- Use conservation of angular momentum to analyze objects that change their rotation rate.

## Why do things keep spinning?

Why does Earth keep spinning, and what set it spinning in the first place? Why doesn’t Earth’s gravity pull the Moon crashing into it? How can an ice skater spin faster just by pulling in her arms, without anyone exerting a torque on her?

The answers rest on angular momentum, the rotational counterpart of linear momentum. We first define it for a single particle, then extend it to a system of particles and finally to a rigid body with cylindrical symmetry.

## Angular momentum of a single particle

Figure 11.9 shows a particle at position $`\vec{r}`$ relative to an origin, with linear momentum $`\vec{p}=m\vec{v}`$. Even if the particle is not going around the origin, we can still define its angular momentum from the position vector and the linear momentum.

Angular momentum of a particle: the angular momentum $`\vec{l}`$ is the cross product of $`\vec{r}`$ and $`\vec{p}`$. It is perpendicular to the plane that contains $`\vec{r}`$ and $`\vec{p}`$.

```math
\vec{l}=\vec{r}\times\vec{p}\tag{11.5}
```

> [Figure 11.9](<https://classtodo.com/science/angular-momentum#figure-11-9>). A particle in the xy-plane at r with momentum p has angular momentum l = r × p along z, set by the right-hand rule. The lever arm r⊥ is perpendicular to p.

Making $`\vec{l}`$ perpendicular to the plane of $`\vec{r}`$ and $`\vec{p}`$ mirrors the choice made for torque, which is perpendicular to the plane of $`\vec{r}`$ and $`\vec{F}`$ (Fixed-Axis Rotation). The definition of the cross product gives the magnitude, where $`\theta`$ is the angle between $`\vec{r}`$ and $`\vec{p}`$. Angular momentum is measured in $`\mathrm{kg\cdot m^2/s}`$.

```math
l=rp\sin\theta
```

As with torque, define the lever arm $`r_\perp=r\sin\theta`$: the perpendicular distance from the line of $`\vec{p}`$ to the origin. The magnitude then becomes:

```math
l=r_\perp p=r_\perp mv
```

If $`\vec{p}`$ points along a line through the origin, then $`\theta=0`$, the lever arm is zero and so is the angular momentum. The size of the angular momentum therefore depends on which origin we choose.

Differentiating the angular momentum with respect to time leads to the torque on the particle. The term $`\vec{v}\times m\vec{v}`$ vanishes because a vector crossed with itself is zero:

```math
\frac{d\vec{l}}{dt}=\frac{d\vec{r}}{dt}\times\vec{p}+\vec{r}\times\frac{d\vec{p}}{dt}=\vec{v}\times m\vec{v}+\vec{r}\times\frac{d\vec{p}}{dt}=\vec{r}\times\frac{d\vec{p}}{dt}
```

Newton’s second law says $`d\vec{p}/dt=\sum\vec{F}`$, the net force on the particle. With the definition of net torque, the rate of change of a particle’s angular momentum equals the net torque on it:

```math
\frac{d\vec{l}}{dt}=\sum\vec{\tau}\tag{11.6}
```

Compare this with the linear form of Newton’s second law, $`d\vec{p}/dt=\sum\vec{F}`$. The strategy below is a guide for finding the angular momentum of a particle.

1. Problem-solving strategy · Angular momentum of a particle. Choose the coordinate system (origin) about which the angular momentum is calculated.
2. Write the position vector of the point particle in unit-vector notation.
3. Write the particle’s linear momentum vector in unit-vector notation.
4. Take the cross product $`\vec{l}=\vec{r}\times\vec{p}`$ and use the right-hand rule to fix the direction of the angular momentum.
5. Check whether $`\vec{l}`$ depends on time. If it does, there is a torque about the origin; find it with $`d\vec{l}/dt=\sum\vec{\tau}`$. If it does not, the net torque is zero.

### Example 11.4 · Angular momentum and torque on a meteor

A meteor entering Earth’s atmosphere (Figure 11.10) is seen by an observer on the ground before it burns up. Its position relative to the observer is $`\vec{r}=25\,\mathrm{km}\,\hat{i}+25\,\mathrm{km}\,\hat{j}`$. At that instant its linear momentum is $`\vec{p}=15.0\,\mathrm{kg}\,(-2.0\,\mathrm{km/s}\,\hat{j})`$, and it accelerates at a constant $`2.0\,\mathrm{m/s^2}`$ in the $`-\hat{j}`$ direction along a path we treat as straight. (a) What is its angular momentum about the origin, located at the observer? (b) What is the torque on the meteor about the origin?

> [Figure 11.10](<https://classtodo.com/science/angular-momentum#figure-11-10>). A ground observer sees a meteor at position r moving with momentum p.

1. Strategy: split the acceleration into components, write the velocity as a function of time with the kinematic equations, put it into the momentum and take the cross product. Since $`\vec{r}`$ and $`\vec{p}`$ lie in the xy-plane, $`\vec{l}`$ should point along z. The torque is the time derivative of $`\vec{l}`$.
2. The meteor falls at $`90.0^\circ`$ below the horizontal, so $`a_x=0`$ and $`a_y=-2.0\,\mathrm{m/s^2}`$. Then $`v_x=0`$ and $`v_y=-2.0\times10^3\,\mathrm{m/s}-(2.0\,\mathrm{m/s^2})\,t`$.
3. (a) $`\vec{l}=\vec{r}\times\vec{p}=(25.0\,\mathrm{km}\,\hat{i}+25.0\,\mathrm{km}\,\hat{j})\times15.0\,\mathrm{kg}\,(0\,\hat{i}+v_y\hat{j})=15.0\,\mathrm{kg}\,[2.50\times10^4\,\mathrm{m}\,(-2.0\times10^3\,\mathrm{m/s}-(2.0\,\mathrm{m/s^2})\,t)]\,\hat{k}`$.
4. At $`t=0`$, the instant the observer sees the meteor: $`\vec{l}_0=15.0\,\mathrm{kg}\,[2.50\times10^4\,\mathrm{m}\,(-2.0\times10^3\,\mathrm{m/s})]\,\hat{k}=7.50\times10^8\,\mathrm{kg\cdot m^2/s}\,(-\hat{k})`$.
5. (b) Differentiate $`\vec{l}(t)`$: $`d\vec{l}/dt=-15.0\,\mathrm{kg}\,(2.50\times10^4\,\mathrm{m})(2.0\,\mathrm{m/s^2})\,\hat{k}`$. Since $`d\vec{l}/dt=\sum\vec{\tau}`$, $`\sum\vec{\tau}=-7.5\times10^5\,\mathrm{N\cdot m}\,\hat{k}`$. Torque is in newton-meters, not to be confused with joules.
6. Check: the force along the path is $`\vec{F}=ma\,(-\hat{j})=15.0\,\mathrm{kg}\,(2.0\,\mathrm{m/s^2})(-\hat{j})=30.0\,\mathrm{kg\cdot m/s^2}\,(-\hat{j})`$. The lever arm is the x-component of $`\vec{r}`$, perpendicular to the force: $`\vec{r}_\perp=2.5\times10^4\,\mathrm{m}\,\hat{i}`$. So $`\sum\vec{\tau}=\vec{r}_\perp\times\vec{F}=(2.5\times10^4\,\mathrm{m}\,\hat{i})\times(-30.0\,\mathrm{kg\cdot m/s^2}\,\hat{j})=7.5\times10^5\,\mathrm{N\cdot m}\,(-\hat{k})`$.
7. Significance: as the meteor speeds up toward Earth, its position and velocity change, so $`\vec{l}=\vec{r}\times\vec{p}`$ changes with time. The torque stays constant because the lever arm and the force are constant. The example also shows that angular momentum depends on the chosen origin, and its methods carry over to systems of particles and rigid bodies.

### Check your understanding 11.2

A proton spiraling in a magnetic field moves in a circle in the plane of the page, as shown. The circle has radius 0.4 m and the proton’s speed is $`4.0\times10^6\,\mathrm{m/s}`$. What is its angular momentum about the origin?

> [Illustration](<https://classtodo.com/science/angular-momentum#figure-check-11-2>). A proton circling counterclockwise in the plane of the page.

<details>
<summary>Show solution</summary>

The figure shows that $`\vec{r}\times\vec{p}`$ points out of the page. $`\vec{l}=\vec{r}\times\vec{p}=(0.4\,\mathrm{m}\,\hat{i})\times(1.67\times10^{-27}\,\mathrm{kg}\,(4.0\times10^6\,\mathrm{m/s})\,\hat{j})=2.7\times10^{-21}\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.

</details>

## Angular momentum of a system of particles

The angular momentum of a system of particles matters in many sciences, astronomy among them. In a spiral galaxy such as the Milky Way, each star can be treated as a point particle with its own angular momentum; their vector sum is the galaxy’s total angular momentum.

For one particle, $`\vec{l}=\vec{r}\times\vec{p}`$, with $`\vec{r}`$ drawn from the origin to the particle. For N particles with position vectors $`\vec{r}_i`$ and momenta $`\vec{p}_i`$, the total angular momentum about the origin is the vector sum of the individual angular momenta:

```math
\vec{L}=\vec{l}_1+\vec{l}_2+\cdots+\vec{l}_N\tag{11.7}
```

If particle i feels a net torque $`\vec{\tau}_i`$ about the origin, differentiating Equation 11.7 gives the net torque on the system:

```math
\frac{d\vec{L}}{dt}=\sum_i\frac{d\vec{l}_i}{dt}=\sum_i\vec{\tau}_i
```

The individual torques add up to the net external torque on the system, written $`\sum\vec{\tau}`$:

```math
\frac{d\vec{L}}{dt}=\sum\vec{\tau}\tag{11.8}
```

Equation 11.8 says that the rate of change of a system’s total angular momentum equals the net external torque on it, when both are measured about the same origin. It applies to any system with net angular momentum, including rigid bodies, as the next part shows.

### Example 11.5 · Angular momentum of three particles

Using Figure 11.11, (a) find the total angular momentum of the three particles about the origin. (b) What is the rate of change of the angular momentum?

> [Figure 11.11](<https://classtodo.com/science/angular-momentum#figure-11-11>). Three particles in the xy-plane, each with its own position, velocity and force.

1. Strategy: write each particle’s position and momentum vectors, compute each angular momentum and add them as vectors. Then do the same for the torques.
2. (a) Particle 1: $`\vec{r}_1=-2.0\,\mathrm{m}\,\hat{i}+1.0\,\mathrm{m}\,\hat{j}`$, $`\vec{p}_1=2.0\,\mathrm{kg}\,(4.0\,\mathrm{m/s}\,\hat{j})=8.0\,\mathrm{kg\cdot m/s}\,\hat{j}`$, so $`\vec{l}_1=\vec{r}_1\times\vec{p}_1=-16.0\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
3. Particle 2: $`\vec{r}_2=4.0\,\mathrm{m}\,\hat{i}+1.0\,\mathrm{m}\,\hat{j}`$, $`\vec{p}_2=4.0\,\mathrm{kg}\,(5.0\,\mathrm{m/s}\,\hat{i})=20.0\,\mathrm{kg\cdot m/s}\,\hat{i}`$, so $`\vec{l}_2=\vec{r}_2\times\vec{p}_2=-20.0\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
4. Particle 3: $`\vec{r}_3=2.0\,\mathrm{m}\,\hat{i}-2.0\,\mathrm{m}\,\hat{j}`$, $`\vec{p}_3=1.0\,\mathrm{kg}\,(3.0\,\mathrm{m/s}\,\hat{i})=3.0\,\mathrm{kg\cdot m/s}\,\hat{i}`$, so $`\vec{l}_3=\vec{r}_3\times\vec{p}_3=6.0\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
5. Add them: $`\vec{l}_T=\vec{l}_1+\vec{l}_2+\vec{l}_3=-30\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
6. (b) Lever arms, forces and torques: $`\vec{r}_{1\perp}=1.0\,\mathrm{m}\,\hat{j}`$, $`\vec{F}_1=-6.0\,\mathrm{N}\,\hat{i}`$, $`\vec{\tau}_1=6.0\,\mathrm{N\cdot m}\,\hat{k}`$; $`\vec{r}_{2\perp}=4.0\,\mathrm{m}\,\hat{i}`$, $`\vec{F}_2=10.0\,\mathrm{N}\,\hat{j}`$, $`\vec{\tau}_2=40.0\,\mathrm{N\cdot m}\,\hat{k}`$; $`\vec{r}_{3\perp}=2.0\,\mathrm{m}\,\hat{i}`$, $`\vec{F}_3=-8.0\,\mathrm{N}\,\hat{j}`$, $`\vec{\tau}_3=-16.0\,\mathrm{N\cdot m}\,\hat{k}`$.
7. Therefore $`d\vec{L}/dt=\sum_i\vec{\tau}_i=\vec{\tau}_1+\vec{\tau}_2+\vec{\tau}_3=30\,\mathrm{N\cdot m}\,\hat{k}`$.
8. Significance: angular momentum and torque of a system obey superposition. Take care to use the position vectors $`\vec{r}_i`$ for the angular momenta but the lever arms $`\vec{r}_{i\perp}`$ for the torques; they are completely different quantities.

## Angular momentum of a rigid body

Extending from one particle to many, we now find the angular momentum of a rigid body. Planets carry angular momentum from their spin and their orbits; in engineering, anything rotating about an axis, such as flywheels, propellers and engine parts, carries angular momentum, and designers must know it.

Model the rigid body as many small mass segments $`\Delta m_i`$. In Figure 11.12 the body is constrained to rotate about the z-axis with angular velocity $`\omega`$, so every segment moves in a circle about that axis with the same $`\omega`$. In part (a), segment $`\Delta m_i`$ has position vector $`\vec{r}_i`$ from the origin and radius $`R_i`$ from the z-axis; its tangential speed is $`v_i=R_i\omega`$. Because $`\vec{v}_i`$ and $`\vec{r}_i`$ are perpendicular, the segment’s angular momentum has magnitude:

```math
l_i=r_i\,(\Delta m_i\,v_i)\sin 90^\circ
```

> [Figure 11.12](<https://classtodo.com/science/angular-momentum#figure-11-12>). (a) A body symmetric about the z-axis rotates about it; segment Δmᵢ at rᵢ makes angle θᵢ with the axis and moves in a circle. (b) Its angular momentum lᵢ and the component (lᵢ)z along the axis.

By the right-hand rule, $`\vec{l}_i`$ points as in part (b). Summed over all segments, the angular momenta have components along and perpendicular to the rotation axis. Because the body is cylindrically symmetric, the perpendicular component of each segment is cancelled by that of an identical segment on the opposite side. Only the component along the axis survives. From part (b) it is:

```math
\begin{aligned}(l_i)_z &= l_i\sin\theta_i=(r_i\,\Delta m_i\,v_i)\sin\theta_i \\ &= (r_i\sin\theta_i)(\Delta m_i\,v_i)=R_i\,\Delta m_i\,v_i\end{aligned}
```

The net angular momentum of the rigid body along the rotation axis is then:

```math
L=\sum_i(l_i)_z=\sum_i R_i\,\Delta m_i\,v_i=\sum_i R_i\,\Delta m_i\,(R_i\omega)=\omega\sum_i\Delta m_i\,R_i^2
```

The sum $`\sum_i\Delta m_i R_i^2`$ is just the moment of inertia I of the body about the rotation axis. For a thin hoop turning about an axis perpendicular to its plane, every $`R_i`$ equals R, so the sum is $`R^2\sum_i\Delta m_i=mR^2`$, the thin-hoop moment of inertia from Figure 10.20. So a rigid body rotating with angular velocity $`\omega`$ about an axis has angular momentum along that axis of magnitude:

```math
L=I\omega\tag{11.9}
```

This is the rotational analog of $`p=mv`$. The angular momentum vector lies along the rotation axis, in the direction given by the right-hand rule.

### Example 11.6 · Angular momentum of a robot arm

A robot arm on a Mars rover like Curiosity (Figure 11.8) is 1.0 m long and has forceps at its free end to pick up rocks. The arm has mass 2.0 kg and the forceps 1.0 kg (Figure 11.13). Starting from rest, the arm and forceps reach $`\omega=0.1\pi\,\mathrm{rad/s}`$ in 0.1 s. The arm rotates down and picks up a 1.5-kg Mars rock. The rotation axis is where the arm joins the rover. (a) What is the arm’s angular momentum alone about the axis after 0.1 s, once it stops accelerating? (b) What is its angular momentum while holding the rock and rotating upward? (c) Without a rock, what torque acts about the joint while the arm accelerates from rest to its final angular velocity?

> [Figure 11.13](<https://classtodo.com/science/angular-momentum#figure-11-13>). A rover’s robot arm swings down and picks up a Mars rock. Credit: modification of work by NASA/JPL-Caltech.

1. Strategy: use Equation 11.9 in each configuration. Rotating downward, the right-hand rule puts $`\vec{L}`$ out of the page (the +z direction); rotating upward, into the page (−z). The total moment of inertia is the sum of the parts: the arm is a solid rod about one end, and the forceps and rock are point masses 1 m from the axis. For (c), use Newton’s second law for rotation.
2. Moments of inertia: arm $`I_\mathrm{R}=\frac{1}{3}m_\mathrm{R}r^2=\frac{1}{3}(2.00\,\mathrm{kg})(1.00\,\mathrm{m})^2=\frac{2}{3}\,\mathrm{kg\cdot m^2}`$; forceps $`I_\mathrm{F}=m_\mathrm{F}r^2=(1.0\,\mathrm{kg})(1.0\,\mathrm{m})^2=1.0\,\mathrm{kg\cdot m^2}`$; rock $`I_\mathrm{MR}=m_\mathrm{MR}r^2=(1.5\,\mathrm{kg})(1.0\,\mathrm{m})^2=1.5\,\mathrm{kg\cdot m^2}`$.
3. (a) Without the rock, $`I_\text{Total}=I_\mathrm{R}+I_\mathrm{F}=1.67\,\mathrm{kg\cdot m^2}`$, so $`L=I\omega=1.67\,\mathrm{kg\cdot m^2}\,(0.1\pi\,\mathrm{rad/s})=0.17\pi\,\mathrm{kg\cdot m^2/s}`$. The arm turns counterclockwise, so $`\vec{L}`$ points out of the page, along $`\hat{k}`$.
4. (b) Including the rock, $`I_\text{Total}=I_\mathrm{R}+I_\mathrm{F}+I_\mathrm{MR}=3.17\,\mathrm{kg\cdot m^2}`$, so $`L=I\omega=3.17\,\mathrm{kg\cdot m^2}\,(0.1\pi\,\mathrm{rad/s})=0.32\pi\,\mathrm{kg\cdot m^2/s}`$. The arm now turns clockwise, so $`\vec{L}`$ points into the page, along $`-\hat{k}`$.
5. (c) Use Equation 11.8, $`d\vec{L}/dt=\sum\vec{\tau}`$. With $`L=I\omega`$ and both vectors along the axis, drop the vector notation: $`\frac{dL}{dt}=\frac{d(I\omega)}{dt}=I\frac{d\omega}{dt}=I\alpha=\sum\tau`$, which is Newton’s second law for rotation.
6. $`\alpha=\frac{0.1\pi\,\mathrm{rad/s}}{0.1\,\mathrm{s}}=\pi\,\mathrm{rad/s^2}`$, so $`\sum\tau=I\alpha=1.67\,\mathrm{kg\cdot m^2}\,(\pi\,\mathrm{rad/s^2})=1.67\pi\,\mathrm{N\cdot m}`$.
7. Significance: the angular momentum in (a) is smaller than in (b) because the moment of inertia in (b) is larger while the angular velocity is the same.

### Check your understanding 11.3

Which has more angular momentum: a solid sphere of mass m spinning at constant angular frequency $`\omega_0`$ about the z-axis, or a solid cylinder of the same mass spinning at the same rate about the z-axis?

<details>
<summary>Show solution</summary>

$`I_\text{sphere}=\frac{2}{5}mr^2`$ and $`I_\text{cylinder}=\frac{1}{2}mr^2`$. The ratio is $`\frac{L_\text{cylinder}}{L_\text{sphere}}=\frac{I_\text{cylinder}\,\omega_0}{I_\text{sphere}\,\omega_0}=\frac{\frac{1}{2}mr^2}{\frac{2}{5}mr^2}=\frac{5}{4}`$. The cylinder has 25% more angular momentum, because more of its mass lies far from the rotation axis.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §11.2 Angular Momentum](<https://openstax.org/books/university-physics-volume-1/pages/11-2-angular-momentum>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/angular-momentum>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
