# Acid–base titrations

Calculate pH along strong- and weak-acid titration curves and choose an indicator for the endpoint.

## Reading a titration curve

A titration curve plots pH against the volume of titrant added. The equivalence point is fixed by the balanced equation. For a monoprotic acid and a strong base that react 1:1, it occurs when the moles of hydroxide added equal the original moles of acid. The endpoint is an experimental signal, such as the first persistent color change of an indicator.

```math
C_{\mathrm a}V_{\mathrm a}=C_{\mathrm b}V_{\mathrm{eq}}
```

First calculate the initial moles and the moles delivered. After neutralization, decide whether the solution contains excess strong acid, a buffer pair, a salt that hydrolyzes, or excess strong base. Divide any remaining amount by the total volume. Use equilibrium constants for weak species and take pH or pOH only after finding the relevant concentration.

## Strong acid with strong base

```math
\mathrm{H_3O^+(aq)+OH^-(aq)\longrightarrow 2H_2O(l)}
```

### Example 14.21 · Hydrochloric acid with sodium hydroxide

Titrate 25.00 mL of 0.100 M HCl with 0.100 M NaOH. Calculate pH at 0.00, 12.50, 25.00 and 37.50 mL of added base at 25 °C.

1. At 0.00 mL, hydronium is 0.100 M and pH is 1.000.
2. $`[\mathrm{H_3O^+}]_{12.50\,\mathrm{mL}}=\frac{2.50-1.25}{37.50}\,\mathrm M=0.0333\,\mathrm M,\quad \mathrm{pH}\approx1.477`$
3. At 25.00 mL, sodium chloride does not appreciably hydrolyze. The solution is neutral at pH 7.00.
4. $`[\mathrm{OH^-}]_{37.50\,\mathrm{mL}}=\frac{3.75-2.50}{62.50}\,\mathrm M=0.0200\,\mathrm M,\quad \mathrm{pH}\approx12.30`$

### Check your understanding 14.21

Titrate 50.0 mL of 0.100 M HNO₃ with 0.200 M NaOH. Find pH after 0.00, 15.0, 25.0 and 40.0 mL.

<details>
<summary>Show solution</summary>

The pH values in order are 1.000, 1.511, 7.00 and 12.523.

</details>

## Weak acid with strong base

```math
\mathrm{CH_3CO_2H+OH^-\longrightarrow CH_3CO_2^-+H_2O}
```

### Example 14.22 · Acetic acid with sodium hydroxide

Titrate 25.00 mL of 0.100 M acetic acid with 0.100 M NaOH. Find pH at 0.00, 12.50, 25.00 and 37.50 mL. Use the textbook's rounded Kₐ = 1.8 × 10⁻⁵.

1. At the start the weak-acid equilibrium gives hydronium about 1.3 × 10⁻³ M, so pH is about 2.87.
2. At 12.50 mL, the acid and its conjugate base are present in equal amounts. The buffer equation gives pH ≈ pKₐ ≈ 4.74.
3. At 25.00 mL, 0.0500 M acetate hydrolyzes. Use $`K_{\mathrm b}=K_{\mathrm w}/K_{\mathrm a}`$ and estimate hydroxide from the square root of $`K_{\mathrm b}`$ times the acetate concentration. The pH is about 8.72.
4. At 37.50 mL, excess strong base dominates. Hydroxide is about 0.0200 M and pH is 12.30.

```math
\mathrm{CH_3CO_2^-+H_2O\rightleftharpoons CH_3CO_2H+OH^-},\quad K_{\mathrm b}=K_{\mathrm w}/K_{\mathrm a}
```

### Check your understanding 14.22

Titrate 50.0 mL of 0.100 M formic acid with 0.200 M NaOH. Find pH after 0.00, 15.0, 25.00 and 30.0 mL.

<details>
<summary>Show solution</summary>

The textbook gives approximate pH values of 2.37, 3.92, 8.29 and 12.097.

</details>

Both curves below use a 25.00 mL sample of 0.100 M acid and 0.100 M NaOH. With the same number of initial acid moles, the equivalence volumes are equal. The stronger acid starts lower, while the acetate system has a buffer region and a basic equivalence point.

**Table 14.1 · pH along the two titrations**

| NaOH (mL) | NaOH (mol) | pH · HCl | pH · CH₃CO₂H |
| --- | --- | --- | --- |
| 0.0 | 0.0 | 1.00 | 2.87 |
| 5.0 | 0.00050 | 1.18 | 4.14 |
| 10.0 | 0.00100 | 1.37 | 4.57 |
| 15.0 | 0.00150 | 1.60 | 4.92 |
| 20.0 | 0.00200 | 1.95 | 5.35 |
| 22.0 | 0.00220 | 2.20 | 5.61 |
| 24.0 | 0.00240 | 2.69 | 6.13 |
| 24.5 | 0.00245 | 3.00 | 6.44 |
| 24.9 | 0.00249 | 3.70 | 7.14 |
| 25.0 | 0.00250 | 7.00 | 8.72 |
| 25.1 | 0.00251 | 10.30 | 10.30 |
| 25.5 | 0.00255 | 11.00 | 11.00 |
| 26.0 | 0.00260 | 11.29 | 11.29 |
| 28.0 | 0.00280 | 11.75 | 11.75 |
| 30.0 | 0.00300 | 11.96 | 11.96 |
| 35.0 | 0.00350 | 12.22 | 12.22 |
| 40.0 | 0.00400 | 12.36 | 12.36 |
| 45.0 | 0.00450 | 12.46 | 12.46 |
| 50.0 | 0.00500 | 12.52 | 12.52 |

> [Figure 14.18](<https://classtodo.com/science/acid-base-titrations#figure-14-18>). The equivalence volume is the same but the equivalence pH is different.

## Choosing an indicator

An acid–base indicator is a weak acid or base whose two forms have different colors. Their ratio changes with pH. The visible transition commonly spans about one pH unit on either side of the indicator's pKₐ. Choose the range by comparing it with the steep part of the curve, not by assuming every equivalence point has pH 7.

```math
\mathrm{HIn+H_2O\rightleftharpoons H_3O^++In^-},\quad \frac{[\mathrm{In^-}]}{[\mathrm{HIn}]}=10^{\mathrm{pH}-\mathrm pK_{\mathrm a}}
```

> [Figure 14.19](<https://classtodo.com/science/acid-base-titrations#figure-14-19>). The two forms of an indicator have distinct colors.

> [Figure 14.20](<https://classtodo.com/science/acid-base-titrations#figure-14-20>). Choose an indicator whose transition occurs near the steep rise.

For the strong-acid example, methyl orange, litmus and phenolphthalein can all signal the steep rise, though methyl orange is less sharp to read. For acetic acid, methyl orange completes its transition too early, and litmus also changes substantially before equivalence. Phenolphthalein changes from colorless to pink within the useful steep region.

## OpenStax

Paul Flowers, Klaus Theopold, Richard Langley, William R. Robinson. OpenStax. [Chemistry 2e · 14.7 Acid–base titrations](<https://openstax.org/books/chemistry-2e/pages/14-7-acid-base-titrations>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/science/acid-base-titrations>).

Access for free at <https://openstax.org/books/chemistry-2e/pages/1-introduction>
