# Báo cáo cá nhân — Lê Trung Sang - 2A202603125

## 1. Thông tin thành viên

- Họ tên: Lê Trung Sang
- MSSV: 2A202603125
- Email: (không công khai)
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng & kích thước

## 2. Phần việc phụ trách

Phụ trách gán cuboid khúc frame 16–24 và vai trò kiểm hướng/kích thước. Tham gia hiệu chỉnh frame 0 và 12, soi lệch kích thước/hướng ở frame gối và trong `khac_biet*.csv`, và xử lý các lỗi kích thước của khúc 16–24.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12 trong `nop_bai/p1/5.json` (bản gốc cùng nội dung lưu `nop_bai/p1/goc/5.json`). Bản này được nhóm dùng để đối chiếu với `nop_bai/p1/goc/1.json`, từ đó chốt các quy ước trong `QUYET_DINH.md` (lớp Car/Van/Truck, ngưỡng 40 m và 10 điểm LiDAR, kích thước người đi bộ).
- **Phase 1 (cuboid):** Gán cuboid Shape cho khúc 16–24 (frame 0,12,16–24; 104 khối trong bản nộp). Rà và chỉnh kích thước theo bảng tham khảo (Car 4×1,8×1,5; Van 4,8×1,9×2; Truck từ 6×2,3×2,8; Pedestrian 0,6×0,6×1,75; Cyclist 1,8×0,7×1,7), sửa các khối lệch >15%.
- **Kiểm chéo & sửa lỗi:** Kiểm hướng/kích thước ở frame gối và lọc các dòng lệch trong `khac_biet*.csv`. Các lỗi Mai kiểm ở khúc 16–24 được xử lý ở Phase 2: gid 1 đặt Outside từ frame 17 (>40 m); gid 3 nối đến frame 24 (Occluded frame 21–22); gid 19 bị loại (0–5 điểm LiDAR); Pedestrian gid 15,16 thu về 0,60 m; cuboid được đặt phẳng và thuộc tính sửa về giá trị hợp lệ (`có/không`) (chi tiết `KIEM_CHEO.md`).
- **Phase 2 (tracking & `gid`):** Đăng ký gid 18, 19 với người giữ sổ ID (`SO_ID.csv`); gid 19 bị loại sau kiểm chéo do không đủ điểm LiDAR. Bản gốc `nop_bai/p2/goc/5.json` có 19 Track; bản sau sửa/ghép `nop_bai/p2/5.json` còn 18 Track, khớp sổ ID.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác (nếu có): `KIEM_CHEO.md` (mục Mai kiểm khúc 16–24), `SO_ID.csv` (gid 18, 19), `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành khúc 16–24 và vai trò kiểm hướng/kích thước; đã rà được các lỗi lệch kích thước/hướng và các ca vượt ngưỡng 40 m / thiếu điểm LiDAR.
- Bài học: không gộp nhiều người đi bộ trong một cuboid; khi copy frame phải chỉnh lại vị trí/kích thước từng frame; luôn kiểm ngưỡng 40 m, >=10 điểm LiDAR và chọn thuộc tính từ danh sách CVAT trước khi xuất file.
