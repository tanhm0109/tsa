---
title: Dãy số, cấp số, giới hạn
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Chuyên đề 7 - Dãy số, CSC, CSN.pdf
  - raw/TSA/Chuyên Đề 6 - Giới Hạn Hàm Số.pdf
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/TSA20.pdf
---

# Dãy số, cấp số, giới hạn

Bài dãy truy hồi hầu hết là cấp số cộng hoặc cấp số nhân được giấu đi. Việc cần làm là tìm dãy phụ.

## Công thức gốc

| | Cấp số cộng | Cấp số nhân |
|---|---|---|
| Số hạng | $u_n=u_1+(n-1)d$ | $u_n=u_1q^{n-1}$ |
| Tính chất | $u_{n-1}+u_{n+1}=2u_n$ | $u_{n-1}u_{n+1}=u_n^2$ |
| Tổng | $\frac n2(u_1+u_n)$ | $u_1\frac{q^n-1}{q-1}$, $q\ne1$ |
| Vô hạn | | $\frac{u_1}{1-q}$ khi $\lvert q\rvert<1$ |

## Dạng 1: truy hồi

| Truy hồi | Dãy phụ |
|---|---|
| $u_{n+1}=u_n+f(n)$ | Cộng dồn |
| $u_{n+1}=au_n+b$ | $v_n=u_n+\frac{b}{a-1}$ là cấp số nhân |
| $u_{n+1}=\frac{au_n}{bu_n+c}$ | Nghịch đảo $\frac1{u_n}$ |
| $u_{n+2}=pu_{n+1}+qu_n$ | Phương trình đặc trưng |

> **Ví dụ T17.27**
>
> $u_1=1$, $u_{n+1}-u_n=\dfrac1{n(n+1)}$. Đúng hay sai? a) $u_{10}+u_{20}=\frac{77}{20}$. b) $\lim\left(u_n+\frac5n\right)=2$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\frac1{n(n+1)}=\frac1n-\frac1{n+1}$. Cộng dồn: $u_n=2-\frac1n$.

a) $4-\frac1{10}-\frac1{20}=\frac{77}{20}$. **Đúng.** b) **Đúng.**

</details>

> **Ví dụ T18.34**
>
> $u_1=1$, $u_{n+1}=\dfrac{2u_n}{3u_n+4}$. Đúng hay sai? a) Dãy có đúng một số hạng nguyên. b) $v_n=\dfrac1{u_n}+\dfrac32$ là cấp số nhân.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\frac1{u_{n+1}}=\frac32+\frac2{u_n}$, nên $v_{n+1}=2\left(\frac1{u_n}+\frac32\right)=2v_n$. b) **Đúng.**

$\frac1{u_n}$ tăng từ 1 nên từ $n=2$ thì $0<u_n<1$, không nguyên. a) **Đúng.**

</details>

Không nhớ dãy phụ thì tính 4 số hạng đầu dưới dạng phân số rồi đoán quy luật. Với câu điền số, cách này thường đủ.

## Dạng 2: tổng vô hạn

> **Ví dụ T20.37**
>
> $1+\dfrac{\sqrt2}4+\dfrac14+\dfrac{\sqrt2}{16}+\dfrac1{16}+\dfrac{\sqrt2}{64}+\dots=\dfrac{a+\sqrt b}{c}$. Tính $a+b+c$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Tách hai cấp số nhân công bội $\frac14$: $\frac{1}{1-\frac14}=\frac43$ và $\frac{\sqrt2/4}{1-\frac14}=\frac{\sqrt2}3$.

Tổng $\frac{4+\sqrt2}3$. **Đáp án: 9.**

</details>

## Dạng 3: giới hạn dạng $\frac00$

**Nguyên tắc:** mẫu tiến tới 0 mà giới hạn hữu hạn thì tử cũng tiến tới 0. Tử và mẫu có chung nhân tử $(x-x_0)$.

> **Ví dụ T18.16**
>
> $\displaystyle\lim_{x\to-1}\frac{x^2+ax+b}{x+1}=3$. Tính $a+b$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Tử có nghiệm $-1$: $x^2+ax+b=(x+1)(x+b)$. Giới hạn bằng $b-1=3$ nên $b=4$, $a=b+1=5$. **Đáp án: 9.**

</details>

Có căn thì nhân liên hợp. Biết đạo hàm thì dùng $\displaystyle\lim_{x\to x_0}\frac{f(x)-f(x_0)}{x-x_0}=f'(x_0)$.

## Dạng 4: giới hạn tại vô cực

- Chia cho bậc cao nhất. Khi $x\to-\infty$ thì $\sqrt{x^2}=-x$: đây là lỗi phổ biến nhất.
- Dạng $\infty-\infty$ có căn: nhân liên hợp.
- $\lim(\sqrt{ax^2+bx}+cx)$ hữu hạn, $x\to+\infty$: cần $c=-\sqrt a$, giới hạn bằng $\frac{b}{2\sqrt a}$.

## Dạng 5: hệ giới hạn

T20.23: $\lim(f+g)=3$, $\lim(2f+3g)=8$. Giải như hệ phương trình: $\lim g=2$, $\lim f=$ **1**.

## Bẫy

- Dãy $u_n=(-1)^n\cdot k^n$ với $k>1$ không bị chặn cả hai phía và không có giới hạn.
- $\lim u_n=0$ và $\lim v_n=\infty$: tích là dạng vô định, không kết luận bằng 0.

## Luyện thêm

T17: 16, 27. T18: 16, 34. T19: 4, 22, 23, 35. T20: 4, 13, 23, 33, 37. Tự luyện: `raw/TSA/BTRL Chuyên Đề 7 - Dãy số, cấp số.pdf`, `raw/TSA/BTRL Chuyên đề 6 - giới hạn.pdf`.

Liên quan: [Số học và suy luận logic](toan-so-hoc-suy-luan.md), [Tư duy giải bài TSA](../tu-duy/tu-duy-giai.md).
