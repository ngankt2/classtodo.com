# Sóng dừng và cộng hưởng

Xác định nút, bụng sóng và tần số cộng hưởng trên dây, rồi kiểm tra dự đoán bằng StringLab.

## Mục tiêu bài học

- Giải thích cách hai sóng truyền tạo thành một dạng sóng đứng yên trong không gian.
- Xác định nút, bụng và tính các tần số dao động riêng của dây căng.
- Nhận biết sóng dừng và cộng hưởng trong thanh đàn hồi, nhạc cụ và công trình.

## Sóng dừng hình thành như thế nào?

Sóng dừng có những vị trí luôn đứng yên, trong khi các phần khác của môi trường vẫn dao động. Sóng dừng có thể hình thành khi hai sóng có cùng biên độ và tần số truyền ngược chiều trong cùng môi trường. Trên dây, sóng thứ hai có thể là sóng phản xạ của sóng thứ nhất.

Cộng hưởng xảy ra khi tần số kích thích tuần hoàn gần với tần số riêng của hệ. Đẩy xích đu đúng nhịp làm biên độ tăng. Tương tự, cần rung có thể làm sóng dừng trên dây đạt biên độ lớn. Rung động cũng có thể tạo các gợn đứng yên trên mặt chất lỏng, như Hình 16.25.

> [Hình 16.25](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-25>). Rung động từ quạt hộp tạo sóng dừng trên mặt sữa. Ánh đèn phản xạ giúp nhìn rõ các gợn sóng. Ảnh của David Chelton, lưu tại OpenStax.

> [Hình 16.26](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-26>). Sóng đỏ truyền sang trái, sóng xanh truyền sang phải, đường đen là tổng của hai sóng. Lúc đầu và sau nửa chu kỳ, hai sóng tăng cường nhau. Sau một phần tư và ba phần tư chu kỳ, chúng triệt tiêu nhau.

Hai sóng trong Hình 16.26 truyền dọc trục $`x`$. Gọi $`A`$ là biên độ của mỗi sóng, $`k=2\pi/\lambda`$ là số sóng và $`\omega=2\pi/T`$ là tần số góc ứng với chu kỳ $`T`$. Dấu trừ trước số hạng chứa thời gian ứng với chiều $`x`$ dương, còn dấu cộng ứng với chiều $`x`$ âm.

```math
\begin{aligned}
        y_1(x,t)&=A\sin(kx-\omega t)\\
        y_2(x,t)&=A\sin(kx+\omega t)\\
        y(x,t)&=y_1(x,t)+y_2(x,t)
      \end{aligned}
```

Dùng đồng nhất thức $`\sin(\alpha\pm\beta)=\sin\alpha\cos\beta\pm\cos\alpha\sin\beta`$. Hai số hạng chứa $`\cos(kx)\sin(\omega t)`$ triệt tiêu, còn hai số hạng kia cộng lại.

```math
y(x,t)=\bigl[2A\sin(kx)\bigr]\cos(\omega t)\tag{16.14}
```

Trong phương trình (16.14), thừa số sin quyết định biên độ biến đổi theo vị trí như thế nào. Thừa số phụ thuộc thời gian làm hai bó liền kề dao động ngược pha. Hai sóng tăng cường nhau tại $`t=nT/2`$ với $`n=0,1,2,\ldots`$. Tại $`t=T/4,\,3T/4,\,5T/4,\ldots`$, mọi điểm trên dây cùng đi qua vị trí cân bằng.

## Nút sóng và bụng sóng

Nút sóng có li độ bằng 0 ở mọi thời điểm. Để tìm nút, đặt $`\sin(kx)=0`$, tức là $`kx=n\pi`$. Bụng sóng nằm giữa hai nút liền kề, nơi $`\lvert\sin(kx)\rvert=1`$. Li độ tại bụng biến thiên từ $`-2A`$ đến $`2A`$ khi mỗi sóng thành phần có biên độ $`A`$.

```math
\begin{aligned}
        x_{\mathrm{node}}&=\frac{n\lambda}{2}\\
        x_{\mathrm{antinode}}&=\frac{(2n+1)\lambda}{4}\\
        n&=0,1,2,\ldots
      \end{aligned}
```

> [Hình 16.27](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-27>). Chấm đỏ là các nút, cách nhau nửa bước sóng. Chấm xanh là các bụng, cách nút gần nhất một phần tư bước sóng.

Hình 16.27 có các nút tại $`0,\,3,\,6,\,9,\,12,\,15\,\mathrm{m}`$. Ba bụng đầu nằm tại $`1{,}5\,\mathrm{m}`$, $`4{,}5\,\mathrm{m}`$ và $`7{,}5\,\mathrm{m}`$. Hình dạng của dây thay đổi theo thời gian, còn vị trí nút và bụng luôn cố định.

## Các mode dao động riêng của dây căng

Khi gảy dây, các xung phản xạ tại hai đầu cố định. Trong thí nghiệm ở Hình 16.28, cần rung kích thích dây dao động. Vị trí ròng rọc là biên cố định phía xa. Đầu cần rung có biên độ rất nhỏ nên có thể xem gần đúng là nút thứ hai. Đoạn dây giữa hai đầu dài $`L`$ và có khối lượng trên một đơn vị chiều dài $`\mu`$ không đổi.

> [Hình 16.28](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-28>). Vật treo tạo lực căng. Đoạn dây dao động dài L và có khối lượng trên một đơn vị chiều dài không đổi. Hai đầu của đoạn dây được xem như hai nút.

Nếu ròng rọc không ma sát và vật treo đứng yên, lực căng $`F_T`$ bằng $`mg`$. Tốc độ truyền sóng được tính theo phương trình (16.7) trong giáo trình.

```math
v=\sqrt{\frac{F_T}{\mu}}=\sqrt{\frac{mg}{\mu}}
```

Dây có hai đầu cố định phải có một nút tại mỗi đầu. Do đó, chiều dài dây phải chứa một số nguyên lần nửa bước sóng. Với một bó, $`\lambda_1=2L`$ và $`f_1=v/(2L)`$. Hai bó cho $`\lambda_2=L`$ và $`f_2=2f_1`$. Ba và bốn bó có bước sóng tương ứng $`2L/3`$ và $`L/2`$, với tần số $`3f_1`$ và $`4f_1`$.

> [Hình 16.29](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-29>). Bốn mode dao động riêng đầu tiên lần lượt chứa từ một đến bốn nửa bước sóng trên cùng sợi dây. Hình vẽ dùng cùng biên độ để dễ so sánh dạng sóng.

```math
\lambda_n=\frac{2L}{n},\qquad n=1,2,3,\ldots\tag{16.15}
```

```math
f_n=n\frac{v}{2L}=nf_1,\qquad n=1,2,3,\ldots\tag{16.16}
```

Các mode dao động riêng là những dạng sóng dừng thỏa điều kiện biên. Mỗi mode có một tần số riêng. $`f_1`$ là tần số cơ bản, hay họa âm thứ nhất. Các họa âm cao hơn được gọi là các bội âm, với họa âm thứ hai là bội âm thứ nhất, họa âm thứ ba là bội âm thứ hai.

## Tính ba tần số cộng hưởng đầu tiên

### Ví dụ 16.7 · Sóng dừng trên dây

Cần rung kích thích dây có $`L=2{,}00\,\mathrm{m}`$ và $`\mu=0{,}006\,\mathrm{kg/m}`$. Một vật $`2{,}00\,\mathrm{kg}`$ treo ở đầu dây qua ròng rọc lý tưởng. Tính tốc độ truyền sóng, vẽ ba mode đầu cùng các bước sóng và tìm ba tần số kích thích.

> [Hình 16.30](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-30>). Cần rung điều chỉnh được dùng để kích thích dây trong Ví dụ 16.7. Vật treo quyết định lực căng.

1. Dùng trọng lượng của vật treo để tìm lực căng rồi tính tốc độ truyền sóng.
2. Bắt đầu với một nửa bước sóng giữa hai nút. Mỗi mode tiếp theo thêm một nửa bước sóng. Hình 16.31 cho thấy vì sao thêm một phần tư bước sóng sẽ sai điều kiện biên cố định.
3. Áp dụng $`f=v/\lambda`$ cho từng mode.

> [Hình 16.31](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-31>). Dạng bên trái có nút tại cả hai đầu cố định. Dạng bên phải đòi hỏi một bụng ngay tại điểm giữ dây bên phải.

### Lời giải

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

> [Hình minh họa](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-first-three-modes>). Hình lời giải Ví dụ 16.7. Trên dây lần lượt có một, hai hoặc ba nửa bước sóng.

```math
\begin{aligned}
        f_1&=\frac{v}{\lambda_1}\approx14.29\,\mathrm{Hz}\\
        f_2&=\frac{v}{\lambda_2}\approx28.58\,\mathrm{Hz}\\
        f_3&=\frac{v}{\lambda_3}\approx42.87\,\mathrm{Hz}
      \end{aligned}
```

Ví dụ thay đổi tần số cần rung trong khi giữ lực căng và tốc độ truyền sóng không đổi. Nếu giữ nguyên tần số kích thích, có thể đổi khối lượng vật treo để thay đổi tốc độ truyền sóng và đưa một mode khác vào cộng hưởng.

## Điều gì thay đổi khi đổi điều kiện biên?

### Tự kiểm tra 16.7

Phương trình (16.15) và (16.16) được suy ra khi cả hai đầu là nút. Chúng có cho đúng các tần số khác 0 khi cả hai đầu là bụng không? Dạng sóng thay đổi ra sao?

<details>
<summary>Xem lời giải</summary>

Có. Hai bụng liền kề cách nhau nửa bước sóng, giống như hai nút liền kề, nên vẫn có $`L=n\lambda/2`$. Dùng thừa số không gian dạng cosin sẽ cho bụng tại cả hai đầu.

</details>

> [Hình 16.32](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-32>). Cả hai cách bố trí trong hình đều có một bước sóng trên thanh. Các giá đỡ nằm tại nút. Hai đầu thanh là nút ở (a) và là bụng ở (b).

> [Hình 16.33](<https://classtodo.com/vi/science/standing-waves-and-resonance#figure-16-33>). Một bước sóng là khoảng cách ngắn nhất giữa hai điểm có cùng li độ và cùng độ dốc trên đường hình sin.

Thanh ở Hình 16.32(a) có thể dao động với $`\lambda=2L`$ cũng như với $`\lambda=L`$ trong hình. Ở Hình 16.32(b), các giá đỡ tại $`L/4`$ và $`3L/4`$ buộc phải có thêm nút. Mode $`\lambda=2L`$ chỉ có một nút trong thanh tại $`L/2`$ nên bị loại. Ngoài cộng hưởng, thanh vẫn có thể dao động, thường với biên độ nhỏ hơn nếu giữ nguyên mức kích thích.

Trong StringLab còn có cấu hình một đầu cố định và một đầu tự do. Một đầu là nút, đầu kia là bụng, nên chiều dài dây chứa một số lẻ lần phần tư bước sóng, tức $`L=(2n-1)\lambda/4`$. Các tần số được phép là những bội số lẻ của $`v/(4L)`$.

## Cộng hưởng ngoài sóng trên dây

Cột không khí trong nhạc cụ như sáo có thể cộng hưởng. Kỹ sư còn dùng hiện tượng này để tìm nguyên nhân máy rung. Họ thu âm và dùng phân tích Fourier để tìm các tần số có đỉnh nổi bật. So sánh các đỉnh đó với tần số riêng của từng bộ phận có thể giúp xác định nguồn rung. Thay đổi kích thước hoặc vật liệu có thể dịch chuyển tần số cộng hưởng.

Rung động do động đất có thể kích thích tòa nhà hoặc mái có nhịp lớn gần tần số riêng, làm dao động mạnh hơn. Sóng địa chấn phản xạ có thể tăng cường ở một số nơi và triệt tiêu ở nơi khác. Vì vậy, mức rung có thể khác nhau ngay cả giữa các địa điểm gần nhau.

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §16.6 Sóng dừng và cộng hưởng](<https://openstax.org/books/university-physics-volume-1/pages/16-6-standing-waves-and-resonance>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/standing-waves-and-resonance>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
