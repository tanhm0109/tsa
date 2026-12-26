---
title: Mũ, lũy thừa, logarit
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/Chuyên đề 5 - Logarit.pdf
  - raw/TSA/Chuyên đề 5 - Logarit 2.pdf
---

# Mũ, lũy thừa, logarit

Có hai nhóm: biến đổi công thức (nhanh, phải lấy trọn điểm) và phương trình có tham số (khó, nhiều bẫy điều kiện).

## Công cụ

- $\log_{a^k}b=\dfrac1k\log_ab$, $\quad\log_a b=\dfrac{1}{\log_b a}$, $\quad\log_ab\cdot\log_bc=\log_ac$.
- $\log_a x$ cần $x>0$, $a>0$, $a\ne1$.
- Lũy thừa $x^\alpha$: $\alpha$ nguyên dương thì mọi $x$; $\alpha$ nguyên âm hoặc bằng 0 thì $x\ne0$; $\alpha$ không nguyên thì $x>0$.
- Cơ số nhỏ hơn 1: bất phương trình **đổi chiều**.

## Dạng 1: đưa về cùng cơ số

> **Ví dụ T17.11**
>
> $x,y,z$ dương khác 1, $\dfrac{1}{\log_xz^2}+\dfrac{2}{\log_yz^3}=\dfrac16$. Tìm hệ thức giữa $x,y,z$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Đảo cơ số: $\frac{1}{\log_xz^2}=\frac12\log_zx$ và $\frac{2}{\log_yz^3}=\frac23\log_zy$.

Nhân cả hai vế với 6: $3\log_zx+4\log_zy=1$, tức $\log_z(x^3y^4)=1$. **Đáp án: $x^3y^4=z$.**

</details>

## Dạng 2: bất phương trình logarit

Viết điều kiện trước, rồi mới bỏ logarit.

> **Ví dụ T17.13**
>
> Giải $\log_{\frac12}(3-x)>2$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Cơ số nhỏ hơn 1 nên $0<3-x<\frac14$, tức $\frac{11}{4}<x<3$. **Đáp án: $\left(\frac{11}{4};3\right)$.** Quên điều kiện $3-x>0$ sẽ chọn nhầm $\left(\frac{11}4;+\infty\right)$.

</details>

## Dạng 3: tích bằng 0 kèm căn

**Khung:** $A(x)\sqrt{B(x)}=0$ tương đương $B(x)=0$, hoặc $A(x)=0$ **và** $B(x)\ge0$.

> **Ví dụ T17.32**
>
> Có bao nhiêu số nguyên $m$ để $(4^x-10\cdot2^x+16)\sqrt{3x-m}=0$ có đúng hai nghiệm phân biệt?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$4^x-10\cdot2^x+16=0$ cho $2^x=2$ hoặc $2^x=8$, tức $x=1$, $x=3$. Căn bằng 0 khi $x=\frac m3$. Điều kiện $x\ge\frac m3$.

- $\frac m3<1$: ba nghiệm. Loại.
- $\frac m3=1$: nghiệm 1 và 3. Nhận $m=3$.
- $1<\frac m3<3$: nghiệm $\frac m3$ và 3. Nhận $m=4,\dots,8$.
- $\frac m3\ge3$: một nghiệm. Loại.

**Đáp án: 6.** Vẽ trục số rồi cho $\frac m3$ chạy từ trái sang phải là cách ít nhầm nhất.

</details>

## Dạng 4: phương trình bậc hai theo logarit

> **Ví dụ T18.32**
>
> $(\log_3x)^2+3m\log_3(3x)+2m^2-2m-1=0$. $S$ là tập các số tự nhiên $m$ để phương trình có hai nghiệm phân biệt thoả $x_1+x_2>\frac{10}3$. Tính tổng các phần tử của $S$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Đặt $t=\log_3x$, để ý $\log_3(3x)=1+t$: $t^2+3mt+2m^2+m-1=0$.

Phân tích: $(t+m+1)(t+2m-1)=0$, nên $x_1=3^{-m-1}$, $x_2=3^{1-2m}$.

$m=0$: tổng bằng $\frac13+3=\frac{10}3$, không thoả dấu $>$. Với $m\ge1$ tổng còn nhỏ hơn.

$S$ rỗng. **Đáp án: 0.**

</details>

## Dạng 5: hàm đặc trưng

**Dấu hiệu:** $x$ và $y$ xuất hiện cả trong logarit (hoặc mũ) lẫn bên ngoài.

**Cách làm:** đưa về $f(u)=f(v)$ với $f$ đơn điệu, ví dụ $f(t)=t+\log_2t$, suy ra $u=v$. Sau đó đếm nghiệm nguyên. Bộ bài luyện nằm trong hai file Chuyên đề 5.

## Dạng 6: tính chất đối xứng của hàm mũ

$g(x)=\dfrac12+\dfrac{1}{2^x-1}$ là hàm lẻ. $\dfrac{4^x}{4^x+2}$ có $f(x)+f(1-x)=1$.

> **Ví dụ T17.29**
>
> $f(x)=a\left(\frac12+\frac1{2^x-1}\right)+b\sin x+7$, $f(\log(\log4))=3$. Tính $f(\log(\log_410))$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\log_410=\frac1{\log4}$ nên $\log(\log_410)=-\log(\log4)$. Hai đối số đối nhau.

$f(x)-7$ là hàm lẻ nên $f(-x)=14-f(x)=14-3$. **Đáp án: 11.**

</details>

## Bẫy

- $\log_ax^2=2\log_a|x|$, không phải $2\log_ax$.
- "Số nguyên $m$" khác "số nguyên dương $m$".

## Luyện thêm

T17: 3, 11, 13, 29, 32. T18: 3, 11, 13, 32. T19: 1, 5, 9, 11, 28, 32. T20: 1, 11, 19, 26. Bài khó: `raw/TSA/Chuyên đề 5 - Logarit 2.pdf`, tự luyện: `raw/TSA/BTRL CĐ5.pdf`.

Liên quan: [Hàm số và đạo hàm](toan-ham-so.md), [Bẫy thường gặp](../tu-duy/bay-thuong-gap.md).
