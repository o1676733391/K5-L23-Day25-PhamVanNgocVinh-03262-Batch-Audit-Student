# Kế hoạch kiểm định · Nhóm N21

Số liệu đầu vào đã biết trước khi mở box (từ `check_setup.py --data data --counts`, mỗi lô gồm 6 frame):
- `lo1`: 220 box (`Car`: 142, `Cyclist`: 69, `Pedestrian`: 9)
- `lo2`: 145 box (`Bus`: 4, `Car`: 82, `Cyclist`: 34, `Pedestrian`: 14, `Truck`: 11)
- `lo3`: 183 box (`Car`: 138, `Cyclist`: 38, `Pedestrian`: 7)
- `lo4`: 170 box (`Car`: 135, `Cyclist`: 30, `Pedestrian`: 5)
- `lo5`: 182 box (`Car`: 123, `Cyclist`: 49, `Pedestrian`: 10)
- `lo6`: 192 box (`Car`: 128, `Cyclist`: 59, `Pedestrian`: 5)

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (`L-Z` — sai độ cao cả lô):** Có lô bị dịch cao độ `z` toàn bộ hoặc theo class (lệch so với mặt đường cục bộ `ground_z` quanh box) vì PointPillars hoặc bước chuyển hệ tọa độ có offset theo trục `z`. **Bác bỏ nếu** mọi class có `n ≥ 15` đều có `|trung vị(base − ground_z)| ≤ 0,30 m` (trong bán kính ngang 50 m).
- **H2 (`L-SIZE` — sai kích thước cả lô):** Có lô bị co/giãn bất thường ở ít nhất một class phổ biến (`Car`, `Cyclist`, với `n ≥ 15`) do sai hệ số kích thước đầu ra của pre-label. **Bác bỏ nếu** mọi class có `n ≥ 15` đều có tỉ lệ box nằm trong Bảng 4.3 `≥ 0,25` và trung vị `(l, w, h)` không vượt ngoài khoảng Bảng 4.3 quá 5%.
- **H3 (`L-XY` — lệch vị trí mặt bằng cả lô):** Có lô bị dịch ngang `(dx, dy)` làm tâm box lệch khỏi cụm điểm LiDAR vật thể trên nhiều class cùng lúc. **Bác bỏ nếu** class nhỏ ít bị che khuất (`Cyclist`, `n ≥ 15`) có độ lệch tâm XY trung vị `≤ 0,20 m` và không có phép dịch `(dx, dy)` chung nào giúp số điểm LiDAR lọt vào box tăng `≥ 20%`.
- **H4 (`L-YAW` — ngược hướng cả lô):** Có lô mà `Cyclist` (`n ≥ 15`) bị đảo ngược hướng (`yaw` lệch 180°) so với dòng xe `Car` lân cận trong bán kính 8 m do mẫu train/anchor đối xứng. **Bác bỏ nếu** tỉ lệ `Cyclist` ngược hướng (> 135°) trên tổng cặp cùng chiều + ngược chiều gần `Car` trong 8 m nhỏ hơn `0,60`, hoặc ảnh camera xác nhận đầu xe đúng chiều.

## 2. Thống kê sẽ tính (script)

Chỉ áp dụng cảnh báo lô cho các class có đủ mẫu (`n ≥ 15`, trong bán kính ngang 50 m) để tránh nhiễu từ class ít mẫu (`Pedestrian` 5–14 box, `Bus` 4 box, `Truck` 11 box).

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
| --- | --- | --- | --- |
| Trung vị đáy box `(z − h/2)` và `base − ground_z` | Car, Cyclist, Truck (`n ≥ 15`) | Mặt đất cục bộ `ctx.ground_z` và `REF_BASE` trong README | `\|median(base − ground_z)\| > 0,30 m` (`L-Z`) |
| Trung vị `(l, w, h)` và tỉ lệ lọt Bảng 4.3 | Car, Cyclist, Truck (`n ≥ 15`) | Khoảng kích thước Bảng 4.3 | `trong_bang_4_3 < 0,25` hoặc trung vị lệch ngoài Bảng 4.3 `> 5%` (`L-SIZE`) |
| Độ lệch tâm XY (`box − median(points_in)`) & độ lợi điểm khi dịch `(dx, dy)` | Car, Cyclist (`n ≥ 15`) | Điểm LiDAR bên trong và lân cận box | `Cyclist` lệch `> 0,20 m` & tăng điểm `≥ 20%`, hoặc `≥ 2` class cùng hướng dịch tăng `≥ 20%` (`L-XY`) |
| Tỉ lệ `Cyclist` lệch yaw `> 135°` so với `Car` gần nhất trong 8 m | Cyclist (`n ≥ 15`, cặp song song `≥ 8`) | Hướng `Car` lân cận & đối chiếu ảnh camera | `opp / (same + opp) ≥ 0,60` và `opp / total_8m ≥ 0,35` (`L-YAW`) |
| Tỉ lệ box dính cờ `E2`, `E3`, `E6` | Car, Cyclist (`n ≥ 15`) | Ngưỡng lỗi từng box Day 24 | Theo dõi chéo các lô; `E6 > 0,35` cảnh báo `L-OTHER` |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: |
| lo1 | 0 | 3 | 2 | 2 | 7 |
| lo2 | 0 | 3 | 2 | 2 | 7 |
| lo3 | 0 | 3 | 2 | 2 | 7 |
| lo4 | 0 | 3 | 2 | 1 | 6 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 2 | 7 |
| **Cộng** | **0** | **18** | **12** | **10** | **40** |

Cách rút box: ở mỗi lô có cảnh báo, chọn tối đa 3 box có độ lệch/cờ nặng nhất (kết hợp `flags.csv`) để mở trong Vòng 2 và 2 box khác thuộc vùng gần–trung bình (rút ngẫu nhiên theo seed `N21`) ở Vòng 3 để xác minh sau sửa; ở lô không có cảnh báo vẫn rút ngẫu nhiên theo seed `N21` ít nhất 2 box (trong tổng lượt Vòng 2 + Vòng 3) để tránh bỏ sót lỗi lẻ hoặc lỗi script bỏ qua. Phần dự phòng 10 lượt chỉ dùng khi Vòng 2 gặp bằng chứng mâu thuẫn hoặc cần kiểm tra thêm ảnh camera cho `L-YAW` / `L-XY`.

## 4. Khi nào dừng, khi nào kết luận

- **Khi script cảnh báo một lô:** mở tối đa **3 box** (xem đủ góc nhìn trên, góc nhìn bên so với mặt đường LiDAR và ảnh camera) để xác nhận cùng một lỗi lặp trước khi chạy `fix_lot.py` sửa cả lô; sau khi sửa mở thêm ít nhất **2 box khác** để xác minh không làm hỏng class khác.
- **Coi lô không có lỗi cả lô (`L-NONE`) khi:** mọi quy tắc `batch_rule_*` không vượt ngưỡng cảnh báo (hoặc chỉ có nhiễu cục bộ ở class `< 15` box) và **2–3 box** mở ngẫu nhiên trong CVAT không xuất hiện lỗi hệ thống lặp lại (chỉ có lỗi lẻ E5/E6 rải rác nếu có).
- **Kết luận là lỗi cả lô (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`, `L-OTHER`) khi:** chỉ số trên class `n ≥ 15` vượt ngưỡng rõ rệt so với 5 lô còn lại trong `batch_report.json` **và** có ít nhất 2 box mở trong CVAT (kèm ảnh camera/góc nhìn bên) xác nhận đúng cơ chế lỗi.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

-
