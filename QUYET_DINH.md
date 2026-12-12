# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0 và 12, hai xe đỗ lề trái (x≈15,7 và x≈24, y≈6) | Car hay Pedestrian? (Trinh: Car, Sang: Pedestrian 0,6 m, `uncertain = có`) | **Car.** Khối Car chứa 180–1575 điểm, khối Pedestrian 0,6 m chỉ có 0–31 điểm. Kích thước ~3,7–4,7 × 1,7 × 1,4–1,6 m khớp bảng Car. Hai xe đứng yên suốt chuỗi. | Trân |
| 2 | Frame 0 và 12, xe lớn làn giữa (frame 0 x≈23–26, frame 12 x≈33–36, y≈0,3) | Truck hay Van? (Trinh, Sang, Tiến: Truck; Trân: Van) | **Truck.** Rộng ~2,4–2,6 m, cao ~2,5 m, lớn hơn hẳn bảng Van (4,8 × 1,9 × 2). Ai đã gán Van ở khúc của mình thì sửa thành Truck. | Trân |
| 3 | Cùng xe Truck ở #2 | LiDAR chỉ thấy mặt sau (đám điểm dày ~0,6 m), vẽ dài bao nhiêu, đặt ở đâu? | Theo guideline "vẽ theo kích thước thật": **dài ≥ 6 m** (Trinh 5,76 m là quá ngắn). **Mặt sau khối trùng đám điểm** (frame 0 x≈22,9; frame 12 x≈32,8), thân xe kéo dài về phía trước. Dùng **một kích thước cố định** cho mọi frame. Khối frame 12 của Sang đang lệch ra sau đám điểm ~3 m, cần dời. | Trân |
| 4 | Frame 12, xe x≈30,3, y≈3,5 | Car hay Van? (Trinh: Car, Sang: Van) | **Van.** Cao ~2,0 m, rộng ~1,9–2,1 m, khớp bảng Van; Car chỉ cao ~1,5 m. Đối chiếu ảnh camera xác nhận thùng kín. | Trân |
| 5 | Frame 0, ba người xa (x≈36, y≈−3,8 / −4,6 / −5,4) | Có gán không? (chỉ Sang gán) | **Có gán.** Cách xe ~36 m (< 40 m), mỗi người có 20–32 điểm (≥ 10). Các frame sau làm tương tự khi vật còn thỏa hai điều kiện này. | Trân |
| 6 | Frame 0, người x≈40,8, y≈3,4 | Có gán không? (chỉ Sang gán) | **Không gán.** Cách xe 40,9 m (> 40 m) và chỉ có ~5 điểm (< 10). | Trân |
| 7 | Mọi frame, Pedestrian | Kích thước khối người đi bộ (có khối dài 0,75–1,08 m) | Ôm sát người: **dài × rộng ≈ 0,6 × 0,6 m** (lệch tối đa 0,2 m theo bước chân), cao theo đám điểm (~1,55–1,90 m). Không kéo dài khối theo cụm người đứng gần nhau. | Trân |
| 8 | Mọi frame, thuộc tính | Giá trị `uncertain` bị lỗi chữ thành `c?` trong tệp của Sang | Chỉ chọn giá trị từ danh sách trong CVAT (`có` / `không`), không sửa JSON bằng tay. Sang chọn lại các khối bị lỗi. | Trân |
| 9 | Frame 4, người đi bộ `gid` 9 (x≈20,7, y≈−9,2) | Vật còn 1–9 điểm giữa Track: bật Occluded hay dùng `occlusion = 2`? (guideline chỉ nói 0 điểm và ≥ 10 điểm) | **Bật Occluded (Q) ở đúng frame đó**, giữ khối ở vị trí nội suy, Track không đứt. Frame liền sau còn ≥ 10 điểm thì đặt keyframe bỏ Occluded. `gid` 9 frame 4 chỉ có ~3 điểm; frame 5–6 có 39–62 điểm. | Trân |
