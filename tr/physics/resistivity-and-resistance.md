# Özdirenç ve elektriksel direnç

Telin malzemesinin, boyutlarının ve sıcaklığının direnci nasıl etkilediğini inceleyin.

## Uzunluk ve kesit alanı

Özdirenç malzemeye özgü bir özelliktir. Düzgün bir tel uzadıkça direnci artar, kesit alanı büyüdükçe direnci azalır. Öziletkenlik, özdirencin tersidir.

> [Şekil 9.13](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-9-13>). Düzgün iletken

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

> [Şekil 9.14](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-9-14>). Direnç sembolleri

> [Şekil 9.15](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-9-15>). Uzunluk ve kesit alanı

**OpenStax · Tablo 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Example 9.5 · Düzgün iletken

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Termistörler

Referans sıcaklığına yakın değerlerde doğrusal yaklaşım çoğu zaman yeterlidir. Çoğu metalin sıcaklık katsayısı pozitif, bazı yarı iletkenlerinki negatiftir. Termistörler direnç değişiminden sıcaklığı ölçer.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Şekil 9.17](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-9-17>). Termistörler

### Example 9.6 · Termistörler

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Koaksiyel kablo

Direnç üzerindeki renk bantları değeri ve toleransı gösterir. Gerinim ölçerin direnci uzatılınca değişir. Koaksiyel kabloda iletkenler arasındaki kaçak akım, yalıtkanı silindirik yüzeyler üzerinden radyal yönde geçer.

> [Şekil 9.16](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-9-16>). Direnç renk bantları

> [Illustration](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-strain-gauge>). Gerinim ölçer

> [Şekil 9.18](<https://classtodo.com/tr/science/resistivity-and-resistance#figure-9-18>). Koaksiyel kablo

### Example 9.7 · Koaksiyel kablo

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo yeniden yazılı açıklamalar ve komutlar ile adaptasyon. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/tr/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
