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
