# Static and kinetic friction

Learn when a block starts sliding, look up friction coefficients and test your predictions in ForceLab.

By the end, you will be able to tell static and kinetic friction apart, work out how large each can be, and use Newton’s laws to predict what moves.

## When does the block slide?

When you push backward against the ground, friction can propel you forward. On ice your shoe grips less easily. Friction also slows a puck that is already sliding. In both cases the force acts along the contact surface, against relative sliding or the tendency to slide. With no tendency to slide, the friction may be zero.

> [Figure 6.10](<https://classtodo.com/science/friction#figure-6-10>). Even a flat-looking surface makes contact at scattered high points.

A heavy crate is hard to get moving because the surfaces press together and stick at their tiny points of contact. Even polished surfaces can adhere. Exceptionally clean metal surfaces can bond by cold welding. Adding weight typically makes the crate harder to slide, while a lubricant can reduce the resistance.

**Static friction**

$`0 \le f_{\mathrm{s}} \le \mu_{\mathrm{s}} N`$

While the surfaces remain stationary relative to each other, friction adjusts up to the limit μₛN.

**Kinetic friction**

$`f_{\mathrm{k}} \approx \mu_{\mathrm{k}} N`$

Once the surfaces slide, friction acts against their relative velocity.

> [Figure 6.11](<https://classtodo.com/science/friction#figure-6-11>). As the push increases, static friction follows it up to the threshold. After sliding starts, friction typically drops to a smaller value.

N is the normal force in newtons. The coefficients μₛ and μₖ have no units and describe the pair of surfaces. Usually μₖ is lower, although it can be close to μₛ. For dry surfaces sliding slowly, friction often changes little with speed. The model is empirical. Lubrication and high speeds can change the behavior substantially.

## Reference data

Values are approximate. If a coefficient is given as a range, ForceLab uses its midpoint for the setup.

**Approximate coefficients · OpenStax Table 6.1**

| Pair of surfaces | μₛ | μₖ |
| --- | --- | --- |
| Rubber on dry concrete | 1 | 0.7 |
| Rubber on wet concrete | 0.5–0.7 | 0.3–0.5 |
| Wood on wood | 0.5 | 0.3 |
| Waxed wood on wet snow | 0.14 | 0.1 |
| Metal on wood | 0.5 | 0.3 |
| Dry steel on steel | 0.6 | 0.3 |
| Oiled steel on steel | 0.05 | 0.03 |
| PTFE on steel | 0.04 | 0.04 |
| Joint surfaces with synovial fluid | 0.016 | 0.015 |
| Shoes on wood | 0.9 | 0.7 |
| Shoes on ice | 0.1 | 0.05 |
| Ice on ice | 0.1 | 0.03 |
| Steel on ice | 0.04 | 0.02 |

The table shows why materials matter. Compare dry and oiled steel, then compare shoes on wood and on ice. In the body, smooth cartilage and synovial fluid help joints move with little friction and wear. Artificial joints use low-friction surfaces for a similar reason. Saliva, mucus and clinical gels are other examples of lubrication.

> [Figure 6.12](<https://classtodo.com/science/friction#figure-6-12>). Artificial knee surfaces are designed to slide with low friction. OpenStax adapted the images from work by Mike Baird.

## On a level surface

If you push horizontally and the object has no vertical acceleration, the floor supports its full weight, so N = mg. A 100 kg crate has N = 980 N at g = 9.8 m/s². With μₛ = 0.45, the push must exceed 441 N (about 440 N) to start it moving. With μₖ = 0.30, a push of 294 N (about 290 N) balances friction once it slides, so its speed stays constant.

### Example 6.10 · A crate under four different pushes

A 20.0 kg crate starts at rest. Its coefficients are μₛ = 0.700 and μₖ = 0.600. In four separate trials, push it to the right with 20.0 N, 30.0 N, 120.0 N or 180.0 N. Find the friction for each trial.

> [Figure 6.13](<https://classtodo.com/science/friction#figure-6-13>). The horizontal arrows tell you whether the push and friction balance. On level ground in this setup, the two vertical forces balance.

1. Find the normal force first. Since the push is horizontal, N = mg = 196 N. The static limit is 0.700 × 196 ≈ 137 N.
2. At 20.0 N, 30.0 N and 120.0 N the crate stays at rest. Static friction points left and has magnitude 20.0 N, 30.0 N and 120.0 N respectively.
3. At 180.0 N, the crate slides right. Kinetic friction points left with magnitude 0.600 × 196 ≈ 118 N. Newton’s second law gives about 3.1 m/s² to the right.

### Check your understanding 6.7

A 1.0 kg block rests on a level surface with μₛ = 0.50 and μₖ = 0.40. How much horizontal force is needed to get it moving? What is its acceleration just as it starts sliding?

<details>
<summary>Show solution</summary>

The threshold is 0.50 × 9.8 = 4.9 N. A force just above it starts sliding. At the onset of sliding, friction drops to 3.92 N and the acceleration approaches (4.9 − 3.92) / 1.0 = 0.98 m/s². At exactly the threshold the ideal model can still hold the block at rest.

</details>

## On an inclined plane

Choose two axes along and perpendicular to the slope. Gravity contributes mg sin θ down the slope and mg cos θ into the surface. With no other perpendicular force or motion through the surface, N = mg cos θ. A sliding object then has fₖ = μₖmg cos θ in the direction opposite the slide.

### Example 6.11 · A skier on a 25° slope

A 62 kg skier slides down the slope. The friction is 45.0 N. What is μₖ?

> [Figure 6.14](<https://classtodo.com/science/friction#figure-6-14>). Align one axis with the slope. Only the perpendicular component of weight balances the normal force.

1. Across the slope, there is no acceleration. N = 62 × 9.8 × cos 25° ≈ 551 N.
2. Divide the measured friction by the normal force. μₖ ≈ 45.0 / 551 ≈ 0.082. Snow and surface conditions can shift this value.

### Measure μₖ with a coin and a book

Tilt the book and find an angle where an already moving coin slides at nearly constant speed. Then mg sin θ = μₖmg cos θ, so μₖ ≈ tan θ. A light tap can get the coin started at that angle. Repeat and compare the spread in your measurements. The steeper angle where the stationary coin first slips estimates μₛ instead.

## What happens at the contact surface?

The simple equations depend on the pair of materials and the normal force. They omit the apparent contact area. Under a microscope, most of that area is separated by tiny gaps. Pressing the surfaces together brings more high points into contact, where they can deform, break, or stick to one another.

> [Figure 6.15](<https://classtodo.com/science/friction#figure-6-15>). Greater compression can increase the true contact area even when the visible footprint stays the same.

At the atomic scale, adhesion and repeated deformation can feed vibrations into the material. Some of the energy ends up as heat, which is why your hands warm up when rubbed together. Sliding can also cause wear and chemical changes at the interface. Experiments that drag a tiny probe let researchers compare the shear resistance of different materials.

> [Figure 6.16](<https://classtodo.com/science/friction#figure-6-16>). By dragging a tiny probe, researchers can measure how strongly an interface resists shearing.

1. Describe what changes as temperature rises. Compare particle motion in solids, liquids and gases using your sketches.
2. Explain how a gas molecule can travel quickly yet be far smaller than an everyday moving object.

## Three more applications

### Example 6.12 · Two sliding blocks and a pulley

A 2.00 kg block sits on a 4.00 kg block. An ideal rope and pulley join them. A force P pulls the lower block left while the upper block moves right at constant speed. Both sliding contacts have μₖ = 0.400. Find P.

> [Figure 6.17](<https://classtodo.com/science/friction#figure-6-17>). Draw each block separately. The upper block touches only the lower block, while the lower block touches both the upper block and the floor.

1. The upper block has N₁ = 19.6 N from the lower block, so it feels 7.84 N of friction to the left. Its acceleration is zero, so rope tension T = 7.84 N to the right.
2. The floor supports both weights, so N₂ = 58.8 N. Floor friction on the lower block is 23.52 N to the right. The upper block also exerts 7.84 N of friction to the right on the lower block.
3. Tension also pulls the lower block right. To keep its speed steady, P must balance all three rightward forces. P = 7.84 + 7.84 + 23.52 = 39.2 N.

### Example 6.13 · A crate on an accelerating truck

A 50.0 kg crate rests on a level truck bed with μₛ = 0.400 and μₖ = 0.300. Find the force on the crate due to friction when the truck accelerates forward at 2.00 m/s² and at 5.00 m/s².

> [Figure 6.18](<https://classtodo.com/science/friction#figure-6-18>). Friction pulls the crate forward as the bed tends to slide forward underneath it.

1. The bed supports 490 N, so the static limit is 196 N. At 2.00 m/s², the crate needs ma = 100 N to keep up. Static friction can supply it and points forward.
2. At 5.00 m/s², keeping up would take 250 N. The crate slips. The bed still pushes the crate forward through 0.300 × 490 = 147 N of kinetic friction.
3. The crate accelerates forward at 147 / 50.0 = 2.94 m/s² relative to the ground. Relative to the truck its acceleration is 2.94 − 5.00 = −2.06 m/s², toward the tailgate.

### Example 6.14 · A snowboarder going downhill

A snowboarder slides down a 13° slope with μₖ = 0.20. Find the acceleration along the slope.

> [Figure 6.19](<https://classtodo.com/science/friction#figure-6-19>). The difference between these two forces sets the acceleration along the slope.

1. Take downhill as positive. Along the slope, gravity contributes mg sin θ and kinetic friction subtracts μₖmg cos θ. Divide the difference by m.
2. a = 9.8(sin 13° − 0.20 cos 13°) ≈ 0.29 m/s² downhill. With a shallower slope or more friction, the result can be negative and the moving rider slows down.

### Check your understanding 6.8

The same rider is already sliding down a 10.0° slope. What is the acceleration now?

<details>
<summary>Show solution</summary>

Keeping downhill positive gives a = 9.8(sin 10° − 0.20 cos 10°) ≈ −0.23 m/s². The acceleration points uphill while the board is still sliding downhill.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.2 Friction](<https://openstax.org/books/university-physics-volume-1/pages/6-2-friction>).

This adaptation rewrites the explanations, uses OpenStax figures with fresh captions, and retains the reference values and example data. This adaptation is licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/friction>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
