# Con lắc

So sánh con lắc đơn, con lắc vật lý và con lắc xoắn, rồi dùng chu kỳ để đo các đại lượng vật lý.

## Mục tiêu bài học

- Nhận biết các lực lên con lắc đơn và liên hệ chu kỳ, tần số với chiều dài và trọng trường.
- Tìm chu kỳ của con lắc vật lý hoặc con lắc xoắn từ mômen quán tính và mômen phục hồi.

## Con lắc đơn

Đồng hồ quả lắc dùng chuyển động qua lại đều đặn để đo thời gian. Trong mô hình con lắc đơn, một chất điểm m treo trên dây nhẹ, không giãn, dài L. Ta bỏ qua lực cản không khí và ma sát tại điểm treo.

> [Hình 15.20](<https://classtodo.com/vi/science/pendulums#figure-15-20>). Thành phần tiếp tuyến của trọng lực kéo vật nặng về vị trí thấp nhất.

Vật nặng chịu trọng lực và lực căng dây. Lực căng dọc theo dây, không tạo mômen đối với điểm treo. Nếu $`\theta`$ đo từ phương thẳng đứng, li độ cung là $`s=L\theta`$ và thành phần tiếp tuyến của trọng lực là $`-mg\sin\theta`$.

```math
\begin{aligned}\tau &= -mgL\sin\theta \\ I &= mL^2 \\ \frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} &= -\frac{g}{L}\sin\theta\end{aligned}
```

Ở góc nhỏ, $`\sin\theta\approx\theta`$ khi $`\theta`$ tính bằng radian. Sai khác khoảng một phần trăm gần 15°. Khi đó phương trình có cùng dạng với lò xo. Khối lượng triệt tiêu cả trong phương trình lý tưởng chính xác, nhưng chu kỳ chỉ gần như độc lập với biên độ ở chế độ góc nhỏ.

```math
\frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} \approx -\frac{g}{L}\theta\tag{15.17}
```

```math
\omega = \sqrt{\frac{g}{L}}\tag{15.18}
```

```math
T = 2\pi\sqrt{\frac{L}{g}}\tag{15.19}
```

```math
f = \frac{1}{T} = \frac{1}{2\pi}\sqrt{\frac{g}{L}}
```

Con lắc dài hơn dao động chậm hơn. Trọng trường mạnh hơn làm chu kỳ ngắn đi. Có thể chỉnh chu kỳ đồng hồ bằng chiều dài, hoặc dùng chiều dài và chu kỳ đo chính xác để ước lượng g.

### Ví dụ 15.3 · Đo gia tốc trọng trường bằng con lắc

Con lắc dài 0,75000 m dao động với biên độ nhỏ và chu kỳ 1,7357 s. Ước lượng g tại nơi đo.

1. Bình phương $`T=2\pi\sqrt{\frac{L}{g}}`$ rồi giải để được $`g=\frac{4\pi^2 L}{T^2}`$.
2. Thay chiều dài và chu kỳ: $`g=\frac{4\pi^2\,(0{,}75000\,\mathrm{m})}{(1{,}7357\,\mathrm{s})^2}\approx9{,}8281\,\mathrm{m/s^2}`$. Gia tốc trọng trường tại nơi đo có thể khác giá trị làm tròn 9,8 m/s². Với phép đo chính xác như vậy, giữ góc thả khoảng 0,5° trở xuống để sai số do xấp xỉ góc nhỏ không đáng kể.

### Tự kiểm tra 15.4

Hai con lắc lý tưởng treo cùng trần, mỗi vật cách sàn 2 cm. Hai khối lượng là 10 và 100 kg, cùng thả từ góc 12°. Chuyển động khác nhau thế nào?

<details>
<summary>Xem lời giải</summary>

Coi hai vật là chất điểm thì chiều dài và góc thả bằng nhau. Góc theo thời gian và chu kỳ của chúng giống nhau. Vật nặng hơn có lực căng và cơ năng lớn hơn theo tỉ lệ khối lượng.

</details>

## Con lắc vật lý

Vật rắn dao động không nhất thiết tập trung khối lượng ở một điểm. Gọi d là khoảng cách từ trục đến tâm khối lượng, I là mômen quán tính quanh trục. Trọng lực đặt tại tâm khối lượng, tạo mômen $`-mgd\sin\theta`$.

> [Hình 15.21](<https://classtodo.com/vi/science/pendulums#figure-15-21>). Trọng lực đặt tại tâm khối lượng tạo mômen đối với trục quay.

```math
\begin{aligned}I\frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} &\approx -mgd\theta \\ \theta(t) &= \Theta\cos(\omega t + \phi)\end{aligned}
```

```math
\omega = \sqrt{\frac{mgd}{I}}\tag{15.20}
```

```math
T = 2\pi\sqrt{\frac{I}{mgd}}\tag{15.21}
```

Biên độ $`\Theta`$ và pha $`\phi`$ phụ thuộc cách bắt đầu dao động. Nếu toàn bộ khối lượng tập trung cách trục một đoạn L, $`I=mL^2`$ và $`d=L`$, cho lại công thức con lắc đơn.

### Ví dụ 15.4 · Chỉnh con lắc theo nhịp dao động của tòa nhà

Mô hình hóa đối trọng bằng dầm đồng chất 100 tấn, quay quanh một đầu. Tòa nhà có một mode lắc ở 0,50 Hz. Dầm dài bao nhiêu để có tần số riêng đó trong mô hình đơn giản?

> [Hình minh họa](<https://classtodo.com/vi/science/pendulums#figure-example-15-4>). Con lắc vật lý là mô hình đơn giản hóa của bộ giảm chấn khối lượng hiệu chỉnh.

1. $`T=\frac{1}{0{,}50\,\mathrm{Hz}}=2{,}0\,\mathrm{s}`$. Với dầm dài L, $`d=L/2`$. Theo định lý trục song song, $`I=\frac{mL^2}{12}+m\left(\frac{L}{2}\right)^2=\frac{mL^2}{3}`$.
2. Khi đó $`T=2\pi\sqrt{\frac{2L}{3g}}`$, và $`L=\frac{3gT^2}{8\pi^2}\approx1{,}49\,\mathrm m`$. Khối lượng triệt tiêu khi tính chu kỳ, nhưng ảnh hưởng đến mức độ đối trọng tương tác với kết cấu.
3. Bộ giảm chấn hiệu chỉnh tận dụng chuyển động tương đối và tiêu tán năng lượng để giảm độ rung của tòa nhà. Phép tính cho chiều dài hiệu chỉnh trong mô hình.

## Con lắc xoắn

Treo vật rắn trên sợi dây rồi xoay vật quanh dây. Trong khoảng góc nhỏ, dây tạo mômen tỉ lệ với góc xoắn, với hệ số xoắn $`\kappa`$. Mômen hướng vật về trạng thái dây chưa xoắn.

> [Hình 15.22](<https://classtodo.com/vi/science/pendulums#figure-15-22>). Xoắn dây tạo mômen phục hồi.

```math
\begin{aligned}\tau &= -\kappa\theta \\ I\frac{\mathrm{d}^2\theta}{\mathrm{d}t^2} &= -\kappa\theta\end{aligned}
```

```math
T = 2\pi\sqrt{\frac{I}{\kappa}}\tag{15.22}
```

I có đơn vị kg·m², $`\kappa`$ có đơn vị N·m trên radian. Coi radian không có thứ nguyên thì $`\sqrt{\frac{I}{\kappa}}`$ tính bằng giây. Khi mômen quán tính giữ nguyên, dây cứng xoắn hơn làm chu kỳ ngắn đi.

### Ví dụ 15.5 · Tính hệ số xoắn của dây

Thanh đồng chất dài 0,30 m, khối lượng 4,00 kg treo ngang tại trung điểm. Xoắn thanh 10° rồi thả. Chu kỳ 0,50 s. Tính $`\kappa`$.

> [Hình 15.23](<https://classtodo.com/vi/science/pendulums#figure-15-23>). Lấy tích phân bình phương khoảng cách theo khối lượng để tìm mômen quán tính.

1. Mật độ khối lượng dài $`\lambda=\frac{m}{L}`$. Tích phân $`x^2\lambda\,\mathrm{d}x`$ từ $`-L/2`$ đến $`+L/2`$ cho $`I=\frac{mL^2}{12}=0{,}030\,\mathrm{kg\cdot m^2}`$.
2. Đổi vế công thức chu kỳ: $`\kappa=I\left(\frac{2\pi}{T}\right)^2\approx4{,}74\,\mathrm{N\cdot m/rad}`$. OpenStax ghi 4,73 N·m theo cách làm tròn của sách.

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.4 Pendulums](<https://openstax.org/books/university-physics-volume-1/pages/15-4-pendulums>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/pendulums>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
