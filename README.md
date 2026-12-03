# LUCKY BIỂN – Web App

## Chạy thử
- Mở `index.html` trên trình duyệt hiện đại.
- Để cài PWA/offline đầy đủ, tải toàn bộ thư mục lên hosting có HTTPS (ví dụ hosting tĩnh) rồi mở bằng Chrome và chọn **Cài đặt ứng dụng / Add to Home screen**.

## Tính năng
- Quản lý hồ sơ khách hàng: tên, điện thoại, ngày sinh, giới tính, chiều cao, mục tiêu, ghi chú.
- Ghi nhận nhiều lần cân cho từng khách hàng.
- Nguồn đo: Rapido/Fitdays từ ảnh, OCR nhận dạng sơ bộ và điền thử chỉ số; người dùng phải đối chiếu ảnh và xác nhận. Tanita nhập thủ công.
- Lưu dữ liệu trên trình duyệt bằng localStorage; sao lưu/khôi phục JSON.
- Phân tích thay đổi cân nặng, BMI, mỡ, cơ, nước; biểu đồ tiến trình đơn giản.
- Báo cáo có thể in hoặc lưu PDF qua trình duyệt.

## Lưu ý quan trọng
- Dữ liệu chỉ nằm trên trình duyệt/thiết bị đang dùng, không tự đồng bộ giữa thiết bị.
- Không xóa dữ liệu trang hoặc bộ nhớ trình duyệt nếu chưa sao lưu JSON.
- Ảnh đính kèm được thu nhỏ trước khi lưu để tiết kiệm bộ nhớ. OCR tải thư viện từ CDN nên cần Internet ở lần đọc ảnh; ảnh được đọc qua FileReader và tăng tương phản trước khi nhận dạng. Kết quả có thể sai và bắt buộc kiểm tra lại. Tanita vẫn nhập thủ công.
- Các chỉ số từ cân phân tích cơ thể là ước tính, không phải chẩn đoán y khoa.

## Bản Android
Thư mục `lucky_bien_android` là mã nguồn Android Studio dùng WebView để chạy giao diện offline/cục bộ. APK chưa được biên dịch trong môi trường tạo mã này; cần Android Studio + Android SDK để Build APK.


## OCR V3 – cập nhật Railway
- Phiên bản này dùng Tesseract.js 5.1.1 với worker/core/language URL được chỉ định rõ; lần đầu cần Internet để tải lõi OCR và dữ liệu `eng`.
- Cache PWA được đổi thành `lucky-bien-v3-ocr`; trang HTML được lấy mới từ máy chủ để tránh giữ bản cũ.
- Sau khi Railway deploy xong, mở URL Railway bằng Chrome, tải lại trang. Nếu vẫn còn bản cũ: Chrome > Cài đặt trang web > Bộ nhớ > Xóa dữ liệu, sau đó mở lại URL.
- Lần đầu OCR có thể mất một lúc để tải dữ liệu. OCR chỉ điền sơ bộ, cần đối chiếu với ảnh trước khi lưu. Mẫu Fitdays khác nhau có thể cần tinh chỉnh quy tắc trích xuất.


Bản V4: tăng độ ổn định khởi tạo Tesseract.js, thử CDN dự phòng jsDelivr/unpkg, tắt Blob worker để tương thích môi trường hạn chế, và hiển thị chi tiết lỗi thay vì `undefined`.
