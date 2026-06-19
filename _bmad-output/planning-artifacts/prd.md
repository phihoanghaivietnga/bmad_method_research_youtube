# PRD: Nền Tảng Trung Tâm Tri Thức - MVP "Sniper 60s"

**Trạng thái:** FINAL (Đã khóa sổ)
**Người viết:** John (Product Manager) & Founder
**Cập nhật lần cuối:** 2026-06-15

## 1. Tầm nhìn (Vision)

Giải phóng những người dùng chuyên nghiệp khỏi sự quá tải nội dung trên YouTube. Thay vì bắt họ phải tự đi tìm kiếm (Pull model) và mất 40 phút xem một video rác, hệ thống sử dụng kiến trúc Phễu Lọc AI ngược để chủ động giám tuyển (Push model) và gửi các bản tóm tắt tinh gọn "Sniper 60s" thẳng vào hòm thư của họ mỗi ngày. Tiết kiệm thời gian tối đa, ma sát bằng không.

## 2. Người dùng Mục tiêu & Hành trình cốt lõi

**Người dùng Mục tiêu:** Alex, 32 tuổi, Founder/Quản lý cấp trung tại Mỹ. Quá tải thông tin, sẵn sàng trả $9/tháng để mua lại thời gian. Không thích tạo tài khoản rườm rà.

* **UJ-1: Bữa sáng tri thức và Bức tường thu phí (The Morning Digest Paywall)**
* **Bối cảnh:** 7:00 AM, Alex vừa ngủ dậy và kiểm tra hòm mail trên điện thoại.
* **Đầu vào:** Email Daily Digest chứa 3 bản tóm tắt video theo chủ đề anh đã đăng ký (Broadcast model).
* **Hành trình:**
1. Alex bấm vào nút "Read full" của video đầu tiên.
2. Chuyển hướng sang Web App. Hệ thống tự động nhận diện anh thông qua Magic Link (không cần đăng nhập truyền thống).
3. Alex lướt đọc mượt mà bài 1 và bài 2 (Cấu trúc Hook -> Core -> Cliffhanger).
4. Sang bài thứ 3, ngay sau khi đọc xong phần Hook hấp dẫn, màn hình bắt đầu phủ một lớp sương mờ (gradient blur) che đi phần Core Mindmap lấp ló bên dưới.


* **Cao trào:** Màn hình hiển thị CTA: *"Đọc tiếp giải pháp và mở khóa không giới hạn chỉ với $9/tháng"*. Bị thôi thúc bởi hiệu ứng Zeigarnik, Alex bấm nâng cấp.
* **Kết quả:** Thanh toán thành công qua Stripe, lớp mờ biến mất, Alex tiếp tục đọc phần giải pháp.



## 3. Từ vựng (Glossary)

* **Sniper 60s:** Định dạng nội dung cốt lõi, giới hạn thời lượng đọc dưới 60 giây. Cấu trúc 3 phần: Hook, Core Mindmap, Cliffhanger.
* **Daily Digest:** Bản tin email gửi lúc 7:00 AM, chứa 3 video tốt nhất trong ngày.
* **Magic Link:** Phương thức xác thực không mật khẩu, nhúng sẵn token định danh vào URL trong email.
* **Teaser Paywall:** Bức tường thu phí xuất hiện ở bài đọc thứ 3, cắt ngang nội dung ngay sau phần Hook.
* **TTL (Time-To-Live):** Vòng đời/Thời gian sống của một token hoặc link.

## 4. Yêu cầu Chức năng (Features)

| ID | Tính năng | Mô tả chức năng & Ràng buộc Kỹ thuật |
| --- | --- | --- |
| **FR-1** | Đăng ký Chủ đề | Cho phép user Free chọn 1 chủ đề. User Premium chọn không giới hạn. |
| **FR-2** | Phân phối Broadcast | Hệ thống gửi chung 1 bộ 3 video/ngày cho toàn bộ user cùng chủ đề lúc 7:00 AM. Trích xuất nội dung từ DB, không gọi lại LLM. |
| **FR-3** | Magic Link Auth | Click từ email tự động tạo JWT session. **[Khóa kỹ thuật]:** Magic Link token chỉ có TTL (Time-To-Live) đúng 24 giờ. Hết 24h, link hết hạn, user phải nhập email để lấy link mới. |
| **FR-4** | Teaser Paywall | Kích hoạt tại bài thứ 3. Cắt ngay dưới phần Hook. **[Khóa kỹ thuật]:** Bộ đếm lượt đọc gắn với `User_ID`, đếm tổng bài đọc trong ngày và tự động Reset về 0 vào đúng 00:00 hàng ngày (theo local time của user). |

## 5. Ngoài phạm vi MVP (Non-Goals)

* **Không cá nhân hóa (No Personalization):** Mọi người dùng đăng ký cùng một Topic sẽ nhận nội dung giống hệt nhau.
* **Không mật khẩu (No Password Auth):** Luồng đăng nhập truyền thống bị loại bỏ ở bước onboarding.
* **User-generated edits (Mạng lưới Tổ ong):** Dịch chuyển sang V2.

## 6. Chỉ số Thành công (Success Metrics)

| Loại chỉ số | Tên chỉ số | Mục tiêu đo lường |
| --- | --- | --- |
| **Kinh doanh** | Free-to-Paid Conversion | 3% - 5% tổng lượng người dùng Free chuyển đổi. |
| **Sản phẩm** | D7 Retention Rate | Tỷ lệ quay lại đọc email hoặc app sau 7 ngày. |
| **Vi mô** | Paywall Hit Rate | Đo lường tỷ lệ đụng bài 3 (chất lượng nội dung níu chân user). |
| **Vi mô** | Paywall Button CTR | Tỷ lệ bấm Upgrade khi đụng màn hình mờ. |
| **Vi mô** | Bounce Rate tại Paywall | Thoát trang trong 3s sau khi đụng tường thu phí. |

## 7. Addendum: Phụ lục Kiến trúc Kỹ thuật & Chi phí (Unit Economics)

### 7.1. Kiến trúc Phễu Lọc Ngược (Reverse Funnel Curation)

Mục tiêu: "Write once, Read infinitely" để tối ưu API Cost.

1. **Tầng 1 (Free):** YouTube Data API lọc từ 20-30 kênh hạt giống. Loại bỏ 80% video kém tương tác.
2. **Tầng 2 (Fallback Cost):** Lọc video 15-45p, ưu tiên Auto-captions. **[Khóa kỹ thuật - Cost Cap]:** Giới hạn gọi API Whisper ($0.006/video) tối đa 10 video/chủ đề/ngày. Vượt ngưỡng này, tự động drop các video không có phụ đề để chống rò rỉ chi phí (Cost Leak).
3. **Tầng 3 (LLM Cost):** Dùng LLM API trích xuất Hook/Core/Cliffhanger cho 5-7 video cuối. Lưu 3 bản tốt nhất vào Database.

### 7.2. Kiến trúc Ghi nhận Sự kiện (Event Logging Architecture)

**[Khóa kỹ thuật]:** Toàn bộ các chỉ số vi mô (Paywall Hit, Button CTR, Session time) tuyệt đối KHÔNG được ghi đè vào Transactional Database chính (Core DB). Dev phải tách biệt luồng ghi log sang một bảng riêng (Event_Logs) hoặc một Datamart quy mô nhỏ độc lập. Dữ liệu ghi nhận chỉ bao gồm dạng siêu nhẹ: `User_ID`, `Timestamp`, `Event_Name`. Đảm bảo hệ thống Core không bị suy giảm hiệu năng khi scale và dữ liệu luôn sạch sẽ cho ETL sau này.
