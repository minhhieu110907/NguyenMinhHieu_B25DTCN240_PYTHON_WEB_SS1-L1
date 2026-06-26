Bài Thu Hoạch: Tổng Quan Web Backend và FastAPI
Phần 1: Khái niệm cơ bản
1. Backend là gì?
Khi tương tác với một trang web, toàn bộ giao diện, màu sắc hay nút bấm hiển thị thuộc về Frontend. Tuy nhiên, đằng sau sự vận hành đó là cả một hệ thống ngầm mang tên Backend. Backend là tập hợp của máy chủ, ứng dụng xử lý logic nghiệp vụ và cơ sở dữ liệu.

Nhiệm vụ cốt lõi của Backend không đơn thuần là "nhận và trả dữ liệu", mà là đảm bảo tính toàn vẹn, bảo mật và hiệu năng của hệ thống. Nó chịu trách nhiệm xác thực danh tính người dùng, phân quyền, tính toán các thuật toán phức tạp, kiểm định dữ liệu trước khi lưu trữ và tối ưu hóa truy vấn để hệ thống không bị sập khi số lượng người dùng tăng đột biến lên hàng triệu request đồng thời.

2. Client – Server là gì?
Mô hình Client - Server là kiến trúc mạng phân tán cơ bản nhất đặt nền móng cho Internet. Trong mô hình này, năng lực xử lý được phân chia giữa hai thực thể:

Client: Là thiết bị hoặc ứng dụng đại diện cho người dùng (trình duyệt, app mobile). Client chủ động gửi yêu cầu (Request) lên máy chủ và dựng giao diện hiển thị kết quả.

Server: Là máy chủ luôn ở trạng thái cấu hình sẵn để lắng nghe tại một cổng. Khi nhận Request, Server phân tích, thực thi logic, truy xuất DB và đóng gói kết quả trả về .

Đặc điểm mấu chốt của kiến trúc này là tính bất đối xứng: Server hoàn toàn ở thế bị động, không bao giờ tự ý gửi dữ liệu về Client nếu không có Request khởi tạo từ trước (ngoại trừ dùng các giải pháp duy trì kết nối như WebSockets).

3. API là gì?
API là tập hợp các quy tắc, định nghĩa và giao thức cho phép các phần mềm độc lập giao tiếp và trao đổi dữ liệu an toàn.

Trong Web hiện đại, API (đặc biệt là REST API) hoạt động như một cửa ngõ tách biệt hoàn toàn Frontend và Backend. Nhờ API, Backend có thể thay đổi toàn bộ mã nguồn lõi hoặc hệ quản trị cơ sở dữ liệu mà không làm phá vỡ giao diện Client, miễn là cấu trúc dữ liệu đầu ra của API được giữ nguyên.

4. JSON là gì?
JSONlà định dạng lưu trữ và trao đổi dữ liệu dạng văn bản, cấu trúc theo cặp khóa-giá trị (key-value) và mảng.

JSON gần như thay thế hoàn toàn XML trong truyền tải dữ liệu web vì ba lý do: dung lượng gói tin cực nhỏ giúp tiết kiệm băng thông; cấu trúc tường minh giúp con người dễ đọc; và các bộ thông dịch (như V8 Engine) có thể phân tích cú pháp (parse) chuỗi JSON thành object trong bộ nhớ với chi phí CPU cực thấp.

Phần 2: Kiến thức Web cơ bản
1. HTTP là gì?
HTTPlà giao thức truyền tải siêu văn bản ở tầng ứng dụng, quy định cách đóng gói dữ liệu giữa Client và Server.

Đặc tính kỹ thuật cốt lõi của HTTP là tính Stateless. Mỗi cặp Request - Response diễn ra độc lập, máy chủ xử lý xong sẽ "quên" Client ngay lập tức, không lưu vết phiên làm việc. Để duy trì trạng thái hệ thống (như giữ đăng nhập), lập trình viên bắt buộc phải tích hợp thêm Cookie, Session hoặc JWT (JSON Web Token).

2. GET / POST / PUT / DELETE dùng để làm gì?
Các phương thức này đại diện cho các hành động CRUD (Create, Read, Update, Delete) lên một tài nguyên cụ thể:

GET: Dùng để truy xuất dữ liệu từ Server. Yêu cầu tính Safe (không thay đổi trạng thái Server) và Idempotent (gọi nhiều lần trả kết quả như nhau). Tham số truyền qua URL nên dễ lộ và giới hạn độ dài.

POST: Dùng để gửi dữ liệu lên Server nhằm tạo tài nguyên mới hoặc thực thi logic. POST không có tính Idempotent (nhấn gửi 2 lần có thể sinh 2 bản ghi trùng). Dữ liệu được gói kín trong Request Body, bảo mật hơn và không giới hạn dung lượng.

PUT: Dùng để ghi đè toàn bộ tài nguyên hiện có hoặc tạo mới nếu chưa tồn tại. PUT mang tính Idempotent: gửi cùng một gói dữ liệu cập nhật nhiều lần thì trạng thái cuối cùng của tài nguyên không thay đổi.

DELETE: Dùng để xóa tài nguyên. Cũng mang tính Idempotent: lần đầu xóa thành công, các lần sau gọi lại dù trả về lỗi 404 thì bản chất hệ thống cũng không bị thay đổi thêm.

Phần 3: Tìm hiểu FastAPI
1. FastAPI là gì và dùng để làm gì?
FastAPI là một Web Framework mã nguồn mở hiệu năng cao dùng để xây dựng RESTful API bằng Python. Nó được thiết kế dựa trên kiến trúc của Starlette (xử lý core mạng) và Pydantic (xử lý kiểm định dữ liệu).

FastAPI chuyên dùng để xây dựng các hệ thống Microservices tốc độ cao, API Gateway chịu tải lớn và đặc biệt phù hợp để đóng gói các mô hình Machine Learning/AI thành dịch vụ web trực tuyến.

2. Sự khác biệt so với Web Framework truyền thống (Django, Flask)
Khi so sánh với các framework lâu đời, FastAPI có những bước dịch chuyển kiến trúc rõ rệt để tối ưu hóa hiệu năng và tốc độ phát triển:

Kiến trúc Bất đồng bộ: Các framework truyền thống dùng mô hình WSGI (đồng bộ). Mỗi request chiếm trọn một luồng CPU (Thread), khi gặp tác vụ chờ DB (I/O Bound) thì luồng bị nghẽn. FastAPI dùng mô hình ASGI bất đồng bộ (async/await). Khi gặp I/O, nó nhả luồng để xử lý request khác, giúp một máy chủ có thể chịu tải hàng chục ngàn kết nối đồng thời mà không nghẽn bộ nhớ.

Kiểm định dữ liệu bẩm sinh: Thay vì viết code kiểm tra định dạng đầu vào rườm rà, FastAPI dùng Pydantic tích hợp sẵn ngay tại cửa ngõ. Framework tự ép kiểu và kiểm định dữ liệu từ Client. Nếu dữ liệu sai, nó lập tức chặn request và trả về lỗi 422 mà không cần chạy sâu vào logic hệ thống, giúp giảm thiểu rủi ro lỗ hổng.

Tự động sinh tài liệu: Sự lệch pha đặc tả API giữa Backend và Frontend là bài toán tốn thời gian. FastAPI giải quyết điều này bằng cách tự động sinh ra trang tài liệu tương tác (Swagger UI / ReDoc) chuẩn OpenAPI trực tiếp từ mã nguồn, cho phép đội ngũ test API ngay trên trình duyệt mà không cần Postman.