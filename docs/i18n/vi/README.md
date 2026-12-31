[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Trung tâm Ngữ cảnh

Một plugin gom nén ngữ cảnh, bộ nhớ và insight thành một gói cho DeepSeek Harness (DSH): cài một lần, JavaScript ESM thuần trên máy chủ không cần build, dữ liệu nằm trong SQLite cục bộ.

## Tính năng chính

- Bộ nhớ: tại turn/end mô hình hiện tại trích xuất ký ức có cấu trúc, vượt 5 tiêu chí chất lượng trước khi lưu vào SQLite
- Truy xuất: chấm điểm lai từ khóa + FTS5 trigram với mở rộng từ đồng nghĩa, trọng số phạm vi và suy giảm theo thời gian, tùy chọn thêm độ tương đồng vector; chèn vào bước sau dưới dạng «chỉ để tham khảo»
- Nén: dùng cơ chế nén gốc của DSH; với compactor: hub bọc summarize() và lưu tóm tắt thành ký ức có thể tìm kiếm
- Khôi phục: tìm toàn bộ nhật ký kể cả đoạn đã nén, khôi phục theo khoảng seq, theo tóm tắt hoặc unfold có thể đảo ngược tới N bước
- Insight & kiểm toán: chi phí token, mức nước, thành phần bộ nhớ, xóa mềm, chuỗi kiểm toán, xuất JSON, biểu đồ quan hệ và chỉ mục tin nhắn
- Ngân sách cứng: giới hạn 1200 token và 4000 ms mỗi lần truy xuất; bảng điều khiển 7 ngôn ngữ chuyển đổi tức thì

## Bắt đầu nhanh

Cài đặt (npm, gói slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Hoặc qua Marketplace → Add Index → Context Hub; cũng nhận thư mục cục bộ hoặc .tgz kèm phụ thuộc.
Tải lại sau khi sửa mã mà không cài lại: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Lệnh: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Yêu cầu hệ thống

DeepSeek Harness hỗ trợ gói; Node.js/npm để cài; vector cục bộ cần `cd embed && npm install --ignore-scripts`.

## Lưu ý

- `parameters` / `output.schema` trong ctx.tools.register phải là JSON Schema chuẩn (mảng `required: [...]`).
- Tài liệu đầy đủ và đặc tả có bằng tiếng Trung và tiếng Anh trong docs/ và docs/i18n/.

## Giấy phép & Ghi công

Xem LICENSE trong kho; phát hành trên npm với tên dsh-context-hub.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](../../../README.md)

