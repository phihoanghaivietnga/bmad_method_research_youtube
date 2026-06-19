# Front-matter + Sources
Tài liệu định nghĩa Kiến trúc Thông tin và Hành vi (Information Architecture & Behavior) cho UI của hệ thống Sniper 60s MVP.
Nguồn tham chiếu: PRD Nền Tảng Trung Tâm Tri Thức.

## 1. Foundation
*   **[REQ-E01] | Trạng thái: ĐÃ CHỐT | Nền tảng:** Mobile Web. Giao diện ưu tiên trải nghiệm cuộn dọc.
*   **[REQ-E02] | Trạng thái: ĐÃ CHỐT | Rule of thumb:** Tài liệu Spine này có giá trị cao nhất. Nếu có xung đột với wireframe hoặc mockup, lập trình viên phải tuân theo tài liệu này.

## 2. Voice and Tone (Microcopy)
*   **[REQ-E03] | Trạng thái: ĐÃ CHỐT | Văn phong:** Điềm tĩnh, tự tin, tôn trọng thời gian của người dùng. Không dùng thông báo Toast thừa thãi.
*   **[REQ-E04] | Trạng thái: ĐÃ CHỐT | Trust signals:** Bắt buộc hiển thị "Hủy bất cứ lúc nào · Thanh toán qua Stripe" tại vùng ngay dưới nút CTA.

## 3. Key Flows (Hành trình lõi)
*   **[REQ-E05] | Trạng thái: ĐÃ CHỐT | UJ-1: Bữa sáng tri thức & Chuyển đổi:**
    1. 7:00 AM, Alex bấm "Read full" từ email.
    2. Web App tải tức thì thông qua Magic Link (Không màn hình đăng nhập).
    3. Alex lướt đọc mượt mà bài 1 và 2.
    4. Sang bài 3, đọc xong Hook, cuộn xuống thấy Mindmap bị phủ sương mờ (Zeigarnik Effect). CTA $9/tháng xuất hiện ở đáy màn hình.
    5. Alex chạm CTA, Stripe Bottom Sheet trượt lên.
    6. Alex sử dụng FaceID (Apple Pay) chạm 1 lần.
    7. Hoàn tất, sương mờ tan ra, Mindmap hiện rõ. Không có Toast.

## 4. State Patterns (Các trạng thái hệ thống)
*   **[REQ-E06] | Trạng thái: ĐÃ CHỐT | Teaser Paywall State:** Phần sương mờ dính liền với nội dung bài 3. Người dùng CÓ THỂ cuộn ngược lên trên để đọc lại Hook của bài 3 hoặc bài 1, bài 2 bình thường. CTA ghim cứng dưới đáy (Sticky).
*   **[REQ-E07] | Trạng thái: ĐÃ CHỐT | Payment Loading State:** Khi đang chờ phản hồi từ Stripe (1-3s), disable nút đang thao tác. Đổi text thành "Đang xử lý...", giảm opacity xuống 0.6. Không hiển thị spinner toàn màn hình để tránh layout shift. Chống double-charge.
*   **[REQ-E08] | Trạng thái: ĐÃ CHỐT | Error State (Thanh toán hỏng):** Nếu Face ID lỗi hoặc thẻ bị từ chối, áp dụng rung nhẹ (Shake animation) ở Bottom Sheet. Hiển thị dòng chữ `{colors.error}` ngay dưới Zone 4: "Giao dịch không thành công. Vui lòng thử lại."
*   **[REQ-E09] | Trạng thái: ĐÃ CHỐT | Offline/Timeout State:** Nút CTA trở về trạng thái ban đầu. Bổ sung text màu `{colors.error}`: "Vui lòng kiểm tra lại kết nối mạng."

## 5. Interaction Primitives (Tương tác Nguyên thủy)
*   **[REQ-E10] | Trạng thái: ĐÃ CHỐT | Payment Fallback Logic:** 
    *   Check `window.ApplePaySession` / `Payment Request API`. 
    *   Hỗ trợ -> Hiện One-tap (Zone 2) làm primary, ẩn Form Thẻ (Zone 4) ở dạng accordion.
    *   Không hỗ trợ -> Ẩn Zone 2, tự động Expand Zone 4 làm default.
*   **[REQ-E11] | Trạng thái: ĐÃ CHỐT | Chuỗi Reveal 800ms (Khi thành công):**
    *   `0ms`: Tín hiệu Success. Trượt ẩn Bottom Sheet.
    *   `150ms`: Overlay đen mờ (Layer che toàn màn hình) fade-out.
    *   `300ms`: Bottom Sheet đóng hẳn. Teaser Blur layer bắt đầu fade-out.
    *   `700-800ms`: Nội dung hiện ra 100%. Alex đọc tiếp.