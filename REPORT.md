# Báo cáo Day 18

Số liệu và nhận xét dựa trên sáu lượt chạy Colab, nhãn đã rà và ảnh kết quả; các đầu ra được đối chiếu bằng công cụ của lab.

Mã số: 2A202603146
Level: L2
Link fork GitHub: https://github.com/NgoThiMinhQuang/K5-L2L3-Lab-Day18-NgoThiMinhQuang-2A202603146-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, CPU (`device: cpu` trong cả sáu tệp kết quả).

## 1. Dữ liệu và rà nhãn

Tập dữ liệu gồm 30 ảnh train thật, 24 ảnh test thật để so cấu hình, 448 ảnh train synthetic và 24 ảnh test synthetic. Hai lớp là `person` và `car`. Nhãn thật do người học rà và xuất XML; lệnh `labels` chuyển sang YOLO và tạo ảnh tổng hợp. Sau rà, test có 101 car và 21 person; train có 131 car và 15 person.

| Tập | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| test_real | 115 | 7 | 0 | 21 |
| real_train | 138 | 4 | 4 | 35 |

Đối chiếu XML cho thấy `r011.jpg` đã xóa hai nhãn person ở phía phải, tương ứng người đang đi xe đạp và không thuộc lớp person theo quy tắc lab. Trong `r019.jpg`, box car sát đáy ảnh ôm nắp ca-pô của xe gắn camera đã được xóa. `r030.jpg` cũng xóa box ca-pô. Những ví dụ này cho thấy cần kiểm tra cả loại đối tượng lẫn vị trí box, thay vì giữ mọi dự đoán tự động.

Ở tập train, `r058.jpg` đã xóa hai box nắp ca-pô và một box car nhỏ bị gán trùng; đồng thời thêm ba box person cho người bị sót bên vỉa hè phải. `r068.jpg` thêm một person nhỏ sát cạnh xe dưới bóng cây. Đây là bốn box thêm được ghi trong thống kê train. `r077.jpg` đã xóa box car ở mép phải vì vùng đó là bụi cây/bóng tối. Các thay đổi này minh họa ba dạng lỗi khác nhau: gán thừa nền thành xe, đếm trùng một xe và bỏ sót người bị che hoặc có tương phản thấp.

Một trường hợp khó khác là `r029.jpg`: người sát lề phải chống chân khi vẫn ngồi trên xe đạp, dễ nhầm với người đứng. Cần xét cả tư thế và chiếc xe, không chỉ việc chân chạm đất. Theo quy tắc person chỉ gồm người đi bộ hoặc đứng ngoài tình huống đang đi xe, nhãn person này đã được xóa trong XML cuối. Không đổi lớp thành car vì xe đạp không thuộc hai lớp cần gán.

Trường hợp khó về mặt gán nhãn là `r028.jpg`: xe van ở mép trái vừa bị cắt bởi biên ảnh vừa bị cây che. Hai box car ban đầu `(0,142,27,173)` và `(15,143,27,173)` chồng lên cùng vùng xe, dễ bị hiểu thành hai đối tượng. Cách xử lý trong XML cuối là xóa box rộng bao cả vùng thân cây, giữ box hẹp cho phần van còn nhìn thấy. Lý do là không đếm hai lần cùng một xe và không suy rộng box sang phần bị che. Với các xe đỗ khác trong ảnh, box chồng nhau chưa đủ để kết luận trùng: cần kiểm tra đầu xe, thân xe và các phần nhìn thấy riêng trước khi xóa.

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

Chuỗi thử nghiệm cho thấy chỉ thêm nhiều synthetic chưa đem lại kết quả tốt nhất: `thu1` cải thiện chủ yếu ở car, còn person chỉ tăng từ 21.8 lên 23.3 AP50. Khi giảm xuống 100 synthetic ở `thu2`, AP50 person đạt 33.9, trong khi car giảm nhẹ từ 67.6 xuống 66.1. Vì vậy lợi ích chung của thu2 đến chủ yếu từ person. Tuy nhiên, kết quả này chưa chứng minh mọi tập con 100 ảnh đều tốt hơn mọi tập 200 ảnh. Cùng seed giúp chọn mẫu nhất quán, song khi đổi số ảnh, số epoch và thứ tự batch cũng có thể thay đổi trong cơ chế quy đổi iterations của lab.

Lật ngang ở `thu3` tăng AP50 chung thêm 1.7 điểm nhưng precision giảm từ 79.1 xuống 71.3, nên cải thiện có kèm đánh đổi về dự đoán thừa ở ngưỡng 0.25. Thêm mosaic ở `thu4` tăng AP50 person từ 37.0 lên 46.7 và AP50 car từ 66.4 lên 68.0. Recall chung giữ 59.0%, còn precision tăng lên 75.0%. Do AP50 đánh giá trên đường precision–recall qua nhiều ngưỡng tin cậy, AP50 vẫn có thể tăng khi recall ở một ngưỡng cố định không đổi. Kết quả ủng hộ chọn thu4, nhưng chưa đủ để kết luận mosaic luôn tốt hơn trong mọi điều kiện.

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
