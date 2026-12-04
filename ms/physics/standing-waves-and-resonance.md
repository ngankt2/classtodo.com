# Gelombang pegun dan resonans

Cari nod, antinod dan frekuensi resonans pada tali yang tegang, kemudian uji ramalan anda dalam StringLab.

## Objektif pembelajaran

- Terangkan bagaimana dua gelombang bergerak bertindih lalu menghasilkan corak yang kekal di tempatnya.
- Tentukan kedudukan nod dan antinod serta kira frekuensi mod normal bagi tali yang tegang.
- Kenal pasti gelombang pegun dan resonans dalam batang, alat muzik dan struktur.

## Bagaimana gelombang pegun terbentuk

Pada gelombang pegun, beberapa titik kekal diam manakala bahagian lain medium terus berayun. Corak ini boleh terbentuk apabila dua gelombang dengan amplitud dan frekuensi yang sama merambat dalam arah bertentangan dalam medium yang sama. Pada tali, salah satu daripadanya boleh merupakan gelombang pantulan.

Resonans berlaku apabila frekuensi daya penguja berkala menghampiri frekuensi asli sistem. Tolakan pada masa yang sesuai meningkatkan amplitud ayunan buaian. Begitu juga, penggetar yang dipasang pada tali boleh menghasilkan gelombang pegun beramplitud besar. Getaran juga boleh menghasilkan corak pegun pada permukaan cecair, seperti dalam Rajah 16.25.

> [Rajah 16.25](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-25>). Getaran kipas menghasilkan gelombang pegun pada permukaan susu. Pantulan cahaya lampu menjadikan coraknya kelihatan. Foto oleh David Chelton, disediakan di OpenStax.

> [Rajah 16.26](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-26>). Gelombang merah merambat ke kiri dan gelombang biru ke kanan. Garis hitam menunjukkan hasil tambah. Pada permulaan dan selepas separuh tempoh, gelombang saling menguatkan. Pada suku dan tiga suku tempoh, kedua-duanya saling menghapuskan.

Kedua-dua gelombang dalam Rajah 16.26 merambat sepanjang paksi $`x`$. Ambil $`A`$ sebagai amplitud setiap gelombang, $`k=2\pi/\lambda`$ sebagai nombor gelombang, dan $`\omega=2\pi/T`$ sebagai frekuensi sudut untuk tempoh $`T`$. Tanda tolak dalam sebutan masa menunjukkan perambatan ke arah $`x`$ positif. Tanda tambah menunjukkan perambatan ke arah $`x`$ negatif.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Gunakan identiti trigonometri $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Dua sebutan yang mengandungi $`\cos(kx)\sin(\omega t)`$ saling menghapuskan. Dua sebutan yang tinggal ditambah.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

Dalam Persamaan 16.14, faktor sinus menentukan perubahan amplitud mengikut kedudukan. Faktor masa menyebabkan dua bahagian yang berjiran berayun dalam fasa bertentangan. Kedua-dua gelombang saling menguatkan pada $`t=nT/2`$ untuk $`n=0,1,2,\ldots`$. Pada $`t=T/4,\,3T/4,\,5T/4,\ldots`$, setiap titik pada tali melalui kedudukan keseimbangan secara serentak.

## Nod dan antinod

Sesaran di nod sentiasa sifar. Untuk mencari nod, tetapkan $`\sin(kx)=0`$, lalu dapat $`kx=n\pi`$. Antinod terletak di pertengahan antara dua nod berjiran, iaitu di tempat $`\lvert\sin(kx)\rvert=1`$. Jika amplitud setiap gelombang bergerak ialah $`A`$, sesaran antinod berbeza antara $`-2A`$ dengan $`2A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Rajah 16.27](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-27>). Titik merah ialah nod yang terpisah sejauh separuh panjang gelombang. Titik biru ialah antinod, sejauh suku panjang gelombang daripada nod yang terdekat.

Rajah 16.27 menunjukkan nod pada $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ dan antinod pada $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. Bentuk tali berubah mengikut masa, tetapi kedudukan nod dan antinod kekal.

## Mod normal tali tegang

Apabila tali dipetik, denyut dipantulkan pada kedua-dua hujung yang tetap. Dalam eksperimen pada Rajah 16.28, penggetar menggerakkan tali. Takal menjadi sempadan tetap di hujung yang jauh. Hujung pada penggetar bergerak sedikit sahaja, maka hujung itu boleh dianggap sebagai nod kedua. Di antara kedua-dua hujung, tali mempunyai panjang $`L`$ dan jisim per unit panjang $`\mu`$ yang seragam.

> [Rajah 16.28](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-28>). Beban tergantung menghasilkan daya tegangan. Bahagian tali yang bergetar mempunyai panjang L dan jisim per unit panjang yang seragam. Kedua-dua hujung bahagian itu dianggap sebagai nod.

Jika takal tanpa geseran dan beban tergantung itu pegun, daya tegangan $`F_T`$ sama dengan beratnya $`mg`$. Laju gelombang diperoleh daripada Persamaan 16.7 dalam buku teks.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Apabila kedua-dua hujung tetap, setiap hujung mesti menjadi nod. Oleh itu, bilangan separuh panjang gelombang yang muat pada tali mestilah nombor bulat. Untuk satu bahagian ayunan, $`\lambda_1=2L`$ dan $`f_1=v/(2L)`$. Untuk dua bahagian, $`\lambda_2=L`$ dan $`f_2=2f_1`$. Tiga dan empat bahagian masing-masing mempunyai panjang gelombang $`2L/3`$ dan $`L/2`$ serta frekuensi $`3f_1`$ dan $`4f_1`$.

> [Rajah 16.29](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-29>). Empat mod normal pertama mengandungi satu hingga empat separuh panjang gelombang pada tali yang sama. Amplitud pada setiap rajah disamakan supaya coraknya mudah dibandingkan.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Mod normal ialah bentuk gelombang pegun yang memenuhi syarat sempadan. Frekuensinya dipanggil frekuensi asli. $`f_1`$ ialah frekuensi asas atau harmonik pertama. Mod yang lebih tinggi dipanggil nada atas. Harmonik kedua ialah nada atas pertama dan harmonik ketiga ialah nada atas kedua.

## Kira tiga frekuensi resonans pertama

### Contoh 16.7 · Gelombang pegun pada tali

Penggetar menggerakkan tali dengan $`L=2.00\,\mathrm{m}`$ dan $`\mu=0.006\,\mathrm{kg/m}`$. Beban berjisim $`2.00\,\mathrm{kg}`$ tergantung pada tali yang melalui takal unggul. Tentukan laju gelombang, lakar tiga mod pertama dengan panjang gelombang masing-masing dan kira ketiga-tiga frekuensi penguja.

> [Rajah 16.30](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-30>). Penggetar boleh laras menggerakkan tali dalam Contoh 16.7. Jisim beban tergantung menentukan daya tegangan.

1. Gunakan berat beban tergantung untuk menentukan daya tegangan dan mengira laju gelombang.
2. Mulakan dengan separuh panjang gelombang antara dua nod. Tambah separuh panjang gelombang bagi setiap mod seterusnya. Rajah 16.31 menunjukkan sebab tambahan suku panjang gelombang tidak memenuhi syarat hujung tetap.
3. Gunakan $`f=v/\lambda`$ untuk setiap mod.

> [Rajah 16.31](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-31>). Corak di kiri mempunyai nod pada setiap hujung tetap. Corak di kanan memerlukan antinod pada titik pengikat kanan.

### Penyelesaian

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

> [Ilustrasi](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-first-three-modes>). Rajah penyelesaian Contoh 16.7. Tali memuatkan satu, dua atau tiga separuh panjang gelombang.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Dalam contoh ini, frekuensi penguja diubah manakala daya tegangan dan laju gelombang kekal. Jika frekuensi penguja dikekalkan, mengubah jisim beban tergantung akan mengubah laju gelombang dan mungkin menyebabkan mod yang lain beresonans.

## Apakah yang berubah apabila syarat sempadan diubah?

### Uji kefahaman 16.7

Persamaan 16.15 dan 16.16 diterbitkan untuk keadaan yang mempunyai nod pada kedua-dua hujung. Adakah persamaan itu turut memberikan frekuensi bukan sifar apabila kedua-dua hujung ialah antinod? Bagaimanakah bentuk gelombang berubah?

<details>
<summary>Lihat penyelesaian</summary>

Ya. Antinod yang berjiran terpisah sejauh separuh panjang gelombang, sama seperti nod yang berjiran. Oleh itu, $`L=n\lambda/2`$ masih terpakai. Faktor ruang dalam bentuk kosinus meletakkan antinod pada kedua-dua hujung.

</details>

> [Rajah 16.32](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-32>). Kedua-dua susunan memuatkan satu panjang gelombang pada batang. Penyokong berada di nod. Kedua-dua hujung ialah nod dalam (a) dan antinod dalam (b).

> [Rajah 16.33](<https://classtodo.com/ms/science/standing-waves-and-resonance#figure-16-33>). Panjang gelombang ialah jarak antara dua titik terdekat yang mempunyai sesaran dan kecerunan yang sama.

Batang dalam Rajah 16.32(a) boleh bergetar dalam mod $`\lambda=2L`$ dan mod $`\lambda=L`$ yang ditunjukkan. Dalam Rajah 16.32(b), penyokong pada $`L/4`$ dan $`3L/4`$ memerlukan dua nod tambahan. Ini menyingkirkan mod $`\lambda=2L`$, yang hanya mempunyai satu nod di dalam batang, iaitu pada $`L/2`$. Batang masih boleh bergetar di luar resonans, biasanya dengan amplitud lebih kecil bagi daya penguja yang sama.

Dalam StringLab, bandingkan satu hujung tetap dengan satu hujung bebas. Nod pada satu hujung dan antinod pada hujung yang satu lagi memerlukan bilangan suku panjang gelombang yang ganjil, iaitu $`L=(2n-1)\lambda/4`$. Frekuensi yang dibenarkan ialah gandaan ganjil $`v/(4L)`$.

## Resonans dalam sistem lain

Turus udara dalam alat muzik seperti seruling boleh beresonans. Jurutera turut menggunakan resonans untuk mendiagnosis getaran mesin. Mereka merakam bunyi dan menggunakan analisis Fourier untuk mencari puncak dalam spektrum frekuensi. Perbandingan dengan frekuensi asli komponen membantu mengenal pasti punca getaran. Mengubah saiz atau bahan komponen boleh mengalihkan frekuensi resonansnya.

Gegaran gempa bumi boleh menguja bangunan atau bumbung rentang panjang pada frekuensi yang hampir dengan frekuensi aslinya, lalu menguatkan getaran. Gelombang seismos pantulan boleh saling menguatkan di sesetengah tempat dan saling menghapuskan di tempat lain. Oleh itu, kekuatan gegaran boleh berbeza walaupun jaraknya dekat.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Gelombang pegun dan resonans](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adaptasi ClassTodo dengan penerangan dan kapsyen yang ditulis semula. Diterbitkan di bawah lesen [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/ms/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
