---
title: Hình học toạ độ Oxyz
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Chuyên đề 2 - Min Max cơ bản.pdf
  - raw/TSA/Chuyên đề 3 - Đường gấp khúc.pdf
  - raw/TSA/Chuyên đề 4 - Oxyz - Min Max Khối Cầu 2.pdf
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/Đề TSA 19.pdf
---

# Hình học toạ độ Oxyz

Có hai tầng: câu công thức (làm trong 30–60 giây) và câu cực trị (cần vẽ hình phẳng trước khi tính).

## Công thức

- Mặt phẳng qua $M_0$, pháp tuyến $(A;B;C)$: $A(x-x_0)+B(y-y_0)+C(z-z_0)=0$.
- $d(M,(P))=\dfrac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}$.
- Đường thẳng và mặt phẳng dùng $\sin$, hai mặt phẳng dùng $\cos$, đều lấy giá trị tuyệt đối.
- Mặt cầu $x^2+y^2+z^2-2ax-2by-2cz+d=0$: $R^2=a^2+b^2+c^2-d$.
- Mặt phẳng cắt cầu: $R^2=d^2+r^2$. Tiếp tuyến từ $M$: $MN^2=MI^2-R^2$.

## Dạng 1: viết phương trình

> **Ví dụ T17.19**
>
> $A(-1;2;1)$, $B(2;1;0)$. Viết mặt phẳng qua $A$ vuông góc $AB$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\overrightarrow{AB}=(3;-1;-1)$. $3(x+1)-(y-2)-(z-1)=0$. **Đáp án: $3x-y-z+6=0$.** Thay lại $A$ để kiểm tra dấu.

</details>

## Dạng 2: tập hợp điểm

> **Ví dụ T17.28**
>
> $A(1;0;0)$, $B(0;2;0)$, $C(0;0;3)$. Tập hợp $M$ thoả $MA^2=MB^2+MC^2$ là mặt cầu bán kính bao nhiêu?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Khai triển và rút gọn: $x^2+y^2+z^2+2x-4y-6z+12=0$. Tâm $(-1;2;3)$, $R^2=1+4+9-12=2$. **Đáp án: $\sqrt2$.**

</details>

## Dạng 3: cầu và mặt phẳng, vị trí đặc biệt

Khi số liệu "vừa khít", điểm cần tìm thường là hình chiếu.

> **Ví dụ T18.28**
>
> $(P):x-2y+2z-3=0$, $(S):x^2+y^2+z^2-10x+6y-10z+39=0$. $M\in(P)$, tiếp tuyến $MN=4$. Tính $OM$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Tâm $I(5;-3;5)$, $R^2=20$. $MI=\sqrt{16+20}=6$. Mà $d(I,(P))=\frac{|5+6+10-3|}3=6$. Vậy $M$ chính là hình chiếu của $I$.

$M=I-2(1;-2;2)=(3;1;1)$. **Đáp án: $\sqrt{11}$.**

</details>

> **Ví dụ T17.35**
>
> $(S)$ tâm $I(1;-1;2)$, $R=6$; $(S')$ tâm $J(-1;0;0)$, $R'=2$. $(\alpha)$ tiếp xúc $(S')$, cắt $(S)$ theo đường tròn chu vi $2\sqrt{11}\pi$. Tính $d(M,(\alpha))$ với $M(2;-1;3)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$r=\sqrt{11}$ nên $d(I,(\alpha))=\sqrt{36-11}=5$. $d(J,(\alpha))=2$. $IJ=3=5-2$, nên $(\alpha)\perp IJ$ và $J$ nằm giữa $I$ và $(\alpha)$.

Vectơ đơn vị $\vec u=\frac13(-2;1;-2)$. $\overrightarrow{IM}\cdot\vec u=(1;0;1)\cdot\vec u=-\frac43$. $d=5+\frac43$. **Đáp án: $\frac{19}3$.**

</details>

## Dạng 4: tổng, hiệu khoảng cách

| Yêu cầu | Hai điểm cùng phía $(P)$ | Khác phía |
|---|---|---|
| $\min(MA+MB)$ | Lấy đối xứng $A'$, kết quả $A'B$ | $AB$ |
| $\max\lvert MA-MB\rvert$ | $AB$ | Lấy đối xứng $A'$, kết quả $A'B$ |

Kiểm tra phía: thay $A$, $B$ vào vế trái của $(P)$ rồi so dấu. Trường hợp max cần $AB$ (hoặc $A'B$) không song song với $(P)$.

**Có đoạn $XY$ độ dài cố định trượt trên $(P)$:** chiếu $A$, $B$ xuống $(P)$ thành $H$, $K$. Ngắn nhất khi các điểm thẳng hàng, thay $HK$ bằng $HK-XY$ rồi tính như gấp khúc phẳng.

## Dạng 5: $\min\left(\alpha MA^2+\beta MB^2+\dots\right)$

Tìm $I$ với $\alpha\overrightarrow{IA}+\beta\overrightarrow{IB}+\dots=\vec0$. Biểu thức bằng $(\alpha+\beta+\dots)MI^2+$ hằng số. Khi tổng hệ số dương, giá trị nhỏ nhất đạt tại hình chiếu của $I$.

## Dạng 6: điểm chạy trên đường tròn

> **Ví dụ T17.40**
>
> $A(\sin\varphi+2;0;\cos\varphi)$, $B(4;-6;0)$. $M\in(Oxy)$, $\widehat{OMB}=90^\circ$. $MA$ nhỏ nhất nằm trong khoảng nào?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$M$ thuộc đường tròn đường kính $OB$: tâm $K(2;-3;0)$, bán kính $\sqrt{13}$. $A$ thuộc đường tròn tâm $(2;0;0)$ bán kính 1 trong mặt phẳng $(Oxz)$.

$MA$ nhỏ nhất khi $A$ nằm trong $(Oxy)$, tức $A(3;0;0)$ hoặc $(1;0;0)$. $KA=\sqrt{10}$, $MA=\sqrt{13}-\sqrt{10}\approx0{,}443$. **Đáp án: $\left(\frac25;\frac9{20}\right)$.**

</details>

## Phương tích

$M$ ngoài cầu, cát tuyến qua $M$ cắt cầu tại $A$, $B$: $MA\cdot MB=MI^2-R^2$. Gặp tích $MA\cdot MB$ thì đổi ngay sang $MI$.

## Bẫy

- Khoảng cách từ một điểm tới đường thẳng thay đổi: phân biệt gần nhất và xa nhất. Xem T19.40 trong [Bẫy thường gặp](../tu-duy/bay-thuong-gap.md).
- Đối xứng qua $(Oyz)$ chỉ đổi dấu $x$. Đối xứng qua trục $Ox$ đổi dấu $y$ và $z$.

## Luyện thêm

T17: 19, 25, 28, 35, 40. T18: 15, 19, 22, 27, 28, 30, 40. T19: 12, 13, 20, 40. T20: 6, 16, 18, 20, 27. Cực trị nâng cao: ba file chuyên đề ghi ở đầu trang.

Liên quan: [Hình không gian và khối tròn xoay](toan-hinh-khong-gian.md), [Tư duy giải bài TSA](../tu-duy/tu-duy-giai.md).
