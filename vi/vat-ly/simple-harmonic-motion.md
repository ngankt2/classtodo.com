# Dao động điều hòa

Dùng chu kỳ, tần số và pha để mô tả vật gắn lò xo.

## Mục tiêu bài học

- Liên hệ chu kỳ, tần số và tần số góc.
- Nhận biết lực phục hồi tuyến tính và giải thích ý nghĩa của pha.
- Viết phương trình cho vật dao động với lò xo ngang hoặc thẳng đứng.

## Chu kỳ và tần số

Dây đàn guitar và xích đu đều chuyển động qua lại quanh vị trí cân bằng. Một vòng dao động kết thúc khi vật trở lại cùng vị trí và cùng chiều chuyển động. Nếu các vòng lặp lại sau những khoảng thời gian bằng nhau, chuyển động có tính tuần hoàn.

> [Hình 15.2](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-2>). Dây đàn được gảy làm không khí xung quanh dao động và phát ra âm thanh. Tác giả ảnh: Yutaka Tsutano.

Chu kỳ T là thời gian thực hiện một dao động. Tần số f đếm số dao động trong một đơn vị thời gian. Theo SI, T tính bằng giây, còn f tính bằng héc (1 Hz là một dao động mỗi giây). Chu kỳ càng ngắn thì tần số càng cao.

```math
f = \frac{1}{T}\tag{15.1}
```

### Ví dụ 15.1 · Tính tần số của sóng siêu âm

Thiết bị tạo ảnh siêu âm dao động với chu kỳ 0,400 μs. Nó phát sóng ở tần số bao nhiêu?

1. Đổi chu kỳ sang giây: $`T=0{,}400\times10^{-6}\,\mathrm{s}`$. Lấy nghịch đảo, được $`f=2{,}50\times10^6\,\mathrm{Hz}=2{,}50\,\mathrm{MHz}`$.
2. Tần số này cao hơn nhiều so với dải tai người nghe được, khoảng 20 Hz đến 20 kHz. Sóng siêu âm có thể dùng để tạo ảnh không xâm lấn, ví dụ khi siêu âm thai.

## Điều gì làm dao động trở thành điều hòa?

Trong dao động điều hòa, gia tốc luôn hướng về vị trí cân bằng và có độ lớn tỉ lệ với khoảng cách đến đó. Với lò xo lý tưởng trên mặt ngang, định luật Hooke cho lực phục hồi. Biên độ A là khoảng cách lớn nhất đến vị trí cân bằng, ở đây đo bằng mét.

```math
\begin{aligned}F_{\mathrm{s}} &= -kx \\ a &= -\frac{k}{m}x\end{aligned}
```

> [Hình 15.3](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-3>). Ở hai phía, lò xo đều kéo hoặc đẩy vật về vị trí cân bằng.

Lực và gia tốc bằng 0 tại $`x=0`$, dù vật đang chuyển động đạt tốc độ lớn nhất ở đó. Vật dừng tức thời tại hai biên $`x=\pm A`$. Chu kỳ lý tưởng phụ thuộc vào khối lượng m và độ cứng k. Cầu nhảy cứng hơn thường dao động nhanh hơn, còn người nặng hơn làm dao động chậm đi. Trong mô hình lý tưởng, đổi biên độ không làm đổi chu kỳ.

> [Hình 15.4](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-4>). Lò xo không biến dạng ở vị trí cân bằng của hệ trên bàn ngang.

## Li độ, vận tốc, gia tốc và pha

Kéo vật đến +A rồi thả tại $`t=0`$. Hàm cosin bắt đầu từ giá trị lớn nhất và lặp lại khi đối số tăng $`2\pi`$, nên lấy $`\omega=\frac{2\pi}{T}=2\pi f`$. Từ $`t=0`$ đến $`\frac{3T}{2}`$, vật hoàn thành một chu kỳ rồi đi thêm đến biên đối diện.

> [Hình 15.5](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-5>). Sau khi thả, vật liên tục đi qua vị trí cân bằng với tốc độ lớn nhất.

> [Hình 15.6](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-6>). Thời gian giữa hai đỉnh dương liên tiếp là một chu kỳ.

```math
\begin{aligned}x(t) &= A\cos\!\left(\frac{2\pi t}{T}\right) \\ &= A\cos(\omega t)\end{aligned}\tag{15.2}
```

Nếu bắt đầu bấm giờ ở vị trí khác, thêm pha ban đầu $`\phi`$ tính bằng radian. Điều kiện ban đầu là $`x(0)=A\cos\phi`$ và $`v(0)=-A\omega\sin\phi`$. Khi $`\phi`$ dương, đồ thị cosin dịch về phía thời điểm sớm hơn. Dùng hàm sin cũng mô tả được cùng dạng dao động nếu đổi pha.

> [Hình 15.7](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-7>). Dữ liệu không bắt đầu ở điểm biên nên hàm cosin cần thêm pha ban đầu.

> [Hình 15.8](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-8>). Cộng pha dương vào đối số làm đồ thị dịch sang trái.

Lấy đạo hàm x theo thời gian để tìm v, rồi lấy đạo hàm v để tìm a. Gia tốc ngược dấu với li độ. Tốc độ lớn nhất tại vị trí cân bằng, còn độ lớn gia tốc lớn nhất ở hai biên.

```math
x(t) = A\cos(\omega t + \phi)\tag{15.3}
```

```math
v(t) = -A\omega\sin(\omega t + \phi)\tag{15.4}
```

```math
a(t) = -A\omega^2\cos(\omega t + \phi)\tag{15.5}
```

```math
x_{\max} = A\tag{15.6}
```

```math
v_{\max} = A\omega\tag{15.7}
```

```math
a_{\max} = A\omega^2\tag{15.8}
```

### Ví dụ 15.2 · Lập phương trình cho vật gắn lò xo

Vật 2,00 kg gắn với lò xo có độ cứng 32,00 N/m trên mặt ngang không ma sát. Thả vật từ nghỉ tại $`x=+0{,}02\,\mathrm{m}`$, chu kỳ dao động là 1,57 s. Viết phương trình li độ, vận tốc và gia tốc.

1. Vật bắt đầu ở biên dương, nên $`A=0{,}02\,\mathrm{m}`$, $`\phi=0`$ và $`\omega=\frac{2\pi}{1{,}57\,\mathrm{s}}\approx4{,}00\,\mathrm{rad/s}`$.
2. Với t tính bằng giây, $`x=0{,}02\cos(4{,}00t)\,\mathrm{m}`$, $`v=-0{,}08\sin(4{,}00t)\,\mathrm{m/s}`$ và $`a=-0{,}32\cos(4{,}00t)\,\mathrm{m/s^2}`$.

## Chu kỳ của hệ vật và lò xo

Kết hợp định luật II Newton với định luật Hooke, được $`\frac{\mathrm{d}^2x}{\mathrm{d}t^2}=-\frac{k}{m}x`$. Nghiệm cosin thỏa $`\frac{\mathrm{d}^2x}{\mathrm{d}t^2}=-\omega^2x`$. So sánh hệ số để tìm tần số góc, chu kỳ và tần số.

```math
\omega = \sqrt{\frac{k}{m}}\tag{15.9}
```

```math
T = 2\pi\sqrt{\frac{m}{k}}\tag{15.10}
```

```math
f = \frac{1}{2\pi}\sqrt{\frac{k}{m}}\tag{15.11}
```

## Lò xo thẳng đứng

> [Hình 15.9](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-9>). Trọng lực làm lò xo giãn và xác định vị trí cân bằng mới.

Vật treo làm lò xo giãn $`\frac{mg}{k}`$ tại cân bằng. Đo y hướng lên từ vị trí cân bằng mới, lực lò xo là $`mg-ky`$ và trọng lực là $`-mg`$. Hợp lực còn $`-ky`$. Trọng lực dời vị trí cân bằng, còn tần số riêng và chu kỳ của lò xo lý tưởng giữ nguyên.

> [Hình 15.10](<https://classtodo.com/vi/science/simple-harmonic-motion#figure-15-10>). Độ lớn vận tốc đạt cực đại khi qua vị trí cân bằng. Gia tốc ngược dấu với li độ.

Dùng lại các phương trình sin và cosin, thay x bằng y. Đồ thị bắt đầu ở cực đại, cực tiểu hay bằng 0 tùy vị trí và cách thả vật.

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.1 Simple Harmonic Motion](<https://openstax.org/books/university-physics-volume-1/pages/15-1-simple-harmonic-motion>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/simple-harmonic-motion>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
