# Repo rules

## Rules

- Đổi chữ ký IPC thì sửa đồng thời `electron/main.ts`, `electron/preload.ts`, `src/types.ts`.
- Giữ IPC an toàn và kiểm tra mọi đầu vào từ renderer.
- Không đổi kiến trúc mà không ghi vào `decisions/`.
- Trước khi xong việc: `npx tsc --noEmit` và các lệnh build; cập nhật `handoff/latest.md`.

## Special handling

- Bản nháp, review, báo cáo gỡ lỗi để trong `outputs/`.
- App đọc file xác thực của CLI khác: không ghi nội dung token ra log, file hay dữ liệu đồng bộ.

## Exceptions

N/A: chưa có ngoại lệ.
