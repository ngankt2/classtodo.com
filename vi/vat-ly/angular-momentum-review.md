# Mô-men động lượng: Ôn tập chương

Thuật ngữ, công thức, tóm tắt, câu hỏi khái niệm và bài tập về chuyển động lăn, mô-men động lượng và con quay.

## Thuật ngữ chính

**Mô-men động lượng**

Đại lượng tương tự động lượng trong chuyển động quay, bằng tích của mô-men quán tính và vận tốc góc.

**Định luật bảo toàn mô-men động lượng**

Khi không có mô-men lực ngoài tác dụng lên hệ, mô-men động lượng của hệ được bảo toàn: mô-men động lượng lúc đầu bằng mô-men động lượng lúc sau.

**Tuế sai**

Chuyển động tròn của trục một vật đang quay quanh một trục khác, do một mô-men lực gây ra.

**Chuyển động lăn**

Sự kết hợp của chuyển động quay và chuyển động tịnh tiến, có trượt hoặc không trượt.

## Phương trình chính

Vận tốc khối tâm của vật lăn

```math
v_{\text{CM}} = R\omega\tag{11.1}
```

Gia tốc khối tâm của vật lăn

```math
a_{\text{CM}} = R\alpha\tag{11.2}
```

Độ dời khối tâm của vật lăn

```math
d_{\text{CM}} = R\theta\tag{11.3}
```

Gia tốc của vật lăn không trượt xuống mặt phẳng nghiêng

```math
a_{\text{CM}} = \frac{mg\sin\theta}{m + I_{\text{CM}}/r^2}\tag{11.4}
```

Mô-men động lượng của một chất điểm

```math
\vec{l} = \vec{r} \times \vec{p}\tag{11.5}
```

Đạo hàm của mô-men động lượng bằng mô-men lực tổng hợp

```math
\frac{\mathrm{d}\vec{l}}{\mathrm{d}t} = \sum \vec{\tau}\tag{11.6}
```

Mô-men động lượng của hệ chất điểm

```math
\vec{L} = \vec{l}_1 + \vec{l}_2 + \cdots + \vec{l}_N\tag{11.7}
```

Với hệ chất điểm, đạo hàm của mô-men động lượng bằng mô-men lực ngoài tổng hợp

```math
\frac{\mathrm{d}\vec{L}}{\mathrm{d}t} = \sum \vec{\tau}\tag{11.8}
```

Mô-men động lượng của vật rắn quay

```math
L = I\omega\tag{11.9}
```

Bảo toàn mô-men động lượng (không có mô-men lực ngoài tổng hợp)

```math
\frac{\mathrm{d}\vec{L}}{\mathrm{d}t} = 0\tag{11.10}
```

Bảo toàn mô-men động lượng của hệ chất điểm

```math
\vec{L} = \vec{l}_1 + \vec{l}_2 + \cdots + \vec{l}_N = \text{constant}\tag{11.11}
```

Vận tốc góc tuế sai

```math
\omega_P = \frac{rMg}{I\omega}\tag{11.12}
```

## Tóm tắt

### 11.1 Chuyển động lăn

- Khi lăn không trượt, ma sát nghỉ tác dụng giữa vật và mặt tiếp xúc. Các hệ thức $`v_{\text{CM}}=R\omega`$, $`a_{\text{CM}}=R\alpha`$ và $`d_{\text{CM}}=R\theta`$ đều đúng: vận tốc, gia tốc và quãng đường của khối tâm bằng các đại lượng góc tương ứng nhân với bán kính của vật.
- Khi lăn có trượt, ma sát trượt tác dụng giữa vật và mặt tiếp xúc. Khi đó $`v_{\text{CM}}\ne R\omega`$, $`a_{\text{CM}}\ne R\alpha`$ và $`d_{\text{CM}}\ne R\theta`$.
- Có thể dùng định luật bảo toàn năng lượng để phân tích chuyển động lăn. Cơ năng được bảo toàn khi vật lăn không trượt, nhưng không bảo toàn khi vật trượt, vì ma sát trượt biến một phần năng lượng thành nhiệt.

### 11.2 Mô-men động lượng

- Mô-men động lượng $`\vec{l}=\vec{r}\times\vec{p}`$ của một chất điểm đối với gốc tọa độ đã chọn là tích có hướng của vectơ vị trí trong hệ tọa độ đó với động lượng của chất điểm.
- Mô-men động lượng $`\vec{L}=\sum_i \vec{l}_i`$ của hệ chất điểm đối với gốc tọa độ đã chọn là tổng vectơ mô-men động lượng của từng chất điểm trong hệ.
- Mô-men lực tổng hợp tác dụng lên hệ đối với một gốc bằng đạo hàm theo thời gian của mô-men động lượng của hệ đối với gốc đó: $`\frac{\mathrm{d}\vec{L}}{\mathrm{d}t}=\sum\vec{\tau}`$.
- Vật rắn quay có mô-men động lượng $`L=I\omega`$ hướng dọc theo trục quay. Đạo hàm theo thời gian $`\frac{\mathrm{d}L}{\mathrm{d}t}=\sum\tau`$ cho mô-men lực tổng hợp lên vật, cũng hướng dọc theo trục quay.

### 11.3 Bảo toàn mô-men động lượng

- Khi không có mô-men lực ngoài, tổng mô-men động lượng của hệ được bảo toàn. Đây là phiên bản quay của việc động lượng được bảo toàn khi hợp lực ngoài bằng không.
- Với một vật thay đổi hình dạng khi không có mô-men lực ngoài tổng hợp, bảo toàn mô-men động lượng cho $`I_f\omega_f=I_i\omega_i`$. Vận tốc góc tỉ lệ nghịch với mô-men quán tính, nên nếu mô-men quán tính giảm thì vận tốc góc phải tăng.
- Có thể phân tích hệ gồm cả chất điểm và vật rắn bằng bảo toàn mô-men động lượng, miễn là mô-men động lượng của mọi vật được tính đối với cùng một trục.

### 11.4 Tuế sai của con quay hồi chuyển

- Con quay hồi chuyển đang quay đặt trên một điểm tựa gần mặt đất sẽ tuế sai quanh một trục thẳng đứng, vì mô-men của trọng lực luôn nằm ngang và vuông góc với $`\vec{L}`$. Nếu con quay không quay, nó nhận mô-men động lượng theo hướng mô-men lực, quay quanh một trục nằm ngang và đổ xuống như ta vẫn chờ đợi.
- Vận tốc góc tuế sai là $`\omega_P=\frac{rMg}{I\omega}`$, trong đó r là khoảng cách từ điểm tựa đến khối tâm con quay, M là khối lượng con quay, I là mô-men quán tính của đĩa quay và $`\omega`$ là vận tốc góc của đĩa.

## Câu hỏi khái niệm

### 11.1 Chuyển động lăn

1. Một vật tròn được thả không vận tốc đầu từ đỉnh một mặt phẳng nghiêng không ma sát có thể chuyển động lăn được không?

<details>
<summary>Xem đáp án</summary>

Không. Lực ma sát nghỉ bằng không, nên không có gì tạo mô-men lực đối với khối tâm.

</details>

2. Một lon hình trụ bán kính R lăn không trượt trên mặt ngang. (a) Sau đúng một vòng quay, khối tâm của lon đã đi được quãng đường bao nhiêu? (b) Nếu có trượt thì quãng đường này lớn hơn hay nhỏ hơn?

3. Một bánh xe được thả từ đỉnh mặt phẳng nghiêng. Bánh xe dễ bị trượt hơn khi mặt nghiêng dốc hay thoai thoải?

<details>
<summary>Xem đáp án</summary>

Trên mặt nghiêng dốc. Hệ số ma sát nghỉ cần để giữ bánh xe lăn không trượt tăng theo góc nghiêng.

</details>

4. Vật nào lăn xuống mặt phẳng nghiêng nhanh hơn: hình trụ rỗng hay quả cầu đặc? Cả hai có cùng khối lượng và bán kính.

5. Một quả cầu rỗng và một hình trụ rỗng có cùng bán kính và khối lượng lăn không trượt lên mặt phẳng nghiêng với cùng tốc độ khối tâm ban đầu. Vật nào lên được độ cao lớn hơn trước khi dừng?

<details>
<summary>Xem đáp án</summary>

Hình trụ. Theo phương trình 11.4, độ lớn gia tốc dọc mặt nghiêng của nó nhỏ hơn, nên nó đi được xa hơn trước khi dừng.

</details>

### 11.2 Mô-men động lượng

6. Có thể gán mô-men động lượng cho một chất điểm mà không chọn trước điểm gốc không?

7. Với một chất điểm chuyển động thẳng, có điểm nào mà mô-men động lượng của nó đối với điểm đó bằng không không? Giả sử đường thẳng đi qua gốc tọa độ.

<details>
<summary>Xem đáp án</summary>

Có, mọi điểm trên đường thẳng đó, vì tích có hướng của hai vectơ song song bằng không.

</details>

8. Trong điều kiện nào một vật rắn có mô-men động lượng nhưng không có động lượng?

9. Một chất điểm chuyển động so với gốc đã chọn thì có động lượng. Cần điều kiện gì để mô-men động lượng của nó đối với gốc đó bằng không?

<details>
<summary>Xem đáp án</summary>

Chất điểm phải chuyển động trên một đường thẳng đi qua gốc đã chọn.

</details>

10. Nếu biết vận tốc của một chất điểm, ta có thể nói gì về mô-men động lượng của nó không?

### 11.3 Bảo toàn mô-men động lượng

11. Cánh quạt nhỏ ở đuôi trực thăng, quay trong mặt phẳng vuông góc với cánh quạt lớn, có tác dụng gì?

<details>
<summary>Xem đáp án</summary>

Nếu không có nó, thân trực thăng sẽ quay ngược chiều cánh quạt chính để bảo toàn mô-men động lượng. Cánh quạt đuôi tạo lực đẩy cách khối tâm máy bay một khoảng R, sinh ra mô-men lực ngăn điều đó.

</details>

12. Một em bé đi từ mép ngoài của đu quay đang quay vào phía tâm. Vận tốc góc của đu quay tăng, giảm hay không đổi? Giải thích, coi đu quay quay không ma sát.

13. Khi dây buộc quả bóng quấn dần quanh cột, vận tốc góc của quả bóng thay đổi thế nào?

<details>
<summary>Xem đáp án</summary>

Vận tốc góc tăng, vì mô-men quán tính của quả bóng đối với cột giảm khi dây ngắn lại.

</details>

14. Giả sử các khối băng ở hai cực vỡ ra và trôi về phía xích đạo mà không tan. Vận tốc góc của Trái Đất sẽ thay đổi thế nào?

15. Giải thích vì sao các ngôi sao quay nhanh hơn khi chúng co sụp.

<details>
<summary>Xem đáp án</summary>

Khối lượng dồn về gần trục quay hơn, làm mô-men quán tính giảm, nên vận tốc góc của ngôi sao tăng.

</details>

16. Vận động viên nhảy cầu co tay chân và cuộn người khi thực hiện các vòng lộn. Ngay trước khi chạm nước, họ duỗi thẳng tay chân để đi thẳng xuống (xem hình). Giải thích tác dụng của hai động tác này lên vận tốc góc và lên mô-men động lượng của họ.

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-16>). Người nhảy cầu co người để quay nhanh, rồi duỗi người để quay chậm lại trước khi chạm nước.

### 11.4 Tuế sai của con quay hồi chuyển

17. Con quay hồi chuyển trong hệ thống dẫn đường phải có mô-men động lượng không đổi hướng. Trên phương tiện, chúng được đặt trong một khoang tách khỏi thân chính, để thay đổi hướng của thân không ảnh hưởng đến con quay. Nếu tàu vũ trụ chịu lực và gia tốc lớn, làm sao hướng mô-men động lượng của con quay luôn giữ không đổi?

<details>
<summary>Xem đáp án</summary>

Muốn đổi hướng mô-men động lượng cần một mô-men lực vuông góc với nó. Các lực tác dụng lên tàu chỉ tác dụng lên phía ngoài khoang chứa con quay và không tạo mô-men lực lên đĩa đang quay.

</details>

18. Trái Đất tuế sai quanh trục thẳng đứng với chu kỳ 26 000 năm. Thảo luận xem có thể dùng phương trình 11.12 để tính vận tốc góc tuế sai của Trái Đất không.

## Bài tập

### 11.1 Chuyển động lăn

19. Lốp xe đường kính 75,0 cm của một ô tô đang chạy với tốc độ 90,0 km/h có vận tốc góc bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

$`v_\text{CM}=R\omega\Rightarrow\omega=66{,}7\,\mathrm{rad/s}`$

</details>

20. Một cậu bé đạp xe đi 2,00 km. Bánh xe có bán kính 30,0 cm. Trong cả chuyến đi, lốp xe quay được một góc tổng cộng bằng bao nhiêu?

21. Nếu cậu bé ở bài trước tăng tốc từ nghỉ lên 10,0 m/s trong 10,0 s thì gia tốc góc của lốp xe bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

$`\alpha=3{,}3\,\mathrm{rad/s^2}`$

</details>

22. Xe đua Công thức 1 có lốp đường kính 66 cm. Nếu xe chạy với tốc độ trung bình 300 km/h và giữ tốc độ này trong 1,5 giờ thì bánh xe quay được bao nhiêu vòng?

23. M\\u1ED9t vi\\u00EAn bi l\\u0103n t\\u1EEB ngh\\u1EC9 xu\\u1ED1ng m\\u1EB7t d\\u1ED1c nghi\\u00EAng $`30^\circ`$. (a) Gia t\\u1ED1c c\\u1EE7a bi b\\u1EB1ng bao nhi\\u00EAu? (b) Trong 3,0 s bi \\u0111i \\u0111\\u01B0\\u1EE3c bao xa?

<details>
<summary>Xem đáp án</summary>

Coi vi\\u00EAn bi l\\u00E0 qu\\u1EA3 c\\u1EA7u \\u0111\\u1EB7c, $`I_\text{CM}=\frac{2}{5}mr^2`$. (a) $`a_\text{CM}=3{,}5\,\mathrm{m/s^2}`$; (b) $`x=15{,}75\,\mathrm{m}`$.

</details>

24. Làm lại bài trước, thay viên bi bằng một hình trụ đặc. Giải thích kết quả mới.

25. M\\u1ED9t v\\u1EADt r\\u1EAFn c\\u00F3 ti\\u1EBFt di\\u1EC7n tr\\u00F2n \\u0111\\u01B0\\u1EE3c th\\u1EA3 t\\u1EEB \\u0111\\u1EC9nh m\\u1EB7t d\\u1ED1c nghi\\u00EAng $`30^\circ`$. V\\u1EADt l\\u0103n 10,0 m xu\\u1ED1ng ch\\u00E2n d\\u1ED1c trong 2,60 s. T\\u00ECm m\\u00F4-men qu\\u00E1n t\\u00EDnh c\\u1EE7a v\\u1EADt theo kh\\u1ED1i l\\u01B0\\u1EE3ng m v\\u00E0 b\\u00E1n k\\u00EDnh r.

<details>
<summary>Xem đáp án</summary>

Ch\\u1ECDn chi\\u1EC1u d\\u01B0\\u01A1ng h\\u01B0\\u1EDBng xu\\u1ED1ng d\\u1ED1c. T\\u1EEB $`a_\text{CM}=\frac{mg\sin\theta}{m+I_\text{CM}/r^2}`$ suy ra $`I_\text{CM}=r^2\left[\frac{mg\sin30^\circ}{a_\text{CM}}-m\right]`$. Ph\\u01B0\\u01A1ng tr\\u00ECnh \\u0111\\u1ED9ng h\\u1ECDc $`x-x_0=v_0t+\frac{1}{2}a_\text{CM}t^2`$ cho $`a_\text{CM}=2{,}96\,\mathrm{m/s^2}`$, n\\u00EAn $`I_\text{CM}=0{,}66\,mr^2`$.

</details>

26. Có thể coi một con yo-yo là hình trụ đặc khối lượng m, bán kính r, quấn quanh vành một sợi dây nhẹ (xem hình). Một đầu dây được giữ cố định. Nếu hình trụ rơi xuống trong khi dây tở ra không trượt thì gia tốc của hình trụ bằng bao nhiêu?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-26>). Các lực tác dụng lên hình trụ đang nhả dây (yo-yo).

27. M\\u1ED9t h\\u00ECnh tr\\u1EE5 \\u0111\\u1EB7c b\\u00E1n k\\u00EDnh 10,0 cm l\\u0103n c\\u00F3 tr\\u01B0\\u1EE3t xu\\u1ED1ng m\\u1EB7t d\\u1ED1c nghi\\u00EAng $`30^\circ`$. H\\u1EC7 s\\u1ED1 ma s\\u00E1t tr\\u01B0\\u1EE3t l\\u00E0 0,400. T\\u00EDnh gia t\\u1ED1c g\\u00F3c v\\u00E0 gia t\\u1ED1c d\\u00E0i c\\u1EE7a h\\u00ECnh tr\\u1EE5.

<details>
<summary>Xem đáp án</summary>

$`\alpha=67{,}9\,\mathrm{rad/s^2}`$; $`(a_\text{CM})_x=1{,}5\,\mathrm{m/s^2}`$

</details>

28. Một quả bóng bowling lăn không trượt lên một đường dốc cao 0,5 m để vào chỗ cất. Khối tâm của bóng có tốc độ ban đầu 3,0 m/s. (a) Tốc độ của bóng ở đỉnh dốc bằng bao nhiêu? (b) Nếu dốc cao 1 m thì bóng có lên được tới đỉnh không?

29. Một hình trụ đặc 40,0 kg lăn trên mặt ngang với tốc độ 6,0 m/s. Cần thực hiện một công bằng bao nhiêu để làm nó dừng lại?

<details>
<summary>Xem đáp án</summary>

$`W=-1080{,}0\,\mathrm{J}`$

</details>

30. Một quả cầu đặc 40,0 kg lăn trên mặt ngang với tốc độ 6,0 m/s. Cần một công bằng bao nhiêu để làm nó dừng lại? So sánh với bài trước.

31. M\\u1ED9t h\\u00ECnh tr\\u1EE5 \\u0111\\u1EB7c b\\u1EAFt \\u0111\\u1EA7u l\\u0103n l\\u00EAn t\\u1EEB ch\\u00E2n m\\u1EB7t d\\u1ED1c nghi\\u00EAng $`20^\circ`$ v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 10 m/s. N\\u00F3 \\u0111i \\u0111\\u01B0\\u1EE3c bao xa d\\u1ECDc theo m\\u1EB7t d\\u1ED1c?

<details>
<summary>Xem đáp án</summary>

C\\u01A1 n\\u0103ng \\u1EDF ch\\u00E2n d\\u1ED1c b\\u1EB1ng c\\u01A1 n\\u0103ng \\u1EDF \\u0111i\\u1EC3m cao nh\\u1EA5t: $`\frac{1}{2}mv_0^2+\frac{1}{2}\left(\frac{1}{2}mr^2\right)\left(\frac{v_0}{r}\right)^2=mgh\Rightarrow h=\frac{1}{g}\left(\frac{1}{2}+\frac{1}{4}\right)v_0^2`$. V\\u1EADy $`h=7{,}7\,\mathrm{m}`$, qu\\u00E3ng \\u0111\\u01B0\\u1EDDng d\\u1ECDc m\\u1EB7t d\\u1ED1c l\\u00E0 22,5 m.

</details>

32. M\\u1ED9t b\\u00E1nh xe h\\u00ECnh tr\\u1EE5 \\u0111\\u1EB7c kh\\u1ED1i l\\u01B0\\u1EE3ng M, b\\u00E1n k\\u00EDnh R \\u0111\\u01B0\\u1EE3c k\\u00E9o b\\u1EB1ng l\\u1EF1c $`\vec F`$ \\u0111\\u1EB7t t\\u1EA1i t\\u00E2m, h\\u1EE3p v\\u1EDBi ph\\u01B0\\u01A1ng ngang g\\u00F3c $`37^\circ`$ (xem h\\u00ECnh). \\u0110\\u1EC3 b\\u00E1nh xe l\\u0103n kh\\u00F4ng tr\\u01B0\\u1EE3t, $`|\vec F|`$ l\\u1EDBn nh\\u1EA5t b\\u1EB1ng bao nhi\\u00EAu? H\\u1EC7 s\\u1ED1 ma s\\u00E1t ngh\\u1EC9 v\\u00E0 ma s\\u00E1t tr\\u01B0\\u1EE3t l\\u00E0 $`\mu_\text{s}=0{,}40`$ v\\u00E0 $`\mu_\text{k}=0{,}30`$.

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-32>). Bánh xe bị kéo theo phương chếch 37° so với phương ngang.

33. Một hình trụ rỗng lăn không trượt được truyền một tốc độ ban đầu và lăn lên mặt dốc tới độ cao 1,0 m. Một quả cầu rỗng cùng khối lượng và bán kính được truyền cùng tốc độ ban đầu. Quả cầu lên tới độ cao bao nhiêu?

<details>
<summary>Xem đáp án</summary>

B\\u1EA3o to\\u00E0n n\\u0103ng l\\u01B0\\u1EE3ng cho t\\u1EEBng v\\u1EADt: $`\frac{1}{2}mv_0^2+\frac{1}{2}I_\text{Cyl}\omega_0^2=mgh_\text{Cyl}`$ v\\u00E0 $`\frac{1}{2}mv_0^2+\frac{1}{2}I_\text{Sph}\omega_0^2=mgh_\text{Sph}`$. V\\u1EDBi $`I_\text{Cyl}=mr^2`$ v\\u00E0 $`I_\text{Sph}=\frac{2}{3}mr^2`$, \\u0111\\u01B0\\u1EE3c $`h_\text{Cyl}=\frac{v_0^2}{g}`$ v\\u00E0 $`h_\text{Sph}=\frac{5v_0^2}{6g}`$, n\\u00EAn $`\frac{h_\text{Sph}}{h_\text{Cyl}}=\frac{5}{6}`$. Qu\\u1EA3 c\\u1EA7u l\\u00EAn t\\u1EDBi $`\frac{5}{6}(1{,}0\,\mathrm{m})=0{,}83\,\mathrm{m}`$.

</details>

### 11.2 Mô-men động lượng

34. M\\u1ED9t h\\u1EA1t 0,2 kg chuy\\u1EC3n \\u0111\\u1ED9ng d\\u1ECDc \\u0111\\u01B0\\u1EDDng th\\u1EB3ng $`y=2{,}0\,\mathrm{m}`$ v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 5,0 m/s. M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu?

35. M\\u1ED9t con chim 2,0 kg bay ngang qua \\u0111\\u1EA7u b\\u1EA1n \\u1EDF \\u0111\\u1ED9 cao 300,0 m v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 theo ph\\u01B0\\u01A1ng ngang 20,0 m/s. Vect\\u01A1 b\\u00E1n k\\u00EDnh t\\u1EEB b\\u1EA1n t\\u1EDBi con chim h\\u1EE3p v\\u1EDBi m\\u1EB7t \\u0111\\u1EA5t g\\u00F3c $`\theta`$; vect\\u01A1 b\\u00E1n k\\u00EDnh v\\u00E0 \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a chim c\\u00F9ng n\\u1EB1m trong m\\u1EB7t ph\\u1EB3ng xy. M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a con chim \\u0111\\u1ED1i v\\u1EDBi ch\\u1ED7 b\\u1EA1n \\u0111\\u1EE9ng b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

\\u0110\\u1ED9 l\\u1EDBn c\\u1EE7a t\\u00EDch c\\u00F3 h\\u01B0\\u1EDBng l\\u00E0 $`rp\sin\theta`$, trong \\u0111\\u00F3 $`r\sin\theta`$ ch\\u00EDnh l\\u00E0 \\u0111\\u1ED9 cao h. H\\u01B0\\u1EDBng vu\\u00F4ng g\\u00F3c v\\u1EDBi c\\u1EA3 hai vect\\u01A1; g\\u1ECDi l\\u00E0 $`\hat k`$ (n\\u1EB1m trong m\\u1EB7t ph\\u1EB3ng m\\u1EB7t \\u0111\\u1EA5t): $`\vec L=\vec r\times\vec p=hmv\,\hat k=(300{,}0\,\mathrm{m})(2{,}0\,\mathrm{kg})(20{,}0\,\mathrm{m/s})\,\hat k=12\,000{,}0\,\mathrm{kg\cdot m^2/s}\,\hat k`$.

</details>

36. Một xe đua Công thức 1 nặng 750,0 kg vào một khúc cua tròn ở Monaco với tốc độ 220,0 km/h, đi ngược chiều kim đồng hồ quanh tâm đường tròn. Ở đoạn khác, xe vào khúc cua tròn thứ hai với tốc độ 180 km/h, cũng ngược chiều kim đồng hồ. Bán kính khúc cua thứ nhất là 130,0 m, khúc cua thứ hai là 100,0 m. So sánh mô-men động lượng của xe đối với tâm mỗi khúc cua.

37. M\\u1ED9t h\\u1EA1t 5,0 kg c\\u00F3 vect\\u01A1 v\\u1ECB tr\\u00ED $`\vec r=(2{,}0\hat i-3{,}0\hat j)\,\mathrm{m}`$ t\\u1EA1i th\\u1EDDi \\u0111i\\u1EC3m v\\u1EADn t\\u1ED1c c\\u1EE7a n\\u00F3 l\\u00E0 $`\vec v=(3{,}0\hat i)\,\mathrm{m/s}`$. (a) M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu? (b) N\\u1EBFu l\\u00FAc \\u0111\\u00F3 c\\u00F3 l\\u1EF1c $`\vec F=5{,}0\hat j\,\mathrm{N}`$ t\\u00E1c d\\u1EE5ng l\\u00EAn h\\u1EA1t th\\u00EC m\\u00F4-men l\\u1EF1c \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

(a) $`\vec l=45{,}0\,\mathrm{kg\cdot m^2/s}\,\hat k`$; (b) $`\vec\tau=10{,}0\,\mathrm{N\cdot m}\,\hat k`$

</details>

38. Dùng quy tắc bàn tay phải để xác định hướng mô-men động lượng đối với gốc tọa độ của các hạt trong hình dưới. Trục z hướng ra khỏi trang giấy.

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-38>). Vị trí và vận tốc của bốn hạt.

39. Gi\\u1EA3 s\\u1EED c\\u00E1c h\\u1EA1t \\u1EDF b\\u00E0i tr\\u01B0\\u1EDBc c\\u00F3 kh\\u1ED1i l\\u01B0\\u1EE3ng $`m_1=0{,}10\,\mathrm{kg}`$, $`m_2=0{,}20\,\mathrm{kg}`$, $`m_3=0{,}30\,\mathrm{kg}`$, $`m_4=0{,}40\,\mathrm{kg}`$ v\\u00E0 v\\u1EADn t\\u1ED1c $`\vec v_1=2{,}0\hat i\,\mathrm{m/s}`$, $`\vec v_2=(3{,}0\hat i-3{,}0\hat j)\,\mathrm{m/s}`$, $`\vec v_3=-1{,}5\hat j\,\mathrm{m/s}`$, $`\vec v_4=-4{,}0\hat i\,\mathrm{m/s}`$. (a) T\\u00EDnh m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a t\\u1EEBng h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9. (b) T\\u1ED5ng m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EC7 b\\u1ED1n h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

(a) $`\vec l_1=-0{,}4\,\mathrm{kg\cdot m^2/s}\,\hat k`$, $`\vec l_2=\vec l_4=0`$, $`\vec l_3=1{,}35\,\mathrm{kg\cdot m^2/s}\,\hat k`$; (b) $`\vec L=0{,}95\,\mathrm{kg\cdot m^2/s}\,\hat k`$

</details>

40. Hai hạt cùng khối lượng chuyển động cùng tốc độ, ngược chiều nhau trên hai đường thẳng song song cách nhau một khoảng d. Chứng minh rằng mô-men động lượng của hệ hai hạt này như nhau dù chọn điểm nào làm điểm quy chiếu.

41. M\\u1ED9t m\\u00E1y bay kh\\u1ED1i l\\u01B0\\u1EE3ng $`4{,}0\times10^4\,\mathrm{kg}`$ bay ngang \\u1EDF \\u0111\\u1ED9 cao 10 km v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 kh\\u00F4ng \\u0111\\u1ED5i 250 m/s so v\\u1EDBi m\\u1EB7t \\u0111\\u1EA5t. (a) \\u0110\\u1ED9 l\\u1EDBn m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a m\\u00E1y bay \\u0111\\u1ED1i v\\u1EDBi m\\u1ED9t ng\\u01B0\\u1EDDi quan s\\u00E1t \\u0111\\u1EE9ng ngay b\\u00EAn d\\u01B0\\u1EDBi b\\u1EB1ng bao nhi\\u00EAu? (b) M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u00F3 thay \\u0111\\u1ED5i khi m\\u00E1y bay ti\\u1EBFp t\\u1EE5c bay \\u1EDF \\u0111\\u1ED9 cao kh\\u00F4ng \\u0111\\u1ED5i kh\\u00F4ng?

<details>
<summary>Xem đáp án</summary>

(a) $`L=1{,}0\times10^{11}\,\mathrm{kg\cdot m^2/s}`$; (b) Kh\\u00F4ng. T\\u00EDch c\\u00F3 h\\u01B0\\u1EDBng ch\\u1EC9 ph\\u1EE5 thu\\u1ED9c kho\\u1EA3ng c\\u00E1ch vu\\u00F4ng g\\u00F3c t\\u1EEB \\u0111\\u01B0\\u1EDDng bay t\\u1EDBi m\\u1EB7t \\u0111\\u1EA5t, d\\u00F9 m\\u00E1y bay \\u1EDF \\u0111\\u00E2u tr\\u00EAn \\u0111\\u01B0\\u1EDDng bay.

</details>

42. T\\u1EA1i m\\u1ED9t th\\u1EDDi \\u0111i\\u1EC3m, h\\u1EA1t 1,0 kg c\\u00F3 v\\u1ECB tr\\u00ED $`\vec r=(2{,}0\hat i-4{,}0\hat j+6{,}0\hat k)\,\mathrm{m}`$, v\\u1EADn t\\u1ED1c $`\vec v=(-1{,}0\hat i+4{,}0\hat j+1{,}0\hat k)\,\mathrm{m/s}`$, v\\u00E0 l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn n\\u00F3 l\\u00E0 $`\vec F=(10{,}0\hat i+15{,}0\hat j)\,\mathrm{N}`$. (a) M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu? (b) M\\u00F4-men l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu? (c) T\\u1ED1c \\u0111\\u1ED9 bi\\u1EBFn thi\\u00EAn m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t t\\u1EA1i th\\u1EDDi \\u0111i\\u1EC3m n\\u00E0y b\\u1EB1ng bao nhi\\u00EAu?

43. M\\u1ED9t h\\u1EA1t kh\\u1ED1i l\\u01B0\\u1EE3ng m \\u0111\\u01B0\\u1EE3c th\\u1EA3 r\\u01A1i t\\u1EA1i \\u0111i\\u1EC3m $`(-d,0)`$ v\\u00E0 r\\u01A1i th\\u1EB3ng \\u0111\\u1EE9ng trong tr\\u01B0\\u1EDDng h\\u1EA5p d\\u1EABn c\\u1EE7a Tr\\u00E1i \\u0110\\u1EA5t $`-g\hat j`$. (a) Vi\\u1EBFt bi\\u1EC3u th\\u1EE9c m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi tr\\u1EE5c z, h\\u01B0\\u1EDBng ra kh\\u1ECFi trang gi\\u1EA5y nh\\u01B0 h\\u00ECnh d\\u01B0\\u1EDBi. (b) T\\u00EDnh m\\u00F4-men l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi tr\\u1EE5c z. (c) M\\u00F4-men l\\u1EF1c c\\u00F3 b\\u1EB1ng t\\u1ED1c \\u0111\\u1ED9 bi\\u1EBFn thi\\u00EAn c\\u1EE7a m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng kh\\u00F4ng?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-43>). Hạt được thả tại (−d; 0) rơi dưới tác dụng của trọng lực.

<details>
<summary>Xem đáp án</summary>

(a) $`\vec v=-gt\,\hat j`$, $`\vec r_\perp=-d\,\hat i`$, n\\u00EAn $`\vec l=mdgt\,\hat k`$; (b) $`\vec F=-mg\,\hat j`$, $`\sum\vec\tau=dmg\,\hat k`$; (c) c\\u00F3.

</details>

44. (a) Tính mô-men động lượng của Trái Đất trên quỹ đạo quanh Mặt Trời. (b) So sánh với mô-men động lượng của Trái Đất khi tự quay quanh trục của nó.

45. Một tảng đá 20 kg, bán kính 20 cm lăn từ nghỉ xuống một ngọn đồi cao 15 m. (a) Mô-men động lượng của nó khi xuống được nửa đồi bằng bao nhiêu? (b) Ở chân đồi?

<details>
<summary>Xem đáp án</summary>

(a) $`mgh=\frac{1}{2}m(r\omega)^2+\frac{1}{2}\cdot\frac{2}{5}mr^2\omega^2`$ cho $`\omega=51{,}2\,\mathrm{rad/s}`$ v\\u00E0 $`L=16{,}4\,\mathrm{kg\cdot m^2/s}`$; (b) $`\omega=72{,}5\,\mathrm{rad/s}`$, $`L=23{,}2\,\mathrm{kg\cdot m^2/s}`$.

</details>

46. Một vệ tinh quay 6,0 vòng/s. Thân chính là quả cầu bán kính 2,0 m, khối lượng 10 000 kg; hai ăng-ten nhô ra từ khối tâm của thân, mỗi cái coi như một thanh dài 3,0 m, khối lượng 10 kg. Các ăng-ten nằm trong mặt phẳng quay. Mô-men động lượng của vệ tinh bằng bao nhiêu?

47. M\\u1ED9t c\\u00E1nh qu\\u1EA1t c\\u00F3 hai c\\u00E1nh, m\\u1ED7i c\\u00E1nh d\\u00E0i 3,0 m, kh\\u1ED1i l\\u01B0\\u1EE3ng 120 kg; coi c\\u1EA3 c\\u00E1nh qu\\u1EA1t l\\u00E0 m\\u1ED9t thanh quay quanh kh\\u1ED1i t\\u00E2m. C\\u00E1nh qu\\u1EA1t b\\u1EAFt \\u0111\\u1EA7u t\\u1EEB ngh\\u1EC9 v\\u00E0 t\\u0103ng t\\u1ED1c \\u0111\\u1EC1u l\\u00EAn 1200 v\\u00F2ng/ph\\u00FAt trong 30 s. (a) M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a c\\u00E1nh qu\\u1EA1t t\\u1EA1i $`t=10\,\mathrm{s}`$ v\\u00E0 $`t=20\,\mathrm{s}`$ b\\u1EB1ng bao nhi\\u00EAu? (b) M\\u00F4-men l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn c\\u00E1nh qu\\u1EA1t b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

(a) $`I=720{,}0\,\mathrm{kg\cdot m^2}`$, $`\alpha=4{,}20\,\mathrm{rad/s^2}`$. T\\u1EA1i 10 s, $`\omega=42{,}0\,\mathrm{rad/s}`$ v\\u00E0 $`L=3{,}02\times10^4\,\mathrm{kg\cdot m^2/s}`$; t\\u1EA1i 20 s, $`\omega=84{,}0\,\mathrm{rad/s}`$ v\\u00E0 $`L\approx6{,}05\times10^4\,\mathrm{kg\cdot m^2/s}`$. (b) $`\tau=3{,}03\times10^3\,\mathrm{N\cdot m}`$.

</details>

48. Pulsar l\\u00E0 sao neutron quay r\\u1EA5t nhanh. Pulsar trong tinh v\\u00E2n Con Cua (ch\\u00F2m Kim Ng\\u01B0u) c\\u00F3 chu k\\u1EF3 $`33{,}5\times10^{-3}\,\mathrm{s}`$, b\\u00E1n k\\u00EDnh 10,0 km v\\u00E0 kh\\u1ED1i l\\u01B0\\u1EE3ng $`2{,}8\times10^{30}\,\mathrm{kg}`$. Chu k\\u1EF3 quay t\\u0103ng d\\u1EA7n v\\u00EC b\\u1EE9c x\\u1EA1 \\u0111i\\u1EC7n t\\u1EEB ph\\u00E1t ra l\\u00E0m gi\\u1EA3m n\\u0103ng l\\u01B0\\u1EE3ng quay m\\u00E0 kh\\u00F4ng \\u0111\\u1ED5i b\\u00E1n k\\u00EDnh. (a) M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a pulsar b\\u1EB1ng bao nhi\\u00EAu? (b) N\\u1EBFu v\\u1EADn t\\u1ED1c g\\u00F3c gi\\u1EA3m v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 $`10^{-14}\,\mathrm{rad/s^2}`$ th\\u00EC m\\u00F4-men l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn pulsar b\\u1EB1ng bao nhi\\u00EAu?

49. Cánh của một tua-bin gió dài 30 m và quay tối đa 20 vòng/phút. (a) Nếu mỗi cánh nặng 6000 kg và rô-to có ba cánh, tính mô-men động lượng của tua-bin ở tốc độ này. (b) Cần mô-men lực bằng bao nhiêu để đưa cánh lên tốc độ tối đa trong 5 phút?

<details>
<summary>Xem đáp án</summary>

(a) $`L=1{,}131\times10^7\,\mathrm{kg\cdot m^2/s}`$; (b) $`\tau=3{,}77\times10^4\,\mathrm{N\cdot m}`$

</details>

50. Một đoàn tàu lượn 3000,0 kg phải đi an toàn qua một vòng tròn thẳng đứng bán kính 50,0 m. Coi tàu là chất điểm và bỏ qua ma sát, mô-men động lượng nhỏ nhất của tàu ở đáy vòng bằng bao nhiêu?

51. Một xe đạp địa hình đang chạy 10,0 m/s thì bật nhảy rời mặt đất. Bánh trước có khối lượng 750 g, bán kính 35 cm. Mô-men động lượng của bánh xe đang quay ngay lúc xe rời mặt đất bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

$`\omega=28{,}6\,\mathrm{rad/s}\Rightarrow L=2{,}6\,\mathrm{kg\cdot m^2/s}`$

</details>

### 11.3 Bảo toàn mô-men động lượng

52. Một đĩa khối lượng 2,0 kg, bán kính 60 cm, có một vật nhỏ 0,05 kg gắn ở mép, đang quay 2,0 vòng/s. Vật nhỏ, vẫn gắn trên đĩa, trượt từ từ vào tâm đĩa. Tốc độ quay cuối cùng của đĩa bằng bao nhiêu?

53. M\\u1EB7t Tr\\u1EDDi c\\u00F3 kh\\u1ED1i l\\u01B0\\u1EE3ng $`2{,}0\times10^{30}\,\mathrm{kg}`$, b\\u00E1n k\\u00EDnh $`7{,}0\times10^5\,\mathrm{km}`$ v\\u00E0 chu k\\u1EF3 t\\u1EF1 quay kho\\u1EA3ng 28 ng\\u00E0y. N\\u1EBFu M\\u1EB7t Tr\\u1EDDi co l\\u1EA1i th\\u00E0nh sao l\\u00F9n tr\\u1EAFng b\\u00E1n k\\u00EDnh $`3{,}5\times10^3\,\mathrm{km}`$ m\\u00E0 kh\\u00F4ng m\\u1EA5t kh\\u1ED1i l\\u01B0\\u1EE3ng, v\\u00E0 tr\\u01B0\\u1EDBc l\\u1EABn sau \\u0111\\u1EC1u coi l\\u00E0 qu\\u1EA3 c\\u1EA7u \\u0111\\u1ED3ng ch\\u1EA5t, th\\u00EC chu k\\u1EF3 quay khi \\u0111\\u00F3 b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

Cho $`\frac{2}{5}M_\text{S}R_0^2\frac{2\pi}{T_0}=\frac{2}{5}M_\text{S}R_\text{f}^2\frac{2\pi}{T_\text{f}}`$. Suy ra $`T_\text{f}=28\,\text{ng\u00E0y}\cdot\frac{(3{,}5\times10^3\,\mathrm{km})^2}{(7{,}0\times10^5\,\mathrm{km})^2}=7{,}0\times10^{-4}\,\text{ng\u00E0y}=60{,}5\,\mathrm{s}`$.

</details>

54. M\\u1ED9t h\\u00ECnh tr\\u1EE5 c\\u00F3 m\\u00F4-men qu\\u00E1n t\\u00EDnh $`I_1=2{,}0\,\mathrm{kg\cdot m^2}`$ quay theo chi\\u1EC1u kim \\u0111\\u1ED3ng h\\u1ED3 quanh tr\\u1EE5c th\\u1EB3ng \\u0111\\u1EE9ng qua t\\u00E2m v\\u1EDBi $`\omega_1=5{,}0\,\mathrm{rad/s}`$. H\\u00ECnh tr\\u1EE5 th\\u1EE9 hai c\\u00F3 $`I_2=1{,}0\,\mathrm{kg\cdot m^2}`$ quay ng\\u01B0\\u1EE3c chi\\u1EC1u kim \\u0111\\u1ED3ng h\\u1ED3 quanh c\\u00F9ng tr\\u1EE5c v\\u1EDBi $`\omega_2=8{,}0\,\mathrm{rad/s}`$. N\\u1EBFu hai h\\u00ECnh tr\\u1EE5 d\\u00EDnh v\\u00E0o nhau v\\u00E0 quay c\\u00F9ng tr\\u1EE5c, t\\u1ED1c \\u0111\\u1ED9 g\\u00F3c c\\u1EE7a h\\u1EC7 b\\u1EB1ng bao nhi\\u00EAu? Bao nhi\\u00EAu ph\\u1EA7n tr\\u0103m \\u0111\\u1ED9ng n\\u0103ng ban \\u0111\\u1EA7u b\\u1ECB m\\u1EA5t do ma s\\u00E1t?

55. M\\u1ED9t v\\u1EADn \\u0111\\u1ED9ng vi\\u00EAn nh\\u1EA3y c\\u1EA7u r\\u1EDDi v\\u00E1n cao v\\u1EDBi th\\u00E2n du\\u1ED7i th\\u1EB3ng, r\\u1ED3i co ng\\u01B0\\u1EDDi v\\u00E0 th\\u1EF1c hi\\u1EC7n ba v\\u00F2ng l\\u1ED9n ng\\u01B0\\u1EE3c tr\\u01B0\\u1EDBc khi ch\\u1EA1m n\\u01B0\\u1EDBc. M\\u00F4-men qu\\u00E1n t\\u00EDnh c\\u1EE7a c\\u00F4 l\\u00E0 $`16{,}9\,\mathrm{kg\cdot m^2}`$ tr\\u01B0\\u1EDBc khi co ng\\u01B0\\u1EDDi v\\u00E0 $`4{,}2\,\mathrm{kg\cdot m^2}`$ khi co ng\\u01B0\\u1EDDi. N\\u1EBFu ba v\\u00F2ng l\\u1ED9n m\\u1EA5t 1,4 s th\\u00EC c\\u00F4 ph\\u1EA3i t\\u1EA1o cho c\\u01A1 th\\u1EC3 t\\u1ED1c \\u0111\\u1ED9 quay b\\u1EB1ng bao nhi\\u00EAu khi r\\u1EDDi v\\u00E1n, tr\\u01B0\\u1EDBc l\\u00FAc co ng\\u01B0\\u1EDDi?

<details>
<summary>Xem đáp án</summary>

$`f_\text{f}=2{,}1\,\text{v\u00F2ng/s}\Rightarrow f_0=0{,}5\,\text{v\u00F2ng/s}`$

</details>

56. Một vệ tinh của Trái Đất có điểm viễn địa cách mặt đất 2500 km và điểm cận địa cách mặt đất 500 km. Tốc độ ở điểm viễn địa là 6260 m/s. Tốc độ ở điểm cận địa bằng bao nhiêu? Bán kính Trái Đất là 6370 km (xem hình).

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-56>). Tốc độ tại điểm gần nhất và xa nhất của quỹ đạo elip.

57. Quỹ đạo Molniya là quỹ đạo có tâm sai rất lớn dành cho vệ tinh viễn thông, giúp các nước Bắc Âu và vùng Nga lân cận nhìn thấy vệ tinh trong thời gian dài (xem hình). Một vệ tinh trên quỹ đạo này có điểm viễn địa cách tâm Trái Đất 40 000,0 km, tốc độ tại đó 1,68 km/s. Tốc độ của nó ở điểm cận địa, cách mặt đất 200,0 km, bằng bao nhiêu?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-57>). Quỹ đạo kiểu Molniya: vệ tinh đi chậm gần viễn địa và nhanh gần cận địa.

<details>
<summary>Xem đáp án</summary>

$`r_\text{P}mv_\text{P}=r_\text{A}mv_\text{A}\Rightarrow v_\text{P}=10{,}2\,\mathrm{km/s}`$

</details>

58. Một hạt 20 g đang chuyển động 10,0 m/s va chạm rồi dính vào mép một hình trụ đặc đồng chất như hình dưới. Hình trụ (khối lượng 0,5 kg, bán kính 10 cm) ban đầu đứng yên và có thể quay tự do quanh trục qua tâm, vuông góc với trang giấy. (a) Vận tốc góc của hệ sau va chạm bằng bao nhiêu? (b) Bao nhiêu động năng bị mất trong va chạm?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-58>). Một hạt va chạm và dính vào vành hình trụ.

59. M\\u1ED9t con b\\u1ECD 0,020 kg \\u0111\\u1EADu y\\u00EAn \\u1EDF m\\u00E9p m\\u1ED9t \\u0111\\u0129a \\u0111\\u1EB7c ($`M=0{,}10\,\mathrm{kg}`$, $`R=0{,}10\,\mathrm{m}`$) \\u0111ang quay 10,0 rad/s trong m\\u1EB7t ph\\u1EB3ng ngang quanh tr\\u1EE5c th\\u1EB3ng \\u0111\\u1EE9ng qua t\\u00E2m. Con b\\u1ECD b\\u00F2 v\\u00E0o t\\u00E2m \\u0111\\u0129a. (a) V\\u1EADn t\\u1ED1c g\\u00F3c m\\u1EDBi c\\u1EE7a \\u0111\\u0129a b\\u1EB1ng bao nhi\\u00EAu? (b) \\u0110\\u1ED9ng n\\u0103ng c\\u1EE7a h\\u1EC7 thay \\u0111\\u1ED5i bao nhi\\u00EAu? (c) N\\u1EBFu con b\\u1ECD b\\u00F2 tr\\u1EDF ra m\\u00E9p th\\u00EC v\\u1EADn t\\u1ED1c g\\u00F3c khi \\u0111\\u00F3 b\\u1EB1ng bao nhi\\u00EAu? (d) \\u0110\\u1ED9ng n\\u0103ng m\\u1EDBi c\\u1EE7a h\\u1EC7 b\\u1EB1ng bao nhi\\u00EAu? (e) Nguy\\u00EAn nh\\u00E2n n\\u00E0o l\\u00E0m \\u0111\\u1ED9ng n\\u0103ng t\\u0103ng r\\u1ED3i gi\\u1EA3m?

<details>
<summary>Xem đáp án</summary>

(a) $`I_\text{disk}=5{,}0\times10^{-4}\,\mathrm{kg\cdot m^2}`$, $`I_\text{bug}=2{,}0\times10^{-4}\,\mathrm{kg\cdot m^2}`$; $`(I_\text{disk}+I_\text{bug})\omega_1=I_\text{disk}\omega_2\Rightarrow\omega_2=14{,}0\,\mathrm{rad/s}`$. (b) $`\Delta K=0{,}014\,\mathrm{J}`$. (c) $`\omega_3=10{,}0\,\mathrm{rad/s}`$, tr\\u1EDF l\\u1EA1i gi\\u00E1 tr\\u1ECB ban \\u0111\\u1EA7u. (d) $`\frac{1}{2}(I_\text{disk}+I_\text{bug})\omega_3^2=0{,}035\,\mathrm{J}`$, tr\\u1EDF l\\u1EA1i gi\\u00E1 tr\\u1ECB ban \\u0111\\u1EA7u. (e) C\\u00F4ng do con b\\u1ECD th\\u1EF1c hi\\u1EC7n khi b\\u00F2 tr\\u00EAn \\u0111\\u0129a.

</details>

60. Một thanh đồng chất khối lượng 200 g, dài 100 cm có thể quay trong mặt phẳng ngang quanh trục thẳng đứng cố định đi qua tâm và vuông góc với thanh. Hai hạt cườm nhỏ, mỗi hạt 20 g, nằm trong rãnh dọc thanh, được chốt giữ ở hai bên tâm, cách trục 10 cm. Ở vị trí này thanh quay với vận tốc góc 10,0 rad/s. Khi mở chốt, hai hạt trượt ra ngoài. (a) Vận tốc góc của thanh khi hai hạt tới hai đầu thanh bằng bao nhiêu? (b) Nếu hai hạt văng ra khỏi thanh thì vận tốc góc bằng bao nhiêu?

61. M\\u1ED9t \\u0111u quay c\\u00F3 b\\u00E1n k\\u00EDnh 2,0 m v\\u00E0 m\\u00F4-men qu\\u00E1n t\\u00EDnh $`300\,\mathrm{kg\cdot m^2}`$. M\\u1ED9t c\\u1EADu b\\u00E9 50 kg ch\\u1EA1y theo ph\\u01B0\\u01A1ng ti\\u1EBFp tuy\\u1EBFn v\\u1EDBi v\\u00E0nh v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 4,0 m/s r\\u1ED3i nh\\u1EA3y l\\u00EAn. N\\u1EBFu \\u0111u quay ban \\u0111\\u1EA7u \\u0111\\u1EE9ng y\\u00EAn th\\u00EC v\\u1EADn t\\u1ED1c g\\u00F3c sau khi c\\u1EADu b\\u00E9 nh\\u1EA3y l\\u00EAn b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

$`L_\text{i}=400{,}0\,\mathrm{kg\cdot m^2/s}`$, $`L_\text{f}=(500{,}0\,\mathrm{kg\cdot m^2})\,\omega`$, n\\u00EAn $`\omega=0{,}80\,\mathrm{rad/s}`$.

</details>

62. Một đu quay ở sân chơi có khối lượng 120 kg, bán kính 1,80 m, đang quay 0,500 vòng/s. Một em bé 22,0 kg, ban đầu đứng yên, bám vào mép ngoài để lên đu quay. Vận tốc góc mới bằng bao nhiêu?

63. Ba em bé ngồi ở mép một đu quay 100 kg, bán kính 1,60 m, đang quay 20,0 vòng/phút. Khối lượng các em là 22,0; 28,0 và 33,0 kg. Nếu em nặng 28,0 kg di chuyển vào tâm, vận tốc góc mới tính theo vòng/phút bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

$`I_0=340{,}48\,\mathrm{kg\cdot m^2}`$, $`I_\text{f}=268{,}8\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{f}=25{,}33\,\text{v\u00F2ng/ph\u00FAt}`$

</details>

64. (a) T\\u00EDnh m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a m\\u1ED9t v\\u1EADn \\u0111\\u1ED9ng vi\\u00EAn tr\\u01B0\\u1EE3t b\\u0103ng \\u0111ang xoay 6,00 v\\u00F2ng/s v\\u1EDBi m\\u00F4-men qu\\u00E1n t\\u00EDnh $`0{,}400\,\mathrm{kg\cdot m^2}`$. (b) Anh gi\\u1EA3m t\\u1ED1c \\u0111\\u1ED9 xoay b\\u1EB1ng c\\u00E1ch dang tay, l\\u00E0m t\\u0103ng m\\u00F4-men qu\\u00E1n t\\u00EDnh. T\\u00ECm m\\u00F4-men qu\\u00E1n t\\u00EDnh c\\u1EE7a anh n\\u1EBFu v\\u1EADn t\\u1ED1c g\\u00F3c gi\\u1EA3m c\\u00F2n 1,25 v\\u00F2ng/s. (c) Gi\\u1EA3 s\\u1EED anh v\\u1EABn kh\\u00E9p tay v\\u00E0 ma s\\u00E1t c\\u1EE7a m\\u1EB7t b\\u0103ng l\\u00E0m anh ch\\u1EADm l\\u1EA1i c\\u00F2n 3,00 v\\u00F2ng/s trong 15,0 s. M\\u00F4-men l\\u1EF1c trung b\\u00ECnh t\\u00E1c d\\u1EE5ng b\\u1EB1ng bao nhi\\u00EAu?

65. Hai vận động viên trượt băng sinh đôi tiến lại gần nhau như hình dưới rồi nắm tay nhau. (a) Mỗi người có tốc độ ban đầu 2,50 m/s so với mặt băng, khối lượng 70,0 kg và khối tâm cách chỗ hai bàn tay nắm 0,800 m. Coi mỗi người là chất điểm ở bán kính này, tìm vận tốc góc cuối cùng. (b) So sánh động năng ban đầu và động năng cuối.

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-65>). Hai người trượt băng nắm tay và quay quanh tâm chung.

<details>
<summary>Xem đáp án</summary>

(a) $`L=280\,\mathrm{kg\cdot m^2/s}`$, $`I_\text{f}=89{,}6\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{f}=3{,}125\,\mathrm{rad/s}`$; (b) $`K_\text{i}=437{,}5\,\mathrm{J}`$ v\\u00E0 $`K_\text{f}=437{,}5\,\mathrm{J}`$.

</details>

66. Một cầu thủ bắt bóng chày giơ thẳng tay lên để bắt quả bóng bay 40 m/s. Bóng nặng 0,145 kg; cánh tay dài 0,5 m, khối lượng 4,0 kg. (a) Vận tốc góc của cánh tay quanh khớp vai ngay sau khi bắt bóng bằng bao nhiêu? (b) Nếu anh dừng chuyển động quay của tay 0,3 s sau khi bắt bóng thì mô-men lực tác dụng bằng bao nhiêu?

67. Năm 2015 tại Warsaw, Olivia Oliver đến từ Nova Scotia lập kỷ lục thế giới về xoay nhanh nhất trên giày trượt băng: 342 vòng/phút, vượt kỷ lục Guinness cũ 34 vòng. Nếu một vận động viên đang xoay với tốc độ đó dang tay ra thì tốc độ quay mới bằng bao nhiêu? Khi xoay kỷ lục, coi cô là một thanh 45 kg cao 1,7 m, bán kính 15 cm. Khi dang tay, coi 10% khối lượng cơ thể là một thanh dài 130 cm vuông góc với trục quay. Bỏ qua ma sát.

<details>
<summary>Xem đáp án</summary>

M\\u00F4-men qu\\u00E1n t\\u00EDnh khi xoay k\\u1EF7 l\\u1EE5c $`I_0=0{,}5\,\mathrm{kg\cdot m^2}`$; khi dang tay $`I_\text{f}=1{,}1\,\mathrm{kg\cdot m^2}`$. $`\omega_\text{f}=\frac{I_0}{I_\text{f}}\omega_0\Rightarrow f_\text{f}=155{,}5\,\text{v\u00F2ng/ph\u00FAt}`$.

</details>

68. Một vệ tinh trên quỹ đạo tròn địa tĩnh cách tâm Trái Đất 42 164,0 km. Một tiểu hành tinh nhỏ va vào, đẩy vệ tinh sang quỹ đạo elip có điểm viễn địa 45 000,0 km. Giả sử mô-men động lượng được bảo toàn, tốc độ của vệ tinh ở điểm viễn địa bằng bao nhiêu?

69. M\\u1ED9t v\\u1EADn \\u0111\\u1ED9ng vi\\u00EAn th\\u1EC3 d\\u1EE5c nh\\u00E0o l\\u1ED9n ngang tr\\u00EAn s\\u00E0n r\\u1ED3i b\\u1EADt l\\u00EAn kh\\u00F4ng v\\u00E0 l\\u1ED9n v\\u00F2ng \\u1EDF t\\u01B0 th\\u1EBF co ng\\u01B0\\u1EDDi. Khi nh\\u00E0o l\\u1ED9n ngang, m\\u00F4-men qu\\u00E1n t\\u00EDnh c\\u1EE7a c\\u00F4 l\\u00E0 $`13{,}5\,\mathrm{kg\cdot m^2}`$ v\\u00E0 t\\u1ED1c \\u0111\\u1ED9 quay 0,5 v\\u00F2ng/s. Khi co ng\\u01B0\\u1EDDi, m\\u00F4-men qu\\u00E1n t\\u00EDnh l\\u00E0 $`3{,}4\,\mathrm{kg\cdot m^2}`$, v\\u00E0 c\\u00F4 c\\u00F3 2,0 s tr\\u00EAn kh\\u00F4ng. C\\u00F4 l\\u1ED9n \\u0111\\u01B0\\u1EE3c bao nhi\\u00EAu v\\u00F2ng?

<details>
<summary>Xem đáp án</summary>

T\\u1ED1c \\u0111\\u1ED9 quay tr\\u00EAn kh\\u00F4ng l\\u00E0 $`f_\text{f}=2{,}0\,\text{v\u00F2ng/s}`$, n\\u00EAn c\\u00F4 l\\u1ED9n \\u0111\\u01B0\\u1EE3c b\\u1ED1n v\\u00F2ng.

</details>

70. Máy ly tâm ở Trung tâm Nghiên cứu Ames của NASA có bán kính 8,8 m và có thể tạo lực lên tải tới 20 g, tức gấp 20 lần trọng lực trên Trái Đất. (a) Mô-men động lượng của một tải 20 kg chịu 10 g bằng bao nhiêu? (b) Nếu ở câu (a) tắt động cơ và tải mất đi 10 kg, tốc độ quay mới bằng bao nhiêu khi không có ma sát?

71. Một trò chơi ở hội chợ có bốn nan, mỗi nan dài 15 m, khối lượng 200,0 kg, gắn vào trục giữa. Ở mỗi nan có một khoang 100,0 kg chứa được hai người. Trò chơi quay 0,2 vòng/s, mỗi khoang có hai em nhỏ 50,0 kg. Nếu tất cả các em nhảy ra, tốc độ quay mới bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

Khi \\u0111\\u1EE7 c\\u00E1c em $`I_0=2{,}4\times10^5\,\mathrm{kg\cdot m^2}`$; sau \\u0111\\u00F3 $`I_\text{f}=1{,}5\times10^5\,\mathrm{kg\cdot m^2}`$; $`f_\text{f}=0{,}3\,\text{v\u00F2ng/s}`$.

</details>

72. M\\u1ED9t v\\u1EADn \\u0111\\u1ED9ng vi\\u00EAn tr\\u01B0\\u1EE3t b\\u0103ng chu\\u1EA9n b\\u1ECB nh\\u1EA3y \\u0111ang xoay 0,5 v\\u00F2ng/s v\\u1EDBi tay dang ra, m\\u00F4-men qu\\u00E1n t\\u00EDnh $`1{,}8\,\mathrm{kg\cdot m^2}`$. Anh b\\u1EADt l\\u00EAn v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 9,0 m/s h\\u1EE3p v\\u1EDBi m\\u1EB7t b\\u0103ng g\\u00F3c $`45^\circ`$. N\\u1EBFu m\\u00F4-men qu\\u00E1n t\\u00EDnh tr\\u00EAn kh\\u00F4ng l\\u00E0 $`0{,}5\,\mathrm{kg\cdot m^2}`$, anh xoay \\u0111\\u01B0\\u1EE3c bao nhi\\u00EAu v\\u00F2ng khi \\u1EDF tr\\u00EAn kh\\u00F4ng?

73. M\\u1ED9t tr\\u1EA1m v\\u0169 tr\\u1EE5 l\\u00E0 h\\u00ECnh tr\\u1EE5 r\\u1ED7ng kh\\u1ED5ng l\\u1ED3 \\u0111ang quay, kh\\u1ED1i l\\u01B0\\u1EE3ng $`10^6\,\mathrm{kg}`$ k\\u1EC3 c\\u1EA3 ng\\u01B0\\u1EDDi tr\\u00EAn tr\\u1EA1m, b\\u00E1n k\\u00EDnh 100,00 m. Tr\\u1EA1m quay 3,30 v\\u00F2ng/ph\\u00FAt \\u0111\\u1EC3 t\\u1EA1o tr\\u1ECDng l\\u1EF1c nh\\u00E2n t\\u1EA1o. N\\u1EBFu 100 ng\\u01B0\\u1EDDi, kh\\u1ED1i l\\u01B0\\u1EE3ng trung b\\u00ECnh 65,00 kg, \\u0111i b\\u1ED9 ngo\\u00E0i kh\\u00F4ng gian sang m\\u1ED9t t\\u00E0u v\\u0169 tr\\u1EE5 \\u0111ang ch\\u1EDD, t\\u1ED1c \\u0111\\u1ED9 quay m\\u1EDBi khi t\\u1EA5t c\\u1EA3 \\u0111\\u00E3 r\\u1EDDi tr\\u1EA1m b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

$`I_0=1{,}00\times10^{10}\,\mathrm{kg\cdot m^2}`$, $`I_\text{f}=9{,}94\times10^9\,\mathrm{kg\cdot m^2}`$, $`f_\text{f}=3{,}32\,\text{v\u00F2ng/ph\u00FAt}`$

</details>

74. Sao H\\u1EA3i V\\u01B0\\u01A1ng c\\u00F3 kh\\u1ED1i l\\u01B0\\u1EE3ng $`1{,}0\times10^{26}\,\mathrm{kg}`$, c\\u00E1ch M\\u1EB7t Tr\\u1EDDi $`4{,}5\times10^9\,\mathrm{km}`$ v\\u00E0 c\\u00F3 chu k\\u1EF3 qu\\u1EF9 \\u0111\\u1EA1o 165 n\\u0103m. Kho\\u1EA3ng $`4{,}5\times10^9`$ n\\u0103m tr\\u01B0\\u1EDBc, c\\u00E1c vi h\\u00E0nh tinh \\u1EDF v\\u00F9ng ngo\\u00E0i c\\u1EE7a h\\u1EC7 M\\u1EB7t Tr\\u1EDDi nguy\\u00EAn th\\u1EE7y k\\u1EBFt t\\u1EE5 th\\u00E0nh Sao H\\u1EA3i V\\u01B0\\u01A1ng trong h\\u00E0ng tr\\u0103m tri\\u1EC7u n\\u0103m. N\\u1EBFu \\u0111\\u0129a nguy\\u00EAn th\\u1EE7y c\\u00F3 b\\u00E1n k\\u00EDnh $`10^{11}\,\mathrm{km}`$ v\\u00E0 v\\u1EADt ch\\u1EA5t v\\u1EC1 sau t\\u1EA1o th\\u00E0nh Sao H\\u1EA3i V\\u01B0\\u01A1ng ph\\u00E2n b\\u1ED1 \\u0111\\u1EC1u \\u1EDF m\\u00E9p \\u0111\\u0129a, chu k\\u1EF3 qu\\u1EF9 \\u0111\\u1EA1o c\\u1EE7a m\\u00E9p ngo\\u00E0i \\u0111\\u0129a khi \\u0111\\u00F3 b\\u1EB1ng bao nhi\\u00EAu?

### 11.4 Tuế sai của con quay hồi chuyển

75. Một con quay hồi chuyển có đĩa 0,5 kg, bán kính 10 cm, quay 40 vòng/s. Khối tâm của đĩa cách điểm tựa 15 cm. Vận tốc góc tuế sai bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

$`I=2{,}5\times10^{-3}\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{P}=1{,}17\,\mathrm{rad/s}`$

</details>

76. Một con quay hồi chuyển tuế sai với vận tốc góc 1,0 rad/s. Đĩa quay có khối lượng 0,4 kg, bán kính 30 cm, khối tâm cách điểm tựa 40 cm. Tốc độ quay của đĩa tính theo vòng/s bằng bao nhiêu?

77. Tr\\u1EE5c Tr\\u00E1i \\u0110\\u1EA5t h\\u1EE3p v\\u1EDBi ph\\u01B0\\u01A1ng vu\\u00F4ng g\\u00F3c v\\u1EDBi m\\u1EB7t ph\\u1EB3ng qu\\u1EF9 \\u0111\\u1EA1o m\\u1ED9t g\\u00F3c $`23{,}5^\circ`$. Nh\\u01B0 h\\u00ECnh d\\u01B0\\u1EDBi, tr\\u1EE5c n\\u00E0y tu\\u1EBF sai, quay h\\u1EBFt m\\u1ED9t v\\u00F2ng trong 25 780 n\\u0103m. (a) T\\u00EDnh \\u0111\\u1ED9 bi\\u1EBFn thi\\u00EAn m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng trong n\\u1EEDa kho\\u1EA3ng th\\u1EDDi gian \\u0111\\u00F3. (b) M\\u00F4-men l\\u1EF1c trung b\\u00ECnh g\\u00E2y ra bi\\u1EBFn thi\\u00EAn n\\u00E0y b\\u1EB1ng bao nhi\\u00EAu? (c) N\\u1EBFu m\\u00F4-men l\\u1EF1c n\\u00E0y do m\\u1ED9t c\\u1EB7p l\\u1EF1c \\u0111\\u1EB7t t\\u1EA1i c\\u00E1c \\u0111i\\u1EC3m hi\\u1EC7u qu\\u1EA3 nh\\u1EA5t tr\\u00EAn x\\u00EDch \\u0111\\u1EA1o t\\u1EA1o ra, m\\u1ED7i l\\u1EF1c l\\u1EDBn bao nhi\\u00EAu?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-77>). Tuế sai của trục quay Trái Đất.

<details>
<summary>Xem đáp án</summary>

(a) $`L_\text{Earth}=7{,}06\times10^{33}\,\mathrm{kg\cdot m^2/s}`$, $`\Delta L=5{,}63\times10^{33}\,\mathrm{kg\cdot m^2/s}`$. (b) $`\tau=1{,}4\times10^{22}\,\mathrm{N\cdot m}`$. (c) Hai l\\u1EF1c c\\u00F3 c\\u00F9ng \\u0111\\u1ED9 l\\u1EDBn: m\\u1ED9t l\\u1EF1c h\\u01B0\\u1EDBng v\\u1EC1 ph\\u00EDa b\\u1EAFc, l\\u1EF1c kia h\\u01B0\\u1EDBng v\\u1EC1 ph\\u00EDa nam, \\u1EDF hai ph\\u00EDa \\u0111\\u1ED1i di\\u1EC7n c\\u1EE7a Tr\\u00E1i \\u0110\\u1EA5t. M\\u1ED7i l\\u1EF1c vu\\u00F4ng g\\u00F3c v\\u1EDBi c\\u00E1nh tay \\u0111\\u00F2n t\\u1EDBi t\\u00E2m Tr\\u00E1i \\u0110\\u1EA5t, n\\u00EAn $`\tau=FR_\text{E}\sin90^\circ=FR_\text{E}`$, v\\u00E0 hai m\\u00F4-men l\\u1EF1c c\\u00F9ng h\\u01B0\\u1EDBng: $`\tau=2FR_\text{E}\Rightarrow F=1{,}1\times10^{15}\,\mathrm{N}`$.

</details>

## Bài tập bổ sung

78. M\\u1ED9t vi\\u00EAn bi \\u0111ang l\\u0103n tr\\u00EAn s\\u00E0n v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 7,0 m/s th\\u00EC l\\u0103n l\\u00EAn m\\u1EB7t ph\\u1EB3ng nghi\\u00EAng $`30^\circ`$ so v\\u1EDBi ph\\u01B0\\u01A1ng ngang. (a) Bi \\u0111i \\u0111\\u01B0\\u1EE3c bao xa d\\u1ECDc m\\u1EB7t nghi\\u00EAng tr\\u01B0\\u1EDBc khi d\\u1EEBng? (b) Bi chuy\\u1EC3n \\u0111\\u1ED9ng l\\u00EAn m\\u1EB7t nghi\\u00EAng trong bao l\\u00E2u?

79. Làm lại bài trước, thay viên bi bằng một quả cầu rỗng. Giải thích kết quả mới.

<details>
<summary>Xem đáp án</summary>

(a) $`a_\text{CM}=-\frac{3}{10}g`$; $`v^2=v_0^2+2a_\text{CM}x\Rightarrow v^2=(7{,}0\,\mathrm{m/s})^2-2\left(\frac{3}{10}g\right)x`$; cho $`v^2=0`$ \\u0111\\u01B0\\u1EE3c $`x=8{,}34\,\mathrm{m}`$. (b) $`v=v_0+a_\text{CM}t\Rightarrow t=\frac{v-v_0}{a_\text{CM}}=2{,}38\,\mathrm{s}`$. Qu\\u1EA3 c\\u1EA7u r\\u1ED7ng c\\u00F3 m\\u00F4-men qu\\u00E1n t\\u00EDnh l\\u1EDBn h\\u01A1n n\\u00EAn kh\\u00F3 d\\u1EEBng h\\u01A1n vi\\u00EAn bi (qu\\u1EA3 c\\u1EA7u \\u0111\\u1EB7c): n\\u00F3 \\u0111i xa h\\u01A1n v\\u00E0 l\\u00E2u h\\u01A1n.

</details>

80. M\\u1ED9t v\\u00F2ng tr\\u00F2n b\\u00E1n k\\u00EDnh 1,0 m, kh\\u1ED1i l\\u01B0\\u1EE3ng 6,0 kg l\\u0103n tr\\u00EAn m\\u1EB7t ngang v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 10,0 m/s. (a) C\\u1EA7n m\\u1ED9t c\\u00F4ng b\\u1EB1ng bao nhi\\u00EAu \\u0111\\u1EC3 l\\u00E0m n\\u00F3 d\\u1EEBng? (b) N\\u1EBFu n\\u00F3 b\\u1EAFt \\u0111\\u1EA7u l\\u0103n l\\u00EAn m\\u1ED9t m\\u1EB7t d\\u1ED1c $`30^\circ`$ v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 10,0 m/s, n\\u00F3 \\u0111i \\u0111\\u01B0\\u1EE3c bao xa d\\u1ECDc m\\u1EB7t d\\u1ED1c tr\\u01B0\\u1EDBc khi d\\u1EEBng v\\u00E0 l\\u0103n ng\\u01B0\\u1EE3c xu\\u1ED1ng?

81. Làm lại bài trước với một quả cầu rỗng cùng bán kính, khối lượng và tốc độ ban đầu. Giải thích sự khác nhau giữa các kết quả.

<details>
<summary>Xem đáp án</summary>

(a) $`W=-500{,}0\,\mathrm{J}`$. (b) $`K+U_\text{grav}=\text{h\u1EB1ng s\u1ED1}`$: $`500\,\mathrm{J}+0=0+(6{,}0\,\mathrm{kg})(9{,}8\,\mathrm{m/s^2})h`$, n\\u00EAn $`h=8{,}5\,\mathrm{m}`$ v\\u00E0 $`d=17{,}0\,\mathrm{m}`$. Qu\\u1EA3 c\\u1EA7u r\\u1ED7ng c\\u00F3 m\\u00F4-men qu\\u00E1n t\\u00EDnh nh\\u1ECF h\\u01A1n v\\u00F2ng tr\\u00F2n n\\u00EAn c\\u1EA7n \\u00EDt c\\u00F4ng h\\u01A1n \\u0111\\u1EC3 d\\u1EEBng n\\u00F3, v\\u00E0 n\\u00F3 l\\u0103n l\\u00EAn d\\u1ED1c \\u0111\\u01B0\\u1EE3c qu\\u00E3ng ng\\u1EAFn h\\u01A1n.

</details>

82. M\\u1ED9t h\\u1EA1t 0,5 kg chuy\\u1EC3n \\u0111\\u1ED9ng d\\u1ECDc \\u0111\\u01B0\\u1EDDng th\\u1EB3ng $`x=5{,}0\,\mathrm{m}`$ v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 2,0 m/s theo chi\\u1EC1u d\\u01B0\\u01A1ng tr\\u1EE5c y. M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi g\\u1ED1c t\\u1ECDa \\u0111\\u1ED9 b\\u1EB1ng bao nhi\\u00EAu?

83. M\\u1ED9t h\\u1EA1t 4,0 kg chuy\\u1EC3n \\u0111\\u1ED9ng tr\\u00EAn \\u0111\\u01B0\\u1EDDng tr\\u00F2n b\\u00E1n k\\u00EDnh 2,0 m. M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a h\\u1EA1t bi\\u1EBFn \\u0111\\u1ED5i theo $`l=5{,}0t^2`$. (a) M\\u00F4-men l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn h\\u1EA1t \\u0111\\u1ED1i v\\u1EDBi t\\u00E2m t\\u1EA1i $`t=3{,}4\,\mathrm{s}`$ b\\u1EB1ng bao nhi\\u00EAu? (b) V\\u1EADn t\\u1ED1c g\\u00F3c c\\u1EE7a h\\u1EA1t t\\u1EA1i $`t=3{,}4\,\mathrm{s}`$ b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

(a) $`\tau=34{,}0\,\mathrm{N\cdot m}`$; (b) $`l=mr^2\omega\Rightarrow\omega=3{,}6\,\mathrm{rad/s}`$

</details>

84. M\\u1ED9t proton trong xyclotron \\u0111\\u01B0\\u1EE3c t\\u0103ng t\\u1ED1c l\\u00EAn $`5{,}0\times10^6\,\mathrm{m/s}`$ trong 0,01 s tr\\u00EAn qu\\u1EF9 \\u0111\\u1EA1o tr\\u00F2n. N\\u1EBFu b\\u00E1n k\\u00EDnh xyclotron l\\u00E0 0,5 km th\\u00EC (a) m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a proton \\u0111\\u1ED1i v\\u1EDBi t\\u00E2m khi \\u0111\\u1EA1t t\\u1ED1c \\u0111\\u1ED9 c\\u1EF1c \\u0111\\u1EA1i b\\u1EB1ng bao nhi\\u00EAu? (b) M\\u00F4-men l\\u1EF1c t\\u00E1c d\\u1EE5ng l\\u00EAn proton \\u0111\\u1ED1i v\\u1EDBi t\\u00E2m trong l\\u00FAc t\\u0103ng t\\u1ED1c b\\u1EB1ng bao nhi\\u00EAu?

85. (a) Mô-men động lượng của Mặt Trăng trên quỹ đạo quanh Trái Đất bằng bao nhiêu? (b) So với mô-men động lượng của Mặt Trăng khi tự quay quanh trục thì thế nào? Nhớ rằng Mặt Trăng luôn hướng một mặt về phía Trái Đất.

<details>
<summary>Xem đáp án</summary>

(a) Kho\\u1EA3ng c\\u00E1ch trung b\\u00ECnh Tr\\u00E1i \\u0110\\u1EA5t \\u2013 M\\u1EB7t Tr\\u0103ng $`d_\text{M}=3{,}85\times10^8\,\mathrm{m}`$; chu k\\u1EF3 qu\\u1EF9 \\u0111\\u1EA1o $`27{,}32`$ ng\\u00E0y $`=2{,}36\times10^6\,\mathrm{s}`$; t\\u1ED1c \\u0111\\u1ED9 tr\\u00EAn qu\\u1EF9 \\u0111\\u1EA1o $`\frac{2\pi(3{,}85\times10^8\,\mathrm{m})}{2{,}36\times10^6\,\mathrm{s}}=1{,}0\times10^3\,\mathrm{m/s}`$; kh\\u1ED1i l\\u01B0\\u1EE3ng M\\u1EB7t Tr\\u0103ng $`7{,}35\times10^{22}\,\mathrm{kg}`$; v\\u1EADy $`L=2{,}90\times10^{34}\,\mathrm{kg\cdot m^2/s}`$. (b) B\\u00E1n k\\u00EDnh M\\u1EB7t Tr\\u0103ng $`1{,}74\times10^6\,\mathrm{m}`$; chu k\\u1EF3 t\\u1EF1 quay b\\u1EB1ng chu k\\u1EF3 qu\\u1EF9 \\u0111\\u1EA1o, n\\u00EAn $`\omega=2{,}66\times10^{-6}\,\mathrm{rad/s}`$ v\\u00E0 $`L=2{,}37\times10^{29}\,\mathrm{kg\cdot m^2/s}`$. M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng qu\\u1EF9 \\u0111\\u1EA1o l\\u1EDBn g\\u1EA5p $`1{,}22\times10^5`$ l\\u1EA7n m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng t\\u1EF1 quay.

</details>

86. Một đĩa DVD bán kính 6,0 cm, khối lượng 20,0 g quay 500 vòng/phút. Mô-men động lượng của đĩa bằng bao nhiêu?

87. B\\u00E0n xoay c\\u1EE7a th\\u1EE3 g\\u1ED1m t\\u0103ng t\\u1ED1c t\\u1EEB ngh\\u1EC9 l\\u00EAn 10 v\\u00F2ng/s trong 15 s. \\u0110\\u0129a c\\u00F3 kh\\u1ED1i l\\u01B0\\u1EE3ng 3,0 kg, b\\u00E1n k\\u00EDnh 30,0 cm. M\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng c\\u1EE7a \\u0111\\u0129a t\\u1EA1i $`t=5\,\mathrm{s}`$ v\\u00E0 $`t=10\,\mathrm{s}`$ b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

$`I=0{,}135\,\mathrm{kg\cdot m^2}`$, $`\alpha=4{,}19\,\mathrm{rad/s^2}`$, $`\omega=\omega_0+\alpha t`$. T\\u1EA1i 5 s, $`\omega=21{,}0\,\mathrm{rad/s}`$ v\\u00E0 $`L=2{,}84\,\mathrm{kg\cdot m^2/s}`$; t\\u1EA1i 10 s, $`\omega=41{,}9\,\mathrm{rad/s}`$ v\\u00E0 $`L=5{,}66\,\mathrm{kg\cdot m^2/s}`$.

</details>

88. Bạn khởi động một chiếc ô tô cổ bằng cách đẩy tay quay với lực 300 N trong 0,250 s. Tay quay cách trục 0,300 m, và lực luôn được đặt để tạo mô-men lực lớn nhất. Động cơ nhận được mô-men động lượng bằng bao nhiêu?

89. Một hình trụ đặc khối lượng 2,0 kg, bán kính 20 cm quay ngược chiều kim đồng hồ quanh trục thẳng đứng qua tâm với 600 vòng/phút. Một hình trụ giống hệt quay theo chiều kim đồng hồ quanh cùng trục với 900 vòng/phút. Nếu hai hình trụ dính vào nhau và quay quanh cùng trục thẳng đứng, vận tốc góc của hệ bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

T\\u1ED1c \\u0111\\u1ED9 quay xu\\u1EA5t hi\\u1EC7n \\u1EDF c\\u1EA3 hai v\\u1EBF ph\\u01B0\\u01A1ng tr\\u00ECnh b\\u1EA3o to\\u00E0n n\\u00EAn c\\u00F3 th\\u1EC3 gi\\u1EEF \\u0111\\u01A1n v\\u1ECB v\\u00F2ng/ph\\u00FAt: $`L_\text{i}=-0{,}04\,\mathrm{kg\cdot m^2}\,(300{,}0\,\text{v\u00F2ng/ph\u00FAt})`$, $`L_\text{f}=(0{,}08\,\mathrm{kg\cdot m^2})\,f_\text{f}\Rightarrow f_\text{f}=-150{,}0\,\text{v\u00F2ng/ph\u00FAt}`$, t\\u1EE9c 150 v\\u00F2ng/ph\\u00FAt theo chi\\u1EC1u kim \\u0111\\u1ED3ng h\\u1ED3.

</details>

90. M\\u1ED9t c\\u1EADu b\\u00E9 \\u0111\\u1EE9ng \\u1EDF t\\u00E2m m\\u1ED9t b\\u00E0n xoay quay kh\\u00F4ng ma s\\u00E1t 1,0 v\\u00F2ng/s, hai tay c\\u1EA7m t\\u1EA1 \\u0111\\u01B0a ra xa ng\\u01B0\\u1EDDi h\\u1EBFt m\\u1EE9c. Khi \\u0111\\u00F3 t\\u1ED5ng m\\u00F4-men qu\\u00E1n t\\u00EDnh c\\u1EE7a c\\u1EADu b\\u00E9, b\\u00E0n xoay v\\u00E0 t\\u1EA1 l\\u00E0 $`5{,}0\,\mathrm{kg\cdot m^2}`$. C\\u1EADu k\\u00E9o t\\u1EA1 s\\u00E1t v\\u00E0o ng\\u01B0\\u1EDDi, l\\u00E0m t\\u1ED5ng m\\u00F4-men qu\\u00E1n t\\u00EDnh gi\\u1EA3m c\\u00F2n $`1{,}5\,\mathrm{kg\cdot m^2}`$. (a) V\\u1EADn t\\u1ED1c g\\u00F3c cu\\u1ED1i c\\u1EE7a b\\u00E0n xoay b\\u1EB1ng bao nhi\\u00EAu? (b) \\u0110\\u1ED9ng n\\u0103ng quay t\\u0103ng th\\u00EAm bao nhi\\u00EAu?

91. T\\u00E1m em nh\\u1ECF, m\\u1ED7i em 40 kg, leo l\\u00EAn m\\u1ED9t \\u0111u quay nh\\u1ECF b\\u00E1n k\\u00EDnh 4,0 m, m\\u00F4-men qu\\u00E1n t\\u00EDnh $`1000{,}0\,\mathrm{kg\cdot m^2}`$, \\u0111\\u1EE9ng c\\u00E1ch \\u0111\\u1EC1u nhau \\u1EDF m\\u00E9p ngo\\u00E0i v\\u00E0 n\\u1EAFm tay nhau. \\u0110u quay \\u0111\\u01B0\\u1EE3c cho quay 6,0 v\\u00F2ng/ph\\u00FAt, r\\u1ED3i c\\u00E1c em \\u0111i v\\u00E0o trong v\\u00E0 d\\u1EEBng \\u1EDF v\\u1ECB tr\\u00ED c\\u00E1ch tr\\u1EE5c 0,75 m. B\\u1ECF qua m\\u00F4-men l\\u1EF1c ma s\\u00E1t, v\\u1EADn t\\u1ED1c g\\u00F3c m\\u1EDBi b\\u1EB1ng bao nhi\\u00EAu?

<details>
<summary>Xem đáp án</summary>

$`I_0\omega_0=I_\text{f}\omega_\text{f}`$ v\\u1EDBi $`I_0=6120{,}0\,\mathrm{kg\cdot m^2}`$ v\\u00E0 $`I_\text{f}=1180{,}0\,\mathrm{kg\cdot m^2}`$, n\\u00EAn $`\omega_\text{f}=31{,}1\,\text{v\u00F2ng/ph\u00FAt}`$.

</details>

92. Một thước mét mảnh khối lượng 150 g quay 240 vòng/phút quanh một trục vuông góc với thước. Mô-men động lượng của thước bằng bao nhiêu nếu trục quay (a) đi qua trung điểm thước? (b) đi qua một đầu thước?

93. Một vệ tinh hình cầu khối lượng 20 000 kg, bán kính 5,0 m quay 8,0 vòng/s quanh trục qua khối tâm. Sau đó hai ăng-ten bung ra trong mặt phẳng quay, xuất phát từ khối tâm; mỗi ăng-ten là một thanh khối lượng 200,0 kg, dài 7,0 m. Tốc độ quay mới bằng bao nhiêu?

<details>
<summary>Xem đáp án</summary>

$`L_\text{i}=1{,}00\times10^7\,\mathrm{kg\cdot m^2/s}`$, $`I_\text{f}=2{,}025\times10^5\,\mathrm{kg\cdot m^2}`$, $`\omega_\text{f}=7{,}86\,\text{v\u00F2ng/s}`$

</details>

94. M\\u1ED9t con quay c\\u00F3 m\\u00F4-men qu\\u00E1n t\\u00EDnh $`3{,}2\times10^{-4}\,\mathrm{kg\cdot m^2}`$, kh\\u1ED1i t\\u00E2m c\\u00E1ch \\u0111i\\u1EC3m t\\u1EF1a 4,0 cm. N\\u1EBFu n\\u00F3 quay 20,0 v\\u00F2ng/s v\\u00E0 \\u0111ang tu\\u1EBF sai, trong 10,0 s n\\u00F3 tu\\u1EBF sai \\u0111\\u01B0\\u1EE3c bao nhi\\u00EAu v\\u00F2ng?

## Bài tập nâng cao

95. Chi\\u1EBFc xe t\\u1EA3i trong h\\u00ECnh d\\u01B0\\u1EDBi ban \\u0111\\u1EA7u \\u0111\\u1EE9ng y\\u00EAn, tr\\u00EAn th\\u00F9ng xe c\\u00F3 m\\u1ED9t cu\\u1ED9n gi\\u1EA5y h\\u00ECnh tr\\u1EE5 \\u0111\\u1EB7c. N\\u1EBFu xe ch\\u1EA1y t\\u1EDBi v\\u1EDBi gia t\\u1ED1c kh\\u00F4ng \\u0111\\u1ED5i a, xe \\u0111i \\u0111\\u01B0\\u1EE3c qu\\u00E3ng \\u0111\\u01B0\\u1EDDng s b\\u1EB1ng bao nhi\\u00EAu th\\u00EC cu\\u1ED9n gi\\u1EA5y l\\u0103n r\\u01A1i kh\\u1ECFi \\u0111u\\u00F4i xe? (G\\u1EE3i \\u00FD: n\\u1EBFu cu\\u1ED9n gi\\u1EA5y c\\u00F3 gia t\\u1ED1c $`a'`$ h\\u01B0\\u1EDBng t\\u1EDBi tr\\u01B0\\u1EDBc th\\u00EC so v\\u1EDBi xe n\\u00F3 c\\u00F3 gia t\\u1ED1c $`a-a'`$ h\\u01B0\\u1EDBng ra sau. Ngo\\u00E0i ra, $`R\alpha=a-a'`$.)

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-95>). Hình trụ trên sàn xe tải đang tăng tốc.

<details>
<summary>Xem đáp án</summary>

G\\u1ECDi $`a'`$ l\\u00E0 gia t\\u1ED1c c\\u1EE7a cu\\u1ED9n gi\\u1EA5y so v\\u1EDBi m\\u1EB7t \\u0111\\u1EA5t, h\\u01B0\\u1EDBng t\\u1EDBi tr\\u01B0\\u1EDBc; so v\\u1EDBi xe, cu\\u1ED9n gi\\u1EA5y c\\u00F3 gia t\\u1ED1c $`a-a'`$ h\\u01B0\\u1EDBng ra sau, v\\u00E0 $`R\alpha=a-a'`$. V\\u1EDBi $`I=\frac{1}{2}mR^2`$: $`\sum F_x=f_\text{s}=ma'`$ v\\u00E0 $`\sum\tau=f_\text{s}R=I\alpha=I\frac{a-a'}{R}`$, n\\u00EAn $`f_\text{s}=\frac{I}{R^2}(a-a')=\frac{1}{2}m(a-a')`$. Gi\\u1EA3i ra $`a'=\frac{a}{3}`$. So v\\u1EDBi xe, cu\\u1ED9n gi\\u1EA5y \\u0111i h\\u1EBFt kho\\u1EA3ng c\\u00E1ch d t\\u1EDBi \\u0111u\\u00F4i xe: $`d=\frac{1}{2}(a-a')t^2=\frac{1}{3}at^2\Rightarrow t=\sqrt{\frac{3d}{a}}`$. Khi \\u0111\\u00F3 xe \\u0111i \\u0111\\u01B0\\u1EE3c $`s=\frac{1}{2}at^2=1{,}5d`$.

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-solution-11-95>). Giản đồ lực của hình trụ trong hệ quy chiếu gắn với xe.

</details>

96. Một quả bóng bowling bán kính 8,5 cm được ném lên đường lăn với tốc độ 9,0 m/s. Bóng được ném sang trái người quan sát, nên khi chạm sàn nó bắt đầu quay ngược chiều kim đồng hồ. Hệ số ma sát trượt trên đường lăn là 0,3. (a) Sau bao lâu bóng hết trượt? (b) Bóng đi được quãng đường d bằng bao nhiêu trước khi lăn không trượt?

97. M\\u1ED9t qu\\u1EA3 c\\u1EA7u nh\\u1ECF 0,50 kg treo v\\u00E0o m\\u1ED9t thanh th\\u1EB3ng \\u0111\\u1EE9ng \\u0111ang quay b\\u1EB1ng m\\u1ED9t s\\u1EE3i d\\u00E2y kh\\u00F4ng kh\\u1ED1i l\\u01B0\\u1EE3ng, nh\\u01B0 h\\u00ECnh d\\u01B0\\u1EDBi. Khi thanh quay 6,0 rad/s, d\\u00E2y h\\u1EE3p v\\u1EDBi ph\\u01B0\\u01A1ng th\\u1EB3ng \\u0111\\u1EE9ng g\\u00F3c $`30^\circ`$. (a) N\\u1EBFu v\\u1EADn t\\u1ED1c g\\u00F3c t\\u0103ng l\\u00EAn 10,0 rad/s, g\\u00F3c m\\u1EDBi c\\u1EE7a d\\u00E2y b\\u1EB1ng bao nhi\\u00EAu? (b) T\\u00EDnh m\\u00F4-men \\u0111\\u1ED9ng l\\u01B0\\u1EE3ng ban \\u0111\\u1EA7u v\\u00E0 l\\u00FAc sau c\\u1EE7a qu\\u1EA3 c\\u1EA7u. (c) Thanh c\\u00F3 th\\u1EC3 quay \\u0111\\u1EE7 nhanh \\u0111\\u1EC3 d\\u00E2y n\\u1EB1m ngang kh\\u00F4ng?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum-review#figure-problem-11-97>). Quả cầu quay nhờ sợi dây buộc vào thanh đang quay.

<details>
<summary>Xem đáp án</summary>

(a) Th\\u00E0nh ph\\u1EA7n n\\u1EB1m ngang c\\u1EE7a l\\u1EF1c c\\u0103ng \\u0111\\u00F3ng vai tr\\u00F2 l\\u1EF1c h\\u01B0\\u1EDBng t\\u00E2m, $`T\sin\theta=mr_\perp\omega^2`$, c\\u00F2n th\\u00E0nh ph\\u1EA7n th\\u1EB3ng \\u0111\\u1EE9ng c\\u00E2n b\\u1EB1ng tr\\u1ECDng l\\u1EF1c, $`T\cos\theta=mg`$. T\\u1EEB \\u0111\\u00F3 $`T=5{,}7\,\mathrm{N}`$, $`r_\perp=0{,}16\,\mathrm{m}`$ v\\u00E0 chi\\u1EC1u d\\u00E0i d\\u00E2y 0,32 m. \\u1EDE 10,0 rad/s, chia hai ph\\u01B0\\u01A1ng tr\\u00ECnh \\u0111\\u1EC3 kh\\u1EED T: $`\frac{\sin\theta}{\cos\theta}=\frac{(0{,}32\,\mathrm{m}\,\sin\theta)\,\omega^2}{g}\Rightarrow\frac{1}{\cos\theta}=\frac{(0{,}32\,\mathrm{m})\,\omega^2}{g}`$, n\\u00EAn $`\cos\theta=0{,}31`$ v\\u00E0 $`\theta=72{,}2^\circ`$. (b) $`l_\text{\u0111\u1EA7u}=0{,}08\,\mathrm{kg\cdot m^2/s}`$, $`l_\text{sau}=0{,}46\,\mathrm{kg\cdot m^2/s}`$. (c) Kh\\u00F4ng. $`\cos\theta`$ t\\u1EC9 l\\u1EC7 ngh\\u1ECBch v\\u1EDBi $`\omega^2`$, n\\u00EAn $`\theta\to90^\circ`$ ch\\u1EC9 khi $`\omega\to\infty`$: thanh ph\\u1EA3i quay nhanh v\\u00F4 h\\u1EA1n.

</details>

98. M\\u1ED9t con b\\u1ECD bay ngang v\\u1EDBi t\\u1ED1c \\u0111\\u1ED9 1,0 m/s va v\\u00E0o v\\u00E0 d\\u00EDnh \\u1EDF \\u0111\\u1EA7u d\\u01B0\\u1EDBi m\\u1ED9t thanh \\u0111\\u1ED3ng ch\\u1EA5t \\u0111ang treo th\\u1EB3ng \\u0111\\u1EE9ng. Sau va ch\\u1EA1m, thanh l\\u1EC7ch ra t\\u1ED1i \\u0111a $`5{,}0^\circ`$ so v\\u1EDBi ph\\u01B0\\u01A1ng th\\u1EB3ng \\u0111\\u1EE9ng r\\u1ED3i quay tr\\u1EDF l\\u1EA1i. N\\u1EBFu kh\\u1ED1i l\\u01B0\\u1EE3ng thanh g\\u1EA5p 10 l\\u1EA7n kh\\u1ED1i l\\u01B0\\u1EE3ng con b\\u1ECD th\\u00EC thanh d\\u00E0i bao nhi\\u00EAu?

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, Chapter 11 Review](<https://openstax.org/books/university-physics-volume-1/pages/11-key-terms>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/angular-momentum-review>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
