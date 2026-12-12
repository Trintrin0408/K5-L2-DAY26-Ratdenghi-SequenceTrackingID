# Team

## Thông tin nhóm

- Tên nhóm: Ratdenghi
- Lớp / Level: L2
- Repo nhóm: `K5-L2-DAY26-Ratdenghi-SequenceTrackingID`

## Thành viên

Số thứ tự (`STT`) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Vũ Tuyết Trinh | 2A202603164 | (không công khai) | 0–3   | Trưởng nhóm |
|   2 | Lương Hoàng Bảo Trân | 2A202603077 | (không công khai) | 3–7   | Giữ guideline + Viết báo cáo nhóm |
|   3 | Nguyễn Anh Tiến | 2A202603120 | (không công khai) | 7–11  | Giữ sổ ID |
|   4 | Nguyễn Thị Ngọc Mai | 2A202603188 | (không công khai) | 11–16 | QC (Phase 1 khúc 11–16 do Trinh gán thay, xem phần Cá nhân) |
|   5 | Lê Trung Sang | 2A202603125 | (không công khai) | 16–24 | Kiểm hướng & kích thước |

## Cá nhân

Mỗi thành viên có báo cáo riêng trong `report/team/` (tên tệp dạng MSSV_HoTen.md, không dấu). Phần đóng góp dưới đây điền ở cuối buổi.

### Vũ Tuyết Trinh - 2A202603164

- **STT & khúc phụ trách:** 1, frame 0–3
- **Vai trò & phần việc cụ thể:** Trưởng nhóm: dựng repo, `TEAM.md`, ghép tệp, chạy `kiem_tra.py`, push, nộp form Phase 1. Phase 1 gán thêm khúc 11–16 thay Mai. Phase 2: tự gộp Track và điền `gid` khúc 0–3 (bản gốc `nop_bai/p2/goc/1.json`; bản dùng để ghép `nop_bai/p2/1.json` được đồng bộ kích thước theo `gid`). Track khúc 11–16 dựng bằng công cụ theo `SO_ID.csv` (có Lab Coach và cả nhóm đồng ý).
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/goc/4.json` (khúc 11–16), `nop_bai/p2/goc/1.json`, `nop_bai/p2/goc/4.json`

### Lương Hoàng Bảo Trân - 2A202603077

- **STT & khúc phụ trách:** 2, frame 3–7
- **Vai trò & phần việc cụ thể:** Giữ guideline (`QUYET_DINH.md`, 10 quy ước) và viết báo cáo nhóm (`report/team/group_report.md`). Phase 1: gán khúc 3–7; xử lý khác biệt Phase 1 của cả nhóm từ 56 xuống 0 dòng bằng công cụ (có Lab Coach đồng ý, nhật ký `nhat_ky_sua_p1.csv`) và push commit `Phase 1`. Phase 2: gộp 16 Track khúc 3–7 trong CVAT, điền `gid`; dựng Track cho các khúc còn lại bằng công cụ (có Lab Coach và cả nhóm đồng ý), ghép `nop_bai/p2/nhom.json`.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, `QUYET_DINH.md`, `report/team/group_report.md`, `nhat_ky_sua_p1.csv`

### Nguyễn Anh Tiến - 2A202603120

- **STT & khúc phụ trách:** 3, frame 7–11
- **Vai trò & phần việc cụ thể:** Giữ sổ ID (`SO_ID.csv`), cấp 19 `gid` cho cả nhóm ở Phase 2. Phase 1: gán khúc 7–11. Phase 2: Track khúc 7–11 dựng bằng công cụ theo `SO_ID.csv` (có Lab Coach và cả nhóm đồng ý).
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`, `SO_ID.csv`

### Nguyễn Thị Ngọc Mai - 2A202603188

- **STT & khúc phụ trách:** 4, frame 11–16
- **Vai trò & phần việc cụ thể:** QC: tổng hợp biên bản kiểm chéo (`KIEM_CHEO.md`). Phase 1: Mai gán nhầm khúc 0–3 (và frame 12) theo bản phân công cũ; khúc 11–16 (`p1/4.json`) do Trinh gán thay. Bản 0–3 của Mai dùng để kiểm chéo khúc 0–3. Phase 2: Track khúc 11–16 dựng bằng công cụ theo `SO_ID.csv` (có Lab Coach và cả nhóm đồng ý). Kiểm chéo khúc 16–24 của Sang (6 lỗi: Truck quá 40 m, Car `gid` 3 bị sót, `gid` 19 không đủ điểm, thuộc tính lỗi, kích thước người đi bộ, khối nghiêng), đều đã sửa ở Phase 2. Các dòng còn lại của `KIEM_CHEO.md` lấy từ kết quả ghép và kiểm tự động.
- **Bằng chứng:** `KIEM_CHEO.md`, `nop_bai/p2/goc/4.json`

### Lê Trung Sang - 2A202603125

- **STT & khúc phụ trách:** 5, frame 16–24
- **Vai trò & phần việc cụ thể:** Kiểm hướng & kích thước ở frame gối và trong `khac_biet*.csv`. Phase 1: gán khúc 16–24, chỉnh kích thước người đi bộ và xe đạp. Phase 2: đăng ký `gid` 18, 19 (`gid` 19 bị loại sau kiểm chéo vì không đủ điểm LiDAR); Track khúc 16–24 dựng bằng công cụ (có Lab Coach và cả nhóm đồng ý).
- **Bằng chứng:** `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
