# Onde stazionarie e risonanza

Individua i nodi, i ventri e le frequenze di risonanza di una corda tesa, poi verifica le tue previsioni in StringLab.

## Obiettivi di apprendimento

- Spiegare come si sovrappongono due onde progressive per formare un profilo che resta fermo nello spazio.
- Individuare nodi e ventri e calcolare le frequenze dei modi normali di una corda tesa.
- Riconoscere le onde stazionarie e la risonanza in barre, strumenti musicali e strutture.

## Come si formano le onde stazionarie

In un’onda stazionaria alcuni punti restano fermi mentre il mezzo oscilla altrove. Questo profilo si può formare quando due onde di uguale ampiezza e frequenza si propagano in direzioni opposte nello stesso mezzo. Su una corda, una delle due onde può essere la riflessione dell’altra.

La risonanza si verifica quando la frequenza di un’eccitazione periodica è vicina a una frequenza propria del sistema. Una spinta al momento giusto aumenta l’ampiezza dell’oscillazione di un’altalena. Analogamente, un eccitatore applicato a una corda può generare un’onda stazionaria di grande ampiezza. Le vibrazioni possono anche produrre disegni fermi sulla superficie di un liquido, come mostra la Figura 16.25.

> [Figura 16.25](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-25>). Le vibrazioni del ventilatore quadrato producono onde stazionarie sulla superficie del latte. La luce riflessa di una lampada rende visibile il profilo. Fotografia di David Chelton, ospitata da OpenStax.

> [Figura 16.26](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-26>). L’onda rossa viaggia a sinistra, la blu a destra. La curva nera rappresenta la somma. Le onde si rinforzano all’inizio e dopo mezzo periodo. Si annullano dopo un quarto e dopo tre quarti di periodo.

Le due onde della Figura 16.26 si propagano lungo l’asse $`x`$. Sia $`A`$ l’ampiezza di ciascuna onda, $`k=2\pi/\lambda`$ il numero d’onda e $`\omega=2\pi/T`$ la frequenza angolare relativa al periodo $`T`$. Il segno meno nel termine temporale indica una propagazione nel verso positivo di $`x`$. Il segno più indica una propagazione nel verso negativo di $`x`$.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Applica l’identità trigonometrica $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. I due termini che contengono $`\cos(kx)\sin(\omega t)`$ si annullano e gli altri due si sommano.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

Nell’equazione 16.14, il fattore seno determina come varia l’ampiezza con la posizione. Il fattore temporale fa oscillare due fusi adiacenti in opposizione di fase. Le due onde si rinforzano a $`t=nT/2`$ per $`n=0,1,2,\ldots`$. A $`t=T/4,\,3T/4,\,5T/4,\ldots`$ tutta la corda passa simultaneamente per la posizione di equilibrio.

## Nodi e ventri

Lo spostamento in un nodo è sempre nullo. Per trovare le posizioni dei nodi, imponi $`\sin(kx)=0`$, da cui segue $`kx=n\pi`$. Un ventre si trova a metà strada tra due nodi adiacenti, dove $`\lvert\sin(kx)\rvert=1`$. Se ogni onda progressiva ha ampiezza $`A`$, lo spostamento del ventre varia tra $`-2A`$ e $`2A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Figura 16.27](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-27>). I punti rossi sono nodi distanti mezza lunghezza d’onda l’uno dall’altro. I punti blu sono ventri che distano un quarto di lunghezza d’onda dal nodo più vicino.

La Figura 16.27 mostra i nodi in $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ e i ventri in $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. Il profilo della corda cambia nel tempo, mentre queste posizioni restano fisse.

## Modi normali di una corda tesa

Pizzicando una corda, gli impulsi si riflettono alle due estremità fisse. Nell’esperimento della Figura 16.28, un eccitatore fa vibrare la corda. La carrucola determina il vincolo fisso all’estremità opposta. L’estremità collegata all’eccitatore si muove così poco da poterla considerare, in prima approssimazione, un secondo nodo. Tra le estremità la corda ha lunghezza $`L`$ e massa per unità di lunghezza uniforme $`\mu`$.

> [Figura 16.28](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-28>). La massa sospesa fornisce la tensione. Il tratto vibrante ha lunghezza L e massa per unità di lunghezza uniforme. Entrambe le estremità del tratto sono trattate come nodi.

Se la carrucola è priva di attrito e la massa sospesa è ferma, la tensione $`F_T`$ è uguale al peso $`mg`$. La velocità di propagazione si calcola con l’equazione 16.7 del libro.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Con entrambe le estremità fisse, c’è un nodo a ogni capo. Sulla lunghezza della corda deve quindi stare un numero intero di mezze lunghezze d’onda. Con un solo fuso, valgono $`\lambda_1=2L`$ e $`f_1=v/(2L)`$. Con due fusi, si ottengono $`\lambda_2=L`$ e $`f_2=2f_1`$. Tre e quattro fusi corrispondono alle lunghezze d’onda $`2L/3`$ e $`L/2`$ e alle frequenze $`3f_1`$ e $`4f_1`$, rispettivamente.

> [Figura 16.29](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-29>). I primi quattro modi normali contengono da una a quattro mezze lunghezze d’onda sulla stessa corda. Nei disegni si usa la stessa ampiezza per facilitare il confronto dei profili.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

I modi normali sono i profili di onda stazionaria consentiti dalle condizioni al contorno. Le frequenze corrispondenti sono le frequenze proprie. $`f_1`$ è la frequenza fondamentale, o prima armonica. I modi superiori si chiamano sovratoni. La seconda armonica è il primo sovratono e la terza armonica è il secondo sovratono.

## Calcolare le prime tre frequenze di risonanza

### Esempio 16.7 · Onde stazionarie su una corda

Un eccitatore fa vibrare una corda con $`L=2.00\,\mathrm{m}`$ e $`\mu=0.006\,\mathrm{kg/m}`$. Alla corda, che passa su una carrucola ideale, è sospesa una massa di $`2.00\,\mathrm{kg}`$. Calcola la velocità di propagazione, disegna i primi tre modi con le relative lunghezze d’onda e determina le tre frequenze di eccitazione.

> [Figura 16.30](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-30>). Nell’esempio 16.7 un eccitatore regolabile fa vibrare la corda. La massa sospesa determina la tensione.

1. Usa il peso della massa sospesa per ricavare la tensione e calcolare la velocità di propagazione.
2. Parti da mezza lunghezza d’onda fra i due nodi. Aggiungi un’altra mezza lunghezza d’onda per ogni modo successivo. La Figura 16.31 spiega perché un quarto di lunghezza d’onda in più violerebbe il vincolo all’estremità fissa.
3. Applica $`f=v/\lambda`$ a ogni modo.

> [Figura 16.31](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-31>). Nel profilo a sinistra c’è un nodo a ogni estremità fissa. Il profilo a destra richiederebbe un ventre nel punto di fissaggio destro.

### Soluzione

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

> [Illustrazione](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-first-three-modes>). Disegno della soluzione dell’esempio 16.7. La corda contiene una, due o tre mezze lunghezze d’onda.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Nell’esempio si varia la frequenza di eccitazione a tensione e velocità di propagazione costanti. Se invece si fissa la frequenza di eccitazione, cambiando la massa sospesa si modifica la velocità dell’onda e si può portare un altro modo in risonanza.

## Che cosa cambia al variare delle condizioni al contorno?

### Verifica la comprensione 16.7

Le equazioni 16.15 e 16.16 sono state ricavate con un nodo a entrambe le estremità. Forniscono le frequenze non nulle anche quando entrambe le estremità sono ventri? Come cambiano le forme dei modi?

<details>
<summary>Mostra la soluzione</summary>

Sì. Due ventri adiacenti distano mezza lunghezza d’onda, come due nodi adiacenti. Vale quindi ancora $`L=n\lambda/2`$. Un fattore spaziale a coseno dà un ventre a entrambe le estremità.

</details>

> [Figura 16.32](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-32>). In entrambe le configurazioni sulla barra è presente una lunghezza d’onda. Gli appoggi sono sui nodi. Le estremità sono nodi in (a) e ventri in (b).

> [Figura 16.33](<https://classtodo.com/it/science/standing-waves-and-resonance#figure-16-33>). Una lunghezza d’onda è la distanza tra i due punti più vicini in cui si ripetono sia lo spostamento sia la pendenza.

La barra della Figura 16.32(a) può vibrare sia nel modo $`\lambda=2L`$ sia nel modo illustrato $`\lambda=L`$. Nella Figura 16.32(b), gli appoggi in $`L/4`$ e $`3L/4`$ impongono altri due nodi. Questo esclude il modo $`\lambda=2L`$, che avrebbe un solo nodo interno in $`L/2`$. Fuori risonanza la barra può ancora vibrare, in genere con ampiezza minore a parità di eccitazione.

Con StringLab puoi anche confrontare un’estremità fissa con una libera. Con un nodo a un’estremità e un ventre all’altra, nella corda deve stare un numero dispari di quarti di lunghezza d’onda, cioè $`L=(2n-1)\lambda/4`$. Le frequenze consentite sono multipli dispari di $`v/(4L)`$.

## Risonanza in altri sistemi

Le colonne d’aria in strumenti come i flauti possono risuonare. Gli ingegneri sfruttano la risonanza anche per diagnosticare vibrazioni nei macchinari. Registrano il suono e usano l’analisi di Fourier per trovare i picchi nello spettro delle frequenze. Confrontandoli con le frequenze proprie dei singoli componenti possono risalire alla sorgente delle vibrazioni. Modificare le dimensioni o il materiale di un componente può spostarne le frequenze di risonanza.

Un terremoto può eccitare un edificio o una copertura di grande luce vicino a una frequenza propria e amplificarne le vibrazioni. Le onde sismiche riflesse possono rinforzarsi in certi luoghi e annullarsi in altri. L’intensità delle scosse può quindi variare anche su brevi distanze.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Onde stazionarie e risonanza](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adattamento di ClassTodo con spiegazioni e didascalie rielaborate. Pubblicato con licenza [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/it/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
