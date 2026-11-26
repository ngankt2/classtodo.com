# Dao động cưỡng bức và cộng hưởng

Giải thích cách ngoại lực tuần hoàn, lực cản và cộng hưởng quyết định đáp ứng của hệ.

## Mục tiêu bài học

- Viết phương trình của vật dao động chịu ngoại lực tuần hoàn.
- Giải thích cộng hưởng và dự đoán tần số, lực cản ảnh hưởng thế nào đến biên độ ổn định.
- Đọc đường cong cộng hưởng và giải thích độ rộng dải cùng hệ số Q.

## Cấp năng lượng tuần hoàn cho vật dao động

Khi nhấc bộ giảm âm của piano và phát một nốt gần đàn, dây được chỉnh đúng nốt ấy có thể rung vì sóng áp suất tạo ngoại lực tuần hoàn. Tần số riêng thuộc về hệ dao động tự do không cản. Tần số kích thích do nguồn ngoài quyết định và có thể khác tần số riêng.

> [Hình 15.28](<https://classtodo.com/vi/science/forced-oscillations#figure-15-28>). Khi bộ giảm âm được nhấc lên, giọng hát có thể kích thích dây đàn được chỉnh đúng nốt. Tác giả ảnh: Matt Billings.

Có thể thấy điều tương tự ở quả bóng treo trên dây đàn hồi. Tay di chuyển chậm thì bóng chủ yếu đi theo điểm treo. Gần tần số riêng, các lần tác động liên tiếp có thể làm dao động mạnh lên. Ở tần số rất cao, quán tính khiến bóng chỉ dịch chuyển ít.

> [Hình 15.29](<https://classtodo.com/vi/science/forced-oscillations#figure-15-29>). Di chuyển điểm treo với tần số gần tần số riêng làm bóng dao động mạnh hơn.

## Từ phương trình chuyển động đến đáp ứng ổn định

Động cơ có tốc độ điều chỉnh được có thể kích thích hệ vật và lò xo trong chất lỏng nhớt. Biểu diễn ngoại lực tuần hoàn bằng $`F_0\sin(\omega t)`$, với $`F_0`$ là biên độ lực và $`\omega`$ là tần số góc. Lực lò xo và lực cản cũng góp vào cân bằng lực.

> [Hình 15.30](<https://classtodo.com/vi/science/forced-oscillations#figure-15-30>). Đổi tốc độ động cơ làm thay đổi tần số ngoại lực.

```math
\begin{gathered}m\frac{\mathrm{d}^2x}{\mathrm{d}t^2} + b\frac{\mathrm{d}x}{\mathrm{d}t} + kx \\ = F_0\sin(\omega t)\end{gathered}\tag{15.27}
```

Ban đầu, chuyển động có thành phần quá độ do điều kiện ban đầu quyết định. Khi có cản, thành phần đó tắt dần. Đáp ứng ổn định có cùng tần số với ngoại lực và lệch pha so với lực. Thay dạng nghiệm này vào phương trình rồi đối chiếu các hệ số sin và cosin để tìm biên độ.

```math
x(t) = A\cos(\omega t + \phi)\tag{15.28}
```

```math
\begin{aligned}A &= \frac{F_0}{\sqrt{m^2(\omega^2 - \omega_0^2)^2 + b^2\omega^2}} \\ \omega_0 &= \sqrt{\frac{k}{m}}\end{aligned}\tag{15.29}
```

Ở tần số rất thấp, li độ tiến về giá trị tĩnh $`\frac{F_0}{k}`$. Khi tần số cao, biên độ giảm vì quán tính chi phối. Tại $`\omega=\omega_0`$, công thức cho $`A=\frac{F_0}{b\omega_0}`$. Khi cản yếu, đỉnh biên độ ở gần $`\omega_0`$; tìm mẫu số nhỏ nhất cho vị trí đỉnh $`\sqrt{\omega_0^2-\frac{b^2}{2m^2}}`$ nếu biểu thức này có giá trị thực và dương.

## Cộng hưởng, độ rộng dải và ứng dụng

> [Hình 15.31](<https://classtodo.com/vi/science/forced-oscillations#figure-15-31>). Lực cản yếu hơn cho đỉnh cộng hưởng cao và hẹp hơn.

Những cú đẩy nhẹ, đúng nhịp có thể làm xích đu vung cao. Cùng nguyên lý đó, ngoại lực nhỏ gần cộng hưởng vẫn có thể tạo đáp ứng lớn. Khi có cản, công suất cấp và công suất tiêu hao cân bằng ở trạng thái ổn định. Nếu không có cản và kích thích đúng cộng hưởng, biên độ trong mô hình lý tưởng tăng theo thời gian và không có giá trị ổn định hữu hạn.

Cản yếu làm đỉnh cao và hẹp hơn. Hệ số phẩm chất Q mô tả khả năng chọn tần số. Hình 15.32 minh họa bề rộng đo ở nửa biên độ. Với độ rộng nửa công suất $`\Delta\omega`$ theo quy ước thường dùng, đo ở mức $`1/\sqrt{2}`$ biên độ đỉnh khi cản yếu, $`Q\approx\frac{\omega_0}{\Delta\omega}\approx\frac{m\omega_0}{b}`$. Hai cách đo cho bề rộng khác nhau.

> [Hình 15.32](<https://classtodo.com/vi/science/forced-oscillations#figure-15-32>). Đồ thị minh họa bề rộng đỉnh cộng hưởng. Cần nêu rõ đo bề rộng ở mức nào.

Máy thu vô tuyến dùng mạch điện trở, cuộn cảm và tụ điện được chỉnh để chọn đài. MRI kích thích các hạt nhân, thường là hạt nhân hiđrô, bằng sóng vô tuyến có tần số cỡ 100 MHz tùy từ trường. Cả hai dựa vào việc hệ đáp ứng mạnh trong một dải tần được chọn.

> [Hình 15.33](<https://classtodo.com/vi/science/forced-oscillations#figure-15-33>). Người đi bộ đổi nhịp bước theo chuyển động ngang của cầu và có thể làm cầu lắc mạnh hơn. Bộ giảm chấn bổ sung hạn chế chuyển động. Tác giả ảnh: Adrian Pingstone / Wikimedia Commons.

Cầu đi bộ Millennium ở London lắc ngang khi người qua cầu đổi nhịp bước theo chuyển động của cầu. Sự đồng bộ này làm cầu lắc mạnh thêm. Cầu đóng khoảng hai năm và việc lắp bộ giảm chấn giúp hạn chế chuyển động.

### Tự kiểm tra 15.6

Vì sao một nốt hát kéo dài có thể làm ly thủy tinh rung mạnh đến mức vỡ?

<details>
<summary>Xem lời giải</summary>

Nốt hát gần tần số riêng của một mode dao động trong ly truyền năng lượng hiệu quả. Nếu âm thanh cấp năng lượng nhanh hơn mức tắt dần làm mất đi, biên độ tăng lên. Ly có thể vỡ nếu ứng suất vượt độ bền của thủy tinh.

</details>

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.6 Forced Oscillations](<https://openstax.org/books/university-physics-volume-1/pages/15-6-forced-oscillations>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/forced-oscillations>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
