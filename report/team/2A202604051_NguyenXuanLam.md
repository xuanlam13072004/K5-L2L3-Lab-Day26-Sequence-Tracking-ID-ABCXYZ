# Báo cáo cá nhân — NguyenXuanLam-2A202604051

## 1. Thông tin thành viên

- Họ tên: Nguyễn Xuân Lam
- MSSV: 2A202604051
- Email: 26ai.lamnx@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Quản lý repo nhóm, điền `TEAM.md`, chép `SO_ID.csv` và `KIEM_CHEO.md` từ `mau/` ra thư mục gốc.
- Gán cuboid Phase 1 cho khúc frame 0–4, gồm cả frame gối 4 với STT 2.
- Ghép tệp của cả nhóm bằng `tools/ghep.py`, tạo `nop_bai/p1/nhom.json` và commit mốc `Phase 1`.
- Phase 2: gộp Track cho khúc 0–4 và cấp `gid` đầu tiên cho nhóm.
- Kiểm chéo khúc 4–9 của STT 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 (nằm trong khúc của mình) rồi so với nhóm; không gán frame 12. Sau buổi hiệu chỉnh, chốt thêm quy ước người đi bộ đang bước thì khối ôm cả sải chân, ghi ở dòng 7 của `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Gán 54 cuboid cho frame 0–4 (44 `Pedestrian`, 10 `Car`); số vật mỗi frame: F0 = 11, F1 = 11, F2 = 11, F3 = 11, F4 = 10. Trong quá trình làm đã bỏ 4 người đi bộ ở phía x âm vì không thấy trong ảnh camera (theo quyết định 3 trong `QUYET_DINH.md`). Bản gốc `nop_bai/p1/goc/1.json` trùng với bản nộp `nop_bai/p1/1.json`.
- **Ghép Phase 1:** Chạy `tools/ghep.py` với 4 tệp, được 316 khối và 34 dòng trong `khac_biet_p1.csv` (18 dòng lệch kích thước quá 15%, 11 dòng chỉ một người gán, 3 dòng lệch hướng, 2 dòng khác lớp). Nhóm quyết định ghép luôn, không sửa thêm; `tools/kiem_tra.py --phase 1 --so-nguoi 4` báo 0 lỗi; commit `Phase 1` là `db5dcc3`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 4–9 của STT 2. Phát hiện một số vật Anh gán mà khúc của mình không gán, rõ nhất ở frame gối 4: 2 `Pedestrian` ở khoảng (21,9; 8,0) và (21,9; 8,6), 1 `Cyclist` ở khoảng (25,5; 4,2). Ở frame 0, Anh còn gán thêm 1 `Car` ở khoảng (31,6; 6,4). Các vật này chưa được bổ sung vào khúc 0–4 trước mốc `Phase 1`.
- **Phase 2 (tracking & `gid`):** Gộp 11 Track cho khúc 0–4 (2 `Car`, 9 `Pedestrian`), mỗi Track liền mạch từ frame 0 đến 4; người đi bộ `gid` 8 được đặt `Outside` tại frame 4. Cấp `gid` 1–11 và ghi vào `SO_ID.csv` để STT 2 nhận tiếp từ frame gối 4.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm: `nop_bai/p1/nhom.json` (commit `db5dcc3`)
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md` (dòng 7), `SO_ID.csv` (`gid` 1–11)

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Làm tốt ở độ khít của box. Chưa tốt với những vật nhỏ, nên khúc 0–4 còn sót một số vật mà thành viên khác đã gán.
- **Bài học rút ra:** Ở frame gối, phải so cả số lượng vật lẫn `gid`, không chỉ so vị trí.
