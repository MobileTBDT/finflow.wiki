# IV. MVP Features
Mục tiêu của phiên bản MVP (Minimum Viable Product) là tập trung giải quyết hành vi cốt lõi của người dùng – ghi chép, phân bổ và nhận phản hồi chi tiêu – bằng nỗ lực phát triển hợp lý nhất. Dựa trên phân tích khảo sát và mô hình Impact–Effort Matrix, nhóm xác định 03 tính năng trọng tâm cần có trong lần ra mắt đầu tiên.
<p align="center">
  <img width="909" height="553" alt="effort-matrix" src="https://github.com/user-attachments/assets/de28ae1d-761e-48b9-b8b8-29c375ece1a4" />
  <br>
  <em>Hình 4.1 – Ma trận Impact–Effort thể hiện mức độ quan trọng và độ phức tạp của các tính năng trong FinFlow.</em>
</p>

---

## 4.1 Phân bổ Ngân sách (Budget Allocation)
- **Mô tả**: Cho phép người dùng nhập tổng ngân sách dự kiến cho tháng, sau đó chủ động phân chia số tiền này thành các giới hạn chi tiêu cho từng danh mục chính (ví dụ: Ăn uống, Đi lại, Hóa đơn, Giải trí...).
- **Lý do lựa chọn** (Why this feature?):
  * Dữ liệu khảo sát chỉ ra mục đích hàng đầu khi quản lý chi tiêu của người dùng là để "Hạn chế chi tiêu quá tay" (75.5%).
  * Dữ liệu khảo sát chỉ ra lần lượt 36.7% và 28.6% người dùng không phân loại hoặc không biết được nhiều khoản chi tiêu. 

👉 Do đó, tính năng Phân bổ ngân sách được xem là nền tảng cốt lõi của FinFlow — giúp người dùng chủ động lập kế hoạch chi tiêu và hình thành thói quen quản lý tài chính ngay từ đầu tháng.
## 4.2 Ghi chép Chi tiêu Nhanh (Expense Logging)
- Mô tả: Cung cấp giao diện nhập liệu tối giản, cho phép người dùng ghi lại chi tiêu chỉ với vài thao tác: nhập số tiền, chọn danh mục và lưu. Ứng dụng sẽ tự động ghi nhận khoản chi và trừ vào ngân sách tương ứng.
- **Lý do lựa chọn** (Why this feature?):
  * 73.5% người dùng không ghi chép chi tiêu; 63.6% chỉ ghi nhớ trong đầu. Trong đó 46.9% cho rằng mất thời gian, 20.4% cho rằng ghi chép quá phức tạp.
  * Các ứng dụng hiện có bị đánh giá “phải nhập liệu thủ công quá nhiều” (61.5%) và “giao diện phức tạp” (35.1%).
  * Cải tiến so với đối thủ: Các ứng dụng hiện có bị chê vì "phải nhập liệu thủ công quá nhiều" (61.5%) và "giao diện phức tạp" (35.1%). 

👉 Tính năng này mang lại trải nghiệm nhanh – gọn – ít thao tác, trực tiếp giải quyết pain point chính của nhóm người trẻ.
## 4.3 Báo cáo & Thống kê chi tiêu (Visual Report)
- Mô tả: Hiển thị báo cáo chi tiêu dưới dạng biểu đồ tròn/cột đơn giản, dễ hiểu theo tuần hoặc tháng. Quan trọng nhất, hệ thống sẽ tự động làm nổi bật (bằng màu đỏ) các danh mục đã chi tiêu vượt quá ngân sách đã đặt ra.
- **Lý do lựa chọn** (Why this feature?):
  * 81.6% người dùng muốn theo dõi chi tiêu và cần biết "tiền của mình đã đi đâu". 81.1% muốn xem báo cáo theo tuần để có thể "điều chỉnh kịp thời". Tính năng này giúp người dùng nhận biết để thay đổi các chi tiêu cho phù hợp.
  * Việc highlight màu đỏ là một cảnh báo, giúp người dùng nhận thức để điều chỉnh hành vi chi tiêu của mình, trực tiếp hỗ trợ mục tiêu "hạn chế chi tiêu quá tay".

👉 Tính năng Báo cáo & Thống kê không chỉ hiển thị dữ liệu mà còn giúp người dùng tự nhận thức và điều chỉnh hành vi chi tiêu, từ đó hình thành thói quen kiểm soát tài chính lành mạnh hơn theo thời gian.