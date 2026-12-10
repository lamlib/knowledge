# Hướng dẫn sử dụng nvm (Node Version Manager)

`nvm` cho phép cài và chuyển đổi nhiều phiên bản Node.js trên cùng một máy.

## 1. Cài đặt

### Linux / macOS ([nvm-sh/nvm](https://github.com/nvm-sh/nvm))

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Sau đó mở terminal mới (hoặc chạy `source ~/.bashrc` / `source ~/.zshrc`) rồi kiểm tra:

```bash
nvm --version
```

> Nên kiểm tra phiên bản mới nhất trên trang GitHub của nvm trước khi cài.

### Windows

Dùng [nvm-windows](https://github.com/coreybutler/nvm-windows): tải file `nvm-setup.exe` ở mục Releases.
Đây là dự án khác với nvm trên Linux/macOS, nhưng lệnh gần giống nhau.

## 2. Các lệnh hay dùng

| Mục đích | Lệnh |
|---|---|
| Cài bản LTS mới nhất | `nvm install --lts` |
| Cài phiên bản cụ thể | `nvm install 20` hoặc `nvm install 20.11.0` |
| Xem các bản đã cài | `nvm ls` |
| Xem các bản có thể cài | `nvm ls-remote` (Windows: `nvm list available`) |
| Chuyển phiên bản | `nvm use 20` |
| Đặt phiên bản mặc định | `nvm alias default 20` |
| Xem phiên bản đang dùng | `nvm current` hoặc `node -v` |
| Gỡ một phiên bản | `nvm uninstall 18` |

> Trên Windows không có `nvm alias default`; chỉ cần `nvm use <version>` là phiên bản đó được giữ lại.

## 3. Dùng theo từng project với `.nvmrc`

Trong thư mục gốc của project, tạo file `.nvmrc`:

```bash
echo "20" > .nvmrc
```

Mỗi lần vào project, chạy:

```bash
nvm use        # đọc phiên bản từ .nvmrc
nvm install    # cài luôn nếu chưa có
```

Muốn tự động chuyển phiên bản khi `cd` vào thư mục, thêm hook vào `~/.zshrc` hoặc `~/.bashrc`.
Xem mục "Deeper Shell Integration" trong README của nvm.

## 4. Lưu ý

- Mỗi phiên bản Node có thư mục global package riêng, nên `npm i -g` ở bản này sẽ không có ở bản khác.
- Nếu gõ `nvm` báo `command not found`, thường là do shell chưa load nvm. Kiểm tra `~/.bashrc` hoặc `~/.zshrc` đã có các dòng `export NVM_DIR=...` chưa.
- Nên gỡ Node cài trực tiếp từ installer trước, để tránh xung đột `PATH`.
