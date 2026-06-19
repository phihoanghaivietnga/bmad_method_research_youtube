Dưới đây là bản PRD hoàn chỉnh đã được tinh chỉnh để anh có thể đẩy thẳng vào codebase.

```yaml
---
title: "Tài Liệu Phân Tích Yêu Cầu (PRD) - MVP Nền Tảng Trung Tâm Tri Thức (V2)"
date: "2026-06-15"
status: "ĐANG TRAO ĐỔI"
sources: "Phiên Brainstorming BMAD-1, Deep Research Phân Tích Unit Economics, Phản hồi V1"
---

```

## 1. Problem Statement (Tuyên bố Vấn đề)

**REQ-01 | Status: ĐANG TRAO ĐỔI**
Người dùng chuyên nghiệp (Professional) bị quá tải bởi lượng nội dung trên YouTube và các công cụ tóm tắt AI hiện tại đang tiếp cận sai cách. Mô hình "Kéo" (Pull model - người dùng phải tự tìm video và dán link) tạo ra ma sát lớn. Giải pháp cần thiết là một mô hình "Đẩy" (Push model) tự động giám tuyển và gửi các tóm tắt cô đọng (Sniper 60s) đến đúng đối tượng, giúp họ trả lời ngay câu hỏi: "Video này có đáng để tôi bỏ ra 40 phút xem không?".

## 2. Target User & Persona

**REQ-02 | Status: ĐANG TRAO ĐỔI**

* **Persona A (Core MVP):** The Overwhelmed Professional (Quản lý sản phẩm, Founder, Marketer).
* **Đặc điểm:** Tuổi 28-40, thị trường US/UK/Canada/Úc. Sẵn sàng chi trả (Willingness to pay) ở mức $8-$15/tháng để mua lại thời gian. Không mở ứng dụng mỗi ngày, nhưng kiểm tra email thường xuyên.
* **Hành vi cốt lõi:** Cần quyết định nhanh chóng việc tiêu thụ nội dung, không có thời gian xem toàn bộ video dài, cần thông tin được cấu trúc hóa mạnh mẽ thay vì các gạch đầu dòng thô.

## 3. Core User Journey (Hành trình Người dùng Cốt lõi)

**REQ-03 | Status: ĐANG TRAO ĐỔI**

* **Bước 1: Onboarding siêu tốc.** Người dùng chọn chủ đề quan tâm (1 chủ đề cho gói Free, không giới hạn cho gói Premium).
* **Bước 2: Aha-moment (Sniper 60s).** Nền tảng hiển thị "Daily Digest" các video nổi bật. Trải nghiệm đọc mượt mà qua 3 zone: Hook -> Core Mindmap -> Cliffhanger.
* **Bước 3: Paywall Trigger (Tối ưu hóa chuyển đổi).** Sau khi người dùng đọc xong bản tóm tắt thứ 2 trong ngày, bản tóm tắt thứ 3 sẽ được hiển thị dưới dạng làm mờ (blurred preview) kèm thông điệp "Unlock to read". Đây là thời điểm người dùng đang có mức độ tương tác cao nhất.
* **Bước 4: Nâng cấp.** Chuyển đổi thành công để mở khóa toàn bộ tính năng và giới hạn.

## 4. Feature Scope MVP (Phạm vi Tính năng MVP)

### Must Have (Bắt buộc phải có)

* **REQ-04 | Status: ĐANG TRAO ĐỔI:** Hệ thống Subscription Chủ đề (Topic Subscription). Cho phép người dùng đăng ký theo dõi các ngách nội dung (Category/Topic).
* **REQ-05 | Status: ĐANG TRAO ĐỔI:** Nguồn cấp dữ liệu hàng ngày (Daily Digest Push). Engine tự động lọc và đẩy 3-5 tóm tắt tốt nhất mỗi ngày theo chủ đề đã đăng ký.
* **REQ-06 | Status: ĐANG TRAO ĐỔI:** Cấu trúc đọc "Sniper 60s" với Thanh tiến trình thụ động. Giới hạn thời lượng đọc qua thiết kế nội dung (đủ đọc trong 60s), sử dụng thanh tiến trình (progress indicator) chạy theo thao tác cuộn (scroll) thay vì đồng hồ đếm ngược để tránh gây áp lực tâm lý.
* **REQ-15 | Status: ĐANG TRAO ĐỔI:** Email Digest hàng ngày. Tự động gửi email vào lúc 7:00 AM (theo múi giờ của người dùng) chứa 3 bản xem trước Sniper 60s kèm nút Call-to-Action (Read full) dẫn ngược về ứng dụng. Đây là kênh thu hút và giữ chân cốt lõi.

### Should Have (Nên có)

* **REQ-07 | Status: ĐANG TRAO ĐỔI:** Lưu trữ (Bookmark) dành riêng cho người dùng Premium.
* **REQ-08 | Status: ĐANG TRAO ĐỔI:** Chia sẻ nhanh (Share Link). Nút sao chép liên kết tóm tắt để tạo hiệu ứng lan truyền tự nhiên.

### Won't Have (Không đưa vào Phiên bản V1)

* **REQ-09 | Status: ĐANG TRAO ĐỔI:** Mạng lưới "Tổ Ong" (User-generated edits).
* **REQ-10 | Status: ĐANG TRAO ĐỔI:** Công cụ "Ngựa Thành Troy" (Quote Card Generator).
* **REQ-11 | Status: ĐANG TRAO ĐỔI:** API Export sang Notion/Obsidian.

## 5. Freemium Tier Definition (Cấu trúc Gói cước)

**REQ-12 | Status: ĐANG TRAO ĐỔI**

* **Free Tier (Miễn phí):**
* Cho phép chọn **01 chủ đề (Topic)** để trải nghiệm tính năng cá nhân hóa.
* Giới hạn đọc 3 bản tóm tắt/ngày.
* Không có tính năng Bookmark, không nhận được bản tin sớm (Early digest).


* **Premium Tier ($9/tháng):**
* Đăng ký chủ đề không giới hạn.
* Không giới hạn số lượng tóm tắt đọc mỗi ngày.
* Mở khóa Bookmark và nhận Daily Digest sớm nhất.



## 6. Technical Architecture (Kiến trúc Kỹ thuật Giám tuyển)

**REQ-13 | Status: ĐANG TRAO ĐỔI**

* **Luồng giám tuyển (Curation Pipeline):**
* **Tầng 0 (Kiểm tra Phụ đề - Fallback):** Kiểm tra tính khả dụng của auto-caption. Nếu không có hoặc chất lượng kém, kích hoạt fallback bằng mô hình Whisper (chi phí ước tính ~$0.006/video). Nếu độ tin cậy (confidence) của Whisper dưới ngưỡng tiêu chuẩn -> Bỏ qua video, gắn cờ (flag) để theo dõi.
* **Tầng 1 (Tín hiệu YouTube):** Sử dụng YouTube Data API v3 thu thập tín hiệu tốc độ tăng trưởng view (velocity) trong 48h, tỷ lệ tương tác.
* **Tầng 2 (Phân loại AI):** Gọi LLM API phân loại chủ đề và chấm điểm mật độ thông tin (Information Density).
* **Tầng 3 (Loại bỏ trùng lặp):** Chạy Embedding để xử lý Dedup.


* **Xử lý ngôn ngữ (LLM Integration):** Trích xuất nội dung tuân thủ nghiêm ngặt định dạng "Hook + Core + Cliffhanger", giới hạn ~6,000 tokens/video.

## 7. Success Metrics (Chỉ số Đo lường Thành công)

**REQ-14 | Status: ĐANG TRAO ĐỔI**

* **D7 Retention Rate:** Tỷ lệ quay lại sau 7 ngày (qua Email hoặc App).
* **Free-to-Paid Conversion Rate:** Tỷ lệ chuyển đổi đạt 3% - 5%. Mốc đo lường chính tại Paywall sau bản tóm tắt thứ 2.

## 8. Launch Checklist & Curation Strategy (Chiến lược Ra mắt)

**REQ-16 | Status: ĐANG TRAO ĐỔI**

* **Chiến lược Gieo hạt nội dung (Seeding):** Để khởi động Tầng 1 của Curation Pipeline, áp dụng phương pháp **Manual Seed**. Đội ngũ sẽ tuyển chọn thủ công từ 20-30 kênh YouTube chất lượng cao nhất cho 3 chủ đề (topics) đầu tiên trong tuần ra mắt MVP. Đảm bảo dữ liệu đầu vào sắc nét và giảm thiểu nhiễu (noise) trong giai đoạn chứng minh giá trị sản phẩm.
