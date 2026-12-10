# Hướng dẫn cài đặt và sử dụng Python

Tài liệu này viết cho Windows (có ghi chú cho macOS và Linux).

## 1. Cài đặt

### Windows

1. Vào <https://www.python.org/downloads/windows/> và tải bản installer 64-bit của phiên bản ổn định mới nhất.
2. Chạy file `.exe`. **Tích vào ô "Add python.exe to PATH"** ở màn hình đầu tiên, rồi chọn **Install Now**.
3. Mở terminal **mới** (PowerShell hoặc CMD) và kiểm tra:

```powershell
python --version
pip --version
```

Nếu quên tích ô PATH, chạy lại installer, chọn **Modify** rồi bật "Add Python to environment variables". Hoặc gỡ ra cài lại.

> Máy bạn chưa có `winget`, nên tải installer từ python.org là cách đơn giản nhất.

### Lệnh `py` (Python Launcher cho Windows)

Installer cài kèm lệnh `py`, hữu ích khi có nhiều phiên bản Python:

```powershell
py --version          # bản mặc định
py -3.12 --version    # chỉ định bản 3.12 (nếu đã cài)
py -0                 # liệt kê các bản đã cài
```

### macOS

```bash
brew install python
python3 --version
```

Hoặc tải installer từ python.org.

### Linux

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install python3 python3-pip python3-venv -y

# Fedora
sudo dnf install python3 python3-pip -y
```

Trên macOS và Linux, dùng `python3` và `pip3`.

## 2. Lỗi thường gặp khi cài trên Windows

| Hiện tượng | Cách xử lý |
|---|---|
| Gõ `python` mở Microsoft Store | Vào **Settings → Apps → Advanced app settings → App execution aliases**, tắt hai mục `python.exe` và `python3.exe` của App Installer |
| `'python' is not recognized` | Python chưa vào PATH. Chạy lại installer, chọn Modify và bật "Add Python to environment variables", rồi mở terminal mới |
| `pip` không nhận | Dùng `python -m pip ...` thay cho `pip ...` |
| Cài xong nhưng terminal vẫn báo lỗi | Đóng hẳn terminal và mở cửa sổ mới (PATH chỉ được nạp khi mở mới) |

## 3. Chạy code Python

### Chế độ tương tác (REPL)

```powershell
python
>>> print("Xin chào")
>>> 2 + 3
>>> exit()
```

### Chạy file script

Tạo file `hello.py`:

```python
name = input("Tên bạn là gì? ")
print(f"Xin chào, {name}!")
```

Chạy:

```powershell
python hello.py
```

### Chạy nhanh một dòng

```powershell
python -c "print(1 + 1)"
```

## 4. Cú pháp cơ bản

```python
# Biến và kiểu dữ liệu
age = 25
price = 9.99
name = "Nhật"
is_active = True

# List, dict, tuple, set
fruits = ["táo", "cam", "xoài"]
user = {"name": "Nhật", "age": 25}
point = (10, 20)
unique = {1, 2, 3}

# Điều kiện
if age >= 18:
    print("Người lớn")
elif age >= 13:
    print("Thiếu niên")
else:
    print("Trẻ em")

# Vòng lặp
for fruit in fruits:
    print(fruit)

for i in range(5):       # 0 đến 4
    print(i)

# Hàm
def add(a, b=0):
    return a + b

print(add(2, 3))

# List comprehension
squares = [x * x for x in range(5)]

# Xử lý lỗi
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Không chia được cho 0")

# Đọc và ghi file
with open("data.txt", "w", encoding="utf-8") as f:
    f.write("Xin chào")

with open("data.txt", "r", encoding="utf-8") as f:
    print(f.read())
```

Khác với JavaScript, Python **dùng thụt lề (indent) thay cho dấu `{}`** để chia khối code.

## 5. pip: quản lý thư viện

```powershell
python -m pip install requests              # cài
python -m pip install requests==2.32.3      # cài bản cụ thể
python -m pip install --upgrade requests    # nâng cấp
python -m pip uninstall requests            # gỡ
python -m pip list                          # xem đã cài
python -m pip show requests                 # thông tin một gói
python -m pip install --upgrade pip         # nâng cấp pip
```

Lưu và cài lại danh sách thư viện:

```powershell
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

## 6. Môi trường ảo (virtual environment)

Mỗi dự án nên có môi trường ảo riêng, để thư viện của dự án này không lẫn với dự án khác. Cách này tương tự `node_modules` trong Node.js.

```powershell
# Tạo môi trường ảo tên .venv trong thư mục dự án
python -m venv .venv

# Kích hoạt
.venv\Scripts\Activate.ps1     # PowerShell
.venv\Scripts\activate.bat     # CMD
source .venv/bin/activate      # macOS / Linux

# Sau khi kích hoạt, prompt có dạng (.venv) ...
python -m pip install requests

# Thoát
deactivate
```

Nếu PowerShell báo không cho chạy script (`running scripts is disabled`), chạy lệnh sau một lần rồi thử lại:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Nhớ thêm `.venv/` vào file `.gitignore` để không đẩy lên Git.

## 7. Ví dụ nhỏ: gọi API

```powershell
python -m pip install requests
```

```python
import requests

response = requests.get("https://api.github.com/users/octocat")
data = response.json()
print(data["name"], data["public_repos"])
```

## 8. Dùng với VSCode

1. Cài extension **Python** của Microsoft (và **Pylance** nếu chưa tự cài kèm).
2. Mở thư mục dự án, nhấn `Ctrl+Shift+P`, chọn **Python: Select Interpreter**, rồi chọn `.venv` của dự án.
3. Chạy file bằng nút ▶ ở góc trên bên phải, hoặc bằng `python ten_file.py` trong terminal.
4. Debug: đặt breakpoint, nhấn `F5` và chọn "Python File".

## 9. Quản lý nhiều phiên bản Python (tùy chọn)

| Công cụ | Ghi chú |
|---|---|
| `py` launcher | Có sẵn trên Windows, đủ dùng cho hầu hết trường hợp |
| [uv](https://docs.astral.sh/uv/) | Công cụ nhanh, gộp quản lý phiên bản Python, venv và thư viện |
| [pyenv-win](https://github.com/pyenv-win/pyenv-win) | Tương tự `nvm` của Node.js, dành cho Python trên Windows |
| pyenv | Tương tự trên macOS / Linux |

## 10. So sánh nhanh với Node.js

| Node.js | Python |
|---|---|
| `node file.js` | `python file.py` |
| `npm install pkg` | `python -m pip install pkg` |
| `package.json` | `requirements.txt` |
| `node_modules` | `.venv` (môi trường ảo) |
| `nvm` | `py` launcher / `pyenv` / `uv` |
| `npx` | `python -m module` |
