# Ondas estacionarias y resonancia

Identifica los nodos, los vientres y las frecuencias de resonancia de una cuerda tensa y comprueba tus predicciones en StringLab.

## Objetivos de aprendizaje

- Explica cómo se superponen dos ondas viajeras para producir un patrón estacionario.
- Localiza los nodos y los vientres, y calcula las frecuencias de los modos normales de una cuerda tensa.
- Reconoce las ondas estacionarias y la resonancia en barras, instrumentos musicales y estructuras.

## Cómo se forman las ondas estacionarias

En una onda estacionaria, unos puntos permanecen inmóviles aunque el medio oscile en otros. Este patrón puede formarse cuando dos ondas de igual amplitud y frecuencia se propagan en sentidos opuestos por el mismo medio. En una cuerda, una de ellas puede ser la reflexión de la otra.

La resonancia aparece cuando la frecuencia de excitación periódica está cerca de una frecuencia natural del sistema. Un empujón dado a tiempo aumenta la amplitud de un columpio. De manera similar, un excitador unido a una cuerda puede producir una onda estacionaria de gran amplitud. Las vibraciones también generan patrones fijos en la superficie de un líquido, como muestra la figura 16.25.

> [Figura 16.25](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-25>). Las vibraciones de un ventilador cuadrado producen ondas estacionarias en la superficie de la leche. La luz reflejada de una lámpara permite ver el patrón. Fotografía de David Chelton, alojada en OpenStax.

> [Figura 16.26](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-26>). La onda roja viaja a la izquierda, la azul a la derecha y la curva negra representa la suma. Las dos se refuerzan al inicio del ciclo y a medio período. Se anulan al cuarto y a los tres cuartos del período.

Las dos ondas de la figura 16.26 se propagan a lo largo del eje $`x`$. Sea $`A`$ la amplitud de cada onda, $`k=2\pi/\lambda`$ el número de onda y $`\omega=2\pi/T`$ la frecuencia angular para el período $`T`$. El signo menos del término temporal indica propagación hacia $`x`$ positivo. El signo más indica propagación hacia $`x`$ negativo.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Aplica la identidad trigonométrica $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Los dos términos que contienen $`\cos(kx)\sin(\omega t)`$ se anulan y los otros dos se suman.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

En la ecuación 16.14, el factor seno determina cómo varía la amplitud con la posición. El factor temporal hace que dos segmentos vecinos entre nodos oscilen en oposición de fase. Las ondas se refuerzan cuando $`t=nT/2`$ para $`n=0,1,2,\ldots`$. En $`t=T/4,\,3T/4,\,5T/4,\ldots`$, toda la cuerda pasa simultáneamente por el equilibrio.

## Nodos y vientres

El desplazamiento de un nodo es cero en todo momento. Para encontrar los nodos, impón $`\sin(kx)=0`$, de modo que $`kx=n\pi`$. Un vientre se encuentra a mitad de camino entre dos nodos vecinos, donde $`\lvert\sin(kx)\rvert=1`$. Su desplazamiento varía entre $`-2A`$ y $`2A`$ si cada onda viajera tiene amplitud $`A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Figura 16.27](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-27>). Los puntos rojos son nodos, separados por media longitud de onda. Los azules son vientres, a un cuarto de longitud de onda del nodo más próximo.

La figura 16.27 muestra nodos en $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ y vientres en $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. El perfil de la cuerda cambia con el tiempo, pero estas posiciones permanecen fijas.

## Modos normales de una cuerda tensa

Al pulsar una cuerda con ambos extremos fijos, los pulsos se reflejan en los dos extremos. En el montaje de la figura 16.28, un excitador hace vibrar la cuerda. La polea impone un extremo fijo en el lado opuesto. El extremo conectado al excitador se mueve muy poco, por lo que puede aproximarse como un segundo nodo. Entre estos puntos, la cuerda tiene longitud $`L`$ y densidad lineal uniforme $`\mu`$.

> [Figura 16.28](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-28>). La masa suspendida proporciona la tensión. El tramo que vibra tiene longitud L y densidad lineal uniforme. Cada extremo del tramo se considera un nodo.

Si la polea no tiene rozamiento y la masa suspendida está en reposo, la tensión $`F_T`$ es igual al peso $`mg`$. Para hallar la rapidez de propagación, se usa la ecuación 16.7 del libro.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Una cuerda fija en ambos extremos debe tener un nodo en cada uno. Por tanto, su longitud debe contener un número entero de medias longitudes de onda. Con un vientre, $`\lambda_1=2L`$ y $`f_1=v/(2L)`$. Con dos vientres, $`\lambda_2=L`$ y $`f_2=2f_1`$. Los modos con tres y cuatro vientres tienen longitudes de onda $`2L/3`$ y $`L/2`$, y frecuencias $`3f_1`$ y $`4f_1`$, respectivamente.

> [Figura 16.29](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-29>). En la misma cuerda, los cuatro primeros modos normales contienen entre una y cuatro medias longitudes de onda. Los dibujos tienen la misma amplitud para facilitar la comparación.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Los modos normales son los perfiles de onda estacionaria permitidos por las condiciones de contorno. Sus frecuencias son las frecuencias naturales. $`f_1`$ es la frecuencia fundamental, o primer armónico. Los modos superiores se llaman sobretonos. El segundo armónico es el primer sobretono, y el tercero es el segundo sobretono.

## Cómo calcular las tres primeras frecuencias de resonancia

### Ejemplo 16.7 · Ondas estacionarias en una cuerda

Un excitador hace vibrar una cuerda con $`L=2.00\,\mathrm{m}`$ y $`\mu=0.006\,\mathrm{kg/m}`$. Una masa de $`2.00\,\mathrm{kg}`$ cuelga del extremo de la cuerda que pasa por una polea ideal. Halla la rapidez de propagación, esboza los tres primeros modos con sus longitudes de onda y calcula las tres frecuencias de excitación.

> [Figura 16.30](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-30>). Un excitador regulable hace vibrar la cuerda en el ejemplo 16.7. La masa suspendida determina la tensión.

1. Usa el peso de la masa suspendida para determinar la tensión y calcular la rapidez de propagación.
2. Empieza con media longitud de onda entre los nodos. Añade otra media longitud de onda para cada modo siguiente. La figura 16.31 muestra por qué añadir un cuarto de longitud de onda incumpliría la condición de extremo fijo.
3. Aplica $`f=v/\lambda`$ a cada modo.

> [Figura 16.31](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-31>). En el perfil de la izquierda hay un nodo en cada extremo fijo. El de la derecha requeriría un vientre en el punto de sujeción derecho.

### Solución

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

> [Ilustración](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-first-three-modes>). Diagrama de la solución del ejemplo 16.7. En la cuerda caben una, dos o tres medias longitudes de onda.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

En el ejemplo se cambia la frecuencia de excitación mientras se mantienen la tensión y la rapidez de propagación. Si mantienes fija la frecuencia de excitación y cambias la masa suspendida, la rapidez cambia y otro modo puede entrar en resonancia.

## ¿Qué cambia con las condiciones de contorno?

### Comprueba lo que has aprendido 16.7

Las ecuaciones 16.15 y 16.16 se obtuvieron para una cuerda con un nodo en cada extremo. ¿También dan las frecuencias no nulas si los dos extremos son vientres? ¿Cómo cambian los perfiles?

<details>
<summary>Ver la resolución</summary>

Sí. Dos vientres vecinos están separados por media longitud de onda, igual que dos nodos vecinos. Por tanto, se mantiene $`L=n\lambda/2`$. Con un factor espacial de tipo coseno, hay un vientre en cada extremo.

</details>

> [Figura 16.32](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-32>). Ambas disposiciones muestran una longitud de onda a lo largo de la barra. Los apoyos están en los nodos. Los extremos son nodos en (a) y vientres en (b).

> [Figura 16.33](<https://classtodo.com/es/science/standing-waves-and-resonance#figure-16-33>). La longitud de onda es la distancia entre los dos puntos más cercanos en los que se repiten tanto el desplazamiento como la pendiente.

La barra de la figura 16.32(a) puede vibrar en el modo $`\lambda=2L`$ y en el modo representado $`\lambda=L`$. En la figura 16.32(b), los apoyos en $`L/4`$ y $`3L/4`$ imponen dos nodos adicionales. Esto excluye el modo $`\lambda=2L`$, que solo tendría un nodo interior en $`L/2`$. Fuera de la resonancia, la barra aún puede vibrar, normalmente con menor amplitud para la misma excitación.

StringLab también permite comparar un extremo fijo con uno libre. Con un nodo en un extremo y un vientre en el otro, debe caber un número impar de cuartos de longitud de onda, de modo que $`L=(2n-1)\lambda/4`$. Las frecuencias permitidas son los múltiplos impares de $`v/(4L)`$.

## Resonancia en otros sistemas

Las columnas de aire de instrumentos como la flauta pueden entrar en resonancia. Los ingenieros también aprovechan la resonancia para diagnosticar vibraciones en máquinas. Graban el sonido y usan el análisis de Fourier para localizar picos de frecuencia. Comparar esos picos con las frecuencias naturales de cada pieza ayuda a localizar el origen de la vibración. Cambiar las dimensiones o el material de una pieza puede desplazar sus frecuencias de resonancia.

Las sacudidas de un sismo pueden excitar un edificio o una cubierta de gran luz cerca de una de sus frecuencias naturales y amplificar sus vibraciones. Las ondas sísmicas reflejadas pueden reforzarse en unos lugares y anularse en otros. Por eso, la intensidad de las sacudidas puede cambiar en distancias cortas.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Ondas estacionarias y resonancia](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adaptación de ClassTodo con explicaciones y pies de figura reelaborados. Publicada bajo la licencia [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/es/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
