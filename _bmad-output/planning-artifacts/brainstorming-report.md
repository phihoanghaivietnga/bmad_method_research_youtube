---

```yaml
---
title: "Tài Liệu Phân Tích Yêu Cầu (PRD) - Nền Tảng Trung Tâm Tri Thức"
date: "2026-06-14"
status: "HOÀN THÀNH"
sources: "Phiên Brainstorming BMAD-1"
---

```

## 1. Tổng quan Phiên làm việc

* **Chủ đề:** Nền tảng "Trung tâm Tri thức" YouTube.
* **Mục tiêu:** Xây dựng trải nghiệm tra cứu siêu tốc, mô hình doanh thu bền vững và chiến lược tăng trưởng tự nhiên.
* **Kỹ thuật áp dụng:** Reversal Inversion, Pirate Code, Extreme Constraints, Biomimetic, Trojan Horse, The Funeral.
* **Số lượng ý tưởng:** 23 ý tưởng đột phá.
* **Huấn luyện viên:** Carson.

---

## 2. Bản đồ Tư duy Tổng thể (23 Ý tưởng)

```mermaid
mindmap
  root((Trung Tâm Tri Thức))
    Thảm họa UX
      Giao diện rối rắm
      Search vô dụng
      Nội dung trống rỗng
      Dữ liệu nghèo nàn
      Load rùa bò
    Trải nghiệm 10x
      Bộ lọc quyết định
      Nén 20p thành 2p
      Phân tích chéo
      Tìm kiếm ngữ nghĩa
    Mô hình Hải tặc
      Vé mở khóa video
      Nạp năng lượng AI
      Đặc quyền tải offline
    Sniper 60s
      Today's Drop
      Hook Core Cliffhanger
      Tri thức chuỗi dài
    Tổ Ong
      Sửa tóm tắt lấy Preview
      Gắn tag lấy Bản đồ
      Thả insight làm Hook
    Ngựa Thành Troy
      Chrome Extension
      Quote Card Generator
    Khiên Phòng Thủ
      Đa luồng Ingestion
      Social Graph
      Kiến trúc Consent

```

---

## 3. Ma trận Ưu tiên Tính năng MVP

```mermaid
quadrantChart
    title Phân bổ Chiến lược MVP (Tác động vs Khả thi)
    x-axis Khả thi Thấp --> Khả thi Cao
    y-axis Tác động Thấp --> Tác động Cao
    quadrant-1 Triển khai ngay (MVP)
    quadrant-2 Lên kế hoạch (Post-MVP)
    quadrant-3 Cân nhắc loại bỏ
    quadrant-4 Quick Wins
    "Sniper 60s": [0.80, 0.90]
    "Ngựa Thành Troy": [0.90, 0.70]
    "Tổ Ong": [0.60, 0.80]
    "Đa luồng Ingestion": [0.40, 0.90]
    "Social Graph of Trust": [0.30, 0.80]

```

---

## 4. Kế hoạch Hành động (Top 3 Chuyển đổi)

### REQ-13 | Status: PHÊ DUYỆT | Ưu tiên 1: Hệ sinh thái "Sniper 60s"

Hệ thống trải nghiệm cốt lõi mang tính định hình sản phẩm, giới hạn thời gian đọc để tối ưu hóa sự tập trung và tỷ lệ quay lại.

* **Bước tiếp theo:** Thiết kế UI/UX cho 3 Zones (Hook - Core Mindmap - Cliffhanger) và luồng Onboarding cho phép người dùng chọn "Consent Constraint".
* **Nguồn lực cần thiết:** UI/UX Designer, Frontend Developer (tập trung vào animation đếm ngược mượt mà), API kết nối LLM để tự động hóa trích xuất Hook/Cliffhanger.
* **Trở ngại:** Cân bằng lượng thông tin trong Zone 2 (Mindmap) sao cho đủ sâu nhưng vẫn đọc kịp trong 30 giây.
* **Chỉ số Thành công (Metrics):** Tỷ lệ giữ chân (Retention Rate) tuần 1 và tuần 4; Tỷ lệ người dùng hoàn thành đủ 60s mỗi ngày.

### REQ-20 | Status: PHÊ DUYỆT | Ưu tiên 2: Ngựa Thành Troy (Quote Card Generator)

Công cụ tạo ảnh trích dẫn từ video để thu hút người dùng mạng xã hội, giải quyết bài toán "Cold Start" cho MVP.

* **Bước tiếp theo:** Đăng ký tên miền phụ, phát triển công cụ trích xuất text đơn giản, thiết kế 3-5 mẫu template ảnh chuyên nghiệp có đính kèm logo attribution.
* **Nguồn lực cần thiết:** Web Developer, Designer (tạo template tĩnh).
* **Trở ngại:** Cần tạo ra các mẫu thiết kế đủ đẹp để giới Content Creator tự nguyện chia sẻ lên LinkedIn/Facebook mà không cảm thấy rẻ tiền.
* **Chỉ số Thành công (Metrics):** Số lượng ảnh được tải xuống/chia sẻ; Tỷ lệ chuyển đổi (Conversion Rate) từ link ẩn trên trang tạo ảnh về trang chủ nền tảng.

### REQ-16 | Status: PHÊ DUYỆT | Ưu tiên 3: Mạng lưới Tổ Ong (User-generated Edits)

Biến người dùng thành cộng đồng biên tập viên để tối ưu hóa dữ liệu và xây dựng rào cản cạnh tranh dài hạn.

* **Bước tiếp theo:** Tích hợp tính năng Inline-edit vào bản tóm tắt AI. Xây dựng logic phần thưởng "Expert Preview" và huy hiệu cho tài khoản.
* **Nguồn lực cần thiết:** Fullstack Developer (quản lý state và database user contributions).
* **Trở ngại:** Thiếu hụt người dùng ở giai đoạn đầu để tạo ra vòng lặp (giải quyết bằng cách bơm traffic từ Ngựa Thành Troy sang).
* **Chỉ số Thành công (Metrics):** Số lượng lỗi AI được người dùng sửa mỗi ngày; Tỷ lệ người dùng quay lại để xem "Tóm tắt ngày mai" nhờ đặc quyền truy cập sớm.

---

## 5. Concept Art: Biểu Tượng Của Dự Án

*Ảnh minh họa định hướng thẩm mỹ cho chiến dịch ra mắt (Hãy sử dụng prompt này cho bất kỳ công cụ AI tạo ảnh nào bạn đang dùng):*

> Editorial-style collage of three breakthrough concepts: 'A sleek sniper scope focusing on a glowing 60-second timer', 'A beautiful, intricate honeycomb structure made of data nodes', 'A modern, stylized wooden horse emitting glowing digital codes'. One panel per concept with a symbolic visual metaphor. Cohesive palette of deep cyber-blue and neon amber, magazine-quality, no text in images.

*(Mô tả: Một bức tranh ghép ba phần đầy nghệ thuật: ống ngắm bắn tỉa khóa mục tiêu vào đồng hồ 60 giây, cấu trúc tổ ong đan xen bằng dữ liệu số, và một con ngựa gỗ hiện đại phát ra mã nguồn sáng rực. Toàn bộ mang tông màu xanh cyber và hổ phách neon).*
