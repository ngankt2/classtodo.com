# Stehende Wellen und Resonanz

Bestimme Knoten, Bäuche und Resonanzfrequenzen einer gespannten Saite und überprüfe deine Vorhersagen in StringLab.

## Lernziele

- Erklären, wie sich zwei fortlaufende Wellen zu einem ortsfesten Muster überlagern.
- Knoten und Schwingungsbäuche bestimmen und die Eigenfrequenzen einer gespannten Saite berechnen.
- Stehende Wellen und Resonanz in Stäben, Musikinstrumenten und Bauwerken erkennen.

## Wie stehende Wellen entstehen

Bei einer stehenden Welle bleiben manche Punkte in Ruhe, während andere Teile des Mediums schwingen. Das Muster kann entstehen, wenn sich zwei Wellen mit gleicher Amplitude und Frequenz im selben Medium in entgegengesetzte Richtungen ausbreiten. Auf einer Saite kann eine Welle durch Reflexion der anderen entstehen.

Resonanz tritt auf, wenn die Frequenz der periodischen Anregung nahe an einer Eigenfrequenz des Systems liegt. Ein Anschubsen im richtigen Takt vergrößert den Ausschlag einer Schaukel. Ebenso kann ein Schwingungserreger an einer Saite eine stehende Welle mit großer Amplitude erzeugen. Schwingungen können auch auf Flüssigkeitsoberflächen ortsfeste Muster bilden, wie Abbildung 16.25 zeigt.

> [Abbildung 16.25](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-25>). Die Schwingungen eines quadratischen Ventilators erzeugen stehende Wellen auf der Milchoberfläche. Das reflektierte Licht einer Lampe macht das Muster sichtbar. Foto von David Chelton, bereitgestellt von OpenStax.

> [Abbildung 16.26](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-26>). Die rote Welle läuft nach links, die blaue nach rechts. Die schwarze Kurve ist ihre Summe. Zu Beginn und nach einer halben Periode verstärken sich die Wellen. Nach einem Viertel und nach drei Vierteln der Periode löschen sie sich aus.

Die zwei Wellen in Abbildung 16.26 breiten sich entlang der $`x`$-Achse aus. $`A`$ ist die Amplitude jeder einzelnen Welle, $`k=2\pi/\lambda`$ die Wellenzahl und $`\omega=2\pi/T`$ die Kreisfrequenz zur Periodendauer $`T`$. Das Minuszeichen im Zeitglied steht für Ausbreitung in positiver $`x`$-Richtung. Das Pluszeichen steht für Ausbreitung in negativer $`x`$-Richtung.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Verwende die trigonometrische Identität $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Die beiden Terme mit $`\cos(kx)\sin(\omega t)`$ heben sich auf. Die anderen beiden addieren sich.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

In Gleichung 16.14 bestimmt der Sinusfaktor, wie die Amplitude mit dem Ort variiert. Der Zeitfaktor bewirkt, dass benachbarte Abschnitte zwischen zwei Knoten gegenphasig schwingen. Die beiden Wellen verstärken sich bei $`t=nT/2`$ für $`n=0,1,2,\ldots`$. Bei $`t=T/4,\,3T/4,\,5T/4,\ldots`$ geht die ganze Saite gleichzeitig durch ihre Gleichgewichtslage.

## Knoten und Bäuche

Die Auslenkung eines Knotens ist zu jeder Zeit null. Um die Knoten zu finden, setze $`\sin(kx)=0`$. Daraus folgt $`kx=n\pi`$. Ein Schwingungsbauch liegt mittig zwischen zwei benachbarten Knoten, wo $`\lvert\sin(kx)\rvert=1`$ gilt. Seine Auslenkung schwankt zwischen $`-2A`$ und $`2A`$, wenn jede fortlaufende Welle die Amplitude $`A`$ hat.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Abbildung 16.27](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-27>). Die roten Punkte sind Knoten im Abstand einer halben Wellenlänge. Die blauen Punkte sind Schwingungsbäuche, jeweils eine Viertelwellenlänge vom nächsten Knoten entfernt.

Abbildung 16.27 zeigt Knoten bei $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ und Schwingungsbäuche bei $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. Die Form der Saite verändert sich mit der Zeit, aber diese Positionen bleiben fest.

## Eigenschwingungen einer gespannten Saite

Beim Zupfen einer Saite werden Impulse an beiden festen Enden reflektiert. Beim Versuch in Abbildung 16.28 regt dagegen ein Schwingungserreger die Saite an. An der Umlenkrolle liegt das gegenüberliegende feste Ende. Das Ende am Erreger bewegt sich so wenig, dass es näherungsweise als zweiter Knoten gilt. Die Saite zwischen den Enden hat die Länge $`L`$ und die konstante Masse pro Länge $`\mu`$.

> [Abbildung 16.28](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-28>). Die angehängte Masse erzeugt die Spannkraft. Der schwingende Abschnitt hat die Länge L und eine gleichmäßige Masse pro Länge. Beide Enden dieses Abschnitts werden als Knoten betrachtet.

Wenn die Umlenkrolle reibungsfrei ist und die angehängte Masse ruht, ist die Spannkraft $`F_T`$ gleich der Gewichtskraft $`mg`$. Die Ausbreitungsgeschwindigkeit ergibt sich aus Gleichung 16.7 des Lehrbuchs.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Bei einer an beiden Enden befestigten Saite muss an jedem Ende ein Knoten liegen. Auf die Saite passt also eine ganzzahlige Anzahl halber Wellenlängen. Für einen Schwingungsbauch gelten $`\lambda_1=2L`$ und $`f_1=v/(2L)`$. Für zwei Bäuche gelten $`\lambda_2=L`$ und $`f_2=2f_1`$. Bei drei und vier Bäuchen sind die Wellenlängen $`2L/3`$ und $`L/2`$ und die Frequenzen $`3f_1`$ und $`4f_1`$.

> [Abbildung 16.29](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-29>). Bei den ersten vier Eigenschwingungen passen eine bis vier halbe Wellenlängen auf dieselbe Saite. Die Amplituden sind in den Zeichnungen gleich, damit sich die Muster besser vergleichen lassen.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Die Eigenschwingungen sind die durch die Randbedingungen erlaubten Muster stehender Wellen. Ihre Frequenzen heißen Eigenfrequenzen. $`f_1`$ ist die Grundfrequenz oder erste Harmonische. Die höheren Eigenschwingungen sind Obertöne. Die zweite Harmonische ist der erste Oberton, die dritte Harmonische der zweite Oberton.

## Die ersten drei Resonanzfrequenzen berechnen

### Beispiel 16.7 · Stehende Wellen auf einer Saite

Ein Schwingungserreger lässt eine Saite mit $`L=2.00\,\mathrm{m}`$ und $`\mu=0.006\,\mathrm{kg/m}`$ schwingen. Die Saite läuft über eine ideale Umlenkrolle und trägt eine Masse von $`2.00\,\mathrm{kg}`$. Berechne die Ausbreitungsgeschwindigkeit, skizziere die ersten drei Eigenschwingungen mit ihren Wellenlängen und ermittle die drei Anregungsfrequenzen.

> [Abbildung 16.30](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-30>). Ein einstellbarer Schwingungserreger regt die Saite in Beispiel 16.7 an. Die angehängte Masse bestimmt die Spannkraft.

1. Bestimme die Spannkraft aus der Gewichtskraft der angehängten Masse. Berechne daraus die Ausbreitungsgeschwindigkeit.
2. Beginne mit einer halben Wellenlänge zwischen den beiden Knoten. Füge für jede höhere Eigenschwingung eine weitere halbe Wellenlänge hinzu. Abbildung 16.31 zeigt, warum ein zusätzliches Viertel einer Wellenlänge die Randbedingung am festen Ende verletzen würde.
3. Verwende $`f=v/\lambda`$ für jede Eigenschwingung.

> [Abbildung 16.31](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-31>). Im linken Muster liegt an jedem festen Ende ein Knoten. Das rechte Muster würde einen Schwingungsbauch an der rechten Befestigung erfordern.

### Lösung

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

> [Illustration](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-first-three-modes>). Lösungsskizze zu Beispiel 16.7. Auf die Saite passen je nach Eigenschwingung eine, zwei oder drei halbe Wellenlängen.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Im Beispiel ändert sich die Anregungsfrequenz, während die Spannkraft und die Ausbreitungsgeschwindigkeit konstant bleiben. Bei konstanter Anregungsfrequenz ändert eine andere angehängte Masse die Ausbreitungsgeschwindigkeit. Dadurch kann eine andere Eigenschwingung in Resonanz geraten.

## Was ändert sich bei anderen Randbedingungen?

### Überprüfe dein Verständnis 16.7

Die Gleichungen 16.15 und 16.16 wurden für Knoten an beiden Enden hergeleitet. Liefern sie auch die von null verschiedenen Frequenzen, wenn beide Enden Schwingungsbäuche sind? Wie ändern sich die Schwingungsmuster?

<details>
<summary>Lösung anzeigen</summary>

Ja. Sowohl benachbarte Schwingungsbäuche als auch benachbarte Knoten liegen eine halbe Wellenlänge auseinander. Deshalb gilt weiterhin $`L=n\lambda/2`$. Mit einem räumlichen Kosinusfaktor liegt an beiden Enden jeweils ein Schwingungsbauch.

</details>

> [Abbildung 16.32](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-32>). In beiden dargestellten Anordnungen liegt eine Wellenlänge auf dem Stab. Die Auflager liegen an Knoten. Die Stabenden sind in (a) Knoten und in (b) Schwingungsbäuche.

> [Abbildung 16.33](<https://classtodo.com/de/science/standing-waves-and-resonance#figure-16-33>). Die Wellenlänge ist der Abstand der nächstgelegenen Punkte, an denen sowohl die Auslenkung als auch die Steigung gleich sind.

Der Stab in Abbildung 16.32(a) kann sowohl im Modus mit $`\lambda=2L`$ als auch im gezeigten Modus mit $`\lambda=L`$ schwingen. In Abbildung 16.32(b) erzwingen die Auflager bei $`L/4`$ und $`3L/4`$ zwei zusätzliche Knoten. Der Modus mit $`\lambda=2L`$ ist ausgeschlossen, weil er nur einen inneren Knoten bei $`L/2`$ hätte. Außerhalb der Resonanz kann der Stab weiter schwingen, bei gleicher Anregung meist mit geringerer Amplitude.

Mit StringLab kannst du auch ein festes Ende mit einem freien Ende vergleichen. Ein Knoten am einen und ein Schwingungsbauch am anderen Ende erfordern eine ungerade Anzahl von Viertelwellenlängen. Also gilt $`L=(2n-1)\lambda/4`$. Die zulässigen Frequenzen sind ungerade Vielfache von $`v/(4L)`$.

## Resonanz in anderen Systemen

Die Luftsäulen in Musikinstrumenten wie Flöten können in Resonanz geraten. Ingenieurinnen und Ingenieure nutzen Resonanz auch zur Diagnose von Maschinen. Sie zeichnen den Schall auf und ermitteln mit Fourier-Analyse die Frequenzen mit ausgeprägten Spitzen. Ein Vergleich mit den Eigenfrequenzen einzelner Bauteile kann die Ursache der Schwingung zeigen. Durch andere Abmessungen oder ein anderes Material lassen sich die Resonanzfrequenzen eines Bauteils verschieben.

Bei einem Erdbeben können Bodenschwingungen ein Gebäude oder ein weit gespanntes Dach nahe einer Eigenfrequenz anregen und so seine Bewegung verstärken. Reflektierte Erdbebenwellen können sich an manchen Orten verstärken und an anderen aufheben. Deshalb kann die Stärke der Erschütterung schon über kurze Entfernungen unterschiedlich sein.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Stehende Wellen und Resonanz](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Bearbeitung durch ClassTodo mit neu formulierten Erläuterungen und Bildunterschriften. Veröffentlicht unter der Lizenz [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/de/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
