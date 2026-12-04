# Gelombang stasioner dan resonansi

Tentukan simpul, perut, dan frekuensi resonansi pada tali tegang, lalu uji prediksimu di StringLab.

## Tujuan pembelajaran

- Jelaskan bagaimana dua gelombang berjalan bertumpuk membentuk pola yang tetap di tempat.
- Tentukan posisi simpul dan perut gelombang serta hitung frekuensi mode normal pada tali tegang.
- Kenali gelombang stasioner dan resonansi pada batang, alat musik, dan bangunan.

## Bagaimana gelombang stasioner terbentuk

Pada gelombang stasioner, beberapa titik tetap diam sementara bagian medium lainnya berosilasi. Pola ini dapat terbentuk ketika dua gelombang dengan amplitudo dan frekuensi sama merambat ke arah berlawanan dalam medium yang sama. Pada tali, salah satu gelombang dapat berupa pantulan gelombang yang lain.

Resonansi terjadi ketika frekuensi penggerak periodik mendekati frekuensi alami sistem. Dorongan yang tepat waktu memperbesar simpangan ayunan. Demikian pula, penggetar yang terpasang pada tali dapat membangkitkan gelombang stasioner beramplitudo besar. Getaran juga dapat membentuk pola yang tetap pada permukaan cairan, seperti pada Gambar 16.25.

> [Gambar 16.25](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-25>). Getaran kipas berbentuk kotak menghasilkan gelombang stasioner pada permukaan susu. Polanya tampak karena cahaya lampu dipantulkan. Foto oleh David Chelton, tersedia di OpenStax.

> [Gambar 16.26](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-26>). Gelombang merah merambat ke kiri dan gelombang biru ke kanan. Kurva hitam adalah jumlah keduanya. Pada awal dan tengah periode, gelombang saling menguatkan. Pada seperempat dan tiga perempat periode, gelombang saling meniadakan.

Kedua gelombang pada Gambar 16.26 merambat sepanjang sumbu $`x`$. Misalkan $`A`$ adalah amplitudo masing-masing gelombang, $`k=2\pi/\lambda`$ bilangan gelombang, dan $`\omega=2\pi/T`$ frekuensi sudut untuk periode $`T`$. Tanda minus pada suku waktu menandakan perambatan ke arah $`x`$ positif. Tanda plus menandakan perambatan ke arah $`x`$ negatif.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Gunakan identitas trigonometri $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Kedua suku yang memuat $`\cos(kx)\sin(\omega t)`$ saling meniadakan. Dua suku yang tersisa dijumlahkan.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

Dalam Persamaan 16.14, faktor sinus menentukan perubahan amplitudo terhadap posisi. Faktor waktu membuat ruas-ruas bersebelahan berosilasi dalam fase berlawanan. Kedua gelombang saling menguatkan pada $`t=nT/2`$ untuk $`n=0,1,2,\ldots`$. Pada $`t=T/4,\,3T/4,\,5T/4,\ldots`$, semua titik pada tali melewati posisi setimbang secara bersamaan.

## Simpul dan perut gelombang

Simpangan pada simpul selalu nol. Untuk menentukan posisi simpul, tetapkan $`\sin(kx)=0`$ sehingga diperoleh $`kx=n\pi`$. Perut gelombang berada tepat di tengah antara dua simpul berturutan, yaitu saat $`\lvert\sin(kx)\rvert=1`$. Jika amplitudo setiap gelombang berjalan adalah $`A`$, simpangan perut berubah dari $`-2A`$ hingga $`2A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Gambar 16.27](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-27>). Titik merah adalah simpul yang terpisah setengah panjang gelombang. Titik biru adalah perut yang berjarak seperempat panjang gelombang dari simpul terdekat.

Gambar 16.27 memperlihatkan simpul di $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$ dan perut di $`1.5,\,4.5,\,7.5\,\mathrm{m},\ldots`$. Bentuk gelombang berubah seiring waktu, tetapi posisi simpul dan perut tetap.

## Mode normal tali tegang

Ketika tali dipetik, pulsa terpantul pada kedua ujung yang terikat. Dalam percobaan Gambar 16.28, penggetar menggerakkan tali. Katrol membentuk batas tetap di ujung yang jauh. Ujung yang terhubung ke penggetar bergerak sangat sedikit sehingga dapat dianggap sebagai simpul kedua. Di antara keduanya, tali memiliki panjang $`L`$ dan massa per satuan panjang $`\mu`$ yang seragam.

> [Gambar 16.28](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-28>). Beban gantung menghasilkan tegangan. Bagian tali yang bergetar memiliki panjang L dan massa per satuan panjang yang seragam. Kedua ujung bagian ini dianggap sebagai simpul.

Jika katrol tidak bergesekan dan beban gantung diam, gaya tegangan $`F_T`$ sama dengan berat beban $`mg`$. Cepat rambat gelombang ditentukan dengan Persamaan 16.7 pada buku.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Kedua ujung yang terikat harus sama-sama merupakan simpul. Karena itu, jumlah setengah panjang gelombang yang termuat pada tali harus berupa bilangan bulat. Untuk satu ruas, $`\lambda_1=2L`$ dan $`f_1=v/(2L)`$. Untuk dua ruas, $`\lambda_2=L`$ dan $`f_2=2f_1`$. Tiga dan empat ruas masing-masing memiliki panjang gelombang $`2L/3`$ dan $`L/2`$ serta frekuensi $`3f_1`$ dan $`4f_1`$.

> [Gambar 16.29](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-29>). Empat mode normal pertama memuat satu sampai empat setengah panjang gelombang pada tali yang sama. Gambar menggunakan amplitudo yang sama agar bentuknya mudah dibandingkan.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Mode normal adalah pola gelombang stasioner yang memenuhi syarat batas. Frekuensinya disebut frekuensi alami. $`f_1`$ merupakan frekuensi dasar atau harmonik pertama. Mode di atasnya disebut nada atas. Harmonik kedua adalah nada atas pertama, sedangkan harmonik ketiga adalah nada atas kedua.

## Menghitung tiga frekuensi resonansi pertama

### Contoh soal 16.7 · Gelombang stasioner pada tali

Penggetar menggerakkan tali dengan $`L=2.00\,\mathrm{m}`$ dan $`\mu=0.006\,\mathrm{kg/m}`$. Beban bermassa $`2.00\,\mathrm{kg}`$ tergantung pada tali yang melewati katrol ideal. Hitung cepat rambat gelombang, gambarkan tiga mode pertama beserta panjang gelombangnya, dan hitung ketiga frekuensi penggeraknya.

> [Gambar 16.30](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-30>). Penggetar yang dapat disetel menggerakkan tali pada Contoh 16.7. Beban gantung menentukan tegangan.

1. Gunakan berat beban gantung untuk menentukan tegangan tali, lalu hitung cepat rambat gelombang.
2. Mulailah dengan setengah panjang gelombang di antara kedua simpul. Tambahkan setengah panjang gelombang untuk setiap mode berikutnya. Gambar 16.31 menunjukkan mengapa tambahan seperempat panjang gelombang melanggar syarat ujung tetap.
3. Gunakan $`f=v/\lambda`$ untuk setiap mode.

> [Gambar 16.31](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-31>). Pola kiri memiliki simpul pada setiap ujung tetap. Pola kanan memerlukan perut tepat di titik ikat kanan.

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

> [Ilustrasi](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-first-three-modes>). Diagram penyelesaian Contoh 16.7. Tali dapat memuat satu, dua, atau tiga setengah panjang gelombang.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Pada contoh ini, frekuensi penggerak diubah dengan tegangan dan cepat rambat tetap. Jika frekuensi penggerak tetap, perubahan massa beban gantung mengubah cepat rambat gelombang sehingga mode lain dapat beresonansi.

## Apa yang berubah ketika syarat batas diubah?

### Uji pemahaman 16.7

Persamaan 16.15 dan 16.16 diturunkan dengan simpul pada kedua ujung. Apakah keduanya juga menghasilkan frekuensi tak nol jika kedua ujung merupakan perut? Bagaimana bentuk gelombangnya berubah?

<details>
<summary>Lihat pembahasan</summary>

Ya. Jarak antara dua perut berturutan adalah setengah panjang gelombang, sama seperti jarak antara dua simpul berturutan. Karena itu, $`L=n\lambda/2`$ masih berlaku. Faktor spasial berbentuk kosinus menghasilkan perut pada kedua ujung.

</details>

> [Gambar 16.32](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-32>). Dalam kedua susunan, batang memuat satu panjang gelombang. Penyangga berada di simpul. Kedua ujung merupakan simpul pada (a) dan perut pada (b).

> [Gambar 16.33](<https://classtodo.com/id/science/standing-waves-and-resonance#figure-16-33>). Panjang gelombang adalah jarak antara dua titik terdekat dengan simpangan dan kemiringan yang sama.

Batang pada Gambar 16.32(a) dapat bergetar pada mode $`\lambda=2L`$ maupun mode $`\lambda=L`$ yang diperlihatkan. Pada Gambar 16.32(b), penyangga di $`L/4`$ dan $`3L/4`$ mengharuskan adanya dua simpul tambahan. Mode $`\lambda=2L`$ tidak memenuhi syarat itu karena hanya memiliki satu simpul di tengah batang, yaitu pada $`L/2`$. Batang masih dapat bergetar di luar resonansi, biasanya dengan amplitudo yang lebih kecil untuk eksitasi yang sama.

Di StringLab, bandingkan juga ujung tetap dengan ujung bebas. Jika ada simpul di satu ujung dan perut di ujung lain, panjang tali harus memuat kelipatan ganjil seperempat panjang gelombang, yaitu $`L=(2n-1)\lambda/4`$. Frekuensi yang diizinkan merupakan kelipatan ganjil dari $`v/(4L)`$.

## Resonansi pada sistem lain

Kolom udara dalam alat musik seperti seruling dapat beresonansi. Teknisi juga memanfaatkan resonansi untuk mendiagnosis getaran mesin. Mereka merekam bunyi dan memakai analisis Fourier untuk menemukan puncak frekuensi yang menonjol. Membandingkannya dengan frekuensi alami setiap komponen dapat membantu menentukan sumber getaran. Mengubah ukuran atau bahan komponen dapat menggeser frekuensi resonansinya.

Guncangan gempa dapat mengeksitasi bangunan atau atap bentang panjang di dekat frekuensi alaminya sehingga amplitudo getarannya membesar. Pantulan gelombang seismik dapat saling menguatkan di suatu lokasi dan saling meniadakan di lokasi lain. Karena itu, kuatnya guncangan dapat berbeda meskipun jaraknya berdekatan.

## OpenStax

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Gelombang stasioner dan resonansi](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Adaptasi ClassTodo dengan penjelasan dan keterangan gambar yang ditulis ulang. Diterbitkan dengan lisensi [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/id/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
