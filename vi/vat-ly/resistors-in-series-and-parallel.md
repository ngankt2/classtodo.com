# Điện trở mắc nối tiếp và song song

Tính điện trở tương đương và dự đoán hiệu điện thế, cường độ dòng điện và công suất trong mạch một chiều.

## Mạch nối tiếp tương đương

Mạch nối tiếp chỉ có một đường đi. Dòng điện qua mọi phần tử như nhau và tổng các độ giảm điện áp bằng điện áp nguồn. Ngắt một kết nối sẽ làm dòng điện ngừng trong toàn mạch.

> [Hình 10.11](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-11>). Mắc nối tiếp và song song

> [Hình 10.12](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-12>). Mạch nối tiếp tương đương

```math
\sum_i \Delta V_i=0
```

```math
R_{\mathrm{s}} = \sum_i R_i\tag{10.2}
```

> [Hình 10.13](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-13>). Năm điện trở mắc nối tiếp

### Ví dụ 10.2 · Năm điện trở mắc nối tiếp

$`V=9\,\mathrm{V},\quad (R_1,\ldots,R_5)=(20,20,20,20,10)\,\Omega`$

1. $`R_{\mathrm{s}}=90\,\Omega,\qquad I=0.10\,\mathrm{A}`$
2. $`(V_1,\ldots,V_5)=(2,2,2,2,1)\,\mathrm{V}`$
3. $`P_{\mathrm{total}}=VI=0.90\,\mathrm{W}`$

## Mạch song song tương đương

Các nhánh song song chung hai nút nên có cùng hiệu điện thế. Dòng điện từ nguồn bằng tổng dòng điện các nhánh. Thêm một nhánh dẫn làm giảm điện trở tương đương.

> [Hình 10.14](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-14>). Mạch song song tương đương

```math
I=\sum_i I_i,\qquad V_i=V
```

```math
\frac{1}{R_{\mathrm{p}}}=\sum_i\frac{1}{R_i}\tag{10.3}
```

### Ví dụ 10.3 · Mạch song song tương đương

$`V=3.00\,\mathrm{V},\quad (R_1,R_2,R_3)=(1,2,2)\,\Omega`$

1. $`R_{\mathrm{p}}=0.50\,\Omega,\qquad I=6.00\,\mathrm{A}`$
2. $`(I_1,I_2,I_3)=(3.00,1.50,1.50)\,\mathrm{A}`$
3. $`(P_1,P_2,P_3)=(9.00,4.50,4.50)\,\mathrm{W}`$
4. $`P_{\mathrm{total}}=18.00\,\mathrm{W}`$

## Rút gọn mạch hỗn hợp

Rút gọn từng nhóm điện trở rồi tính ngược lại dòng điện và hiệu điện thế trên từng phần tử. Kiểm tra công suất nguồn bằng tổng công suất tiêu thụ. Dây dẫn thực cũng có thể gây sụt áp khi có tải.

### Công suất điện

```math
P=VI=I^2R=\frac{V^2}{R}
```

**OpenStax · Bảng 10.1**

|  | Nối tiếp | Song song |
| --- | --- | --- |
| R | $`R_{\mathrm{s}}=\sum_i R_i`$ | $`R_{\mathrm{p}}^{-1}=\sum_i R_i^{-1}`$ |
| C | $`C_{\mathrm{s}}^{-1}=\sum_i C_i^{-1}`$ | $`C_{\mathrm{p}}=\sum_i C_i`$ |

> [Hình 10.15](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-15>). Rút gọn mạch hỗn hợp

```math
\begin{aligned}R_{34}&=10\,\Omega \\ R_{234}&=5\,\Omega \\ R_{\mathrm{eq}}&=12\,\Omega\end{aligned}
```

> [Hình 10.16](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-16>). Nhóm song song mắc nối tiếp với một điện trở

### Ví dụ 10.4 · Nhóm song song mắc nối tiếp với một điện trở

$`V=12.0\,\mathrm{V},\quad(R_1,R_2,R_3)=(1,6,13)\,\Omega`$

1. $`R_{\mathrm{eq}}=1+(1/6+1/13)^{-1}\approx5.10\,\Omega`$
2. $`I\approx2.35\,\mathrm{A},\qquad V_2=V_3\approx9.65\,\mathrm{V}`$
3. $`I_2\approx1.61\,\mathrm{A},\qquad P_2\approx15.5\,\mathrm{W}`$

> [Hình 10.17](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-17>). Sụt áp trên dây nguồn

```math
\Delta V_{\mathrm{wire}}=I R_{\mathrm{wire}}
```

> [Hình 10.18](<https://classtodo.com/vi/science/resistors-in-series-and-parallel#figure-10-18>). Tìm điện áp nguồn

### Ví dụ 10.5 · Tìm điện áp nguồn

$`I=2.00\,\mathrm{A},\qquad R_1=R_2=R_3=R_4=10.00\,\Omega`$

1. $`R_{34}=5.00\,\Omega,\quad R_{\mathrm{eq}}=25.00\,\Omega`$
2. $`V=IR_{\mathrm{eq}}=50.00\,\mathrm{V},\quad P=100.00\,\mathrm{W}`$

## Nguồn và giấy phép

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §10.2 Resistors in series and parallel](<https://openstax.org/books/university-physics-volume-2/pages/10-2-resistors-in-series-and-parallel>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/resistors-in-series-and-parallel>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
