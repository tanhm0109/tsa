---
title: Hàm số và đạo hàm
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/Đề TSA 19.pdf
---

# Hàm số và đạo hàm

Mảng nhiều câu nhất trong bộ đề luyện. Phần lớn lỗi nằm ở điều kiện xác định và dấu của đạo hàm, không ở kỹ thuật tính.

## Dạng 1: đơn điệu có tham số

**Dấu hiệu:** "tìm $m$ để hàm số đồng biến trên $(a;b)$".

**Cách làm**
1. Hàm phải xác định trên cả khoảng. Viết điều kiện này ra **đầu tiên**.
2. $f'(x)\ge0$ với mọi $x\in(a;b)$, dấu bằng chỉ tại các điểm rời rạc.
3. Cô lập $m$: $m\ge g(x)$ với mọi $x$ thì $m\ge\sup g$; $m\le g(x)$ với mọi $x$ thì $m\le\inf g$.
4. Khoảng mở: giá trị $\sup$ không đạt được thì $m$ vẫn được lấy dấu bằng.

> **Ví dụ T17.9**
>
> Tìm số nguyên $m$ nhỏ nhất để $f(x)=mx+\cos x$ đồng biến trên $\left(0;\frac{\pi}{2}\right)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$f'(x)=m-\sin x\ge0$ với mọi $x$ trong khoảng, tức $m\ge\sin x$.

Trên $\left(0;\frac\pi2\right)$, $\sin x$ tiến tới 1 nhưng không đạt, nên $m\ge1$ là đủ.

**Đáp án: 1.**

</details>

> **Ví dụ T18.24**
>
> Có bao nhiêu số nguyên không âm $m$ để $f(x)=\sqrt{x^2-2mx}$ đồng biến trên $(4;9)$?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Điều kiện xác định: $x^2-2mx\ge0$ trên $(4;9)$, tức $m\le\frac x2$ với mọi $x>4$, nên $m\le2$.

Đạo hàm cùng dấu với $x-m$, cần $m\le4$.

Kết hợp: $m\in\lbrace 0;1;2\rbrace$. **Đáp án: 3.** Bỏ quên bước đầu sẽ ra 5.

</details>

## Dạng 2: cực trị

**Quy tắc:** $x_0$ là cực trị khi $f$ liên tục tại $x_0$ và $f'$ **đổi dấu** qua $x_0$. Không cần $f'(x_0)=0$.

- Nghiệm bội chẵn của $f'$: không đổi dấu, không phải cực trị.
- $f'$ không xác định nhưng đổi dấu: vẫn là cực trị.
- $y=af(x)+b$ với $a\ne0$ có cùng số cực trị với $f$. $y=f(cx+d)$ với $c\neq0$ cũng vậy.

> **Ví dụ T17.6**
>
> $f'(x)=x^2(x^2-3x+2)$. Tìm điểm cực tiểu.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$f'(x)=x^2(x-1)(x-2)$. Tại $x=0$ không đổi dấu. Qua $x=1$ đổi từ $+$ sang $-$ (cực đại), qua $x=2$ đổi từ $-$ sang $+$.

**Đáp án: $x=2$.**

</details>

## Dạng 3: tham số làm thay đổi bậc

> **Ví dụ T18.29**
>
> Đồ thị $f$ cắt đường $y=1$ tại $x=-1$, $x=0$, $x=2$. Có bao nhiêu số thực $m$ để $y=[1-f(m)]x^4+mx^3+2x$ đồng biến trên $\mathbb R$?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Nếu hệ số của $x^4$ khác 0 thì $y'$ là đa thức bậc ba, luôn đổi dấu, nên hàm không thể đồng biến trên $\mathbb R$.

Vậy $f(m)=1$, được $m\in\lbrace -1;0;2\rbrace$.

Khi đó $y'=3mx^2+2\ge0$ với mọi $x$ khi $m\ge0$. Nhận $m=0$, $m=2$. **Đáp án: 2.**

</details>

## Dạng 4: so sánh giá trị từ bảng dấu

**Cách làm:** đưa hai đối số về **cùng một khoảng đơn điệu**, rồi so sánh.

> **Ví dụ T17.39**
>
> $f'$ mang dấu $-$ trên $(-\infty;0)$, $+$ trên $(0;1)$, $-$ trên $(1;3)$, $+$ trên $(3;+\infty)$. Đúng hay sai?
>
> a) $f(x)>f\left(\frac1x\right)$ với mọi $x\in(-2;-1)$.
>
> b) $f(1-x)\ge f(x)$ với mọi $x\in(0;1)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

a) Với $x\in(-2;-1)$ thì $\frac1x\in\left(-1;-\frac12\right)$, nên $x<\frac1x<0$. $f$ nghịch biến ở đây, vậy $f(x)>f\left(\frac1x\right)$. **Đúng.**

b) Trên $(0;1)$ hàm đồng biến, nên $f(1-x)\ge f(x)$ khi $1-x\ge x$, tức chỉ khi $x\le\frac12$. **Sai.**

</details>

## Dạng 5: tính khả vi của hàm ghép

> **Ví dụ T19.16**
>
> $f(x)=x^2+m^2(x+1)$ khi $x\ge0$ và $f(x)=nx+m^2$ khi $x<0$, có đạo hàm trên $\mathbb R$. Đúng hay sai? a) $n\ge0$. b) Giá trị nhỏ nhất của $n-4m$ là $-4$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Tại 0 hai nhánh cùng bằng $m^2$ nên hàm liên tục. Đạo hàm phải tại 0 là $m^2$, đạo hàm trái là $n$. Vậy $n=m^2$.

a) **Đúng.** b) $m^2-4m=(m-2)^2-4\ge-4$. **Đúng.**

</details>

## Dạng 6: lớn nhất, nhỏ nhất

Trên đoạn: so sánh giá trị tại các điểm tới hạn **và** hai đầu mút. Biến nguyên: xét các số nguyên gần điểm tới hạn và đầu mút. Ví dụ T19.18 ở [Bẫy thường gặp](../tu-duy/bay-thuong-gap.md).

> **Ví dụ T18.20**
>
> $f(x)=\dfrac{2x^3}{3}+\ln x$. Tìm giá trị nhỏ nhất của $g(x)=\dfrac{f'(x)}{x}$ trên $(0;+\infty)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$f'(x)=2x^2+\frac1x$ nên $g(x)=2x+\frac1{x^2}=x+x+\frac{1}{x^2}\ge3$ theo Cô-si, dấu bằng khi $x=1$. **Đáp án: 3.**

</details>

## Bẫy

- "Nghịch biến trên $\mathbb R\setminus\lbrace 1\rbrace$" luôn sai với hàm $\dfrac{ax+b}{cx+d}$. Phải nói trên từng khoảng.
- $f$ đồng biến, $g$ nghịch biến thì $f-2025g$ đồng biến. Tích $f\cdot g$ thì không kết luận được.

## Luyện thêm

T17: 4, 6, 8, 9, 31, 39. T18: 4, 6, 8, 9, 20, 24, 29, 39. T19: 6, 8, 16, 21, 24, 25, 29, 39. T20: 10, 14, 21, 39. Đáp án ở [Đáp án 4 đề Bedu](../dap-an/dap-an-bedu.md).

Liên quan: [Mũ, lũy thừa, logarit](toan-mu-logarit.md), [Nguyên hàm và tích phân](toan-tich-phan.md), [Bẫy thường gặp](../tu-duy/bay-thuong-gap.md).
