# Phiếu kết quả kiểm

Họ tên: Phạm Thị Thu Hà
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 150.0.7871.250 trong Electron 43.8.13 (Integrated Browser)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 106/106 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa xác nhận được: dịch vụ W3C HTML Validator đang offline do sự cố; cần gửi file upload khi dịch vụ hoạt động lại |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa xác nhận được: dịch vụ W3C CSS Validator đang offline do sự cố; cần gửi file upload khi dịch vụ hoạt động lại |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Phần đầu xếp dọc, cao khoảng 320,6 px; khung lọc ẩn; 1 thẻ mỗi dòng |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Phần đầu xếp dọc, cao khoảng 320,6 px; khung lọc ẩn; 2 thẻ mỗi dòng |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Phần đầu xếp 1 hàng, cao khoảng 70,3 px; khung lọc rộng 220 px; 4 thẻ mỗi dòng; nút Giỏ hàng cao 45,6 px |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Phần đầu xếp 1 hàng, cao khoảng 70,3 px; khung lọc hiện 220 px; 4 thẻ mỗi dòng |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | Không, quét từng bước 20 px từ 320 px đến 1400 px không có phần tử tràn hoặc thanh cuộn ngang |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | `flex-basis: 20%` thắng, nằm trong `@media (min-width: 1024px)`; `flex-basis: 40%` của khối 768 px bị gạch; phần cơ sở `100%` trong `flex: 1 1 100%` của quy tắc gốc bị thay |
