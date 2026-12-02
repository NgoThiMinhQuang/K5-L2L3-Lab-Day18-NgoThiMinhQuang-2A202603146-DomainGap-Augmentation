# Gợi ý rà tay 24 ảnh test

Đã xem ảnh gốc và box trong `data/prelabel/test.xml`, kèm phóng to các vùng nghi ngờ. Đây là gợi ý để bạn đối chiếu bằng mắt, không phải nhãn đã sửa hoặc kết luận chấm điểm. Chưa thay đổi XML. Nếu bạn đã sửa nháp trong trình duyệt, box hiện tại có thể khác danh sách này.

Tọa độ `(x1, y1, x2, y2)` tính trên ảnh gốc **480×300**, gốc ở góc trên trái. Số box bên dưới là thứ tự trong XML gốc và trên các ảnh tổng hợp trong `work/label_review/`; không nhất thiết là số hiển thị của công cụ rà nhãn. Sau khi xóa, hãy tìm theo vị trí thay vì theo số.

## Các lỗi nhìn thấy rõ, nên ưu tiên đối chiếu và sửa

| Ảnh | Box gốc / vị trí | Nhận xét và thao tác đề xuất |
|---|---|---|
| r011.jpg | `person` #8 `(332,130,352,179)`; #10 `(288,139,302,176)` | Hai người bên phải đang đi xe đạp, thấy tư thế và bánh xe. Xóa hai nhãn `person` nếu bạn xác nhận. Không đổi thành `car`. |
| r011.jpg | Người áo sáng màu, khoảng x=220–230, y=147–172, bên trái người áo đỏ | Có người đứng/đi bộ chưa có box. Thêm `person` ôm phần nhìn thấy nếu bạn xác nhận vật đủ lớn theo quy tắc. Tọa độ này chỉ giúp tìm, bạn tự kéo box. |
| r018.jpg | `person` #3 `(66,151,77,171)` | Người phía trái giao lộ đang đi xe đạp. Xóa nhãn `person`. |
| r019.jpg | `car` #10 `(0,274,182,300)` | Box ở mép dưới ôm phần nắp ca-pô của xe gắn camera, không phải xe trong cảnh đường. Đề xuất xóa box này. |
| r025.jpg | `person` #3 `(50,150,66,180)` | Người áo trắng bên trái đang đạp xe, bánh xe thấy rõ khi phóng to. Xóa nhãn này. Giữ người đang đi bộ qua vạch giữa ảnh. |
| r029.jpg | `person` #1 `(321,135,347,185)` | Người phía phải đang đi xe đạp. Xóa nhãn `person`. |
| r030.jpg | `car` #3 `(3,273,228,300)` | Box dài ở sát đáy cũng là nắp ca-pô xe gắn camera. Đề xuất xóa. |
| r031.jpg | `person` #4 `(380,136,398,176)` | Người sát lề phải đang đi xe đạp. Xóa nhãn `person`. |
| r033.jpg | `person` #3 `(26,149,43,190)` | Người ở làn xe đạp bên trái đang đi xe. Xóa nhãn `person`. |
| r034.jpg | `person` #2 `(117,144,128,175)` | Người phía trái đường đang đi xe đạp. Xóa nhãn `person` khi đối chiếu lại. |

## Các vùng cần kiểm kỹ trước khi quyết định

| Ảnh | Vị trí | Cần kiểm tra |
|---|---|---|
| r014.jpg | `person` #2 `(58,153,68,172)` | Có vẻ là người đang đi xe đạp trên vỉa hè trái; ảnh nhỏ/mờ. Phóng to để xác nhận rồi xóa nếu đúng là đang đi xe. |
| r028.jpg | `person` #16 `(28,144,42,173)` | Người phía trái, ngay bên phải van trắng, có vẻ đang ngồi trên xe hai bánh. Xóa nếu xác nhận đang đi xe; vùng tối nên kiểm trực tiếp. |
| r028.jpg | `car` #10 `(0,142,27,173)` và #13 `(15,143,27,173)` | Hai box có vẻ cùng một van trắng ở mép trái. Box #10 còn ôm nhiều thân cây/phần tối. Kiểm lại, chỉ giữ một box cho van và ôm phần xe nhìn thấy. |
| r028.jpg | `car` #14 `(95,155,131,172)` | Vùng nằm sau/chồng lên hai người đi bộ phía trái. Kiểm tra thực sự có xe phía sau hay chỉ là nhãn nhầm; không xóa chỉ vì box giao với người. |
| r015.jpg | Nhóm người phía vỉa hè trái, x khoảng 35–95, y khoảng 150–190 | Nhiều người bị cây/xe che. Soát từng người và phần nhìn thấy; có thể thiếu người hoặc box chưa sát. Chưa đủ rõ để chốt thêm/xóa từ ảnh phóng to. |
| r011.jpg | `person` #3 áo đỏ và #4 áo xanh | Hai người này có dáng đứng/đi bộ. Đừng xóa theo hai người đi xe ở bên phải; tự kiểm lại riêng từng người. |

## Tổng kiểm theo từng ảnh

“Chưa thấy lỗi rõ” nghĩa là chưa phát hiện lỗi chắc chắn trong lần xem này, bạn vẫn cần rà trực tiếp. Không cần cố sửa một ảnh nếu nhãn đúng.

| Ảnh | Kết quả rà sơ bộ |
|---|---|
| r011 | Người đi xe bị gán person; nghi thiếu người áo sáng màu. |
| r012 | Chưa thấy lỗi rõ; ảnh tối, xem kỹ người phía trái. |
| r013 | Chưa thấy lỗi rõ. |
| r014 | Kiểm người đi xe phía trái; xe bị cắt ở mép ảnh cần đối chiếu quy tắc vật nhỏ. |
| r015 | Kiểm nhóm người bị che phía trái và chuỗi xe đỗ phía phải. |
| r016 | Chưa thấy lỗi rõ. |
| r017 | Chưa thấy lỗi rõ. |
| r018 | Person đang đi xe đạp. |
| r019 | Nhãn car sai ở nắp ca-pô sát đáy. |
| r020 | Chưa thấy lỗi rõ; kiểm xe nhỏ ở xa. |
| r021 | Chưa thấy lỗi rõ; vùng xe phía trái khá tối. |
| r022 | Chưa thấy lỗi rõ. |
| r023 | Chưa thấy lỗi rõ. |
| r024 | Hai người đi bộ có nhãn; xe giữa/sau người bị che, không xóa chỉ vì box giao nhau. |
| r025 | Person phía trái đang đi xe đạp; người giữa ảnh đi bộ, nên giữ. |
| r026 | Chưa thấy lỗi rõ; nhóm ba người trái ảnh đứng/đi bộ, không tự động xóa. |
| r027 | Chưa thấy lỗi rõ. |
| r028 | Kiểm trùng van trái, person ngồi xe và car phía sau người. Hai box xe trắng phía phải (#7, #8) có thể là hai xe khác nhau, không gộp chỉ vì chồng nhau. |
| r029 | Person phía phải đang đi xe đạp. Các box car phía sau bụi cây phải là xe nhìn thấy, đừng nhầm với biển chữ cạnh đó. |
| r030 | Nhãn car sai ở nắp ca-pô; car nhỏ sát cây phải ảnh có vẻ là một phần xe bị che, cần kiểm trước khi xóa. |
| r031 | Person phía phải đang đi xe đạp. |
| r032 | Chưa thấy lỗi rõ; kiểm kỹ nhóm người và xe trong vùng tối phía phải. |
| r033 | Person phía trái đang đi xe đạp. |
| r034 | Person phía trái đang đi xe đạp. |

Quy tắc đề: `person` chỉ gồm người đi bộ hoặc đứng, bỏ người đang đi xe đạp/xe máy. `car` gồm ô tô con, SUV, bán tải, van, xe tải; bỏ xe buýt. Bỏ vật nhỏ hơn khoảng 12×12 pixel theo hướng dẫn; không xóa hàng loạt chỉ vì một cạnh box dưới 12, nhất là người có dáng cao hẹp. Box ôm phần nhìn thấy.

Sau khi xem đủ 24 ảnh, bấm **Tải XML**, lưu thành `results/test_labels.xml`. Khi đã có cả XML train, chạy `scripts/lab.py labels` để xem thống kê và ảnh tổng hợp. Báo cáo chỉ ghi các sửa đổi bạn thực sự xác nhận và thực hiện.
