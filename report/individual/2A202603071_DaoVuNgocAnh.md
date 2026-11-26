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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_071/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_071/frames_B.txt --config d14_071/best_config.json --gt d14_071/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
