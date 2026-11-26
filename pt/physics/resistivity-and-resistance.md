# Resistividade e resistência

Veja como o material, as dimensões e a temperatura de um fio afetam sua resistência.

## Comprimento e área da seção transversal

A resistividade é uma propriedade do material. Em um fio uniforme, um comprimento maior aumenta a resistência, enquanto uma área transversal maior a reduz. A condutividade é o inverso da resistividade.

> [Figura 9.13](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-9-13>). Condutor uniforme

```math
\vec{J}=\sigma\vec{E},\quad \rho=\frac{1}{\sigma}
```

```math
\rho=\frac{E}{J}\tag{9.6}
```

```math
R=\frac{V}{I}\tag{9.8}
```

```math
R=\rho\frac{L}{A}\tag{9.9}
```

> [Figura 9.14](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-9-14>). Símbolos de resistores

> [Figura 9.15](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-9-15>). Comprimento e área da seção transversal

**OpenStax · Tabela 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Exemplo 9.5 · Condutor uniforme

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Termistores

Perto de uma temperatura de referência, uma aproximação linear costuma servir. A maioria dos metais tem coeficiente de temperatura positivo e alguns semicondutores têm coeficiente negativo. Termistores medem a temperatura pela variação da resistência.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Figura 9.17](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-9-17>). Termistores

### Exemplo 9.6 · Termistores

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Cabo coaxial

As faixas coloridas de um resistor indicam seu valor e sua tolerância. Um extensômetro muda de resistência ao ser esticado. Em um cabo coaxial, a corrente de fuga entre os condutores atravessa o isolante radialmente, por superfícies cilíndricas.

> [Figura 9.16](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-9-16>). Faixas coloridas do resistor

> [Ilustração](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-strain-gauge>). Extensômetro

> [Figura 9.18](<https://classtodo.com/pt/science/resistivity-and-resistance#figure-9-18>). Cabo coaxial

### Exemplo 9.7 · Cabo coaxial

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

Adaptação ClassTodo com explicações e legendas reescritas. Licenciado sob [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/pt/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
