# Báo cáo cá nhân — LeQuangVinh-04059

## 1. Thông tin thành viên

- Họ tên: Lê Quang Vinh
- MSSV: 04059
- Email: 26ai.vinhlq@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Thành viên gán nhãn khúc 9–15, giữ sổ ID (`SO_ID.csv`), đối chiếu frame gối 9 và 15, kiểm chéo khúc 15–24

## 2. Phần việc phụ trách

- Thực hiện hiệu chỉnh độc lập tại frame 0 và frame 12 để thống nhất tiêu chuẩn gán nhãn toàn nhóm.
- Gán nhãn 3D cuboid (Phase 1) cho toàn bộ đối tượng xuất hiện trong khúc frame 9–15 (bao gồm cả hai frame biên gối nhau 9 và 15).
- Quản lý và cập nhật sổ ID chung của nhóm (`SO_ID.csv`), bảo đảm nguyên tắc cấp `gid` số nguyên dương không trùng lặp và không bỏ sót.
- Đối chiếu khớp nối `gid` tại frame gối 9 (với thành viên STT 2 phụ trách khúc 4–9) và frame gối 15 (với thành viên STT 4 phụ trách khúc 15–24).
- Thực hiện kiểm chéo khúc frame 15–24 (do STT 4 phụ trách) và phối hợp xử lý các khác biệt phát hiện qua báo cáo kiểm tra.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Hoàn thành gán nhãn độc lập hai frame mẫu 0 và 12 trên CVAT, đối chiếu chéo với các thành viên trong nhóm để thống nhất tiêu chí nhận diện lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), kích thước box 3D trên point cloud và cách gắn cờ `occlusion`, `truncated`, `uncertain` trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành vẽ và căn chỉnh 3D cuboid trên ba hình chiếu (Top, Side, Front) đối chiếu ảnh camera cho toàn bộ đối tượng trong khúc frame 9–15 (tổng cộng [X] khối cuboid), xuất và lưu trữ đầy đủ bản gốc `nop_bai/p1/goc/3.json` và bản nộp `nop_bai/p1/3.json`.
- **Kiểm chéo & sửa lỗi:** Rà soát các dòng sai lệch liên quan đến khúc 9–15 và hai frame gối 9, 15 trong `khac_biet_p1.csv` / `khac_biet_p2.csv` để chỉnh sửa bổ sung trên CVAT; đồng thời kiểm tra chéo khúc 15–24 của STT 4 và ghi nhận kết quả vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp Track (`CUBOID TRACK`) cho các đối tượng xuất hiện từ 2 frame trở lên trong khúc 9–15 (và giữ `CUBOID SHAPE` kèm `gid` cho các đối tượng 1-frame ở biên), gắn cờ `Occluded` / `Outside` đúng thực tế, cập nhật sổ `SO_ID.csv`, điền `gid` đồng bộ qua frame gối 9 và 15, kiểm tra bằng chế độ *Color by → Instance* và xuất bản gốc `nop_bai/p2/goc/3.json` cùng bản nộp `nop_bai/p2/3.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đúng tiến độ và đầy đủ các đầu việc được phân công ở cả hai giai đoạn Phase 1 và Phase 2, bảo đảm tính nhất quán của `gid` tại các frame chuyển tiếp 9 và 15 cũng như sự rõ ràng của sổ `SO_ID.csv`.
- **Bài học rút ra:**
  - Việc kết hợp đối chiếu đồng thời ba góc nhìn point cloud (Top, Side, Front) với ảnh camera giúp giảm đáng kể sai lệch kích thước và hướng của box 3D đối với các vật thể ở xa hoặc bị che khuất một phần.
  - Ở các frame gối giữa các thành viên, việc đối chiếu sớm `SO_ID.csv` và kiểm tra trực quan bằng *Color by → Instance* giúp phát hiện nhanh các trường hợp đứt Track hoặc lệch `gid` trước khi chạy ghép toàn cục bằng `tools/ghep.py`.