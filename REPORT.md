# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202604048
Link fork GitHub: https://github.com/NhatHaDo/K5-L2L3-Lab-2A202604048-DoThiHuyen-Day18-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Kaggle, GPU Tesla T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Lệnh `labels` cho kết quả: tập test (24 ảnh) giữ nguyên 133 box, chỉnh 2, thêm 2, xóa 8, còn lại 103 car và 34 person; tập train (30 ảnh) giữ nguyên 142, chỉnh 3, thêm 6, xóa 32, còn lại 137 car và 14 person.

Lỗi gán nhãn phổ biến nhất của YOLO26x là nhận nhầm nắp capo của chính xe ghi hình ở đáy ảnh thành `car`: box rộng khoảng 250×30 pixel nằm sát mép dưới, xuất hiện ở r019, r030 (test) và hầu hết ảnh train như r047, r050, r053, r062. Toàn bộ box loại này đã bị xóa, đây cũng là lý do số box xóa ở tập train cao. Lỗi thứ hai là bỏ sót người đứng sát nhau hoặc bị che một phần: ở r015 thêm hai người đứng cạnh nhau bên trái, ở r058 thêm ba người đứng gần nhau trên vỉa hè và kéo dài box người bị cắt ngắn. Model cũng bỏ sót xe nhỏ ở xa, ví dụ đã thêm box ở r046, r055 và r060.

Trường hợp khó quyết định là các xe ở xa có kích thước sát ngưỡng 12×12 pixel. Ở r029 mình xóa ba box xe rất dẹt ở mép phải (cao 11–13 pixel, phần nhìn thấy không rõ là xe) nhưng lại thêm một xe 13×10 ở giữa đường vì nhìn rõ hình dạng; ở r030 xe chỉ khoảng 11×9 pixel vẫn được giữ vì thấy rõ đuôi xe. Ranh giới này mang tính chủ quan nên có thể làm AP50 trên tập test dao động.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 61.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 58.0 | 65.0 | 50.9 | 91.2 |
| synth_only | 34.0 | 40.2 | 27.9 | 95.5 |

Model `synth_only` đạt 95.5 AP50 trên ảnh mô phỏng nhưng chỉ còn 34.0 trên 24 ảnh thật, tức domain gap là 61.5 điểm; recall trên ảnh thật chỉ 25.5% nên khoảng ba phần tư vật thể bị bỏ sót. So với `real_only` (58.0), model chỉ học từ synth thấp hơn 24 điểm dù dùng gấp 15 lần số ảnh, và lớp person bị ảnh hưởng nặng nhất (27.9).

Trong `results/synth_only_misses.jpg`, ở r020 gần như cả dãy xe đậu bên trái và giữa đường đều là khung đỏ (bỏ sót), chỉ hai xe gần được phát hiện; ở r028 chiếc bán tải trắng chiếm cả góc phải, bị ngược sáng và lóa kính, vẫn bị bỏ sót. Khác biệt rõ nhất giữa hai miền: ảnh CARLA có màu phẳng, ánh sáng đều, cảnh sạch và ít vật thể, xe và người có mô hình lặp lại (ví dụ cùng một xe buýt CARLA xuất hiện ở rất nhiều ảnh), trong khi ảnh thật có bóng cây loang lổ, phản chiếu trên thân xe, và nhiều xe đậu nhỏ, sát nhau ở xa. Model học từ synth vì vậy không nhận ra các vật nhỏ, bị che hoặc có ánh sáng phức tạp.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Mọi lượt giữ cố định 400 iterations, imgsz 480, freeze 10 và seed 0. Ảnh synth được chọn ngẫu nhiên từ 448 ảnh, không lọc theo ngày/đêm, mưa hay sương và không dùng `synth.exclude`. Vì số bước cố định, lượt nhiều ảnh sẽ có ít epoch hơn.

thu1 – giả thuyết: thêm 200 ảnh synth vào 30 ảnh thật giúp tăng AP50 thật. Kết quả 60.0 (+2.0 so với `real_only`), car tăng từ 65.0 lên 68.9, person gần như giữ nguyên. thu2 – giảm synth còn 100 để ảnh thật chiếm tỉ lệ lớn hơn: 59.8, car 70.1, recall 54.7. Hai lượt chênh 0.2 điểm, coi như ngang nhau; mình chọn thu2 làm gốc vì được train 24 epoch thay vì 14 và recall cao hơn.

thu3 – thêm `fliplr: 0.5` (augmentation đơn giản), giả thuyết là xe và người hai bên đường đối xứng nên lật ngang tăng đa dạng mà không sai nhãn. Kết quả 61.7, person tăng mạnh từ 49.6 lên 59.7 nhưng car giảm từ 70.1 xuống 63.6. Giữ fliplr cho các lượt sau.

thu4 – thêm `mosaic: 1.0` (nâng cao), mong vật nhỏ hơn sau khi ghép sẽ giúp nhận xe ở xa. Trong `results/thu4_batch.jpg`, ảnh thật r046 bị ghép chung với các ảnh synth như train-s-04-0029, box vẫn ôm đúng xe và người sau khi cắt ghép, kể cả box xe bị cắt sát mép ô ghép. Kết quả 61.5: car tăng lại (68.3) nhưng person giảm (54.8), tổng gần bằng thu3 nên không giữ mosaic.

thu5 – thêm FDA (`offline.style: "fda"`, `copies: 1`, chỉ áp cho synth), giả thuyết là mượn phổ màu ảnh train thật sẽ thu hẹp khác biệt màu. Kết quả 56.2, thấp hơn cả `real_only`. `results/thu5_augmented.jpg` cho thấy nguyên nhân: FDA tạo ra mảng màu tím/xanh loang và vệt lóa trắng giả, nặng nhất ở ảnh đêm có mặt đường ướt; vị trí box không đổi và người, xe vẫn nhìn thấy, nhưng ảnh trông kém thật hơn ảnh gốc. Lượt này còn tăng synth thực tế lên 200 bản và giảm epoch xuống 14, nên chưa tách được riêng tác động của FDA. Bỏ hướng này.

thu6 – từ thu3 đặt `real: 3` (lặp 30 ảnh thật 3 lần, ảnh thật chiếm khoảng 47% thay vì 23%), giả thuyết là ảnh thật đang bị synth lấn át. Kết quả 64.0, tăng đều cả car (66.0), person (62.0) và recall (57.7). thu7 – từ thu3 thêm jitter màu `hsv_s: 0.5`, `hsv_v: 0.4` để model bớt phụ thuộc màu phẳng của synth: 61.5, precision giảm xuống 73.3, không cải thiện. Kết hợp với thu5, có thể thấy khoảng cách giữa hai miền nằm ở hình dạng, độ phức tạp cảnh và kích thước vật nhiều hơn là ở màu sắc.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 58.0 | 65.0 | 50.9 | 53.3 | 80.2 | 91.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 34.0 | 40.2 | 27.9 | 25.5 | 83.3 | 95.5 |
| thu6 | 90+100+0 | 400 | 480 | 10 | 64.0 | 66.0 | 62.0 | 57.7 | 79.8 | 99.7 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 61.7 | 63.6 | 59.7 | 55.5 | 76.8 | 99.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 61.5 | 68.3 | 54.8 | 53.3 | 82.0 | 99.5 |
| thu7 | 30+100+0 | 400 | 480 | 10 | 61.5 | 64.1 | 58.9 | 54.0 | 73.3 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 60.0 | 68.9 | 51.0 | 51.8 | 87.7 | 99.7 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 59.8 | 70.1 | 49.6 | 54.7 | 80.6 | 100.0 |
| thu5 | 30+100+100 | 400 | 480 | 10 | 56.2 | 64.0 | 48.5 | 51.8 | 75.5 | 100.0 |

Cấu hình được chọn là **thu6** (30 ảnh thật lặp 3 lần + 100 ảnh synth ngẫu nhiên, `fliplr: 0.5`), đạt AP50 thật 64.0, cao hơn `real_only` 6.0 điểm (car +1.0, person +11.1, recall +4.4). Kết luận chính: ảnh synth chỉ giúp khi được trộn với tỉ lệ ảnh thật đủ lớn; thêm nhiều synth hoặc biến đổi màu (FDA, HSV) không thu hẹp được domain gap. Trong `results/thu6_misses.jpg`, các lỗi còn lại chủ yếu là xe đậu nhỏ ở xa (r028, r014) và người nhỏ sát lề đường.

Giới hạn: cấu hình được chọn bằng chính 24 ảnh `test_real` sau 9 lượt so sánh, nên con số 64.0 có xu hướng lạc quan và có thể giảm trên tập chấm riêng. Tập này chỉ có 103 car và 34 person, mỗi lượt chạy một seed, nên các chênh lệch dưới khoảng 2 điểm (thu1 so với thu2, thu3 so với thu4 và thu7) chưa đủ để kết luận. Nhãn test cũng chứa các quyết định chủ quan ở vật sát ngưỡng 12 pixel. Muốn chắc chắn hơn cần chạy lại thu6 và `real_only` với vài seed khác và đánh giá trên tập ảnh thật độc lập.
