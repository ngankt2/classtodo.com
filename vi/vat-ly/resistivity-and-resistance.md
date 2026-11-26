# Điện trở suất và điện trở

Tìm hiểu vật liệu, kích thước và nhiệt độ ảnh hưởng thế nào đến điện trở của dây dẫn.

## Chiều dài và tiết diện

Điện trở suất là tính chất của vật liệu. Với dây đồng nhất, dây dài hơn có điện trở lớn hơn; tiết diện lớn hơn làm điện trở giảm. Độ dẫn điện là nghịch đảo của điện trở suất.

> [Hình 9.13](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-9-13>). Dây dẫn đồng nhất

```math
\vec{J}=\sigma\vec{E},\quad \rho=\frac{1}{\sigma}
```

```math
\rho=\frac{E}{J}\tag{9.6}
```

```math
R=\frac{V}{I}\tag{9.8}
```

```math
R=\rho\frac{L}{A}\tag{9.9}
```

> [Hình 9.14](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-9-14>). Ký hiệu điện trở

> [Hình 9.15](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-9-15>). Chiều dài và tiết diện

**OpenStax · Bảng 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0,0038 |
| Cu | $`1.68\times10^{-8}`$ | 0,0039 |
| Al | $`2.65\times10^{-8}`$ | 0,0039 |
| W | $`5.60\times10^{-8}`$ | 0,0045 |
| Fe | $`9.71\times10^{-8}`$ | 0,0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### Ví dụ 9.5 · Dây dẫn đồng nhất

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## Điện trở nhiệt

Gần nhiệt độ tham chiếu, có thể dùng xấp xỉ tuyến tính. Phần lớn kim loại có hệ số nhiệt điện trở dương, còn một số chất bán dẫn có hệ số âm. Điện trở nhiệt dùng sự thay đổi điện trở để đo nhiệt độ.

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [Hình 9.17](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-9-17>). Điện trở nhiệt

### Ví dụ 9.6 · Điện trở nhiệt

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## Cáp đồng trục

Các vòng màu cho biết trị số và dung sai điện trở. Cảm biến biến dạng đổi điện trở khi bị kéo giãn. Trong cáp đồng trục, dòng rò giữa hai lõi đi xuyên lớp cách điện theo phương bán kính qua các mặt trụ.

> [Hình 9.16](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-9-16>). Vòng màu điện trở

> [Hình minh họa](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-strain-gauge>). Cảm biến biến dạng

> [Hình 9.18](<https://classtodo.com/vi/science/resistivity-and-resistance#figure-9-18>). Cáp đồng trục

### Ví dụ 9.7 · Cáp đồng trục

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## Nguồn và giấy phép

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

Bản biên soạn của ClassTodo với phần giải thích và chú thích viết lại, phát hành theo giấy phép [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[Đọc trên ClassTodo](<https://classtodo.com/vi/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
