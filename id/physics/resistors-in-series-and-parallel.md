# Resistor seri dan paralel

Hitung hambatan ekuivalen dan prediksi tegangan, arus, serta daya dalam rangkaian arus searah.

## Rangkaian ekuivalen seri

Rangkaian seri hanya memiliki satu lintasan. Arus yang sama melewati semua komponen dan jumlah jatuh tegangannya sama dengan tegangan sumber. Membuka satu sambungan menghentikan arus di seluruh rangkaian.

> [Gambar 10.11](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-11>). Sambungan seri dan paralel

> [Gambar 10.12](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-12>). Rangkaian ekuivalen seri

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Gambar 10.13](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-13>). Lima resistor seri

### Contoh 10.2 · Lima resistor seri

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Rangkaian ekuivalen paralel

Cabang paralel terhubung ke dua simpul yang sama sehingga tegangannya sama. Arus sumber adalah jumlah arus cabang. Menambah cabang yang menghantar menurunkan hambatan ekuivalen.

> [Gambar 10.14](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-14>). Rangkaian ekuivalen paralel

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Contoh 10.3 · Rangkaian ekuivalen paralel

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Penyederhanaan rangkaian campuran

Ganti kelompok resistor dengan hambatan ekuivalennya, lalu hitung balik arus dan tegangan setiap komponen. Pastikan daya dari sumber sama dengan daya total yang terdisipasi. Kawat nyata juga mengalami jatuh tegangan saat berbeban.

### Daya listrik

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tabel 10.1**

|  | Seri | Paralel |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Gambar 10.15](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-15>). Penyederhanaan rangkaian campuran

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Gambar 10.16](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-16>). Kelompok paralel dengan resistor seri

### Contoh 10.4 · Kelompok paralel dengan resistor seri

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Gambar 10.17](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-17>). Jatuh tegangan pada kabel sumber

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Gambar 10.18](<https://classtodo.com/id/science/resistors-in-series-and-parallel#figure-10-18>). Menentukan tegangan sumber

### Contoh 10.5 · Menentukan tegangan sumber

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/id/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
