# Centripetal force and circular motion

Work through flat and banked turns, rotating frames, and the Coriolis effect.

## Acceleration toward the center

On a circular path, velocity always points along the tangent. Even when speed stays constant, the velocity changes direction. The acceleration perpendicular to it points inward. With radius r, speed v and angular speed ω in rad/s, v = rω.

```math
a_{\mathrm{c}} = \frac{v^2}{r} = r\omega^2
```

Newton’s second law makes the inward net force equal to mass times the inward acceleration. Tension can turn a tethered ball, gravity can turn a moon, and friction can turn a skater. On a banked road or in a centrifuge, contact forces can turn the object.

```math
F_{\mathrm{c}} = ma_{\mathrm{c}} = \frac{mv^2}{r} = mr\omega^2\tag{6.3}
```

At fixed mass and speed, r = mv²/F\_c. A larger inward force turns the same velocity through a tighter curve.

> [Figure 6.20](<https://classtodo.com/science/centripetal-force#figure-6-20>). At the same speed and mass, the smaller radius requires a larger inward force.

## Turning on a flat road

### Example 6.15 · How much grip does a car need?

A 900.0 kg car travels at 25.00 m/s around a level curve of radius 500.0 m. Find the inward force and the minimum static friction coefficient.

> [Figure 6.21](<https://classtodo.com/science/centripetal-force#figure-6-21>). Static friction provides the sideways force while the tires roll without slipping.

1. The required inward force is 900.0 × 25.00²/500.0 = 1125 N.
2. Tire grip supplies this horizontal force. The road supports the full weight, so N = mg. At the limit, μₛmg = mv²/r. Thus μₛ,min = v²/(rg) ≈ 0.13.
3. Mass cancels in this model. At the same radius, doubling the speed quadruples the inward force and the required friction coefficient. If grip is insufficient, the car cannot follow that radius.

### Check your understanding 6.9

What minimum μₛ is needed at 96.8 km/h on a level curve of radius 182.9 m?

<details>
<summary>Show solution</summary>

Convert speed first: 96.8/3.6 ≈ 26.89 m/s. Then v²/(rg) ≈ 0.403, or about 0.40.

</details>

## Banked roads and aircraft

Banking tilts the normal force toward the center of the curve. At the ideal speed, weight and the normal force alone give the needed inward force. The vertical component N cos θ equals mg, while the horizontal component N sin θ equals mv²/r.

> [Figure 6.22](<https://classtodo.com/science/centripetal-force#figure-6-22>). On an ideally banked road, the normal force supplies both vertical support and inward acceleration.

```math
\begin{aligned}\tan\theta &= \frac{v^2}{rg} \\ \theta &= \arctan\!\left(\frac{v^2}{rg}\right)\end{aligned}\tag{6.4}
```

Divide the horizontal equation by the vertical one to eliminate N and m. A higher speed or a smaller radius calls for a steeper bank. Away from the ideal speed, friction helps maintain the path and can point up or down the bank.

### Example 6.16 · Ideal speed for a 31° bank

A track of radius 100.0 m is banked at 31.0°. At what speed could a car follow it without relying on friction?

1. Rearrange for v: v = √(rg tan θ).
2. Insert tan 31.0° ≈ 0.6009. The result is v ≈ 24.3 m/s, about 87 km/h.

In a level turn, an airplane tips its lift vector. Lift’s upward component balances weight, so total lift must exceed the aircraft’s weight. The horizontal component turns the plane.

> [Figure 6.23](<https://classtodo.com/science/centripetal-force#figure-6-23>). Banking tilts lift. Its horizontal component turns the plane, and its vertical component supports its weight in a level turn.

## Inertial and rotating frames

On a plane that accelerates down a runway, it feels as though something pushes you backward. In the ground frame, inertia makes you tend to keep your velocity and the seat actually pushes you forward. Similarly, in a car turning right the apparent push left is a frame effect. The seat or door supplies the actual force that turns the passenger.

> [Figure 6.24](<https://classtodo.com/science/centripetal-force#figure-6-24>). When the car turns right, the driver appears to drift left in the car’s frame. Relative to the road the driver tends to keep going straight.

A reference frame attached to the accelerating car or a rotating platform is noninertial. In it, adding inertial forces accounts for the apparent acceleration. In the ground frame a person who lets go of the rotating platform tends to travel along the tangent. In the platform frame the outward inertial term is called centrifugal force.

> [Figure 6.25](<https://classtodo.com/science/centripetal-force#figure-6-25>). The grip supplies an inward force. After release, inertia carries the rider along the tangent.

A centrifuge rotates sample tubes rapidly. In the rotating frame, denser particles can sediment toward the outer end. In the laboratory frame, keeping the particles on a circular path requires an inward force, ultimately supplied by the wall for particles collected there.

> [Figure 6.26](<https://classtodo.com/science/centripetal-force#figure-6-26>). Rapid rotation speeds up settling. The tube wall eventually supplies the centripetal force for material collected against it.

## The Coriolis effect

Slide a ball radially outward along a nearly frictionless rotating platform. Someone standing nearby sees straight motion. Someone rotating counterclockwise with the platform sees the path bend to the right because the platform moves beneath the ball. This velocity-dependent apparent deflection is described by the Coriolis force.

> [Figure 6.27](<https://classtodo.com/science/centripetal-force#figure-6-27>). A ball sent outward on a counterclockwise platform appears to curve right in the rotating frame.

Earth rotates slowly enough that the effect is usually small over short distances. Over large distances, moving air is deflected right of its path in the Northern Hemisphere and left in the Southern Hemisphere. Surface winds spiraling into low pressure circulate counterclockwise in the north and clockwise in the south. Surface flow out of high pressure turns in the opposite sense in each hemisphere.

> [Figure 6.28](<https://classtodo.com/science/centripetal-force#figure-6-28>). Coriolis deflection turns inward surface winds around low pressure in opposite senses in the two hemispheres. Panels (a) and (e) adapted by OpenStax from NASA.

At low pressure, air rises and can cool into clouds. Sinking air near a surface high is often associated with clearer skies. The same motions can be described in a rotating frame with inertial terms or an inertial frame that tracks the motion of the underlying surface.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.3 Centripetal Force](<https://openstax.org/books/university-physics-volume-1/pages/6-3-centripetal-force>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/centripetal-force>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
