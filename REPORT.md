# Báo cáo Day 18

Số liệu lấy từ sáu lượt chạy Colab và được đối chiếu bằng công cụ của lab. Bản nháp cần người học đọc lại các nhận xét và bổ sung trải nghiệm rà nhãn trước khi nộp.

Mã số: 2A202603146
Link fork GitHub: https://github.com/NgoThiMinhQuang/K5-L2L3-Lab-Day18-NgoThiMinhQuang-2A202603146-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, CPU (`device: cpu` trong cả sáu tệp kết quả).

## 1. Dữ liệu và rà nhãn

Tập dữ liệu gồm 30 ảnh train thật, 24 ảnh test thật để so cấu hình, 448 ảnh train synthetic và 24 ảnh test synthetic. Hai lớp là `person` và `car`. Nhãn thật do người học rà và xuất XML; lệnh `labels` chuyển sang YOLO và tạo ảnh tổng hợp. Sau rà, test có 101 car và 21 person; train có 131 car và 15 person.

| Tập | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| test_real | 115 | 7 | 0 | 21 |
| real_train | 138 | 4 | 4 | 35 |

Đối chiếu XML cho thấy `r011.jpg` đã xóa hai nhãn person ở phía phải, tương ứng người đang đi xe đạp và không thuộc lớp person theo quy tắc lab. Trong `r019.jpg`, box car sát đáy ảnh ôm nắp ca-pô của xe gắn camera đã được xóa. `r030.jpg` cũng xóa box ca-pô. Một trường hợp cần cân nhắc là `r028.jpg`: xe van ở mép trái vừa bị cắt ảnh vừa bị cây che, nên phải phân biệt hai box trùng một xe với hai xe thật khác nhau và chỉ ôm phần nhìn thấy. XML cuối đã bỏ box rộng ở mép trái, giữ box còn lại của van. Đây là mô tả từ đối chiếu ảnh và XML; trải nghiệm khó quyết định của người học cần được xác nhận trước khi nộp.

Ảnh test thật chỉ dùng đánh giá và so cấu hình. Danh sách train của các lượt dùng ảnh thật từ `datasets/real_train/` và ảnh synthetic từ `data/images/synth/`, không dùng `test_real` để train. Không sửa nhãn simulator, hai baseline hoặc `scripts/lab.py`; `scripts/augment.py` trong ZIP giống bản repo.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 42.0 | 62.2 | 21.8 | 89.7 |
| synth_only | 34.7 | 49.2 | 20.1 | 99.8 |

Với `synth_only`, domain gap bằng 99.8 − 34.7 = 65.1 điểm AP50. Model đạt AP50 rất cao trên ảnh mô phỏng nhưng thấp hơn `real_only` 7.3 điểm trên ảnh thật. Recall thật chỉ 31.1%, dù precision đạt 92.7%, cho thấy model bỏ sót nhiều vật thể ở ngưỡng tin cậy 0.25. Vì vậy precision cao riêng lẻ không đủ để kết luận model tốt trên ảnh thật.

Trong [synth_only_misses.jpg](results/synth_only_misses.jpg), ô `r028.jpg` có nhiều vật thể nhỏ và người phía trái bị đóng khung đỏ, trong khi chiếc xe lớn sát bên phải được tìm thấy. Cảnh thật có nhiều bóng cây, che khuất và vật thể nhỏ hòa vào nền. Các ảnh synthetic xuất hiện trong batch có bề mặt dựng, nhân vật và điều kiện chiếu sáng khác ảnh đường thật. Những khác biệt này có thể góp phần gây bỏ sót; ảnh minh họa chưa đủ để tách riêng nguyên nhân do kích thước, bóng tối hay che khuất.

## 3. Quá trình thử nghiệm

Các lượt đều dùng seed 0, iterations 400, imgsz 480, freeze 10 và cùng bộ nhãn, cùng train protocol 2. Chọn mẫu synthetic bằng cơ chế cố định theo seed của lab; không dùng bộ lọc ngày/đêm/mưa/sương, số vật thể hoặc danh sách loại thủ công. Vì vậy phần chọn synthetic ở đây là thử số lượng, chưa đánh giá riêng tác dụng của lọc chất lượng. `thu1` có 230 ảnh train; `thu2`–`thu4` có 130 ảnh. Không tạo bản sao offline (`offline: {}`).

| Lượt | Giả thuyết và yếu tố thay đổi | AP50 thật | Chênh với lượt đối chiếu | Diễn giải/định hướng |
|---|---|---:|---:|---|
| thu1 | Thêm 200 synthetic vào 30 ảnh thật có thể tăng khả năng khái quát so với real_only. | 45.4 | +3.4 so với real_only | Có cải thiện; thử giảm synthetic để kiểm tra ảnh hưởng của tỷ lệ trộn. |
| thu2 | Giảm synthetic từ 200 xuống 100 có thể giảm ảnh hưởng khác miền. | 50.0 | +4.6 so với thu1 | Kết quả ủng hộ dùng 100 ảnh trong thử nghiệm này; giữ tỷ lệ để thử augmentation. |
| thu3 | Chỉ thêm lật ngang fliplr=0.5 so với thu2. | 51.7 | +1.7 so với thu2 | Cải thiện nhỏ; tiếp tục kiểm tra thêm mosaic trên cùng tỷ lệ. |
| thu4 | Giữ fliplr=0.5 và chỉ thêm mosaic=0.5 so với thu3. | 57.4 | +5.7 so với thu3 | Cao nhất trong sáu lượt; chọn cấu hình này để kết luận trên tập so cấu hình. |

Các cột định hướng diễn giải chuỗi cấu hình và số liệu đã có; không phải nhật ký có dấu thời gian chứng minh quyết định đã được ghi giữa từng lượt. Giảm synthetic có lợi ở lần chạy này, nhưng chưa chứng minh mọi tập con 100 ảnh đều tốt hơn mọi tập 200 ảnh. Cùng seed giúp chọn mẫu nhất quán, song khi đổi số ảnh, số epoch và thứ tự batch cũng có thể thay đổi trong cơ chế quy đổi iterations của lab.

Ảnh [thu1_batch.jpg](results/thu1_batch.jpg) và [thu2_batch.jpg](results/thu2_batch.jpg) còn nhận ra người và ô tô; box bao các vật thể tương ứng trong các ô được hiển thị. Trong [thu3_batch.jpg](results/thu3_batch.jpg), ảnh `r059.jpg` và `r046.jpg` bị lật ngang so với batch thu2, các box đi theo vật thể và không thấy lệch rõ trong những ví dụ này. Trong [thu4_batch.jpg](results/thu4_batch.jpg), một số ô có ranh giới ghép các cảnh khác nhau, có vật thể bị cắt tại ranh giới; cần chú ý các vật nhỏ và box ở mép ghép. Batch chỉ là một mẫu minh họa, không bảo đảm mọi ảnh sau biến đổi đều đúng. Xe buýt trong ảnh synthetic không có box car, phù hợp quy tắc loại xe buýt. Mosaic có thể bị tắt ở các epoch cuối theo lịch của lab; xác suất cấu hình không đồng nghĩa mọi batch đều được ghép.

## 4. Kết quả và kết luận

Bảng dưới lấy từ `python scripts/lab.py compare`. AP50, recall và precision tính trên thang 0–100 theo cách đánh giá của lab; không dùng chỉ số validation tám ảnh in giữa log Ultralytics để thay thế kết quả này.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 42.0 | 62.2 | 21.8 | 49.2 | 64.5 | 89.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 34.7 | 49.2 | 20.1 | 31.1 | 92.7 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 57.4 | 68.0 | 46.7 | 59.0 | 75.0 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 51.7 | 66.4 | 37.0 | 59.0 | 71.3 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 50.0 | 66.1 | 33.9 | 59.0 | 79.1 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 45.4 | 67.6 | 23.3 | 55.7 | 73.9 | 99.6 |

Cấu hình được chọn: **thu4**, gồm 30 ảnh thật + 100 synthetic, lật ngang 0.5 và mosaic 0.5. AP50 thật tăng **57.4 − 42.0 = 15.4 điểm** so với `real_only`. AP50 car tăng 5.8 điểm, person tăng 24.9 điểm; recall chung tăng 9.8 điểm và precision tăng 10.5 điểm. Person vẫn thấp hơn car, nên vật thể người nhỏ hoặc bị che còn là hướng cần cải thiện.

Kết luận chỉ áp dụng cho sáu lượt dùng seed 0 trên cùng 24 ảnh thật. Tập so cấu hình nhỏ, và việc dùng lặp lại tập này để chọn cấu hình có thể làm đánh giá lạc quan. Chưa chạy nhiều seed hoặc tập kiểm định độc lập, nên không khẳng định mức tăng 15.4 điểm sẽ lặp lại trên dữ liệu mới hoặc tập chấm riêng của Coach. Hướng tiếp theo là thử nhiều seed và xác nhận trên tập riêng khi được cung cấp, đồng thời đánh giá riêng cách lọc synthetic thay vì suy ra hiệu quả chỉ từ số lượng.
