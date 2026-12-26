---
title: Bài toán thực tế
type: dang-bai
updated: 2026-12-26
sources:
  - raw/TSA/TSA. ĐỀ LUYỆN TỔNG HỢP FULL.pdf
  - raw/TSA/[Lần 2] BỔ TRỢ TƯ DUY.pdf
  - raw/TSA/TSA20.pdf
---

# Bài toán thực tế

Khó ở bước dịch lời văn thành phương trình, còn phần toán phía sau thường nhẹ. Tập thói quen: **đặt tên đại lượng, ghi đơn vị, viết một câu "cái gì bằng cái gì"**.

## Bốn bước dịch đề

1. Gạch bỏ phần kể chuyện, giữ số liệu và quan hệ.
2. Đặt ẩn cho đúng đại lượng được hỏi, trừ khi có ẩn khác gọn hơn.
3. Viết phương trình cân bằng.
4. Kiểm tra kết quả có hợp lý với đời thật không.

## Dạng 1: năng suất, vận tốc tương đối

**Mẹo:** coi cả quãng đường hoặc công việc là 1, làm việc với phần làm được trong một đơn vị thời gian.

> **Ví dụ BT.10**
>
> Chạy cùng chiều thang cuốn đang chạy mất 18 giây, chạy trên thang đứng yên mất 24 giây. Đứng yên trên thang chạy thì mất bao lâu?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$\frac1{18}-\frac1{24}=\frac1{72}$. **Đáp án: 72 giây.**

</details>

> **Ví dụ BT.9**
>
> Một người chạy dọc đường tàu: cứ 12 phút có tàu cùng chiều vượt qua, cứ 4 phút có tàu ngược chiều đi qua. Mấy phút có một tàu rời bến?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Gọi khoảng cách hai tàu liên tiếp là 1, vận tốc tàu $v$, người $u$. $v-u=\frac1{12}$, $v+u=\frac14$, nên $v=\frac16$. **Đáp án: 6 phút.**

</details>

> **Ví dụ TH-T.39**
>
> Hai cây nến dài bằng nhau, cháy hết trong 4 giờ và 6 giờ. Đốt cùng lúc, sau bao lâu phần còn lại của cây thứ hai gấp đôi cây thứ nhất?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$1-\frac t6=2\left(1-\frac t4\right)$ nên $\frac t3=1$. **Đáp án: 3 giờ.**

</details>

## Dạng 2: chu trình có nghỉ

> **Ví dụ TH-T.40**
>
> Đi bộ 5 km/h, cứ 4 km nghỉ một lần 10 phút, riêng lần thứ tư nghỉ 1 giờ. Đi từ 4 giờ đến 12 giờ thì được bao nhiêu km?

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Có 480 phút, 1 km hết 12 phút. Thử số lần nghỉ: 7 lần nghỉ hết $6\cdot10+60=120$ phút, còn 360 phút đi được 30 km. Lần nghỉ thứ 7 ở km 28, lần thứ 8 ở km 32, nên 30 khớp. **Đáp án: 30 km.**

Với bài có nghỉ, luôn kiểm tra ngược số lần nghỉ.

</details>

## Dạng 3: hỗn hợp, xác suất gộp

> **Ví dụ TH-T.29**
>
> $n$ bóng trắng hỏng 1%, 30 bóng vàng hỏng 2%. Xác suất mua được bóng tốt là 98,7%. Tìm $n$.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Tính theo bóng hỏng cho gọn: $0{,}01n+0{,}6=0{,}013(n+30)$, $0{,}003n=0{,}21$. **Đáp án: 70.**

</details>

## Dạng 4: tăng trưởng, phân rã, lãi kép

$A(1+r)^n$, $A\left(\frac12\right)^{t/T}$. Hỏi "sau ít nhất bao nhiêu kỳ" thì lấy logarit rồi **làm tròn lên**. Q200.1: lãi 0,5% một tháng, vượt gấp đôi sau **139** tháng vì $\frac{\ln2}{\ln1{,}005}\approx138{,}98$.

## Dạng 5: hình học trong đời sống

> **Ví dụ T20.32**
>
> Cột đèn đổ nghiêng $60^\circ$ so với mặt đất. Nắng tạo góc $45^\circ$ với mặt đất, bóng cột dài $4\sqrt2$ m và vuông góc với cột. Tính chiều dài cột.

<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

$O$ là chân cột, $T$ là đỉnh, $H$ là hình chiếu của $T$, $K$ là ngọn bóng. $OT=L$ thì $TH=\frac{L\sqrt3}2$, $OH=\frac L2$, $HK=TH$ (nắng $45^\circ$).

$OK\perp OT$ nên $OK\perp OH$: $HK^2=OH^2+OK^2$, tức $\frac{3L^2}4=\frac{L^2}4+32$. **Đáp án: 8 m.**

</details>

## Dạng 6: tối ưu

Lập hàm một biến, ghi rõ miền xác định của biến, xét đạo hàm **và** đầu mút. Nếu tổng không đổi hoặc tích không đổi thì dùng Cô-si.

TH-T.13: hộp đáy vuông không nắp, thể tích 4. Diện tích $x^2+\frac{16}x=x^2+\frac8x+\frac8x\ge12$, dấu bằng khi $x=2$, chiều cao **1 dm**.

## Luyện thêm

TH-T: 13, 19, 21, 22, 28, 29, 33, 36, 39, 40. Trong Q200: 11, 25, 31, 50, 100, 108, 145, 159, 167, 193.

Liên quan: [Số học và suy luận logic](toan-so-hoc-suy-luan.md), [Tư duy giải bài TSA](../tu-duy/tu-duy-giai.md), [Tư duy Khoa học](../khoa-hoc/khoa-hoc.md).
