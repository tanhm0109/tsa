---
title: Tư duy giải bài TSA
type: tu-duy
updated: 2026-12-26
sources:
  - raw/TSA/Đề TSA 17.pdf
  - raw/TSA/Đề TSA 18.pdf
  - raw/TSA/TSA20.pdf
  - raw/TSA/[Lần 2] BỔ TRỢ TƯ DUY.pdf
---

# Tư duy giải bài TSA

Quy trình chung cho mọi câu Toán, và 8 công cụ dùng được cho nhiều dạng.

## Quy trình 4 bước

1. **Đọc câu hỏi cuối trước.** Đề hỏi giá trị $m$, số giá trị $m$, hay tổng các $m$? Đề hỏi $P$ hay $72P$?
2. **Gạch điều kiện.** Nguyên hay thực, dương hay không âm, khoảng mở hay đóng, phân biệt hay không.
3. **Gọi tên dạng bài.** Trong 15 giây không gọi được tên thì thử công cụ 1 hoặc 2 bên dưới. Quá 2 phút vẫn chưa có hướng thì đánh dấu và đi tiếp.
4. **Kiểm tra 10 giây.** Thay ngược, thử giá trị biên, hoặc xem độ lớn có hợp lý không.

## Tám công cụ

### 1. Thử với số nhỏ
Dùng khi có $n$ tổng quát, định nghĩa mới, hoặc số khổng lồ.

T20.33: $u_1=-2$, $u_{n+1}=-2-\dfrac{1}{u_n}$. Tính vài số hạng: $-2,\ -\dfrac32,\ -\dfrac43,\ -\dfrac54$. Thấy ngay $u_n=-\dfrac{n+1}{n}$, nên $-u_{2025}=\dfrac{2026}{2025}$ có phần nguyên là 1.

### 2. Đặc biệt hoá
Khi kết quả không phụ thuộc trường hợp cụ thể, chọn trường hợp dễ nhất: cạnh $a=1$, tam giác đều, hàm $f$ là hằng số.

T18.12: $f$ chẵn, $\displaystyle\int_{-1}^{1}\frac{f(x)}{2^x+1}dx=2$. Chọn $f=c$. Vì $\dfrac{1}{2^x+1}+\dfrac{1}{2^{-x}+1}=1$ nên tích phân bằng $c$, suy ra $c=2$ và $\displaystyle\int_0^1 f\thinspace dx=2$.

> [!WARNING]
> **Chỉ dùng để tìm đáp án trắc nghiệm**
>
> Với câu Đúng/Sai dạng "luôn đúng với mọi…", một ví dụ đúng không chứng minh được gì. Một ví dụ sai thì đủ để bác bỏ.

### 3. Thử ngược phương án
Hữu ích với phương trình, tham số, kéo thả. Thử giá trị ở giữa trước để loại nhanh hai phía.

### 4. Đổi góc nhìn sang phần bù
Gặp "ít nhất một", "không cạnh nhau" thì đếm phần ngược lại, hoặc xếp nhóm kia trước rồi chèn. Xem [Tổ hợp, xác suất, thống kê](../toan/toan-to-hop-xac-suat.md).

### 5. Tìm đại lượng không đổi
BT.5: 118 viên bi, mỗi lượt lấy 1–5 viên, ai lấy viên cuối thì thắng. Sau mỗi cặp lượt luôn có thể lấy đủ 6 viên. $118=6\cdot19+4$ nên lượt đầu lấy **4** viên.

### 6. Tìm chu kỳ và đối xứng
Chữ số tận cùng có chu kỳ 4, tích phân hàm lẻ trên đoạn đối xứng bằng 0, tổng các vectơ đối xứng quy về trung điểm.

### 7. Vẽ và dịch sang hình học
Biểu thức $(x-a)^2+(y-b)^2$ là khoảng cách. Tổng hai căn là độ dài đường gấp khúc. Đường ngắn nhất trên mặt hộp là đoạn thẳng sau khi **trải phẳng**.

T18.33: hình lập phương cạnh 2, hai con nhện ở hai đỉnh đối nhau. Trải hai mặt kề thành hình chữ nhật $2\times4$, quãng đường là $\sqrt{4+16}=2\sqrt5$.

### 8. Kiểm tra bằng máy tính cầm tay
Tính giới hạn bằng cách thay số gần điểm cần xét, kiểm tra nguyên hàm bằng đạo hàm tại một điểm, dùng TABLE để dò nghiệm. Nên dùng để **xác nhận**, không để thay cho lập luận ở câu Đúng/Sai.

## Khi bí

Hỏi lần lượt: (1) Dữ kiện nào chưa dùng tới? (2) Bài dễ hơn cùng kiểu là bài nào? (3) Nếu biết thêm điều gì thì giải được ngay, và điều đó có suy ra được không? Câu hỏi đầu tiên thường hiệu quả nhất, vì đề ít khi cho dữ kiện thừa.

Xem tiếp: [Bẫy thường gặp](bay-thuong-gap.md), [Phong cách ra đề TSA](phong-cach-ra-de.md), [Chiến thuật phòng thi](../on-luyen/chien-thuat-phong-thi.md).
