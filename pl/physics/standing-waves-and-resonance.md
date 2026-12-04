# Fale stojące i rezonans

Wyznacz węzły, strzałki drgań i częstotliwości rezonansowe napiętej struny, a następnie sprawdź swoje przewidywania w StringLab.

## Cele nauki

- Wyjaśnij, jak nałożenie dwóch fal biegnących tworzy nieruchomy w przestrzeni wzór.
- Wyznacz węzły i strzałki drgań oraz oblicz częstotliwości modów własnych napiętej struny.
- Rozpoznaj fale stojące i rezonans w prętach, instrumentach muzycznych i konstrukcjach.

## Jak powstają fale stojące

W fali stojącej niektóre punkty pozostają nieruchome, mimo że pozostałe części ośrodka drgają. Taka fala może powstać, gdy dwie fale o tej samej amplitudzie i częstotliwości rozchodzą się w tym samym ośrodku w przeciwnych kierunkach. Na strunie jedna fala może być odbiciem drugiej.

Rezonans występuje, gdy częstotliwość okresowego wymuszenia jest bliska częstotliwości własnej układu. Pchnięcie huśtawki we właściwej chwili zwiększa amplitudę jej ruchu. Podobnie wzbudnik przyłączony do struny może wytworzyć falę stojącą o dużej amplitudzie. Drgania mogą też tworzyć nieruchome wzory na powierzchni cieczy, jak na rysunku 16.25.

> [Rysunek 16.25](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-25>). Drgania kwadratowego wentylatora wywołują fale stojące na powierzchni mleka. Światło odbite od powierzchni uwidacznia wzór. Zdjęcie autorstwa David Chelton, udostępnione przez OpenStax.

> [Rysunek 16.26](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-26>). Czerwona fala biegnie w lewo, niebieska w prawo, a czarna linia przedstawia ich sumę. Na początku i w połowie okresu fale się wzmacniają. Po jednej czwartej i trzech czwartych okresu fale się znoszą.

Dwie fale na rysunku 16.26 rozchodzą się wzdłuż osi $`x`$. Niech $`A`$ oznacza amplitudę każdej z nich, $`k=2\pi/\lambda`$ liczbę falową, a $`\omega=2\pi/T`$ częstość kołową odpowiadającą okresowi $`T`$. Minus w członie czasowym oznacza propagację w dodatnim kierunku osi $`x`$, a plus w ujemnym kierunku osi $`x`$.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Zastosuj tożsamość trygonometryczną $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Dwa składniki zawierające $`\cos(kx)\sin(\omega t)`$ znoszą się, a pozostałe dwa się sumują.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

We wzorze 16.14 czynnik sinusoidalny określa zależność amplitudy od położenia. Czynnik czasowy sprawia, że sąsiednie odcinki między węzłami drgają w przeciwfazie. Fale wzmacniają się dla $`t=nT/2`$ przy $`n=0,1,2,\ldots`$. W chwili $`t=T/4,\,3T/4,\,5T/4,\ldots`$ wszystkie punkty struny jednocześnie przechodzą przez położenie równowagi.

## Węzły i strzałki drgań

Wychylenie węzła jest zawsze zerowe. Aby znaleźć węzły, przyjmij $`\sin(kx)=0`$. Otrzymasz $`kx=n\pi`$. Strzałka drgań leży w połowie odległości między sąsiednimi węzłami, gdzie $`\lvert\sin(kx)\rvert=1`$. Jeśli amplituda każdej fali biegnącej wynosi $`A`$, wychylenie w strzałce zmienia się od $`-2A`$ do $`2A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Rysunek 16.27](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-27>). Czerwone punkty to węzły odległe od siebie o pół długości fali. Niebieskie punkty to strzałki oddalone o ćwierć długości fali od najbliższego węzła.

Rysunek 16.27 pokazuje węzły w punktach $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ oraz strzałki w punktach $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. Kształt struny zmienia się w czasie, ale położenie tych punktów pozostaje stałe.

## Mody własne napiętej struny

Po szarpnięciu struny impulsy odbijają się od obu zamocowanych końców. W doświadczeniu z rysunku 16.28 strunę wprawia w ruch wzbudnik drgań. Bloczek wyznacza zamocowany koniec po przeciwnej stronie. Koniec przy wzbudniku porusza się na tyle mało, że w przybliżeniu uznaje się go za drugi węzeł. Między końcami struna ma długość $`L`$ i stałą masę na jednostkę długości $`\mu`$.

> [Rysunek 16.28](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-28>). Ciężarek nadaje strunie naciąg. Drgający odcinek ma długość L i stałą masę na jednostkę długości. Oba końce odcinka traktujemy jako węzły.

Jeśli na bloczku nie ma tarcia, a ciężarek jest nieruchomy, siła naciągu $`F_T`$ jest równa ciężarowi $`mg`$. Prędkość rozchodzenia się fali wyznacza wzór 16.7 z podręcznika.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Na każdym zamocowanym końcu występuje węzeł. Na strunie musi się więc mieścić całkowita liczba połówek długości fali. Dla jednej strzałki drgań mamy $`\lambda_1=2L`$ i $`f_1=v/(2L)`$. Dwie strzałki dają $`\lambda_2=L`$ i $`f_2=2f_1`$. Modom z trzema i czterema strzałkami odpowiadają długości fal $`2L/3`$ i $`L/2`$ oraz częstotliwości $`3f_1`$ i $`4f_1`$.

> [Rysunek 16.29](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-29>). W czterech pierwszych modach własnych na tej samej strunie mieści się od jednej do czterech połówek długości fali. Dla ułatwienia porównania kształtów amplitudy na rysunkach są jednakowe.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Mody własne to kształty fali stojącej spełniające warunki brzegowe. Ich częstotliwości nazywamy częstotliwościami własnymi. $`f_1`$ to częstotliwość podstawowa, czyli pierwsza harmoniczna. Wyższe mody nazywamy alikwotami. Druga harmoniczna to pierwszy alikwot, a trzecia harmoniczna to drugi alikwot.

## Obliczanie trzech pierwszych częstotliwości rezonansowych

### Przykład 16.7 · Fale stojące na strunie

Wzbudnik wprawia w drgania strunę o parametrach $`L=2.00\,\mathrm{m}`$ i $`\mu=0.006\,\mathrm{kg/m}`$. Struna przechodzi przez idealny bloczek i podtrzymuje ciężarek o masie $`2.00\,\mathrm{kg}`$. Wyznacz prędkość fali, naszkicuj trzy pierwsze mody i zaznacz ich długości fal, a następnie oblicz trzy częstotliwości wymuszenia.

> [Rysunek 16.30](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-30>). W przykładzie 16.7 regulowany wzbudnik wprawia strunę w drgania. Masa ciężarka określa siłę naciągu.

1. Na podstawie ciężaru zawieszonego odważnika wyznacz siłę naciągu i oblicz prędkość fali.
2. Zacznij od połowy długości fali między dwoma węzłami. Dla następnego modu dodaj kolejną połowę długości fali. Rysunek 16.31 pokazuje, dlaczego dodanie ćwierci długości fali naruszyłoby warunek zamocowanego końca.
3. Użyj $`f=v/\lambda`$ dla każdego modu.

> [Rysunek 16.31](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-31>). W lewym kształcie na każdym zamocowanym końcu jest węzeł. Prawy kształt wymagałby strzałki w punkcie zamocowania po prawej.

### Rozwiązanie

```math
\begin{aligned}
        v&=\sqrt{\frac{mg}{\mu}}\\
         &=\sqrt{\frac{(2.00\,\mathrm{kg})(9.8\,\mathrm{m/s^2})}{0.006\,\mathrm{kg/m}}}\\
         &\approx57.15\,\mathrm{m/s}
      \end{aligned}
```

```math
\begin{aligned}
        \lambda_1&=4.00\,\mathrm{m}\\
        \lambda_2&=2.00\,\mathrm{m}\\
        \lambda_3&=\frac{4.00}{3}\,\mathrm{m}\approx1.33\,\mathrm{m}
      \end{aligned}
```

> [Ilustracja](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-first-three-modes>). Schemat rozwiązania przykładu 16.7. Na strunie mieści się jedna, dwie lub trzy połówki długości fali.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

W przykładzie zmieniamy częstotliwość wymuszenia przy stałym naciągu i stałej prędkości fali. Przy stałej częstotliwości wymuszenia można zmienić masę ciężarka. Zmieni to prędkość fali i może doprowadzić do rezonansu innego modu.

## Co się zmienia przy innych warunkach brzegowych?

### Sprawdź, czy rozumiesz 16.7

Wzory 16.15 i 16.16 wyprowadzono dla węzłów na obu końcach. Czy dają również częstotliwości niezerowe, gdy na obu końcach znajdują się strzałki drgań? Jak zmienią się kształty modów?

<details>
<summary>Pokaż rozwiązanie</summary>

Tak. Dwie sąsiednie strzałki, podobnie jak dwa sąsiednie węzły, dzieli pół długości fali. Nadal obowiązuje więc $`L=n\lambda/2`$. Przestrzenny czynnik w postaci cosinusa daje strzałki na obu końcach.

</details>

> [Rysunek 16.32](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-32>). W obu ustawieniach na pręcie mieści się jedna długość fali. Podpory znajdują się w węzłach. W (a) końce są węzłami, a w (b) strzałkami.

> [Rysunek 16.33](<https://classtodo.com/pl/science/standing-waves-and-resonance#figure-16-33>). Długość fali to odległość między dwoma najbliższymi punktami, w których powtarzają się zarówno wychylenie, jak i nachylenie wykresu.

Pręt na rysunku 16.32(a) może drgać zarówno w modzie $`\lambda=2L`$, jak i w przedstawionym modzie $`\lambda=L`$. Na rysunku 16.32(b) podpory w punktach $`L/4`$ i $`3L/4`$ wymagają dodatkowych węzłów. Wyklucza to mod $`\lambda=2L`$, który miałby tylko jeden wewnętrzny węzeł w punkcie $`L/2`$. Poza rezonansem pręt może nadal drgać, lecz przy tym samym wymuszeniu jego amplituda jest zwykle mniejsza.

W StringLab możesz też porównać koniec zamocowany z końcem swobodnym. Jeden węzeł i jedna strzałka na przeciwnych końcach oznaczają, że długość struny mieści nieparzystą liczbę ćwierci długości fali, czyli $`L=(2n-1)\lambda/4`$. Dozwolone częstotliwości są nieparzystymi wielokrotnościami $`v/(4L)`$.

## Rezonans w innych układach

Słupy powietrza we fletach i innych instrumentach mogą wpadać w rezonans. Inżynierowie wykorzystują rezonans także do diagnozowania drgań maszyn. Rejestrują dźwięk i za pomocą analizy Fouriera identyfikują wyraźne maksima w widmie. Porównanie tych częstotliwości z częstotliwościami własnymi części pomaga znaleźć źródło drgań. Zmiana wymiarów lub materiału części może przesunąć jej częstotliwości rezonansowe.

Wstrząsy sejsmiczne mogą wzbudzić drgania budynku lub dachu o dużej rozpiętości z częstotliwością bliską własnej. Wówczas drgania się nasilają. Odbite fale sejsmiczne miejscami się wzmacniają, a gdzie indziej znoszą. Dlatego siła wstrząsów może różnić się nawet na małych odległościach.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Fale stojące i rezonans](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adaptacja ClassTodo ze zmienionymi objaśnieniami i podpisami pod ilustracjami. Udostępniono na licencji [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/pl/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
