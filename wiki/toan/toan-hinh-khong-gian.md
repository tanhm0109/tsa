---
title: Hình không gian và khối tròn xoay
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Chuyên đề 4 - Thể tích đa diện.pdf
  - raw/TSA/Chuyên đề 3 - Lý thuyết trụ nón cầu.pdf
  - raw/TSA/cac-dang-bai-tap-hinh-tru-hinh-non-hinh-cau (1).pdf
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/Đề TSA 19.pdf
  - raw/TSA/TSA20.pdf
---

# Hình không gian và khối tròn xoay

Khi có sẵn ba cạnh vuông góc, **gắn toạ độ** thường nhanh và ít sai hơn dựng hình. Đây là lựa chọn mặc định cho bài khoảng cách, góc.

## Công thức

| Khối | Thể tích | Diện tích xung quanh |
|---|---|---|
| Chóp | $\frac13Sh$ | |
| Lăng trụ | $Sh$ | |
| Trụ | $\pi r^2h$ | $2\pi rh$ |
| Nón | $\frac13\pi r^2h$ | $\pi rl$, $l=\sqrt{r^2+h^2}$ |
| Nón cụt | $\frac13\pi h(R^2+Rr+r^2)$ | $\pi(R+r)l$ |
| Cầu | $\frac43\pi R^3$ | $4\pi R^2$ |

## Dạng 1: góc

- Đường và mặt: góc giữa đường và hình chiếu. Hoặc với $M\in(P)$ và $N$ là một điểm khác trên đường thẳng: $\sin\varphi=\dfrac{d(N,(P))}{MN}$, không cần dựng hình chiếu.
- Hai mặt phẳng: dựng đường vuông góc với giao tuyến, hoặc $\cos\varphi=\dfrac{S_{\text{chiếu}}}{S}$.

> **Ví dụ T17.22 (trùng ý T20.28)**
>
> $S.ABC$, đáy vuông tại $B$, $SA\perp$ đáy, $AB=2a$, $\widehat{BAC}=60^\circ$, $SA=a\sqrt2$. Tính góc giữa $SB$ và $(SAC)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Kẻ $BH\perp AC$ thì $BH\perp(SAC)$. $BH=2a\sin60^\circ=a\sqrt3$. $SB=\sqrt{4a^2+2a^2}=a\sqrt6$.

$\sin\varphi=\frac{\sqrt3}{\sqrt6}=\frac1{\sqrt2}$. **Đáp án: $45^\circ$.**

</details>

> **Ví dụ T20.31**
>
> Lăng trụ đứng đáy đều, $(A'BC)$ tạo với đáy góc $30^\circ$, $S_{A'BC}=32$. Tính $9V^2$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$S_{ABC}=32\cos30^\circ=16\sqrt3$ nên cạnh đáy bằng 8. Đường cao từ $A'$ của tam giác $A'BC$: $\frac{2\cdot32}8=8$. $AA'=8\sin30^\circ=4$.

$V=64\sqrt3$, $9V^2=9\cdot12288=$ **110592**.

</details>

## Dạng 2: khoảng cách hai đường chéo nhau

**Cách toạ độ:** $d=\dfrac{\left|[\vec u,\vec v]\cdot\overrightarrow{MN}\right|}{|[\vec u,\vec v]|}$.

> **Ví dụ T20.30**
>
> $S.ABC$, đáy vuông tại $A$, $AB=4$, $AC=3$, $SA=3$ vuông góc đáy, $M\in AC$, $MA=2MC$. Tính $d(SM,BC)$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$A(0;0;0)$, $B(4;0;0)$, $C(0;3;0)$, $S(0;0;3)$, $M(0;2;0)$.

$\overrightarrow{SM}=(0;2;-3)$, $\overrightarrow{BC}=(-4;3;0)$. Tích có hướng $(9;12;8)$, độ dài 17. $\overrightarrow{MC}=(0;1;0)$.

$d=\frac{12}{17}$. **Đáp án: $\frac{12}{17}$.**

</details>

**Cách nhìn nhanh:** nếu một đường vuông góc với mặt phẳng chứa đường kia thì chỉ cần khoảng cách từ một điểm tới đường. T18.23: lăng trụ đều cạnh $a$, $AM\perp(BCC'B')$, nên $d(AM,B'C)=d(M,B'C)=\frac a2\sin45^\circ=\frac{a\sqrt2}4$.

## Dạng 3: mặt cầu

> **Ví dụ T19.36**
>
> Mặt cầu bán kính 2 tiếp xúc với ba **cạnh** của tam giác 3, 4, 5. Tính khoảng cách từ tâm tới mặt phẳng tam giác.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Mặt phẳng cắt cầu theo đường tròn nội tiếp tam giác: $r=\frac{S}{p}=\frac66=1$. $d=\sqrt{4-1}$. **Đáp án: $\sqrt3$.**

</details>

Hình lập phương cạnh $a$: ngoại tiếp $\frac{a\sqrt3}2$, nội tiếp $\frac a2$, tiếp xúc các cạnh $\frac{a\sqrt2}2$ (T18.25).

## Dạng 4: trải phẳng, đường đi ngắn nhất

Trải mặt bên thành hình phẳng rồi nối đoạn thẳng. Hình nón trải ra hình quạt có góc $\frac{2\pi r}l$. Ví dụ hình lập phương: T18.33 trong [Tư duy giải bài TSA](../tu-duy/tu-duy-giai.md).

## Dạng 5: thả vật vào nước

Thể tích nước dâng bằng thể tích phần vật **chìm**. Viết một phương trình thể tích trước và sau. Nón chứa nước: tỷ lệ $\frac{V_1}{V_2}=\left(\frac{h_1}{h_2}\right)^3$. Bộ bài ở chuyên đề 3 về trụ, nón, cầu.

## Dạng 6: phần khối trụ bị cắt

> **Ví dụ T19.27**
>
> Lăng trụ tam giác đều nội tiếp khối trụ. Mặt phẳng $(ABB'A')$ chia khối trụ thành $V_1<V_2$, $\dfrac{V_1}V=\dfrac1a-\dfrac{\sqrt b}{4\pi}$. Tính $a+b$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Tỷ lệ thể tích bằng tỷ lệ diện tích đáy: hình viên phân góc $120^\circ$ trên hình tròn.

$\frac{\frac{\pi R^2}3-\frac{\sqrt3}4R^2}{\pi R^2}=\frac13-\frac{\sqrt3}{4\pi}$. **Đáp án: $3+3=6$.**

</details>

## Luyện thêm

Đa diện: T17.10, T17.22, T18.23, T19.15, T20.5, T20.28, T20.30, T20.31, T20.32. Tròn xoay: T17.7, T17.15, T17.23, T18.7, T18.10, T18.25, T19.7, T19.10, T19.27, T19.36, T20.7, T20.9. File hình trụ, nón, cầu 35 trang là tài liệu Toán 9, có lời giải, dùng để ôn nền.

Liên quan: [Hình học toạ độ Oxyz](toan-oxyz.md), [Bài toán thực tế](toan-bai-toan-thuc-te.md).
