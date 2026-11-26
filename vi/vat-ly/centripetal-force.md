# Lực hướng tâm và chuyển động tròn

Tính lực khi vào cua phẳng và cua nghiêng, rồi tìm hiểu hệ quy chiếu quay và hiệu ứng Coriolis.

## Gia tốc hướng về tâm

Trên quỹ đạo tròn, vận tốc luôn theo tiếp tuyến. Dù tốc độ giữ nguyên, vận tốc vẫn đổi hướng. Gia tốc vuông góc với vận tốc và hướng vào tâm. Với bán kính r, tốc độ v và tốc độ góc ω tính bằng rad/s, ta có v = rω.

```math
a_{\mathrm{c}} = \frac{v^2}{r} = r\omega^2
```

Theo định luật II Newton, hợp lực hướng tâm bằng khối lượng nhân gia tốc hướng tâm. Lực căng có thể làm quả bóng buộc dây chuyển động tròn, lực hấp dẫn giữ Mặt Trăng trên quỹ đạo, còn ma sát làm người trượt đổi hướng. Phản lực cũng có thể tạo chuyển động tròn ở đường nghiêng hoặc trong máy ly tâm.

```math
F_{\mathrm{c}} = ma_{\mathrm{c}} = \frac{mv^2}{r} = mr\omega^2\tag{6.3}
```

Với khối lượng và tốc độ cho trước, r = mv²/F\_c. Hợp lực hướng tâm lớn hơn làm vật đi qua đường cong có bán kính nhỏ hơn.

> [Hình 6.20](<https://classtodo.com/vi/science/centripetal-force#figure-6-20>). Với cùng tốc độ và khối lượng, bán kính nhỏ hơn cần hợp lực hướng tâm lớn hơn.

## Vào cua trên đường phẳng

### Ví dụ 6.15 · Xe cần độ bám tối thiểu bao nhiêu?

Ô tô 900,0 kg chạy với 25,00 m/s qua đường cong phẳng bán kính 500,0 m. Tính lực hướng tâm và hệ số ma sát nghỉ tối thiểu.

> [Hình 6.21](<https://classtodo.com/vi/science/centripetal-force#figure-6-21>). Ma sát nghỉ tạo lực theo phương ngang khi lốp lăn mà không trượt.

1. Lực hướng tâm cần thiết là 900,0 × 25,00²/500,0 = 1125 N.
2. Độ bám của lốp cung cấp lực ngang. Mặt đường đỡ toàn bộ trọng lượng nên N = mg. Tại ngưỡng, μₛmg = mv²/r. Vậy μₛ tối thiểu là v²/(rg) ≈ 0,13.
3. Khối lượng triệt tiêu trong mô hình. Cùng bán kính, tốc độ gấp đôi đòi lực hướng tâm và hệ số ma sát gấp bốn. Nếu thiếu độ bám, xe không thể đi theo bán kính đó.

### Tự kiểm tra 6.9

Với tốc độ 96,8 km/h trên đường cong phẳng bán kính 182,9 m, μₛ tối thiểu là bao nhiêu?

<details>
<summary>Xem lời giải</summary>

Đổi tốc độ trước: 96,8/3,6 ≈ 26,89 m/s. Sau đó v²/(rg) ≈ 0,403, tức khoảng 0,40.

</details>

## Đường nghiêng và máy bay nghiêng cánh

Mặt đường nghiêng làm phản lực nghiêng về tâm đường cong. Ở tốc độ lý tưởng, chỉ trọng lực và phản lực đã tạo đủ hợp lực hướng tâm. Thành phần đứng N cos θ bằng mg, còn thành phần ngang N sin θ bằng mv²/r.

> [Hình 6.22](<https://classtodo.com/vi/science/centripetal-force#figure-6-22>). Ở mặt đường nghiêng lý tưởng, phản lực vừa đỡ xe theo phương đứng, vừa tạo gia tốc hướng tâm.

```math
\begin{aligned}\tan\theta &= \frac{v^2}{rg} \\ \theta &= \arctan\!\left(\frac{v^2}{rg}\right)\end{aligned}\tag{6.4}
```

Chia phương trình ngang cho phương trình đứng để khử N và m. Tốc độ cao hơn hoặc bán kính nhỏ hơn cần độ nghiêng lớn hơn. Khi tốc độ khác mức lý tưởng, ma sát giúp xe bám cua và có thể hướng lên hoặc xuống mặt nghiêng.

### Ví dụ 6.16 · Tốc độ lý tưởng trên đường nghiêng 31°

Đường đua bán kính 100,0 m nghiêng 31,0°. Ở tốc độ nào xe có thể bám cua mà không cần ma sát?

1. Giải theo v: v = √(rg tan θ).
2. Thay tan 31,0° ≈ 0,6009, được v ≈ 24,3 m/s, khoảng 87 km/h.

Khi rẽ mà vẫn giữ độ cao, máy bay nghiêng vectơ lực nâng. Thành phần hướng lên cân bằng trọng lực, nên lực nâng toàn phần phải lớn hơn trọng lượng máy bay. Thành phần ngang làm máy bay đổi hướng.

> [Hình 6.23](<https://classtodo.com/vi/science/centripetal-force#figure-6-23>). Nghiêng cánh làm lực nâng nghiêng. Thành phần ngang đổi hướng bay; thành phần đứng đỡ trọng lượng khi máy bay giữ độ cao.

## Hệ quy chiếu quán tính và hệ quay

Khi máy bay tăng tốc trên đường băng, bạn có cảm giác bị đẩy lùi. Nhìn từ mặt đất, quán tính khiến bạn có xu hướng giữ vận tốc, còn ghế thực sự đẩy bạn về trước. Tương tự, khi xe rẽ phải, cảm giác bị đẩy sang trái do cách chọn hệ quy chiếu. Ghế hoặc cửa xe tạo lực thực làm người đổi hướng.

> [Hình 6.24](<https://classtodo.com/vi/science/centripetal-force#figure-6-24>). Khi xe rẽ phải, người lái có vẻ lệch trái trong hệ quy chiếu của xe. Nhìn từ mặt đường, người có xu hướng tiếp tục đi thẳng.

Hệ gắn với xe đang tăng tốc hoặc mâm đang quay là hệ phi quán tính. Trong hệ đó, ta thêm lực quán tính để mô tả gia tốc quan sát được. Nhìn từ mặt đất, người buông tay khỏi mâm quay có xu hướng đi theo tiếp tuyến. Trong hệ gắn với mâm, thành phần quán tính hướng ra ngoài gọi là lực ly tâm.

> [Hình 6.25](<https://classtodo.com/vi/science/centripetal-force#figure-6-25>). Tay nắm tạo lực vào tâm. Khi buông tay, quán tính đưa người đi theo tiếp tuyến.

Máy ly tâm quay nhanh các ống mẫu. Nhìn từ hệ quay, hạt đặc hơn có thể lắng về phía đầu xa trục. Nhìn từ phòng thí nghiệm, muốn hạt chuyển động tròn phải có lực vào tâm. Khi hạt dồn đến thành ống, chính thành ống tạo lực đó.

> [Hình 6.26](<https://classtodo.com/vi/science/centripetal-force#figure-6-26>). Quay nhanh làm cặn lắng nhanh hơn. Thành ống cung cấp lực hướng tâm cho vật chất đã dồn đến sát thành.

## Hiệu ứng Coriolis

Đẩy bóng từ tâm ra mép một mâm quay gần như không ma sát. Người đứng cạnh thấy bóng đi thẳng. Người quay ngược chiều kim đồng hồ cùng mâm thấy đường bóng cong sang phải vì mâm quay bên dưới. Sự lệch biểu kiến phụ thuộc vận tốc này được mô tả bằng lực Coriolis.

> [Hình 6.27](<https://classtodo.com/vi/science/centripetal-force#figure-6-27>). Bóng được đẩy ra mép mâm quay ngược chiều kim đồng hồ có vẻ lệch phải khi nhìn từ mâm.

Trái Đất quay đủ chậm để hiệu ứng thường nhỏ trên quãng đường ngắn. Ở quy mô lớn, không khí chuyển động lệch sang phải ở Bắc bán cầu và sang trái ở Nam bán cầu. Gió tầng thấp thổi vào vùng áp thấp xoáy ngược chiều kim đồng hồ ở phía bắc, theo chiều kim đồng hồ ở phía nam. Dòng gió đi ra từ vùng áp cao quay theo chiều ngược lại ở mỗi bán cầu.

> [Hình 6.28](<https://classtodo.com/vi/science/centripetal-force#figure-6-28>). Hiệu ứng Coriolis làm gió thổi vào vùng áp thấp xoáy theo hai chiều ngược nhau ở hai bán cầu. Ô (a) và (e) được OpenStax điều chỉnh từ ảnh NASA.

Ở vùng áp thấp, không khí bốc lên, nguội đi và có thể tạo mây. Không khí đi xuống gần vùng áp cao thường gắn với trời quang hơn. Có thể mô tả cùng một chuyển động trong hệ quay bằng lực quán tính, hoặc trong hệ quán tính có tính đến chuyển động của bề mặt bên dưới.

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.3 Centripetal Force](<https://openstax.org/books/university-physics-volume-1/pages/6-3-centripetal-force>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/centripetal-force>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
