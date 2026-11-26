# Giải bài tập bằng các định luật Newton

Lập sơ đồ lực và giải bài toán về cân bằng, gia tốc, các vật nối với nhau và lực biến thiên.

## Chọn hệ và vẽ các lực

Trước hết, liệt kê dữ kiện và đại lượng cần tìm. Xác định bài toán có thể giải bằng điều kiện cân bằng hay còn cần liên hệ lực, gia tốc, tốc độ và vị trí.

1. Phác họa tình huống, rồi chọn vật hoặc nhóm vật cần xét.
2. Vẽ các ngoại lực tác dụng lên hệ. Lực phản tác dụng theo định luật III đặt lên vật khác. Nội lực giữa các phần của hệ triệt tiêu khi xét cả hệ.
3. Chọn các trục giúp chiếu lực dễ hơn. Với mặt dốc, lấy một trục dọc dốc và một trục vuông góc với dốc.
4. Áp dụng định luật II Newton trên từng trục và dùng thêm phương trình động học khi cần. Kiểm tra đơn vị, dấu và xem kết quả có hợp lý không.

```math
\begin{aligned}\sum F_x &= ma_x \\ \sum F_y &= ma_y\end{aligned}
```

> [Hình 6.2](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-2>). Với cây đàn đứng yên, lực căng hướng lên cân bằng trọng lực. Lực đàn kéo dây tác dụng lên một hệ khác.

Xét riêng cây đàn, vẽ lực căng hướng lên và trọng lực hướng xuống. Lực đàn kéo dây thuộc sơ đồ lực của dây. Nếu đàn đứng yên hoặc đi lên đều, hai lực tác dụng lên đàn có cùng độ lớn. Sơ đồ lực chỉ vẽ lực; vận tốc và gia tốc có thể ghi riêng.

## Cân bằng

Khi hợp lực ngoài bằng 0, vận tốc không đổi. Vật có thể đứng yên trong hệ quán tính này và chuyển động thẳng đều trong hệ quán tính khác. Cả hai dùng cùng điều kiện cân bằng lực.

### Ví dụ 6.1 · Đèn giao thông treo bằng hai dây

Đèn 15,0 kg treo bằng hai dây nhẹ, dây trái nghiêng 30° và dây phải nghiêng 45° so với phương ngang. Tính lực căng hai dây.

> [Hình 6.3](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-3>). Hai thành phần theo phương ngang triệt tiêu nhau. Hai thành phần theo phương thẳng đứng cùng đỡ đèn.

1. Hai thành phần ngang cân bằng: T₁ cos 30° = T₂ cos 45°. Suy ra T₂ ≈ 1,225T₁.
2. Tổng hai thành phần đứng bằng trọng lượng: T₁ sin 30° + T₂ sin 45° = 147 N. Thay kết quả trước vào, được T₁ ≈ 108 N và T₂ ≈ 132 N.
3. Dây nghiêng dốc hơn chịu lực căng lớn hơn trong bài này. Hai thành phần ngang vẫn bằng nhau về độ lớn.

## Hệ có gia tốc

### Ví dụ 6.2 · Lực cản của nước lên sà lan

Hai tàu đẩy sà lan 5,0 × 10⁶ kg lần lượt bằng 2,7 × 10⁵ N về đông và 3,6 × 10⁵ N về bắc. Sà lan tăng tốc theo hướng chuyển động với 0,075 m/s². Tính lực cản của nước.

> [Hình 6.4](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-4>). Hai lực đẩy hợp thành một lực. Theo phương thẳng đứng, lực đẩy nổi cân bằng trọng lực của sà lan.

1. Hai lực vuông góc hợp thành √(2,7² + 3,6²) × 10⁵ = 4,5 × 10⁵ N, hướng lệch 53,1° về bắc so với hướng đông.
2. Dọc trục đó, hợp lực là ma = 3,75 × 10⁵ N. Hiệu 7,5 × 10⁴ N là độ lớn lực cản, hướng lệch 53° về nam so với hướng tây.

### Ví dụ 6.3 · Cân trong thang máy

Người 75,0 kg đứng trên cân. Tính số chỉ khi thang tăng tốc lên với 1,20 m/s², sau đó khi thang đi lên đều với tốc độ 1 m/s.

> [Hình 6.5](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-5>). Xét riêng người đứng trên cân để tính lực mà cân tác dụng lên người.

1. Chọn chiều lên là dương, ta có N − mg = ma. Cân ghi nhận độ lớn lực tiếp xúc N, bằng độ lớn lực mà người tác dụng ngược lại lên cân.
2. Khi tăng tốc lên, N = 75,0(9,80 + 1,20) = 825 N. Khi vận tốc không đổi, a = 0 nên cân chỉ đúng trọng lượng, 735 N.

### Tự kiểm tra 6.1

Cân chỉ bao nhiêu nếu thang máy có gia tốc 1,20 m/s² hướng xuống?

<details>
<summary>Xem lời giải</summary>

N = 75,0(9,80 − 1,20) = 645 N. Ở giới hạn rơi tự do, a = −g nên N = 0.

</details>

### Ví dụ 6.4 · Một khối trên bàn nối với một vật treo

Khối m₁ trượt không ma sát trên bàn ngang. Một dây nhẹ qua ròng rọc lý tưởng nối nó với vật treo m₂. Tính gia tốc và lực căng dây.

> [Hình 6.6](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-6>). Dây căng buộc hai khối có cùng độ lớn gia tốc theo hai phương khác nhau.

1. Chọn chiều về phía ròng rọc là dương cho m₁ và chiều xuống là dương cho m₂. Dây căng buộc hai gia tốc có cùng độ lớn a.
2. Hai sơ đồ cho T = m₁a và m₂g − T = m₂a. Cộng hai phương trình để khử T, được a = m₂g/(m₁ + m₂). Thay ngược lại được T = m₁m₂g/(m₁ + m₂).

### Tự kiểm tra 6.2

Tính a và T với m₁ = 5,00 kg và m₂ = 3,00 kg.

<details>
<summary>Xem lời giải</summary>

a = 3,00 × 9,80 / 8,00 ≈ 3,68 m/s². Suy ra T = 5,00a ≈ 18,4 N.

</details>

### Ví dụ 6.5 · Máy Atwood

Ròng rọc lý tưởng nối hai vật treo m₁ = 2,00 kg và m₂ = 4,00 kg. Tìm hướng, độ lớn gia tốc và lực căng dây.

> [Hình 6.7](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-7>). Trong máy Atwood, vật nặng hơn đi xuống còn vật nhẹ hơn đi lên.

1. Vật m₂ nặng hơn đi xuống. Hai phương trình là T − m₁g = m₁a và m₂g − T = m₂a.
2. Cộng lại được a = (m₂ − m₁)g/(m₁ + m₂) ≈ 3,27 m/s². Dùng vật đi lên, T = m₁(g + a) ≈ 26,1 N. Nếu hai vật bằng khối lượng thì a = 0.

### Tự kiểm tra 6.3

Viết công thức lực căng theo m₁, m₂ và g với máy Atwood lý tưởng.

<details>
<summary>Xem lời giải</summary>

Thay gia tốc vào T = m₁(g + a). Rút gọn được T = 2m₁m₂g/(m₁ + m₂), đối xứng với hai khối lượng.

</details>

## Kết hợp động lực học và động học

Gia tốc là cầu nối giữa hai phần của bài toán. Có thể suy gia tốc từ chuyển động đo được để tính hợp lực, hoặc tính gia tốc từ các lực rồi dự đoán chuyển động.

### Ví dụ 6.6 · Cầu thủ tăng tốc

Cầu thủ 70,0 kg tăng tốc từ nghỉ đến 8,00 m/s trong 2,50 s. Bỏ qua lực cản không khí. Tính gia tốc trung bình và lực trung bình của mặt đất theo chiều chạy.

1. Gia tốc trung bình là Δv/Δt = 8,00/2,50 = 3,20 m/s².
2. Hợp lực ngang trung bình là 70,0 × 3,20 = 224 N. Cầu thủ đạp đất về sau, còn mặt đất tác dụng lực lên cầu thủ về trước.

### Tự kiểm tra 6.4

Cầu thủ đang đứng yên, cách bóng 2,00 m. Cần bao lâu để tới bóng nếu hợp lực không đổi bằng 126 N?

<details>
<summary>Xem lời giải</summary>

a = 126/70,0 = 1,80 m/s². Từ Δx = at²/2 suy ra t = √(4,00/1,80) ≈ 1,49 s.

</details>

### Ví dụ 6.7 · Hợp lực lên trực thăng mô hình

Trực thăng mô hình 1,50 kg đổi vận tốc từ (0; 5,00) m/s thành (6,00; 12,00) m/s trong 2,00 s. Tính hợp lực trung bình.

1. Hai thành phần vận tốc tăng 6,00 và 7,00 m/s. Chia cho 2,00 s, được gia tốc (3,00; 3,50) m/s².
2. Nhân với khối lượng, được hai thành phần lực (4,50; 5,25) N. Độ lớn hợp lực là √(4,50² + 5,25²) ≈ 6,91 N.

### Tự kiểm tra 6.5

Hợp lực lên trực thăng hợp với trục x dương một góc bao nhiêu?

<details>
<summary>Xem lời giải</summary>

θ = arctan(5,25/4,50) ≈ 49,4°, tính từ chiều dương trục x lên trên.

</details>

## Khi gia tốc thay đổi

### Ví dụ 6.8 · Đầu kéo và hai toa hành lý

Đầu kéo 650,0 kg kéo hai toa 250,0 kg và 150,0 kg từ trạng thái nghỉ. Bỏ qua lực cản lăn. Lực kéo ngang F = 820,0t N, với t tính bằng giây. Tìm tốc độ sau 3,00 s và lực căng giữa đầu kéo với toa thứ nhất.

> [Hình 6.8](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-8>). Xét cả đoàn xe để tìm gia tốc, rồi tách đầu kéo để xác định lực căng dây.

1. Với cả hệ 1050 kg, a(t) = 820t/1050 ≈ 0,781t. Lấy tích phân a(t) từ 0 đến 3,00 s, được v ≈ 3,51 m/s.
2. Ở 3,00 s, xét riêng đầu kéo. Hợp lực là 2460 − T = 650a, nên T ≈ 937 N (khoảng 0,94 kN). Cũng có thể tính từ lực cần để hai toa 400 kg cùng tăng tốc.

Nếu gia tốc dễ biểu diễn theo tốc độ hoặc vị trí hơn, dùng quy tắc đạo hàm hàm hợp để có a = v dv/ds. Công thức liên hệ độ biến thiên tốc độ với quãng đường mà chưa cần giải theo thời gian.

### Ví dụ 6.9 · Chuyển động lên cao với lực cản bậc hai

Trong mô hình chuyển động thẳng đứng, vật 10,0 kg bắt đầu đi lên với tốc độ 50,0 m/s. Khi đi lên, lực cản có độ lớn 0,0100v² N, với v tính bằng m/s. Tính độ cao tăng thêm tới điểm cao nhất.

> [Hình 6.9](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws#figure-6-9>). Trong pha đi lên, lực cản và trọng lực đều hướng xuống. Ảnh được OpenStax chỉnh từ OS541/DoD. Việc dùng ảnh không hàm ý Bộ Quốc phòng Hoa Kỳ bảo trợ.

1. Chọn chiều lên là dương. Trọng lực và lực cản đều hướng xuống nên a = −9,80 − 0,00100v².
2. Thay vào a dy = v dv. Lấy tích phân từ v = 50,0 m/s đến v = 0. Độ cao bằng 500 ln\[(9,80 + 0,00100 × 50,0²)/9,80\] ≈ 114 m.

### Tự kiểm tra 6.6

Nếu bỏ qua lực cản, vật trên lên cao bao nhiêu? Có cần dùng giải tích không?

<details>
<summary>Xem lời giải</summary>

Gia tốc không đổi nên dùng phương trình động học: h = v₀²/(2g) ≈ 128 m. Không cần tích phân.

</details>

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.1 Solving Problems with Newton’s Laws](<https://openstax.org/books/university-physics-volume-1/pages/6-1-solving-problems-with-newtons-laws>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/solving-problems-with-newtons-laws>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
