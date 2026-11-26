# Seri ve paralel bağlı dirençler

Eşdeğer direnci hesaplayın ve doğru akım devrelerinde gerilim, akım ve gücü bulun.

## Eşdeğer seri devre

Seri devrede tek akım yolu vardır. Her elemandan aynı akım geçer ve gerilim düşümlerinin toplamı kaynak gerilimine eşittir. Bir bağlantı açılırsa devrenin tamamındaki akım durur.

> [Şekil 10.11](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-11>). Seri ve paralel bağlantılar

> [Şekil 10.12](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-12>). Eşdeğer seri devre

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Şekil 10.13](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-13>). Seri bağlı beş direnç

### Example 10.2 · Seri bağlı beş direnç

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Eşdeğer paralel devre

Paralel kollar aynı iki düğüme bağlıdır ve gerilimleri eşittir. Kaynak akımı kol akımlarının toplamıdır. İletken bir kol eklemek eşdeğer direnci azaltır.

> [Şekil 10.14](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-14>). Eşdeğer paralel devre

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Example 10.3 · Eşdeğer paralel devre

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Karma devrenin sadeleştirilmesi

Her grubu eşdeğer direnciyle değiştirin, sonra tek tek elemanların akım ve gerilimlerini hesaplayın. Kaynak gücünün toplam harcanan güce eşit olduğunu kontrol edin. Gerçek teller de yük altında gerilim düşümüne neden olur.

### Elektriksel güç

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Tablo 10.1**

|  | Seri | Paralel |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Şekil 10.15](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-15>). Karma devrenin sadeleştirilmesi

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Şekil 10.16](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-16>). Seri dirençle birlikte paralel grup

### Example 10.4 · Seri dirençle birlikte paralel grup

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Şekil 10.17](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-17>). Besleme tellerindeki gerilim düşümü

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Şekil 10.18](<https://classtodo.com/tr/science/resistors-in-series-and-parallel#figure-10-18>). Kaynak geriliminin bulunması

### Example 10.5 · Kaynak geriliminin bulunması

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo yeniden yazılı açıklamalar ve komutlar ile adaptasyon. [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/tr/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
