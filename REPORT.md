# Báo cáo Day 18

Mã số: 2A202603292
Link fork GitHub: https://github.com/leminhthang96/K5-L23-DAY18-LeMinhThang-2A202603292-DomainGap-Augmentation
Nơi train và thiết bị: Google Colab – NVIDIA GPU T4.

## 1. Dữ liệu và rà nhãn

Tôi đã rà soát 24 ảnh test và 30 ảnh train với hai lớp car và person.

| Dataset | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| Test | 131 | 0 | 0 | 12 |
| Train | 144 | 1 | 0 | 32 |

Sau khi rà nhãn, tập test có 109 car và 22 person, tập train có 135 car và 10 person.

Các lỗi chủ yếu là gán nhãn người đi xe đạp, phần đầu xe gắn camera và vật thể quá nhỏ. Ảnh r011 có người đi xe đạp cần bỏ qua. Ảnh r014 có xe bị cắt ở mép ảnh, khó xác định do phần nhìn thấy quá nhỏ, nên tôi quyết định loại box. Ảnh r045 có box gán nhầm vào phần đầu xe gắn camera.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 62.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 42.8 | 63.8 | 21.8 | 86.9 |
| synth_only | 32.6 | 37.0 | 28.3 | 95.5 |

Mô hình synth_only nhận diện tốt trên ảnh mô phỏng nhưng kém trên ảnh thật. Domain gap đạt 62.9 điểm AP50, cho thấy sự khác biệt lớn giữa hai nguồn dữ liệu.

Trong results/synth_only_misses.jpg, ảnh r023 xuất hiện nhiều lỗi nhận diện ô tô và người đi bộ. Ảnh r011 có xe tải và các vật thể ở xa bị bỏ sót. Nguyên nhân có thể đến từ sự khác biệt về ánh sáng, bóng đổ, hình dạng vật thể và mật độ giao thông giữa ảnh thật và ảnh mô phỏng.

## 3. Quá trình thử nghiệm

Tôi lọc bỏ ảnh ban đêm, mưa và sương mù để dữ liệu mô phỏng gần với dữ liệu thực tế hơn. Trong tổng số 448 ảnh synthetic, tôi loại 336 ảnh (75%) và giữ lại 112 ảnh (25%).

Các thử nghiệm đều sử dụng 400 bước huấn luyện, imgsz=480 và freeze=10 để đảm bảo điều kiện so sánh tương đương.

- thu1: Giả thuyết bổ sung dữ liệu synthetic sẽ cải thiện khả năng nhận diện. Kết hợp 30 ảnh thật và 200 ảnh synthetic chưa lọc. AP50 đạt 52.2, tăng 9.4 điểm so với real_only. Tiếp tục thử giảm số lượng và lọc dữ liệu synthetic.

- thu2: Giả thuyết ảnh synthetic đã lọc sẽ giúp giảm domain gap. Sử dụng 30 ảnh thật và 100 ảnh synthetic đã lọc. AP50 đạt 51.2, thấp hơn thu1 nhưng Precision tăng lên 80.2. Tiếp tục thử augmentation.

- thu3: Giữ cấu hình thu2 và thêm augmentation hsv_v=0.3, fliplr=0.5 nhằm tăng độ đa dạng về ánh sáng và hướng của vật thể. AP50 giảm xuống 45.1. Quyết định bỏ augmentation này ở lượt tiếp theo.

- thu4: Giả thuyết sử dụng toàn bộ ảnh synthetic đã lọc sẽ giúp tăng hiệu quả huấn luyện. Kết hợp 30 ảnh thật và 112 ảnh synthetic đã lọc, không dùng augmentation. AP50 đạt 46.0, chưa vượt qua thu1 và thu2. Tiếp tục thử augmentation nâng cao.

- thu5: Thử kỹ thuật augmentation nâng cao Mosaic với xác suất 0.5, kết hợp 30 ảnh thật và 100 ảnh synthetic đã lọc. Mục tiêu là tăng sự đa dạng về bố cục và kích thước vật thể. AP50 đạt 49.0, cao hơn thu3 và thu4 nhưng chưa vượt qua thu1 và thu2.

Quan sát results/thu3_batch.jpg, các ảnh train-s-03-0046.jpg và train-s-03-0064.jpg có bounding box bao quanh người đi bộ, xe buýt được bỏ qua theo guideline. Ảnh r059.jpg và r046.jpg có độ sáng khác nhau nhưng bounding box ô tô vẫn tương đối sát vật thể.

Kết quả cho thấy các cấu hình augmentation đã thử chưa cải thiện AP50 so với cấu hình thu2. Vì vậy, tôi quyết định chọn thu1 làm cấu hình tốt nhất.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 42.8 | 63.8 | 21.8 | 51.1 | 77.0 | 86.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.6 | 37.0 | 28.3 | 26.0 | 81.0 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 52.2 | 66.4 | 37.9 | 53.4 | 76.1 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 51.2 | 66.4 | 35.9 | 52.7 | 80.2 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 45.1 | 65.3 | 25.0 | 54.2 | 75.5 | 99.8 |
| thu4 | 30+112+0 | 400 | 480 | 10 | 46.0 | 62.6 | 29.3 | 50.4 | 78.6 | 100.0 |
| thu5 | 30+100+0 | 400 | 480 | 10 | 49.0 | 63.6 | 34.5 | 48.9 | 74.4 | 99.8 |

Cấu hình được chọn: thu1.

Cấu hình thu1 đạt AP50 trên ảnh thật cao nhất là 52.2, tăng 9.4 điểm so với real_only, tương đương mức cải thiện khoảng 22%.

Kết quả cho thấy việc kết hợp ảnh thật và ảnh mô phỏng có thể cải thiện khả năng nhận diện. Tuy nhiên, lọc dữ liệu và sử dụng augmentation, kể cả Mosaic, không phải lúc nào cũng mang lại kết quả tốt hơn.

Việc lựa chọn cấu hình dựa trên cùng 24 ảnh thật có thể gây thiên lệch đánh giá và chưa phản ánh đầy đủ khả năng tổng quát hóa của mô hình. Cần có thêm tập test độc lập để kiểm chứng kết quả.