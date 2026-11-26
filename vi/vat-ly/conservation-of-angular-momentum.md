# Bảo toàn mô-men động lượng

Giải thích vì sao vận động viên trượt băng quay nhanh hơn khi thu tay, và giải bài toán có mô-men quán tính thay đổi.

## Mục tiêu bài học

- Áp dụng định luật bảo toàn mô-men động lượng để tìm vận tốc góc của một hệ quay có mô-men quán tính thay đổi.
- Giải thích động năng quay thay đổi thế nào khi cả mô-men quán tính lẫn vận tốc góc của hệ cùng thay đổi.

## Định luật bảo toàn mô-men động lượng

Đến đây ta đã xét mô-men động lượng của chất điểm và vật rắn, cùng các mô-men lực làm nó thay đổi, qua Phương trình 11.8 liên hệ tổng mô-men ngoại lực với tốc độ biến thiên của mô-men động lượng. Các hệ tuân theo phương trình này gồm một bánh xe đạp quay tự do chậm dần vì ma sát tạo mô-men lực lên nó, và chính Trái Đất, có chuyển động tự quay chậm dần qua hàng triệu năm do lực ma sát tác dụng lên phần phình thủy triều.

Bây giờ giả sử tổng mô-men ngoại lực tác dụng lên hệ bằng không, $`\sum\vec{\tau}=0`$. Khi đó Phương trình 11.8 trở thành định luật bảo toàn mô-men động lượng.

### Định luật bảo toàn mô-men động lượng

Mô-men động lượng của một hệ chất điểm đối với một điểm cố định trong hệ quy chiếu quán tính được bảo toàn nếu tổng mô-men ngoại lực đối với điểm đó bằng không:

```math
\frac{\mathrm{d}\vec{L}}{\mathrm{d}t}=0\tag{11.10}
```

hay tương đương,

```math
\vec{L}=\vec{l}_1+\vec{l}_2+\cdots+\vec{l}_N=\text{constant}\tag{11.11}
```

Đại lượng được bảo toàn là mô-men động lượng toàn phần $`\vec{L}`$. Mô-men động lượng của từng chất điểm có thể thay đổi, miễn là tổng của chúng không đổi. Định luật này là bản tương tự trong chuyển động quay của định luật bảo toàn động lượng khi tổng ngoại lực tác dụng lên hệ bằng không.

## Vận động viên trượt băng xoay tròn

Hình 11.14 cho thấy một vận động viên trượt băng đang xoay tròn. Tổng mô-men lực lên cô gần như bằng không: ma sát giữa giày trượt và mặt băng rất nhỏ, và lực ma sát đó lại đặt rất gần trục quay. Vì cả $`|\vec{F}|`$ lẫn $`|\vec{r}|`$ đều nhỏ nên $`|\vec{\tau}|`$ không đáng kể, nhờ vậy cô có thể quay khá lâu. Cô còn có thể quay nhanh hơn bằng cách thu tay và chân vào. Vì sao? Mô-men động lượng của cô không đổi, nên

```math
L'=L
```

hay

```math
I'\omega'=I\omega,
```

trong đó các đại lượng có dấu phẩy chỉ trạng thái sau khi cô đã thu tay vào và làm giảm mô-men quán tính. Vì $`I'`$ nhỏ hơn nên $`\omega'`$ phải lớn hơn để mô-men động lượng giữ nguyên.

> [Hình 11.14](<https://classtodo.com/vi/science/conservation-of-angular-momentum#figure-11-14>). (a) Tổng mô-men lực không đáng kể nên mô-men động lượng của vận động viên được bảo toàn. (b) Thu tay vào làm giảm mô-men quán tính và khiến cô quay nhanh hơn nhiều; công cô thực hiện làm tăng động năng quay.

Thật đáng chú ý khi theo dõi động năng quay của cô lúc thu tay vào. Ban đầu động năng quay là

```math
K_{\text{Rot}}=\frac{1}{2}I\omega^2,
```

còn sau đó là

```math
K'_{\text{Rot}}=\frac{1}{2}I'(\omega')^2.
```

Vì $`I'\omega'=I\omega`$, ta thay $`\omega'`$ bằng $`\frac{I}{I'}\omega`$:

```math
K'_{\text{Rot}}=\frac{1}{2}I'(\omega')^2=\frac{1}{2}I'\left(\frac{I}{I'}\omega\right)^2=\frac{1}{2}I\omega^2\left(\frac{I}{I'}\right)=K_{\text{Rot}}\left(\frac{I}{I'}\right).
```

Mô-men quán tính của cô đã giảm, $`I'<I`$, nên động năng quay lúc sau lớn hơn. Phần năng lượng tăng thêm đến từ công cô thực hiện để kéo tay vào trong; tay cô không chuyển động theo một đường tròn hoàn hảo mà đi theo đường xoắn ốc vào trong. Công này làm tăng động năng quay trong khi mô-men động lượng vẫn giữ nguyên. Vì không có ma sát nên không có năng lượng nào thoát ra khỏi hệ: nếu cô dang tay trở lại vị trí cũ, cô sẽ quay lại với vận tốc góc ban đầu và động năng cũng trở về giá trị ban đầu.

## Mô-men động lượng và Hệ Mặt Trời

Hệ Mặt Trời là một ví dụ khác cho thấy định luật bảo toàn mô-men động lượng vận hành trong vũ trụ. Hệ hình thành từ một đám mây khí và bụi khổng lồ vốn đã quay sẵn. Lực hấp dẫn làm đám mây co lại, và khi co lại thì tốc độ quay của nó tăng lên do mô-men động lượng được bảo toàn (Hình 11.15).

> [Hình 11.15](<https://classtodo.com/vi/science/conservation-of-angular-momentum#figure-11-15>). Hệ Mặt Trời ngưng tụ từ một đám mây khí và bụi đang quay. Các hành tinh quay quanh Mặt Trời và tự quay theo chiều quay ban đầu của đám mây, giữ nguyên mô-men động lượng của nó. Nguồn: chỉnh sửa từ tư liệu của NASA.

## Vận dụng định luật bảo toàn mô-men động lượng

Ví dụ tiếp theo có ứng dụng trong kỹ thuật.

### Ví dụ 11.7 · Hai bánh đà ghép nối

Một bánh đà quay không ma sát với $`\omega_0=600\,\text{vòng/phút}`$ trên một trục thẳng đứng không ma sát, có quán tính quay không đáng kể. Một bánh đà thứ hai đang đứng yên, có mô-men quán tính gấp ba lần bánh đà thứ nhất, được thả rơi lên nó (Hình 11.16). Ma sát giữa hai mặt tiếp xúc làm hai bánh đà nhanh chóng đạt cùng tốc độ quay, sau đó chúng quay cùng nhau. (a) Dùng định luật bảo toàn mô-men động lượng để tìm vận tốc góc $`\omega`$ của hệ ghép. (b) Bao nhiêu phần động năng ban đầu bị mất trong quá trình ghép?

> [Hình 11.16](<https://classtodo.com/vi/science/conservation-of-angular-momentum#figure-11-16>). Hai bánh đà ghép lại và quay như một vật.

1. Hướng giải: phần (a) cho ngay vận tốc góc của hệ ghép; phần (b) dùng kết quả đó để so sánh động năng đầu và cuối.
2. (a) Không có mô-men ngoại lực tác dụng lên hệ. Ma sát giữa hai bánh chỉ tạo mô-men nội lực, không thể làm thay đổi mô-men động lượng của hệ. Do đó $`I_0\omega_0=(I_0+3I_0)\omega`$, suy ra $`\omega=\frac{1}{4}\omega_0=150\,\text{vòng/phút}=15{,}7\,\mathrm{rad/s}`$.
3. (b) Trước khi tiếp xúc chỉ bánh đà thứ nhất quay, nên động năng ban đầu là $`\frac{1}{2}I_0\omega_0^2`$. Động năng lúc sau là $`\frac{1}{2}(4I_0)\omega^2=\frac{1}{2}(4I_0)\left(\frac{\omega_0}{4}\right)^2=\frac{1}{8}I_0\omega_0^2`$.
4. Tỉ số giữa động năng lúc sau và lúc đầu là $`\frac{\frac{1}{8}I_0\omega_0^2}{\frac{1}{2}I_0\omega_0^2}=\frac{1}{4}`$, nên 3/4 động năng ban đầu bị mất khi ghép hai bánh đà.
5. Ý nghĩa: quán tính quay của hệ tăng nên vận tốc góc giảm, đúng như định luật bảo toàn mô-men động lượng dự đoán. Ở đây động năng giảm vì năng lượng bị mất khi ghép hai bánh đà. Hãy so sánh với vận động viên trượt băng ở Hình 11.14, người thực hiện công để thu tay vào và nhờ đó làm tăng động năng quay.

### Tự kiểm tra 11.4

Một đu quay ở sân chơi đang quay với tốc độ 4,0 vòng/phút. Ba em nhỏ nhảy lên, làm mô-men quán tính của hệ đu quay và các em tăng thêm 25%. Tốc độ quay mới là bao nhiêu?

<details>
<summary>Xem lời giải</summary>

Theo định luật bảo toàn mô-men động lượng, $`I(4{,}0\,\text{vòng/phút})=1{,}25I\omega_{\text{f}}`$, nên $`\omega_{\text{f}}=\frac{1{,}0}{1{,}25}(4{,}0\,\text{vòng/phút})=3{,}2\,\text{vòng/phút}`$.

</details>

### Ví dụ 11.8 · Tiếp đất từ xà đơn

Một vận động viên thể dục dụng cụ nặng 80,0 kg rời xà đơn. Anh bắt đầu động tác ở tư thế duỗi thẳng, rồi co người (bó gối) để thực hiện một số vòng lộn trước khi tiếp đất. Khi duỗi thẳng, mô-men quán tính của anh có thể coi như của một thanh dài 1,8 m; khi co người, như một thanh dài bằng một nửa. Tốc độ quay ở tư thế duỗi thẳng là 1,0 vòng/s, và anh bắt đầu co người khi khối tâm ở độ cao 3,0 m và đang chuyển động theo phương ngang. Anh có thể lộn được bao nhiêu vòng nếu duỗi người ra ở độ cao 1,8 m? Xem Hình 11.17.

> [Hình 11.17](<https://classtodo.com/vi/science/conservation-of-angular-momentum#figure-11-17>). Sau khi rời xà, vận động viên co người lộn vài vòng rồi tiếp đất ở tư thế đứng thẳng.

1. Hướng giải: định luật bảo toàn mô-men động lượng cho tốc độ quay khi co người, còn động học rơi tự do cho thời gian rơi từ 3,0 m xuống 1,8 m. Vì lúc đầu anh chuyển động theo phương ngang nên phương trình rơi tự do trở nên đơn giản. Do dùng tỉ số, ta có thể giữ đơn vị vòng/s mà không cần đổi sang rad/s.
2. Khi duỗi thẳng: $`I_0=\frac{1}{12}mL^2=\frac{1}{12}(80{,}0\,\mathrm{kg})(1{,}8\,\mathrm{m})^2=21{,}6\,\mathrm{kg\cdot m^2}`$.
3. Khi co người: $`I_{\text{f}}=\frac{1}{12}mL_{\text{f}}^2=\frac{1}{12}(80{,}0\,\mathrm{kg})(0{,}9\,\mathrm{m})^2=5{,}4\,\mathrm{kg\cdot m^2}`$.
4. Bảo toàn mô-men động lượng: $`I_{\text{f}}\omega_{\text{f}}=I_0\omega_0\Rightarrow\omega_{\text{f}}=\frac{I_0\omega_0}{I_{\text{f}}}=\frac{(21{,}6\,\mathrm{kg\cdot m^2})(1{,}0\,\text{vòng/s})}{5{,}4\,\mathrm{kg\cdot m^2}}=4{,}0\,\text{vòng/s}`$.
5. Thời gian co người: $`t=\sqrt{\frac{2h}{g}}=\sqrt{\frac{2(3{,}0-1{,}8)\,\mathrm{m}}{9{,}8\,\mathrm{m/s^2}}}\approx0{,}5\,\mathrm{s}`$. Trong 0,5 s với tốc độ 4,0 vòng/s, anh lộn được hai vòng.
6. Ý nghĩa: số vòng lộn phụ thuộc vào thời gian anh ở trên không. Ở đây anh rời xà theo phương ngang. Nếu rời xà theo một góc hướng lên hoặc hướng xuống so với phương ngang, thời gian trên không sẽ dài hơn hoặc ngắn hơn; vận động viên phải tính đến điều này khi thực hiện động tác tiếp đất.

### Ví dụ 11.9 · Bảo toàn mô-men động lượng trong va chạm

Một viên đạn khối lượng $`m=2{,}0\,\mathrm{g}`$ bay theo phương ngang với tốc độ $`500{,}0\,\mathrm{m/s}`$. Viên đạn găm vào mép một đĩa đặc có khối lượng $`M=3{,}2\,\mathrm{kg}`$ và bán kính $`R=0{,}5\,\mathrm{m}`$. Đĩa có thể quay tự do quanh trục của nó và ban đầu đứng yên (Hình 11.18). Vận tốc góc của đĩa ngay sau khi viên đạn găm vào là bao nhiêu?

> [Hình 11.18](<https://classtodo.com/vi/science/conservation-of-angular-momentum#figure-11-18>). Viên đạn bắn theo phương ngang găm vào mép một đĩa có thể quay tự do quanh trục thẳng đứng.

1. Hướng giải: với hệ gồm viên đạn và đĩa, không có mô-men ngoại lực nào theo trục thẳng đứng qua tâm đĩa, nên mô-men động lượng đối với trục đó được bảo toàn. Ngay trước va chạm, mô-men động lượng của viên đạn đối với trục là $`mvR`$, còn của đĩa bằng không, nên tổng của hệ là $`mvR`$. Giá trị này phải bằng mô-men động lượng của đĩa có viên đạn găm vào ngay sau va chạm.
2. Mô-men động lượng ban đầu: $`L_{\text{i}}=mvR`$.
3. Mô-men quán tính khi viên đạn đã găm vào đĩa: $`I=mR^2+\frac{1}{2}MR^2=\left(m+\frac{M}{2}\right)R^2`$. Mô-men động lượng lúc sau là $`L_{\text{f}}=I\omega_{\text{f}}`$.
4. Cho $`L_{\text{i}}=L_{\text{f}}`$: $`mvR=\left(m+\frac{M}{2}\right)R^2\omega_{\text{f}}`$.
5. Giải ra: $`\omega_{\text{f}}=\frac{mvR}{(m+M/2)R^2}=\frac{(2{,}0\times10^{-3}\,\mathrm{kg})(500{,}0\,\mathrm{m/s})}{(2{,}0\times10^{-3}\,\mathrm{kg}+1{,}6\,\mathrm{kg})(0{,}50\,\mathrm{m})}=1{,}2\,\mathrm{rad/s}`$.
6. Ý nghĩa: hệ gồm cả một chất điểm lẫn một vật rắn, nên cần lập biểu thức mô-men động lượng trước và sau va chạm một cách cẩn thận. Ngay trước va chạm, mô-men động lượng của viên đạn được tính đối với trục quay của đĩa.

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §11.3 Conservation of Angular Momentum](<https://openstax.org/books/university-physics-volume-1/pages/11-3-conservation-of-angular-momentum>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/conservation-of-angular-momentum>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
