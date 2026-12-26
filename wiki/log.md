---
title: Nhật ký
type: nguon
updated: 2026-12-26
sources: []
---

# Nhật ký

Chỉ ghi thêm vào cuối, không sửa mục cũ. Danh sách trang ở [Mục lục](index.md).

## [2026-12-26] setup — Khởi tạo wiki

- Tạo quy tắc vận hành `CLAUDE.md`, cấu trúc thư mục và 32 trang wiki.
- Tải 4 văn bản về `raw/official/`: quy chế thi 2023, đề án TSA 2025, thông tin tuyển sinh 2026, thông cáo quy đổi điểm 2026.

## [2026-12-26] ingest — Bốn đề Bedu T17–T20

- Đọc toàn bộ 160 câu từ ảnh trang, phân loại theo mảng, lập [Bản đồ kiến thức Toán](toan/toan-ban-do.md) và 10 trang dạng bài.
- Đề không có đáp án. Claude giải hai lượt, ghi ở [Đáp án 4 đề Bedu](dap-an/dap-an-bedu.md). Nghi lỗi: T20.35, T20.38 ý 2.

## [2026-12-26] ingest — Đề tổng hợp 100 câu

- Lập [Tư duy Đọc hiểu](doc-hieu/doc-hieu.md), [Tư duy Khoa học](khoa-hoc/khoa-hoc.md), [Đáp án đề tổng hợp](dap-an/dap-an-tong-hop.md).
- Nghi lỗi hoặc thiếu dữ liệu: TH-T.27, TH-K.7, TH-K.13, TH-K.26. Chưa chắc: TH-K.18, 37, 39.

## [2026-12-26] ingest — Q200, Bổ trợ tư duy, các chuyên đề (một phần)

- Mới đọc phần đầu của phần lớn file chuyên đề. 9 file bài tự luyện chưa mở. Mức đọc từng file ở [Danh mục tài liệu đang có](nguon/nguon-tai-lieu.md).
- Ghi 5 chỗ nguồn nói khác nhau về kỳ thi vào [Chỗ các nguồn nói khác nhau](nguon/mau-thuan-nguon.md).

## [2026-12-26] lint — Kiểm tra lần đầu

- 32 trang, không có liên kết hỏng, không có trang mồ côi, đường dẫn `raw/` đều đúng.
- Phát hiện các trang wiki trích 20 câu của đề chẩn đoán và 67 câu của T17–T20 kèm đáp án. Đã đổi thứ tự tuần 1 trong [Lộ trình ôn thi](on-luyen/lo-trinh.md) và liệt kê câu đã lộ ở [Đáp án 4 đề Bedu](dap-an/dap-an-bedu.md).

## [2026-12-26] query — Việc còn chờ

- Bố và Jo điền [Hồ sơ ôn thi của Jo](jo/jo-ho-so.md): lớp, đợt thi, ngành mong muốn.
- Bổ sung đề Khoa học, bài đọc hiểu, Cẩm nang thi của trường.
- Jo làm đề chẩn đoán trong tuần 28/12–3/1.

## [2026-12-26] query — Jo thi đợt 1, nhắm IoT, Cơ điện tử, bán dẫn

- Bố cho biết: Jo lớp 12, đã đăng ký đợt 1 năm 2027, nhắm IoT, Cơ điện tử hoặc vật liệu bán dẫn.
- Viết lại [Lộ trình ôn thi](on-luyen/lo-trinh.md) thành kế hoạch 20 ngày (27/12–15/1), thay kế hoạch 12 tuần cho đợt 2.
- Thêm điểm chuẩn ba ngành và phương án dự phòng vào [Điểm chuẩn 2026 và đặt mục tiêu](ky-thi/diem-chuan-muc-tieu.md). Đặt mục tiêu 77.
- Sửa thông tin cũ: danh sách phương thức 2027 không còn xét tuyển tài năng theo hồ sơ năng lực, nên bỏ mục "mốc 60 điểm".
- Chờ xác nhận: "vật liệu bán dẫn" có phải là MS2 không, lịch kiểm tra học kỳ, chứng chỉ tiếng Anh.

## [2026-12-26] query — Xác nhận ngành, thời gian ôn, IELTS

- Bố xác nhận: bán dẫn là MS2, không vướng kiểm tra học kỳ, ôn 2 giờ mỗi tối, Jo có IELTS 6.0.
- Thêm mục giá trị của IELTS 6.0 vào [Điểm chuẩn 2026 và đặt mục tiêu](ky-thi/diem-chuan-muc-tieu.md). Điểm thưởng 2027 giảm mạnh so với 2026, mục tiêu giữ 77.
- Chỉnh [Lộ trình ôn thi](on-luyen/lo-trinh.md) cho vừa 2 giờ mỗi tối: chuyển hình không gian sang 2/1, bỏ phần phụ ngày 13/1.

## [2026-12-26] lint — Sửa tên thành Jo

- Bố báo gõ nhầm tên con, tên đúng là **Jo**. Sửa trong toàn bộ wiki và `CLAUDE.md`, kể cả các mục nhật ký cũ để liên kết không hỏng.
- Đổi thư mục và tên trang: `wiki/jo/`, [Hồ sơ ôn thi của Jo](jo/jo-ho-so.md), [Kết quả các lần làm đề](jo/jo-ket-qua.md), [Sổ lỗi của Jo](jo/jo-so-loi.md).

## [2026-12-26] lint — Đổi liên kết sang Markdown chuẩn

- Liên kết dạng hai ngoặc vuông của Obsidian không bấm được trên GitHub. Đổi toàn bộ sang link Markdown với đường dẫn tương đối, sửa quy ước trong `CLAUDE.md`.
- Gia đình chỉ xem trên GitHub. Đổi 67 khối lời giải, đáp án sang dạng bấm để mở, vì kiểu cũ của Obsidian để lộ đáp án trên web. Đổi khung lưu ý và khung ví dụ sang cú pháp GitHub hỗ trợ, sửa các công thức không hiện được. Đã hiển thị thử 921 công thức, đều đúng.
