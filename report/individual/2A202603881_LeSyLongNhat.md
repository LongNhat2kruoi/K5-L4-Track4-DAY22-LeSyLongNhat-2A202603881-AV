# Báo cáo Day 22 · Nhánh AV · Le Sy Long Nhat · 2A202603881

Môi trường: Python 3.14.10, NumPy 2.4.6, SciPy 1.18.1, Windows 11 x64; pipeline NumPy/SciPy chạy trên CPU và không sử dụng GPU NVIDIA GeForce RTX 4060. Lệnh đã chạy: `python run_all.py all`, `python run_all.py select`. Bộ thí nghiệm `all` hoàn tất sau 1033,3 giây.

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, tổng hợp seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

Precision thấp dù recall cao chủ yếu do `clutter`: cột, tường và cây không có nhãn vẫn tạo thành cụm và hộp hợp lệ. Ở hard, nhiều vật bị loại bởi lọc kích thước hoặc hộp bị gộp/sai tâm.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Ba dòng từ `results/sweep.csv` (easy, trung bình seed 0–4, DBSCAN eps 0,8 m):

| Ngưỡng ground (m) | P | R | mean IoU |
|---:|---:|---:|---:|
| 0,08 | 0,0868 | 0,7835 | 0,8236 |
| 0,15 | 0,0874 | 0,7909 | 0,8232 |
| 0,30 | 0,0872 | 0,7909 | 0,8227 |

Thay đổi ngưỡng ground trong khoảng quét ảnh hưởng nhỏ hơn eps. Với DBSCAN, eps quá nhỏ (0,3 m) chia vật thể thành nhiều mảnh (P 0,0449; R 0,8517; mean IoU 0,4151), còn eps lớn hơn (0,8 m) gộp điểm tốt hơn (P 0,0874; R 0,7909; mean IoU 0,8232). Khoảng cách quá lớn có thể gộp vật gần nhau; quá nhỏ làm tăng mảnh vỡ và hộp sai.

## 3. Grid và DBSCAN

Số liệu trung bình easy trên seed 0–4, ground threshold 0,15 m; cấu hình grid cell 0,3 m và DBSCAN eps 0,5 m:

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---:|---:|---:|---:|---:|
| grid | 0,3 | 0,0691 | 0,8303 | 0,6281 | 366,11 |
| DBSCAN | 0,5 | 0,0751 | 0,8229 | 0,6737 | 446,05 |

DBSCAN có precision và IoU nhỉnh hơn với các cấu hình này nhưng chậm hơn khoảng 80 ms/frame. Grid dễ kiểm soát tốc độ; kết quả phụ thuộc đáng kể vào kích thước ô/eps.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---:|---:|
| easy | 0,6295 | 0,6075 |
| hard | 0,4838 | 0,4839 |

L-shape ít giúp khi điểm bị thưa, nhiễu hoặc trộn từ nhiều vật thể; ở hard, hình dạng quan sát kém ổn định nên IoU gần như AABB.

## 5. Lỗi cảm biến

Recall theo lỗi trên dữ liệu tổng hợp, so với sạch R=0,8333: sạch 0,8333; noise 5% 0,8214; noise 10% 0,7976; noise 20% 0,6230; dropout 25% 0,8294; dropout 50% 0,7381; dropout 75% 0,4246; mất cung 90° 0,6071.

Dropout 75% làm recall giảm mạnh nhất (0,4087 điểm) vì phần lớn điểm của nhiều vật thể biến mất, khiến cụm không còn đủ hình dạng hoặc điểm để khớp. Nhiễu 20% cũng làm giảm recall 0,2103.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn: F1 cao nhất trên seed dev 0–2, theo `run_all.py select`.
- Cấu hình chọn: easy DBSCAN eps 0,8 m, ground threshold 0,15 m; hard grid cell 0,5 m, ground threshold 0,3 m.
- Held-out seed 3–4: easy P/R/F1/mean IoU = 0,0941 / 0,8154 / 0,1687 / 0,8220; hard = 0,0713 / 0,5000 / 0,1247 / 0,6813.
- Rủi ro khi đưa lên xe thật: pipeline cổ điển có thể nhận nhầm vật không có nhãn và bỏ sót khi LiDAR bị che, thưa hoặc hiệu chuẩn lệch; camera giả lập trong thí nghiệm không đại diện cho detector camera thực.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 1,047 m (30 × tan(2°)).
- Số đo thực nghiệm: easy (0,1 m, 2°): 39,87 px, IoU 0,4392, recall 0,5285, precision 0,7831; easy (0,2 m, 5°): 97,08 px, IoU 0,1650, recall 0,2683, precision 0,4177.

| Cấu hình easy | Lệch pixel trung vị | IoU 2D | Recall sau hợp nhất | Precision sau hợp nhất |
|---|---:|---:|---:|---:|
| tịnh tiến 0,1 m, yaw 2° | 39,87 px | 0,4392 | 0,5285 | 0,7831 |
| tịnh tiến 0,2 m, yaw 5° | 97,08 px | 0,1650 | 0,2683 | 0,4177 |

Tịnh tiến 0,1–0,2 m gây dịch ảnh tương đối nhỏ, còn yaw làm hướng nhìn sai và lệch điểm tăng theo khoảng cách; do đó quay vài độ thường gây hại hơn tịnh tiến nhỏ.

## 8. Hợp nhất camera và LiDAR

Trong vùng nhìn camera (easy), precision tăng từ 0,0872 lên 0,9231, recall giảm từ 0,8455 xuống 0,7805. Camera ở đây là camera giả lập từ nhãn thật, chỉ có nhiễu và miss rate, không sinh false positive; mức tăng precision vì vậy lạc quan hơn camera thật. Độ trễ p50/p95: grid easy 380,73/453,07 ms và hard 570,07/656,75 ms; DBSCAN easy 454,66/555,04 ms và hard 697,52/792,15 ms.

## Bonus (nếu làm)

Không thực hiện bonus A–D.

## Ghi nhận hỗ trợ

Đã dùng ChatGPT hỗ trợ đọc cấu trúc repo, triển khai và rà soát các TODO 1–8, phân tích kết quả và soạn báo cáo. Tôi đã chạy test và pipeline trong repo; tôi chịu trách nhiệm hiểu và giải thích mã đã nộp.
