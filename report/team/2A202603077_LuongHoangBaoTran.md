# Báo cáo cá nhân — LuongHoangBaoTran-2A202603077

## 1. Thông tin thành viên

- Họ tên: Lương Hoàng Bảo Trân
- MSSV: 2A202603077
- Email: (không công khai)
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–7
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`) và viết báo cáo nhóm (`report/team/group_report.md`)

## 2. Phần việc phụ trách

- Gán cuboid (Phase 1) và nối Track, gán `gid` (Phase 2) cho khúc frame 3–7, gồm hai frame gối 3 (với Trinh) và 7 (với Tiến).
- Giữ sổ quyết định: chốt các ca guideline chưa nói rõ và ghi vào `QUYET_DINH.md`.
- Tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** đối chiếu bản gán frame 0 và 12 của các thành viên, chốt 10 quy ước trong `QUYET_DINH.md` (lớp xe đỗ, Truck/Van, cách vẽ Truck khi chỉ thấy mặt sau, điều kiện gán vật ở xa, kích thước người đi bộ, cách nhập thuộc tính).
- **Phase 1 (cuboid):** gán khúc 3–7. Bản gốc (`nop_bai/p1/goc/2.json`) có 66 khối; bản sau khi sửa (`nop_bai/p1/2.json`) có 74 khối.
- **Kiểm chéo & sửa lỗi:** chạy `tools/ghep.py` và theo dõi `khac_biet_p1.csv` từ 56 dòng xuống 0; xử lý khác biệt ở các frame gối bằng công cụ tự động (có Lab Coach đồng ý, nhật ký trong `nhat_ky_sua_p1.csv`); push commit `Phase 1`.
- **Phase 2 (tracking & `gid`):** nối 16 Track trong khúc 3–7, điền `gid` 1–16 theo `SO_ID.csv`, đặt Outside ở frame 8; giữ một kích thước cho mỗi Track.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `report/team/group_report.md`, `nhat_ky_sua_p1.csv`, commit `Phase 1` (`cf775c4`)

## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá**

- Hoàn thành khúc 3–7 ở cả hai phase: 74 khối ở Phase 1, 16 Track có đủ `gid` ở Phase 2, khớp hoàn toàn với hai frame gối 3 và 7.
- Ở vai giữ guideline, đã chốt 10 quy ước có căn cứ đo được (số điểm LiDAR trong khối, kích thước so với bảng tham khảo). Nhờ vậy các bất đồng được xử lý nhanh và không phải tranh luận lại.
- Hạn chế: lần nộp Phase 1 đầu tiên bị sai (`2.json` rỗng, sau đó commit nhầm bản chưa sửa), làm cả nhóm chậm mốc Phase 1. Phần lớn chỉnh sửa khác biệt và Track Phase 2 được làm bằng công cụ (có Lab Coach đồng ý), nên phần gán tay trên CVAT của em ít hơn yêu cầu ban đầu của bài.

**Bài học rút ra**

1. **Kiểm tệp trước khi commit:** đếm số khối theo frame và so mã hash giữa `2.json` và `goc/2.json`. Chỉ cần làm vậy là đã tránh được cả hai lần nộp sai.
2. **Phân biệt rõ bản gốc và bản sửa:** `goc/` là bản xuất đầu tiên dùng để chấm điểm cá nhân, chỉ ghi một lần; mọi chỉnh sửa sau kiểm chéo chỉ ghi vào bản ngoài `goc/`.
3. **Frame gối quyết định chất lượng ghép:** khối ở frame gối luôn lấy từ người trước, nên nếu mỗi người tự chọn kích thước thì Track sẽ đổi kích thước ngay tại chỗ nối. Nhóm nên chốt một kích thước chuẩn cho mỗi vật ngay từ lúc cấp `gid`.
4. **Dùng số liệu để chốt bất đồng:** đếm điểm LiDAR trong khối cho biết ngay khối nào đặt đúng (ví dụ khối "người đi bộ" chỉ có 0–31 điểm thật ra là xe đỗ), nhanh và khách quan hơn biểu quyết.
5. **Khi LiDAR chỉ thấy một mặt của vật** (Truck nhìn từ phía sau), phải vẽ theo kích thước thật và căn theo mặt nhìn thấy, không co khối theo đám điểm.
