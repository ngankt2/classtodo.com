# Drag force and terminal speed

Compare quadratic and linear drag, look up drag coefficients and calculate terminal speed.

## Drag in a fluid

Move your open hand through water, then turn it edge-on and try again. The faster you move, and the more area you present to the water, the stronger the resistance tends to be. Drag opposes motion relative to the fluid, including both gases and liquids.

```math
F_{\mathrm{D}} = \tfrac12 C\rho A v^2\tag{6.5}
```

In this quadratic model, v is the speed relative to the fluid, A is the frontal area, ρ is fluid density and C is the dimensionless drag coefficient. A frequently useful general form is F\_D = bvⁿ. For the quadratic case n = 2 and b = ½CρA. Very small objects moving slowly can instead have n = 1.

> [Figure 6.29](<https://classtodo.com/science/drag-force-and-terminal-speed#figure-6-29>). A tapered body helps a bobsled cut through the air. U.S. Army / Wikimedia Commons.

Shapes that let the flow pass smoothly can reduce drag. Engineers estimate C by measuring drag in controlled airflow, for example in a wind tunnel. C can change with the flow conditions. The values in the table are representative, and the examples below keep C constant.

> [Figure 6.30](<https://classtodo.com/science/drag-force-and-terminal-speed#figure-6-30>). Controlled airflow makes it possible to measure drag and estimate its coefficient. NASA / Ames.

**Table 6.2 · Typical drag coefficients**

| Object | Drag coefficient C |
| --- | --- |
| Airfoil | 0.05 |
| Toyota Camry | 0.28 |
| Ford Focus | 0.32 |
| Honda Civic | 0.36 |
| Ferrari Testarossa | 0.37 |
| Dodge Ram Pickup | 0.43 |
| Sphere | 0.45 |
| Hummer H2 SUV | 0.64 |
| Skydiver (feet first) | 0.70 |
| Bicycle | 0.90 |
| Skydiver (horizontal) | 1.0 |
| Circular flat plate | 1.12 |

At highway speeds, pushing air aside can use more than half the power of a conventional car. The source gives 70–80 km/h as a typical fuel-efficient cruising range and notes the U.S. 55 mph limit adopted during the 1970s oil crisis. The efficient speed varies by vehicle and conditions.

Sports equipment uses the same principle. Golf-ball dimples reshape airflow, and cycling or swimming suits can reduce drag. The source highlights Cathy Freeman’s racing suit at Sydney 2000 and the LZR swimsuits used at Beijing 2008. Small changes can matter when races are decided by fractions of a second, so equipment rules matter too.

> [Figure 6.31](<https://classtodo.com/science/drag-force-and-terminal-speed#figure-6-31>). A smoother, more compressed profile can reduce resistance in the water. NASA / Kathy Barnstorff.

## When drag balances weight

A falling body speeds up at first. Drag grows until it balances the weight, assuming buoyancy is negligible. The net force and acceleration then go to zero and the falling speed tends to a constant. That is the terminal speed.

```math
\begin{aligned}mg &= \tfrac12 C\rho A v_{\mathrm{T}}^2 \\ v_{\mathrm{T}} &= \sqrt{\frac{2mg}{C\rho A}}\end{aligned}
```

At equal shape and frontal area a heavier body needs greater speed to produce the drag that balances its weight. In the source’s 75 kg example, using ρ = 1.21 kg/m³, C = 0.70 and A = 0.18 m² for a streamlined position gives about 98 m/s, or 350 km/h. Spreading out can bring the speed toward 200 km/h. A deployed parachute greatly increases the effective area and reduces it further.

### Example 6.17 · A skydiver spreads out

Find the terminal speed for an 85 kg skydiver with A = 0.70 m², C = 1.0 and air density 1.21 kg/m³.

1. Set drag equal to weight and solve for speed.
2. v\_T = √\[2 × 85 × 9.80/(1.21 × 1.0 × 0.70)\] ≈ 44 m/s. The larger frontal area substantially reduces terminal speed.

### Check your understanding 6.10

What is the terminal speed for a 50 kg skydiver using the same spread-out area and coefficient?

<details>
<summary>Show solution</summary>

Keeping the same ρ, C and A gives √\[2 × 50 × 9.80/(1.21 × 1.0 × 0.70)\] ≈ 34 m/s.

</details>

Size matters as well. A small squirrel can approach its terminal speed in a shorter fall than a person. J. B. S. Haldane illustrated the scaling in a 1928 essay: shrinking every length by a factor of ten reduces area by 100 and weight by 1000, so drag relative to weight is ten times greater at the same speed when the drag coefficient is held fixed.

## Stokes’ law for slow flow

For a small sphere moving slowly enough through a viscous fluid, drag is proportional to speed. The applicable regime is low Reynolds number. For a denser fluid, this condition still depends on the sphere’s size, speed and viscosity.

```math
F_{\mathrm{S}} = 6\pi\eta rv\tag{6.6}
```

Here η is dynamic viscosity and r is sphere radius. Dust, pollen and tiny organisms illustrate slow settling. The source quotes about 2 μm/s for bacteria around 1 μm in size and about 5 μm/s for some lake sediment. Active swimming with flagella can move bacteria faster than their passive settling speed.

Streamlining is visible at larger scales in fish, dolphins, whales and birds. Migrating geese use a V formation to make flight more efficient and help the flock stay coordinated. At the microscopic scale, swimmers such as sperm also expend energy to overcome fluid resistance.

> [Figure 6.32](<https://classtodo.com/science/drag-force-and-terminal-speed#figure-6-32>). A V formation can help migrating birds use less energy. Adapted by OpenStax from Julo / Wikimedia Commons.

## Use calculus when the force depends on velocity

A narrow range of speeds can sometimes be modeled with linear drag: f = −bv, where b depends on the object and fluid. For a body released from rest, take downward as positive and neglect buoyancy in this model.

> [Figure 6.33](<https://classtodo.com/science/drag-force-and-terminal-speed#figure-6-33>). For downward motion through a fluid, drag acts upward. With downward chosen positive, the signed force is mg − bv in the linear model.

```math
\begin{aligned}m\frac{\mathrm{d}v}{\mathrm{d}t} &= mg - bv \\ v_{\mathrm{T}} &= \frac{mg}{b}\end{aligned}
```

1. Separate variables: dv/\[g − (b/m)v\] = dt. Integrate from v = 0 to v and from time 0 to t.
2. The logarithm gives ln\[1 − bv/(mg)\] = −bt/m. Exponentiate and rearrange: v(t) = (mg/b)\[1 − exp(−bt/m)\].
3. The exponential tends to zero as time grows, so v approaches v\_T. Integrate v = dy/dt with y(0) = 0 to find the position.

```math
y(t) = \frac{mg}{b}t + \frac{m^2g}{b^2}\left(e^{-\frac{bt}{m}} - 1\right)
```

### Example 6.18 · A motorboat coasts after shutdown

A boat of mass m stops driving at speed v₀. With only linear horizontal drag, find its speed and distance as functions of time and the limiting distance. If it slows from 4.0 to 1.0 m/s in 10 s, how far will it coast?

1. From m dv/dt = −bv, integrate dv/v from v₀ to v. Then ln(v/v₀) = −bt/m and v = v₀ exp(−bt/m).
2. Integrating velocity gives x = (mv₀/b)\[1 − exp(−bt/m)\]. Thus x\_max = mv₀/b. At t = 10m/b, speed is only 4.5 × 10⁻⁵ of v₀ and x is about 99.995% of x\_max.
3. The observed speed ratio is 1/4 = exp\[−10(b/m)\]. So b/m = ln(4)/10 ≈ 0.139 s⁻¹, and x\_max = 4.0/(b/m) ≈ 29 m.

### Check your understanding 6.11

In a quadratic model f = −bv², a 100 kg skydiver has a terminal speed of 60 m/s. Determine b.

<details>
<summary>Show solution</summary>

At terminal speed, mg = bv\_T². Therefore b = 980/3600 ≈ 0.272 kg/m.

</details>

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.4 Drag Force and Terminal Speed](<https://openstax.org/books/university-physics-volume-1/pages/6-4-drag-force-and-terminal-speed>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/drag-force-and-terminal-speed>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
