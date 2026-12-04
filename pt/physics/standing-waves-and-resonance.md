# Ondas estacionárias e ressonância

Identifique os nós, os ventres e as frequências de ressonância de uma corda tensa e teste suas previsões no StringLab.

## Objetivos de aprendizagem

- Explicar como a superposição de duas ondas progressivas produz um padrão que permanece no mesmo lugar.
- Localizar os nós e os ventres e calcular as frequências dos modos normais de uma corda tensa.
- Reconhecer ondas estacionárias e ressonância em barras, instrumentos musicais e estruturas.

## Como se formam as ondas estacionárias

Em uma onda estacionária, alguns pontos permanecem parados enquanto outras partes do meio oscilam. Esse padrão pode se formar quando duas ondas de mesma amplitude e frequência se propagam em sentidos opostos no mesmo meio. Numa corda, uma dessas ondas pode ser a reflexão da outra.

A ressonância ocorre quando a frequência de excitação periódica se aproxima de uma frequência natural do sistema. Um empurrão no momento certo aumenta a amplitude de um balanço. De forma semelhante, um vibrador ligado a uma corda pode gerar uma onda estacionária de grande amplitude. Vibrações também podem formar padrões estacionários na superfície de um líquido, como mostra a Figura 16.25.

> [Figura 16.25](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-25>). As vibrações do ventilador quadrado produzem ondas estacionárias na superfície do leite. A luz refletida de uma lâmpada torna o padrão visível. Fotografia de David Chelton, disponibilizada pela OpenStax.

> [Figura 16.26](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-26>). A onda vermelha se propaga para a esquerda e a azul, para a direita. A curva preta mostra a soma. No início e após meio período, as ondas se reforçam. Após um quarto e três quartos de período, elas se cancelam.

As duas ondas da Figura 16.26 se propagam ao longo do eixo $`x`$. Sejam $`A`$ a amplitude de cada onda, $`k=2\pi/\lambda`$ o número de onda e $`\omega=2\pi/T`$ a frequência angular para o período $`T`$. O sinal de menos no termo temporal indica propagação no sentido positivo de $`x`$. O sinal de mais indica propagação no sentido negativo de $`x`$.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Aplique a identidade trigonométrica $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Os dois termos que contêm $`\cos(kx)\sin(\omega t)`$ se cancelam e os outros dois se somam.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

Na Equação 16.14, o fator seno determina como a amplitude varia com a posição. O fator temporal faz dois segmentos vizinhos entre nós oscilarem em oposição de fase. As ondas se reforçam em $`t=nT/2`$ para $`n=0,1,2,\ldots`$. Em $`t=T/4,\,3T/4,\,5T/4,\ldots`$, todos os pontos da corda passam simultaneamente pela posição de equilíbrio.

## Nós e ventres

O deslocamento de um nó é sempre nulo. Para localizar os nós, imponha $`\sin(kx)=0`$ e obtenha $`kx=n\pi`$. Um ventre fica a meio caminho entre dois nós vizinhos, onde $`\lvert\sin(kx)\rvert=1`$. Se cada onda progressiva tem amplitude $`A`$, o deslocamento do ventre varia de $`-2A`$ a $`2A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Figura 16.27](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-27>). Os pontos vermelhos são nós, separados por meio comprimento de onda. Os pontos azuis são ventres, a um quarto de comprimento de onda do nó mais próximo.

A Figura 16.27 mostra nós em $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ e ventres em $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. A forma da corda muda com o tempo, mas essas posições permanecem fixas.

## Modos normais de uma corda tensa

Quando se dedilha uma corda, os pulsos se refletem nas duas extremidades fixas. No experimento da Figura 16.28, um vibrador mecânico excita a corda. A polia estabelece a extremidade fixa do outro lado. A extremidade ligada ao vibrador se move tão pouco que pode ser tratada como um segundo nó. Entre as extremidades, a corda tem comprimento $`L`$ e massa por unidade de comprimento $`\mu`$ uniforme.

> [Figura 16.28](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-28>). A massa suspensa fornece a tração. O trecho vibrante tem comprimento L e massa por unidade de comprimento uniforme. Suas duas extremidades são tratadas como nós.

Se a polia não tem atrito e a massa suspensa está em repouso, a força de tração $`F_T`$ é igual ao peso $`mg`$. A velocidade de propagação é dada pela Equação 16.7 do livro.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Nas duas extremidades fixas há um nó em cada uma. Por isso, um número inteiro de meios comprimentos de onda precisa caber na corda. Para um ventre, temos $`\lambda_1=2L`$ e $`f_1=v/(2L)`$. Para dois ventres, $`\lambda_2=L`$ e $`f_2=2f_1`$. Três e quatro ventres correspondem aos comprimentos de onda $`2L/3`$ e $`L/2`$ e às frequências $`3f_1`$ e $`4f_1`$, respectivamente.

> [Figura 16.29](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-29>). Os quatro primeiros modos normais contêm de um a quatro meios comprimentos de onda na mesma corda. Os desenhos usam amplitudes iguais para facilitar a comparação dos perfis.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Os modos normais são os perfis de onda estacionária permitidos pelas condições de contorno. Suas frequências são as frequências naturais. $`f_1`$ é a frequência fundamental, ou primeiro harmônico. Os modos acima da fundamental são os sobretons. O segundo harmônico é o primeiro sobretom e o terceiro harmônico é o segundo sobretom.

## Como calcular as três primeiras frequências de ressonância

### Exemplo 16.7 · Ondas estacionárias em uma corda

Um vibrador faz oscilar uma corda com $`L=2.00\,\mathrm{m}`$ e $`\mu=0.006\,\mathrm{kg/m}`$. Uma massa de $`2.00\,\mathrm{kg}`$ fica suspensa na corda, que passa por uma polia ideal. Determine a velocidade de propagação, esboce os três primeiros modos com seus comprimentos de onda e calcule as três frequências de excitação.

> [Figura 16.30](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-30>). No Exemplo 16.7, um vibrador ajustável excita a corda. A massa suspensa determina a tração.

1. Use o peso da massa suspensa para determinar a tração e calcular a velocidade de propagação.
2. Comece com meio comprimento de onda entre os dois nós. Acrescente mais meio comprimento de onda para cada modo seguinte. A Figura 16.31 mostra por que acrescentar um quarto de comprimento de onda violaria a condição de extremidade fixa.
3. Aplique $`f=v/\lambda`$ a cada modo.

> [Figura 16.31](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-31>). O perfil da esquerda tem um nó em cada extremidade fixa. O perfil da direita exigiria um ventre no ponto de fixação à direita.

### Resolução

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

> [Ilustração](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-first-three-modes>). Diagrama da solução do Exemplo 16.7. Na corda cabem um, dois ou três meios comprimentos de onda.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

No exemplo, varia-se a frequência de excitação mantendo constantes a tração e a velocidade de propagação. Se a frequência de excitação for mantida, mudar a massa suspensa altera a velocidade de propagação e pode levar outro modo à ressonância.

## O que muda com as condições de contorno?

### Verifique o que aprendeu 16.7

As Equações 16.15 e 16.16 foram obtidas para nós nas duas extremidades. Elas também fornecem as frequências diferentes de zero quando ambas as extremidades são ventres? Como mudam os perfis dos modos?

<details>
<summary>Ver resolução</summary>

Sim. A distância entre dois ventres vizinhos é de meio comprimento de onda, assim como entre dois nós vizinhos. Portanto, $`L=n\lambda/2`$ continua válida. Um fator espacial em cosseno coloca ventres nas duas extremidades.

</details>

> [Figura 16.32](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-32>). Nas duas configurações, a barra contém um comprimento de onda. Os apoios estão em nós. As duas extremidades são nós em (a) e ventres em (b).

> [Figura 16.33](<https://classtodo.com/pt/science/standing-waves-and-resonance#figure-16-33>). O comprimento de onda é a distância entre os dois pontos mais próximos em que o deslocamento e a inclinação se repetem.

A barra da Figura 16.32(a) pode vibrar no modo $`\lambda=2L`$ e no modo ilustrado $`\lambda=L`$. Na Figura 16.32(b), os apoios em $`L/4`$ e $`3L/4`$ exigem dois nós adicionais. Isso exclui o modo $`\lambda=2L`$, que teria apenas um nó interno em $`L/2`$. Fora da ressonância, a barra ainda pode vibrar, em geral com amplitude menor para a mesma excitação.

No StringLab, você também pode comparar uma extremidade fixa com uma livre. Um nó em uma extremidade e um ventre na outra exigem um número ímpar de quartos de comprimento de onda, de modo que $`L=(2n-1)\lambda/4`$. As frequências permitidas são os múltiplos ímpares de $`v/(4L)`$.

## Ressonância em outros sistemas

As colunas de ar em instrumentos como flautas podem entrar em ressonância. Engenheiros também usam a ressonância para diagnosticar vibrações em máquinas. Eles gravam o som e usam a análise de Fourier para encontrar picos no espectro de frequências. A comparação com as frequências naturais das peças pode ajudar a identificar a origem da vibração. Alterar as dimensões ou o material de uma peça pode mudar suas frequências de ressonância.

Os tremores de um terremoto podem excitar um edifício ou uma cobertura de grande vão perto de uma frequência natural e amplificar suas vibrações. Ondas sísmicas refletidas podem se reforçar em alguns lugares e se cancelar em outros. Assim, a intensidade dos tremores pode variar mesmo a pequenas distâncias.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Ondas estacionárias e ressonância](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adaptação do ClassTodo com explicações e legendas reescritas. Publicada sob a licença [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/pt/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
