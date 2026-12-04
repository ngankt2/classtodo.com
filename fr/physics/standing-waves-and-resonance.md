# Ondes stationnaires et résonance

Repère les nœuds, les ventres et les fréquences de résonance d’une corde tendue, puis vérifie tes prévisions dans StringLab.

## Objectifs d’apprentissage

- Expliquer comment la superposition de deux ondes progressives produit un profil qui reste en place.
- Repérer les nœuds et les ventres, puis calculer les fréquences des modes propres d’une corde tendue.
- Reconnaître les ondes stationnaires et la résonance dans des barres, des instruments de musique et des structures.

## Comment se forment les ondes stationnaires

Dans une onde stationnaire, certains points restent immobiles tandis que les autres oscillent. Ce profil peut se former lorsque deux ondes de même amplitude et de même fréquence se propagent en sens opposés dans le même milieu. Sur une corde, la seconde onde peut être la réflexion de la première.

Il y a résonance lorsque la fréquence de l’excitation périodique est proche d’une fréquence propre du système. Pousser une balançoire au bon moment augmente l’amplitude de son mouvement. De même, un excitateur relié à une corde peut y produire une onde stationnaire de grande amplitude. Les vibrations peuvent aussi créer des motifs fixes à la surface d’un liquide, comme sur la figure 16.25.

> [Figure 16.25](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-25>). Les vibrations du ventilateur carré produisent des ondes stationnaires à la surface du lait. La lumière réfléchie d’une lampe rend le motif visible. Photographie de David Chelton, hébergée par OpenStax.

> [Figure 16.26](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-26>). L’onde rouge se propage vers la gauche, l’onde bleue vers la droite et le tracé noir représente leur somme. Elles se renforcent au début du cycle et à une demi-période. Elles s’annulent à un quart et à trois quarts de période.

Les deux ondes de la figure 16.26 se propagent le long de l’axe $`x`$. Soient $`A`$ leur amplitude individuelle, $`k=2\pi/\lambda`$ le nombre d’onde et $`\omega=2\pi/T`$ la pulsation associée à la période $`T`$. Le signe moins dans le terme temporel correspond à une propagation vers les $`x`$ croissants. Le signe plus correspond au sens des $`x`$ décroissants.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Appliquons l’identité trigonométrique $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Les deux termes qui contiennent $`\cos(kx)\sin(\omega t)`$ s’annulent. Les deux autres s’additionnent.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

Dans l’équation 16.14, le facteur sinus détermine la variation de l’amplitude en fonction de la position. Le facteur temporel fait osciller deux fuseaux voisins en opposition de phase. Les deux ondes se renforcent à $`t=nT/2`$ pour $`n=0,1,2,\ldots`$. À $`t=T/4,\,3T/4,\,5T/4,\ldots`$, toute la corde passe simultanément par sa position d’équilibre.

## Nœuds et ventres

Le déplacement d’un nœud est toujours nul. Pour trouver les nœuds, on pose $`\sin(kx)=0`$, d’où $`kx=n\pi`$. Un ventre se trouve à mi-distance entre deux nœuds voisins, là où $`\lvert\sin(kx)\rvert=1`$. Son déplacement varie de $`-2A`$ à $`2A`$ si chaque onde progressive a pour amplitude $`A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Figure 16.27](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-27>). Les points rouges sont des nœuds séparés d’une demi-longueur d’onde. Les points bleus sont des ventres situés à un quart de longueur d’onde du nœud le plus proche.

La figure 16.27 montre des nœuds en $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ et des ventres en $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. Le profil de l’onde change au fil du temps, mais ces positions restent fixes.

## Modes propres d’une corde tendue

Sur une corde pincée, les impulsions se réfléchissent aux deux extrémités fixes. Dans l’expérience de la figure 16.28, un excitateur mécanique met la corde en mouvement. La poulie impose une extrémité fixe du côté opposé à l’excitateur. Comme l’extrémité entraînée bouge très peu, on l’assimile à un second nœud. Entre les deux, la corde a une longueur $`L`$ et une masse linéique uniforme $`\mu`$.

> [Figure 16.28](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-28>). La masse suspendue fournit la tension. La portion vibrante a une longueur L et une masse linéique uniforme. Chaque extrémité de cette portion est assimilée à un nœud.

Si la poulie est sans frottement et que la masse suspendue est immobile, la tension $`F_T`$ est égale au poids $`mg`$. La vitesse de propagation découle de l’équation 16.7 du manuel.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Une corde fixée à ses deux extrémités présente un nœud à chaque bout. Il faut donc qu’un nombre entier de demi-longueurs d’onde tienne sur la corde. Avec un seul fuseau, $`\lambda_1=2L`$ et $`f_1=v/(2L)`$. Avec deux fuseaux, $`\lambda_2=L`$ et $`f_2=2f_1`$. Les modes à trois et quatre fuseaux ont pour longueurs d’onde $`2L/3`$ et $`L/2`$, et pour fréquences $`3f_1`$ et $`4f_1`$, respectivement.

> [Figure 16.29](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-29>). Sur la même corde, les quatre premiers modes propres comportent entre une et quatre demi-longueurs d’onde. Les amplitudes sont identiques sur les dessins pour faciliter la comparaison des profils.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Les modes propres sont les profils d’ondes stationnaires permis par les conditions aux limites. Chacun a sa fréquence propre. $`f_1`$ est la fréquence fondamentale, ou premier harmonique. Les modes suivants correspondent aux harmoniques supérieurs. Le deuxième harmonique est le premier au-dessus du fondamental, et le troisième harmonique est le deuxième au-dessus du fondamental.

## Calculer les trois premières fréquences de résonance

### Exemple 16.7 · Ondes stationnaires sur une corde

Un excitateur fait vibrer une corde telle que $`L=2.00\,\mathrm{m}`$ et $`\mu=0.006\,\mathrm{kg/m}`$. Une masse de $`2.00\,\mathrm{kg}`$ est suspendue à la corde qui passe sur une poulie idéale. Calcule la vitesse de propagation, dessine les trois premiers modes avec leurs longueurs d’onde, puis calcule les trois fréquences d’excitation.

> [Figure 16.30](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-30>). Dans l’exemple 16.7, un excitateur réglable fait vibrer la corde. La masse suspendue détermine sa tension.

1. Utilise le poids de la masse suspendue pour déterminer la tension, puis calcule la vitesse de propagation.
2. Commence avec une demi-longueur d’onde entre les deux nœuds. Ajoute une demi-longueur d’onde pour chaque mode suivant. La figure 16.31 montre pourquoi une longueur supplémentaire d’un quart d’onde ne respecterait pas la condition d’extrémité fixe.
3. Applique $`f=v/\lambda`$ à chaque mode.

> [Figure 16.31](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-31>). Le profil de gauche présente un nœud à chaque extrémité fixe. Celui de droite nécessiterait un ventre au point de fixation de droite.

### Résolution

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

> [Illustration](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-first-three-modes>). Schéma de la solution de l’exemple 16.7. La corde contient une, deux ou trois demi-longueurs d’onde.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Dans cet exemple, on change la fréquence d’excitation en gardant constantes la tension et la vitesse de propagation. À fréquence d’excitation fixe, modifier la masse suspendue fait varier la vitesse de propagation et peut amener un autre mode à résonner.

## Que changent les conditions aux limites ?

### Vérifie ta compréhension 16.7

Les équations 16.15 et 16.16 ont été obtenues pour un nœud à chaque extrémité. Donnent-elles aussi les fréquences non nulles si les deux extrémités sont des ventres ? Comment les profils changent-ils ?

<details>
<summary>Voir la correction</summary>

Oui. Deux ventres voisins sont espacés d’une demi-longueur d’onde, comme deux nœuds voisins. La relation $`L=n\lambda/2`$ reste donc valable. Un facteur spatial en cosinus place un ventre à chaque extrémité.

</details>

> [Figure 16.32](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-32>). Dans les deux configurations, la barre contient une longueur d’onde. Les appuis sont placés aux nœuds. Les extrémités sont des nœuds en (a) et des ventres en (b).

> [Figure 16.33](<https://classtodo.com/fr/science/standing-waves-and-resonance#figure-16-33>). Une longueur d’onde est la distance entre les deux points les plus proches pour lesquels le déplacement et la pente se répètent.

La barre de la figure 16.32(a) peut vibrer dans le mode $`\lambda=2L`$ ainsi que dans le mode représenté $`\lambda=L`$. Dans la figure 16.32(b), les appuis situés à $`L/4`$ et $`3L/4`$ imposent deux nœuds supplémentaires. Ils excluent le mode $`\lambda=2L`$, qui n’aurait qu’un seul nœud intérieur en $`L/2`$. Hors résonance, la barre peut encore vibrer, généralement avec une amplitude plus faible pour la même excitation.

StringLab permet aussi de comparer une extrémité fixe à une extrémité libre. Avec un nœud d’un côté et un ventre de l’autre, la corde doit contenir un nombre impair de quarts de longueur d’onde, d’où $`L=(2n-1)\lambda/4`$. Les fréquences possibles sont les multiples impairs de $`v/(4L)`$.

## Résonance dans d’autres systèmes

La colonne d’air d’un instrument comme la flûte peut entrer en résonance. Les ingénieurs utilisent aussi la résonance pour diagnostiquer les vibrations d’une machine. Ils enregistrent le son et analysent son spectre par la méthode de Fourier pour repérer les pics marqués. La comparaison de ces pics avec les fréquences propres de chaque pièce aide à trouver la source de la vibration. Modifier les dimensions ou le matériau d’une pièce peut déplacer ses fréquences de résonance.

Lors d’un séisme, le sol peut exciter un bâtiment ou une toiture de grande portée près d’une fréquence propre et amplifier ses vibrations. Les ondes sismiques réfléchies peuvent se renforcer à certains endroits et s’annuler à d’autres. L’intensité des secousses peut donc varier sur de courtes distances.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Ondes stationnaires et résonance](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adaptation par ClassTodo avec des explications et des légendes réécrites. Publication sous licence [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/fr/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
