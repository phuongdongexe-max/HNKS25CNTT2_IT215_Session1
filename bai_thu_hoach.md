# BÀI THU HOẠCH: WEB BACKEND & FASTAPI
## PHẦN 1: KHÁI NIỆM CƠ BẢN
Backend là phần hệ thống vận hành khuất sau giao diện, chịu trách nhiệm xử lý logic nghiệp vụ, bảo mật hệ thống và quản trị cơ sở dữ liệu.
Mô hình Client - Server là kiến trúc giao tiếp hai chiều cơ bản. Client tiếp nhận tương tác gửi yêu cầu đi và Server tiếp nhận xử lý trả kết quả về.
API là giao diện lập trình ứng dụng đóng vai trò cầu nối trung gian cho phép các hệ thống độc lập trao đổi dữ liệu an toàn.
JSON là định dạng văn bản siêu nhẹ cấu trúc theo cặp khóa-giá trị chuyên dùng để lưu trữ và truyền tải dữ liệu giữa Client và Server.

## PHẦN 2: KIẾN THỨC WEB CƠ BẢN
HTTP là giao thức truyền tải siêu văn bản quy định tập hợp quy tắc chuẩn hóa để Client và Server đóng gói thông điệp trao đổi qua Internet.
Phương thức GET dùng để gửi yêu cầu truy xuất và đọc dữ liệu sẵn có trên Server về hệ thống khách.
Phương thức POST dùng để gửi dữ liệu mới lên Server nhằm mục đích khởi tạo một bản ghi dữ liệu mới.
Phương thức PUT dùng để gửi khối dữ liệu lên Server nhằm cập nhật hoặc thay thế toàn bộ thông tin bản ghi cũ.
Phương thức DELETE dùng để gửi chỉ thị yêu cầu Server gỡ bỏ hoàn toàn một bản ghi dữ liệu cụ thể.

## PHẦN 3: TÌM HIỂU FASTAPI
FastAPI là một web framework mã nguồn mở thế hệ mới có hiệu năng cực cao được xây dựng chuyên biệt trên nền tảng ngôn ngữ Python.
Ứng dụng chính của FastAPI là hỗ trợ lập trình viên xây dựng các hệ thống Backend API tốc độ cao, tối ưu hóa cho các dịch vụ vi mô.
Khác biệt của FastAPI so với framework truyền thống nằm ở tốc độ xử lý bất đồng bộ async tiệm cận NodeJS và Go.
FastAPI có khả năng tự động hóa việc sinh tài liệu kiểm thử tương tác trực quan Swagger UI mà không cần cấu hình thủ công.
Framework này tích hợp sẵn cơ chế bắt lỗi và kiểm chuẩn kiểu dữ liệu nghiêm ngặt giúp tối giản hóa lỗi vận hành.

## PHẦN 4: TỔNG KẾT
Bài thu hoạch định hình tư duy hệ thống bằng cách liên kết luồng dữ liệu truyền tải từ Client qua giao thức HTTP dưới dạng dữ liệu JSON, được định tuyến bởi API và xử lý tối ưu nhờ hiệu năng vượt trội của framework hiện đại FastAPI.
