# Pressure, temperature and RMS speed

Explain pressure using molecular collisions, calculate RMS speed and follow the model to gas mixtures, humidity and mean free path.

## Pressure from impacts on a wall

Use the kinetic model to connect molecular motion to pressure and temperature, find the partial pressures in a gas mixture, and estimate how far and how long molecules travel between collisions.

Assume a large number of identical particles in random motion with no preferred direction. The particles are small compared with their separation. Collisions with the walls and one another are elastic, and other forces are negligible. Start with a monatomic gas in a rigid rectangular box.

> [Figure 2.9](<https://classtodo.com/science/pressure-temperature-and-rms-speed#figure-2-9>). An elastic wall collision reverses the perpendicular component of the molecule’s momentum.

At an elastic collision, the velocity component normal to a rigid wall changes sign. The molecule transfers momentum of magnitude $`2m|v_x|`$ to the wall. For a box of depth $`\ell`$, two hits from the same molecule on one wall are separated by $`2\ell/|v_x|`$, so its mean force on that wall is $`mv_x^2/\ell`$.

> [Figure 2.10](<https://classtodo.com/science/pressure-temperature-and-rms-speed#figure-2-10>). Only the normal velocity component reverses. The change of momentum produces the normal force on the wall.

Sum the average forces of all molecules. Isotropy gives $`\overline{v_x^2}=\overline{v^2}/3`$. Divide the force by wall area $`A`$ and use $`V=A\ell`$. Individual impacts fluctuate, but the sum over an enormous number of impacts is usually steady on the scale of the apparatus.

```math
F=\frac{m}{\ell}\sum_{i=1}^{N}v_{ix}^2=\frac{Nm\overline{v^2}}{3\ell}
```

```math
pV=\frac13 Nm\overline{v^2}\tag{2.5}
```

## Temperature, kinetic energy and RMS speed

Compare Equation 2.5 with $`pV=Nk_{\mathrm B}T`$. Every ideal gas has the same average translational kinetic energy per molecule at the same temperature. For a monatomic ideal gas this is the entire molecular contribution to internal energy. Molecules with multiple atoms can also store energy in rotation and vibration.

```math
\overline K=\frac12m\overline{v^2}=\frac32 k_{\mathrm B}T\tag{2.6}
```

```math
E_{\mathrm{int}}=\frac32 Nk_{\mathrm B}T\tag{2.7}
```

```math
E_{\mathrm{int}}=\frac32 nRT
```

RMS means square the speeds, average them, then take the square root. It is different from ordinary average speed. At the same temperature, lighter molecules have a greater RMS speed. Use molecular mass $`m`$ in Equation 2.8 or molar mass $`M`$ in $`\mathrm{kg/mol}`$ in Equation 2.9.

```math
v_{\mathrm{rms}}=\sqrt{\overline{v^2}}=\sqrt{\frac{3k_{\mathrm B}T}{m}}\tag{2.8}
```

```math
v_{\mathrm{rms}}=\sqrt{\frac{3RT}{M}}\tag{2.9}
```

### Example 2.4 · Nitrogen at room temperature

At 20.0 °C, find the average translational kinetic energy per molecule and the RMS speed of N₂.

1. $`T\approx293\,\mathrm K,\quad \overline K=\tfrac32 k_{\mathrm B}T\approx6.07\times10^{-21}\,\mathrm J`$.
2. $`M_{\mathrm{N_2}}\approx0.0280\,\mathrm{kg/mol},\quad v_{\mathrm{rms}}\approx511\,\mathrm{m/s}`$.

> [Figure 2.11](<https://classtodo.com/science/pressure-temperature-and-rms-speed#figure-2-11>). Collisions repeatedly redirect a fast molecule, so its displacement can be much smaller than its total path length.

High molecular speed does not mean a molecule travels straight across a room. Frequent collisions change its direction, so its net displacement can be small. A disturbance such as sound moves through the gas by a different process and has a speed related to molecular speeds.

### Example 2.5 · Could helium reach escape speed?

At what temperature would the RMS speed of helium match Earth's escape speed of 11.1 km/s near the top of the atmosphere?

1. $`M_{\mathrm{He}}\approx4.00\times10^{-3}\,\mathrm{kg/mol}`$.
2. $`T=\dfrac{M v_{\mathrm{rms}}^2}{3R}\approx1.98\times10^4\,\mathrm K`$.
3. Some atoms travel faster than the RMS speed. Escape therefore can occur below that temperature, and the Moon has a much lower escape speed than Earth.

> [Figure 2.12](<https://classtodo.com/science/pressure-temperature-and-rms-speed#figure-2-12>). The lunar surface is brightly lit, but the sky stays dark because the Moon has almost no atmosphere to scatter the sunlight. Photo: Harrison H. Schmitt/NASA.

### Check your understanding 2.4

Would a very small pollen grain show noticeable fluctuations in the pressure exerted by gas molecules?

<details>
<summary>Show solution</summary>

Yes. Fewer impacts reach a tiny surface in a short interval, so random variations are a larger fraction of the total.

</details>

## Gas mixtures, vapor pressure and humidity

At equilibrium, each component of a nonreacting ideal gas mixture has the same temperature and fills the same container. The pressure it would exert alone is its partial pressure. Dalton’s law adds these pressures. At a fixed $`T`$ and $`V`$, each partial pressure is proportional to the amount of that component. This explains why oxygen availability depends on oxygen partial pressure rather than the total pressure alone.

```math
p_i=\frac{n_iRT}{V},\qquad p=\sum_i p_i
```

Saturation vapor pressure is the vapor's pressure in equilibrium with the liquid or solid. As air cools at nearly fixed water-vapor content, condensation starts at the dew point. The relative humidity compares the current partial pressure of water vapor with its saturation pressure at the current temperature.

**Table 2.2 · Saturation vapor pressure of water**

| T (°C) | Vapor pressure (Pa) |
| --- | --- |
| 0 | 610.5 |
| 3 | 757.9 |
| 5 | 872.3 |
| 8 | 1073 |
| 10 | 1228 |
| 13 | 1497 |
| 15 | 1705 |
| 18 | 2063 |
| 20 | 2338 |
| 23 | 2809 |
| 25 | 3167 |
| 30 | 4243 |
| 35 | 5623 |
| 40 | 7376 |

```math
\mathrm{RH}=\frac{p_{\mathrm{H_2O}}}{p_{\mathrm{sat}}(T)}\times100\%
```

### Example 2.6 · Humidity from the dew point

Air is at 25 °C and the dew point is 15 °C. Find its relative humidity.

1. Use the table at the dew point for the partial pressure and at the air temperature for the saturation pressure.
2. $`\mathrm{RH}=\dfrac{1705}{3167}\times100\%\approx53.8\%`$.

## Mean free path and time between collisions

The mean free path $`\lambda`$ is the average distance traveled between collisions. If particles are spheres of radius $`r`$, their centers reach contact at separation $`2r`$ and the collision cross section is $`4\pi r^2`$. A moving particle sweeps out a cylinder of this cross section. Accounting for the motion of the other particles introduces the factor $`\sqrt2`$.

```math
\lambda=\frac{V}{4\sqrt2\,\pi r^2N}\tag{2.10}
```

```math
\lambda=\frac{k_{\mathrm B}T}{4\sqrt2\,\pi r^2p}\tag{2.11}
```

```math
\tau\approx\frac{\lambda}{v_{\mathrm{rms}}}=\frac{k_{\mathrm B}T}{4\sqrt2\,\pi r^2p\,v_{\mathrm{rms}}}\tag{2.12}
```

### Example 2.7 · Time between collisions in argon

Estimate the mean free time of argon at $`0^\circ\mathrm C`$ and $`1\,\mathrm{atm}`$. Use $`M=39.9\,\mathrm{g/mol}`$ and $`r=1.70\times10^{-10}\,\mathrm m`$.

1. $`v_{\mathrm{rms}}\approx413\,\mathrm{m/s}`$.
2. $`\lambda\approx7.3\times10^{-8}\,\mathrm m,\quad \tau\approx1.76\times10^{-10}\,\mathrm s`$.

### Check your understanding 2.5

Which has the longer mean free path, molecules in liquid water or water vapor in air?

<details>
<summary>Show solution</summary>

Water vapor in air. Molecules in a gas are typically much farther apart than molecules in a liquid.

</details>

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §2.2 Pressure, temperature and RMS speed](<https://openstax.org/books/university-physics-volume-2/pages/2-2-pressure-temperature-and-rms-speed>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/pressure-temperature-and-rms-speed>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
