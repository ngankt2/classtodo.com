# Ma sát nghỉ và ma sát trượt

Tìm hiểu khi nào vật bắt đầu trượt, tra hệ số ma sát và kiểm tra dự đoán bằng ForceLab.

Sau bài này, bạn có thể phân biệt ma sát nghỉ với ma sát trượt, tính độ lớn của từng lực và dùng các định luật Newton để dự đoán khi nào vật chuyển động.

## Khi nào vật bắt đầu trượt?

Khi bạn đạp chân về phía sau, ma sát từ mặt đất có thể đẩy bạn tiến lên. Trên băng, đế giày khó bám đất hơn. Ma sát cũng làm một đĩa khúc côn cầu đang trượt chậm lại. Trong cả hai trường hợp, lực nằm dọc mặt tiếp xúc và cản chuyển động trượt tương đối hoặc xu hướng trượt. Khi không có xu hướng trượt, lực ma sát có thể bằng 0.

> [Hình 6.10](<https://classtodo.com/vi/science/friction#figure-6-10>). Bề mặt trông phẳng vẫn chỉ tiếp xúc tại những điểm nhô lên.

Thùng nặng khó khởi động vì hai bề mặt ép vào nhau và bám dính ở những điểm tiếp xúc nhỏ. Ngay cả bề mặt nhẵn cũng có thể bám dính. Bề mặt kim loại rất sạch còn có thể liên kết với nhau do hàn nguội. Đặt thêm vật nặng lên thùng thường làm nó khó trượt hơn, còn chất bôi trơn có thể giảm lực cản.

**Ma sát nghỉ**

$`0 \le f_{\mathrm{s}} \le \mu_{\mathrm{s}} N`$

Khi hai bề mặt còn đứng yên tương đối, lực ma sát tự điều chỉnh cho tới ngưỡng μₛN.

**Ma sát trượt**

$`f_{\mathrm{k}} \approx \mu_{\mathrm{k}} N`$

Khi hai bề mặt trượt lên nhau, lực ma sát hướng ngược với vận tốc tương đối giữa chúng.

> [Hình 6.11](<https://classtodo.com/vi/science/friction#figure-6-11>). Tăng lực đẩy thì ma sát nghỉ tăng theo tới ngưỡng. Khi vật bắt đầu trượt, lực ma sát thường giảm xuống mức thấp hơn.

N là độ lớn của phản lực pháp tuyến, tính bằng niutơn. Các hệ số μₛ và μₖ không có đơn vị và phụ thuộc vào cặp bề mặt. Thường μₖ nhỏ hơn, đôi khi gần bằng μₛ. Với bề mặt khô trượt chậm, lực ma sát thường ít thay đổi theo tốc độ. Đây là mô hình thực nghiệm, chỉ đúng gần đúng. Chất bôi trơn và tốc độ cao có thể làm kết quả thay đổi đáng kể.

## Dữ liệu tham khảo

Các hệ số là giá trị gần đúng. Khi hệ số được cho trong một khoảng, ForceLab dùng trung điểm của khoảng đó để đặt thông số.

**Hệ số ma sát gần đúng · Bảng 6.1 của OpenStax**

| Cặp bề mặt | μₛ | μₖ |
| --- | --- | --- |
| Cao su trên bê tông khô | 1 | 0,7 |
| Cao su trên bê tông ướt | 0,5–0,7 | 0,3–0,5 |
| Gỗ trên gỗ | 0,5 | 0,3 |
| Gỗ phủ sáp trên tuyết ướt | 0,14 | 0,1 |
| Kim loại trên gỗ | 0,5 | 0,3 |
| Thép trên thép khô | 0,6 | 0,3 |
| Thép trên thép có dầu | 0,05 | 0,03 |
| PTFE trên thép | 0,04 | 0,04 |
| Bề mặt khớp có dịch khớp | 0,016 | 0,015 |
| Đế giày trên gỗ | 0,9 | 0,7 |
| Đế giày trên băng | 0,1 | 0,05 |
| Băng trên băng | 0,1 | 0,03 |
| Thép trên băng | 0,04 | 0,02 |

Bảng cho thấy vật liệu ảnh hưởng thế nào. Hãy so sánh thép khô với thép có dầu, rồi so sánh đế giày trên gỗ và trên băng. Trong cơ thể, sụn nhẵn và dịch khớp giúp khớp cử động với ít ma sát và mài mòn. Khớp nhân tạo cũng dùng bề mặt có ma sát nhỏ vì lý do tương tự. Nước bọt, chất nhầy và gel y tế là những ví dụ khác về bôi trơn.

> [Hình 6.12](<https://classtodo.com/vi/science/friction#figure-6-12>). Bề mặt khớp gối nhân tạo được thiết kế để trượt với ma sát nhỏ. OpenStax điều chỉnh ảnh từ tác phẩm của Mike Baird.

## Ma sát trên mặt ngang

Khi đẩy theo phương ngang và vật không có gia tốc thẳng đứng, sàn đỡ toàn bộ trọng lượng nên N = mg. Thùng 100 kg có N = 980 N với g = 9,8 m/s². Nếu μₛ = 0,45, phải đẩy mạnh hơn 441 N (khoảng 440 N) mới làm thùng trượt. Khi thùng đã trượt, nếu μₖ = 0,30, lực đẩy 294 N (khoảng 290 N) cân bằng lực ma sát để thùng trượt đều.

### Ví dụ 6.10 · Một thùng hàng, bốn mức lực đẩy

Thùng 20,0 kg đứng yên lúc bắt đầu. Hai hệ số là μₛ = 0,700 và μₖ = 0,600. Trong bốn lần thử độc lập, đẩy thùng sang phải lần lượt với 20,0 N, 30,0 N, 120,0 N và 180,0 N. Tính lực ma sát mỗi lần.

> [Hình 6.13](<https://classtodo.com/vi/science/friction#figure-6-13>). Hai mũi tên ngang cho biết lực đẩy và ma sát có cân bằng hay không. Với cách đẩy này trên mặt ngang, hai lực thẳng đứng cân bằng.

1. Tính phản lực trước. Lực đẩy nằm ngang nên N = mg = 196 N. Ma sát nghỉ cực đại là 0,700 × 196 ≈ 137 N.
2. Ở 20,0 N, 30,0 N và 120,0 N, thùng vẫn đứng yên. Ma sát nghỉ hướng sang trái và có độ lớn lần lượt là 20,0 N, 30,0 N và 120,0 N.
3. Ở 180,0 N, thùng trượt sang phải. Ma sát trượt hướng sang trái với độ lớn 0,600 × 196 ≈ 118 N. Theo định luật II Newton, gia tốc hướng sang phải và bằng khoảng 3,1 m/s².

### Tự kiểm tra 6.7

Một khối 1,0 kg nằm trên mặt ngang với μₛ = 0,50 và μₖ = 0,40. Cần lực ngang bao nhiêu để khối bắt đầu trượt? Gia tốc ngay khi vừa trượt là bao nhiêu?

<details>
<summary>Xem lời giải</summary>

Ngưỡng là 0,50 × 9,8 = 4,9 N. Lực lớn hơn ngưỡng một chút làm khối bắt đầu trượt. Lúc vừa trượt, ma sát giảm còn 3,92 N và gia tốc tiến gần (4,9 − 3,92) / 1,0 = 0,98 m/s². Đúng tại ngưỡng, mô hình lý tưởng vẫn cho phép vật đứng yên.

</details>

## Ma sát trên mặt phẳng nghiêng

Chọn hai trục dọc và vuông góc với mặt dốc. Trọng lực có thành phần mg sin θ kéo vật xuống dốc, còn mg cos θ ép vật vào mặt dốc. Khi không có lực nào khác theo phương vuông góc và vật vẫn tiếp xúc với mặt dốc, N = mg cos θ. Nếu vật đang trượt, ma sát trượt có độ lớn fₖ = μₖmg cos θ và hướng ngược chiều trượt.

### Ví dụ 6.11 · Người trượt tuyết trên dốc 25°

Người trượt tuyết có khối lượng 62 kg và đang trượt xuống dốc. Biết lực ma sát là 45,0 N. Tính μₖ.

> [Hình 6.14](<https://classtodo.com/vi/science/friction#figure-6-14>). Chọn một trục dọc theo mặt dốc. Thành phần trọng lực vuông góc với dốc cân bằng phản lực pháp tuyến.

1. Theo phương vuông góc với mặt dốc, gia tốc bằng 0. Vậy N = 62 × 9,8 × cos 25° ≈ 551 N.
2. Chia lực ma sát cho phản lực. μₖ ≈ 45,0 / 551 ≈ 0,082. Tình trạng tuyết và bề mặt ván có thể làm giá trị này thay đổi.

### Đo μₖ bằng đồng xu và quyển sách

Nghiêng quyển sách đến góc mà đồng xu đang trượt có tốc độ gần như không đổi. Lúc đó mg sin θ = μₖmg cos θ, nên μₖ ≈ tan θ. Có thể gõ nhẹ quyển sách để đồng xu bắt đầu chuyển động ở góc này. Đo vài lần rồi so sánh độ chênh giữa các kết quả. Góc lớn hơn, tại đó đồng xu đang đứng yên vừa bắt đầu trượt, dùng để ước lượng μₛ.

## Chuyện gì xảy ra ở mặt tiếp xúc?

Trong mô hình đơn giản, lực ma sát phụ thuộc vào cặp vật liệu và phản lực pháp tuyến. Diện tích bề mặt nhìn thấy không xuất hiện trong công thức. Dưới kính hiển vi, phần lớn diện tích đó là những khe hở nhỏ. Khi ép mạnh hơn, nhiều điểm nhô lên chạm nhau hơn. Chúng có thể biến dạng, gãy hoặc bám dính vào nhau.

> [Hình 6.15](<https://classtodo.com/vi/science/friction#figure-6-15>). Lực ép lớn hơn có thể làm vùng tiếp xúc thật tăng lên dù diện tích nhìn thấy vẫn giữ nguyên.

Ở cấp nguyên tử, sự bám dính và biến dạng lặp lại có thể làm mạng nguyên tử dao động. Một phần năng lượng chuyển thành nhiệt, giống như khi xoa hai bàn tay. Trượt cũng có thể gây mài mòn và biến đổi hoá học ở bề mặt. Bằng cách kéo đầu dò rất nhỏ, nhà nghiên cứu có thể so sánh mức độ các vật liệu chống lại lực cắt tại vùng tiếp xúc.

> [Hình 6.16](<https://classtodo.com/vi/science/friction#figure-6-16>). Kéo một đầu dò rất nhỏ giúp đo mức độ cản trượt ngay tại mặt tiếp xúc.

1. Mô tả điều thay đổi khi nhiệt độ tăng. Dựa vào hình vẽ để so sánh chuyển động của hạt trong chất rắn, lỏng và khí.
2. Giải thích vì sao một phân tử khí có thể chuyển động nhanh dù kích thước rất nhỏ so với những vật ta thấy hằng ngày.

## Ba tình huống vận dụng

### Ví dụ 6.12 · Hai khối trượt nối qua ròng rọc

Một khối 2,00 kg đặt trên khối 4,00 kg. Dây và ròng rọc lý tưởng nối hai khối. Lực P kéo khối dưới sang trái, còn khối trên trượt đều sang phải. Hai mặt tiếp xúc đang trượt đều có μₖ = 0,400. Tính P.

> [Hình 6.17](<https://classtodo.com/vi/science/friction#figure-6-17>). Vẽ riêng từng khối. Khối trên chỉ tiếp xúc với khối dưới, còn khối dưới tiếp xúc cả khối trên lẫn sàn.

1. Khối trên nhận phản lực N₁ = 19,6 N từ khối dưới, nên chịu ma sát 7,84 N sang trái. Gia tốc bằng 0 nên lực căng dây hướng sang phải và bằng T = 7,84 N.
2. Sàn đỡ trọng lượng của cả hai khối nên N₂ = 58,8 N. Sàn tác dụng lên khối dưới lực ma sát 23,52 N sang phải. Khối trên cũng tác dụng lên khối dưới lực ma sát 7,84 N sang phải.
3. Dây cũng kéo khối dưới sang phải. Để khối dưới trượt đều, P phải cân bằng cả ba lực hướng sang phải. Vậy P = 7,84 + 7,84 + 23,52 = 39,2 N.

### Ví dụ 6.13 · Thùng hàng trên xe tải đang tăng tốc

Thùng hàng 50,0 kg nằm trên sàn xe tải phẳng với μₛ = 0,400 và μₖ = 0,300. Tính lực ma sát lên thùng khi xe tăng tốc về trước với gia tốc 2,00 m/s² và 5,00 m/s².

> [Hình 6.18](<https://classtodo.com/vi/science/friction#figure-6-18>). Ma sát kéo thùng về trước vì sàn xe có xu hướng trượt về phía trước bên dưới thùng.

1. Sàn đỡ thùng bằng phản lực 490 N nên ma sát nghỉ cực đại là 196 N. Với 2,00 m/s², thùng cần lực ma = 100 N để tăng tốc cùng xe. Ma sát nghỉ có thể tạo đủ lực và hướng về trước.
2. Với 5,00 m/s², thùng cần 250 N để theo kịp xe. Thùng bị trượt. Sàn vẫn kéo thùng về trước bằng lực ma sát trượt 0,300 × 490 = 147 N.
3. So với đất, thùng có gia tốc 147 / 50,0 = 2,94 m/s² về trước. So với xe, gia tốc là 2,94 − 5,00 = −2,06 m/s², hướng về đuôi xe.

### Ví dụ 6.14 · Người trượt ván tuyết xuống dốc

Người trượt ván đang xuống dốc 13° với μₖ = 0,20. Tính gia tốc dọc mặt dốc.

> [Hình 6.19](<https://classtodo.com/vi/science/friction#figure-6-19>). Hiệu giữa hai lực dọc dốc xác định gia tốc của người trượt.

1. Chọn chiều xuống dốc là chiều dương. Dọc mặt dốc, trọng lực kéo xuống với mg sin θ, còn ma sát trượt kéo lên với μₖmg cos θ. Lấy hiệu hai lực rồi chia cho m.
2. a = 9,8(sin 13° − 0,20 cos 13°) ≈ 0,29 m/s² theo chiều xuống dốc. Dốc thoải hơn hoặc ma sát lớn hơn có thể cho kết quả âm, tức người đang trượt chậm dần.

### Tự kiểm tra 6.8

Người đó đang trượt xuống dốc 10,0°. Gia tốc lúc này bằng bao nhiêu?

<details>
<summary>Xem lời giải</summary>

Vẫn chọn chiều xuống dốc là chiều dương, ta có a = 9,8(sin 10° − 0,20 cos 10°) ≈ −0,23 m/s². Gia tốc hướng lên dốc trong khi ván vẫn đang trượt xuống.

</details>

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §6.2 Friction](<https://openstax.org/books/university-physics-volume-1/pages/6-2-friction>).

Bản biên soạn này diễn giải lại nội dung, giữ hình OpenStax với chú thích mới và giữ số liệu tham khảo cùng dữ kiện ví dụ. Bản biên soạn được phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/friction>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
