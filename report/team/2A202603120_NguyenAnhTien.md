# Báo cáo cá nhân — NguyenAnhTien-2A202603120

## 1. Thông tin thành viên

- Họ tên: Nguyễn Anh Tiến
- MSSV: 2A202603120
- Email: (không công khai)
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`), cấp `gid` cho cả nhóm ở Phase 2

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và gộp Track, điền `gid` (Phase 2) cho khúc frame 7–11, gồm hai frame gối 7 (với Trân) và 11 (với Mai).
- Giữ sổ ID (`SO_ID.csv`): tiếp nhận đăng ký vật theo thứ tự nhóm, cấp `gid` nguyên dương liên tiếp (`1..18`), công bố bảng cho cả nhóm và cập nhật `frame_dau` / `frame_cuoi` sau kiểm chéo.
- Kiểm chéo khúc 11–16 (người 4 — Mai) và phối hợp xử lý các lỗi liên quan `gid`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** tham gia đối chiếu số lượng vật, lớp (`Truck`/`Van`/`Car`), hướng và kích thước tại frame 0 và frame 12 để thống nhất quy ước trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** gán đủ 83 khối cuboid trên khúc frame 7–11 (`nop_bai/p1/goc/3.json` và `nop_bai/p1/3.json`, trung bình 16–17 vật/frame, gồm 1 xe mới xuất hiện từ frame 8 là `Car` đỗ lề trái thứ 3 ở `x≈31,6, y≈6,4`).
- **Kiểm chéo & sửa lỗi:** đối chiếu hai frame gối 7 và 11 trong `khac_biet_p1.csv` (11 dòng ở frame 7, 13 dòng ở frame 11: đồng bộ lớp `Truck`/`Van`, kích thước người đi bộ, và bổ sung `Car` `gid` 17 sang khúc 11–16). Ở Phase 2, kiểm khúc 11–16 và ghi nhận bổ sung keyframe `gid` 17 (frame 12–16, Occluded 17–20) cùng cập nhật `frame_cuoi` của `gid` 13 về 20.
- **Phase 2 (tracking & `gid`):**
  - Cấp và công bố bảng `gid` ban đầu vào `SO_ID.csv`, sau đó cập nhật theo kết quả kiểm chéo (còn 18 `gid` chuẩn từ `1` đến `18`: sửa `frame_cuoi` của `gid` 3 thành 24, `gid` 1 thành 16, bỏ `gid` 19 dưới ngưỡng 10 điểm, chỉnh `frame_dau` của `gid` 10–16).
  - Tạo task `P2` trên CVAT, gộp đủ **17 Track** trong khúc 7–11 (`gid 1–17`, trong đó `gid` 9 có nội suy + `occluded` tại frame 9), xuất `nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`, `QUYET_DINH.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá**

- Hoàn thành đúng vai trò giữ sổ ID (`SO_ID.csv`) và toàn bộ khúc 7–11 ở cả Phase 1 (83 cuboid) lẫn Phase 2 (17 Track với `gid 1–17`, 0 lỗi `gid`).
- Cập nhật kịp thời `SO_ID.csv` qua các vòng kiểm chéo của nhóm để bản ghép cuối `nop_bai/p2/nhom.json` khớp 100% với 18 `gid`.
- Hạn chế: ở lần cấp `gid` đầu tiên, một số `frame_dau` / `frame_cuoi` lấy theo bản P1 chưa soi hết điểm LiDAR ở đầu và cuối chuỗi (như `gid` 19 chỉ có 0–7 điểm, `gid` 1 vượt 40 m sau frame 16), nên phải rà lại sau khi kiểm chéo.

**Bài học rút ra**

1. **Cấp `gid` nên kèm kích thước chuẩn và kiểm ngưỡng 10 điểm / 40 m ngay từ đầu:** giúp các khúc sau gộp Track đồng nhất kích thước tại frame gối và tránh cấp `gid` cho vật dưới ngưỡng.
2. **Vật đứng yên bị che khuất giữa chuỗi (như `gid` 17 đỗ lề trái)** rất dễ bị đứt Track qua các khúc không có điểm; cần ghi chú rõ trong `SO_ID.csv` để người ở khúc giữa đặt `Occluded (Q)` giữ liên tục `gid`.
3. **Luôn `git pull --rebase` trước khi sửa/push sổ chung (`SO_ID.csv`)** để tránh xung đột khi nhiều người cùng cập nhật ở giai đoạn ghép cuối.
