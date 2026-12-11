# Kết nối SQL Server bằng VSCode (extension mssql)

Sau khi cài SQL Server, kết nối từ form "Connect to Database" của extension SQL Server (mssql) trong VSCode bằng Windows Authentication, hoặc bằng tài khoản `sa` nếu đã bật Mixed Mode.

## Cách 1: Windows Authentication (không cần mật khẩu)

Cách này chạy ngay nếu lúc cài bạn đã bấm **Add Current User** làm administrator.

| Ô | Điền |
|---|---|
| Profile Name | Tên tùy ý, ví dụ `Local SQL Server` |
| Server name | `localhost` (bản Developer) hoặc `localhost\SQLEXPRESS` (bản Express) |
| Port | Để `1433`. Nếu dùng tên instance như `\SQLEXPRESS` thì xóa trống ô Port |
| Trust server certificate | Tích chọn (cần cho máy local) |
| Authentication type | Đổi từ `SQL Login` sang **Integrated** (Windows Authentication) |
| Encrypt | Để `Mandatory` cũng được vì đã tích Trust server certificate |

Bấm **Test connection**, nếu báo thành công thì bấm **Connect**.

## Cách 2: SQL Login (tài khoản `sa`)

Giữ **Authentication type** là `SQL Login` và điền thêm:

- **User name:** `sa`
- **Password:** mật khẩu bạn đặt lúc cài
- Tích **Save Password** nếu không muốn nhập lại mỗi lần

Cách này chỉ dùng được khi lúc cài bạn chọn **Mixed Mode**. Nếu chọn Windows-only thì báo `Login failed for user 'sa'`. Khi đó dùng Cách 1, hoặc bật Mixed Mode trong SSMS: chuột phải server → Properties → Security → chọn *SQL Server and Windows Authentication mode*, bật login `sa`, rồi restart dịch vụ.

## Nếu Test connection thất bại

| Lỗi | Cách xử lý |
|---|---|
| Lỗi mạng hoặc không tìm thấy server | Kiểm tra dịch vụ SQL Server đã chạy chưa (`Win + R` → `services.msc` → "SQL Server (MSSQLSERVER)" hoặc "(SQLEXPRESS)"). Bật TCP/IP trong SQL Server Configuration Manager rồi restart dịch vụ |
| Lỗi chứng chỉ (certificate) | Tích **Trust server certificate** |
| Sai tên server | Thử `localhost`, `.`, hoặc `localhost\SQLEXPRESS`. Chắc chắn nhất là xem lại màn hình cuối của bước cài, nơi ghi tên instance |

## Sau khi kết nối

Chuột phải vào kết nối trong thanh bên và chọn **New Query** để chạy T-SQL.
