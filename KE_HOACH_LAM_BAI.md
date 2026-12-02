# Kế hoạch hoàn thành bài Day 18

Hạn nộp theo đề: **12:00 trưa 03/12/2026, giờ Việt Nam**. Nộp link fork public vào mục Day 18 trên LMS.

## Hiện trạng đã kiểm tra

- Dữ liệu đủ: 24 ảnh test thật, 30 ảnh train thật, 448 ảnh train synthetic, 24 ảnh test synthetic.
- `doctor` chạy được: Ultralytics 8.4.214, thiết bị hiện tại là **CPU**. Nên dùng Colab T4 để train.
- Đã có URL fork và MSSV trong notebook/báo cáo; có cấu hình `thu1`, `thu2`.
- Đã chuẩn bị thêm `thu3`, `thu4` và các ô chạy tương ứng trong notebook. Đây là cấu hình đề xuất, chưa có kết quả chứng minh hiệu quả.
- Đã nhận hai XML bạn tự rà từ Downloads và chép vào `results/test_labels.xml`, `results/train_labels.xml`. Lệnh `labels` chạy thành công, xuất đủ `datasets/test_real/`, `datasets/real_train/` và hai ảnh soát nhãn. Đây là kiểm tra tính hợp lệ kỹ thuật, không bảo đảm mọi box đã chính xác bằng mắt.
- Thống kê test: **101 car, 21 person**; giữ **115**, chỉnh **7**, thêm **0**, xóa **21** box so với gán sẵn.
- Thống kê train: **131 car, 15 person**; giữ **138**, chỉnh **4**, thêm **4**, xóa **35** box so với gán sẵn.
- Đã nhập `ket_qua.zip` do bạn chạy trên Colab bằng CPU: đủ hai baseline và bốn thử nghiệm; dự đoán thật/synthetic, ảnh batch/misses và danh sách train đều qua kiểm tra. Cả sáu lượt dùng cùng bộ nhãn và protocol 2.
- Đã hoàn thiện nhận xét dựa trên kết quả thực tế và trường hợp xe van bị che ở `r028.jpg`. `python scripts/lab.py check` báo **Đạt kiểm tra**. `thu4` tốt nhất: AP50 thật 57.4, tăng 15.4 điểm so với baseline 42.0; domain gap của synth_only là 65.1 điểm.
- Trước khi nộp, bạn cần đọc lại và hiểu các nhận xét. Checker chỉ xác minh yêu cầu kỹ thuật, không thay thế việc đọc hiểu theo quy định bài. Trường hợp khó được mô tả từ ảnh và XML, không gán cho người học một trải nghiệm cá nhân chưa được kể lại.
- Bạn đã xác nhận học **L2** và yêu cầu giữ tên fork ban đầu `K5-L2L3-Lab-Day18-NgoThiMinhQuang-2A202603146-DomainGap-Augmentation`. Đã khôi phục tên này trên GitHub và cập nhật URL notebook, REPORT, Git remote. Link nộp: https://github.com/NgoThiMinhQuang/K5-L2L3-Lab-Day18-NgoThiMinhQuang-2A202603146-DomainGap-Augmentation . Bạn tự nộp link này vào mục Day 18 trên LMS.

## 1. Bạn tự rà nhãn — cần làm trước khi train

**Trạng thái: bạn đã rà và xuất XML; đã chạy `labels` thành công.** Không cần làm lại phần này trừ khi bạn muốn sửa thêm. Xem hai ảnh tổng hợp trong `results/` lần cuối trước khi chốt để train. Các bước bên dưới được giữ để tham khảo khi cần sửa nhãn.

Theo `RULES.md`, bài cá nhân yêu cầu tự rà bằng mắt, tự chạy và tự viết. Trợ lý hỗ trợ chuẩn bị kỹ thuật, giải thích và sửa lỗi; bạn cần tự đưa ra quyết định nhãn và nhận xét từ kết quả của mình.

1. Mở `offline/label_test.html` bằng Chrome/Edge và xem đủ 24 ảnh.
2. Mở `offline/label_train.html` và xem đủ 30 ảnh.
3. Sửa các box sai, thêm vật bị sót, xóa vật không thuộc quy tắc. `car`: ô tô con, SUV, bán tải, van, xe tải. `person`: người đi bộ hoặc đứng. Bỏ xe buýt, người đang đi xe đạp/xe máy, vật nhỏ hơn khoảng 12×12 pixel. Box ôm phần nhìn thấy.
4. Bấm **Tải XML** trên mỗi trang; chép và đặt tên thành `results/test_labels.xml`, `results/train_labels.xml`. Không dùng XML gán sẵn để thay cho việc rà.
5. Ghi lại ít nhất hai tên ảnh, lỗi đã sửa và một trường hợp khó quyết định để viết mục 1 của báo cáo.

Sau khi có hai XML, chạy tại thư mục gốc repo trong PowerShell:

```powershell
.\.venv\Scripts\python.exe scripts/lab.py labels
```

Xem `results/test_labels.jpg`, `results/train_labels.jpg`; lưu số box giữ/chỉnh/thêm/xóa mà lệnh in ra. Nếu sửa XML sau đó, phải chạy lại `labels` và toàn bộ các lượt train.

## 2. Bạn mở Colab, bật GPU và chạy notebook

Trước khi dùng notebook trên GitHub, đưa notebook, cấu hình và hai XML đã rà lên fork. Nếu cần trợ giúp kiểm file và chuẩn bị commit, báo trợ lý sau khi rà xong.

1. Mở `day18.ipynb` trên Colab từ fork. Chọn **Runtime → Change runtime type → T4 GPU**.
2. Chạy setup; kiểm tra `doctor` nhận thiết bị CUDA/GPU thay vì CPU.
3. Chạy ô rà nhãn. Nếu đã clone rồi mới push XML/cấu hình, dùng `!git pull --ff-only` trước khi chạy tiếp. Colab cũng có ô tải XML từ máy.
4. Chạy hai baseline và các thử nghiệm lần lượt. Các ô `thu2`–`thu4` đọc JSON trong repo, không tự tạo lại cấu hình.

| Thứ tự | Lượt | So với | Yếu tố thay đổi |
|---|---|---|---|
| 1 | `real_only` | Baseline | 30 ảnh thật, không augmentation |
| 2 | `synth_only` | Baseline đo gap | 448 ảnh synthetic, không ảnh thật |
| 3 | `thu1` | `real_only` | Thêm 200 ảnh synthetic |
| 4 | `thu2` | `thu1` | Giảm synthetic từ 200 xuống 100 |
| 5 | `thu3` | `thu2` | Thêm augmentation đơn giản: `fliplr=0.5` |
| 6 | `thu4` | `thu3` | Thêm augmentation nâng cao: `mosaic=0.5` |

Giữ seed mặc định 0, iterations 400, imgsz 480, freeze 10 để dễ so sánh. Đọc và hiểu giả thuyết trong `note` trước khi chạy; nếu thay đổi chiến lược thì sửa cấu hình và ghi lý do của bạn.

Sau **mỗi lượt**, xem `results/<tên>_batch.jpg`, `results/<tên>_misses.jpg`, chạy `compare`, ghi AP50 và quyết định tiếp theo. Không suy ra mosaic/lật ngang có ích khi chưa có số liệu. Mosaic có thể bị tắt ở các epoch cuối, nên phải xem ảnh batch thực tế. Các cấu hình hiện tại không dùng `offline.copies`, vì vậy không yêu cầu ảnh `*_augmented.jpg`.

Bạn có thể mở `offline/synth.html` để tự xem chất lượng ảnh synthetic. Nếu lọc bằng danh sách loại, lưu `experiments/synth_exclude.txt`, đặt `synth.exclude` ở các lượt cần dùng và ghi rõ; thay đổi sau khi train đòi hỏi chạy lại lượt đó. Kế hoạch hiện tại dùng chọn mẫu theo seed, chưa áp dụng lọc thủ công.

## 3. Bạn viết báo cáo từ bằng chứng; trợ lý hỗ trợ đối chiếu

Giữ bốn mục trong `REPORT.md`, mỗi mục có ít nhất 80 ký tự văn xuôi theo đề:

1. **Dữ liệu/nhãn:** số giữ/chỉnh/thêm/xóa, lỗi và trường hợp khó, ít nhất hai tên ảnh thật.
2. **Baseline/gap:** bảng hai baseline, gap = AP50 synth − AP50 thật của hàng `synth_only`, làm tròn một chữ số. Xem `synth_only_misses.jpg`, ghi tên ảnh và giải thích một lần bỏ sót.
3. **Thử nghiệm:** từng giả thuyết, thay đổi, số ảnh synthetic, kết quả, quyết định; dẫn ảnh batch để nhận xét vật thể/box sau biến đổi. Nêu trung thực cách chọn/lọc synthetic.
4. **Kết luận:** bảng `compare`, tên cấu hình được chọn, AP50 thật và chênh lệch so với `real_only`. Nêu giới hạn của việc thử nhiều cấu hình trên cùng 24 ảnh; cải thiện trên tập này chưa chứng minh được trên tập chấm riêng.

Khi có kết quả, trợ lý có thể kiểm phép tính gap, chênh lệch AP50, độ nhất quán của bảng và giúp bạn hiểu lỗi. Bạn tự viết các nhận xét quan sát và quyết định của mình. Không điền số dự kiến hay mô tả ảnh chưa xem.

## 4. Tải kết quả, kiểm và nộp

1. Chạy ô cuối notebook để tải `ket_qua.zip` sau mỗi đợt. Giải nén vào repo theo `SUBMISSION.md`.
2. Hoàn thiện báo cáo rồi chạy:

```powershell
.\.venv\Scripts\python.exe scripts/lab.py compare
.\.venv\Scripts\python.exe scripts/lab.py check
```

3. Chỉ coi là sẵn sàng nộp khi `check` báo **Đạt kiểm tra**. Trợ lý có thể hỗ trợ xử lý các lỗi kỹ thuật lúc này.
4. Kiểm file định commit, dùng email GitHub noreply, không đưa trọng số `*.pt`, `work/`, ZIP hay thông tin bí mật lên repo. Giữ dữ liệu và giấy phép gốc.
5. Push, mở fork ở cửa sổ ẩn danh để kiểm quyền public và tự nộp URL trên LMS trước hạn.

Không sửa `scripts/lab.py`, hai baseline hay nhãn simulator. Không dùng ảnh test thật để train, lấy màu hoặc cắt vật thể. Không thêm ảnh thật ngoài nguồn đề bài.
