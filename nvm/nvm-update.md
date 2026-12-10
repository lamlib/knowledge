# Hướng dẫn cập nhật nvm (Node Version Manager)

Cách cập nhật phụ thuộc vào bản nvm đang dùng:

- **Windows:** dùng [nvm-windows](https://github.com/coreybutler/nvm-windows)
- **Linux / macOS:** dùng [nvm-sh/nvm](https://github.com/nvm-sh/nvm)

Hai bản này là hai dự án khác nhau.

## 1. Kiểm tra phiên bản hiện tại

```bash
nvm --version     # Linux / macOS
nvm version       # Windows (nvm-windows)
```

## 2. Cập nhật trên Windows (nvm-windows)

nvm-windows không có lệnh tự cập nhật.

1. Vào <https://github.com/coreybutler/nvm-windows/releases>.
2. Tải file `nvm-setup.exe` của bản mới nhất.
3. Chạy file vừa tải. Installer sẽ cài đè lên bản cũ, các phiên bản Node đã cài vẫn được giữ nguyên.
4. Mở terminal mới và kiểm tra lại:

```powershell
nvm version
```

### Cách khác (nếu máy có sẵn)

```powershell
winget upgrade CoreyButler.NVMforWindows
choco upgrade nvm
```

> Lưu ý: nếu máy báo `'winget' is not recognized`, nghĩa là chưa có winget. Hãy dùng cách tải installer ở trên.

## 3. Cập nhật trên Linux / macOS (nvm-sh)

Chạy lại script cài đặt với số phiên bản mới nhất, script sẽ tự cập nhật:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Sau đó tải lại shell và kiểm tra:

```bash
source ~/.bashrc    # hoặc source ~/.zshrc
nvm --version
```

> Nên xem số phiên bản mới nhất tại <https://github.com/nvm-sh/nvm/releases> và thay vào `v0.40.1` trong lệnh trên.

### Nếu cài bằng Homebrew (macOS)

```bash
brew upgrade nvm
```

## 4. Cập nhật nvm khác với cập nhật Node

Cập nhật nvm **không** làm đổi phiên bản Node. Muốn nâng Node lên bản LTS mới:

```bash
nvm install --lts
nvm use --lts
nvm alias default lts/*     # Linux / macOS: đặt mặc định
```

Trên Windows, `nvm use <version>` là đủ để phiên bản đó được giữ lại.

### Chuyển global package sang bản Node mới (Linux / macOS)

```bash
nvm install --lts --reinstall-packages-from=current
```

## 5. Xử lý sự cố thường gặp

| Vấn đề | Cách xử lý |
|---|---|
| `nvm: command not found` sau khi cập nhật | Mở terminal mới, hoặc `source ~/.bashrc` / `source ~/.zshrc`. Kiểm tra file đó có dòng `export NVM_DIR=...` |
| `nvm` không nhận trên Windows | Mở lại terminal, hoặc kiểm tra biến môi trường `NVM_HOME` và `NVM_SYMLINK` |
| Lệnh `node` không đổi sau `nvm use` (Windows) | Chạy terminal bằng quyền Administrator |
| Xung đột với Node cài trực tiếp | Gỡ Node cài từ installer, để nvm quản lý hoàn toàn |
