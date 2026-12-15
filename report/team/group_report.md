# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: ABCXYZ
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Mỗi thành viên gán độc lập frame hiệu chỉnh rồi so với nhau. Frame 0 của STT 2 có 15 vật (11 `Pedestrian`, 3 `Car`, 1 `Cyclist`); frame 0 của STT 1 lúc đầu có 15 vật nhưng khác thành phần (13 `Pedestrian`, 2 `Car`), lệch nhau 8 vật khi so theo vị trí. Các điểm bất đồng chính nằm ở lớp xe lớn (`Car` hay `Van`), cách gán cụm người đi bộ, vật ngoài khung ảnh và vị trí đáy cuboid trên vỉa hè.

Nhóm chốt 12 quy ước trong `QUYET_DINH.md`: 6 quy ước từ bước hiệu chỉnh (bỏ xe buýt F9–F10, vật cắt mép ảnh, vật ngoài khung ảnh, xe F12 là `Van`, cụm 5 người đi bộ, đáy trên vỉa hè), 1 quy ước về kích thước người đi bộ (ôm cả sải chân) và 5 quy ước cho Phase 2 về cách cấp và nhận `gid` qua frame gối, `gid` 14 bỏ trống và cờ `Occluded`.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 34 | 34 | Kích thước lệch quá 15% (18 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 68 | 68 | Thiếu `gid` (23 dòng: 17 ở khúc STT 3, 6 ở khúc STT 4) |

Phase 1: nhóm quyết định ghép luôn để kịp mốc, không sửa thêm; 34 dòng gồm 18 lệch kích thước, 11 vật chỉ một người gán, 3 lệch hướng và 2 khác lớp. Bản ghép có 316 khối, `tools/kiem_tra.py --phase 1` báo 0 lỗi (commit `db5dcc3`).

Phase 2: bản ghép có 39 Track. Ngoài 23 dòng thiếu `gid`, còn 11 dòng `khác gid` tại frame gối 9 (do khúc STT 3 chưa điền `gid`), 18 dòng chỉ một người gán và 16 dòng lệch kích thước hoặc hướng.

## 4. Ba ca khó nhất

1. **Xe buýt trắng lớn ở F9–F10, ≈(33; 0,4).** Kích thước 5,9–6,2 m × cao 2,6–2,8 m, vượt ngưỡng `Car`/`Van` nhưng chỉ thấy mặt trước nên không xác định được chiều dài thật. Nhóm chốt bỏ, không gán (`QUYET_DINH.md` dòng 1). Khi ghép Phase 1 vẫn còn 1 dòng "chỉ người 3 gán" cho vật này ở F9.
2. **Xe ≈(30,3; 3,5), `Car` hay `Van`.** Cao khoảng 1,95 m từ mặt đường, cao hơn sedan. Nhóm chốt `Van` (dòng 4), nhưng ở F9 và F15 vẫn có 2 dòng khác lớp giữa các khúc kề nhau.
3. **Kích thước người đi bộ đang bước.** Khúc 0–4 ôm cả sải chân (dài 0,8–1,0 m), khúc 4–9 vẽ sát thân (khoảng 0,6 m), gây phần lớn số dòng lệch kích thước ở frame gối 4. Nhóm chốt ôm cả sải chân (dòng 7).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Thêm vào guideline một kích thước chuẩn cho người đi bộ đang bước, để không phải chốt giữa chừng.
- Ở frame gối, hai người kề nhau so cả số lượng vật, lớp và `gid`, không chỉ so vị trí, trước khi xuất tệp.
- Điền `gid` ngay sau khi gộp Track và kiểm tra lại tệp xuất trước khi push; trong Phase 2 có 2 khúc nộp tệp còn trống `gid`.
- Chạy thử `tools/ghep.py` sớm, ngay khi có 2 tệp kề nhau, để sửa bất đồng trước mốc nộp.
