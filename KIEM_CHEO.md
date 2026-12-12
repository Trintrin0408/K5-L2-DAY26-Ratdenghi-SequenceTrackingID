# Biên bản kiểm chéo

Nguồn: `khac_biet_p1.csv` lần ghép đầu (56 dòng, 12/12 20:29) và `khac_biet_p2.csv`; kiểm thêm số điểm LiDAR trong từng khối Phase 2. Sửa bằng công cụ có Lab Coach đồng ý, chi tiết từng thay đổi trong `nhat_ky_sua_p1.csv`. Phase 1 đã sửa xong trước commit `Phase 1` (`cf775c4`).

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 1 → 2 | 3 | Xe lớn làn giữa (`gid` 1) | Khác lớp: Truck / Van | Có: khúc 3–7 đổi thành Truck (`QUYET_DINH` #2) |
| P1 | 1 → 2 | 3 | 7 vật: 4 Pedestrian (x≈35 và x≈21,6), 1 Car x≈38,3, 1 Cyclist x≈27 | Chỉ người 2 gán | Có: bổ sung vào khúc 0–3 (đủ ≥ 10 điểm, ≤ 40 m) |
| P1 | 1 → 2 | 3 | 6 Pedestrian cụm x≈12–13 và x≈20; Car đỗ x≈24,1 | Kích thước lệch quá 15% | Có: thống nhất theo bản gần bảng kích thước, áp cho cả chuỗi frame |
| P1 | 2 → 3 | 7 | Xe lớn làn giữa (`gid` 1) | Khác lớp: Van / Truck | Có: khúc 3–7 đổi thành Truck |
| P1 | 2 → 3 | 7 | 3 Pedestrian (x≈13,7–21,4, y≈−7,4 đến −9,2) | Chỉ người 3 gán | Có: bổ sung vào khúc 3–7 |
| P1 | 2 → 3 | 7 | 7 Pedestrian cụm x≈14 và x≈34 | Kích thước lệch quá 15% (5), hướng lệch quá 15° (2) | Có: kích thước thống nhất; hướng xoay theo hướng di chuyển |
| P1 | 3 → 4 | 11 | 9 Pedestrian cụm x≈15, x≈23 và x≈32 | Kích thước lệch quá 15% | Có: khúc 11–16 theo kích thước khúc 7–11 |
| P1 | 3 → 4 | 11 | Car đỗ x≈31,6, y≈6,4 (`gid` 17) | Chỉ người 3 gán | Có: bổ sung vào khúc 11–16 |
| P1 | 4 → 5 | 16 | 8 vật: 6 Pedestrian x≈16–24, Car x≈15,4, Cyclist x≈13,1 | Chỉ người 4 gán | Có: bổ sung vào khúc 16–24 |
| P1 | 4 → 5 | 16 | Xe đỗ x≈23,4, y≈6,5 (`gid` 3) | Khác lớp: Car / Pedestrian | Có: khúc 16–24 đổi thành Car (`QUYET_DINH` #1) |
| P1 | 4 → 5 | 16 | Xe ngược chiều (`gid` 11) | Car / Van, khối khúc 11–16 nằm sau xe 0,9–2,5 m ở frame 13–16 | Có: đổi thành Van ở mọi khúc (`QUYET_DINH` #4), dời khối frame 13–16 về đám điểm |
| P1 | 4 → 5 | 16 | Truck (`gid` 1), 4 Pedestrian, Van | Kích thước lệch quá 15% | Có: Truck dài 6,15 m (`QUYET_DINH` #3), còn lại theo khúc 11–16 |
| P2 | 1 → 2 | 4 | Pedestrian `gid` 9 | Chỉ còn ~3 điểm, giữa Track | Có: bật Occluded ở frame 4, keyframe frame 5 bỏ Occluded (`QUYET_DINH` #9) |
| P2 | 1 → 2 | 4–6 | Pedestrian `gid` 4 và 9 | Bật Occluded dù còn 39–166 điểm | Có: bỏ Occluded |
| P2 | 2 → 3 | 3–11 | Mọi Track khúc 3–7 và 7–11 | Kích thước đổi giữa frame gối | Có: một kích thước cho mỗi `gid` trên cả chuỗi |
| P2 | 3 → 4 | 8–24 | `gid` 17 (Car đỗ x≈31) | Không có khối frame 12–20 (Phase 1 thiếu) | Có (Phase 2): thêm keyframe frame 12–16 (27–67 điểm), Occluded frame 17–20 (0 điểm) |
| P2 | 3 → 4 | 3–20 | `gid` 13 | `SO_ID.csv` ghi frame cuối 24, thực tế 20 | Có: sửa `SO_ID.csv` |
| P2 | 4 → 5 | 21–24 | Pedestrian `gid` 19 (x≈21–23, y≈6,5–7,2) | 0–5 điểm LiDAR, dưới ngưỡng 10 điểm | Có: xóa Track `gid` 19 và bỏ khỏi `SO_ID.csv` (theo kiểm chéo của Mai) |
| P2 | 4 → 5 | 16–24 | Khúc 16–24 | Giá trị thuộc tính lỗi `c?` | Có: đổi thành `có` |
| P2 | 5 → 1 | 3 | Pedestrian `gid` 4, 6, 9, 13, 14 và Van `gid` 11 (bản Trinh tự làm) | Kích thước lệch quá 15% so với khúc 3–7 | Có: `nop_bai/p2/1.json` đồng bộ kích thước theo `gid`; `goc/1.json` giữ nguyên |
| P2 | 5 → 1 | 0–2 | `gid` 10, 12–16 | Track bắt đầu từ frame 0, trong khi `SO_ID.csv` ghi frame đầu 3 | Có, theo hướng ngược lại (Trinh chốt, xem `QUYET_DINH.md` mục 11): 7 vật thỏa ≤ 40 m và ≥ 10 điểm ở frame 0–2 nên giữ khối frame 0–2 trong `nop_bai/p2/1.json`; sửa `SO_ID.csv` `frame_dau` gid 10, 12–16 = 0, gid 11 = 1 |
| 1 | Mai (4) → Sang (5) | 17–24 | Truck làn giữa (gid 1) | Xe cách 40,1 m (f17) đến 47,2 m (f24), vượt giới hạn 40 m mà vẫn gán. Phải dừng ở f16 (39,3 m) | Có (Phase 2): Outside tại f17; `SO_ID.csv` `frame_cuoi` gid 1 = 16 |
| 1 | Mai (4) → Sang (5) | 23–24 | Car đen đỗ lề trái x≈23, y≈6,9 (gid 3) | Bỏ sót: f21–22 xe bị Van che (0 điểm) nhưng f23 có 211 điểm, f24 có 2537 điểm, không được gán | Có (Phase 2): Track gid 3 kéo đến f24, Occluded f21–22; `SO_ID.csv` `frame_cuoi` gid 3 = 24 |
| 1 | Mai (4) → Sang (5) | 21–24 | Pedestrian x≈21→23, y≈7,2→6,6 (gid 19) | 0 điểm ở f21–23, 7 điểm ở f24 (< 10 điểm); nhiều khả năng gán nhầm vào chỗ Car bị che | Có (Phase 2): xóa Track gid 19, bỏ khỏi `SO_ID.csv` |
| 1 | Mai (4) → Sang (5) | 16–24 | Car x≈23 và các Pedestrian vỉa hè trái | Thuộc tính `uncertain` là `c?` (lỗi chữ), không phải `có`; trái `QUYET_DINH.md` mục 8 | Có (Phase 2): đổi thành `có` trong mọi tệp ghép |
| 1 | Mai (4) → Sang (5) | 16–24 | 2 Pedestrian nhóm xa vỉa hè phải (y≈−3,7 và −4,5) | Khối dài 0,81 m, vượt 0,6 ± 0,2 m theo `QUYET_DINH.md` mục 7 | Có (Phase 2): `gid` 15, 16 dài 0,60 m ở mọi khúc |
| 1 | Mai (4) → Sang (5) | 20 | Van x≈22,2 | Khối bị nghiêng (rx/ry khác 0), cuboid phải nằm phẳng | Có (Phase 2): rx = ry = 0 cho mọi khối trong các tệp ghép |
