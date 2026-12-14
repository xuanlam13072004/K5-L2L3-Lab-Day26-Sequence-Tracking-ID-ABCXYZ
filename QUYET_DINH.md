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
