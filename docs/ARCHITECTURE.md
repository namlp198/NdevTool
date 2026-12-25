# Architecture

## Context

App desktop cho một lập trình viên: chạy CLI của Claude Code, Antigravity, Codex như tiến trình con trong repo người dùng chọn, hiển thị hội thoại, đọc/ghi `handoff/latest.md` và đồng bộ dữ liệu lên thư mục cục bộ, Google Drive hoặc Git.

## Modules

| Module | Trách nhiệm | Thư mục |
| --- | --- | --- |
| Main process | cửa sổ, phím tắt, chạy engine, lưu cài đặt, đồng bộ cloud, xử lý IPC | `electron/main.ts` |
| Preload | context bridge giữa renderer và main | `electron/preload.ts` |
| Renderer | giao diện chính, cài đặt, handoff | `src/App.tsx`, `src/components` |
| Utils | ngụy trang chữ, mã hóa, ngôn ngữ, font | `src/utils` |

Renderer không dùng Node trực tiếp, chỉ đi qua preload.

## Folder structure

| Thư mục | Nội dung |
| --- | --- |
| `electron/` | main và preload |
| `src/` | giao diện React |
| `scripts/`, `deploy/` | đóng gói và cài đặt |
| `docs/`, `decisions/`, `tasks/`, `handoff/` | tài liệu và trạng thái công việc |

## Internal communication

Renderer và main trao đổi bằng IPC (`ipcMain.handle`/`on`): trạng thái cửa sổ, cài đặt, chọn file/thư mục, dữ liệu repo, quét và chạy engine, đồng bộ cloud. Engine là tiến trình con, đọc kết quả theo luồng stdout.
