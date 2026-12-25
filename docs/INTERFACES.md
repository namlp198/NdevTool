# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích |
| --- | --- | --- |
| CLI `claude`, Antigravity, `codex` | ra (tiến trình con) | chạy agent |
| File xác thực của các CLI trong thư mục home (`~/.claude`, `~/.gemini`, `~/.codex`) | đọc | phát hiện trạng thái đăng nhập, mức dùng |
| `api.anthropic.com/api/oauth/usage` | ra | đọc mức dùng gói Claude |
| Google Drive API và OAuth | ra | đồng bộ dữ liệu |
| `handoff/latest.md` trong repo người dùng | đọc/ghi | bàn giao phiên |

## Protocols

HTTPS tới Google và Anthropic; OAuth của Google trả về server HTTP tạm trên máy; stdin/stdout với CLI.

## Ports and addresses

- Vite khi phát triển: cổng 5173.
- OAuth callback: `http://127.0.0.1:<cổng ngẫu nhiên>/oauth2callback`.

## Data formats

- Cài đặt: `settings.json` trong thư mục dữ liệu của app; dữ liệu từng repo: file `.json`.
- File đồng bộ: `*.ndev.json`, có tùy chọn mã hóa AES-256-GCM.
