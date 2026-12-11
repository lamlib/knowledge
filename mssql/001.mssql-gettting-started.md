# Hướng dẫn cài đặt và sử dụng Microsoft SQL Server (MSSQL)

Tài liệu này viết cho Windows. Phần cuối có cách chạy bằng Docker cho macOS / Linux.

## 1. Chọn phiên bản

Trang tải chính thức: <https://www.microsoft.com/sql-server/sql-server-downloads>

| Phiên bản | Dùng khi nào |
|---|---|
| **Developer** | Miễn phí, đầy đủ tính năng, chỉ dùng cho phát triển và kiểm thử (không dùng production). **Nên chọn cho học tập và làm dự án.** |
| **Express** | Miễn phí, dùng được cho production nhỏ, bị giới hạn tài nguyên và dung lượng cơ sở dữ liệu |

Hiện bản mới nhất là SQL Server 2025. Các bản cũ hơn (2022, 2019...) vẫn tải được trên cùng trang.

## 2. Cài đặt SQL Server trên Windows

1. Tải file cài đặt của bản **Developer** (hoặc Express) từ trang trên.
2. Chạy file, chọn kiểu cài:
   - **Basic**: nhanh nhất, dùng cấu hình mặc định.
   - **Custom**: cho phép chọn thành phần, thư mục và chế độ đăng nhập (nên chọn nếu bạn muốn dùng tài khoản `sa`).
3. Chấp nhận điều khoản và chọn thư mục cài đặt.
4. Chờ cài xong. Màn hình cuối hiển thị **chuỗi kết nối** và tên instance. Hãy lưu lại.

Nếu chọn Custom (hoặc cài bằng wizard đầy đủ), ở bước **Database Engine Configuration**:

- **Authentication Mode**: chọn **Mixed Mode** nếu muốn đăng nhập bằng tài khoản `sa` (cần cho nhiều ứng dụng và tool). Đặt mật khẩu mạnh cho `sa`.
- **Specify SQL Server administrators**: bấm **Add Current User** để tài khoản Windows của bạn có quyền quản trị.

Tên instance thường gặp:

| Cách cài | Tên server để kết nối |
|---|---|
| Developer (instance mặc định) | `localhost` hoặc `.` |
| Express (mặc định) | `localhost\SQLEXPRESS` hoặc `.\SQLEXPRESS` |

## 3. Cài công cụ quản lý: SSMS

SQL Server Management Studio (SSMS) là giao diện đồ họa chính thức để quản lý và viết truy vấn.

1. Tải từ trang <https://learn.microsoft.com/sql/ssms/download-sql-server-management-studio-ssms>
2. Cài đặt với tùy chọn mặc định.
3. Mở SSMS, ở màn hình **Connect to Server**:
   - **Server type:** Database Engine
   - **Server name:** `localhost` (hoặc `localhost\SQLEXPRESS`)
   - **Authentication:** Windows Authentication, hoặc SQL Server Authentication (nhập `sa` và mật khẩu)
4. Nếu báo lỗi chứng chỉ (certificate), tích **Trust server certificate** trong tab **Connection Properties** (chỉ nên làm với máy local).

Lựa chọn khác: extension **SQL Server (mssql)** của Microsoft trong VSCode, vì bạn đã dùng VSCode. Mở Extensions, tìm "SQL Server (mssql)", cài đặt, rồi thêm kết nối mới từ thanh bên.

## 4. Kiểm tra bằng dòng lệnh: `sqlcmd`

```powershell
sqlcmd -S localhost -E -Q "SELECT @@VERSION"
```

- `-S`: tên server hoặc instance
- `-E`: dùng Windows Authentication
- Dùng tài khoản SQL: `sqlcmd -S localhost -U sa -P "MatKhau" -Q "SELECT @@VERSION"`
- Nếu cần tin tưởng chứng chỉ: thêm `-C`

Cách đưa mật khẩu trực tiếp trong lệnh tiện nhưng không an toàn, chỉ nên dùng ở máy cá nhân.

## 5. Bật kết nối TCP/IP (khi ứng dụng không kết nối được)

Ứng dụng (Node.js, .NET...) thường kết nối qua TCP/IP. Nếu bị từ chối kết nối:

1. Mở **SQL Server Configuration Manager** (gõ tên vào menu Start).
2. Vào **SQL Server Network Configuration → Protocols for [tên instance]**.
3. Chuột phải **TCP/IP** → **Enable**.
4. Chuột phải **TCP/IP** → **Properties** → tab **IP Addresses** → kéo xuống nhóm **IPAll**, đặt **TCP Port** là `1433`.
5. Vào **SQL Server Services**, chuột phải **SQL Server (tên instance)** → **Restart**.

Với bản Express dùng cổng động, cần bật thêm dịch vụ **SQL Server Browser** nếu kết nối bằng tên instance.

## 6. Sử dụng cơ bản với T-SQL

T-SQL là phiên bản SQL của Microsoft. Mở cửa sổ **New Query** trong SSMS rồi chạy thử.

### Tạo database và bảng

```sql
CREATE DATABASE ShopDemo;
GO

USE ShopDemo;
GO

CREATE TABLE Customers (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Email NVARCHAR(255) UNIQUE,
    CreatedAt DATETIME2 DEFAULT SYSDATETIME()
);

CREATE TABLE Orders (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    CustomerId INT NOT NULL REFERENCES Customers(Id),
    Total DECIMAL(18,2) NOT NULL,
    OrderDate DATETIME2 DEFAULT SYSDATETIME()
);
```

Ghi chú: dùng `NVARCHAR` (có chữ N) để lưu tiếng Việt có dấu, và đặt chuỗi Unicode trong dấu nháy kèm tiền tố `N'...'`.

### Thêm, đọc, sửa, xóa

```sql
INSERT INTO Customers (Name, Email)
VALUES (N'Nguyễn Văn A', 'a@example.com'),
       (N'Trần Thị B', 'b@example.com');

SELECT * FROM Customers;

SELECT TOP 10 Id, Name FROM Customers ORDER BY CreatedAt DESC;

UPDATE Customers SET Name = N'Nguyễn Văn An' WHERE Id = 1;

DELETE FROM Customers WHERE Id = 2;
```

### JOIN và tổng hợp

```sql
INSERT INTO Orders (CustomerId, Total) VALUES (1, 150000), (1, 90000);

SELECT c.Name, COUNT(o.Id) AS OrderCount, SUM(o.Total) AS TotalSpent
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
GROUP BY c.Name
HAVING SUM(o.Total) > 0
ORDER BY TotalSpent DESC;
```

### Phân trang

```sql
SELECT Id, Name
FROM Customers
ORDER BY Id
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;
```

### Index, view, stored procedure

```sql
CREATE INDEX IX_Orders_CustomerId ON Orders(CustomerId);
GO

CREATE VIEW vw_CustomerSpending AS
SELECT c.Id, c.Name, SUM(o.Total) AS TotalSpent
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
GROUP BY c.Id, c.Name;
GO

CREATE PROCEDURE usp_GetOrdersByCustomer @CustomerId INT
AS
BEGIN
    SELECT * FROM Orders WHERE CustomerId = @CustomerId;
END;
GO

EXEC usp_GetOrdersByCustomer @CustomerId = 1;
```

### Transaction

```sql
BEGIN TRANSACTION;
    UPDATE Orders SET Total = Total * 1.1 WHERE CustomerId = 1;
    -- kiểm tra kết quả, nếu ổn thì:
COMMIT;
-- nếu sai thì: ROLLBACK;
```

### Khác biệt thường gặp so với MySQL / PostgreSQL

| Việc cần làm | T-SQL |
|---|---|
| Giới hạn số dòng | `SELECT TOP 10 ...` hoặc `OFFSET ... FETCH` (không có `LIMIT`) |
| Tự tăng | `IDENTITY(1,1)` |
| Ngày giờ hiện tại | `GETDATE()` hoặc `SYSDATETIME()` |
| Nối chuỗi | `+` hoặc `CONCAT(a, b)` |
| Tách lệnh khi chạy nhiều lệnh | `GO` (chỉ SSMS và sqlcmd hiểu, không phải câu lệnh SQL) |

## 7. Sao lưu và khôi phục

```sql
BACKUP DATABASE ShopDemo
TO DISK = 'C:\Backup\ShopDemo.bak';

RESTORE DATABASE ShopDemo
FROM DISK = 'C:\Backup\ShopDemo.bak'
WITH REPLACE;
```

Thư mục đích phải tồn tại và tài khoản chạy SQL Server phải có quyền ghi vào đó.

## 8. Kết nối từ Node.js / TypeScript

```powershell
npm install mssql
```

```javascript
const sql = require("mssql");

const config = {
  user: "sa",
  password: process.env.DB_PASSWORD,
  server: "localhost",
  database: "ShopDemo",
  options: {
    encrypt: true,
    trustServerCertificate: true, // chỉ dùng cho môi trường local
  },
};

async function main() {
  const pool = await sql.connect(config);
  const result = await pool
    .request()
    .input("id", sql.Int, 1)
    .query("SELECT * FROM Customers WHERE Id = @id");
  console.log(result.recordset);
  await pool.close();
}

main().catch(console.error);
```

Luôn dùng tham số (`input(...)` và `@id`) thay vì nối chuỗi để tránh SQL injection. Đừng ghi mật khẩu trực tiếp trong code, hãy dùng biến môi trường.

## 9. Chạy bằng Docker (macOS / Linux, hoặc Windows có Docker)

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=MatKhau_Manh123!" \
  -p 1433:1433 --name sqlserver \
  -d mcr.microsoft.com/mssql/server:2025-latest
```

- Mật khẩu `sa` cần đủ mạnh (tối thiểu 8 ký tự, gồm chữ hoa, chữ thường, số và ký tự đặc biệt), nếu không container sẽ tự dừng.
- Nếu tag `2025-latest` không tồn tại ở thời điểm bạn chạy, hãy kiểm tra danh sách tag trên trang image `mcr.microsoft.com/mssql/server` rồi dùng tag phù hợp (ví dụ `2022-latest`).
- Kết nối bằng server `localhost,1433` (dùng dấu phẩy giữa host và port).
- Quản lý container: `docker stop sqlserver`, `docker start sqlserver`, `docker logs sqlserver`.

## 10. Lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| `A network-related or instance-specific error` | Kiểm tra dịch vụ SQL Server đang chạy (`services.msc`), bật TCP/IP (mục 5), kiểm tra tên instance |
| `Login failed for user 'sa'` | Cài ở chế độ Windows-only. Mở SSMS, chuột phải server → Properties → Security → chọn **SQL Server and Windows Authentication mode**, bật login `sa`, rồi restart dịch vụ |
| `certificate chain was issued by an authority that is not trusted` | Tích **Trust server certificate** (SSMS) hoặc đặt `trustServerCertificate: true` (code, chỉ môi trường local) |
| Tiếng Việt bị hiển thị `?` | Dùng kiểu `NVARCHAR` và tiền tố `N'...'` khi chèn chuỗi |
| Container Docker tự thoát | Xem `docker logs sqlserver`, thường do mật khẩu `sa` chưa đủ mạnh |

## 11. Tài liệu tham khảo

- Tải SQL Server: <https://www.microsoft.com/sql-server/sql-server-downloads>
- Tài liệu SQL Server: <https://learn.microsoft.com/sql/sql-server/>
- Tài liệu T-SQL: <https://learn.microsoft.com/sql/t-sql/>
- SSMS: <https://learn.microsoft.com/sql/ssms/>
