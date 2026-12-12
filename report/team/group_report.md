# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Ratdenghi (K5 · L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Tóm tắt kết quả buổi hiệu chỉnh frame 0 và frame 12 (số điểm bất đồng ban đầu, các quy ước nhóm đã chốt trong `QUYET_DINH.md`).

- **Dữ liệu so sánh:** bản gán frame 0 và 12 lưu trong `nop_bai/p1/goc/` của Trinh (`1.json`) và Sang (`5.json`). Hai bản được ghép theo vị trí (tâm lệch ≤ 2 m), rồi đếm số điểm LiDAR trong từng khối để làm căn cứ khi chốt.
- **Frame 0:** Trinh gán 9 vật, Sang 13 vật; khớp 9 vật. Bất đồng: 2 xe đỗ lề trái (Car / Pedestrian), 4 người đi bộ ở xa chỉ Sang gán, độ dài Truck (5,76 m / 7,08 m).
- **Frame 12:** mỗi người 16 vật; khớp 15 vật. Bất đồng: 2 xe đỗ (Car / Pedestrian), 1 xe (Car / Van), vị trí Truck lệch ~2,4 m, kích thước một số người đi bộ.
- **Đã chốt 10 quy ước** trong `QUYET_DINH.md`: lớp của xe đỗ và xe lớn, cách vẽ Truck khi LiDAR chỉ thấy mặt sau, điều kiện gán vật ở xa (≤ 40 m, ≥ 10 điểm), kích thước chuẩn người đi bộ, cách nhập giá trị thuộc tính, và cách xử lý vật còn 1–9 điểm giữa Track.
- **Chia khúc và phối hợp:** 5 khúc gối nhau 1 frame theo `PHOI_HOP.md`; khúc 11–16 của Mai do Trinh gán thay ở Phase 1. Trưởng nhóm giữ repo, người 2 giữ guideline và báo cáo, người 3 giữ sổ ID, người 4 giữ biên bản kiểm chéo, người 5 kiểm hướng và kích thước.
- **Sửa khác biệt Phase 1:** do giới hạn thời gian, Lab Coach đồng ý cho sửa bằng công cụ tự động: ưu tiên bổ sung khối, không xóa khối, áp các quy ước trong `QUYET_DINH.md`. Mọi thay đổi ghi trong `nhat_ky_sua_p1.csv`; bản gốc cá nhân trong `nop_bai/p1/goc/` giữ nguyên.
- **Phase 2:** khúc 0–3 do Trinh tự gộp Track và điền `gid` trong CVAT (bản gốc giữ nguyên trong `nop_bai/p2/goc/1.json`). Khúc 3–7 do Trân gộp Track trong CVAT, `gid` điền bằng công cụ. Track các khúc 7–11, 11–16, 16–24 được dựng bằng công cụ (có Lab Coach và cả nhóm đồng ý): nối khối theo vị trí giữa các frame, gán `gid` theo `SO_ID.csv`, đặt Outside khi vật rời khúc, giữ một kích thước cho mỗi `gid`. Ghép `--track` với bản Trinh tự làm: 19 Track, 6 dòng kích thước lệch quá 15% ở frame 3; sau khi đồng bộ kích thước theo `gid` trong `nop_bai/p2/1.json`: 0 dòng.
- **Sau kiểm chéo của Mai (khúc 16–24):** Truck `gid` 1 đặt Outside từ frame 17 (xa hơn 40 m); Car `gid` 3 nối đến frame 24 (Occluded frame 21–22); Car `gid` 17 bổ sung frame 12–16 và Occluded frame 17–20; xóa `gid` 19 (0–5 điểm); người đi bộ `gid` 15, 16 thu về 0,60 m; mọi cuboid nằm phẳng. Bản cuối: **18 Track, khớp 18 `gid` trong `SO_ID.csv`**, 0 dòng khác biệt. Các tệp `goc/` giữ nguyên.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 56 | 0 | Kích thước lệch quá 15% (29 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 6 | 0 | Kích thước lệch quá 15% ở frame 3 (6 dòng) |

Ghi chú Phase 1, lần ghép đầu (12/12, 20:29, commit `1ffea56`): 56 dòng = kích thước lệch quá 15% 29 · chỉ một người gán 21 · khác lớp 3 · hướng lệch quá 15 độ 3. Theo frame gối: frame 3 (người 1-2) 15 · frame 7 (2-3) 11 · frame 11 (3-4) 13 · frame 16 (4-5) 17.


## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. **Xe tải giữa đường (`gid` 1, frame 0–24): Truck hay Van, dài bao nhiêu.** Trinh, Tiến, Sang gán Truck; Trân gán Van. Độ dài cũng lệch: 5,76 m (Trinh, Tiến), 6,15 m (Trân), 7,08 m (Sang). LiDAR chỉ thấy mặt sau xe (đám điểm dày ~0,6 m), nên không đo trực tiếp được chiều dài. **Chốt:** Truck, vì rộng ~2,6 m và cao ~2,5 m, lớn hơn hẳn bảng Van; vẽ theo kích thước thật, dài ≥ 6 m theo bảng Truck, mặt sau khối trùng đám điểm, một kích thước cho mọi frame.
2. **Xe ngược chiều làn trái (`gid` 11, frame 3–24): Car hay Van.** Trân, Tiến, Trinh gán Car; Sang gán Van. Ngoài ra, ở frame 13–16 khối của khúc 11–16 nằm sau xe thật 0,9–2,5 m (chỉ chứa 146–267 điểm), nên hai bên không ghép được ở frame 16. **Chốt:** Van, vì cao ~2,0 m và rộng ~1,9–2,1 m khớp bảng Van (Car chỉ cao ~1,5 m); dời các khối frame 13–16 về đúng đám điểm (525–1145 điểm).
3. **Hai xe đỗ lề trái (`gid` 2 và 3): Car hay Pedestrian.** Trinh gán Car; Sang gán Pedestrian 0,6 m và đặt `uncertain = có`. **Chốt:** Car, vì khối Car chứa 180–1575 điểm, còn khối Pedestrian chỉ có 0–31 điểm; kích thước ~3,7–4,7 × 1,7 × 1,4–1,6 m khớp bảng Car, và hai xe đứng yên suốt chuỗi.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

- **Vật chỉ thấy một mặt (thường là Truck nhìn từ phía sau):** ghi rõ chiều dài tối thiểu và quy tắc "mặt thấy được trùng đám điểm, thân kéo dài về phía khuất".
- **Kích thước chuẩn cho từng vật trong `SO_ID.csv`:** thêm cột dài × rộng × cao do người gán đầu tiên chốt. Người sau dùng đúng số đó, để Track không đổi kích thước tại frame gối (khối ở frame gối luôn lấy từ người trước).
- **Ngưỡng 10 điểm cần cách kiểm cụ thể:** đếm điểm trong khối thay vì ước bằng mắt, nhất là với người đi bộ ở xa (~35–40 m).
- **Vùng xám của Occluded:** vật còn 1–9 điểm thì bật `Q` hay dùng `occlusion = 2`. Guideline hiện chỉ nói 0 điểm và ≥ 10 điểm.
- **Thuộc tính chỉ chọn từ danh sách CVAT,** không sửa JSON bằng tay (một tệp có giá trị `c?` thay cho `có`).
- **Phân biệt Car / Van bằng chiều cao:** ~1,5 m là Car, ~2 m là Van, kèm đối chiếu ảnh camera.
