---
title: Tổ hợp, xác suất, thống kê
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/TSA20.pdf
  - raw/TSA/Chuyên đề 2 - THXS phần 1.pdf
  - raw/TSA/Chuyên đề 2 - THXS phần 2.pdf
  - raw/TSA/94d3e440-e8c5-45ae-a9c4-8d71968463a8_200 câu hỏi toán TSA.pdf
---

# Tổ hợp, xác suất, thống kê

Trước khi viết công thức, trả lời ba câu: **các vật có phân biệt không, thứ tự có quan trọng không, có được lặp lại không?** Phần lớn lỗi đếm bắt nguồn từ đây.

## Bảng chọn công cụ

| Tình huống | Công cụ |
|---|---|
| Xếp $n$ vật khác nhau thành hàng | $n!$ |
| Bàn tròn, ghế không đánh số | $(n-1)!$ |
| Bàn tròn, ghế **đánh số** | $n!$ |
| Chọn $k$, có thứ tự | $A_n^k$ |
| Chọn $k$, không thứ tự | $C_n^k$ |
| Đứng cạnh nhau | Gộp thành một khối |
| Không đứng cạnh nhau | Xếp nhóm kia trước, chèn vào khe |
| Chia $n$ vật **giống nhau** cho $k$ người, mỗi người ít nhất 1 | $C_{n-1}^{k-1}$ |
| Như trên, cho phép nhận 0 | $C_{n+k-1}^{k-1}$ |
| Chia $n$ vật **khác nhau** cho $k$ hộp, hộp nào cũng có | Bù trừ |
| "Ít nhất một" | Phần bù |

## Dạng 1: xếp chỗ

> **Ví dụ T20.3**
>
> 5 nam, 3 nữ ngồi bàn tròn. a) Có bao nhiêu cách? b) Các nữ không ngồi cạnh nhau?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

a) Ghế không đánh số: $7!=5040$.

b) Xếp 5 nam: $4!=24$. Có 5 khe, chọn 3 khe và xếp nữ: $A_5^3=60$. Tích: **1440**.

</details>

## Dạng 2: phân phối vào nhóm

> **Ví dụ T20.29**
>
> 7 người lên 4 toa tàu trống. Tính xác suất mỗi toa có ít nhất một người.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Không gian mẫu: $4^7=16384$. Bù trừ: $4^7-4\cdot3^7+6\cdot2^7-4\cdot1=8400$.

**Đáp án: $\dfrac{8400}{16384}=\dfrac{525}{1024}$.**

</details>

## Dạng 3: đếm số có điều kiện chữ số

> **Ví dụ T18.35**
>
> Số có năm chữ số là "số đẹp" nếu chữ số hàng trăm bằng trung bình cộng của chữ số hàng đơn vị và hàng chục nghìn. Tính xác suất chọn được số đẹp.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Gọi số là $\overline{abcde}$, cần $2c=a+e$, nên $a$ và $e$ cùng tính chẵn lẻ. $a$ có 9 cách, mỗi $a$ có 5 cách chọn $e$, $c$ khi đó xác định duy nhất. $b$, $d$ tự do: 100 cách.

$\dfrac{45\cdot100}{90000}=\dfrac1{20}$. **Đáp án: $\frac1{20}$.**

</details>

## Dạng 4: đếm hình

> **Ví dụ T18.38**
>
> Trên $d$ có 4 điểm, trên mặt phẳng $(P)\parallel d$ có 5 điểm, không ba điểm nào thẳng hàng, không đường nào nối hai trong 5 điểm song song với $d$. Có bao nhiêu tứ diện?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

4 đỉnh không đồng phẳng. Hai đỉnh trên $d$, hai đỉnh trên $(P)$: $C_4^2C_5^2=60$. Một đỉnh trên $d$, ba đỉnh trên $(P)$: $4\cdot C_5^3=40$. Ba đỉnh trên $d$ thì thẳng hàng, loại.

**Đáp án: 100.**

</details>

> **Ví dụ T17.38**
>
> $m$ đường song song $AB$, $n$ đường song song $AC$, 2 đường song song $BC$ ($m,n\ge2$) tạo ra 43 hình bình hành. Có bao nhiêu cặp $(m;n)$?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Đặt $x=C_m^2$, $y=C_n^2$. Hình bình hành cần hai cặp đường thuộc hai phương: $xy+x+y=43$, tức $(x+1)(y+1)=44$.

$x$, $y$ phải có dạng $1,3,6,10,15,21,\dots$ nên $(x;y)\in\lbrace (1;21),(21;1),(3;10),(10;3)\rbrace$. **Đáp án: 4.**

</details>

## Dạng 5: xác suất ngược

> **Ví dụ T17.36**
>
> Hai chuồng có tổng 35 con thỏ trắng hoặc đen. Bắt mỗi chuồng một con, xác suất cả hai đều đen là $\frac{247}{300}$. Xác suất cả hai đều trắng là $\frac ab$ tối giản. Tính $5a+b$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Gọi số thỏ hai chuồng là $p$, $q$. $pq$ là bội của 300 và $p+q=35$, nên $pq=300$: $p=15$, $q=20$.

Số thỏ đen có tích $247=13\cdot19$: 13 con trong chuồng 15, 19 con trong chuồng 20. Số trắng là 2 và 1.

$\frac{2\cdot1}{300}=\frac1{150}$. **Đáp án: 155.**

</details>

## Dạng 6: xác suất có điều kiện và Bayes

$P(A|B)=\dfrac{P(AB)}{P(B)}$. Bài nhiều giai đoạn: vẽ sơ đồ cây, nhân theo nhánh, cộng các nhánh.

> **Ví dụ Q200.19**
>
> 5% email là thư rác. Bộ lọc chặn đúng 95% thư rác và chặn nhầm 10% thư thường. Một thư bị chặn, tính xác suất nó đúng là thư rác.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$P(\text{chặn})=0{,}05\cdot0{,}95+0{,}95\cdot0{,}1=0{,}1425$.

$P(\text{rác}|\text{chặn})=\dfrac{0{,}0475}{0{,}1425}=\dfrac13$. **Đáp án: $\frac13$.** Con số nhỏ hơn cảm giác, vì thư thường nhiều gấp 19 lần thư rác.

</details>

## Dạng 7: thống kê ghép nhóm

Tứ phân vị: tìm nhóm chứa vị trí $\frac n4$, $\frac{3n}4$ rồi nội suy: $Q=L+\dfrac{\text{vị trí}-\text{tích luỹ trước}}{\text{tần số nhóm}}\cdot h$.

> **Ví dụ TH-T.30**
>
> Nhóm $[0;60)$: 4, $[60;120)$: 13, $[120;180)$: 13, $[180;240)$: 6, $[240;300)$: 4. Tính khoảng biến thiên và khoảng tứ phân vị.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Khoảng biến thiên: $300-0=300$.

$Q_1$ ở vị trí 10: $60+\frac{10-4}{13}\cdot60\approx87{,}69$. $Q_3$ ở vị trí 30: $120+\frac{30-17}{13}\cdot60=180$.

Khoảng tứ phân vị $\approx$ **92,31**.

</details>

## Bẫy

- Ghế đánh số hay không. So sánh T17.2 và T20.3.
- "Tung hai lần" có thứ tự: $(1;2)$ khác $(2;1)$.
- Đề hỏi $36P$ hoặc $72P$ thay vì $P$.

## Luyện thêm

T17: 2, 17, 20, 24, 36, 38. T18: 2, 17, 35, 36, 38. T19: 3, 17, 34. T20: 3, 22, 29, 36, 38. Tự luyện: `raw/TSA/BTRL chuyên đề 2 phần 1.pdf`, `raw/TSA/BTRL Chuyên Đề 2 Phần 2.pdf`.

Liên quan: [Số học và suy luận logic](toan-so-hoc-suy-luan.md), [Tư duy giải bài TSA](../tu-duy/tu-duy-giai.md).
