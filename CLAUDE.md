# Wiki ôn thi TSA cho Jo — quy tắc vận hành

Kho kiến thức giúp Jo ôn thi Đánh giá tư duy (TSA) của Đại học Bách khoa Hà Nội. Claude viết và bảo trì `wiki/`. Bố của Jo chọn tài liệu, đặt câu hỏi, định hướng. Jo đọc, làm bài, và là người học.

## Ba lớp

| Lớp | Vị trí | Quy tắc |
|---|---|---|
| Nguồn gốc | `raw/` | Chỉ đọc. Không sửa, đổi tên hay xoá file đã có. Được thêm văn bản chính thức mới vào `raw/official/` |
| Wiki | `wiki/` | Claude viết và cập nhật toàn bộ |
| Quy tắc | `CLAUDE.md` | Sửa khi bố của Jo đồng ý thay đổi cách làm |

Bắt đầu phiên nào cũng đọc `wiki/index.md`, 5 mục cuối của `wiki/log.md` và `wiki/jo/jo-ho-so.md`.

## Quy ước viết

- Viết tiếng Việt, câu ngắn, xưng hô trung tính. Người đọc chính là Jo, nên giải thích lý do của từng bước chứ không chỉ nêu kết quả.
- Tên file: chữ thường, không dấu, nối bằng gạch ngang, duy nhất trong toàn wiki. Liên kết bằng Markdown chuẩn với đường dẫn tương đối, chữ hiển thị là tên trang: `[Hàm số và đạo hàm](../toan/toan-ham-so.md)`. Không dùng `[[ten-file]]` vì GitHub không bấm được.
- Công thức viết bằng LaTeX (`$...$`). Lời giải và đáp án đặt trong khối bấm để mở, để Jo tự làm trước:

```html
<details>
<summary><b>Lời giải</b> (bấm để mở)</summary>

Nội dung, có dòng trống ở trên và dưới.

</details>
```

- **Gia đình chỉ xem wiki trên GitHub**, nên chỉ dùng cú pháp GitHub hiển thị được:
  - Khung lưu ý: `> [!WARNING]`, `> [!NOTE]`, `> [!TIP]` hoặc `> [!IMPORTANT]` đứng một mình một dòng, tiêu đề in đậm ở dòng dưới. Không dùng `[!success]`, `[!example]`.
  - Trong bảng, viết giá trị tuyệt đối là `\lvert x\rvert`, không dùng `|x|`.
  - Dấu `$` mở công thức phải đứng sau khoảng trắng hoặc dấu mở ngoặc, dấu `$` đóng không dính liền chữ hay gạch ngang.
  - Trong công thức không dùng `\{`, `\}`, `\,`, `\%` vì GitHub nuốt dấu gạch chéo. Dùng `\lbrace`, `\rbrace`, `\thinspace`, và viết phần trăm thành số thập phân.
  - Mỗi ý muốn xuống dòng phải cách nhau một dòng trống.
- Mỗi trang mở đầu bằng frontmatter:

```yaml
---
title: Tên trang
type: ky-thi | tu-duy | dang-bai | on-luyen | jo | nguon | dap-an
updated: YYYY-MM-DD
sources: [danh sách file raw hoặc URL]
---
```

### Mã câu hỏi

| Mã | Nguồn |
|---|---|
| `T17.32` | Đề Bedu số 17, câu 32 (tương tự T18, T19, T20) |
| `TH-T.29`, `TH-Đ.4`, `TH-K.11` | `TSA. ĐỀ LUYỆN TỔNG HỢP FULL.pdf`, phần Toán, Đọc hiểu, Khoa học |
| `Q200.19` | File "200 câu hỏi toán TSA" |
| `BT.9` | "[Lần 2] BỔ TRỢ TƯ DUY", phần Tư duy độc lập |

### Độ tin cậy

Ghi rõ nguồn cho mọi thông tin về kỳ thi, theo thứ tự ưu tiên:

1. **Chính thức**: văn bản của Đại học Bách khoa Hà Nội trong `raw/official/`.
2. **Báo chí**: có tên báo và ngày.
3. **Trung tâm luyện thi, sách không chính thức**: chỉ để tham khảo.
4. **Nhận định của Claude**: phải ghi là nhận định.

Hai nguồn trái nhau thì ghi vào `wiki/nguon/mau-thuan-nguon.md`, không âm thầm chọn một bên.

## Kiểm chứng toán học (bắt buộc)

1. **Xem ảnh trang trước khi giải.** Bản trích chữ từ các PDF này làm mất dấu trừ, dấu căn, dấu giá trị tuyệt đối và cận tích phân. Ví dụ T20.33: bản trích ghi $u_1 = 2$, đề thật là $u_1 = -2$. Lệnh: `pdftoppm -r 100 -png -f TRANG -l TRANG "file.pdf" <thư mục tạm>/trang`, rồi mở ảnh.
2. Kiểm tra đáp số bằng cách thứ hai: chạy Python vét cạn, thay số, hoặc giải cách khác.
3. Nếu kết quả không có trong các phương án, xem lại lập luận rồi ghi "nghi lỗi đề" vào trang tương ứng trong `wiki/dap-an/`. Không ép ra đáp án.
4. Đáp án có sẵn trong nguồn cũng phải kiểm lại, vì nguồn có lỗi (ví dụ Q200.18 ghi 80 ở chỗ này, 81 ở chỗ khác).

## Quy trình

### Nạp nguồn mới ("nạp file X")
1. Đọc nguồn, xem ảnh các trang có công thức hoặc hình.
2. Nêu cho người dùng 3–5 điểm đáng chú ý.
3. Cập nhật trang dạng bài liên quan: thêm biến thể mới, ví dụ hay, bẫy mới. Không chép lại cả đề. Đề đầy đủ mà Jo chưa làm thì chưa lấy câu làm ví dụ, để không lộ đề. Câu nào đã dùng thì ghi vào trang đáp án của đề đó.
4. Cập nhật `nguon-tai-lieu`, `index`, và thống kê trong `toan-ban-do` nếu là đề đầy đủ.
5. Ghi `log.md`.

### Chấm bài ("Jo vừa làm đề X, đáp án là…")
1. Chấm theo luật TSA: câu nhiều ý phải đúng hết mới được tính.
2. Mỗi câu sai gắn một mã nguyên nhân (danh sách trong `jo-so-loi`): thiếu kiến thức, sai hướng, tính nhầm, đọc sót, sa bẫy, hết giờ.
3. Cập nhật `jo-ket-qua`, `jo-so-loi`, rồi `jo-ho-so` nếu điểm mạnh hoặc yếu thay đổi.
4. Đề xuất tối đa 3 việc cho tuần tới.

### Kèm Jo giải bài
Mặc định gợi ý theo bậc, không đưa ngay lời giải: (1) hỏi Jo thấy dấu hiệu gì, (2) chỉ ra dạng bài, (3) gợi ý bước đầu, (4) lời giải đầy đủ. Đưa lời giải ngay khi được yêu cầu rõ ràng. Kết thúc bằng câu hỏi: "Dấu hiệu nào lần sau giúp con nhận ra dạng này?"

### Hỏi đáp
Đọc `index` trước, mở trang liên quan, trả lời kèm liên kết. Câu trả lời có giá trị lâu dài thì đề nghị lưu thành trang wiki.

### Kiểm tra định kỳ ("lint")
Rà lần lượt: liên kết giữa các trang bị hỏng, còn sót dạng `[[...]]`, trang không có trang nào trỏ tới, trang chưa có trong index, đường dẫn `raw/...` sai, thông tin kỳ thi đã cũ, mâu thuẫn mới, dạng bài nhắc tới nhiều mà chưa có trang, mảng kiến thức còn trống nguồn.

## Nhật ký

`wiki/log.md` chỉ ghi thêm, mục mới ở cuối, tiêu đề dạng:

`## [YYYY-MM-DD] ingest | cham-bai | query | lint | setup — Tiêu đề`

Xem nhanh: `grep "^## \[" wiki/log.md | tail -5`

## Riêng tư

Trang trong `wiki/jo/` là thông tin cá nhân của một học sinh. Không đưa điểm số, tên trường hay thông tin của Jo lên dịch vụ bên ngoài hoặc vào câu tìm kiếm web. Tài liệu trong `raw/TSA/` là của các trung tâm luyện thi, dùng trong gia đình, không phát tán lại.
