# Báo cáo cá nhân — NguyenBinhAnh-2A202604063

## 1. Thông tin thành viên

- Họ tên: Nguyễn Bình Anh
- MSSV: 2A202604063
- Email: binhybc0@gmail.com
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`), gán nhãn khúc 4–9, đối chiếu frame gối 4 (với STT 1) và 9 (với STT 3), kiểm chéo khúc 9–15

## 2. Phần việc phụ trách

- Hiệu chỉnh độc lập hai frame mẫu 0 và 12 để thống nhất tiêu chuẩn gán nhãn trong nhóm.
- Gán nhãn 3D cuboid (Phase 1) cho toàn bộ vật thể trong khúc frame 4–9, gồm cả hai frame biên gối 4 và 9.
- Giữ `QUYET_DINH.md`: ghi lại các ca khó, cách chốt và frame ví dụ để cả nhóm dùng chung một tiêu chuẩn.
- Phase 2: nối Track, giữ `gid` ổn định qua các frame, cấp `gid` mới cho các vật chưa có số trong `SO_ID.csv`.
- Kiểm chéo khúc 9–15 của STT 3 (`nop_bai/p2/3.json`) và đối chiếu frame gối 4 với STT 1 (`nop_bai/p2/1.json`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán nhãn hai frame mẫu trên CVAT. Frame 0 có 15 vật (11 `Pedestrian`, 3 `Car`, 1 `Cyclist`), frame 12 có 12 vật (7 `Pedestrian`, 3 `Car`, 1 `Cyclist`, 1 `Van`). Các điểm bất đồng với thành viên khác chủ yếu nằm ở cách chốt lớp xe lớn (`Car` hay `Van`), cách gộp cụm người đi bộ và vị trí đáy cuboid với vật đứng trên vỉa hè; cả ba điểm này đều đã được ghi thành quy tắc trong `QUYET_DINH.md`.

- **Phase 1 (cuboid):** Hoàn thành khúc 4–9 với 78 cuboid: 53 `Pedestrian`, 14 `Car`, 6 `Cyclist`, 5 `Van`. Số vật mỗi frame: F4 = 13, F5 = 15, F6 = 13, F7 = 12, F8 = 13, F9 = 12. Bản gốc `nop_bai/p1/goc/2.json` và bản nộp `nop_bai/p1/2.json` trùng khớp nội dung.

- **Phase 2 (tracking & `gid`):** Nối 15 Track (`Car` 2, `Pedestrian` 11, `Cyclist` 1, `Van` 1) cho khúc 4–9, giữ `gid` 1–11 do STT 1 đã cấp và cấp mới `gid` 12, 13, 15, 16, 17 trong `SO_ID.csv`. Số vật mỗi frame ở Phase 2 khớp với Phase 1: F4 = 13, F5 = 15, F6 = 14, F7 = 13, F8 = 13, F9 = 12. Các Track `gid` 5, 6, 7 được đánh dấu `Outside` đúng frame cuối cùng còn thấy vật thay vì kéo dài vô ích.

- **Kiểm chéo & sửa lỗi:** Đối chiếu khúc 9–15 của STT 3 (`nop_bai/p2/3.json`). Kết quả: 17 Track phủ F9–F15 nhưng toàn bộ thuộc tính `gid` còn rỗng, cả ở mức Track lẫn mức shape, nên chưa thể ghép nối với khúc trước. Tại frame gối 9, các vật trùng khớp tốt (lệch tâm 0,07–0,21 m, kích thước lệch dưới 0,2 m), nhưng `nop_bai/p2/3.json` có thêm 4 vật mà `2.json` không có: 1 `Car` ở (31,6; 6,2) và 3 `Pedestrian` phía phải ở (14,8; -6,7), (14,8; -7,4), (14,3; -8,3). Ngược lại `2.json` có `gid` 16 ở (21,9; -9,2) mà `3.json` không có. Ngoài ra 3 `Pedestrian` phía phải trong `3.json` ở F9 đều mang cùng một kích thước 0,73 × 0,61 × 1,70 và cùng cờ `occlusion = 0`, khác với `2.json` nơi 3 người này có kích thước và độ che khuất khác nhau; cần STT 3 kiểm tra lại.

- **Đối chiếu frame gối 4 với STT 1:** 10 Track của `nop_bai/p2/1.json` tại F4 khớp với `2.json` (lệch tâm 0,01–0,10 m). `2.json` có thêm 3 vật là `gid` 12, 13 (`Pedestrian` phía phải) và `gid` 15 (`Cyclist`) vì khúc F0–F4 của STT 1 chưa nối Track cho 3 vật này.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành cả hai giai đoạn cho khúc 4–9 và giữ được tính liên tục của `gid` tại hai frame gối 4 và 9. Hạn chế còn lại: frame hiệu chỉnh 12 trong `nop_bai/p1/2.json` mới có 1 trong 5 người của cụm đi bộ phía phải (x ≈ 15–16, y = -5,2 đến -8,3) mà nhóm đã chốt là gán đủ 5 khối; cần bổ sung trước khi ghép toàn cục.
- **Bài học rút ra:**
  - Ở frame gối giữa hai người, phải so cả số lượng vật lẫn `gid` chứ không chỉ so vị trí. Lệch tâm nhỏ vẫn có thể che mất việc thiếu hẳn một vật.
  - Track để `Outside` đúng lúc vật biến mất giúp sổ `gid` sạch hơn so với việc kéo Track dài thêm vài frame.
  - Một file Phase 2 có Track đẹp nhưng thiếu `gid` thì không ghép được với ai, nên bước điền `gid` phải làm ngay sau khi nối Track, trước khi xuất file.
