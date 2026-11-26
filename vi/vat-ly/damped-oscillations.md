# Dao động tắt dần

Phân biệt tắt dần yếu, tắt dần tới hạn và tắt dần mạnh.

## Mục tiêu bài học

- Mô tả chuyển động và sự tiêu hao năng lượng của vật dao động có cản.
- Viết phương trình có cản và dự đoán hệ thuộc chế độ tắt dần nào.
- Liên hệ dao động tắt dần tự do với phương trình có ngoại lực ở bài sau.

## Vì sao vật dao động thực tế mất cơ năng?

Dây đàn được gảy rồi dần im đi. Xích đu chậm lại khi không ai đẩy. Lực cản không khí, ma sát bên trong và sóng âm mang năng lượng ra khỏi chuyển động. Đôi khi điều này hữu ích, như khi bộ giảm chấn ô tô hạn chế nhún liên tục sau khi qua chỗ xóc.

> [Hình 15.24](<https://classtodo.com/vi/science/damped-oscillations#figure-15-24>). Những cú đẩy đúng nhịp bù lại phần năng lượng mất đi vì lực cản. Tác giả ảnh: Bob Mical.

Đặt vật gắn lò xo trong chất lỏng nhớt. Đo x từ vị trí cân bằng tĩnh, nên các lực không đổi như trọng lực đã được tính vào vị trí gốc. Ở tốc độ thấp, lấy lực cản là $`-bv`$ với hệ số cản $`b>0`$. Lò xo tạo lực $`-kx`$.

> [Hình 15.25](<https://classtodo.com/vi/science/damped-oscillations#figure-15-25>). Chất lỏng cản chuyển động, làm các đỉnh liên tiếp thấp dần.

```math
m\frac{\mathrm{d}^2x}{\mathrm{d}t^2} + b\frac{\mathrm{d}x}{\mathrm{d}t} + kx = 0\tag{15.23}
```

Công suất của lực cản là $`-bv^2`$, nên cơ năng giảm khi chuyển sang các dạng khác, thường là nhiệt. Ngoại lực tuần hoàn có thể bù lại năng lượng đã mất, là nội dung của bài tiếp theo.

## Đọc đồ thị của dao động tắt dần

Khi cản đủ yếu, x là một hàm cosin nhân với hàm mũ giảm. Pha $`\phi`$ và hệ số đầu của đường bao $`A_0`$ phụ thuộc li độ và vận tốc ban đầu. Đường bao giảm theo thang thời gian $`\frac{2m}{b}`$.

```math
x(t) = A_0 e^{-\frac{bt}{2m}}\cos(\omega t + \phi)\tag{15.24}
```

> [Hình 15.26](<https://classtodo.com/vi/science/damped-oscillations#figure-15-26>). Khoảng thời gian giữa các đỉnh giữ nguyên trong mô hình cản tuyến tính tắt dần yếu.

Thay đạo hàm bậc nhất và bậc hai của x vào phương trình chuyển động để tìm tần số góc khi có cản. Tần số góc không cản là $`\omega_0`$. Chu kỳ có cản bằng $`\frac{2\pi}{\omega}`$, giữ nguyên theo thời gian trong mô hình nhưng tăng khi tăng b.

```math
\omega_0 = \sqrt{\frac{k}{m}}\tag{15.25}
```

```math
\omega = \sqrt{\omega_0^2 - \left(\frac{b}{2m}\right)^2}\tag{15.26}
```

## Ba chế độ tắt dần

Dấu của $`b^2-4mk`$ quyết định dạng đáp ứng. Nếu $`b<2\sqrt{mk}`$, hệ tắt dần yếu: vẫn qua cân bằng nhiều lần nhưng các đỉnh nhỏ dần. Với $`b=2\sqrt{mk}`$, hệ tắt dần tới hạn. Trong tình huống thả vật ở hình, đây là cách trở về cân bằng nhanh nhất mà không dao động. Nếu $`b>2\sqrt{mk}`$, hệ tắt dần mạnh, về cân bằng chậm hơn và không dao động.

> [Hình 15.27](<https://classtodo.com/vi/science/damped-oscillations#figure-15-27>). Tắt dần tới hạn đưa vật thả từ nghỉ về cân bằng nhanh mà không đi qua lại nhiều lần.

Tắt dần tới hạn là mục tiêu thiết kế hữu ích khi cần cơ cấu ổn định nhanh. Ví dụ, một hệ đang cân bằng rồi chịu thêm một lực không đổi đột ngột có thể tiến đến cân bằng mới mà không vượt quá vị trí đó.

### Tự kiểm tra 15.5

Vì sao dao động hoàn toàn không tắt dần hiếm gặp?

<details>
<summary>Xem lời giải</summary>

Vật dao động thực tế tương tác với môi trường. Lực cản, ma sát và sự phát sóng như âm thanh làm mất cơ năng, dù mỗi chu kỳ chỉ mất một ít.

</details>

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §15.5 Damped Oscillations](<https://openstax.org/books/university-physics-volume-1/pages/15-5-damped-oscillations>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/damped-oscillations>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
