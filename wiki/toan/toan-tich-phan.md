---
title: Nguyên hàm và tích phân
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/Đề TSA 19.pdf
  - raw/TSA/Chuyên đề 9 - Tích Phân 1.pdf
---

# Nguyên hàm và tích phân

Khoảng một nửa số câu chỉ cần tính chất cơ bản. Nửa còn lại là "hàm ẩn": không tìm $f$ bằng mọi giá mà tìm cách **biến đổi biểu thức đã cho về dạng cần tính**.

## Dạng 1: tính chất cơ bản

- $\displaystyle\int_a^bf'(x)dx=f(b)-f(a)$. Chú ý thứ tự cận: T17.12 có $\displaystyle\int_3^0f'(x)dx=f(0)-f(3)=1-7=-6$.
- Tách tổng, đưa hằng số ra ngoài, đảo cận thì đổi dấu.

## Dạng 2: đối xứng

| Trường hợp | Kết quả |
|---|---|
| $f$ lẻ trên $[-a;a]$ | $\int_{-a}^af=0$ |
| $f$ chẵn trên $[-a;a]$ | $\int_{-a}^af=2\int_0^af$ |
| $f$ chẵn, $k>0$, $k\neq 1$ | $\int_{-a}^a\frac{f(x)}{k^x+1}dx=\int_0^af$ |

> **Ví dụ T17.34**
>
> $g(x)=ax^{2025}+2007\sin x$ và $\displaystyle\int_{-1}^1[5f(x)+g(x)]dx=20$. Tính $\displaystyle\int_{-1}^1f(x)dx$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$g$ là hàm lẻ nên tích phân của nó trên $[-1;1]$ bằng 0. Còn $5\int f=20$. **Đáp án: 4.**

</details>

## Dạng 3: tích phân là một hằng số nằm trong hàm

**Dấu hiệu:** $f(x)=\dots+\displaystyle\int_a^b(\dots)f(t)dt$ với cận là số.

**Cách làm:** đặt cả tích phân là $C$, thay vào chính nó để tìm $C$.

> **Ví dụ T17.37**
>
> $f(x)=\dfrac1x+\displaystyle\int_1^2tf(t)dt$. Tính $\displaystyle\int_1^ef(x)dx$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Đặt $C=\int_1^2tf(t)dt$, khi đó $f(x)=\frac1x+C$.

$C=\int_1^2(1+Ct)dt=1+\frac32C$, suy ra $C=-2$.

$\int_1^e\left(\frac1x-2\right)dx=1-2(e-1)=3-2e$. **Đáp án: $3-2e$.**

</details>

## Dạng 4: đổi biến với hàm ẩn

Đặt $t$ bằng biểu thức bên trong $f$, nhớ đổi cận và đổi cả $dx$.

> **Ví dụ T19.14**
>
> $\displaystyle\int_0^3f(\sqrt{x+1})dx=8$. Tính $\displaystyle\int_1^2xf(x)dx$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$t=\sqrt{x+1}$, $x=t^2-1$, $dx=2t\thinspace dt$. Tích phân thành $\int_1^22tf(t)dt=8$. **Đáp án: 4.**

</details>

## Dạng 5: phương trình chứa $f'$ và $f$

| Dạng | Bước đầu |
|---|---|
| $f'(x)=g(x)h(f(x))$ | Tách biến: $\dfrac{f'}{h(f)}=g$ |
| $u'f+uf'$ | Nhận ra $(uf)'$ |
| $f'+f$ | Nhân $e^x$ để có $(e^xf)'$ |

> **Ví dụ T18.37**
>
> $f>0$ trên $(0;+\infty)$, $f(3)=\frac23$, $f'(x)=\sqrt{(x+1)f(x)}$. Ước lượng $f^2(8)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\dfrac{f'}{2\sqrt f}=\dfrac{\sqrt{x+1}}2$, lấy nguyên hàm: $\sqrt{f(x)}=\frac13(x+1)^{3/2}+C$.

$x=3$: $\sqrt{\frac23}=\frac83+C$. $x=8$: $\sqrt{f(8)}=9+\sqrt{\frac23}-\frac83\approx7{,}150$.

$f^2(8)\approx7{,}150^4\approx2613{,}3$. **Đáp án: $2613<f^2(8)<2614$.** Giữ nhiều chữ số trong máy tính, chỉ làm tròn ở bước cuối.

</details>

> **Ví dụ T19.37**
>
> Li độ thoả $S=(4-v)t$ với $v=S'$, $S(1)=2$. Tính $S(5)$ và $v(2025)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$S+tS'=4t$, tức $(tS)'=4t$, nên $tS=2t^2+C$. $S(1)=2$ cho $C=0$. Vậy $S=2t$, $v=2$. **Đáp án: 10 và 2.**

</details>

## Dạng 6: diện tích và thể tích

- Diện tích: $\int|f|$. Phần đồ thị nằm dưới trục hoành phải đổi dấu. $\int_a^b|f|=7$ **không** suy ra $\left|\int_a^bf\right|=7$.
- Thể tích quay quanh $Ox$: $\pi\int f^2$. Hai đường: $\pi\int|f_1^2-f_2^2|$ khi hai đồ thị nằm cùng phía với $Ox$, không phải $\pi\int(f_1-f_2)^2$.

## Luyện thêm

T17: 1, 5, 12, 14, 21, 34, 37. T18: 1, 5, 12, 14, 21, 37. T19: 2, 14, 19, 37. T20: 2, 8, 12, 17, 25. Hàm ẩn nâng cao: `raw/TSA/Chuyên đề 9 - Tích Phân 1.pdf`, tự luyện: `raw/TSA/BTRL Chuyên đề 9 phần 2.pdf`.

Liên quan: [Hàm số và đạo hàm](toan-ham-so.md), [Bài toán thực tế](toan-bai-toan-thuc-te.md).
