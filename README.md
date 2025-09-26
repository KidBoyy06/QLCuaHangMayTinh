# ĐỒ ÁN VB.NET – QUẢN LÝ CỬA HÀNG MÁY TÍNH

## 📌 Giới thiệu
Phần mềm được lập trình bằng **VB.NET** (Visual Studio 2022) và kết nối với **SQL Server**.  
Chức năng chính:
- Thêm, sửa, xóa dữ liệu (CRUD).
- Quản lý khách hàng, linh kiện, hóa đơn.
- Giao diện đơn giản, dễ sử dụng.

---

## 🗄️ Cơ sở dữ liệu
- Database: **QuanLyCuaHangMayTinh**
- File backup kèm theo: `Database/QuanLyCuaHangMayTinh.bak`

### Các bảng chính
- **KHACHHANG**: MaKH, HoTen, DiaChi, DienThoai  
- **LINH_KIEN**: MaLK, TenLK, Gia, SoLuong  
- **HOADON**: MaHD, NgayLap, MaKH  
- **CTHOADON**: MaHD, MaLK, SoLuong, DonGia  

---

## 🔧 Cách restore database
1. Mở **SQL Server Management Studio (SSMS)**.  
2. Chuột phải **Databases → Restore Database…**  
3. Chọn **Device → Add…** → trỏ đến file `QuanLyCuaHangMayTinh.bak`.  
4. Chọn tên database: `QuanLyCuaHangMayTinh`.  
5. Vào tab **Options**, tick chọn **Overwrite the existing database (WITH REPLACE)** nếu cần.  
6. Nhấn **OK** để hoàn tất.  

---

## 🔗 Kết nối trong VB.NET
Connection string mẫu (trong file `ModuleMain.vb` hoặc `KetNoi.vb`):

```vbnet
Imports System.Data.SqlClient

Module KetNoi
    Public Function GetConn() As SqlConnection
        Return New SqlConnection("Data Source=KIDBOYY;Initial Catalog=QuanLyCuaHangMayTinh;Integrated Security=True")
    End Function
End Module
