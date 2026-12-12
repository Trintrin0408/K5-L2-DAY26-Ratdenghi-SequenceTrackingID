# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Mai (4) → Sang (5) | 17–24 | Truck làn giữa (gid 1) | Xe cách 40,1 m (f17) đến 47,2 m (f24), vượt giới hạn 40 m mà vẫn gán. Phải dừng ở f16 (39,3 m) | Chưa: Sang đặt Outside tại f17 ở Phase 2 |
| 1 | Mai (4) → Sang (5) | 23–24 | Car đen đỗ lề trái x≈23, y≈6,9 (gid 3) | Bỏ sót: f21–22 xe bị Van che (0 điểm) nhưng f23 có 211 điểm, f24 có 2537 điểm, không được gán | Chưa: Sang kéo Track gid 3 đến f24, Occluded ở f21–22 ở Phase 2; Tiến sửa `frame_cuoi` gid 3 thành 24 |
| 1 | Mai (4) → Sang (5) | 21–24 | Pedestrian x≈21→23, y≈7,2→6,6 (gid 19) | 0 điểm ở f21–23, 7 điểm ở f24 (< 10 điểm); nhiều khả năng gán nhầm vào chỗ Car bị che | Chưa: Sang xóa khối ở Phase 2; Tiến bỏ gid 19 khỏi `SO_ID.csv` |
| 1 | Mai (4) → Sang (5) | 16–24 | Car x≈23 và các Pedestrian vỉa hè trái | Thuộc tính `uncertain` là `c?` (lỗi chữ), không phải `có`; trái `QUYET_DINH.md` mục 8 | Chưa: Sang chọn lại `có` trong CVAT ở Phase 2 |
| 1 | Mai (4) → Sang (5) | 16–24 | 2 Pedestrian nhóm xa vỉa hè phải (y≈−3,7 và −4,5) | Khối dài 0,81 m, vượt 0,6 ± 0,2 m theo `QUYET_DINH.md` mục 7 | Chưa: Sang thu khối về ~0,6 m ở Phase 2 |
| 1 | Mai (4) → Sang (5) | 20 | Van x≈22,2 | Khối bị nghiêng (rx/ry khác 0), cuboid phải nằm phẳng | Chưa: Sang đặt rx = ry = 0 ở Phase 2 |
