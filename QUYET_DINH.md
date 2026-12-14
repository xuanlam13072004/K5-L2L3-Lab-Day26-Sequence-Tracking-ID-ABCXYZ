# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | F9–F10, xe buýt trắng lớn ≈(33; 0,4), dài 5,9–6,2 m, cao 2,6–2,8 m | Có gán không? | Bỏ, không gán. Kích thước vượt ngưỡng Car/Van của guideline và chỉ thấy được mặt trước nên không xác định được chiều dài thật. | Nguyễn Bình Anh |
| 2 | Mọi frame, vật bị cắt mép ảnh 2D | Gán hay bỏ? | Gán nếu còn ≥ 10 điểm LiDAR và bật `truncated = có`. Còn dưới 10 điểm thì bỏ. | Nguyễn Bình Anh |
| 3 | Mọi frame, vật nằm hoàn toàn ngoài khung ảnh 2D | Gán hay bỏ? | Bỏ, không gán, kể cả khi point cloud vẫn còn điểm. | Nguyễn Bình Anh |
| 4 | F12, xe ≈(30,3; 3,5), kích thước 4,4 × 1,85 × 1,95 m | Lớp Car hay Van? | Van. Cao khoảng 1,95 m tính từ mặt đường, vượt chiều cao sedan (Car 1,5 m). | Nguyễn Bình Anh |
| 5 | F12, cụm người đi bộ bên phải, x ≈ 15–16, y = -5,2 đến -8,3 | Gán mấy khối? | 5 khối, mỗi người một cuboid, không gộp. | Nguyễn Bình Anh |
| 6 | Mọi frame, vật đứng trên vỉa hè | Đáy cuboid đặt ở đâu? | Đáy chạm đúng mặt vỉa hè ngay dưới chân vật, không kéo xuống mặt đường. | Nguyễn Bình Anh |
| 7 | Mọi frame, người đi bộ đang bước | Khối ôm cả sải chân hay chỉ thân người? | Ôm cả sải chân ở frame người đang bước, theo cách gán khúc của người 1 (frame 0–4). Các khúc khác và frame gối làm theo cách này. | Nguyễn Xuân Lam |
| 8 | Phase 2, `gid` 12, 13, 15 (Pedestrian phải ≈(21,9; 8,0) và (21,9; 8,6), Cyclist ≈(25,5; 4,2)) | Cấp `gid` từ frame nào? | Cấp bắt đầu từ F4. Ba vật này có mặt từ F0 nhưng khúc F0–F4 của STT 1 chưa nối Track nên chưa có `gid`; khúc sau nối tiếp từ F4 trở đi. | Nguyễn Bình Anh |
| 9 | `SO_ID.csv`, số 14 | Có dùng `gid` 14 không? | Để trống. Số 14 không gán cho vật nào, các `gid` đã cấp là 1–13 và 15–17; không dồn lại số để tránh lệch với Track đã có. | Nguyễn Bình Anh |
| 10 | F9, vật thể đi qua frame gối 9 từ khúc 4–9 sang 9–15 | Dùng lại `gid` cũ hay cấp `gid` mới? | Giữ nguyên `gid` cũ đã có ở khúc trước, không cấp số mới và không tạo dòng trùng trong `SO_ID.csv`. | Lê Quang Vinh |
| 11 | F9–F15, vật thể bị che khuất tạm thời ở một số frame trên point cloud | Gắn cờ gì khi gộp Track? | Vẫn giữ chung một Track và bật `Occluded` (`Q` hoặc `/`) ở các frame bị che thay vì ngắt ID. | Lê Quang Vinh |
| 12 | F15, vật thể đi tiếp sang frame gối 15 nối với khúc 15–24 | Đồng bộ `gid` với STT 4 thế nào? | Giữ nguyên `gid` hiện tại ở frame 15 và đối chiếu trực tiếp với STT 4 để khúc 15–24 dùng đúng số `gid` này. | Lê Quang Vinh |
