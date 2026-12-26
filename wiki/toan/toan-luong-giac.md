---
title: Lượng giác
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Chủ đề 1 - Lượng giác phần 1.pdf
  - raw/TSA/Chuyên đề 1 - Phương trình lượng giác.pdf
  - raw/TSA/Hàm số lượng giác.pdf
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
---

# Lượng giác

Mỗi đề Bedu chỉ có khoảng 1 câu, thường hỏi giá trị lớn nhất, chu kỳ hoặc số nghiệm trên một khoảng. Nên nắm chắc 4 dạng dưới đây, không cần đào sâu.

## Công thức phải thuộc

- $\sin2x=2\sin x\cos x$, $\quad\cos2x=2\cos^2x-1=1-2\sin^2x$.
- $\sin^2x=\frac{1-\cos2x}2$, $\quad\cos^2x=\frac{1+\cos2x}2$.
- $\sin(a\pm b)=\sin a\cos b\pm\cos a\sin b$, $\quad\cos(a\pm b)=\cos a\cos b\mp\sin a\sin b$.
- $|a\sin x+b\cos x|\le\sqrt{a^2+b^2}$.
- Chu kỳ của $\sin(kx)$, $\cos(kx)$ là $\frac{2\pi}{|k|}$, của $\tan(kx)$ là $\frac{\pi}{|k|}$.

## Dạng 1: giá trị lớn nhất, chu kỳ

> **Ví dụ T17.18**
>
> $f(x)=6\sin x\cos x+4\cos2x+1$. Tìm giá trị lớn nhất và $\frac T\pi$ với $T$ là chu kỳ.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$f(x)=3\sin2x+4\cos2x+1\le5+1=6$. Chu kỳ $T=\frac{2\pi}2=\pi$. **Đáp án: 6 và 1.**

</details>

## Dạng 2: đếm nghiệm trên khoảng

**Cách làm:** đếm số nghiệm trong một chu kỳ, nhân với số chu kỳ, rồi kiểm tra riêng các đầu mút.

> **Ví dụ T18.18**
>
> $f(x)=6\sin x+8\cos x$. Tìm giá trị lớn nhất và số nghiệm của $f(x)=10$ trên $(-2\pi;4\pi)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Lớn nhất là $\sqrt{36+64}=$ **10**. Vậy $f(x)=10$ xảy ra đúng một lần mỗi chu kỳ. Khoảng dài $6\pi$ gồm 3 chu kỳ, nghiệm không rơi vào đầu mút vì $f(0)=8$. **3 nghiệm.**

</details>

> **Ví dụ T20.15**
>
> Số nghiệm của $\sin2x-\cos x=0$ trên $(0;2\pi)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\cos x(2\sin x-1)=0$. $\cos x=0$: $\frac\pi2,\frac{3\pi}2$. $\sin x=\frac12$: $\frac\pi6,\frac{5\pi}6$. **4 nghiệm.** Chia hai vế cho $\cos x$ sẽ mất 2 nghiệm.

</details>

## Dạng 3: có tham số

Đặt $t=\sin x$ hoặc $\cos x$ với $t\in[-1;1]$, chuyển thành bài hàm số. Lưu ý mỗi $t\in(-1;1)$ ứng với **hai** nghiệm $x$ trong một chu kỳ, còn $t=\pm1$ ứng với một.

## Dạng 4: giải bằng đánh giá

$f(x)\le A\le g(x)$ thì $f=g$ khi cả hai cùng bằng $A$. Ví dụ trong chuyên đề: $\sin^3x+\cos^3x=2-\sin^4x$. Vế trái $\le\sin^2x+\cos^2x=1\le$ vế phải, dấu bằng khi $\sin x=1$, $\cos x=0$: $x=\frac\pi2+k2\pi$.

## Ứng dụng thực tế

Thủy triều, guồng nước, giá theo mùa có dạng $A+B\sin(\omega t+\varphi)$. Nếu có thêm số hạng tuyến tính $kt$ thì phải so sánh giá trị ở đầu mút: xem T19.18 trong [Bẫy thường gặp](../tu-duy/bay-thuong-gap.md).

## Bẫy

- Máy tính đang để độ hay radian.
- $\tan x$ và mẫu số: loại các nghiệm vi phạm điều kiện.

## Luyện thêm

T17.18, T18.18, T19.18, T20.15. Tự luyện: `raw/TSA/Bài tập rèn luyện chuyên đề 1 - hệ thức lượng giác.pdf`.

Liên quan: [Hàm số và đạo hàm](toan-ham-so.md), [Bài toán thực tế](toan-bai-toan-thuc-te.md).
