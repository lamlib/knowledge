# Hướng dẫn cài đặt và sử dụng Claude Code (Claude CLI) để lập trình

Claude Code là công cụ lập trình chạy trong terminal: đọc code của dự án, sửa file, chạy lệnh và làm việc với Git theo yêu cầu bằng ngôn ngữ tự nhiên.

Tài liệu chính thức: <https://code.claude.com/docs/en/quickstart>

## 1. Yêu cầu hệ thống

- **Hệ điều hành:** macOS 13.0+, Windows 10 (1809+) hoặc Windows Server 2019+, Ubuntu 20.04+, Debian 10+, Alpine Linux 3.19+
- **Phần cứng:** RAM từ 4 GB trở lên, CPU x64 hoặc ARM64
- **Mạng:** cần kết nối internet
- **Shell:** Bash, Zsh, PowerShell hoặc CMD
- **Tài khoản:** Pro, Max, Ultra, Team, Enterprise hoặc Claude Console (gói miễn phí của claude.ai không có Claude Code). Cũng có thể dùng qua Amazon Bedrock, Google Cloud hoặc Microsoft Foundry.
- **Git:** không bắt buộc, nhưng trên Windows nên cài [Git for Windows](https://git-scm.com/downloads/win) để Claude Code dùng được Bash tool. Nếu không có, nó dùng PowerShell.

> Cài bằng bản native không cần cài Node.js.

## 2. Cài đặt

### Cách khuyên dùng: Native installer

**macOS / Linux / WSL:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows PowerShell** (prompt có dạng `PS C:\...>`):

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows CMD** (prompt có dạng `C:\...>`, không có `PS`):

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> Lệnh cài không hiện tiến trình khi đang tải, cứ chờ đến khi xong. Không cần chạy bằng quyền Administrator.
> Nếu báo `The token '&&' is not a valid statement separator` nghĩa là bạn đang ở PowerShell nhưng chạy lệnh của CMD. Nếu báo `'irm' is not recognized` nghĩa là bạn đang ở CMD nhưng chạy lệnh của PowerShell.

### Các cách khác

| Cách | Lệnh |
|---|---|
| Homebrew (macOS) | `brew install --cask claude-code` |
| WinGet (Windows) | `winget install Anthropic.ClaudeCode` |
| npm (cần Node.js 22+) | `npm install -g @anthropic-ai/claude-code@latest` |
| apt / dnf / apk | Xem mục "Install with Linux package managers" trong tài liệu setup |

Lưu ý khi dùng npm: **không** dùng `sudo npm install -g`, vì dễ gây lỗi quyền và không tự cập nhật được.

### Cài phiên bản cụ thể hoặc kênh stable

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash -s stable
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.89
```

```powershell
# Windows PowerShell
& ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable
```

Kênh `stable` thường chậm hơn bản mới nhất khoảng một tuần và bỏ qua các bản có lỗi lớn.

## 3. Kiểm tra sau khi cài

Mở terminal **mới** rồi chạy:

```bash
claude --version
claude doctor
```

- `claude --version` in ra số phiên bản kèm `(Claude Code)` nếu cài đúng.
- `claude doctor` chẩn đoán cài đặt và cấu hình, không mở phiên làm việc.
- Nếu báo `claude` không được nhận diện, thư mục cài chưa nằm trong `PATH`. Xem mục "Troubleshoot installation" trong tài liệu chính thức.

## 4. Đăng nhập và bắt đầu

```bash
cd /duong-dan/toi/du-an
claude
```

Lần đầu chạy, Claude Code yêu cầu đăng nhập, bạn làm theo hướng dẫn trên trình duyệt. Nếu đã đặt biến môi trường `ANTHROPIC_API_KEY` và bạn đồng ý dùng key đó, bước đăng nhập sẽ được bỏ qua.

Đổi tài khoản hoặc đăng nhập lại: gõ `/login` trong phiên đang chạy.

## 5. Dùng cho công việc lập trình

Cứ mô tả bằng ngôn ngữ tự nhiên, Claude Code tự đọc file cần thiết.

**Tìm hiểu dự án**

```text
what does this project do?
explain the folder structure
where is the main entry point?
```

**Sửa lỗi và thêm tính năng**

```text
there's a bug where users can submit empty forms - fix it
add input validation to the user registration form
```

**Refactor, test, tài liệu, review**

```text
refactor the authentication module to use async/await
write unit tests for the calculator functions
update the README with installation instructions
review my changes and suggest improvements
```

**Làm việc với Git**

```text
what files have I changed?
commit my changes with a descriptive message
create a new branch called feature/quickstart
help me resolve merge conflicts
```

Mẹo viết yêu cầu:

- Cụ thể thay vì chung chung. Ví dụ không viết "fix the bug", hãy viết "fix the login bug where users see a blank screen after entering wrong credentials".
- Chia việc lớn thành từng bước đánh số.
- Cho Claude khám phá code trước (ví dụ `analyze the database schema`) rồi mới yêu cầu sửa.

## 6. Các lệnh cần nhớ

### Chạy từ terminal

| Lệnh | Tác dụng |
|---|---|
| `claude` | Mở chế độ tương tác |
| `claude "task"` | Mở chế độ tương tác với yêu cầu ban đầu, ví dụ `claude "fix the build error"` |
| `claude -p "query"` | Hỏi một lần rồi thoát, ví dụ `claude -p "explain this function"` |
| `claude -c` | Tiếp tục cuộc trò chuyện gần nhất trong thư mục hiện tại |
| `claude -r` | Chọn lại một cuộc trò chuyện cũ |
| `claude update` | Cập nhật ngay |
| `claude doctor` | Chẩn đoán cài đặt |

### Gõ trong phiên làm việc

| Lệnh | Tác dụng |
|---|---|
| `/help` | Xem các lệnh có sẵn |
| `/clear` | Bắt đầu cuộc trò chuyện mới (dùng `/resume` để quay lại cuộc cũ) |
| `/resume` | Tiếp tục một cuộc trò chuyện trước |
| `/login` | Đăng nhập lại hoặc đổi tài khoản |
| `/config` | Mở cấu hình (ví dụ kênh cập nhật) |
| `/exit` hoặc Ctrl+D hai lần | Thoát |

### Phím tắt

- `/` : xem danh sách lệnh và skill
- `Tab` : tự hoàn thành lệnh
- `↑` : lịch sử lệnh
- `Shift+Tab` : đổi chế độ quyền (permission mode), tức việc Claude được làm mà không cần hỏi bạn

## 7. Cập nhật

- **Bản native** tự cập nhật nền, có hiệu lực ở lần khởi động tiếp theo. Cập nhật ngay bằng `claude update`.
- **Homebrew:** `brew upgrade claude-code` (hoặc `claude-code@latest` nếu bạn cài cask đó)
- **WinGet:** `winget upgrade Anthropic.ClaudeCode`
- **npm:** `npm install -g @anthropic-ai/claude-code@latest` (tránh dùng `npm update -g`)

Chọn kênh cập nhật trong `~/.claude/settings.json`:

```json
{
  "autoUpdatesChannel": "stable"
}
```

Tắt tự cập nhật:

```json
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

## 8. Lưu ý riêng cho Windows

- Có thể chạy native trên Windows hoặc trong WSL. WSL 2 hỗ trợ sandboxing, native Windows thì không.
- Nếu đã cài Git for Windows mà Claude Code không tìm thấy Git Bash, đặt đường dẫn trong `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

## 9. Gỡ cài đặt

**Native, macOS / Linux / WSL:**

```bash
rm -f ~/.local/bin/claude
rm -rf ~/.local/share/claude
```

**Native, Windows PowerShell:**

```powershell
Remove-Item -Path "$env:USERPROFILE\.local\bin\claude.exe" -Force
Remove-Item -Path "$env:USERPROFILE\.local\share\claude" -Recurse -Force
```

**Các cách khác:**

```bash
brew uninstall --cask claude-code
winget uninstall Anthropic.ClaudeCode
npm uninstall -g @anthropic-ai/claude-code
```

Muốn xóa cả cấu hình, cài đặt và lịch sử phiên thì xóa thư mục `~/.claude` và file `~/.claude.json`. Thao tác này không hoàn tác được.

## 10. Tài liệu tham khảo

- Quickstart: <https://code.claude.com/docs/en/quickstart>
- Advanced setup: <https://code.claude.com/docs/en/setup>
- CLI reference: <https://code.claude.com/docs/en/cli-reference>
- Best practices: <https://code.claude.com/docs/en/best-practices>
