# Năng lượng trong dao động điều hòa

Theo dõi sự chuyển hóa giữa động năng và thế năng, rồi phân biệt các trạng thái cân bằng.

## Mục tiêu bài học

- Theo dõi động năng và thế năng của hệ vật và lò xo không ma sát.
- Phân biệt cân bằng bền và không bền trên đồ thị thế năng.

## Lò xo tích trữ và giải phóng năng lượng thế nào?

Kéo giãn hoặc nén lò xo cần thực hiện công. Nếu không hao phí thành nhiệt hay âm thanh, công đó được tích trữ dưới dạng thế năng đàn hồi. Lực lò xo là lực bảo toàn, nên công giữa hai vị trí bằng số đối của độ biến thiên thế năng.

```math
\begin{aligned}W &= \int_{x_i}^{x_f} F_x\,\mathrm{d}x \\ &= \int_{x_i}^{x_f} (-kx)\,\mathrm{d}x = -\Delta U \\ U(x) &= \tfrac12 kx^2\end{aligned}
```

Hệ vật và lò xo lý tưởng chuyển hóa qua lại giữa động năng $`K=\tfrac12 mv^2`$ và thế năng đàn hồi $`U=\tfrac12 kx^2`$. Khi thả ở +A, U lớn nhất, K bằng 0 và lực lò xo kéo vật về giữa. Tại $`T/4`$, vật qua cân bằng với $`v=-A\omega`$. Tại $`T/2`$, vật đến −A và tạm dừng trước khi quay lại.

> [Hình 15.11](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion#figure-15-11>). Thế năng đàn hồi lớn nhất ở hai đầu. Động năng lớn nhất ở giữa.

Nếu pha ban đầu bằng 0, U biến thiên theo $`\cos^2(\omega t)`$, còn K theo $`\sin^2(\omega t)`$. Mỗi đại lượng lặp lại sau nửa chu kỳ của li độ và tổng của chúng giữ nguyên ở $`\tfrac12 kA^2`$.

> [Hình 15.12](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion#figure-15-12>). Động năng và thế năng chuyển hóa qua lại trong khi cơ năng không đổi.

## Cân bằng trên đồ thị thế năng

Đọc lực từ đồ thị theo $`F=-\frac{\mathrm{d}U}{\mathrm{d}x}`$. Đáy giếng thế parabol của lò xo là điểm cân bằng bền: lệch nhẹ thì lực hướng trở lại đáy. Khi cơ năng cố định, các biên xuất hiện ở $`U=E`$, còn hiệu $`E-U`$ là động năng.

> [Hình 15.13](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion#figure-15-13>). Khi thế năng bằng cơ năng, động năng bằng 0 và vật đổi chiều.

Viên bi ở trong bát ngửa có xu hướng trở lại đáy. Nếu đặt trên đỉnh bát úp, nó lăn ra xa khi bị dịch nhẹ. Một điểm có lực phục hồi chỉ ở một phía vẫn không bền trước nhiễu loạn từ phía còn lại.

> [Hình 15.14](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion#figure-15-14>). Chỉ điểm thứ nhất đưa vật trở lại sau dịch chuyển nhỏ theo cả hai chiều.

> [Hình 15.15](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion#figure-15-15>). Lấy dấu ngược với độ dốc để biết lực hướng theo chiều nào ở mỗi bên.

## Vì sao nguyên tử có thể dao động gần giống lò xo?

Hai nguyên tử trung hòa có thể hút nhau ở khoảng cách vừa phải và đẩy rất mạnh khi quá gần. Thế Lennard–Jones 12–6 là một mô hình cho tương tác van der Waals này. Hai tham số ε và σ phụ thuộc cặp nguyên tử.

```math
U(r) = 4\varepsilon\!\left[\left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^6\right]
```

> [Hình 15.16](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion#figure-15-16>). Gần đáy giếng thế, hai nguyên tử có thể dao động quanh khoảng cách cân bằng.

Giếng thế bất đối xứng: ép sát làm năng lượng tăng nhanh, còn lực hút yếu đi ở khoảng cách lớn. Đủ năng lượng thì hai nguyên tử có thể tách xa nhau. Gần cực tiểu, khai triển theo độ lệch cho $`U\approx U_{\min}+\tfrac12 k_{\mathrm{eff}}(x-x_{\min})^2`$, với $`k_{\mathrm{eff}}`$ là độ cong tại cực tiểu. Lực ở bậc thấp nhất khi đó gần tuyến tính như lực lò xo.

```math
\begin{gathered}(1+x)^n = 1 + nx \\ {}+ \frac{n(n-1)}{2!}x^2 \\ {}+ \frac{n(n-1)(n-2)}{3!}x^3 + \cdots\end{gathered}
```

## Tìm tốc độ bằng bảo toàn cơ năng

```math
E = \tfrac12 kx^2 + \tfrac12 mv^2 = \tfrac12 kA^2\tag{15.12}
```

```math
|v| = \sqrt{\frac{k}{m}\left(A^2 - x^2\right)}\tag{15.13}
```

Phương trình năng lượng cho tốc độ; chiều chuyển động mới quyết định dấu của vận tốc. Tốc độ bằng 0 ở hai biên và lớn nhất tại $`x=0`$. Tăng biên độ gấp đôi làm cơ năng tăng gấp bốn.

### Tự kiểm tra 15.1

Vì sao thước cứng có thể bật lại mạnh hơn lò xo mềm dù bị kéo lệch cùng một khoảng?

<details>
<summary>Xem lời giải</summary>

Trong mô hình đàn hồi, độ cứng lớn hơn tạo lực phục hồi lớn hơn và tích trữ thế năng $`U=\tfrac12 kx^2`$ nhiều hơn với cùng độ lệch.

</details>

### Tự kiểm tra 15.2

Có thể làm giảm tốc độ cực đại của vật dao động điều hòa bằng cách nào?

<details>
<summary>Xem lời giải</summary>

Vì $`v_{\max}=A\sqrt{\frac{k}{m}}`$, có thể giảm A, giảm k hoặc tăng m trong khi giữ nguyên các đại lượng còn lại.

</details>

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.2 Energy in Simple Harmonic Motion](<https://openstax.org/books/university-physics-volume-1/pages/15-2-energy-in-simple-harmonic-motion>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/energy-in-simple-harmonic-motion>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
