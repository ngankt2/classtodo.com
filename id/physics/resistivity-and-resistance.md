# Resistivitas dan hambatan

Pelajari pengaruh bahan, ukuran, dan suhu kawat terhadap hambatannya.

## Panjang dan luas penampang

Resistivitas adalah sifat bahan. Pada kawat seragam, panjang yang lebih besar menaikkan hambatan, sedangkan penampang yang lebih luas menurunkannya. Konduktivitas adalah kebalikan resistivitas.

> [Gambar 9.13](<https://classtodo.com/id/science/resistivity-and-resistance#figure-9-13>). Penghantar seragam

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

> [Gambar 9.14](<https://classtodo.com/id/science/resistivity-and-resistance#figure-9-14>). Simbol resistor

> [Gambar 9.15](<https://classtodo.com/id/science/resistivity-and-resistance#figure-9-15>). Panjang dan luas penampang

**OpenStax · Tabel 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Contoh 9.5 · Penghantar seragam

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Termistor

Di sekitar suhu acuan, pendekatan linear sering memadai. Koefisien suhu kebanyakan logam positif, sedangkan pada sebagian semikonduktor negatif. Termistor memanfaatkan perubahan hambatan untuk mengukur suhu.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Gambar 9.17](<https://classtodo.com/id/science/resistivity-and-resistance#figure-9-17>). Termistor

### Contoh 9.6 · Termistor

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Kabel koaksial

Gelang warna resistor menunjukkan nilai dan toleransi. Hambatan sensor regangan berubah saat diregangkan. Pada kabel koaksial, arus bocor antar penghantar menembus isolasi secara radial melalui permukaan silinder.

> [Gambar 9.16](<https://classtodo.com/id/science/resistivity-and-resistance#figure-9-16>). Gelang warna resistor

> [Ilustrasi](<https://classtodo.com/id/science/resistivity-and-resistance#figure-strain-gauge>). Sensor regangan

> [Gambar 9.18](<https://classtodo.com/id/science/resistivity-and-resistance#figure-9-18>). Kabel koaksial

### Contoh 9.7 · Kabel koaksial

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/id/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
