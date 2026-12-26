---
title: Số học và suy luận logic
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/Chuyên đề 8 - Số học 1.pdf
  - raw/TSA/[Lần 2] BỔ TRỢ TƯ DUY.pdf
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/Đề TSA 19.pdf
  - raw/TSA/TSA20.pdf
---

# Số học và suy luận logic

Mảng này ít được dạy ở lớp 12 nhưng đề nào trong bộ luyện cũng có 2–4 câu. Kỹ thuật không nhiều, tập một lần là dùng được lâu.

## Dạng 1: chữ số tận cùng

**Một chữ số tận cùng** của $a^n$ lặp theo chu kỳ 4: lấy $n$ chia 4 rồi xét số dư (dư 0 thì dùng số mũ 4). Số tận cùng 0, 1, 5, 6 giữ nguyên.

**Hai chữ số tận cùng:** làm việc theo $\bmod 100$. Với $2^n$, chu kỳ là 20 kể từ $n=2$.

> **Ví dụ T18.26**
>
> Hai chữ số tận cùng của $2^{2003}$ là $\overline{ab}$. Tính $2a+3b$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$2003\equiv3\pmod{20}$ nên $2^{2003}\equiv2^{23}=8388608\pmod{100}$. Hai chữ số tận cùng là 08.

$a=0$, $b=8$. **Đáp án: 24.** Dùng $2^3=08$ cũng ra đúng.

</details>

> **Ví dụ T20.24**
>
> Chữ số tận cùng của $3^{2025}+5^{2007}+2025!$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$2025\equiv1\pmod4$ nên $3^{2025}$ tận cùng 3. $5^{2007}$ tận cùng 5. $2025!$ tận cùng 0. **Đáp án: 8.**

</details>

## Dạng 2: số chữ số và các chữ số đầu

Số chữ số của $N$ là $\lfloor\log N\rfloor+1$. Các chữ số đầu của $N$ đọc từ $10^{\lbrace \log N\rbrace }$, với $\lbrace \cdot\rbrace$ là phần lẻ.

> **Ví dụ T19.33**
>
> $u_1=3$, $u_{n+1}=u_n^2$. Tìm số chữ số và chữ số tận cùng của $u_{10}$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$u_{10}=3^{2^9}=3^{512}$. $512\log3\approx244{,}3$ nên có **245** chữ số. $512$ chia hết cho 4 nên tận cùng **1**.

</details>

> **Ví dụ T19.26**
>
> Ba chữ số đầu tiên của $2^{400}$ là $\overline{abc}$. Tính $2a+3b+c$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$400\log2\approx120{,}412$, $10^{0{,}412}\approx2{,}58$. Vậy $\overline{abc}=258$. **Đáp án: $4+15+8=27$.**

</details>

## Dạng 3: đếm chữ số, đánh số trang

Trang 1–9 dùng 9 chữ số, 10–99 dùng 180, 100–999 dùng 2700.

> **Ví dụ T17.26**
>
> Cuốn sách dùng 3897 chữ số để đánh số trang. Sách có bao nhiêu trang?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$3897-9-180-2700=1008$ chữ số còn lại cho các trang có 4 chữ số: $1008:4=252$ trang. $999+252=$ **1251**.

</details>

## Dạng 4: trung bình cộng

**Mẹo:** luôn đổi trung bình thành **tổng**.

> **Ví dụ T20.34**
>
> $X$ gồm các số nguyên dương, có một số 68, trung bình 56. Bỏ số 68 đi thì trung bình còn 55. Đúng hay sai? a) $X$ có 12 phần tử. b) Số lớn nhất có thể có trong $X$ là 649.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$56n-68=55(n-1)$ nên $n=13$. a) **Sai** (12 là số phần tử **còn lại**).

b) 12 số còn lại có tổng $660$. Cho 11 số bằng 1, số cuối là 649. **Đúng.**

</details>

## Dạng 5: thay đổi ít nhất, nhiều nhất

> **Ví dụ T19.30**
>
> $P=1+3+5+\dots+99$. Đổi ít nhất bao nhiêu dấu $+$ thành $-$ để $P<0$?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$P=2500$. Đổi dấu các số có tổng $S$ thì còn $2500-2S$, cần $S>1250$. Chọn các số lớn nhất: $k$ số từ 99 xuống có tổng $k(100-k)$. $k=14$ cho 1204, $k=15$ cho 1275. **Đáp án: 15.**

</details>

## Dạng 6: phương trình nghiệm nguyên

- Phân tích thành nhân tử: $xy+x+y=43$ thành $(x+1)(y+1)=44$.
- Số chính phương kẹp giữa hai số chính phương liên tiếp thì không tồn tại.
- $13p+1=n^3$ với $p$ nguyên tố (Q200.194): $13p=(n-1)(n^2+n+1)$ rồi xét từng cách tách.

## Dạng 7: trò chơi, định nghĩa mới

- **Trò chơi lấy bi:** tìm tổng cố định sau mỗi cặp lượt. Xem BT.5 trong [Tư duy giải bài TSA](../tu-duy/tu-duy-giai.md).
- **Định nghĩa mới:** thử 3–4 trường hợp nhỏ trước khi suy luận. T17.33 hỏi tổng phần nguyên trên của $\frac k2$, $k$ từ $-4$ đến $4$: liệt kê được $-2,-1,-1,0,0,1,1,2,2$, tổng **2**. Chú ý $-1{,}5$ làm tròn lên thành $-1$, không phải $-2$.

## Đồng dư, công cụ đáng học nhất

$a\equiv b$, $c\equiv d\pmod m$ thì $a+c\equiv b+d$, $ac\equiv bd$, $a^n\equiv b^n$. Tìm một lũy thừa đồng dư với $1$ hoặc $-1$ trước, rồi nâng lên. Ví dụ $2^3\equiv1\pmod7$.

## Luyện thêm

T17: 26, 30, 33. T18: 26, 31. T19: 26, 30, 31, 33. T20: 24, 34, 40. `raw/TSA/Chuyên đề 8 - Số học 1.pdf` có 12 câu theo dạng. Sách "Bổ trợ tư duy" có nhiều câu suy luận nhưng đáp án không nằm trong sách.

Liên quan: [Tổ hợp, xác suất, thống kê](toan-to-hop-xac-suat.md), [Dãy số, cấp số, giới hạn](toan-day-so-gioi-han.md).
