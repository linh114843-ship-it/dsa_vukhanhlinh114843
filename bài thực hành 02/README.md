CREATE DATABASE QuanLyThoiKhoaBieu;
GO
USE QuanLyThoiKhoaBieu;

-- Bảng Môn học
CREATE TABLE MonHoc (
    MaMon INT IDENTITY(1,1) PRIMARY KEY,
    TenMon NVARCHAR(100) NOT NULL,
    MauSac VARCHAR(20) -- Lưu mã màu Hex (VD: #FF5733) để tô màu ô trên lưới
);

-- Bảng Giáo viên
CREATE TABLE GiaoVien (
    MaGV INT IDENTITY(1,1) PRIMARY KEY,
    TenGV NVARCHAR(100) NOT NULL,
    SoDienThoai VARCHAR(15)
);

-- Bảng Thời khóa biểu chính
CREATE TABLE ThoiKhoaBieu (
    MaTKB INT IDENTITY(1,1) PRIMARY KEY,
    Lop NVARCHAR(20) NOT NULL,        -- VD: 10A1, 12B2
    Thu INT NOT NULL,                 -- Giá trị từ 2 (Thứ 2) đến 7 (Thứ 7)
    Tiet INT NOT NULL,                -- Giá trị từ 1 đến 10 (1-5: Sáng, 6-10: Chiều)
    MaMon INT FOREIGN KEY REFERENCES MonHoc(MaMon),
    MaGV INT FOREIGN KEY REFERENCES GiaoVien(MaGV),
    PhongHoc NVARCHAR(50),
    CONSTRAINT UQ_Lop_Thu_Tiet UNIQUE (Lop, Thu, Tiet) -- Chống xếp trùng tiết cho 1 lớp
);
