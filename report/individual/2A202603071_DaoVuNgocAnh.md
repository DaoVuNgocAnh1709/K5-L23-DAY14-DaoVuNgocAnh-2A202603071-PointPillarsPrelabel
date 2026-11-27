# Báo cáo Day 14 — Đào Vũ Ngọc Anh — 2A202603071

- Mã học viên dùng với `--student`: `071`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` (từ `0.1` lên khoảng `0.3`–`0.4`), có thể kết hợp `min_points` (ví dụ `5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát ảnh BEV tập A (`s01f10`, `s02f52`, `s03f47`) và số đo cấu hình gốc ở bước 5 cho thấy **box thừa nhiều hơn rất nhiều so với box sót**: mô hình dự đoán tới 109 box nhưng thực tế trong 50 m chỉ có 34 GT, dẫn đến phải **xóa 78 box** (`78 × 0.3 = 23.4`, chiếm khoảng 81% tổng chi phí `28.9`), trong khi chỉ phải **thêm 3 box** (`3.0`) và **sửa 5 box** (`2.5`). Vì vậy, tăng `score_thr` (và lọc các box quá ít điểm bằng `min_points`) sẽ loại bỏ phần lớn box nhiễu điểm tin cậy thấp, giúp giảm mạnh chi phí xóa; tuy nhiên không nên tăng quá cao vì thêm 1 box bị sót tốn `1.0` điểm (đắt gấp hơn 3 lần xóa 1 box thừa).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 78 | 3 | 5 | 28.9 |
| `best_config.json` | 14 | 10 | 5 | 16.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5`; `min_points: 0 -> 10`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f10: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 7.2 (tốt nhất có thể 7.2)
    s02f52: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 1.7 (tốt nhất có thể 1.7)
    s03f47: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 7.8 (tốt nhất có thể 7.3)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Khá ổn định trên 3 frame tập A: cả 3 lượt leave-one-out đều chọn ra đúng `score_thr=0.5, min_points=10`, trong đó `s01f10` (7.2) và `s02f52` (1.7) bằng đúng mức tốt nhất có thể, còn `s03f47` chỉ lệch 0.5 điểm (7.8 so với 7.3). Vì vậy tôi giữ `best_config.json` để chạy tập B, nhưng xác định trước là ngưỡng lọc khá chặt nên lúc sửa tập B phải rà kỹ box bị sót.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_071/compare/s02f52.jpg)

- `scripts/pp_compare.py` báo giảm 42% công sửa trên tập A (từ 28.9 xuống 16.7; từng frame: `s01f10` 9.6 → 7.2, `s02f52` 8.3 → 1.7, `s03f47` 11.0 → 7.8).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 đúng hướng nhưng chưa tới mức tối ưu thực tế. Tôi đoán tăng `score_thr` lên khoảng 0.3–0.4 và `min_points=5`, còn sweep ra tốt nhất ở 0.5 và 10. Với cấu hình này số box phải xóa giảm mạnh từ 78 xuống 14 (bớt được 64 box thừa, giảm 19.2 điểm), trong khi số box phải thêm tăng từ 3 lên 10 (tăng 7.0 điểm) và số box sửa giữ nguyên là 5. Phần giảm từ xóa nhiều hơn phần tăng từ thêm nên tổng chi phí giảm từ 28.9 xuống 16.7.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_071/frames_B.txt --config d14_071/best_config.json --gt d14_071/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 29 | 37 | 15 | 53.2 |

- Loại box tốn công sửa nhất ở tập B: Dùng `best_config.json` giúp giảm rõ box thừa so với tập A và không còn bị vẽ box thẳng vào xe LiDAR nữa. Phần tốn công nhất khi sửa tập B là nhiều box bị ngược hướng mũi tên đỏ (tập A cũng bị), phải nhìn ảnh camera để xoay lại cho đúng đầu xe, cộng thêm một số box Truck và Cyclist bị model bỏ sót nên phải tự vẽ lại bằng Shape.

## 5. Giới hạn

- Chỉ tune trên 3 frame tập A nên mẫu còn ít, cấu hình chọn được (`score_thr=0.5, min_points=10`) nằm ở biên trên của lưới nên sang 12 frame tập B tuy bớt box thừa nhưng vẫn làm sót 37 box (chiếm phần lớn chi phí 53.2).
- Model học trên KITTI nên không có sẵn lớp Truck và Bus (chỉ đổi gián tiếp theo kích thước), dễ sót Cyclist/Truck và hay bị xoay ngược đầu đuôi 180°.
- Chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là công thức ước lượng, chưa đo thời gian sửa thực tế trên CVAT. Ngoài ra script chấm góc yaw theo chu kỳ 180° nên các box bị ngược mũi tên đỏ không bị tính là "sửa", dù thực tế trên CVAT vẫn phải kiểm tra camera và xoay lại.
