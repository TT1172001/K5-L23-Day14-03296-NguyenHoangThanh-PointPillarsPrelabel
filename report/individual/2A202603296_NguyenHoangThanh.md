# Báo cáo Day 14 — Nguyễn Hoàng Thành — 2A202603296

> Sao chép file này thành `report/individual/2A202603296_NguyenHoangThanh.md`
D14-CEA1144A4E81
- Mã học viên dùng với `--student`: 03296
- `seed_tag` trong `frames_A.txt`: 82ac3100fd

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr (tăng từ mức mặc định 0.1 lên khoảng 0.4 – 0.5, kết hợp với min_points ở mức 5 – 10).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV tập A (s01f47, s02f27, s03f45) và kết quả đo cấu hình gốc với ref_A.json, số box thừa (false positives) chiếm áp đảo hoàn toàn so với box bị sót. Hầu hết box thừa này nằm ở dải cây phân cách giữa đường, hàng cây vỉa hè, tường rào công trình hoặc xe hai bánh đỗ trên vỉa hè và đều có độ tin cậy score thấp. Do đó, tăng score_thr lên 0.4 – 0.5 sẽ cắt bỏ được phần lớn số box thừa phải xóa mà hầu như không làm mất các box xe thật, giúp tổng chi phí sửa giảm mạnh nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (score_thr=0.1, min_points=0) | 73| 1| 5| 25.4|
| `best_config.json` | 21| 6| 4| 14.3|

- Tham số đã đổi trong `best_config.json`: score_thr: 0.1 -> 0.4; min_points: 0 -> 10
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 
  s01f47: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 7.1 (tốt nhất có thể 6.6)
  s02f27: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 2.8 (tốt nhất có thể 2.8)
  s03f45: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 4.4 (tốt nhất có thể 4.0)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:  Ở cả 3 lượt leave-one-out, cấu hình được chọn từ 2 frame còn lại luôn nhất quán là {'score_thr': '0.4', 'min_points': '10'}. Trên s02f27, cấu hình này đạt đúng mức chi phí tối ưu (oracle = 2.8). Tuy nhiên, trên s01f47 và s03f45, chi phí của cấu hình này là 7.1 và 4.4, cao hơn mức oracle = 6.6 và 4.0 lần lượt là 0.5 và 0.4 vì ở 2 frame này có một số phương tiện thật ở xa và người đi xe máy bị lọc mất khi nâng score_thr lên 0.4. Dù vậy, tôi vẫn chọn best_config.json (score_thr = 0.4, min_points = 10) vì mức giảm chi phí trên các cảnh đường phố có dải cây xanh/vỉa hè vượt xa phần chênh lệch, giúp tổng chi phí toàn tập A giảm 44% (25.4 → 14.3).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_03296/compare/s03f45.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) 44% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 đúng. Khi tăng score_thr từ 0.1 lên 0.4 và min_points từ 0 lên 10, tổng số box thừa phải xóa giảm mạnh từ 73 box xuống chỉ còn 21 box. Đổi lại, việc nâng ngưỡng lên 0.4 làm lọc mất thêm 5 vật thể thật có score trong khoảng 0.31 – 0.39, còn số box cần sửa thêm 1 box.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_03296/frames_B.txt --config d14_03296/best_config.json --gt d14_03296/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 99| 13| 10| 47.7|

- Loại box tốn công sửa nhất ở tập B: Nhóm box dự đoán thừa cần xóa chiếm phần lớn chi phí (chủ yếu là các hộp Cyclist và Car dự đoán nhầm vào hàng cây vỉa hè, khung nhà chờ xe buýt và bụi cây dải phân cách). Tuy nhiên, các box phương tiện bị mô hình bỏ sót cần vẽ thêm tốn nhiều công sức nhất trên mỗi hộp. Vì trọng số PointPillars huấn luyện trên KITTI không có lớp Bus và Truck, người gán nhãn phải tự đặt hộp Shape mới, đối chiếu ảnh camera để xoay đúng hướng đầu xe (+X) và căn chỉnh kích thước lớn (L ≈ 7.8 – 12.7 m, W ≈ 2.5 – 3.4 m, H ≈ 3.2 – 3.5 m) cũng như hạ đáy chạm mặt đường trên cả 3 mặt cắt Top, Side, Front.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
 i.Lệch miền dữ liệu và thiếu lớp giữa KITTI và VF LiDAR: Mô hình PointPillars gốc được huấn luyện trên KITTI (LiDAR 64 tia, chỉ gán nhãn góc nhìn 90° phía trước với 3 lớp Car, Pedestrian, Cyclist). Khi chạy trên dữ liệu VF 360° (bằng 4 lượt xoay), mô hình hoàn toàn không được học đặc trưng hình học của Truck và Bus (chỉ dựa vào luật hậu xử lý kích thước đơn giản, nên xe tải lớn như ở s05f01 vẫn bị dự đoán thành hộp Car ngắn chỉ ôm phần cabin), đồng thời dễ sinh dự đoán giả (Cyclist/Car) trên các bụi cây dải phân cách, thân cây vỉa hè, dãy xe hai bánh dựng không người lái và ngay tại gốc tọa độ (0, 0) của xe thu dữ liệu.
 ii.Công thức correction_cost chỉ là ước lượng tuyến tính cố định: Hàm chi phí 0.3·xóa + 1.0·thêm + 0.5·sửa trong bán kính 50 m (và bỏ qua sai lệch ngược đầu 180° do tính yaw theo chu kỳ π) chưa phản ánh toàn bộ thời gian thao tác thực tế trên CVAT 3D (ví dụ trên CVAT người gán nhãn vẫn phải xoay lại các hộp bị ngược đầu 180° và đối chiếu kỹ 7 góc camera).
