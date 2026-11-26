# Solving problems with Newton’s laws

Set up force diagrams and solve problems about equilibrium, acceleration, connected masses and changing forces.

## Choose a system and draw the forces

Start by listing what is known and what you need to find. Decide whether equilibrium is enough or whether you also need a relation between force, acceleration, speed and position.

1. Sketch the situation, then choose the object or group of objects you will analyze.
2. Draw the external forces on that system. A third-law partner acts on a different object. Internal forces between parts of a system cancel when you consider the whole system.
3. Choose axes to simplify the projection of forces. For a ramp, use one axis along the slope and one perpendicular to it.
4. Apply Newton’s second law on each axis and bring in a kinematics equation when needed. Check dimensions, signs and the physical meaning of the result.

```math
\begin{aligned}\sum F_x &= ma_x \\ \sum F_y &= ma_y\end{aligned}
```

> [Figure 6.2](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-2>). For a piano held at rest, upward tension balances downward weight. The piano’s pull on the rope acts on a different system.

For the piano alone, draw tension up and weight down. The force that the piano exerts on the cable belongs to the cable’s diagram. If the piano is suspended at rest or lifted at constant velocity, the two forces on the piano have equal magnitudes. A free-body diagram shows the forces; velocity and acceleration can be marked separately.

## Equilibrium

When the external forces sum to zero, velocity stays constant. An object may be at rest in one inertial frame and move uniformly in another. Use the same force-balance equations in either frame.

### Example 6.1 · A traffic light on two cables

A 15.0 kg light hangs from light cables angled 30° to the left and 45° to the right, measured from the horizontal. Find their tensions.

> [Figure 6.3](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-3>). The two horizontal components cancel. The vertical components together support the light.

1. The horizontal components balance: T₁ cos 30° = T₂ cos 45°. Hence T₂ ≈ 1.225T₁.
2. The vertical components add to the weight: T₁ sin 30° + T₂ sin 45° = 147 N. Substitute the first result to get T₁ ≈ 108 N and T₂ ≈ 132 N.
3. The steeper cable carries the larger tension here. The horizontal components still have the same magnitude.

## Systems that accelerate

### Example 6.2 · The water’s force on a barge

Two tugs push a 5.0 × 10⁶ kg barge with 2.7 × 10⁵ N east and 3.6 × 10⁵ N north. It accelerates along its direction of travel at 0.075 m/s². Find the water resistance.

> [Figure 6.4](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-4>). The two pushes combine into a single resultant. Buoyancy balances the barge’s weight in the vertical direction.

1. The perpendicular pushes combine to √(2.7² + 3.6²) × 10⁵ = 4.5 × 10⁵ N, directed 53.1° north of east.
2. Along that axis the net force is ma = 3.75 × 10⁵ N. The difference, 7.5 × 10⁴ N, is the drag magnitude. Its direction is 53° south of west.

### Example 6.3 · A scale in a moving elevator

A person of mass 75.0 kg stands on a scale. Find the reading when the elevator accelerates upward at 1.20 m/s², then when it moves upward steadily at 1 m/s.

> [Figure 6.5](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-5>). Isolate the person to find the force exerted by the scale.

1. Taking up as positive gives N − mg = ma. The scale registers the contact force N, which is the magnitude of the force the person applies back on it.
2. While accelerating upward, N = 75.0(9.80 + 1.20) = 825 N. At any constant velocity, a = 0, so the reading is the weight, 735 N.

### Check your understanding 6.1

What does the same scale read if the elevator accelerates downward at 1.20 m/s²?

<details>
<summary>Show solution</summary>

N = 75.0(9.80 − 1.20) = 645 N. In the ideal free-fall limit a = −g, so N = 0.

</details>

### Example 6.4 · A block on a table and a hanging block

Block m₁ slides without friction on a horizontal table. A light string over an ideal pulley connects it to hanging mass m₂. Find the acceleration and string tension.

> [Figure 6.6](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-6>). The taut rope gives the two blocks equal acceleration magnitudes along different axes.

1. Take the direction toward the pulley as positive for m₁ and downward as positive for m₂. The taut string constrains both acceleration magnitudes to a.
2. The two diagrams give T = m₁a and m₂g − T = m₂a. Adding eliminates tension and gives a = m₂g/(m₁ + m₂). Substitution gives T = m₁m₂g/(m₁ + m₂).

### Check your understanding 6.2

Evaluate a and T for m₁ = 5.00 kg and m₂ = 3.00 kg.

<details>
<summary>Show solution</summary>

a = 3.00 × 9.80 / 8.00 ≈ 3.68 m/s². Then T = 5.00a ≈ 18.4 N.

</details>

### Example 6.5 · An Atwood machine

An ideal pulley connects m₁ = 2.00 kg and m₂ = 4.00 kg, both hanging. Find the direction and magnitude of acceleration and the tension.

> [Figure 6.7](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-7>). In an Atwood machine, the heavier mass moves down while the lighter one moves up.

1. The heavier m₂ descends. The equations are T − m₁g = m₁a and m₂g − T = m₂a.
2. Adding gives a = (m₂ − m₁)g/(m₁ + m₂) ≈ 3.27 m/s². For the rising mass, T = m₁(g + a) ≈ 26.1 N. If the masses match, a = 0.

### Check your understanding 6.3

Express the tension for arbitrary m₁, m₂ and g in the ideal Atwood machine.

<details>
<summary>Show solution</summary>

Insert the acceleration into T = m₁(g + a). It simplifies to T = 2m₁m₂g/(m₁ + m₂), which is symmetric in the masses.

</details>

## Connect dynamics and kinematics

The acceleration links the two parts of a problem. You can infer it from measured motion and then find the net force, or find it from the forces and then predict the motion.

### Example 6.6 · A soccer player accelerates

A 70.0 kg player accelerates from rest to 8.00 m/s in 2.50 s. Find her average acceleration and the average forward force from the ground, neglecting air resistance.

1. The average acceleration is Δv/Δt = 8.00/2.50 = 3.20 m/s².
2. The average net horizontal force is 70.0 × 3.20 = 224 N. The player pushes backward on the ground, and the ground pushes forward on the player.

### Check your understanding 6.4

From rest, the player is 2.00 m from the ball. How long does it take to reach it with a constant net force of 126 N?

<details>
<summary>Show solution</summary>

a = 126/70.0 = 1.80 m/s². From Δx = at²/2, t = √(4.00/1.80) ≈ 1.49 s.

</details>

### Example 6.7 · Net force on a model helicopter

For a 1.50 kg model, velocity changes from (0, 5.00) m/s to (6.00, 12.00) m/s in 2.00 s. Find the average resultant force.

1. The changes in the two components are 6.00 and 7.00 m/s. Dividing by 2.00 s gives (3.00, 3.50) m/s².
2. Multiply by mass to get force components (4.50, 5.25) N. Their resultant has magnitude √(4.50² + 5.25²) ≈ 6.91 N.

### Check your understanding 6.5

What angle does the helicopter’s resultant make with the positive x-axis?

<details>
<summary>Show solution</summary>

θ = arctan(5.25/4.50) ≈ 49.4°, above the positive x-axis.

</details>

## When acceleration varies

### Example 6.8 · A tractor and two baggage carts

A 650.0 kg tractor tows carts of 250.0 kg and 150.0 kg from rest. Ignore rolling resistance. The horizontal driving force is F = 820.0t N, with t in seconds. Find the speed at 3.00 s and the tension between the tractor and its first cart.

> [Figure 6.8](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-8>). Use the whole train to find acceleration, then isolate the tractor to expose the cable force.

1. For the entire 1050 kg system, a(t) = 820t/1050 ≈ 0.781t. Integrate a(t) from 0 to 3.00 s to get v ≈ 3.51 m/s.
2. At 3.00 s, isolate the tractor. The net force on it is 2460 − T = 650a. Thus T ≈ 937 N (about 0.94 kN). Equivalently the tension accelerates 400 kg of carts.

If acceleration is easier to express as a function of speed or position, the chain rule gives a = v dv/ds. It links the change of speed to the distance moved without first solving for time.

### Example 6.9 · Upward motion with quadratic drag

In the textbook’s vertical-motion model, a mass of 10.0 kg starts upward at 50.0 m/s. During ascent the drag magnitude is 0.0100v² N, with v in m/s. Find the rise to its highest point.

> [Figure 6.9](<https://classtodo.com/science/solving-problems-with-newtons-laws#figure-6-9>). During upward motion, drag and weight both point downward. Photo adapted by OpenStax from OS541/DoD. The image does not imply U.S. Department of Defense endorsement.

1. Take upward as positive. Weight and drag point down, so a = −9.80 − 0.00100v².
2. Substitute this into a dy = v dv. Integrate from v = 50.0 m/s to v = 0. The height is 500 ln\[(9.80 + 0.00100 × 50.0²)/9.80\] ≈ 114 m.

### Check your understanding 6.6

How high would the same object rise without drag? Do you need calculus?

<details>
<summary>Show solution</summary>

Acceleration is constant, so the kinematics equation gives h = v₀²/(2g) ≈ 128 m. No integration is needed.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.1 Solving Problems with Newton’s Laws](<https://openstax.org/books/university-physics-volume-1/pages/6-1-solving-problems-with-newtons-laws>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/solving-problems-with-newtons-laws>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
