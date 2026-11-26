# المقاومات على التوالي والتوازي

احسب المقاومة المكافئة وتوقّع الجهد والتيار والقدرة في دوائر التيار المستمر.

## دائرة التوالي المكافئة

لدائرة التوالي مسار واحد. يمر التيار نفسه في جميع العناصر ويبلغ مجموع هبوط الجهد جهد المصدر. يؤدي فتح أي وصلة إلى انقطاع التيار في الدائرة كلها.

> [الشكل 10.11](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-11>). توصيل على التوالي والتوازي

> [الشكل 10.12](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-12>). دائرة التوالي المكافئة

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [الشكل 10.13](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-13>). خمس مقاومات على التوالي

### مثال 10.2 · خمس مقاومات على التوالي

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## دائرة التوازي المكافئة

تتصل الفروع المتوازية بالعقدتين نفسيهما، ولذلك تتساوى جهودها. تيار المصدر هو مجموع تيارات الفروع. وتقل المقاومة المكافئة بإضافة فرع موصل.

> [الشكل 10.14](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-14>). دائرة التوازي المكافئة

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### مثال 10.3 · دائرة التوازي المكافئة

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## اختزال دائرة مركبة

استبدل كل مجموعة بمقاومتها المكافئة ثم احسب التيار والجهد لكل عنصر. تحقّق من أن قدرة المصدر تساوي مجموع القدرة المبدّدة. تسبب الأسلاك الحقيقية أيضًا هبوطًا في الجهد عند وجود حمل.

### القدرة الكهربائية

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · الجدول 10.1**

|  | توالٍ | التوازي |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [الشكل 10.15](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-15>). اختزال دائرة مركبة

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [الشكل 10.16](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-16>). مجموعة توازٍ مع مقاومة على التوالي

### مثال 10.4 · مجموعة توازٍ مع مقاومة على التوالي

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [الشكل 10.17](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-17>). هبوط الجهد في أسلاك التغذية

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [الشكل 10.18](<https://classtodo.com/ar/science/resistors-in-series-and-parallel#figure-10-18>). إيجاد جهد المصدر

### مثال 10.5 · إيجاد جهد المصدر

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

ClassTodo adaptation with rewritten explanations and captions. Licensed under [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ar/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
