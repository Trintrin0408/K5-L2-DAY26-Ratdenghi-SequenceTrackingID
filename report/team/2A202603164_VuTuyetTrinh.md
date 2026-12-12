# Báo cáo cá nhân — VuTuyetTrinh-2A202603164

## 1. Thông tin thành viên

- Họ tên: Vũ Tuyết Trinh
- MSSV: 2A202603164
- Email: (không công khai)
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3; Phase 1 gán thêm khúc 11–16 (`4.json`) thay Mai
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Dựng repo nhóm: fork và đổi tên đúng mẫu `K5-L2-DAY26-Ratdenghi-SequenceTrackingID`, để public, mời 4 thành viên làm collaborator.
- Chép `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` ra thư mục gốc; điền `TEAM.md` (STT, họ tên, MSSV, khúc, vai trò).
- Lập lộ trình phân việc theo phút cho cả nhóm (`LO_TRINH_NHOM.html`).
- Gán cuboid khúc frame 0–3 (Phase 1).
- Gán cuboid khúc frame 11–16 thay Mai, vì Mai gán nhầm khúc 0–3 theo bản phân công cũ; ghi rõ trong `TEAM.md`.
- Ghép tệp nhóm, chạy `tools/kiem_tra.py`, push các mốc và nộp form Phase 1.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 (9 khối: 6 Pedestrian, 2 Car, 1 Truck; bỏ một Car ở 41,3 m vì ngoài vùng 40 m) và frame 12 (16 khối). Ca khó đưa ra nhóm: xe cao khoảng 2,1 m là Car hay Van, vật ngoài 40 m, hướng người đi bộ.
- **Phase 1 (cuboid):**
  - Khúc 0–3: 9 vật mỗi frame, 36 khối; kích thước mỗi vật giữ nguyên qua 4 frame.
  - Khúc 11–16: 16 vật mỗi frame, 96 khối; kích thước mỗi vật giữ nguyên qua 6 frame.
  - Lỗi phát hiện khi rà số liệu khối (dùng công cụ AI đọc số liệu kích thước/độ cao để rà soát; quyết định sửa và thao tác sửa tự làm trên CVAT) và đã sửa trước khi nộp: kích thước người đi bộ bị copy giống hệt nhau, hướng người đi bộ để mặc định 0°, khối lơ lửng; điều chỉnh đáy khối theo mặt đường thực trong point cloud (mặt đường dâng lên ở frame 15–16).
- **Kiểm chéo & sửa lỗi:** Trinh (người 1) kiểm khúc 3–7 của Trân (người 2), ghi trong `KIEM_CHEO.md`:
  - Phase 1, frame gối 3: xe lớn làn giữa (`gid` 1) bị gán khác lớp, Truck ở khúc 0–3 và Van ở khúc 3–7. Nhóm chốt Truck theo kích thước (rộng ~2,4–2,6 m, cao ~2,5 m, `QUYET_DINH` #2), khúc 3–7 đổi thành Truck.
  - Phase 2, frame 4: người đi bộ `gid` 9 chỉ còn ~3 điểm giữa Track. Bật Occluded ở frame 4, đặt keyframe frame 5 bỏ Occluded để Track không đứt (`QUYET_DINH` #9).
- **Phase 2 (tracking & `gid`):**
  - Đăng ký `gid` cho mọi vật có ở frame 0–3 (người cấp = 1 trong `SO_ID.csv`): 16 vật, nhận `gid` 1–16 từ Tiến (1 Truck, 2 Car, 1 Van, 1 Cyclist, 11 Pedestrian).
  - Gộp khối từng vật qua các frame 0–3 thành Track (16 Track) và điền `gid` trong thuộc tính Track. Mọi Track đặt Outside ở frame 4, tức khung đầu tiên ngoài khúc.
  - Bản gốc (`nop_bai/p2/goc/1.json`, commit `825be9d`): so với Phase 1 (9 vật mỗi frame), bổ sung 7 vật ở frame 0–2 theo QUYET_DINH #5 (vật trong 40 m, có từ 10 điểm): 3 người đi bộ nhóm xa (`gid` 14–16), 2 người đi bộ vỉa hè trái (`gid` 12–13), Cyclist ngược chiều (`gid` 10) và Van ngược chiều (`gid` 11, từ frame 1 vì ở frame 0 xe còn ngoài 40 m). Kích thước mỗi Track giữ cố định qua các frame.
  - Bản sau sửa (`nop_bai/p2/1.json`, commit `834b7c3`), sửa theo kiểm chéo:
    - Truck `gid` 1 kéo dài từ 5,76 m lên 6,0 m theo QUYET_DINH #3 (dài ≥ 6 m).
    - Bản ghép từng cắt 7 vật `gid` 10–16 về chỉ còn frame 3 cho khớp `frame_dau` = 3 trong `SO_ID.csv`. Trinh chốt làm ngược lại (`QUYET_DINH` #11, commit `99b0e54`): 7 vật đều < 40 m và ≥ 10 điểm ở frame 0–2 nên giữ khối frame 0–2, sửa `SO_ID.csv` (`frame_dau` gid 10, 12–16 = 0, gid 11 = 1) và ghép lại `nhom.json`.
    - Chỉnh lại kích thước một số người đi bộ (`gid` 4, 5, 9) và Car `gid` 3.
  - Kết quả cuối: 16 Track, 15 Track xuyên suốt frame 0–3 (`gid` 1–10, 12–16) và Van `gid` 11 từ frame 1–3. `gid` của mọi vật khớp `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p1/goc/4.json` (khúc 11–16), `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p1/4.json`, `nop_bai/p2/1.json`
- Commit: `690e446` Khung nhom · `a3d754f` P1 nguoi 1 · `c29b718` P1 khuc 11-16 · `96889b0` TEAM.md họ tên và MSSV · `825be9d` P2 nguoi 1: Track + gid khuc 0-3 · `834b7c3` bản sửa theo kiểm chéo (Trân push) · `99b0e54` giữ lại 7 vật frame 0–2, sửa `SO_ID.csv`, ghép lại Phase 2
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Làm tốt:** Dựng repo và lộ trình phân việc cho cả nhóm ngay từ đầu. Ở Phase 2, phát hiện 7 vật bị sót ở frame 0–2 và chốt giữ lại (`QUYET_DINH` #11), sửa sổ ID theo dữ liệu thật thay vì cắt dữ liệu theo sổ.
- **Chưa tốt:**
  - Điều chỉnh đáy một số khối theo giả định mặt đường cố định, sau đó mới biết mặt đường trong chuỗi dâng lên theo frame và vỉa hè cao hơn lòng đường, nên có khối bị hạ quá thấp.
  - Truck vẽ dài 5,76 m, dưới mức ≥ 6 m nhóm chốt (`QUYET_DINH` #3), phải sửa lại ở bản sau kiểm chéo.
- **Bài học / dùng AI:** Mình dùng AI đọc số liệu kích thước và độ cao để rà khối, nhưng AI cũng có lúc gợi ý sai: giả định mặt đường cố định chính là gợi ý sai đó. Bài học là số liệu AI đưa ra chỉ để tham khảo, phải tự soi lại trên CVAT trước khi sửa.
