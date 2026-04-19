Thiết kế Kiến trúc & Logic
   Sơ đồ luồng hoạt động (Data flow)
   Request: Khách hàng truy cập URL có tham số, ví dụ: ?lang=jp.

Interceptor (Đánh chặn): LocaleChangeInterceptor sẽ "đánh chặn" request này, kiểm tra xem có tham số lang hay không.

Resolver (Xử lý): Nếu có, nó sẽ gửi giá trị jp cho LocaleResolver.

Storage (Ghi nhớ): LocaleResolver lưu cấu hình này vào máy khách.

View Rendering: Thymeleaf dựa vào Locale hiện tại để tìm từ vựng tương ứng trong các file .properties và hiển thị lên HTML.

Quyết định bộ lưu trữ: Chọn CookieLocaleResolver
Dựa trên yêu cầu số 2 của Sếp ("Hôm sau vào lại vẫn phải tự biết"), chúng ta bắt buộc dùng CookieLocaleResolver.

Lý do: SessionLocaleResolver sẽ bị xóa sạch ngay khi khách đóng trình duyệt. 
Chỉ có Cookie mới có thể lưu lại thông tin ngôn ngữ trên ổ cứng máy 
tính khách hàng trong thời gian dài (ví dụ: 1 năm), giúp hệ thống "nhớ" được sở thích của họ ở lần truy cập sau.

Kịch bản Test rủi ro (Bẫy dữ liệu)
   Tình huống: Khách hàng cố tình nhập URL: http://localhost:8080/?lang=ar (Tiếng Ả Rập - chúng ta không có file messages_ar.properties).

Kết quả xử lý của hệ thống:

Spring Boot sẽ tìm file messages_ar.properties nhưng không thấy.

Theo cơ chế Resource Bundle Fallback, nó sẽ tìm đến ngôn ngữ gần nhất hoặc mặc định.

Vì ta đã cấu hình resolver.setDefaultLocale(Locale.ENGLISH) và có file messages.properties (mặc định), hệ thống sẽ tự động lùi về hiển thị Tiếng Anh.

Trải nghiệm khách hàng: Trang web vẫn hiển thị nội dung Tiếng Anh rõ ràng, không có lỗi 400, không có trang trắng, đảm bảo tính ổn định tuyệt đối cho hệ thống.