# E-NTU License Admin

Web quản lý key tĩnh cho Cloudflare Worker license server.

## Deploy GitHub Pages

1. Tạo repo GitHub mới, ví dụ: `entu-license-admin`.
2. Upload toàn bộ file trong thư mục này lên repo.
3. Vào `Settings` -> `Pages`.
4. Chọn `Deploy from a branch`.
5. Branch: `main`, folder: `/root`, rồi bấm `Save`.
6. Mở URL GitHub Pages được cấp.

## Cấu hình trên web

- `Worker API URL`: URL Worker Cloudflare, ví dụ `https://xxxx.workers.dev`.
- `Admin token`: đúng `ADMIN_TOKEN` đã đặt trong Cloudflare Worker.

Token chỉ lưu trong localStorage của trình duyệt đang dùng, không hard-code trong file HTML.

## Lưu ý bảo mật

Không upload các file sau lên GitHub public:

- `config.json`
- `secret.key`
- `license_keys.db`
- file `.exe`
- source tool Python nếu không muốn public
