# Báo cáo cá nhân — Day 26: Sequence Tracking ID

## I. Thông tin sinh viên

| Nội dung | Thông tin |
|---|---|
| Họ và tên | Nguyễn Tuấn Minh |
| MSSV | 2A202603349 |
| STT trong nhóm | 4 |
| Bài lab | Day 26 – Sequence Tracking ID |
| Vai trò được giao | QC; hỗ trợ viết báo cáo và kiểm tra hướng/kích thước |
| Phạm vi frame | 15–24 |
| Số thành viên | 4 |

Thông tin phân công được ghi trong `TEAM.md`. Báo cáo này phân biệt nhiệm vụ được giao với kết quả có thể xác minh trực tiếp từ các tệp hiện có.

## II. Mục tiêu công việc

Ở Phase 1, mục tiêu là tạo cuboid 3D cho các đối tượng thuộc frame 15–24, chọn đúng lớp, đặt vị trí và kích thước phù hợp với vật thể, đồng thời kiểm tra orientation trên point cloud và ảnh camera. Các thuộc tính `occlusion`, `truncated` và `uncertain` cần phản ánh tình trạng quan sát được; `gid` được để trống trong phase này.

Ở Phase 2, mục tiêu là nối các cuboid cùng một vật thành Track, duy trì cùng một `gid` cho vật đó qua các frame và bảo đảm tính nhất quán ở vùng frame gối. Với vai trò QC, em được phân công ghi nhận kiểm chéo, rà sai lệch hướng/kích thước và hỗ trợ tổng hợp báo cáo. Tuy nhiên, các tài liệu hiện có không xác nhận mọi thao tác QC đã được thực hiện.

## III. Môi trường và công cụ

- **CVAT và Docker:** `HUONG_DAN.md` mô tả quy trình dùng CVAT 2.81.0 chạy local bằng Docker và tạo task từ `cvat/d26_nhom_backup.zip`. Đây là thông tin quy trình trong repository; không có log xác nhận phiên bản CVAT/Docker thực tế trên máy khi gán nhãn.
- **Git/GitHub:** repository hiện ở nhánh `main`; tại thời điểm kiểm tra, `main` và `origin/main` cùng trỏ đến commit `584bb03` (`phase2 ng4`). Trạng thái Git trước khi tạo báo cáo này không có thay đổi chưa commit.
- **Python và script:** repository có `tools/ghep.py` để ghép dữ liệu và `tools/kiem_tra.py` để tự kiểm. Hướng dẫn của script yêu cầu Python 3.9 trở lên; phiên Python của môi trường kiểm tra repository là 3.14.
- **Dataset/task:** `data/NOTICE.md` ghi nguồn dữ liệu là KITTI Tracking Benchmark, đã được xử lý lại cho bài lab. Task backup có trong `cvat/d26_nhom_backup.zip`; tài liệu mô tả chuỗi gồm 25 frame, đánh số 0–24.

## IV. Quy trình thực hiện và bằng chứng trong repository

| Giai đoạn | Bằng chứng quan sát được | Kết quả xác minh |
|---|---|---|
| 1. Chuẩn bị repository và môi trường | Lịch sử Git và các tài liệu hướng dẫn | Repository có lịch sử commit cho Phase 1/2. Việc khởi chạy Docker/CVAT không có log để xác minh. |
| 2. Kiểm tra task và dữ liệu trên CVAT | `cvat/d26_nhom_backup.zip`, hướng dẫn tạo task | Có tệp backup và quy trình hướng dẫn; không có bằng chứng độc lập về thao tác kiểm tra task trên giao diện CVAT. |
| 3. Annotation cuboid Phase 1 | `nop_bai/p1/4.json` | Tệp có 117 shapes, với frame nhỏ nhất là 15 và lớn nhất là 24. |
| 4. Kiểm tra chất lượng annotation | `GUIDELINE.md`; không có bảng kết quả QC cá nhân | Có tiêu chí lớp, kích thước, hướng và thuộc tính; chưa xác minh được kết quả rà soát cụ thể của em. |
| 5. Kiểm tra chéo theo phân công | `TEAM.md`, `KIEM_CHEO.md` | Em được phân công kiểm tra khúc STT 1; `KIEM_CHEO.md` hiện chỉ có tiêu đề bảng, chưa có bản ghi kiểm chéo. |
| 6. Xuất dữ liệu bằng Backup Task | Tệp JSON có cấu trúc annotations; `HUONG_DAN.md` | JSON kết quả hiện có, nhưng không có log hoặc lịch sử CVAT chứng minh thao tác Backup Task. |
| 7. Lưu JSON cá nhân và bản gốc | `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`, `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json` | Các cặp file Phase 1 và Phase 2 giống hệt nhau theo nội dung byte; chưa thấy thay đổi sau kiểm tra trong các bản cá nhân hiện tại. |
| 8. Phase 2: chuyển thành Track và gán GID | `nop_bai/p2/4.json` | Có 6 tracks, nhưng thuộc tính `gid` của cả 6 track đều trống. |
| 9. Merge dữ liệu nhóm | `nop_bai/p1/nhom.json`; không có `nop_bai/p2/nhom.json` | Có bản ghép Phase 1; chưa có bản ghép Phase 2 trong đường dẫn nộp bài. |
| 10. Chạy script kiểm tra | Kết quả chạy `tools/kiem_tra.py` | Phase 1 đạt 0 lỗi, 0 cảnh báo. Phase 2 chưa đạt: 3 lỗi và 1 cảnh báo. |

Các bước trên được trình bày theo bằng chứng hiện có, không xem hướng dẫn quy trình là bằng chứng rằng một thao tác giao diện đã được thực hiện.

## V. Công việc cá nhân đã thực hiện

### Phase 1 — cuboid

Em được phân công khúc frame 15–24. Repository có `nop_bai/p1/4.json` và bản lưu trong `nop_bai/p1/goc/4.json`; mỗi file có 117 shapes thuộc các lớp `Car`, `Pedestrian` và `Van`, trải từ frame 15 đến frame 24. Công cụ tự kiểm Phase 1 xác nhận cấu trúc và các file bắt buộc của nhóm đáp ứng kiểm tra.

`GUIDELINE.md` quy định đối chiếu ba hình chiếu Top, Side, Front với ảnh camera, đặt đáy cuboid chạm mặt đường/vỉa hè, hướng khối theo đầu xe hoặc phía mặt người và gán các thuộc tính quan sát phù hợp. Các tệp kết quả cho thấy có annotation, nhưng không lưu lại checklist hay biên bản rà riêng về class, vị trí, orientation, kích thước, che khuất hoặc vật bị cắt. Vì vậy, em không khẳng định đã phát hiện/sửa một lỗi cụ thể nào.

Hai file Phase 1 cá nhân hiện giống hệt nhau. Điều này xác nhận nội dung bản gốc và bản đang nộp không khác nhau, nhưng không chứng minh rằng không có rà soát nào diễn ra ngoài repository.

### Kiểm tra chéo

`TEAM.md` phân công em giữ `KIEM_CHEO.md` và kiểm tra chéo khúc frame 0–4 của thành viên STT 1. Tuy nhiên, `KIEM_CHEO.md` không có dòng biên bản nào. Do đó, việc kiểm tra chéo và xử lý phát hiện (nếu có) chưa được xác minh bằng hồ sơ hiện tại.

### Phase 2 — tracking và GID

`nop_bai/p2/4.json` có 6 đối tượng dạng Track, gồm `Car`, `Van` và `Pedestrian`. Các thuộc tính `gid` trong cả 6 track đang trống; bản trong `nop_bai/p2/goc/4.json` giống hệt bản đang nộp. Vì vậy, dữ liệu chứng minh đã có cấu trúc Track nhưng chưa chứng minh GID cá nhân đã được gán đầy đủ.

`SO_ID.csv` có 16 dòng dữ liệu với các ID 1–13 và 15–17; các dòng hiện ghi người cấp là STT 1 hoặc 2. Không thấy dòng do STT 4 cấp, và không có ID 14 trong dãy này. Em không tự suy diễn ID nào tương ứng với các Track trong file cá nhân.

## VI. Kết quả đạt được

| Hạng mục | Kết quả hiện có |
|---|---|
| JSON cá nhân Phase 1 | Có `nop_bai/p1/4.json` và `nop_bai/p1/goc/4.json`; mỗi file chứa 117 shapes trong phạm vi frame 15–24. Hai file giống hệt nhau. |
| JSON nhóm Phase 1 | Có `nop_bai/p1/nhom.json`, chứa 316 shapes. |
| Kiểm tra Phase 1 | `python tools/kiem_tra.py --phase 1 --so-nguoi 4` đạt 0 lỗi, 0 cảnh báo. |
| JSON cá nhân Phase 2 | Có `nop_bai/p2/4.json` và bản `goc`; mỗi file có 6 tracks và không có giá trị GID trong các track. Hai file giống hệt nhau. |
| JSON nhóm Phase 2 | Chưa có `nop_bai/p2/nhom.json`. |
| Sổ ID | `SO_ID.csv` có 16 dòng dữ liệu, ID 1–13 và 15–17; người cấp được ghi là STT 1 và 2. |
| Biên bản kiểm chéo | `KIEM_CHEO.md` chưa có dòng ghi nhận; script tự kiểm đưa ra cảnh báo tương ứng. |
| Báo cáo nhóm | `report/team/group_report.md` còn các chỗ placeholder `...`. |
| Kết quả kiểm tra Phase 2 | Chưa đạt: thiếu `nop_bai/p2/nhom.json`, báo cáo nhóm còn placeholder, và chưa đủ 4 báo cáo cá nhân đúng mẫu; có 1 cảnh báo do `KIEM_CHEO.md` chưa ghi nhận kiểm chéo. |
| Git | Commit hiện tại là `584bb03` (`phase2 ng4`), do Nguyễn Tuấn Minh tạo và có thay đổi thêm hai file Phase 2 cá nhân. Nhánh `main` và ref `origin/main` cùng trỏ commit đó. Không có bằng chứng trong repository về việc nộp LMS. |

## VII. Khó khăn và cách khắc phục

Repository chưa lưu biên bản kiểm chéo, báo cáo nhóm còn placeholder và bản ghép Phase 2 chưa có. Script tự kiểm nêu rõ các thiếu sót này, nên trạng thái hoàn tất Phase 2 chưa thể xác nhận. Ngoài ra, các Track cá nhân hiện chưa có `gid`; `SO_ID.csv` không có dòng ghi người cấp STT 4. Cần đối chiếu lại annotation với sổ ID và ghi nhận các kiểm tra/điều chỉnh trong đúng tệp trước khi có thể kết luận các vấn đề đã được xử lý.

Không có báo cáo lỗi orientation/kích thước hoặc lịch sử xử lý sự cố cụ thể trong tài liệu hiện có, nên em không nêu thêm khó khăn thực tế chưa có căn cứ.

## VIII. Kinh nghiệm và kiến thức thu được

Qua guideline, quy trình và cấu trúc dữ liệu của bài lab, em hệ thống lại các điểm kỹ thuật sau:

- Cuboid 3D cần ôm sát thân vật thể, đặt đáy đúng mặt tiếp xúc và kiểm tra đồng thời Top, Side, Front cùng ảnh camera.
- `occlusion`, `truncated` và `uncertain` mô tả các khía cạnh khác nhau: mức bị che khi vật còn quan sát được, vật bị cắt ở mép ảnh và mức độ không chắc chắn khi gán.
- Kích thước và orientation cần nhất quán giữa các frame; quy trình ghép kiểm tra các sai lệch kích thước trên 15% và hướng trên 15 độ ở vùng frame gối.
- Trong Phase 2, một vật cần được nối thành Track và dùng một `gid` chung; `SO_ID.csv` là sổ đối chiếu ID, còn `tools/ghep.py --track` hỗ trợ ghép theo GID.
- Kiểm tra chéo cần được lưu thành bản ghi để có thể truy vết vấn đề, người phụ trách và trạng thái sửa, thay vì chỉ dựa vào quy ước trong hướng dẫn.
- `tools/kiem_tra.py` giúp phát hiện thiếu file hoặc nội dung báo cáo chưa hoàn thiện; Git cung cấp lịch sử thay đổi nhưng không thay thế bằng chứng thao tác trong CVAT hay bằng chứng nộp LMS.

## IX. Tự đánh giá

Em có thể xác nhận repository lưu JSON Phase 1 cho phạm vi được giao và bản ghép Phase 1 vượt qua script tự kiểm. Tuy nhiên, bản Phase 2 cá nhân có 6 Track nhưng chưa có GID; chưa có bản ghép Phase 2 và hồ sơ kiểm chéo chưa được điền. Vì vậy, dựa trên bằng chứng hiện tại, em đánh giá phần Phase 1 có sản phẩm lưu trong repository, còn công việc Phase 2 và vai trò QC chưa được chứng minh hoàn tất đầy đủ. Em không tự đánh giá hoàn thành 100%.

## X. Kết luận

Repository ghi nhận dữ liệu cuboid cá nhân của em cho frame 15–24, các Track cá nhân Phase 2, bản ghép nhóm Phase 1 và lịch sử commit tương ứng. Kết quả tự kiểm cho thấy Phase 1 đạt, nhưng Phase 2 còn thiếu bản ghép, GID trong các Track cá nhân và hồ sơ kiểm chéo/báo cáo nhóm hoàn chỉnh. Các giới hạn này được nêu rõ để báo cáo phản ánh đúng hiện trạng thay vì suy đoán các bước chưa có bằng chứng.
