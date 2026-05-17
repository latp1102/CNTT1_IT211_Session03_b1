Câu 1. Khái niệm Web Service
Web Service là một hệ thống phần mềm cho phép các ứng dụng giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet bằng các giao thức chuẩn (HTTP, HTTPS, SOAP…).
Đặc điểm chính
Hoạt động machine-to-machine (không cần giao diện người dùng).
Độc lập nền tảng và ngôn ngữ lập trình.
Trao đổi dữ liệu thông qua các định dạng chuẩn như XML hoặc JSON.

Câu 2. So sánh SOAP và REST
SOAP
Giao thức truyền tải: Có thể dùng HTTP, SMTP, TCP
Định dạng dữ liệu chính: XML
Trạng thái: Có thể Stateful hoặc Stateless
Tính dễ dàng triển khai: Phức tạp, cấu hình nhiều
Hiệu năng: Nặng hơn do XML
Mức độ phổ biến hiện nay: Giảm dần

REST
Giao thức truyền tải: Chủ yếu sử dụng HTTP/HTTPS 
Định dạng dữ liệu chính: JSON (phổ biến), XML 
Trạng thái: Stateless 
Tính dễ dàng triển khai: Đơn giản, dễ triển khai 
Hiệu năng: Nhẹ, nhanh 
Mức độ phổ biến hiện nay: Rất phổ biến

cau 3
<student>
<id>1</id>
<name>An</name>
<age>20</age>
</student>

Câu 4. Ưu điểm của JSON so với XML
JSON có nhiều lợi thế khi truyền dữ liệu trong Web Service
1.Nhẹ hơn XML
Ít ký tự thừa (không cần đóng/mở tag dài)
Giảm kích thước dữ liệu truyền qua mạng
2.Tốc độ xử lý nhanh
JavaScript đọc JSON trực tiếp thành object
Parse nhanh hơn XML
3.Dễ đọc và dễ viết
Cú pháp gần giống object trong lập trình
Lập trình viên dễ hiểu và bảo trì
4.Hiệu quả cho REST API
REST API hiện đại gần như mặc định dùng JSON