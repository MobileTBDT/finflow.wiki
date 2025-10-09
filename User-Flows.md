### **1. User Flow: Thiết lập ngân sách tháng lần đầu**

**🎯 Mục tiêu**
Giúp người dùng mới dễ dàng thiết lập kế hoạch chi tiêu hàng tháng, phân bổ ngân sách cho từng danh mục một cách trực quan để có thể chủ động quản lý tài chính ngay từ đầu.

**🖼️ Sơ đồ luồng**
<img width="1411" height="832" alt="UserFlow(1) drawio" src="https://github.com/user-attachments/assets/7a913939-4277-424b-b96b-0538c966bae9" />
*Hình 1. User Flow – Thiết lập ngân sách*

**🧩 Mô tả luồng**

**a. Bắt đầu & Đăng nhập/Đăng ký**
*   Người dùng mở ứng dụng. Nếu là lần đầu, người dùng thực hiện đăng ký. Nếu đã có tài khoản, người dùng đăng nhập.
*   Hệ thống xác thực và chuyển hướng đến Màn hình chính (Home Screen).

**b. Kích hoạt luồng tạo ngân sách**
*   Do chưa có ngân sách nào, Màn hình chính hiển thị một thông báo chào mừng và một lời kêu gọi hành động (call-to-action) rõ ràng, ví dụ: "Bắt đầu quản lý chi tiêu của bạn".
*   Người dùng nhấn vào nút **"Tạo ngân sách"**.

**c. Nhập tổng ngân sách**
*   Hệ thống điều hướng đến màn hình "Ngân sách tháng".
*   Người dùng nhập tổng số tiền dự định chi tiêu cho tháng này vào trường "Tổng ngân sách".

**d. Phân bổ ngân sách cho các danh mục**
*   Hệ thống tự động hiển thị danh sách các danh mục chi tiêu mặc định (ví dụ: Ăn uống, Đi lại, Hóa đơn, Giải trí...).
*   Người dùng có thể tùy chỉnh ngân sách cho từng danh mục bằng hai cách:
    *   **Nhập số tiền cụ thể:** Hệ thống tự động tính toán tỷ lệ phần trăm (%).
    *   **Chỉnh sửa tỷ lệ phần trăm (%):** Hệ thống tự động cập nhật số tiền tương ứng.

**e. Xác nhận và Lưu ngân sách**
*   Trong quá trình phân bổ, hệ thống hiển thị tổng số tiền đã phân bổ và cảnh báo nếu tổng này vượt quá hoặc chưa đủ 100% tổng ngân sách.
*   Khi tổng phân bổ chính xác bằng 100%, nút **"Lưu"** được kích hoạt.
*   Người dùng nhấn "Lưu" để xác nhận.

**f. Hoàn tất và quay về Màn hình chính**
*   Hệ thống lưu lại kế hoạch ngân sách của người dùng.
*   Ứng dụng tự động quay về Màn hình chính.

**g. Kết thúc luồng**
*   Màn hình chính giờ đây hiển thị bảng tóm tắt ngân sách vừa tạo, bao gồm tổng ngân sách, số tiền đã chi (hiện tại là 0), và số dư của các danh mục chính. Luồng thiết lập lần đầu hoàn tất.

---

### **2. User Flow: Ghi chép một khoản chi tiêu mới**

**🎯 Mục tiêu**
Cho phép người dùng ghi lại một khoản chi tiêu một cách nhanh chóng và dễ dàng, giúp cập nhật số dư ngân sách theo thời gian thực và duy trì thói quen theo dõi tài chính.

**🖼️ Sơ đồ luồng**

*Hình 2. User Flow – Ghi chép chi tiêu*
<img width="1411" height="831" alt="User Flow(2) drawio" src="https://github.com/user-attachments/assets/416728f0-400a-45f8-b454-9513092ab1c5" />

**🧩 Mô tả luồng**

**a. Bắt đầu từ Màn hình chính**
*   Người dùng đang ở Màn hình chính, nơi hiển thị tổng quan về ngân sách hiện tại.

**b. Khởi tạo giao dịch mới**
*   Người dùng nhấn vào nút hành động chính (thường là biểu tượng dấu **"+"**) để thêm một giao dịch mới.

**c. Nhập thông tin chi tiêu**
*   Hệ thống hiển thị màn hình "Thêm chi tiêu".
*   Người dùng điền các thông tin bắt buộc:
    *   **Số tiền:** Nhập số tiền vừa chi.
    *   **Danh mục:** Chọn một danh mục từ danh sách đã thiết lập trong ngân sách (ví dụ: "Ăn uống").

**d. Thêm thông tin tùy chọn (Optional)**
*   Người dùng có thể bổ sung các chi tiết khác để quản lý tốt hơn:
    *   **Ghi chú:** Mô tả chi tiết về khoản chi (ví dụ: "Cà phê cuối tuần với bạn bè").
    *   **Ngày chi tiêu:** Mặc định là ngày hiện tại nhưng có thể thay đổi.
    *   **Ảnh hóa đơn:** Đính kèm ảnh chụp hóa đơn.

**e. Lưu giao dịch**
*   Sau khi điền đủ thông tin cần thiết, người dùng nhấn nút **"Lưu"**.

**f. Cập nhật và Phản hồi hệ thống**
*   Hệ thống thực hiện các hành động sau:
    1.  Lưu lại giao dịch vào lịch sử.
    2.  Trừ số tiền vừa chi vào số dư của danh mục tương ứng (ví dụ: danh mục "Ăn uống").
    3.  Cập nhật lại tổng số tiền đã chi và tổng ngân sách còn lại.
*   Ứng dụng hiển thị một thông báo ngắn gọn xác nhận thành công (ví dụ: "Đã lưu chi tiêu thành công!").
*   Hệ thống tự động điều hướng người dùng quay lại Màn hình chính.

**g. Kết thúc luồng**
*   Trên Màn hình chính, người dùng ngay lập tức thấy số dư của danh mục "Ăn uống" và tổng ngân sách đã được cập nhật, phản ánh chính xác khoản chi vừa ghi nhận.

---

### **3. User Flow: Xem Báo cáo chi tiêu**

**🎯 Mục tiêu**
Cung cấp cho người dùng một cái nhìn tổng quan, trực quan về tình hình chi tiêu của họ thông qua biểu đồ và số liệu, giúp họ nhận biết thói quen tiêu dùng và phát hiện các danh mục vượt ngân sách.

**🖼️ Sơ đồ luồng**

*Hình 3. User Flow – Xem Báo cáo*
<img width="1412" height="832" alt="User Flow(3) drawio" src="https://github.com/user-attachments/assets/630910de-6cdb-4271-8763-c5c4d72c4223" />

**🧩 Mô tả luồng**

**a. Bắt đầu từ Màn hình chính**
*   Người dùng đang ở bất kỳ màn hình nào trong ứng dụng, thường là Màn hình chính.

**b. Truy cập màn hình Báo cáo**
*   Người dùng nhấn vào tab **"Báo cáo"** trên thanh điều hướng (navigation bar) hoặc menu.

**c. Hiển thị báo cáo mặc định**
*   Hệ thống điều hướng đến màn hình Báo cáo.
*   Theo mặc định, ứng dụng hiển thị báo cáo chi tiêu cho **tháng hiện tại**.
*   Thông tin được trình bày dưới dạng biểu đồ (tròn hoặc cột) để thể hiện tỷ trọng chi tiêu của từng danh mục.
*   Các danh mục đã chi vượt quá ngân sách được làm nổi bật bằng màu sắc đặc biệt (ví dụ: **màu đỏ**) để thu hút sự chú ý của người dùng.

**d. Tương tác với báo cáo (Tùy chọn)**
*   **Lọc theo thời gian:** Người dùng có thể nhấn vào bộ lọc thời gian để thay đổi phạm vi xem báo cáo (ví dụ: "Tuần này", "Tháng trước", "Quý này"). Hệ thống sẽ ngay lập tức tải lại dữ liệu và cập nhật biểu đồ tương ứng.
*   **Xem chi tiết:** Người dùng có thể nhấn vào một phần của biểu đồ (ví dụ: phần "Ăn uống") để xem danh sách chi tiết tất cả các giao dịch thuộc danh mục đó trong khoảng thời gian đã chọn.

**e. Kết thúc luồng**
*   Sau khi xem xét và nắm được thông tin, người dùng có thể điều hướng sang các tính năng khác hoặc đóng ứng dụng. Luồng kết thúc khi người dùng rời khỏi màn hình Báo cáo.