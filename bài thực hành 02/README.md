BÁO CÁO PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG QUẢN LÝ THỜI KHÓA BIỂU

1.Xác định đối tượng quản lý và tác nhân sử dụng

1.1. Các thực thể dữ liệu cần quản lý
Dựa trên mô hình cơ sở dữ liệu đã thiết kế, hệ thống quản lý 4 nhóm đối tượng dữ liệu cốt lõi:
1. Lớp học (LopHoc): Tên lớp (VD: 10A1, 10A2), năm học, sĩ số/ghi chú.
2. Môn học (MonHoc): Mã môn, tên môn, tên viết tắt, mã màu hiển thị trực quan trên lưới thời khóa biểu.
3. Giáo viên (GiaoVien): Mã giáo viên, họ tên, số điện thoại, tổ bộ môn.
4. Chi tiết Thời khóa biểu (ThoiKhoaBieu): Bản ghi phân công giảng dạy gắn kết Lớp học + Thứ (2–7) + Tiết (1–10) + Môn học + Giáo viên + Phòng học.
 
1.2. Tác nhân sử dụng hệ thống (Actors)
Giáo vụ / Quản trị viên (Admin): Người có toàn quyền quản lý danh mục (Môn học, Giáo viên, Lớp học), sắp xếp, điều chỉnh, kiểm tra trùng lịch và xuất thời khóa biểu.
Học sinh / Giáo viên (Người tra cứu): Xem thời khóa biểu theo lớp hoặc theo giáo viên, xuất file Excel/in ấn để sử dụng cá nhân.

2. Danh sách chức năng cần xây dựng

2.1. Nhóm chức năng Quản lý danh mục (Master Data)Quản lý Môn học: Thêm, sửa, xóa môn học; chọn mã màu (ColorDialog) cho từng môn để phân biệt trên giao diện lưới.Quản lý Giáo viên: Thêm, sửa, xóa thông tin giáo viên và bộ môn phụ trách.Quản lý Lớp học: Thêm, sửa, xóa danh sách lớp theo từng năm học.2.2. Nhóm chức năng Nghiệp vụ cốt lõi (Xếp & Điều chỉnh TKB)Hiển thị Thời khóa biểu dạng lưới: Trình bày ma trận 10 tiết (Sáng/Chiều) x 6 ngày (Thứ 2 – Thứ 7) theo lớp được chọn, tự động tô màu theo môn học.Thêm / Cập nhật tiết học: Gán môn học, giáo viên và phòng học vào một ô (Lớp, Thứ, Tiết) cụ thể.Kiểm tra ràng buộc trùng lịch tự động: Ngăn chặn việc xếp 1 giáo viên dạy 2 lớp khác nhau hoặc 2 lớp dùng chung 1 phòng học tại cùng một thời điểm (Thứ, Tiết).Xóa tiết học / Làm mới TKB lớp: Xóa một tiết lẻ hoặc xóa toàn bộ thời khóa biểu của một lớp để xếp lại.Đổi tiết nhanh (Hoán đổi / Kéo thả): Cho phép chọn 2 ô hoặc kéo thả trên lưới để hoán đổi vị trí 2 tiết học trong cùng một lớp.2.3. Nhóm chức năng Tra cứu & Báo cáoTra cứu lịch giảng dạy theo Giáo viên: Lọc toàn bộ các tiết dạy trong tuần của một giáo viên cụ thể.Xuất Thời khóa biểu ra Excel (.xlsx): Xuất bảng thời khóa biểu giữ nguyên định dạng cột, dòng và màu nền để in ấn.3. Xây dựng Use Case3.1. Sơ đồ tổng quát Use Case (Cấu trúc phân cấp)[Giáo vụ / Admin]
 ├── (UC01) Quản lý danh mục Môn học
 ├── (UC02) Quản lý danh mục Giáo viên
 ├── (UC03) Quản lý danh mục Lớp học
 ├── (UC04) Xem Thời khóa biểu theo Lớp
 ├── (UC05) Thêm / Cập nhật tiết học ──<<include>>──> (UC06) Kiểm tra trùng lịch GV & Phòng
 ├── (UC07) Xóa tiết học / Xóa TKB lớp
 ├── (UC08) Hoán đổi vị trí 2 tiết học
 └── (UC09) Xuất Thời khóa biểu ra Excel

[Học sinh / Giáo viên]
 ├── (UC04) Xem Thời khóa biểu theo Lớp
 ├── (UC10) Tra cứu lịch dạy theo Giáo viên
 └── (UC09) Xuất Thời khóa biểu ra Excel
3.2. Đặc tả chi tiết Use Case trọng tâm: Thêm / Cập nhật tiết học (UC05)Hạng mụcNội dung mô tảMã & Tên Use CaseUC05 – Thêm hoặc Cập nhật tiết học vào Thời khóa biểuTác nhân chínhGiáo vụ / Quản trị viênTiền điều kiệnĐã có dữ liệu Lớp học, Môn học, Giáo viên trong cơ sở dữ liệu; ứng dụng đã kết nối SQL Server thành công.Luồng sự kiện chính1. Người dùng chọn Lớp cần xếp lịch trên ComboBox. Hệ thống tải lưới TKB hiện tại của lớp.2. Người dùng click vào một ô (Thứ, Tiết) trên DataGridView (hoặc chọn trên ComboBox).3. Người dùng chọn Môn học, Giáo viên, nhập Phòng học và nhấn nút Lưu tiết.4. Hệ thống gọi UC06 kiểm tra hợp lệ dữ liệu và kiểm tra trùng lịch giáo viên, trùng phòng học.5. Hệ thống thực thi lệnh INSERT (nếu ô trống) hoặc UPDATE (nếu ô đã có tiết) vào bảng ThoiKhoaBieu.6. Hệ thống thông báo lưu thành công, cập nhật lại ô trên lưới kèm màu sắc môn học.Luồng ngoại lệ- E1 (Thiếu thông tin): Chưa chọn Lớp, Thứ, Tiết hoặc Môn học -> Hệ thống hiển thị cảnh báo yêu cầu nhập đủ.- E2 (Trùng lịch giáo viên): Giáo viên đang dạy lớp khác ở cùng Thứ, Tiết -> Hệ thống hủy thao tác và báo rõ tên lớp bị trùng.- E3 (Trùng phòng học): Phòng học đang có lớp khác sử dụng ở cùng Thứ, Tiết -> Hệ thống cảnh báo trùng phòng.Hậu điều kiệnDữ liệu tiết học được lưu nhất quán trong bảng ThoiKhoaBieu và hiển thị đúng tọa độ trên giao diện.4. Luồng xử lý và Các chức năng nghiệp vụ chi tiết4.1. Luồng xử lý nghiệp vụ: Lưu tiết học (btnLuu_Click)Bước 1 – Thu thập & Kiểm tra đầu vào (Input Validation):Lấy Lop, Thu (2..7), Tiet (1..10), MaMon, MaGV (có thể NULL), PhongHoc.Kiểm tra Lop và MaMon không được rỗng.Bước 2 – Kiểm tra ràng buộc nghiệp vụ (Business Rules):Quy tắc 1 (Chống trùng giáo viên): Truy vấn bảng ThoiKhoaBieu tìm bản ghi có MaGV = @MaGV AND Thu = @Thu AND Tiet = @Tiet AND Lop <> @Lop. Nếu tồn tại $\rightarrow$ Dừng và thông báo lỗi.Quy tắc 2 (Chống trùng phòng học): Nếu PhongHoc không trống, truy vấn tìm bản ghi có PhongHoc = @PhongHoc AND Thu = @Thu AND Tiet = @Tiet AND Lop <> @Lop. Nếu tồn tại $\rightarrow$ Dừng và thông báo lỗi.Bước 3 – Lưu trữ dữ liệu (Upsert Transaction):Kiểm tra ô (Lop, Thu, Tiet) hiện tại đã có bản ghi chưa:Nếu đã có: Cập nhật MaMon, MaGV, PhongHoc, NgayCapNhat.Nếu chưa có: Thêm mới bản ghi vào ThoiKhoaBieu.Bước 4 – Đồng bộ giao diện (UI Refresh):Cập nhật nội dung text (Tên môn + GV + Phòng) và tô màu nền (BackColor) tại ô [Tiet - 1, Thu - 1] trên DataGridView.4.2. Luồng xử lý nghiệp vụ: Hoán đổi 2 tiết học trong cùng một lớpKhi giáo vụ muốn đổi chỗ Tiết A (Thu1, Tiet1) và Tiết B (Thu2, Tiet2) của cùng một lớp:Bước 1 – Kiểm tra điều kiện hoán đổi:Lấy thông tin MaGV1, Phong1 của Tiết A và MaGV2, Phong2 của Tiết B.Kiểm tra GV1 có bị trùng lịch ở lớp khác tại thời điểm (Thu2, Tiet2) không; tương tự kiểm tra GV2 tại (Thu1, Tiet1). Kiểm tra tương tự với Phong1 và Phong2.Bước 2 – Thực thi hoán đổi trong Transaction (tránh lỗi khóa UNIQUE(Lop, Thu, Tiet)):Vì bảng có ràng buộc UNIQUE(Lop, Thu, Tiet), không thể đổi trực tiếp Thu, Tiet của Tiết A sang Tiết B ngay lập tức nếu Tiết B đang tồn tại.Cách xử lý chuẩn: Lưu tạm thông tin của Tiết A vào biến tạm $\rightarrow$ Cập nhật Tiết A bằng dữ liệu của Tiết B $\rightarrow$ Cập nhật Tiết B bằng dữ liệu từ biến tạm (hoặc dùng UPDATE hoán đổi giá trị các cột MaMon, MaGV, PhongHoc giữa 2 dòng MaTKB).Bước 3 – Cập nhật lại lưới hiển thị của lớp đó.4.3. Luồng xử lý nghiệp vụ: Hiển thị & Định dạng lưới Thời khóa biểuKhởi tạo khung lưới cố định 10 dòng (Tiết 1 đến Tiết 10) và 7 cột (Tiết, Thứ 2 đến Thứ 7), tạo đường phân cách đậm giữa Tiết 5 (hết buổi sáng) và Tiết 6 (đầu buổi chiều).Truy vấn toàn bộ tiết học của lớp đang chọn kết hợp JOIN với bảng MonHoc và GiaoVien.Duyệt từng dòng kết quả, ánh xạ tọa độ:RowIndex = Tiet - 1ColumnIndex = Thu - 1Điền chuỗi định dạng nhiều dòng và chuyển đổi mã màu Hex (#D6EAF8) sang đối tượng System.Drawing.Color để gán vào Cell.Style.BackColor.

















































-- Tạo database
CREATE DATABASE QuanLyTKB;
GO

-- Chọn database vừa tạo để làm việc
USE QuanLyTKB;
GO

-- 1. Bảng Môn học
CREATE TABLE MonHoc (
    MaMon INT IDENTITY(1,1) PRIMARY KEY, -- Mã tự tăng: 1, 2, 3...
    TenMon NVARCHAR(100) NOT NULL,        -- Tên môn học (dùng NVARCHAR để gõ tiếng Việt)
    MauSac VARCHAR(20) DEFAULT '#FFFFFF'  -- Mã màu tô ô trên lưới (VD: #D6EAF8)
);
GO

-- 2. Bảng Giáo viên
CREATE TABLE GiaoVien (
    MaGV INT IDENTITY(1,1) PRIMARY KEY,
    TenGV NVARCHAR(100) NOT NULL,
    SoDienThoai VARCHAR(15)
);
GO

-- 3. Bảng Thời khóa biểu
CREATE TABLE ThoiKhoaBieu (
    MaTKB INT IDENTITY(1,1) PRIMARY KEY,
    Lop NVARCHAR(20) NOT NULL,          -- Tên lớp: 10A1, 10A2...
    Thu INT NOT NULL,                   -- Thứ 2 đến Thứ 7 (giá trị 2 -> 7)
    Tiet INT NOT NULL,                  -- Tiết 1 đến Tiết 10 (giá trị 1 -> 10)
    MaMon INT NOT NULL,                 -- Khóa ngoại trỏ tới bảng MonHoc
    MaGV INT NULL,                      -- Khóa ngoại trỏ tới bảng GiaoVien (có thể để trống)
    PhongHoc NVARCHAR(50),              -- Phòng học: P.101, Phòng Tin...

    -- Ràng buộc dữ liệu hợp lệ
    CHECK (Thu >= 2 AND Thu <= 7),
    CHECK (Tiet >= 1 AND Tiet <= 10),

    -- Khóa ngoại liên kết bảng
    FOREIGN KEY (MaMon) REFERENCES MonHoc(MaMon),
    FOREIGN KEY (MaGV) REFERENCES GiaoVien(MaGV),

    -- Mỗi lớp, tại 1 Thứ và 1 Tiết chỉ có duy nhất 1 tiết học (chống xếp đè 2 môn vào 1 ô)
    UNIQUE (Lop, Thu, Tiet)
);
GO


-- Thêm môn học
INSERT INTO MonHoc (TenMon, MauSac) VALUES
(N'Toán', '#D6EAF8'),
(N'Ngữ văn', '#FADBD8'),
(N'Tiếng Anh', '#D5F5E3'),
(N'Vật lý', '#FCF3CF'),
(N'Tin học', '#E8DAEF');

-- Thêm giáo viên
INSERT INTO GiaoVien (TenGV, SoDienThoai) VALUES
(N'Nguyễn Văn An', '0901111222'),
(N'Trần Thị Bình', '0902222333'),
(N'Lê Minh Cường', '0903333444'),
(N'Phạm Thu Dung', '0904444555'),
(N'Hoàng Quốc Đạt', '0905555666');

-- Thêm vài tiết học mẫu cho lớp 10A1
INSERT INTO ThoiKhoaBieu (Lop, Thu, Tiet, MaMon, MaGV, PhongHoc) VALUES
(N'10A1', 2, 1, 1, 1, N'P.101'), -- Thứ 2, tiết 1: Toán - GV An - P.101
(N'10A1', 2, 2, 2, 2, N'P.101'), -- Thứ 2, tiết 2: Ngữ văn - GV Bình - P.101
(N'10A1', 3, 1, 3, 3, N'P.101'), -- Thứ 3, tiết 1: Tiếng Anh - GV Cường - P.101
(N'10A1', 4, 3, 5, 5, N'Phòng Tin 1'); -- Thứ 4, tiết 3: Tin học - GV Đạt - Phòng Tin 1
GO


Các câu lệnh SQL dùng cho ứng dụng WinForms
Xem thời khóa biểu của 1 lớp
SELECT 
    tkb.MaTKB,
    tkb.Thu,
    tkb.Tiet,
    mh.TenMon,
    mh.MauSac,
    gv.TenGV,
    tkb.PhongHoc
FROM ThoiKhoaBieu tkb
JOIN MonHoc mh ON tkb.MaMon = mh.MaMon
LEFT JOIN GiaoVien gv ON tkb.MaGV = gv.MaGV
WHERE tkb.Lop = N'10A1'
ORDER BY tkb.Tiet, tkb.Thu;



Kiểm tra giáo viên có bị trùng lịch ở lớp khác không
SELECT Lop
FROM ThoiKhoaBieu
WHERE MaGV = 1        -- Mã giáo viên cần kiểm tra
  AND Thu = 2         -- Thứ
  AND Tiet = 1        -- Tiết
  AND Lop <> N'10A1'; -- Khác lớp đang xếp



  Thêm mới 1 tiết học
  INSERT INTO ThoiKhoaBieu (Lop, Thu, Tiet, MaMon, MaGV, PhongHoc)
VALUES (N'10A1', 2, 3, 4, 4, N'P.101');


Cập nhật (sửa) 1 tiết học đã có
UPDATE ThoiKhoaBieu
SET MaMon = 1,
    MaGV = 1,
    PhongHoc = N'P.102'
WHERE Lop = N'10A1' AND Thu = 2 AND Tiet = 3;


Xóa 1 tiết học
DELETE FROM ThoiKhoaBieu
WHERE Lop = N'10A1' AND Thu = 2 AND Tiet = 3;


Xem danh sách môn học / giáo viên để đổ vào ComboBox
-- Đổ ComboBox Môn học
SELECT MaMon, TenMon FROM MonHoc ORDER BY TenMon;

-- Đổ ComboBox Giáo viên
SELECT MaGV, TenGV FROM GiaoVien ORDER BY TenGV;

-- Đổ ComboBox Lớp (lấy các lớp đã có trong bảng TKB)
SELECT DISTINCT Lop FROM ThoiKhoaBieu ORDER BY Lop;
