# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 3 (Lê Quang Vinh) → STT 4 | 15–24 | Toàn bộ vật thể khúc 15–24 | Đã rà box 3D, lớp đối tượng và quy ước che khuất/cắt mép; không phát hiện sai lệch | Đạt |
| Phase 2 | STT 3 (Lê Quang Vinh) → STT 4 | 15 | Các Track qua frame gối 15 | Đã đối chiếu khớp `gid` từ khúc 9–15 sang 15–24; đồng bộ đúng với `SO_ID.csv` | Đạt |
| Phase 2 | STT 3 (Lê Quang Vinh) → STT 4 | 15–24 | Toàn bộ Track khúc 15–24 | Đã kiểm tra tính liên tục của Track và cờ `Occluded`/`Outside`; không có đứt/lệch ID | Đạt |
| Phase 1 | STT 1 (Nguyễn Xuân Lam) → STT 2 | 0, 4 | 2 `Pedestrian` ≈(21,9; 8,0) và (21,9; 8,6), 1 `Cyclist` ≈(25,5; 4,2) ở F4; 1 `Car` ≈(31,6; 6,4) ở F0 | STT 2 gán các vật này nhưng khúc 0–4 của STT 1 không gán; lệch kích thước người đi bộ quá 15% ở F4 | Chưa sửa trước mốc Phase 1; quy ước kích thước chốt ở dòng 7 `QUYET_DINH.md`, 3 vật được STT 2 cấp `gid` 12, 13, 15 từ F4 |
