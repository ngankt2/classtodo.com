# Duran dalgalar ve rezonans

Gergin bir telde düğümleri, karınları ve rezonans frekanslarını belirleyin, ardından tahminlerinizi StringLab'de sınayın.

## Öğrenme hedefleri

- İki ilerleyen dalganın üst üste binerek konumu değişmeyen bir desen oluşturmasını açıklayın.
- Gergin bir telde düğüm ve karınların yerini belirleyin ve normal modların frekanslarını hesaplayın.
- Çubuklarda, müzik aletlerinde ve yapılarda duran dalgaları ve rezonansı tanıyın.

## Duran dalgalar nasıl oluşur?

Duran dalgada ortamın bazı noktaları hareketsiz kalırken diğer kısımları salınır. Bu desen, genliği ve frekansı eşit iki dalga aynı ortamda zıt yönlerde ilerlediğinde oluşabilir. Teldeki dalgalardan biri diğerinin yansıması olabilir.

Periyodik uyarımın frekansı sistemin doğal frekanslarından birine yaklaştığında rezonans oluşur. Salıncağı doğru anda itmek salınım genliğini artırır. Benzer biçimde tele bağlı bir titreşim üreteci büyük genlikli bir duran dalga oluşturabilir. Şekil 16.25’teki gibi sıvı yüzeylerinde de titreşim sonucu yer değiştirmeyen dalga desenleri oluşabilir.

> [Şekil 16.25](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-25>). Vantilatörün titreşimleri sütün yüzeyinde duran dalgalar oluşturur. Bir lambadan gelen yansıyan ışık, deseni görünür kılar. Fotoğraf David Chelton’a aittir ve OpenStax tarafından sunulur.

> [Şekil 16.26](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-26>). Kırmızı dalga sola, mavi dalga sağa ilerler. Siyah çizgi toplamı gösterir. Başlangıçta ve yarım periyot sonra dalgalar birbirini güçlendirir. Periyodun dörtte birinde ve dörtte üçünde birbirini yok ederler.

Şekil 16.26’daki iki dalga $`x`$ ekseni boyunca ilerler. $`A`$ her dalganın genliği, $`k=2\pi/\lambda`$ dalga sayısı, $`\omega=2\pi/T`$ ise $`T`$ periyoduna karşılık gelen açısal frekans olsun. Zamana bağlı terimdeki eksi işareti $`x`$ ekseninin pozitif yönünde, artı işareti ise $`x`$ ekseninin negatif yönünde ilerlemeyi gösterir.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

$`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$ trigonometrik özdeşliğini kullanın. $`\cos(kx)\sin(\omega t)`$ içeren iki terim birbirini yok eder. Geriye kalan iki terim toplanır.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

16.14 numaralı denklemde sinüs çarpanı genliğin konuma göre nasıl değiştiğini belirler. Zamana bağlı çarpan nedeniyle komşu iki titreşim bölgesi zıt fazda salınır. $`n=0,1,2,\ldots`$ değerleri için $`t=nT/2`$ anlarında dalgalar birbirini güçlendirir. $`t=T/4,\,3T/4,\,5T/4,\ldots`$ anlarında telin her noktası aynı anda denge konumundan geçer.

## Düğümler ve karınlar

Düğümün yer değiştirmesi her zaman sıfırdır. Düğüm noktalarını bulmak için $`\sin(kx)=0`$ koşulunu kullanın. Buradan $`kx=n\pi`$ elde edilir. Karın iki komşu düğümün tam ortasındadır ve burada $`\lvert\sin(kx)\rvert=1`$ olur. Her ilerleyen dalganın genliği $`A`$ ise karındaki yer değiştirme $`-2A`$ ile $`2A`$ arasında değişir.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Şekil 16.27](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-27>). Kırmızı noktalar, aralarında yarım dalga boyu bulunan düğümlerdir. Mavi noktalar, en yakın düğümden çeyrek dalga boyu uzakta olan karınlardır.

Şekil 16.27’de düğümler $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$, karınlar $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$ konumlarındadır. Telin şekli zamanla değişse de bu konumlar değişmez.

## Gergin bir telin normal titreşim modları

İki ucu sabit bir tel çekilip bırakıldığında atmalar her iki uçtan yansır. Şekil 16.28’deki deneyde teli bir titreşim üreteci harekete geçirir. Makaranın konumu, karşı taraftaki sabit ucu belirler. Üretece bağlı uç çok az hareket ettiğinden yaklaşık olarak ikinci bir düğüm kabul edilir. İki uç arasındaki telin uzunluğu $`L`$, birim uzunluk başına kütlesi $`\mu`$ olup tel boyunca sabittir.

> [Şekil 16.28](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-28>). Asılı cisim telde gerilme kuvveti oluşturur. Titreşen kısmın uzunluğu L ve birim uzunluk başına kütlesi sabittir. Bu kısmın iki ucu da düğüm kabul edilir.

Makara sürtünmesiz ve asılı cisim duruyorsa teldeki gerilme kuvveti $`F_T`$, cismin ağırlığına $`mg`$ eşittir. Dalganın yayılma sürati ders kitabındaki 16.7 numaralı denklemle bulunur.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Sabit uçların her birinde bir düğüm bulunmalıdır. Bu nedenle telin uzunluğu yarım dalga boyunun tam katıdır. Bir karın için $`\lambda_1=2L`$ ve $`f_1=v/(2L)`$ elde edilir. İki karın için $`\lambda_2=L`$ ve $`f_2=2f_1`$ geçerlidir. Üç ve dört karına karşılık gelen dalga boyları sırasıyla $`2L/3`$ ve $`L/2`$, frekanslar ise $`3f_1`$ ve $`4f_1`$ olur.

> [Şekil 16.29](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-29>). Aynı telin ilk dört normal modu birden dörde kadar yarım dalga boyu içerir. Şekilleri karşılaştırmayı kolaylaştırmak için çizimlerde eşit genlik kullanılmıştır.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Normal modlar, sınır koşullarını sağlayan duran dalga şekilleridir. Bunlara karşılık gelen frekanslara doğal frekans denir. $`f_1`$ temel frekanstır ve birinci harmoniğe karşılık gelir. Daha yüksek modlar üst tonlardır. İkinci harmonik birinci üst ton, üçüncü harmonik ikinci üst tondur.

## İlk üç rezonans frekansının hesaplanması

### Örnek 16.7 · Telde duran dalgalar

Bir titreşim üreteci $`L=2.00\,\mathrm{m}`$ ve $`\mu=0.006\,\mathrm{kg/m}`$ özelliklerine sahip bir teli titreştiriyor. Tel ideal bir makaradan geçiyor ve ucunda $`2.00\,\mathrm{kg}`$ kütleli bir cisim asılı duruyor. Dalganın yayılma süratini bulun, ilk üç modu dalga boylarıyla birlikte çizin ve bu modları uyaran üç frekansı hesaplayın.

> [Şekil 16.30](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-30>). Örnek 16.7’de ayarlanabilir titreşim üreteci teli harekete geçirir. Asılı cismin kütlesi teldeki gerilme kuvvetini belirler.

1. Asılı cismin ağırlığından teldeki gerilme kuvvetini bulun ve dalganın süratini hesaplayın.
2. İki düğüm arasına yarım dalga boyu yerleştirerek başlayın. Her sonraki mod için bir yarım dalga boyu daha ekleyin. Şekil 16.31, çeyrek dalga boyu eklemenin neden sabit uç koşulunu bozacağını gösterir.
3. Her mod için $`f=v/\lambda`$ bağıntısını kullanın.

> [Şekil 16.31](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-31>). Soldaki şekilde her sabit uçta bir düğüm vardır. Sağdaki şekil, sağ bağlantı noktasında bir karın gerektirir.

### Çözüm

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

> [Illustration](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-first-three-modes>). Örnek 16.7’nin çözüm çizimi. Tel üzerine bir, iki veya üç yarım dalga boyu sığar.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Örnekte teldeki gerilme kuvveti ve dalga sürati sabitken uyarma frekansı değişir. Uyarma frekansı sabit tutulursa asılı cismin kütlesini değiştirmek dalga süratini değiştirir ve farklı bir modu rezonansa getirebilir.

## Sınır koşulları değişirse ne olur?

### Kendinizi sınayın 16.7

16.15 ve 16.16 numaralı denklemler, her iki uç düğüm kabul edilerek türetildi. Her iki uç karın olduğunda da sıfırdan farklı frekansları verir mi? Mod şekilleri nasıl değişir?

<details>
<summary>Çözümü göster</summary>

Evet. Komşu iki karın arasındaki uzaklık da komşu iki düğüm arasındaki gibi yarım dalga boyudur. Bu yüzden $`L=n\lambda/2`$ geçerliliğini korur. Konuma bağlı çarpan kosinüs biçimindeyse her iki uçta birer karın oluşur.

</details>

> [Şekil 16.32](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-32>). Her iki düzenlemede de çubuk üzerinde bir dalga boyu bulunur. Destekler düğümlerdedir. (a)’da uçlar düğüm, (b)’de ise karındır.

> [Şekil 16.33](<https://classtodo.com/tr/science/standing-waves-and-resonance#figure-16-33>). Dalga boyu, hem yer değiştirme hem de eğimin aynı olduğu birbirine en yakın iki nokta arasındaki uzaklıktır.

Şekil 16.32(a)’daki çubuk, $`\lambda=2L`$ modunda da gösterilen $`\lambda=L`$ modunda da titreşebilir. Şekil 16.32(b)’de $`L/4`$ ve $`3L/4`$ konumlarındaki destekler iki ek düğüm gerektirir. $`\lambda=2L`$ modu bu koşulu sağlayamaz çünkü çubuğun içinde yalnızca $`L/2`$ noktasında bir düğüm olur. Çubuk rezonans dışında da titreşebilir, ancak aynı uyarma altında genlik genellikle daha küçüktür.

StringLab’de bir sabit uç ile bir serbest ucu da karşılaştırabilirsiniz. Bir uçta düğüm ve diğerinde karın olması için telin uzunluğu, çeyrek dalga boyunun tek katı olmalıdır. Yani $`L=(2n-1)\lambda/4`$ olur. İzin verilen frekanslar $`v/(4L)`$ değerinin tek katlarıdır.

## Başka sistemlerde rezonans

Flüt gibi müzik aletlerindeki hava sütunları rezonansa girebilir. Mühendisler makine titreşimlerinin kaynağını bulmak için de rezonansı kullanır. Sesi kaydedip Fourier analiziyle frekans spektrumundaki belirgin tepeleri bulurlar. Bu frekansları parçaların doğal frekanslarıyla karşılaştırmak, titreşimin kaynağını belirlemeye yardımcı olur. Parçanın boyutunu veya malzemesini değiştirmek rezonans frekanslarını kaydırabilir.

Deprem sarsıntısı bir binayı veya geniş açıklıklı bir çatıyı doğal frekansına yakın bir frekansta uyararak titreşimi büyütebilir. Yansıyan sismik dalgalar bazı yerlerde birbirini güçlendirirken başka yerlerde birbirini sönümleyebilir. Bu nedenle birbirine yakın yerlerde bile sarsıntının şiddeti değişebilir.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Duran dalgalar ve rezonans](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Açıklamaları ve görsel altyazıları yeniden yazılmış ClassTodo uyarlaması. Lisans [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/tr/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
