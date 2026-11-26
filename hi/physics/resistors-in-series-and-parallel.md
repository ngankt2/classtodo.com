# श्रेणी और समांतर क्रम में प्रतिरोधक

समतुल्य प्रतिरोध निकालें और दिष्ट धारा वाले परिपथों में विभवांतर, धारा और शक्ति ज्ञात करें।

## समतुल्य श्रेणी परिपथ

श्रेणी परिपथ में धारा का एक ही मार्ग है। सभी अवयवों में समान धारा बहती है और उनके विभवपात का योग स्रोत के विभवांतर के बराबर है। एक संपर्क खोलने पर पूरे परिपथ की धारा रुक जाती है।

> [चित्र 10.11](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-11>). श्रेणी और समांतर संयोजन

> [चित्र 10.12](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-12>). समतुल्य श्रेणी परिपथ

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [चित्र 10.13](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-13>). श्रेणी में पाँच प्रतिरोधक

### उदाहरण 10.2 · श्रेणी में पाँच प्रतिरोधक

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## समतुल्य समांतर परिपथ

समांतर शाखाएँ उन्हीं दो संधियों के बीच जुड़ी होती हैं, इसलिए उनका विभवांतर समान है। स्रोत की धारा शाखाओं की धाराओं का योग है। एक और चालक शाखा जोड़ने पर समतुल्य प्रतिरोध घटता है।

> [चित्र 10.14](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-14>). समतुल्य समांतर परिपथ

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### उदाहरण 10.3 · समतुल्य समांतर परिपथ

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## मिश्रित परिपथ का सरलीकरण

हर समूह को उसके समतुल्य प्रतिरोध से बदलें और फिर अलग-अलग धाराएँ तथा विभवांतर निकालें। जाँचें कि स्रोत की शक्ति कुल क्षयित शक्ति के बराबर है। वास्तविक तारों में भार लगने पर भी विभवपात होता है।

### विद्युत शक्ति

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · सारणी 10.1**

|  | श्रेणीक्रम | समानांतर |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [चित्र 10.15](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-15>). मिश्रित परिपथ का सरलीकरण

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [चित्र 10.16](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-16>). समांतर समूह के साथ श्रेणी का प्रतिरोधक

### उदाहरण 10.4 · समांतर समूह के साथ श्रेणी का प्रतिरोधक

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [चित्र 10.17](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-17>). आपूर्ति तारों पर विभवपात

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [चित्र 10.18](<https://classtodo.com/hi/science/resistors-in-series-and-parallel#figure-10-18>). स्रोत का विभवांतर ज्ञात करना

### उदाहरण 10.5 · स्रोत का विभवांतर ज्ञात करना

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

Rewritten स्पष्टीकरण और captions के साथ ClassTodo अनुकूलन। [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/hi/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
