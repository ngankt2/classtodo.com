# Mô-men động lượng

Định nghĩa mô-men động lượng của chất điểm, hệ chất điểm và vật rắn, rồi liên hệ tốc độ biến thiên của nó với mô-men lực.

## Mục tiêu bài học

- Mô tả tính chất vectơ của mô-men động lượng.
- Tìm mô-men động lượng toàn phần và mô-men lực đối với một gốc đã chọn của hệ chất điểm.
- Tính mô-men động lượng của vật rắn quay quanh một trục cố định.
- Tính mô-men lực tác dụng lên vật rắn quay quanh một trục cố định.
- Dùng định luật bảo toàn mô-men động lượng để phân tích vật thay đổi tốc độ quay.

## Vì sao vật cứ tiếp tục quay?

Vì sao Trái Đất cứ quay mãi, và điều gì đã khiến nó bắt đầu quay? Vì sao lực hấp dẫn của Trái Đất không kéo Mặt Trăng lao vào nó? Làm sao vận động viên trượt băng quay nhanh hơn chỉ nhờ thu tay lại, mà không cần ai tác dụng mô-men lực lên cô ấy?

Câu trả lời dựa trên mô-men động lượng, đại lượng quay tương ứng với động lượng. Trước hết ta định nghĩa nó cho một chất điểm, sau đó mở rộng cho hệ chất điểm và cuối cùng cho vật rắn có đối xứng trụ.

## Mô-men động lượng của một chất điểm

Hình 11.9 vẽ một chất điểm ở vị trí $`\vec{r}`$ so với gốc tọa độ, có động lượng $`\vec{p}=m\vec{v}`$. Kể cả khi chất điểm không quay quanh gốc, ta vẫn định nghĩa được mô-men động lượng của nó từ vectơ vị trí và động lượng.

Mô-men động lượng của chất điểm: mô-men động lượng $`\vec{l}`$ là tích có hướng của $`\vec{r}`$ và $`\vec{p}`$. Nó vuông góc với mặt phẳng chứa $`\vec{r}`$ và $`\vec{p}`$.

```math
\vec{l}=\vec{r}\times\vec{p}\tag{11.5}
```

> [Hình 11.9](<https://classtodo.com/vi/science/angular-momentum#figure-11-9>). Chất điểm ở r trong mặt phẳng xy, có động lượng p, có mô-men động lượng l = r × p theo trục z, hướng theo quy tắc bàn tay phải. Cánh tay đòn r⊥ vuông góc với p.

Việc cho $`\vec{l}`$ vuông góc với mặt phẳng chứa $`\vec{r}`$ và $`\vec{p}`$ giống cách chọn hướng của mô-men lực, vốn vuông góc với mặt phẳng chứa $`\vec{r}`$ và $`\vec{F}`$ (bài Chuyển động quay quanh trục cố định). Định nghĩa tích có hướng cho độ lớn, trong đó $`\theta`$ là góc giữa $`\vec{r}`$ và $`\vec{p}`$. Đơn vị của mô-men động lượng là $`\mathrm{kg\cdot m^2/s}`$.

```math
l=rp\sin\theta
```

Giống với mô-men lực, ta định nghĩa cánh tay đòn $`r_\perp=r\sin\theta`$: khoảng cách vuông góc từ gốc tọa độ đến đường thẳng chứa $`\vec{p}`$. Khi đó độ lớn trở thành:

```math
l=r_\perp p=r_\perp mv
```

Nếu $`\vec{p}`$ nằm trên đường thẳng đi qua gốc tọa độ thì $`\theta=0`$, cánh tay đòn bằng 0 và mô-men động lượng cũng bằng 0. Vì vậy, độ lớn của mô-men động lượng phụ thuộc vào gốc tọa độ ta chọn.

Lấy đạo hàm mô-men động lượng theo thời gian sẽ dẫn tới mô-men lực tác dụng lên chất điểm. Số hạng $`\vec{v}\times m\vec{v}`$ bằng 0 vì tích có hướng của một vectơ với chính nó bằng 0:

```math
\frac{d\vec{l}}{dt}=\frac{d\vec{r}}{dt}\times\vec{p}+\vec{r}\times\frac{d\vec{p}}{dt}=\vec{v}\times m\vec{v}+\vec{r}\times\frac{d\vec{p}}{dt}=\vec{r}\times\frac{d\vec{p}}{dt}
```

Định luật II Newton cho $`d\vec{p}/dt=\sum\vec{F}`$, tức hợp lực tác dụng lên chất điểm. Kết hợp với định nghĩa mô-men lực tổng hợp, tốc độ biến thiên mô-men động lượng của chất điểm bằng mô-men lực tổng hợp tác dụng lên nó:

```math
\frac{d\vec{l}}{dt}=\sum\vec{\tau}\tag{11.6}
```

Hãy so sánh với dạng tịnh tiến của định luật II Newton, $`d\vec{p}/dt=\sum\vec{F}`$. Các bước dưới đây là hướng dẫn để tính mô-men động lượng của một chất điểm.

1. Chiến lược giải bài · Mô-men động lượng của chất điểm. Chọn hệ tọa độ (gốc) để tính mô-men động lượng.
2. Viết vectơ vị trí của chất điểm theo các vectơ đơn vị.
3. Viết vectơ động lượng của chất điểm theo các vectơ đơn vị.
4. Tính tích có hướng $`\vec{l}=\vec{r}\times\vec{p}`$ và dùng quy tắc bàn tay phải để xác định hướng của mô-men động lượng.
5. Kiểm tra xem $`\vec{l}`$ có phụ thuộc thời gian không. Nếu có, tồn tại mô-men lực đối với gốc; tính nó bằng $`d\vec{l}/dt=\sum\vec{\tau}`$. Nếu không, mô-men lực tổng hợp bằng 0.

### Ví dụ 11.4 · Mô-men động lượng và mô-men lực của thiên thạch

Một thiên thạch đi vào khí quyển Trái Đất (Hình 11.10) và được một người dưới mặt đất nhìn thấy trước khi cháy hết. Vị trí của nó so với người quan sát là $`\vec{r}=25\,\mathrm{km}\,\hat{i}+25\,\mathrm{km}\,\hat{j}`$. Ở thời điểm đó động lượng của nó là $`\vec{p}=15{,}0\,\mathrm{kg}\,(-2{,}0\,\mathrm{km/s}\,\hat{j})`$, và nó tăng tốc đều $`2{,}0\,\mathrm{m/s^2}`$ theo hướng $`-\hat{j}`$ dọc quỹ đạo, coi như thẳng. (a) Mô-men động lượng của thiên thạch đối với gốc (đặt tại người quan sát) là bao nhiêu? (b) Mô-men lực tác dụng lên thiên thạch đối với gốc là bao nhiêu?

> [Hình 11.10](<https://classtodo.com/vi/science/angular-momentum#figure-11-10>). Người quan sát dưới đất thấy thiên thạch ở vị trí r, chuyển động với động lượng p.

1. Chiến lược: phân tích gia tốc thành các thành phần, dùng phương trình động học viết vận tốc theo thời gian, thay vào động lượng rồi tính tích có hướng. Vì $`\vec{r}`$ và $`\vec{p}`$ nằm trong mặt phẳng xy nên $`\vec{l}`$ hướng theo trục z. Mô-men lực là đạo hàm của $`\vec{l}`$ theo thời gian.
2. Thiên thạch rơi theo phương hợp $`90{,}0^\circ`$ với phương ngang, nên $`a_x=0`$ và $`a_y=-2{,}0\,\mathrm{m/s^2}`$. Suy ra $`v_x=0`$ và $`v_y=-2{,}0\times10^3\,\mathrm{m/s}-(2{,}0\,\mathrm{m/s^2})\,t`$.
3. (a) $`\vec{l}=\vec{r}\times\vec{p}=(25{,}0\,\mathrm{km}\,\hat{i}+25{,}0\,\mathrm{km}\,\hat{j})\times15{,}0\,\mathrm{kg}\,(0\,\hat{i}+v_y\hat{j})=15{,}0\,\mathrm{kg}\,[2{,}50\times10^4\,\mathrm{m}\,(-2{,}0\times10^3\,\mathrm{m/s}-(2{,}0\,\mathrm{m/s^2})\,t)]\,\hat{k}`$.
4. Tại $`t=0`$, lúc người quan sát nhìn thấy thiên thạch: $`\vec{l}_0=15{,}0\,\mathrm{kg}\,[2{,}50\times10^4\,\mathrm{m}\,(-2{,}0\times10^3\,\mathrm{m/s})]\,\hat{k}=7{,}50\times10^8\,\mathrm{kg\cdot m^2/s}\,(-\hat{k})`$.
5. (b) Lấy đạo hàm $`\vec{l}(t)`$: $`d\vec{l}/dt=-15{,}0\,\mathrm{kg}\,(2{,}50\times10^4\,\mathrm{m})(2{,}0\,\mathrm{m/s^2})\,\hat{k}`$. Vì $`d\vec{l}/dt=\sum\vec{\tau}`$ nên $`\sum\vec{\tau}=-7{,}5\times10^5\,\mathrm{N\cdot m}\,\hat{k}`$. Đơn vị mô-men lực là niutơn-mét, không nhầm với jun.
6. Kiểm tra: lực dọc quỹ đạo là $`\vec{F}=ma\,(-\hat{j})=15{,}0\,\mathrm{kg}\,(2{,}0\,\mathrm{m/s^2})(-\hat{j})=30{,}0\,\mathrm{kg\cdot m/s^2}\,(-\hat{j})`$. Cánh tay đòn là thành phần x của $`\vec{r}`$, vuông góc với lực: $`\vec{r}_\perp=2{,}5\times10^4\,\mathrm{m}\,\hat{i}`$. Vậy $`\sum\vec{\tau}=\vec{r}_\perp\times\vec{F}=(2{,}5\times10^4\,\mathrm{m}\,\hat{i})\times(-30{,}0\,\mathrm{kg\cdot m/s^2}\,\hat{j})=7{,}5\times10^5\,\mathrm{N\cdot m}\,(-\hat{k})`$.
7. Ý nghĩa: khi thiên thạch lao nhanh dần về Trái Đất, vị trí và vận tốc của nó thay đổi nên $`\vec{l}=\vec{r}\times\vec{p}`$ thay đổi theo thời gian. Mô-men lực thì không đổi vì cánh tay đòn và lực đều không đổi. Ví dụ cũng cho thấy mô-men động lượng phụ thuộc vào gốc được chọn; cách làm này dùng lại được cho hệ chất điểm và vật rắn.

### Tự kiểm tra 11.2

Một proton chuyển động xoắn trong từ trường, đi theo đường tròn trong mặt phẳng trang giấy như hình. Bán kính quỹ đạo là 0,4 m và tốc độ của proton là $`4{,}0\times10^6\,\mathrm{m/s}`$. Mô-men động lượng của nó đối với gốc là bao nhiêu?

> [Hình minh họa](<https://classtodo.com/vi/science/angular-momentum#figure-check-11-2>). Proton chuyển động tròn ngược chiều kim đồng hồ trong mặt phẳng trang giấy.

<details>
<summary>Xem lời giải</summary>

Từ hình, $`\vec{r}\times\vec{p}`$ hướng ra khỏi trang giấy. $`\vec{l}=\vec{r}\times\vec{p}=(0{,}4\,\mathrm{m}\,\hat{i})\times(1{,}67\times10^{-27}\,\mathrm{kg}\,(4{,}0\times10^6\,\mathrm{m/s})\,\hat{j})=2{,}7\times10^{-21}\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.

</details>

## Mô-men động lượng của hệ chất điểm

Mô-men động lượng của hệ chất điểm quan trọng trong nhiều ngành khoa học, trong đó có thiên văn học. Trong một thiên hà xoắn ốc như Ngân Hà, mỗi ngôi sao có thể coi là một chất điểm có mô-men động lượng riêng; tổng vectơ của chúng là mô-men động lượng toàn phần của thiên hà.

Với một chất điểm, $`\vec{l}=\vec{r}\times\vec{p}`$, trong đó $`\vec{r}`$ vẽ từ gốc tới chất điểm. Với N chất điểm có vectơ vị trí $`\vec{r}_i`$ và động lượng $`\vec{p}_i`$, mô-men động lượng toàn phần đối với gốc là tổng vectơ các mô-men động lượng thành phần:

```math
\vec{L}=\vec{l}_1+\vec{l}_2+\cdots+\vec{l}_N\tag{11.7}
```

Nếu chất điểm i chịu mô-men lực tổng hợp $`\vec{\tau}_i`$ đối với gốc, lấy đạo hàm Phương trình 11.7 cho mô-men lực tổng hợp tác dụng lên hệ:

```math
\frac{d\vec{L}}{dt}=\sum_i\frac{d\vec{l}_i}{dt}=\sum_i\vec{\tau}_i
```

Tổng các mô-men lực thành phần là mô-men ngoại lực tổng hợp tác dụng lên hệ, kí hiệu $`\sum\vec{\tau}`$:

```math
\frac{d\vec{L}}{dt}=\sum\vec{\tau}\tag{11.8}
```

Phương trình 11.8 cho biết tốc độ biến thiên mô-men động lượng toàn phần của hệ bằng mô-men ngoại lực tổng hợp tác dụng lên hệ, khi cả hai được tính đối với cùng một gốc. Phương trình này áp dụng cho mọi hệ có mô-men động lượng, kể cả vật rắn, như phần tiếp theo trình bày.

### Ví dụ 11.5 · Mô-men động lượng của ba chất điểm

Dựa vào Hình 11.11, (a) tìm mô-men động lượng toàn phần của ba chất điểm đối với gốc. (b) Tốc độ biến thiên của mô-men động lượng là bao nhiêu?

> [Hình 11.11](<https://classtodo.com/vi/science/angular-momentum#figure-11-11>). Ba chất điểm trong mặt phẳng xy, mỗi chất điểm có vị trí, vận tốc và lực riêng.

1. Chiến lược: viết vectơ vị trí và động lượng của từng chất điểm, tính từng mô-men động lượng rồi cộng vectơ. Sau đó làm tương tự với mô-men lực.
2. (a) Chất điểm 1: $`\vec{r}_1=-2{,}0\,\mathrm{m}\,\hat{i}+1{,}0\,\mathrm{m}\,\hat{j}`$, $`\vec{p}_1=2{,}0\,\mathrm{kg}\,(4{,}0\,\mathrm{m/s}\,\hat{j})=8{,}0\,\mathrm{kg\cdot m/s}\,\hat{j}`$, nên $`\vec{l}_1=\vec{r}_1\times\vec{p}_1=-16{,}0\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
3. Chất điểm 2: $`\vec{r}_2=4{,}0\,\mathrm{m}\,\hat{i}+1{,}0\,\mathrm{m}\,\hat{j}`$, $`\vec{p}_2=4{,}0\,\mathrm{kg}\,(5{,}0\,\mathrm{m/s}\,\hat{i})=20{,}0\,\mathrm{kg\cdot m/s}\,\hat{i}`$, nên $`\vec{l}_2=\vec{r}_2\times\vec{p}_2=-20{,}0\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
4. Chất điểm 3: $`\vec{r}_3=2{,}0\,\mathrm{m}\,\hat{i}-2{,}0\,\mathrm{m}\,\hat{j}`$, $`\vec{p}_3=1{,}0\,\mathrm{kg}\,(3{,}0\,\mathrm{m/s}\,\hat{i})=3{,}0\,\mathrm{kg\cdot m/s}\,\hat{i}`$, nên $`\vec{l}_3=\vec{r}_3\times\vec{p}_3=6{,}0\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
5. Cộng lại: $`\vec{l}_T=\vec{l}_1+\vec{l}_2+\vec{l}_3=-30\,\mathrm{kg\cdot m^2/s}\,\hat{k}`$.
6. (b) Cánh tay đòn, lực và mô-men lực: $`\vec{r}_{1\perp}=1{,}0\,\mathrm{m}\,\hat{j}`$, $`\vec{F}_1=-6{,}0\,\mathrm{N}\,\hat{i}`$, $`\vec{\tau}_1=6{,}0\,\mathrm{N\cdot m}\,\hat{k}`$; $`\vec{r}_{2\perp}=4{,}0\,\mathrm{m}\,\hat{i}`$, $`\vec{F}_2=10{,}0\,\mathrm{N}\,\hat{j}`$, $`\vec{\tau}_2=40{,}0\,\mathrm{N\cdot m}\,\hat{k}`$; $`\vec{r}_{3\perp}=2{,}0\,\mathrm{m}\,\hat{i}`$, $`\vec{F}_3=-8{,}0\,\mathrm{N}\,\hat{j}`$, $`\vec{\tau}_3=-16{,}0\,\mathrm{N\cdot m}\,\hat{k}`$.
7. Do đó $`d\vec{L}/dt=\sum_i\vec{\tau}_i=\vec{\tau}_1+\vec{\tau}_2+\vec{\tau}_3=30\,\mathrm{N\cdot m}\,\hat{k}`$.
8. Ý nghĩa: mô-men động lượng và mô-men lực của hệ tuân theo nguyên lý chồng chất. Cần cẩn thận: dùng vectơ vị trí $`\vec{r}_i`$ để tính mô-men động lượng, nhưng dùng cánh tay đòn $`\vec{r}_{i\perp}`$ để tính mô-men lực; đây là hai đại lượng hoàn toàn khác nhau.

## Mô-men động lượng của vật rắn

Mở rộng từ một chất điểm sang nhiều chất điểm, giờ ta tìm mô-men động lượng của vật rắn. Các hành tinh có mô-men động lượng do tự quay và do chuyển động trên quỹ đạo quanh sao; trong kỹ thuật, mọi vật quay quanh trục như bánh đà, cánh quạt, chi tiết quay trong động cơ đều có mô-men động lượng, và người thiết kế cần biết đại lượng này.

Coi vật rắn gồm nhiều phần tử khối lượng nhỏ $`\Delta m_i`$. Trong Hình 11.12, vật bị ràng buộc quay quanh trục z với vận tốc góc $`\omega`$, nên mọi phần tử đều chuyển động tròn quanh trục với cùng $`\omega`$. Ở hình (a), phần tử $`\Delta m_i`$ có vectơ vị trí $`\vec{r}_i`$ tính từ gốc và bán kính $`R_i`$ tính từ trục z; tốc độ dài của nó là $`v_i=R_i\omega`$. Vì $`\vec{v}_i`$ và $`\vec{r}_i`$ vuông góc với nhau, mô-men động lượng của phần tử có độ lớn:

```math
l_i=r_i\,(\Delta m_i\,v_i)\sin 90^\circ
```

> [Hình 11.12](<https://classtodo.com/vi/science/angular-momentum#figure-11-12>). (a) Vật đối xứng quanh trục z quay quanh trục này; phần tử Δmᵢ ở rᵢ hợp góc θᵢ với trục và chuyển động tròn. (b) Mô-men động lượng lᵢ của nó và thành phần (lᵢ)z dọc trục.

Theo quy tắc bàn tay phải, $`\vec{l}_i`$ có hướng như ở hình (b). Khi cộng tất cả phần tử, mô-men động lượng có thành phần dọc trục quay và thành phần vuông góc với trục. Vì vật đối xứng trụ, thành phần vuông góc của mỗi phần tử bị triệt tiêu bởi thành phần tương ứng của một phần tử giống hệt ở phía đối diện. Chỉ còn lại thành phần dọc trục. Từ hình (b), thành phần đó là:

```math
\begin{aligned}(l_i)_z &= l_i\sin\theta_i=(r_i\,\Delta m_i\,v_i)\sin\theta_i \\ &= (r_i\sin\theta_i)(\Delta m_i\,v_i)=R_i\,\Delta m_i\,v_i\end{aligned}
```

Mô-men động lượng tổng của vật rắn dọc theo trục quay khi đó là:

```math
L=\sum_i(l_i)_z=\sum_i R_i\,\Delta m_i\,v_i=\sum_i R_i\,\Delta m_i\,(R_i\omega)=\omega\sum_i\Delta m_i\,R_i^2
```

Tổng $`\sum_i\Delta m_i R_i^2`$ chính là mô-men quán tính I của vật đối với trục quay. Với vòng mảnh quay quanh trục vuông góc với mặt phẳng vòng, mọi $`R_i`$ đều bằng R, nên tổng bằng $`R^2\sum_i\Delta m_i=mR^2`$, đúng là mô-men quán tính của vòng mảnh ở Hình 10.20. Vậy vật rắn quay với vận tốc góc $`\omega`$ quanh một trục có mô-men động lượng dọc trục đó với độ lớn:

```math
L=I\omega\tag{11.9}
```

Đây là dạng quay tương ứng với $`p=mv`$. Vectơ mô-men động lượng nằm dọc trục quay, theo chiều cho bởi quy tắc bàn tay phải.

### Ví dụ 11.6 · Mô-men động lượng của cánh tay robot

Cánh tay robot trên xe tự hành sao Hỏa như Curiosity (Hình 11.8) dài 1,0 m, đầu tự do có kẹp để nhặt đá. Cánh tay có khối lượng 2,0 kg, còn kẹp 1,0 kg (Hình 11.13). Từ trạng thái nghỉ, cánh tay và kẹp đạt $`\omega=0{,}1\pi\,\mathrm{rad/s}`$ sau 0,1 s. Cánh tay quay xuống và nhặt một hòn đá sao Hỏa nặng 1,5 kg. Trục quay là điểm nối cánh tay với xe. (a) Sau 0,1 s, khi cánh tay ngừng tăng tốc, mô-men động lượng của riêng cánh tay đối với trục là bao nhiêu? (b) Khi kẹp hòn đá và quay lên, mô-men động lượng là bao nhiêu? (c) Khi không có đá, mô-men lực đối với điểm nối là bao nhiêu trong lúc cánh tay tăng tốc từ nghỉ đến vận tốc góc cuối?

> [Hình 11.13](<https://classtodo.com/vi/science/angular-momentum#figure-11-13>). Cánh tay robot của xe tự hành quay xuống nhặt một hòn đá sao Hỏa. Nguồn: chỉnh sửa từ tác phẩm của NASA/JPL-Caltech.

1. Chiến lược: dùng Phương trình 11.9 cho từng trường hợp. Khi quay xuống, quy tắc bàn tay phải cho $`\vec{L}`$ hướng ra khỏi trang giấy (chiều +z); khi quay lên, $`\vec{L}`$ hướng vào trong trang (chiều −z). Mô-men quán tính toàn phần là tổng các phần: cánh tay là thanh đặc quay quanh một đầu, còn kẹp và hòn đá là chất điểm cách trục 1 m. Với câu (c), dùng định luật II Newton cho chuyển động quay.
2. Các mô-men quán tính: cánh tay $`I_\mathrm{R}=\frac{1}{3}m_\mathrm{R}r^2=\frac{1}{3}(2{,}00\,\mathrm{kg})(1{,}00\,\mathrm{m})^2=\frac{2}{3}\,\mathrm{kg\cdot m^2}`$; kẹp $`I_\mathrm{F}=m_\mathrm{F}r^2=(1{,}0\,\mathrm{kg})(1{,}0\,\mathrm{m})^2=1{,}0\,\mathrm{kg\cdot m^2}`$; hòn đá $`I_\mathrm{MR}=m_\mathrm{MR}r^2=(1{,}5\,\mathrm{kg})(1{,}0\,\mathrm{m})^2=1{,}5\,\mathrm{kg\cdot m^2}`$.
3. (a) Khi chưa có đá, $`I=I_\mathrm{R}+I_\mathrm{F}=1{,}67\,\mathrm{kg\cdot m^2}`$, nên $`L=I\omega=1{,}67\,\mathrm{kg\cdot m^2}\,(0{,}1\pi\,\mathrm{rad/s})=0{,}17\pi\,\mathrm{kg\cdot m^2/s}`$. Cánh tay quay ngược chiều kim đồng hồ nên $`\vec{L}`$ hướng ra khỏi trang giấy, theo $`\hat{k}`$.
4. (b) Tính cả hòn đá, $`I=I_\mathrm{R}+I_\mathrm{F}+I_\mathrm{MR}=3{,}17\,\mathrm{kg\cdot m^2}`$, nên $`L=I\omega=3{,}17\,\mathrm{kg\cdot m^2}\,(0{,}1\pi\,\mathrm{rad/s})=0{,}32\pi\,\mathrm{kg\cdot m^2/s}`$. Lúc này cánh tay quay cùng chiều kim đồng hồ nên $`\vec{L}`$ hướng vào trong trang giấy, theo $`-\hat{k}`$.
5. (c) Dùng Phương trình 11.8, $`d\vec{L}/dt=\sum\vec{\tau}`$. Vì $`L=I\omega`$ và hai vectơ đều nằm dọc trục quay, ta bỏ kí hiệu vectơ: $`\frac{dL}{dt}=\frac{d(I\omega)}{dt}=I\frac{d\omega}{dt}=I\alpha=\sum\tau`$, chính là định luật II Newton cho chuyển động quay.
6. $`\alpha=\frac{0{,}1\pi\,\mathrm{rad/s}}{0{,}1\,\mathrm{s}}=\pi\,\mathrm{rad/s^2}`$, nên $`\sum\tau=I\alpha=1{,}67\,\mathrm{kg\cdot m^2}\,(\pi\,\mathrm{rad/s^2})=1{,}67\pi\,\mathrm{N\cdot m}`$.
7. Ý nghĩa: mô-men động lượng ở (a) nhỏ hơn ở (b) vì mô-men quán tính ở (b) lớn hơn trong khi vận tốc góc như nhau.

### Tự kiểm tra 11.3

Vật nào có mô-men động lượng lớn hơn: quả cầu đặc khối lượng m quay đều với tần số góc $`\omega_0`$ quanh trục z, hay hình trụ đặc cùng khối lượng quay cùng tốc độ quanh trục z?

<details>
<summary>Xem lời giải</summary>

Với hình cầu (C) và hình trụ (T): $`I_\mathrm{C}=\frac{2}{5}mr^2`$ và $`I_\mathrm{T}=\frac{1}{2}mr^2`$. Tỉ số là $`\frac{L_\mathrm{T}}{L_\mathrm{C}}=\frac{I_\mathrm{T}\,\omega_0}{I_\mathrm{C}\,\omega_0}=\frac{\frac{1}{2}mr^2}{\frac{2}{5}mr^2}=\frac{5}{4}`$. Hình trụ có mô-men động lượng lớn hơn 25%, vì khối lượng của nó phân bố xa trục quay hơn.

</details>

## Nguồn và giấy phép

William Moebs, Samuel J. Ling, Jeff Sanny. OpenStax. [University Physics Volume 1, §11.2 Angular Momentum](<https://openstax.org/books/university-physics-volume-1/pages/11-2-angular-momentum>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/angular-momentum>).

Access for free at <https://openstax.org/books/university-physics-volume-1/pages/1-introduction>
