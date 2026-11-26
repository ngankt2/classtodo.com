# Áp suất, nhiệt độ và tốc độ căn quân phương

Giải thích áp suất từ va chạm phân tử, tính tốc độ căn quân phương và áp dụng mô hình cho hỗn hợp khí, độ ẩm và quãng đường tự do trung bình.

## Áp suất do phân tử va vào thành

Dùng mô hình động học để liên hệ chuyển động phân tử với áp suất và nhiệt độ, tìm áp suất riêng phần trong hỗn hợp khí, rồi ước lượng quãng đường và thời gian giữa các va chạm.

Giả sử có rất nhiều hạt giống nhau chuyển động hỗn loạn, không có hướng ưu tiên. Kích thước của hạt nhỏ so với khoảng cách giữa chúng. Va chạm với thành và với nhau là đàn hồi, còn các lực khác có thể bỏ qua. Trước hết xét khí đơn nguyên tử trong một hộp chữ nhật cứng.

> [Hình 2.9](<https://classtodo.com/vi/science/pressure-temperature-and-rms-speed#figure-2-9>). Va chạm đàn hồi với thành làm thành phần động lượng vuông góc của phân tử đổi dấu.

Trong va chạm đàn hồi với thành cứng, thành phần vận tốc vuông góc với thành đổi dấu. Phân tử truyền cho thành một động lượng có độ lớn $`2m|v_x|`$. Trong hộp có chiều sâu $`\ell`$, hai lần cùng phân tử va vào một thành cách nhau $`2\ell/|v_x|`$, nên lực trung bình của phân tử lên thành là $`mv_x^2/\ell`$.

> [Hình 2.10](<https://classtodo.com/vi/science/pressure-temperature-and-rms-speed#figure-2-10>). Chỉ thành phần vận tốc vuông góc đổi dấu. Sự biến thiên động lượng tạo lực vuông góc lên thành.

Cộng lực trung bình của tất cả phân tử. Do các hướng tương đương, $`\overline{v_x^2}=\overline{v^2}/3`$. Chia lực cho diện tích thành $`A`$ và dùng $`V=A\ell`$. Số lần va chạm riêng lẻ dao động, nhưng tổng của rất nhiều va chạm thường ổn định ở thang đo của dụng cụ.

```math
F=\frac{m}{\ell}\sum_{i=1}^{N}v_{ix}^2=\frac{Nm\overline{v^2}}{3\ell}
```

```math
pV=\frac13 Nm\overline{v^2}\tag{2.5}
```

## Nhiệt độ, động năng và tốc độ căn quân phương

Đối chiếu Phương trình 2.5 với $`pV=Nk_{\mathrm B}T`$. Các khí lí tưởng có cùng động năng tịnh tiến trung bình trên mỗi phân tử nếu cùng nhiệt độ. Với khí lí tưởng đơn nguyên tử, đó là toàn bộ nội năng ở cấp phân tử. Phân tử gồm nhiều nguyên tử còn có thể tích trữ năng lượng quay và dao động.

```math
\overline K=\frac12m\overline{v^2}=\frac32 k_{\mathrm B}T\tag{2.6}
```

```math
E_{\mathrm{int}}=\frac32 Nk_{\mathrm B}T\tag{2.7}
```

```math
E_{\mathrm{int}}=\frac32 nRT
```

Để tính tốc độ căn quân phương, bình phương từng tốc độ, lấy trung bình rồi lấy căn bậc hai. Đại lượng này khác tốc độ trung bình thông thường. Cùng nhiệt độ, phân tử nhẹ có tốc độ căn quân phương lớn hơn. Dùng khối lượng một phân tử $`m`$ trong Phương trình 2.8 hoặc khối lượng mol $`M`$ tính theo $`\mathrm{kg/mol}`$ trong Phương trình 2.9.

```math
v_{\mathrm{rms}}=\sqrt{\overline{v^2}}=\sqrt{\frac{3k_{\mathrm B}T}{m}}\tag{2.8}
```

```math
v_{\mathrm{rms}}=\sqrt{\frac{3RT}{M}}\tag{2.9}
```

### Ví dụ 2.4 · Nitơ ở nhiệt độ phòng

Ở 20,0 °C, tính động năng tịnh tiến trung bình của một phân tử và tốc độ căn quân phương của N₂.

1. $`T\approx293\,\mathrm K,\quad \overline K=\tfrac32 k_{\mathrm B}T\approx6{,}07\times10^{-21}\,\mathrm J`$.
2. $`M_{\mathrm{N_2}}\approx0{,}0280\,\mathrm{kg/mol},\quad v_{\mathrm{rms}}\approx511\,\mathrm{m/s}`$.

> [Hình 2.11](<https://classtodo.com/vi/science/pressure-temperature-and-rms-speed#figure-2-11>). Va chạm liên tục đổi hướng một phân tử chuyển động nhanh, nên độ dời có thể nhỏ hơn nhiều so với tổng quãng đường đi được.

Tốc độ phân tử cao không có nghĩa một phân tử bay thẳng qua căn phòng. Va chạm liên tục làm nó đổi hướng, nên độ dời có thể nhỏ. Nhiễu động như sóng âm truyền qua khí theo một cơ chế khác, với tốc độ liên hệ với tốc độ phân tử.

### Ví dụ 2.5 · Khi nào heli đạt tốc độ thoát?

Nhiệt độ nào cho tốc độ căn quân phương của heli bằng tốc độ thoát 11,1 km/s gần rìa khí quyển Trái Đất?

1. $`M_{\mathrm{He}}\approx4{,}00\times10^{-3}\,\mathrm{kg/mol}`$.
2. $`T=\dfrac{M v_{\mathrm{rms}}^2}{3R}\approx1{,}98\times10^4\,\mathrm K`$.
3. Một số nguyên tử nhanh hơn tốc độ căn quân phương nên có thể thoát ngay ở nhiệt độ thấp hơn. Tốc độ thoát ở Mặt Trăng nhỏ hơn nhiều so với Trái Đất.

> [Hình 2.12](<https://classtodo.com/vi/science/pressure-temperature-and-rms-speed#figure-2-12>). Bề mặt Mặt Trăng sáng dưới ánh Mặt Trời, nhưng bầu trời vẫn tối vì gần như không có khí quyển để tán xạ ánh sáng. Ảnh: Harrison H. Schmitt/NASA.

### Tự kiểm tra 2.4

Một hạt phấn rất nhỏ có thể chịu dao động áp suất đáng kể từ các phân tử khí không?

<details>
<summary>Xem lời giải</summary>

Có. Trong thời gian ngắn, bề mặt nhỏ hứng ít va chạm, nên dao động ngẫu nhiên chiếm tỉ lệ lớn hơn trong tổng số va chạm.

</details>

## Hỗn hợp khí, áp suất hơi và độ ẩm

Ở trạng thái cân bằng, mỗi thành phần của hỗn hợp khí lí tưởng không phản ứng có cùng nhiệt độ và chiếm toàn bộ bình. Áp suất mỗi khí gây ra nếu ở riêng là áp suất riêng phần. Định luật Dalton cộng các áp suất này. Khi $`T`$ và $`V`$ cố định, áp suất riêng phần tỉ lệ với lượng của thành phần đó. Vì vậy lượng ôxy có thể sử dụng phụ thuộc vào áp suất riêng phần ôxy, chứ không chỉ áp suất toàn phần.

```math
p_i=\frac{n_iRT}{V},\qquad p=\sum_i p_i
```

Áp suất hơi bão hòa là áp suất của hơi cân bằng với pha lỏng hoặc rắn. Khi không khí lạnh đi với lượng hơi nước gần như không đổi, hơi bắt đầu ngưng tụ tại điểm sương. Độ ẩm tương đối so sánh áp suất riêng phần hơi nước hiện tại với áp suất hơi bão hòa ở nhiệt độ hiện tại.

**Bảng 2.2 · Áp suất hơi bão hòa của nước**

| T (°C) | Áp suất hơi (Pa) |
| --- | --- |
| 0 | 610,5 |
| 3 | 757,9 |
| 5 | 872,3 |
| 8 | 1073 |
| 10 | 1228 |
| 13 | 1497 |
| 15 | 1705 |
| 18 | 2063 |
| 20 | 2338 |
| 23 | 2809 |
| 25 | 3167 |
| 30 | 4243 |
| 35 | 5623 |
| 40 | 7376 |

```math
\mathrm{RH}=\frac{p_{\mathrm{H_2O}}}{p_{\mathrm{sat}}(T)}\times100\%
```

### Ví dụ 2.6 · Tính độ ẩm từ điểm sương

Không khí ở 25 °C có điểm sương 15 °C. Tính độ ẩm tương đối.

1. Tra bảng tại điểm sương để tìm áp suất riêng phần và tại nhiệt độ không khí để tìm áp suất hơi bão hòa.
2. $`\mathrm{RH}=\dfrac{1705}{3167}\times100\%\approx53{,}8\%`$.

## Quãng đường tự do trung bình và thời gian giữa hai va chạm

Quãng đường tự do trung bình $`\lambda`$ là quãng đường trung bình giữa hai va chạm. Với hạt hình cầu bán kính $`r`$, hai tâm cách nhau $`2r`$ lúc tiếp xúc và tiết diện va chạm là $`4\pi r^2`$. Hạt chuyển động quét một hình trụ có tiết diện ấy. Khi tính đến chuyển động của các hạt khác, ta có thêm hệ số $`\sqrt2`$.

```math
\lambda=\frac{V}{4\sqrt2\,\pi r^2N}\tag{2.10}
```

```math
\lambda=\frac{k_{\mathrm B}T}{4\sqrt2\,\pi r^2p}\tag{2.11}
```

```math
\tau\approx\frac{\lambda}{v_{\mathrm{rms}}}=\frac{k_{\mathrm B}T}{4\sqrt2\,\pi r^2p\,v_{\mathrm{rms}}}\tag{2.12}
```

### Ví dụ 2.7 · Thời gian giữa hai va chạm trong khí argon

Ước lượng thời gian tự do trung bình của argon ở $`0^\circ\mathrm C`$ và $`1\,\mathrm{atm}`$. Dùng $`M=39{,}9\,\mathrm{g/mol}`$ và $`r=1{,}70\times10^{-10}\,\mathrm m`$.

1. $`v_{\mathrm{rms}}\approx413\,\mathrm{m/s}`$.
2. $`\lambda\approx7{,}3\times10^{-8}\,\mathrm m,\quad \tau\approx1{,}76\times10^{-10}\,\mathrm s`$.

### Tự kiểm tra 2.5

Phân tử trong nước lỏng hay trong hơi nước lẫn trong không khí có quãng đường tự do trung bình dài hơn?

<details>
<summary>Xem lời giải</summary>

Hơi nước trong không khí. Các phân tử trong pha khí thường cách nhau xa hơn nhiều so với trong pha lỏng.

</details>

## Nguồn và giấy phép

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §2.2 Pressure, temperature and RMS speed](<https://openstax.org/books/university-physics-volume-2/pages/2-2-pressure-temperature-and-rms-speed>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/pressure-temperature-and-rms-speed>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
