# Hướng dẫn cài đặt và cấu hình Git

## 1. Cài đặt Git

### Windows

Cách 1: tải installer tại <https://git-scm.com/download/win>, chạy file `.exe` và để các tùy chọn mặc định (hoặc chọn VSCode làm editor mặc định nếu được hỏi).

Cách 2: dùng `winget`:

```powershell
winget install --id Git.Git -e --source winget
```

### macOS

```bash
# Cách 1: Homebrew
brew install git

# Cách 2: Xcode Command Line Tools
xcode-select --install
```

### Linux

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install git -y

# Fedora
sudo dnf install git -y

# Arch
sudo pacman -S git
```

### Kiểm tra sau khi cài

```bash
git --version
```

## 2. Thông tin cơ bản (bắt buộc)

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"
```

## 3. Các cấu hình nên có

```bash
# Nhánh mặc định khi git init
git config --global init.defaultBranch main

# Editor mặc định (ví dụ VSCode)
git config --global core.editor "code --wait"

# Pull dùng rebase thay vì merge (tránh commit merge thừa)
git config --global pull.rebase true

# Tự tạo upstream khi push nhánh mới
git config --global push.autoSetupRemote true

# Xử lý xuống dòng: Windows dùng true, Linux/macOS dùng input
git config --global core.autocrlf true     # Windows
git config --global core.autocrlf input    # Linux / macOS

# Lưu credential
git config --global credential.helper store   # Linux (lưu plain text)
git config --global credential.helper manager # Windows (Git Credential Manager)
```

## 4. Alias cho lệnh ngắn gọn

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --decorate --all"
```

Sau đó gõ `git st`, `git lg`... để dùng.

## 5. Xem và sửa cấu hình

```bash
git config --list --show-origin         # xem tất cả và nguồn của từng dòng
git config --global --edit              # mở file cấu hình global để sửa tay
git config user.name                    # xem một giá trị
git config --global --unset user.name   # xóa một giá trị
```

## 6. Ba cấp độ cấu hình

| Cấp | Cờ | File | Phạm vi |
|---|---|---|---|
| System | `--system` | `/etc/gitconfig` | Mọi user trên máy |
| Global | `--global` | `~/.gitconfig` | User hiện tại |
| Local | (mặc định) | `.git/config` | Chỉ repo hiện tại |

Cấp sau ghi đè cấp trước. Ví dụ muốn dùng email công ty cho một repo riêng, chạy trong repo đó (không có `--global`):

```bash
git config user.email "ban@congty.com"
```

## 7. Kết nối GitHub bằng SSH (khuyên dùng)

```bash
ssh-keygen -t ed25519 -C "email@example.com"
cat ~/.ssh/id_ed25519.pub     # copy nội dung này
```

Dán vào GitHub, mục **Settings → SSH and GPG keys → New SSH key**, rồi kiểm tra:

```bash
ssh -T git@github.com
```

Nếu dùng HTTPS thay SSH, GitHub yêu cầu Personal Access Token thay cho mật khẩu.
