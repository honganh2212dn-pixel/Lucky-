# LUCKY BIỂN – Android project

Ứng dụng quản lý hồ sơ khách hàng và lịch sử đo thành phần cơ thể, thiết kế local-first.

## Tính năng hiện có
- Quản lý hồ sơ khách hàng (tên, điện thoại, ngày sinh, giới tính, chiều cao, ghi chú).
- Nhiều lần đo cho từng khách hàng.
- Tanita: nhập tay các chỉ số.
- Rapido/Fitdays: chọn ảnh báo cáo, thử OCR tiếng Việt/Anh qua Tesseract.js CDN; cần Internet để tải thư viện/ngôn ngữ OCR. Luôn rà soát và xác nhận kết quả trước khi lưu.
- So sánh lần đo gần nhất với lần trước, xem lịch sử.
- Báo cáo in / lưu PDF qua hộp thoại in của Android hoặc trình duyệt.
- Xuất/nhập bản sao lưu JSON.
- Hồ sơ lưu trong localStorage trên thiết bị, không đồng bộ cloud.

## Mở và build APK
1. Mở thư mục này bằng Android Studio (bản hỗ trợ Android Gradle Plugin 8.7.3).
2. Chờ Gradle Sync, cài Android SDK Platform 35 nếu Android Studio yêu cầu.
3. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK debug thường nằm tại `app/build/outputs/apk/debug/app-debug.apk`.

## Lưu ý
- Trong môi trường tạo tệp lần này không có Android SDK/Gradle cài sẵn, vì vậy chưa thể biên dịch và kiểm thử APK tại đây. Đây là project Android Studio có thể build thành APK.
- OCR hiện tải Tesseract.js từ CDN và cần Internet ở lần sử dụng. Nhập Tanita thủ công hoạt động ngoại tuyến.
- Dữ liệu chỉ lưu trên thiết bị. Hãy dùng Xuất dữ liệu để sao lưu định kỳ. Không dùng dữ liệu cân để chẩn đoán bệnh.
