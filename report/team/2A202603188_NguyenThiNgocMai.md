# Báo cáo cá nhân — NguyenThiNgocMai-2A202603188

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Ngọc Mai
- MSSV: 2A202603188
- Email: (không công khai)
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16 (Phase 1 khúc này do Trinh gán thay, xem mục 3)
- Vai trò trong nhóm: QC (biên bản kiểm chéo `KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Giữ vai QC: kiểm chéo khúc của người kế tiếp (người 4 kiểm người 5, Sang, frame 16–24) và ghi lỗi vào `KIEM_CHEO.md` gồm frame, vật, vấn đề và trạng thái sửa.
- Theo dõi chủ khúc sửa lỗi và cập nhật cột "Đã sửa" trong biên bản.
- Phase 2: khúc 11–16 (`nop_bai/p2/4.json`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán frame 0 và frame 12 để đối chiếu cách gán với nhóm.
- **Phase 1 (cuboid):** Mai gán nhầm khúc frame 0–3 (và frame 12) vì làm theo bản phân công cũ trong lộ trình HTML, khi đó Mai là người 1. Nhóm quyết định không phân lại: Trinh gán khúc 11–16 thay Mai (`nop_bai/p1/4.json`, commit `c29b718`), bản 0–3 của Mai dùng để kiểm chéo khúc 0–3.
- **Kiểm chéo & sửa lỗi:** Kiểm khúc 16–24 của Sang (`nop_bai/p1/5.json`), có dùng công cụ AI đọc số liệu point cloud (số điểm LiDAR trong khối, khoảng cách, kích thước, góc nghiêng) để rà lỗi. Ghi 6 lỗi vào `KIEM_CHEO.md` (commit `057a5e3`):
  1. Truck `gid` 1 cách xe 40,1–47,2 m ở frame 17–24, vượt giới hạn 40 m → đặt Outside tại frame 17 (`QUYET_DINH` #10).
  2. Car đen đỗ lề trái `gid` 3 bị sót ở frame 23–24: frame 21–22 xe bị Van đi ngang che (0 điểm), frame 23–24 hiện lại (211 và 2537 điểm) → kéo Track đến frame 24, Occluded ở frame 21–22.
  3. Pedestrian `gid` 19 có 0 điểm ở frame 21–23 và 7 điểm ở frame 24, dưới ngưỡng 10 điểm → xóa Track, bỏ `gid` 19 khỏi `SO_ID.csv`.
  4. Thuộc tính `uncertain` bị lỗi chữ `c?` → đổi thành `có` (`QUYET_DINH` #8).
  5. Hai người đi bộ nhóm xa dài 0,81 m, vượt 0,6 ± 0,2 m (`QUYET_DINH` #7) → thu về 0,60 m.
  6. Van frame 20 bị nghiêng (rx/ry khác 0) → đặt cuboid nằm phẳng.

  Cả 6 lỗi đã được sửa ở Phase 2 (commit `834b7c3`).
- **Phase 2 (tracking & `gid`):** Track khúc 11–16 được dựng bằng công cụ theo `SO_ID.csv` (có Lab Coach và cả nhóm đồng ý, ghi trong `TEAM.md`): 17 Track, `gid` 1–17. Sau kiểm chéo của Tiến (người 3 → 4), Car đỗ `gid` 17 được thêm keyframe frame 12–16.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p2/goc/4.json` (Phase 1 khúc 11–16 do Trinh gán: `nop_bai/p1/goc/4.json`)
- Bản sau sửa: `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md` (dòng người kiểm 4 → 5), `QUYET_DINH.md` #8, #10, `SO_ID.csv`, `TEAM.md`

## 5. Tự đánh giá và bài học rút ra

- **Làm tốt:** Trong vai QC, mình bắt được các lỗi ảnh hưởng nhiều frame: Truck vượt 40 m ở 8 frame (17–24), Car bị Van che rồi hiện lại nhưng bị sót ở frame 23–24, và khối người đi bộ không có điểm LiDAR (nhóm bỏ được `gid` 19 sai). Biên bản `KIEM_CHEO.md` giúp cả nhóm theo dõi lỗi nào đã sửa, lỗi nào chưa.
- **Chưa tốt:** Mình gán nhầm khúc 0–3 vì xem bản lộ trình HTML cũ, không để ý Trinh đã đổi thứ tự STT. Trinh phải gán thêm khúc 11–16 thay mình.
- **Bài học phối hợp:** Lần sau, trước khi gán, mình sẽ nhắn vào nhóm khúc mình làm để mọi người xác nhận rồi mới bắt đầu.
- **Bài học gán nhãn:** Mình mở CVAT ở frame 21 và thấy khối người đi bộ ở x≈21, y≈7,2 bên trong không có điểm LiDAR nào. Từ đó mình hiểu luật "từ 10 điểm trở lên" giúp loại khối gán nhầm vào chỗ trống, và vật bị che hẳn rồi hiện lại (như Car `gid` 3) phải giữ một Track, bật Occluded thay vì bỏ sót hay cấp `gid` mới.
- **Dùng AI:** Mình dùng AI đọc số liệu point cloud trong tệp của Sang (số điểm trong khối, khoảng cách, kích thước, góc nghiêng) để rà lỗi, sau đó tự mở CVAT kiểm lại trước khi ghi vào biên bản.
