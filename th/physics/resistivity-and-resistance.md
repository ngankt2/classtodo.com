# สภาพต้านทานไฟฟ้าและความต้านทาน

ศึกษาผลของวัสดุ ขนาด และอุณหภูมิของลวดต่อความต้านทานไฟฟ้า

## ความยาวและพื้นที่หน้าตัด

สภาพต้านทานไฟฟ้าเป็นสมบัติของวัสดุ ลวดสม่ำเสมอที่ยาวขึ้นมีความต้านทานมากขึ้น ส่วนพื้นที่หน้าตัดที่มากขึ้นทำให้ความต้านทานลดลง สภาพนำไฟฟ้าเป็นส่วนกลับของสภาพต้านทานไฟฟ้า

> [รูป 9.13](<https://classtodo.com/th/science/resistivity-and-resistance#figure-9-13>). ตัวนำสม่ำเสมอ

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

> [รูป 9.14](<https://classtodo.com/th/science/resistivity-and-resistance#figure-9-14>). สัญลักษณ์ตัวต้านทาน

> [รูป 9.15](<https://classtodo.com/th/science/resistivity-and-resistance#figure-9-15>). ความยาวและพื้นที่หน้าตัด

**OpenStax · ตาราง 9.1 (Ag, Cu, Al, W, Fe, Pb)**

|  | $`\rho\,(\Omega\cdot\mathrm{m})`$ | $`\alpha\,(^\circ\mathrm C)^{-1}`$ |
| --- | --- | --- |
| Ag | $`1.59\times10^{-8}`$ | 0.0038 |
| Cu | $`1.68\times10^{-8}`$ | 0.0039 |
| Al | $`2.65\times10^{-8}`$ | 0.0039 |
| W | $`5.60\times10^{-8}`$ | 0.0045 |
| Fe | $`9.71\times10^{-8}`$ | 0.0065 |
| Pb | $`22.00\times10^{-8}`$ | — |

### ตัวอย่าง 9.5 · ตัวนำสม่ำเสมอ

$`L=5.00\,\mathrm{m},\quad A=3.31\,\mathrm{mm^2},\quad I=10\,\mathrm{mA}`$

1. $`J=I/A\approx3.02\times10^3\,\mathrm{A/m^2}`$
2. $`R=\rho_{\mathrm{Cu}}L/A\approx0.025\,\Omega`$
3. $`E=\rho_{\mathrm{Cu}}J\approx5.07\times10^{-5}\,\mathrm{V/m}`$

## เทอร์มิสเตอร์

ใกล้อุณหภูมิอ้างอิงมักประมาณเป็นความสัมพันธ์เชิงเส้นได้ โลหะส่วนใหญ่มีสัมประสิทธิ์อุณหภูมิเป็นบวก ส่วนสารกึ่งตัวนำบางชนิดมีค่าเป็นลบ เทอร์มิสเตอร์ใช้การเปลี่ยนความต้านทานเพื่อวัดอุณหภูมิ

```math
\rho\approx\rho_0[1+\alpha(T-T_0)]\tag{9.7}
```

```math
R\approx R_0(1+\alpha\Delta T)\tag{9.10}
```

> [รูป 9.17](<https://classtodo.com/th/science/resistivity-and-resistance#figure-9-17>). เทอร์มิสเตอร์

### ตัวอย่าง 9.6 · เทอร์มิสเตอร์

$`R_0=0.350\,\Omega,\quad \Delta T=2830\,{}^\circ\mathrm C`$

1. $`R\approx0.350(1+0.0045\times2830)\,\Omega\approx4.8\,\Omega`$

## สายโคแอกเชียล

แถบสีของตัวต้านทานระบุค่าและค่าคลาดเคลื่อน ความต้านทานของสเตรนเกจเปลี่ยนเมื่อถูกยืด ในสายโคแอกเชียล กระแสรั่วระหว่างตัวนำผ่านฉนวนตามแนวรัศมีของผิวทรงกระบอก

> [รูป 9.16](<https://classtodo.com/th/science/resistivity-and-resistance#figure-9-16>). แถบสีตัวต้านทาน

> [อุทาหรณ์](<https://classtodo.com/th/science/resistivity-and-resistance#figure-strain-gauge>). สเตรนเกจ

> [รูป 9.18](<https://classtodo.com/th/science/resistivity-and-resistance#figure-9-18>). สายโคแอกเชียล

### ตัวอย่าง 9.7 · สายโคแอกเชียล

$`A(r)=2\pi r L,\qquad r_{\mathrm{i}}<r<r_{\mathrm{o}}`$

1. $`\mathrm{d}R=\frac{\rho}{2\pi r L}\,\mathrm{d}r`$
2. $`R=\frac{\rho}{2\pi L}\ln\!\frac{r_{\mathrm{o}}}{r_{\mathrm{i}}}`$

## OpenStax

Samuel J. Ling, William Moebs, Jeff Sanny. OpenStax. [University Physics Volume 2, §9.3 Resistivity and resistance](<https://openstax.org/books/university-physics-volume-2/pages/9-3-resistivity-and-resistance>).

ClassTodo ปรับตัวให้เข้ากับคําอธิบายและคําบรรยายภาพที่เขียนขึ้นใหม่. ลงทะเบียนไว้ภายใต้ [CC BY-NC-SA 4.0](<https://creativecommons.org/licenses/by-nc-sa/4.0/>).

[ClassTodo](<https://classtodo.com/th/science/resistivity-and-resistance>).

Access for free at <https://openstax.org/books/university-physics-volume-2/pages/1-introduction>
