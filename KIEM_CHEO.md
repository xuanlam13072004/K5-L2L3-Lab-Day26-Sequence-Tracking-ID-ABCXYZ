# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 3 (Lê Quang Vinh) → STT 4 | 15–24 | Toàn bộ vật thể khúc 15–24 | Đã rà box 3D, lớp đối tượng và quy ước che khuất/cắt mép; không phát hiện sai lệch | Đạt |
| Phase 2 | STT 3 (Lê Quang Vinh) → STT 4 | 15 | Các Track qua frame gối 15 | Đã đối chiếu khớp `gid` từ khúc 9–15 sang 15–24; đồng bộ đúng với `SO_ID.csv` | Đạt |
| Phase 2 | STT 3 (Lê Quang Vinh) → STT 4 | 15–24 | Toàn bộ Track khúc 15–24 | Đã kiểm tra tính liên tục của Track và cờ `Occluded`/`Outside`; không có đứt/lệch ID | Đạt |
| Phase 1 | STT 1 (Nguyễn Xuân Lam) → STT 2 | 0, 4 | 2 `Pedestrian` ≈(21,9; 8,0) và (21,9; 8,6), 1 `Cyclist` ≈(25,5; 4,2) ở F4; 1 `Car` ≈(31,6; 6,4) ở F0 | STT 2 gán các vật này nhưng khúc 0–4 của STT 1 không gán; lệch kích thước người đi bộ quá 15% ở F4 | Chưa sửa trước mốc Phase 1; quy ước kích thước chốt ở dòng 7 `QUYET_DINH.md`, 3 vật được STT 2 cấp `gid` 12, 13, 15 từ F4 |
| Phase 2 | STT 2 (Nguyễn Bình Anh) → STT 3 | 9–15 | Toàn bộ Track trong `nop_bai/p2/3.json` (17 Track) | Cả 17/17 Track đều để trống thuộc tính `gid` (`""`); tại frame gối F9 dư 4 vật so với `2.json` (`Car` ở (31,6; 6,2) và 3 `Pedestrian` cụm phải); thiếu `gid` 16 ở (21,9; -9,2); 3 `Pedestrian` ở (33,x; -3,7 / -4,6 / -5,3) dùng chung kích thước 0,73×0,61×1,70 | Chưa sửa — đã ghi nhận để STT 3 bổ sung `gid` và rà lại box |
| Phase 1 | STT 2 (Nguyễn Bình Anh) → STT 1 | 4 | Các Track qua frame gối F4 trong `nop_bai/p2/1.json` | Khớp 10/11 Track (`gid` 1–7, 9–11); bổ sung `gid` 12, 13, 15 từ F4 do F0–F3 bên STT 1 chưa gán Track cho 3 vật này | Đạt — `gid` bổ sung khớp `SO_ID.csv` |
