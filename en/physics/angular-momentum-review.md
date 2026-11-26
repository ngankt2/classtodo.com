# Angular Momentum: Chapter Review

Key terms, key equations, summary, conceptual questions and problems for rolling motion, angular momentum and gyroscopes.

## Key terms

**Angular momentum**

The rotational analog of linear momentum, found as the product of moment of inertia and angular velocity.

**Law of conservation of angular momentum**

When no external torque acts on a system, its angular momentum is conserved: the initial angular momentum equals the final angular momentum.

**Precession**

Circular motion, caused by a torque, of the axis of a spinning object around another axis.

**Rolling motion**

A combination of rotational and translational motion, with or without slipping.

## Key equations

Velocity of the center of mass of a rolling object

```math
v_{\text{CM}} = R\omega\tag{11.1}
```

Acceleration of the center of mass of a rolling object

```math
a_{\text{CM}} = R\alpha\tag{11.2}
```

Displacement of the center of mass of a rolling object

```math
d_{\text{CM}} = R\theta\tag{11.3}
```

Acceleration of an object rolling without slipping down an incline

```math
a_{\text{CM}} = \frac{mg\sin\theta}{m + I_{\text{CM}}/r^2}\tag{11.4}
```

Angular momentum of a particle

```math
\vec{l} = \vec{r} \times \vec{p}\tag{11.5}
```

The derivative of angular momentum equals the net torque

```math
\frac{\mathrm{d}\vec{l}}{\mathrm{d}t} = \sum \vec{\tau}\tag{11.6}
```

Angular momentum of a system of particles

```math
\vec{L} = \vec{l}_1 + \vec{l}_2 + \cdots + \vec{l}_N\tag{11.7}
```

For a system of particles, the derivative of angular momentum equals the net external torque

```math
\frac{\mathrm{d}\vec{L}}{\mathrm{d}t} = \sum \vec{\tau}\tag{11.8}
```

Angular momentum of a rotating rigid body

```math
L = I\omega\tag{11.9}
```

Conservation of angular momentum (no net external torque)

```math
\frac{\mathrm{d}\vec{L}}{\mathrm{d}t} = 0\tag{11.10}
```

Conservation of angular momentum for a system of particles

```math
\vec{L} = \vec{l}_1 + \vec{l}_2 + \cdots + \vec{l}_N = \text{constant}\tag{11.11}
```

Precessional angular velocity

```math
\omega_P = \frac{rMg}{I\omega}\tag{11.12}
```

## Summary

### 11.1 Rolling motion

- In rolling without slipping, static friction acts between the object and the surface. The relations $`v_{\text{CM}}=R\omega`$, $`a_{\text{CM}}=R\alpha`$ and $`d_{\text{CM}}=R\theta`$ all hold: the linear velocity, acceleration and distance of the center of mass equal the angular quantities multiplied by the object’s radius.
- In rolling with slipping, kinetic friction acts between the object and the surface. Then $`v_{\text{CM}}\ne R\omega`$, $`a_{\text{CM}}\ne R\alpha`$ and $`d_{\text{CM}}\ne R\theta`$.
- Energy conservation can be used to analyze rolling motion. Mechanical energy is conserved when an object rolls without slipping, but not when it slips, because kinetic friction turns some energy into heat.

### 11.2 Angular momentum

- The angular momentum $`\vec{l}=\vec{r}\times\vec{p}`$ of a single particle about a chosen origin is the cross product of its position vector in that coordinate system and its linear momentum.
- The angular momentum $`\vec{L}=\sum_i \vec{l}_i`$ of a system of particles about a chosen origin is the vector sum of the angular momenta of the individual particles.
- The net torque on a system about an origin equals the time derivative of its angular momentum about that origin: $`\frac{\mathrm{d}\vec{L}}{\mathrm{d}t}=\sum\vec{\tau}`$.
- A rotating rigid body has angular momentum $`L=I\omega`$ directed along the axis of rotation. Its time derivative $`\frac{\mathrm{d}L}{\mathrm{d}t}=\sum\tau`$ gives the net torque on the body, also along the axis.

### 11.3 Conservation of angular momentum

- With no external torque, the total angular momentum of a system is conserved. This is the rotational counterpart of linear momentum being conserved when the net external force is zero.
- For a rigid body whose shape changes with no net external torque, conservation of angular momentum gives $`I_f\omega_f=I_i\omega_i`$. Angular velocity is inversely proportional to moment of inertia, so if the moment of inertia decreases, the angular velocity must increase.
- Systems containing both point particles and rigid bodies can be analyzed with conservation of angular momentum, provided the angular momentum of every body is taken about the same axis.

### 11.4 Precession of a gyroscope

- A spinning gyroscope set on a pivot near Earth’s surface precesses about a vertical axis, because the torque of gravity is always horizontal and perpendicular to $`\vec{L}`$. If the gyroscope is not spinning, it gains angular momentum along the torque, rotates about a horizontal axis and falls over, as we would expect.
- The precessional angular velocity is $`\omega_P=\frac{rMg}{I\omega}`$, where r is the distance from the pivot to the gyroscope’s center of mass, M its mass, I the moment of inertia of the spinning disk and $`\omega`$ the disk’s angular velocity.

## Conceptual questions

### 11.1 Rolling motion

1. Can a round object released from rest at the top of a frictionless incline undergo rolling motion?

<details>
<summary>Show answer</summary>

No. The static friction force is zero, so nothing produces a torque about the center of mass.

</details>

2. A cylindrical can of radius R rolls across a horizontal surface without slipping. (a) After one complete revolution, how far has its center of mass moved? (b) Would this distance be greater or smaller if slipping occurred?

3. A wheel is released from the top of an incline. Is the wheel more likely to slip if the incline is steep or gently sloped?

<details>
<summary>Show answer</summary>

On a steep incline. The coefficient of static friction needed to keep the wheel rolling without slipping grows with the angle of the incline.

</details>

4. Which rolls down an inclined plane faster, a hollow cylinder or a solid sphere? Both have the same mass and radius.

5. A hollow sphere and a hollow cylinder of the same radius and mass roll up an incline without slipping, starting with the same center-of-mass speed. Which one reaches a greater height before stopping?

<details>
<summary>Show answer</summary>

The cylinder. By Equation 11.4, its acceleration along the incline is smaller in magnitude, so it travels farther before stopping.

</details>

### 11.2 Angular momentum

6. Can you assign an angular momentum to a particle without first defining a reference point?

7. For a particle traveling in a straight line, are there any points about which its angular momentum is zero? Assume the line passes through the origin.

<details>
<summary>Show answer</summary>

Yes, every point on that straight line, because the cross product of two parallel vectors is zero.

</details>

8. Under what conditions does a rigid body have angular momentum but no linear momentum?

9. A particle moving relative to a chosen origin has linear momentum. What must be true for its angular momentum about that origin to be zero?

<details>
<summary>Show answer</summary>

The particle must move along a straight line that passes through the chosen origin.

</details>

10. If you know the velocity of a particle, can you say anything about its angular momentum?

### 11.3 Conservation of angular momentum

11. What is the purpose of the small propeller at the back of a helicopter, which turns in a plane perpendicular to the large rotor?

<details>
<summary>Show answer</summary>

Without it, the helicopter body would spin in the opposite sense to the main rotor to conserve angular momentum. The tail rotor pushes with a thrust at a distance R from the aircraft’s center of mass, producing a torque that prevents this.

</details>

12. A child walks from the outer edge of a rotating merry-go-round toward its center. Does the angular velocity of the merry-go-round increase, decrease or stay the same? Explain, assuming the merry-go-round spins without friction.

13. As the rope of a tethered ball winds around a pole, what happens to the angular velocity of the ball?

<details>
<summary>Show answer</summary>

It increases, because the ball’s moment of inertia about the pole decreases as the rope shortens.

</details>

14. Suppose the polar ice sheets broke free and floated toward the equator without melting. What would happen to Earth’s angular velocity?

15. Explain why stars spin faster when they collapse.

<details>
<summary>Show answer</summary>

More of the mass ends up close to the rotation axis, which lowers the moment of inertia, so the star’s angular velocity increases.

</details>

16. Competitive divers pull in their limbs and curl up their bodies while doing flips. Just before entering the water, they fully extend their limbs to go in straight down (see below). Explain the effect of both actions on their angular velocity, and on their angular momentum.

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-16>). A diver tucks to spin fast, then stretches out to slow the rotation before entering the water.

### 11.4 Precession of a gyroscope

17. Gyroscopes in guidance systems must keep an angular momentum that never changes direction. In the vehicle they sit in a compartment isolated from the main fuselage, so changes in the fuselage’s orientation do not affect them. If the space vehicle undergoes large forces and accelerations, how can the gyroscope’s angular momentum keep a constant direction?

<details>
<summary>Show answer</summary>

Changing the direction of the angular momentum requires a torque perpendicular to it. The forces on the vehicle act on the outside of the gyroscope’s housing and exert no torque on its spinning disk.

</details>

18. Earth precesses about its vertical axis with a period of 26,000 years. Discuss whether Equation 11.12 can be used to calculate Earth’s precessional angular velocity.

## Problems

### 11.1 Rolling motion

19. What is the angular velocity of a 75.0-cm-diameter tire on a car travelling at 90.0 km/h?

<details>
<summary>Show answer</summary>

$`v_\text{CM}=R\omega\Rightarrow\omega=66.7\,\mathrm{rad/s}`$

</details>

20. A boy rides his bicycle 2.00 km. The wheels have radius 30.0 cm. Through what total angle do the tires rotate during his trip?

21. If the boy on the bicycle in the preceding problem accelerates from rest to 10.0 m/s in 10.0 s, what is the angular acceleration of the tires?

<details>
<summary>Show answer</summary>

$`\alpha=3.3\,\mathrm{rad/s^2}`$

</details>

22. Formula One race cars have 66-cm-diameter tires. If a Formula One car averages 300 km/h during a race and keeps this speed for 1.5 hours, what is the angular displacement of its wheels in revolutions?

23. A marble rolls from rest down a $`30^\circ`$ incline. (a) What is its acceleration? (b) How far does it go in 3.0 s?

<details>
<summary>Show answer</summary>

Treat the marble as a solid sphere, $`I_\text{CM}=\frac{2}{5}mr^2`$. (a) $`a_\text{CM}=3.5\,\mathrm{m/s^2}`$; (b) $`x=15.75\,\mathrm{m}`$.

</details>

24. Repeat the preceding problem with a solid cylinder in place of the marble. Explain the new result.

25. A rigid body with a circular cross-section is released from the top of a $`30^\circ`$ incline. It rolls 10.0 m to the bottom in 2.60 s. Find its moment of inertia in terms of its mass m and radius r.

<details>
<summary>Show answer</summary>

Take positive down the incline. From $`a_\text{CM}=\frac{mg\sin\theta}{m+I_\text{CM}/r^2}`$ we get $`I_\text{CM}=r^2\left[\frac{mg\sin30^\circ}{a_\text{CM}}-m\right]`$. Kinematics, $`x-x_0=v_0t+\frac{1}{2}a_\text{CM}t^2`$, gives $`a_\text{CM}=2.96\,\mathrm{m/s^2}`$, so $`I_\text{CM}=0.66\,mr^2`$.

</details>

26. A yo-yo can be modelled as a solid cylinder of mass m and radius r with a light string wrapped around its rim (see the figure). One end of the string is held fixed. If the cylinder falls while the string unwinds without slipping, what is its acceleration?

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-26>). Forces on a cylinder unwinding from a string (a yo-yo).

27. A solid cylinder of radius 10.0 cm rolls down a $`30^\circ`$ incline with slipping. The coefficient of kinetic friction is 0.400. What are the angular acceleration and the linear acceleration of the cylinder?

<details>
<summary>Show answer</summary>

$`\alpha=67.9\,\mathrm{rad/s^2}`$; $`(a_\text{CM})_x=1.5\,\mathrm{m/s^2}`$

</details>

28. A bowling ball rolls without slipping up a ramp 0.5 m high to storage. Its center of mass starts with a speed of 3.0 m/s. (a) What is its speed at the top of the ramp? (b) If the ramp is 1 m high, does the ball reach the top?

29. A 40.0-kg solid cylinder rolls across a horizontal surface at 6.0 m/s. How much work is required to stop it?

<details>
<summary>Show answer</summary>

$`W=-1080.0\,\mathrm{J}`$

</details>

30. A 40.0-kg solid sphere rolls across a horizontal surface at 6.0 m/s. How much work is required to stop it? Compare with the preceding problem.

31. A solid cylinder starts at the bottom of a $`20^\circ`$ incline with a speed of 10 m/s and rolls up. How far up the incline does it travel?

<details>
<summary>Show answer</summary>

Mechanical energy at the bottom equals mechanical energy at the top: $`\frac{1}{2}mv_0^2+\frac{1}{2}\left(\frac{1}{2}mr^2\right)\left(\frac{v_0}{r}\right)^2=mgh\Rightarrow h=\frac{1}{g}\left(\frac{1}{2}+\frac{1}{4}\right)v_0^2`$. So $`h=7.7\,\mathrm{m}`$, and the distance along the incline is 22.5 m.

</details>

32. A solid cylindrical wheel of mass M and radius R is pulled by a force $`\vec F`$ applied at its center at $`37^\circ`$ to the horizontal (see the figure). If the wheel is to roll without slipping, what is the largest possible $`|\vec F|`$? The coefficients of static and kinetic friction are $`\mu_\text{s}=0.40`$ and $`\mu_\text{k}=0.30`$.

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-32>). A wheel pulled at 37° above the horizontal.

33. A hollow cylinder rolling without slipping is given an initial speed and rolls up an incline to a vertical height of 1.0 m. A hollow sphere of the same mass and radius is given the same initial speed. How high does it roll up the incline?

<details>
<summary>Show answer</summary>

Energy conservation for each body: $`\frac{1}{2}mv_0^2+\frac{1}{2}I_\text{Cyl}\omega_0^2=mgh_\text{Cyl}`$ and $`\frac{1}{2}mv_0^2+\frac{1}{2}I_\text{Sph}\omega_0^2=mgh_\text{Sph}`$. With $`I_\text{Cyl}=mr^2`$ and $`I_\text{Sph}=\frac{2}{3}mr^2`$, $`h_\text{Cyl}=\frac{v_0^2}{g}`$ and $`h_\text{Sph}=\frac{5v_0^2}{6g}`$, so $`\frac{h_\text{Sph}}{h_\text{Cyl}}=\frac{5}{6}`$. The sphere reaches $`\frac{5}{6}(1.0\,\mathrm{m})=0.83\,\mathrm{m}`$.

</details>

### 11.2 Angular momentum

34. A 0.2-kg particle moves along the line $`y=2.0\,\mathrm{m}`$ with a speed of 5.0 m/s. What is its angular momentum about the origin?

35. A 2.0-kg bird flies over you at an altitude of 300.0 m with a horizontal speed of 20.0 m/s. The radius vector from you to the bird makes an angle $`\theta`$ with the ground, and the radius vector and the bird\\u2019s momentum lie in the xy-plane. What is the bird\\u2019s angular momentum about the point where you stand?

<details>
<summary>Show answer</summary>

The magnitude of the cross product is $`rp\sin\theta`$, and $`r\sin\theta`$ is the altitude h. The direction is perpendicular to both vectors; call it $`\hat k`$ (it lies in the plane of the ground): $`\vec L=\vec r\times\vec p=hmv\,\hat k=(300.0\,\mathrm{m})(2.0\,\mathrm{kg})(20.0\,\mathrm{m/s})\,\hat k=12\,000.0\,\mathrm{kg\cdot m^2/s}\,\hat k`$.

</details>

36. A 750.0-kg Formula One car enters a circular turn in Monaco at 220.0 km/h, moving counterclockwise about the center of the circle. Later it enters a second circular turn at 180 km/h, also counterclockwise. The first turn has radius 130.0 m and the second 100.0 m. Compare the car’s angular momenta about the center of each turn.

37. A 5.0-kg particle has position $`\vec r=(2.0\hat i-3.0\hat j)\,\mathrm{m}`$ at an instant when its velocity is $`\vec v=(3.0\hat i)\,\mathrm{m/s}`$. (a) What is its angular momentum about the origin? (b) If a force $`\vec F=5.0\hat j\,\mathrm{N}`$ acts on it at this instant, what is the torque about the origin?

<details>
<summary>Show answer</summary>

(a) $`\vec l=45.0\,\mathrm{kg\cdot m^2/s}\,\hat k`$; (b) $`\vec\tau=10.0\,\mathrm{N\cdot m}\,\hat k`$

</details>

38. Use the right-hand rule to find the directions of the angular momenta about the origin of the particles shown below. The z-axis points out of the page.

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-38>). Positions and velocities of four particles.

39. Suppose the particles in the preceding problem have masses $`m_1=0.10\,\mathrm{kg}`$, $`m_2=0.20\,\mathrm{kg}`$, $`m_3=0.30\,\mathrm{kg}`$, $`m_4=0.40\,\mathrm{kg}`$ and velocities $`\vec v_1=2.0\hat i\,\mathrm{m/s}`$, $`\vec v_2=(3.0\hat i-3.0\hat j)\,\mathrm{m/s}`$, $`\vec v_3=-1.5\hat j\,\mathrm{m/s}`$, $`\vec v_4=-4.0\hat i\,\mathrm{m/s}`$. (a) Calculate the angular momentum of each particle about the origin. (b) What is the total angular momentum of the four-particle system about the origin?

<details>
<summary>Show answer</summary>

(a) $`\vec l_1=-0.4\,\mathrm{kg\cdot m^2/s}\,\hat k`$, $`\vec l_2=\vec l_4=0`$, $`\vec l_3=1.35\,\mathrm{kg\cdot m^2/s}\,\hat k`$; (b) $`\vec L=0.95\,\mathrm{kg\cdot m^2/s}\,\hat k`$

</details>

40. Two particles of equal mass move with the same speed in opposite directions along parallel lines a distance d apart. Show that the angular momentum of this two-particle system is the same whatever reference point is used to calculate it.

41. An airplane of mass $`4.0\times10^4\,\mathrm{kg}`$ flies horizontally at an altitude of 10 km with a constant speed of 250 m/s relative to Earth. (a) What is the magnitude of its angular momentum relative to a ground observer directly below it? (b) Does the angular momentum change as the plane flies on at constant altitude?

<details>
<summary>Show answer</summary>

(a) $`L=1.0\times10^{11}\,\mathrm{kg\cdot m^2/s}`$; (b) No. The cross product involves only the perpendicular distance from the flight path to the ground, wherever the plane is along its path.

</details>

42. At one instant a 1.0-kg particle has position $`\vec r=(2.0\hat i-4.0\hat j+6.0\hat k)\,\mathrm{m}`$, velocity $`\vec v=(-1.0\hat i+4.0\hat j+1.0\hat k)\,\mathrm{m/s}`$, and the force on it is $`\vec F=(10.0\hat i+15.0\hat j)\,\mathrm{N}`$. (a) What is its angular momentum about the origin? (b) What is the torque on it about the origin? (c) What is the time rate of change of its angular momentum at this instant?

43. A particle of mass m is dropped at the point $`(-d,0)`$ and falls vertically in Earth\\u2019s gravitational field $`-g\hat j`$. (a) What is its angular momentum about the z-axis, which points out of the page as shown below? (b) Calculate the torque on the particle about the z-axis. (c) Is the torque equal to the time rate of change of the angular momentum?

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-43>). A particle released at (−d, 0) falls under gravity.

<details>
<summary>Show answer</summary>

(a) $`\vec v=-gt\,\hat j`$, $`\vec r_\perp=-d\,\hat i`$, so $`\vec l=mdgt\,\hat k`$; (b) $`\vec F=-mg\,\hat j`$, $`\sum\vec\tau=dmg\,\hat k`$; (c) yes.

</details>

44. (a) Calculate the angular momentum of Earth in its orbit around the Sun. (b) Compare it with Earth’s angular momentum about its own axis.

45. A 20-kg boulder of radius 20 cm rolls from rest down a hill 15 m high. (a) What is its angular momentum halfway down the hill? (b) At the bottom?

<details>
<summary>Show answer</summary>

(a) $`mgh=\frac{1}{2}m(r\omega)^2+\frac{1}{2}\cdot\frac{2}{5}mr^2\omega^2`$ gives $`\omega=51.2\,\mathrm{rad/s}`$ and $`L=16.4\,\mathrm{kg\cdot m^2/s}`$; (b) $`\omega=72.5\,\mathrm{rad/s}`$, $`L=23.2\,\mathrm{kg\cdot m^2/s}`$.

</details>

46. A satellite spins at 6.0 rev/s. Its main body is a sphere of radius 2.0 m and mass 10 000 kg, and two antennas, each modelled as a rod 3.0 m long with mass 10 kg, project out from the center of mass of the body. The antennas lie in the plane of rotation. What is the angular momentum of the satellite?

47. A propeller has two blades, each 3.0 m long with mass 120 kg; treat it as a single rod rotating about its center of mass. It starts from rest and speeds up at a constant rate to 1200 rpm in 30 s. (a) What is its angular momentum at $`t=10\,\mathrm{s}`$ and at $`t=20\,\mathrm{s}`$? (b) What is the torque on the propeller?

<details>
<summary>Show answer</summary>

(a) $`I=720.0\,\mathrm{kg\cdot m^2}`$, $`\alpha=4.20\,\mathrm{rad/s^2}`$. At 10 s, $`\omega=42.0\,\mathrm{rad/s}`$ and $`L=3.02\times10^4\,\mathrm{kg\cdot m^2/s}`$; at 20 s, $`\omega=84.0\,\mathrm{rad/s}`$ and $`L\approx6.05\times10^4\,\mathrm{kg\cdot m^2/s}`$. (b) $`\tau=3.03\times10^3\,\mathrm{N\cdot m}`$.

</details>

48. A pulsar is a rapidly rotating neutron star. The Crab Nebula pulsar in Taurus has a period of $`33.5\times10^{-3}\,\mathrm{s}`$, radius 10.0 km and mass $`2.8\times10^{30}\,\mathrm{kg}`$. Its period lengthens over time because emitted electromagnetic radiation carries off rotational energy without changing its radius. (a) What is the angular momentum of the pulsar? (b) If its angular velocity decreases at $`10^{-14}\,\mathrm{rad/s^2}`$, what is the torque on it?

49. The blades of a wind turbine are 30 m long and rotate at most at 20 rev/min. (a) If each blade has mass 6000 kg and the rotor has three blades, what is the angular momentum of the turbine at this rate? (b) What torque is required to bring the blades up to the maximum rate in 5 minutes?

<details>
<summary>Show answer</summary>

(a) $`L=1.131\times10^7\,\mathrm{kg\cdot m^2/s}`$; (b) $`\tau=3.77\times10^4\,\mathrm{N\cdot m}`$

</details>

50. A 3000.0-kg roller coaster must make it safely through a vertical circular loop of radius 50.0 m. Treating the coaster as a point particle and neglecting friction, what is its minimum angular momentum at the bottom of the loop?

51. A mountain bike travelling at 10.0 m/s leaves the ground on a jump. The front wheel has mass 750 g and radius 35 cm. What is the angular momentum of the spinning wheel at the moment the bike leaves the ground?

<details>
<summary>Show answer</summary>

$`\omega=28.6\,\mathrm{rad/s}\Rightarrow L=2.6\,\mathrm{kg\cdot m^2/s}`$

</details>

### 11.3 Conservation of angular momentum

52. A disk of mass 2.0 kg and radius 60 cm, with a small 0.05-kg mass attached at its edge, rotates at 2.0 rev/s. The small mass, still attached to the disk, slides slowly to the center. What is the disk’s final rotation rate?

53. The Sun has mass $`2.0\times10^{30}\,\mathrm{kg}`$, radius $`7.0\times10^5\,\mathrm{km}`$ and a rotation period of about 28 days. If it collapsed into a white dwarf of radius $`3.5\times10^3\,\mathrm{km}`$ without ejecting any mass, and both before and after it can be modelled as a uniform sphere, what would its period be?

<details>
<summary>Show answer</summary>

Set $`\frac{2}{5}M_\text{S}R_0^2\frac{2\pi}{T_0}=\frac{2}{5}M_\text{S}R_\text{f}^2\frac{2\pi}{T_\text{f}}`$. Then $`T_\text{f}=28\,\text{days}\cdot\frac{(3.5\times10^3\,\mathrm{km})^2}{(7.0\times10^5\,\mathrm{km})^2}=7.0\times10^{-4}\,\text{day}=60.5\,\mathrm{s}`$.

</details>

54. A cylinder with rotational inertia $`I_1=2.0\,\mathrm{kg\cdot m^2}`$ rotates clockwise about a vertical axis through its center at $`\omega_1=5.0\,\mathrm{rad/s}`$. A second cylinder with $`I_2=1.0\,\mathrm{kg\cdot m^2}`$ rotates counterclockwise about the same axis at $`\omega_2=8.0\,\mathrm{rad/s}`$. If the cylinders couple and share the same axis, what is the angular speed of the combination? What percentage of the original kinetic energy is lost to friction?

55. A diver leaves the high board with her body fully extended, then tucks and makes three back somersaults before hitting the water. Her moment of inertia is $`16.9\,\mathrm{kg\cdot m^2}`$ before the tuck and $`4.2\,\mathrm{kg\cdot m^2}`$ in the tuck. If the somersaults take 1.4 s, what rotation rate must she give her body as she leaves the board, before the tuck?

<details>
<summary>Show answer</summary>

$`f_\text{f}=2.1\,\mathrm{rev/s}\Rightarrow f_0=0.5\,\mathrm{rev/s}`$

</details>

56. An Earth satellite has its apogee 2500 km and its perigee 500 km above Earth’s surface. Its speed at apogee is 6260 m/s. What is its speed at perigee? Earth’s radius is 6370 km (see the figure).

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-56>). Speeds at the closest and farthest points of an elliptical orbit.

57. A Molniya orbit is a highly eccentric orbit for communication satellites that gives Scandinavia and nearby Russia long periods with the satellite in view (see the figure). A satellite in such an orbit has its apogee 40 000.0 km from Earth’s center, where its speed is 1.68 km/s. What is its speed at perigee, 200.0 km above the surface?

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-57>). A Molniya-type orbit: the satellite moves slowly near apogee and fast near perigee.

<details>
<summary>Show answer</summary>

$`r_\text{P}mv_\text{P}=r_\text{A}mv_\text{A}\Rightarrow v_\text{P}=10.2\,\mathrm{km/s}`$

</details>

58. A 20-g particle moving at 10.0 m/s collides with and sticks to the edge of a uniform solid cylinder, as shown below. The cylinder (mass 0.5 kg, radius 10 cm) is initially at rest and free to rotate about its central axis, perpendicular to the page. (a) What is the angular velocity of the system after the collision? (b) How much kinetic energy is lost in the collision?

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-58>). A particle strikes and sticks to the rim of a cylinder.

59. A 0.020-kg bug rests on the edge of a solid disk ($`M=0.10\,\mathrm{kg}`$, $`R=0.10\,\mathrm{m}`$) rotating at 10.0 rad/s in a horizontal plane about a vertical axis through its center. The bug crawls to the center. (a) What is the disk\\u2019s new angular velocity? (b) What is the change in kinetic energy of the system? (c) If the bug crawls back to the edge, what is the angular velocity then? (d) What is the new kinetic energy of the system? (e) What causes the increase and decrease in kinetic energy?

<details>
<summary>Show answer</summary>

(a) $`I_\text{disk}=5.0\times10^{-4}\,\mathrm{kg\cdot m^2}`$, $`I_\text{bug}=2.0\times10^{-4}\,\mathrm{kg\cdot m^2}`$; $`(I_\text{disk}+I_\text{bug})\omega_1=I_\text{disk}\omega_2\Rightarrow\omega_2=14.0\,\mathrm{rad/s}`$. (b) $`\Delta K=0.014\,\mathrm{J}`$. (c) $`\omega_3=10.0\,\mathrm{rad/s}`$, back to the original value. (d) $`\frac{1}{2}(I_\text{disk}+I_\text{bug})\omega_3^2=0.035\,\mathrm{J}`$, back to the original value. (e) The work done by the bug crawling on the disk.

</details>

60. A uniform rod of mass 200 g and length 100 cm can rotate in a horizontal plane about a fixed vertical axis through its center, perpendicular to its length. Two small 20-g beads sit in grooves along the rod, held by catches on opposite sides of the center, 10 cm from the axis. In this position the rod rotates at 10.0 rad/s. When the catches are released, the beads slide outward. (a) What is the rod’s angular velocity when the beads reach the ends? (b) What is it if the beads fly off the rod?

61. A merry-go-round has radius 2.0 m and moment of inertia $`300\,\mathrm{kg\cdot m^2}`$. A 50-kg boy runs tangent to the rim at 4.0 m/s and jumps on. If the merry-go-round starts at rest, what is its angular velocity after he jumps on?

<details>
<summary>Show answer</summary>

$`L_\text{i}=400.0\,\mathrm{kg\cdot m^2/s}`$, $`L_\text{f}=(500.0\,\mathrm{kg\cdot m^2})\,\omega`$, so $`\omega=0.80\,\mathrm{rad/s}`$.

</details>

62. A playground merry-go-round of mass 120 kg and radius 1.80 m rotates at 0.500 rev/s. A 22.0-kg child, initially at rest, gets on by grabbing its outer edge. What is the new angular velocity?

63. Three children ride on the edge of a 100-kg merry-go-round of radius 1.60 m spinning at 20.0 rpm. The children have masses 22.0, 28.0 and 33.0 kg. If the 28.0-kg child moves to the center, what is the new angular velocity in rpm?

<details>
<summary>Show answer</summary>

$`I_0=340.48\,\mathrm{kg\cdot m^2}`$, $`I_\text{f}=268.8\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{f}=25.33\,\mathrm{rpm}`$

</details>

64. (a) Calculate the angular momentum of an ice skater spinning at 6.00 rev/s with moment of inertia $`0.400\,\mathrm{kg\cdot m^2}`$. (b) He slows his spin by extending his arms, increasing his moment of inertia. Find his moment of inertia if his angular velocity drops to 1.25 rev/s. (c) Suppose instead he keeps his arms in and friction from the ice slows him to 3.00 rev/s in 15.0 s. What average torque was exerted?

65. Twin skaters approach each other as shown below and lock hands. (a) Each has an initial speed of 2.50 m/s relative to the ice, a mass of 70.0 kg and a center of mass 0.800 m from their locked hands. Treating each as a point mass at this radius, find their final angular velocity. (b) Compare the initial and final kinetic energies.

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-65>). Two skaters link hands and spin about their common center.

<details>
<summary>Show answer</summary>

(a) $`L=280\,\mathrm{kg\cdot m^2/s}`$, $`I_\text{f}=89.6\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{f}=3.125\,\mathrm{rad/s}`$; (b) $`K_\text{i}=437.5\,\mathrm{J}`$ and $`K_\text{f}=437.5\,\mathrm{J}`$.

</details>

66. A baseball catcher extends his arm straight up to catch a 40-m/s fastball. The ball has mass 0.145 kg; his arm is 0.5 m long with mass 4.0 kg. (a) What is the angular velocity of the arm, measured about the shoulder socket, just after the catch? (b) What torque is applied if he stops the arm’s rotation 0.3 s after the catch?

67. In 2015 in Warsaw, Olivia Oliver of Nova Scotia set the world record for the fastest spin on ice skates: 342 rev/min, beating the previous Guinness record by 34 rotations. If a skater spinning at that rate extends her arms, what is her new rotation rate? In the record spin, model her as a 45-kg rod 1.7 m tall with radius 15 cm. With arms outstretched, model 10% of her body mass as a rod 130 cm long perpendicular to the spin axis. Neglect friction.

<details>
<summary>Show answer</summary>

Moment of inertia in the record spin $`I_0=0.5\,\mathrm{kg\cdot m^2}`$; with arms out $`I_\text{f}=1.1\,\mathrm{kg\cdot m^2}`$. $`\omega_\text{f}=\frac{I_0}{I_\text{f}}\omega_0\Rightarrow f_\text{f}=155.5\,\mathrm{rev/min}`$.

</details>

68. A satellite in a geosynchronous circular orbit is 42 164.0 km from Earth’s center. A small asteroid hits it, sending it into an elliptical orbit with apogee 45 000.0 km. Assuming its angular momentum is conserved, what is its speed at apogee?

69. A gymnast does cartwheels along the floor, then launches into the air and flips in a tuck. Her moment of inertia during the cartwheels is $`13.5\,\mathrm{kg\cdot m^2}`$ and her spin rate is 0.5 rev/s. In the tuck her moment of inertia is $`3.4\,\mathrm{kg\cdot m^2}`$, and she has 2.0 s in the air. How many revolutions does she make?

<details>
<summary>Show answer</summary>

Her spin rate in the air is $`f_\text{f}=2.0\,\mathrm{rev/s}`$, so she can do four flips.

</details>

70. The centrifuge at NASA Ames Research Center has a radius of 8.8 m and can produce forces on its payload of 20 g, twenty times the force of gravity on Earth. (a) What is the angular momentum of a 20-kg payload experiencing 10 g? (b) If the drive motor in (a) were switched off and the payload lost 10 kg, what would the new spin rate be, with no friction?

71. A carnival ride has four spokes, each 15 m long and of mass 200.0 kg, attached to a central axis. A 100.0-kg pod hangs on each spoke and holds two people. The ride spins at 0.2 rev/s with two 50.0-kg children in each pod. What is the new spin rate if all the children jump off?

<details>
<summary>Show answer</summary>

With all children aboard $`I_0=2.4\times10^5\,\mathrm{kg\cdot m^2}`$; afterwards $`I_\text{f}=1.5\times10^5\,\mathrm{kg\cdot m^2}`$; $`f_\text{f}=0.3\,\mathrm{rev/s}`$.

</details>

72. An ice skater preparing for a jump spins at 0.5 rev/s with his arms extended, giving a moment of inertia of $`1.8\,\mathrm{kg\cdot m^2}`$. He launches himself at 9.0 m/s at $`45^\circ`$ to the ice. If his moment of inertia in the air is $`0.5\,\mathrm{kg\cdot m^2}`$, how many revolutions can he make while airborne?

73. A space station is a giant rotating hollow cylinder of mass $`10^6\,\mathrm{kg}`$, people included, and radius 100.00 m. It rotates at 3.30 rev/min to produce artificial gravity. If 100 people of average mass 65.00 kg spacewalk to a waiting spaceship, what is the new rotation rate once they are all off the station?

<details>
<summary>Show answer</summary>

$`I_0=1.00\times10^{10}\,\mathrm{kg\cdot m^2}`$, $`I_\text{f}=9.94\times10^9\,\mathrm{kg\cdot m^2}`$, $`f_\text{f}=3.32\,\mathrm{rev/min}`$

</details>

74. Neptune has mass $`1.0\times10^{26}\,\mathrm{kg}`$, lies $`4.5\times10^9\,\mathrm{km}`$ from the Sun and has an orbital period of 165 years. About $`4.5\times10^9`$ years ago, planetesimals in the outer primordial solar system coalesced into Neptune over hundreds of millions of years. If the primordial disk had a radius of $`10^{11}\,\mathrm{km}`$ and the matter that later became Neptune was spread evenly around its edge, what was the orbital period of the disk\\u2019s outer edge?

### 11.4 Precession of a gyroscope

75. A gyroscope has a 0.5-kg disk of radius 10 cm spinning at 40 rev/s. The disk’s center of mass is 15 cm from the pivot. What is the precession angular velocity?

<details>
<summary>Show answer</summary>

$`I=2.5\times10^{-3}\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{P}=1.17\,\mathrm{rad/s}`$

</details>

76. A gyroscope precesses at 1.0 rad/s. Its spinning disk has mass 0.4 kg and radius 30 cm, and its center of mass is 40 cm from the pivot. What is the disk’s rotation rate in rev/s?

77. Earth\\u2019s axis makes a $`23.5^\circ`$ angle with the direction perpendicular to the plane of its orbit. As shown below, the axis precesses, completing one rotation in 25 780 y. (a) Calculate the change in angular momentum in half this time. (b) What average torque produces this change? (c) If this torque came from a pair of forces acting at the most effective points on the equator, how large would each force be?

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-77>). Precession of Earth’s spin axis.

<details>
<summary>Show answer</summary>

(a) $`L_\text{Earth}=7.06\times10^{33}\,\mathrm{kg\cdot m^2/s}`$, $`\Delta L=5.63\times10^{33}\,\mathrm{kg\cdot m^2/s}`$. (b) $`\tau=1.4\times10^{22}\,\mathrm{N\cdot m}`$. (c) The two forces have equal magnitude: one points north, the other south, on opposite sides of Earth. Each is perpendicular to its lever arm to Earth\\u2019s center, so $`\tau=FR_\text{E}\sin90^\circ=FR_\text{E}`$, and both torques point the same way: $`\tau=2FR_\text{E}\Rightarrow F=1.1\times10^{15}\,\mathrm{N}`$.

</details>

## Additional problems

78. A marble rolling across the floor at 7.0 m/s starts up a plane inclined at $`30^\circ`$ to the horizontal. (a) How far along the plane does it travel before coming to rest? (b) How long does it move up the plane?

79. Repeat the preceding problem with a hollow sphere in place of the marble. Explain the new results.

<details>
<summary>Show answer</summary>

(a) $`a_\text{CM}=-\frac{3}{10}g`$; $`v^2=v_0^2+2a_\text{CM}x\Rightarrow v^2=(7.0\,\mathrm{m/s})^2-2\left(\frac{3}{10}g\right)x`$; setting $`v^2=0`$ gives $`x=8.34\,\mathrm{m}`$. (b) $`v=v_0+a_\text{CM}t\Rightarrow t=\frac{v-v_0}{a_\text{CM}}=2.38\,\mathrm{s}`$. The hollow sphere has a larger moment of inertia, so it is harder to stop than the marble (a solid sphere): it travels farther and for longer.

</details>

80. A hoop of radius 1.0 m and mass 6.0 kg rolls across a horizontal surface at 10.0 m/s. (a) How much work is required to stop it? (b) If it starts up a $`30^\circ`$ slope at 10.0 m/s, how far along the slope does it travel before stopping and rolling back down?

81. Repeat the preceding problem for a hollow sphere of the same radius, mass and initial speed. Explain the differences in the results.

<details>
<summary>Show answer</summary>

(a) $`W=-500.0\,\mathrm{J}`$. (b) $`K+U_\text{grav}=\text{constant}`$: $`500\,\mathrm{J}+0=0+(6.0\,\mathrm{kg})(9.8\,\mathrm{m/s^2})h`$, so $`h=8.5\,\mathrm{m}`$ and $`d=17.0\,\mathrm{m}`$. The hollow sphere has a smaller moment of inertia than the hoop, so less work is needed to stop it, and it rolls a shorter distance up the incline.

</details>

82. A 0.5-kg particle moves along the line $`x=5.0\,\mathrm{m}`$ at 2.0 m/s in the positive y-direction. What is its angular momentum about the origin?

83. A 4.0-kg particle moves in a circle of radius 2.0 m. Its angular momentum varies as $`l=5.0t^2`$. (a) What is the torque on it about the center at $`t=3.4\,\mathrm{s}`$? (b) What is its angular velocity at $`t=3.4\,\mathrm{s}`$?

<details>
<summary>Show answer</summary>

(a) $`\tau=34.0\,\mathrm{N\cdot m}`$; (b) $`l=mr^2\omega\Rightarrow\omega=3.6\,\mathrm{rad/s}`$

</details>

84. A proton in a cyclotron is accelerated to $`5.0\times10^6\,\mathrm{m/s}`$ in 0.01 s along a circular path. If the cyclotron\\u2019s radius is 0.5 km, (a) what is the proton\\u2019s angular momentum about the center at its maximum speed? (b) What is the torque on it about the center while it accelerates?

85. (a) What is the angular momentum of the Moon in its orbit around Earth? (b) How does it compare with the Moon’s angular momentum about its own axis? Remember that the Moon always keeps the same side toward Earth.

<details>
<summary>Show answer</summary>

(a) Average Earth\\u2013Moon distance $`d_\text{M}=3.85\times10^8\,\mathrm{m}`$; orbital period $`27.32\,\text{d}=2.36\times10^6\,\mathrm{s}`$; orbital speed $`\frac{2\pi(3.85\times10^8\,\mathrm{m})}{2.36\times10^6\,\mathrm{s}}=1.0\times10^3\,\mathrm{m/s}`$; Moon\\u2019s mass $`7.35\times10^{22}\,\mathrm{kg}`$; so $`L=2.90\times10^{34}\,\mathrm{kg\cdot m^2/s}`$. (b) Moon\\u2019s radius $`1.74\times10^6\,\mathrm{m}`$; its spin period equals its orbital period, so $`\omega=2.66\times10^{-6}\,\mathrm{rad/s}`$ and $`L=2.37\times10^{29}\,\mathrm{kg\cdot m^2/s}`$. The orbital angular momentum is $`1.22\times10^5`$ times the spin angular momentum.

</details>

86. A DVD of radius 6.0 cm and mass 20.0 g rotates at 500 rpm. What is its angular momentum?

87. A potter\\u2019s wheel spins up from rest to 10 rev/s in 15 s. The disk has mass 3.0 kg and radius 30.0 cm. What is its angular momentum at $`t=5\,\mathrm{s}`$ and at $`t=10\,\mathrm{s}`$?

<details>
<summary>Show answer</summary>

$`I=0.135\,\mathrm{kg\cdot m^2}`$, $`\alpha=4.19\,\mathrm{rad/s^2}`$, $`\omega=\omega_0+\alpha t`$. At 5 s, $`\omega=21.0\,\mathrm{rad/s}`$ and $`L=2.84\,\mathrm{kg\cdot m^2/s}`$; at 10 s, $`\omega=41.9\,\mathrm{rad/s}`$ and $`L=5.66\,\mathrm{kg\cdot m^2/s}`$.

</details>

88. You start an antique car by pushing on its crank handle with a force of 300 N for 0.250 s. The handle is 0.300 m from the pivot, and the force always gives maximum torque. What angular momentum is given to the engine?

89. A solid cylinder of mass 2.0 kg and radius 20 cm rotates counterclockwise about a vertical axis through its center at 600 rev/min. A second, identical cylinder rotates clockwise about the same axis at 900 rev/min. If they couple and rotate about the same vertical axis, what is the angular velocity of the combination?

<details>
<summary>Show answer</summary>

The rate appears on both sides of the conservation equation, so we can keep rev/min: $`L_\text{i}=-0.04\,\mathrm{kg\cdot m^2}\,(300.0\,\mathrm{rev/min})`$, $`L_\text{f}=(0.08\,\mathrm{kg\cdot m^2})\,f_\text{f}\Rightarrow f_\text{f}=-150.0\,\mathrm{rev/min}`$, that is, 150 rev/min clockwise.

</details>

90. A boy stands at the center of a platform rotating without friction at 1.0 rev/s, holding weights as far from his body as he can. The total moment of inertia of boy, platform and weights is then $`5.0\,\mathrm{kg\cdot m^2}`$. He pulls the weights in, reducing the total to $`1.5\,\mathrm{kg\cdot m^2}`$. (a) What is the platform\\u2019s final angular velocity? (b) By how much does the rotational kinetic energy increase?

91. Eight 40-kg children climb on a small merry-go-round of radius 4.0 m and moment of inertia $`1000.0\,\mathrm{kg\cdot m^2}`$, spacing themselves evenly around the outer edge and joining hands. The merry-go-round is set turning at 6.0 rev/min, and the children then walk inward, stopping 0.75 m from the axis. With negligible frictional torque, what is the new angular velocity?

<details>
<summary>Show answer</summary>

$`I_0\omega_0=I_\text{f}\omega_\text{f}`$ with $`I_0=6120.0\,\mathrm{kg\cdot m^2}`$ and $`I_\text{f}=1180.0\,\mathrm{kg\cdot m^2}`$, so $`\omega_\text{f}=31.1\,\mathrm{rev/min}`$.

</details>

92. A thin 150-g meter stick rotates at 240 rev/min about an axis perpendicular to its length. What is its angular momentum if the axis (a) passes through the center of the stick? (b) passes through one end?

93. A spherical satellite of mass 20 000 kg and radius 5.0 m spins at 8.0 rev/s about an axis through its center of mass. Two antennas then deploy in the plane of rotation, extending from the center of mass; each is a rod of mass 200.0 kg and length 7.0 m. What is the new rotation rate?

<details>
<summary>Show answer</summary>

$`L_\text{i}=1.00\times10^7\,\mathrm{kg\cdot m^2/s}`$, $`I_\text{f}=2.025\times10^5\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{f}=7.86\,\mathrm{rev/s}`$

</details>

94. A top has moment of inertia $`3.2\times10^{-4}\,\mathrm{kg\cdot m^2}`$, and its center of mass is 4.0 cm from the pivot. If it spins at 20.0 rev/s while precessing, how many revolutions does it precess in 10.0 s?

## Challenge problems

95. The truck shown below starts at rest with a solid cylindrical roll of paper on its bed. If the truck moves forward with uniform acceleration a, how far s does it travel before the roll falls off its back end? (Hint: if the roll accelerates forward with $`a'`$, it accelerates backward relative to the truck with $`a-a'`$. Also, $`R\alpha=a-a'`$.)

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-95>). A cylinder on the bed of an accelerating truck.

<details>
<summary>Show answer</summary>

Let the roll accelerate forward relative to the ground with $`a'`$; relative to the truck it accelerates backward with $`a-a'`$, and $`R\alpha=a-a'`$. With $`I=\frac{1}{2}mR^2`$: $`\sum F_x=f_\text{s}=ma'`$ and $`\sum\tau=f_\text{s}R=I\alpha=I\frac{a-a'}{R}`$, so $`f_\text{s}=\frac{I}{R^2}(a-a')=\frac{1}{2}m(a-a')`$. Solving gives $`a'=\frac{a}{3}`$. Relative to the truck the roll covers the distance d to the back end: $`d=\frac{1}{2}(a-a')t^2=\frac{1}{3}at^2\Rightarrow t=\sqrt{\frac{3d}{a}}`$. The truck then moves $`s=\frac{1}{2}at^2=1.5d`$.

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-solution-11-95>). Free-body diagram of the cylinder in the truck frame.

</details>

96. A bowling ball of radius 8.5 cm is tossed onto a lane at 9.0 m/s. The toss is to the observer’s left, so once it touches the floor the ball starts to rotate counterclockwise. The coefficient of kinetic friction on the lane is 0.3. (a) How long does it take for the ball to stop slipping? (b) How far does it travel, d, before it rolls without slipping?

97. A 0.50-kg ball hangs from a spinning vertical rod on a massless string, as shown below. When the rod turns at 6.0 rad/s, the string makes $`30^\circ`$ with the vertical. (a) If the angular velocity rises to 10.0 rad/s, what is the new angle of the string? (b) Calculate the ball\\u2019s initial and final angular momenta. (c) Can the rod spin fast enough to make the string horizontal?

> [Illustration](<https://classtodo.com/science/angular-momentum-review#figure-problem-11-97>). A ball whirled by a string tied to a spinning rod.

<details>
<summary>Show answer</summary>

(a) The horizontal component of the tension supplies the centripetal force, $`T\sin\theta=mr_\perp\omega^2`$, and the vertical component balances gravity, $`T\cos\theta=mg`$. This gives $`T=5.7\,\mathrm{N}`$, $`r_\perp=0.16\,\mathrm{m}`$ and a string length of 0.32 m. At 10.0 rad/s, dividing the two equations eliminates T: $`\frac{\sin\theta}{\cos\theta}=\frac{(0.32\,\mathrm{m}\,\sin\theta)\,\omega^2}{g}\Rightarrow\frac{1}{\cos\theta}=\frac{(0.32\,\mathrm{m})\,\omega^2}{g}`$, so $`\cos\theta=0.31`$ and $`\theta=72.2^\circ`$. (b) $`l_\text{initial}=0.08\,\mathrm{kg\cdot m^2/s}`$, $`l_\text{final}=0.46\,\mathrm{kg\cdot m^2/s}`$. (c) No. $`\cos\theta`$ is inversely proportional to $`\omega^2`$, so $`\theta\to90^\circ`$ only as $`\omega\to\infty`$: the rod would have to spin infinitely fast.

</details>

98. A bug flying horizontally at 1.0 m/s hits and sticks to the end of a uniform stick hanging vertically. After the impact the stick swings out to a maximum of $`5.0^\circ`$ from the vertical before swinging back. If the stick\\u2019s mass is 10 times the bug\\u2019s, how long is the stick?

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, Chapter 11 Review](<https://openstax.org/books/university-physics-volume-1/pages/11-key-terms>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/angular-momentum-review>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
