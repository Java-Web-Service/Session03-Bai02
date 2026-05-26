Câu 1: Các thành phần có trong HTTP Request
Dựa vào hình ảnh gói tin Request ní gửi, các thành phần được bóc tách cụ thể như sau:

HTTP Method (Phương thức): POST (Dùng để gửi dữ liệu lên Server nhằm tạo mới một tài nguyên - ở đây là tạo mới sản phẩm).

URL / Request URI (Đường dẫn): /api/sanpham

HTTP Version (Phiên bản): HTTP/1.1

Request Body (Thân tin nhắn): Cục JSON chứa thông tin sản phẩm muốn tạo: {"ten":"Laptop","gia":15000000,"tonkho":10}

Giải thích ý nghĩa các HTTP Headers trong Request:
Host: example.com: Chỉ định tên miền (domain) của server mà client đang muốn gửi request tới.

Content-Type: application/json: Báo cho Server biết định dạng của dữ liệu nằm dưới phần Body đang là JSON. Nhờ có dòng này mà Spring Boot mới biết đường tự động map chuỗi chữ thành Object Java đó ní.

Authorization: Bearer abc123: Chứa token xác thực (chứng minh danh tính). Thằng này giống như cái "thẻ thông hành", báo cho Server biết client này là ai, có quyền tạo sản phẩm hay không.

Content-Length: 48: Định lượng độ dài (kích thước) của phần Request Body tính bằng đơn vị bytes (Cục JSON dưới body dài đúng 48 ký tự).

Câu 2: Các thành phần có trong HTTP Response
Dựa vào hình ảnh gói tin Response, các thành phần gồm:

Status Line (Dòng trạng thái): HTTP/1.1 201 Created

Response Body (Dữ liệu trả về): Chuỗi JSON của sản phẩm sau khi đã tạo thành công dưới Database (đã được Server cấp cho cái ID tự tăng là 101): {"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}

Phân tích Mã trạng thái 201 Created:
Thuộc nhóm: 2xx (Nhóm thông báo thành công - Success).

Ý nghĩa: Báo hiệu rằng yêu cầu (request) của client đã được server xử lý hoàn tất và hệ thống đã tạo mới thành công một tài nguyên trên máy chủ. Trong thực tế, cứ API tạo mới dữ liệu (POST) thành công là phải trả về 201 mới đúng chuẩn RESTful.

Giải thích các Headers trong Response:
Date: Thời gian chính xác mà Server xử lý và phản hồi lại gói tin này.

Content-Type: application/json: Báo ngược lại cho Client biết dữ liệu Server trả về đang ở dạng JSON để Client tự parse ra hiển thị.

Location: /api/sanpham/101: Đường dẫn trực tiếp dẫn tới tài nguyên mới vừa được tạo ra.

Câu 3: Kịch bản tìm sản phẩm không tồn tại
Nếu client gửi request GET /api/sanpham/999 nhưng sản phẩm mang ID 999 không có trong hệ thống, mã trạng thái HTTP được trả về sẽ là:

Mã trạng thái: 404 Not Found

Giải thích: Đây là mã tiêu chuẩn thuộc nhóm 4xx (Lỗi từ phía Client). Nó có ý nghĩa thông báo rằng: Server đã nhận được yêu cầu, vẫn kết nối bình thường, nhưng không tìm thấy tài nguyên nào trùng khớp với đường dẫn (hoặc ID) mà client đang đòi hỏi.

Câu 4: Server gặp lỗi xử lý không xác định
Khi Server xảy ra xung đột nội bộ, sập nguồn, hoặc code Backend bị dính ngoại lệ (Exception) mà lập trình viên chưa bắt (catch) kịp dẫn tới việc không thể hoàn thành request, hệ thống sẽ trả về mã:

Mã trạng thái: 500 Internal Server Error

Ý nghĩa: Đây là mã "quốc dân" thuộc nhóm 5xx (Lỗi từ phía Server), dùng để đại diện cho tất cả các trường hợp Server gặp lỗi không xác định hoặc lỗi xử lý nội bộ chung chung mà không thể đưa ra lý do cụ thể hơn cho Client.