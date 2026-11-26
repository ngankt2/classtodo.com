# Molecular model of an ideal gas

Connect pressure, volume and temperature to the number of molecules. Use the ideal gas law, then see where real gases depart from it.

## How the molecules move

Use this chapter to relate the measurable state of a gas to its molecules, convert between particle count, moles and mass, and recognize when a real-gas model is needed.

In an ordinary dilute gas, molecules are far apart compared with their size. They travel in different directions and rapidly fill the volume available. We treat their interactions as negligible except during collisions. This approximation explains why many gases show nearly the same pressure, volume and temperature relationships.

> [Figure 2.2](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-2>). Molecular motion in a dilute gas. The arrows show different directions and speeds.

## Gas laws and absolute pressure

A soft tire expands when you pump air into it. Once the walls limit its volume, adding more air raises its pressure. A rise in temperature also increases pressure when the volume and amount of gas stay fixed. The absolute pressure used in the gas laws is the gauge reading plus the ambient pressure.

> [Figure 2.3](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-3>). A soft tire expands first. When it holds its shape, adding air or raising its temperature increases the gas pressure.

For a fixed amount of gas, Boyle’s law gives $`pV=\text{const}`$ at fixed temperature. Charles’s law gives $`V/T=\text{const}`$ at fixed pressure. At fixed volume, $`p/T=\text{const}`$. Use kelvins, with $`T/\mathrm K=t/{}^\circ\mathrm C+273.15`$.

> [Figure 2.4](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-4>). Boyle’s data give an approximately straight line when volume is plotted against the inverse of pressure. The original readings used the height of the trapped air column.

> [Figure 2.5](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-5>). Charles’s law in experimental data. At fixed pressure, the fitted volume–temperature line extrapolates near the origin when temperature is in kelvins.

## Counting molecules with the gas law

Let $`N`$ be the number of molecules and $`k_{\mathrm B}=1.380649\times10^{-23}\,\mathrm{J/K}`$. An ideal gas connects the measurable state of the gas to $`N`$ through the following equation. Compare two states using Equation 2.2 when $`N`$ is fixed.

```math
pV=Nk_{\mathrm B}T\tag{2.1}
```

```math
\frac{p_1V_1}{T_1}=\frac{p_2V_2}{T_2}\tag{2.2}
```

### Example 2.1 · A bicycle tire warms up

A sealed tire has absolute pressure $`7.00\times10^5\,\mathrm{Pa}`$ at $`18.0^\circ\mathrm C`$. Find the pressure at $`35.0^\circ\mathrm C`$ if its volume stays fixed.

1. $`T_1\approx291\,\mathrm K,\quad T_2\approx308\,\mathrm K`$.
2. $`p_2=p_1\dfrac{T_2}{T_1}\approx7.41\times10^5\,\mathrm{Pa}`$.

### Example 2.2 · Molecules in one breath

Estimate the number of molecules in $`500\,\mathrm{mL}`$ of air at $`0^\circ\mathrm C`$ and $`1\,\mathrm{atm}`$.

1. $`V=5.00\times10^{-4}\,\mathrm{m^3},\quad T=273.15\,\mathrm K`$.
2. $`N=\dfrac{pV}{k_{\mathrm B}T}\approx1.34\times10^{22}`$.

## Moles and molar mass

The Avogadro constant $`N_{\mathrm A}=6.02214076\times10^{23}\,\mathrm{mol^{-1}}`$ gives the number of entities per mole. The amount of gas is $`n=N/N_{\mathrm A}`$, and its mass is $`nM`$ for molar mass $`M`$. A single molecule has mass $`M/N_{\mathrm A}`$.

> [Figure 2.6](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-6>). A mole of table-tennis balls could cover Earth to a depth of about 40 km.

### Check your understanding 2.1

How many molecules are in 14 mg of niacin (vitamin B₃, C₆H₅NO₂)?

<details>
<summary>Show solution</summary>

$`M\approx123.1\,\mathrm{g/mol},\quad N=\dfrac{0.014\,\mathrm g}{M}N_{\mathrm A}\approx6.85\times10^{19}`$.

</details>

### Check your understanding 2.2

At 20 °C, air has density 1.28 kg/m³ at 1.00 atm. What pressure gives density 0.600 kg/m³ at the same temperature?

<details>
<summary>Show solution</summary>

$`p_2=p_1\dfrac{\rho_2}{\rho_1}\approx0.469\,\mathrm{atm}`$.

</details>

```math
pV=nRT\tag{2.3}
```

The molar gas constant is $`R=N_{\mathrm A}k_{\mathrm B}\approx8.314\,\mathrm{J/(mol\cdot K)}`$, or about $`0.08206\,\mathrm{L\cdot atm/(mol\cdot K)}`$. Use consistent units. With pascals and cubic metres, $`pV`$ is in joules.

### Example 2.3 · Density of air in a hot-air balloon

Compare dry air at 0 °C and 120 °C at the same pressure, about 100 kPa. Approximate its composition as 78% nitrogen, 21% oxygen and 1% argon by mole.

1. $`M=0.78M_{\mathrm{N_2}}+0.21M_{\mathrm{O_2}}+0.01M_{\mathrm{Ar}}\approx29.0\,\mathrm{g/mol}`$.
2. $`\rho_1=\dfrac{pM}{RT_1}\approx1.28\,\mathrm{kg/m^3}`$.
3. $`\rho_2=\rho_1\dfrac{T_1}{T_2}\approx0.889\,\mathrm{kg/m^3}`$.

### Check your understanding 2.3

If a condensed phase is about 1,000 times as dense as its gas, estimate the ratio of typical molecular spacings.

<details>
<summary>Show solution</summary>

For equal molecular masses, volume per molecule scales as spacing cubed. The ratio of spacings is $`\sqrt[3]{1000}=10`$.

</details>

## How to set up a gas-law problem

1. Identify the gas sample and list which quantities vary and which remain fixed. Choose the number of molecules or the number of moles.
2. Convert to absolute pressure and kelvins. Choose units for volume and the gas constant that agree.
3. Solve for the unknown before substituting values. Check the units and whether the direction of change makes sense.

## Real gases and the critical point

At high density, molecules occupy appreciable volume and attract one another. In the van der Waals model, $`nb`$ reduces the free volume and $`a(n/V)^2`$ corrects the pressure for attraction. At low density, both corrections become small and the model approaches the ideal gas law.

```math
\left[p+a\left(\frac nV\right)^2\right](V-nb)=nRT\tag{2.4}
```

> [Figure 2.7](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-7>). The uncorrected subcritical isotherms loop through an unstable region. An equilibrium construction replaces that part of each curve. Image credit: Eman/Wikimedia Commons, as credited by OpenStax.

Each isotherm shows pressure versus volume at a fixed temperature. Below the critical temperature, compressing vapor can produce liquid. During equilibrium coexistence, the volume changes along a horizontal segment of the isotherm. The oscillation in the raw van der Waals curve is replaced by the coexistence line. Above the critical temperature, compression alone cannot create a separate liquid phase.

> [Figure 2.8](<https://classtodo.com/science/molecular-model-of-an-ideal-gas#figure-2-8>). Higher curves correspond to higher temperatures. At subcritical temperatures, the horizontal section represents coexistence of liquid and vapor.

**Table 2.1 · Critical points of selected substances**

| Substance | T (K) | T (°C) | p (MPa) | p (atm) |
| --- | --- | --- | --- | --- |
| Water | 647.4 | 374.3 | 22.12 | 219.0 |
| Sulfur dioxide | 430.7 | 157.6 | 7.88 | 78.0 |
| Ammonia | 405.5 | 132.4 | 11.28 | 111.7 |
| Carbon dioxide | 304.2 | 31.1 | 7.39 | 73.2 |
| Oxygen | 154.8 | −118.4 | 5.08 | 50.3 |
| Nitrogen | 126.2 | −146.9 | 3.39 | 33.6 |
| Hydrogen | 33.3 | −239.9 | 1.30 | 12.9 |
| Helium | 5.3 | −267.9 | 0.229 | 2.27 |

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §2.1 Molecular model of an ideal gas](<https://openstax.org/books/university-physics-volume-2/pages/2-1-molecular-model-of-an-ideal-gas>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/molecular-model-of-an-ideal-gas>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
