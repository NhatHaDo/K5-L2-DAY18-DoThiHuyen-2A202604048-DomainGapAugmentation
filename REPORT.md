# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202604048
Link fork GitHub: https://github.com/NhatHaDo/K5-L2L3-Lab-2A202604048-DoThiHuyen-Day18-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Kaggle, GPU Tesla T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

…

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 61.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 58.0 | 65.0 | 50.9 | 91.2 |
| synth_only | 34.0 | 40.2 | 27.9 | 95.5 |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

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

…
