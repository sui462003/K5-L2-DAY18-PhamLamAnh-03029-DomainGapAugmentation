# Báo cáo Day 18

Mã số: 03029
Link fork GitHub: https://github.com/sui462003/K5-L2L3-Lab-Day18-PhamLamAnh-03029DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab (CPU)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Kết quả rà nhãn so với nhãn YOLO26x gán sẵn: trên `test_real` (24 ảnh) có 113 `car`, 37 `person` với 140 box giữ nguyên, 0 chỉnh, 10 thêm và 3 xóa; trên `real_train` (30 ảnh) có 143 `car`, 13 `person` với 143 box giữ nguyên, 0 chỉnh, 13 thêm và 34 xóa. Lỗi phổ biến của nhãn gán sẵn là gán nhầm phần nắp capo của xe đang gắn camera ở mép dưới ảnh thành `car` (như ở `r045`, `r053`, đã xóa) và bỏ sót các xe ở xa hoặc người đi bộ đứng gần nhau (như ở `r027` đã thêm 2 `person` và 3 `car` ở xa). Trường hợp khó quyết định là các xe đỗ nối đuôi ở rất xa và bị che khuất một phần (ví dụ trên `r020`, `r027`), cần đối chiếu kích thước phần nhìn thấy có đạt ngưỡng tối thiểu khoảng 12×12 pixel hay không trước khi vẽ box.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 52.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 55.2 | 58.6 | 51.8 | 79.2 |
| synth_only | 47.8 | 48.9 | 46.8 | 100.0 |

Mô hình `synth_only` đạt AP50 100.0 trên `test_synth` nhưng chỉ đạt 47.8 trên `test_real` (recall chỉ 29.3%), tạo ra domain gap 52.2 điểm AP50. Quan sát `results/synth_only_misses.jpg` (chẳng hạn ảnh `r028` và `r020`), `synth_only` chỉ nhận diện được một số xe lớn ở gần không bị che khuất và bỏ sót hàng loạt xe đỗ ở xa, xe bị khuất một phần và người đi bộ trên vỉa hè. Khác biệt rõ giữa hai nguồn ảnh là ảnh CARLA có bố cục đường thoáng, ánh sáng đều và ít vật thể nhỏ chồng lấn, trong khi ảnh thật có nhiều xe đỗ san sát ở xa, bóng cây và bối cảnh đường phố phức tạp hơn.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Trong cả 4 lượt, ảnh mô phỏng được lấy từ `data/synth.csv` theo thứ tự cố định của `seed = 0` (không lọc `night`/`rain`/`fog` hay `exclude`). Lượt `thu1` giữ nguyên 30 ảnh thật và thêm 200 ảnh synth (chưa augment) với giả thuyết tăng số lượng mẫu sẽ cải thiện AP50 trên ảnh thật; kết quả AP50 đạt 63.9 (+8.7 so với `real_only`, `car` tăng lên 69.7). Để kiểm tra tỉ lệ trộn cân bằng hơn, `thu2` giảm `synth.count` từ 200 xuống 100 (giữ nguyên các mục khác); AP50 giảm xuống 56.9 (đặc biệt `person` giảm còn 48.5) do thiếu mẫu người từ simulator khi chưa có biến đổi ảnh.

Ở lượt `thu3`, giữ 100 ảnh synth như `thu2` và thêm augmentation đơn giản lúc train (`fliplr=0.5`, `hsv_v=0.25`) với giả thuyết lật ngang và biến đổi độ sáng giúp mô hình tổng quát hóa tốt hơn mà không làm méo hình; trên `results/thu3_batch.jpg`, các ảnh thật và CARLA sau lật/đổi sáng vẫn rõ nét và box bám sát vật thể. Kết quả `thu3` đạt AP50 67.6 (`person` nhảy lên 70.1, recall 60.7%), chỉ còn sót một số xe/người quá nhỏ ở rìa xa trên `results/thu3_misses.jpg`. Ở lượt `thu4`, thử thêm augmentation nâng cao `offline` (`copies=1`, `apply_to="synth"`, `style="fda"`, `paste_car=3`, `paste_person=2` — tổng cộng 30 thật + 100 synth + 100 bản sao) để kéo tone màu synth về giống ảnh thật và tăng mẫu nhỏ. Tuy nhiên, soi `results/thu4_augmented.jpg` và `results/thu4_batch.jpg` (`train-s-02-0007_c1.jpg`, `train-s-01-0009_c1.jpg`, `train-s-03-0020_c1.jpg`) cho thấy `fda` lấy màu ảnh thật ban ngày áp lên ảnh synth đêm/sương mù gây vệt lóa sáng và loang màu mạnh, còn một số xe dán đè sát xe buýt hoặc người đi bộ, khiến AP50 giảm nhẹ xuống 65.8 (trên `results/thu4_misses.jpg` vẫn sót cụm xe ở xa như trên `r028`). Do đó quyết định giữ cấu hình `thu3`.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 55.2 | 58.6 | 51.8 | 50.7 | 81.7 | 79.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 47.8 | 48.9 | 46.8 | 29.3 | 97.8 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 67.6 | 65.1 | 70.1 | 60.7 | 79.1 | 100.0 |
| thu4 | 30+100+100 | 400 | 480 | 10 | 65.8 | 65.4 | 66.3 | 53.3 | 76.9 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 63.9 | 69.7 | 58.0 | 58.7 | 77.9 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 56.9 | 65.3 | 48.5 | 54.7 | 74.5 | 99.8 |

Cấu hình đã chọn là `thu3` (30 ảnh thật + 100 ảnh synthetic với `fliplr=0.5`, `hsv_v=0.25`), đạt AP50 thật `67.6`, tăng **+12.4 điểm AP50** so với baseline `real_only` (`55.2`). Giới hạn của việc đánh giá và chọn cấu hình trên cùng tập `test_real` chỉ gồm 24 ảnh là số lượng mẫu kiểm thử nhỏ khiến điểm số dễ dao động theo đặc thù của 24 ảnh này, và việc so sánh nhiều cấu hình lặp đi lặp lại trên cùng một tập có thể dẫn đến chọn cấu hình phù hợp ngẫu nhiên với `test_real` thay vì đảm bảo mức cải thiện tương đương trên dữ liệu mới.
